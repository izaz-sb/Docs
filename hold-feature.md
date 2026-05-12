# Hold (Pause Subscription) Feature

End-to-end reference for the subscription **hold** flow. Self-contained so it can be pasted into a fresh Claude session or handed to a new developer.

---

## 1. What the feature does

A user can pause (hold) their subscription for one or more billing cycles. The flow:

```
HoldScreen  →  HoldSummaryScreen  →  API submit  →  back to HoldScreen
(select)       (confirm + reason)
```

Holds can also be cancelled (un-held) before they activate, individually or in bulk via the **UnHoldBottomSheet**.

---

## 2. Subscription model

- **Year length**: 26 cycles × 14 days each.
- **Two billing types** (`BillingCycle.FORTNIGHTLY`, `BillingCycle.ANNUAL`):

| | Fortnightly (Biweekly) | Annual |
|---|---|---|
| **Payment** | Per cycle | Upfront for all 26 cycles |
| **Cycles per year** | Fixed 26 | 26 base, can extend up to 28 via holds |
| **Holds per yearly period** | API-driven (`pauseInfo.maxCycles`, currently 2) | Same |
| **What a hold does** | Skipped cycle isn't charged; year stays at 26 (usable drops to 24–25) | Year extends by 1 cycle per hold so all 26 paid cycles remain usable; held cycles are carried forward |

Why annual extends: the user already paid for 26 cycles. If a hold didn't extend the year, they'd lose paid cycles. So the year grows to 27 or 28 to keep all 26 usable cycles.

---

## 3. Periods

Each year is split by the API into **two yearly periods**:

- `currentPeriodInfo` — the period the user is currently in.
- `upcomingPeriodInfo` — the next period.

Each period has its own pause quota: `pauseInfo { usedCycles, remainingCycles, maxCycles }`. Quotas are enforced **per period**, not globally.

`splitIndex` indicates the boundary inside `availableCycles`:
- `availableCycles.take(splitIndex + 1)` → current-period cycles
- `availableCycles.drop(splitIndex + 1)` → upcoming-period cycles

The list is **already sorted in API order** (current first, then upcoming). **Never sort by `cycleNumber`** — wrapping at year-end (`...24, 25, 26, 1`) breaks numerical sort.

---

## 4. Cycle status

`CycleStatus`: `AVAILABLE | SCHEDULED | ON_HOLD | UNKNOWN`.

- `available` — user can hold it.
- `scheduled` — user has held it; not yet active. Can be cancelled.
- `on_hold` — a previously scheduled cycle that is now the current cycle (active hold).

When a `scheduled` cycle becomes the current cycle, status flips to `on_hold`. `usedCycles` already counts both `scheduled` and `on_hold` cycles inside that period — see §8.

---

## 5. API contract

### Endpoint
`GET pauseCycles` → `ResponsePauseCycle`

### Sample response (annual, mid-year, with one scheduled cycle)

```json
{
  "status": "success",
  "data": {
    "currentCycle": { "startDate": "...", "endDate": "...", "billingDate": "...", "canPause": false, "durationDays": 14 },
    "currentPeriodInfo": {
      "startDate": "...", "endDate": "...", "totalCycles": 27, "cyclesLeft": 3,
      "pauseInfo": { "usedCycles": 1, "remainingCycles": 1, "maxCycles": 2 }
    },
    "upcomingPeriodInfo": {
      "startDate": "...", "endDate": "...", "totalCycles": 26, "cyclesLeft": 26,
      "pauseInfo": { "usedCycles": 0, "remainingCycles": 2, "maxCycles": 2 }
    },
    "availableCycles": [
      { "cycleNumber": 25, "status": "available",  "canSelect": true, "canCancel": false, "pauseId": "" },
      { "cycleNumber": 26, "status": "available",  "canSelect": true, "canCancel": false, "pauseId": "" },
      { "cycleNumber": 27, "status": "scheduled",  "canSelect": true, "canCancel": true,  "pauseId": "eb00..." },
      { "cycleNumber": 1,  "status": "available",  "canSelect": true, "canCancel": false, "pauseId": "" }
    ],
    "holdReasons": [ { "code": "medical", "label": "Medical/Injury" }, "..." ],
    "holdFee": { "amount": 0, "currency": "usd" },
    "pauseInfo": { "usedCycles": 1, "remainingCycles": 1, "maxCycles": 2 },
    "completedPauses": [],
    "holdLimitReached": false,
    "holdLimitResetsOn": "...",
    "splitIndex": 2,
    "canEdit": true,
    "preBookingOpensOn": "..."
  }
}
```

### Field notes

- `availableCycles` always returns ~4 future cycles in correct order.
- Annual: cycles can wrap (`24, 25, 26, 1`) and can include `27` / `28` once holds extend the year.
- `pauseInfo` (top-level) = global pause info.
- `currentPeriodInfo.pauseInfo` and `upcomingPeriodInfo.pauseInfo` = per-period pause info.

---

## 6. Data models (Kotlin)

File: `shared/.../data/model/response/ResponsePauseCycle.kt`

```kotlin
ResponsePauseCycle
└── pData: PauseCycleData
    ├── pCurrentCycle: CurrentCycle
    ├── pAvailableCycles: List<AvailableCycle>
    ├── pHoldReasons: List<HoldReason>
    ├── pHoldFee: HoldFee?
    ├── pPauseCycleInfo: PauseCycleInfo            // overall pauseInfo from JSON
    ├── pCompletedPauses: List<CurrentCycle>
    ├── pHoldLimitReached: Boolean
    ├── pHoldLimitResetsOn: String
    ├── pSplitIndex: Int
    ├── pCurrentPeriodInfo: PeriodInfo             // .pPauseInfo: per-period
    ├── pUpcomingPeriodInfo: PeriodInfo            // .pPauseInfo: per-period
    ├── pCanEdit: Boolean
    └── pPreBookingOpensOn: String

PeriodInfo { pStartDate, pEndDate, pTotalCycles, pCyclesLeft, pPauseInfo: PauseCycleInfo }
PauseCycleInfo { pUsedCycles, pRemainingCycles, pMaxCycles }
AvailableCycle { pCycleNumber, pStartDate, pEndDate, pBillingDate, pStatus, pHasConfirmedBookings, pDurationDays }
```

⚠ **Naming gotcha**: top-level `pauseInfo` JSON is mapped to `PauseCycleData.pPauseCycleInfo` (NOT `pPauseInfo`). Per-period `pauseInfo` JSON is mapped to `PeriodInfo.pPauseInfo`.

---

## 7. State and events

File: `shared/.../presentation/hold/state/`

### `HoldState`

```kotlin
data class HoldState(
    val isLoading: Boolean = false,
    val initLoading: Boolean = false,
    val unAuthorized: Boolean = false,
    val selectedCyclesNumbers: List<Int> = emptyList(),
    val pauseCycleData: PauseCycleData = PauseCycleData(),
    val showCancelDialog: Boolean = false,
    val cancelCycleNumber: Int? = null,
    val showActiveBookingDialog: Boolean = false,
    val hasCancelledScheduled: Boolean = false,
    val billingCycle: BillingCycle = BillingCycle.FORTNIGHTLY,
    val showUnHoldBottomSheet: Boolean = false,
    val conflictingUpcomingCycles: List<AvailableCycle> = emptyList(),
    val showQuotaExceededDialog: Boolean = false
)
```

### `HoldEvent`

`OnSelectCycle`, `OnNextClick`, `BackPressed`, `ShowSnackBar`,
`ShowCancelDialog`/`ConfirmCancelScheduledHold`/`DismissCancelDialog`,
`ConfirmActiveBookingDialog`/`DismissActiveBookingDialog`,
`DismissUnHoldBottomSheet`/`ConfirmUnHoldFromBottomSheet`,
`UpdateSelectedCycles`, `DismissQuotaExceededDialog`,
`OnNavigateToHoldInfoScreen`.

---

## 8. Selection logic — `OnSelectCycle`

Three guards, in order, when adding a cycle (deselection is a no-guard remove):

### 8.1 Global cap
```kotlin
val globalCap = data.pPauseCycleInfo.pMaxCycles
if (currentList.size >= globalCap) snackbar("Cannot select more than $globalCap cycles")
```

### 8.2 Per-period cap
Identify which period `cycleNum` belongs to via `splitIndex`. Count selections already in that period; compare to that period's `pauseInfo.pRemainingCycles`. If at limit → snackbar `"Cannot select more than $periodRemaining cycles"`.

### 8.3 Annual quota dialog (`wouldExceedCurrentYearQuota`)

Only relevant for **annual**. Shows `showQuotaExceededDialog` when the user is combining a NEW current pick AND a NEW upcoming pick that would push current-period holds over `currentMax` after the year-end shift.

Formula:

```
allSelections = currentList + newCycleNum
newCurrentCount  = allSelections ∩ currentPeriodCycleNums
newUpcomingCount = allSelections ∩ upcomingPeriodCycleNums

if newCurrentCount == 0 OR newUpcomingCount == 0 → false   // no shift can happen yet

// Each new current-period hold extends year by 1, pulling that many
// newly-selected upcoming cycles into current period.
shifted = min(newCurrentCount, newUpcomingCount)

projected = currentPeriodInfo.pauseInfo.usedCycles
          + newCurrentCount
          + shifted

return projected > currentPeriodInfo.pauseInfo.maxCycles
```

⚠ **Do NOT add `scheduledInCurrent`** to the projection — `usedCycles` already includes scheduled-in-current cycles. Adding both double-counts and fires the dialog on the very first selection in any state with a scheduled-in-current cycle.

⚠ **Do NOT include already-scheduled upcoming cycles** in this dialog. That conflict belongs to the **UnHoldBottomSheet** flow at OnNextClick (§9.3).

---

## 9. OnNextClick logic — `proceedAfterBookingCheck`

Three outcomes for **annual** users (fortnightly always proceeds straight to summary):

### 9.1 No shift
No new current-period selections → year doesn't extend → straight to `HoldSummaryScreen` with empty `shiftingCycleNumbers`.

A new current-period selection always extends the year, but the resulting "shift note" only matters when the cycle that physically shifts is itself a hold. If the first N upcoming cycles (where N = number of new current-period selections) are neither pre-scheduled nor in the user's new selections, `shiftingCycleNumbers` is empty and no note appears.

### 9.2 Shift within limit (note text)
Shift would happen but stays under `currentMax`. `shiftingCycleNumbers` is built by taking the first N upcoming cycles (in API order) and keeping those that are holds:

```kotlin
shiftingCycleNumbers = upcomingPeriodCycles
    .take(newCurrentSelections.size)
    .filter { it is SCHEDULED  ||  it.cycleNumber in newSelectedSet }
    .map { it.cycleNumber }
```

`HoldSummaryScreen` renders:

> "Note: Pausing cycle 25 will move Billing cycle 1 from upcoming annual cycle to current annual cycle and your hold balance will be used from current annual cycle."

Both ends of the message are **derived on the screen** so the note reacts correctly when the user removes a card before confirming:

```kotlin
val cycleNumbers = state.cycles.map { it.pCycleNumber }
val activeShifting = state.shiftingCycleNumbers
    .filter { it in cycleNumbers || it in state.scheduledCycleNumbers }
val newCurrentPicks = cycleNumbers.filter { it !in state.shiftingCycleNumbers }

if (activeShifting.isNotEmpty() && newCurrentPicks.isNotEmpty()) {
    // render note
}
```

- `activeShifting` keeps a shifting cycle in play only if it's still held (in `cycles` or `scheduledCycleNumbers`). Removing the upcoming card drops it out.
- `newCurrentPicks` excludes anything in `shiftingCycleNumbers`. Removing the current card empties it.
- Both must be non-empty for the note to appear.

The wording adapts singular vs plural (`cycle` / `cycles`) independently on each side — so multi-shift cases read e.g. "Pausing cycles 25, 26 will move Billing cycles 1, 2…".

This covers two cases that look the same to the user:
- A pre-`scheduled` upcoming cycle being pulled into current (existed before this operation; it's in `scheduledCycleNumbers`, not `state.cycles`).
- A newly-selected upcoming cycle that happens to be the one shifting (it's in `state.cycles` AND in `shiftingCycleNumbers`, so the filter removes it from the "Pausing" label).

The note's purpose is to surface the **hidden current-quota jump** — without it, the user reasons "1 current pick + 1 upcoming pick = 1/2 each", but reality is current goes 0/2 → 2/2 because the shift moves the upcoming hold into current.

> ⚠ The on-screen derivation relies on §8.3 blocking any combination that would leave a "non-shifting upcoming pick" in `state.cycles`. With current API constraints (`maxCycles = 2`) this always holds. If `maxCycles ≥ 3` ever ships, thread `newCurrentPickNumbers` through the navigation explicitly instead.

### 9.3 Shift breaks limit (UnHoldBottomSheet)
Only relevant when `scheduledUpcomingCycles` is non-empty (newly-selected upcoming cycles can't be auto-cancelled — they're caught at selection time by §8.3 instead).

```
totalCurrentHoldsAfter = currentUsed
                       + currentScheduled (from availableCycles)
                       + newCurrentSelections.size
                       + scheduledUpcomingCycles.size
```
If `> currentMax` → set `showUnHoldBottomSheet = true`, populate `conflictingUpcomingCycles`. User must un-hold those cycles via `ConfirmUnHoldFromBottomSheet` to proceed.

> Note: this OnNext formula intentionally counts `currentScheduled` separately because it includes the existing-scheduled cycles whose IDs are needed to populate the bottom sheet, and the comparison threshold is `currentMax` (not `currentRemaining`). The selection-time formula in §8.3 is different and must NOT mirror this one.

---

## 10. UnHoldBottomSheet

File: `app/.../UnHoldBottomSheet.kt`. Shown via `ModalBottomSheet` in `HoldScreen` when `state.showUnHoldBottomSheet`.

- Lists conflicting `scheduled` upcoming cycles with formatted dates.
- Title: `"Un-hold Billing Cycle X from Upcoming Annual Cycle"`.
- Buttons: **Cancel** (dismiss) / **Un-hold Now** (`ConfirmUnHoldFromBottomSheet`).
- On confirm → `cancelMultipleScheduledHolds()` cancels each `pauseId` sequentially via API, then re-fetches.

---

## 11. Annual shift mechanics (the key insight)

**Each new hold of a current-period cycle extends the current year by 1 cycle.**

Visual walkthrough — user at cycle 24, sees `[25, 26, 1, 2]`:

```
Action                   availableCycles snapshot          year length
─────────────────────────────────────────────────────────────────────
Initial                  25, 26, 1, 2                       26
Hold cycle 26            25, 26(s), 27, 1                   27
Hold cycle 27 too        25, 26(s), 27(s), 28, 1            28  ← max
```

Visually, holding a current cycle pushes the boundary forward by 1 — upcoming cycle `1` becomes current cycle `27`, upcoming cycle `2` becomes current cycle `28` (if held), etc. On the next API fetch, the cycles are renumbered (the boundary follows).

**Why this needs special handling**: if the upcoming cycle that shifts in was *already scheduled*, that scheduled hold now counts against the current period's quota. If both periods are at-limit, this can break the quota → UnHoldBottomSheet must intervene.

If the upcoming cycle is *newly being selected* in the same operation, it likewise consumes a current-period slot after submission — the §8.3 dialog catches this at selection time.

---

## 12. Verification scenarios (annual)

Format: `(currentUsed/Max, upcomingUsed/Max, availableCycles)` → action → expected. So `1/2` = 1 cycle used out of a max of 2.

| State | Action | Expected |
|---|---|---|
| `1/2, 0/2, [25, 26, 27(s), 1]` | Tap **25** | Selects. No dialog. On Next → summary, no shift note (cycle 1 shifts but isn't held). |
| `1/2, 0/2, [25, 26, 27(s), 1]` | Tap **1** | Selects. No dialog. On Next → summary, no shift note (no current pick). |
| `1/2, 0/2, [26, 27, 1, 2]` (no scheduled) | Tap **26** then **1** | 1st: ok. 2nd: dialog. |
| `1/2, 0/2, [26, 27, 1, 2]` | Tap **1** then **26** | 1st: ok. 2nd: dialog. |
| `0/2, 0/2, [25, 26, 1, 2]` | Tap **25** then **1** | Both ok (shift fits). On Next → summary with shift note for cycle 1. |
| `0/2, 0/2, [24, 25, 26, 1]` | Tap **26** then **1** (or **25**+**1**, **24**+**1**) | Both ok. On Next → summary with shift note for cycle 1. |
| `0/2, 0/2, [25, 26, 1, 2]` | Tap **25** then **2** (skipping cycle 1) | Both ok. On Next → summary, **no** shift note (cycle 1 shifts but isn't held — user picked cycle 2 which stays in upcoming). |
| `0/2, 1/2, [25, 26, 1(s), 2]` | Tap **25** | Selects. On Next → summary with shift note for cycle 1 (pre-scheduled, shifts into current). |
| `1/2, 1/2, [26, 27, 1(s), 2]` | Tap **26** | Selects. On Next → UnHoldBottomSheet for cycle 1. |
| Any | Tap an N+1th cycle where N == `pauseInfo.maxCycles` | Snackbar `"Cannot select more than N cycles"`. |
| Per-period at limit | Tap another from same period | Snackbar `"Cannot select more than X cycles"` (per-period). |
| Fortnightly | Any tap | `wouldExceedCurrentYearQuota` short-circuits to `false`. UnHoldBottomSheet never appears. |

---

## 13. Navigation

- **HoldScreen → HoldSummaryScreen**: `Screens.HoldSummaryScreen(json, isEditMode, shiftingCycleNumbers)`. `combinedCycles = selected ∪ scheduled` (preserves API order). `shiftingCycleNumbers` is JSON-encoded `List<Int>`, default `"[]"`.
- **HoldSummaryScreen → back to HoldScreen**: passes `remainingCycles` via `previousBackStackEntry.savedStateHandle["remainingCycles"]`. HoldScreen observes that key and dispatches `HoldEvent.UpdateSelectedCycles`.
- **After successful submit**: `popUpTo<HoldScreen> { inclusive = true }` to refresh.

---

## 14. Key files

| File | Purpose |
|---|---|
| `shared/.../data/model/response/ResponsePauseCycle.kt` | API response models, `CycleStatus` enum |
| `shared/.../presentation/hold/viewmodel/HoldSharedViewModel.kt` | Selection logic, shift detection, cancel-hold, navigation (KMP) |
| `shared/.../presentation/hold/state/HoldState.kt` / `HoldEvent.kt` | State and events |
| `shared/.../presentation/hold/navigation/HoldNavigation.kt` | Navigation interface for the shared VM |
| `app/.../subscription/presentation/hold/ui/screen/HoldScreen.kt` | Cycle selection UI, period sections, UnHold bottom sheet host |
| `app/.../UnHoldBottomSheet.kt` | Bottom sheet UI |
| `app/.../BillingCycleCards.kt` | Available / Scheduled / OnHold / Completed cards |
| `app/.../HoldSummaryScreen.kt` + VM/State/Event | Confirmation, reason, payment, note text, submit |
| `app/.../HoldDetailSection.kt`, `HoldSummaryCard.kt` | Summary UI parts |
| `Screens.kt` | Navigation route: `HoldSummaryScreen(json, isEditMode, shiftingCycleNumbers)` |

---

## 15. Pitfalls

1. **Don't sort `availableCycles` by `cycleNumber`** — wrap-around (`24, 25, 26, 1`) breaks ordering. Trust API order; use `splitIndex` for the period boundary.
2. **`usedCycles` already includes `scheduled`** — never add `scheduledInCurrent` on top of `currentPeriodInfo.pauseInfo.usedCycles`.
3. **Two different `pauseInfo` fields** — top-level `pauseInfo` ↔ `PauseCycleData.pPauseCycleInfo`; per-period `pauseInfo` ↔ `PeriodInfo.pPauseInfo`.
4. **Selection-time quota check vs OnNext quota check are different problems** — selection guards against bad NEW combinations; OnNext guards against existing-scheduled conflicts. Keep their formulas distinct.
5. **`upcomingCyclesCount` use `.coerceAtLeast(0)`** before `takeLast` — when all 4 cycles are upcoming, naive arithmetic can go negative.
6. **NavController in ViewModel goes stale** after Activity recreation (orientation change). For UI-triggered navigation use the composable's `LocalDashNavController`.
7. **The shifting cycle is the FIRST upcoming cycle, not the user's upcoming pick.** Each new current-period hold pulls the *next* upcoming cycle (in API order) into current — not whichever upcoming cycle the user happened to select. The shift note only appears when that physically-shifting cycle is itself a hold (pre-scheduled or part of the user's selection). Don't confuse "user picked an upcoming cycle" with "an upcoming cycle is shifting" — the former drives quota math (§8.3), the latter drives the shift note (§9.2).

---

## 16. Cancel membership while a hold is scheduled

Cancelling the membership and cancelling a scheduled hold are separate operations, but they intersect at `CurrentPlanScreen`. When the user taps **Cancel Membership** while a hold is scheduled, the cancel flow has to decide whether to take the membership down *now* or *only after the hold finishes*.

### 16.1 Detection

A hold is considered "scheduled" for the purposes of this flow when `UserCurrentSubscriptionData.pPauseStartDate` (the top-level `pauseStartDate` on `/user/subscription`) is non-empty. We don't read `pCurrentPause.pStatus` — the top-level date is the same signal `CurrentPlanContent` already uses for its `isOnHold` rendering, and we keep one source of truth for hold presence.

### 16.2 Bottom sheet → choice dialog → confirmation

Three-stage UI:

1. **`CancelSubscriptionBottomSheet`** — two buttons: outlined **Continue** and filled **Keep Membership**. (The earlier three-button variant — with a duplicate "Continue to Cancel" — was a draft artefact and is gone.)
   - **Continue** → `CurrentPlanEvent.ContinueFromCancelBottomSheet`.
   - **Keep Membership** → `DismissCancelBottomSheet`.

2. **Branch in `CurrentPlanSharedViewModel`** on receiving `ContinueFromCancelBottomSheet`:
   - `pPauseStartDate.isNotEmpty()` → close bottom sheet, set `showHoldCancelChoiceDialog = true`.
   - Otherwise → close bottom sheet, set `cancelScheduledHoldsChoice = false`, set `cancelContinue = true` (jumps the screen into its in-place cancel-confirmation mode rendered by `CancelPauseContent`).

3. **`HoldCancelChoiceDialog`** (reuses `CancelBookingDialog` — same widget as `HoldScreen`'s `showCancelDialog` / `showActiveBookingDialog`):
   - Title: *"Your membership is on hold"*.
   - Message: *"Do you want to cancel immediately or after your hold ends?"*.
   - **Cancel Immediately** (filled, destructive) → `ConfirmHoldCancelChoice(true)`.
   - **After Hold Ends** (outlined) → `ConfirmHoldCancelChoice(false)`.
   - `onDismissRequest` is a no-op — back/scrim taps don't dismiss; the user must make a choice. (Same behaviour as the other `CancelBookingDialog` usages in `HoldScreen`.)

`ConfirmHoldCancelChoice(immediate)` stores the choice in `CurrentPlanState.cancelScheduledHoldsChoice`, hides the dialog, and sets `cancelContinue = true` to transition into the confirmation mode.

### 16.3 Final API call

When the user taps **End Membership** on the confirmation screen, the resulting `CurrentPlanEvent.CancelPlan` event in `CurrentPlanSharedViewModel.cancelSubscription()` reads the stored choice:

```kotlin
val request = RequestCancelSubscription(
    pCancelScheduledHolds = _state.value.cancelScheduledHoldsChoice
)
repository.cancelSubscription(tokenProvider(), request)
```

POST `subscription/cancel` body: `{ "cancelScheduledHolds": true | false }`.

- `true` only when the user explicitly picked "Cancel Immediately" in the hold-choice dialog.
- `false` for the "After Hold Ends" branch and for the no-hold branch (where the dialog never opens).

### 16.4 Touched files

| File | What changed |
|---|---|
| `shared/.../data/model/request/RequestCancelSubscription.kt` | New DTO carrying `cancelScheduledHolds`. |
| `shared/.../data/remote/CurrentPlanApi.kt` / `CurrentPlanApiImpl.kt` | `cancelSubscription` now takes `request: RequestCancelSubscription` and forwards it to `callSharedApi`. |
| `shared/.../domain/repository/CurrentPlanRepository.kt` / `data/repository/CurrentPlanRepositoryImpl.kt` | Same signature extension end-to-end. |
| `shared/.../presentation/currentplan/state/CurrentPlanState.kt` | Added `showHoldCancelChoiceDialog`, `cancelScheduledHoldsChoice`. |
| `shared/.../presentation/currentplan/state/CurrentPlanEvent.kt` | Added `ContinueFromCancelBottomSheet`, `DismissHoldCancelChoiceDialog`, `ConfirmHoldCancelChoice(cancelImmediately)`. |
| `shared/.../presentation/currentplan/viewmodel/CurrentPlanSharedViewModel.kt` | Branch on `pPauseStartDate.isNotEmpty()` in `ContinueFromCancelBottomSheet`; `cancelSubscription()` now reads `cancelScheduledHoldsChoice` from state. |
| `app/.../currentplan/ui/component/CancelSubscriptionBottomSheet.kt` | Trimmed to two buttons; outlined "Continue" + filled "Keep Membership". |
| `app/.../currentplan/ui/screen/CurrentPlanScreen.kt` | Bottom-sheet `onConfirm` dispatches `ContinueFromCancelBottomSheet`; renders `CancelBookingDialog` behind `showHoldCancelChoiceDialog`. |

### 16.5 Pitfalls specific to this flow

1. **Don't auto-derive the flag from `pPauseStartDate` at the API call site.** The earlier draft did exactly that, which meant "user has a scheduled hold" implied "tear it down on cancel" — removing the user's say. Always go through `ConfirmHoldCancelChoice` so the value in state reflects an explicit choice.
2. **The dialog has no implicit dismiss.** `CancelBookingDialog` ignores `onDismissRequest`; if you swap it for an `AlertDialog` that *does* dismiss on scrim tap, also wire `DismissHoldCancelChoiceDialog` to reset `showHoldCancelChoiceDialog`.
3. **State is reused between attempts.** If the user opens the bottom sheet, picks "Cancel Immediately", then backs out (`CancelContinue(false)` from the in-screen back button) and tries again, `cancelScheduledHoldsChoice` is still `true` from last time. The hold-choice dialog will reset it the moment the user picks again, but if the no-hold branch fires next (e.g. the hold was cancelled between attempts) the stale `true` survives. Reset it to `false` in the no-hold branch (already done in `ContinueFromCancelBottomSheet`'s else arm).
4. **`UserCurrentSubscriptionData` doesn't carry `pauseEndDate`.** The API response has both `pauseStartDate` and `pauseEndDate`, but only the start date is mapped on the top-level model (the end date lives on the nested `pCurrentPause`). For the hold-presence check that's fine — start-date emptiness is sufficient — but be aware if you later need a range.

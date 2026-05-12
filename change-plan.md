# Change Plan (Subscription) Feature

End-to-end reference for the **buy / change subscription** flow, including the family member-selection step. Self-contained so it can be pasted into a fresh Claude session or handed to a new developer.

---

## 1. What the feature does

A user can buy a new subscription or change their current one. For non-family plans the flow is a single tap → checkout. For the **family** plan it routes through a dedicated `MemberSelectionScreen` where the user picks how many members the plan covers (2/3/4) and supplies an email per member (the account holder is always prefilled).

```
SubscriptionListScreen
  ├─ non-family → BuySubscription event → checkout API → BuySubscriptionScreen (Stripe webview)
  ├─ family     → MemberSelectionScreen → result back → BuySubscription event → checkout API → BuySubscriptionScreen
  └─ change     → UpgradeSummaryScreen
```

Triggered from two places:
- **Buy flow** — from `SESSION_SCREEN` or `CURRENT_PLAN_SCREEN`. Title shows "Choose your Membership". Bottom button kicks off checkout (or routes through MemberSelection).
- **Change-plan flow** — title shows "Change Plan". Bottom button always routes to `UpgradeSummaryScreen` regardless of plan type.

---

## 2. Plan types and IDs

Constants in `core/Constants.kt`:

```
SUBSCRIPTION_STANDARD = "standard"
SUBSCRIPTION_PREMIUM  = "premium"
SUBSCRIPTION_OFF_PEAK = "offpeak"
SUBSCRIPTION_NIGHT_OWL= "nightowl"
SUBSCRIPTION_FAMILY   = "family"
```

Only `SUBSCRIPTION_FAMILY` triggers the member-selection detour. All others go straight to checkout.

Billing cycles: `SUBSCRIPTION_BILLING_FORTNIGHTLY = "fortnightly"`, `SUBSCRIPTION_BILLING_ANNUAL = "annual"`. Tab indices in `SubscriptionListScreen`: `0 = fortnightly`, `1 = annual`.

---

## 3. SubscriptionListScreen

File: `app/.../subscription/presentation/subscriptionlist/ui/screen/SubscriptionListScreen.kt`.

Responsibilities:
- Render Annual/Fortnightly tabs and the list of plans with a "Current Plan" / "Select Plan" split.
- Track selection (`selectedSubscriptionId`, `selectedSubscriptionName`, `selectedBillingCycle`).
- Bottom button:
  - **Buy + family** → `navigate(MemberSelectionScreen(...))`.
  - **Buy + non-family** → `onEvent(SubscriptionEvent.BuySubscription)`.
  - **Change** → `navigate(UpgradeSummaryScreen(...))`.
- Observe member-count back result and dispatch `UpdateFamilyCount(count)` to kick off checkout.

### Family back-result wiring

Member count is returned via the SubscriptionListScreen's own `savedStateHandle`. To avoid the well-known issue where `currentBackStackEntry` points to the *foreground* destination during transitions, the screen captures its own entry once:

```kotlin
val subscriptionBackStackEntry = remember(navSubscription) {
    runCatching { navSubscription.getBackStackEntry<Screens.Subscription>() }.getOrNull()
}

LaunchedEffect(subscriptionBackStackEntry) {
    val handle = subscriptionBackStackEntry?.savedStateHandle ?: return@LaunchedEffect
    handle.getStateFlow<Int?>(MEMBER_SELECTION_RESULT_KEY, null).collect { count ->
        if (count != null && count > 0) {
            handle.set<Int?>(MEMBER_SELECTION_RESULT_KEY, null)   // consume once
            viewModel.onEvent(SubscriptionEvent.UpdateFamilyCount(count))
        }
    }
}
```

⚠ **Don't use `navController.currentBackStackEntry`** here. During a forward navigation the current entry switches to `MemberSelectionScreen`, so the flow temporarily binds to the wrong handle and misses the write. The `getBackStackEntry<Route>()` form is stable.

---

## 4. SubscriptionViewModel

File: `app/.../subscriptionlist/viewmodel/SubscriptionViewModel.kt`.

### State (`SubscriptionState`)

```kotlin
data class SubscriptionState(
    val isInitLoading: Boolean = false,
    val loading: Boolean = false,
    val showFamilyBottomSheet: Boolean = false,           // legacy bottom sheet, no longer triggered for buy
    val selectedTabIndex: Int = 1,
    val expandedIndex: Int = -1,
    val screenTitle: String = "",                         // BUY_SUBSCRIPTION | CHANGE_PLAN
    val tabItems: List<String> = listOf(SUBSCRIPTION_TAB_WEEKLY, SUBSCRIPTION_TAB_ANNUAL),
    val commonFeatures: List<String> = listOf(),
    val subscriptionPlans: List<SubscriptionPlan> = listOf(),
    val currentPlan: SubscriptionPlan? = null,
    val otherPlans: List<SubscriptionPlan> = listOf(),
    val selectedBillingCycle: String = SUBSCRIPTION_BILLING_FORTNIGHTLY,
    val selectedMemberCount: Int = 0,
    val maxMemberRange: IntRange = 1..4,                  // computed from API: 2..pTotalMembers, else 0..0
    val selectedSubscriptionId: String = "",
    val selectedSubscriptionName: String = "",
    val checkOutSubscriptionData: CheckOutSubscriptionData = CheckOutSubscriptionData(),
    val unAuthorized: Boolean = false
)
```

### Title resolution

```kotlin
screenTitle = when (route.backScreen) {
    SESSION_SCREEN, CURRENT_PLAN_SCREEN -> BUY_SUBSCRIPTION
    else -> CHANGE_PLAN
}
```

### `maxMemberRange`

API returns `pTotalMembers` (max members the family plan supports). VM stores:
```kotlin
maxMemberRange = if (data.pTotalMembers > 2) 2..data.pTotalMembers else 0..0
```
This range drives the tabs in MemberSelectionScreen (initial 2, max from API).

### Events

`SelectSubscription`, `ChangeTab`, `ToggleExpanded`, `BuySubscription`, `FamilyBottomSheet`, `UpdateFamilyCount`.

`UpdateFamilyCount(count)` updates `selectedMemberCount` and immediately re-dispatches `BuySubscription`, hitting the same checkout endpoint as non-family.

### Checkout

```kotlin
val request = RequestCheckOutSubscription(
    pSubscriptionCode = selectedSubscriptionId,
    pBillingCycle    = selectedBillingCycle,
    pTotalMembers    = selectedMemberCount,        // 0 for non-family, 2..N for family
    pUserCategory    = "regular"
)
```

On success: nav to `BuySubscriptionScreen(checkOutSubscriptionData = json)` (Stripe webview).

⚠ The current API only takes `pTotalMembers`. The per-member emails collected by MemberSelectionScreen are **not** sent over the wire today — they're collected in the screen's state for UX completeness and future API extension.

---

## 5. MemberSelectionScreen

File: `app/.../subscription/presentation/memberselection/ui/screen/MemberSelectionScreen.kt`.

### Structure

```
Scaffold
├── topBar:    ThemeBackToolBar(title = "Total Family Members")
├── bottomBar: BottomBarThemeButton("Continue", enabled = members.all { isNotBlank() })
└── content:   Column { MemberCountTabs · LazyColumn(MemberRow per member) }
```

### Tabs

`MemberCountTabs` renders chip-style buttons for each value in `state.tabOptions` (default `[2, 3, 4]`, derived from `maxMemberCount` route arg). Selected chip is `colorBlue600D` filled with white text.

Tapping a chip → `OnSelectingCountTab(count)`.

### Rows

`MemberRow(label, email, enabled, onValueChange)`:
- Index 0 — label "Account holder", `enabled = false`, prefilled with the current user's email. Read-only.
- Index 1..N — label "Member k+1", `enabled = true`, placeholder "Enter email", `KeyboardType.Email`.

All rows use `ThemeTextField` with the `ic_mail` leading icon for visual consistency.

### Continue

`OnContinue` → `navController.previousBackStackEntry.savedStateHandle.set(MEMBER_SELECTION_RESULT_KEY, memberCount)` then `navigateUp()`.

The Continue button is gated by `members.all { it.isNotBlank() }` so the user can't proceed with empty email fields.

---

## 6. MemberSelection state and events

File: `app/.../subscription/presentation/memberselection/state/`.

### `MemberSelectionState`

```kotlin
data class MemberSelectionState(
    val tabOptions: List<Int> = listOf(2, 3, 4),
    val memberCount: Int = 2,
    val ownerEmail: String = "",
    val members: List<String> = listOf("", "")    // size always == memberCount; index 0 is owner
)
```

`tabOptions` is computed from `route.maxMemberCount`: `(2..maxMemberCount).toList()` (coerced to at least `[2]`).

### `MemberSelectionEvent`

```kotlin
sealed class MemberSelectionEvent {
    data class OnSelectingCountTab(val memberCount: Int) : MemberSelectionEvent()
    data class OnEnteringEmail(val memberSLNo: Int, val email: String) : MemberSelectionEvent()
    data object OnContinue : MemberSelectionEvent()
}
```

---

## 7. MemberSelectionViewModel

File: `app/.../subscription/presentation/memberselection/viewmodel/MemberSelectionViewModel.kt`.

```kotlin
const val MEMBER_SELECTION_RESULT_KEY = "member_selection_count"

@HiltViewModel
class MemberSelectionViewModel @Inject constructor(
    savedStateHandle: SavedStateHandle,
    private val preferenceFile: PreferenceFile
) : ViewModel()
```

### Initialization order

1. Read route args via `savedStateHandle.toRoute<Screens.MemberSelectionScreen>()`.
2. Seed `_state` synchronously with `tabOptions`, `memberCount = initialMemberCount`, and a list-of-empties of size `memberCount`.
3. In an `init { viewModelScope.launch { ... } }` block: read `preferenceFile.currentUser.first()?.pPersonalInfo?.pEmail`, then update state to set `ownerEmail` and replace `members[0]` with that email (preserving any other entries).

⚠ The owner email comes from `PreferenceFile.currentUser` — the cached `UserProfile` written after auth. If the app is launched without that cache populated (rare), index 0 will be blank and Continue stays disabled until the user types something. Don't navigate here on missing email; just let the user fix it.

### Resizing on tab change

```kotlin
private fun updateMemberCount(memberCount: Int) {
    _state.update { current ->
        val resized = List(memberCount) { index ->
            when {
                index == 0 -> current.ownerEmail                  // always re-pin the owner
                index < current.members.size -> current.members[index]   // keep existing entries
                else -> ""                                        // new slot is empty
            }
        }
        current.copy(memberCount = memberCount, members = resized)
    }
}
```

Going 4 → 2 truncates extras; going 2 → 4 extends with empty strings. The owner row is rebuilt every time so it can never be stomped by a stale value.

### Email update

```kotlin
private fun updateMemberEmail(index: Int, email: String) {
    if (index == 0) return                                        // owner row is read-only
    _state.update { current ->
        if (index !in current.members.indices) return@update current
        val updated = current.members.toMutableList().apply { this[index] = email }
        current.copy(members = updated)
    }
}
```

### Continue

```kotlin
private fun finishSelection() {
    val controller = navController ?: return
    controller.previousBackStackEntry
        ?.savedStateHandle
        ?.set(MEMBER_SELECTION_RESULT_KEY, _state.value.memberCount)
    controller.navigateUp()
}
```

---

## 8. Navigation

### Route

`Screens.MemberSelectionScreen(subscriptionCode, billingCycle, initialMemberCount, maxMemberCount)` (in `feature/auth/nav/Screens.kt`).

`subscriptionCode` and `billingCycle` are passed for future use — the current implementation only needs the count, but threading them keeps the screen self-contained if/when the API gains email support.

### NavHost registration

In `feature/auth/nav/Navigation.kt`:

```kotlin
composable<Screens.MemberSelectionScreen>(
    enterTransition = NavigationAnimations.slideRightEnter,
    exitTransition = NavigationAnimations.slideRightExit,
    popEnterTransition = NavigationAnimations.slideLeftEnter,
    popExitTransition = NavigationAnimations.slideLeftExit
) {
    SetStatusBarAppearance(darkIcons = true)
    MemberSelectionScreen()
}
```

### Forward navigation (from SubscriptionListScreen)

```kotlin
if (subscriptionState.selectedSubscriptionId == SUBSCRIPTION_FAMILY) {
    navSubscription.navigate(
        Screens.MemberSelectionScreen(
            subscriptionCode  = subscriptionState.selectedSubscriptionId,
            billingCycle      = subscriptionState.selectedBillingCycle,
            initialMemberCount = subscriptionState.maxMemberRange.first.coerceAtLeast(2),
            maxMemberCount     = subscriptionState.maxMemberRange.last.coerceAtLeast(2)
        )
    )
} else {
    viewModel.onEvent(SubscriptionEvent.BuySubscription)
}
```

### Back result

`MEMBER_SELECTION_RESULT_KEY = "member_selection_count"` (defined in `MemberSelectionViewModel.kt`, imported by `SubscriptionListScreen`). Value type `Int?`. Always cleared after consumption to prevent re-firing on re-entry.

---

## 9. Key files

| File | Purpose |
|---|---|
| `Screens.kt` | Routes: `Subscription(backScreen)`, `MemberSelectionScreen(...)`, `BuySubscriptionScreen(...)`, `UpgradeSummaryScreen(...)` |
| `Navigation.kt` | NavHost composable registrations |
| `subscriptionlist/ui/screen/SubscriptionListScreen.kt` | Plan list + tabs + family routing + back-result observer |
| `subscriptionlist/viewmodel/SubscriptionViewModel.kt` | Plan fetch, selection, checkout, family count handoff |
| `subscriptionlist/state/SubscriptionState.kt` / `SubscriptionEvent.kt` | List screen state and events |
| `subscriptionlist/ui/component/FamilyCountPicker.kt` | Legacy bottom-sheet picker (still wired but no longer triggered for buy flow) |
| `memberselection/ui/screen/MemberSelectionScreen.kt` | Tabs (2/3/4), prefilled owner row, dynamic email rows, Continue |
| `memberselection/viewmodel/MemberSelectionViewModel.kt` | Owner-email load, list resize, result handoff |
| `memberselection/state/MemberSelectionState.kt` / `MemberSelectionEvent.kt` | Member-selection state and events |
| `core/Constants.kt` | `SUBSCRIPTION_FAMILY`, billing cycle / tab strings, screen titles |
| `core/preference/PreferenceFile.kt` | `currentUser: Flow<UserProfile?>` — source of the prefilled email |

---

## 10. Pitfalls

1. **Don't use `navController.currentBackStackEntry` to observe a back-stack result during forward navigation** — during the transition it points at the destination, not the screen waiting for the result. Capture the screen's own entry via `getBackStackEntry<Screens.Subscription>()` and observe *that* `savedStateHandle`.
2. **Always re-pin index 0 to `ownerEmail` when resizing** the members list. If you only copy what's there, a stale empty string can survive a 4→2→4 toggle and silently disable Continue.
3. **Consume the back-result key** by setting it back to `null` after handling. `getStateFlow` re-emits the saved value on every recomposition — without consumption the user gets re-checked-out on every config change.
4. **API only takes `pTotalMembers` today.** The collected emails are UI-only; don't assume the backend has them. If/when the API extends, the emails are already in `MemberSelectionState.members`, so wiring is a matter of changing the result key (or returning a list) and the request DTO — no new collection logic needed.
5. **`maxMemberRange` is `0..0` when the API reports `pTotalMembers <= 2`.** That's a degenerate state for the family flow — don't navigate to MemberSelection if the range is empty; the call site coerces with `.coerceAtLeast(2)` so the screen always has at least the `[2]` tab to render, but this means a family plan with <= 2 max members can still hit checkout with `selectedMemberCount = 2`. Decide intentionally whether to surface that case as an error or silently allow it.
6. **`preferenceFile.currentUser.first()` blocks on first emission.** It's wrapped in a coroutine in `init`, so it doesn't block the main thread, but the screen briefly renders with `ownerEmail = ""` (placeholder field) before it resolves. Don't add a loading screen for this — the field updates fast enough that a spinner introduces flicker.
7. **The legacy `FamilyCountPicker` bottom sheet is still wired in `SubscriptionListScreen`** behind `state.showFamilyBottomSheet`. No event currently sets that flag for the buy flow, so it's dead code on this path. Leave it for now (it may be reused for change-plan family flows) but don't re-introduce a path that toggles it for buy without removing the navigation to `MemberSelectionScreen`.

---

## 11. Plan-change business rules

This section captures the agreed pricing and behavior model for **changing** an existing plan. It supersedes any Stripe-proration assumptions in earlier code.

### 11.1 Background

Stripe's built-in proration created an exploitable loophole: a member could move Standard → Premium on day 13 of the cycle, pay ~$7.15, and immediately receive all extra Premium slots. The fix is to **drop Stripe proration on plan change** and replace it with a flat charge plus an explicit user choice between *change now* and *change at next cycle*.

### 11.2 Plan reference

| Plan       | Fortnightly | Slots / fortnight | Access window                                        |
|------------|-------------|-------------------|------------------------------------------------------|
| Premium    | $200.00     | 7                 | Full 24/7                                            |
| Standard   | $99.90      | 3                 | Full 24/7                                            |
| Family     | $99.90      | 3                 | Full 24/7 (add-ons billed at $10/member/fortnight)   |
| Off Peak   | —           | Unlimited (in window) | 9am–3pm Mon–Fri & 11pm–6am                       |
| Night Owl  | —           | Unlimited (in window) | 11pm–6am                                         |

Only **Standard → Premium** and **Night Owl → Off Peak** can take effect immediately. Every other change activates at the next billing cycle.

### 11.3 Standard → Premium: the two-option model

| Option | Charge today | Slots                                | Activation       | Next-cycle billing |
|--------|--------------|--------------------------------------|------------------|--------------------|
| A — Change Now            | **Flat $100.10** (not prorated) | `quota += 4` (carry-over preserved) | Immediate        | $200.00 fortnightly |
| B — Change at Next Cycle  | $0           | Unchanged this cycle; full 7 from day 1 next cycle | Next billing date | $200.00 fortnightly |

The $100.10 figure is intentionally fixed — it is **not** day-dependent and **not** prorated.

### 11.4 Slot logic (Option A only)

```
new_quota = existing_quota + 4
```

- Carry-over slots from prior cycles are **not** forfeited; +4 is added on top of whatever quota the member currently has.
- Applies only to the current cycle. Next cycle starts at 7 (Premium baseline).

### 11.5 Edge cases (Standard → Premium)

| #     | Scenario                              | Behaviour                                                                                                |
|-------|---------------------------------------|----------------------------------------------------------------------------------------------------------|
| EC-01 | Next billing within **24 hours**       | Hide Option A entirely. Show Option B only. Driven by exact billing **timestamp**, not calendar day.     |
| EC-02 | All 3 current slots used               | Option A still valid. +4 added → 4 usable slots remaining.                                               |
| EC-03 | Member has carry-over slots            | Carry-over preserved; +4 added on top.                                                                   |
| EC-04 | Member is on Hold                      | Charge deferred until Hold ends at next cycle start.                                                     |
| EC-05 | A pending plan change is queued        | Cancel the queued change first, then apply the new one.                                                  |
| EC-06 | Payment fails                          | Abort. No slots added. Standard stays. Show retry prompt.                                                |
| EC-07 | Member changes then cancels Premium    | $100.10 is non-refundable. 2-week notice on Premium pricing applies.                                     |

---

## 12. Complete plan-change matrix

`Now` = takes effect immediately. `Next` = takes effect at the next billing cycle.

| From      | To        | When  | Rules                                                                                                                       |
|-----------|-----------|-------|-----------------------------------------------------------------------------------------------------------------------------|
| Standard  | Premium   | Now/Next | Flat $100.10. +4 slots now (Option A) or full 7 next cycle (Option B). See §11.                                          |
| Standard  | Family    | Next  | No base-plan charge difference. $10 per added member from next cycle. Each new member needs induction + cycle start.        |
| Standard  | Off Peak  | Next  | No charge. Advance bookings outside Off Peak hours beyond cycle end are cancelled.                                          |
| Standard  | Night Owl | Next  | No charge. Advance bookings outside Night Owl hours beyond cycle end are cancelled.                                         |
| Premium   | Standard  | Next  | No charge. Standard ($99.90, 3 slots) activates next billing date.                                                          |
| Premium   | Family    | Next  | No base-plan charge difference. $10 per added member from next cycle. Each new member needs induction + cycle start.        |
| Premium   | Off Peak  | Next  | No charge. Advance bookings outside Off Peak hours beyond cycle end are cancelled.                                          |
| Premium   | Night Owl | Next  | No charge. Advance bookings outside Night Owl hours beyond cycle end are cancelled.                                         |
| Family    | Premium   | Next  | Primary picks one playing member; rest become non-playing. See §13.1.                                                       |
| Family    | Standard  | Next  | Primary picks one playing member; rest become non-playing. See §13.1.                                                       |
| Family    | Off Peak  | Next  | Primary picks one playing member; rest become non-playing. See §13.1.                                                       |
| Family    | Night Owl | Next  | Primary picks one playing member; rest become non-playing. See §13.1.                                                       |
| Family    | Family (add member) | Next | $10 per new member from next cycle. New member needs induction + cycle start. See §13.2.                          |
| Off Peak  | Standard  | Next  | No charge. Advance bookings beyond cycle end cancelled.                                                                     |
| Off Peak  | Premium   | Next  | No charge. Advance bookings beyond cycle end cancelled.                                                                     |
| Off Peak  | Night Owl | Next  | No charge. Advance bookings outside Night Owl hours beyond cycle end cancelled.                                             |
| Off Peak  | Family    | Next  | No charge. Advance bookings beyond cycle end cancelled. New members need induction + cycle start.                           |
| Night Owl | Standard  | Next  | No charge. Advance bookings beyond cycle end cancelled.                                                                     |
| Night Owl | Premium   | Next  | No charge. Advance bookings beyond cycle end cancelled.                                                                     |
| Night Owl | Off Peak  | **Now** | Charge = (Off Peak − Night Owl) price difference. Off Peak access window starts immediately. **Only other immediate change.** |
| Night Owl | Family    | Next  | No charge. Advance bookings beyond cycle end cancelled. New members need induction + cycle start.                           |

---

## 13. Family-plan change rules

### 13.1 Family → individual (Premium / Standard / Off Peak / Night Owl)

Three-step model, all activating at next cycle:

1. **Select playing member.** Primary chooses *exactly one* family member (any age — primary themselves, an adult, or a junior) to continue on the new plan.
2. **Cycle continues.** Family billing and full access continue for everyone until cycle end.
3. **At next cycle:**
    - Selected member moves to the new plan from day 1. Carry-over slots are preserved and transferred to that member.
    - All other members are flagged **non-playing** — lane access revoked, but **read-only** access to data, stats, and videos is retained.

### 13.2 Adding family members

Applies to **Standard → Family**, **Premium → Family**, and **Family → Family (add member)**.

A new family member must satisfy **both** conditions before they can play:

1. New billing cycle has started (so the $10 charge is active).
2. Induction is completed and marked done by staff.

| Scenario                                | Result                                                          |
|-----------------------------------------|-----------------------------------------------------------------|
| Induction done before cycle starts      | Member must still wait for cycle start.                         |
| Cycle started but induction not done    | Member cannot play until induction completes.                   |
| Both conditions met                     | Member is activated as a full family member.                    |

Additional rules:
- $10/member/fortnight added to billing from next cycle.
- Primary member books the induction.
- No time limit on completing induction — it can be scheduled anytime.
- Until both conditions are met, the new member can only join sessions as a **guest at $30/slot**. This guard prevents the family plan from being used as a cheap guest pass.

---

## 14. Per-scenario UI flow notes

20 scenarios were specified. They collapse into a small number of templates:

| Template                    | Scenarios                                   | Step-1 contents                                                | Charge              | Activation        |
|-----------------------------|---------------------------------------------|----------------------------------------------------------------|---------------------|-------------------|
| **Two-option (S→P)**        | 1                                           | Plan comparison + Option A / Option B selector                 | $100.10 (A) or $0   | Now (A) / Next (B) |
| **Immediate diff (NO→OP)**  | 11                                          | Plan comparison + access-window highlight                      | Off Peak − Night Owl | Now              |
| **Next-cycle, no charge**   | 2, 3, 4, 5, 12, 14, 15, 16, 17, 18          | Plan comparison + "advance bookings beyond cycle end will be cancelled" notice (when access window narrows) | $0 | Next |
| **Next-cycle Family pivot** | 6, 7, 8, 9                                  | Comparison → **playing-member picker** → confirmation listing members losing lane access | $0 | Next |
| **Add-to-family**           | 9b, 10, 13, 19, 20                          | Comparison → add-member form + induction booking → confirmation explaining two-condition rule | $0 today; $10/member next cycle | Member-level: cycle start AND induction |

Step-4 (success/failure messaging) is templated:
- **Immediate path**: success → "You're now on [plan]." / failure → "Payment failed. Your plan has not changed." + retry.
- **Next-cycle path**: confirmation only → "Plan change scheduled. [Plan] starts on [date]."
- **Family-pivot path**: confirmation lists the selected playing member and the members who become read-only on the cycle-end date.

For EC-04 (member on Hold), every template should surface a banner: *"Your plan change will activate when your hold ends on [date]"* — exact UX choice is OQ-02.

---

## 15. Open UI questions

| #     | Question                                                                                                                                                                                          |
|-------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| OQ-01 | EC-01 (within 24h of next billing): show only Option B with an explanatory message, or show Option A greyed out with a tooltip?                                                                   |
| OQ-02 | EC-04 (Hold): show a persistent banner *"Your plan change will activate when your hold ends on [date]"*?                                                                                           |
| OQ-03 | Off Peak / Night Owl changes: notify the member of cancelled advance bookings **before** confirmation, or **after**?                                                                              |
| OQ-04 | Standard/Premium → Family and Family → Family (add): where does the primary add new members and book inductions — inside the Change Plan flow, or as a separate step after the change is confirmed? |

---

## 16. Implementation gap analysis

How the spec above lines up with the code that exists today:

### Already scaffolded
- `UpgradeSummaryState` carries `upgradeImmediately: Boolean`, `priceToPay: Double` (currently defaulted to `5.0` — placeholder), `paymentSummaryDate: PaymentSummaryData`, `isChanged: Boolean`, and `paymentInProgress` / `paymentComplete`. The **two-option model from §11.3 is partially scaffolded** — `ToggleUpgradeImmediately(checked)` event in `UpgradeSummaryEvents.kt` already maps to Option A vs Option B.
- Routing from `SubscriptionListScreen` to `UpgradeSummaryScreen` for the change flow is already in place (§3, change branch of the bottom button).
- `MemberSelectionScreen` (buy-family member-emails, §5–7) is unrelated to the change-plan member picker described in §13.1; the latter is a **different screen** — it picks one *playing* member from existing family members, not new emails.

### Wiring still required
- Replace the `priceToPay = 5.0` placeholder with the real $100.10 flat charge for Standard → Premium (Option A only). Other immediate change (Night Owl → Off Peak) needs a different price — the (Off Peak − Night Owl) difference, which the API must supply.
- Hide / disable Option A when the next billing timestamp is within 24h (EC-01, OQ-01). The 24h check must use the server timestamp, not the client clock.
- Server-side concept of a **scheduled / queued plan change** for Option B and every next-cycle scenario. Client must:
  - Show a "scheduled — activates on [date]" state on the dashboard / current-plan screen.
  - Honor EC-05: cancel any queued change before applying a new one (likely a confirmation prompt).
- New screen for §13.1 **playing-member picker** — distinct from `MemberSelectionScreen`. It reads existing family members from the API rather than collecting emails, and submits a single selected memberId.
- §13.2 **add-member + induction** flow — the existing `MemberSelectionScreen` only collects emails (no induction booking). For add-to-family changes, the screen needs a new mode (or a separate screen) that integrates induction booking and surfaces the two-condition activation rule.
- Slot logic (§11.4): on Option A success, the local quota state used by the dashboard must be incremented by +4 *without* resetting carry-over. This crosses into the session/quota module — confirm whether the source-of-truth refresh after checkout already preserves carry-over.
- Failure handling (EC-06): rollback must be atomic. Client must not optimistically flip plan or quota until the server acknowledges payment + state update.
- Hold integration (EC-04): the `UpgradeSummaryViewModel` needs to query Hold state (see [holdfeature.md](holdfeature.md)) and gate the immediate-change options accordingly. `SubmitHoldRequest` event already exists in `UpgradeSummaryEvents.kt` — verify whether it's already the pathway for EC-04 or whether a new event is needed.
- `UpgradeSummaryScreen` currently models a single "upgrade immediately" toggle. The full matrix (§12) implies it must branch by `(fromPlan, toPlan)` to pick the right template (§14): two-option, immediate-diff, next-cycle-no-charge, family-pivot, or add-to-family. A `changeMode: ChangeMode` enum on the state would make this explicit.

### Backend/API expectations not yet visible in code
- Endpoint must return next billing **timestamp** (not just date) for EC-01.
- Endpoint must accept a "scheduled change" intent distinct from immediate checkout. Today `RequestCheckOutSubscription` (§4) is checkout-only; an analog like `RequestScheduleSubscriptionChange` is implied.
- For §13.1, the request must carry the selected `playingMemberId`; for §13.2, a list of `(memberDetails, inductionBookingId)`. The current `pTotalMembers`-only payload is insufficient for change-plan flows.
- Response must surface advance-booking cancellation counts so the UI can render the messaging promised in scenarios 2, 16, 18, etc.

---

## 17. Outstanding gaps (verified against current code)

This section reflects the actual state of the branch as of the latest changes — what is now wired up and what is still missing. It supersedes the older "wiring still required" notes in §16 where they conflict.

### Already wired
- **`ChangeMode` enum drives all four templates.** `UpgradeSummaryState.changeMode` (`TwoOptionSToP`, `ScheduledSToP`, `ImmediateNoToOp`, `ScheduledOther`) is computed in `UpgradeSummaryViewModel.init` from `(currentPlanId, newPlanId, within24h)`. The legacy "+4 slots" `UserDecisionCard` fall-through has been removed; every change pair now renders a correct template.
- **Standard → Premium two-option (>24h).** `ChangeMode.TwoOptionSToP` → `StandardToPremiumOptions` (two stacked `UserDecisionCard`s); default `upgradeImmediately = true`; bottom-bar price chip visible only for Option A.
- **Standard → Premium within 24h.** `ChangeMode.ScheduledSToP` → bare formatted next-billing date (parsed from `currentPeriodEnd`).
- **Night Owl → Off Peak — immediate.** `ChangeMode.ImmediateNoToOp` → read-only info card *"Off Peak access starts immediately…"*; default `upgradeImmediately = true`; bottom-bar price chip always visible (chargeable difference).
- **Other change pairs — scheduled.** `ChangeMode.ScheduledOther` → read-only *"Plan change activates from your next billing cycle."*; no toggle; no price chip.
- **Pending-change popup (EC-05).** `showPendingChangeDialog` flag derived from `pPendingChanges.pMessage`; `CommonAlertBox` with **Replace it** / **Cancel** wired in `UpgradeSummaryScreen`. **Replace it** dispatches `DismissPendingChangeDialog`; **Cancel** does `navigateUp()`.
- **Joining-Family member onboarding routing.** `SubscriptionListScreen` always detours through `MemberSelectionScreen` when the new plan is Family, regardless of buy/change. `MemberSelectionViewModel.finishSelection()` branches on `route.isChangePlan` to navigate to `UpgradeSummaryScreen`.
- **Name + email per family member.** `FamilyMember(name, email)` model; `OnEnteringName` and `OnEnteringEmail` events; `MemberRow` shows two text fields with name required and email placeholder *"Enter email (optional)"*; Continue gated on `members.all { it.name.isNotBlank() }`.
- **Family-pricing tiers in member-selection.** `FamilyPricing` and `FamilyPricingTier` models added to `ResponseSubscriptionList`. `MemberSelectionViewModel` now also depends on `SubscriptionRepository` and pulls `pFamilyPricing`, filtered by `route.billingCycle`. `MemberCountChip` shows `$<subtotal>/two week + tax` (or `/year + tax`) per tier, with the "+ tax" portion rendered in `labelSmall` via `AnnotatedString`.
- **Hold gating upstream (EC-04).** `CurrentPlanScreen.kt:349` `isEnable = pSubscriptionPermissions.pCanChangePlan` already gates the Change Plan entry — held users cannot reach the plan list.

### Still missing

| # | Diagram element | Current code state |
|---|---|---|
| 1 | **Family → Individual playing-member picker** | The screen, route, and VM do not exist. `grep playingMember` returns 0 hits. |
| 2 | **Family → Individual routing** | `SubscriptionListScreen.kt:193` only checks if the *new* plan is Family. There is no branch for *current* plan being Family routing through a picker before `UpgradeSummaryScreen`. |
| 3 | **Member list reaching the server** | `RequestChangeSubscription` still carries only `pNewSubscriptionCode`, `pNewBillingCycle`, `pTotalMembers`, `pOptionType`. No `members[]` for joining/growing Family, no `playingMemberId` for leaving Family. |
| 4 | **Joining-Family success — induction-pending notice** | `ChangeMembershipSuccess` switches only on `isUpgrade`. There is no branch / copy that surfaces *"New family members show as 'induction pending' until staff completes their induction."* |

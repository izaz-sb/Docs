# Slot Booking Feature

End-to-end reference for every slot booking flow surfaced from the `SessionScreen`. Self-contained so it can be pasted into a fresh Claude session or handed to a new developer.

---

## 1. What the feature does

From the Session tab a user can book or manage a practice slot via several flows:

| Flow | Trigger | `BookingType` sent to `BookSlotScreen` |
|---|---|---|
| Normal slot | Cycle still has remaining slots | `NormalSlot` |
| Buy (purchase) slot | Current cycle remaining hit 0 (members only) | `BuySlot` |
| Pre-book | Pre-booking window has opened for the next cycle | `PreBookedSlot` |
| Induction booking | Onboarding flow — induction is not a session-tab slot | (separate route: `InductionBookingScreen`) |
| Edit existing booking | "Edit booking" inside the more-options bottom sheet | Derived from `pSlotSourceType` via `BookingType.fromValue` |
| Cancel booking | "Cancel booking" inside the more-options bottom sheet | n/a (calls `cancelBooking` API) |
| First-time book gate | Any of the above when `showFirstTimeBookAlert` is on | Mode resolved as `BuySlot` if `pRemaining == 0`, else `NormalSlot` |

All flows funnel through one of two routes:

```
SessionScreen ─▶ Screens.BookSlotScreen(bookingMode, ...)
SessionScreen ─▶ Screens.InductionBookingScreen(bookingCode, slotTime, ...)
```

---

## 2. The `BookingType` enum

Defined in `app/src/main/java/com/centurycricket/user/core/enums.kt:93`.

```kotlin
enum class BookingType(val value: String) {
    NormalSlot("currentcycle"),
    BuySlot("purchased"),
    PreBookedSlot("nextcycle");

    companion object {
        fun fromValue(value: String): BookingType =
            entries.find { it.value.equals(value, ignoreCase = true) } ?: NormalSlot
    }
}
```

- `value` is the canonical wire string that the server returns as `UserSlotBooking.pSlotSourceType` for an existing booking.
- `fromValue` is the **only** safe way to convert that string back. Empty / unknown values fall back to `NormalSlot`.
- Used in two places:
  1. **Outgoing** — set when navigating to `BookSlotScreen` so the booking UI knows which calendar window and rules to apply.
  2. **Incoming** — when re-entering an existing booking via Edit, resolved from `pSlotSourceType` (see §6).

---

## 3. The `Screens.BookSlotScreen` route

Defined in `app/src/main/java/com/centurycricket/user/feature/auth/nav/Screens.kt:183`.

```kotlin
@Serializable
data class BookSlotScreen(
    val bookingId: String = "",
    val isEditing: Boolean = false,
    val editBookingDetail: String = Json.encodeToString(BookingDetailsData()),
    val billingPeriodEnd: String = "",
    val billingRemaining: Int = 0,
    val billingNextCycleStart: String = "",
    val isPurchasedSlot: Boolean = false,
    val bookingMode: BookingType = BookingType.NormalSlot
) : Screens()
```

| Field | Role |
|---|---|
| `bookingId` | Empty for new bookings, `pBookingCode` for edits |
| `isEditing` | `true` only from Edit flow |
| `editBookingDetail` | JSON-encoded `BookingDetailsData` pre-fill (default empty) |
| `billingPeriodEnd` | ISO date — end of current cycle (drives calendar upper bound for `NormalSlot` / `BuySlot`) |
| `billingRemaining` | `BillingCycleLimits.pRemaining` at navigation time |
| `billingNextCycleStart` | ISO date — start of next cycle (used by `PreBookedSlot` to clamp the calendar forward) |
| `isPurchasedSlot` | `true` for an existing purchased booking re-entering edit |
| `bookingMode` | The active flow (`NormalSlot` / `BuySlot` / `PreBookedSlot`) |

Wired into `NavHost` at `Navigation.kt:366`.

---

## 4. Data model — `BillingCycleLimits` and friends

From `app/src/main/java/com/centurycricket/user/feature/slotbooking/data/model/response/ResponseUserSlotBookings.kt`.

```kotlin
data class BillingCycleLimits(
    pUsed: Int,                 // slots already used this cycle
    pTotal: Int,                // total slots in cycle
    pRemaining: Int,            // pTotal - pUsed
    pPeriodStart: String,       // ISO start of current cycle
    pPeriodEnd: String,         // ISO end of current cycle
    pNextCycleStart: String,    // ISO start of next cycle
    pNextCycleEnd: String,
    pPreBookingOpens: String,   // ISO datetime — when pre-book card unlocks
    pMaxActiveBookings: Int,    // concurrent active limit
    pMaxAccumulated: Int,
    pMaxCarryOverPerCycle: Int,
    pAdvanceBookingDays: Int,
    ...
)
```

`SlotPurchaseRules` controls the BuySlot path:

```kotlin
data class SlotPurchaseRules(
    pEnabled: Boolean,                  // master switch for purchased slots
    pMaxPurchaseSlotsPerDay: Int,
    pMaxPurchaseSlotsPerCycle: Int,
    pPrice: Double                      // displayed on the "Book An Extra Slot @ $X" card
)
```

`UserSlotBooking.pSlotSourceType` is one of `"currentcycle" | "purchased" | "nextcycle"` and is the canonical mode marker for an existing booking. `pIsPurchasedSlot: Boolean` is an additional convenience flag used by the Edit flow to set `isPurchasedSlot` on the route.

---

## 5. Gating extensions on `SessionState`

`SessionState.kt` (in `feature/dashboard/session/presentation/state/`) exposes the computed booleans that decide which cards render. The card layout in `SessionListContent.kt` is driven entirely by these.

```kotlin
val SessionState.isPrebookingOpen: Boolean
    // true once today >= pPreBookingOpens (date-only comparison, flips at local midnight)

val SessionState.isActiveBookingLimitReached: Boolean
    get() = maxActiveBooking > 0 && currentActiveBookings >= maxActiveBooking

val SessionState.isMember: Boolean
    get() = pUserType == CurrentUserTypes.PLAYER     // guests cannot buy extra slots

val SessionState.canShowMaxActive: Boolean
    get() = canAccessUpcoming && maxActiveBooking > 0

val SessionState.canAccessUpcoming: Boolean
    // false when subscription is INACTIVE/CANCELED;
    // for PAUSED users, true only when isPrebookingOpen;
    // hasActiveSubscription → true.

val SessionState.isBookNowEnabled: Boolean
    // false if inactive;
    // for paused, requires isPrebookingOpen;
    // otherwise: currentActive < maxActive AND (totalBooking < maxTotal OR isPrebookingOpen)

val SessionState.currentCycleUpcomingSlots / nextCycleUpcomingSlots
    // upcomingSlots filtered by date against billingCycleLimits.pPeriodEnd
```

`canShowMaxActive` is the single flag added in commit `42d1b0b9` that gates **every** booking card. If it is `false`, no Book/Buy/Pre-book card is rendered.

---

## 6. Flow-by-flow walk-through

### 6.1 Normal Slot Booking

**UI trigger** — `SessionListContent.kt:258`:

```kotlin
val canBookInCurrentCycle =
    state.maxActiveBooking > 0
        && currentCycleSlots.size < state.maxActiveBooking
        && state.canShowMaxActive

if (canBookInCurrentCycle) {
    if (state.billingCycleLimits.pRemaining > 0) {
        SlotBookingCard(
            slotNumber = stringResource(R.string.bookSlotWithNumber, slotNumber),
            onBookSlot = {
                if (activeLimitReached) onEvent(ShowError("...maximum...")) 
                else onBookSlot(BookingType.NormalSlot)
            }
        )
    } ...
}
```

`slotNumber` is `"First"` when `totalBooking == 0`, else `"Next"`.

**Path** — `SessionContent.onBookSlot` (`SessionScreen.kt:574`) checks `hasSubscription && !isSubscriptionInactive`, then calls `onBookNew(mode)` which navigates (`SessionScreen.kt:514`):

```kotlin
nav.navigate(
    Screens.BookSlotScreen(
        bookingId = "",
        billingPeriodEnd = sessionState.billingCycleLimits.pPeriodEnd,
        billingRemaining = sessionState.billingCycleLimits.pRemaining,
        billingNextCycleStart = sessionState.billingCycleLimits.pNextCycleStart,
        bookingMode = mode    // BookingType.NormalSlot
    )
)
```

When `canBook` is `false` (typical for non-account-holders), the navigation is replaced by `ShowAlert("reach out to account holder to book")` (`SessionScreen.kt:523`).

### 6.2 Buy (Purchase) Slot

**UI trigger** — `SessionListContent.kt:278`. Only rendered when `canBookInCurrentCycle && pRemaining == 0 && isMember` (guests cannot buy):

```kotlin
SlotBookingCard(
    slotNumber = "Book An Extra Slot @ $${state.slotPurchaseRules.pPrice.toPriceDisplay()}",
    icon = R.drawable.ic_coin,
    onBookSlot = {
        when {
            !state.slotPurchaseRules.pEnabled -> onEvent(ShowError("Purchase limit exceeded."))
            activeLimitReached              -> onEvent(ShowError("...maximum..."))
            else                            -> onBookSlot(BookingType.BuySlot)
        }
    }
)
```

Two extra guards before navigation:
- `slotPurchaseRules.pEnabled` must be true (server can flip off purchasing).
- `isActiveBookingLimitReached` must still be false.

Navigates with `bookingMode = BookingType.BuySlot` — same `BookSlotScreen` route, the screen itself triggers the payment-sheet path on confirm.

### 6.3 Pre-book (Next Cycle)

**UI trigger** — `SessionListContent.kt:363`:

```kotlin
val preBookingOpens = state.billingCycleLimits.pPreBookingOpens
val nextCycleFull =
    state.maxActiveBooking > 0 && nextCycleSlots.size >= state.maxActiveBooking

if (preBookingOpens.isNotEmpty()) {
    if (state.canShowMaxActive) {
        if (state.isPrebookingOpen) {
            if (!nextCycleFull) {
                SlotBookingCard(
                    slotNumber = stringResource(R.string.preBookYourSlot),
                    onBookSlot = {
                        if (activeLimitReached) onEvent(ShowError(...))
                        else onBookSlot(BookingType.PreBookedSlot)
                    }
                )
            }
        } else {
            // dashed-border placeholder: "Pre-booking opens in X Days"
        }
    }
}
```

Three independent suppressions:
1. `pPreBookingOpens` blank ⇒ card is never shown.
2. `!isPrebookingOpen` ⇒ shows the "opens in X Days" placeholder instead.
3. `nextCycleFull` (already at active limit for next cycle, e.g. 2 pre-booked when `maxActiveBookings == 2`) ⇒ card is hidden even with window open.

Navigates with `bookingMode = BookingType.PreBookedSlot`. The screen uses `billingNextCycleStart` to clamp the calendar forward.

### 6.4 Induction Booking (separate route)

Induction is **not** a `BookSlotScreen` flow — it lives in onboarding.

**Bottom sheet** — `SessionScreen.kt:250`. When `showInductionBottomSheet` is true a `CommonBottomSheet` shows `state.inductionMoreOptions` items, dispatched by index:

```kotlin
when (index) {
    0 -> viewModel.onEvent(SessionEvents.BookInduction)
    1 -> viewModel.onEvent(SessionEvents.AddToCalendarClicked(PendingCalendarType.INDUCTION))
    else -> viewModel.onEvent(SessionEvents.ShowInductionCancelAlert(true))
}
```

**ViewModel** — `SessionVM.kt:251` routes `BookInduction → navigateToInductionBookingScreen()`. That handler (`SessionVM.kt:681`) pulls `pBookingCode` + `pSlotTime` from the `BOOK_INDUCTION` onboarding step and navigates:

```kotlin
navController?.navigate(
    Screens.InductionBookingScreen(bookingCode, slotTime, backScreen = SESSION_SCREEN)
)
```

**Cancel induction** — `SessionScreen.kt:175` shows `CommonAlertBox` on `showInductionCancelAlert`. Confirming dispatches `CancelInduction`, handled at `SessionVM.kt:282`:

```kotlin
SessionEvents.CancelInduction -> {
    _sessionUiState.update { it.copy(showInductionBottomSheet = false, showInductionCancelAlert = false) }
    cancelInductionApi()
}
```

`cancelInductionApi()` (`SessionVM.kt:550`) calls `inductionRepository.cancelInduction()` with a `RequestCancelInduction(pBookingCode)` and, on success (`handleCancelInductionResponse`, `:588`), deletes the calendar event via `calendarEventHelper.deleteBookingEvent(bookingCode)`.

### 6.5 Edit existing booking

**UI trigger** — More-options bottom sheet (`MoreOptionsBottomSheet`) → `MoreSlotAction.EDIT_BOOKING`. Handler in `SessionScreen.kt:349`:

```kotlin
MoreSlotAction.EDIT_BOOKING -> {
    val editingBooking = sessionState.upcomingSlots
        .firstOrNull { it.pBookingCode == sessionState.editBookingId }
    val isPurchased = editingBooking?.pIsPurchasedSlot == true ||
        editingBooking?.pSlotSourceType.equals("purchased", ignoreCase = true)
    // pSlotSourceType is the canonical mode for an existing
    // booking — empty string falls back to NormalSlot via the
    // enum companion.
    val editMode = BookingType.fromValue(editingBooking?.pSlotSourceType.orEmpty())
    nav.navigate(
        Screens.BookSlotScreen(
            bookingId = sessionState.editBookingId,
            isEditing = true,
            billingPeriodEnd = sessionState.billingCycleLimits.pPeriodEnd,
            billingRemaining = sessionState.billingCycleLimits.pRemaining,
            billingNextCycleStart = sessionState.billingCycleLimits.pNextCycleStart,
            isPurchasedSlot = isPurchased,
            bookingMode = editMode
        )
    )
}
```

The `editBookingId` is set ahead of time by `SessionEvents.EditSlot` (dispatched from `BookingSlotRow → ExtendedSlotItem`), which captures `bookingId`, `bookingDate`, `slotCode`, `coachSlotCode`, and `coachData` into state and opens the bottom sheet.

### 6.6 Cancel existing booking

**UI trigger** — More-options bottom sheet → `MoreSlotAction.CANCEL_BOOKING` (`SessionScreen.kt:410`):

```kotlin
MoreSlotAction.CANCEL_BOOKING -> {
    viewModel.onEvent(SessionEvents.CancelSlot(sessionState.editBookingId, BOOKING_CONFIRMED))
}
```

`CancelSlot` handler (`SessionVM.kt:202`) stashes `CancelSlotData(bookingId, bookingType)` into state and sets `cancelClicked = true`, which shows `CommonAlertBox` at `SessionScreen.kt:429`:

```kotlin
CommonAlertBox(
    title   = "Cancel Slot",
    message = if (isCoachPresent && remainingHour < 12) "Coach fee will be refunded..." else "...are you sure...",
    confirmText = "Keep Slot",
    dismissText = "Cancel slot",
    onConfirmClick = { /* keep — ChangeCancelClicked(false) */ },
    onDismissClick = { /* actually cancel — ChangeCancelClicked(true) */ }
)
```

Note the inverted semantics: confirm = keep, dismiss = cancel. `ChangeCancelClicked(true)` in `SessionVM.kt:223` calls `cancelSlot(bookingId)` → `slotBookingRepository.cancelBooking()` with `RequestCancelBooking(pBookingCode, pWaitlistCode="")` (`SessionVM.kt:845`).

A separate `refundConfirm` alert (`SessionScreen.kt:448`) is shown when the server returns refund-to-wallet metadata.

### 6.7 First-time book gate

`SessionScreen.kt:217` — when `showFirstTimeBookAlert` is set, a `CommonBasicAlertBox` ("Before you book…") is shown. On "I agree" it navigates to `BookSlotScreen` using a fallback mode derived from `pRemaining`:

```kotlin
nav.navigate(
    Screens.BookSlotScreen(
        bookingId = sessionState.editBookingId,
        billingPeriodEnd = sessionState.billingCycleLimits.pPeriodEnd,
        billingRemaining = sessionState.billingCycleLimits.pRemaining,
        bookingMode = if (sessionState.billingCycleLimits.pRemaining == 0)
            BookingType.BuySlot else BookingType.NormalSlot
    )
)
```

Note: this path does **not** pass `billingNextCycleStart`. It can only ever land on `NormalSlot` or `BuySlot` — pre-book has its own dedicated card and never reaches this dialog.

---

## 7. The more-options bottom sheet

Rendered when `showBottomSheet` is true (`SessionScreen.kt:322`). Source list is `state.moreOptions` of `MoreSlotAction`:

```kotlin
enum class MoreSlotAction(@StringRes titleRes, @DrawableRes iconRes) {
    EDIT_BOOKING, MANAGE_GUEST, ACCESS_PIN, PLAN_SLOT, ADD_TO_CALENDAR, CANCEL_BOOKING
}
```
(`feature/sessionplanning/utils/SessionPanningEnums.kt:82`)

Before rendering, `PLAN_SLOT` is disabled when the slot starts in under 5 minutes:

```kotlin
val remainingTime = TimeStampHelper.getRemainingSeconds(bookingSlotData.pSlotTime)
val shouldDisablePlanSlot = remainingTime < 300
```

Per-action routing (`SessionScreen.kt:347`):

| Action | Effect |
|---|---|
| `EDIT_BOOKING` | See §6.5 |
| `MANAGE_GUEST` | `AddGuest` event + navigate to `BookingConfirmScreen(bookingId, backScreen = SESSION_SCREEN)` |
| `ACCESS_PIN` | Closes sheet, serializes the booking, dispatches `InviteDetailClicked(userType="Owner", bookingDetail=json)` — routed via VM to `AccessPinScreen` |
| `PLAN_SLOT` | `PlanSlotClicked(editBookingId)` |
| `ADD_TO_CALENDAR` | `AddToCalendarClicked(PendingCalendarType.SLOT)` |
| `CANCEL_BOOKING` | See §6.6 |

The induction bottom sheet (§6.4) is a different, hand-rolled `CommonBottomSheet` that does **not** use this enum.

---

## 8. The repository surface

`SlotBookingRepository` (`feature/slotbooking/domain/repository/SlotBookingRepository.kt`) is the boundary the booking flows cross:

```kotlin
fun getSlotAvailability(authToken, RequestSlotAvailability):  Flow<ApiResponse<ResponseSlotAvailability>>
fun getUserSlotBookings(authToken):                            Flow<ApiResponse<ResponseUserSlotBookings>>
fun bookSlot(authToken, RequestBookSlot):                      Flow<ApiResponse<ResponseBookSlot>>
fun editBooking(authToken, RequestEditBooking):                Flow<ApiResponse<ResponseEditBooking>>
fun cancelBooking(authToken, RequestCancelBooking):            Flow<ApiResponse<ResponseCancelBooking>>
fun joinWaitlist(authToken, RequestJoinWaitlist):              Flow<ApiResponse<ResponseJoinWaitlist>>
fun bookingDetails(authToken, RequestBookingDetails):          Flow<ApiResponse<ResponseBookingDetails>>
fun slotBookingAddon(authToken, RequestSlotAddOns):            Flow<ApiResponse<ResponseBookingDetails>>
fun paymentSheet(authToken, RequestPaymentSheet):              Flow<ApiResponse<ResponsePaymentSheet>>
fun paymentConfirm(authToken, RequestPaymentConfirm):          Flow<ApiResponse<ResponsePaymentConfirm>>
fun slotBookingConfirm(authToken, RequestPaymentConfirm):      Flow<ApiResponse<ResponsePaymentConfirm>>
fun getAvailableCoaches(authToken):                            Flow<ApiResponse<ResponseAvailableCoaches>>
fun guestInvited(authToken, RequestGuestInvited):              Flow<ApiResponse<ResponseCommon>>
fun guestWaiverAccept(authToken, RequestGuestWaiver):          Flow<ApiResponse<ResponseCommon>>
```

`SessionVM` only invokes two of these directly: `getUserSlotBookings()` (via `fetchUserSlotBookings`, `:833`) and `cancelBooking()` (via `cancelSlot`, `:845`). The actual booking submission (`bookSlot` / `editBooking` / `paymentSheet` / `paymentConfirm` / `slotBookingConfirm`) lives in the `BookSlotViewModel` on the destination screen.

Induction uses a separate `InductionRepository`. `SessionVM` only calls `inductionRepository.cancelInduction()` (`:560`).

---

## 9. Session components reference

All files in `app/src/main/java/com/centurycricket/user/feature/dashboard/session/presentation/ui/components/`.

| File | Role | Booking-related events emitted |
|---|---|---|
| `SessionListContent.kt` | Top-level scroller. Decides which Book / Buy / Pre-book cards render based on the §5 gating extensions. | `ShowError`, calls `onBookSlot(BookingType.*)` |
| `BookingSlots.kt` / `AllBookingSlotItems.kt` | Renders confirmed / on-hold / ongoing slot cards (`ConfirmedSlotItem`) and the dashed `SlotBookingCard` add-slot affordance. | `EditSlot` |
| `ExtendedSlotItem.kt` | Expanded card footer with two gradient buttons (Access Pin / Plan Slot). Disabled states surface here. | `AccessPinClicked`, `PlanSlotClicked` |
| `MoreOptionsBottomSheet.kt` / `BottomSheetMoreOptions.kt` | Hosts `MoreSlotAction` chooser (Edit, Manage Guest, Access Pin, Plan Slot, Add To Calendar, Cancel Booking). | Dispatches the relevant `MoreSlotAction` (handled inline in `SessionScreen`) |
| `CancelBookingDialog.kt` | Confirm/dismiss dialog wrapper used by the cancel flow. | — |
| `CoachExperienceCard.kt` | Coach summary card inside a confirmed slot. Tappable → full-screen coach profile. | — |
| `GuestSection.kt` | Renders invited guests (accepted / pending / declined). Owner is filtered out. | — |
| `SessionHeaderSection.kt` | Header strip; toggles between subscription-status messaging and the active session header. | — |
| `DescriptionBox.kt` | Styled coloured info box used for limit / cycle messages. | — |
| `SlotDetail.kt` | "Cycle renews on …" row with info icon. | — |
| `SlotTab.kt` / `TabListItem.kt` | Upcoming / Completed tab control. | (Tab switch only) |
| `OnBoardingContent.kt` | Pre-subscription / induction stage UI — gates `BookInduction`, `AttendingInduction`, `BuySubscription`. | `BookInduction`, `BuySubscription`, `ShowFirstBookAlert` |

---

## 10. SessionScreen → ViewModel events (booking subset)

Defined in `feature/dashboard/session/presentation/state/SessionEvents.kt`.

| Event | Where dispatched | What VM does |
|---|---|---|
| `BookInduction` | Induction bottom sheet (index 0) | `navigateToInductionBookingScreen()` |
| `CancelInduction` | Confirm of `showInductionCancelAlert` | Calls `cancelInductionApi()`, closes sheets |
| `ShowInductionBottomSheet(isShown)` | Onboarding induction tile | Toggles `showInductionBottomSheet` |
| `ShowInductionCancelAlert(isShown)` | Cancel item in induction sheet | Toggles `showInductionCancelAlert` |
| `EditSlot(...)` | `BookingSlotRow` long-press / more icon | Stores `editBookingId`, opens more-options sheet |
| `CancelSlot(bookingId, bookingType)` | More-options → Cancel | Stores `cancelSlotData`, sets `cancelClicked = true` |
| `ChangeCancelClicked(clickedStatus)` | Cancel alert buttons | If `true` ⇒ `cancelSlot(bookingId)`; if `false` ⇒ just dismisses |
| `PlanSlotClicked(editBookingId)` | More-options → Plan Slot, or `ExtendedSlotItem` | Navigates to session-planning |
| `AccessPinClicked(editBookingId)` | More-options → Access Pin, or `ExtendedSlotItem` | Navigates to `AccessPinScreen` |
| `AddToCalendarClicked(PendingCalendarType)` | More-options → Add to Calendar, induction sheet (index 1) | Requests calendar permission; on grant adds event for `SLOT` or `INDUCTION` |
| `RefreshBooking(isCircularProgress)` | Pull-to-refresh, return from BookSlotScreen | Re-fetches via `fetchSessionScreenApi()` |
| `ShowFirstBookAlert(isShown, isNeededAlert)` | First-time book gate | Toggles `showFirstTimeBookAlert` |
| `RefundConfirm(isShown)` | After cancel-with-refund | Toggles `refundConfirm` alert |

`PendingCalendarType` (`SessionState.kt:341`): `NONE | SLOT | INDUCTION`. Drives `handleAddToCalendarClicked` at `SessionVM.kt:370` which, after permission is granted, either calls `addInductionCalendarEvent()` or builds a slot event.

---

## 11. Returning to SessionScreen after a successful booking

`BookSlotScreen` / `BookingConfirmScreen` write a `String` result into the previous back stack entry under the key `"bookedSlot"`. `SessionScreen.kt:162` observes it:

```kotlin
val result = navBackStackEntry?.savedStateHandle?.get<String>("bookedSlot")
LaunchedEffect(result) {
    result?.let {
        viewModel.onEvent(SessionEvents.RefreshBooking(false))
        if (it.isNotEmpty()) snackBarState.showSnackbar(it)
        nav.currentBackStackEntry?.savedStateHandle?.remove<String>("bookedSlot") // Clean up
    }
}
```

So every booking flow ends in: result → refresh booking list (no spinner) → snackbar of the server's success message.

---

## 12. Decision tree — which card / flow fires?

```
isSubscriptionInactive (INACTIVE or CANCELED)?
└── YES → no booking cards at all (canAccessUpcoming = false)
└── NO
    isPaused?
    └── YES & !isPrebookingOpen → no cards
    └── otherwise:
        canShowMaxActive (= canAccessUpcoming && maxActiveBooking > 0)?
        └── NO  → no cards
        └── YES:
            currentCycleSlots.size < maxActiveBooking?
            └── YES:
                pRemaining > 0?
                └── YES → NormalSlot card
                └── NO  → isMember? → BuySlot card
            └── NO  → no current-cycle add card

            pPreBookingOpens.isNotEmpty?
            └── YES & isPrebookingOpen & !nextCycleFull → PreBookedSlot card
            └── YES & !isPrebookingOpen                 → "opens in X days" placeholder
            └── NO                                       → nothing
```

`activeLimitReached` is checked **once more** inside each card's click handler before it actually navigates, so the card may be visible but tapping it shows a snackbar instead of routing.

---

## 13. Common pitfalls

- **Sorting `upcomingSlots` numerically by date in UI** — don't. `currentCycleUpcomingSlots` / `nextCycleUpcomingSlots` are date-filtered against `pPeriodEnd`; partition first, then list each bucket.
- **Using `pIsPurchasedSlot` alone to set the edit mode** — the Edit handler intentionally checks **both** `pIsPurchasedSlot == true` *and* `pSlotSourceType == "purchased"`. Use `BookingType.fromValue(pSlotSourceType)` for the mode itself; `pIsPurchasedSlot` just sets the boolean route param.
- **Cancel alert button semantics are inverted** — `onConfirmClick` keeps the slot, `onDismissClick` is the destructive action. If you reorder buttons, also update the handlers.
- **First-time-book gate cannot pre-book** — it hard-codes the mode based on `pRemaining`; if you ever route a Pre-book flow through it, pass `billingNextCycleStart` explicitly.
- **`canShowMaxActive` is the master switch** — once it's `false`, every booking card disappears. Don't add a new card without checking it first.
- **`isPrebookingOpen` is a date-only comparison** — it flips at local midnight on `pPreBookingOpens`, not at the hh:mm component.
- **Don't store `NavController` in `SessionVM`** for navigation triggered by composable clicks — use `LocalNavController` directly. `SessionVM.navController` is fine for VM-internal navigation (e.g. `navigateToInductionBookingScreen`), but it can go stale after Activity recreation.

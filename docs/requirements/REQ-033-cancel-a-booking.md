# REQ-033: Cancel a booking

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-010 Amenity booking](../epics/EPIC-010-amenity-booking.md) |
| Backlog story | [33 Cancel a booking](../backlog/BACKLOG.md#33-cancel-a-booking) |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 33A–33B of the vehicles and amenities mockup. Repo copy: [req-028-034-mockup.html](../mockups/req-028-034-mockup.html). Not yet published as an artifact (main session to publish) |
| Architecture | SA-001 §3 (request or cancel a booking: function), §4.3 Flow 2 ("Cancel, reject and admin delete must all delete the lock in the same transaction"), §11.2 (deletes don't cascade), CODING-STANDARDS CS-5, CS-15. Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-031, REQ-011 (notifications), REQ-006 (activity log) |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft |

## Owner decisions

Nothing below is approved yet. The right-hand column is the BA's recommendation.

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (cancel any time before the slot starts) or B (a cut-off per amenity, e.g. 48 hours before, after which only the office can cancel) | **A**. No cut-off rule exists today; a cut-off belongs with a forfeit policy the board hasn't set |
| 2 | The office cancelling a booking for a household (amenity closed for repairs, REQ-030; misuse) | **Include**, with a reason the homeowner sees. Not in the backlog story, but REQ-030's "close for repairs" needs it (about +0.5 day) |
| 3 | Refunds of a fee or deposit already paid | **Handled at the admin office**, outside the portal, as the mock-up says. The portal shows the cancelled booking and its payment so the treasurer can find it. Tracking refunds stays an EPIC-010 open question |
| 4 | Who in the household can cancel | **Any linked member**, the same as who can book |

## Problem

When plans change, a homeowner needs to release the slot so someone else can use it, without calling the office. In the mock-up, cancelling only changes the status (`cancelBooking`, `index.html` line 1378): it doesn't re-check the time or the status, and its dialog has two buttons that both say "Cancel". Under SA-001 Flow 2 the slot is held by a lock document, so cancelling must also delete that lock in the same step, or the slot stays blocked.

## Options

### Option A: Cancel any time before the slot starts (recommended)

- **How it works:** "Cancel" on any pending or approved booking whose slot hasn't started (Manila time). One confirm; the slot reopens at once; the office is notified.
- **Cost:** cheap.
- **Honest downside:** a household can cancel the Function Room the night before and leave it empty. The board can add a cut-off later (Option B) if that happens.

### Option B: Cancellation cut-off per amenity

- **How it works:** as A, but after a cut-off (e.g. 48 hours before) the homeowner sees "Contact the admin office to cancel".
- **Cost:** cheap (+0.5 day: one more amenity setting and message).
- **Honest downside:** without a forfeit or no-show policy, the cut-off only pushes people to call the office instead.

### Recommendation

**Option A**, plus the office's cancel (decision 2).

## Story

As a homeowner, I want to cancel a booking I no longer need, so that the slot is free for someone else.

## Acceptance criteria (Option A, recommended decisions)

```gherkin
Feature: Cancelling a booking

  Background:
    Given Juan Dela Cruz is a homeowner linked to Blk 4 Lot 12
    And it is 10:00 on Dec 3, 2026 in Manila

  Scenario: Cancel an upcoming booking
    Given Juan has an approved Swimming Pool booking on Dec 5, 14:00–16:00 with no fee submitted
    When Juan presses "Cancel" on it
    Then he sees "Cancel this booking? The slot opens up for other homeowners." with "Keep booking" and "Cancel booking"
    When he presses "Cancel booking"
    Then the button reads "Cancelling…" and is disabled until the save finishes
    And the booking reads "Cancelled"
    And the slot reads "Available" to every homeowner
    And the admin office gets the notification "Blk 4 Lot 12 cancelled Swimming Pool on Dec 5, 14:00–16:00."

  Scenario: Cancel a request that isn't approved yet
    Given Juan has a pending Pickleball Court request on Dec 6, 07:00–08:00
    When he cancels it and confirms
    Then the booking reads "Cancelled"
    And it leaves the admin office's queue

  Scenario: Cancelling after paying
    Given Juan's Function Room booking on Dec 19 has its fee paid (OR-00123) or pending approval
    When he presses "Cancel"
    Then the dialog also says "Refunds of paid fees and deposits are handled at the admin office."
    When he confirms
    Then the booking reads "Cancelled"
    And the treasurer sees "Booking cancelled" next to that payment

  Scenario: Keep booking
    When Juan presses "Cancel" and then "Keep booking"
    Then the dialog closes and nothing changes

  Scenario: Past and started bookings can't be cancelled
    Given a booking dated yesterday, and a booking today from 09:00 to 11:00
    Then neither has a "Cancel" button
    When a cancel for the booking that started at 09:00 reaches the server
    Then it is refused with "This booking has already started and can't be cancelled."

  Scenario: Already cancelled or decided elsewhere
    Given Juan has the booking open on his phone and Ana cancelled it from her phone
    When Juan presses "Cancel booking"
    Then he sees "This booking was already cancelled."
    Given instead the office rejected it meanwhile
    Then he sees "This booking was already rejected by the admin office."

  Scenario: Double tap
    When Juan taps "Cancel booking" twice quickly
    Then the booking is cancelled once and the office gets one notification

  Scenario: Cancelling while the office approves
    Given Juan cancels at the same moment the office approves the same request
    Then exactly one of the two takes effect
    And the other person sees the message for the status it found

  Scenario: Network error
    When the cancel fails because of a network error
    Then Juan sees "Couldn't cancel. Check your connection and try again."
    And the booking is unchanged

  Scenario: The office cancels a booking for a household (decision 2)
    Given Paolo Aquino has the admin role
    And Blk 4 Lot 12 has an approved Swimming Pool booking on Dec 5
    When Paolo opens Approvals → Bookings → Upcoming, presses "Cancel" on it, enters "Pool closed for pump repair" and confirms
    Then the booking reads "Cancelled by the admin office: Pool closed for pump repair" for the homeowner
    And the homeowner gets the notification "Your Swimming Pool booking on Dec 5 was cancelled by the admin office: Pool closed for pump repair."

  Scenario: The office must give a reason
    When Paolo confirms a cancel with the reason empty
    Then he sees "Enter a reason. The homeowner will see it."

  Scenario: Another household's booking is refused
    When Juan's device sends a cancel for another household's booking
    Then the request is refused

  Scenario: Every cancel is recorded
    When a booking is cancelled
    Then the activity log records who cancelled it, the booking, the reason if any, and when
```

## Data changes

| What | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Cancel: status `cancelled`, cancelled by, cancelled at, cancelled by role (household / office), reason | `bookings/{id}` | Only pending or approved; only before the slot's start, Manila time; deletes `slotLocks/{key}` in the same transaction (Flow 2); refused if the status changed since the screen loaded | `cancelBooking(bookingId, reason?, seenUpdatedAt)` | Own household, staff |
| Payment link | `payments/{id}` (kind `amenityFee`, REQ-031) | Unchanged; the treasurer's view shows the booking's status | — | Treasurer |
| Notifications | `notifications` (REQ-011) | To the office on a household cancel; to the household on an office cancel | `cancelBooking` | Recipients |
| Change records | `auditLog` | `booking.cancelled`; ids only | Function | Board, treasurer |

The booking is never deleted (CS-15): payments and the activity log point at it.

## UX/UI notes

- **Accessibility:** the confirm dialog takes focus on "Keep booking" (the safe choice) and returns focus to the booking card; the dialog is announced with its question.
- **Consistency:** the mock-up's confirm has "Cancel" as both the dismiss and the action. Here the buttons are "Keep booking" and "Cancel booking", so no button is ambiguous. Same confirm component as every other confirm.
- **Mobile-first:** "Cancel" sits on each booking card in My bookings at 375 px, at least 44 px tall.
- **States:** success (card reads "Cancelled"), error (stale, started, network). Loading and empty are REQ-031's My bookings.
- **Forms:** the office's reason field is required and kept if the save fails; the dialog doesn't close on a backdrop click once a reason is typed.
- **Safe actions:** confirmed; "Cancelling…" disables the button; the server refuses a second cancel (CS-5). Not undoable: to undo, the homeowner requests the slot again if it's still open.
- **Stable layout:** the Cancel button keeps its space on cards that can't be cancelled (hidden with visibility), so cards line up.
- **Roles:** household members cancel their own; admin office and treasurer cancel any, with a reason; board can't.

## Copy of record

| Where | Text |
|---|---|
| Card button | Cancel |
| Confirm | Cancel this booking? The slot opens up for other homeowners. · (if fee paid or pending) Refunds of paid fees and deposits are handled at the admin office. · Keep booking · Cancel booking (in flight: Cancelling…) |
| Office confirm | Cancel {lot}'s {amenity} booking on {date}? · Reason shown to the homeowner · Keep booking · Cancel booking |
| Statuses | Cancelled · Cancelled by the admin office: {reason} |
| Errors | This booking has already started and can't be cancelled. · This booking was already cancelled. · This booking was already rejected by the admin office. · Couldn't cancel. Check your connection and try again. · Enter a reason. The homeowner will see it. |
| Notifications | (to the office) {lot} cancelled {amenity} on {date}, {slot}. · (to the household) Your {amenity} booking on {date} was cancelled by the admin office: {reason}. |
| Treasurer's payment view | Booking cancelled |
| Success toast | Booking cancelled. |

## Out of scope

- A cancellation cut-off or forfeit rule (Option B; board policy).
- Recording refunds of fees and deposits (decision 3).
- Rescheduling a booking in one step (cancel, then request again).

## Open questions

| Question | Who decides |
|---|---|
| Decisions for the owner, rows 1–4 | Owner |
| Is a late cancellation of the Function Room a problem today? If yes, what is the policy (forfeit the fee, the deposit, or nothing)? | HOA board |

## Sol Arch review

*Sol Arch, 2026-11-29. Owner approved 2026-12-07: "Approve and merge".* Baseline: `main` at `280f017`, read in the worktree on branch `claude/s5-sa-review-32f86d`. There is no app code yet, so the only code read is the mock-up. Read:
- **Architecture:** SA-001 Final r6 §3, §4.3 Flow 2 ("Cancel, reject and admin delete must all delete the lock in the same transaction"), §11.2 (deletes don't cascade). ADR-004.
- **Standards and lessons:** CODING-STANDARDS (CS) 5, 8, 12, 14 and 15. LEARNINGS L-002 and L-006, plus L-008 (branch `docs/sa-review-046-s4`).
- **Approved REQs:** REQ-012 (check order; check 4 "a guard for later writers, for example REQ-031's amenity fees"), REQ-011.
- **Drafts:** REQ-024 (bank check), 030, 031 and 032.
- **Mock-up:** `cancelBooking` (`index.html` 1378), the Cancel button in My bookings (651). The BA's screens 33A–33B (`req-028-034-mockup.html` 601–602).

The booking states and lock rule are in my REQ-031 review.

| Searched for | Hits | Where, and what it shows |
|---|---|---|
| `cancelBooking` | 8 | REQ-033, the mock-up (1378), REVIEW-sizing-reuse.md, MOCKUP-REUSE.md. No other design names it |
| `refund` | 26 | No REQ records a refund. REQ-024's bank check doesn't mention deposits held |
| "Cancel" as both buttons | 1 | Mock-up `confirmBox` call at 1378. This REQ fixes it with "Keep booking" / "Cancel booking" |

**Verdict: Supports Option A plus the office cancel (decision 2), with changes.** The cancel is a small transaction. The changes are:
- the check order, so a double tap succeeds quietly and a stale screen asks again rather than failing
- the payment row's booking status, kept on the payment itself
- a notice to the treasurer when a cancelled booking has money attached, so refunds aren't missed

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: cancel any time before the slot starts | Yes | Cheap | **Agree**, with the office cancel. 1.25–1.5 days (Size below) |
| B: cut-off per amenity | Yes | +0.5 day | Agree on cost. A cut-off needs a forfeit rule to mean anything, and the board hasn't set one |

#### Answers to the BA's points

1. **One transaction, and the race with `decideBooking`.** `cancelBooking({bookingId, reason, seenUpdatedAt})` checks in this order:
   1. The caller is a current member of the booking's household, or holds the admin office or treasurer role (claim **and** `staff/{uid}`). Staff must give a reason (1–200 characters, trimmed). Board and guards are refused.
   2. The booking is already cancelled by this caller: return success and write nothing (the double tap: one cancel, one notification).
   3. The status isn't `pending` or `approved`: "This booking was already cancelled." or "This booking was already rejected by the admin office."
   4. `updatedAt` differs from `seenUpdatedAt`: return the current state and ask again. "This booking was just approved. Cancel it anyway?" or "A fee was just submitted for this booking. Refunds of paid fees and deposits are handled at the admin office. Cancel it anyway?" The dialog the person saw no longer describes the booking, especially the refund line.
   5. The slot has started (server clock, `slotStartAt`): "This booking has already started and can't be cancelled."
   6. Cancel:
      - set `status`, `cancelledBy`, `cancelledByKind`, `cancelledAt` and `reason`, and clear `remindAt`
      - delete the lock **only if it points at this booking**
      - if there is a `paymentId`, set `payments/{id}.bookingStatus: 'cancelled'` and `updatedAt`
      - write the notifications and the activity log entry

   **The race.** Cancel, approve, the fee submit and the hourly job all read the booking inside a transaction. Firestore serializes them, and whichever comes second retries and stops at check 3 or 4. **Emulator test (CS-8):** N parallel cancel and approve calls give exactly one outcome, and the lock matches the final status (no lock after a cancel; `booked` after an approval). Add a negative control: a cancel from another household is refused.
2. **The treasurer's row: keep `bookingStatus` on the payment.** `cancelBooking` and the hourly job write `payments/{paymentId}.bookingStatus` in the same transaction as the cancel. The treasurer's list then needs no extra read per row. Writing the payment also changes its `updatedAt`. That is what REQ-012's check 4 is for: a treasurer with that payment open is told it changed, and on reload sees "Booking cancelled". The treasurer can still approve the payment (the money arrived) or reject it (REQ-031 answer 4).
3. **Size:** 1.25–1.5 days (end of this review). BA: 1. Sizing review: 0.75. The rise is the office cancel, the ask-again step and the payment link.

#### Required changes (BA to apply)

1. **Data changes, Cancel row:** write the check order above. Add the ask-again copy for check 4 to the copy of record, and the scenario "The office approved while the dialog was open: Juan is asked again and can still cancel".
2. **Data changes, Payment link row:** "Unchanged" becomes "`bookingStatus` set to `cancelled` in the same transaction; the treasurer's review screen reloads (REQ-012 check 4)".
3. **The lock** is deleted only if it still points at this booking. Say so in the Cancel row.
4. **Office cancel timing:** say the office, too, can cancel only before the slot starts. Misuse during a slot is handled at the facility.
5. **New scenario: a cancelled booking with money attached.** When a booking whose fee is pending or paid is cancelled (by anyone), each treasurer gets a notification. Suggested text: "{lot}'s {amenity} booking on {date} was cancelled. Its fee is {pending approval | paid, OR …}." The treasurer then decides the pending payment knowing this, and the refund isn't forgotten. Add the row to REQ-011's catalogue.
6. **Activity log:** ids only. The reason stays on the booking (REQ-012's rule). Change "the reason if any" in the last scenario.
7. **REQ-030's "Cancel bookings":** say it opens Upcoming filtered to that amenity, and the office cancels one booking at a time. No bulk cancel in this REQ.
8. **Decision 3 (refunds at the office):** link it to REQ-031's risk 1 and the new owner decision there. Without a recorded refund, REQ-024's bank check can't match while deposits are held, and refunded fees stay in collections.

#### Risks not covered

- **Late Function Room cancellations.** Under Option A a household can cancel the night before. That is the board's open question, not a design risk.
- **Refunds outside the portal (cross-REQ: REQ-024).** See change 8 and REQ-031's risk 1.
- **Staff cancelling their own household's booking.** Allowed, as a homeowner. It is not a money decision, so REQ-012's own-household rule doesn't apply. The log shows who did it.
- **Copy (CS-12).** "The slot opens up for other homeowners" is true at once (the lock is deleted in the same transaction). "Refunds … are handled at the admin office" makes no promise about the portal.

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | In-flight flag, plus check 2 (same caller returns success) and check 3 in the transaction |
| Stale reference | `seenUpdatedAt`, with the ask-again step (check 4). The start time comes from the server |
| Deletes | The booking is never deleted (CS-15). The lock is deleted only if it points at this booking. The payment is kept and marked |
| Field written and never read | `payments.bookingStatus` is read by the treasurer's row. `cancelledByKind` is read by My bookings ("Cancelled by the admin office: …") |
| Schema and rules as a pair | No client writes. `bookingStatus` is added to the payment fields that rules already refuse to clients |
| Shared helper | `dates.js` (has the slot started). The REQ-012 suite runs, because check 4 now fires on `amenityFee` payments |
| Copy | Ask-again copy (change 1). Treasurer notice (change 5) |
| Existing data | None |
| Identity | Booking id. Household membership from `members/{hh}_{uid}` |
| Roles | Members cancel their own household's bookings. Admin office and treasurer cancel any, with a reason. Board and guards are refused in the function |
| Environments | Nothing specific |
| Secrets and PII | The office's reason is shown to the household. Logs hold ids only |
| Network | Error copy. The booking is unchanged on failure. A retry is safe (check 2) |
| Scale and cost | One transaction per cancel. Trivial |
| Dependencies | None new |
| Observability | The nightly lock-and-booking reconciliation (REQ-031 risk 4) catches a lock left behind |

#### SA-001 follow-ups (recommended; SA-001 not edited)

1. §4.3 Flow 2: name `cancelBooking` with its check order, and add "delete the lock only if it points at this booking".
2. §4.2 `PAYMENTS`: add `bookingStatus` for `amenityFee` payments.

#### Size with mock-up reuse

**1.25–1.5 person-days with Claude Code** (BA: 1; REVIEW-sizing-reuse.md: 0.75).

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.25 · 0.25 · 0 · 0.5 · 0.25–0.5
- **Reuses:**
  - **Port:** the Cancel button in the My bookings row at `index.html` 651, and the confirm wording from `cancelBooking` at 1378 (copy only, with the two buttons renamed), on the shared confirm dialog (ui kit, no cost).
  - **Extend:** the ask-again step, the refund line from the server's state, the office cancel with a reason (33B, `req-028-034-mockup.html` 602). It reuses REQ-032's reject dialog, counted there.
  - **Back end:** `cancelBooking`, the payment link, the treasurer notice.
  - **New UI:** none.
  - **Not reused (L-002):** the `cancelBooking` handler, which checks neither the time nor the status.

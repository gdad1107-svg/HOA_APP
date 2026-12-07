# REQ-032: Approve or reject a booking

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-010 Amenity booking](../epics/EPIC-010-amenity-booking.md) |
| Backlog story | [32 Approve or reject a booking](../backlog/BACKLOG.md#32-approve-or-reject-a-booking) |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 32A–32D of the vehicles and amenities mockup. Repo copy: [req-028-034-mockup.html](../mockups/req-028-034-mockup.html). Not yet published as an artifact (main session to publish) |
| Architecture | SA-001 §3 (`decideBooking`: function), §4.3 Flow 2 (decide in a transaction; reject deletes the slot lock; fees to `monthlyTotals` only when approved), §4.4 item 2 (status check before deciding), §3 scheduler jobs (`Asia/Manila`), CODING-STANDARDS CS-5, CS-12. Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-031, REQ-011 (notifications), REQ-002, REQ-006 (activity log), REQ-018 (household standing). With D7 Option B: REQ-012 (fee payment approval), REQ-023 (collections by month) |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft. r2, 2026-11-28: reconciled with REQ-023 and REQ-031 (conflict C3): a fee counts as collections when the treasurer approves its payment, whichever D7 option is chosen; booking approval never adds to collections |

## Owner decisions

Nothing below is approved yet. The right-hand column is the BA's recommendation.

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (the office approves every request, as in the mock-up) or B (a per-amenity "Approve automatically" setting) | **A for the first release.** Measure how long requests wait; turn to B for the courts and pool if the wait is the complaint |
| 2 | When a fee counts as collections | **In the month its payment is approved** by the treasurer (REQ-012), fee part only, under D7 Option A or B. Approving the booking adds nothing to collections. The backlog scenario said "in the month the booking was approved"; that would count money no one has checked. Same rule as REQ-023 decision 5 and REQ-031 decision 7 (r2, C3) |
| 3 | (D7 Option B) A booking whose fee isn't submitted by the pay-by time | **Cancelled automatically** by an hourly check, slot reopened, homeowner and office notified. A reminder is sent on the morning of the pay-by day |
| 4 | A request still pending when its slot starts | **Rejected automatically** with "The admin office didn't review this request in time." so it doesn't read "Pending approval" forever |
| 5 | Approving a request from a household that became delinquent after requesting | **Allowed, with the warning shown.** REQ-034 stops new requests; existing ones are the office's call |
| 6 | Who decides bookings | **Admin office and treasurer** (REQ-002 role table) |

## Problem

The office needs one queue of booking requests, decided once, with the homeowner told the outcome and why. In the mock-up, `approveBook` (`index.html` line 1371) changes the status without checking it is still pending, so two staff can both decide the same request, and nothing happens to requests nobody decides.

The backlog story asks for a "Slot conflict" warning with a disabled Approve button. **With REQ-031's slot hold, a conflict can't exist**: the server keeps at most one active booking per slot, so there is never a second request for the same slot to warn about. This REQ drops the warning and tests the guarantee instead, which makes the story smaller.

## Options

### Option A: The office approves every request (recommended)

- **How it works:** Approvals → Bookings lists pending requests, soonest first, with the household's standing. "Approve" confirms the slot (and with D7 Option B, starts the pay-by time); "Reject" asks for a reason. An "Upcoming" view lists approved bookings by amenity and date for key handover and closures.
- **Cost:** moderate: the decide function, two scheduled checks (pay-by and unreviewed), notifications, the queue and the upcoming list.
- **Honest downside:** every ₱150 pool slot waits for a person during office hours.

### Option B: Approve automatically, per amenity

- **How it works:** as A, plus a "Needs approval" tick per amenity in Settings (REQ-030). Untick it for the courts and the request is approved the moment it is made.
- **Cost:** cheap on top of A (about +0.5 day).
- **Honest downside:** nobody asked for it yet, and the office loses the chance to reject, for example, a court slot it wanted for an HOA event (REQ-030 leaves event reservations out of scope).

### Recommendation

**Option A**, as the board's current process. Option B is a ready next step with a clear trigger: if requests wait more than a day on average.

## Story

As an admin office staff member, I want to approve or reject booking requests, seeing each household's standing, so that every slot is decided once and the homeowner knows the outcome.

## Acceptance criteria (Option A, D7 Option B)

```gherkin
Feature: Booking approval

  Background:
    Given Paolo Aquino has the admin role
    And Carmela Cruz has the treasurer role

  Scenario: The queue
    Given 2 pending requests: Basketball Court Nov 28, 17:00–18:00 (Blk 5 Lot 1) and Function Room Dec 19, 13:00–17:00 (Blk 6 Lot 3)
    When Paolo opens Approvals → Bookings
    Then the tab reads "Bookings 2"
    And the Basketball Court request is listed first
    And each row shows amenity, date and slot, household, guests, purpose, fee + deposit and the household's standing

  Scenario: Approve a booking with a fee
    Given it is Dec 7, 2026 in Manila
    When Paolo approves the Function Room booking for Blk 6 Lot 3 on Dec 19, 13:00–17:00
    Then the button reads "Approving…" and is disabled until the save finishes
    And Paolo sees "Booking approved. The household has until Dec 9 to pay ₱3,500.00."
    And the homeowner gets the notification "Booking approved: Function Room, Dec 19, 13:00–17:00. Pay ₱3,500.00 by Dec 9 to keep it."
    And other homeowners see the slot as "Booked"

  Scenario: Approve a free booking
    When Paolo approves the Basketball Court booking with no fee
    Then the homeowner gets the notification "Booking approved: Basketball Court, Nov 28, 17:00–18:00."

  Scenario: The fee counts when its payment is approved (decision 2)
    Given the Function Room booking was approved on Nov 30
    And its ₱3,500.00 fee payment was approved by Carmela on Dec 2
    Then ₱2,500.00 counts in December's amenity fee collections
    And ₱1,000.00 is recorded as a deposit, not collections
    And November's collections don't include it

  Scenario: Approving a booking adds nothing to collections (decision 2)
    Given it is Dec 7, 2026 in Manila
    When Paolo approves the Function Room booking for Blk 6 Lot 3
    Then December's amenity fee collections are unchanged until the fee payment is approved

  Scenario: A slot can never be held twice
    Given an approved booking holds the Function Room on Dec 19, 13:00–17:00
    When any second request for that slot reaches the server
    Then it is refused
    And Approvals never shows two active bookings for one slot

  Scenario: Two staff decide the same request
    Given Paolo and Carmela both have the Function Room request on screen
    When Carmela rejects it and then Paolo presses "Approve"
    Then Paolo sees "Already rejected by Carmela Cruz."
    And the booking stays "Rejected"

  Scenario: The homeowner cancelled meanwhile
    Given the homeowner cancelled the request after Paolo opened the queue
    When Paolo presses "Approve"
    Then he sees "This request was cancelled by the homeowner."
    And the row leaves the queue

  Scenario: Double tap
    When Paolo taps "Approve" twice quickly
    Then the booking is approved once and one notification is sent

  Scenario: Overdue account warning (decision 5)
    Given Blk 9 Lot 4 has 2 overdue bills (REQ-018)
    Then its request shows "Delinquent · 2 months overdue"
    And Paolo can still approve or reject it
    And a household with no overdue bills shows "Good standing"

  Scenario: Reject with a reason
    When Paolo presses "Reject" on the Function Room request, picks "Slot is reserved for an HOA event" and presses "Reject"
    Then the homeowner sees "Rejected: Slot is reserved for an HOA event" under the booking
    And the homeowner gets the notification "Booking not approved: Function Room, Dec 19, 13:00–17:00. Slot is reserved for an HOA event."
    And the slot reads "Available" to every homeowner

  Scenario: A reason is required, and the dialog keeps it
    When Paolo presses "Reject" in the dialog with the reason empty
    Then he sees "Enter a reason. The homeowner will see it."
    Given he has typed a reason
    When he clicks outside the dialog
    Then the dialog stays open with his reason

  Scenario: A pay-by reminder
    Given an approved booking must be paid by Dec 9 and no fee has been submitted
    When it is 08:00 on Dec 9 in Manila
    Then the homeowner gets the notification "Reminder: pay ₱3,500.00 today to keep your Function Room booking on Dec 19."

  Scenario: Unpaid by the pay-by time (decision 3)
    Given an approved Function Room booking must be paid by Dec 9 and no fee has been submitted
    When the hourly booking check runs after 23:59 on Dec 9, Manila time
    Then the booking reads "Cancelled: Fee not submitted by Dec 9"
    And the slot reads "Available"
    And the homeowner gets the notification "Your Function Room booking on Dec 19 was cancelled because the fee wasn't submitted by Dec 9."
    And the admin office gets a notification

  Scenario: A fee submitted in time keeps the booking
    Given the homeowner submitted the fee on Dec 9 and the treasurer hasn't approved it yet
    When the hourly booking check runs after the pay-by time
    Then the booking stays "Approved" with "Fee pending approval"

  Scenario: A request nobody reviewed (decision 4)
    Given a Pickleball Court request for Nov 29, 07:00–08:00 is still pending
    When the hourly booking check runs after 07:00 on Nov 29, Manila time
    Then the booking reads "Rejected: The admin office didn't review this request in time."
    And the homeowner is notified

  Scenario: Upcoming approved bookings
    When Paolo opens Approvals → Bookings → Upcoming and picks "Function Room"
    Then he sees each approved Function Room booking from today on, with date, slot, household, guests and fee status

  Scenario: Nothing waiting
    Given no booking requests are pending
    Then the Bookings tab shows "No booking requests."

  Scenario: Board members and homeowners can't decide
    When a board member's or a homeowner's device sends an approval
    Then the request is refused
    And the booking stays "Pending approval"

  Scenario: Every decision is recorded
    When a booking is approved, rejected or cancelled by a check
    Then the activity log records who (or which check), which booking, the reason, and when
```

## Data changes

| What | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Decision: status, decided by, decided at, reason, pay-by (Manila date and time), fee status `due` | `bookings/{id}` | Refused unless still pending (`seenUpdatedAt`); reject deletes the slot lock in the same transaction; approve sets the lock's state to `booked` | `decideBooking(bookingId, decision, reason, seenUpdatedAt)` | Own household, staff |
| Automatic cancel and reject | `bookings/{id}`, `slotLocks/{key}` | Hourly scheduled job, `Asia/Manila`; only bookings with fee status `due` past pay-by, or pending past slot start; each in its own transaction, re-checking status | `bookingChecks` job | — |
| Reminder | `notifications` (REQ-011) | Once per booking, at 08:00 Manila on the pay-by day | `bookingChecks` job | Household members |
| Fee collections | `monthlyTotals/{period}.feesCentavos` | Added by `decidePayment` for kind `amenityFee` (extension owned by REQ-031), fee part only, in the period of the payment's approval; deposit kept separately. `decideBooking` never writes it | `decidePayment` | Reports (REQ-023) |
| Change records | `auditLog` | `booking.approved` / `rejected` / `autoCancelled` / `autoRejected`; ids only; actor is the staff uid or the job name | Functions | Board, treasurer |

## UX/UI notes

- **Accessibility:** standing shown as a pill with words ("Delinquent · 2 months overdue", "Good standing"), never colour alone; the reject dialog takes focus and returns it to the row; preset reasons are buttons that fill the reason field, which stays editable.
- **Consistency:** the same Approvals tabs, row layout, "Approve" / "Reject" labels and reject dialog as payments and vehicles; the homeowner sees the reason the same way as a rejected payment.
- **Mobile-first:** admins use desktops, but at phone width each request becomes a card with Approve and Reject at the bottom.
- **States:** empty ("No booking requests."), loading (row placeholders), error (stale decision, network), success toasts that say what happens next ("…has until Dec 9 to pay").
- **Forms:** the reject dialog doesn't close on a backdrop click and keeps the text on error.
- **Safe actions:** Approve and Reject show "Approving…" / "Rejecting…" and are disabled until done; the server refuses anything not still pending (CS-5). Messages say "notification", not "sent by SMS" (CS-12).
- **Stable layout:** the standing pill keeps its column width so rows don't shift as standings load.
- **Roles:** admin office and treasurer decide; board read-only; the function checks the role.

## Copy of record

| Where | Text |
|---|---|
| Tab and heading | Bookings {n} · Booking requests · Soonest first. · Upcoming |
| Row | {amenity} · {purpose} · {date} · {slot} · {name} · {lot} · {n} guests · ₱{fee + deposit} · Free · Delinquent · {n} months overdue · Good standing |
| Buttons | Approve (in flight: Approving…) · Reject (in flight: Rejecting…) |
| Success toasts | Booking approved. The household has until {date} to pay ₱{total}. · Booking approved. · Booking rejected. The slot is open again. |
| Reject dialog | Reject request · Reason shown to the homeowner · Reject · Cancel |
| Reject presets | Slot is reserved for an HOA event · Account has overdue dues · Guest count exceeds the limit |
| Errors | Already approved by {name}. · Already rejected by {name}. · This request was cancelled by the homeowner. · Enter a reason. The homeowner will see it. |
| Notifications to the homeowner | Booking approved: {amenity}, {date}, {slot}. Pay ₱{total} by {pay-by} to keep it. · Booking approved: {amenity}, {date}, {slot}. · Booking not approved: {amenity}, {date}, {slot}. {reason} · Reminder: pay ₱{total} today to keep your {amenity} booking on {date}. · Your {amenity} booking on {date} was cancelled because the fee wasn't submitted by {pay-by}. |
| Automatic reasons | Fee not submitted by {pay-by} · The admin office didn't review this request in time. |
| Empty | No booking requests. · No upcoming bookings for {amenity}. |

## Out of scope

- "Approve automatically" per amenity (Option B).
- Reserving slots for HOA events (REQ-030 out of scope).
- Email or SMS for booking decisions (backlog story 19 may add email).
- Refunds and deposit tracking.

## Open questions

| Question | Who decides |
|---|---|
| Decisions for the owner, rows 1–6 (row 3 depends on D7) | Owner, HOA board for D7 |
| Is the "Account has overdue dues" preset still wanted if REQ-034's pause is on? | Admin office |
| Office review time: is next working day realistic for every request, including weekends? This sets REQ-030's "requests close" hours | Admin office |

## Sol Arch review

*Sol Arch, 2026-11-29. Owner approved 2026-12-07: "Approve and merge".* Baseline: `main` at `280f017`, read in the worktree on branch `claude/s5-sa-review-32f86d`. There is no app code yet, so the only code read is the mock-up. Read:
- **Architecture:** SA-001 Final r6 §3 (`decideBooking`, scheduler jobs in `Asia/Manila`), §4.3 Flow 2, §4.4 item 2, §8.1, §8.3 (alerts), R-7, R-12 and R-15. ADR-004.
- **Standards and lessons:** CODING-STANDARDS (CS) 4, 5, 8, 9, 12, 14 and 15. LEARNINGS L-002, L-006 and L-007, plus L-008 and L-009 (branch `docs/sa-review-046-s4`).
- **Approved REQs:** REQ-002 (role table), REQ-003 (who reads `households`), REQ-006, REQ-011 (catalogue, deterministic ids), REQ-012 (check order, own-household refusal), REQ-025 (the pending-approvals count).
- **Drafts and reviews:** REQ-030, 031, 033 and 034, and the REQ-018 and REQ-023 reviews on `docs/sa-review-046-s4`.
- **Mock-up:** `aAppr()` (`index.html` 737–750), `approveBook` 1371, the `reject` dialog with its booking presets 1375, `pendingCounts()` 441. The BA's screens 32A–32D (`req-028-034-mockup.html` 589–598).

My REQ-031 review holds the booking states table and the fee-payment design. This review uses them.

| Searched for | Hits | Where, and what it shows |
|---|---|---|
| `decideBooking` | 9 | SA-001 (Flow 2 also writes fees to `monthlyTotals`), REQ-023, 031, 032, 033 |
| `bookingChecks` | 3 | This REQ only. No other job is named for bookings |
| `payBy` / `payByAt` | 1 / 0 | This REQ's Data changes only. Nothing defines it as a stored instant yet |
| `feesCentavos` | 11 | SA-001, REQ-023, 024, 031, 032, 039. All except SA-001 Flow 2 have `decidePayment` write it |
| "Slot conflict" | 1 | Mock-up `aAppr()` 750. REQ-032 drops it (correctly: the lock makes it impossible) |

**Verdict: Supports Option A, with changes.** One hourly job is enough, and it is safe to run twice or late, provided it selects bookings by their state ("everything past its pay-by time"), never by a time window ("what fell due in the last hour"). The changes are:
- `decideBooking` follows REQ-012's check order, so a retry and a stale screen behave the same way as for payments
- the same own-household refusal as REQ-012
- an exact pay-by rule
- the job leaves past bookings alone
- reasons stay out of the activity log, as for payments

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: the office approves every request | Yes | Moderate, 2–3 days | **Agree.** 2.5–3 days (Size below) |
| B: approve automatically, per amenity | Yes | About +0.5 day | Agree on cost and trigger. `requestBooking` would write `approved` and the pay-by fields directly, using the same helper as `decideBooking`, so nothing else changes |

#### Answers to the BA's points

1. **One hourly `bookingChecks` job: confirmed.** `onSchedule` every hour, time zone `Asia/Manila`. Three queries, each paged 100 at a time:

   | Check | Query | Index |
   |---|---|---|
   | Unreviewed | `status == 'pending' and slotStartAt <= now` | `bookings (status, slotStartAt)`. The same index serves the queue, soonest first |
   | Unpaid | `status == 'approved' and feeStatus in ['due', 'rejected'] and payByAt <= now` | `bookings (status, feeStatus, payByAt)` |
   | Reminder | `remindAt <= now` | Single field. Documents with `remindAt: null` never match a range filter, so only due reminders are read |

   - **One transaction per booking.** Each one re-reads the booking and checks the condition again before writing. A booking that was paid, cancelled or decided a second earlier is skipped.
   - **Repeat-safe.** Notifications use deterministic ids (`bookexp_{bookingId}_{uid}`, `bookrem_…`, `bookunrev_…`), created only if absent. The activity log id is `{action}_{bookingId}`. Setting `remindAt` to `null` in the same transaction makes a reminder go once.
   - **Missed runs.** The queries ask for everything overdue, so the next run catches up. A run that overlaps the previous one, or a scheduler retry, finds the bookings already done.
   - **Past bookings are left alone.** The unpaid check skips bookings whose `slotEndAt` has passed (possible only after a late void, REQ-031 change 10). It logs `booking.feeUnresolved` for the treasurer instead.
   - **Watching it.** The job writes `jobRuns/bookingChecks.lastRunAt`. An alert fires if that is older than 3 hours (SA-001 §8.3).
   - **Cost.** 24 runs × 3 queries is about 72 reads a day when nothing is due. One job, not three, so it adds a single scheduler job. I couldn't read Google's Cloud Scheduler pricing page on 2026-11-29; check the free job allowance there before go-live.
2. **"Within the hourly check" wording: acceptable. Don't run it more often.** In tests, call the job's handler with a given `now`, so nothing waits. The homeowner sees "Pay by Dec 9", meaning the end of that day. The slot reopens up to an hour after midnight, which costs nobody anything at that hour. Scenario wording: "When the booking check runs after the end of Dec 9, Manila time".
3. **C3: confirmed.** `decideBooking` writes no money total. Fees reach `feesCentavos` through `decidePayment`, in the month the treasurer approves the fee payment (REQ-031 answer 4, REQ-023 review). SA-001 Flow 2 needs the matching change (follow-up 1).
4. **Size:** 2.5–3 days (end of this review). BA: 2–3. Sizing review: 1.75–2.75.

#### Data and functions for Dev

**`decideBooking({bookingId, decision, reason, seenUpdatedAt})` checks in this order** (the same order as REQ-012, so a retry after a dropped connection works):
1. The caller holds the admin office or treasurer role (claim **and** `staff/{uid}`, read in the transaction, ADR-004) and is **not** a member of the booking's household. Otherwise, refuse.
2. The booking already carries this caller's same decision: return it as success and write nothing (the double tap).
3. The status isn't `pending`: return the conflict with `decidedByName`, or "This request was cancelled by the homeowner."
4. `updatedAt` differs from `seenUpdatedAt`: refuse as changed since the screen loaded.
5. Approve only: the slot has already started. Refuse with "This slot has already started. Reject it instead."
6. Decide.

| Item | Design |
|---|---|
| Approve | Lock `state: 'booked'` (after checking `lock.bookingId`). If fee + deposit > 0: `feeStatus: 'due'`, `payByAt`, `remindAt`. If free: `feeStatus: 'none'`, no pay-by. One notification per linked member. `booking.approved` in the log |
| Pay-by rule | `payByAt` = the earlier of: 00:00 Manila on the **third** day after the approval date (that is, the end of the second day), and `slotStartAt`. Approved Dec 7 → end of Dec 9. Worked out by `dates.js` from the server's clock. When the slot start is the earlier one, the copy shows a time: "Pay ₱3,500.00 by Dec 19, 1:00 PM" |
| Reminder rule | `remindAt` = 08:00 Manila on the pay-by day, only if that is after the approval and before `payByAt`. Otherwise `null`. `submitPayment` sets it to `null` (REQ-031). A rejected fee doesn't bring the reminder back |
| Reject | Reason required, 1–200 characters, trimmed. The lock is deleted if it points at this booking. `booking.rejected` in the log |
| Standing pill | The queue reads `households/{id}` for each household with a pending request (about one read per row; the admin office may read households, REQ-003). The pill uses `aging.isDelinquent` and `aging.overdue(openBills)` for the months, with the device's Manila date (L-009). It is never stored on the booking |
| Upcoming list | `bookings where amenityId == A and status == 'approved' and date >= today`, ordered by `date` then `slotStartAt`, 50 per page. Index `bookings (amenityId, status, date, slotStartAt)`. REQ-030's close dialog uses the same index with `status in ['pending', 'approved']` |
| Counts | Tab badge and REQ-025's tile: a `count()` query on `status == 'pending'` |
| Closed amenity | Approving a request for an amenity that is no longer bookable is allowed. The row shows "Closed for new bookings" so the office notices (REQ-030 keeps existing requests) |
| Activity log | `booking.approved`, `booking.rejected`, `booking.autoCancelled`, `booking.autoRejected`, `booking.feeUnresolved`. Actor: the staff uid, or `system:bookingChecks`. **Ids only. The reason stays on the booking**, as REQ-012 keeps a payment's reason off the log |

#### Required changes (BA to apply)

1. **Add the check order above to Data changes**, and add the scenario "Retry after a dropped connection: the same decision returns success, and one notification is sent".
2. **New owner decision (recommended: refuse):** staff can't decide a booking from their own household. This matches REQ-012 (payments) and the REQ-046 review. Add a scenario. If the admin office is one person, the treasurer decides.
3. **Approving after the slot started is refused.** Add a scenario with the copy above.
4. **Pay-by rule:** write the formula above into Data changes. Add the scenario "Approved the day before the slot": the pay-by time is the slot start, and the toast and notification show the time.
5. **Reminder:** "once per booking" is kept by `remindAt`. Say there is no reminder when the pay-by day is the approval day after 08:00, or when the fee was already submitted.
6. **Scenario "A request nobody reviewed":** "When the booking check runs after 07:00 on Nov 29" (answer 2).
7. **Past bookings:** the job doesn't cancel a booking whose slot has ended. It logs it for the treasurer.
8. **Scenario "Every decision is recorded":** remove "the reason" from the log. The reason stays on the booking (REQ-012's rule). The actor for the job is "Booking check".
9. **Board:** "board read-only" (UX notes, Roles) conflicts with REQ-031's Data changes, which give the board no booking read. Follow REQ-031 change 12. I recommend the board doesn't see this page.
10. **Notifications:** add this REQ's rows to REQ-011's catalogue, with ids `bookok_`, `bookno_`, `bookrem_`, `bookexp_` and `bookunrev_` + `{bookingId}_{uid}`. The office's "auto-cancelled" notice goes to each admin office member.
11. **Closed amenity:** add the "Closed for new bookings" marker on queue rows, and say approval is still allowed.
12. **Mock-up port note:** drop the "Payment ref." column and the "Approving checks for conflicts in the same slot." line from `aAppr()` (750). Under Option B neither applies.
13. **Watching the job:** add "the developer is alerted if the booking check hasn't run for 3 hours" under UX notes or Data changes, so QE plans for it.

#### Risks not covered

- **Weekend reviews.** Requests close 24 hours before (REQ-030). A Saturday 07:00 request made on Thursday may go unreviewed if the office is closed on Friday afternoon, and the job rejects it at 07:00. That is the BA's open question. The fix is in REQ-030's notice hours, not here.
- **Approve and cancel at the same moment.** Both run in transactions that read the booking. Firestore serializes them, and the second one retries and hits check 3 or 4. Emulator test: N parallel approve and cancel calls give exactly one outcome, and the lock matches it (CS-8).
- **A delinquent household approved anyway (decision 5).** Allowed by design. The pill reads the current standing, so it is never stale.
- **Copy (CS-12).** "Booking approved. The household has until {date} to pay" is true. "Notification", never "SMS".

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | Approve and Reject: in-flight flag, plus checks 2–4 in the transaction. Job: per-booking transaction, deterministic notification and log ids, `remindAt` cleared |
| Stale reference | `seenUpdatedAt`. The job re-checks inside each transaction. The standing pill is worked out on read |
| Deletes | Reject and auto-cancel delete the lock only if it points at this booking. Bookings are never deleted |
| Field written and never read | `payByAt` and `remindAt` are read by the job and My bookings. `decidedByName` is read by the conflict message. `booking.feeUnresolved` is read in the activity log by the treasurer |
| Schema and rules as a pair | Indexes (`status, slotStartAt`; `status, feeStatus, payByAt`; `amenityId, status, date, slotStartAt`) deploy before the job and the page |
| Shared helper | `dates.js` (pay-by, reminder) and `aging.js` (pill). Run their suites |
| Copy | Pay-by copy shows a time when capped at the slot start (change 4) |
| Existing data | None |
| Identity | Booking id. Households by id |
| Roles | Admin office and treasurer, claim plus `staff/{uid}`. Own household refused (change 2). Board and homeowners refused |
| Environments | The job runs per project. Staging has its own seed bookings |
| Secrets and PII | Purpose and names on staff screens only. Logs hold ids only |
| Network | Error state. A retry returns the same decision (check 2) |
| Scale and cost | About 72 job reads a day, plus one household read per queue row |
| Dependencies | None new. One more scheduler job |
| Observability | `jobRuns/bookingChecks.lastRunAt` alert. `booking.feeUnresolved` |

#### SA-001 follow-ups (recommended; SA-001 not edited)

1. §4.3 Flow 2, line 484: remove "fees go to monthlyTotals only when approved" from `decideBooking`. Fees are written by `decidePayment` (C3).
2. §3 Scheduler jobs: add the hourly `bookingChecks` (unreviewed, unpaid, reminders), with its heartbeat alert.
3. §4.2 indexes: the three `bookings` indexes above.

#### Size with mock-up reuse

**2.5–3 person-days with Claude Code** (BA: 2–3; REVIEW-sizing-reuse.md: 1.75–2.75). The rise is in the back end: the check order, the own-household rule, the pay-by and reminder rules, and a job that is safe to repeat, with its alert.

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.25 · 0.5 · 0 · 1.25–1.5 · 0.5–0.75
- **Reuses:**
  - **Port:** the Bookings tab of `aAppr()` at `index.html` 737–750 (tabs with counts at 739, request table), and the `reject` dialog with the booking presets at 1375 (the same dialog REQ-012 ports, shared). The standing pill from `aHo()` 761 is counted in REQ-018.
  - **Extend:** the Upcoming list (32C, `req-028-034-mockup.html` 594), "someone else decided first" (32D, 598), phone cards, empty and loading states, the closed-amenity marker.
  - **Back end:** `decideBooking`, `bookingChecks`, notifications, indexes.
  - **New UI:** none.
  - **Not reused (L-002):** `approveBook` 1371, which doesn't check the status.

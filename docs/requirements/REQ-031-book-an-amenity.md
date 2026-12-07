# REQ-031: Book an amenity

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-010 Amenity booking](../epics/EPIC-010-amenity-booking.md) |
| Backlog story | [31 Book an amenity](../backlog/BACKLOG.md#31-book-an-amenity) |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 31A–31F of the vehicles and amenities mockup. Repo copy: [req-028-034-mockup.html](../mockups/req-028-034-mockup.html). Not yet published as an artifact (main session to publish) |
| Architecture | SA-001 §3 (`requestBooking`: function), §4.2 (`amenities`, `bookings`, `slotLocks`), §4.3 Flow 2 (conflict-safe slot reservation), §4.4 item 3, R-7 (double booking), R-15 (time zone), CODING-STANDARDS CS-5, CS-8, CS-9. Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-030 (amenities), REQ-002, REQ-004, REQ-011 (notifications). With D7 Option B also REQ-007 (QR settings), REQ-010 (submit a QR payment) and REQ-012 (approve a payment). REQ-034 adds the booking pause to this screen |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft. r2, 2026-11-28: reconciled with REQ-010 (conflict C2: this REQ owns the amenity-fee extension of the payment flow; REQ-010 provides the `kind` field) and with REQ-023 and REQ-032 (conflict C3: a fee counts as collections when the treasurer approves its payment) |

## Owner decisions

Nothing below is approved yet. The right-hand column is the BA's recommendation. Row 1 is board decision **D7** (BACKLOG.md).

| # | Decision | Recommended |
|---|---|---|
| 1 | **D7: when the fee is paid.** Option A: with the request (mock-up). Option B: after the admin office approves. Option C: at the admin office | **B**. No refund is ever needed for a rejected request, and the money is checked by the treasurer like every other payment (REQ-002 decision 3: only the treasurer approves payments) |
| 2 | (Option B) Pay-by time | **End of the second day after approval, Manila time, or the slot's start if that is sooner.** A fee submitted before then keeps the booking while the treasurer checks it. Unpaid bookings are cancelled by REQ-032 |
| 3 | Fee and deposit in one payment | **Yes, one QR payment** for fee + deposit, recorded as two amounts. Only the fee counts as collections (glossary: deposits are never income) |
| 4 | What other homeowners see of a held slot | **Only "On hold" or "Booked"**: never the lot, name or purpose (RA 10173 proportionality) |
| 5 | Limits per household (number of upcoming bookings, slots per day) | **None in the app** until the board sets a rule (EPIC-010 open question) |
| 6 | Who owns the fee payment (r2, conflict C2 with REQ-010) | **This REQ owns it.** REQ-010 (R1) stores a `kind` on every payment (`dues` only) and refuses other kinds. This REQ adds, in R3: kind `amenityFee` in `submitPayment`, with booking id and a fixed fee + deposit amount; the "Pay fee" entry point on My bookings; the "Amenity fee" label and no dues allocation in the treasurer's Approvals (`decidePayment`, REQ-012); the fee total in collections (REQ-023 decision 5). REQ-010's reference-number check, screenshot and notifications are reused unchanged. REQ-010 and REQ-012 are not reopened for this |
| 7 | When a fee counts as collections (r2, conflict C3 with REQ-023 and REQ-032) | **In the month the treasurer approves the fee payment**, fee part only; the deposit never counts. This holds for D7 Option A and Option B, since in both the money is checked by the treasurer. Booking approval adds nothing to collections. Agrees with REQ-023 decision 5 and REQ-032 decision 2 |

## Problem

Booking the pool, function room or courts means visiting or messaging the office, and a slot can be promised twice. The mock-up greys out taken slots on screen only (`slotPanel`, `index.html` line 664) and its submit (`FORMS.book`, line 1446) doesn't check again, so two phones can hold the same slot (SA-001 R-7). It asks for the fee before approval, with no refund path when a request is rejected (backlog finding 7, D7). Since REQ-002 decided that only the treasurer approves payments, the mock-up's flow would also have the admin office accepting money it isn't allowed to check.

## Options

The slot hold is the same in every option: the server saves at most one active booking per amenity, date and slot (SA-001 Flow 2).

### Option A: Pay with the request (mock-up)

- **How it works:** the homeowner pays fee + deposit by QR, enters the reference number and requests the slot. The admin office approves the slot; the treasurer separately checks the money.
- **Cost:** moderate (S less than B: no pay-by step).
- **Honest downside:** every rejection or cancellation means a refund handled by hand, which the portal doesn't track. Two people check one booking (office for the slot, treasurer for the money), and a booking can be approved before anyone knows the payment arrived.

### Option B: Request first, pay after approval (recommended)

- **How it works:** the request holds the slot at no charge. When the admin office approves (REQ-032), the booking shows "Pay ₱3,500.00 by Dec 9" with a "Pay fee" button. The homeowner pays by the HOA QR code, enters the reference number and screenshot, and the payment goes to the treasurer's Approvals like any other payment, marked "Amenity fee" (REQ-010, REQ-012). A booking whose fee isn't submitted by the pay-by time is cancelled and the slot reopens (REQ-032).
- **Cost:** moderate to project (L): the request flow plus a pay-by state and an hourly check. The payment screen and approval are reused from R1.
- **Honest downside:** two steps for the homeowner, and a slot can sit held by someone who never pays until the pay-by time. A ₱150 pool slot goes through the same steps as the Function Room.

### Option C: Pay at the admin office

- **How it works:** the portal books the slot; the homeowner pays in cash or by QR at the office when they collect the key or before use; the treasurer records it.
- **Cost:** cheap in the app.
- **Honest downside:** brings back the office visit the story is meant to remove, adds cash handling, and fees don't reach collections unless someone types them in.

### Recommendation

**Option B.** It removes the refund problem at its source and keeps one place where money is checked. If the board later finds the two steps heavy for the courts and pool, a per-amenity "approve automatically" setting (REQ-032 Option B) makes them one step without changing how payment works.

## Story

As a homeowner, I want to pick an amenity, a date and an open slot and request it, then pay the fee once it's approved, so that I can reserve the pool, function room or courts without going to the office.

## Acceptance criteria (Option B, recommended decisions)

```gherkin
Feature: Booking an amenity

  Background:
    Given Juan Dela Cruz is a homeowner linked to Blk 4 Lot 12
    And it is 10:00 on Nov 27, 2026 in Manila
    And the Pickleball Court costs ₱200.00 per slot, allows 8 guests, takes requests up to 60 days ahead and closes requests 24 hours before a slot starts

  Scenario: Request an open slot
    Given the Pickleball Court has 07:00–08:00 open on Nov 29, 2026
    When Juan picks it, enters 4 guests and presses "Request booking"
    Then the button reads "Requesting…" and is disabled until the save finishes
    And he sees "Booking requested. The slot is on hold until the admin office approves it. You'll pay the fee after approval."
    And My bookings shows it as "Pending approval"
    And other homeowners see that slot as "On hold"
    And the admin office gets the notification "Blk 4 Lot 12 requested Pickleball Court on Nov 29, 07:00–08:00."

  Scenario: Two homeowners request the same slot
    Given Juan and Ana Reyes (Blk 2 Lot 7) both have 07:00–08:00 on Nov 29 open on screen
    When both press "Request booking" at the same moment
    Then exactly one booking is saved
    And the other sees "Someone just requested this slot. Pick another one."
    And that slot now shows "On hold" on their screen

  Scenario: Two people in the same household request the same slot
    Given Juan's household already requested 07:00–08:00 on Nov 29
    When another member of Blk 4 Lot 12 requests the same slot
    Then they see "Your household already requested this slot. See My bookings."
    And no second booking is created

  Scenario: Pressing twice, or again after the connection dropped
    When Juan taps "Request booking" twice quickly
    Then exactly one booking is created
    When his connection drops before the confirmation and he presses "Request booking" again
    Then he sees the same confirmation and still only one booking exists

  Scenario: Past dates, full days and the booking window
    Then dates before Nov 27, 2026 cannot be picked
    And dates after Jan 26, 2027 cannot be picked and read "Bookings open 60 days ahead"
    And a day with every slot taken reads "Fully booked"

  Scenario: Requests close 24 hours before the slot
    When Juan picks Nov 28
    Then 06:00–07:00 and 07:00–08:00 read "Closed for requests"
    And 16:00–17:00 reads "Available"

  Scenario: The calendar uses Manila time wherever the phone is
    Given Juan's phone is set to Dubai time, where it is 06:00 on Nov 27
    And it is 16:00 on Nov 26 on a phone set to Honolulu time
    Then on both phones the calendar treats today as Nov 27, 2026, as in Manila
    And slots are shown and checked in Manila time

  Scenario: Too many guests
    When Juan enters 12 guests for the Pickleball Court
    Then he sees "The Pickleball Court allows up to 8 guests."
    And "Request booking" saves nothing until he changes it
    When he enters 0 guests
    Then he sees "Enter at least 1 guest."

  Scenario: The fee is shown before requesting
    When Juan picks a Function Room slot
    Then he sees "Fee ₱2,500.00 + ₱1,000.00 refundable deposit = ₱3,500.00. You pay after the admin office approves."
    When he picks a free amenity
    Then he sees "No fee for this amenity."

  Scenario: The fee changed while the page was open
    Given Juan opened the Function Room at ₱2,500.00 and the treasurer has since changed it to ₱3,000.00
    When he presses "Request booking"
    Then he sees "The fee for the Function Room changed to ₱3,000.00. Check it and request again."
    And no booking is created

  Scenario: The amenity was closed while the page was open
    Given the Swimming Pool was made not bookable after Juan opened it
    When he presses "Request booking"
    Then he sees "The Swimming Pool isn't taking bookings right now. Pick another amenity."

  Scenario: Other households' bookings stay private
    Given Blk 6 Lot 3 holds the Function Room on Dec 19, 13:00–17:00
    When Juan views Dec 19
    Then the slot reads "On hold" with no name, lot or purpose
    And his device cannot read Blk 6 Lot 3's booking

  Scenario: Pay the fee after approval
    Given Juan's Function Room booking for Dec 19, 13:00–17:00 was approved on Dec 7
    Then My bookings shows "Approved" with "Pay ₱3,500.00 by Dec 9" and a "Pay fee" button
    When he presses "Pay fee", pays with the HOA QR code, enters reference number "4021 778 1190", attaches the screenshot and presses "Submit payment"
    Then he sees "Fee submitted. The treasurer will confirm it."
    And the booking shows "Fee pending approval"
    And the treasurer's Approvals lists a ₱3,500.00 payment marked "Amenity fee · Function Room, Dec 19"
    When the treasurer approves it (REQ-012)
    Then the booking shows "Fee paid · OR-00123"
    And ₱2,500.00 counts in amenity fee collections for the month of the treasurer's approval, and ₱1,000.00 as a deposit, not collections (decision 7, REQ-023)

  Scenario: Booking approval alone adds nothing to collections (decision 7)
    Given Juan's Function Room booking was approved on Dec 7
    And no fee payment for it has been approved
    When the treasurer opens Collections for December 2026
    Then the booking's fee is not listed

  Scenario: The amount can't be changed
    When Juan opens "Pay fee"
    Then the amount reads ₱3,500.00 and can't be edited

  Scenario: A reference number already used
    Given reference number "4021 778 1190" was already submitted for another payment
    When Juan submits it for his booking fee
    Then he sees the same refusal as a dues payment (REQ-010)
    And the booking still shows "Pay ₱3,500.00 by Dec 9"

  Scenario: The treasurer rejects the fee payment
    Given Juan's fee payment is rejected with "Amount does not match the screenshot"
    Then the booking shows "Fee rejected: Amount does not match the screenshot. Pay again by Dec 9."
    And "Pay fee" is available again

  Scenario: A free amenity needs no payment
    Given Juan's Basketball Court booking with no fee is approved
    Then the booking shows "Approved" with no "Pay fee" button

  Scenario: My bookings on a phone
    When Juan opens Book Amenities on a 375 px screen
    Then My bookings shows one card per booking with the amenity, date, slot, guests, amount and status
    And nothing on the page scrolls sideways

  Scenario: No bookings yet
    Given Blk 4 Lot 12 has never booked
    Then My bookings shows "No bookings yet. Pick an amenity above to start."

  Scenario: Loading
    When Juan opens Book Amenities on a slow connection
    Then the calendar and slots show placeholders until availability loads
    And no slot reads "Available" before availability has loaded

  Scenario: Offline
    Given Juan's phone has no connection
    Then "Request booking" is disabled and reads "You're offline. Connect to request a booking."

  Scenario: Network error
    When "Request booking" fails because of a network error
    Then he sees "Couldn't send your request. Check your connection and try again."
    And his slot, guests and purpose stay filled in

  Scenario: Only household members can book
    Given Teresa has only the board role
    Then her menu does not show "Book Amenities"
    And a booking request from her device, or from a person not linked to a household, is refused
```

**If the owner picks Option A** instead: the fee box reads "Pay with the HOA QR code on the Dues page, then enter the reference number here.", the request form gains a required reference number and screenshot, and the pay-by scenarios are replaced by "the fee payment appears in the treasurer's Approvals with the request". The fee still counts as collections only when the treasurer approves that payment (decision 7).

## Data changes

| What | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Booking: household, amenity, date (`YYYY-MM-DD`, Manila), slot key and label, guests, purpose (optional, up to 80 characters), fee and deposit (centavos, copied at request), status (pending / approved / rejected / cancelled), requested by, requested at, decided by, decided at, reason, pay-by, fee status (none / due / pending / paid / rejected), payment id, updated at | `bookings/{id}` (SA-001 §4.2) | Created only by `requestBooking`; refused if the amenity isn't bookable, guests are over the limit, the slot doesn't exist, the slot is outside the booking window (REQ-030), the fee differs from what the screen showed, or the slot is held | `requestBooking`; later REQ-032, REQ-033 functions; payment approval (REQ-012) sets fee status | Own household; admin office; treasurer |
| Slot hold | `slotLocks/{amenityId}_{date}_{slotKey}` (Flow 2; slot key per REQ-030 decision 4) | Created in the same transaction as the booking; the id **is** the slot, so a second create fails; holds amenity, date, slot key, state (held / booked) and booking id, **no household** (decision 4); deleted in the same transaction as any reject or cancel | Booking functions only | All signed-in members (availability); query by amenity and month |
| Amenity fee payment | `payments/{id}` (REQ-010) with kind `amenityFee` (**added by this REQ**; REQ-010 provides the `kind` field, decision 6), booking id, fee and deposit amounts | Not applied to dues bills; approval adds the fee part to `monthlyTotals/{period}.feesCentavos` in the approval's period and keeps the deposit separately (decision 7, REQ-023 decision 5); a void subtracts it in the void's period (REQ-014 decision 5) | Homeowner (`submitPayment`, extended here), `decidePayment` (REQ-012, extended here) | As REQ-010 |
| Notifications | `notifications` (REQ-011) | One per request to the admin office | `requestBooking` | Admin office |
| Change records | `auditLog` | `booking.requested`; ids only | Functions | Board, treasurer |

Proposed glossary change: **Fee** "counted as collections when its payment is approved" (instead of "when the booking is approved"), if Option B is chosen. New pills: **Fee due**, **Fee pending approval**, **Fee paid**, **Fee rejected**; booking statuses stay as the glossary lists them.

## UX/UI notes

- **Accessibility:** amenity choice is a labelled button group with `aria-pressed` (mock-up `.amen`); each calendar day has a label such as "Nov 29, 3 of 6 slots open" (mock-up `calendarHTML`); slots are a radio group whose state is in words ("Available", "On hold", "Booked", "Your booking", "Closed for requests"), not only grey; tap targets ≥ 44 px on the calendar at 375 px; errors announced.
- **Consistency:** "Booking", "Slot", "On hold", "Fee", "Deposit" from the glossary; the fee payment reuses REQ-010's payment screen and QR, not a second design; the same reject-reason display as payments.
- **Mobile-first:** steps run top to bottom at 375 px (amenity → date → slot and details → Request booking); the primary button is full width at the bottom of the form; My bookings is a card list on phones (backlog finding 2: the mock-up's table scrolls sideways).
- **States:** empty (no date picked: "Pick a date on the calendar to see open slots."; no bookings), loading (placeholders, never "Available" before data), error (taken, closed, fee changed, network), success (confirmation that says the slot is on hold, not booked), offline (button disabled with the reason).
- **Forms:** guests uses a numeric keyboard with the limit in the label ("Guests (up to 8)"); purpose optional; validate on blur; keep everything on error.
- **Safe actions:** "Request booking" and "Submit payment" show "Requesting…" / "Submitting…" and are disabled until done; the server refuses a second hold for the slot (CS-5, deterministic id).
- **Stable layout:** the fee box and the reference fields keep their space when switching between amenities with and without fees (hide with visibility, don't remove), so the button doesn't jump.
- **Roles:** only household members book; availability shows no other household's details. The function checks membership; the menu hiding it is not the protection.

## Copy of record

| Where | Text |
|---|---|
| Page heading and intro | Book Amenities · Pick an amenity, a date and an open slot. The admin office approves each request. |
| Steps | 1 · Choose an amenity · 2 · Pick a date · 3 · Choose a slot and confirm |
| Amenity button | {name} · ₱{fee} per slot (+ ₱{deposit} deposit) · Free · Up to {n} guests |
| Slot states | Available · On hold · Booked · Your booking · Closed for requests |
| Day states | Fully booked · Bookings open {n} days ahead |
| Form | Guests (up to {n}) · Purpose (optional) · Request booking (in flight: Requesting…) |
| Fee box | Fee ₱{fee} + ₱{deposit} refundable deposit = ₱{total}. You pay after the admin office approves. · Fee ₱{fee}. You pay after the admin office approves. · No fee for this amenity. |
| Success | Booking requested. The slot is on hold until the admin office approves it. You'll pay the fee after approval. |
| Errors | Someone just requested this slot. Pick another one. · Your household already requested this slot. See My bookings. · The {amenity} allows up to {n} guests. · Enter at least 1 guest. · The fee for the {amenity} changed to ₱{fee}. Check it and request again. · The {amenity} isn't taking bookings right now. Pick another amenity. · Couldn't send your request. Check your connection and try again. · You're offline. Connect to request a booking. |
| My bookings | Pending approval · Approved · Pay ₱{total} by {date} · Pay fee · Fee pending approval · Fee paid · {OR number} · Fee rejected: {reason}. Pay again by {date}. · Rejected: {reason} · Cancelled |
| Fee payment | Pay the booking fee · {amenity}, {date}, {slot} · Amount ₱{total} · Reference number · Screenshot of the confirmation · Submit payment (in flight: Submitting…) · Fee submitted. The treasurer will confirm it. |
| Treasurer's Approvals label | Amenity fee · {amenity}, {date} |
| Empty | Pick a date on the calendar to see open slots. · No bookings yet. Pick an amenity above to start. |
| Notification to the admin office | {lot} requested {amenity} on {date}, {slot}. |

## Out of scope

- Booking several slots in one request (each slot is its own booking, as in the glossary), recurring bookings and waitlists (EPIC-010).
- Limits per household (decision 5).
- Paying online through a payment gateway (EPIC-010).
- Recording deposit refunds (EPIC-010 open question).
- Booking pause for overdue accounts (REQ-034) and cancelling (REQ-033).

## Open questions

| Question | Who decides |
|---|---|
| D7 (decision 1) and the pay-by time (decision 2) | HOA board, with the owner |
| Decisions 3–7 | Owner |
| Is an official receipt issued for amenity fees, and how is the deposit acknowledged (D5)? | Treasurer, HOA board |
| What happens to a booking if its fee payment is rejected after the pay-by time has passed? Recommended: it is cancelled at that moment, with the reason, and the homeowner is notified | HOA board |
| Can tenants book (D3)? | HOA board |
| *Resolved in r2:* the conflict with REQ-010 and REQ-023 over amenity fees. REQ-010 now stores `kind` and points here (decision 6); REQ-023 decision 5 and REQ-032 decision 2 count the fee on payment approval (decision 7). REQ-012 is not revised: this REQ states the `amenityFee` behaviour of `decidePayment` | Owner (decisions 6–7) |

## Sol Arch review

*Sol Arch, 2026-11-29. Owner approved 2026-12-07: "Approve and merge".* Baseline: `main` at `280f017`, read in the worktree on branch `claude/s5-sa-review-32f86d`. There is no app code yet (no `web/`, `functions/` or `shared/` folder), so the only code read is the mock-up. Read:
- **Architecture:** SA-001 Final r6 §3, §4.2 (`AMENITIES`, `BOOKINGS`, `SLOT_LOCKS`, `PAYMENTS`, `RECEIPTS`, `MONTHLY_TOTALS`), §4.3 Flow 2, §4.4 items 2 and 3, §7, R-7, R-11, R-12, R-15 and §11.2. ADR-004 (role claim plus `staff/{uid}`) and ADR-005 (one project per environment).
- **Standards and lessons:** CODING-STANDARDS (CS) 3, 4, 5, 8, 9, 10, 12, 14 and 15. LEARNINGS L-002, L-006 and L-007, plus L-008 and L-009 from the unmerged branch `docs/sa-review-046-s4`.
- **Approved REQs and their reviews:** REQ-002, 004, 007, 009, 010, 011, 012, 013, 014 and 015.
- **Drafts:** REQ-030 and REQ-032 to 034. The Sol Arch reviews of REQ-018, 023, 024 and 046 on `docs/sa-review-046-s4`.
- **Plans:** RELEASE-PLAN D7, C2 and C3. The S5 rows of REVIEW-sizing-reuse.md. Test plans TC-09, TC-10 and TC-12 where they mention `amenityFee`.
- **Mock-up:** `oAmen()` (`index.html` 637–653), `calendarHTML()` 654–662, `slotPanel()` 664–675 (fee box 672), `FORMS.book` 1446–1449, the seed amenities 484–488, the "Next booking" tile 595, `feesIn()` 430. The BA's screens 31A–31F (`req-028-034-mockup.html` 574–586).

Greps behind the claims below (repo-wide, `docs/` and `index.html`):

| Searched for | Hits | Where, and what it shows |
|---|---|---|
| `slotIndex` | 4 | SA-001 (lock id) and REQ-030 (decision 4 replaces it). Nothing else depends on it |
| `slotKey` | 1 | This REQ only |
| `amenityFee` | 19 in 9 files | REQ-010 (allow-list `['dues']` in R1), REQ-023, 031–033, RELEASE-PLAN. Test plans: TC-09 G-9 (how a fee payment shows on the statement), TC-10 line 825 (`amenityFee` must be refused in R1), TC-12 G-7 |
| `kind` in REQ-014 | 0 | The approved void function has no `amenityFee` branch |
| `depositsCentavos` | 0 | Nothing records deposits received. REQ-023 and REQ-024 only say deposits are "held separately" and "not part of the fund summary" |
| `pendingCentavos` | 49 in 14 files | The household's **dues** pending total. Read by the statement (REQ-009), the dashboard (REQ-015) and the delinquent list (REQ-018) |
| `Next booking` | 6 | REQ-015 says the tile appears "with story 31". This REQ doesn't specify it |
| `config/features` | 34 | REQ-015's `bookings: false` flag. It hides tiles only |
| `refund` | 26 | Mock-up note "Deposit is refunded after inspection" (`index.html` 485), EPIC-010 open question. No REQ records a refund |

**Verdict: Supports Option B (D7), with changes.** SA-001 Flow 2's slot hold works as designed with two changes: the lock id uses the start-time slot key, and the booking id is made by the browser so a retry finds its own booking. The fee payment fits REQ-010 and REQ-012 as an extra `kind`, without changing their R1 behaviour. But it needs branches in **three** approved functions (`submitPayment`, `decidePayment` and `voidReceipt`), not two. Two money questions are still open:
- **Deposits.** Nothing records them, so REQ-024's bank check can never match once a deposit is held (risk 1).
- **D5.** Whether an official receipt is issued for a fee.

The REQ is a little bigger than estimated: 4.25–5 days.

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: pay with the request | Yes | 3.5–4 days | Feasible. Not recommended: every rejection becomes a refund the portal doesn't track, and the office decides a request whose money nobody has checked. The deposit problem (risk 1) stays |
| B: request first, pay after approval | Yes | 4–5 days | **Agree.** The only new moving parts are the pay-by fields and REQ-032's hourly check. 4.25–5 days (Size below) |
| C: pay at the office | Yes | Cheap | Feasible. Fees reach collections only if someone types them in, and it brings back cash handling. Not recommended |

**D7, my recommendation to the owner and board: Option B.** Trade-off: the homeowner takes two steps, and a slot sits held at no charge for up to two days after approval. In return, a rejection never needs a refund, and one person (the treasurer) checks all money.

#### Answers to the BA's points

1. **Availability: the calendar queries `slotLocks`, never `bookings`.**
   - Each lock holds `{amenityId, date, slotKey, state: 'held' | 'booked', bookingId}`. No household, name or purpose (decision 4).
   - The calendar keeps one live listener per visible month: `slotLocks where amenityId == A and date >= first and date <= last`. Index: `slotLocks (amenityId ASC, date ASC)`.
   - **Read cost is capped by the number of slots, not by households.** A full Pickleball month is at most 6 slots × 31 days = 186 reads; the Function Room is 93 (seed slots, `index.html` 485–487). Assume 60 calendar opens a day at about 50 reads each. That is about 3,000 reads a day against 50,000 free (SA-001 §7). At 10× households the opens grow tenfold, to about 30,000 reads. With every slot taken, that could pass the free tier. **Revisit at about 25,000 booking reads a day:** add one availability summary document per amenity and month, written in the same transaction. That means 1 read per open, at the price of more transaction retries per amenity and month.
   - **Rules:** members of any household (through `memberOf/{uid}`, REQ-016) and staff may read. Guards and accounts not linked to a lot are refused. No client writes.
   - **"Your booking":** the browser matches its own household's bookings to the lock ids. The lock never says whose it is.
   - SA-001 Flow 2 says "calendar reads bookings for the month". That must change (follow-up 3), or every homeowner would need read access to everyone's bookings.
2. **Retry by the same household: yes, through a booking id the browser makes.** This is REQ-010's payment-id pattern. The call is `requestBooking({bookingId, householdId, amenityId, date, slotKey, guests, purpose, seenFeeCentavos, seenDepositCentavos})`. Inside one transaction, in this order:
   1. The caller is a current member of `householdId` (`members/{hh}_{uid}`), the household is `active`, and `config/features.bookings` is true. Otherwise, refuse.
   2. `bookings/{bookingId}` already exists. If it is this caller's same request, return it as success: that is the dropped-connection retry. Otherwise, refuse.
   3. The booking pause (REQ-034), checked before the lock, so a paused household is never told "Someone just requested".
   4. Read `slotLocks/{amenityId}_{date}_{slotKey}`. If it points at a pending or approved booking of the same household: "Your household already requested this slot. See My bookings." Another household: "Someone just requested this slot. Pick another one." The server reads the lock's booking to tell which, so the lock itself still holds no household. If it points at a rejected, cancelled or missing booking (which should never happen), treat the slot as free, overwrite the lock and log `slotLock.repaired` (risk 4).
   5. Amenity checks: `active`, the slot exists, guests from 1 to `maxGuests`, the fee (answer 3) and the window (answer 5).
   6. Create the booking and the lock. Write the notifications and the audit entry.
3. **Changed fee: compare the amounts, not `updatedAt`.** The admin office's note edits also change `updatedAt` (REQ-030 decision 2). Refusing a request because of a note edit would be wrong. So compare `seenFeeCentavos` and `seenDepositCentavos` with the amenity. A lowered guest limit is caught by the guest check anyway. Copy the fee, deposit, amenity name, slot label, start and end onto the booking, so later amenity edits never change it.
4. **`amenityFee`: confirmed. Fees reach `feesCentavos` through `decidePayment`, not `decideBooking`.** This agrees with the REQ-023 review's answer on C3. This REQ owns an `amenityFee` branch in three approved functions (the C2 pattern). Their dues path is untouched:

   | Function | The `amenityFee` branch |
   |---|---|
   | `submitPayment` (REQ-010) | The allow-list becomes `['dues', 'amenityFee']`. The transaction reads `bookings/{bookingId}` and requires: same household, `status == 'approved'`, `feeStatus` `due` or `rejected`, and the time before `payByAt`. **The amount comes from the booking** (`feeCentavos + depositCentavos`). A different amount from the browser is refused. Sets the booking's `feeStatus: 'pending'`, `paymentId` and `updatedAt`. Copies `bookingId`, `bookingLabel` ("Function Room, Dec 19"), `feeCentavos` and `depositCentavos` onto the payment. **It does not touch `households.pendingCentavos`**, which is the dues pending total. The reference check, screenshot and `paymentRefs` are unchanged. Each treasurer gets the "Amenity fee submitted" notification |
   | `decidePayment` (REQ-012) | "Refuse unless `dues`" becomes the allow-list. The queue and the menu badge include `amenityFee` rows, tagged "Amenity fee · {label}". **Approve:** no dues allocation and no change to `paidCentavos`, `balanceCentavos`, `openBills` or `pendingCentavos`. Instead, `monthlyTotals/{approval period}.feesCentavos` goes up by the fee and `.depositsCentavos` by the deposit (new field, risk 1). The booking gets `feeStatus: 'paid'` (and `orNo` if D5 says yes). Approval is allowed even if the booking was cancelled meanwhile: the money arrived, and the booking stays cancelled. **Reject:** the booking gets `feeStatus: 'rejected'` and the reason. `paymentRefs` is freed as for dues. Pay-by: change 9 |
   | `voidReceipt` (REQ-014) | Takes the fee off `feesCentavos` and the deposit off `depositsCentavos` in the month of the void (L-008). No household totals change. The booking goes back to `feeStatus: 'rejected'` with the void reason (change 10). `paymentRefs` is kept, as for dues |
5. **Manila dates: confirmed, in `shared/domain/dates.js` (CS-9, R-15).** The slot helpers sit in `shared/domain/slots.js`, which the parallel REQ-030 review also names (`slotStart`, `lastBookableDate`), and they call `dates.js`. One module serves both REQs.
   - **Helpers:** `todayManila(now)`. `slotStartAt(date, slot)`, built from `${date}T${start}:00+08:00` (the Philippines has no daylight saving, but the helper still owns the offset). `requestWindow(amenity, now)`.
   - **The server refuses** when `date < today`, when `date > today + daysAhead`, or when `now > slotStartAt − noticeHours`.
   - **Unit-test table:**
     - 23:59:59 and 00:00:00 Manila
     - the exact notice boundary: for a 07:00 slot with 24 hours' notice, 06:59:59 the day before is allowed and 07:00:00 is refused
     - the last day of the window
     - the Dubai and Honolulu phones from the scenario
   - The browser uses the same helper to draw the calendar. The server's clock decides.
6. **Size:** 4.25–5 days (end of this review). BA: 4–5. The sizing review's 3.25–4.25 left out the void branch, the deposit total and the dashboard tile.

#### Booking states (for Dev and QE; REQ-032 to 034 use this table)

| From → to | Made by | Slot lock | Notes |
|---|---|---|---|
| (new) → `pending` | `requestBooking` (a household member) | Created, `held` | |
| `pending` → `approved` | `decideBooking` (admin office or treasurer, not of the booking's household) | `held` → `booked` | Sets `feeStatus` to `due` (amount > 0) or `none`, plus `payByAt` and `remindAt` |
| `pending` → `rejected` | `decideBooking` (staff, with a reason), or `bookingChecks` (slot started, never reviewed) | Deleted | |
| `pending` or `approved` → `cancelled` | `cancelBooking` (a household member, or staff with a reason), or `bookingChecks` (fee not submitted by the pay-by time) | Deleted | `cancelledByKind`: `household`, `office` or `system` |
| `rejected`, `cancelled` | Final | — | Never deleted (CS-15) |

**Fee status:** `none` (free) · `due` → `pending` (`submitPayment`) → `paid` (approve) or `rejected` (reject, or a void) → `pending` again (`submitPayment`).

"Past" is not a status. A booking whose `slotEndAt` has passed is shown as past when read (L-009), and no job rewrites it. Every writer of a booking also sets `updatedAt`. **Every lock delete first checks `lock.bookingId == this booking`** (the same rule as `paymentRefs` in REQ-010). A function can never free a slot that a newer booking holds.

#### Data and functions for Dev

| Item | Design |
|---|---|
| `bookings/{id}` | Id made by the browser. Fields: `householdId`, `amenityId`, `amenityName`, `date`, `slotKey`, `slotLabel`, `slotStartAt`, `slotEndAt` (timestamps), `guests`, `purpose` (0–80, trimmed), `feeCentavos`, `depositCentavos`, `status`, `feeStatus`, `paymentId`, `orNo`, `payByAt`, `remindAt`, `requestedBy`, `requestedAt`, `decidedBy`, `decidedByName`, `decidedAt`, `reason`, `cancelledBy`, `cancelledByKind`, `cancelledAt`, `updatedAt`. No client writes. Read: members of the household (their query must filter on `householdId`), admin office, treasurer. Board: change 12 |
| `slotLocks/{amenityId}_{date}_{slotKey}` | As answer 1. Written by functions only |
| Indexes | `slotLocks (amenityId, date)`. `bookings (householdId, date desc)` for My bookings, 20 per page with "Show more". REQ-032 adds its own |
| `monthlyTotals/{period}.depositsCentavos` | **New.** Deposits received in the month, minus deposits voided or refunded in the month. Not part of the fund formula. Read by REQ-024's bank check (risk 1) |
| Payment fields (`amenityFee`) | `bookingId`, `bookingLabel`, `feeCentavos`, `depositCentavos`, and `bookingStatus`. REQ-033's cancel and REQ-032's job keep `bookingStatus` current, so the treasurer's row shows "Booking cancelled" without one extra read per row |
| Receipt (if D5 issues an OR for fees) | Same gap-free series. `lines[]`: "Amenity fee: Function Room, Dec 19, 13:00–17:00" and "Refundable deposit". Also `kind`, `feeCentavos` and `depositCentavos`, as the REQ-023 review asked. REQ-013's PDF gets the two-line layout |
| Notifications (rows for REQ-011's catalogue) | "Booking requested": each admin office member and treasurer (both decide, REQ-032 decision 6), id `bookreq_{bookingId}_{uid}`. "Amenity fee submitted": each treasurer, id `feesub_{paymentId}_{uid}`, text "{lot} submitted an amenity fee of {amount} for {amenity}, {date}." "Fee approved" and "Fee rejected": each linked member, with their own wording. Use the dues wording "Receipt … is being prepared" only if D5 issues an OR |
| Activity log | `booking.requested` and `slotLock.repaired`. Payment actions as in REQ-010 and REQ-012, with `kind`. Ids only (CS-14) |
| Feature flag | `requestBooking` refuses while `config/features.bookings` is false, so a feature released in staging can't be called in production |
| Code shape | Each check is a small pure validator in `shared/domain/booking.js` that returns a refusal code. A lookup table maps codes to copy. Keeps every function at complexity 15 or less (S3776) and testable without the emulator |

#### Required changes (BA to apply)

1. **Data changes, Slot hold row:** the lock holds `amenityId`, `date`, `slotKey`, `state` and `bookingId`. It is deleted "only if it still points at this booking". Readable by household members and staff only, not by guards or unlinked accounts.
2. **Data changes, Booking row:** add `amenityName`, `slotLabel`, `slotStartAt`, `slotEndAt`, `payByAt`, `remindAt`, `cancelledByKind` and `orNo`. Say the id is made by the browser. Add the states table above, or point to it in this review.
3. **Scenario "Pressing twice…":** say the retry returns the same booking because the browser sends the same booking id.
4. **Decision 6:** add `voidReceipt` (REQ-014) to the functions this REQ extends. A void of a fee payment takes the fee and the deposit off in the void's month, and the booking reads "Fee rejected" (change 10). Add a scenario.
5. **Fee payment checks:** `submitPayment` takes the amount from the booking. It refuses a payment for a booking that isn't approved, is already paid or pending, is past its pay-by time, or belongs to another household. Add the scenario "Pay after the pay-by time": refused with "The pay-by time for this booking has passed."
6. **A fee payment is not a dues payment.** It doesn't change the household's dues pending total or balance. It doesn't appear in the dues Payments list or on the statement; it shows on My bookings. This answers TC-09 G-9. Add a scenario.
7. **Deposits:** add `monthlyTotals.depositsCentavos` to Data changes, and add a row to Owner decisions for deposit refunds (risk 1).
8. **D5 dependency (CS-12):** "Fee paid · OR-00123" and the "Receipt ready" notification assume an official receipt is issued. Mark them as depending on D5. Give the copy for the other answer ("Fee paid · approved Dec 8"). If the answer is yes, add a REQ-013 layout line.
9. **Open question "fee rejected after the pay-by time":** my recommendation for the board: a rejection or void within 24 hours before the pay-by time, or after it, moves `payByAt` to the end of the next Manila day, capped at the slot start. The notification gives the new date. A homeowner who paid on time is then not cancelled because the review came late.
10. **A void of a paid fee:** the booking reads "Fee rejected: {void reason}. Pay again by {date}.", with change 9's pay-by rule.
11. **"Next booking" dashboard tile:** REQ-015 says it arrives with story 31 (mock-up line 595). Specify it here: the soonest pending or approved booking from today, from the My bookings query with limit 1. Or move it to another REQ by name.
12. **Board access:** say whether the board reads bookings. I recommend not: nothing in EPIC-010 needs it, and it is a smaller privacy step (RA 10173 proportionality, DPO to confirm). REQ-032's "board read-only" then means the board doesn't see Approvals → Bookings.
13. **Notifications:** add the catalogue rows above to REQ-011. REQ-011 says each later REQ adds its own rows.
14. **Purpose:** trimmed, 0–80 characters, shown to the admin office and treasurer only, and rendered as text (CS-10).
15. **Feature flag:** a request is refused while bookings aren't released in that environment.
16. **Note for QE:** TC-10's case at line 825 (`amenityFee` refused) and TC-12 G-7 change in R3. Say so under Depends on, so QE plans the re-baseline.

#### Risks not covered

1. **Deposits and the bank check (cross-REQ: REQ-024, REQ-033).** REQ-024 compares the bank balance with Opening + Dues + Fees − Expenses. Deposits sit in the bank, so every month-close shows a difference while any deposit is held. Refunds happen at the office, outside the portal (REQ-033 decision 3, and out of scope here), so the portal can't say how much is held. A fee refunded after a cancellation also stays in collections. Choices for the owner and the treasurer:
   - (a) A small "Record refund" action for the treasurer on a booking, for the deposit and/or the fee. It writes a minus line in the month the refund is made (L-008), and REQ-024's bank check adds "Deposits held". About 0.75 day, as a small story in S5 or S6. **This is my recommendation**, since every Function Room booking ends in a deposit refund ("Deposit is refunded after inspection", `index.html` 485).
   - (b) Keep refunds outside the portal, and write a note at each close to explain the difference.
2. **Holding slots for free.** Under Option B a pending request costs nothing, and decision 5 sets no limit per household. One household could hold many slots until the office reviews. The office can reject. If this happens, a server-side cap (upcoming pending and approved bookings per household, counted in the transaction) costs about 0.25 day. Owner.
3. **Slot changes by the developer (cross-REQ: REQ-030 decision 1).** Locks are keyed by start time. A changed slot with a new start time doesn't collide with an old lock that overlaps it. The developer's script must refuse to change or remove a slot that has bookings from today on, and refuse overlapping slots within one amenity.
4. **A lock left behind.** If every writer uses one transaction, this can't happen. A bug would block a slot for good. `requestBooking` repairs it (answer 2), and the nightly reconciliation (R-11) checks lock against booking both ways and alerts, with ids only.
5. **Tenants (D3).** The membership check doesn't look at the relation. If D3 says tenants can't book, it is one more check.
6. **SonarQube and XSS.** Purpose and amenity names render through `lit-html` bindings (CS-10). The mock-up builds this page as an `innerHTML` string escaped with `esc()`. No regex on user input. Validators are kept small (Data and functions, "Code shape").

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | Request: in-flight flag, plus the browser-made booking id and the deterministic lock id. Fee: REQ-010's payment id, plus the `feeStatus` check in the transaction |
| Stale reference | The fee is compared at request time. The amenity, window and slot are re-read in the transaction. `submitPayment` re-reads the booking (status, pay-by, amount) |
| Deletes | Bookings are never deleted. Locks are deleted only by the booking that owns them, in the same transaction |
| Field written and never read | `remindAt` and `payByAt` are read by REQ-032's job. `bookingStatus` is read by the treasurer's row. `depositsCentavos` is read by REQ-024 (risk 1). `slotLabel` and `amenityName` are read by My bookings and the notifications |
| Schema and rules as a pair | Rules for `bookings` and `slotLocks` (no client writes) and the indexes deploy before hosting. The `submitPayment` and `decidePayment` branches deploy with them (CS-13) |
| Shared helper | `dates.js` (window and slot instants) and the payment functions are shared with R1. Run the REQ-010, 012 and 014 suites, which must still refuse kinds outside the list |
| Copy | "On hold" is true (the lock). "Fee paid · OR-…" depends on D5 (change 8). "You'll pay the fee after approval" is true under Option B |
| Existing data | None for bookings. R1 payments carry `kind: 'dues'` from day one (REQ-010), so no back-fill is needed |
| Identity | One active booking per amenity, date and slot, through the lock id. Household from `members/{hh}_{uid}`, never from the browser alone |
| Roles | Household members book. Board-only, guard and unlinked accounts are refused in the function. Bookings are readable by the household and staff only |
| Environments | `config/features.bookings` is checked by the function. Amenity seed data is per project |
| Secrets and PII | Locks carry no household. Purpose is staff-only. Logs hold ids only |
| Network | Offline: the button is disabled. A retry returns the same booking. A network error keeps the form filled in |
| Scale and cost | Calendar reads are capped by slots (answer 1). Revisit at about 25,000 a day |
| Dependencies | None new |
| Observability | `slotLock.repaired` log, plus the nightly lock-and-booking reconciliation alert |

#### SA-001 follow-ups (recommended; I have not edited SA-001)

1. §4.2 `AMENITIES`: slots become `{key, label, start, end}`. Add `daysAhead`, `noticeHours`, `note`, `updatedAt` and `updatedBy`.
2. §4.2 `BOOKINGS` and `SLOT_LOCKS`: the fields above. The lock id becomes `amenityId_date_slotKey`. Remove `ref` from bookings, because the payment holds it.
3. §4.3 Flow 2: the browser makes the booking id. The calendar reads `slotLocks`, not `bookings`. Fee amounts are checked. The pause uses `aging.isDelinquent` (REQ-034). Fees reach `monthlyTotals` through `decidePayment` (C3). A lock is deleted only if it points at its booking.
4. §4.2 `PAYMENTS`: add `kind` and `bookingId`. `MONTHLY_TOTALS`: add `depositsCentavos`.
5. §7: the calendar read cost, capped by slots, with the revisit trigger at about 25,000 reads a day.

#### Size with mock-up reuse

**4.25–5 person-days with Claude Code**, plus 0.25–0.5 if D5 issues an OR for fees (BA: 4–5; REVIEW-sizing-reuse.md: 3.25–4.25). The rise is in the back end: the void branch, the deposit total, the browser-made id and the lock repair, plus the dashboard tile.

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.75 · 0.75 · 0 · 2–2.5 · 0.75–1
- **Reuses:**
  - **Port:** from `oAmen()` at `index.html` 637–653, the step labels, the amenity buttons with `aria-pressed` and My bookings. `calendarHTML()` 654 (grid, per-day `aria-label`, legend). `slotPanel()` 664 (slot radios, guests, purpose, fee box at 672). The "Next booking" tile at 595. REQ-010's QR payment screen (built in S3, no cost here).
  - **Extend:** phone cards with fee states and "Pay fee" (31C–31D, `req-028-034-mockup.html` 576–584), the window and notice states, "slot just taken", loading and offline (31F, 586), and Manila "today".
  - **Back end:** `requestBooking`, the window helpers in `dates.js`, rules and indexes, the three payment branches, `depositsCentavos`, notifications.
  - **New UI:** none.
  - **Not reused (L-002):** `FORMS.book` 1446 and the calendar's `S.bookings` filters. `feesIn()` 430, which counts fees at booking approval (C3).

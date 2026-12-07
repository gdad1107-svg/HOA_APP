# REQ-034: Pause booking for accounts with overdue dues

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-010 Amenity booking](../epics/EPIC-010-amenity-booking.md) |
| Backlog story | [34 Pause booking for accounts with overdue dues](../backlog/BACKLOG.md#34-pause-booking-for-accounts-with-overdue-dues) |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 34A–34B of the vehicles and amenities mockup. Repo copy: [req-028-034-mockup.html](../mockups/req-028-034-mockup.html). Not yet published as an artifact (main session to publish) |
| Architecture | SA-001 §4.3 Flow 2 (`requestBooking` reads `households/{hh}.standing` and refuses if delinquent and the setting is on), §4.2 (`households.standing`, `overdueCount` kept by functions; `config/settings`). Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-031, REQ-018 (delinquent accounts: what "overdue" means and the shared on-read standing rule, decision 5), REQ-012 (payment approval updates standing), REQ-007 (settings page), REQ-006 (activity log). Board decision D2 (grace period) changes when an account becomes overdue |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft. r2, 2026-11-28: reconciled with REQ-018 (conflict C4): the pause uses REQ-018's on-read standing rule (unpaid due dates against today in Manila), not a stored standing that goes stale at midnight |

## Owner decisions

Nothing below is approved yet. The right-hand column is the BA's recommendation.

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (a setting the server enforces on new requests) or B (no setting: the office rejects by hand, using REQ-032's standing pill and the "Account has overdue dues" preset) | **A, if the board confirms the rule exists** in the by-laws or a board resolution. If not, B costs nothing more and this REQ is dropped (as EPIC-010's slicing already allows) |
| 2 | Default when the portal goes live | **Off.** The mock-up has it on (`blockDelinquent:true`, line 527); turning it on is the board's act, done by the treasurer, and recorded |
| 3 | Bookings made before the household became overdue | **Kept.** The pause stops new requests only; the office sees the standing on pending requests (REQ-032 decision 5) |
| 4 | A payment that is submitted but not yet approved | **Does not lift the pause.** The page says so, so the homeowner knows to wait rather than pay twice |
| 5 | How "delinquent" is decided at the moment of a request (r2, conflict C4 with REQ-018) | **REQ-018 decision 5's rule, worked out at that moment**: `requestBooking` reads the household's `oldestUnpaidDue` inside its transaction and compares it with today in Manila minus the grace period, using the same `shared/domain` rule as the delinquent list. The banner uses the same rule in the browser. A stored `standing` is not read, so the pause starts the day a bill falls overdue and lifts the moment a payment approval clears it, with no daily job |

## Problem

Some HOAs suspend amenity use for members with unpaid dues. Applied by hand, the rule is uneven: one household gets rejected after requesting, another slips through. In the mock-up the check exists (`FORMS.book`, `index.html` line 1447) but only in the browser, so it can be bypassed, and it reads a balance the browser computes itself.

Whether this HOA has the rule, and what "overdue" means with a grace period (D2), is not yet known. The legal basis for suspending amenity use is **not verified** here; the board should confirm it against its by-laws.

## Options

### Option A: A setting enforced by the server (recommended if the rule exists)

- **How it works:** Settings → Dues & billing has "Pause amenity booking for households with overdue dues". When it's on, a delinquent household (REQ-018) sees "Booking is paused for your account" on Book Amenities, can still look at the calendar, and can't request; the server refuses a request from a delinquent household regardless of what the screen shows.
- **Cost:** cheap: SA-001 Flow 2 already reads the standing in `requestBooking`; this adds the setting, the banner and tests.
- **Honest downside:** depends on standing being right. If a payment is approved late, the household stays paused until it is.

### Option B: No setting; the office decides

- **How it works:** delinquent households can request; the office sees "Delinquent" on the request (REQ-032) and rejects with the preset reason if the board's rule applies.
- **Cost:** nothing beyond REQ-032.
- **Honest downside:** homeowners learn after requesting; the rule depends on who is on duty.

### Recommendation

**Option A, defaulted off**, built only once the board confirms the rule. It applies the rule the same way to everyone and tells the homeowner before they try.

## Story

As a treasurer, I want a setting that pauses amenity booking for households with overdue dues, so that the board's rule is applied the same way to everyone.

## Acceptance criteria (Option A)

```gherkin
Feature: Booking pause for overdue accounts

  Background:
    Given Carmela Cruz has the treasurer role
    And Grace Lim is a homeowner linked to Blk 9 Lot 4

  Scenario: Turn the pause on
    Given "Pause amenity booking for households with overdue dues" is off
    When Carmela ticks it and presses "Save settings"
    Then she sees "Settings saved. Households with overdue dues can't request bookings until they're current."
    And the activity log records who turned it on and when

  Scenario: A delinquent household sees the pause
    Given the pause is on
    And Blk 9 Lot 4 has a bill that is overdue (REQ-018)
    When Grace opens Book Amenities
    Then she sees "Booking is paused for your account" with "Your account has overdue dues. Settle the balance to book amenities again." and "Go to Dues"
    And she can still look at the calendar and slots
    And "Request booking" is disabled

  Scenario: The server refuses even if the screen didn't
    Given the pause is on and Blk 9 Lot 4 is delinquent
    When a booking request from Grace's device reaches the server
    Then it is refused with "Booking is paused for your account. Settle your overdue dues to book."
    And no slot is held

  Scenario: The pause starts the day a bill falls overdue, with nothing else saved (decision 5)
    Given the pause is on and the grace period is 0 days
    And Blk 9 Lot 4's only unpaid bill is November 2026, due Nov 30, 2026
    And nothing has been billed, approved or voided for Blk 9 Lot 4 since
    When Grace requests a booking at 11:00 PM on Nov 30, 2026 Manila time
    Then it is saved as "Pending approval"
    When she requests another booking at 12:01 AM on Dec 1, 2026 Manila time
    Then it is refused with "Booking is paused for your account. Settle your overdue dues to book."

  Scenario: A payment waiting for approval
    Given the pause is on and Grace submitted a payment that covers her overdue bills
    And the treasurer hasn't approved it yet
    When Grace opens Book Amenities
    Then she also sees "Your payment is waiting for approval. Booking resumes once it's approved."

  Scenario: Booking resumes after payment
    Given the pause is on and Blk 9 Lot 4 is delinquent
    When the treasurer approves a payment that leaves no bill overdue
    And Grace opens Book Amenities
    Then she sees no pause message and can request a booking

  Scenario: A partial payment leaves the pause on
    Given Blk 9 Lot 4 has two overdue bills
    When a payment covering only the older bill is approved
    Then Grace still sees "Booking is paused for your account"

  Scenario: Existing bookings are kept (decision 3)
    Given Blk 9 Lot 4 has an approved Function Room booking on Dec 19
    When Blk 9 Lot 4 becomes delinquent with the pause on
    Then the Dec 19 booking stays "Approved"
    And Grace can still cancel it

  Scenario: The pause is off
    Given the pause is off and Blk 9 Lot 4 is delinquent
    When Grace requests a booking
    Then it is saved as "Pending approval"
    And the office sees "Delinquent" on the request (REQ-032)

  Scenario: Turning the pause off
    Given the pause is on and Grace is paused
    When Carmela unticks the setting and saves
    Then Grace can request a booking the next time she opens Book Amenities

  Scenario: Only the treasurer changes the setting
    When an admin office or board member's device sends a change to the pause setting
    Then the request is refused
```

## Data changes

| What | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Pause setting, on its own "Amenity booking" card in Settings | `config/settings.blockDelinquentBooking` (boolean; SA-001 Flow 2 calls it `blockDelinquent`) | Default false (decision 2); treasurer only | Treasurer (client write checked by rules) | `requestBooking`; household members (to show the banner) |
| Household standing | `households/{id}.oldestUnpaidDue` (REQ-018) and settings `graceDays` | Kept by the bill, approve and void functions (REQ-008, REQ-012, REQ-014); not written here. Delinquent is worked out at read time against today in Manila by REQ-018's shared rule (decision 5). `standing` / `overdueCount` (SA-001 §4.2) are not read | Functions | `requestBooking` (in its transaction), household members (banner) |
| Pending payment hint | Existing `payments` query for the household (REQ-010) | — | — | Book Amenities |
| Change records | `auditLog` | `settings.updated` with before and after; ids only | Trigger | Board, treasurer |

## UX/UI notes

- **Accessibility:** the pause banner is a status message with a heading, read before the calendar; "Request booking" is disabled with its reason in text next to it, not only greyed.
- **Consistency:** on screen the words are "Booking is paused for your account" (glossary: **booking pause**). The setting's label changes from the mock-up's "Block amenity booking…" to "Pause amenity booking…" to match. The R1 dashboard's overdue alert (REQ-015) uses the same phrase when the pause is on.
- **Mobile-first:** the banner sits at the top of Book Amenities at 375 px with "Go to Dues" as a full-width button.
- **States:** paused, paused with a payment waiting, not paused. Loading: the banner area keeps its space until standing loads, so the page doesn't jump.
- **Safe actions:** the setting is a single checkbox on its own "Amenity booking" card in Settings (the mock-up had it under Dues & billing; REQ-007 leaves it to this REQ); "Save settings" shows "Saving…".
- **Roles:** treasurer changes it; everyone else is refused by rules. The server check is the protection, not the disabled button.

## Copy of record

| Where | Text |
|---|---|
| Setting | Pause amenity booking for households with overdue dues · Households with overdue dues can look at the calendar but can't request bookings. Existing bookings stay. |
| Saved | Settings saved. Households with overdue dues can't request bookings until they're current. |
| Banner | Booking is paused for your account · Your account has overdue dues. Settle the balance to book amenities again. · Go to Dues |
| Payment waiting | Your payment is waiting for approval. Booking resumes once it's approved. |
| Server refusal | Booking is paused for your account. Settle your overdue dues to book. |

## Out of scope

- Pausing other services (vehicle stickers, guest passes, certificates) for delinquent households.
- Cancelling existing bookings when a household becomes delinquent (decision 3).
- Defining "overdue" and the grace period (REQ-018, D2).

## Open questions

| Question | Who decides |
|---|---|
| Decisions for the owner, rows 1–5 | Owner |
| Does the HOA's by-laws or a board resolution allow suspending amenity use for unpaid dues? (Not verified by the BA.) | HOA board |
| D2: grace period before a bill counts as overdue | HOA board |

## Sol Arch review

*Sol Arch, 2026-11-29. Owner approved 2026-12-07: "Approve and merge".* Baseline: `main` at `280f017`, read in the worktree on branch `claude/s5-sa-review-32f86d`. There is no app code yet, so the only code read is the mock-up. Read:
- **Architecture:** SA-001 Final r6 §3, §4.2 (`households.standing`, `overdueCount`, `config/settings`), §4.3 Flow 2 (line 474) and R-15.
- **Standards and lessons:** CODING-STANDARDS (CS) 3, 5, 8, 9 and 12. LEARNINGS L-002 and L-006, plus L-009 (branch `docs/sa-review-046-s4`).
- **Approved REQs:** REQ-004 (`setInviteExpiry`: a callable keeps field-level rules off the shared `config/settings` and writes its audit entry atomically), REQ-007 (`config/settings` has a closed key list), REQ-012 (`pendingCentavos` is the dues pending total), REQ-015 (dashboard overdue alert).
- **Drafts and reviews:** **the REQ-018 review on `docs/sa-review-046-s4`**, whose answer 1 decides how this REQ works. The drafts REQ-031 and 032.
- **Mock-up:** the pause alert in `oAmen()` (`index.html` 641–644), `FORMS.book` 1447, the setting in `aSet()` 871, the dashboard line 592, `blockDelinquent:true` in the seed settings 527. The BA's screens 34A–34B (`req-028-034-mockup.html` 605–606).

| Searched for | Hits | Where, and what it shows |
|---|---|---|
| `blockDelinquent` | 15 | SA-001 Flow 2, this REQ (as `blockDelinquentBooking`), mock-up (527, 592, 641, 871, 1447, 1469) |
| `oldestUnpaidDue` | 13 | REQ-018, 034, 035 only. **No approved REQ writes it yet** (REQ-008, 012, 014): see the REQ-018 review's risk "R1 data before R2 ships" |
| `households/{hh}.standing` | 1 | SA-001 line 474. To be replaced (follow-up 1) |
| `setInviteExpiry` | 10 | REQ-004 and TC-04. The precedent for a callable writing `config/settings` |
| `config/settings` | 20+ | Readable by every signed-in user (REQ-036 and 038 rely on it). REQ-007 r5: closed key list, "later booking-pause keys" to be added |

**Verdict: Supports Option A, defaulted off, with changes.** The C4 divergence is **confirmed**, as in the REQ-018 review's answer 1: no stored `standing`. `requestBooking` reads `households/{hh}.oldestUnpaidDue` and `config/settings.graceDays` inside its transaction. It applies `aging.isDelinquent` at the **server's** Manila date. That adds no reads, because the function already reads both documents. My changes are:
- the setting is written through a callable that logs the change in the same step, following REQ-004's precedent
- the "payment waiting" hint reads a number already on the household and promises only what it can deliver
- `oldestUnpaidDue` must exist before this ships

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: a setting the server enforces | Yes | Cheap | **Agree, defaulted off**, and built only if the board confirms the rule. 0.75–1 day |
| B: no setting; the office rejects by hand | Yes | None beyond REQ-032 | Agree. If the board can't point to a by-law or resolution, B is the honest choice |

#### Answers to the BA's points

1. **Diverges from SA-001 (C4): confirmed.** Inside `requestBooking`'s transaction, after the membership and feature checks and **before the slot lock is read** (REQ-031 answer 2, step 3):

   `paused = settings.blockDelinquentBooking === true && aging.isDelinquent(hh, aging.cutoff(todayManila(serverNow), settings.graceDays ?? 0))`

   - **A paused household holds no slot**, and is never told "Someone just requested".
   - **Boundary tests** (Vitest on `aging.js` and the emulator on the function, at the server's time, R-15):
     - grace 0, due Nov 30: 23:59:59 Nov 30 allowed, 00:00:00 Dec 1 refused
     - grace 5: 23:59:59 Dec 5 allowed, 00:00:00 Dec 6 refused
   - **A payment approved at the same moment.** `decidePayment` writes `oldestUnpaidDue` on the same household document. Firestore serializes the two transactions, so a request that commits after the approval sees the cleared date.
   - **Nothing reads a stored answer.** No daily job, and no `standing` field (L-009).
2. **Setting name: `blockDelinquentBooking`.** It is more specific than Flow 2's `blockDelinquent`, and SA-001 follows (follow-up 2). **Written by a callable, `setBookingPause({on, seenUpdatedAt})`**: treasurer only (claim and `staff/{uid}`). It writes the key and a `settings.updated` log entry (key, old value, new value) in one transaction. That is REQ-004's reasoning for `setInviteExpiry`. REQ-007's closed key list gains the key, with no client write. That replaces this REQ's "client write checked by rules" and "trigger".
3. **Size:** 0.75–1 day (end of this review). BA: 0.5–1. Sizing review: 0.5–0.75.

#### Data and functions for Dev

| Item | Design |
|---|---|
| Server check | As answer 1, in `requestBooking`. Refusal code `paused`, with the server refusal copy |
| Banner | The browser computes the same expression from `households/{hh}` (members read it), `config/settings` (every signed-in user reads it) and the device's Manila date. It re-checks when the Manila date changes while the page is open, and on the household listener (an approval lifts it at once). The server still decides |
| "Payment waiting" hint | From `households.pendingCentavos` (dues only, REQ-012; amenity fees never touch it, REQ-031 change 6). **No `payments` query.** If `pendingCentavos >= aging.overdue(openBills, cutoff).centavos`: "Your payment is waiting for approval. Booking resumes once it's approved." Otherwise: "Your payment is waiting for approval. It doesn't cover all your overdue dues." (CS-12: the first text is only shown when it can be true) |
| Setting | `config/settings.blockDelinquentBooking`, boolean, default `false`. Written by `setBookingPause` only |
| Dashboard | The REQ-015 overdue alert adds "Amenity booking is paused until your account is current." when the setting is on (mock-up 592) |
| Activity log | `settings.updated` with `key`, `old` and `new`. Ids only |

#### Required changes (BA to apply)

1. **Data changes, Pause setting row:** "Written by `setBookingPause` (treasurer), which saves the setting and its activity-log entry in one step; no client write" in place of the client write and trigger. Also add the key to REQ-007's closed key list.
2. **Say the pause is checked before the slot**, so a paused request never holds or reveals a slot. The scenario "The server refuses even if the screen didn't" already says "no slot is held". Add "and the pause message is shown, not 'Someone just requested this slot'".
3. **Payment waiting:** use the two texts above, and add the scenario "A pending payment that doesn't cover the overdue bills". Data changes: "from `households.pendingCentavos`", not "Existing `payments` query".
4. **Add a grace-period boundary scenario** (grace 5: allowed on Dec 5 at 11:59 PM, refused on Dec 6 at 12:00 AM), next to the grace-0 one.
5. **Add the scenario "The banner appears at midnight with the page open"**, the same as REQ-018 change 7.
6. **Decision 3:** add that **pending** requests made before the household fell overdue also stay. The office sees the standing (REQ-032 decision 5).
7. **REQ-015 is approved.** List the dashboard alert line as a change this REQ owns to REQ-015 (the C2 pattern), with a scenario, for the owner to approve.
8. **Depends on:** "REQ-012 (payment approval updates standing)" becomes "REQ-008, REQ-012, REQ-014 and REQ-046 write `oldestUnpaidDue` (REQ-018 review)". If R1 ships without it, a one-off back-fill must run before R3. Name it.
9. **Header, Architecture row:** point at the REQ-018 review's answer 1 and SA-001 follow-up 2 there, instead of "reads `households/{hh}.standing`".

#### Risks not covered

- **A wrong phone clock.** The banner can be wrong either way if the phone's date is off. The server decides, and its refusal copy says what to do. Acceptable.
- **The treasurer's own household.** The only person who can turn the pause off is the treasurer, who may be behind on dues too. The activity log records it. I recommend a notification to each board member when the setting changes (one catalogue row in REQ-011, the same pattern as "QR code replaced"). Owner decides; about 0.1 day.
- **Legal basis.** Not verified (the BA's note). This is the board's call, before the setting is ever turned on.
- **Every reader uses the helper.** No `dueDate < today` anywhere outside `aging.js` (REQ-018 review). Code review checks it.

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | Setting: in-flight flag, plus `seenUpdatedAt` in `setBookingPause`. The pause itself only refuses |
| Stale reference | Worked out on read at the server's date. Nothing stored goes stale (L-009) |
| Deletes | None |
| Field written and never read | `blockDelinquentBooking` is read by `requestBooking`, the banner and the dashboard. `standing` and `overdueCount` are not used (REQ-018 review) |
| Schema and rules as a pair | The key is added to REQ-007's closed list with no client write. The callable deploys before the settings card |
| Shared helper | `aging.js` and `dates.js`, shared with REQ-015, 018, 020, 035 and 038. Run every suite |
| Copy | "Booking resumes once it's approved" only when the pending payment covers the overdue amount (change 3) |
| Existing data | `oldestUnpaidDue` must exist on every household (change 8). The setting defaults to off, so nothing changes at release |
| Identity | Household id |
| Roles | Treasurer changes the setting (callable checks the role). Everyone else is refused |
| Environments | Per project. Staging can turn it on with fake households |
| Secrets and PII | The banner shows only the household's own state. Logs hold ids only |
| Network | The banner area keeps its space until the household loads. The server decides on request |
| Scale and cost | No extra reads: same two documents `requestBooking` already reads |
| Dependencies | None new |
| Observability | `settings.updated` log. Board notification (recommended above) |

#### SA-001 follow-ups (recommended; SA-001 not edited)

1. §4.3 Flow 2, line 474: as the REQ-018 review's follow-up 2. Read `oldestUnpaidDue` and `graceDays`, apply `aging.isDelinquent` at the server's Manila date, **before** the slot lock.
2. §4.2 `CONFIG`: name `blockDelinquentBooking` (not `blockDelinquent`), written by `setBookingPause`.

#### Size with mock-up reuse

**0.75–1 person-day with Claude Code** (BA: 0.5–1; REVIEW-sizing-reuse.md: 0.5–0.75). The rise is the callable with its log entry, the two-text hint and the boundary tests.

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.25 · 0.25 · 0 · 0.25 · 0.25
- **Reuses:**
  - **Port:** the "Booking is paused for your account" alert in `oAmen()` at `index.html` 644 (with "Go to Dues"), the checkbox in `aSet()` at 871 (relabelled, moved to its own card), and the dashboard line at 592.
  - **Extend:** the payment-waiting hint (34A, `req-028-034-mockup.html` 605) and the settings card (34B, 606).
  - **Back end:** the check in `requestBooking`, plus `setBookingPause`. `aging.js` is counted in REQ-015 and REQ-018.
  - **New UI:** none.
  - **Not reused (L-002):** the browser-only check in `FORMS.book` 1447 and the browser-computed `isDelinquent` 425.

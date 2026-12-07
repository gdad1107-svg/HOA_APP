# REQ-030: Set up amenities

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-010 Amenity booking](../epics/EPIC-010-amenity-booking.md) |
| Backlog story | [30 Set up amenities](../backlog/BACKLOG.md#30-set-up-amenities) |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 30A–30B of the vehicles and amenities mockup. Repo copy: [req-028-034-mockup.html](../mockups/req-028-034-mockup.html). Not yet published as an artifact (main session to publish) |
| Architecture | SA-001 §3 ("Expenses, settings, amenity prices": client write, admin-only by rules), §4.2 (`amenities`: fee, deposit, max guests, active, slots), §4.3 Flow 2 (fee copied at request time), §11.2 (stale references). Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-002 (roles), REQ-006 (activity log) |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft |

## Owner decisions

Nothing below is approved yet. The right-hand column is the BA's recommendation.

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (staff edit prices and rules; slots and the list of amenities set by the developer on written request) or B (a full editor, including slots and new amenities) | **A**. Slots change perhaps once a year, and changing them touches existing bookings |
| 2 | Who may change what | **Treasurer**: everything on the page. **Admin office**: "Bookable" and the note only (closing the pool for repairs is an office job; prices are money) |
| 3 | Booking window, per amenity: how far ahead a slot can be requested, and how soon before it starts requests close | **Up to 60 days ahead** (Function Room 180); **requests close 24 hours before** the slot starts, Manila time, so the office can review during working hours. Board to confirm the numbers (EPIC-010 open question) |
| 4 | Slot keys | Slots are identified by their **start time** (e.g. `0700`), not by their position in the list. SA-001 Flow 2 uses `slotIndex`, which would point at a different slot if a slot is ever added or removed. Sol Arch to confirm |

## Problem

Each amenity has its own fee, deposit, guest limit and slots, and the board changes prices and closes amenities for repairs. In the mock-up, Settings → Amenity pricing edits fee, deposit, maximum guests and "Bookable" (`aSet`, `index.html` line 860), but slots are fixed in the sample data and there is no booking window, so a homeowner could request a slot for tonight that nobody will review in time, or one two years away. Unticking "Bookable" leaves existing bookings with nobody told.

The backlog story also lists "time slots". The challenge: a slot editor is the expensive part of this story and the least used. The office would use it at launch and then rarely.

## Options

### Option A: Edit prices and rules; slots by the developer (recommended)

- **How it works:** Settings → Amenities shows one row per amenity: fee per slot, deposit, maximum guests, booking window (days ahead, hours' notice), Bookable, and a note shown to homeowners ("Lifeguard on duty 8 AM–6 PM"). Slots are listed read-only under each amenity. Adding an amenity or changing its slots is done by the developer from the board's written request, the same way roles are set (REQ-002 Option B).
- **Where it lives:** staff menu → Settings → Amenities.
- **Cost:** cheap: one form, rules with field-level checks, an audit trigger.
- **Honest downside:** a slot change waits for the developer. Fine at a few changes a year.

### Option B: Full amenity editor

- **How it works:** as A, plus add or remove slots and amenities, with photos.
- **Cost:** moderate: the editor itself, plus rules for what happens to pending and approved bookings in a slot that is removed or moved.
- **Honest downside:** most of its cost is handling existing bookings for a screen used once or twice a year.

### Recommendation

**Option A.** It covers the frequent changes (prices, closures) and keeps the rare, risky one (slots) out of a screen.

## Story

As a treasurer, I want to set each amenity's fee, deposit, guest limit, booking window and whether it can be booked, so that bookings follow the board's rules.

## Acceptance criteria (Option A)

```gherkin
Feature: Amenity setup

  Background:
    Given Carmela Cruz has the treasurer role
    And Paolo Aquino has the admin role

  Scenario: The settings page
    When Carmela opens Settings → Amenities
    Then each amenity shows its fee per slot, deposit, maximum guests, booking window, Bookable, note and its slots
    And the Function Room shows slots "08:00–12:00", "13:00–17:00" and "18:00–22:00"

  Scenario: A price change applies to new bookings only
    Given a pending Function Room booking at ₱2,500.00
    When Carmela changes the Function Room fee to ₱3,000 and presses "Save amenities"
    Then she sees "Amenities saved. New fees apply to new booking requests."
    And the pending booking still reads ₱2,500.00
    And new Function Room requests show ₱3,000.00

  Scenario: Invalid values
    When Carmela enters "-50" as the Swimming Pool fee
    Then she sees "Enter ₱0 or more." under that field
    When she enters "0" as the maximum guests
    Then she sees "Allow at least 1 guest."
    And "Save amenities" saves nothing until the errors are fixed

  Scenario: A free amenity
    When Carmela sets the Basketball Court fee and deposit to ₱0 and saves
    Then homeowners see "Free" for the Basketball Court

  Scenario: Close an amenity for repairs
    Given the Swimming Pool has 3 upcoming bookings (2 approved, 1 pending)
    When Paolo unticks "Bookable" for the Swimming Pool and presses "Save amenities"
    Then he sees "The Swimming Pool has 3 upcoming bookings. Closing it stops new requests only. These bookings stay until you cancel them."
    And the dialog lists each booking's date, slot, lot and status, with "Cancel bookings" leading to REQ-033's admin cancel
    When he presses "Close for new bookings"
    Then homeowners no longer see the Swimming Pool when booking
    And the 3 bookings are unchanged

  Scenario: Reopen an amenity
    Given the Swimming Pool is not bookable
    When Paolo ticks "Bookable" and saves
    Then homeowners see the Swimming Pool when booking again

  Scenario: The admin office can't change prices
    When Paolo opens Settings → Amenities
    Then the fee, deposit, guest limit and booking window fields are read-only for him
    And a fee change sent from his device is refused

  Scenario: Booking window
    Given the Pickleball Court allows requests up to 60 days ahead and closes requests 24 hours before
    Then homeowners can request Pickleball Court slots from 24 hours to 60 days ahead, Manila time (REQ-031)

  Scenario: Two staff save at the same time
    Given Carmela and Paolo both have Settings → Amenities open
    When Paolo saves a change and then Carmela saves hers
    Then Carmela sees "Someone else changed the amenity settings while you were editing. Reload to see their changes, then save again."
    And Paolo's change is kept

  Scenario: Leaving with unsaved changes
    Given Carmela has changed a fee and not saved
    When she opens another page
    Then she is asked "Leave without saving? Your changes to amenities will be lost."

  Scenario: Every change is recorded
    When Carmela saves a fee change from ₱2,500 to ₱3,000
    Then the activity log records who, which amenity, the old and new values, and when

  Scenario: Homeowners and board members can't change settings
    When a homeowner's or a board member's device sends an amenity change
    Then the request is refused
```

## Data changes

| What | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Amenity: name, fee (centavos), deposit (centavos), max guests, bookable (`active`), note, slots (each with a key such as `0700`, a label "07:00–08:00", start and end), days ahead, notice hours, updated at, updated by | `amenities/{id}` (SA-001 §4.2) | Fee and deposit ≥ 0, whole pesos; max guests ≥ 1; days ahead 1–365; notice 0–168 hours. Treasurer may change any field except slots and name; admin office only `active` and `note` (decision 2); refused if `updatedAt` changed since the page loaded | Treasurer, admin office (client write checked by rules) | All signed-in members and staff |
| Slots and new amenities | same | Not writable by any client | Developer script, from a board request (decision 1) | — |
| Fee and deposit on a booking | `bookings/{id}.feeCentavos`, `depositCentavos` | Copied when the request is made, never changed by a later price change (Flow 2) | `requestBooking` (REQ-031) | — |
| Change records | `auditLog` | `amenity.updated` with before and after values; ids only | Trigger | Board, treasurer |

Seed data at go-live (from the mock-up, `index.html` line 484, for the board to confirm): Swimming Pool ₱150, 10 guests; Function Room ₱2,500 + ₱1,000 deposit, 80 guests; Pickleball Court ₱200, 8 guests; Basketball Court ₱250, 20 guests.

## UX/UI notes

- **Accessibility:** each input is labelled with the amenity and the field ("Function Room fee per slot (₱)"), not just a column heading; the Bookable checkbox has a visible label; errors sit under the field and are announced.
- **Consistency:** "Fee", "Deposit", "Slot" and "Bookable" as in the glossary; amounts show as ₱2,500.00 everywhere a homeowner sees them; one "Save amenities" button, the same pattern as "Save settings".
- **Mobile-first:** the mock-up's pricing table needs a desktop; at phone width each amenity becomes a card with its fields stacked.
- **States:** loading (placeholder rows), error (inline, stale save), success ("Amenities saved…"). Empty doesn't apply: amenities are seeded.
- **Forms:** numeric keyboard for amounts, guests and window; amounts in whole pesos; the closing dialog does not close on a backdrop click.
- **Safe actions:** "Save amenities" shows "Saving…" and is disabled until done; closing an amenity with upcoming bookings is confirmed and lists them; nothing here changes an existing booking.
- **Roles:** fields the admin office can't change are shown read-only, and rules refuse them anyway.

## Copy of record

| Where | Text |
|---|---|
| Section | Amenities · New fees apply to new booking requests. Existing bookings keep their fee. |
| Field labels | Fee per slot (₱) · Deposit (₱) · Max guests · Book up to (days ahead) · Requests close (hours before) · Bookable · Note for homeowners · Slots |
| Slots note | To add or change slots, the board asks the developer in writing. |
| Save | Save amenities (in flight: Saving…) · Amenities saved. New fees apply to new booking requests. |
| Errors | Enter ₱0 or more. · Allow at least 1 guest. · Someone else changed the amenity settings while you were editing. Reload to see their changes, then save again. |
| Close confirm | The {amenity} has {n} upcoming bookings. Closing it stops new requests only. These bookings stay until you cancel them. · Cancel bookings · Close for new bookings · Keep it open |
| Leave confirm | Leave without saving? Your changes to amenities will be lost. |
| Homeowner, free amenity | Free |

## Out of scope

- Adding amenities, editing slots and photos (Option B).
- Closing an amenity for a date range only (for example Dec 1–15), and reserving a slot for an HOA event. Today: untick Bookable, or reject the request with "Slot is reserved for an HOA event" (REQ-032). Worth revisiting if the office does this often.
- Different prices for weekends, holidays or non-residents.
- Recording deposit refunds (EPIC-010 open question for the treasurer).

## Open questions

| Question | Who decides |
|---|---|
| Decisions for the owner, rows 1–4 | Owner |
| Booking window numbers (decision 3) and whether any amenity is booked further ahead | HOA board |
| Are the seed prices, guest limits and slots above current? | HOA board, admin office |

## Sol Arch review

*Sol Arch, 2026-11-29. Owner approved 2026-12-07: "Approve and merge".* Baseline: `main` at `280f017` (worktree branch `claude/s5-sa-review-32f86d`). No app code yet; the code read is the mock-up. Read: SA-001 Final r6 §3 (line 150: `requestBooking`; line 157: "amenity prices: client write, admin-only by rules"), §4.2 (`amenities` lines 177 and 310–318, `SLOT_LOCKS` id `amenityId_date_slotIndex` line 331), §4.3 Flow 2 (lines 459–487), §8.1, R-7, R-15; CODING-STANDARDS (CS) 3, 5, 9, 10, 12, 14; LEARNINGS L-002, L-006, and L-009 from `docs/sa-review-046-s4`; approved REQ-002 (line 36: the admin office has "Settings (non-financial)"), REQ-006 (line 64: audited changes are written in the same transaction, no triggers; line 115: the rule for unavoidable triggers), REQ-007 (dues moved from a client write to callables; `config/settings` holds the office's cards, line 487), REQ-010 (decision 5: `config/payment.maxPaymentCentavos` ₱100,000.00), REQ-016 (`memberOf/{uid}` read rule); and the drafts that build on this REQ: REQ-031 (booking), REQ-032 (approval), REQ-033 (cancel), REQ-034 (booking pause), which a second Sol Arch is reviewing at the same time. Mock-up read: `aSet()` `index.html` 865–883 (Amenity pricing card 879–883), the amenity seed 484–488, `FORMS.amenities` 1471, and the BA's screens 30A–30B (`req-028-034-mockup.html` 568–571).

Greps behind the claims below (repo-wide: `docs/`, `index.html`, `tests/`):

| Searched for | Hits | Where |
|---|---|---|
| `slotIndex` | 4 | SA-001 (Flow 2 line 471, `SLOT_LOCKS` line 331), REQ-030 (2). Nothing else depends on it yet |
| `slotKey` / `slot key` | 1 / 4 | REQ-031 line 219 (`slotLocks/{amenityId}_{date}_{slotKey}`, "per REQ-030 decision 4"); SA-001, REQ-030 |
| `function aSet` | 1 | `index.html` **865**; the Amenity pricing card is 879–883. REQ-030's Problem says line 860 |
| `maxPaymentCentavos` | 11 lines | REQ-007, REQ-010 and their test cases: ₱100,000.00 cap on any one payment, which REQ-031's fee payment goes through |
| `memberOf/` | 34 lines | REQ-004, 015, 016, 017 and test cases |
| `Amenity pricing` / `Save pricing` / `data-form="amenities"` in `tests/` | 0 | No QE test depends on the settings card's copy |
| `REQ-030` in REQ-031 to REQ-034 | 7 lines | REQ-031 lines 11, 219; REQ-032 lines 44, 218, 228; REQ-033 line 22 |

**Verdict: Supports Option A, with changes.** Decision 4 (slot key by start time) is **confirmed**, and SA-001's `slotIndex` should go. The main change is to save through a small callable, `saveAmenities`, not a client write plus an audit trigger. That follows the rule approved in REQ-006 (audit entry in the same transaction) and what REQ-007 did for dues. Decision 2 conflicts with approved REQ-002's "non-financial settings" split, so the owner must choose. The rest are boundaries the booking REQs need pinned down here.

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: prices and rules on a screen; slots by the developer | Yes | Cheap | **Agree with A.** About 1.75–2.25 days with the callable, the slot rules shared with REQ-031 and the developer's slot script, not 1. See Size |
| B: full editor with slots and new amenities | Yes | Moderate | Agree with the BA's downside. The slot script's "refuse while bookings exist" guard is the cheap version of what B would need on screen |

#### Answers to the BA's points

1. **Decision 4: slot key by start time, confirmed.** With `slotIndex`, adding a 09:00 slot to the pool shifts every later slot by one. Existing `slotLocks` then point at the wrong slot, and the slot they used to hold looks free, so the double booking SA-001 Flow 2 exists to prevent (R-7) comes back through a config change. A key that is part of the slot can't shift.
   - **Shape:** `slots: [{key: '0800', start: '08:00', end: '10:00', label: '08:00–10:00'}]`. `key` is `HHmm` of the start, unique within the amenity. A slot lies inside one day (`start < end`), and slots don't overlap.
   - **Lock and booking:** `slotLocks/{amenityId}_{date}_{key}`, e.g. `pool_2026-12-05_1400`. The booking copies `slotKey` **and** `slotLabel` at request time, as REQ-031 already says, so a later retiming doesn't rewrite what a household booked.
   - **Changing slots stays with the developer (decision 1),** through a script that validates the slots (`slots.js` `validateSlots`) and **refuses to remove or retime a slot that has upcoming pending or approved bookings**, listing them. The office cancels or moves those first (REQ-033). The script writes `amenity.slotsChanged` with "Developer {name}" as the actor (REQ-006's convention). A key is never reused for a different start time.
   - **Amenity ids** (`pool`, `hall`, `pickle`, `bball`) are permanent. Bookings, locks and reports refer to them. A rename changes `name`, never the id.

2. **`affectedKeys` and `updatedAt` on a client write: workable, but I recommend a callable, `saveAmenities`.**

   | | Callable `saveAmenities` (recommended) | Client write + rules + audit trigger |
   |---|---|---|
   | Audit entry | In the same transaction as the change (approved REQ-006 line 64) | After the write, by a trigger. Needs a deterministic id, retries and a nightly missing-entry check (REQ-006's rule for unavoidable triggers) |
   | Who may change which field | Plain code, unit-tested | `request.resource.data.diff(resource.data).affectedKeys().hasOnly([...])` per role. Works, but each new field means two rule branches and their tests |
   | Stale save | `seenUpdatedAt` per amenity, checked in the transaction | Rules can only compare with what the client sends: a `version` that must equal the stored one plus 1 |
   | Fee + deposit within the payment cap | One read of `config/payment` | A `get()` in rules on every write |
   | Precedent | REQ-007 moved dues (also money set by the treasurer) to callables | SA-001 §3 line 157, written before REQ-006 and REQ-007 were approved |
   | Build cost | About the same. The callable is small; the rules become "no client writes" | |

   If the owner prefers the client write anyway: rules force `updatedBy == request.auth.uid` and `updatedAt == request.time`, use `affectedKeys()` per role and the `version` check, and the trigger writes the audit entry with id `amenity_{id}_v{version}`.

3. **Size: 1.75–2.25 person-days, not 1.** See Size.

**Owner decisions:**
- **Decision 1 (Option A):** agree.
- **Decision 2 conflicts with approved REQ-002.** REQ-002 line 36 gives the admin office "Settings (non-financial)". Maximum guests and the booking window aren't money; only the fee and deposit are. Choices:
  - (a) **recommended:** the admin office changes Bookable, the note, maximum guests and the booking window; the treasurer changes everything. The office reviews the requests, so it is the one that knows how much notice it needs (REQ-032's open question asks the office exactly that).
  - (b) the BA's split: the admin office changes Bookable and the note only. REQ-002 then needs a note: "except amenity guest limits and booking windows".
- **Decision 3 (60/180 days, 24 hours):** feasible. Change 5 pins the boundaries. The board confirms the numbers.
- **Decision 4:** confirmed (answer 1).

#### Data and functions for Dev

| Item | Design |
|---|---|
| `amenities/{id}` | `name`, `feeCentavos`, `depositCentavos`, `maxGuests`, `active` (shown as "Bookable"), `note` (0–200 characters), `slots` (answer 1), `daysAhead` (1–365), `noticeHours` (0–168), `updatedAt`, `updatedBy` |
| `saveAmenities({changes: [{amenityId, seenUpdatedAt, fields}]})` | 1. The caller holds treasurer or admin (`staff/{uid}`). 2. Each field is one this role may change (decision 2). 3. Validate with `shared/domain/amenities.js`, the same module the form uses: fee and deposit whole pesos (multiples of 100 centavos) and ≥ 0; **fee + deposit ≤ `config/payment.maxPaymentCentavos`**; guests ≥ 1; window and notice in range; note length. 4. One transaction: read every amenity in the request; if any `updatedAt` differs from `seenUpdatedAt`, refuse the whole save with nothing written; write only the changed fields plus `updatedAt`, `updatedBy`; one `amenity.updated` entry **per changed field** (amenity id, field, old, new; the note logs the field name only, as REQ-007 does for payment instructions) |
| Rules | Read: staff, or a member of a household (`exists(memberOf/{uid})`, REQ-016). A signed-in person with no household reads nothing. **No client writes** |
| `shared/domain/slots.js` | `slotStart(date, slot)` → the instant at `{date}T{start}` in Manila (fixed +08:00; the Philippines has no daylight saving, but the code still goes through `dates.js`, CS-9); `lastBookableDate(todayManila, daysAhead)`; `isOpenForRequests(amenity, date, slot, now)`; `validateSlots(slots)`. **Built and counted here**; REQ-031 (calendar and `requestBooking`), REQ-032 (the hourly job) and REQ-033 ("before the slot starts") reuse it |
| Close dialog | `bookings where amenityId == X and status in ['pending','approved'] and date >= todayManila orderBy date`, index `(amenityId, status, date)`. Same index as REQ-032's Upcoming tab: build it once |
| Seed | A developer script per project, from a per-project file the board confirms (the mock-up's values, `index.html` 485–488, are only the starting point; another HOA's project may have different amenities) |

#### Required changes (BA to apply)

1. **Data changes:** "Written by" becomes the callable `saveAmenities`; "Rule" becomes "no client writes; the function checks the role per field, the values and `updatedAt`". Change records: "written in the same transaction through REQ-006's helper, one entry per changed field". Delete "Trigger". In Problem/Options, "rules with field-level checks, an audit trigger" becomes "a small function".
2. **Decision 2:** put the two choices above to the owner, and name the document that changes (REQ-002 under (b)).
3. **"Two staff save at the same time":** say "the same amenity". Under per-amenity checks, Paolo closing the pool and Carmela changing the Function Room fee both save. A save that touches a changed amenity is refused whole. Copy unchanged.
4. **Validation and copy:** add "Fee and deposit together can't be more than ₱100,000.00, the most one payment can be." (REQ-010 decision 5; otherwise REQ-031's fee payment would be refused after approval). Add "Enter 1 to 365 days.", "Enter 0 to 168 hours.", "Whole pesos only." and "Keep the note under 200 characters." as scenarios or copy.
5. **Booking window boundaries** (for REQ-031 too): "up to N days ahead" means the last date that can be requested is today in Manila plus N, inclusive (REQ-031's Jan 26 from Nov 27 with 60 already assumes this). "Requests close H hours before" means a request is refused once now ≥ slot start − H hours. Add a boundary scenario: at 07:59 on Nov 28 the 08:00 Nov 29 slot is open with 24 hours' notice; at 08:00 it reads "Closed for requests".
6. **Add scenario "Lowering the guest limit or the window leaves existing bookings alone":** a pending booking for 10 guests stays when the limit drops to 8, and a booking 90 days ahead stays when the window drops to 60. The office decides each one (REQ-032).
7. **Data changes, slots:** state the shape (answer 1), and the developer's script rule: it refuses to remove or retime a slot that has upcoming bookings, and lists them.
8. **Read rule:** "All signed-in members and staff" becomes "members of a household (`memberOf/{uid}`) and staff". A signed-in person with no invite reads nothing (SA-001 §8.1, REQ-016 precedent).
9. **Line references:** `aSet` is at `index.html` 865 and the pricing card at 879–883, not 860 (Problem). The seed reference (line 484) is right.
10. **Header, Architecture row:** SA-001 is Final on `main` (r6). Drop "Draft on branch". Also replace "§3 client write, admin-only by rules" with "function `saveAmenities` (Sol Arch review)".
11. **Closing an amenity with pending requests:** say what happens to a pending request for an amenity that is now closed. It stays pending; the office approves or rejects it (REQ-032 shows a "Closed for new bookings" pill on it). Copy in the close dialog already says "These bookings stay until you cancel them", which is true for both statuses.
12. **Leave-without-saving:** note that the router guard is shared shell work (REQ-002's router). Any later settings card can use it.

#### Risks not covered

- **Config changes reaching existing bookings.** Covered: the fee and deposit are copied at request (Flow 2), the slot label is copied, slot changes go through the guarded script, and lowering limits leaves bookings alone (change 6). The one remaining path is REQ-031's fee payment, if the treasurer raises the fee between approval and payment. It is safe as long as REQ-031 charges the **booking's** copied fee, never the amenity's current one (cross-REQ note 3).
- **Time zone (R-15).** Every window and notice check uses the server's Manila time and `slots.js`. Unit tests at 23:59 and 00:00 Manila, at the window's last day, and at exactly start − notice hours, from a test machine set to UTC.
- **Treasurer and office editing the same amenity.** The second save is refused whole. Expected to be rare; the copy says what to do.
- **The note is free text shown to every homeowner.** Rendered with `lit-html` bindings, never `innerHTML` (CS-10). Staff-written, but still escaped.
- **SonarQube.** `amenities.js` and `slots.js` are pure and fully unit-tested. `saveAmenities` validates each field through a lookup table of small validators, not one long `if` chain (cognitive complexity ≤ 15).

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | In-flight flag on "Save amenities", plus the `seenUpdatedAt` check. Saving the same values twice writes nothing the second time (no changed fields, no audit entry) |
| Stale reference | Per-amenity `seenUpdatedAt` in the transaction. REQ-031 compares the fee the screen showed (cross-REQ note 3) |
| Deletes | None. Amenities are closed (`active: false`), never deleted. Slots are removed only by the guarded script |
| Field written and never read | `daysAhead`, `noticeHours`: REQ-031 calendar and `requestBooking`. `note`: REQ-031's amenity card. `updatedBy`: the activity log. `slots[].label`: copied to bookings |
| Schema and rules as a pair | No client writes to `amenities`. The index for the close dialog deploys before the page |
| Shared helper | `slots.js` and `dates.js` are shared with REQ-031 to REQ-034. Run all their suites on any change |
| Copy | "New fees apply to new booking requests" is true because fees are copied at request. "Closing it stops new requests only" is true because nothing here touches bookings |
| Existing data | Seeded per project at go-live. No bookings exist before R3 |
| Identity | Amenity ids are permanent slugs. Slot keys are start times, unique per amenity, never reused |
| Roles | Treasurer and admin office per decision 2, checked in the function. Homeowners, board and guards refused. Homeowners read only |
| Environments | Seed file per project. Settings differ per project by design |
| Secrets and PII | None. Audit entries carry amenity ids and amounts |
| Network | Error state; the form keeps the edits. A retry after a dropped reply is refused as stale only if someone else saved in between |
| Scale and cost | 4 amenity documents. A few reads per save; the close dialog reads one amenity's upcoming bookings |
| Dependencies | None new |
| Observability | `saveAmenities` error rate. Fee changes are visible in the activity log |

#### Cross-REQ impacts on REQ-031 to REQ-034 (for the other Sol Arch review)

1. **Slot key (REQ-031, 032, 033):** `slotLocks/{amenityId}_{date}_{slotKey}` with `slotKey` = `HHmm` of the start. Bookings store `slotKey` and `slotLabel`. SA-001 Flow 2's `slotIndex` is replaced.
2. **`slots.js` is built and sized here** (REQ-031's calendar and `requestBooking`, REQ-032's hourly job, REQ-033's "before the slot starts"). Don't count it again.
3. **Fee changed while the page was open (REQ-031):** `requestBooking` should take `seenFeeCentavos` and `seenDepositCentavos` and compare them with the amenity, not the amenity's `updatedAt`. A note or guest-limit change mustn't refuse a booking whose price didn't change. The fee payment charges the booking's copied amounts.
4. **Closed amenity (REQ-031, 032):** `requestBooking` refuses when `active` is false. REQ-032 should say a pending request for a closed amenity can still be approved or rejected, with a "Closed for new bookings" pill.
5. **Payment cap (REQ-031, D7 Option B):** fee + deposit is kept within `maxPaymentCentavos` here, so a fee payment can't hit REQ-010's cap.
6. **Index `bookings (amenityId, status, date)`** serves this REQ's close dialog and REQ-032's Upcoming tab. Build it once.
7. **REQ-032 Option B ("Needs approval" per amenity)** would add a `needsApproval` field and a checkbox here (about +0.25 day on this REQ), with the same role split as `active`.
8. **REQ-034's booking pause** lives in `config/settings` (REQ-007 line 487), not on `amenities`. It is a separate card and a separate save on the same Settings page.
9. **REQ-033's office cancel** is what "Cancel bookings" in the close dialog opens. It must exist before this dialog's button works; otherwise ship the dialog without that button.

#### SA-001 follow-ups (recommended; I have not edited SA-001)

1. §3, line 157: "amenity prices" moves from "Client write, admin-only by rules" to **Function** (`saveAmenities`), with the reason (REQ-006 same-transaction audit; REQ-007 precedent).
2. §4.2: `AMENITIES` gains `slots[{key, start, end, label}]`, `daysAhead`, `noticeHours`, `note`, `updatedAt`, `updatedBy`. `SLOT_LOCKS` id becomes `amenityId_date_slotKey`.
3. §4.3 Flow 2, line 471: `requestBooking(amenityId, date, slotKey, guests, seenFeeCentavos, seenDepositCentavos)`. Line 473 adds "inside the booking window and notice (`slots.js`)".
4. §9 (line 689, `shared/domain/`): `slots.js` (already listed) holds the window and notice rules; add `amenities.js`.

#### Size with mock-up reuse

**1.75–2.25 person-days with Claude Code** (was 0.75 in REVIEW-sizing-reuse.md; the BA's 1). The rise: the old size had 0.25 day of back end with tests inside it. The callable with per-field roles and per-field audit, `slots.js` with its boundary tests (counted here, reused by REQ-031 to REQ-033), the seed and slot scripts, and the phone layout are about 1.25 days together.

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.25 · 0.5 · 0 · 0.5–0.75 · 0.5–0.75
- **Reuses:** Port: the Amenity pricing card in `aSet()` at `index.html` 879–883 (table, labelled inputs, Bookable checkbox, "{n} slots a day"), the amenity seed 485–488 (into the seed file). Extend: booking-window fields, note, read-only slots, read-only fields for the admin office, phone cards, field errors, stale-save message, the close dialog with upcoming bookings (30A–30B, `req-028-034-mockup.html` 568–571), and the leave-without-saving prompt. Back end: `saveAmenities`, `amenities.js`, `slots.js`, rules, index, seed and slot scripts. New: nothing. At no cost: the shell, router and ui kit (REQ-002), the audit helper (REQ-006), `dates.js` (R1). The mock-up's `FORMS.amenities` 1471 isn't reused (L-002): it silently turns a bad guest limit into 1 instead of showing an error.

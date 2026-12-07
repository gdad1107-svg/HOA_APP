# REQ-029: Approve a vehicle and assign a sticker

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-009 Vehicles](../epics/EPIC-009-vehicles.md) |
| Backlog story | [29 Approve a vehicle and assign a sticker](../backlog/BACKLOG.md#29-approve-a-vehicle-and-assign-a-sticker) |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 29A–29D of the vehicles and amenities mockup. Repo copy: [req-028-034-mockup.html](../mockups/req-028-034-mockup.html). Not yet published as an artifact (main session to publish) |
| Architecture | SA-001 §3 ("Approve a vehicle, assign a sticker number": function, sequential counter), §4.2 (`counters/sticker`, `vehicles`), §11.2 (repeat-trigger safety, stale references), CODING-STANDARDS CS-5, CS-8. Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-028, REQ-002 (admin office role), REQ-011 (notifications), REQ-006 (activity log) |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft |

## Owner decisions

Nothing below is approved yet. The right-hand column is the BA's recommendation.

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (always the next number), B (the admin always types the number) or C (next number by default, or record the number of a sticker the vehicle already has) | **C**. Hundreds of vehicles already carry paper-register stickers. With A, every one of them gets a new sticker when it is registered in the portal |
| 2 | Starting number for new stickers | **Set once at go-live** to one more than the highest sticker in the paper register (the admin office tells the developer). The mock-up's sample is #0460 |
| 3 | Who may approve vehicles | **Admin office and treasurer** (REQ-002 role table). Board read-only |
| 4 | Removing an approved vehicle from the admin side (sticker returned, car sold, sticker misused) | **Include**, with a reason; the sticker number is retired, never reused |

## Problem

Every sticker should match exactly one approved vehicle (EPIC-009 goal). In the mock-up, approving takes the next number from a counter in the browser (`approveVeh`, `index.html` line 1373), so two admins approving at the same moment could hand out the same number, and nothing stops the same plate being approved for two households. There is also no way to record that a vehicle already has a sticker from the paper register, and no way to retire a sticker.

## Options

### Option A: Always the next number (mock-up)

- **How it works:** "Approve" gives the vehicle the next number, e.g. #0460; the next approval gets #0461.
- **Cost:** cheap.
- **Honest downside:** existing stickers can't be carried over. When the HOA moves to the portal, every vehicle already on the paper register gets a new number and a new sticker (cost, a queue at the office, and two valid-looking stickers per car until the old ones are scraped off).

### Option B: The admin types the number every time

- **How it works:** the admin types the number on the sticker in their hand; the portal refuses a number already in use.
- **Cost:** cheap.
- **Honest downside:** typos become permanent records; there is no "next number", so the office keeps its own count. Fits only if the HOA buys pre-numbered stickers.

### Option C: Next number by default, or record an existing sticker (recommended)

- **How it works:** the approve dialog offers "New sticker #0460" (selected) or "Already has sticker" with a number field. The portal refuses a number already given to another approved vehicle, and the counter only moves when a new number is used.
- **Cost:** cheap to moderate (about +0.5 day over A).
- **Honest downside:** one more choice in the dialog; an admin could record a wrong existing number. The activity log shows who did it.

### Recommendation

**Option C.** It handles the move from the paper register and pre-numbered sticker stock, with the same uniqueness guarantee as A.

## Story

As an admin office staff member, I want to approve a vehicle and give it a sticker number, either the next one or the one it already has, so that every sticker matches exactly one approved vehicle.

## Acceptance criteria (Option C)

```gherkin
Feature: Approving vehicles and assigning stickers

  Background:
    Given Paolo Aquino has the admin role
    And the next new sticker number is #0460

  Scenario: The queue
    Given "NFT 3390" (Blk 6 Lot 3) and "312 QWE" (Blk 9 Lot 4) are pending approval
    When Paolo opens Approvals → Vehicles
    Then the tab reads "Vehicles 2"
    And each row shows the plate, the vehicle, the household, the date submitted and the OR/CR

  Scenario: Approve with a new sticker
    When Paolo presses "Approve" on "NFT 3390" and confirms with "New sticker #0460" selected
    Then the button reads "Approving…" and is disabled until the save finishes
    And Paolo sees "Approved. Sticker #0460 assigned to NFT 3390."
    And the homeowner sees "Approved · Sticker #0460"
    And the homeowner gets the notification "Vehicle NFT 3390 approved. Pick up sticker #0460 at the admin office."
    And the next new sticker number is #0461

  Scenario: Approve a vehicle that already has a sticker
    When Paolo presses "Approve" on "NFT 3390", chooses "Already has sticker" and enters "0137"
    Then the homeowner sees "Approved · Sticker #0137"
    And the homeowner gets the notification "Vehicle NFT 3390 approved with your existing sticker #0137."
    And the next new sticker number is still #0460

  Scenario: An existing sticker number already in use
    Given sticker #0137 belongs to approved vehicle "DAE 7781"
    When Paolo approves "NFT 3390" with existing sticker "0137"
    Then he sees "Sticker #0137 is already assigned to DAE 7781 (Blk 2 Lot 10)."
    And "NFT 3390" stays "Pending approval"

  Scenario: Two approvals at once never share a sticker
    When two admins approve two different vehicles with "New sticker" at the same moment
    Then the vehicles get different sticker numbers
    And the next new sticker number has moved by two

  Scenario: Two admins decide the same vehicle
    Given Paolo and Carmela both have "NFT 3390" on screen
    When Carmela approves it first and then Paolo presses "Approve"
    Then Paolo sees "Already approved by Carmela Cruz. Sticker #0460."
    And no second sticker number is used

  Scenario: Double tap
    When Paolo taps "Approve" twice quickly in the dialog
    Then exactly one sticker number is used

  Scenario: The homeowner withdrew it meanwhile
    Given the homeowner withdrew "NFT 3390" after Paolo opened the queue
    When Paolo presses "Approve"
    Then he sees "This registration was withdrawn by the homeowner."
    And the row leaves the queue

  Scenario: The same plate pending at two households
    Given "KLM 2290" is pending for Blk 7 Lot 2 and for Blk 3 Lot 8
    Then both rows show "Same plate pending at another lot"
    When Paolo approves the one for Blk 7 Lot 2
    Then the row for Blk 3 Lot 8 shows "Plate approved for another lot" and its "Approve" button is disabled

  Scenario: A plate already approved elsewhere is refused
    Given "KLM 2290" is approved for Blk 7 Lot 2
    When an approval of "KLM 2290" for Blk 3 Lot 8 reaches the server
    Then it is refused with "KLM 2290 is already approved for Blk 7 Lot 2. Reject this registration or remove the other vehicle first."

  Scenario: View the OR/CR
    When Paolo presses "View" in the OR/CR column
    Then the photo opens in a dialog with its alt text "OR/CR for NFT 3390"
    And a registration without a photo reads "Not attached"

  Scenario: OR/CR photos are deleted after 30 days (REQ-028 decision 3)
    Given "NFT 3390" was approved 31 days ago
    Then its OR/CR column reads "Deleted after 30 days"

  Scenario: Reject with a reason
    When Paolo presses "Reject" on "312 QWE", picks "Plate does not match the OR/CR" and presses "Reject"
    Then the homeowner sees "Rejected: Plate does not match the OR/CR" under the vehicle
    And the homeowner gets the notification "Vehicle 312 QWE was not approved: Plate does not match the OR/CR."
    And no sticker number is used

  Scenario: A reason is required
    When Paolo presses "Reject" in the dialog with the reason empty
    Then he sees "Enter a reason. The homeowner will see it."
    And the dialog stays open

  Scenario: The reject dialog keeps what was typed
    Given Paolo has typed a reason
    When he clicks outside the dialog
    Then the dialog stays open with his reason

  Scenario: Remove an approved vehicle (decision 4)
    Given "DAE 7781" is approved with sticker #0438
    When Paolo opens Approvals → Vehicles → Approved, presses "Remove" on it, enters "Sticker returned, car sold" and confirms
    Then "DAE 7781" reads "Removed" for the homeowner, with the reason
    And sticker #0438 is never assigned again

  Scenario: Nothing waiting
    Given no vehicle registrations are pending
    Then the Vehicles tab shows "No vehicle registrations waiting."

  Scenario: A board member can look but not decide
    Given Teresa has the board role
    When her device sends an approval of "NFT 3390"
    Then the request is refused
    And "NFT 3390" stays "Pending approval"

  Scenario: Every decision is recorded
    When Paolo approves, rejects or removes a vehicle
    Then the activity log records who, which vehicle, the sticker number or reason, and when
```

## Data changes

| What | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Next new sticker number | `counters/sticker` (SA-001 §4.2) | Moves by one only when a new number is used, inside the approval transaction; set once at go-live (decision 2) | `decideVehicle` | Approve dialog (through the function's response or a staff-readable field) |
| Sticker index: number → vehicle, household, status (active / retired) | `stickers/{number}` | Created in the approval transaction; refusing if it exists makes a duplicate impossible; retired on remove, never deleted | `decideVehicle`, `removeVehicle` | Staff |
| Plate index | `plates/{plateKey}` (REQ-028) | Created on approval in the same transaction; refused if it exists for another household; deleted on remove | Functions only | Functions only |
| Vehicle decision: status, sticker number, sticker source (new / existing), reason, decided by, decided at | `vehicles/{vehicleId}` | Refused unless still pending (`seenUpdatedAt`) | `decideVehicle(vehicleId, decision, sticker, reason, seenUpdatedAt)` | Own household, staff |
| Notification | `notifications` (REQ-011) | One per decision | Functions | Household members |
| Change records | `auditLog` | `vehicle.approved` / `rejected` / `removed`, with sticker number; ids only | Functions | Board, treasurer |

## UX/UI notes

- **Accessibility:** the sticker choice is a labelled radio group ("New sticker #0460" / "Already has sticker"); the number field is enabled only for the second choice and is labelled; dialog focus moves in and returns to the row's button; the OR/CR image has alt text.
- **Consistency:** reuses the mock-up's Approvals tabs (Payments · Bookings · Vehicles), its reject dialog with preset reasons, and the same "Approve" / "Reject" labels and positions as payments and bookings. Sticker numbers always show as "#" plus four digits.
- **Mobile-first:** admins mostly use a desktop (PERSONAS.md), but at phone width the queue becomes one card per registration, with Approve and Reject at the bottom of each card.
- **States:** empty ("No vehicle registrations waiting."), loading (row placeholders), error (stale, duplicate sticker, duplicate plate), success toast naming the sticker.
- **Forms:** existing sticker number uses a numeric keyboard and accepts "137", "0137" or "#0137"; validated on blur.
- **Safe actions:** Approve, Reject and Remove are disabled with "Approving…" / "Rejecting…" / "Removing…" while in flight; the server refuses anything not still pending (CS-5). The dialog doesn't close on a backdrop click.
- **Stable layout:** the "Same plate pending at another lot" pill keeps its space in the status column.
- **Roles:** admin office and treasurer decide; board sees nothing it can change; homeowners never see the queue. Enforced in the function, not just the menu.

## Copy of record

| Where | Text |
|---|---|
| Tab and heading | Vehicles {n} · Vehicle registrations · New stickers start at #{next}. |
| Approve dialog | Approve {plate}? · New sticker #{next} · Already has sticker · Sticker number · Approve (in flight: Approving…) · Cancel |
| Success toast | Approved. Sticker #{number} assigned to {plate}. |
| Homeowner card | Approved · Sticker #{number} · Rejected: {reason} · Removed: {reason} |
| Notifications | Vehicle {plate} approved. Pick up sticker #{number} at the admin office. · Vehicle {plate} approved with your existing sticker #{number}. · Vehicle {plate} was not approved: {reason}. · Vehicle {plate} was removed by the admin office: {reason}. |
| Warnings | Same plate pending at another lot · Plate approved for another lot |
| Errors | Sticker #{number} is already assigned to {plate} ({lot}). · Already approved by {name}. Sticker #{number}. · This registration was withdrawn by the homeowner. · {plate} is already approved for {lot}. Reject this registration or remove the other vehicle first. · Enter a reason. The homeowner will see it. |
| Reject presets | Plate does not match the OR/CR · OR/CR is not under a household member |
| OR/CR column | View · Not attached · Deleted after 30 days |
| Empty | No vehicle registrations waiting. |

## Out of scope

- Printing stickers, sticker fees and renewal (board questions in EPIC-009).
- Importing the paper register in bulk. Existing stickers are recorded one by one at approval (Option C).
- The vehicle registry report (story 35) and gate plate lookup (R4).

## Open questions

| Question | Who decides |
|---|---|
| Decisions for the owner, rows 1–4 | Owner |
| Are stickers numbered when issued, or bought pre-numbered? Highest number in the paper register today? | Admin office |
| Should an existing sticker number from the paper register be checked against that register before it's accepted? (The portal can't see the paper register.) | Admin office |

## Sol Arch review

*Sol Arch, 2026-11-29. Owner approved 2026-12-07: "Approve and merge".* Baseline: `main` at `280f017` (worktree branch `claude/s5-sa-review-32f86d`). No app code yet; the code read is the mock-up and QE's Playwright suite. Read: SA-001 Final r6 §3 (line 151: "Approve a vehicle, assign a sticker number: Function, sequential counter"), §4.2 (`counters/{name}` line 186, line 387), §4.4 item 12, §8.1 (admin approves vehicles, line 623; rules approach line 633), §8.2, §11.2; ADR-004; CODING-STANDARDS (CS) 3, 5, 8, 12, 14, 15; LEARNINGS L-002, L-004, L-006, and L-008/L-009 from `docs/sa-review-046-s4`; approved REQ-002 (role table lines 36–37: admin approves vehicles, treasurer has everything an admin has), REQ-006 (line 76: reasons are not copied into the log), REQ-011, REQ-012 (the payment queue and reject dialog this one copies); the draft REQ-028, reviewed with this one. Mock-up read: `aAppr()` `index.html` 737–754 (Vehicles tab 751–754), `pendingCounts` 441, `approveVeh` 1373–1374, `reject` presets 1375, `proof` viewer 1368, `S.seq.sticker` 528, the vehicle registry report 848–849, and the BA's screens 29A–29D (`req-028-034-mockup.html` 554–565). QE files read: `tests/pages/admin/admin-approvals-page.js`, `tests/specs/ui/vehicle-registration.spec.js`.

Greps behind the claims below (repo-wide: `docs/`, `index.html`, `tests/`):

| Searched for | Hits | Where |
|---|---|---|
| `counters/sticker` | 4 | REQ-029 only. SA-001 names `counters/{or\|sticker\|ticket\|rr\|gp}` (line 387) |
| `stickers/` | 2 | REQ-029 only. Not in SA-001 |
| `decideVehicle` | 3 | REQ-029 only |
| `plates/` | 2 | REQ-028, REQ-029 |
| `sticker` in `index.html` | 9 lines | seed 503–508, `S.seq` 528, `oVeh` 681, `aAppr` 753, report 848–849, `approveVeh` 1373–1374. The browser counter `S.seq.sticker++` (1373) is the race the BA describes |
| `Approved\. Sticker #\d+ assigned\.` | 1 | `tests/pages/admin/admin-approvals-page.js` line 29. Won't match the new toast "…assigned to NFT 3390." |
| `approveVeh` / `data-k="veh"` | 1 / 1 | the same page object, lines 28 and 36 (mock-up action hooks) |
| `Sticker #\d{4}$` | 1 | `tests/specs/ui/vehicle-registration.spec.js` line 28 |
| `board` in REQ-028 Data changes "Read by" | 0 | REQ-028 lists own household, admin office, treasurer. This REQ's scenario title says the board "can look" |

**Verdict: Supports Option C, with changes.** `stickers/{number}` as the uniqueness guard beside `counters/sticker` is **confirmed**. One rule is missing, and without it the counter will one day collide: **an existing sticker number must be below the next new number.** Other changes: one way to write a sticker number, the dialog's preview number versus the number actually given, an Approved list that the scenarios use but the mock-up doesn't draw, and a new owner decision for plate changes.

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: always the next number | Yes | Cheap | Agree with the BA's downside: every paper-register car gets a second sticker |
| B: admin types every number | Yes | Cheap | Agree. Also: with no counter, nothing stops a typed number far ahead of the stock in hand |
| C: next number, or record an existing one | Yes | +0.5 day over A | **Agree with C**, with the rule below. The extra is about 0.5 day as the BA says, mostly tests |

#### Answers to the BA's points

1. **`stickers/{number}` with `counters/sticker`: confirmed. A refused transaction writes nothing, so it leaves no gap.** Firestore commits all of a transaction's writes or none. The counter moves only in a transaction that also creates the sticker and approves the vehicle. Three rules make it hold:
   - **One way to write a number.** The document id is the integer as plain digits, no leading zeros: "137", "0137" and "#0137" are all `stickers/137`. Display pads to four digits ("#0137"); numbers from 10000 show five. One parser, `shared/domain/stickers.js` `parseStickerNo()`, for the form and the function. Without this, "0137" and "137" are two documents and the guarantee is gone.
   - **Existing numbers must be below the next new number.** Otherwise an admin records paper sticker #0500 while the counter is at #0460, and forty approvals later the counter reaches 500. The new path would then either collide or skip. Refuse it: "Existing sticker numbers must be below #0460, where new stickers start." If a real paper sticker is above the start, the start number was set wrong (decision 2), and the developer moves the counter. Better to find that out on the first such case than on the fortieth.
   - **Defence in depth on the new path.** The transaction also reads `stickers/{next}` and refuses if it exists, with an alert ("sticker numbering out of step"), instead of skipping silently.

   Gaps can still appear for one reason only: a vehicle approved and later removed keeps its retired number. That is intended (decision 4); a retired number is never reused. Unlike OR numbers, stickers don't need to be gap-free, only unique.

2. **Counter contention: fine at office volume.** Approvals on one counter serialise: the second transaction retries after the first commits. The office approves tens a day, a few a minute at peak. Firestore's guidance on sustained writes to a single document is far above that (not re-fetched today). The emulator test (CS-8): 10 parallel `decideVehicle` calls on 10 different vehicles give 10 different, consecutive numbers and the counter moves by 10; 2 parallel calls on the **same** vehicle use one number. **Negative control:** the same test against a build where the counter is read and written outside the transaction must fail, which proves the test can catch the bug.

3. **Showing the next number without opening `counters`:** a rule that lets admin and treasurer read **`counters/sticker` only** (`match /counters/sticker { allow read: if hasRole('admin') || hasRole('treasurer') }`). It holds one integer, and no one else gets read access to `counters`. The dialog shows it as a **preview**. The number actually given comes from the transaction, and the toast and the homeowner's notification use that one. If another admin approved in between, the toast says #0461 (change 2). Refusing instead would make the second admin redo the dialog for nothing.

4. **Size: 2.25–3 person-days, not 1.5–2.** See Size.

**Owner decisions 1–4:** I agree with each recommendation.
- Decision 2: the start number goes in with a go-live script per project. `decideVehicle` refuses "new sticker" while `counters/sticker` doesn't exist ("Sticker numbering isn't set up yet. Ask the developer."), so a missing script can't silently start at 1.
- Decision 3: admin office and treasurer match approved REQ-002 lines 36–37. No conflict.
- Decision 4: staff remove is the staff side of REQ-028's `removeVehicle`, with a required reason.

#### Data and functions for Dev

**`decideVehicle({vehicleId, decision, sticker: {kind: 'new' | 'existing', number?}, reason?, seenUpdatedAt})`**, one transaction, in this order:
1. The caller holds admin or treasurer (`staff/{uid}` matches the claim, SA-001 §8.1).
2. Read `vehicles/{vehicleId}`. Not `pending`: refuse, returning the stored status, `decidedBy` name and sticker for the copy ("Already approved by Carmela Cruz. Sticker #0460." / "Already rejected by Carmela Cruz." / "This registration was withdrawn by the homeowner.").
3. Read `plates/{plateKey}` (REQ-028). `approved` points at another vehicle: refuse with "{plate} is already approved for {lot}…".
4. **New:** read `counters/sticker` (missing: refuse); `n = next`; read `stickers/{n}` (exists: refuse and alert); write `counters/sticker.next = n + 1`.
   **Existing:** `n = parseStickerNo(number)`; refuse unless `1 ≤ n < next`; read `stickers/{n}`: active → "Sticker #0137 is already assigned to DAE 7781 (Blk 2 Lot 10)."; retired → "Sticker #0137 was retired on {date} and can't be used again."
5. Create `stickers/{n}` `{vehicleId, householdId, plateKey, source: new | existing, status: active, issuedAt, issuedBy}`.
6. Update the vehicle: `approved`, `stickerNo`, `stickerSource`, `decidedBy`, `decidedAt`, `updatedAt`, and `orcrDeleteOn` = today (Manila) + 30 if a photo exists (REQ-028 decision 3).
7. Update the plate document: `approved = {vehicleId, householdId}`, remove the vehicle from `open`.
8. One notification per linked member (`vehicle_approved_{vehicleId}_{uid}`), and the activity-log entry (REQ-006 helper).

**Reject:** steps 1–2, then the reason (1–200 characters, required), `rejected`, remove the vehicle from the plate document's `open`, set `orcrDeleteOn`, notify, log. No sticker read, no counter.

**Staff remove** (`removeVehicle` with a reason, shared with REQ-028): refuse unless `approved`; vehicle `removed`, `removedByRole: office`, reason; `stickers/{n}` → `retired`, `retiredAt`, `retiredBy` (never deleted); clear the plate document's `approved`; notify the household; log.

| Item | Design |
|---|---|
| Queue | Live listener on `vehicles where status == 'pending' orderBy createdAt`. Index `(status, createdAt)` |
| "Same plate pending at another lot" | Worked out in the browser from the loaded queue: two pending rows with the same `plateKey` and different households. No stored flag to keep in step |
| "Plate approved for another lot" | One query, `vehicles where status == 'approved' and plateKey in [keys in the queue]`, in chunks the `in` filter allows (30 values per query at the time of writing; Dev to confirm). Index `(plateKey, status)`. Re-run when the queue changes. The server's refusal in step 3 is the real guard; the pill is a hint |
| Approved list (change 4) | `vehicles where status == 'approved' orderBy stickerNo`, 50 per page. Search: a plate (normalised to `plateKey`, exact) or a sticker number (`stickers/{n}`). Index `(status, stickerNo)` |
| Next number | `counters/sticker` readable by admin and treasurer (answer 3) |
| Rules | `stickers`: read by admin and treasurer; no client writes. `vehicles`: as REQ-028; **board not included** (change 3) |
| OR/CR view | `getBlob()` from `vehicles/{hh}/{id}.jpg` into a dialog, alt "OR/CR for {plate}". `orcrDeletedAt` set: "Deleted after 30 days". `orcrPath` null and never set: "Not attached" |
| Activity log | `vehicle.approved` (lot, sticker number, new or existing), `vehicle.rejected` (lot only; the reason stays on the vehicle, REQ-006 line 76), `vehicle.removed` (lot, sticker number). No plate |

#### Required changes (BA to apply)

1. **Add the numbering rules (answer 1):** "Existing sticker numbers must be below #{next}, where new stickers start." and "Sticker #{n} was retired on {date} and can't be used again." as scenarios and copy. In UX notes, Forms: "137", "0137" and "#0137" are the same number. Refuse 0, negatives and over 99999.
2. **Add scenario "The next number moved while the dialog was open":** Paolo's dialog shows "New sticker #0460"; Carmela approves another vehicle first; Paolo confirms; his toast reads "Approved. Sticker #0461 assigned to NFT 3390." and the homeowner's notification says #0461. Change the dialog label to "New sticker (next: #{next})" so it reads as a preview (CS-12).
3. **Board:** rename "A board member can look but not decide" to "A board member can't decide", and say the board doesn't read vehicles at all, matching REQ-028's Read by. The board has no task here that needs plates and lots. If the owner wants the board to see vehicles, both REQs and the rules change together.
4. **The Approved list isn't drawn.** "Approvals → Vehicles → Approved" appears in the remove scenario only. Specify it in UX notes and copy: sorted by sticker number, 50 per page, search by plate or sticker number, a Remove button per row, empty state "No approved vehicles yet." Size counts it as new UI.
5. **Staff remove dialog copy:** "Remove {plate}? Sticker #{n} stops being valid and is never given out again." · "Reason (the homeowner will see it)" · "Remove" (in flight: "Removing…") · "Keep it". The reason is required: "Enter a reason. The homeowner will see it."
6. **Missing counter:** add "Sticker numbering isn't set up yet. Ask the developer." to Errors, and the start-number script to Data changes ("set once per project at go-live by the developer, decision 2").
7. **New owner decision 5: changing the plate of an approved vehicle** (conduction sticker replaced by the LTO plate, or a plate entered wrongly and approved anyway). Today the only way is remove and re-register, and decision 4 then forces a new sticker. Choices:
   - (a) **recommended:** a staff-only "Change plate" on an approved vehicle. One transaction moves the plate documents (refused if the new plate is approved elsewhere), keeps the sticker, records the old plate on the vehicle, notifies the household and writes `vehicle.plateChanged`. About +0.25–0.5 day
   - (b) no change: a new sticker each time. Cheap, but every new car registered on its conduction sticker costs a second sticker within months
8. **"Every decision is recorded":** change "the sticker number or reason" to "the sticker number, or that the vehicle was rejected". Free-text reasons stay on the vehicle, not in the log (approved REQ-006 line 76).
9. **"Two admins decide the same vehicle":** add the reject case: "Already rejected by Carmela Cruz." and no sticker number is used.
10. **Reject reason:** 1–200 characters; presets fill the field, which stays editable (as 29C draws).
11. **OR/CR viewing isn't logged.** Unlike guest IDs (SA-001 §8.2), an OR/CR doesn't need a logged-view function. Say so, DPO to confirm.
12. **Header, Architecture row:** SA-001 is Final on `main` (r6). Drop "Draft on branch".
13. **QE impact (UX notes):** `admin-approvals-page.js` line 29 waits for `/Approved\. Sticker #\d+ assigned\./`, which won't match "Approved. Sticker #0460 assigned to NFT 3390." The `data-act="approveVeh"` and `data-k="veh"` hooks (lines 28, 36) are mock-up names the real app need not keep. The approve dialog adds a step to `approveVehicle()`.

#### Risks not covered

- **A wrong start number at go-live.** If it is set below the highest paper sticker, the next new sticker duplicates a paper one on someone's car, and recording that paper sticker later is refused by the "below next" rule. The refusal makes the mistake visible on the first case. The admin office gives the highest paper number before go-live (the BA's open question); the developer's script asks for it twice.
- **A false "existing sticker" claim.** A resident brings a car with a sticker number the office never issued. The portal can't see the paper register. The office checks the paper register before typing the number (BA's open question). The activity log shows who recorded it.
- **Removed stickers stay on cars.** The portal retires the number; the physical sticker leaves only if someone scrapes it off. Until gate lookups exist (R4), retirement is a record, not a control. The notification asks for the sticker back.
- **The vehicle registry report (story 35)** reads `stickers` or approved `vehicles`. It must sort sticker numbers as numbers (S2871: comparator `a - b`), not as text as the mock-up does (`localeCompare` on strings, `index.html` 848).
- **SonarQube.** `decideVehicle` as small steps (`assertDecider`, `loadPending`, `checkPlate`, `takeNewSticker`, `claimExistingSticker`, `applyDecision`), each ≤ 15 cognitive complexity. `stickers.js` is pure and unit-tested. The busy flag is `null` or `'approving'` / `'rejecting'` / `'removing'` (S3403).

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | In-flight flag on Approve, Reject and Remove, plus the "still pending" (or "still approved") check in the transaction. A second press uses no number |
| Stale reference | Vehicle status, plate document, counter and sticker document all re-read in the transaction. Withdrawn meanwhile: refused with its copy |
| Deletes | Nothing deleted. Stickers retire; vehicles become `removed`. The plate document's `approved` is cleared on remove, so the plate can be approved again later |
| Field written and never read | `stickerSource`: the two notification wordings. `retiredAt`: the "retired on" copy. `issuedBy`: the activity log. `orcrDeleteOn`: REQ-028's job |
| Schema and rules as a pair | No client writes to `vehicles`, `stickers`, `plates`, `counters`. The only new read is `counters/sticker` for admin and treasurer. Rules, indexes and functions before hosting |
| Shared helper | `removeVehicle` is shared with REQ-028 (household and office sides). Run both suites. The reject dialog is shared with payments (REQ-012) and bookings (REQ-032) |
| Copy | The toast and notification use the number from the transaction, never the dialog's preview |
| Existing data | Paper stickers recorded one at a time (decision 1), below the start number. Counter set by script at go-live |
| Identity | Sticker number as an integer id (answer 1). Plate per REQ-028 |
| Roles | Admin and treasurer decide (REQ-002). Board, homeowners and guards refused by the function and rules |
| Environments | Counter and start number per project. Staging and production numbers are unrelated |
| Secrets and PII | OR/CR via `getBlob()` only. Logs carry ids and sticker numbers, never plates or reasons (CS-14) |
| Network | Error toast; the dialog keeps the choice and number. A retry after a dropped reply finds the vehicle approved and shows "Already approved by {you}" with the number |
| Scale and cost | About 6 reads and 5 writes per approval. Approved list paginated |
| Dependencies | None new |
| Observability | "Sticker numbering out of step" alert; `decideVehicle` error rate |

#### SA-001 follow-ups (recommended; I have not edited SA-001)

1. §3, line 151: "Sequential sticker counter" becomes "Sticker counter plus a `stickers/{n}` index; existing numbers must be below the counter".
2. §4.2: add `stickers/{n}` and the read rule on `counters/sticker` for admin and treasurer.
3. §8.1, Board row: the board doesn't read vehicles (change 3), unless the owner decides otherwise.

#### Size with mock-up reuse

**2.25–3 person-days with Claude Code** (was 1.25–1.75 in REVIEW-sizing-reuse.md; the BA's 1.5–2). Plus 0.25–0.5 day if decision 5 (a) is chosen. The rise: the Approved list with search and remove isn't in the mock-up, and the transaction has more steps than the old 0.5–0.75 day allowed (two indexes, the numbering rules, the concurrency test with its negative control).

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.25 · 0.5 · 0.25–0.5 · 0.75–1 · 0.5–0.75
- **Reuses:** Port: the Vehicles tab in `aAppr()` at `index.html` 751–754 (table, "Not attached", empty state), the tab counts `pendingCounts` 441, the reject dialog with vehicle presets 1375, the `proof` viewer 1368 (as an OR/CR dialog). Extend: the approve dialog with the new-or-existing choice (29B, `req-028-034-mockup.html` 559–563), the "Check" column pills (29A, 554–558), phone cards, the stale and duplicate errors, the homeowner's card after approval (29D, 565). New: the Approved list with search and staff remove (not drawn). Back end: `decideVehicle`, the office side of `removeVehicle`, `stickers.js`, rules, indexes, the start-number script. At no cost: the reject dialog component (REQ-012), notifications (REQ-011), the audit helper (REQ-006), the plate document (REQ-028). The mock-up's `approveVeh` 1373 isn't reused (L-002): it takes the number from a browser counter with no checks.

# REQ-028: Register a vehicle

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-009 Vehicles](../epics/EPIC-009-vehicles.md) |
| Backlog story | [28 Register a vehicle](../backlog/BACKLOG.md#28-register-a-vehicle) |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 28A–28D of the vehicles and amenities mockup. Repo copy: [req-028-034-mockup.html](../mockups/req-028-034-mockup.html). Not yet published as an artifact (main session to publish) |
| Architecture | SA-001 §3 (operations table: "register a vehicle" as a client write), §4.2 (`vehicles`, Storage `vehicles/{householdId}/{vehicleId}.jpg`), §4.4 item 12 (soft delete), §8.2 (OR/CR retention). Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-001, REQ-002, REQ-004 (a person linked to a household), REQ-011 (in-app notifications), REQ-006 (activity log) |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft |

## Owner decisions

Nothing below is approved yet. The right-hand column is the BA's recommendation.

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (homeowners register online), B (the office registers vehicles at the counter) | **A**. The homeowner submits once from their phone; the office checks it before the visit, and the visit becomes a quick sticker pick-up |
| 2 | A plate that is **pending** (not yet approved) at another household | **Accept it** and warn the admin office when it reviews (REQ-029). Refuse only a plate already **approved** elsewhere. Otherwise a mistaken or false entry at one lot blocks the real owner |
| 3 | How long the OR/CR photo is kept. It shows the registered owner's name and address (RA 10173) | **Delete it 30 days after the admin decides**; keep the vehicle record. DPO to confirm |
| 4 | A car that is sold or no longer used. Not in the backlog or the mock-up: only a pending registration can be withdrawn | **Include it**: "Remove" on an approved vehicle retires its sticker (about +0.5 day). Without it, the epic's goal "every sticker matches exactly one approved vehicle" fails at the first car sale |
| 5 | Check the plate with a server function (`registerVehicle`) instead of the client write SA-001 §3 describes | **Function**. Rules can refuse a duplicate but can't say why, and homeowners must not be able to read which household holds a plate. Sol Arch to confirm |

## Problem

Residents need an HOA sticker on each vehicle to enter at the gate. Today the admin office keeps the sticker register by hand (EPIC-009), so it can't easily tell whether a plate already has a sticker at another lot, and a resident who asks "is my sticker ready?" has to call or visit.

The mock-up has the form, but it has no duplicate-plate check, deletes a withdrawn registration outright (`removeVeh`, `index.html` line 1379; SA-001 §4.4 item 12), and keeps the OR/CR photo inside the data as text.

## Options

### Option A: Homeowners register online (recommended)

- **How it works:** My Vehicles has a "Register a vehicle" form: plate, type, make and model, colour, optional OR/CR photo. It is saved as "Pending approval" and the admin office is notified. The homeowner sees the status, and later the sticker number (REQ-029).
- **Where it lives:** homeowner menu → My Vehicles (REQ-002 table).
- **Cost:** cheap: one form, one function, one upload path, plus withdraw and remove.
- **Excludes:** nothing by device; needs a connection to submit.
- **Honest downside:** the office still checks the original OR/CR at pick-up, so the photo is a convenience, and storing it is a privacy cost (decision 3).

### Option B: The office registers vehicles at the counter

- **How it works:** the homeowner brings the OR/CR to the office; staff type the vehicle in and hand over the sticker. My Vehicles is read-only for homeowners.
- **Cost:** cheap, slightly cheaper than A: no homeowner form, no upload, no stored OR/CR.
- **Honest downside:** every vehicle costs a visit during office hours and the office does all the typing (about 600+ households, several vehicles each). Homeowners can't see status before they come.

### Recommendation

**Option A.** Homeowners have to visit only once, to pick up a sticker that is already approved, and the office stops retyping. Option B is a fair fallback if the board wants no OR/CR photos stored at all; the plate check and statuses are the same in both.

## Story

As a homeowner, I want to register my vehicle with its plate and an optional OR/CR photo, so that the admin office can approve it and have my sticker ready when I come to pick it up.

## Acceptance criteria (Option A, recommended decisions)

```gherkin
Feature: Registering a vehicle

  Background:
    Given Juan Dela Cruz is a homeowner linked to Blk 4 Lot 12

  Scenario: Register a vehicle
    When Juan registers plate "ABC 1234", type "Car", make and model "Toyota Vios", colour "White"
    And presses "Submit for approval"
    Then the button reads "Submitting…" and is disabled until the save finishes
    And he sees "Vehicle submitted. The admin office will review it."
    And Registered vehicles lists "ABC 1234" as "Pending approval"
    And the admin office gets the notification "Blk 4 Lot 12 registered vehicle ABC 1234."

  Scenario: Register with an OR/CR photo
    When Juan attaches a photo of the OR/CR and submits
    Then the photo is shrunk on his phone before upload
    And the registration shows "OR/CR attached"

  Scenario: The photo is not an image
    When Juan attaches a PDF file as the OR/CR photo
    Then he sees "Choose a photo (JPG or PNG) of the OR/CR."
    And everything else he typed stays in the form

  Scenario: Submitting twice does not register twice
    When Juan taps "Submit for approval" twice quickly
    Then exactly one registration for "ABC 1234" is created

  Scenario: Plates are matched however they are typed
    Given Blk 4 Lot 12 has "ABC 1234" pending approval
    When Juan registers "abc-1234"
    Then he sees "ABC 1234 is already registered to your household."
    And no new registration is created

  Scenario: A plate approved for another household
    Given "NFT 3390" is approved for another household
    When Juan registers "NFT 3390"
    Then he sees "This plate is already registered to another household. Contact the admin office."
    And he is not told which household

  Scenario: A plate pending at another household
    Given "KLM 2290" is pending approval for another household
    When Juan registers "KLM 2290"
    Then it is saved as "Pending approval"
    And the admin office sees both registrations marked "Same plate pending at another lot" (REQ-029)

  Scenario: Required fields
    When Juan leaves "Plate number" empty and moves to the next field
    Then he sees "Enter the plate number, for example ABC 1234."
    When he enters "A" as the plate
    Then he sees "That plate is too short. Enter it as it appears on the vehicle, for example ABC 1234."

  Scenario: A new vehicle without a plate yet
    When Juan enters the conduction sticker number "C3 F421" as the plate
    Then it is accepted like any plate

  Scenario: Network error
    Given Juan's phone loses its connection
    When he presses "Submit for approval"
    Then he sees "Couldn't submit. Check your connection and try again."
    And everything he typed stays in the form
    And no registration is listed

  Scenario: Withdraw a pending registration
    Given "ABC 1234" is pending approval for Blk 4 Lot 12
    When Juan presses "Withdraw" and confirms "Withdraw ABC 1234? The admin office won't review it."
    Then "ABC 1234" is no longer listed
    And it no longer appears in the admin office's queue
    And its OR/CR photo is deleted

  Scenario: Withdraw after it was already decided
    Given Juan has My Vehicles open and the admin approves "ABC 1234" meanwhile
    When Juan presses "Withdraw" and confirms
    Then he sees "This vehicle was already approved. Its sticker number is shown below."
    And "ABC 1234" reads "Approved · Sticker #0460"

  Scenario: Remove an approved vehicle (decision 4)
    Given "ABC 1234" is approved with sticker #0451
    When Juan presses "Remove" and confirms "Remove ABC 1234? Sticker #0451 stops being valid. Please return it to the admin office."
    Then "ABC 1234" is listed under Past vehicles as "Removed"
    And sticker #0451 is never given to another vehicle
    And the admin office gets the notification "Blk 4 Lot 12 removed vehicle ABC 1234 (sticker #0451)."

  Scenario: A rejected vehicle can be registered again
    Given "312 QWE" was rejected with "Plate does not match the OR/CR"
    Then the reason is shown under "312 QWE"
    When Juan registers "312 QWE" again with a new photo
    Then a new registration is "Pending approval"

  Scenario: Another member of the household sees the same vehicles
    Given Ana is also linked to Blk 4 Lot 12
    When she opens My Vehicles
    Then she sees "ABC 1234" and can withdraw or remove it

  Scenario: No vehicles yet
    Given Blk 4 Lot 12 has no vehicles
    When Juan opens My Vehicles
    Then he sees "No vehicles yet. Register one with the form."

  Scenario: Loading
    When Juan opens My Vehicles on a slow connection
    Then placeholder cards show until his vehicles load, never an empty list first

  Scenario: Another household's vehicles are refused
    When Juan's device asks for the vehicles of another household
    Then the request is refused

  Scenario: Staff without a household can't register
    Given Teresa has only the board role
    Then her menu does not show "My Vehicles"
    And a registration sent from her device is refused
```

## Data changes

| What | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Vehicle registration: household, plate as typed (upper case), plate key (letters and digits only), type, make and model, colour, OR/CR path, status (pending / approved / rejected / withdrawn / removed), sticker number, reason, created by, created at, decided by, decided at, updated at | `vehicles/{vehicleId}` (SA-001 §4.2) | Starting status pending; one open registration (pending or approved) per plate key per household; withdraw only while pending; remove only while approved. Soft delete only (§4.4 item 12) | `registerVehicle`, `withdrawVehicle`, `removeVehicle` functions (decision 5) | Own household; admin office; treasurer |
| Plate index: plate key → household, vehicle | `plates/{plateKey}` | Exists only for an approved vehicle; created by approval (REQ-029), deleted by remove | Functions only | Functions only |
| OR/CR photo | Storage `vehicles/{householdId}/{vehicleId}.jpg` | Image, ≤ 5 MB after shrinking; own household writes; deleted on withdraw and 30 days after a decision (decision 3) | Homeowner (upload), daily job (delete) | Own household, admin office, treasurer |
| Change records | `auditLog` | `vehicle.registered` / `withdrawn` / `removed`; ids only | Functions | Board, treasurer |

Vehicle types: Car, SUV, Van, Pickup, Motorcycle (mock-up `VEH_TYPES`, line 377). Plate key: upper case, spaces and hyphens removed, 2–8 letters or digits.

## UX/UI notes

- **Accessibility:** every field has a visible label (the mock-up's placeholders "ABC 1234" are examples, not labels); errors appear under the field and are announced; the plate card shows the plate as text, not only as an image; status pills carry words, not colour alone.
- **Consistency:** statuses use the glossary's vehicle registration terms; "Withdraw" (pending) and "Remove" (approved) are the only two removal words, each with one meaning. Proposed glossary addition: **Withdrawn** and **Removed** statuses.
- **Mobile-first:** at 375 px the list is the mock-up's vehicle cards (`.vcard`), one per row, with the form below; plate field uses `autocapitalize="characters"`; the photo field opens the camera or gallery.
- **States:** empty ("No vehicles yet…"), loading (placeholder cards), error (network, plate taken), success ("Vehicle submitted…"). Past vehicles (rejected older than 90 days, withdrawn hidden, removed) sit in a collapsed "Past vehicles" section so the main list shows what matters now.
- **Forms:** validate on blur; keep what was typed on any error; the photo is optional and says why it helps ("The admin office uses it to check ownership.").
- **Safe actions:** "Submit for approval" shows "Submitting…" and is disabled until done; "Withdraw" and "Remove" are confirmed; Remove is not undoable in the app (the office can re-approve a new registration).
- **Stable layout:** the "Withdraw" / "Remove" button keeps its space on every card so cards don't change height when a status changes.
- **Roles:** only members of the household register, withdraw or remove; staff can't register for a household in this REQ (Option B would add that). Hidden is not protected: functions check membership.
- **Privacy:** the "already registered" message never names the other household.

## Copy of record

| Where | Text |
|---|---|
| Page heading and intro | My Vehicles · Registered vehicles get an HOA sticker for gate entry. |
| Form | Register a vehicle · Plate number · Type · Make and model · Colour · OR/CR photo (optional) · The admin office uses it to check ownership. · Submit for approval (in flight: Submitting…) |
| Success | Vehicle submitted. The admin office will review it. |
| Card | {plate} · {make and model} · {colour} · {type} · Pending approval · Approved · Sticker #{number} · Rejected: {reason} · OR/CR attached |
| Errors | Enter the plate number, for example ABC 1234. · That plate is too short. Enter it as it appears on the vehicle, for example ABC 1234. · {plate} is already registered to your household. · This plate is already registered to another household. Contact the admin office. · Choose a photo (JPG or PNG) of the OR/CR. · Couldn't submit. Check your connection and try again. · This vehicle was already approved. Its sticker number is shown below. |
| Withdraw confirm | Withdraw {plate}? The admin office won't review it. · Keep it · Withdraw |
| Remove confirm | Remove {plate}? Sticker #{number} stops being valid. Please return it to the admin office. · Keep it · Remove |
| Empty | No vehicles yet. Register one with the form. |
| Section | Past vehicles |
| Notifications to the admin office | {lot} registered vehicle {plate}. · {lot} removed vehicle {plate} (sticker #{number}). |

## Out of scope

- Sticker fees, yearly renewal and a limit per household (EPIC-009 open questions; board).
- Staff registering a vehicle for a household (Option B).
- Guards looking up plates at the gate (R4, EPIC-013).
- Importing the office's existing paper register. Existing stickers are recorded when the vehicle is approved (REQ-029 decision 1).
- The vehicle registry report (backlog story 35).

## Open questions

| Question | Who decides |
|---|---|
| Decisions for the owner, rows 1–5 | Owner (row 3 with the HOA's Data Protection Officer) |
| Is there a sticker fee? Do stickers expire yearly? Is there a limit per household? | HOA board |
| Can a tenant register a vehicle (D3)? Until D3 is decided, any person linked to the household can | HOA board |
| Should the portal accept a vehicle registered to a company or a relative outside the household (OR/CR name differs)? Today the admin decides case by case | Admin office |

## Sol Arch review

*Sol Arch, 2026-11-29. Owner approved 2026-12-07: "Approve and merge".* Baseline: `main` at `280f017` (worktree branch `claude/s5-sa-review-32f86d`). There is no app code yet (no `web/`, `functions/` or `shared/` folder), so the only code read is the mock-up and QE's Playwright suite. Read: SA-001 Final r6 §3 (line 146: "register a vehicle" as a client write; line 151: sticker by function), §4.2 (Storage table line 403), §4.4 items 7 and 12, §8.1, §8.2 (line 644: OR/CR retention "per the client's financial records policy"), §8.3, R-15, R-16; ADR-001 to ADR-005; CODING-STANDARDS (CS) 3, 4, 5, 8, 10, 12, 14, 15; LEARNINGS L-002, L-004, L-006, and L-008/L-009 from branch `docs/sa-review-046-s4`; the approved REQ-002 (role table, lines 35–37), REQ-004 (decision 7 "Change of owner", `changeOwner` line 712; `memberOf/{uid}` line 714), REQ-006 (audit helper, line 64; reasons not logged, line 76), REQ-010 (decision 3 (b): screenshots visible to the uploader and the treasurer only), REQ-011 (person-addressed notifications, line 278), REQ-015 (`config/features.vehicles`, line 183), REQ-016 (`memberOf` read rule); the draft REQ-029, reviewed with this one; RELEASE-PLAN decision "DPO". Mock-up read: `oVeh()` `index.html` 676–692, `.vcard`/`.plate` CSS 205–206, `VEH_TYPES` 377, `readImage()` 411, `FORMS.vehicle` 1451–1453, `removeVeh` 1379, `confirmBox()` 989, sample vehicles 503–508, and the BA's screens 28A–28D (`req-028-034-mockup.html` 548–551). QE files read: `tests/pages/owner/owner-vehicles-page.js`, `tests/specs/ui/vehicle-registration.spec.js`, `tests/data/test-data.js`.

Greps behind the claims below (repo-wide: `docs/`, `index.html`, `tests/`):

| Searched for | Hits | Where |
|---|---|---|
| `plates/` | 2 | REQ-028 (1), REQ-029 (1). Not in SA-001 |
| `registerVehicle` / `withdrawVehicle` / `removeVehicle` | 3 / 1 / 2 | REQ-028 and REQ-029 only. SA-001 §3 line 146 still says client write |
| `changeOwner` | 28 lines, 3 files | REQ-004 (approved), TC-04, COVERAGE-MAP. Its transaction deletes memberships and invites; **nothing about vehicles** |
| `memberOf/` | 34 lines | REQ-004, 015, 016, 017 and their test cases. The established "is a member of some household" check |
| `config/features` | 32 lines | REQ-015 line 183 lists `vehicles: false` |
| `OR/CR` | 57 lines, 10 files | SA-001 lines 138, 403, 595, 644; REQ-028/029; mock-ups; backlog; EPIC-009 |
| `Vehicle submitted for approval.` / `Registration withdrawn.` | 1 / 1 | `tests/pages/owner/owner-vehicles-page.js` lines 31 and 42 (mock-up toasts, both changed by this REQ's copy) |
| `disposablePlate` | 2 | `tests/data/test-data.js` 9–12: plates `ZZA nnnn`, from `Date.now() % 10000` |
| `innerHTML` in `index.html` | 5 lines | 975, 984, 987, 1075, 1493. `oVeh()` passes the plate, make and colour through `esc()` (681) |

**Verdict: Supports Option A, with changes.** Decision 5 is **confirmed**: registering is a callable, not a client write. The main changes:
- one document per plate key holds both the approved registration and the open ones, so every duplicate check is one read inside one transaction, and two members of the same household can't both register the same plate at the same moment
- the OR/CR photo is readable by the admin office and the treasurer only, not the household (the same direction as approved REQ-010 decision 3 (b))
- an approved car stays on a sold lot with a valid sticker, and the new owner sees the seller's vehicles. Approved REQ-004's Change of owner doesn't touch vehicles, so the owner must choose (new decision 6)
- the "already registered to another household" message is a lookup anyone can use to test a plate, so registrations need a daily limit per household

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: homeowners register online | Yes | Cheap | **Agree with A.** Not cheap, though: the plate lock, Storage rules, the retention job and the concurrency tests are most of the work. See Size |
| B: office registers at the counter | Yes | Cheap, slightly cheaper | Agree. It saves the form, the upload and the retention job (about 0.75 day), but the plate document and the sticker side (REQ-029) are the same |

#### Answers to the BA's points

1. **Decision 5: a callable `registerVehicle`, confirmed.** A client write checked by rules can't do this job:
   - rules can refuse a duplicate only by reading a plate document, which then has to be client-readable, and that tells any homeowner which household holds a plate
   - rules can't return *why* they refused, so the two messages ("…your household" / "…another household") can't be told apart
   - rules can't serialise two members of one household registering the same plate at once: a query in rules doesn't lock anything

   **The flow:**
   1. The browser makes the vehicle id first (`doc(collection(db, 'vehicles')).id`).
   2. If a photo is attached, the browser resizes it on a canvas and uploads it to `vehicles/{householdId}/{vehicleId}.jpg`. Re-drawing on a canvas also drops the photo's hidden location data. Upload the canvas result, never the original file.
   3. The browser calls `registerVehicle({vehicleId, householdId, plate, type, make, colour, hasPhoto})`.
   4. The function validates the input with the same `shared/domain/plates.js` the form uses, checks the photo exists and is an image (Admin SDK, before the transaction; Storage isn't transactional), then runs one transaction, in this order:
      1. The caller is a member (`members/{hh}_{uid}`, L-004) and the household is active. `config/features.vehicles` is on.
      2. `vehicles/{vehicleId}` exists and was created by the caller: return it and write nothing (the second guard, CS-5: double tap, or a retry after a dropped connection). Exists and wasn't: refuse.
      3. `vehicleDaily/{hh}_{YYYY-MM-DD}` (Manila date) is under the daily limit (change 7).
      4. Read `plates/{plateKey}`. If `approved.householdId` is this household, or `open` already has an entry for this household: refuse with "{plate} is already registered to your household." If `approved` is another household: refuse with the "another household" message, naming nobody. Otherwise add `open[vehicleId] = householdId`.
      5. Create `vehicles/{vehicleId}` as `pending`, the notifications to the admin office (REQ-011, change 8), and the activity-log entry (REQ-006 helper).
   5. On any failure the form keeps everything. A photo from a call that never succeeded is deleted by the daily job after 24 hours.

   `withdrawVehicle(vehicleId)` and `removeVehicle(vehicleId, reason?)` work the same way: one transaction on the vehicle and its plate document, refusing unless the status is still `pending` (withdraw) or `approved` (remove). Two people acting at once can't both land; the loser gets the "already approved" copy from the stored record.

2. **OR/CR deletion: the daily job, with a Storage lifecycle rule as backstop, as for ID photos (SA-001 §4.4 item 7).**
   - *Daily job (primary).* A decision sets `orcrDeleteOn` = decision date (Manila) + 30 days, only when a photo exists. The job queries `vehicles where orcrDeleteOn <= todayManila`, deletes each file, and in one write clears `orcrPath` and `orcrDeleteOn` and sets `orcrDeletedAt`. That field is what makes REQ-029's "Deleted after 30 days" true. A lifecycle rule alone can't do this: it deletes the file without telling Firestore, so the screen would offer a "View" that fails.
   - *Withdraw:* `withdrawVehicle` deletes the file straight after its transaction. If that delete fails, it sets `orcrDeleteOn` to today so the next job run retries.
   - *Backstop:* a lifecycle rule on the `vehicles/` prefix that deletes objects older than 120 days (from upload, which is the only age a lifecycle rule knows). That covers a job that silently stops, and a pending registration nobody decides for months. Set it on every project's bucket (ADR-005 go-live checklist). Whether the Firebase console exposes prefix conditions, or this needs `gcloud`, is **Uncertain** (not checked).
   - *Soft delete.* New Cloud Storage buckets keep deleted objects for 7 days by default, and the window can be set from 7 to 90 days, or turned off with 0 ([Cloud Storage soft delete](https://docs.cloud.google.com/storage/docs/soft-delete), found 2026-11-29). So "deleted after 30 days" really means "unreadable after 30 days, gone after 37". Either tell the DPO and keep the default (recommended, because it protects against a buggy delete job), or turn soft delete off for this bucket. Owner and DPO decide (Risks).
   - The job joins the "retention job not run in 26 hours" alert (SA-001 §8.3).

3. **Plate key normalisation: `shared/domain/plates.js`, used by the form and every function.**
   - `normalisePlate(raw)`: refuse input over 16 characters before any matching (S8786); trim; upper case; remove spaces and hyphens; the result must match `^[A-Z0-9]{2,8}$` (one character class with one bounded quantifier: no nested quantifiers, safe on crafted input).
   - `displayPlate(raw)`: upper case, runs of spaces and hyphens become one space ("abc-1234" shows as "ABC 1234").
   - Any other character (".", "/", "Ñ") is refused with its own message (change 15), not silently stripped.
   - **No folding of look-alike characters** (O and 0, I and 1, B and 8). Folding would make two real, different plates collide and block the real owner. The cost is that a mistyped plate isn't caught as a duplicate; the office checks the OR/CR before approving (Risks).
   - Conduction-sticker numbers ("C3 F421" → `C3F421`) pass the same check, as the BA's scenario wants. Their later change to an LTO plate is REQ-029's new decision 5.

4. **Size: 2.25–2.75 person-days, not 1–1.5.** See Size.

**Owner decisions 1–5:** I agree with each recommendation. On decision 2 (accept a plate pending elsewhere): it is feasible because the plate document keeps every open registration. On decision 3 (30 days): feasible as in answer 2. The DPO is still to be named (RELEASE-PLAN, decision "DPO" blocks S5 on this REQ), and the soft-delete window goes to the same person. On decision 4 (Remove): agree, and see the sale gap in change 5.

#### Data and functions for Dev

| Item | Design |
|---|---|
| `vehicles/{vehicleId}` (id made by the browser) | `householdId`, `plate` (display form), `plateKey`, `type` (from `VEH_TYPES`), `make` (1–40), `colour` (1–20), `orcrPath` (or null), `orcrDeleteOn` (`YYYY-MM-DD` or null), `orcrDeletedAt`, `status` (`pending` / `approved` / `rejected` / `withdrawn` / `removed`), `stickerNo` (integer or null, REQ-029), `stickerSource`, `reason`, `createdBy`, `createdAt`, `decidedBy`, `decidedAt`, `removedBy`, `removedByRole` (`household` / `office`), `updatedAt` |
| Status moves | `pending` → `approved` or `rejected` (REQ-029, staff); `pending` → `withdrawn` (household); `approved` → `removed` (household, or staff with a reason, REQ-029). `rejected`, `withdrawn` and `removed` are final. Nothing is deleted (CS-15) |
| `plates/{plateKey}` | `{approved: {vehicleId, householdId} or null, open: {vehicleId: householdId, …}}`. Written only inside the register, withdraw, decide and remove transactions. **No client reads**, including staff (REQ-029 works out its warnings from `vehicles`) |
| `vehicleDaily/{hh}_{date}` | `{count, expireAt}`. Function only. Old documents deleted by the daily job |
| Storage `vehicles/{householdId}/{vehicleId}.jpg` | **Write:** a member of `householdId` (`firestore.exists()` on `members/{hh}_{uid}`), content type `image/jpeg` or `image/png`, ≤ 1 MB, and only while `vehicles/{vehicleId}` doesn't exist. **Read:** admin office and treasurer only (change 3). Shown with `getBlob()`, never `getDownloadURL()` (a download link works for anyone who has it). Each `firestore.exists()` in Storage rules is billed as a Firestore read |
| Rules, `vehicles` | Read: `isMember(resource.data.householdId)` or admin or treasurer. The household's query must filter on `householdId` or rules refuse it. **No client writes** to `vehicles`, `plates`, `vehicleDaily` |
| Indexes | `vehicles (householdId, createdAt desc)` for My Vehicles; `orcrDeleteOn` single-field (automatic) for the job. REQ-029 adds the staff ones |
| Daily job | OR/CR deletions (answer 2), orphan photos older than 24 hours with no vehicle document, old `vehicleDaily` documents |
| Notifications | To each current admin office role holder (REQ-011 looks them up when writing), deterministic ids `vehicle_registered_{vehicleId}_{uid}` and `vehicle_removed_{vehicleId}_{uid}`, route code `approvals` (add to REQ-011's allow-list) |
| Activity log | `vehicle.registered`, `vehicle.withdrawn`, `vehicle.removed`, through REQ-006's helper in the same transaction. Sentence: "{lot} registered a vehicle" / "…withdrew…" / "{lot} removed a vehicle (sticker #0451)". No plate in the log (see change 10) |

#### Required changes (BA to apply)

1. **Data changes, Plate index row:** replace "Exists only for an approved vehicle; created by approval (REQ-029), deleted by remove" with the shape above: one document per plate key holding the approved registration and every open one, written only inside the vehicle transactions, never read by clients. Change the vehicle row's "Rule" to say the duplicate checks run there, in the same transaction.
2. **Second guard:** add "the browser makes the vehicle id before upload; a repeat call with the same id returns the first result" to Data changes, and extend "Submitting twice does not register twice" with "or presses it again after the connection dropped, and still only one registration exists".
3. **OR/CR photo row:** ≤ 1 MB **after** resizing (5 MB is the file the person picks); written only before the registration exists; **read by the admin office and the treasurer only**. The household sees "OR/CR attached", not the image. The uploader already has the paper, and this keeps the seller's OR/CR from a new owner after a sale (R-16). Resize the long edge to **1,600 px**, not the 1,000 px of `readImage()`, so the owner's name stays legible; QE to check with a real OR/CR.
4. **Copy, photo hint:** "The admin office uses it to check ownership. It is deleted 30 days after the office decides." (CS-12: tell people what happens to their data.) Add the same to the success message when a photo is attached.
5. **New owner decision 6: vehicles after a lot sale (SA-001 R-16).** Approved REQ-004's Change of owner removes everyone linked but leaves the seller's approved vehicles with valid stickers, and the new owner then sees them. Choices:
   - (a) **recommended:** Change of owner also removes every approved vehicle (stickers retired, reason "Change of owner") and withdraws every pending one, in the same transaction, and deletes their OR/CR files. The office's sale checklist then includes collecting the stickers. This extends `changeOwner` in approved REQ-004 (about +0.25 day), so REQ-004 needs a revision note
   - (b) leave vehicles alone; the office removes them by hand from REQ-029's Approved list. A missed step leaves a valid sticker on a car that no longer belongs to the lot

   "Remove" of one person (a family member moving out) leaves the household's vehicles as they are, in both choices.
6. **Gap: changing the plate of an approved vehicle** (a new car's conduction sticker replaced by its LTO plate). Under decision 4 a removed sticker is never reused, so today this costs the owner a new sticker. It is REQ-029's new decision 5; add a line under Out of scope pointing there.
7. **Daily limit:** add "a household can register at most 5 vehicles a day" (a setting, `config/settings.dailyVehicleLimit`), scenario "Juan registers a 6th vehicle today: 'You've registered 5 vehicles today. Try again tomorrow or contact the admin office.'" Reason in Risks: the "another household" message is a free lookup of plates.
8. **Notifications:** say who "the admin office" is: each person holding the admin role (REQ-011 writes one per person). I recommend not the treasurer, though decision 3 of REQ-029 lets the treasurer decide too; the office is where stickers are picked up.
9. **Released features:** "My Vehicles" shows only while `config/features.vehicles` is on (REQ-015), and `registerVehicle` refuses while it is off. Add to UX notes, Roles.
10. **Activity log:** entries go through REQ-006's helper in the same transaction, with the lot and sticker number, **no plate**. The board reads the log, and a plate with a lot identifies whose car it is. Add `vehicle.*` codes and a **Vehicles** type to REQ-006's allow-list and Type filter (REQ-006 revision note).
11. **Past vehicles:** the UX note says "rejected older than 90 days, withdrawn hidden, removed". Say whether withdrawn registrations appear in Past vehicles or nowhere. I recommend nowhere, as the withdraw scenario says ("no longer listed"). "Older than 90 days" is worked out on read from `decidedAt` (L-009).
12. **Gap: a typo in a pending registration.** No edit. The household withdraws and registers again. Say so under Out of scope.
13. **A member removed while the form is open** is refused on submit and the form is kept (L-004). Add to "Staff without a household can't register" or as its own scenario.
14. **Header, Architecture row:** SA-001 is Final on `main` (r6). Drop "Draft on branch `docs/sa-001-architecture`".
15. **Copy, plate characters:** add "Use letters and numbers only, for example ABC 1234." for anything other than letters, digits, spaces and hyphens. Add "That plate is too long." for more than 8 letters and digits.
16. **QE impact (UX notes):** QE's page object expects the mock-up toasts "Vehicle submitted for approval." and "Registration withdrawn." (`owner-vehicles-page.js` 31, 42); both change. `disposablePlate()` (`test-data.js` 9–12) gives `ZZA nnnn` from the clock; with server-side uniqueness, a plate left approved by an earlier staging run will be refused as "another household". Test data needs a clean-up step or a longer random plate.

#### Risks not covered

- **Plate lookup by anyone.** The "already registered to another household" message tells a homeowner that a plate is approved somewhere in the subdivision. Plates are visible on the street, but combined with a name it can confirm where someone lives. The daily limit (change 7) and the activity log bound it. Not naming the household is right and stays.
- **Third-party data on the OR/CR.** The registered owner may be a relative, an employer or a lender, who never agreed to the portal holding their name and address. Staff-only reads, 30-day deletion and the notice in change 4 are the controls. The DPO to confirm (maps to proportionality and retention limitation; requester to confirm).
- **Soft delete and backups.** Answer 2. The privacy notice (REQ-005, written by the DPO) should state the real period.
- **Look-alike characters.** "ABC 1234" and "A8C 1234" are different keys. The office's OR/CR check is the control; the portal can't tell a typo from a different car.
- **Vehicle records kept forever.** Plates with a lot are personal data. Withdrawn, rejected and removed records are kept for the sticker history. The DPO should set a retention period. Not blocking; add to Open questions.
- **Orphan photos** from calls that never succeeded hold personal data for up to 24 hours. Part of the daily job and its alert.
- **Gate lookups later (R4).** When guards check stickers, give them a function that answers "sticker valid, lot" for one plate or sticker number, never read access to `vehicles`. Recorded so EPIC-013 doesn't open the collection.
- **SonarQube.** `registerVehicle` as small steps (`assertMember`, `resolveRepeat`, `takeDailySlot`, `checkPlate`, `buildVehicle`), each ≤ 15 cognitive complexity. `plates.js` is pure and fully unit-tested (coverage). The two regexes above are flat. No `innerHTML`: `lit-html` bindings (CS-10).

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | In-flight flag, plus the browser-made vehicle id checked in the transaction |
| Stale reference | Membership, household active flag and plate document re-read in the transaction. Withdraw and remove refuse unless the status is still what the screen showed |
| Deletes | No records deleted: withdraw and remove are statuses. Files deleted by the job or on withdraw; `orcrDeletedAt` tells the screens |
| Field written and never read | `plateKey`: duplicate checks and REQ-029's warnings. `orcrDeletedAt`: REQ-029's "Deleted after 30 days". `removedByRole`: the "Removed" wording. `createdBy`: the repeat check. `stickerSource`: REQ-029's notification wording |
| Schema and rules as a pair | No client writes to `vehicles`, `plates`, `vehicleDaily`. Storage rules and functions deploy before the screen (CS-13) |
| Shared helper | The upload-with-resize helper from REQ-010 gets a "long edge" option (1,600 px here). Run REQ-010's upload tests |
| Copy | "submitted" only after `registerVehicle` returns. "Deleted after 30 days" only once `orcrDeletedAt` is set |
| Existing data | None in the portal. Paper-register stickers come in one by one at approval (REQ-029 decision 1) |
| Identity | `plateKey` per answer 3. Pending duplicates across households allowed (decision 2); approved duplicates refused by the plate document |
| Roles | Household members register, withdraw and remove. Admin and treasurer read. Board, guards and people with no household refused by the function and rules |
| Environments | Daily limit and feature flag per project. Lifecycle rule and soft-delete setting per bucket, on the go-live checklist |
| Secrets and PII | OR/CR staff-only, never in logs. Logs carry the vehicle id, never the plate (CS-14) |
| Network | Upload, then call; the form is kept on any failure; a retry with the same id is safe |
| Scale and cost | A handful of reads and writes per registration; photos about 200–300 KB at 1,600 px (estimate, not measured). Negligible at 10× |
| Dependencies | None new |
| Observability | `registerVehicle` error rate; the daily job in the 26-hour alert |

#### SA-001 follow-ups (recommended; I have not edited SA-001)

1. §3, operations table: move "register a vehicle" from "Client write, checked by rules" to **Function** (`registerVehicle`, `withdrawVehicle`, `removeVehicle`).
2. §4.2: add `plates/{plateKey}` and `vehicleDaily`, and the vehicle fields above. Storage table: `vehicles/{householdId}/{vehicleId}.jpg` written by a member before registration only, **read by admin and treasurer** (not "that household").
3. §8.2, OR/CR row: "deleted 30 days after the decision by the daily job, lifecycle backstop at 120 days, bucket soft delete per the DPO", replacing "per the client's financial records policy".
4. R-16: add vehicles and stickers, with change 5's mitigation.
5. §12: S5 moves by the size changes in REQ-028 to REQ-030.

#### Size with mock-up reuse

**2.25–2.75 person-days with Claude Code** (was 0.75–1.25 in REVIEW-sizing-reuse.md; the BA's 1–1.5). Plus about 0.25 day if decision 6 (a) is chosen; that work lands in REQ-004's `changeOwner`. The rise is all back end and tests: the old line had 0.25–0.5 day for the function, the plate document, two sets of rules, the retention job and the concurrency tests.

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.25 · 0.5 · 0 · 1–1.25 · 0.5–0.75
- **Reuses:** Port: `oVeh()` at `index.html` 676–692 (the vehicle cards and the form), `.vcard` and `.plate` CSS 205–206, `VEH_TYPES` 377, the "No vehicles yet" empty state 681. Extend: field errors and plate messages, photo type check, withdraw and remove dialogs (from `confirmBox()` 989; drawn in 28C–28D, `req-028-034-mockup.html` 550–551), Past vehicles, placeholder cards, the stale-withdraw message, the reason line (28A–28B, 548–549). Back end: `plates.js`, `registerVehicle`, `withdrawVehicle`, the household side of `removeVehicle`, Storage and Firestore rules, the daily job, the lifecycle rule. New: nothing. At no cost: the upload-with-resize helper (REQ-010; `readImage()` 411 was ported there), notifications (REQ-011), the audit helper (REQ-006), the shell and ui kit (REQ-002). The mock-up's `FORMS.vehicle` 1451 and `removeVeh` 1379 aren't reused (L-002): one has no checks, the other deletes outright.

**Could not verify:** whether the Firebase console can set a prefix-scoped lifecycle rule (otherwise `gcloud`), and the size of a 1,600 px OR/CR photo. Neither changes the design.

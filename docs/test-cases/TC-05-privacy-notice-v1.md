# TC-05: Privacy notice and acknowledgement (v1.2)

| | |
|---|---|
| Enhancement / fix | Enhancement: new feature (privacy notice gate after sign-in, acknowledgement per person and per version, re-shown on a material change, read-any-time view, staff "read / not read yet" status, developer publish script) |
| Source | [REQ-005 Privacy notice and acknowledgement](../requirements/REQ-005-privacy-notice.md), **Approved** 2026-11-28 (r4, "Approve all as shown"), Option A worded as an acknowledgement, Sol Arch's changes applied in r3. **v1.1 plans against r5** (2026-11-28): answers G-1 to G-17 ([r5 gap answers](../requirements/REQ-005-privacy-notice.md#r5-gap-answers-tc-05); log [GAP-ANSWERS-TC-05-11](GAP-ANSWERS-TC-05-11.md)); scenarios tagged `@r5-new` / `@r5-changed`. Follow-up [REQ-001 r5](../requirements/REQ-001-sign-in.md) ("Follow-up from REQ-005": update clause, treasurer read, page order, 15-second limit). No new owner decision |
| Depends on / precedent | [REQ-001 Sign in](../requirements/REQ-001-sign-in.md) (sign-in page, account menu, "Enter your invite code", "What's your name?", `users/{uid}` create-if-missing, sign-out, verification banner, deep links), [REQ-002 Roles](../requirements/REQ-002-roles-and-permissions.md) (staff dashboards, guard holding page, treasurer-who-is-a-homeowner switch, L-004), [REQ-003 Household directory](../requirements/REQ-003-household-directory.md) and [REQ-004 Invite and link](../requirements/REQ-004-invite-and-link.md) (household detail "People with portal access", where the "read / not read yet" status appears), [REQ-006 Activity log](../requirements/REQ-006-activity-log.md) (`privacy.published` entry, Privacy filter) |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (**Open**: no viewport meta, so the phone layout never applies on a real phone; the notice page and its sticky footer are phone-first, see TC-05-Q1, Q2). No defect is open in this area (it has no code yet) |
| App version | **Anticipated.** No application code exists; `main` at `9ace525` holds the single-file mock-up only (`index.html`, `gentri-heights/index.html`), which has no privacy notice. The approved UX is screens 5A–5D of [req-005-011-mockup.html](../mockups/req-005-011-mockup.html). Screen 5E is Option B, not approved, not planned |
| Source files / functions touched (anticipated) | Web app gate route between sign-in and the first page (REQ-001 router), the notice page, account menu item, sign-in page footer link, household detail member row (REQ-004 4E); Firestore rules for `users/{uid}` (new `privacyAck` update; treasurer read), `config/privacy`, `privacyNotices/{seq}` (public read, no client write); developer publish script (batch: version, pointer, `auditLog` `privacy.published`); `lit-html` rendering of `sections[]` (CS-10) |
| Architecture | SA-001 r3 **Final** (approved 2026-11-28) §4.2 (`users`), §8.2 (privacy, RA 10173), §8.3 (App Check); LEARNINGS L-003 (prod confirmation), L-004. The collection and field names `config/privacy {currentSeq, lastMaterialSeq}`, `privacyNotices/{seq}`, `users/{uid}.privacyAck {seq, label, at}` come from **Sol Arch's REQ-005 review**, not yet folded into SA-001 (RELEASE-PLAN follow-ups). Cases that assert them are tagged **Provisional — design** |
| Environment | **Firebase Emulator Suite (Auth, Firestore) or `hoa-portal-staging` only. Never production.** Staging and emulator use placeholder notice text from the staging text file (the DPO's text does not exist yet). The one case about the publish script's production prompt (H6) uses an emulator project id ending in `-prod`; it never touches a real project. Both brands (Greenfield Homes HOA, Gentri Heights HOA). **(v1.1 peer review) Shared state:** `config/privacy` and `privacyNotices` are app-wide, so any case that publishes a version, edits the pointer, or removes it changes the gate for every case running alongside it: **B1, B3, B5, B7, B8, B11–B17, D7, G4, A18, T7, S2–S11 and the H-block** (H1–H5, H10–H20). Run each in an exclusive lane or in its own isolated emulator project (fresh project id per case or per lane) |
| Author / date | QA, 2026-11-28 |
| Author / date (v1.1) | QA, 2026-11-29 |
| Status | **v1.2 approved by the owner, 2026-12-13 ("Approve, send gaps"), R1 re-alignment.** Ready for QE triage of the new and rewritten cases (Layer `TBD — QE`); the new BA gaps are sent to the BA and are not decided by this approval, QA 2026-12-13: REQ-005 is unchanged by the R1 revisions; one register row follows REQ-006 r6 (see "Re-alignment (2026-12-13)"). Earlier: **v1.1 approved** by the owner, 2026-12-07 ("Approve all seven", in the S2 plans session). Ready for QE triage. New BA gaps NG-n are not decided by this approval. Drafted as v1.1 (2026-11-29). Aligns to REQ-005 r5 and REQ-001 r5: every G-n gap (G-1 to G-17) is answered and its cases now carry the answered rule, tagged "(v1.1: G-n)"; new r5 scenarios get new cases (continuing each block, plus new block **T** for the read-any-time button); cases the new rules contradict are struck through in place with the reason. New BA gaps NG-1 to NG-4 are listed at the end. Peer review (Pass with fixes) applied 2026-12-07. See "v1.1 change log (for QE)". Do not triage until v1.1 is approved. History: v1 approved by the owner 2026-11-28 ("Approve, send gaps"); not yet QE-triaged, so every case is `TBD — QE` |

**Tags used on cases**

- **Provisional — design**: asserts a name or shape from Sol Arch's REQ-005 review that is not yet in SA-001 Final.
- ~~**Gap G-n**~~: v1 tag for an expected result that waited on a requirement gap. **All G-n are answered by REQ-005 r5**; no case holds for a G-n any more.
- **(v1.1: G-n)** / **(v1.1: r5)**: the case was added or its expected result rewritten in v1.1 to follow r5's answer to gap G-n (or another r5 change).
- **Gap NG-n**: a new gap found in v1.1 (listed at the end). Only the part named in the tag waits for the BA; the rest of the case is runnable.
- **Blocked — DPO**: depends on the DPO's text or decision; staging uses placeholder text.
- **Staging note**: the scenario needs special set-up (controllable server clock, publishing a version mid-case with the script, two devices or sessions at once, admin SDK / console access, a blocked network).

**One behaviour per case.** Each case checks one kind of behaviour: a rule (what the security rules accept), a stored outcome, a gate decision, or what the screen shows. Rule cases name no screen wording; screen cases do not re-prove the rule.

---

## Roles and what crosses between them

| Role | In this feature |
|---|---|
| **Homeowner** (linked member) | Sees the notice at first sign-in and after a material change; ticks, continues or presses "I don't agree"; reads it any time from the account menu, and there may press "I've read version {label}" when behind a minor correction (v1.1: G-3). Writes only their own `privacyAck` |
| **Not-linked account** (no role, no household) | Same gate as a homeowner; after "Continue" lands on "Enter your invite code" |
| **Admin office staff** (`admin`) | Same gate before the staff dashboard. Reads every person's "read / not read yet" status on household detail |
| **Treasurer** (`treasurer`) | Same gate. Reads the status on household detail (new: the treasurer may now read `users/{uid}`, recorded in REQ-001 r5). Reads the `privacy.published` entry in the activity log |
| **Board** (`board`) | Same gate. No directory access, so never sees anyone's status. Reads the activity log |
| **Guard** (`guard`) | Same gate before the guard holding page. Never sees anyone's status |
| **Signed-out visitor** | Reads the current notice from the sign-in page link. Reads nothing else |
| **Developer** (script, not an app role) | Publishes versions on the DPO's written request (decision 3) |

### Test fixtures (invented; QE maps them to `.env`)

| Fixture | Lot | Notes |
|---|---|---|
| **HH-A** "ZZ Test Household A" | Blk 4 Lot 12 | Stands in for Juan's lot |
| **HH-B** "ZZ Test Household B" | Blk 2 Lot 7 | Stands in for Ana's lot |
| **HH-C** "ZZ Test Household C" | Blk 2 Lot 10 | The treasurer's own lot |

| Account | Who | Starting state |
|---|---|---|
| U-JUAN | ZZ Juan Dela Cruz, member of HH-A, zz.owner.a@example.test | No `privacyAck` |
| U-ANA | ZZ Ana Reyes, member of HH-B | No `privacyAck` |
| U-MARIA | ZZ Maria Santos, member of HH-B | Acknowledged the current version |
| U-NEW | ZZ New Account, no household, no role | Just created; `users/{uid}` exists, no `privacyAck` |
| U-NOREC | ZZ No Record, no household | Auth account with **no** `users/{uid}` document (REQ-001 create-if-missing path, name unknown) |
| U-UNVER | ZZ Unverified Owner, member of HH-A (v1.1: G-16) | Email not verified (REQ-001 banner); no `privacyAck` |
| U-LEGACY | ZZ Legacy Member, member of HH-A | Created in S1 before REQ-005 shipped: `users/{uid}` has `name`, `email`, `createdAt` only |
| S-TREAS | ZZ Treasurer T1, `treasurer` and member of HH-C | No `privacyAck` |
| S-TREAS-2 | ZZ Treasurer T2, `treasurer` only | Acknowledged |
| S-ADMIN | ZZ Admin S1, `admin` | Acknowledged |
| S-BOARD | ZZ Board D1, `board` | Acknowledged |
| S-ADMIN-2 | ZZ Admin S2, `admin` (v1.1) | No `privacyAck` |
| S-BOARD-2 | ZZ Board D2, `board` (v1.1) | No `privacyAck` |
| S-GUARD | ZZ Guard G1, `guard` | No `privacyAck` |
| S-EXTREAS | ZZ Removed Treasurer, role removed, ID token still valid (L-004) | — |

| Notice versions (published with the script into the emulator/staging) | `seq` | `label` | `material` | Effective |
|---|---|---|---|---|
| N1 | 1 | 1 | yes (first) | Dec 1, 2026 |
| N1.1 | 2 | 1.1 | no (minor correction) | Dec 1, 2026 |
| N2 | 3 | 2 | yes, with 3 "What changed" bullets (marked "N2-bullet 1..3") | Jan 1, 2027 |
| N2.1 (v1.1: G-6) | 4 | 2.1 | no (minor), 1 bullet "N2.1-bullet" in the file (must never be shown) | Jan 10, 2027 |
| N3 (v1.1: G-6) | 5 | 3 | yes, with 2 bullets ("N3-bullet 1..2") | Feb 1, 2027 |
| N-XSS | test-only seq | 9.9 | no | A section paragraph containing `<img src=x onerror=alert(1)>` and `<b>bold</b>` as plain text |

**(v1.1: G-11)** The publish script refuses an effective date after today in Manila, so each version is published **on** its effective date: QE sets the controllable server clock to that date before publishing (e.g. Jan 1, 2027 for N2). **(v1.1: G-7)** Every version carries `officeContact`, invented per project: Greenfield staging "0917 000 0000 or office@example.org", Gentri Heights staging "0917 000 0001 or gentri.office@example.org". A test may republish a later version with a changed contact ("0917 000 0002 or office2@example.org").

**"Today" is never the real date** (owner's standing practice). Every case that depends on the date sets it: the controllable server clock (emulator) is set to the fixed Manila date and time the case names (Dec 1, 2026 and so on), and any date logic the build exposes as a plain function takes "today" as a value passed in. Where a case says "{today}", it means the date the case set on the clock. Date-dependent cases (marked **Two zones**) run with the browser and test runner in both **Asia/Manila** and **UTC**, and must give the same Manila date in both. Fixture names are invented and carry the ZZ prefix; no real homeowner appears.

### Round-trip register

Developer publishes → every person reads and acknowledges → staff read the status. One row per field or status value.

| # | Field / status | Written where, by whom | Read back where, by whom | Cases |
|---|---|---|---|---|
| 1 | `privacyNotices/{seq}.sections[]` (headings, paragraphs) | Publish script, developer | Gate page (every signed-in role), account menu "Privacy notice" (every signed-in role), sign-in page link (signed-out visitor) | A1, D1, D6, M9 |
| 2 | `label` ("1.1") | Publish script | Sub-heading "Version {n} · effective {date}" on the gate and account menu view; directory row "Privacy notice v{n} read {date}" (admin, treasurer); activity log entry (REQ-006) | A3, D2, E1, H8 |
| 3 | `effectiveDate` | Publish script | Sub-heading "effective {date}" on the gate, account menu view and signed-out view | A3, D2, F6 |
| 4 | `material` | Publish script (raises `lastMaterialSeq` when true) | Gate decision (shown again or not); heading "We've updated our privacy notice"; activity log "(material change)" | B1, B4, H8 |
| 5 | `whatChanged[]` | Publish script, from the DPO's bullets (2–5 for a material version; script-checked, G-12) | "What changed" above the full text on the gate for a person behind a material change: the bullets of **every material version after their acknowledged `seq`**, newest first, each under "Version {label} · effective {date}"; minor versions' bullets never shown (v1.1: G-6). **Deliberately not shown** to a first-time reader (G-5) or on the account menu / signed-out view (G-6) | B2, B8, B9, B12, B13, D11, D13 |
| 6 | `publishedBy`, `dpoRequestRef`, `publishedAt` | Publish script | **Deliberately not shown** on any notice screen. `dpoRequestRef` and the developer appear in the activity log entry (REQ-006 `requestRef`, actor "Developer {name}") | H7, H8 |
| 7 | `config/privacy.currentSeq` | Publish script, same batch as the version | Which version the gate, account menu and sign-in link load; the rule that refuses an acknowledgement of any other version | A1, C2, G1 |
| 8 | `config/privacy.lastMaterialSeq` | Publish script (material change only) | Gate decision: shown when `privacyAck` is missing or `privacyAck.seq < lastMaterialSeq` | B1, B4, B5 |
| 9 | `users/{uid}.privacyAck.seq` and `.label` (label must equal `privacyNotices/{seq}.label`, v1.1: G-2) | The person, pressing "Continue" on the gate, or "I've read version {label}" on the account menu view (v1.1: G-3) | Gate decision on every open (the person); account menu footer "You read version {ack label} on {date}." (the person, v1.1: G-3); household detail row per G-4: "Privacy notice v{label} read {date}" (current or minor-behind), "Privacy notice v{ack label} read {date} · v{label} not read yet" (material-behind) (admin office, treasurer) | A5, E1, E3, E4, C6, C17, D2, D4, T2 |
| 10 | `users/{uid}.privacyAck.at` (server time; first date stands, re-acknowledging the same version refused, v1.1: G-8) | The person's write; rules force `request.time` | Directory row date (admin, treasurer); account menu footer date (the person) | A6, C4, C8, E11, F1, F2, F4 |
| 11 | No `privacyAck` (never acknowledged) | Nobody | Gate shows the notice, heading "Privacy notice", no "What changed" even when a later material version is current (the person, v1.1: G-5); account menu footer "You haven't read this notice yet." (the person, v1.1: G-3); directory row "Privacy notice not read yet" (admin, treasurer) | A1, B9, D3, E2 |
| 12 | "I don't agree" pressed | Nothing is written (no acknowledgement, no refusal record) | The person: "You've been signed out. To ask about how your data is used, contact the admin office at {office contact}." The directory keeps showing "not read yet" or the previous version. **Deliberately** no record of the refusal (REQ-005 scenario) | A9, A10, E2 |
| 13 | `auditLog` `privacy.published` (seq, label, material) | Publish script, same batch | Activity log, Privacy filter: **(v1.2)** "Developer {name} published privacy notice version 2 (material change)", the REQ-006 sentence H8 already asserts (board, treasurer, admin office; **guards refused** by the log's role list, REQ-006 r6, Q1; TC-06 owns that refusal) | H7, H8 |
| 14 | `privacyNotices/{seq}.officeContact` (v1.1: G-7) | Publish script, from the per-project text file (script refuses it empty, G-12) | The signed-out message after "I don't agree" (the person, now signed out), from the **current** version | A9, A17, A18, H19 |
| 15 | No `config/privacy` (nothing published yet; a successful read that finds nothing) (v1.1: G-17) | Nobody (new environment before the first publish) | No gate for any role; account menu and sign-in link "The privacy notice hasn't been published yet. Contact the admin office."; directory rows carry **no** privacy line; error monitoring "privacy notice not published" once per day per project (developer) | S2, S3, S7, S8, S9 |
| 16 | Behind-a-minor footer and "I've read version {label}" button (v1.1: G-3) | Shown by the app from `privacyAck.seq` vs `currentSeq` and `lastMaterialSeq`; the button writes row 9 | The person on the account menu view; the new acknowledgement is read back in the footer "You read version {label} on {today}." and on the directory row (admin office, treasurer) | D4, D8, D10, T1–T8, E10 |
No read-back cell is empty. (Row numbers 1–13 are v1's; 14–16 are added in v1.1.)

### Gate decision: status enumeration

Rule under test (r5): the gate shows the notice "when `privacyAck` is missing or `privacyAck.seq < lastMaterialSeq`", and the acknowledgement is accepted only when `privacyAck` holds only `seq`, `label`, `at`; `seq == config/privacy.currentSeq`; `label == privacyNotices/{seq}.label`; `at == request.time`; and the record has no `privacyAck` yet or its stored `seq < currentSeq` (G-8). One row per prior state of the person's acknowledgement, plus "nothing published"; one column per event. **Refused** cells are cases too.

| Prior `privacyAck` ↓ / event → | Sign in / open the portal | Press Continue (names current seq) | Write naming an older seq | Write naming a higher seq | Minor correction published | Material change published | Account menu view | Directory row |
|---|---|---|---|---|---|---|---|---|
| **Nothing published** (no `config/privacy`) (v1.1: G-17) | No gate, straight on (S2) | n/a (no gate) | **Refused** (no `currentSeq` to match) (S11) | **Refused** (S11) | First publish is version 1, always material (H12) → gate at next open | (same) | "The privacy notice hasn't been published yet. Contact the admin office." (S7) | No privacy line (S3) |
| **Missing** (never acknowledged) | Gate shown, heading "Privacy notice" (A1) | Accepted, lands on next page (A5) | **Refused** (C2) | **Refused** (C3) | Gate still shown at next open, now the new label (B6) | Gate still shown at next open; heading "Privacy notice", no "What changed" (B9; v1.1: G-5) | Current version; footer "You haven't read this notice yet."; no button (D3, D10) | "Privacy notice not read yet" (E2) |
| **seq == currentSeq** (up to date) | No gate (A7) | **Refused** (re-acknowledging, G-8); the app treats it as success and carries on; first date stands (C8, C13, G6) | **Refused** (C2) | **Refused** (C3) | No gate (B3) | Gate at next open or reload, "We've updated…" (B1); nothing mid-session (B11; G-9) | "You read version {label} on {date}." no button (D2, D10) | "Privacy notice v{label} read {date}" (E1) |
| **currentSeq > seq ≥ lastMaterialSeq** (behind by a minor correction only) | No gate (B3) | n/a on the gate; the account menu button writes the current seq: Accepted (C9, T2) | **Refused** (C2) | **Refused** (C3) | No gate (B3) | Gate at next open (B7) | New label in full; "You read version {ack} on {date}. Version {label} corrects small details, so you don't need to read it again." + button "I've read version {label}" (D4, D8; v1.1: G-3) | "Privacy notice v{ack} read {date}" (E3; v1.1: G-4) |
| **seq < lastMaterialSeq** (behind a material change) | Gate shown, "We've updated…" with What changed for every material version after `seq` (B1, B2, B12) | Accepted, gate gone (B4) | **Refused** (C2) | **Refused** (C3) | Gate still shown, new label; What changed still lists only material versions (B8; v1.1: G-6) | Gate still shown, newest version; bullets of each skipped material version (B12) | Reachable only mid-session (G-9): current version, no "What changed" (D11); footer wording **Gap NG-1** (D12) | "Privacy notice v{ack} read {date} · v{label} not read yet" (E4; v1.1: G-4) |
| **seq > currentSeq** (data in an impossible shape: pointer rolled back by hand) | Treated as up to date, no crash (S4) | **Refused** (stored seq not below currentSeq); no gate shown anyway (S4) | **Refused** | **Refused** | n/a | Gate if below lastMaterialSeq | No crash (S4) | No crash (S4) |

**Acknowledgement write: field enumeration** (all **Refused** unless stated; C-block)

| Write by the person to `users/{own uid}` | Expected |
|---|---|
| Only `privacyAck {seq: currentSeq, label, at: request.time}` | **Allowed** (C1) |
| `privacyAck` plus `name` (or `email`, `createdAt`, `role`, `staffRole`) | Refused (C5) |
| `privacyAck.at` = phone clock, 2 minutes behind or ahead | Refused (C4) |
| `privacyAck.seq` = currentSeq − 1, or currentSeq + 1, or a string "3" | Refused (C2, C3, C7) |
| `privacyAck.label` not matching the version's label (e.g. "99", or "1" = an older version's real label) with the right seq | Refused (C6, C17; v1.1: G-2) |
| Missing `privacyAck.seq` or `.at`; extra keys inside `privacyAck` | Refused (C7; v1.1: G-2) |
| A second valid acknowledgement of the version already stored (same seq) | Refused; first date stands (C8; v1.1: G-8) |
| `privacyAck` on another person's `users/{uid}` | Refused (C10) |
| Deleting `privacyAck` (to be asked again, or to erase the record) | Refused (C11) |
| A **create** of `users/{own uid}` that already carries `privacyAck` | Refused (C14; v1.1: G-1) |
| A create of `users/{own uid}` with `name`, `email`, `createdAt` only (REQ-001 r4) | **Allowed**, unchanged by this feature (C16) |
| An update that changes only `name`, or adds `phone`, with no `privacyAck` | Refused (C15; REQ-001 r4/r5 regression) |

---

## Test plan

### 1. Smoke

The standing smoke pass (`smoke.spec.js`) runs on the mock-up's role menus and has no notice. This change adds a page every role must pass through, which would block every existing smoke check once the gate ships. **Smoke additions for QE:**

1. The **gate page** opens after sign-in for an account with no acknowledgement (heading "Privacy notice", tick box, disabled "Continue", "I don't agree"; no page error), and "Continue" leads on to that role's first page.
2. **Account menu → "Privacy notice"** opens the current version for a signed-in person.
3. The **sign-in page "Privacy notice" link** opens the notice without signing in.
4. Smoke fixture accounts must hold a current acknowledgement (or pass the gate in a setup step), or every other smoke check stops at the gate. QE to decide how; flagged here because it touches the whole suite.
5. **(v1.1: G-17)** The smoke environment must have version 1 **published**. With nothing published there is no gate at all (S2), so smoke would pass while never exercising the gate. Same reason as REQ-005's go-live checklist (version 1 published before the first invitation).

v1.1 adds no new screen: the "I've read version {label}" button (T-block) sits on the existing account menu view (smoke item 2).

### 2. Acceptance

Every Gherkin scenario in REQ-005 maps to at least one case:

| REQ-005 scenario | Cases |
|---|---|
| A homeowner sees the notice at first sign-in | A1, A2, A4 |
| The acknowledgement is recorded `@r5-changed` | A5, A6, A7, A8, P1, E1 |
| Pressing Continue twice records once | G1, G2, G3 |
| A material change asks again | B1, B2, B4 |
| A minor correction does not ask again | B3, D4 |
| A person who does not agree is signed out | A9, A10, A11 |
| Staff see the notice too | A12, A13, A14 |
| The notice can be read at any time `@r5-changed` | D1, D2, D6 |
| The notice fails to load | Q5, Q6, P9 |
| A person who has not read the notice yet, seen by staff `@r5-changed` ("never acknowledged any version") | E2 |
| Only the server time is recorded | C1, C4, C2 |
| The notice changes while the page is open | G4, G5 |
| The treasurer sees who has read the notice | E1, M5 |
| **r5** The acknowledgement is the only change a person can make to their record (G-1) | C5, C14, C15, C16, C12 |
| **r5** The stored label must match the version (G-2) | C6, C7, C17 |
| **r5** Re-acknowledging keeps the first date (G-8) | C8, C13, G6, E11 |
| **r5** The account menu after a minor correction is honest about what was read (G-3) | D4, D8, T1, T2, T3 |
| **r5** The directory row for each acknowledgement state (G-4), one case per Examples row | E1, E3, E4, E2 (row 4 with N2 current: E9) |
| **r5** Someone who never read any version sees the first-time page (G-5) | B9, B14 |
| **r5** A person who skipped several versions sees every material change since they last read (G-6) | B12, B13, B15, D11, D13 |
| **r5** The "I don't agree" message names the HOA's office contact (G-7) | A9, A17, A18 |
| **r5** A material change published during an open session waits for the next open (G-9) | B11, B16, B17 |
| **r5** The name page comes before the notice (G-10) | P11, C12 |
| **r5** A deep link is kept through the notice (G-13) | P1, P12 |
| **r5** The notice comes before an important announcement (G-14) | P10, P13 |
| **r5** Continue while offline gives up after 15 seconds (G-15) | Q8, Q14, Q15, Q16 |
| **r5** The verification banner shows on the notice page (G-16) | Q13, Q17 |
| **r5** The publish script refuses a wrong version (G-11, G-12) | H10, H11, H12, H13, H14, H15, H16, H17, H18, H19, H20 |
| **r5** Before any version is published (G-17) | S2, S3, S7, S8, S9, S10, S11 |

No acceptance criterion is without a case.

### 3. Regression

What else could break, and why:

- **Every signed-in route now passes through the gate.** REQ-001's landing rules (Enter your invite code, What's your name?, dashboard, the page asked for by a deep link, the guard holding page) and REQ-002's role router are all re-entered after "Continue". A gate bug either locks everyone out (a load error with no way past) or lets nobody past on a new version. Re-run TC-01's landing and deep-link cases and TC-02's menu-per-role cases with the gate in place.
- **(v1.1: G-10)** **Page order after sign-in is now fixed** by REQ-001 r5: "What's your name?" (only when needed) → privacy notice → the page asked for. TC-01's create-if-missing and "What's your name?" cases must be re-run with the gate in place; a create-if-missing step that runs *after* the gate makes every acknowledgement fail (the update needs an existing record).
- **`users/{uid}` rules change twice** (REQ-001 r4 made it create-only; REQ-005 r5 adds **one** update clause for `privacyAck` alone, with label and re-acknowledge checks, and a treasurer read). TC-01's `users` rules cases and TC-02-B8 ("adding `role` or `staffRole` to `users/{own uid}` is refused") must be re-run: the new update clause must not open any other field (C5, C15), and the create must still refuse `privacyAck` (C14) while accepting REQ-001's three keys (C16). TC-02's rules matrix needs two new rows (treasurer reads `users` → allowed; board, guard read `users` → refused).
- **First public Firestore reads** (`config/privacy`, `privacyNotices`). A rules mistake that widens public read to `config/*` would expose `config/settings` and `config/payment` (REQ-007) to signed-out visitors. M-block re-checks every neighbouring `config` document.
- **Household detail (REQ-004 4E, TC-04)** gains a status line per person, now in four states (G-4), the longest being "Privacy notice v1 read Dec 1, 2026 · v2 not read yet", and none at all before the first publish (G-17). Re-run TC-04's 4E cases (People with portal access, Remove) at 375 px.
- **(v1.1: G-15)** **REQ-001's 15-second limit** now covers "Continue" on the gate with its own message; TC-01's 15-second cases and TC-04-Y (person record and 15-second limit) share the mechanism.
- **(v1.1: G-16)** **REQ-001's verification banner** now shows on the signed-in notice page and must not cover the sticky footer; re-run TC-01's banner cases.
- **(v1.1: G-17)** **A new environment with nothing published lets everyone in with no gate.** If staging or production ever loses `config/privacy`, the gate silently disappears; a failed read must still block (S10, P9). Production go-live checklist: version 1 published before the first invitation (TC-04's invite flows depend on it).
- **Sign-out (REQ-001)**: "I don't agree" signs out; the shared-phone and back-forward cache cases in TC-01 apply to it.
- **Activity log (REQ-006, TC-06)**: `privacy.published` is the first entry written by a script rather than a callable; TC-06's Privacy filter and sentence cases depend on it.
- **Important announcement pop-up (REQ-017, S3; mock-up NAV-05)**: a pop-up on sign-in could cover the notice or appear before it (failure pattern: a modal mid-flow). **(v1.1: G-14)** Order is now fixed: notice first, pop-up on the page the person lands on (P10, P13). REQ-017's BA is to mirror it; TC-17's pop-up cases should be re-run with the gate in place.
- **Open defect DEF-001**: the notice page and sticky footer are phone-first; Q1, Q2 must pass on the `mobile` project.

**Existing specs and screens QE should re-run:** `tests/specs/ui/smoke.spec.js` (all SMK-*; see smoke item 4), `tests/specs/ui/navigation.spec.js` NAV-01, NAV-02, NAV-04 (reload keeps the screen), NAV-05 (announcement pop-up on load), NAV-06 (Escape), NAV-07 / NAV-08 (375 px, DEF-001); TC-01 landing, deep-link, sign-out, create-if-missing / "What's your name?", 15-second limit, verification banner and `users` rules cases; TC-02 B8 and the rules matrix; TC-04 4E cases and Y-block; TC-17 important-announcement pop-up cases (once written).

**Not affected:** billing, payments, settings, bookings, vehicles, guest passes and the guard's scan flow beyond the one-time gate. No financial figure is read or written by this feature.

### Known failure patterns, checked

| Pattern | Applies? | Cases |
|---|---|---|
| Copy promises what the code doesn't do | Yes: "You read version {ack} on {date}… you don't need to read it again" after a minor correction; "no acknowledgement is recorded"; "his account and his household's records are unchanged"; "anyone can open without signing in"; "I've read version {label}" must actually store it (v1.1) | D4, A10, A11, D6, T2 |
| A value written for one role, never shown back | Yes: `privacyAck.label` and `.at` (directory, account menu), `dpoRequestRef` (activity log), `whatChanged`, `officeContact` (v1.1: G-7) | Register rows 2, 5, 6, 9, 10, 14; E1, H8, A17 |
| Status-gated rule checked for one transition only | Yes: the gate and the write rule | Status enumeration; B-block, C-block |
| Same concept, different word on another screen | Yes: "Privacy notice" never "privacy policy" or "consent"; "v{n}" vs "Version {n}" | R1, R2 |
| Dates computed in UTC where the user means local | Yes: acknowledgement date near Manila midnight; effective date shown on a laptop in another zone; the script's "effective date after today in Manila" check at Manila midnight (v1.1: G-11) | F1, F2, F3, F6, H14, H15 |
| A derived figure doesn't refresh after a related write | Yes: the gate decision and the directory row after an acknowledgement or a new version; the account menu footer after "I've read version {label}" | E5, B10, T3, T5 |
| Zero and "not set" look the same | Yes: no `privacyAck` vs an old one; no `config/privacy` (nothing published: no gate) vs a load error (blocks) (v1.1: G-17); never-read footer vs read footer | E2, E4, S2, S3, S10, D3 |
| A write silently refused by security rules | Yes: a stale-version save must say why, not just stay on the page. **Inverse in v1.1 (G-8):** a re-acknowledgement *is* refused on purpose and the app must carry on as success, not show an error or stay stuck | G4, C8, C13, Q14, C-block (explicit refusal asserted) |
| Double-tap / two devices create duplicates | Yes: Continue twice, two devices, "I've read version {label}" twice or from two sessions | G2, G3, G6, T4, T9 |
| Stale reference | Yes: version published while the page is open; while signed in elsewhere (next open only, G-9); version published while the account menu view is open (NG-2) | G4, G5, B11, B16, T7 |
| Backdrop click loses work or leaves stale state | Not a modal (full page). Back button from the gate: P5. A mid-session publish must not wipe a half-filled form (v1.1: G-9) | P5, B17 |
| A modal appearing mid-flow blocks the next action | Yes: important announcement pop-up at sign-in, now ordered after the notice (v1.1: G-14) | P10, P13 |
| Assumed SDK/network behaviour baked into a case | Yes: offline detection and a queued offline write that lands later (G-15 says the next press then succeeds; how the SDK delivers it is not asserted) | Q7, Q8, Q14 (assumptions marked) |
| Data leaking across households or roles | Yes: public reads must stop at the notice; `users` read by treasurer only among new roles | M-block |

### Scenario list by mandatory type

- **Negative**: acknowledgement naming a stale, future or malformed version; a label that doesn't match its version; extra keys; re-acknowledging the same version; a create carrying `privacyAck`; an update of `name` or `phone`; phone clock; extra fields; another person's record; deleting the record; Continue unticked; publish script with a wrong confirmation, an existing or skipped seq, a reused label, a future date, no sections, wrong bullet count, no office contact; client write to `privacyNotices` or `config/privacy`; signed-out reads of anything but the notice; board and guard reading `users`; a write when nothing is published. C-block, A2, H4, H6, H10–H19, M-block, S10.
- **Boundary**: first version vs later; minor vs material; several versions skipped (material, minor, material); acknowledged exactly at a material seq; never read with a material version current; acknowledgement at 11:59 PM and 12:00 AM Manila; effective date shown across zones; publish effective today vs tomorrow at Manila midnight; 1 / 2 / 5 / 6 "What changed" bullets; labels "1.9" then "1.10"; nothing published yet; a save answered at 14 s vs given up at 15 s; `seq` 9 vs 10 compared as numbers, not strings. B5, B8, B9, B12–B15, F1–F6, H14, H15, H17, H18, H20, Q8, Q15, S2, S5.
- **Usability**: 16 px text, real headings, tick box 44 × 44 px with visible label, hint not colour alone, focus on heading, sticky footer at 375 px, no forced scroll, Saving…, loading skeleton, error, offline and gave-up lines that say what to do, verification banner not covering the footer, "I've read version {label}" button reachable and labelled, keyboard only. Q-block, T1, T6.
- **Navigation**: gate before each role's first page; "What's your name?" before the gate; deep link kept through the gate, subject to REQ-002's access check; refresh and Back on the gate; account menu and sign-in link and back; staying on the account menu view after "I've read version {label}"; after "I don't agree"; the important-announcement pop-up after the gate; the treasurer switch; homeowner can't reach staff status. P-block, T8.

---

## Layer legend (QE)

QE filled in each live case's **Layer** at triage on 2026-12-07, against this plan v1.1 (owner-approved 2026-12-07, REQ-005 r5). Nothing else in a case was changed; the retired F7 keeps its `TBD — QE` as it stands. The reasons, the Unit list for Dev, the locator contract, the spec list, the automation order and the findings are in **QE triage** at the end. Rows, with each case's status (Planned, NG-n part held, *provisional*), are in [COVERAGE-MAP.md](COVERAGE-MAP.md).

| Layer | Meaning here | Owner |
|---|---|---|
| **Unit** | Vitest on a plain module (no DOM, no Firebase, no network, no clock read): the gate decision, "What changed" selection, the account menu footer and button, the directory row, Manila dates, the acknowledgement payload, the publish script's checks, the gate and button controllers behind injected ports and an injected clock, the landing order | Dev writes, QE reviews |
| **API** | Firestore rules on the Emulator Suite with `@firebase/rules-unit-testing`, and the publish script run against an emulator project. No browser | QE |
| **UI** | Playwright against the emulator-backed app: what only a browser shows, plus one check that each result is displayed. *(mobile)* rows run in the `mobile` project | QE |
| **Journey** | One end-to-end happy path, crossing layers on purpose: sign in → gate → tick → Continue → admin office sees "Privacy notice v1 read {date}" (A6) | QE |
| **Manual** | A look-and-feel judgement (R3) or an exploratory charter (X1, X2). *(staging)*: the error-monitoring service on `hoa-portal-staging` (S9) | QE |

**Time:** the Firestore emulator's `request.time` can't be moved, so API cases that need an earlier acknowledgement seed `privacyAck.at` with the Admin SDK instead of moving a server clock, and the exact Manila boundaries (11:59 PM vs 12:00 AM, the script's "today") are proven at Unit with "now" passed in. Every privacy Unit module runs under `TZ=Asia/Manila` and `TZ=UTC`.

---

## A. First sign-in, acknowledge, decline

#### TC-05-A1: An account with no acknowledgement sees the notice before any other signed-in page
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** N1 published; U-JUAN has no `privacyAck`.
- **Action:** Sign in with email and password.
- **Expected:** The first signed-in page is headed "Privacy notice", with the full N1 text. No dashboard, Dues & Payments or "Enter your invite code" content is shown before it.
- **Don't assert:** the notice text itself (placeholder; Blocked — DPO).

#### TC-05-A2: "Continue" is disabled until the box is ticked
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** U-JUAN on the gate page.
- **Action:** Press "Continue" without ticking; then tick; then untick.
- **Expected:** Unticked: "Continue" is disabled and pressing it records nothing; the hint "Tick the box to continue" is shown. Ticked: "Continue" is enabled and the hint is gone. Unticked again: disabled again.
- **Don't assert:** the disabled styling.

#### TC-05-A3: The sub-heading shows the version label and the effective date
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** N1 current.
- **Action:** Open the gate.
- **Expected:** "Version 1 · effective Dec 1, 2026".
- **Don't assert:** placement on the page.

#### TC-05-A4: The tick box carries the copy of record
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Action:** Read the gate's controls.
- **Expected:** Tick box "I have read and understood the privacy notice"; primary "Continue"; secondary "I don't agree". The word "agree" appears only on the decline button (decision 2: acknowledgement, not consent).
- **Don't assert:** button order.

#### TC-05-A5: Ticking and pressing Continue stores an acknowledgement of the current version
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** Provisional — design
- **Setup:** N1 current (`currentSeq` 1).
- **Action:** Tick, press "Continue"; read `users/{U-JUAN}`.
- **Expected:** `privacyAck` = `{seq: 1, label: "1", at: <server time>}`; no other field of the document changed.
- **Don't assert:** the exact timestamp.

#### TC-05-A6: The stored date is Manila's date of the acknowledgement
**Priority** P1 · **Type** Integration · **Layer** Journey · **Writes** Yes
**Role:** Homeowner (U-JUAN); Admin office reads. **Tags:** Staging note: controllable server clock
- **Setup:** Server time Dec 1, 2026, 10:00 AM Manila.
- **Action:** U-JUAN acknowledges; S-ADMIN opens HH-A household detail.
- **Expected:** U-JUAN's row reads "Privacy notice v1 read Dec 1, 2026".
- **Don't assert:** time of day (not shown).
- **Owns:** the write → stored server date → row date chain. E1 owns only the row's wording from a seeded acknowledgement; QE need not re-prove the date in E1. (v1.1 peer review)

#### TC-05-A7: After acknowledging, the next sign-in skips the notice
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** U-JUAN acknowledged N1.
- **Action:** Sign out; sign in again.
- **Expected:** He lands on his dashboard with no notice page in between.
- **Don't assert:** dashboard content.

#### TC-05-A8: "Continue" lands a linked homeowner on the dashboard and a not-linked account on "Enter your invite code"
**Priority** P1 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN) and not-linked account (U-NEW). **Tags:** (v1.1: r5, scenario reworded; the deep-link half is P1)
- **Setup:** Each signed in from the plain sign-in page (no page asked for before signing in).
- **Action:** Each acknowledges from the gate.
- **Expected:** U-JUAN lands on his dashboard; U-NEW lands on "Enter your invite code".
- **Don't assert:** any toast (none is specified).

#### TC-05-A9: "I don't agree" signs the person out and shows the office contact
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner (U-JUAN), Greenfield staging. **Tags:** (v1.1: G-7)
- **Setup:** N1 current with `officeContact` "0917 000 0000 or office@example.org".
- **Action:** On the gate, press "I don't agree".
- **Expected:** He is signed out (a signed-in page opened by URL afterwards goes to sign-in) and sees "You've been signed out. To ask about how your data is used, contact the admin office at 0917 000 0000 or office@example.org." (the current version's `officeContact`), never a blank or a `{office contact}` token.
- **Don't assert:** layout of the signed-out page.

#### TC-05-A10: "I don't agree" records no acknowledgement
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** Provisional — design
- **Action:** Tick the box, then press "I don't agree"; read `users/{U-JUAN}`.
- **Expected:** No `privacyAck` field; the document is byte-for-byte unchanged.
- **Don't assert:** —

#### TC-05-A11: "I don't agree" leaves the account and the household's records unchanged
**Priority** P1 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** Staging note: admin SDK read
- **Setup:** Snapshot `users/{U-JUAN}`, `members/{HH-A}_{U-JUAN}`, `households/{HH-A}`.
- **Action:** Press "I don't agree"; re-read the snapshot documents and the Auth account.
- **Expected:** The Auth account still exists and is enabled; the member link, household and user documents are unchanged; no `auditLog` entry whose actor or target is U-JUAN (or HH-A) is written. (v1.1 peer review: scoped to U-JUAN so the case can share a lane.)
- **Don't assert:** `updatedAt` fields that the platform touches for unrelated reasons.

#### TC-05-A12: The treasurer sees the notice before the staff dashboard
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** —
- **Action:** Sign in.
- **Expected:** The gate is the first page; after "Continue" the treasurer dashboard opens.
- **Don't assert:** dashboard content.

#### TC-05-A13: Admin office and board accounts see the notice before their first page
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Admin office (S-ADMIN-2), Board (S-BOARD-2), both with no `privacyAck`. **Tags:** (v1.1 peer review: fixtures named)
- **Action:** Each signs in.
- **Expected:** The gate is shown first; after "Continue" each lands on its own dashboard.
- **Don't assert:** menus (TC-02).

#### TC-05-A14: A guard sees the notice before the guard page
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Guard (S-GUARD). **Tags:** —
- **Action:** Sign in; acknowledge.
- **Expected:** The gate is shown first; after "Continue" the guard lands on its own first page (holding page or Scan Pass).
- **Don't assert:** guard screens' content.

#### TC-05-A15: A treasurer who is also a homeowner acknowledges once, for both views
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Treasurer and member of HH-C (S-TREAS). **Tags:** —
- **Action:** Acknowledge on sign-in; switch to "My household"; switch back.
- **Expected:** No second gate on either switch; one `privacyAck` on her `users` record.
- **Don't assert:** the switch control (TC-02).

#### TC-05-A16: Signing in again after "I don't agree" shows the notice again
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** U-JUAN pressed "I don't agree".
- **Action:** Sign in again.
- **Expected:** The gate is shown again, box unticked.
- **Don't assert:** —

#### TC-05-A17: Each HOA's "I don't agree" message names its own office contact (v1.1: G-7)
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Homeowner on the Gentri Heights staging project (fixture member with no `privacyAck`). **Tags:** Staging note: second brand's project
- **Setup:** Gentri Heights' current version carries `officeContact` "0917 000 0001 or gentri.office@example.org"; Greenfield's carries "0917 000 0000 or office@example.org".
- **Action:** On the Gentri Heights gate, press "I don't agree".
- **Expected:** The message ends "…contact the admin office at 0917 000 0001 or gentri.office@example.org."; Greenfield's contact never appears.
- **Don't assert:** branding of the page.

#### TC-05-A18: The office contact comes from the current version, not an older one (v1.1: G-7)
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ANA). **Tags:** Staging note: publish a minor version with a changed contact
- **Setup:** N1 carries "0917 000 0000 or office@example.org"; N1.1 (current) carries "0917 000 0002 or office2@example.org". U-ANA has no `privacyAck`.
- **Action:** On the gate, press "I don't agree".
- **Expected:** The message names "0917 000 0002 or office2@example.org".
- **Don't assert:** —

## B. New versions: material change and minor correction

#### TC-05-B1: After a material change, a person who acknowledged the previous version sees "We've updated our privacy notice"
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** Staging note: publish N2 with the script mid-case
- **Setup:** U-JUAN acknowledged N1 (seq 1). Publish N2 (material) with the server clock on its effective date, Jan 1, 2027 (v1.1: G-11, the script refuses a future date).
- **Action:** U-JUAN opens the portal.
- **Expected:** The gate is shown with heading "We've updated our privacy notice" before any other page; box unticked; "Continue" disabled.
- **Don't assert:** text body.

#### TC-05-B2: The material-change gate shows "What changed" above the full text
**Priority** P2 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** As B1.
- **Expected:** "What changed" with N2's 3 bullets appears above the first section of the full text; the full text follows in the same page.
- **Don't assert:** bullet wording (Blocked — DPO).

#### TC-05-B3: After a minor correction, an up-to-date person is not asked again
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** Staging note: publish N1.1
- **Setup:** U-JUAN acknowledged N1. Publish N1.1 (minor).
- **Action:** U-JUAN opens the portal.
- **Expected:** He lands on his dashboard with no gate.
- **Don't assert:** —

#### TC-05-B4: Acknowledging the material change clears the gate
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** Provisional — design
- **Setup:** As B1.
- **Action:** Tick, Continue; sign out and in.
- **Expected:** `privacyAck.seq` = 3, label "2"; no gate on the next sign-in.
- **Don't assert:** —

#### TC-05-B5: Versions compare as numbers: seq 10 is newer than seq 9
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** Provisional — design
- **Setup:** Emulator: `currentSeq` 10, `lastMaterialSeq` 10, labels "9" and "10"; U-JUAN's `privacyAck.seq` = 9.
- **Action:** Open the portal.
- **Expected:** The gate is shown (9 < 10). With `privacyAck.seq` = 10 instead: no gate. (Guards against string comparison, where "10" < "9".)
- **Don't assert:** —

#### TC-05-B6: A person who never acknowledged sees the corrected version after a minor correction
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ANA). **Tags:** —
- **Setup:** U-ANA has no `privacyAck`; N1.1 published.
- **Action:** Open the portal.
- **Expected:** Gate shown with "Version 1.1"; acknowledging stores seq 2.
- **Don't assert:** heading wording.

#### TC-05-B7: A person behind only by a minor correction can still be asked to acknowledge after the next material change
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-MARIA). **Tags:** —
- **Setup:** U-MARIA acknowledged N1 (seq 1); N1.1 (minor) then N2 (material) published.
- **Action:** Open the portal.
- **Expected:** Gate shown for version 2.
- **Don't assert:** —

#### TC-05-B8: A person who skipped several versions sees only the newest, once
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** (v1.1: G-6)
- **Setup:** U-JUAN at seq 1; publish N2 (material) and then N2.1 (minor).
- **Action:** Open the portal; acknowledge.
- **Expected:** One gate, for label 2.1 (the current version, "Version 2.1 · effective Jan 10, 2027"); acknowledging stores seq 4, label "2.1"; no second gate follows. (Which bullets show is B12 / B13.)
- **Don't assert:** the bullets (B12, B13).

#### TC-05-B9: A first-time reader sees the heading "Privacy notice" even when a later material version is current
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ANA). **Tags:** (v1.1: G-5)
- **Setup:** N2 current (material, `lastMaterialSeq` 3); U-ANA has no `privacyAck`.
- **Action:** Sign in.
- **Expected:** Gate shown for version 2, headed "Privacy notice"; "We've updated our privacy notice" does not appear.
- **Don't assert:** "What changed" (B14).

#### TC-05-B10: Staff see the directory row change after a person acknowledges a material change
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN) acknowledges; Admin office reads. **Tags:** —
- **Setup:** As B4.
- **Action:** S-ADMIN reopens HH-A household detail after U-JUAN acknowledges version 2.
- **Expected:** "Privacy notice v2 read {Manila date of the acknowledgement}".
- **Don't assert:** whether an already-open detail page updates without a reload (not specified).

#### TC-05-B11: A material change published during an open session doesn't interrupt navigation in that session
**Priority** P2 · **Type** Concurrency · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-MARIA). **Tags:** (v1.1: G-9) · Staging note: publish mid-session
- **Setup:** U-MARIA signed in on her dashboard, up to date with N1; publish N2 (material).
- **Action:** Without reloading, she navigates to Dues & Payments, then back to the dashboard.
- **Expected:** Both pages open as usual; no gate, banner or prompt appears in this session.
- **Don't assert:** what happens on reload (B16).

#### TC-05-B12: After skipping material, minor and material versions, "What changed" lists each material version's bullets, newest first (v1.1: G-6)
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** Staging note: publish N2, N2.1, N3 in turn on their effective dates
- **Setup:** U-JUAN acknowledged N1 (seq 1); N2 (material), N2.1 (minor), N3 (material) published; N3 current.
- **Action:** Open the portal.
- **Expected:** Heading "We've updated our privacy notice"; "What changed" shows "Version 3 · effective Feb 1, 2027" with N3's 2 bullets, **then** "Version 2 · effective Jan 1, 2027" with N2's 3 bullets; both above the full text of version 3.
- **Don't assert:** bullet wording (placeholder text).

#### TC-05-B13: A minor version's bullets are never shown in "What changed" (v1.1: G-6)
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** As B12 (N2.1's file carries one bullet "N2.1-bullet").
- **Expected:** "N2.1-bullet" and a "Version 2.1" sub-heading appear nowhere in "What changed".
- **Don't assert:** —

#### TC-05-B14: A first-time reader sees no "What changed" (v1.1: G-5)
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ANA). **Tags:** —
- **Setup:** As B9 (never acknowledged; N2 or N3 current, both material).
- **Expected:** No "What changed" section and none of N2's or N3's bullets; the full text starts directly under the sub-heading.
- **Don't assert:** —

#### TC-05-B15: A person who acknowledged a material version sees only the material versions after it (v1.1: G-6)
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-MARIA). **Tags:** —
- **Setup:** U-MARIA acknowledged N2 (seq 3, itself material); N2.1 then N3 published.
- **Action:** Open the portal.
- **Expected:** "What changed" shows only "Version 3 · effective Feb 1, 2027" and N3's bullets; N2's bullets (already read) are not shown.
- **Don't assert:** —

#### TC-05-B16: After a mid-session material change, the next reload shows the gate before any page (v1.1: G-9)
**Priority** P1 · **Type** Concurrency · **Layer** UI · **Writes** No
**Role:** Homeowner (U-MARIA). **Tags:** Staging note: publish mid-session
- **Setup:** As B11.
- **Action:** Reload the page (and, separately, close the tab and open the portal again).
- **Expected:** Both times "We've updated our privacy notice" is shown before any other page, with no content of the page she was on shown first.
- **Don't assert:** —

#### TC-05-B17: A half-filled form is not lost when a material change is published mid-session (v1.1: G-9)
**Priority** P2 · **Type** Stale reference · **Layer** UI · **Writes** No
**Role:** Homeowner (U-MARIA). **Tags:** Staging note: publish mid-session; any homeowner form that exists in the build (e.g. a request form)
- **Setup:** U-MARIA has typed into a form and not saved; publish N2 (material).
- **Action:** Wait 2 minutes; keep typing.
- **Expected:** The typed text stays; the page is not replaced, reloaded or covered.
- **Don't assert:** which form (depends on the build).

## C. Acknowledgement rules (the person's own write)

#### TC-05-C1: An acknowledgement naming the current version with server time is accepted
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-JUAN), direct write. **Tags:** Provisional — design
- **Action:** Update `users/{U-JUAN}` setting only `privacyAck {seq: currentSeq, label, at: serverTimestamp()}`.
- **Expected:** Allowed.
- **Don't assert:** —

#### TC-05-C2: An acknowledgement naming an older version is refused
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-JUAN), direct write. **Tags:** Provisional — design
- **Setup:** `currentSeq` 2.
- **Action:** Write `privacyAck.seq` = 1.
- **Expected:** Refused explicitly (permission error); the document re-read with rules disabled is unchanged.
- **Don't assert:** error text.

#### TC-05-C3: An acknowledgement naming a version not yet published is refused
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-JUAN), direct write. **Tags:** Provisional — design
- **Action:** Write `privacyAck.seq` = currentSeq + 1.
- **Expected:** Refused explicitly; unchanged.
- **Don't assert:** —

#### TC-05-C4: An acknowledgement carrying the phone's clock instead of server time is refused
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-JUAN), direct write. **Tags:** Provisional — design
- **Action:** Write `privacyAck.at` as a client timestamp 2 minutes behind; repeat 2 minutes ahead.
- **Expected:** Both refused explicitly.
- **Don't assert:** —

#### TC-05-C5: An acknowledgement that also changes another field is refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-JUAN), direct write. **Tags:** Provisional — design
- **Action:** Four writes, each `privacyAck` (valid) plus one of `name`, `email`, `role`, `staffRole`.
- **Expected:** All four refused explicitly; the document is unchanged; the next staff-only read by U-JUAN is still refused.
- **Don't assert:** —

#### TC-05-C6: An acknowledgement with a made-up label is refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-JUAN), direct write. **Tags:** Provisional — design · (v1.1: G-2; was "with a label that doesn't match", expected result held; P2 → P1)
- **Setup:** `currentSeq` 2 (`privacyNotices/2.label` "1.1"); U-JUAN at seq 1.
- **Action:** Write `privacyAck {seq: 2, label: "99", at: request.time}`.
- **Expected:** Refused explicitly; the document re-read with rules disabled is unchanged (so no directory row can ever show "v99").
- **Don't assert:** error text.

#### TC-05-C7: A malformed acknowledgement, or one with an extra key, is refused
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-JUAN), direct write. **Tags:** Provisional — design · (v1.1: G-2)
- **Action:** Writes with `seq` as the string "2"; with `seq` missing; with `at` missing; with `label` missing; with `privacyAck` as a string; with a valid `privacyAck` plus an extra key `agreed: true`.
- **Expected:** All six refused explicitly.
- **Don't assert:** —

#### TC-05-C8: A second acknowledgement of the version already stored is refused, so the first date stands
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-MARIA), direct write. **Tags:** Provisional — design · (v1.1: G-8; P3 → P2) · Staging note: controllable server clock
- **Setup:** U-MARIA acknowledged the current version (seq 1) on Dec 1, 2026.
- **Action:** On Dec 5, 2026, write a new valid acknowledgement of seq 1.
- **Expected:** Refused explicitly; `privacyAck.at` still Dec 1, 2026; one `privacyAck`.
- **Don't assert:** how the app reacts (C13).
- **Owns:** the rule refusal and the stored date for G-8. C13 owns the app's reaction on one device (two tabs); G6 owns two devices; E11 owns the directory row afterwards. None re-proves the rule. (v1.1 peer review)

#### TC-05-C9: A person behind by a minor correction can acknowledge the current version
**Priority** P2 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-MARIA), direct write. **Tags:** Provisional — design · (v1.1: G-3, G-8; P3 → P2)
- **Setup:** U-MARIA at seq 1; N1.1 current (`currentSeq` 2, `lastMaterialSeq` 1).
- **Action:** Write a valid acknowledgement of seq 2, label "1.1".
- **Expected:** Allowed (stored seq 1 < currentSeq 2); `privacyAck` = `{seq: 2, label: "1.1", at: <server time>}`.
- **Don't assert:** the account menu control (T-block).

#### TC-05-C10: A person cannot write an acknowledgement on another person's record
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-JUAN), direct write. **Tags:** —
- **Action:** Write a valid `privacyAck` on `users/{U-ANA}`.
- **Expected:** Refused explicitly; U-ANA's record unchanged.
- **Don't assert:** —

#### TC-05-C11: A person cannot delete their acknowledgement
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-MARIA), direct write. **Tags:** Provisional — design
- **Action:** Update removing `privacyAck` (field delete); then delete `users/{own uid}`.
- **Expected:** Both refused explicitly.
- **Don't assert:** —

#### TC-05-C12: An account with no person record ends up with one record holding its name and its acknowledgement
**Priority** P1 · **Type** Back-compat · **Layer** API · **Writes** Yes
**Role:** Account with no `users` document (U-NOREC). **Tags:** (v1.1: G-1, G-10; P2 → P1)
- **Action:** Sign in; answer "What's your name?" with "ZZ No Record"; acknowledge on the gate.
- **Expected:** Exactly one `users/{U-NOREC}` record, holding `name` "ZZ No Record", `email`, `createdAt` and `privacyAck` of the current seq; no refused-write error on the way (the record is created first, then updated with `privacyAck` alone).
- **Don't assert:** page order (P11).

#### TC-05-C13: A re-acknowledgement refused by the rule is treated by the app as success (v1.1: G-8)
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-MARIA). **Tags:** Staging note: gate opened in a second tab, or a delayed save
- **Setup:** U-MARIA has the gate open in tab 1 (ticked, not pressed); she acknowledges the same version in tab 2.
- **Action:** Press "Continue" in tab 1.
- **Expected:** Tab 1 carries on to the next page; no error message, no "Saving…" left on screen, no stale-version message.
- **Don't assert:** whether the app re-reads before or after the refusal; the stored date (owned by C8).

#### TC-05-C14: A new person record that already carries `privacyAck` is refused (v1.1: G-1)
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Account with no `users` document (U-NOREC), direct write. **Tags:** Provisional — design
- **Action:** Create `users/{U-NOREC}` with `name`, `email`, `createdAt` and a valid `privacyAck` of the current seq.
- **Expected:** Refused explicitly; no record exists afterwards.
- **Don't assert:** —

#### TC-05-C15: An update that changes anything but `privacyAck` is refused (v1.1: G-1, REQ-001 r5)
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-JUAN), direct write. **Tags:** —
- **Action:** Four updates to `users/{U-JUAN}` without `privacyAck`: change `name` to "ZZ Juan Changed"; change `email` alone to "zz.owner.a2@example.test" (v1.1 peer review, G-1 scenario); add `phone` "0917 000 1111"; change `createdAt`.
- **Expected:** All four refused explicitly; the record is unchanged.
- **Don't assert:** —

#### TC-05-C16: Creating a person record with name, email and created date only is still allowed (REQ-001 r4 regression)
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Account with no `users` document (U-NOREC), direct write. **Tags:** (v1.1: G-1)
- **Action:** Create `users/{U-NOREC}` with `name`, `email`, `createdAt` (server time).
- **Expected:** Allowed.
- **Don't assert:** —

#### TC-05-C17: An acknowledgement carrying an older version's real label is refused (v1.1: G-2)
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-ANA), direct write. **Tags:** Provisional — design
- **Setup:** `currentSeq` 2 (label "1.1"); `privacyNotices/1.label` "1"; U-ANA has no `privacyAck`.
- **Action:** Write `privacyAck {seq: 2, label: "1", at: request.time}`; then `{seq: 2, label: "1.1", at: request.time}`.
- **Expected:** The first refused explicitly; the second allowed.
- **Don't assert:** —

## D. Reading the notice at any time

#### TC-05-D1: The account menu opens the current notice
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner (U-MARIA). **Tags:** —
- **Action:** Account menu → "Privacy notice".
- **Expected:** The current version's full text with "Version {label} · effective {date}".
- **Don't assert:** text body.

#### TC-05-D2: The account menu view names the version read and the date
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-MARIA). **Tags:** (v1.1: r5 scenario changed)
- **Setup:** U-MARIA acknowledged N1, the current version, on Dec 1, 2026 10:00 AM (Manila), seeded.
- **Expected:** Footer "You read version 1 on Dec 1, 2026."
- **Don't assert:** —
- **Owns:** the footer's wording and version. F4 owns the footer's date across time zones near midnight. (v1.1 peer review)

#### TC-05-D3: The account menu view for someone who never acknowledged says so
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner with no `privacyAck` who skipped the gate (see M10). **Tags:** (v1.1: G-3)
- **Expected:** The notice shows with the footer "You haven't read this notice yet."; never "You read version … on" with an empty or invalid date.
- **Don't assert:** —

#### TC-05-D4: After a minor correction the account menu shows the new version and names the version actually read
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** (v1.1: G-3; P2 → P1, copy promise)
- **Setup:** U-JUAN acknowledged N1 on Dec 1, 2026; N1.1 published.
- **Expected:** Version 1.1 in full with "Version 1.1 · effective Dec 1, 2026" and the footer "You read version 1 on Dec 1, 2026. Version 1.1 corrects small details, so you don't need to read it again."; never "You read version 1.1".
- **Don't assert:** the button (D8).

#### TC-05-D5: Staff and the guard can open the notice from their account menu
**Priority** P3 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** Treasurer, Admin office, Board, Guard. **Tags:** —
- **Expected:** "Privacy notice" is in each account menu and opens the current version.
- **Don't assert:** —

#### TC-05-D6: The sign-in page link opens the notice without signing in
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Signed-out visitor. **Tags:** —
- **Action:** On the sign-in page, press "Privacy notice".
- **Expected:** The current version opens with label and effective date; no sign-in is asked; no "You read this on" line and no tick box.
- **Don't assert:** whether it opens in place or in a new view.

#### TC-05-D7: The signed-out view shows the current version after a new one is published
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Signed-out visitor. **Tags:** Staging note: publish mid-case
- **Action:** Publish N1.1; reload the signed-out view.
- **Expected:** "Version 1.1".
- **Don't assert:** —

#### TC-05-D8: A person behind a minor correction sees "I've read version 1.1" on the account menu view (v1.1: G-3)
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** As D4.
- **Expected:** A button "I've read version 1.1" is shown with the footer; no tick box.
- **Don't assert:** placement.

#### TC-05-D9: The signed-out view shows no read line and no button
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Signed-out visitor. **Tags:** (v1.1: G-3)
- **Setup:** N1.1 current.
- **Action:** Open "Privacy notice" from the sign-in page.
- **Expected:** No "You read…", "You haven't read…" line and no "I've read version 1.1" button.
- **Don't assert:** —

#### TC-05-D10: "I've read version {label}" is not shown unless the person is behind a minor correction (v1.1: G-3)
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner: U-MARIA (up to date), U-ANA (never read, gate skipped as in M10). **Tags:** —
- **Expected:** Neither account menu view shows the button.
- **Don't assert:** —

#### TC-05-D11: The account menu view never shows "What changed" (v1.1: G-6)
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-MARIA up to date with N2; U-JUAN at N1 mid-session after N2 published, as B11). **Tags:** (v1.1 peer review: split; the signed-out half is D13)
- **Action:** Open "Privacy notice" from the account menu.
- **Expected:** No "What changed" section and none of N2's bullets on either person's view.
- **Don't assert:** the signed-out view (D13).

#### TC-05-D13: The signed-out view never shows "What changed"
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Signed-out visitor. **Tags:** **Inference** (v1.1 peer review): G-6 names only the account menu view; this follows from the copy of record ("What changed" is shown on the material-change gate only) and from the signed-out view having no acknowledgement to compare with. If the BA disagrees, this case is withdrawn, not the build failed
- **Setup:** N2 (material) current.
- **Action:** Open "Privacy notice" from the sign-in page.
- **Expected:** No "What changed" section and none of N2's bullets.
- **Don't assert:** —

#### TC-05-D12: The account menu view for a person behind a material change, reached mid-session
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** (v1.1: G-9) · **Gap NG-1** (footer wording) · Staging note: publish mid-session
- **Setup:** U-JUAN at N1, signed in; N2 (material) published; no reload.
- **Action:** Open "Privacy notice" from the account menu.
- **Expected:** Version 2 in full; the footer never claims he read version 2, and no "I've read version 2" button is shown (the button is for minor corrections only).
- **Don't assert:** the footer wording until NG-1 is answered.

## E. Staff see who has read the notice

#### TC-05-E1: The admin office sees "Privacy notice v1 read Dec 1, 2026" on the person's row
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** —
- **Setup:** U-JUAN acknowledged N1 on Dec 1, 2026.
- **Action:** Open Blk 4 Lot 12 (HH-A) household detail.
- **Expected:** U-JUAN's row under "People with portal access" reads "Privacy notice v1 read Dec 1, 2026".
- **Don't assert:** row layout.
- **Owns:** the row's wording from a seeded acknowledgement. The write-to-date chain is A6's; QE need not prove it twice. (v1.1 peer review)

#### TC-05-E2: A person who has not acknowledged shows "Privacy notice not read yet"
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** —
- **Setup:** U-ANA linked to HH-B with no `privacyAck`.
- **Expected:** Her row reads "Privacy notice not read yet".
- **Don't assert:** colour or badge.

#### TC-05-E3: The row for a person behind only by a minor correction still names the version read
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** (v1.1: G-4)
- **Setup:** U-JUAN acknowledged N1 on Dec 1, 2026; N1.1 current.
- **Expected:** "Privacy notice v1 read Dec 1, 2026"; never "not read yet" and never "v1.1".
- **Don't assert:** —

#### TC-05-E4: The row for a person behind a material change names both the version read and the one not read
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** (v1.1: G-4; P2 → P1)
- **Setup:** U-JUAN acknowledged N1 on Dec 1, 2026; N2 (material) current; he hasn't opened the portal since.
- **Expected:** "Privacy notice v1 read Dec 1, 2026 · v2 not read yet".
- **Don't assert:** the separator's styling.

#### TC-05-E5: The row changes after the person acknowledges
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ANA) then Admin office. **Tags:** —
- **Action:** U-ANA acknowledges; S-ADMIN opens (or reloads) HH-B detail.
- **Expected:** "not read yet" becomes "Privacy notice v{n} read {today}".
- **Don't assert:** live update of an open page.

#### TC-05-E6: Two people on one lot each show their own status
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Admin office. **Tags:** —
- **Setup:** HH-B has U-ANA (not read) and U-MARIA (read Dec 1).
- **Expected:** Each row shows its own line; neither is copied to the other (the record is per person, not per household).
- **Don't assert:** row order.

#### TC-05-E7: The status line on a 375 px phone
**Priority** P3 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Admin office on a phone. **Tags:** DEF-001 · (v1.1: G-4, longest row)
- **Expected:** "Privacy notice v1 read Dec 1, 2026 · v2 not read yet" (the longest state) wraps inside the person's card without horizontal scroll or truncation.
- **Don't assert:** line breaks.

#### TC-05-E8: The treasurer sees the same row states as the admin office (v1.1: G-4)
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Treasurer (S-TREAS-2). **Tags:** —
- **Setup:** As E3 for HH-A (N1.1 current), and as E4 on a second run (N2 current).
- **Expected:** The same text as the admin office sees in E3 and E4.
- **Don't assert:** —

#### TC-05-E9: A person who never read any version shows "not read yet" when a material version is current (v1.1: G-4, Examples row 4)
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** —
- **Setup:** U-ANA has no `privacyAck`; N2 (material) current.
- **Expected:** "Privacy notice not read yet"; never "· v2 not read yet" appended to an empty "read" part.
- **Don't assert:** —

#### TC-05-E10: After "I've read version 1.1" the row names version 1.1 (v1.1: G-3, G-4)
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN) presses the button; Admin office reads. **Tags:** —
- **Setup:** As E3; U-JUAN presses "I've read version 1.1" on Dec 3, 2026 (T2).
- **Action:** S-ADMIN reopens HH-A detail.
- **Expected:** "Privacy notice v1.1 read Dec 3, 2026".
- **Don't assert:** live update of an open page.

#### TC-05-E11: After a refused re-acknowledgement the directory still shows the first date (v1.1: G-8)
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-JUAN) re-acknowledges; Admin office reads. **Tags:** (v1.1 peer review, REQ-005 G-8 scenario) · Staging note: controllable server clock
- **Setup:** U-JUAN acknowledged N1 (current) on Dec 1, 2026. Clock set to Dec 5, 2026; an acknowledgement of version 1 from U-JUAN arrives again (second tab or delayed save) and is refused (as C8).
- **Action:** S-ADMIN reopens Blk 4 Lot 12 (HH-A) household detail.
- **Expected:** U-JUAN's row still reads "Privacy notice v1 read Dec 1, 2026" (never Dec 5).
- **Don't assert:** the refusal itself (C8).

## F. Dates and time zone

#### TC-05-F1: An acknowledgement at 11:59 PM Manila is dated that day
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ANA); Admin office reads. **Tags:** Staging note: controllable server clock, server in UTC · **Two zones** (browser and runner in Asia/Manila, then UTC; same expected date)
- **Setup:** Server time Dec 1, 2026 23:59:30 Manila (15:59:30 UTC).
- **Action:** Acknowledge; read HH-B detail.
- **Expected:** "read Dec 1, 2026".
- **Don't assert:** —

#### TC-05-F2: An acknowledgement at 12:00 AM Manila is dated the new day, though UTC is still the day before
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ANA); Admin office reads. **Tags:** Staging note: controllable server clock · **Two zones** (Asia/Manila, UTC)
- **Setup:** Server time Dec 2, 2026 00:00:30 Manila (Dec 1 16:00:30 UTC).
- **Expected:** "read Dec 2, 2026".
- **Don't assert:** —

#### TC-05-F3: Staff on a laptop in another time zone see the Manila date
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Admin office, browser time zone America/Los_Angeles. **Tags:** —
- **Setup:** As F2.
- **Expected:** "read Dec 2, 2026" (not Dec 1).
- **Don't assert:** —

#### TC-05-F4: The account menu read line uses the Manila date
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ANA). **Tags:** (v1.1: r5 copy "You read version {label} on {date}.") · **Two zones** (browser in Asia/Manila, then UTC)
- **Setup:** As F2 (N1 current).
- **Expected:** In both zones: "You read version 1 on Dec 2, 2026."
- **Don't assert:** —
- **Owns:** the footer's date across zones. D2 owns the wording. (v1.1 peer review)

#### TC-05-F5: A phone with a wrong clock still records the server's date
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ANA), device clock set to Jan 15, 2027. **Tags:** **Two zones** (device in Asia/Manila, then UTC) · Staging note: controllable server clock
- **Action:** Acknowledge through the app with the server clock set to Dec 1, 2026 10:00 AM Manila.
- **Expected:** The directory shows "read Dec 1, 2026".
- **Don't assert:** —

#### TC-05-F6: The effective date is shown as the same calendar date in every time zone
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner, browser zones Asia/Manila and America/Los_Angeles. **Tags:** —
- **Expected:** Both show "effective Dec 1, 2026" (never Nov 30, 2026).
- **Don't assert:** —

#### ~~TC-05-F7: A version whose effective date is in the future~~ — Retired in v1.1
**Priority** P3 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Retired in v1.1:** contradicted by r5's answer to G-11: the publish script refuses an effective date after today in Manila, so a future-dated version can never be current and the gate never has to decide. Replaced by H14 (future date refused, nothing written) and H15 (effective today accepted at Manila midnight).

## G. Double tap, two devices and a stale version

#### TC-05-G1: "Continue" reads "Saving…" and is disabled while the save is in flight
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ANA). **Tags:** Staging note: slowed network
- **Action:** Tick, press "Continue" with the network throttled.
- **Expected:** The button reads "Saving…" and is disabled until the save finishes.
- **Don't assert:** spinner.

#### TC-05-G2: Pressing "Continue" twice quickly records one acknowledgement
**Priority** P1 · **Type** Concurrency · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ANA). **Tags:** —
- **Action:** Double-tap "Continue".
- **Expected:** One `privacyAck` field; the person lands on the next page once (no double navigation, no error).
- **Don't assert:** number of network requests.
- **Owns:** double press on the gate's "Continue". T4 is a different control (the account menu button) and asserts only its own screen outcome; the stored record's uniqueness is the rule's (C8). (v1.1 peer review)

#### TC-05-G3: Acknowledging on two devices at once leaves one acknowledgement
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-ANA) on a phone and a laptop. **Tags:** Staging note: two sessions at once
- **Action:** Press "Continue" on both within a second.
- **Expected:** One `privacyAck` of the current seq; both devices reach the next page; neither shows an error.
- **Don't assert:** which device's time is stored.

#### TC-05-G4: A save refused because the version changed reloads the new version and says why
**Priority** P1 · **Type** Concurrency · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** Staging note: publish N1.1 while the gate is open
- **Setup:** U-JUAN on the gate for N1, box ticked. Publish N1.1.
- **Action:** Press "Continue".
- **Expected:** He stays on the gate; it now shows "Version 1.1" with the box unticked and "The privacy notice was just updated. Please read it again before continuing."
- **Don't assert:** reload mechanism.

#### TC-05-G5: No acknowledgement of the old version is stored when the version changed mid-page
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** Provisional — design
- **Setup / Action:** As G4; read `users/{U-JUAN}`.
- **Expected:** No `privacyAck` (or, if he had one, unchanged). After he ticks and continues on 1.1, `privacyAck.seq` = 2.
- **Don't assert:** —

#### TC-05-G6: Acknowledging on one device while the gate is open on another
**Priority** P3 · **Type** Stale reference · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ANA), phone and laptop. **Tags:** Staging note: two sessions · (v1.1: G-8)
- **Action:** Acknowledge on the phone at 9:00 AM; at 9:10 AM press "Continue" on the laptop's open gate.
- **Expected:** The laptop's save is refused by the rule and treated as done: the laptop carries on to the next page with no error message.
- **Don't assert:** the stored date (owned by C8); the one-tab variant (owned by C13). G6 owns the two-device case only. (v1.1 peer review)

## H. Publish script (developer, on the DPO's request)

#### TC-05-H1: Publishing a material version writes the version, both pointers and the audit entry together
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Developer (script). **Tags:** Provisional — design · Staging note: run the script against the emulator
- **Setup:** `currentSeq` 2, `lastMaterialSeq` 1.
- **Action:** Publish N2 (material) with a DPO request reference.
- **Expected:** `privacyNotices/3` exists with label "2", `material: true`, `whatChanged`, `sections`, `publishedBy`, `dpoRequestRef`, `publishedAt`; `config/privacy` = `{currentSeq: 3, lastMaterialSeq: 3}`; one `auditLog` `privacy.published` with seq 3, label "2", material yes.
- **Don't assert:** timestamps.
- **Lane:** exclusive — asserts `config/privacy` and the `auditLog` `privacy.published` entries.

#### TC-05-H2: Publishing a minor correction raises only the current pointer
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Developer (script). **Tags:** Provisional — design
- **Setup:** `{currentSeq: 1, lastMaterialSeq: 1}`.
- **Action:** Publish N1.1 (minor).
- **Expected:** `{currentSeq: 2, lastMaterialSeq: 1}`; `privacyNotices/2` written; one `privacy.published` entry with material no.
- **Don't assert:** —
- **Lane:** exclusive — asserts `config/privacy` and the `auditLog` `privacy.published` entries.

#### TC-05-H3: A publish that fails part-way writes nothing
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Developer (script). **Tags:** Provisional — design · Staging note: inject a failure (e.g. rules or a malformed field that fails the batch)
- **Action:** Run a publish whose batch fails.
- **Expected:** No new `privacyNotices` document, `config/privacy` unchanged, no `privacy.published` entry; the gate still shows the previous version.
- **Don't assert:** script's error text.

#### TC-05-H4: Old versions are never edited by a later publish
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** Yes
**Role:** Developer (script). **Tags:** (v1.1: G-12; the existing-seq half moved to H10)
- **Setup:** Snapshot `privacyNotices/1`.
- **Action:** Publish N1.1 and N2, each on its effective date.
- **Expected:** `privacyNotices/1` is byte-for-byte unchanged; each publish adds exactly one new version document.
- **Don't assert:** refusals (H10–H20).

#### TC-05-H5: The script reads the text file named for the target project
**Priority** P2 · **Type** Security · **Layer** Unit · **Writes** Yes
**Role:** Developer (script). **Tags:** Staging note: two emulator project ids
- **Action:** Publish to the staging emulator id; then to a second id with no matching text file.
- **Expected:** The staging text is published to staging only; the second run stops without writing because its own file is missing, and never falls back to the staging file.
- **Don't assert:** file naming scheme.

#### TC-05-H6: Publishing to a "-prod" project asks for typed confirmation and stops on a wrong answer
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Developer (script). **Tags:** Staging note: emulator project id ending in `-prod`, never a real project
- **Action:** Run the script against `demo-hoa-test-prod`; answer the prompt with something other than the required confirmation; run again and give nothing (Enter).
- **Expected:** The script prints the target project id and asks for typed confirmation; on a wrong or empty answer nothing is written.
- **Don't assert:** exact prompt text.

#### TC-05-H7: The audit entry carries the developer and the DPO request reference, ids only
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** Yes
**Role:** Developer (script); data check. **Tags:** Provisional — design
- **Action:** After H1, read the `privacy.published` entry.
- **Expected:** `actorRole` developer, `actorName` set, `requestRef` = the DPO request reference, `targetType` privacy, `type` Privacy; no notice text or whatChanged copied into the entry.
- **Don't assert:** field order.

#### TC-05-H8: The activity log shows the publish under Privacy
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Board (S-BOARD). **Tags:** —
- **Action:** Activity log, type "Privacy".
- **Expected:** "Developer {name} published privacy notice version 2 (material change)" with its Manila date and time. (Sentence ownership: TC-06.)
- **Don't assert:** developer name.

#### TC-05-H9: Each acknowledgement is not written to the activity log
**Priority** P3 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-ANA). **Tags:** —
- **Action:** Acknowledge; count `auditLog` entries before and after.
- **Expected:** No new entry (the `privacyAck` field is the record).
- **Lane:** exclusive — asserts the total `auditLog` count.

**H10–H20 (v1.1: G-11, G-12): the script's refusals.** Each runs against the emulator with `{currentSeq: 3, lastMaterialSeq: 3}` (N1, N1.1, N2 published; N2 label "2") unless stated, server clock on a set Manila date. Each refusal case expects: the script stops **before writing**, prints a message naming the problem, and afterwards `privacyNotices`, `config/privacy` and `auditLog` are unchanged. Don't assert the message's exact words. **Lane:** exclusive — every H10–H20 case asserts `config/privacy` / `auditLog` (or runs in its own isolated emulator project). The script reads "today" from the controllable clock, never the machine's real date; H14 and H15 also run with the script's machine in **two zones** (Asia/Manila, UTC).

#### TC-05-H10: A seq that already exists is refused
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Developer (script). **Tags:** Provisional — design
- **Action:** Publish with seq 3 (label "2.9").
- **Expected:** Refused; message names the existing seq; `privacyNotices/3` unchanged.

#### TC-05-H11: A seq other than currentSeq + 1 is refused
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Developer (script). **Tags:** —
- **Action:** Publish with seq 5 (skipping 4).
- **Expected:** Refused; no `privacyNotices/5`.

#### TC-05-H12: The first version must be seq 1 and material
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Developer (script). **Tags:** Staging note: empty emulator (nothing published) · **Gap NG-4** (whether version 1 should need "What changed" bullets at all)
- **Action:** On an empty project: publish seq 2; publish seq 1 marked minor; then publish seq 1 marked material with 2 bullets.
- **Expected:** The first two refused, nothing written; the third accepted (`{currentSeq: 1, lastMaterialSeq: 1}`).
- **Don't assert:** that version 1 *without* bullets is refused, until NG-4 is answered.
- **Lane:** exclusive — asserts `config/privacy` and `auditLog`.

#### TC-05-H13: A label already used by an earlier version is refused
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Developer (script). **Tags:** —
- **Action:** Publish seq 4 with label "1.1"; then with label "2".
- **Expected:** Both refused.

#### TC-05-H14: An effective date after today in Manila is refused
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Developer (script). **Tags:** Staging note: controllable clock · Replaces F7 · **Two zones** (script machine in Asia/Manila, then UTC)
- **Setup:** Clock Jan 9, 2027 23:59:30 Manila (15:59:30 UTC).
- **Action:** Publish N2.1 (effective Jan 10, 2027).
- **Expected:** Refused; the gate still shows version 2.

#### TC-05-H15: An effective date of today in Manila is accepted just after Manila midnight, while UTC is still the day before
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Developer (script). **Tags:** Staging note: controllable clock · Replaces F7 · **Two zones** (script machine in Asia/Manila, then UTC)
- **Setup:** Clock Jan 10, 2027 00:00:30 Manila (Jan 9 16:00:30 UTC).
- **Action:** Publish N2.1 (effective Jan 10, 2027).
- **Expected:** Accepted in both zones; `config/privacy.currentSeq` 4; sub-heading "Version 2.1 · effective Jan 10, 2027".
- **Don't assert:** —
- **Lane:** exclusive — asserts `config/privacy`.

#### TC-05-H16: A version with no sections is refused
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Developer (script). **Tags:** —
- **Action:** Publish seq 4 with `sections` empty.
- **Expected:** Refused.

#### TC-05-H17: A material version with 0, 1 or 6 "What changed" bullets is refused
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Developer (script). **Tags:** —
- **Action:** Publish seq 4 material with 0 bullets; with 1; with 6.
- **Expected:** All three refused.

#### TC-05-H18: A material version with 2 or 5 bullets is accepted
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Developer (script). **Tags:** Staging note: run on two fresh copies of the starting state
- **Action:** Publish seq 4 material with 2 bullets (copy 1); with 5 bullets (copy 2).
- **Expected:** Both accepted; `lastMaterialSeq` 4.
- **Don't assert:** —
- **Lane:** exclusive — asserts `config/privacy` (or one isolated emulator project per copy).

#### TC-05-H19: A version with an empty office contact is refused (v1.1: G-7)
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Developer (script). **Tags:** —
- **Action:** Publish seq 4 with `officeContact` empty; with only spaces.
- **Expected:** Both refused.

#### TC-05-H20: Labels are not compared as numbers: "1.10" after "1.9" is accepted
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Developer (script). **Tags:** Staging note: separate emulator run where labels "1", "1.9" are published as seq 1, 2
- **Action:** Publish seq 3, minor, label "1.10".
- **Expected:** Accepted (not refused as "lower than 1.9", and not refused as a duplicate of "1.1").
- **Don't assert:** —

## M. Roles, rules and data leaks

#### TC-05-M1: A signed-out visitor can read the version pointer and the published notices
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Signed-out visitor. **Tags:** Provisional — design
- **Action:** Read `config/privacy` and `privacyNotices/{currentSeq}` with no auth.
- **Expected:** Allowed.
- **Don't assert:** —

#### TC-05-M2: A signed-out visitor cannot read any other config document
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Signed-out visitor. **Tags:** —
- **Action:** Read `config/settings`, `config/payment`, `config/billing`.
- **Expected:** All refused explicitly.
- **Don't assert:** —

#### TC-05-M3: A signed-out visitor cannot read users, households or the activity log
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Signed-out visitor. **Tags:** —
- **Action:** Read any `users/{uid}`, `households/{id}`, `auditLog` entry; list `users`.
- **Expected:** All refused explicitly.
- **Don't assert:** —

#### TC-05-M4: No account can write a notice or the version pointer from the browser
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, Admin office, Homeowner, Signed-out. **Tags:** Provisional — design
- **Action:** Each tries to create `privacyNotices/99`, update `privacyNotices/1`, update `config/privacy`.
- **Expected:** All refused explicitly; documents unchanged.
- **Don't assert:** —

#### TC-05-M5: The treasurer can read a household member's person record
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer (S-TREAS-2). **Tags:** Provisional — design (rules change recorded in REQ-001 r5)
- **Action:** Read `users/{U-JUAN}`.
- **Expected:** Allowed (new in REQ-005).
- **Don't assert:** —

#### TC-05-M6: The admin office can still read person records
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Admin office. **Tags:** —
- **Expected:** Read of `users/{U-JUAN}` allowed.
- **Don't assert:** —

#### TC-05-M7: Board and guard cannot read person records
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Board (S-BOARD), Guard (S-GUARD). **Tags:** —
- **Action:** Read `users/{U-JUAN}`.
- **Expected:** Both refused explicitly.
- **Don't assert:** —

#### TC-05-M8: A homeowner cannot read another person's record, even in the same household
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Homeowner (U-ANA). **Tags:** —
- **Action:** Read `users/{U-MARIA}` (same HH-B) and `users/{U-JUAN}`.
- **Expected:** Both refused explicitly.
- **Don't assert:** —

#### TC-05-M9: Notice text that looks like HTML is shown as text, never run
**Priority** P1 · **Type** Security · **Layer** UI · **Writes** No
**Role:** Homeowner; Signed-out visitor. **Tags:** Staging note: publish N-XSS on the emulator only
- **Action:** Open N-XSS on the gate and on the signed-out view.
- **Expected:** The characters `<img src=x onerror=alert(1)>` and `<b>bold</b>` appear literally; no image element is created and no script runs; no element in the notice area is set through `innerHTML` (CS-10).
- **Don't assert:** —

#### TC-05-M10: Skipping the gate in a modified browser reveals nothing beyond the person's own household
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Homeowner (U-ANA) with devtools. **Tags:** Accepted limitation (REQ-005)
- **Action:** Bypass the gate route on the client; read HH-B data; read HH-A data.
- **Expected:** HH-B reads succeed (accepted limitation); HH-A reads refused; her directory row still reads "Privacy notice not read yet".
- **Don't assert:** that the bypass is impossible (it is accepted).

#### TC-05-M11: A removed treasurer with a still-valid token cannot read person records
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** S-EXTREAS. **Tags:** L-004
- **Action:** Read `users/{U-JUAN}`.
- **Expected:** Refused explicitly.
- **Don't assert:** —

#### TC-05-M12: A homeowner never sees another person's acknowledgement status
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Homeowner (U-MARIA). **Tags:** —
- **Action:** Look through every homeowner screen.
- **Expected:** No screen shows any person's "read / not read yet" line, including her household co-member's.
- **Don't assert:** —

## P. Navigation

#### TC-05-P1: A deep link opened before acknowledging leads through the gate to the page asked for
**Priority** P1 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ANA, linked to HH-B). **Tags:** (v1.1: G-13; P2 → P1, acceptance scenario changed)
- **Action:** Signed out, open the Dues & Payments address; sign in; tick; press "Continue".
- **Expected:** The gate comes before Dues & Payments; after "Continue" she lands on Dues & Payments (not the dashboard).
- **Don't assert:** Dues & Payments content.

#### TC-05-P2: Reloading on the gate keeps the gate
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner (U-ANA). **Tags:** —
- **Action:** On the gate, tick the box, reload.
- **Expected:** Still on the gate; box unticked; nothing recorded.
- **Don't assert:** —

#### TC-05-P3: Typing another signed-in address while on the gate returns to the gate
**Priority** P1 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ANA); Treasurer (S-TREAS). **Tags:** —
- **Action:** On the gate, change the address to the dashboard, Settings, or Homeowners.
- **Expected:** The gate is shown again; no other page's content appears first.
- **Don't assert:** —

#### TC-05-P4: Back after "Continue" doesn't return to the gate
**Priority** P3 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ANA). **Tags:** —
- **Action:** Acknowledge; press browser Back.
- **Expected:** The gate isn't shown again (it isn't needed); Back goes to the sign-in history or stays on the page.
- **Don't assert:** exact history behaviour.

#### TC-05-P5: Back from the gate doesn't reach a signed-in page
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ANA). **Tags:** —
- **Action:** On the gate, press Back.
- **Expected:** Either the sign-in page or the gate again; never a dashboard.
- **Don't assert:** which of the two.

#### TC-05-P6: Back after "I don't agree" shows no signed-in data
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner (U-ANA) on a shared phone. **Tags:** —
- **Action:** "I don't agree", then Back (and forward).
- **Expected:** No household data or gate page from the old session is shown (REQ-001 back-forward cache rule applies).
- **Don't assert:** —

#### TC-05-P7: The account menu notice view has a way back
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner (U-MARIA). **Tags:** —
- **Action:** Open the notice from the account menu; press Back (browser and any on-page back control).
- **Expected:** Returns to the page she came from; no tick box or "Continue" on this view.
- **Don't assert:** control name.

#### TC-05-P8: The signed-out view returns to sign-in
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Signed-out visitor. **Tags:** —
- **Expected:** Back (or the page's own control) returns to sign-in with any typed email kept or cleared consistently with REQ-001.
- **Don't assert:** typed email behaviour.

#### TC-05-P9: When the notice fails to load, no other page opens
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ANA). **Tags:** Staging note: block reads of `privacyNotices`
- **Action:** Sign in with the notice read failing; then try the dashboard address.
- **Expected:** The error state is shown; the dashboard address returns to the error state; nothing else opens.
- **Don't assert:** —

#### TC-05-P10: An important announcement pop-up doesn't cover or precede the notice
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-ANA). **Tags:** (v1.1: G-14) · Depends on REQ-017 (S3)
- **Setup:** An unacknowledged important announcement exists for U-ANA; she has no `privacyAck`.
- **Action:** Sign in.
- **Expected:** The privacy notice is shown first, with no announcement pop-up over or before it; the tick box and both buttons can be used straight away.
- **Don't assert:** what follows "Continue" (P13).

#### TC-05-P11: "What's your name?" comes before the notice, and the asked-for page after it (v1.1: G-10)
**Priority** P1 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** Account with no person record (U-NOREC). **Tags:** —
- **Setup:** U-NOREC opened the "Enter your invite code" address while signed out (or the plain sign-in page; both runs).
- **Action:** Sign in; answer "What's your name?"; acknowledge.
- **Expected:** Order of pages: "What's your name?" → privacy notice → "Enter your invite code". The notice never appears before the name page.
- **Don't assert:** —

#### TC-05-P12: A deep link to a page the role may not open is still checked by REQ-002 after the notice (v1.1: G-13)
**Priority** P2 · **Type** Security · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ANA). **Tags:** —
- **Action:** Signed out, open the Settings (staff-only) address; sign in; acknowledge.
- **Expected:** After "Continue" no Settings content is shown; REQ-002's normal refusal for that page applies.
- **Don't assert:** which page REQ-002 sends her to (TC-02).

#### TC-05-P13: The important announcement shows after "Continue", on the page the person lands on (v1.1: G-14)
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ANA). **Tags:** Depends on REQ-017 (S3)
- **Setup:** As P10.
- **Action:** Tick; press "Continue".
- **Expected:** She lands on her dashboard and the important-announcement pop-up appears there.
- **Don't assert:** the pop-up's content (TC-17).

## Q. Usability and accessibility (WCAG 2.2 AA, 375 px)

#### TC-05-Q1: At 375 px the tick box and "Continue" stay in a sticky footer within reach
**Priority** P1 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Homeowner on a phone. **Tags:** DEF-001
- **Action:** Open the gate at 375 × 812; scroll from top to bottom.
- **Expected:** The tick box and both buttons are visible at every scroll position; no horizontal scroll; the footer doesn't cover the last paragraph when scrolled to the end.
- **Don't assert:** pixel positions.

#### TC-05-Q2: The notice text is at least 16 px with real headings
**Priority** P2 · **Type** UI/UX · **Layer** UI (mobile) · **Writes** No
**Role:** Homeowner on a phone. **Tags:** DEF-001
- **Expected:** Body text computes to ≥ 16 px; section headings are heading elements in order; the notice is text, not an image or PDF.
- **Don't assert:** fonts.

#### TC-05-Q3: The box can be ticked without scrolling to the end
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** Tick the box immediately on arrival.
- **Expected:** Allowed; "Continue" enables (no forced scroll).
- **Don't assert:** —

#### TC-05-Q4: The tick box has a 44 × 44 px tap area and a visible label
**Priority** P2 · **Type** Usability · **Layer** UI (mobile) · **Writes** No
**Role:** Homeowner on a phone. **Tags:** —
- **Expected:** Tapping the label text ticks the box; the target is at least 44 × 44 px; "Tick the box to continue" is text (not colour only).
- **Don't assert:** —

#### TC-05-Q5: The load error says what to do and offers "Try again"
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: block the notice read
- **Expected:** "We couldn't load the privacy notice. Check your connection and try again." with "Try again"; "Continue" disabled.
- **Don't assert:** —

#### TC-05-Q6: "Try again" loads the notice once the read works
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** Unblock the read; press "Try again".
- **Expected:** The notice shows; the box is unticked; no sign-in needed again.
- **Don't assert:** —

#### TC-05-Q7: Offline on the gate shows the offline line
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Assumption: offline is detected by the browser's online state; behaviour of a queued Firestore write is not asserted
- **Action:** Go offline on the gate.
- **Expected:** "You're offline. Connect to the internet to continue."
- **Don't assert:** detection mechanism.

#### TC-05-Q8: "Continue" with no connection gives up within 15 seconds and says what to do
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ANA). **Tags:** (v1.1: G-15; P2 → P1) · Assumption: Firestore queues offline writes instead of failing (REQ-001 G-21); the case asserts the screen, not the SDK · Gap NG-3 (whether "Continue" is pressable while the offline line shows; run with the connection dropped after the page loaded and before the offline line appears, e.g. requests blocked at the network)
- **Action:** Tick; drop the connection; press "Continue"; time to the message.
- **Expected:** Within 15 seconds "Saving…" ends and "We couldn't save that you've read the notice. Check your connection and try again." is shown; she is still on the gate.
- **Don't assert:** the exact second (between pressing and 15 s).

#### TC-05-Q14: A waiting save that lands later lets the next press carry on (v1.1: G-15, G-8)
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ANA). **Tags:** Staging note: blocked network then restored · Assumption: the queued write lands after reconnecting; if it doesn't, the press simply saves
- **Setup:** As Q8, message shown.
- **Action:** Restore the connection; wait for the queued write to land; press "Continue" again.
- **Expected:** She lands on the next page with no error; exactly one `privacyAck` exists.
- **Don't assert:** whether the second press wrote or was refused-and-treated-as-success.

#### TC-05-Q15: A save answered at 14 seconds lands normally (v1.1: G-15)
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ANA). **Tags:** Staging note: server reply delayed to 14 s
- **Action:** Tick; press "Continue".
- **Expected:** "Saving…" for about 14 s, then the next page; the give-up message never shows.
- **Don't assert:** —

#### TC-05-Q16: After the give-up message the box stays ticked and "Continue" can be pressed again (v1.1: G-15)
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ANA). **Tags:** —
- **Setup:** As Q8, message shown.
- **Expected:** The tick box is still ticked; "Continue" reads "Continue" (not "Saving…") and is enabled.
- **Don't assert:** announcement of the message (Q12).

#### TC-05-Q9: Focus starts on the page heading
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner, keyboard and screen reader. **Tags:** —
- **Expected:** On arrival focus is on "Privacy notice" (or the updated heading); Tab reaches the box, then "Continue", then "I don't agree"; Space ticks the box; Enter on "Continue" saves.
- **Don't assert:** Tab order of links inside the notice text.

#### TC-05-Q10: The loading state shows skeleton lines, not an empty page or a flash of the dashboard
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: slowed network
- **Expected:** Skeleton lines while loading; "Continue" disabled; no dashboard content flashes.
- **Don't assert:** skeleton design.

#### TC-05-Q11: Contrast is at least 4.5:1 on text, hint and buttons
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Body, hint, disabled-state explanation and both buttons meet 4.5:1 (an automated contrast check plus a manual look at the disabled button).
- **Don't assert:** —

#### TC-05-Q12: The error and stale-version messages are announced
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner with a screen reader. **Tags:** —
- **Expected:** The load error, the offline line, "The privacy notice was just updated…" and (v1.1: G-15) "We couldn't save that you've read the notice…" are in a live region or receive focus.
- **Don't assert:** which.

#### TC-05-Q13: The verification banner shows under the top bar on the signed-in notice page, without covering the footer
**Priority** P2 · **Type** UI/UX · **Layer** UI (mobile) · **Writes** No
**Role:** Homeowner with an unverified email (U-UNVER). **Tags:** (v1.1: G-16; P3 → P2) · DEF-001
- **Action:** Sign in; reach the gate at 375 × 812; scroll top to bottom.
- **Expected:** REQ-001's verification banner shows under the top bar; the sticky footer (tick box, both buttons) stays visible and usable at every scroll position.
- **Don't assert:** banner wording (TC-01).

#### TC-05-Q17: The notice opened from the sign-in page while signed out has no verification banner (v1.1: G-16)
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Signed-out visitor (on a browser where U-UNVER signed out earlier). **Tags:** —
- **Action:** Open "Privacy notice" from the sign-in page.
- **Expected:** No verification banner.
- **Don't assert:** —

## R. Copy consistency

#### TC-05-R1: "Privacy notice" is the only name used
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** All roles; signed-out. **Tags:** —
- **Expected:** The gate, account menu, sign-in link, signed-out view and directory row all say "Privacy notice"; "privacy policy", "data privacy consent" and "consent" appear nowhere.
- **Don't assert:** the DPO's own text (it may say "policy"; Blocked — DPO).

#### TC-05-R2: The version is written the same way everywhere
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Homeowner, Admin office. **Tags:** —
- **Expected:** The sub-heading shows "Version {label}"; the directory row shows "v{label}" with the same label; dates are "Dec 1, 2026" in both.
- **Don't assert:** —

#### TC-05-R3: "I don't agree" is a plain secondary button, not a destructive one
**Priority** P3 · **Type** UI/UX · **Layer** Manual · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Styled as secondary (not red, not hidden), and pressing it opens no "are you sure" dialog.
- **Don't assert:** colour values.

## S. Back-compat and data integrity

#### TC-05-S1: An account created in S1 before the notice shipped is asked at its next sign-in
**Priority** P1 · **Type** Back-compat · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-LEGACY). **Tags:** —
- **Setup:** `users/{U-LEGACY}` in the S1 shape (no `privacyAck`).
- **Action:** Sign in; acknowledge.
- **Expected:** Gate shown; acknowledgement stored; the S1 fields unchanged.
- **Don't assert:** —

#### TC-05-S2: Before any version is published, every role goes straight on with no notice page
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ANA), not-linked (U-NEW), Treasurer (S-TREAS), Admin office, Board, Guard (S-GUARD). **Tags:** (v1.1: G-17; P2 → P1) · Staging note: emulator with no `config/privacy` and no `privacyNotices`
- **Action:** Each signs in.
- **Expected:** No notice page and no load error; each lands on its usual first page (dashboard, "Enter your invite code", guard page); no unhandled error.
- **Don't assert:** first-page content.

#### TC-05-S3: Before any version is published, directory rows carry no privacy line
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Admin office (S-ADMIN), Treasurer (S-TREAS-2). **Tags:** (v1.1: G-17; P3 → P2)
- **Setup:** As S2; U-ANA linked to HH-B with no `privacyAck`.
- **Expected:** Her row under "People with portal access" shows no "Privacy notice…" line at all (in particular never "Privacy notice not read yet").
- **Don't assert:** the rest of the row.

#### TC-05-S4: An acknowledgement newer than the current pointer doesn't break the gate
**Priority** P3 · **Type** Back-compat · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: data in an impossible shape (pointer lowered by console)
- **Setup:** `privacyAck.seq` 3; `config/privacy {currentSeq: 2, lastMaterialSeq: 1}`.
- **Expected:** No gate, no crash on the gate, account menu or directory row.
- **Don't assert:** wording on the account menu.

#### TC-05-S5: Every person record holds at most one acknowledgement with three keys
**Priority** P3 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** Data check after the A–G blocks. **Tags:** Provisional — design
- **Expected:** Every `privacyAck` has exactly `seq` (integer ≤ currentSeq), `label`, `at`; its label equals `privacyNotices/{seq}.label`.
- **Don't assert:** counts.

#### TC-05-S6: A load failure is reported to error monitoring
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: error monitoring access
- **Action:** Trigger the load error.
- **Expected:** One error-monitoring event per failed load, with no personal data (no email, no name).
- **Don't assert:** event format.

#### TC-05-S7: Before any version is published, the account menu says the notice hasn't been published (v1.1: G-17)
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-MARIA), Guard (S-GUARD). **Tags:** Staging note: as S2
- **Action:** Account menu → "Privacy notice".
- **Expected:** "The privacy notice hasn't been published yet. Contact the admin office."; no notice text, no read line, no load error.
- **Don't assert:** —

#### TC-05-S8: Before any version is published, the sign-in page link says the same (v1.1: G-17)
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Signed-out visitor. **Tags:** Staging note: as S2
- **Action:** On the sign-in page, press "Privacy notice".
- **Expected:** "The privacy notice hasn't been published yet. Contact the admin office."
- **Don't assert:** —

#### TC-05-S9: "Privacy notice not published" is recorded in error monitoring once per day per project (v1.1: G-17)
**Priority** P3 · **Type** Integration · **Layer** Manual (staging) · **Writes** No
**Role:** Homeowner, Admin office signing in several times. **Tags:** Staging note: error monitoring access; controllable clock · **Two zones** (browsers in Asia/Manila, then UTC; same count)
- **Setup:** As S2.
- **Action:** With the clock set to Dec 1, 2026 10:00 AM, 2:00 PM and 6:00 PM Manila, three sign-ins (two roles); with the clock on Dec 2, 2026 10:00 AM Manila, one more.
- **Expected:** One "privacy notice not published" event for Dec 1 and one for Dec 2; no personal data in either.
- **Don't assert:** event format; whether "day" is cut at Manila or UTC midnight (not specified, so don't time it near midnight).
- **Lane:** exclusive — asserts the project's event count for the day.

#### TC-05-S10: A failed read of the version pointer still blocks with the load error, unlike "nothing published" (v1.1: G-17)
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ANA). **Tags:** Staging note: block reads of `config/privacy` (network or rules), with version 1 published
- **Action:** Sign in.
- **Expected:** "We couldn't load the privacy notice. Check your connection and try again." with "Try again"; no other page opens. (Contrast S2: a successful read that finds nothing lets the person in.)
- **Don't assert:** —

#### TC-05-S11: With nothing published, an acknowledgement write is refused (v1.1: G-17)
**Priority** P3 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-ANA), direct write. **Tags:** Provisional — design · Staging note: as S2
- **Action:** Write `privacyAck {seq: 1, label: "1", at: request.time}`.
- **Expected:** Refused explicitly (no `config/privacy` to match).
- **Don't assert:** —

## T. "I've read version {label}" on the account menu view (v1.1: r5, G-3)

Setup for the block unless stated: U-JUAN acknowledged N1 on Dec 1, 2026; N1.1 (minor) current; today Dec 3, 2026 (Manila); he opens Account menu → "Privacy notice" and sees D4's footer and D8's button.

#### TC-05-T1: The button reads "Saving…" and is disabled while the save is in flight
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** Staging note: slowed network
- **Action:** Press "I've read version 1.1".
- **Expected:** The button reads "Saving…" and is disabled until the save finishes.
- **Don't assert:** spinner.

#### TC-05-T2: Pressing the button stores an acknowledgement of version 1.1
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** Provisional — design
- **Action:** Press "I've read version 1.1"; read `users/{U-JUAN}`.
- **Expected:** `privacyAck` = `{seq: 2, label: "1.1", at: <server time, Dec 3, 2026>}`; no other field changed.
- **Don't assert:** the exact timestamp.

#### TC-05-T3: After the save, the footer names version 1.1 and today, and the button is gone
**Priority** P2 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Action:** Press "I've read version 1.1".
- **Expected:** Footer "You read version 1.1 on Dec 3, 2026."; the "corrects small details" sentence and the button are no longer shown.
- **Don't assert:** whether the page re-renders or reloads.

#### TC-05-T4: Pressing the button twice quickly shows no error and settles on the read footer
**Priority** P2 · **Type** Concurrency · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** (G-8: a second write would be refused and must be treated as success)
- **Action:** Double-tap "I've read version 1.1".
- **Expected:** No error message; footer as T3.
- **Don't assert:** number of requests; record uniqueness (owned by C8; G2 owns the gate's double press). (v1.1 peer review)
#### TC-05-T5: After a reload the account menu view still shows version 1.1 as read
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** After T3.
- **Action:** Reload; sign out and in; open the account menu view again.
- **Expected:** No gate on sign-in; footer "You read version 1.1 on Dec 3, 2026."; no button.
- **Don't assert:** —

#### TC-05-T6: The button is reachable by keyboard, has a visible label and a 44 × 44 px target
**Priority** P3 · **Type** Usability · **Layer** UI (mobile) · **Writes** No
**Role:** Homeowner, keyboard and screen reader, 375 px. **Tags:** DEF-001
- **Expected:** Tab reaches the button; Enter presses it; its accessible name is "I've read version 1.1"; target at least 44 × 44 px; the "Saving…" state is announced or the button keeps focus.
- **Don't assert:** Tab order of links inside the notice text.

#### TC-05-T7: Pressing the button after a newer version was published while the view was open
**Priority** P3 · **Type** Stale reference · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** **Gap NG-2** (screen outcome) · Staging note: publish a minor version "1.2" (seq 3) while the view is open
- **Action:** Press "I've read version 1.1".
- **Expected:** No acknowledgement of seq 2 is stored (the rule requires the current seq); the screen never claims "You read version 1.1" when the save was refused.
- **Don't assert:** whether the view reloads version 1.2 with a message, as the gate does (G4), until NG-2 is answered.

#### TC-05-T8: After the save he stays on the notice view, and Back returns to where he came from
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** He opened the view from Dues & Payments.
- **Action:** Press "I've read version 1.1"; then press Back.
- **Expected:** After the save he is still on the notice view (no redirect, no toast required); Back returns to Dues & Payments.
- **Don't assert:** control name for any on-page back.

#### TC-05-T9: Two sessions pressing "I've read version 1.1" at once both settle with no error
**Priority** P3 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-JUAN) on a phone and a laptop. **Tags:** (v1.1 peer review; G-8) · Staging note: two sessions at once
- **Setup:** Both sessions show the account menu view with the button (as D8).
- **Action:** Press the button on both within a second.
- **Expected:** Exactly one `privacyAck` of seq 2; both sessions show "You read version 1.1 on Dec 3, 2026." with no error and no button.
- **Don't assert:** which session's write was stored.

## X. Exploratory charters

#### TC-05-X1: 15 minutes trying to get past the gate without acknowledging
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** Homeowner on a phone and a laptop. **Tags:** —
- **Charter:** Deep links, Back/Forward, two tabs, the role switch, notification links, the account menu, reloads during "Saving…", airplane mode at each step, a version published mid-session, the "What's your name?" page, the important-announcement pop-up, and the account menu's "I've read version {label}" button (v1.1). Look for any signed-in page reached without an acknowledgement and any acknowledgement of a version not shown. Time-box 15 min.

#### TC-05-X2: 10 minutes reading the notice the way a homeowner would
**Priority** P3 · **Type** Exploratory · **Layer** Manual · **Writes** No
**Role:** Homeowner at 375 px with a screen reader and with 200% zoom. **Tags:** —
- **Charter:** Read the whole notice and the "What changed" bullets; check headings, sticky footer overlap, zoom, landscape. Time-box 10 min.

---

## Cases that hinge on open decisions

| Open item | Who decides | Cases |
|---|---|---|
| Decision 2 (acknowledgement, not consent) and the lawful basis; the notice text and "What changed" bullets | DPO | Every case that reads the text body is written against placeholder text: A1, B2, D1, R1 (Blocked — DPO for the wording only) |
| Who the DPO is; whether storing data in Singapore must be stated | HOA board, DPO | None in this plan (text only) |
| Retention periods to state in the notice | DPO with the treasurer | None (text only) |
| REQ-017 important announcement pop-up (S3) | Order answered by REQ-005 r5 (G-14: notice first); the REQ-017 BA is to mirror it | P10, P13 |
| Sol Arch to confirm the label check (second `get()`) on the next pass (REQ-005 r5, G-2) | Sol Arch | C6, C17 (if Sol Arch drops the check, these revert to a gap) |
| NG-1 to NG-4 (new in v1.1) | BA | D12, T7, Q8, H12 (only the parts named in each tag); D13 is an inference the BA may overrule |

## v1.1 change log (for QE)

Source moved from REQ-005 **r4** to **r5** (answers G-1 to G-17; no new owner decision), plus the REQ-001 r5 "Follow-up from REQ-005" (one `users` update clause, treasurer read, page order, 15-second limit, verification banner). This plan was never QE-triaged, so **every case, new, changed or untouched, carries `**Layer** TBD — QE`**.

**Retired (1), id kept, never reused:**
- **F7** "A version whose effective date is in the future": contradicted by G-11 (the publish script refuses an effective date after today in Manila, so a future version can never be current). Replaced by H14 and H15.

**Changed: expected result now follows r5's answer (gap hold removed)** (22):
- G-1 / G-10 person record and page order: C12 (P2 → P1) · G-2 label and extra keys: C6 (P2 → P1), C7 · G-3 account menu footer: D3, D4 (P2 → P1) · G-4 directory row states: E3, E4 (P2 → P1), E7 (longest row) · G-5 first-time heading: B9 (P3 → P2) · G-6 skipped versions: B8 (bullets moved to B12, B13) · G-7 office contact: A9 · G-8 re-acknowledging refused, first date stands: C8 (P3 → P2), C9 (P3 → P2), G6 · G-9 mid-session publish: B11 (narrowed to "no interruption"; reload half is B16) · G-12 script: H4 (existing-seq half moved to H10) · G-13 deep link kept: P1 (P2 → P1) · G-14 notice before pop-up: P10 · G-15 15-second give-up: Q8 (P2 → P1; NG-3 tag) · G-16 banner: Q13 (P3 → P2) · G-17 nothing published: S2 (P2 → P1), S3 (P3 → P2).

**Changed for another r5 reason** (7):
- Scenario "The acknowledgement is recorded" reworded (deep link): A8 (setup now says no page was asked for). Scenario "The notice can be read at any time" reworded ("You read version {label} on {date}."): D2, F4. G-11 publish on the effective date: B1 (setup). G-15 copy added to the announced messages: Q12. Treasurer read now recorded in REQ-001 r5: M5 (tag only). Charter widened: X1.

**New (55), Layer `TBD — QE`:**
- A17, A18 (office contact per HOA and from the current version, G-7)
- B12–B17 (several skipped versions, minor bullets never shown, first-time reader without "What changed", acknowledged-at-material boundary, reload after a mid-session publish, half-filled form kept; G-5, G-6, G-9)
- C13–C17 (refusal treated as success, create with `privacyAck` refused, other-field update refused, REQ-001 create still allowed, older real label refused; G-1, G-2, G-8)
- D8–D13 (button shown, signed-out view has none, button hidden otherwise, no "What changed" on the menu view, material-behind view mid-session with NG-1, no "What changed" on the signed-out view (inference, split from D11 in peer review); G-3, G-6, G-9)
- E8–E11 (treasurer sees the same states, never-read with a material version, row after the button, row keeps the first date after a refused re-acknowledgement (peer review); G-3, G-4, G-8)
- H10–H20 (script refusals and their boundaries; G-7, G-11, G-12)
- P11–P13 (name page first, REQ-002 check after the deep link, pop-up after "Continue"; G-10, G-13, G-14)
- Q14–Q17 (late save lands, 14 s boundary, box stays ticked, no banner signed out; G-15, G-16)
- S7–S11 (not-published lines, monitoring once per day, failed read still blocks, write refused when nothing published; G-17)
- New block **T1–T9**: "I've read version {label}" on the account menu view (G-3); T9 two sessions at once (peer review)

**New P1s (18):** new cases B12, B16, C13, C14, C15, H10, H14, H15, P11, S10, T2; raised to P1: C6, C12, D4, E4, P1, Q8, S2.

**Fixtures added:** U-UNVER (unverified email); S-ADMIN-2 and S-BOARD-2 (staff with no acknowledgement); N2.1 and N3 versions; per-project `officeContact` values; publishing on the effective date.

**QA peer review ("Pass with fixes", 2026-12-07) applied:**
- **Exclusive lanes (must-fix 1).** H1, H2, H12, H15, H18 and the shared H10–H20 note now carry `**Lane:** exclusive — asserts config/privacy / auditLog`. The Environment row lists every case that publishes, edits or removes the pointer (B1, B3, B5, B7, B8, B11–B17, D7, G4, A18, T7, S2–S11, H-block); each runs in an exclusive lane or an isolated emulator project.
- **C15 (must-fix 2):** a fourth refused update, `email` alone (REQ-005 G-1 scenario).
- **E11 (must-fix 3):** new. The directory keeps "v1 read Dec 1, 2026" after a refused re-acknowledgement. Added to the G-8 acceptance row.
- **Split / new:** D11 split; its signed-out half is the new D13, tagged **Inference**. New T9 covers two sessions pressing the button at once.
- **Fixes:** A11's `auditLog` check is scoped to U-JUAN / HH-A. A13 now names its fixtures. T8's pronoun is fixed.
- **Owner's standing practices (CLAUDE.md):**
  - "Today" is never the real date. It is set on the controllable clock or passed in (fixtures note).
  - **Two zones** (Asia/Manila, UTC) on F1, F2, F4, F5, H14, H15, S9. F5 and S9 now use fixed clock times.
  - "Owns" lines mark which case proves an overlapping behaviour, so QE tests it once: A6 owns the row date and E1 the wording; D2 owns the footer wording and F4 its date; G2 owns the gate's double press and T4 only the button's screen; C8 owns the G-8 refusal and stored date, C13 one-device reaction, G6 two devices, E11 the row. C13, G6 and T4 dropped their duplicate assertions.
- **NG-4 (new gap):** version 1's required "What changed" bullets are never shown to anyone. Tagged on H12.
- **Changed by the review:** A6, A11, A13, E1, F1, F2, F5, G2, H1, H2 (v1 ids; counted in the 39 changed). Also edited, already counted as new or changed: C8, C13, C15, D2, D11, F4, G6, H12, H14, H15, H18, S9, T4, T8.

## Re-alignment (2026-12-13)

**Sources checked:** the R1 revisions approved 2026-12-13 (REQ-002 to REQ-016), R1-BLOCKED-CASES-PROPOSALS Q1 to Q27. **REQ-005 has no revision in this round** (still r5); none of Q1 to Q27 names a TC-05 case. **Review fix (PB-16):** v1.2 draft said "Q1 to Q26"; corrected. No other review finding touches TC-05.

| What happened | Cases |
|---|---|
| Unblocked / rewritten / retired / new | none |
| Updated | Round-trip register row 13 only: the `privacy.published` sentence now quotes REQ-006's copy with "{name}" (H8 already asserted it), and the readers note that guards are refused (REQ-006 r6, Q1; the refusal itself is TC-06's). No case's expected result changes |
| Working default (Q14, Q21, Q24) | none apply |
| Still blocked | none. *Blocked — DPO* parts (the notice text and "What changed" bullets) stay held on placeholder text, as in v1.1 |
| Belongs elsewhere | Nothing new. P10 and P13 (announcement pop-up) still need REQ-017 in S3, as in v1.1 |

**Counts:** unchanged: 175 live, 65 P1, 0 blocked, 1 retired (F7); 0 new.

## Coverage summary

| Block | Scope | Cases (ids) | Active | P1 |
|---|---|---|---|---|
| A | First sign-in, acknowledge, decline | 18 | 18 | 10 |
| B | Material change and minor correction | 17 | 17 | 6 |
| C | Acknowledgement rules | 17 | 17 | 11 |
| D | Reading the notice at any time | 13 | 13 | 3 |
| E | Staff see who has read it | 11 | 11 | 3 |
| F | Dates and time zone | 7 | 6 (F7 retired) | 2 |
| G | Double tap, two devices, stale version | 6 | 6 | 3 |
| H | Publish script | 20 | 20 | 7 |
| M | Roles, rules, data leaks | 12 | 12 | 8 |
| P | Navigation | 13 | 13 | 5 |
| Q | Usability, WCAG 2.2 AA, 375 px | 17 | 17 | 3 |
| R | Copy consistency | 3 | 3 | 0 |
| S | Back-compat, data integrity, nothing published | 11 | 11 | 3 |
| T | "I've read version {label}" (v1.1) | 9 | 9 | 1 |
| X | Exploratory charters | 2 | 2 | 0 |
| **Total** | | **176** | **175** | **65** |

v1: 121 cases, 47 P1. v1.1: +55 new, 1 retired, 39 changed; +18 P1.

By stated type (active cases): happy path 25 · negative 26 · boundary 31 · security / role 22 · navigation 14 · concurrency / stale reference 10 · usability, UI/UX and responsive 20 · integration 14 · data integrity 8 · back-compat 3 · exploratory 2.

## Requirement gaps for the BA

### G-1 to G-17 (raised in v1): all answered by REQ-005 r5

Every v1 gap is **answered** in REQ-005's [r5 gap answers](../requirements/REQ-005-privacy-notice.md#r5-gap-answers-tc-05) (log: [GAP-ANSWERS-TC-05-11](GAP-ANSWERS-TC-05-11.md)); none is left open. Cases updated are listed in the v1.1 change log.

| # | Gap (v1) | Answered (r5, in brief) | Cases now |
|---|---|---|---|
| G-1 | `users` create-only vs a `privacyAck` update; `phone` | **Answered.** REQ-001's create stands (no `privacyAck`, no `phone`); one update clause for `privacyAck` alone; create-if-missing runs before the gate | C12, C14, C15, C16 |
| G-2 | Label and extra keys not checked | **Answered.** `privacyAck` holds only `seq`, `label`, `at`; `label` must equal `privacyNotices/{seq}.label` (Sol Arch to confirm) | C6, C7, C17 |
| G-3 | Account menu wording after a minor correction | **Answered.** "You read version {ack} on {date}. Version {label} corrects small details…"; optional "I've read version {label}" button; never-read line | D2, D3, D4, D8–D10, T-block |
| G-4 | Directory row behind a minor / material change | **Answered.** Minor-behind "v{ack} read {date}"; material-behind "v{ack} read {date} · v{label} not read yet"; never "not read yet" | E3, E4, E7–E10 |
| G-5 | Never read, material version current | **Answered.** Heading "Privacy notice", no "What changed" | B9, B14 |
| G-6 | Skipped versions' bullets; account menu | **Answered.** Every material version after the acknowledged seq, newest first, under its version and date; minor bullets never; never on the menu view | B8, B12, B13, B15, D11 |
| G-7 | Source of `{office contact}` | **Answered.** `privacyNotices/{seq}.officeContact`, public, per project (per HOA) | A9, A17, A18, H19 |
| G-8 | Re-acknowledging moves the date | **Answered.** Refused by rule; first date stands; app treats the refusal as success | C8, C13, G6, T4, Q14 |
| G-9 | Material change mid-session | **Answered.** Next open or reload only; nothing interrupts | B11, B16, B17 |
| G-10 | Name page vs gate | **Answered.** "What's your name?" → notice → asked-for page | P11, C12 |
| G-11 | Future effective date | **Answered.** Script refuses a date after today (Manila); published on the effective day | F7 retired; H14, H15 |
| G-12 | Script checks | **Answered.** Refuses existing seq, a gap, reused label, future date, empty sections, material without 2–5 bullets, empty contact | H4, H10–H20 |
| G-13 | Deep link through the gate | **Answered.** REQ-001 wins: the page asked for | P1, P12 |
| G-14 | Gate vs important announcement | **Answered.** Notice first, pop-up on the landing page (REQ-017 BA to mirror) | P10, P13 |
| G-15 | Offline "Continue" | **Answered.** 15-second limit with its own message; a later retry that finds it recorded is success | Q8, Q14–Q16, Q12 |
| G-16 | Verification banner on the gate | **Answered.** Shown on the signed-in notice page, not the signed-out view | Q13, Q17 |
| G-17 | Nothing published yet | **Answered.** No gate, "not published yet" line, no directory line, monitoring event; a failed read still blocks; go-live checklist | S2, S3, S7–S11 |

### New gaps found in v1.1 (for the BA)

| # | Gap | Where it bites |
|---|---|---|
| NG-1 | **Account menu footer for a person behind a material change.** G-9 makes this state reachable (a material version published while the person is signed in; no reload). The r5 copy defines the footer for "read current", "behind a minor correction" and "never read" only. What does the footer say (e.g. "You read version 1 on Dec 1, 2026." alone, or a line pointing to the next sign-in)? | D12 |
| NG-2 | **"I've read version {label}" when the version changed while the view was open.** The write is refused (seq no longer current), but the r5 stale-version behaviour (reload, untick, "The privacy notice was just updated…") is written for the gate only. What does the account menu view show: reload the new version with the same message, or something else? And does REQ-001's 15-second give-up (G-15) apply to this button, with which message? | T7 |
| NG-3 | **Offline line vs the 15-second give-up.** The copy of record shows "You're offline. Connect to the internet to continue." when offline, and G-15 says "Continue" pressed after the connection drops gives up within 15 s with "We couldn't save…". Is "Continue" disabled while the offline line shows (so the give-up message only appears when the browser hasn't noticed it is offline), or enabled with both lines possible at once? | Q7, Q8 |
| NG-4 | **Version 1's "What changed" bullets are never read.** The publish script requires the first version to be material (REQ-005 Publish script, r5) and every material version to carry 2 to 5 `whatChanged` bullets. But under G-5 a person who never acknowledged sees no "What changed", and under G-6 bullets are shown only for material versions *after* the person's acknowledged seq. So nobody can ever see version 1's bullets. Either the DPO writes text that no one reads, or version 1 should be exempt from the 2–5 bullet rule (zero bullets allowed when seq is 1). Which? | H12 (and H17 if seq 1 is exempt) |

**No new failure pattern** beyond the owner's table was found. One inverse of an existing pattern is worth noting for Sol Arch (`LEARNINGS.md` candidate, not a new row): "A write silently refused by security rules" here has a deliberate refusal (G-8 re-acknowledgement) that the app must treat as success; a test that asserts "every refusal shows an error" would be wrong for C13, G6, T4 and Q14.

---

## QE triage

*QE-owned. Triaged 2026-12-07 against TC-05 v1.1 (owner-approved 2026-12-07, merge `95d70ac`; REQ-005 r5, REQ-001 r5, SA-001 r3 Final) on `main` at `ea1f683`. QA owns everything above this line. QE changed only:*

- *the **Layer** field of the 175 live cases (F7 is retired and keeps its `TBD — QE`);*
- *the new **Layer legend (QE)** paragraph above block A.*

*No tag, priority, step or expected result was changed. No finding needed a tag.*

### Shape

| Layer | Cases | Of the 171 automated | Blocked | NG-n part held | *Provisional* | `exclusive` | Notes |
|---|---|---|---|---|---|---|---|
| Unit | 105 | 61% | 0 | 4 (D12, T7, Q8, H12) | 6 | 10 (H11–H20) | `shared/domain/`, `scripts/publish-privacy/`, `web/src/features/privacy/`, `web/src/app/` (Dev) |
| API | 39 | 23% | 0 | 0 | 22 | 4 (H1, H2, H9, H10) | All on the emulator; none on staging |
| UI | 26 | 15% | 0 | 0 | 0 | 0 | 6 in the `mobile` project (E7, Q1, Q2, Q4, Q13, T6) |
| Journey | 1 | <1% | 0 | 0 | 0 | 0 | A6: sign in → gate → Continue → the admin office sees the row |
| Manual | 4 | — | 0 | 0 | 0 | 1 (S9) | R3 look and feel; S9 on staging; X1, X2 charters |
| **Total** | **175** | | **0** | **4** | **28** | **15** | **175** runnable once the app exists; 2 (P10, P13) also wait for REQ-017 to ship in S3 |

**UI is 26 of 175 live cases (14.9%)**, 15.2% of the automated ones: at the owner's line, with no excess to justify. Without the pyramid rule it would have been about 70, because every gate, footer and row state is visible on a screen. Each of those states is a plain function of `config/privacy`, the notices and `privacyAck`, so they sit at Unit. UI keeps:

- the browser-only behaviour: reload and Back (P2, P6, P7, P8), the mid-session publish (B16, B17), HTML shown as text (M9), focus, contrast and announcements (Q9, Q11, Q12), skeletons (Q10), 375 px (E7, Q1, Q2, Q4, Q13, T6);
- one screen check per result: the gate (A1), "What changed" (B2), decline and sign-out (A9), the load error (Q5), the account menu view (D1), the signed-out view (D6), the button's result (T3, T8), the pop-up order (P10).

**Two zones** (`TZ=Asia/Manila` and `TZ=UTC`; F3 adds America/Los_Angeles): A3, A6, B8, B12, B15, D2, D4, E1, E3, E4, E10, F1–F6, H14, H15, S9, T3, T5. Every privacy Unit module runs in both zones in CI anyway. None reads the real date.

### Status rules applied

- **Blocked: none.** Every G-n gap is answered by r5. No case waits on the DPO's decision: A1, B2, D1 and R1 already say not to assert the text, so they run on placeholder text.
- **NG-n part held (4):** D12 (NG-1, the footer wording), T7 (NG-2, the screen outcome), Q8 (NG-3, whether "Continue" can be pressed while the offline line shows) and H12 (NG-4, version 1 without bullets). Each runs now, without the held part.
- ***Provisional* (28):** every case tagged *Provisional — design*. SA-001 on `main` still names none of `config/privacy`, `privacyNotices` or `users/{uid}.privacyAck` (they come from Sol Arch's REQ-005 review). C6 and C17 also wait on Sol Arch confirming the label check, the second `get()` (G-2).
- **Inference (1):** D13 is Planned. It's withdrawn, not failed, if the BA overrules it.
- **REQ-017 (2):** P10 and P13 are Planned. REQ-017 r6 already mirrors the order (notice first), but the pop-up ships in S3, so they run once it exists.
- **Shared state:** the Environment row's publish-or-pointer cases are Unit wherever the rule allows, and Unit has no shared state. What stays on the emulator runs either in `privacy-publish.exclusive.spec.js` (H1, H2, H3, H9, H10) or in its own emulator project id (`privacy-midsession.spec.js`: B16, B17; every rules spec seeds its own project). Each **Lane: exclusive** case keeps that tag at the layer it landed on. For H11–H20 at Unit, that holds because nothing is shared. S9 is marked exclusive in its manual run.

### Where the cases went, and why

- **Unit (105).** Rules with no server in the way:
  - **the gate decision** (`privacyGateFor`): missing or `seq < lastMaterialSeq` shows the gate; first-time vs "We've updated" heading; numbers, not strings (B5); several versions skipped; a material version's bullets newest first, minor bullets never, none for a first-time reader; a stored seq above the pointer (A7, A16, B1, B3, B5–B9, B12–B15, D7, S4);
  - **what each view shows** (`privacyStatus`): the footer for read, behind-a-minor and never-read; the button only when behind a minor correction; no "What changed" on the menu or signed-out view; the four directory-row states and "nothing published"; the "not published yet" line (B10, D2–D4, D8–D13, E1–E6, E8–E10, F4, R2, S3, S7, S8, T5);
  - **the acknowledgement payload** (`ackPayloadFor`): only `privacyAck {seq, label, at: server time}`, never the device clock (A5, B4, F5, T2);
  - **Manila dates** on `dates.js`: 11:59 PM vs 12:00 AM, another zone, the effective date as a calendar date (F1, F2, F3, F6);
  - **the publish script's checks and plan** with "today" passed in: seq, label, date, sections, bullet count, office contact, the text file per project, the `-prod` confirmation, the batch contents and the audit fields (H4–H7, H11–H20);
  - **the gate and button controllers** behind injected ports and clock: disabled until ticked; decline writes nothing; one call per double tap; "Saving…"; a refused re-acknowledgement treated as success; a stale version reloaded with its message; the 15-second give-up; offline; retry; the monitoring report (A2, A10, A11, A18, C13, G1, G2, G4, G6, Q3, Q6–Q8, Q14–Q16, S6, T1, T4, T7);
  - **the copy:** the version line, the tick-box copy, the decline message with each HOA's contact (A3, A4, A17); one name for the notice, as a source check (R1);
  - **the landing order** (TC-01's `resolveLanding`, extended): name page → gate → the page asked for; every role gated; the view switch doesn't re-gate; a load error blocks every route; nothing published lets everyone in; REQ-002's access check after the gate; the pop-up after it; the decision taken when the portal opens, not on each in-app move (A8, A12–A15, B11, P1, P3–P5, P9, P11–P13, S2, S10);
  - **the menus** (D5, TC-02's `menu.js`), **the banner** (Q17, TC-01's `shell-state.js`) and **the activity-log sentence** (H8, TC-06's module).
- **API (39).** What the rules and the script decide:
  - **the one `users/{uid}` update clause:** current seq only, server time, the matching label, exact keys, no other field, never twice, not on someone else's record, no delete, the create still without `privacyAck` (C1–C12, C14–C17); legacy records (S1); nothing published (S11); the old version refused mid-page (G5, with C2); the first date kept (E11, with C8, seeded with the Admin SDK);
  - **two writes at once leave one acknowledgement** (G3, T9);
  - **public reads stop at the notice;** the treasurer may read `users`, board, guard and the removed treasurer may not; homeowners read no one else; skipping the gate reveals only one's own household; no browser writes the notice or pointer (M1–M8, M10–M12);
  - **the script against an emulator project:** one batch for version, pointers and audit; a failure writes nothing; an existing seq refused with nothing written; no audit entry per acknowledgement (H1, H2, H3, H9, H10, all `exclusive`);
  - **the data sweep** over every stored `privacyAck` (S5, runs last).
- **UI (26).** Listed under *Shape*. **B17 stays UI** because its promise, that nothing replaces the page mid-session, needs a live browser. B11 proves the rule beneath it at Unit. **M9 stays UI** because only a browser shows that no element was created and no script ran.
- **Journey (1).** A6 owns the write → stored server date → row date chain. It asserts that the row shows the Manila date of the stored `at` (read back with the Admin SDK). It can't assert "Dec 1, 2026", because the emulator's clock can't be set. F1 and F2 prove the fixed dates at Unit.
- **Manual (4).** R3 is a look-and-feel judgement ("not red, not hidden"); A9's UI run already shows that "I don't agree" opens no dialog. S9's "once per day per project" is counted inside the monitoring service on staging, which no emulator has (see *For Sol Arch*). X1 and X2 are charters.

### Legend

| Mark | Meaning |
|---|---|
| **Unit / API / UI / Journey / Manual** | As in the *Layer legend (QE)* above block A |
| *(mobile)* | Runs in the Playwright `mobile` project at 375 × 812 (DEF-001 applies) |
| *(staging)* | Runs on `hoa-portal-staging`, never production |
| **Planned** | Runnable once the app exists. Nothing is automated yet |
| **NG-n part held** | Automated now without the part the NG names. That part joins when the BA answers |
| ***provisional*** | Rests on a REQ-005 review name that SA-001 Final doesn't carry yet |
| **Blocked** | Waits on a named open item. None in this plan |
| `exclusive` | Asserts app-wide state (`config/privacy`, `auditLog` totals, the project's event count). Runs alone or in its own emulator project |
| **two zones** | Runs under Asia/Manila and UTC and expects the same Manila date |
| **one test with …** | Same-layer duplicate: one test reports every id |

### Unit scenarios for Dev

Dev writes these with the feature; QE reviews them against this list. Paths are anticipated from SA-001 r3 §9 (`shared/domain/`, `web/src/`). The publish script follows TC-02's `scripts/set-role/` precedent. **Mutation check:** every module below must catch at least 85% of deliberate breaks (Stryker or a hand-run equivalent) before its rows count as covered. The breaks named in each row are the ones the cases exist for.

| Module (anticipated) | Cases | Seam it needs | Mutation check: breaks that must be caught |
|---|---|---|---|
| `shared/domain/privacyGate.js` | A7, A16, B1, B3, B5–B9, B12–B15, D7, S4 | `privacyGateFor({ config, notices, ack })` → `{ show, heading: 'first' \| 'updated', whatChanged: [{ seq, label, effectiveDate, bullets }], notice }`. `config` null means nothing published | `<` ↔ `<=`; numbers compared as strings ("10" < "9"); `lastMaterialSeq` swapped for `currentSeq`; minor bullets let through; order reversed; first-time reader given "updated" |
| `shared/domain/privacyStatus.js` | B10, D2–D4, D8–D13, E1–E6, E8–E10, F4, R2, S3, S7, S8, T5 | `ackFooterFor({ view, signedIn, config, notices, ack })`, `showReadButton(...)`, `privacyRowFor({ config, notices, ack })` → `{ state, text }` or none, all taking a date formatter from `dates.js` | Minor-behind shown as "v1.1"; "· v2 not read yet" appended to never-read; the button shown when up to date or material-behind; a footer with an empty date; a row before the first publish |
| `shared/domain/privacyAck.js` | A5, B4, F5, T2 | `ackPayloadFor(notice, SERVER_TIME)` → `{ privacyAck: { seq, label, at: SERVER_TIME } }` and nothing else; the sentinel injected so the test can tell it from a `Date` | A device `Date` in `at`; an extra key; the label of a different seq |
| `shared/domain/dates.js` (extend; shared with TC-03, TC-04, TC-06) | F1, F2, F3, F6 | `manilaDateLabel(timestamp)` → "Dec 1, 2026"; `calendarDateLabel('2026-12-01')` with no zone conversion; `manilaToday(now)`. No `new Date()` without an argument (TD-005) | Local zone used instead of Asia/Manila; UTC date used; the effective date shifted by a day west of UTC |
| `scripts/publish-privacy/publish-plan.js` | H4–H7, H11–H20 | `validatePublish({ config, notices, next, todayManila })` → reasons; `buildPublishBatch(...)` → creates only (new version, pointer, audit via TC-06's helper); `textFileFor(projectId, files)` with no fallback; `confirmProdTarget(projectId, answer)` with the prompt injected. The thin runner (H1–H3, H10 at API) only wires these | `>` ↔ `>=` on the date (H14, H15); bullet range 2–5 off by one; a label compared as a number ("1.10" vs "1.9"); spaces-only contact accepted; fallback to the staging file; empty answer taken as yes |
| `web/src/features/privacy/gate-controller.js` | A2, A10, A11, A18, C13, G1, G2, G4, G6, Q3, Q6–Q8, Q14–Q16, S6 | An injected acknowledgement port, auth port (sign-out), online state, monitor port and **clock** (15 s). A refused write re-reads `privacyAck`: the stored seq equal to the current one means success (G-8); a changed `currentSeq` means reload, untick and show the stale message. Decline calls sign-out only. The 15-second helper is shared with TC-01's `auth-controller.js` and TC-04's `join-controller.js` | Second call while in flight; error shown on a refused re-acknowledgement; stale version saved; give-up at 14 s or never; box unticked after the give-up; personal data in the monitor payload |
| `web/src/features/privacy/read-button-controller.js` | T1, T4, T7 | The same ports and in-flight guard as the gate. A refusal while the seq is no longer current never yields "You read version {label}" | Footer claims the read after a refusal; double press reaches the port twice |
| `web/src/features/privacy/privacy-messages.js` | A3, A4, A17 | `versionLine(notice)`; the tick-box, buttons and hint copy; `declineMessage(officeContact)` | `{office contact}` left in; "agree" used outside the decline button |
| `web/src/app/landing.js` (TC-01's, extended) | A8, A12–A15, B11, P1, P3–P5, P9, P11–P13, S2, S10 | `resolveLanding({ ..., privacy: 'none' \| 'error' \| gate, requestedPath })`, with the decision taken once per portal open; the data adapter maps not-found → `none` and any thrown read → `error` | Gate skipped for a staff role; name page after the gate; asked-for page lost; `error` treated as `none` (S10, the high-consequence one); pop-up before the gate |
| `web/src/app/menu.js` (TC-02's) | D5 | "Privacy notice" in every role's account menu | Item missing for a role |
| `web/src/app/shell-state.js` (TC-01's) | Q17 | `showVerifyBanner({ signedIn: false })` | Banner shown signed out |
| `source-checks.test.js` (TC-02's) | R1 | Scans `web/src` copy for "privacy policy", "data privacy consent", "consent" | — (a source check; no mutation run) |
| TC-06's activity-log sentence module (TC-06 names the file) | H8 | The `privacy.published` sentence | "material change" / "minor correction" swapped |

### Locator contract (asked of Dev)

TC-01's sign-in, account-menu and banner hooks and TC-04's household-detail hooks (`screen-household-detail`, `person-row` with `data-uid`) still apply.

| Screen | Element | Hook |
|---|---|---|
| Gate (5A, 5B) | Screen, heading, version line | `data-testid="screen-privacy-gate"`, `privacy-heading`, `privacy-version-line` |
| | What changed, each version block, full text | `data-testid="privacy-what-changed"`, `privacy-changed-version` (with `data-seq`), `privacy-sections` |
| | Sticky footer, tick box, hint | `data-testid="privacy-footer"`, `privacy-ack-box`, `privacy-ack-hint` |
| | Continue, I don't agree | `data-action="privacy-continue"`, `data-action="privacy-decline"` |
| | Load error, offline, save failed, stale version | `data-testid="privacy-message"` with `data-kind="load-error \| offline \| save-failed \| stale"`; `data-action="privacy-retry"` |
| | Loading | `data-testid="privacy-skeleton"` |
| Signed-out message (after "I don't agree") | Message | `data-testid="signed-out-message"` |
| Account menu view (5C) | Menu item, screen | `data-action="open-privacy-notice"`, `data-testid="screen-privacy-notice"` |
| | Read line, button, not-published line, back | `data-testid="privacy-read-line"`, `data-action="privacy-mark-read"`, `data-testid="privacy-not-published"`, `data-action="back"` |
| Sign-in page (5D) | Link, screen | `data-action="open-privacy-notice-public"`, `data-testid="screen-privacy-notice-public"` |
| Household detail (4E) | Status line inside each `person-row` | `data-testid="person-privacy-status"` with `data-privacy-state="current \| minor-behind \| material-behind \| not-read"` (absent before the first publish) |
| Routes | Gate, account menu view, signed-out view | Stable paths, named by Dev |

### Spec files

**New (planned, none written yet).** API specs are in `tests/specs/api/`, UI specs in `tests/specs/ui/`.

| File | Layer | Cases | Concurrency |
|---|---|---|---|
| `api/rules-privacy-ack.spec.js` | API | C1–C12, C14–C17, G5 (with C2), E11 (with C8), S1, S11 | parallel-safe-with-change: its own emulator project id |
| `api/rules-privacy-read.spec.js` | API | M1–M8, M10, M11, M12 (with M8) | parallel-safe-with-change: its own project id |
| `api/privacy-ack-race.spec.js` | API | G3 and T9 (one test: N concurrent writes → one `privacyAck`, with a negative control) | parallel-safe-with-change |
| `api/privacy-publish.exclusive.spec.js` | API | H1, H2, H3, H9, H10 | exclusive: asserts `config/privacy` and `auditLog` |
| `api/privacy-integrity.spec.js` | API | S5 (runs after the other privacy specs) | exclusive: sweeps every `users` record |
| `ui/privacy-gate.spec.js` | UI | A1, A9, B2, M9, P2, P6, P10, Q5, Q9, Q10, Q11, Q12 | parallel-safe: own accounts, seeded acknowledgements |
| `ui/privacy-midsession.spec.js` | UI | B16, B17 | parallel-safe-with-change: publishes mid-case, so its own emulator project id |
| `ui/privacy-notice-view.spec.js` | UI | D1, D6 (with P8), P7 (with T8), T3 | parallel-safe |
| `ui/privacy-phone.spec.js` | UI (`mobile`) | E7, Q1, Q2, Q4, Q13, T6 | parallel-safe |
| `ui/privacy-ack.journey.spec.js` | Journey | A6 | parallel-safe: its own account and household |

**Smoke.** The plan's smoke items, read-only:

1. **`SMK-privacy-gate`**: an account with no acknowledgement reaches the gate with heading, tick box, disabled "Continue" and "I don't agree". **"Continue" is not pressed**: it writes, and smoke is read-only. The A6 Journey proves Continue.
2. **`SMK-privacy-menu`**: Account menu → "Privacy notice" opens the current version.
3. **`SMK-privacy-public`**: the sign-in page link opens the notice signed out.
4. Harness, not a row: every other smoke account is seeded with a current `privacyAck` by the Admin SDK in setup, so it passes the gate. The smoke gate account is never acknowledged.
5. Harness, not a row: the smoke environment has version 1 published (seeded on the emulator; published with the script on staging). Otherwise item 1 passes vacuously (S2).

**Changed (when the real app exists):** `smoke.spec.js` (items 1–3 and the item 4 seed); `navigation.spec.js` NAV-01, NAV-02, NAV-04 and NAV-05 re-run with the gate; `.env.example` gains the TC-05 account names (U-UNVER, U-LEGACY, U-NOREC, S-ADMIN-2, S-BOARD-2, S-EXTREAS) with no values; an Admin SDK helper that seeds `config/privacy`, `privacyNotices` and `privacyAck` with a chosen `at`.

### Automation order (highest consequence first)

1. **Harness:** environment guard, emulator project per spec, Admin SDK seed helpers, fixture accounts, version 1 seeded, smoke accounts acknowledged.
2. **The person record stays closed (rules):** C5, C15, C14, C16, C10, C11, C1–C4, C6, C7, C17, C8 (+E11), C9, C12, S1, S11, G5.
3. **Public reads stop at the notice (rules):** M2, M3, M1, M4, M7, M8 (+M12), M11, M5, M6, M10.
4. **The gate can't be skipped and a failure blocks (Unit):** landing S10, P9, S2, A12–A14, P3/P5, P11, P1, P12; `privacyGate` block.
5. **The publish script:** H1, H2, H3, H10, H9 (API, exclusive); `publish-plan` Unit H4–H7, H11–H20.
6. **HTML stays text:** M9 (UI).
7. **Controllers and copy (Unit):** gate controller, read-button controller, messages, payload, `privacyStatus`, `dates.js`.
8. **Concurrency:** G3/T9 (API).
9. **Journey and the screen checks:** A6, A1, A9, B2, D1, D6/P8, T3, P7/T8, Q5, smoke 1–3.
10. **Browser behaviour, phone and accessibility:** P2, P6, B16, B17, Q9–Q12, the `mobile` spec; P10 once REQ-017 ships.
11. **Data sweep:** S5.
12. **Manual:** R3, X1, X2; S9 on staging.

### Implementation status

2026-12-07: **nothing automated.** Development is on hold until the owner closes the client deal, and the real app doesn't exist (`main` holds only the mock-ups). Every row is **Planned**, four with an NG part held. 28 are *provisional*.

### Findings for QA

These are QE's reading of v1.1, for QA to accept or reject. QE changed no case.

1. **Same-layer duplicates, each run as one test that reports every id:**
   - A10 and A11: the decline handler calls sign-out and nothing else (Unit);
   - C2 and G5: an older seq is refused (API);
   - C8 and E11: the re-acknowledgement is refused and the stored `at` (which the row reads) stays (API);
   - C13 and G6: the refusal treated as success; at Unit the number of devices doesn't matter;
   - G3 and T9: two writes at once (API). The screens' "no error" half is C13 / T4;
   - M8 and M12: a homeowner can't read another person's record, so no homeowner screen can show it (API). Route access (TC-02, TC-03-L11, TC-04-P11) keeps household detail from homeowners; X1 explores the rest;
   - P3 and P5: any signed-in path while the gate is needed returns the gate (Unit);
   - S7 and S8: one "not published" view state (Unit);
   - D6 and P8, P7 and T8: one flow each (UI);
   - A5 and F5: the payload carries the server-time sentinel even with the device clock at Jan 15, 2027 (Unit);
   - E5 runs in E1/E2's test (Unit, "not read yet" → read). The re-read after a write is exercised by the A6 Journey. B10 is E1's state with seq 3, run as another example row.
2. **"Controllable server clock" isn't available on the emulator.** C8 and E11 seed the first `privacyAck.at` with the Admin SDK. F1, F2 and F4 prove Manila midnight at Unit, and H14 and H15 pass "today" in. A6 asserts the row equals the Manila date of the stored `at`, not a fixed Dec 1, 2026. The Staging notes still describe the intent. QE didn't edit them.
3. **Smoke item 1 presses "Continue", which writes.** Smoke is read-only, so `SMK-privacy-gate` stops short of it, and A6 proves Continue.
4. **R3 is Manual.** "Not red, not hidden" is a look-and-feel call. Its other half, no "are you sure" dialog, is seen in A9's UI run.
5. **E8 is Unit.** The row function doesn't depend on the role. The treasurer's access is M5 (API), and TC-04's `SMK-treasurer-household-detail` loads the screen. Say so if you want a treasurer screen check in the Journey.
6. **B11 at Unit rests on a design choice:** the gate is decided once per portal open, not from a live listener on `config/privacy`. B17 (UI) is the browser proof that nothing interrupts a session.
7. **TC-01-J17 contradicts REQ-005 r5.** "A person cannot update their own person record in R1" becomes false the day the `privacyAck` clause ships (C1, C9). TC-01's row should narrow to C15's rule (no field but `privacyAck`) when REQ-005 lands; until then the two specs disagree.
8. **S9's "once per day per project"** names no mechanism (client, function or the monitoring service's grouping). It's Manual on staging until Sol Arch names one; a plain function would move it to Unit.

### For Sol Arch (and Dev)

- **28 cases wait on folding REQ-005's names into SA-001:** `config/privacy {currentSeq, lastMaterialSeq}`, `privacyNotices/{seq}` with `officeContact`, `users/{uid}.privacyAck {seq, label, at}`, and the treasurer's `users` read. C6 and C17 also need the label check (second `get()`) confirmed.
- **`shared/domain/` needs three small privacy modules** (`privacyGate.js`, `privacyStatus.js`, `privacyAck.js`) and two formatters in `dates.js`. If the gate decision, the footer or the row is built inside the router or a lit-html template, about 40 Unit cases move up to UI. That's a design finding, not a test choice.
- **The data adapter must tell "not found" from "failed".** S2 (nothing published: no gate) and S10 (failed read: block) differ only there. A cache miss or permission error read as "not found" silently removes the gate.
- **Split the publish script** into a pure plan (`validatePublish`, `buildPublishBatch`, `textFileFor`, `confirmProdTarget`, "today" passed in, TD-005) and a thin runner. The audit entry goes through TC-06's helper (`functions/src/audit/audit.js`) in the same batch (TC-06-B9).
- **One 15-second helper with an injected clock** for TC-01's name page, TC-04's join and this gate (Q8, Q14–Q16). Without it these become 15-second UI waits.
- **Name S9's dedupe mechanism.**
- **lit-html only, never `unsafeHTML`, for `sections[]`** (CS-10, M9).
- **Still open from earlier triages:** the test-folder layout (`tests/rules/` and `tests/e2e/` in SA-001 vs `tests/specs/…` in the triages); an injectable `now()` everywhere.

**Cross-plan overlap candidates** (listed for the owners of both plans; not resolved here):

| TC-05 | Other plan | Same proof? |
|---|---|---|
| C16 | TC-01-J11 (create own record, allowed fields) | Same rule, both API: one test reporting both |
| C15 | TC-01-J17 (no update of own record in R1) | Conflict (finding 7): J17 should become C15 |
| C5, C15 | TC-01-J13, TC-02-B8 (adding `role` / `staffRole` refused) | Overlapping rule, both API |
| C11 (delete half) | TC-01-J18 | Same rule, both API |
| C10 | TC-01-J21 | Same rule, both API |
| M7 | TC-01-J23 | Same rule (board, guard can't read `users`), both API |
| M8 | TC-01-J20 (other household) | M8 adds the same household; TC-01-J22 is blocked on SA-001 §8.2 |
| M10 | TC-04-M7–M15 (household isolation) | Overlapping, both API |
| M2 | TC-07's rules for `config/settings` and `config/payment` (being triaged) | Candidate: signed-out read refused |
| Q17 | TC-01-F15 (no banner signed out) | Same Unit function (`shell-state.js`): one test reporting both |
| Q13 | TC-01-F4, F19 (banner on signed-in pages) | Q13 adds the sticky footer; overlap on "banner shows" |
| P11 | TC-01-F22 (name page first) | Same `landing.js`, both Unit |
| P1 | TC-01-M3 (deep link kept, UI) | P1 proves the gate keeps it at Unit; M3 the browser redirect |
| P6 | TC-01-K3 (Back after sign-out) | Same bfcache mechanism, both UI, different trigger |
| Q8, Q15, Q16 | TC-01-F26, TC-04-Y8–Y13 | Same 15-second helper; each plan's own handler |
| D5 | TC-02 `menu.test.js` rows | Same module; a new item |
| P12 | TC-02-E6, G6–G8 (`route-access.test.js`) | P12 is the route check after the gate |
| H8 | TC-06-A23 (the `privacy.published` sentence) | Same proof: TC-06 owns the sentence; one test reporting both |
| H1 | TC-06-B9 (script entry in the same batch) | Overlapping, both script/API |
| H3 | TC-06-B10 (helper refuses → pointer unchanged) | Overlapping: a failed batch writes nothing |
| H7 | TC-06-B5 (helper fields per code) | Overlapping on `privacy.published` fields |
| H9 | TC-06-B7 (no trigger writes `auditLog` in S2) | Overlapping |
| F1–F3, F6 | `shared/domain/dates.js` cases in TC-03, TC-04 (E3–E5) and TC-06 (B8) | Same formatter module; different functions; agree one owner per function |
| P10, P13 | TC-17's pop-up order cases | Same order rule (REQ-017 r6) |

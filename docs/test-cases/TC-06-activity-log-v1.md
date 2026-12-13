# TC-06: Activity log of money and record changes (v1.2)

| | |
|---|---|
| Enhancement / fix | Enhancement: new read-only "Activity log" page for staff with filters (type, lot, person, date range), 50 entries per page; one shared audit helper that every function uses, in the same transaction as its change; no personal data in entries. **v1.1:** a sentence and a type for every R1 code, an "Announcements" type, a Person list kept in `auditActors`, eight indexes so every filter combination works, board lot suggestions from `lots`, date rules, filters held for the visit, no live updates |
| Source | [REQ-006 Activity log of money and record changes](../requirements/REQ-006-activity-log.md), **Approved** 2026-11-28 (r4, "Approve all as shown"), Option A, Sol Arch's changes applied in r3. **v1.1 plans against r5** (2026-11-28): answers to TC-06 gaps G-1 to G-16 ("r5 gap answers"; [GAP-ANSWERS-TC-05-11](GAP-ANSWERS-TC-05-11.md) section TC-06), scenarios tagged `@r5-new`, and the S3 BA's "Announcements" type (TC-16 G-7). No new owner decision. **v1.2 plans against r6** (approved 2026-12-13): R1-BLOCKED-CASES-PROPOSALS Q1, Q6 (NG-3), Q11, Q15; REQ-046 r3.1 follow-ups (`billing.bulkAdjusted` target type `bill`; `billing.lateBill` payload `appliedRunIds` / `skippedRunIds` and its "left out" sentence); Sol Arch review MF-5 (route `activityLog`), MF-7 (receipt settings sentences and allow-list), MF-9 (trigger actor fallback, entry dated by the change). Follow-ups read: REQ-002 r5, REQ-011 r7, REQ-013 r8, REQ-016 r7. See "Re-alignment (2026-12-13)" |
| Depends on / precedent | [REQ-002 Roles](../requirements/REQ-002-roles-and-permissions.md) (`isStaff()` with `staff/{uid}`, L-004; `role.set`; no-access page; board read-only note), [REQ-003 Household directory](../requirements/REQ-003-household-directory.md) (`household.*`, `import.completed`; contact fields kept apart in `householdContacts`), [REQ-004 Invite and link](../requirements/REQ-004-invite-and-link.md) (`invite.*`, `member.removed`). Writers added in S2: [REQ-005](../requirements/REQ-005-privacy-notice.md) (`privacy.published`), [REQ-007](../requirements/REQ-007-dues-and-payment-settings.md) (`settings.changed`, `settings.qrReplaced`), [REQ-008](../requirements/REQ-008-monthly-billing-run.md) (`billing.*`), [REQ-010](../requirements/REQ-010-submit-qr-payment.md) (`payment.submitted`). Later writers: REQ-012 / REQ-014 (S3: `payment.approved`, `rejected`, `voided`), [REQ-016](../requirements/REQ-016-post-an-announcement.md) (S3: `announcement.*`, written by a trigger), [REQ-046](../requirements/REQ-046-adjust-or-cancel-a-bill.md) (draft: `bill.adjusted`, `billing.bulkAdjusted`). **v1.1 follow-ups:** REQ-002 r4 (board R1 menu: Dashboard, Collections, Announcements from S3, Activity log), REQ-003 r5 (the board may read `lots`), REQ-007 r5 (one entry per changed field; the board's QR alert opens the Activity log filtered to Settings, G-19), REQ-008 (`billing.goLive` by developer script), REQ-011 r5 (alert targets) |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (**Open**: no viewport meta; the board reads the log on a phone, see TC-06-Q1, Q2). No defect is open in this area |
| App version | **Anticipated.** No application code exists; `main` at `9ace525` holds the mock-up, whose "Recent activity" card (`index.html` line 734) is free text written by the browser (`log()`), which this REQ replaces. Approved UX: screens 6A–6C of [req-005-011-mockup.html](../mockups/req-005-011-mockup.html) |
| Source files / functions touched (anticipated) | Shared helper `functions/src/audit/audit.js` (allow-list per action code); every S1 and S2 callable that writes `auditLog` (`setRole`, household functions, invite functions, `saveDuesSettings`, `replacePaymentQr`, billing functions, the payment submit function) and the REQ-005 publish script; Firestore rules for `auditLog` and **(v1.1)** `auditActors/{uid}` (deny all client writes; read for treasurer, board, admin office); `lots` read for the board (REQ-003 r5); `firestore.indexes.json` (**eight** indexes in r5); the Activity log page, sentence builder per code, filters, `count()` summary, pagination |
| Architecture | SA-001 r3 **Final** §3 ("Audit log: function / trigger only"), §4.4 item 9, §8.2 (no personal data in free text), §8.3. The field list (`targetType`, `count`, `refLast4`, `requestRef`, homeowner `actorName` null), the helper path and the indexes come from **Sol Arch's REQ-006 review**, not yet folded into SA-001 (RELEASE-PLAN follow-ups). Cases that assert them are tagged **Provisional — design** |
| Environment | **Firebase Emulator Suite (Auth, Firestore, Functions) or `hoa-portal-staging` only. Never production.** Large logs (2,300 entries) are seeded with the admin SDK in the helper's shape; entries for codes whose functions ship in S3 or later are seeded the same way (tag **Seeded entry**). **(v1.1, G-12)** Staging data written before the S1 helper existed is reset before S2 testing. Both brands |
| Author / date | QA, 2026-11-28 (v1) · QA, 2026-11-29 (v1.1 draft) · **QA, 2026-12-07 (v1.1 review fixes: QA peer review "Pass with fixes", Sol Arch "Supports with fixes")** |
| Status | **v1.2 approved by the owner, 2026-12-13 ("Approve, send gaps"), R1 re-alignment.** Ready for QE triage of the new and rewritten cases (Layer `TBD — QE`); the new BA gaps are sent to the BA and are not decided by this approval, QA 2026-12-13. Earlier: **v1.1 approved** by the owner, 2026-12-07 ("Approve all seven", in the S2 plans session). Ready for QE triage. New BA gaps NG-n are not decided by this approval. Drafted as v1.1 (2026-11-29; review fixes applied 2026-12-07). Aligns to REQ-006 r5: every gap G-1 to G-16 is answered (see Requirement gaps), so no case waits for the BA; new cases cover the `@r5-new` scenarios, the Announcements type, the `auditActors` Person list, lot suggestions, date rules, filter memory and the no-live-update rule; retired cases stay in place, struck through; every change is in the v1.1 change log. New BA items NG-1 to NG-6 (NG-1 and NG-2 are now housekeeping, not gaps). History: v1 approved by the owner 2026-11-28 ("Approve, send gaps"); not yet QE-triaged, so every case is `TBD — QE` |

**Tags used on cases**

- **Provisional — design**: asserts a field, path or index from Sol Arch's REQ-006 review, not yet in SA-001 Final.
- **Seeded entry**: the entry is written with the admin SDK in the helper's shape, because its function ships later (S3, REQ-046) or the volume is large. **Live entry**: the entry is written by the real function during the case.
- **Gap G-n** (v1 only): every G-n is answered by REQ-006 r5 and the tag is gone; a case changed by an answer says "(v1.1: G-n)". **NG-n**: touches a new v1.1 gap for the BA; the case asserts what REQ-006 r5 says and names what not to assert until the answer. **Blocked — board**: depends on an open board question.
- **Sol Arch to confirm**: rests on an r5 answer marked for Sol Arch (G-8, `auditActors`).
- **S3 entry**: the code's writer ships in S3 (REQ-012, REQ-014, REQ-016); Seeded in S2, Live once the writer ships.
- **Staging note**: controllable server clock, browser time zone, injected function failure, admin SDK access.

**One behaviour per case.** A sentence case checks the words shown for one action code; a rule case checks one access decision; a filter case checks which entries come back. A case that needs an entry to exist names how it was written (Live or Seeded) and does not re-prove the writer.

---

## Roles and what crosses between them

| Role | In this feature |
|---|---|
| **Treasurer** (`treasurer`) | Reads every entry; filters. Writes entries only indirectly, by acting through functions (settings, billing, approvals) |
| **Board** (`board`) | Reads every entry; sees "View only. Board members can't change records." **(v1.1, G-1)** Opens it from the R1 board menu: Dashboard, Collections, (Announcements from S3), Activity log; also from the QR alert (REQ-007 G-19). Reads `lots` for lot suggestions (G-10) and `auditActors` for the Person list (G-8) |
| **Admin office** (`admin`) | Reads every entry, Households and Payments included (decision 2; **v1.2, r6 Q1:** confirmed for households; payment entries "all" is a working default for the HOA board to confirm). Writes entries indirectly (households, invitations) |
| **Developer** (script) | Appears as actor of `role.set` and `privacy.published` |
| **Homeowner** | Never reads. Appears in entries as the **lot**, never by name (decision 4): `payment.submitted`, `invite.redeemed` |
| **Guard** | Never reads. **(v1.2, r6 Q1)** The read rule is a role list (treasurer, board, admin office), so a guard is refused although it holds a staff claim |

### Test fixtures (invented; QE maps them to `.env`)

| Fixture | Lot | Owner on file | Contact (staff-only) |
|---|---|---|---|
| **HH-5-1** "ZZ Test Household 5-1" | Blk 5 Lot 1 | ZZ Carlo Mendoza | zz.carlo@example.test · +63 917 000 0101 |
| **HH-4-12** "ZZ Test Household 4-12" | Blk 4 Lot 12 | ZZ Juan Dela Cruz | zz.juan@example.test · +63 917 000 0412 |
| **HH-9-3** "ZZ Test Household 9-3" | Blk 9 Lot 3 | ZZ Empty Lot | — (no entries ever) |
| **HH-8-2** "ZZ Test Household 8-2" | Blk 8 Lot 2 | ZZ Late Addition | — (exactly one seeded entry; **no Live case writes about it**, E4) |
| **HH-8-3** "ZZ Test Household 8-3" (v1.1 review) | Blk 8 Lot 3 | ZZ New Addition | — (not in the directory until A3 adds it) |
| **HH-6-4** / **HH-6-5** (v1.1 review) | Blk 6 Lot 4 / Blk 6 Lot 5 | ZZ Late Four / ZZ Late Five | — (added after the December run; billed in A18, skipped in A37) |
| **HH-7-1** "ZZ Test Household 7-1" (v1.1) | Blk 7 Lot 1 | ZZ Seven One | — (deactivated and reactivated in A5, A7) |
| **HH-2-7** "ZZ Test Household 2-7" (v1.1) | Blk 2 Lot 7 | ZZ Two Seven | zz.twoseven@example.test (invited, linked, member removed in A8–A12) |

| Account | Who |
|---|---|
| S-TREAS | ZZ Carmela Cruz, `treasurer` (shown "Carmela Cruz (Treasurer)" in Gherkin) |
| S-TREAS-2 | ZZ Second Treasurer, `treasurer` |
| S-ADMIN | ZZ Paolo Aquino, `admin` ("Paolo Aquino (Admin office)") |
| S-BOARD | ZZ Board D1, `board` |
| S-GUARD | ZZ Guard G1, `guard` |
| U-CARLO | ZZ Carlo Mendoza, homeowner, member of HH-5-1 |
| U-MARIA | ZZ Maria Santos, homeowner, member of another lot |
| S-EXTREAS | ZZ Removed Treasurer: role removed, ID token still valid (L-004) |
| S-CLAIMONLY | Claim `treasurer` hand-set with no `staff/{uid}` document |
| S-EXADMIN (v1.1) | ZZ Former Admin, `admin`: makes 6 entries on Dec 3, 2026, then the role is removed by `setRole` (G-8) |
| S-NEVER (v1.1) | ZZ Quiet Admin, `admin`, has never made an entry (G-8 boundary) |
| S-ANNONLY (v1.2) | ZZ Announcer Only, `admin`, makes no entry before T8 posts an announcement |
| S-GONE (v1.2) | ZZ Gone Admin, `admin`, no `auditActors` document; role removed mid-case in M11 |

| Log set | Contents |
|---|---|
| **LOG-2300** | 2,300 seeded entries across Oct–Dec 2026 and every type; 14 about HH-5-1; 6 by S-ADMIN on Dec 3, 2026; none about HH-9-3. **(v1.1)** Exactly 1 about HH-8-2; exactly 3 of type Settings; no Roles entry by S-ADMIN; no Announcements entry (until LOG-ANN is added). **(v1.1 review)** Of the 14 HH-5-1 entries, 4 are Households entries by S-ADMIN, 2 of them on Dec 3, 2026 (E10, E17, E18; HH-5-1 is never renumbered). Cases that count across this set carry **Lane: exclusive** |
| **LOG-ANN** (v1.1) | One seeded `announcement.posted`, `announcement.edited` and `announcement.deleted` by S-ADMIN, Dec 3, 2026 (S3 entry) |
| **LOG-EDGE** | Entries at Nov 30, 2026 23:58 Manila, Dec 1, 2026 00:00:00 Manila, Dec 31, 2026 23:59:59 Manila, Jan 1, 2027 00:00:00 Manila; three entries with the same `at` to the millisecond placed across the 50th / 51st position |
| **LOG-UNKNOWN** | One entry with code `fund.closed` (not known to this screen version) between two known entries |
| ~~**LOG-OLDSHAPE**~~ | ~~Entries in a pre-helper shape~~. **Retired in v1.1 (G-12):** no old-shape entries will exist; the helper ships in S1 with `setRole`, and staging is reset before S2 |

Fixture names carry the ZZ prefix and are invented; the mobile numbers are in the reserved test range used across TC-03 and TC-04. "Today" is built from local Manila today; listed dates show the arithmetic, reproduced with a controllable server clock.

### Round-trip register

Functions write → staff read. One row per entry field.

| # | Field | Written where, by whom | Read back where, by whom | Cases |
|---|---|---|---|---|
| 1 | `action` (code) | Each function, through the helper | The sentence built for the code; unknown code shown as "{actor} made a change ({code})" (treasurer, board, admin office) | A-block, J1 |
| 2 | `type` (filter group) | Helper, from the code; **(v1.1, G-7)** fixed per code in REQ-006 r5's sentence table | Type filter (All, Payments, Billing, Households, Invitations, Roles, Settings, Privacy, **Announcements**) | E5, E6, M5, R6 |
| 3 | `targetType`, `targetId` | Helper | **Deliberately not shown** in R1 (kept for later per-record panels, Option B). Data check only | S3 |
| 4 | `actorUid` | Helper, from the caller | Person filter | E8, E9 |
| 5 | `actorName`, `actorRole` (staff and developer; copied at write time) | Helper | Sentence "Carmela Cruz (Treasurer) …", "Developer {name} …" | A1, J4, J5 |
| 6 | `actorName` null, `actorRole` homeowner | Helper, for homeowner actions | Sentence starts with the lot: "Blk 5 Lot 1 submitted …" | A20, H2 |
| 7 | `householdId` | Helper | Lot filter; "{lot} · {n} entries" | E1, E2 |
| 8 | `lotLabel` | Helper, copied at write time | The lot in the sentence; **(v1.1, G-13)** a relotted household's older entries keep their own label under the current-label filter | A-block, J6 |
| 9 | `before`, `after` (non-personal only) | Helper allow-list | Sentence "from ₱1,800.00 to ₱2,000.00"; **(v1.1, G-4)** payee name and account label "from "{old}" to "{new}""; relot "of {old lot} to {new lot}"; **(v1.1, G-2, G-5)** household field edits and payment instructions name the field only | A13, A14, A15, A26, A29, H3, H6, H8 |
| 10 | `amountCentavos` | Helper | "₱1,800.00" in the sentence | A17, R2 |
| 11 | `count` | Helper (bulk) | "{N} bills", "imported {n} households" | A4, A17, B12, B13 |
| 12 | `refLast4` | Payment functions | "(ref ending 9554)" | A20, H4 |
| 13 | `requestRef` | `setRole`, publish script | "(board request {ref})" | A1 |
| 14 | `at` (server time) | Helper | "Dec 3, 2026 · 9:14 AM" in Manila; date filters | G-block, V-block |
| 15 | **(v1.1, G-3)** invitation channel on `invite.created` (email / printed slip) | `createInvites`, print function, through the helper | Sentence "invited {lot} by email" or "printed an invite slip for {lot}" | A8, A9 |
| 16 | **(v1.1, G-8)** `auditActors/{uid}` `{name, role, lastAt}` | Audit helper, same transaction as each staff or developer entry; never for a homeowner action; kept when a role is removed | Person filter options (treasurer, board, admin office) | E9, T1–T8, S7 |
| 17 | **(v1.1, G-10)** `lots/{lotKey}` `{householdId}` (read only here; written by REQ-003 functions) | REQ-003 household functions | Lot suggestions and the typed-lot look-up (treasurer, board, admin office) | E11, U1–U6 |
| 18 | **(v1.2, r6, REQ-046 SR3-8)** `appliedRunIds`, `skippedRunIds` on `billing.lateBill` (bulk run ids only, never a note) | `billHousehold`, through the helper | `skippedRunIds` is read back as the sentence suffix " · 1 correction left out (would go below ₱0.00)" / " · {n} corrections left out …" (treasurer, board, admin office). `appliedRunIds` is **deliberately not shown** in the sentence (data check only; the applied lines have their own `bill.adjusted` entries) | A39, A40, H11 |
| 19 | **(v1.2, r6 MF-7, REQ-013 r8)** `settings.changed` for receipt settings: `receiptTitle` and `printNotBirNotice` with values; `hoaTin`, `hoaAddress` as field name only | `saveReceiptSettings` (S3), through the helper | Sentences "changed the receipt title from "{old}" to "{new}"", "turned the "not a BIR document" line on / off", "changed the HOA TIN", "changed the HOA address" (treasurer, board, admin office) | A41, A42, A43, H10 |
| 20 | **(v1.2, r6 Q11)** `role.set` with an old and a new role | `setRole` (developer script) | Sentence "Developer {name} changed {person} from {old role} to {new role} (board request {ref})" | A38 |

No read-back cell is empty.

### Which summary or empty text shows (enumeration, v1.1: G-6)

The page's text depends on whether a lot is picked, whether a date is set, and how many entries match. One row per combination.

| Lot picked? | Date set? | Matches | Text | Cases |
|---|---|---|---|---|
| No filter at all | — | 0 (empty log) | "No activity yet. Changes to money and records will appear here." | K1 |
| Yes | Yes | 0 | "No activity for {lot} in this period." | K3 |
| Yes | No | 0 | "No activity for {lot} yet." | K7 |
| No (type and/or person) | Either | 0 | "No activity matches these filters." | K6, M9 |
| Yes | Either | 1 | "{lot} · 1 entry" | E4 |
| Yes | Either | n > 1 | "{lot} · {n} entries" | E2 |
| No (type, person or date) | Either | 1 | "1 entry" | E16 |
| No (type, person or date) | Either | n > 1 | "{n} entries" | E15 |
| No filter at all | — | n > 0 | Not stated by r5 (whether "{n} entries" shows for the whole log); not asserted | — |

### Write paths: who may write an entry (enumeration)

| Path | Expected |
|---|---|
| A callable, through the helper, inside the change's transaction | Allowed (the only path) (B1) |
| A callable writing `auditLog` directly, not through the helper | Not possible by construction; checked by code search in review (B6) |
| **(v1.1 review)** A developer script (Admin SDK: publish-privacy, go-live, `setRole`) | Only through the helper, in the script's own batch with the change and the `auditActors` upsert (B6, B9); a refusal leaves the change unmade (B10) |
| **(v1.1 review)** A batched job (billing run, household import, opening balances) | Only in the final step that marks the job complete, once (B11–B14) |
| The helper given an unknown code | Refused, and the whole transaction fails (B3) |
| The helper given a known code with an unlisted field (e.g. `ownerName`, `contactMobile` value, `reason`) | Refused, transaction fails (B4) |
| Client create / update / delete, any role including treasurer | Refused (C-block) |
| A trigger | **(v1.1)** None in S1 or S2 (B7). From S3, only REQ-016's announcement trigger, under REQ-006's unavoidable-trigger rule: entry id = event id, retry on, nightly missing-entry check (M7). **(v1.2, r6 Q15, MF-9)** The one exception to "same transaction as the change": the trigger runs the helper in **its own** transaction, which creates the entry, upserts `auditActors` (T8) and, for a post, writes the `annpost_` notices; actor from `staff/{uid}`, else `auditActors/{uid}`, else "Former staff member" (M10, M11); the entry's `at` is the change's time, not the trigger's (M12) |
| **(v1.1, G-8)** `auditActors/{uid}` upsert by the helper, in the entry's transaction | Allowed (T1); never for a homeowner action (T2); rolled back with a failed change (S7) |
| **(v1.1, G-8)** Client create / update / delete of `auditActors`, any role | Refused (C7) |

---

## Test plan

### 1. Smoke

New staff page. **Smoke additions for QE:**

1. **"Activity log"** appears in the treasurer's and admin office's staff menu after Settings and opens with its heading, sub-heading and a first page of entries (or the empty-log line); no page error.
2. **(v1.1, G-1)** The board's menu shows Dashboard, Collections, Activity log (Announcements between Collections and Activity log from S3), and the Activity log opens with "View only. Board members can't change records."
3. Smoke's **homeowner and guard menus** must not show "Activity log" (add to the existing SMK-owner-nav and SMK-guard-nav assertions).
4. **(v1.1, G-15)** The staff dashboard shows **no** "Recent activity" card in R1 (add to SMK-admin-nav).

### 2. Acceptance

| REQ-006 scenario | Cases |
|---|---|
| An approval is recorded with person and time | A21, G1 |
| A change and its entry are saved together | B1, B2 |
| No one can edit or delete the log | C1–C6, Q9 |
| Filter by lot to settle a dispute | E1, E2 |
| Filter by type and date | E5, G4 |
| A long log loads in pages | F1, F2, F3 |
| Nothing matches the filters | K3 (with dates), K7 (lot only; the approved scenario should be re-tagged `@r5-changed`, NG-1 housekeeping) |
| The log does not show homeowners' personal data | H1, H4, S1 |
| A homeowner cannot read the log | D5, P4 |
| A board member reads but cannot change anything | D2, Q9, R4 |
| Times show in Manila time | G1, G2 |
| Filter by person for an audit | E8 |
| A homeowner's own action names the lot, not the person | A20, H2 |
| A contact change does not copy the number into the log | A6, H3 |
| An entry the screen doesn't recognise still shows | J1, J2 |
| The log fails to load | K4, K5 |
| **(r5)** The board opens the log from its menu (G-1) | P2 |
| **(r5)** Every R1 code has its own sentence (G-2), outline rows reactivated, invite replaced, invite cancelled, owner name | A7, A10, A28, A25; sweep A34 |
| **(r5)** A relotted household (G-2, G-13) | A26, J6, J10 |
| **(r5)** Printing slips writes one entry per household (G-3) | A9, A35 |
| **(r5)** A payee change shows the values; an instructions change shows the field only (G-4, G-5) | A14, A29, S5, H8 |
| **(r5)** Counts and empty results read correctly (G-6), five rows | E4, E15, K3, K7, K6 |
| **(r5)** A former staff member can still be picked for an audit (G-8) | T3, E9 |
| **(r5)** Any combination of filters works (G-9) | E10, E17, E18 |
| **(r5)** The board gets lot suggestions without seeing the directory (G-10) | U1, U2, U6 |
| **(r5)** Date range rules (G-11) | E12, E14, V1, V2, V3 |
| **(r5)** Filters last for the visit, not a reload (G-14) | W1, P6, W3 |
| **(r5)** The list does not change by itself (G-16) | W6, W7, W8, W9 |
| **(r5)** Announcements type and its three sentences (TC-16 G-7; REQ-006 rule text, no Gherkin) | R6, M2–M6 |
| **(r6)** The admin office reads every entry; a guard is refused (Q1) | D3 (every type), D4 (guard), D15 (removed admin, token still valid) |
| **(r6)** An announcement entry is a plain sentence (Q15) | M2, M4, M8 |
| **(r6)** Someone who has only posted announcements can be picked in the Person filter (Q15) | T8 |
| **(r6)** An announcement event delivered twice writes one entry (Q15) | M7 |
| **(r6)** A notification opens the log with its type filter, which a reload clears (Q6, NG-3) | P8, P11, W3, P6; TC-11-E11 (route) |
| **(r6)** A role change from one role to another (Q11) | A38 |
| **(r6)** A late bill that left out a correction says so (REQ-046 SR3-8) | A39 (sentence), A40 (plural), H11 (ids only, no note) |
| **(r6 rule text, no Gherkin)** Receipt settings sentences and allow-list (MF-7); `billing.bulkAdjusted` target type `bill`; trigger actor fallback and event time (MF-9) | A41–A43, H10, B5, M10–M12 |

No acceptance criterion is without a case.

### 3. Regression

- **Every S1 function changes how it writes audit entries** (Sol Arch "Fit to S1"): `role.set` gains `actorName` and `requestRef`; REQ-003's contact edits drop the old and new numbers; all move onto the helper. Re-run TC-02-H3 (grant entry), TC-03's audit cases (add, edit, deactivate, reactivate, relot, import), TC-04-K6 and TC-04-S8 (invite and member entries). **Their expected entry shape changes**: QE should update those cases' assertions to the helper's fields, not run them unchanged.
- **(v1.1 review) Indexes can only be proved on staging.** The emulator ignores composite indexes, so a missing index shows up only on `hoa-portal-staging` (E21) or in the builder check (E20). Re-run E19–E21 whenever the filter builder or `firestore.indexes.json` changes.
- **(v1.1 review) Developer scripts and batched jobs write entries too.** `privacy.published` and `billing.goLive` come from Admin SDK scripts, and the billing run, import and opening-balance load commit in batches. Re-run TC-05's publish cases and TC-08's run, resume and go-live cases with B9–B14.
- **The helper fails the whole transaction on a refused field.** A wrong allow-list breaks the function it belongs to (households, invites, roles, settings, billing). Every S1 and S2 callable's happy path is therefore a regression target: re-run each one's main write case once after the helper lands.
- **Rules change for `auditLog`**: read widens to the admin office (decision 2). TC-02's rules matrix has rows for treasurer (B29) and board (B32) reading `auditLog` but none for the admin office; add one (allowed). TC-02-B6 (homeowner refused), B17 (admin create refused), B39 (guard refused), B51 (claim without `staff` document refused) stay.
- **Staff dashboard "Recent activity" card**: **(v1.1, G-15)** not built in R1; it returns with story 25 (R2). The mock-up's free-text card (`index.html` line 734) must not survive into R1 (R5, smoke item 4).
- **(v1.1, G-12) The helper moves into S1** with `setRole`, not with this screen. S1's role, household and invite cases (TC-02-H3, TC-03 audit cases, TC-04-K6, S8) must assert the helper's shape from S1 onward; J8 checks no old-shape entry is left at S2 start.
- **(v1.1, G-8) New collection `auditActors`**, written by the helper in every entry's transaction. A bug there fails every audited change, like a wrong allow-list. TC-02's rules matrix needs rows for `auditActors` (read: treasurer, board, admin office; writes: nobody), D12, D13, C7.
- **(v1.1, G-10) `lots` becomes readable by the board** (REQ-003 r5). TC-03's rules cases for `lots` gain a board-read row (D10) and keep guard and homeowner refusals (D11). `lots` must stay free of names (U6).
- **(v1.1, REQ-007 r5 G-4, G-19)** One entry per changed setting field (S5); the board's QR alert opens this page filtered to Settings (P8): re-run TC-07's audit cases and TC-11's alert-target cases.
- **(v1.1, REQ-016, S3)** The announcement trigger is the first trigger writer; its entries must carry no title or message (M6) and a repeat delivery must not duplicate (M7). TC-16 owns the writer; this TC owns the sentence and the type.
- **Shared formatting** (`shared/domain/money.js`, `dates.js`): the log is another reader of peso and Manila-date formatting; a change there moves every screen.
- **Open defect DEF-001**: the phone layout of the log (filters collapsed behind "Filter").
- **(v1.2, r6) The read rule becomes a role list** (treasurer, board, admin), never a bare `isStaff()` (Q1). A guard holds a staff claim, so a careless rule would let it in: D4, D13 and new D15 (removed admin) are the guards. TC-02's rules matrix gains an admin-office read row (allowed) and keeps the guard row.
- **(v1.2, r6 MF-7) The helper's allow-list grows** for `saveReceiptSettings` (REQ-013 r8, S3). A missing entry refuses every receipt save, so TC-13's receipt-settings save cases are a regression target for any allow-list change (A41–A43, H10 here).
- **(v1.2, REQ-046 r3.1, REQ-008 r7.1)** `billing.lateBill` gains `appliedRunIds` / `skippedRunIds`; re-run TC-08's late-bill cases and TC-46's late-bill-after-bulk cases with A39, A40, H11.
- **(v1.2, Q6, MF-5) One route code, `activityLog`, with a type hand-over in memory.** The board's QR, void, correction and role-change notices all land here; re-run P8, P11 and W3 with TC-11's target cases and TC-07-P7.

**Existing specs and screens QE should re-run:** `smoke.spec.js` SMK-admin-nav, SMK-owner-nav, SMK-guard-nav; `navigation.spec.js` NAV-03 (one `aria-current`), NAV-06, NAV-07 / NAV-08 (DEF-001); TC-02 B6, B17, B29, B32, B39, B51 and H3; TC-03 audit cases and its `lots` rules cases; TC-04 K6, S8; **(v1.1)** TC-07's audit-entry cases (one per field, payee values, instructions field only, first QR upload); TC-11's QR-alert target cases; TC-08's `billing.*` audit cases including the go-live script; TC-16's audit cases (S3).

**Not affected:** homeowner and guard screens (beyond the menu check), statements, payments' own screens.

### Known failure patterns, checked

| Pattern | Applies? | Cases |
|---|---|---|
| Copy promises what the code doesn't do | Yes: "Entries can't be edited or deleted" (true for app users only; the developer's console is not covered); "{lot} · {n} entries" | C1–C6, E2, R3 |
| A value written for one role, never shown back | Yes: `targetType`/`targetId` (deliberately), `count`, `requestRef`, `refLast4` | Register rows 3, 11, 12, 13 |
| Status-gated rule checked for one transition only | Not status-gated; the write-path enumeration plays the same role | B-block, C-block |
| Same concept, different word on another screen | Yes: "Activity log" not "audit trail"; "Admin office"; lot, money and date formats | R1, R2 |
| Dates computed in UTC where the user means local | Yes: entry times and date-range filters at Manila midnight, month and year end; **(v1.1, G-11)** only-To ends at Manila end of day; "today" as the date maximum just after Manila midnight | G-block, V1, V2, V4 |
| A derived figure doesn't refresh after a related write | Yes: the "{n} entries" count after a new entry; a page opened before a new entry; **(v1.1, G-16)** the list deliberately doesn't refresh by itself, so the case proves each re-read trigger instead; Person list after a new actor | E3, F5, W6–W9, T1 |
| Zero and "not set" look the same | Yes: empty log vs empty filter; `amountCentavos` 0 vs null; **(v1.1)** "yet" vs "in this period"; QR set up (`before` null) vs replaced; start at ₱0.00 vs opening balances | K1, K3, K7, J7, A30, A31 |
| A write silently refused by security rules | Yes: every client write must fail explicitly | C-block |
| Double-tap / two devices create duplicates | Writers' concern (each writer's TC); here: one entry per change | S2 |
| Stale reference | Yes: an actor renamed or removed after writing; a lot relabelled; **(v1.1)** a former staff member in the Person list; a relotted lot's old label typed | J4, J5, J6, T3, T5, U4 |
| Backdrop click loses work or leaves stale state | Yes: the phone "Filter" panel | Q4 |
| A modal appearing mid-flow blocks the next action | Low: announcement pop-up over the log | P7 |
| Assumed SDK/network behaviour baked into a case | Yes: offline load | K5 |
| Data leaking across households or roles | Yes: personal data in a permanent log; homeowner and guard reads; **(v1.1)** homeowner names in `auditActors`; owner names via the board's `lots` reads; announcement text in entries; a lot or person in the page address; filters carried to the next staff member on a shared computer | H-block, D-block, T2, U6, M6, W3, W5 |
### Scenario list by mandatory type

- **Negative**: client writes by every role (log and `auditActors`); reads by homeowner, guard, removed treasurer, claim without staff document, signed-out; helper given unknown codes and unlisted fields (instruction text, announcement text); From after To; a date after today; a typed lot not in the directory; a relotted lot's old label. B3, B4, C-block, D5–D13, E12, V3, U2, U4.
- **Boundary**: 0, 1, 50, 51, 100 and 2,300 entries; equal timestamps across a page edge; Manila midnight, month end, year end; single-day range; lot with zero entries (with and without dates); "1 entry" with and without a lot; ₱0.00 amounts; only From / only To; today as the maximum just after Manila midnight; slips for 1 vs 20 households; a staff member who never wrote an entry; a type with no entries yet (Announcements in S2). F-block, G-block, K1, K3, K7, E4, E15, E16, J7, E14, V1, V2, V4, A9, A35, T6, M9.
- **Usability**: one sentence per entry at 375 px, filters behind a button, labelled selects and dates, debounced lot search, "Show older entries" keeps focus, loading skeleton, errors keep filters, contrast; **(v1.1)** date and lot messages tied to their field and announced, suggestion list as an accessible combobox with 24 px targets, long Person list on a phone. Q-block (Q10–Q14 new).
- **Navigation**: menu item per role (board order from G-1), URL access for homeowner and guard, the board's QR alert into the log filtered to Settings, Back after filtering, filters kept across pages and cleared on reload, no filter in the address, aria-current. P-block, W1–W5.

---

## Layer legend (QE)

QE filled in each live case's **Layer** at triage on 2026-12-07, against this v1.1 (owner-approved 2026-12-07, REQ-006 r5). Apart from the `Provisional — design` tag added to B6, E19, E20, E21, H4 and J8 (QE triage, finding 1), nothing else in a case was changed; the retired J3 and M1 keep `TBD — QE` and get no layer. The layer meanings, the reasons, the Unit list for Dev, the locator contract, the spec list, the automation order and the findings are in **QE triage** at the end. Rows, with each case's status (Planned, Blocked, part held or provisional), go into [COVERAGE-MAP.md](COVERAGE-MAP.md) under "TC-06 Activity log (REQ-006)".

---

## A. One sentence per action code

Each case: the entry is created as tagged, then the treasurer opens the Activity log. **Expected** is the sentence; date and time are checked in block G. **Don't assert** for every A case: position on the page beyond "newest first" where stated.

**(v1.1, G-2)** REQ-006 r5's "Sentence and type for every R1 code" is the copy of record and wins where it differs from the older "What is logged in R1" table. Every A case's sentence comes from it; no R1 code may fall back to "made a change ({code})" (sweep A34).

#### TC-06-A1: A role grant reads "Developer {name} made {staff} Treasurer (board request {ref})"
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer reads; developer script writes. **Tags:** Live entry (`setRole`) · Provisional — design
- **Setup:** Run `setRole` granting S-TREAS-2 `treasurer`, request ref REF-TEST-001.
- **Expected:** "Developer {developer name} made ZZ Second Treasurer Treasurer (board request REF-TEST-001)".
- **Don't assert:** developer name value.

#### TC-06-A2: A role removal reads "…removed the Treasurer role from {staff}"
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer reads. **Tags:** Live entry (`setRole`)
- **Expected:** "Developer {name} removed the Treasurer role from ZZ Second Treasurer".
- **Don't assert:** —

#### TC-06-A3: Adding a household reads "{staff} added Blk 8 Lot 3"
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Admin office writes; Treasurer reads. **Tags:** Live entry (`createHousehold`) · (v1.1 review Q1: lot moved from Blk 8 Lot 2, which E4 needs at exactly one entry)
- **Action:** S-ADMIN adds HH-8-3 (Blk 8 Lot 3, not yet in the directory).
- **Expected:** "ZZ Paolo Aquino (Admin office) added Blk 8 Lot 3".
- **Don't assert:** —

#### TC-06-A4: Importing households reads "{staff} imported {n} households"
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Admin office writes. **Tags:** Live entry (`commitHouseholdImport`)
- **Setup:** Import a 3-row fixture file.
- **Expected:** "ZZ Paolo Aquino (Admin office) imported 3 households".
- **Don't assert:** —

#### TC-06-A5: Deactivating reads "{staff} deactivated Blk 7 Lot 1"
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Admin office writes. **Tags:** Live entry
- **Expected:** "ZZ Paolo Aquino (Admin office) deactivated Blk 7 Lot 1".
- **Don't assert:** —

#### TC-06-A6: A contact mobile edit reads "{staff} changed the contact mobile of Blk 4 Lot 12"
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Admin office writes; Board reads. **Tags:** Live entry (`updateHousehold`)
- **Action:** S-ADMIN changes HH-4-12's contact mobile from +63 917 000 0412 to +63 917 000 0499.
- **Expected:** "ZZ Paolo Aquino (Admin office) changed the contact mobile of Blk 4 Lot 12". (The absence of the numbers is H3.)
- **Don't assert:** —

#### TC-06-A7: Reactivating reads "{staff} reactivated Blk 7 Lot 1"
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Admin office writes; Treasurer reads. **Tags:** Live entry · (v1.1: G-2; narrowed to one code, relot moved to A26 and owner name to A25)
- **Action:** S-ADMIN reactivates HH-7-1 (deactivated in A5).
- **Expected:** "ZZ Paolo Aquino (Admin office) reactivated Blk 7 Lot 1"; not "made a change".
- **Don't assert:** —

#### TC-06-A8: An emailed invitation reads "{staff} invited Blk 2 Lot 7 by email"
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Admin office writes. **Tags:** Live entry (`createInvites`, email channel; REQ-004 Step 2) · (v1.1: G-2, G-3, "by email" added)
- **Expected:** "ZZ Paolo Aquino (Admin office) invited Blk 2 Lot 7 by email".
- **Don't assert:** —

#### TC-06-A9: Printing slips for 20 households writes 20 entries, each "{staff} printed an invite slip for {lot}"
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Admin office writes; Board reads. **Tags:** Live entry · (v1.1: G-3; was "printed 20 invite slips", the bulk example is withdrawn; P3 → P2 because the lot filter depends on it)
- **Action:** S-ADMIN prints slips for 20 fixture households, HH-2-7 among them.
- **Expected:** Exactly 20 new `invite.created` entries, each reading "ZZ Paolo Aquino (Admin office) printed an invite slip for {lot}" with its own lot; one of them "… for Blk 2 Lot 7". No entry reads "printed 20 invite slips".
- **Don't assert:** the order of the 20 entries among themselves.

#### TC-06-A10: Resending reads "{staff} replaced the invitation for Blk 2 Lot 7"
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Admin office writes. **Tags:** Live entry · (v1.1: G-2; narrowed to `invite.replaced`, cancelled moved to A28)
- **Action:** Resend HH-2-7's invitation (the old one is replaced).
- **Expected:** An entry "ZZ Paolo Aquino (Admin office) replaced the invitation for Blk 2 Lot 7"; not "made a change".
- **Don't assert:** whether the new invitation's own `invite.created` entry appears beside it (TC-04 owns how many entries a resend writes).

#### TC-06-A11: Removing a person reads "{staff} removed a person from Blk 2 Lot 7"
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Admin office writes. **Tags:** Live entry (`removeMember`)
- **Expected:** "ZZ Paolo Aquino (Admin office) removed a person from Blk 2 Lot 7"; the removed person's name is not in the sentence.
- **Don't assert:** —

#### TC-06-A12: A person linking reads "A person linked their account to Blk 2 Lot 7"
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner redeems; Treasurer reads. **Tags:** Live entry (`redeemInvite`)
- **Expected:** "A person linked their account to Blk 2 Lot 7"; no name, no email.
- **Don't assert:** —

#### TC-06-A13: A dues change reads "{staff} changed monthly dues from ₱1,800.00 to ₱2,000.00"
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer writes; Board reads. **Tags:** Live entry (`saveDuesSettings`)
- **Expected:** "ZZ Carmela Cruz (Treasurer) changed monthly dues from ₱1,800.00 to ₱2,000.00".
- **Don't assert:** —

#### TC-06-A14: A payee name change reads "{staff} changed the payee name from "{old}" to "{new}""
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer writes; Board reads. **Tags:** Live entry (`saveDuesSettings`) · (v1.1: G-4, REQ-007 wins: values shown)
- **Action:** Change payee from "ZZ Greenfield Homes HOA" to "ZZ Greenfield Homes HOA Inc.".
- **Expected:** One entry: "ZZ Carmela Cruz (Treasurer) changed the payee name from "ZZ Greenfield Homes HOA" to "ZZ Greenfield Homes HOA Inc."".
- **Don't assert:** the quote character style (straight or curly), as long as both values are shown.

#### TC-06-A15: An account label change reads "{staff} changed the account label from "{old}" to "{new}""
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer writes. **Tags:** Live entry · (v1.1: G-4; narrowed to the account label, instructions moved to A29)
- **Action:** Change the account label from "ZZ GCash HOA" to "ZZ GCash HOA Main".
- **Expected:** "ZZ Carmela Cruz (Treasurer) changed the account label from "ZZ GCash HOA" to "ZZ GCash HOA Main"".
- **Don't assert:** quote style.

#### TC-06-A16: Replacing the QR code reads "{staff} replaced the payment QR code"
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer writes; Board reads. **Tags:** Live entry (`replacePaymentQr`)
- **Expected:** "ZZ Carmela Cruz (Treasurer) replaced the payment QR code".
- **Don't assert:** —

#### TC-06-A17: A billing run reads "{staff} generated December 2026 billing: {N} bills, {total}"
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer writes; Board reads. **Tags:** Live entry (billing worker, TC-08) · (v1.1 review: figures derived from the fixture)
- **Setup:** N = the number of active fixture households when the run starts; rate ₱1,800.00.
- **Expected:** "ZZ Carmela Cruz (Treasurer) generated December 2026 billing: {N} bills, {N × ₱1,800.00}", once per run. (The REQ's example is N = 623 → ₱1,121,400.00; use those numbers only if the fixture has exactly 623 active households.)
- **Don't assert:** a hard-coded 623 or ₱1,121,400.00.

#### TC-06-A18: A late bill reads "{staff} billed Blk 6 Lot 4 for December 2026"
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer writes. **Tags:** Live entry (`billHousehold`) · (v1.1 review: split from the skip, now A37; lot moved off Blk 8 Lot 2, Q1)
- **Action:** HH-6-4 is added after the December run; S-TREAS bills it.
- **Expected:** "ZZ Carmela Cruz (Treasurer) billed Blk 6 Lot 4 for December 2026".
- **Don't assert:** —

#### TC-06-A19: Loading opening balances reads "{staff} loaded opening balances for {M} households"
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer writes. **Tags:** Live entry (`commitOpeningBalances`) · (v1.1: G-2; narrowed to `billing.opening`, start-at-zero moved to A31; review: M derived from the fixture)
- **Setup:** M = the number of rows committed from the opening-balance fixture file.
- **Expected:** "ZZ Carmela Cruz (Treasurer) loaded opening balances for {M} households", type Billing (G-7).
- **Don't assert:** a hard-coded 610.

#### TC-06-A20: A homeowner's submission names the lot: "Blk 5 Lot 1 submitted ₱1,800.00 (ref ending 9554)"
**Priority** P1 · **Type** Integration · **Layer** Journey · **Writes** Yes
**Role:** Homeowner (U-CARLO) writes; Treasurer reads. **Tags:** Live entry (REQ-010 submit function, S2)
- **Action:** U-CARLO submits ₱1,800.00 with reference "0012349554".
- **Expected:** "Blk 5 Lot 1 submitted ₱1,800.00 (ref ending 9554)".
- **Don't assert:** —

#### TC-06-A21: An approval reads "Carmela Cruz (Treasurer) approved ₱1,800.00 from Blk 5 Lot 1 (OR-00093)"
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Board reads. **Tags:** Seeded entry until REQ-012 (S3) ships; then Live
- **Expected:** "ZZ Carmela Cruz (Treasurer) approved ₱1,800.00 from Blk 5 Lot 1 (OR-00093)" as the newest entry.
- **Don't assert:** OR number value (Live).

#### TC-06-A22: A rejection reads "{staff} rejected ₱1,800.00 from Blk 5 Lot 1 (ref ending 9554)", without its reason
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer reads. **Tags:** S3 entry (REQ-012) · (v1.1: G-2; sentence now fixed, void moved to A36)
- **Expected:** "ZZ Carmela Cruz (Treasurer) rejected ₱1,800.00 from Blk 5 Lot 1 (ref ending 9554)"; no reason text in the sentence (the data half is H5).
- **Don't assert:** —

#### TC-06-A23: A privacy notice publish names the version and its kind
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Board reads. **Tags:** Live entry (REQ-005 script, TC-05-H8) · (v1.1: G-2; a minor correction now says so)
- **Expected:** A material version: "Developer {name} published privacy notice version 2 (material change)". A minor correction: "Developer {name} published privacy notice version 1.1 (minor correction)".
- **Don't assert:** developer name value.

#### TC-06-A24: A single bill correction reads "{staff} corrected the December 2026 bill of Blk 5 Lot 1 by −₱200.00"
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer reads. **Tags:** Seeded entry until REQ-046's `adjustBill` ships (S2), then Live · ~~REQ-046 is a draft~~ **v1.2: REQ-046 approved (2026-12-07; r3.1 2026-12-13)** · (v1.1: G-2; the sentence is now in the copy of record, so it is asserted)
- **Expected:** A seeded `bill.adjusted` entry (−20000 centavos) reads "ZZ Carmela Cruz (Treasurer) corrected the December 2026 bill of Blk 5 Lot 1 by −₱200.00", type Billing.
- **Expected (v1.2, QE finding 3):** the minus is the true minus "−" (U+2212), as REQ-046's Gherkin writes it.
- **Don't assert:** that a positive correction shows "+". (A cancel is logged as a `bill.adjusted` correction too; REQ-006 r6 has no separate cancel sentence.)

### A (continued). Codes added or completed in r5 (v1.1: r5, G-2, G-3, G-4, G-5)

#### TC-06-A25: An owner-name edit reads "{staff} changed the owner name of Blk 4 Lot 12"
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Admin office writes; Treasurer reads. **Tags:** Live entry (`updateHousehold`) · v1.1: G-2 (outline row "household.updated")
- **Action:** S-ADMIN changes HH-4-12's owner from "ZZ Juan Dela Cruz" to "ZZ Juana Dela Cruz".
- **Expected:** "ZZ Paolo Aquino (Admin office) changed the owner name of Blk 4 Lot 12". (Neither name in the entry is H6.)
- **Don't assert:** —

#### TC-06-A26: A relot reads "{staff} changed the lot number of Blk 4 Lot 12 to Blk 4 Lot 12-A"
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Admin office writes; Board reads. **Tags:** Live entry (REQ-003 relot) · v1.1: G-2, G-13
- **Action:** S-ADMIN renumbers HH-4-12 to Blk 4 Lot 12-A.
- **Expected:** "ZZ Paolo Aquino (Admin office) changed the lot number of Blk 4 Lot 12 to Blk 4 Lot 12-A"; both labels are allowed in `before`/`after` (lot labels are not personal data).
- **Don't assert:** which label the entry's own `lotLabel` holds (filtering is J6, J10).

#### TC-06-A27: Contact email and phase edits name the field label only
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Admin office writes. **Tags:** Live entry · v1.1: G-2 (field labels "contact email", "phase")
- **Action:** Change HH-4-12's contact email to zz.juan2@example.test; change its phase.
- **Expected:** "ZZ Paolo Aquino (Admin office) changed the contact email of Blk 4 Lot 12" and "… changed the phase of Blk 4 Lot 12"; never the raw field key (`contactEmail`) and never the email.
- **Don't assert:** whether the phase value is shown (phase is not personal, but the table gives the field label only).

#### TC-06-A28: Cancelling an invitation reads "{staff} cancelled the invitation for Blk 2 Lot 7"
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Admin office writes. **Tags:** Live entry (REQ-004 "Withdraw invitation") · v1.1: G-2 (split from A10)
- **Action:** S-ADMIN withdraws HH-2-7's unused invitation.
- **Expected:** "ZZ Paolo Aquino (Admin office) cancelled the invitation for Blk 2 Lot 7".
- **Don't assert:** —

#### TC-06-A29: A payment instructions change reads "{staff} changed the payment instructions", with no instruction text
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer writes; Board reads. **Tags:** Live entry (`saveDuesSettings`) · v1.1: G-5
- **Action:** Change the instructions to "ZZ Send to GCash 0917 000 9999 and text ZZ Rosa." (personal-looking text on purpose).
- **Expected:** "ZZ Carmela Cruz (Treasurer) changed the payment instructions" and nothing after it; no fragment of the old or new text on the page. (The stored entry is H8.)
- **Don't assert:** —

#### TC-06-A30: A first QR upload reads "{staff} set up the payment QR code"
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer writes; Board reads. **Tags:** Live entry (`replacePaymentQr` with no QR yet) · v1.1: G-2, REQ-007 G-1
- **Setup:** `config/payment` has no QR.
- **Expected:** "ZZ Carmela Cruz (Treasurer) set up the payment QR code" (`before` null); not "replaced". A second upload then reads "replaced the payment QR code" (A16).
- **Don't assert:** —

#### TC-06-A31: Starting at zero reads "{staff} started every household at ₱0.00 before December 2026"
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer writes. **Tags:** Live entry (`startAtZero`) · v1.1: G-2, G-7
- **Setup:** First period December 2026; opening balances not loaded.
- **Expected:** "ZZ Carmela Cruz (Treasurer) started every household at ₱0.00 before December 2026", type Billing; not "loaded opening balances".
- **Don't assert:** —

#### TC-06-A32: Switching billing on reads "Developer {name} switched billing on for this portal"
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Developer script writes; Board reads. **Tags:** Live entry (REQ-008 go-live script, on the test project only; never production) · v1.1: G-2, G-7
- **Expected:** "Developer {name} switched billing on for this portal", type Billing.
- **Don't assert:** developer name value.

#### TC-06-A33: A bulk bill correction reads "{staff} corrected 12 December 2026 bills by −₱200.00 each"
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer reads. **Tags:** Seeded entry (`billing.bulkAdjusted`) until REQ-046's bulk worker ships (S2), then Live · ~~REQ-046 draft~~ v1.2: REQ-046 approved; r6 puts the code in the allow-list with target type `bill` (B5) · v1.1: G-2
- **Expected:** "ZZ Carmela Cruz (Treasurer) corrected 12 December 2026 bills by −₱200.00 each", type Billing; one entry, not twelve.
- **Expected (v1.2, QE finding 3):** true minus "−".
- **Don't assert:** — (v1.2: REQ-046 NG-18 settles the count as the actual number corrected; TC-46 owns that.)

#### TC-06-A34: No R1 code falls back to "made a change"
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Treasurer reads. **Tags:** Seeded entry, one per code in REQ-006 r5's sentence table (30 codes including the three announcement codes, both `role.set` forms, both `invite.created` channels, both `settings.qrReplaced` forms, every `settings.changed` field, both privacy kinds) · v1.1: G-2 · **v1.2 (r6), changed:** the seed adds the third `role.set` form ("changed … from … to …"), the five receipt `settings.changed` forms (title, BIR line on, BIR line off, TIN, address) and `billing.lateBill` with one and with two `skippedRunIds`. **Layer** stays as triaged
- **Expected:** Every entry reads its table sentence; none contains "made a change"; none shows "undefined", "null", an empty `{…}` placeholder or a raw code.
- **Don't assert:** wording already asserted by the single-code A cases (this is the sweep).

#### TC-06-A35: Printing a slip for one household writes exactly one entry
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Admin office writes. **Tags:** Live entry · v1.1: G-3
- **Action:** Print a slip for HH-2-7 only.
- **Expected:** Exactly one new entry, "ZZ Paolo Aquino (Admin office) printed an invite slip for Blk 2 Lot 7".
- **Don't assert:** —

#### TC-06-A36: A void reads "{staff} voided OR-00093 (₱1,800.00, Blk 5 Lot 1)"
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Board reads. **Tags:** S3 entry (REQ-014) · v1.1: G-2 (split from A22; sentence now fixed)
- **Expected:** "ZZ Carmela Cruz (Treasurer) voided OR-00093 (₱1,800.00, Blk 5 Lot 1)"; no reason text.
- **Don't assert:** OR number value once Live.

#### TC-06-A37: A skipped late bill reads "{staff} chose not to bill Blk 6 Lot 5 for December 2026"
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer writes. **Tags:** Live entry (`skipLateBill`) · v1.1 review (split from A18)
- **Action:** HH-6-5 is added after the December run; S-TREAS chooses not to bill it.
- **Expected:** "ZZ Carmela Cruz (Treasurer) chose not to bill Blk 6 Lot 5 for December 2026".
- **Don't assert:** —

### A (continued). Codes and forms added in r6 (v1.2)

#### TC-06-A38: A role change reads "Developer {name} changed {staff} from Admin office to Board (board request {ref})"
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Developer script writes; Board reads. **Tags:** v1.2 new · Live entry (`setRole`) · r6 scenario "A role change from one role to another" (Q11)
- **Setup:** S-ADMIN holds `admin`.
- **Action:** Run `setRole` changing S-ADMIN to `board`, board request "BR-2026-015".
- **Expected:** One entry: "Developer {developer name} changed ZZ Paolo Aquino from Admin office to Board (board request BR-2026-015)", type Roles; role names as REQ-002 r5 ("Treasurer", "Admin office", "Board", "Guard"), never the raw `admin` / `board`.
- **Don't assert:** developer name value; the board notice (TC-11, TC-02).

#### TC-06-A39: A late bill that left out one correction says "· 1 correction left out (would go below ₱0.00)"
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer writes; Board reads. **Tags:** v1.2 new · Live entry (`billHousehold`, S2, REQ-008 r7.1) · r6 scenario "A late bill that left out a correction says so" (REQ-046 SR3-8)
- **Setup:** December 2026 billed at ₱2,000.00 and bulk-corrected twice; HH-6-4 added after the run; one of the two runs would take HH-6-4's bill below ₱0.00.
- **Action:** S-TREAS bills HH-6-4 for December 2026.
- **Expected:** "ZZ Carmela Cruz (Treasurer) billed Blk 6 Lot 4 for December 2026 · 1 correction left out (would go below ₱0.00)".
- **Don't assert:** which run is left out (TC-08, TC-46 own the rule); the `bill.adjusted` entry of the applied run (A24's sentence).
- **Note:** uses HH-6-4 in place of A18 when both run in one dataset; run A18 on a December with no bulk correction (no suffix).

#### TC-06-A40: Two corrections left out read in the plural, and none left out adds nothing
**Priority** P3 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer reads. **Tags:** v1.2 new · Seeded entries (`billing.lateBill` with 0 and with 2 `skippedRunIds`)
- **Expected:** With two: "… billed Blk 6 Lot 4 for December 2026 · 2 corrections left out (would go below ₱0.00)". With an empty `skippedRunIds` (or `appliedRunIds` only): the plain A18 sentence, with no "·" suffix.
- **Don't assert:** —

#### TC-06-A41: A receipt title change reads "{staff} changed the receipt title from "{old}" to "{new}""
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer writes; Board reads. **Tags:** v1.2 new · **Keeper** (review PA-3, fix plan; TC-13-H38 to H40 retire to it) · S3 entry (REQ-013 r8 `saveReceiptSettings`); Seeded until S3 · r6 MF-7
- **Action:** S-TREAS changes the receipt title from "ZZ Official Receipt" to "ZZ Acknowledgement Receipt".
- **Expected:** "ZZ Carmela Cruz (Treasurer) changed the receipt title from "ZZ Official Receipt" to "ZZ Acknowledgement Receipt"", type Settings.
- **Don't assert:** the receipt card's own copy (TC-13).

#### TC-06-A42: Turning the "not a BIR document" line on and off reads as two different sentences
**Priority** P3 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer writes. **Tags:** v1.2 new · **Keeper** (review PA-3, fix plan; TC-13-H38 to H40 retire to it) · S3 entry (REQ-013 r8); Seeded until S3 · r6 MF-7
- **Expected:** On: "ZZ Carmela Cruz (Treasurer) turned the "not a BIR document" line on". Off: "… turned the "not a BIR document" line off". Neither reads "changed … from true to false".
- **Don't assert:** —

#### TC-06-A43: HOA TIN and HOA address changes name the field only
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer writes; Board reads. **Tags:** v1.2 new · **Keeper** (review PA-3, fix plan; TC-13-H38 to H40 retire to it) · S3 entry (REQ-013 r8); Seeded until S3 · r6 MF-7
- **Action:** Change the HOA TIN to "000-000-000-000" and the HOA address to "ZZ 1 Test Street, ZZ City".
- **Expected:** "ZZ Carmela Cruz (Treasurer) changed the HOA TIN" and "… changed the HOA address", each with nothing after it; neither value appears on the page. (The stored entry is H10.)
- **Don't assert:** —

## B. Saved together; the shared helper

**Failure injection (v1.1 review, B1, B2, S7, B10–B14, S8):** inject failures through a fake transaction or a stubbed collaborator at the helper or integration level. The shipped code must carry **no test-only switch** that can make it fail or refuse.

#### TC-06-B1: A change that fails part-way leaves no entry
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Fake transaction that fails after the audit write is staged (no switch in shipped code) · Provisional — design
- **Action:** Make `saveDuesSettings` fail after it has staged its `auditLog` write.
- **Expected:** `config/payment` unchanged and no `settings.changed` entry. (REQ-006's payment-approval example is re-run with REQ-012 in S3.)
- **Don't assert:** error message.

#### TC-06-B2: An entry the helper refuses stops the change it belongs to
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Admin office. **Tags:** Helper stubbed to refuse the code at the integration level (no switch in shipped code) · Provisional — design
- **Action:** `createHousehold` with the helper refusing `household.created`.
- **Expected:** No household created and no entry; the function returns an error.
- **Don't assert:** error text.

#### TC-06-B3: The helper refuses an unknown action code
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** none (helper unit). **Tags:** Provisional — design
- **Action:** Call the helper with `fund.closed`, an empty code and `PAYMENT.APPROVED`.
- **Expected:** Each refused; nothing returned for writing.
- **Don't assert:** error type.

#### TC-06-B4: The helper refuses a field not on its code's allow-list
**Priority** P1 · **Type** Security · **Layer** Unit · **Writes** No
**Role:** none (helper unit). **Tags:** Provisional — design
- **Action:** `household.updated` with `before.contactMobile: "+63 917 000 0412"`; `payment.rejected` with `reason`; `payment.submitted` with `actorName: "ZZ Carlo Mendoza"`; `payment.submitted` with a full reference number; **(v1.1, G-5)** `settings.changed` for the payment instructions with `before`/`after` holding instruction text; **(v1.1, G-2)** `household.updated` for the owner name with `before`/`after` holding a name; **(v1.1, S3)** `announcement.posted` with a `title` or `message` field; **(v1.2, r6)** `billing.lateBill` with a `note` (run note text) field; `settings.changed` for `hoaTin` or `hoaAddress` with a value in `before` / `after`.
- **Expected:** Each refused. (v1.2: rows added; **Layer** stays as triaged.)
- **Don't assert:** —

#### TC-06-B5: The helper accepts every code each S1 and S2 function writes, with its listed fields
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** none (helper unit). **Tags:** Provisional — design · (v1.1: G-2, G-3, G-7; code list and type check widened)
- **Action:** For each code in the write-path list (`role.set`, `household.created` / `updated` / `relotted` / `deactivated` / `reactivated`, `import.completed`, `invite.created` with its channel (email, slip), `invite.replaced`, `invite.cancelled`, `invite.redeemed`, `member.removed`, `settings.changed` (one field per call), `settings.qrReplaced` (with and without `before`), `billing.run`, `billing.lateBill`, `billing.skip`, `billing.opening`, `billing.startAtZero`, `billing.goLive`, `bill.adjusted`, `billing.bulkAdjusted`, `payment.submitted`, `privacy.published`), and **(v1.1 review)** the S3 codes `payment.approved`, `payment.rejected`, `payment.voided`, `announcement.posted` / `edited` / `deleted`, call the helper with the fields their writers send.
- **Expected:** Each accepted, with `targetType` and server `at` filled, and `type` equal to the group in REQ-006 r5's sentence table (for example `member.removed` and `invite.redeemed` → Invitations, `import.completed` → Households, `billing.opening` / `startAtZero` / `goLive` / `bill.adjusted` / `bulkAdjusted` → Billing, `announcement.*` → Announcements).
- **Expected (v1.2, r6):** also accepted: `billing.bulkAdjusted` with `targetType` `bill`; `billing.lateBill` with `appliedRunIds` and `skippedRunIds` (arrays of run ids); `settings.changed` with `receiptTitle` (values), `printNotBirNotice` (values) and `hoaTin` / `hoaAddress` (field name only), so a receipt save is never refused by the helper (MF-7); `role.set` with an old and a new role (Q11). **Layer** stays as triaged.
- **Don't assert:** field order.

#### TC-06-B6: No code in the repo writes `auditLog` or `auditActors` except through the helper
**Priority** P2 · **Type** Security · **Layer** Unit · **Writes** No
**Role:** Code review check. **Tags:** Provisional — design (QE triage, finding 1) · (v1.1 review, Sol Arch A3: search widened; `privacy.published` and `billing.goLive` come from Admin SDK scripts outside `functions/src`)
- **Action:** Search the **whole repository**, developer scripts included (publish-privacy, go-live, `setRole`), for writes to `auditLog` and `auditActors`.
- **Expected:** Only `functions/src/audit/audit.js` writes either collection; every script that records an entry imports and calls that helper.
- **Don't assert:** —

#### TC-06-B7: No S1 or S2 entry is written by a trigger; from S3 only the announcement trigger writes one
**Priority** P3 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Code review check. **Tags:** (v1.1: r5 adds REQ-016's trigger under the unavoidable-trigger rule; was "no R1 entry")
- **Expected:** No Firestore-triggered function writes `auditLog` in S2. In S3 the only one is REQ-016's `onDocumentWritten(announcements/{id})`, and it writes through the helper with the event id as the entry id (behaviour in M7). **(v1.2, r6 Q15)** It runs the helper in its own transaction (the one allowed exception to "same transaction as the change"); no other trigger calls the helper.
- **Don't assert:** —

#### TC-06-B8: An entry's time is the server's time
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** Yes
**Role:** Treasurer on a device with a wrong clock. **Tags:** —
- **Action:** Save a setting from a laptop set two days ahead.
- **Expected:** The entry shows today's Manila date and time.
- **Don't assert:** seconds.

#### TC-06-B9: A developer script writes its entry and the `auditActors` upsert in the same batch as its change
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Developer scripts (`privacy.published`, `billing.goLive`, `setRole`), on the test project only. **Tags:** v1.1 review, Sol Arch A3
- **Expected:** For each script, the change (notice pointer, `config/billing.goLive`, role), its entry and the developer's `auditActors` upsert are committed by one batch or transaction that calls the helper; no script writes the entry in a second step.
- **Don't assert:** the script's console output.

#### TC-06-B10: When the helper refuses a privacy publish, the notice pointer doesn't move
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Developer script, test project. **Tags:** Helper stubbed to refuse `privacy.published` · v1.1 review, Sol Arch A3
- **Action:** Run the publish script for a new version with the helper refusing the entry.
- **Expected:** The script reports failure; the current-notice pointer still names the previous version; no `privacy.published` entry and no `auditActors` change.
- **Don't assert:** the script's error text.

#### TC-06-B11: A billing run that fails part-way leaves no `billing.run` entry
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Fake worker failure after some batches · v1.1 review, Sol Arch A4 (the run writes in batches; only its final step is one transaction with the entry)
- **Action:** Start the December 2026 run; make it stop after some bill batches.
- **Expected:** `billingRuns/2026-12` is still `running`; some bills exist; **no** `billing.run` entry exists.
- **Don't assert:** how many bills were written.

#### TC-06-B12: Resuming the run writes exactly one `billing.run` entry, in the step that completes it
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Continues B11 · v1.1 review, Sol Arch A4
- **Action:** `continueBillingRun` to the end.
- **Expected:** Exactly one `billing.run` entry, with the run's final count and total; it is written in the same transaction that sets `billingRuns/2026-12` to `completed` (a fake failure of that transaction leaves neither).
- **Don't assert:** —

#### TC-06-B13: An import writes `import.completed` once, only when the import completes
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Admin office. **Tags:** Fake failure mid-rows, then a completed re-run · v1.1 review, Sol Arch A4 (rows commit in small transactions)
- **Expected:** After the part-way failure, no `import.completed` entry; after the import completes, exactly one, written with the step that marks the import run finished, its count equal to the households imported.
- **Don't assert:** row order.

#### TC-06-B14: Opening balances write `billing.opening` once, only when the load completes
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Fake failure mid-load, then completion · v1.1 review, Sol Arch A4
- **Expected:** After the part-way failure, no `billing.opening` entry; after completion, exactly one, written with the step that sets `config/billing.openingClosed`.
- **Don't assert:** —

## C. Nobody can change the log

#### TC-06-C1: The treasurer cannot create an entry from the browser
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct write. **Tags:** —
- **Action:** Create `auditLog/x` with a valid-looking entry.
- **Expected:** Refused explicitly; no document exists afterwards.
- **Don't assert:** —

#### TC-06-C2: The treasurer cannot update an entry
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct write. **Tags:** —
- **Action:** Change `amountCentavos` of an existing entry.
- **Expected:** Refused explicitly; entry re-read unchanged.
- **Don't assert:** —

#### TC-06-C3: The treasurer cannot delete an entry
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct write. **Tags:** —
- **Expected:** Refused explicitly; entry still exists.
- **Don't assert:** —

#### TC-06-C4: Board, admin office, guard and homeowner cannot create, update or delete an entry
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Board, Admin office, Guard, Homeowner (U-CARLO). **Tags:** —
- **Expected:** Every one of the 12 attempts refused explicitly; entries unchanged.
- **Don't assert:** —

#### TC-06-C5: A signed-out visitor cannot write or read the log
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Signed-out. **Tags:** —
- **Expected:** Create, update, delete, get and list all refused explicitly.
- **Don't assert:** —

#### TC-06-C6: A batch that hides an entry write among allowed writes is refused
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Action:** One batch: an allowed write (own `privacyAck`, TC-05) plus an `auditLog` create.
- **Expected:** The whole batch refused; neither write lands.
- **Don't assert:** —

#### TC-06-C7: No signed-in account can create, update or delete an `auditActors` document
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, Board, Admin office, Guard, Homeowner (U-CARLO). **Tags:** v1.1: G-8 · Sol Arch to confirm
- **Action:** Each role tries to create `auditActors/{own uid}` with `{name: "ZZ Fake Auditor", role: "treasurer"}`, update S-ADMIN's `name`, and delete S-EXADMIN's document.
- **Expected:** Every attempt refused explicitly; documents re-read unchanged; "ZZ Fake Auditor" never appears in the Person list.
- **Don't assert:** —

## D. Who can read the log

#### TC-06-D1: The treasurer can list the log
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Query on `at` desc, limit 50, allowed.
- **Don't assert:** —

#### TC-06-D2: The board can list the log
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Board. **Tags:** —
- **Expected:** Allowed.
- **Don't assert:** —

#### TC-06-D3: The admin office can list the log
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** **v1.2: unblocked (Q1, REQ-006 r6 decision 2).** Payment entries: working default "all" (REQ-006 r6), for the HOA board to confirm; built and tested that way
- **Expected:** Allowed, with no filter on entry type: a list returns entries of every type, Households and Payments included (r6 scenario "The admin office reads every entry").
- **Don't assert:** —

#### TC-06-D4: The guard cannot read the log
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Guard. **Tags:** —
- **Expected:** Get and list refused explicitly.
- **Don't assert:** —

#### TC-06-D5: A homeowner cannot read any entry, including one about her own lot
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Action:** List with `householdId == HH-5-1`; get one HH-5-1 entry.
- **Expected:** Both refused explicitly.
- **Don't assert:** —

#### TC-06-D6: A removed treasurer whose token is still valid cannot read the log
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** S-EXTREAS. **Tags:** L-004
- **Expected:** Refused explicitly on the next request.
- **Don't assert:** —

#### TC-06-D7: A hand-set claim without a staff document cannot read the log
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** S-CLAIMONLY. **Tags:** —
- **Expected:** Refused explicitly.
- **Don't assert:** —

#### TC-06-D8: A staff document whose role differs from the claim is refused
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Claim `treasurer`, `staff/{uid}.role` = `guard`. **Tags:** —
- **Expected:** Refused explicitly.
- **Don't assert:** —

#### TC-06-D9: A no-role, no-household account cannot read the log
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Not-linked account. **Tags:** —
- **Expected:** Refused explicitly.
- **Don't assert:** —

#### TC-06-D10: The board can read `lots`
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Board. **Tags:** v1.1: G-10, REQ-003 r5
- **Expected:** Get and list of `lots` allowed (the source of the board's lot suggestions); reading `households` and `householdContacts` stays refused for the board.
- **Don't assert:** —

#### TC-06-D11: The guard and a homeowner cannot read `lots`
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Guard; Homeowner (U-CARLO). **Tags:** v1.1: G-10, REQ-003 r5 (readers listed: treasurer, admin office, board)
- **Expected:** List of `lots` refused explicitly for both. (TC-03 owns the full `lots` matrix; this row guards the widening.)
- **Don't assert:** —

#### TC-06-D12: Treasurer, board and admin office can read `auditActors`
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer, Board, Admin office. **Tags:** v1.1: G-8 · Sol Arch to confirm
- **Expected:** List allowed for each.
- **Don't assert:** —

#### TC-06-D13: Homeowner, guard, removed treasurer and claim-only accounts cannot read `auditActors`
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** U-CARLO, S-GUARD, S-EXTREAS, S-CLAIMONLY, signed-out. **Tags:** v1.1: G-8 · L-004
- **Expected:** Each list refused explicitly.
- **Don't assert:** —

#### TC-06-D14: A staff document whose role differs from the claim cannot read `auditActors`
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Claim `treasurer`, `staff/{uid}.role` = `guard`. **Tags:** v1.1 review (as D8, for `auditActors`)
- **Expected:** List of `auditActors` refused explicitly.
- **Don't assert:** —

#### TC-06-D15: A removed admin office member whose token still carries the role cannot read the log
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** Yes
**Role:** S-EXADMIN (role removed by `setRole`; ID token still says `admin`, L-004). **Tags:** v1.2 new (r6 scenario "The admin office reads every entry; a guard is refused", Q1)
- **Setup:** S-EXADMIN signs in while still admin and keeps the token; `setRole` then removes the role (no refresh forced).
- **Action:** With the old token, list `auditLog`.
- **Expected:** Refused explicitly on the next request. **(v1.2 review, PB-18)** the `auditActors` half is D13's (S-EXTREAS) and is not repeated here. *(Sol Arch SA-16 suggests a rules-test layer; QE decides.)*
- **Don't assert:** when the app signs the person out (REQ-002 r5, TC-02).

## E. Filters

#### TC-06-E1: Filtering by lot shows only that lot's entries, newest first
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** No
**Role:** Board. **Tags:** Seeded entry (LOG-2300)
- **Action:** Lot "Blk 5 Lot 1".
- **Expected:** Exactly the 14 HH-5-1 entries, in descending time; no entry about another lot.
- **Don't assert:** —
- **Lane:** exclusive — asserts the 14 Blk 5 Lot 1 entries (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-E2: The lot filter summary reads "Blk 5 Lot 1 · 14 entries"
**Priority** P2 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Board. **Tags:** Seeded entry
- **Expected:** "Blk 5 Lot 1 · 14 entries".
- **Don't assert:** placement.
- **Lane:** exclusive — asserts "Blk 5 Lot 1 · 14 entries" (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-E3: The entry count includes a new entry after reapplying the filter
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Live entry
- **Action:** With Blk 5 Lot 1 filtered, U-CARLO submits a payment; reapply the filter (or reload).
- **Expected:** After reapplying: "Blk 5 Lot 1 · 15 entries" and the new entry on top.
- **Don't assert:** what the open list shows before reapplying (W6 owns the no-live-update rule; v1.1 review).
- **Lane:** exclusive — asserts "Blk 5 Lot 1 · 15 entries" (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-E4: A lot with one entry reads "Blk 8 Lot 2 · 1 entry"
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry (LOG-2300: one HH-8-2 entry) · (v1.1: G-6)
- **Action:** Lot "Blk 8 Lot 2".
- **Expected:** "Blk 8 Lot 2 · 1 entry" (never "1 entries"). Zero shows an empty-filter text instead of a count (K3, K7).
- **Don't assert:** —

#### TC-06-E5: Type "Settings" with Dec 1–Dec 31, 2026 shows only December's settings changes
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry
- **Expected:** Every row is a settings entry dated in December 2026 (Manila); none from November or January; none of another type.
- **Don't assert:** —

#### TC-06-E6: Each type option returns only its own entries
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry (LOG-2300 plus one entry per code, as A34) · (v1.1: G-7)
- **Action:** Pick each of Payments, Billing, Households, Invitations, Roles, Settings, Privacy (Announcements is M5).
- **Expected:** Each returns only codes of its group in REQ-006 r5's table. In particular `member.removed` and `invite.redeemed` appear under Invitations; `import.completed` and `household.relotted` under Households; `billing.opening`, `billing.startAtZero`, `billing.goLive`, `bill.adjusted` and `billing.bulkAdjusted` under Billing; none of them under another type.
- **Don't assert:** —

#### TC-06-E7: Lot and type together
**Priority** P2 · **Type** Happy path · **Layer** API · **Writes** No
**Role:** Board. **Tags:** Seeded entry
- **Action:** Lot Blk 5 Lot 1, type Payments.
- **Expected:** Only Blk 5 Lot 1's payment entries; no index error.
- **Don't assert:** —

#### TC-06-E8: Person "Paolo Aquino" with Dec 3–Dec 3 shows his 6 entries, newest first
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** No
**Role:** Board. **Tags:** Seeded entry
- **Expected:** Exactly the 6 entries by S-ADMIN on Dec 3, 2026 (Manila), newest first.
- **Don't assert:** —
- **Lane:** exclusive — asserts S-ADMIN's 6 entries on Dec 3 (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-E9: The Person list offers people who have made an entry, never homeowners
**Priority** P2 · **Type** Security · **Layer** Unit · **Writes** No
**Role:** Board. **Tags:** Seeded entry plus Live A20 (a homeowner submission) · (v1.1: G-8; options come from `auditActors`; former staff are T3)
- **Expected:** Options are the names in `auditActors` with their roles, plus "Developer {name}"; "ZZ Carlo Mendoza" (who submitted a payment) and no other homeowner name appears.
- **Don't assert:** the order of options.

#### TC-06-E10: Person with Type, and Person with Lot, return the matching entries
**Priority** P1 · **Type** Happy path · **Layer** API (staging) · **Writes** No
**Role:** Board. **Tags:** Seeded entry (LOG-2300) · **Staging note: `hoa-portal-staging` with the indexes deployed** (the emulator ignores composite indexes, so it can't prove them) · (v1.1: G-9; was Negative "prevent or handle"; three indexes added, no combination refused; review Q2, A1: lot moved to Blk 5 Lot 1, which is never renumbered, and run moved to staging)
- **Action:** Person Paolo + type Households; then Person Paolo + lot Blk 5 Lot 1.
- **Expected:** Each shows exactly the seeded entries that match both filters (Paolo + Blk 5 Lot 1: his 4 Households entries), newest first; no refusal, no "index required" error, no message asking to remove a filter.
- **Don't assert:** —
- **Lane:** exclusive — asserts the Paolo + Households and Paolo + Blk 5 Lot 1 result sets (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-E11: The lot search offers matching lots as the person types, without reloading on each key
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-10; the board's half is U1)
- **Action:** Type "Blk 5 L".
- **Expected:** Matching lots (from `lots`) offered after a short pause; the log query isn't re-run per keystroke and the page doesn't reload.
- **Don't assert:** debounce timing.

#### TC-06-E12: "From" after "To" shows "The From date is after the To date." under To and leaves the list unchanged
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry · (v1.1: G-11)
- **Setup:** Lot Blk 5 Lot 1 applied (14 entries shown).
- **Action:** From Dec 10, 2026, To Dec 1, 2026.
- **Expected:** "The From date is after the To date." under To; the list still shows the same 14 entries; the lot filter is still set; no query error.
- **Don't assert:** —
- **Lane:** exclusive — asserts the 14 Blk 5 Lot 1 entries (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-E13: "Clear filters" returns to the full newest-first log
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Board. **Tags:** —
- **Expected:** All filters reset; the first 50 entries of the whole log show.
- **Don't assert:** —

#### TC-06-E14: Only "From" set shows entries from that Manila day to now
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer, browser zones **Asia/Manila and UTC** (run in both). **Tags:** Seeded entry (LOG-EDGE) · (v1.1: G-11; narrowed to From only, only-To is V1; P3 → P2; review: two zones)
- **Action:** From Dec 1, 2026; To empty.
- **Expected:** Includes the Dec 1 00:00:00 Manila entry and every later one up to now; excludes Nov 30 23:58 Manila.
- **Don't assert:** —

#### TC-06-E15: With no lot, the summary reads "3 entries"
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry (LOG-2300: 3 Settings entries) · v1.1: G-6
- **Action:** Type "Settings", no lot, no dates.
- **Expected:** "3 entries" with no lot label in front.
- **Don't assert:** placement.
- **Lane:** exclusive — asserts "3 entries" (Settings across the log) (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-E16: With no lot and one match, the summary reads "1 entry"
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry · v1.1: G-6
- **Action:** Type Settings, dates that hold exactly one of the 3.
- **Expected:** "1 entry".
- **Don't assert:** —
- **Lane:** exclusive — asserts "1 entry" (Settings in a date range) (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-E17: Person, Type and Lot together with dates return the matching entries
**Priority** P1 · **Type** Happy path · **Layer** API (staging) · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry · **Staging note: `hoa-portal-staging` with indexes deployed** · v1.1: G-9 · (review Q2, A1: lot Blk 5 Lot 1)
- **Action:** Person Paolo, type Households, lot Blk 5 Lot 1, Dec 1–Dec 31, 2026.
- **Expected:** Exactly the 2 seeded entries matching all four, newest first; no refusal or index error.
- **Don't assert:** —
- **Lane:** exclusive — asserts the 2 matching entries (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-E18: Person, Type and Lot together without dates return the matching entries
**Priority** P2 · **Type** Happy path · **Layer** API (staging) · **Writes** No
**Role:** Board. **Tags:** Seeded entry · **Staging note: `hoa-portal-staging` with indexes deployed** · v1.1: G-9 · (review Q2, A1)
- **Action:** As E17 with no dates.
- **Expected:** The 4 matching entries across Oct–Dec, newest first.
- **Don't assert:** —
- **Lane:** exclusive — asserts the 4 matching entries (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-E19: `firestore.indexes.json` holds the 7 composite indexes and no exemption turns off (`at` desc)
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Config check of `firestore.indexes.json`. **Tags:** Provisional — design (QE triage, finding 1) · v1.1: G-9 · (review, Sol Arch A2: 7 composite, not 8; (`at` desc) is an automatic single-field index)
- **Expected:** Exactly these 7 composite `auditLog` indexes: (`householdId`, `at` desc); (`type`, `at` desc); (`householdId`, `type`, `at` desc); (`actorUid`, `at` desc); (`actorUid`, `type`, `at` desc); (`actorUid`, `householdId`, `at` desc); (`actorUid`, `householdId`, `type`, `at` desc). No `fieldOverrides` entry disables the automatic single-field index on `auditLog.at`.
- **Don't assert:** index field order beyond equality-then-`at`.

#### TC-06-E20: Every query the filter builder can produce has a matching index entry
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** none (query builder, plain function). **Tags:** Provisional — design (QE triage, finding 1) · v1.1 review, Sol Arch A1
- **Action:** Enumerate every filter state the builder accepts (Person, Type, Lot each on or off; dates none, From only, To only, both) and the query it returns.
- **Expected:** Each query's equality fields plus `at` desc match an index in `firestore.indexes.json` (or the automatic `at` index when no equality filter is set); a builder change that adds an unindexed combination makes this check fail.
- **Don't assert:** —

#### TC-06-E21: All 8 Person/Type/Lot combinations run on staging, with and without dates and with `count()`
**Priority** P1 · **Type** Integration · **Layer** API (staging) · **Writes** No
**Role:** Treasurer. **Tags:** Provisional — design (QE triage, finding 1) · **Staging note: `hoa-portal-staging` after the indexes are deployed** · v1.1 review, Sol Arch A1 (the emulator ignores composite indexes)
- **Action:** For each of the 8 on/off combinations of Person, Type and Lot, run the list query with no dates and with a date range, and the matching `count()` summary.
- **Expected:** All 16 list queries and 16 counts return without a "requires an index" error; each count equals the number of entries the list pages through.
- **Don't assert:** response times.

## F. Pages

#### TC-06-F1: The first page shows 50 entries
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry (LOG-2300)
- **Expected:** Exactly 50 entries, newest first, and "Show older entries".
- **Don't assert:** —

#### TC-06-F2: "Show older entries" adds the next 50 below and keeps the first 50 in place
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry
- **Expected:** 100 entries; entries 1–50 unchanged in order and position; 51–100 are the next older ones.
- **Don't assert:** scroll position.

#### TC-06-F3: Paging to the end shows every entry exactly once
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry (LOG-2300, LOG-EDGE)
- **Action:** Press "Show older entries" until it disappears.
- **Expected:** 2,300 + LOG-EDGE entries, each once; the three entries with equal timestamps each appear once although they straddle the page edge; the button disappears on the last page.
- **Don't assert:** —
- **Lane:** exclusive — asserts every entry in the log exactly once (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-F4: Exactly 50, 51 and 0 entries
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry
- **Expected:** 50 entries: no "Show older entries" (or one that loads nothing and then disappears; recommended none). 51: the button shows and loads 1. 0: the empty-log line (K1).
- **Don't assert:** the 50 case's button until confirmed with Dev (one extra read).

#### TC-06-F5: A new entry written while reading doesn't duplicate or drop older entries
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer reads; Admin office writes. **Tags:** Live entry
- **Action:** Open page 1; S-ADMIN adds a household; press "Show older entries".
- **Expected:** Page 2 starts with the entry after the last one on page 1; no entry repeated or skipped.
- **Don't assert:** whether the new entry appears at the top (W6 owns the no-live-update rule; v1.1 review).

#### TC-06-F6: "Show older entries" reads "Loading…" and is disabled while in flight
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: slowed network
- **Expected:** "Loading…", disabled; a second tap loads one page, not two.
- **Don't assert:** —

#### TC-06-F7: Paging keeps the filters
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Board. **Tags:** Seeded entry
- **Action:** Type Billing (60+ seeded entries); "Show older entries".
- **Expected:** Every loaded entry is still Billing.
- **Don't assert:** —

## G. Manila time

#### TC-06-G1: An entry written at 9:14 AM Manila shows "Dec 3, 2026 · 9:14 AM"
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Board. **Tags:** Staging note: controllable server clock
- **Expected:** "Dec 3, 2026 · 9:14 AM".
- **Don't assert:** —

#### TC-06-G2: An entry at 11:58 PM Manila on Nov 30 shows that date on a laptop in another zone
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer, browser zone America/Los_Angeles and UTC. **Tags:** Seeded entry (LOG-EDGE)
- **Expected:** "Nov 30, 2026 · 11:58 PM" in both.
- **Don't assert:** —

#### TC-06-G3: 12:00 AM and 12:xx PM show correctly
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry
- **Expected:** An entry at 00:00 Manila shows "12:00 AM"; at 12:30 Manila "12:30 PM".
- **Don't assert:** —

#### TC-06-G4: A December range includes Dec 1 00:00:00 and Dec 31 23:59:59 Manila, and nothing either side
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer, browser zones **Asia/Manila and UTC** (run in both). **Tags:** Seeded entry (LOG-EDGE) · (v1.1 review: two zones)
- **Action:** From Dec 1 to Dec 31, 2026.
- **Expected:** Includes the Dec 1 00:00:00 and Dec 31 23:59:59 entries; excludes Nov 30 23:58 and Jan 1, 2027 00:00:00.
- **Don't assert:** —

#### TC-06-G5: A single-day range includes the whole Manila day
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Board, browser zones **Asia/Manila and UTC** (run in both). **Tags:** Seeded entry · (v1.1 review: two zones)
- **Action:** Dec 3 to Dec 3.
- **Expected:** Entries from 00:00:00 to 23:59:59 Dec 3 Manila; none from Dec 2 16:00–23:59 UTC wrongly excluded or Dec 3 16:00+ UTC wrongly included.
- **Don't assert:** —

#### TC-06-G6: A range across year end
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry
- **Action:** Dec 31, 2026 to Jan 1, 2027.
- **Expected:** Both days' entries, newest (January) first.
- **Don't assert:** —

#### TC-06-G7: The Manila day-range rule turns From, To and today into the right instants
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** none (date rule as a plain function, "today" passed in, no clock read). **Tags:** v1.1 review (owner's standing date practice) · G-11
- **Action:** Feed (From, To, today) cases: Dec 1–Dec 31, 2026; Dec 3–Dec 3; Dec 31, 2026–Jan 1, 2027; From only; To only; neither; From after To; From or To after today; today = Dec 4 with the process zone at UTC and at Asia/Manila.
- **Expected:** Start = From 00:00:00.000 Manila (Dec 1 → Nov 30 16:00:00 UTC); end = To 23:59:59.999 Manila (inclusive); a missing end is open; From after To and any day after today are refused, not converted; results are identical in both process zones.
- **Don't assert:** the function's name or return shape.

## H. No personal data in the log

#### TC-06-H1: An entry about Blk 5 Lot 1 shows the lot and never the owner's name, email or mobile
**Priority** P1 · **Type** Security · **Layer** UI · **Writes** No
**Role:** Board. **Tags:** Live entries from blocks A
- **Expected:** Every Blk 5 Lot 1 entry's text contains "Blk 5 Lot 1" and none of "ZZ Carlo Mendoza", "zz.carlo@example.test", "+63 917 000 0101".
- **Don't assert:** —

#### TC-06-H2: The homeowner's own action stores no name
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Data check after A20. **Tags:** Provisional — design
- **Expected:** The `payment.submitted` entry has `actorName` null and `actorRole` homeowner; no field holds the payer's name or email.
- **Don't assert:** —

#### TC-06-H3: A contact edit stores the field name and neither number
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Data check after A6. **Tags:** Provisional — design
- **Expected:** `before`/`after` hold `{field: 'contactMobile'}` only; no field of the entry holds "+63 917 000 0412", "+63 917 000 0499" or any part of them.
- **Don't assert:** —

#### TC-06-H4: A payment entry stores and shows only the last 4 digits of the reference
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Data check after A20; Treasurer reads. **Tags:** Provisional — design (QE triage, finding 1)
- **Expected:** `refLast4` = "9554"; the full reference "0012349554" appears in no field and on no screen of the log.
- **Don't assert:** —

#### TC-06-H5: A rejection or void reason is not copied into the log
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** Seeded entry until S3 (then Live)
- **Expected:** No `reason` or note field; the sentence has no reason text.
- **Don't assert:** —

#### TC-06-H6: An owner-name edit doesn't copy the old or new name
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Data check after A25. **Tags:** (v1.1: G-2; sentence now A25)
- **Expected:** `before`/`after` hold the field name only; neither "ZZ Juan Dela Cruz" nor "ZZ Juana Dela Cruz" appears in any field of the entry (homeowner names are personal, decision 4).
- **Don't assert:** —

#### TC-06-H7: A removed person's name is not in the removal entry
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Data check after A11. **Tags:** —
- **Expected:** No field holds the removed person's name or email (uid only, if any).
- **Don't assert:** —

#### TC-06-H8: A payment instructions change stores the field name and none of the text
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Data check after A29. **Tags:** v1.1: G-5
- **Expected:** `before`/`after` hold the field name only (payment instructions); no field of the entry contains "0917 000 9999", "ZZ Rosa" or any part of the old or new instructions.
- **Don't assert:** the field key's exact spelling.

#### TC-06-H9: A payee or account label change stores the old and new values
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check after A14, A15. **Tags:** v1.1: G-4 (HOA data, not personal; REQ-007 wins)
- **Expected:** `before`/`after` hold "ZZ Greenfield Homes HOA" → "ZZ Greenfield Homes HOA Inc." (and the account label values). S1's personal-data sweep does not treat these HOA values as a failure.
- **Don't assert:** —

#### TC-06-H10: HOA TIN and HOA address changes store the field name and neither value
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** Yes
**Role:** Data check after A43. **Tags:** v1.2 new · **Keeper** (review PA-3, fix plan; TC-13-H38 to H40 retire to it) · S3 (REQ-013 r8) · r6 MF-7
- **Expected:** Each entry's `before` / `after` hold the field name only; no field of either entry contains "000-000-000-000", "ZZ 1 Test Street" or any part of the old or new values. The receipt title entry (A41) does hold its values (`receiptTitle` is allowed with values).
- **Don't assert:** the field key's exact spelling.

#### TC-06-H11: A late bill's entry lists run ids only, never the correction note
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** Yes
**Role:** Data check after A39. **Tags:** v1.2 new · **Owner of the `billing.lateBill` payload and log line** (review PB-3, fix plan); TC-46-M18 keeps only which runs are left out · Live entry (`billHousehold`, S2) · r6 scenario "A late bill that left out a correction says so" (last line), REQ-046 NG-10
- **Setup:** The bulk runs were started with the staff-only note "ZZ refund for ZZ Rosa's lot".
- **Expected:** The `billing.lateBill` entry holds `appliedRunIds` (the applied run's id) and `skippedRunIds` (the left-out run's id); no field of the entry, nor of the `bill.adjusted` entry for the applied line, contains any part of the note.
- **Don't assert:** the id format.

## J. Unknown codes, old shapes, stale names

#### TC-06-J1: An entry with an unknown code reads "{actor} made a change ({code})"
**Priority** P1 · **Type** Back-compat · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry (LOG-UNKNOWN)
- **Expected:** "ZZ Carmela Cruz (Treasurer) made a change (fund.closed)" with its date and time.
- **Don't assert:** —

#### TC-06-J2: An unknown code doesn't stop the other entries showing
**Priority** P1 · **Type** Back-compat · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry
- **Expected:** The entries before and after it render normally; no console error stops rendering.
- **Don't assert:** —

#### ~~TC-06-J3: An entry in the pre-helper shape still shows~~ — Retired in v1.1
**Priority** P2 · **Type** Back-compat · **Layer** TBD — QE · **Writes** No
**Retired in v1.1:** G-12 answered: no old-shape entries will exist. The shared helper ships in S1 with `setRole`, staging data written earlier is reset before S2 testing, and the screen renders only the r3 shape plus the unknown-code fallback (J1). Replaced by J8 (no old-shape entry is left at S2 start).

#### TC-06-J4: A staff member's later rename doesn't rewrite old entries
**Priority** P2 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Live entry
- **Action:** S-ADMIN writes an entry; his `staff` display name is changed by `setRole`; he writes another.
- **Expected:** The first shows the old name, the second the new. The Person list takes the new name from that second entry's `auditActors` upsert (T5).
- **Don't assert:** —

#### TC-06-J5: A staff member's later role change doesn't rewrite old entries
**Priority** P3 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Live entry
- **Expected:** Entries written as "(Admin office)" stay "(Admin office)" after the person becomes treasurer.
- **Don't assert:** —

#### TC-06-J6: Picking a relotted household's new label shows the entries from before and after, each with its own label
**Priority** P2 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Board. **Tags:** Live entry · (v1.1: G-13; fixture moved to the REQ's Blk 4 Lot 12 → 12-A example; old-label search is U4)
- **Action:** HH-4-12 has entries (A6, A25); relot it to Blk 4 Lot 12-A (A26); S-ADMIN changes its phase; pick Lot "Blk 4 Lot 12-A".
- **Expected:** Every HH-4-12 entry shows, before and after the relot, newest first. Entries written before read "Blk 4 Lot 12"; the phase edit after it reads "Blk 4 Lot 12-A".
- **Don't assert:** which label the relot entry itself carries in `lotLabel`.

#### TC-06-J7: An amount of ₱0.00 shows as ₱0.00, and a null amount shows no amount
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry
- **Expected:** `amountCentavos: 0` → "₱0.00" in the sentence; `null` → no peso figure and never "₱NaN" or "₱0.00".
- **Don't assert:** —

#### TC-06-J8: Entries written by S1 functions already carry the helper's shape
**Priority** P2 · **Type** Back-compat · **Layer** API (staging) · **Writes** No
**Role:** Data check of every `auditLog` document on staging at S2 test start. **Tags:** Provisional — design (QE triage, finding 1) · v1.1: G-12 (replaces J3)
- **Expected:** Every `role.set`, `household.*`, `import.completed`, `invite.*` and `member.removed` entry has `type`, `targetType`, `actorRole` and `at`; staff and developer entries have `actorName`; `role.set` has `requestRef`; no `before`/`after` holds a contact number. No entry predates the S1 helper (the reset was done).
- **Lane:** exclusive — asserts every `auditLog` document in the environment.

#### TC-06-J9: The summary after a relot uses the current label
**Priority** P3 · **Type** Stale reference · **Layer** Unit · **Writes** Yes
**Role:** Board. **Tags:** Live entry · v1.1: G-13
- **Action:** After J6, read the filter summary.
- **Expected:** "Blk 4 Lot 12-A · {n} entries", where {n} counts the entries from before and after the relot.
- **Don't assert:** the value of {n} beyond "includes the pre-relot entries".

#### TC-06-J10: A relot does not create a second household in the lot filter
**Priority** P3 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Live entry · v1.1: G-13
- **Action:** After A26, type "Blk 4 Lot 12" in the Lot filter.
- **Expected:** "Blk 4 Lot 12-A" is offered once; "Blk 4 Lot 12" (the old label) is not offered (it is no longer in `lots`).
- **Don't assert:** whether other "Blk 4 Lot 12…" lots in the fixture set are offered.

## K. States

#### TC-06-K1: An empty log reads "No activity yet. Changes to money and records will appear here."
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer on an empty emulator. **Tags:** —
- **Expected:** That line; filters present; no "Show older entries".
- **Don't assert:** —

#### TC-06-K2: Loading shows skeleton rows
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: slowed network
- **Expected:** Skeleton rows, not the empty-log line, while loading.
- **Don't assert:** —

#### TC-06-K3: A lot with no entries in a date range reads "No activity for Blk 9 Lot 3 in this period." with "Clear filters"
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Board. **Tags:** Seeded entry · (v1.1: G-6; dates now part of the setup, the no-dates text is K7; copy of record and r5 outline row 3)
- **Action:** Lot "Blk 9 Lot 3", Dec 1–Dec 31, 2026.
- **Expected:** That line and a "Clear filters" control that works.
- **Don't assert:** —

#### TC-06-K4: A load failure shows the error with "Try again"
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: block the query
- **Expected:** "We couldn't load the activity log. Check your connection and try again." with "Try again".
- **Don't assert:** —

#### TC-06-K5: The filters picked are kept after a load failure and "Try again"
**Priority** P1 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Assumption: the failure is produced by blocking the network, not by Firestore's offline cache
- **Action:** Pick lot Blk 5 Lot 1 and type Payments; fail the load; unblock; "Try again".
- **Expected:** Both filters still set; results are the filtered ones.
- **Don't assert:** —

#### TC-06-K6: Empty results without a lot read "No activity matches these filters."
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry (LOG-2300: no Roles entry by S-ADMIN) · (v1.1: G-6; P3 → P2, copy now fixed)
- **Action:** Type "Roles" and Person "Paolo Aquino", no lot.
- **Expected:** "No activity matches these filters." with "Clear filters"; no "{lot}" placeholder and no "No activity for … in this period."
- **Don't assert:** —
- **Lane:** exclusive — asserts no Roles entry by S-ADMIN in the log (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-K7: A lot with no entries and no dates reads "No activity for Blk 9 Lot 3 yet."
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Board. **Tags:** Seeded entry · v1.1: G-6 (copy of record "Empty filter, lot without dates"; r5 outline row 4)
- **Action:** Lot "Blk 9 Lot 3", no dates.
- **Expected:** "No activity for Blk 9 Lot 3 yet." with "Clear filters".
- **Don't assert:** —

#### TC-06-K8: An empty filter is not shown as the empty log, and the empty log is not shown as an empty filter
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** v1.1: G-6 (zero vs not set)
- **Action:** On an empty emulator, pick Type Settings; then press "Clear filters".
- **Expected:** Empty emulator with a filter: "No activity matches these filters." (not "No activity yet…"). Clearing filters on an empty log returns "No activity yet. Changes to money and records will appear here."
- **Don't assert:** —

## P. Navigation

#### TC-06-P1: "Activity log" sits after Settings in the treasurer's and admin office's menu
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer, Admin office. **Tags:** —
- **Expected:** Menu item present, after Settings; selecting it highlights it (one `aria-current`, NAV-03).
- **Don't assert:** —

#### TC-06-P2: The board's menu shows Dashboard, Collections and Activity log, in that order
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Board. **Tags:** (v1.1: G-1, REQ-002 r4 line 41)
- **Expected:** In S2: "Dashboard", "Collections", "Activity log", in that order, and nothing else. From S3: "Announcements" sits between Collections and Activity log (REQ-002 r4). Selecting "Activity log" opens it and gives it the one `aria-current` (NAV-03). Same at desktop width and in the phone drawer.
- **Don't assert:** —

#### TC-06-P3: Homeowner and guard menus don't show "Activity log"
**Priority** P1 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** Homeowner, Guard. **Tags:** —
- **Expected:** Absent from both menus, at desktop width and in the phone drawer.
- **Don't assert:** —

#### TC-06-P4: A homeowner opening the log's address sees the no-access page
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner (U-MARIA). **Tags:** —
- **Expected:** "You don't have access to this page" with "Go to my dashboard"; no entry rendered first.
- **Don't assert:** —

#### TC-06-P5: A guard opening the log's address sees the no-access page
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Guard. **Tags:** —
- **Expected:** As P4.
- **Don't assert:** —

#### TC-06-P6: Reloading the log clears the filters
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-14; P3 → P2; the address half is W3, Back is W4)
- **Action:** Set Lot Blk 5 Lot 1, Type Payments and a date range; reload.
- **Expected:** The page reloads without error showing the whole log, newest first, with every filter empty and no summary for the old lot.
- **Don't assert:** —

#### TC-06-P7: An important announcement pop-up doesn't block the log
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Board. **Tags:** Depends on REQ-017 (S3)
- **Expected:** After dismissing the pop-up, the log and filters work; no focus trapped behind it.
- **Don't assert:** —

#### TC-06-P8: The board's QR alert opens the Activity log filtered to Settings
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Treasurer replaces the QR; Board opens the alert. **Tags:** Live entry · v1.1: REQ-007 r5 G-19, REQ-011 r5 · **v1.2: NG-3 answered** (Q6; REQ-006 r6, REQ-011 r7 decision 9; route `activityLog`, MF-5); held part released
- **Action:** S-TREAS replaces the QR (A16); S-BOARD opens the alert from the notification list.
- **Expected:** The Activity log opens with Type "Settings" selected, the "replaced the payment QR code" entry among the results, the board note shown, and "Activity log" highlighted in the menu. The board never lands on Settings or the no-access page.
- **Expected (v1.2, was the recommended half):** Settings is handed over in memory through the in-app router; the address carries no filter; a reload clears it (P6).
- **Don't assert:** —

#### ~~TC-06-P10: The board's void alert opens the Activity log filtered to Payments~~ — Retired in v1.2 (review PB-6)
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Retired in v1.2 (review PB-6, fix plan):** the hand-over is proven once in the browser by **P8** (QR → Settings); the void notice's route and type by **TC-11-E11**; the log applying `payments` by **P11**. TC-14-A14 cites these. No angle is left here. Kept below for the record.
**Role:** Treasurer voids a payment; Board opens the alert. **Tags:** S3 entry (REQ-014) · ~~Conditional — REQ-014 decision 8~~ **v1.2: unblocked, Planned (S3 writer)**: the board void alert is unconditional (Q6; REQ-011 r7 decision 6) · NG-3 answered (REQ-011 r7 decision 9, REQ-006 r6) · v1.1 review
- **Action:** S-TREAS voids OR-00093; S-BOARD opens "Payment voided by Carmela Cruz: ₱1,800.00, OR-00093, Blk 5 Lot 1." from the notification list.
- **Expected:** The Activity log opens with Type "Payments" selected and the "voided OR-00093 (₱1,800.00, Blk 5 Lot 1)" entry among the results; the board note shown; "Activity log" highlighted.
- **Expected (v1.2, was the recommended half):** Payments is handed over in memory; the address carries no type, lot, household or OR number; a reload shows the log with all types (r6 scenario "A notification opens the log with its type filter").
- **Don't assert:** —

#### TC-06-P9: The admin office and treasurer reach the log by address; the board's log has no route into Settings
**Priority** P3 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** Admin office, Treasurer, Board. **Tags:** v1.1: G-1
- **Action:** Open the log's address directly as each role.
- **Expected:** The log opens for all three; the board's page and menu show no Settings link.
- **Don't assert:** —

#### TC-06-P11: Each type a notice hands over picks the matching Type filter
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Board (the four board notices: QR replaced, payment voided, bill corrected, staff role changed). **Tags:** v1.2 new · REQ-011 r7 decision 9 and "New writers of `notify()`" (allow-list `payments`, `billing`, `roles`, `settings`, mapping one-to-one to the Type filter; MF-5)
- **Action:** Open the Activity log through the router with each handed-over type in turn.
- **Expected:** `payments` → Type "Payments"; `billing` → "Billing"; `roles` → "Roles"; `settings` → "Settings". Each opens on route `activityLog`, never `activity`.
- **Don't assert:** what a type outside the allow-list does (NG-8). P8 is the one UI proof that the hand-over works end to end; TC-11 owns that each notice carries its route and type.

## Q. Usability and accessibility (WCAG 2.2 AA, 375 px)

#### TC-06-Q1: At 375 px each entry is one readable sentence with no table or horizontal scroll
**Priority** P1 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Board on a phone. **Tags:** DEF-001
- **Expected:** Entries wrap; date and time visible as text; no horizontal scroll.
- **Don't assert:** line breaks.

#### TC-06-Q2: On a phone the filters collapse behind a "Filter" button that opens a panel
**Priority** P2 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Board on a phone. **Tags:** DEF-001
- **Expected:** "Filter" button; panel holds Type, Lot, Person, From, To, Clear filters.
- **Don't assert:** panel style.

#### TC-06-Q3: Every filter has a visible label
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer, screen reader. **Tags:** —
- **Expected:** Type, Lot, Person, From, To are labelled controls (select, search box, date inputs).
- **Don't assert:** —

#### TC-06-Q4: Closing the phone filter panel by backdrop or Escape
**Priority** P3 · **Type** Usability · **Layer** UI (mobile) · **Writes** No
**Role:** Board on a phone. **Tags:** —
- **Action:** Change two filters in the panel; dismiss by backdrop; reopen.
- **Expected:** The list and the panel agree: either both show the new filters or both the old ones; never a list filtered differently from what the panel shows.
- **Don't assert:** which.

#### TC-06-Q5: After "Show older entries", focus is on the first new entry
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer, keyboard. **Tags:** —
- **Expected:** Focus moves to entry 51.
- **Don't assert:** —

#### TC-06-Q6: Keyboard alone can filter, page and clear
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer, keyboard. **Tags:** —
- **Expected:** Every filter, lot suggestion, "Show older entries", "Clear filters" and "Try again" reachable and operable by keyboard, with visible focus.
- **Don't assert:** —

#### TC-06-Q7: The error and empty states are announced
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer, screen reader. **Tags:** —
- **Expected:** Error, empty-filter and filter summary changes are in a polite live region.
- **Don't assert:** —

#### TC-06-Q8: Contrast is at least 4.5:1
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Board. **Tags:** —
- **Expected:** Entry text, date and time, board note and filter labels meet 4.5:1.
- **Don't assert:** —

#### TC-06-Q9: No entry has an edit or delete control, for any role
**Priority** P1 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Treasurer, Board, Admin office. **Tags:** —
- **Expected:** No edit, delete, select-all or bulk-action control on the page.
- **Don't assert:** —

#### TC-06-Q10: The From-after-To message is tied to the To field and announced
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer, screen reader. **Tags:** v1.1: G-11
- **Action:** As E12.
- **Expected:** "The From date is after the To date." sits under To, is programmatically linked to the To input (its description), is announced, and the To input is marked invalid; correcting To removes the message and applies the filter.
- **Don't assert:** the ARIA technique used.

#### TC-06-Q11: "{lot} isn't in the directory." is tied to the Lot box and keeps the typed text
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Board, keyboard and screen reader. **Tags:** v1.1: G-10
- **Action:** As U2.
- **Expected:** The message is linked to the Lot box and announced; focus stays in the box with "Blk 99 Lot 1" still typed, so it can be corrected.
- **Don't assert:** —

#### TC-06-Q12: Lot suggestions work as an accessible list with keyboard and 24 px targets
**Priority** P2 · **Type** Usability · **Layer** UI (mobile) · **Writes** No
**Role:** Board at 375 px; keyboard user. **Tags:** v1.1: G-10 · WCAG 2.2 2.5.8, 4.1.2
- **Expected:** Arrow keys move through suggestions, Enter picks one, Escape closes the list without clearing the box; the number of suggestions is announced; each suggestion is at least 24 × 24 px on a phone and doesn't cover the "Filter" panel's buttons.
- **Don't assert:** the widget's library.

#### TC-06-Q13: A typed date after today shows "Pick a date up to today." and is announced
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer, keyboard. **Tags:** v1.1: G-11 · Staging note: controllable clock (v1.1 review)
- **Action:** Type tomorrow's Manila date into From.
- **Expected:** "Pick a date up to today." under the field, linked and announced; the filter is not applied (V3 owns the list behaviour).
- **Don't assert:** —

#### TC-06-Q14: A long Person list stays usable on a phone
**Priority** P3 · **Type** Usability · **Layer** UI (mobile) · **Writes** No
**Role:** Board at 375 px. **Tags:** Seeded `auditActors` with 25 people · v1.1: G-8
- **Expected:** Every option shows "Name (Role)" or "Developer {name}" without truncating the role; the list scrolls inside the panel; the selected person is shown after the panel closes.
- **Don't assert:** whether a former staff member is marked as former.

## R. Copy consistency

#### TC-06-R1: "Activity log" everywhere, never "audit trail"
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Menu item and heading "Activity log"; sub-heading "Every change to money and records, with who made it and when. Entries can't be edited or deleted."
- **Don't assert:** —

#### TC-06-R2: Lot, money, date and staff formats match the rest of the app
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "Blk 5 Lot 1", "₱1,800.00", "₱1,121,400.00", "Dec 3, 2026", "9:14 AM", "Name (Role)" with role words Treasurer, Admin office, Board; developer entries read "Developer {name}".
- **Don't assert:** —

#### TC-06-R3: The sub-heading's "can't be edited or deleted" is true for every app role
**Priority** P2 · **Type** UI/UX · **Layer** API (covered by C1–C6; no new test) · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** The C-block passes for every role. The developer's console access is outside the promise (REQ-006 "What nobody can edit means"); no case asserts console edits are impossible.
- **Don't assert:** console behaviour.

#### TC-06-R4: The board sees "View only. Board members can't change records."
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Board. **Tags:** —
- **Expected:** The note shows for the board; not for the treasurer or admin office.
- **Don't assert:** —

#### TC-06-R5: The staff dashboard has no "Recent activity" card in R1
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer, Admin office, Board. **Tags:** v1.1: G-15
- **Expected:** No "Recent activity" card or list on any staff dashboard; nothing on the dashboard reads the browser's free-text log.
- **Don't assert:** —

#### TC-06-R6: The Type options read "All · Payments · Billing · Households · Invitations · Roles · Settings · Privacy · Announcements", in that order
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** v1.1: G-7, TC-16 G-7 · (review: M1 merged in; P3 → P2)
- **Expected:** Exactly those nine options in that order, "All" selected by default, in S2 as well as S3 (Announcements is offered before any announcement exists).
- **Don't assert:** —

## S. Data integrity

#### TC-06-S1: No entry written in the S1 and S2 runs holds a fixture homeowner's name, email or phone
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** Data check over all `auditLog` documents after the TC-03, TC-04, TC-07, TC-08 and this TC's runs. **Tags:** —
- **Expected:** No field value contains any fixture homeowner name, `@example.test` homeowner email or fixture mobile number.
- **Lane:** exclusive — asserts every `auditLog` document in the environment.

#### TC-06-S2: Each change writes exactly one entry
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Live entry
- **Action:** A save that changes only the dues; one QR replace; one billing run.
- **Expected:** Exactly one entry each (the billing run is one `billing.run`, not one per bill). (v1.1: REQ-007 G-4 writes one entry per changed field, so the dues save changes only one field; several fields are S5.)
- **Don't assert:** —

#### TC-06-S3: Every entry carries `type`, `targetType`, `actorRole` and `at`
**Priority** P3 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Data check. **Tags:** Provisional — design · NG-5
- **Expected:** Every entry written by S1 and S2 code has the four fields; `targetType` is one of payment, bill, household, settings, invite, role, privacy. `targetId` may be null only for bulk codes (`billing.run`, `import.completed`, `billing.opening`, `billing.startAtZero`, `billing.bulkAdjusted`, `billing.goLive`); every other code has one. Once NG-5 is answered (Sol Arch recommends adding `announcement`), announcement entries carry that value.
- **Don't assert:** `targetType` of announcement entries until NG-5 is answered.

#### TC-06-S4: A page read costs about 50 document reads
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: read counter
- **Expected:** Opening the log reads about 50 entries plus the count; "Show older entries" about 50 more; the lot summary is a `count()` aggregation, not a full read.
- **Don't assert:** exact counts.

#### TC-06-S5: One save of the payee name and the instructions writes exactly two entries
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer writes; Treasurer reads. **Tags:** Live entry (`saveDuesSettings`) · v1.1: G-4, G-5, REQ-007 G-4
- **Action:** In one save, change the payee from "ZZ Greenfield Homes HOA" to "ZZ Greenfield Homes HOA Inc." and edit the instructions.
- **Expected:** Exactly two new entries, written in the save's transaction: one "…changed the payee name from "ZZ Greenfield Homes HOA" to "ZZ Greenfield Homes HOA Inc."", one "…changed the payment instructions" with no text. Not one combined entry; not three.
- **Don't assert:** the order of the two entries.

#### TC-06-S6: A save with nothing changed writes no entry
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** Treasurer. **Tags:** Live · v1.1: REQ-007 G-5 ("No changes to save.")
- **Action:** Open Settings and save without changing anything.
- **Expected:** No new `settings.changed` entry; the log's newest entry is unchanged after a reload.
- **Don't assert:** —

#### TC-06-S7: A staff entry and its `auditActors` upsert succeed or fail together
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Admin office. **Tags:** Fake transaction that fails after the upsert is staged (no switch in shipped code) · v1.1: G-8 · Sol Arch to confirm
- **Action:** S-NEVER adds a household with the transaction failing after the helper staged both writes.
- **Expected:** No household, no entry and no `auditActors/{S-NEVER}` document.
- **Don't assert:** error text.

#### TC-06-S8: When the second of two settings entries is refused, nothing from the save lands
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Helper stubbed to refuse the second entry (instructions) at the integration level · v1.1 review (variant of S5)
- **Action:** One save changing the payee name and the instructions, with the helper refusing the instructions entry.
- **Expected:** `config/payment` keeps the old payee and old instructions; neither `settings.changed` entry exists; the treasurer sees the save fail.
- **Don't assert:** error text.

#### TC-06-S9: Two saves at once still write exactly one entry per change
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS and S-TREAS-2, two sessions. **Tags:** Live · v1.1 review (transaction contention: Firestore retries the losing transaction)
- **Action:** At the same moment, S-TREAS changes the dues and S-TREAS-2 changes the account label (both write `config/payment`).
- **Expected:** Both saves land (or one is refused and says so); each landed change has exactly one `settings.changed` entry; no entry is duplicated by the retry; no entry exists for a change that didn't land.
- **Don't assert:** which save wins the first attempt.

## M. Announcements type (v1.1: r5, TC-16 G-7)

REQ-016's codes are written in S3 by a trigger; in S2 they are seeded (LOG-ANN). TC-16 owns the writer (when an entry is written and by whom); this block owns the sentence, the type and what the entry must not carry. `{actor}` follows REQ-006's table, "Name (Role)" (see NG-4). **(v1.2)** NG-4 is answered by REQ-006 r6 and REQ-016 r7 (Q15, Sol Arch should-fix 4): "Name (Role)", plain sentence, soft delete with `deletedBy`, and `auditActors` updated by the trigger. REQ-006 r6 also writes down the trigger's own-transaction rule, actor fallback and event time (MF-9), which this block now owns as M10–M12 (the helper side); TC-16 still owns when the trigger fires.

#### ~~TC-06-M1: "Announcements" is a Type option, after Privacy~~ — Retired in v1.1 (review)
**Priority** P2 · **Type** UI/UX · **Layer** TBD — QE · **Writes** No
**Retired in v1.1 (review):** one behaviour per case; it repeated R6, which asserts the full Type list in order. Merged into R6 (now P2, "in S2 as well as S3").

#### TC-06-M2: A posted announcement reads "{staff} posted an announcement"
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Treasurer reads. **Tags:** S3 entry (LOG-ANN) · v1.1: TC-16 G-7 · **v1.2: NG-4 (a) answered** (REQ-016 r7 should-fix 4; r6 scenario "An announcement entry is a plain sentence"); held part released
- **Expected:** "ZZ Paolo Aquino (Admin office) posted an announcement", type Announcements, with the role in brackets; no title or message in the sentence.
- **Don't assert:** —

#### TC-06-M3: An edited announcement reads "{staff} edited an announcement"
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Treasurer reads. **Tags:** S3 entry · v1.1: TC-16 G-7 · **v1.2: NG-4 (a) answered**; held part released
- **Expected:** "ZZ Paolo Aquino (Admin office) edited an announcement", role in brackets.
- **Don't assert:** —

#### TC-06-M4: A deleted announcement reads "{staff} deleted an announcement"
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Treasurer reads. **Tags:** S3 entry · v1.1: TC-16 G-7 · **v1.2: NG-4 (a) and (c) answered**: REQ-016 r7 deletes softly (`status` → `deleted` with `deletedBy`), and the trigger takes the actor from `deletedBy`; held parts released
- **Expected:** An entry of type Announcements for the delete that still shows after the announcement is deleted; it reads "ZZ Paolo Aquino (Admin office) deleted an announcement", and a Live delete by another staff member names that person (the deleter, not the poster).
- **Don't assert:** —

#### TC-06-M5: Type "Announcements" shows only announcement entries
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Board. **Tags:** Seeded (LOG-2300 + LOG-ANN) · v1.1: TC-16 G-7
- **Expected:** Exactly the three LOG-ANN entries, newest first; no announcement entry under any other type.
- **Don't assert:** —
- **Lane:** exclusive — asserts exactly the three announcement entries (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-M6: An announcement entry carries no title or message text
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Data check after a Live post, edit and delete (S3). **Tags:** S3 entry (Live) · v1.1: REQ-006 r5 ("they carry no title or message text")
- **Action:** S-ADMIN posts "ZZ Water interruption for ZZ Rosa at Blk 5 Lot 1", edits it, deletes it.
- **Expected:** No field of the three entries contains any part of the title or message; ids only.
- **Don't assert:** —

#### TC-06-M7: A repeated trigger delivery writes no second entry
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** S3 entry (Live) · Staging note: replay the same trigger event · v1.1: unavoidable-trigger rule
- **Expected:** One `announcement.posted` entry whose id is the event id; replaying the event leaves one entry. (TC-16 owns the nightly missing-entry check.)
- **Don't assert:** —

#### TC-06-M8: An announcement entry is a sentence, not a link
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** S3 entry · ~~NG-4~~ **v1.2: unblocked (Q15 (b) A; REQ-006 r6 "Entries are plain sentences", REQ-016 r7)**
- **Expected:** Posted, edited and deleted announcement entries each read as plain text like every other entry: none is a link, button or focusable element, and pressing one does nothing.
- **Don't assert:** —

#### TC-06-M9: Type "Announcements" before any announcement exists reads "No activity matches these filters."
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer, in S2. **Tags:** Seeded (LOG-2300 only) · v1.1: G-6
- **Expected:** "No activity matches these filters." with "Clear filters".
- **Don't assert:** —
- **Lane:** exclusive — asserts no announcement entry in the log (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-M10: When the actor's staff record is gone, the trigger's entry takes the name and role from the Person list
**Priority** P2 · **Type** Stale reference · **Layer** TBD — QE · **Writes** Yes
**Role:** Data check. **Tags:** v1.2 new · **Keeper** (review PA-4, fix plan; TC-16-P5, P6, P9 retire to it) · S3 (Live trigger) · REQ-006 r6 "Entries written by a trigger", MF-9 · Staging note: hold the trigger, remove the role, then release it
- **Setup:** S-EXADMIN (already in `auditActors` as "ZZ Former Admin", admin) posts an announcement; before the trigger runs, `setRole` removes the role, so `staff/{uid}` no longer exists.
- **Expected:** One `announcement.posted` entry with `actorName` "ZZ Former Admin" and `actorRole` admin, taken from `auditActors`; it reads "ZZ Former Admin (Admin office) posted an announcement". The trigger does not fail or retry.
- **Don't assert:** how the trigger is held back in the test.

#### TC-06-M11: When neither the staff record nor the Person list has the actor, the entry names "Former staff member"
**Priority** P3 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Data check. **Tags:** v1.2 new · **Keeper** (review PA-4, fix plan; TC-16-P5, P6, P9 retire to it) · S3 · MF-9 · Staging note: as M10, for an account with no `auditActors` document
- **Setup:** S-GONE (no `auditActors` document) posts an announcement; `staff/{uid}` is removed before the trigger runs.
- **Expected:** One entry is written (missing data never throws) with `actorName` "Former staff member" and `actorRole` null; the log shows it under Announcements with no "undefined", "null" or empty brackets.
- **Don't assert:** whether a role label or brackets follow "Former staff member" (NG-7).

#### TC-06-M12: A trigger entry is dated by the change, not by when the trigger ran
**Priority** P2 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Data check; Treasurer reads. **Tags:** v1.2 new · **Keeper** (review PA-4, fix plan; TC-16-P5, P6, P9 retire to it) · S3 · MF-9 · Staging note: delay the trigger
- **Setup:** An announcement is posted at 9:00 AM Manila; the trigger is delayed and runs at 9:07 AM; a dues change is saved at 9:03 AM.
- **Expected:** The entry's `at` and `auditActors.lastAt` equal the announcement's `postedAt` (9:00 AM); in the log the announcement entry sits below the 9:03 AM dues entry. The same holds for `editedAt` and `deletedAt`.
- **Don't assert:** seconds.

## T. Person list from `auditActors` (v1.1: r5, G-8)

All T cases: **Sol Arch to confirm** (G-8 is marked for Sol Arch). The atomicity half is S7; rules are C7, D12, D13.

#### TC-06-T1: A staff member's first entry adds them to the Person list
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-NEVER writes; Board reads. **Tags:** Live entry
- **Action:** S-NEVER adds a household; the board opens (or reopens) the Person filter.
- **Expected:** `auditActors/{S-NEVER}` exists with name "ZZ Quiet Admin", role admin and `lastAt` equal to the entry's `at`; "ZZ Quiet Admin (Admin office)" is now offered.
- **Don't assert:** —

#### TC-06-T2: A homeowner action adds nobody to the Person list
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-CARLO submits a payment (A20); a new homeowner redeems an invitation (A12). **Tags:** Live entry
- **Expected:** No `auditActors` document for either homeowner's uid; neither name is offered in the Person list.
- **Don't assert:** —

#### TC-06-T3: A former staff member can still be picked, and shows their 6 entries
**Priority** P1 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Board. **Tags:** Live entries, then `setRole` removal of S-EXADMIN · r5 scenario G-8
- **Action:** After S-EXADMIN's role is removed, the board opens Person and picks "ZZ Former Admin".
- **Expected:** "ZZ Former Admin" is offered alongside "Developer {name}" and everyone else who has made an entry; picking shows exactly the 6 entries.
- **Don't assert:** whether the option is marked as former.

#### TC-06-T4: The developer is offered as "Developer {name}"
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Board. **Tags:** Live entry (`setRole`, A1; publish script, A23; go-live script, A32) · **Uncertain — design: script has no signed-in caller** (v1.1 review, Sol Arch A3)
- **Expected:** One option "Developer {name}"; picking it shows the `role.set`, `privacy.published` and `billing.goLive` entries; all three carry the same developer `actorUid`.
- **Don't assert:** developer name value; how the scripts obtain the uid.

#### TC-06-T5: After a rename, the Person list shows the new name and the filter still returns the old-name entries
**Priority** P2 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Board. **Tags:** Live entry (as J4)
- **Action:** S-ADMIN writes an entry, is renamed, writes another; the board picks him.
- **Expected:** After his next entry, one option with the new name (no duplicate under the old name); both entries show, each with the name it was written with (J4). A developer rename likewise updates the developer's `auditActors` record on the developer's next entry.
- **Don't assert:** the list name between the rename and the person's next entry (v1.1 review).

#### TC-06-T6: A staff member who never made an entry is not offered
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** No
**Role:** Board. **Tags:** S-NEVER before T1
- **Expected:** "ZZ Quiet Admin" is not in the Person list.
- **Don't assert:** —

#### TC-06-T7: On an empty log the Person filter has no people and doesn't break the page
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer on an empty emulator. **Tags:** —
- **Expected:** The Person control opens with no names (only its "all" choice, if it has one); the empty-log line stays; no error.
- **Don't assert:** wording of any empty Person list.

#### TC-06-T8: A staff member whose only entries are announcements is offered (S3)
**Priority** P3 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Board; S-ANNONLY posts. **Tags:** S3 entry (Live trigger) · ~~NG-4~~ **v1.2: unblocked (Q15 (d) A; REQ-006 r6, r6 scenario "Someone who has only posted announcements can be picked in the Person filter")**
- **Action:** S-ANNONLY (ZZ Announcer Only, no entries yet) posts an announcement.
- **Expected:** "ZZ Announcer Only" is offered in the Person list; picking shows "ZZ Announcer Only (Admin office) posted an announcement" and nothing else.
- **Don't assert:** —

## U. Lot suggestions and typed lots (v1.1: r5, G-10, G-13)

#### TC-06-U1: The board typing "Blk 5" is offered lots starting "Blk 5", with no owner names
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Board. **Tags:** r5 scenario G-10
- **Expected:** Suggestions include "Blk 5 Lot 1"; every suggestion is a lot label only; "ZZ Carlo Mendoza" and no other owner name or contact appears.
- **Don't assert:** how many suggestions show, or whether "Blk 50…" lots are included.

#### TC-06-U2: Typing a lot that isn't in the directory shows "Blk 99 Lot 1 isn't in the directory." and applies nothing
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Board. **Tags:** r5 scenario G-10
- **Setup:** No filter applied; first page of the whole log showing.
- **Action:** Type "Blk 99 Lot 1"; press Enter.
- **Expected:** "Blk 99 Lot 1 isn't in the directory."; the list and summary are unchanged; no empty-filter text appears.
- **Don't assert:** —

#### TC-06-U3: A typed lot is normalised before it is looked up
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** REQ-003 normalisation ("012" = "12", "12-a" = "12-A", Block "04" = "4")
- **Action:** Type "blk 05 lot 01" and press Enter; after A26, type "Blk 4 Lot 12-a".
- **Expected:** The first applies Blk 5 Lot 1 (14 entries); the second applies Blk 4 Lot 12-A. Neither shows "isn't in the directory."
- **Don't assert:** how the box re-displays the typed text.
- **Lane:** exclusive — asserts the 14 Blk 5 Lot 1 entries (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-U4: A relotted lot's old label, typed, is not in the directory
**Priority** P3 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Board. **Tags:** Live (after A26) · G-13
- **Action:** Type "Blk 4 Lot 12" and press Enter.
- **Expected:** "Blk 4 Lot 12 isn't in the directory."; to see that household's history the board picks "Blk 4 Lot 12-A" (J6).
- **Don't assert:** —

#### TC-06-U5: A deactivated household's lot is still offered and still filters
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Board. **Tags:** Live (after A5; REQ-003 "an inactive household keeps its lot")
- **Action:** With HH-7-1 deactivated, type "Blk 7 Lot 1" and pick it.
- **Expected:** Offered; its entries (including "deactivated Blk 7 Lot 1") show.
- **Don't assert:** whether the suggestion marks the lot inactive.

#### TC-06-U6: The board's lot look-ups read only `lots`
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Board. **Tags:** Staging note: request log · G-10
- **Action:** Type, pick, and type a missing lot.
- **Expected:** The board's reads go to `lots` and `auditLog` only; no read of `households` or `householdContacts` is attempted; the `lots` documents returned hold the household id and created date only.
- **Don't assert:** request count.

## V. Date range rules (v1.1: r5, G-11)

E12 (From after To) and E14 (only From) are revised in place in block E.

#### TC-06-V1: Only "To" set shows entries up to the end of that Manila day
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer, browser zones **Asia/Manila and UTC** (run in both). **Tags:** Seeded entry (LOG-EDGE plus an entry at Dec 1, 2026 23:59:59 and Dec 2 00:00:00 Manila) · (v1.1 review: two zones)
- **Action:** To Dec 1, 2026; From empty.
- **Expected:** Includes Dec 1 23:59:59 Manila and every earlier entry; excludes Dec 2 00:00:00 Manila.
- **Don't assert:** —

#### TC-06-V2: Neither date picker offers a day after today in Manila
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: controllable clock
- **Expected:** Today (Manila) is the latest selectable day in From and To; tomorrow is disabled.
- **Don't assert:** the picker's styling.

#### TC-06-V3: A typed date after today is refused with "Pick a date up to today." and the list doesn't change
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: controllable clock (never today's real date; v1.1 review)
- **Action:** Type tomorrow's Manila date in To.
- **Expected:** "Pick a date up to today."; the filter is not applied; the list and summary stay as they were.
- **Don't assert:** —

#### TC-06-V4: Just after Manila midnight, today is the Manila date, not the UTC one
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer, browser zones **Asia/Manila and UTC** (run in both). **Tags:** Staging note: clock at Dec 4, 2026 00:30 Manila (Dec 3 16:30 UTC); Seeded entry at Dec 4 00:10 Manila
- **Action:** Set From and To to Dec 4, 2026.
- **Expected:** Dec 4 is selectable (not refused as "after today"); the 00:10 entry shows.
- **Don't assert:** —

#### TC-06-V5: Clearing one date of a valid range keeps the other end
**Priority** P3 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry
- **Action:** Dec 1–Dec 31; clear To.
- **Expected:** The filter becomes "from Dec 1 to now" (as E14) without having to re-enter From.
- **Don't assert:** —

## W. Filters held for the visit; no live updates (v1.1: r5, G-14, G-16)

#### TC-06-W1: Filters are kept after visiting another page and coming back
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** Seeded entry · r5 scenario G-14
- **Action:** Filter by Lot Blk 5 Lot 1; open Approvals from the menu; open Activity log from the menu.
- **Expected:** Lot Blk 5 Lot 1 still applied; "Blk 5 Lot 1 · 14 entries"; the 14 entries show.
- **Don't assert:** scroll position or how many pages were loaded before leaving.
- **Lane:** exclusive — asserts "Blk 5 Lot 1 · 14 entries" (runs on a reset LOG-2300 dataset, or alone; v1.1 review Q3).

#### TC-06-W2: Every filter type is kept across the visit, not only the lot
**Priority** P3 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** Board. **Tags:** Seeded entry · G-14
- **Action:** Set Type, Person, From and To; open Dashboard; come back.
- **Expected:** All four still set and applied.
- **Don't assert:** —

#### TC-06-W3: The page address never contains a lot, a household id or a person
**Priority** P1 · **Type** Security · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** G-14, SA-001 §8.2
- **Action:** Pick a lot (by suggestion and by typing), a person, a type and dates; page twice; fail and retry the load; open from the board's QR alert (as Board).
- **Expected:** After every step the address bar and the history entries hold no lot label, lot key, household id, person name or uid. **(v1.2, NG-3 answered by r6)** nor the type, including after opening from the board's alert.
- **Don't assert:** —

#### TC-06-W4: Browser Back leaves the page instead of stepping through filter changes
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** G-14
- **Action:** From Dashboard open the log; change the lot filter twice; press Back; then Forward.
- **Expected:** Back returns to Dashboard (filters are not history entries); Forward returns to the log with the last filters still set.
- **Don't assert:** —

#### TC-06-W5: Sign-out resets all page state, so nothing is carried to the next staff member
**Priority** P1 · **Type** Security · **Layer** UI · **Writes** No
**Role:** S-TREAS, then S-ADMIN on the same browser. **Tags:** NG-6 (Sol Arch's recommended answer, asserted; v1.1 review: P2 → P1)
- **Action:** S-TREAS filters by Lot Blk 5 Lot 1 and Person, opens the Person and lot suggestions; signs out; S-ADMIN signs in and opens the log.
- **Expected:** S-ADMIN sees the whole log with no filters; no cached `auditActors` or `lots` results from S-TREAS's session are reused (they are read again); after sign-out, the app holds none of the previous page state (a full reload on sign-out is the simplest way).
- **Don't assert:** how the reset is done.

#### TC-06-W6: The open list doesn't change when another treasurer acts
**Priority** P2 · **Type** Concurrency · **Layer** Unit · **Writes** Yes
**Role:** S-TREAS reads; S-TREAS-2 writes. **Tags:** S3 entry for the approval (in S2, use a dues change) · r5 scenario G-16
- **Action:** S-TREAS has the log open; S-TREAS-2 approves a payment.
- **Expected:** S-TREAS's list, its order and the summary stay exactly as they were; no banner or badge appears.
- **Don't assert:** —

#### TC-06-W7: The new entry shows after a reload
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** S-TREAS. **Tags:** Continues W6 · G-16
- **Expected:** After reload the new entry is on top (filters cleared, P6).
- **Don't assert:** —

#### TC-06-W8: The new entry shows after changing a filter
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** S-TREAS. **Tags:** Continues W6 · G-16
- **Action:** Change Type to Payments (or Settings in S2) without reloading.
- **Expected:** The new entry is on top of the re-read list.
- **Don't assert:** —

#### TC-06-W9: The new entry shows after "Try again"
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** S-TREAS. **Tags:** Continues W6 · Staging note: block then unblock the query · G-16
- **Expected:** After the error and "Try again", the re-read list includes the new entry and keeps the filters (K5).
- **Don't assert:** —

#### TC-06-W10: The page holds no live listener on the log
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: read counter · G-16
- **Action:** Open the log; write 10 entries from another session; wait 1 minute.
- **Expected:** No reads by the open page during that minute.
- **Don't assert:** —

## X. Exploratory charters

#### TC-06-X1: 20 minutes settling a dispute from the log on a phone
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** No
**Role:** Board at 375 px. **Tags:** —
- **Charter:** "I paid in October and you never recorded it": find everything about one lot, one person, one month; try every filter combination (v1.1: Person, Type and Lot together; typed lots, missing lots, a relotted lot; one-ended date ranges), page deep, leave the page and come back, rotate the phone. Note anything slow, wrong or confusing. Time-box 20 min.

#### TC-06-X2: 15 minutes looking for personal data in entries
**Priority** P2 · **Type** Exploratory · **Layer** Manual (staging) · **Writes** Yes
**Role:** Admin office and treasurer making many edits; then reading raw `auditLog` documents. **Tags:** Staging note: admin SDK read
- **Charter:** Edit names, contacts, payee, instructions with personal-looking text; remove people; submit payments. Read every entry's raw fields. Time-box 15 min.

---

## Cases that hinge on open decisions

| Open item | Who decides | Cases |
|---|---|---|
| Admin office sees payment entries. **v1.2:** working default "all" (REQ-006 r6, Q1); D3 runs on it | HOA board, to confirm | D3 |
| Retention period (decision 3: never deleted until set) | Treasurer and DPO | None (nothing deletes entries in R1) |
| Cloud Audit Logs Data Access logging | Owner, later | None (R3: console edits outside the promise) |
| S3 writers (`payment.approved`, `rejected`, `voided`; `announcement.*`) | Already approved in S3 | A21, A22, A36, H5, M2–M8, T8, W6 (Seeded until S3 ships) |
| ~~REQ-046 `bill.adjusted`, `billing.bulkAdjusted`~~ | **v1.2: closed.** REQ-046 approved; writers ship in S2 | A24, A33 (Seeded until S2 ships, then Live) |
| `auditActors/{uid}` design (G-8) | Sol Arch to confirm | C7, D12, D13, S7, T1–T8, E9 |
| ~~New gaps NG-3, NG-4~~ | **v1.2: closed** by REQ-006 r6, REQ-011 r7, REQ-016 r7 (Q6, Q15) | P8, P10, W3, M2–M4, M8, T8 now assert in full |
| NG-5, NG-6, NG-7, NG-8 | BA | S3 (NG-5); W5 asserts the recommended answer (NG-6); M11 (NG-7); P11 (NG-8) |
| ~~REQ-014 decision 8 (board void alerts)~~ | **v1.2: closed** (approved; REQ-011 r7 decision 6) | P10 |
| REQ-013 r8 receipt settings (S3 writer) | Approved; ships in S3 | A41–A43, H10 (Seeded until S3) |
| Developer `actorUid` for scripts | Uncertain — design | T4 |

## Coverage summary

Counts are of live cases; retired ids are kept in place and not counted. "New" and "Changed" are against v1 (v1.1 draft plus the 2026-12-07 review fixes); "Changed" counts v1 cases only.

| Block | Scope | Cases | P1 | New | Changed | Retired |
|---|---|---|---|---|---|---|
| A | One sentence per action code | 37 | 8 | 13 | 13 | 0 |
| B | Saved together; shared helper; scripts and batched jobs | 14 | 8 | 6 | 6 | 0 |
| C | Nobody can change the log (and `auditActors`) | 7 | 6 | 1 | 0 | 0 |
| D | Who can read the log, `lots`, `auditActors` | 14 | 9 | 5 | 0 | 0 |
| E | Filters, counts, combinations, indexes | 21 | 6 | 7 | 11 | 0 |
| F | Pages | 7 | 2 | 0 | 2 | 0 |
| G | Manila time | 7 | 4 | 1 | 2 | 0 |
| H | No personal data | 9 | 6 | 2 | 1 | 0 |
| J | Unknown codes, S1 shape, stale names, relot | 9 | 2 | 3 | 2 | 1 (J3) |
| K | States | 8 | 4 | 2 | 2 | 0 |
| M | Announcements type (new) | 8 | 1 | 9 | 0 | 1 (M1, new in v1.1, merged into R6) |
| P | Navigation | 10 | 3 | 3 | 2 | 0 |
| Q | Usability, WCAG 2.2 AA, 375 px | 14 | 2 | 5 | 0 | 0 |
| R | Copy consistency | 6 | 0 | 2 | 0 | 0 |
| S | Data integrity | 9 | 3 | 5 | 2 | 0 |
| T | Person list from `auditActors` (new) | 8 | 2 | 8 | 0 | 0 |
| U | Lot suggestions and typed lots (new) | 6 | 1 | 6 | 0 | 0 |
| V | Date range rules (new) | 5 | 1 | 5 | 0 | 0 |
| W | Filters for the visit; no live updates (new) | 10 | 2 | 10 | 0 | 0 |
| X | Exploratory charters | 2 | 0 | 0 | 0 | 0 |
| **Total** | | **211** | **70** | **93** | **43** | **2** |

213 ids in all (211 live + J3 and M1 retired). P1: 47 in v1, 63 in the v1.1 draft, **70** after the review fixes (23 new P1s over v1: 16 in the draft, then B10, B11, B12, E21, G7, S8 new and W5 raised to P1; none lowered).

**v1.2 (2026-12-13):** 13 new cases (A +6, D +1, H +2, M +3, P +1), so **224 live, 73 P1**, 226 ids in all (J3, M1 retired). Blocked: **0** (was 3). Per-block detail is in "Re-alignment (2026-12-13)". The table above is the v1.1 count. **After the review fixes: 223 live, 73 P1, 0 blocked, 3 retired (P10 retired, PB-6).**

By stated type: integration 51 · security / role 38 · boundary 23 · data integrity 20 · UI/UX 14 · happy path 14 · usability 13 · navigation 13 · negative 8 · stale reference 7 · concurrency 3 · back-compat 3 · responsive 2 · exploratory 2.

## v1.1 change log (for QE)

Source moved from REQ-006 **r4** to **r5** (gap answers G-1 to G-16; the S3 BA's Announcements type, TC-16 G-7), with follow-ups REQ-002 r4, REQ-003 r5, REQ-007 r5 (G-4, G-5, G-19) and REQ-011 r5. No new owner decision.

**Layers.** v1 was never triaged, so **every case, new, changed or untouched, is `TBD — QE`**. QE triages all 211 live cases.

**Retired (1), id kept, never reused:**
- **J3** "An entry in the pre-helper shape still shows": G-12 says no old-shape entries will exist (helper built in S1 with `setRole`, staging reset before S2; the screen renders only the r3 shape plus the fallback). Replaced by **J8**. Fixture LOG-OLDSHAPE retired with it.

**Changed: expected result now follows r5's answer (gap tag removed)** (30):
- G-1 board menu: P2 (now asserts the order in S2 and S3).
- G-2 sentences: A7 (reactivate only), A10 (replaced only), A19 (opening only), A22 (rejected sentence with ref ending; void split to A36), A23 (minor correction named), A24 (sentence asserted), H6 (sentence moved to A25), B5 (full code list and type per code), B4 (owner name, instructions and announcement text added to refused fields).
- G-2/G-3 invitations: A8 ("by email"), A9 (20 entries, one per household; P3 → P2).
- G-4 / G-5 settings: A14 (values shown), A15 (account label with values; instructions split to A29).
- G-6 copy: E4 ("1 entry"), K3 (date range now in the setup), K6 ("No activity matches these filters."; P3 → P2).
- G-7 types: E6.
- G-8 Person list: E9 (from `auditActors`).
- G-9 combinations: E10 (now Happy path: results, not refusal).
- G-10 lot suggestions: E11 (treasurer half; board half is U1).
- G-11 dates: E12 (message of record, list unchanged), E14 (only From; P3 → P2; only To is V1).
- G-13 relot: J6 (REQ's Blk 4 Lot 12 → 12-A example; each entry keeps its label).
- G-14 filters: P6 (reload clears; P3 → P2).
- G-16 no live updates: E3, F5.
- Other r5 reasons: B7 (REQ-016's trigger is the one S3 trigger writer), S2 (one entry per changed field, REQ-007 G-4), S3 (S1 and S2 codes; NG-5).

**New (79), Layer `TBD — QE`:**
- A25–A36: owner name, relot, contact email and phase labels, invite cancelled, instructions field only (P1), QR set up, start at zero, go-live, bulk correction, the no-fallback sweep over all 30 codes (P1), one slip = one entry, void.
- C7 (`auditActors` writes refused, P1) · D10–D13 (`lots` read by the board, P1; refused for guard and homeowner; `auditActors` read, P1 both ways).
- E15–E19: "3 entries" / "1 entry" without a lot; Person + Type + Lot with dates (P1) and without; the eight indexes.
- H8 (instructions text not stored, P1), H9 (payee values stored) · J8 (S1 entries carry the helper shape; lane exclusive), J9, J10 (relot summary and suggestions) · K7 ("… yet.", P1), K8 · P8 (board QR alert opens the log filtered to Settings), P9 · Q10–Q14 (date and lot messages, combobox, date maximum, Person list on a phone) · R5 (no "Recent activity" card, G-15), R6 (Type options) · S5 (payee + instructions = two entries, P1), S6 (no-change save, no entry), S7 (`auditActors` atomic with the entry).
- New blocks: **M1–M9** Announcements type (M6 no title or message, P1) · **T1–T8** Person list from `auditActors` (T2 homeowners never listed, T3 former staff, both P1) · **U1–U6** lot suggestions and typed lots (U1 P1) · **V1–V5** date rules (V4 Manila "today" after midnight, P1) · **W1–W10** filters for the visit and no live updates (W3 address never holds a lot, household id or person, P1).

**Plan sections changed:** Status, Source, Depends-on, Environment; fixtures HH-7-1, HH-2-7, S-EXADMIN, S-NEVER, LOG-ANN added and LOG-2300 extended; register rows 2, 8, 9, 14 updated and 15–17 added; new "Which summary or empty text shows" enumeration; write-path enumeration gains the S3 trigger and `auditActors`; smoke items 2 and 4; acceptance table rows for every `@r5-new` scenario and the Announcements rule; regression gains the S1 helper, `auditActors`, `lots`, REQ-007 and REQ-016 items; failure-pattern and scenario-type lists updated.

### Review fixes, 2026-12-07 (QA peer review "Pass with fixes"; Sol Arch "Supports with fixes")

The lists above describe the v1.1 draft. This section adds what the two reviews changed; the coverage summary counts both.

**Must-fix, QA peer review:**
- **Q1 fixture clash:** A3 now adds a fresh lot, Blk 8 Lot 3 (HH-8-3). A18 is split, and late bill and skip move to Blk 6 Lot 4 / Blk 6 Lot 5 (HH-6-4, HH-6-5). No Live case writes about HH-8-2, so E4's "1 entry" holds.
- **Q2 renumbered lot:** E10, E17 and E18 filter on Blk 5 Lot 1, which is never renumbered. LOG-2300 now states Paolo's 4 Households entries on it, 2 of them on Dec 3.
- **Q3 shared-log counts:** `**Lane:** exclusive` (or a reset LOG-2300 dataset) added to E1, E2, E3, E8, E15, E16, F3, K6, M5 and M9. The same was done for E10, E12, E17, E18, U3 and W1, which count the same figures.

**Must-fix, Sol Arch:**
- **A1 indexes:** the emulator ignores composite indexes. E10, E17 and E18 now run on `hoa-portal-staging`. New **E20** is a builder check: every query has an index entry. New **E21** (P1) runs all 8 combinations on staging, with and without dates and with `count()`.
- **A2:** E19 now expects **7** composite indexes, plus no exemption that turns off the automatic (`at` desc) index.
- **A3 scripts:** B6 now searches the whole repo, scripts included. New **B9**: each script calls the helper in its own batch, with the `auditActors` upsert. New **B10** (P1): a refused publish leaves the notice pointer unmoved. T4 now asserts one developer `actorUid` across `role.set`, `privacy.published` and `billing.goLive`, tagged Uncertain — design.
- **A4 batched jobs:** new **B11** (P1) covers a run that fails part-way: no `billing.run` entry. New **B12** (P1): after `continueBillingRun` there is exactly one entry, written in the transaction that completes the run. New **B13** (`import.completed`) and **B14** (`billing.opening`) cover the other batched jobs.

**Should-fix:**
- **NG-6:** W5 now asserts that sign-out resets all page state, including cached `auditActors` and `lots` reads (P2 → P1).
- **NG-3:** Sol Arch's recommendation is recorded on P8. New **P10** covers the board's void alert opening the log filtered to Payments, conditional on REQ-014 decision 8.
- **NG-5:** S3 allows a null `targetId` for bulk codes, and asserts `announcement` once NG-5 is answered.
- **NG-1 and NG-2:** reclassified as housekeeping. K3 and K7 assert without a hedge, and P2 drops its hedge.
- **M4 and T8:** whether a trigger can see who deleted an announcement, and whether trigger entries update `auditActors`, are added to NG-4. Both cases now hold back on those points.
- **B5:** adds `bill.adjusted`, `billing.bulkAdjusted` and the S3 codes.
- **B1, B2, S7:** failures are injected through a fake transaction or stub, with no test-only switch in shipped code. A block note under B states this.
- New **S8** (P1): when the second of two settings entries is refused, nothing lands. New **S9**: two saves at once still give one entry per change.
- **T5 and J4:** the new name shows only from the person's next entry. A developer rename works the same way. T5 holds back on the list name before that next entry.
- New **D14**: claim and `staff/{uid}.role` differ → `auditActors` read refused.
- **Dates:** new **G7** (P1) tests the Manila day-range rule as a plain function, with "today" passed in. E14, G4, G5, V1 and V4 now run in both Asia/Manila and UTC. V3 and Q13 run on the controllable clock.
- **One behaviour per case:** M1 is retired and merged into R6 (P3 → P2). A18 is split into A18 and **A37**. The no-live-update halves of E3 and F5 are dropped; W6 owns that rule.
- **Derived figures:** A17 and A19 now derive their counts and totals from the fixture, not 623 / ₱1,121,400.00 / 610.

**Added in review (14):** A37, B9–B14, D14, E20, E21, G7, P10, S8, S9. **Retired in review (1):** M1. **v1 cases changed in review (13):** A3, A17, A18, B1, B2, B6, E1, E2, E8, F3, G4, G5, J4. v1.1-draft cases revised in review: E10, E12, E14, E15–E19, K7, M4, M5, M9, P8, R6, S3, S7, T4, T5, T8, U3, V1, V3, V4, W1, W5, Q13. Fixtures added: HH-8-3, HH-6-4, HH-6-5. The write-path enumeration gains rows for scripts and batched jobs.

**Cross-references (no second test):** TC-16 owns when announcement entries are written and the nightly missing-entry check (M-block owns sentence, type, no text, replay). TC-07 owns the settings save; S5, S6, A14, A15, A29, A30 only read its entries. TC-03 owns the full `lots` rules matrix; D10, D11 guard the board widening. TC-04-K6, T4 check invite entries at data level; A8–A10, A28, A35 own their sentences.

## Re-alignment (2026-12-13)

**Sources:** REQ-006 r6 (approved 2026-12-13); R1-BLOCKED-CASES-PROPOSALS Q1, Q6, Q11, Q15 (owner: "Accept all (Recommended)"); R1-REQ-REVISIONS-SOL-ARCH-REVIEW (MF-5, MF-7, MF-9, ruling (b)); REQ-046 r3.1 and REQ-008 r7.1 (SR3-8: `billing.lateBill` payload); REQ-002 r5 (role names, `setRole`), REQ-011 r7 (decisions 6, 9; route `activityLog`), REQ-013 r8 (`saveReceiptSettings`), REQ-016 r7 (soft delete, trigger). No case rests on Q14, Q21 or Q24. D3 rests on REQ-006's own working default (admin office reads payment entries; HOA board to confirm).

**Counts:** before 211 live · 70 P1 · 3 Blocked (M8, T8, P10) · 2 retired. After **224 live · 73 P1 · 0 Blocked · 2 retired · 13 new**. After the review fixes: **223 live · 73 P1 · 0 Blocked · 3 retired** (see "Review fixes").

| Case | What happened |
|---|---|
| M8 | **Unblocked** (Q15 (b)): asserts no link, Layer kept |
| T8 | **Unblocked** (Q15 (d)): asserts the Person list entry; fixture changed to S-ANNONLY so T1/T6's S-NEVER stays clean |
| P10 | **Unblocked**, Planned (S3 writer) (Q6): void alert unconditional; NG-3 half now asserted |
| D3 | Held part released (Q1): every type, payment entries included (working default for the board) |
| P8, W3 | Held part released (NG-3 answered): in-memory hand-over, nothing in the address |
| M2, M3, M4 | Held part released (NG-4 (a), (c) answered): "Name (Role)"; M4 names the deleter |
| A24, A33 | Rewritten tags: REQ-046 approved; Seeded until S2 ships, then Live. Minus-sign hedge dropped: both assert the true minus "−" (QE finding 3). Layer kept |
| A34, B4, B5, B7 | Changed: rows added for r6 codes, payloads and the trigger exception; Layer kept |
| D15 | **New** (P1): removed admin with a valid token refused on the log and `auditActors` |
| A38 | **New**: `role.set` "changed … from … to …" (Q11) |
| A39, A40 | **New**: late bill "· 1 correction left out …", plural and no-suffix boundary |
| A41, A42, A43 | **New**: receipt title, BIR line on / off, TIN and address sentences (MF-7) |
| H10, H11 | **New** (P1 both): TIN and address stored as field names; late-bill entry holds run ids, never the note |
| P11 | **New**: each handed-over type (`payments`, `billing`, `roles`, `settings`) picks its Type filter on route `activityLog` |
| M10, M11, M12 | **New**: trigger actor from `auditActors`; "Former staff member"; entry dated by the change (MF-9) |

**Not added here (belongs elsewhere):** that each board notice carries route `activityLog` and its type, and the role-change and correction notices themselves (TC-11, TC-02, TC-46); when the announcement trigger fires and its `annpost_` notices (TC-16; M10–M12 cover only the audit helper side, so TC-16 should not repeat them); the receipt settings save and its refusals (TC-13).

**New gaps for the BA:** NG-7 (how "Former staff member" with a null role reads), NG-8 (a handed-over type outside the allow-list). NG-5 stays open.

QE: the new and rewritten cases carry `TBD — QE`; triaged cases keep their Layer. The QE triage section below is v1.1's and is not edited by QA.


### Review fixes (2026-12-13)

Reviews: QA peer review A (PA-n) and B (PB-n), Sol Arch (SA-n), under the coordinator's fix plan (its keeper table wins).

| Finding | What was done |
|---|---|
| PB-3 | H11 tagged as the owner of the `billing.lateBill` payload and log line; TC-46-M18 keeps only which runs are left out |
| PB-6 | **P10 retired** to P8 (the one browser end to end), TC-11-E11 (route and type) and P11 (type applied); acceptance and regression rows updated |
| PB-18 | D15 limited to `auditLog`; the `auditActors` half is D13's. Title changed |
| PA-3 | A41, A42, A43, H10 tagged **Keeper**; TC-13-H38 to H40 retire to them. The actor reads "Name (Role)" per REQ-006 (TC-13 raises the REQ-013 copy gap) |
| PA-4 | M10, M11, M12 tagged **Keeper**; TC-16-P5, P6, P9 retire to them. M11 still holds the null-role rendering on NG-7 |
| SA-16 | D15: Sol Arch suggests a rules-test layer; noted, Layer left to QE |
| SA answer 13 | Added to NG-5 and NG-8 ("Sol Arch answers"); both stay open for the BA |

**Counts after the review fixes:** 223 live · 73 P1 · 0 blocked · 3 retired (P10 added; P10 was P3) · 13 new.
## Requirement gaps for the BA

### G-1 to G-16 (raised in v1): all answered by REQ-006 r5

Every v1 gap is answered in REQ-006's "r5 gap answers (TC-06)" and logged in GAP-ANSWERS-TC-05-11; none needed an owner decision. Each row below keeps the v1 question and adds the answer in brief.

| # | Gap (v1) | Where it bit | Answered (r5) | Cases now |
|---|---|---|---|---|
| G-1 | Board's R1 menu has no Settings to sit after | P2, smoke 2 | **Answered:** Dashboard, Collections, (Announcements from S3), Activity log (REQ-002 r4) | P2, P9, smoke 2 |
| G-2 | No sentence for several S1/S2 codes | A7, A10, A19, H6 | **Answered:** sentence and type table for every R1 code; it wins over the older table | A7, A10, A19, A22–A36, H6 |
| G-3 | "printed 20 invite slips": one entry or one per household? | A9 | **Answered:** one `invite.created` per household with its channel; bulk example withdrawn | A8, A9, A35 |
| G-4 | Payee change with or without values | A14 | **Answered:** REQ-007 wins; payee name and account label with old and new values | A14, A15, H9, S5 |
| G-5 | Instructions text in `before`/`after` | A15 | **Answered:** field name only | A29, H8, B4, S5 |
| G-6 | "1 entry" and empty text without a lot | E4, K6 | **Answered:** "1 entry"; "No activity for {lot} yet."; "No activity matches these filters." | E4, E15, E16, K3, K6, K7, K8, M9 |
| G-7 | Type group for five codes | E6 | **Answered:** fixed per code (member/redeem: Invitations; import: Households; opening, start-at-zero, corrections, go-live: Billing) | E6, B5 |
| G-8 | Person options; removed staff; developer | E9 | **Answered:** `auditActors/{uid}` kept by the helper, includes former staff and the developer (Sol Arch to confirm) | E9, C7, D12, D13, S7, T1–T8 |
| G-9 | Missing index combinations | E10 | **Answered:** three indexes added; no combination refused | E10, E17–E19 |
| G-10 | Board lot suggestions; typed lot | E11 | **Answered:** from `lots` (no names), now board-readable; typed lot normalised, looked up, refused with "{lot} isn't in the directory." | E11, D10, D11, U1–U6, Q11, Q12 |
| G-11 | Date rules | E12, E14 | **Answered:** Manila whole days, inclusive; one end allowed; nothing after today ("Pick a date up to today."); "The From date is after the To date." under To | E12, E14, V1–V5, Q10, Q13 |
| G-12 | Old-shape S1 entries | J3 | **Answered:** none will exist; helper built in S1 with `setRole`; staging reset before S2 | J3 retired; J8 |
| G-13 | Relotted household's filter, search, summary | J6 | **Answered:** filter by household id, both labels' entries under the current label, each keeps its own; old label not in `lots` | A26, J6, J9, J10, U4 |
| G-14 | Filters across reload; in the address? | P6 | **Answered:** in memory for the visit, cleared on reload, never in the address | P6, W1–W4 (W5 is NG-6) |
| G-15 | Dashboard "Recent activity" card | Regression | **Answered:** not built in R1; returns with story 25 (R2) | R5, smoke 4 |
| G-16 | Live updates | E3, F5 | **Answered:** none; read on open, filter change, paging, retry | E3, F5, W6–W10 |

### New items found in v1.1 (NG-1 to NG-6)

Updated 2026-12-07 after the QA peer review and Sol Arch's review. NG-1 and NG-2 turned out to be answered by REQ text already, so they are **housekeeping** (wording to tidy), not gaps. NG-3 to NG-6 stay open for the BA; Sol Arch's recommended answers are recorded, and W5 asserts NG-6's.

| # | Item | Status | Where it bites |
|---|---|---|---|
| NG-1 | The approved scenario "Nothing matches the filters" picks only a lot and expects "… in this period."; the copy of record (REQ-006 "Empty filter" and "Empty filter, lot without dates") and r5 outline rows 3 and 4 settle it: with dates "in this period", without dates "yet". | **Housekeeping.** Ask the BA to tag the old scenario `@r5-changed` and give it a date range. K3 and K7 assert without a hedge | K3, K7 |
| NG-2 | REQ-006 r5's G-1 scenario says "Dashboard, Collections and Activity log, in that order"; REQ-002 r4 (line 41) puts Announcements between Collections and Activity log from S3. | **Housekeeping.** Answered by REQ-002 r4 and G-1; P2 asserts both sprints. The BA may reword the scenario | P2, smoke 2 |
| NG-3 | **How an alert sets the Type filter.** The board's QR alert opens the log "filtered to Settings" (REQ-007 G-19, REQ-011 r5), and, if REQ-014 decision 8 is approved, the board's void alert opens it filtered to Payments (REQ-011 lines 82 and 225). G-14 says filters never go in the page address. | ~~**Open.**~~ **v1.2: answered** (Q6; REQ-006 r6, REQ-011 r7 decision 9): handed over in memory through the router, route `activityLog`, nothing in the address, a reload clears it. Was: Sol Arch recommends: the type is handed over in memory through the in-app router; a reload clears it; only if an alert ever arrives from outside the app may `type=settings` (or `type=payments`) go in the address, and nothing else. W3 stays as written | P8, P10, P11, W3 |
| NG-4 | **Announcement entries (REQ-016 / TC-16).** (a) REQ-016 writes "{name} posted an announcement"; REQ-006's copy of record uses "Name (Role)". (b) REQ-016 says each entry opens the announcement for staff; REQ-006 log entries are plain sentences (Option B out of scope), and a deleted announcement can't be opened. (c) A trigger can't tell **who deleted** an announcement unless the delete is soft (a `deletedBy` field set before removal) or goes through a callable. (d) Do trigger-written entries update `auditActors`? | ~~**Open**~~ **v1.2: answered** (Q15; REQ-006 r6, REQ-016 r7): (a) "Name (Role)"; (b) plain sentence, no link; (c) soft delete with `deletedBy`; (d) yes, in the trigger's own transaction | M2–M4, M8, T8 |
| NG-5 | `targetType` has no value for `announcement.*` entries. | **Still open in v1.2.** REQ-006 r6's Data changes row still lists `payment`, `bill`, `household`, `settings`, `invite`, `role`, `privacy` only. Sol Arch recommends adding `announcement`; S3 asserts it once answered, and already allows a null `targetId` for bulk codes **Sol Arch answers (answer 13):** "add `announcement` to `targetType` …; `targetId` is the announcement id, and it may point at a deleted document." Open for the BA. | S3 |
| NG-7 | **(v1.2, new)** REQ-006 r6 (MF-9) sets `actorName` "Former staff member" and `actorRole` null when neither `staff/{uid}` nor `auditActors/{uid}` exists, but the sentence table builds `{actor}` as "Name (Role)" and says nothing about a null role. Does the entry read "Former staff member posted an announcement" (no brackets)? | **Open** (BA). Suggested: no brackets when the role is null | M11 |
| NG-8 | **(v1.2, new)** REQ-011 r7 gives the type hand-over an allow-list (`payments`, `billing`, `roles`, `settings`), but neither REQ-006 r6 nor REQ-011 r7 says what the log does with a type outside it (an older notice, a future type). | **Open** (BA). Suggested: open the log unfiltered, as a reload does **Sol Arch answers (answer 13):** "the router validates the handed-over type against REQ-011's allow-list, and anything else opens the log unfiltered (the reload behaviour)." Open for the BA. | P11 |
| NG-6 | Does sign-out end "the visit"? On a shared office computer the next staff member could open the log filtered to the previous person's lot or person. | **Open, recommended answer asserted.** Sol Arch: sign-out must reset all page state, including cached `auditActors` and `lots` reads (a full reload is simplest). W5 is now P1 and asserts this | W5 |

**No new failure pattern** beyond the owner's table was found.

---

## QE triage

*QE-owned. Triaged 2026-12-07 against TC-06 v1.1 (owner-approved 2026-12-07, merge `95d70ac`; REQ-006 r5; SA-001 r3 Final with the follow-ups not yet folded in). v1 was never triaged, so this is the first triage of all 211 live cases. QA owns everything above this line. QE changed only:*

- *the **Layer** field of the 211 live cases (the retired J3 and M1 keep `TBD — QE`, no layer);*
- *the Tags line of B6, E19, E20, E21, H4 and J8, which gained `Provisional — design (QE triage, finding 1)`;*
- *a short **Layer legend (QE)** pointer above block A (the plan had none).*

### Shape

| Layer | Cases | Of the 209 automated | Blocked | Part held | Notes |
|---|---|---|---|---|---|
| Unit | 102 | 49% | 1 (M8) | 5 (F4, M2, M3, M4, S3) | 11 modules, see *Unit scenarios for Dev*; 8 tagged `exclusive` (moot at Unit, kept) |
| API | 75 | 36% | 1 (T8) | 1 (D3) | 70 on the emulator, **5 on staging** (E10, E17, E18, E21, J8); R3 is a cross-reference to C1–C6 (no new test); 8 `exclusive` |
| UI | 31 | 15% (14.7% of the 211 live) | 1 (P10) | 2 (P8, W3) | **5 in the `mobile` project** (Q1, Q2, Q4, Q12, Q14; P2 also runs its drawer half there); 2 `exclusive` (E2, W1) |
| Journey | 1 | <1% | 0 | 0 | A20: homeowner submits → treasurer's log shows "Blk 5 Lot 1 submitted ₱1,800.00 (ref ending 9554)" with its Manila time |
| Manual | 2 | — | 0 | 0 | X1 charter; X2 charter on staging (Admin SDK read) |
| **Total** | **211** | | **3** | **8** | **205** runnable once the app exists (4 of them only from S3: H5, M6, M7, P7); 28 provisional; 18 `exclusive` |

**UI is 31 of 211 (14.7%)**, inside the 15% target (TD-004), with no excess to justify. The plan was written screen-first (most cases say "the treasurer opens the Activity log"), but nearly all of it is rules a plain function or the emulator can prove:

- the sentence per code;
- the summary and empty-state text;
- the Manila day range and display time;
- the query builder and its indexes;
- the pager and the read-only re-read rules;
- the rules on `auditLog`, `auditActors` and `lots`.

Unit carries half the plan.

### Status rules applied

- **Planned** is the default: REQ-006 r5 answered G-1 to G-16, so no case waits on a v1 gap.
- **Blocked (3):**
  - M8 waits on NG-4 (b). With "not a link" held, nothing else can be asserted;
  - T8 waits on NG-4 (d), whether trigger-written entries update `auditActors`;
  - P10 waits on REQ-014 decision 8 (board void alerts exist only if approved). It also needs the S3 writer, and its address half is NG-3.
- **NG-n part held (8):** these are automated now without the held part.
  - D3: the board question on whether the admin office sees payment entries. The listing half runs now;
  - M2, M3, M4: the role in brackets, NG-4 (a). M4 also holds who deleted, NG-4 (c);
  - P8: the in-memory hand-over, NG-3;
  - W3: whether Type may appear in the address, NG-3;
  - S3: `targetType` for announcements, NG-5;
  - F4: whether the 50-entry case shows a button, an open Dev confirmation.
- **W5** asserts Sol Arch's recommended NG-6 answer as QA wrote it. It is **Planned**, and moves if the BA answers otherwise.
- **Provisional (28):** rests on Sol Arch's REQ-006 review, which SA-001 doesn't carry yet (RELEASE-PLAN follow-ups).
  - *Provisional — design* (15): A1, B1–B5, H2, H3, S3, and the six QE tagged (B6, E19, E20, E21, H4, J8);
  - *Sol Arch to confirm*, `auditActors` (G-8) (13): C7, D12, D13, E9, S7, T1–T8. T4 is also *Uncertain — design*: the developer `actorUid` for scripts.
- **S3 (4, Planned, run from S3):** H5 and M6 need the Live writers of REQ-012, REQ-014 and REQ-016. M7 needs REQ-016's trigger, and P7 needs REQ-017. Their S2 halves are already elsewhere:
  - B4 refuses `reason` and announcement text at Unit;
  - the sentences A21, A22, A36 and M2–M4 are Unit and run now.
- **Seeded entries are made with the helper's own `buildAuditEntry`**, the pure half of the helper, never hand-written JSON. Seeds and Unit fixtures then share the writers' shape.
- **`exclusive` stays exclusive at every layer.** At API and UI the spec runs alone on a reset LOG-2300 (files named `*.exclusive.spec.js`). At Unit, nothing is shared, so the lane holds by construction. The tag stays in the map.

### Where the cases went, and why

- **Unit (102).** Rules with no server in the way:
  - **every sentence** (A1–A8, A10–A19, A21–A34, A36, A37, J1, J7, M2–M4, R2), through one `entrySentence(entry)`. The "Live entry" tag says how the entry is made. The case asserts the words, and the plan says a case "does not re-prove the writer". Each writer's plan proves its entry's fields at API (see Overlaps). A34 is the sweep over all 30 codes;
  - **the catalogue** of code → type, target type and allowed fields: B3–B5, plus the Type filter's mapping (E6, M5) and its option list (R6). S3's four fields come from `buildAuditEntry`;
  - **server time** (B8): the helper takes `at` from an injected server-time port and ignores any client value. The wrong-clock laptop can't reach a callable's timestamp;
  - **Manila dates**, run in Asia/Manila and UTC:
    - the display time: G1, G2 (G2 also in America/Los_Angeles, as written), G3;
    - the day range: G7 is the table; E14, V1, G4, G5 and G6 are rows of the same parametrised test, each reporting its own id;
    - "today": V2, V4;
  - **summary and empty-state text** from the G-6 enumeration (E4, E15, E16, J9, K1, K2, K3, K6, K7, K8, M9), the board note (R4) and M8's row model;
  - **the query builder** (F7, S4) and **its index match**. E20 enumerates every builder state against `firestore.indexes.json`. E19 reads the same file;
  - **the log controller** with an injected data port and clock:
    - date refusals that leave the list alone (E12, V3) and V5;
    - clear (E13);
    - first page, button and edge counts (F1, F4) and the in-flight guard (F6);
    - retry keeps the filters (K5);
    - filter memory (W2);
    - re-reads on exactly open, filter change, paging and retry, and never on an outside write (E3, W6–W9);
  - **lot search** with an injected timer and `lots` port (E11, U2), reusing TC-03's `shared/domain/lotKey.js` normaliser (U3);
  - **Person options** from `auditActors` documents (E9, T7);
  - **menu and route rules** (P3, P9) and copy (R1, R5). Smoke items 3 and 4 are their screen checks;
  - **source checks** (B6, B7, W10), following TC-02-L4's `source-checks.test.js`:
    - only the helper writes `auditLog` or `auditActors`, across the whole repo, scripts included;
    - only REQ-016's trigger writes an entry;
    - the activity-log feature never calls `onSnapshot`.
- **API (75).** What rules, functions, scripts and Firestore queries decide:
  - **rules:** C1–C7 and D1–D14 (R3 is the C-block, no new test);
  - **saved together:** B1, B2 and B11–B14, with S7 and S8. These run in-process against the emulator, with the collaborator stubbed by a module mock, so the shipped code carries no switch (block B's note);
  - **scripts:** B9 and B10;
  - **one entry per change:** A9, A35, S2, S5, S6, and S9 (concurrency);
  - **what entries store:** H2–H9;
  - **real queries on the seeded log:**
    - E1, E5, E7, E8;
    - the cursor across equal timestamps, F3 (`exclusive`);
    - a write between pages, F5;
    - the relotted household's entries, J6;
  - **write-time copies:** J4, J5;
  - **`lots` after a relot and a deactivation:** J10, U4, U5;
  - **`auditActors` contents:** T1–T6, T8;
  - **the board's look-ups touch only `lots`:** U1, and U6, run as the board through the page's own data module, so a stray `households` read is refused by D10's rule;
  - **the announcement trigger:** M6, M7 (S3);
  - **the environment-wide personal-data sweep:** S1 (`exclusive`, runs last).
  - **API (staging) (5):** E10, E17, E18 and E21 need the composite indexes, which the emulator ignores. J8 checks staging's own data at S2 start.
- **UI (31).** What only a browser shows:
  - **the result is displayed:** the filtered list with its summary (E2), page 2 appended in place (F2);
  - **an unknown code doesn't stop rendering**, with no page error (J2);
  - **the load-failure screen** with the network blocked (K4);
  - **no personal data on the page** (H1, the one screen check for block H);
  - **navigation:** P1, P2, P4, P5, P6, P7, P8, P10, W1, W4;
  - **security only the browser shows:** the address and history (W3), and sign-out on a shared computer (W5);
  - **usability:** Q3, Q5–Q11, Q13. Q13 runs in both browser zones with Playwright's clock;
  - **`mobile`:** Q1, Q2, Q4, Q12, Q14.
- **Journey (1):** A20. It is the only flow where a person outside the staff writes an entry, so it's the one end-to-end check for the log.
- **Manual (2):** X1, X2. They are charters, so nothing can automate them.

**Why some cases are not at UI.** QA wrote K5, E12, U2 and V3 as screen behaviour. Each is a controller rule: the filters are kept, the list is left alone, nothing is applied. So each is Unit. Their screen halves are K4, Q10, Q11 and Q13, which prove the message is shown, tied to its field and announced. S4 and W10 asked for a staging read counter. Their claims ("about 50 reads and a `count()`", "no live listener") are properties of the builder and of the data module, so they are Unit, and the read counter isn't needed.

### Legend

| Layer | Meaning here | Owner |
|---|---|---|
| **Unit** | Vitest on a plain module: no DOM, no Firebase, no network, no clock read. Covers the catalogue, the entry builder, sentences, Manila dates, view state, the query builder, the controller, lot search, Person options, menus and source checks | Dev writes, QE reviews |
| **API** | Auth, Firestore and Functions emulators. Covers `@firebase/rules-unit-testing`, callables, in-process function tests with stubbed collaborators, developer scripts pointed at the emulator, and Admin SDK reads of function-only collections. No browser | QE |
| **API (staging)** | The same kind of test on `hoa-portal-staging`, for composite indexes and staging's own data | QE |
| **UI** | Playwright against the emulator-backed app. *(mobile)* rows run in the `mobile` project at 375 px | QE |
| **Journey** | One end-to-end path that crosses layers on purpose (A20) | QE |
| **Manual** / **Manual (staging)** | Exploratory charters | QE |

| Status or tag | Meaning |
|---|---|
| **Planned** | Automatable once the app exists |
| **Planned (S3)** | Runs once the S3 writer ships; its S2 half is elsewhere (named in the row) |
| **Blocked: …** | Waits on the named open item; not automated until it closes |
| **NG-n part held** | Automated now without the part the NG (or named item) holds |
| *provisional* | Rests on Sol Arch's REQ-006 review or the `auditActors` design, not yet in SA-001 |
| `exclusive` | Asserts a log-wide figure: runs alone on a reset LOG-2300 (moot at Unit) |
| **two zones** | Run with `TZ=Asia/Manila` and `TZ=UTC` (Unit) or both browser `timezoneId`s (UI) |

### Unit scenarios for Dev

Dev writes these with the feature, and QE reviews them against this list. Paths follow SA-001 r3 §9 (`shared/domain/`, `web/src/features/…`, `functions/src/…`); the activity-log folder is anticipated as `web/src/features/activity-log/`.

**Mutation check, every module:** deliberately break the code and at least 85% of the breaks must be caught. The named breaks are the minimum.

| Module (anticipated) | Cases | Seam it needs | Mutation check (minimum breaks) | Two zones |
|---|---|---|---|---|
| `shared/domain/auditCatalogue.js` | B5, E6, M5, R6 | One table, code → `type`, `targetType`, allowed fields, bulk flag, sentence key. Imported by the helper **and** the screen | Move a code to another type; drop a field from an allow-list; reorder the Type options | — |
| `functions/src/audit/audit-entry.js` (pure half of `audit.js`) | B3, B4, B8, S3 | `buildAuditEntry({ code, fields, actor, serverTime })` → `{ entry, actorUpsert \| null }`, or a refusal. `serverTime` is injected. The Firestore write stays in `audit.js` | Accept an unknown code; accept one unlisted field; take a client `at`; return an `actorUpsert` for a homeowner; allow a null `targetId` on a non-bulk code | — |
| `web/src/features/activity-log/sentence.js` | A1–A8, A10–A19, A21–A34, A36, A37, J1, J7, M2, M3, M4, R2 (40) | `entrySentence(entry)` → text, using `shared/domain/money.js` and `dates.js`. Fixtures built with `buildAuditEntry` | Swap actor and lot; drop "(ref ending"; print `before`/`after` for instructions or contact fields; "₱0.00" for null; "1 entries"; lose the fallback for an unknown code | — |
| `shared/domain/dates.js` (Manila range and display) | G1–G7, E14, V1, V2, V4 | `manilaDayRange({ from, to, today })`, `manilaToday(now)`, `formatEntryTime(at)`. "Today" and "now" passed in (TD-005) | `<=` → `<` at the end; end at 00:00 instead of 23:59:59.999; drop the +08:00; read the process zone; "12:00 PM" for midnight | **Yes:** Asia/Manila and UTC (G2 also America/Los_Angeles) |
| `web/src/features/activity-log/view-state.js` | E4, E15, E16, J9, K1, K2, K3, K6, K7, K8, M9, R4, M8 (blocked) | `logViewState({ status, entries, filters, count, pickedLot, role })` → summary, empty text, Clear filters, Show older, skeleton, board note | Swap "yet" and "in this period"; show a count on zero; take the summary label from an entry instead of the picked lot; show the board note to the treasurer | — |
| `web/src/features/activity-log/query-builder.js` (+ `firestore.indexes.json`) | E19, E20, F7, S4 | `buildLogQuery(filters, range, cursor)` → equalities, range, `orderBy at desc`, limit 50, cursor; `countQuery(filters, range)`. E20 enumerates every state against the index file | Add an unindexed combination; limit 51; drop a filter on page 2; summary by list instead of `count()` | Range input from `dates.js` (two zones there) |
| `web/src/features/activity-log/log-controller.js` | E3, E12, E13, F1, F4, F6, K5, V3, V5, W2, W6, W7, W8, W9 | Injected data port (`list`, `count`) and clock. Reads only on open, filter change, Show older and Try again. One in-flight guard. Errors keep the filters | Query on From after To; apply a date after today; re-read on an outside write; lose filters on retry; allow a second page load in flight | **Yes** for V3 (injected "now" either side of Manila midnight) |
| `web/src/features/activity-log/lot-search.js` | E11, U2, U3 | Injected `lots` port and timer; normalises with TC-03's `shared/domain/lotKey.js` | Query per keystroke; apply a lot that isn't found; skip normalising | — |
| `web/src/features/activity-log/person-options.js` | E9, T7 | `personOptions(auditActorsDocs)` → "Name (Role)", "Developer {name}" | Drop the role; list a homeowner-role document; break on an empty list | — |
| `web/src/app/menu.js` (role menus and route guard; TC-02's module) | P3, P9, R1, R5 | `menuFor(role)`, `canOpen(route, role)`, `dashboardCards(role)`; activity-log copy in its strings module | Show "Activity log" to the homeowner or guard; give the board a Settings link; restore the "Recent activity" card | — |
| `tests/unit/source-checks.test.js` (TC-02-L4's file) | B6, B7, W10 | Repo scan: writes to `auditLog`/`auditActors` outside `functions/src/audit/`; Firestore triggers writing entries; `onSnapshot` under `features/activity-log/` | Plant each forbidden call in a fixture file: the scan must fail | — |

### Locator contract (asked of Dev)

TC-01's to TC-04's hooks still apply. New for the Activity log:

| Screen | Element | Hook |
|---|---|---|
| Staff menu and phone drawer | Activity log item | `data-testid="nav-activity-log"` (with `aria-current="page"` when open) |
| Activity log | Screen, heading, sub-heading, board note | `data-testid="screen-activity-log"`, `activity-heading`, `activity-subheading`, `board-view-only-note` |
| | Filters | `data-testid="filter-type"` (select), `filter-lot` (combobox input), `filter-person`, `filter-from`, `filter-to` |
| | Lot suggestions | `data-testid="lot-suggestions"` (listbox), `lot-suggestion` with `data-lot-key` |
| | Field messages | `data-testid="error-filter-lot"`, `error-filter-from`, `error-filter-to` |
| | Phone filter panel | `data-action="open-filter-panel"`, `data-testid="filter-panel"` |
| | Clear, Show older, Try again | `data-action="clear-filters"`, `show-older`, `retry-load` |
| | Summary, list, entry | `data-testid="activity-summary"`, `activity-list`, `activity-entry` with `data-entry-id` and `data-action-code` |
| | Inside an entry | `data-testid="entry-sentence"`, `entry-time` (a `<time>` with an ISO `datetime`) |
| | States | `data-testid="activity-empty"`, `activity-skeleton`, `activity-error` |
| Notification list | The QR and void alerts | TC-11's notification hook (`data-action="open-notification"` with `data-event-code`) |
| Routes | Activity log | A stable path named by Dev, with no lot, household, person or uid in it (W3) |

### Spec files

**New (planned, none written yet).** API specs are in `tests/specs/api/`, staging specs in `tests/specs/staging/`, UI specs in `tests/specs/ui/`.

| File | Layer | Cases |
|---|---|---|
| `api/rules-audit-log.spec.js` | API | C1–C7, D1–D14 (R3 reports from C1–C6) |
| `api/audit-atomicity.spec.js` | API | B1, B2, B11, B12, B13, B14, S7, S8 |
| `api/audit-scripts.spec.js` | API | B9, B10 |
| `api/audit-entries-writers.spec.js` | API | A9, A35, S2, S5, S6, S9 |
| `api/audit-privacy.spec.js` | API | H2–H9 |
| `api/audit-log-queries.spec.js` | API | E5, E7, F5, J6 |
| `api/audit-log-queries.exclusive.spec.js` | API | E1, E8, F3 (`exclusive`) |
| `api/audit-stale-refs.spec.js` | API | J4, J5, J10, U4, U5 (J10 and U4 share the relot set-up) |
| `api/audit-actors.spec.js` | API | T1–T6, T8 (T6 is T1's before-state) |
| `api/lot-lookup-board.spec.js` | API | U1, U6 |
| `api/audit-announcements.spec.js` | API | M6, M7 (S3) |
| `api/audit-sweep.exclusive.spec.js` | API | S1 (`exclusive`, runs last) |
| `staging/audit-indexes.staging.spec.js` | API (staging) | E21, E10, E17, E18 (the last three `exclusive`) |
| `staging/audit-shape.staging.spec.js` | API (staging) | J8 (`exclusive`) |
| `ui/activity-log.spec.js` | UI | F2, H1, J2, K4, Q3, Q5, Q6, Q7, Q8, Q9, Q10, Q11, Q13 |
| `ui/activity-log-counts.exclusive.spec.js` | UI | E2, W1 (`exclusive`) |
| `ui/activity-log-nav.spec.js` | UI | P1, P2, P4, P5, P6, P7, P8, P10, W3, W4, W5 |
| `ui/activity-log-phone.spec.js` | UI (`mobile`) | Q1, Q2, Q4, Q12, Q14 |
| `ui/activity-log.journey.spec.js` | Journey | A20 |

**Smoke** (rows, not TC-06 cases), from the plan's smoke list:

1. `SMK-treasurer-activity-log` and `SMK-admin-activity-log`: the menu item and heading, plus a first page or the empty-log line.
2. `SMK-board-activity-log`: the board menu order and the view-only note.
3. "Activity log" is absent from the existing SMK-owner-nav and SMK-guard-nav.
4. There is no "Recent activity" card in SMK-admin-nav.

**Changed (when the real app exists):**

- `smoke.spec.js`: the rows above;
- `navigation.spec.js`: NAV-03 on the new screen (P1, P2);
- support:
  - an emulator seed for LOG-2300, LOG-EDGE, LOG-UNKNOWN and LOG-ANN, built with `buildAuditEntry`;
  - fixtures HH-2-7, HH-4-12, HH-5-1, HH-6-4, HH-6-5, HH-7-1, HH-8-2, HH-8-3 and HH-9-3;
  - accounts S-EXTREAS, S-CLAIMONLY, S-EXADMIN and S-NEVER, plus a claim/`staff` mismatch account;
  - the staging host in the guard's allow-list, from SA-001 §10;
  - `.env.example` with names only.

### Automation order (highest consequence first)

1. **Harness:** environment guard, emulator seeds, fixtures and accounts, and the staging host.
2. **Nobody can change the log, and only staff read it:** C1–C7, D1–D14. Settle D3 against TC-03-M17 first (finding 2).
3. **No personal data:** H2, H3, H4, H6, H8, T2, U1, U6, then S1. Dev's B4 lands with the helper.
4. **Saved together:** B1, B2, B10, B11, B12, S7, S8, then B9, B13, B14, S2, S5, S6, S9.
5. **Unit domain (Dev, with the helper in S1 and the screen in S2):**
   - the catalogue and `buildAuditEntry`;
   - sentences, with the A34 sweep;
   - Manila dates, in two zones;
   - view state, the query builder with E19 and E20, the controller, lot search, Person options, menus;
   - the source checks.
6. **Queries and stale references on the emulator:** E1, E5, E7, E8, F3, F5, J4, J5, J6, J10, U4, U5, T1, T3–T6.
7. **Staging indexes and shape:** E21, E10, E17, E18, J8.
8. **Journey and UI:**
   - A20 and the smoke rows;
   - P2, P4, P5, P1, H1, Q9, K4, J2, E2, W1, W3, W5, F2, P6, P8, W4;
   - block Q.
9. **S3:** H5, M6, M7, P7. Then T8, M8 and P10 once NG-4 and REQ-014 decision 8 close.
10. **Manual:** X1, X2.

### Implementation status

2026-12-07: **nothing automated.** Development is on hold until the owner closes the client deal (since 2026-11-28), and no app code exists. Every row in the map is **Planned**, **Planned (S3)**, **Blocked** on the item it names, or carries a held part.

### Overlaps

**Inside TC-06:** none across layers. The same-layer groups are in finding 5.

**With other plans (candidates for QA).** Every feature writes into this log. QE's rule:

- **the writing feature's plan owns "this write produces this entry"**: count, fields, what it must not store, and atomicity;
- **TC-06 owns how the log shows, filters, pages and protects entries.**

The full list, with both ids per pair, is in the TC-06 section of COVERAGE-MAP.md. In short:

- **Writer owns:**
  - A9 and A35 → TC-04-S8;
  - B1, S2, S5, S6, S8 and S9 → TC-07 (J1, J4, J6, J7, G3, E5);
  - B9, B10 → TC-05-H1/H7, TC-08-L10, TC-02-H3;
  - B11, B12 and B14 → TC-08 (F12, M1, M2, J25);
  - B13 → TC-03-N6;
  - H2 and H4 → TC-10-B9;
  - H3 and H6 → TC-03-G3/N7;
  - H5 → TC-12-D11 and TC-14-A18;
  - H7 → TC-04-B7;
  - H8 and H9 → TC-07-J6/J2;
  - M6 and M7 → TC-16 (A5, G10, H4, P3).
- **TC-06 owns:**
  - the sentence halves of TC-10-B9, TC-07-J5, TC-08-M1/I6/I10/M3/L10, TC-12-C10/D11, TC-14-A8, TC-05-H8 and TC-16-A15/G22/H14/A16;
  - the alert landings P8 ≡ TC-07-P7 (P10 retired to TC-11-E11, PB-6), each one UI test reporting both ids.
- **Already owned elsewhere:**
  - D1, D2, D4, D5, D7 and C4's admin create → TC-02-B29, B32, B39, B6, B51, B17;
  - D10, D11 → TC-03's `lots` matrix;
  - J10, U4, U5 → TC-03-G17 for `lots` content;
  - U3 → TC-03-C39/C42 for the normaliser.

**One conflict, not an overlap:** D3 against TC-03-M17 (finding 2).

### Findings for QA

These are QE's reading of v1.1, for QA to accept or reject. Apart from finding 1, QE changed no case.

1. **Six cases assert Sol Arch's review details without the tag.** B6 (the helper path), E19 and E20 (the index file), E21 (the index set), H4 (`refLast4`) and J8 (`targetType`, `requestRef`) assert details the header says come from Sol Arch's REQ-006 review, not SA-001. QE added `Provisional — design (QE triage, finding 1)` to their Tags lines.
2. **D3 contradicts TC-03-M17 (P1, both at API).** TC-03-M17 expects the admin office to be **refused** when it reads household audit entries ("admin office staff don't", REQ-003 r4). TC-06-D3 expects the admin office to **list the whole log** (REQ-006 decision 2). One of them must fail. TC-03-M17 needs updating to REQ-006, or REQ-006 decision 2 needs re-confirming. Until then, D3's row is Planned with the conflict noted, and TC-03-M17's admin half shouldn't be automated.
3. **The REQ-046 tags are stale.** REQ-046 r2 was approved on 2026-12-07 (`ea1f683`). Its Gherkin gives exactly A24's and A33's sentences, with a true minus sign "−". The "REQ-046 is a draft" tag and the minus-sign hedge can go. Check whether r2's **bill cancel** writes its own entry or sentence: no TC-06 case covers one.
4. **Most A cases are Unit.** The tag "Live entry (`saveDuesSettings`)" and its like say how the entry is made, but each case asserts the sentence. The writer's proof is the writer plan's API case (see Overlaps), and A20 is the one Journey. If you want every live write shown on screen, that belongs to each writer's plan, not to TC-06.
5. **Same-layer groups, each run as one test reporting every id:**
   - G7's table holds the rows E14, V1, G4, G5 and G6 (Unit);
   - E6 and M5 are one type-mapping test (Unit);
   - T6 is T1's before-state (API);
   - J10 and U4 share one relot (API);
   - R3 is the C-block, with no new test.
6. **Eight `exclusive` cases are at Unit:** E3, E12, E15, E16, K6, M5, M9 and U3. Their figures come from `count()` or a query whose correctness E1, E8 (API) and E21 (staging) prove. The Unit tests prove the copy, the re-read and the look-up.
7. **S4 and W10 dropped the staging read counter** (see *Why some cases are not at UI*). If you still want the read cost measured, it's a Manual staging check, not an automated case.
8. **B8's wrong-clock laptop can't reach the server timestamp.** The Unit case proves the helper ignores any client `at`, which is the actual risk.
9. **M8 has nothing left to assert until NG-4 (b)**, so it's Blocked rather than part held.
10. **R5 and P3 overlap the smoke additions** (items 3 and 4). Unit proves the menu and dashboard composition. Smoke is the screen check, so no extra UI case is needed.

### For Sol Arch (and Dev)

- **28 cases wait on an SA-001 follow-up.** Fold in Sol Arch's REQ-006 review: the field list, the helper path, the 7 composite indexes, `refLast4`, `requestRef`, and the `auditActors/{uid}` design (G-8). Also settle the developer `actorUid` for Admin SDK scripts (T4).
- **One audit catalogue in `shared/domain/`.** If the allow-list and types live only inside `functions/src/audit/audit.js`, the screen's sentences and Type filter can drift from what the helper writes. B3–B5, E6 and R6 also can't be Unit without importing Firebase.
- **Split the helper:** a pure `buildAuditEntry` with an injected server time, and a thin Firestore write. If the callable handlers also took the transaction as a port, B1, B2, S7 and S8 could move from in-process API down to Unit. As designed, they stay API, with module stubs and no switch in shipped code.
- **The screen needs plain modules** (TD-004, TD-005):
  - a controller with an injected data port and clock;
  - a pure view state;
  - a query builder;
  - the Manila day range in `shared/domain/dates.js`, with "today" passed in.

  If any of this sits inside screen code, about 40 Unit cases move up to UI and the plan breaks the 15% line.
- **Pagination must tie-break equal `at` values on document id** (F3).
- **Keep `firestore.indexes.json` at a fixed path.** E19 and E20 read it from a Unit test.
- **Still open from earlier triages:**
  - the staging host for the guard's allow-list;
  - the test-folder layout (`tests/rules/` and `tests/e2e/` in SA-001 against `tests/specs/…` in the triages).

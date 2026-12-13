# TC-08: Monthly billing run and opening balances (v1.2)

| | |
|---|---|
| Enhancement / fix | Enhancement: Collections → "Monthly billing" card (treasurer runs the period with a preview; progress, stopped and done states; resume), per-household bills with deterministic ids, late additions (bill or don't bill), a reminder on the 1st, "statement ready" notifications, the production go-live guard; one-time opening balances (check a file, commit, or start everyone at ₱0.00) |
| Source | [REQ-008 Monthly billing run and opening balances](../requirements/REQ-008-monthly-billing-run.md), **Approved** 2026-11-28 (r4, "Approve all as shown"): D8 = manual run in R1 (decision 1), from the 1st Manila (2), opening balances loaded (3), treasurer decides late additions (4), corrections as REQ-046 (5), no penalties in R1 (6). Sol Arch's changes applied in r3. **v1.1 source: r6**: r5 answers G-1 to G-18 ("r5 gap answers (TC-08)", r5 rules under Data changes, scenarios tagged `@r5-new` / `@r5-changed`); r6 records the owner's approval of **decision 7** (a bill generated after its period ended keeps the period's due date, and the preview warns that it will show as overdue at once). Log: [GAP-ANSWERS-TC-05-11](GAP-ANSWERS-TC-05-11.md), section TC-08. **v1.2 source: r8** (approved 2026-12-13), which carries **r7.1** (approved 2026-12-13, "Approve, D13 = (a) (Recommended)"): REQ-046 follow-ups (finish writes `monthlyTotals` as a field merge; late bills apply completed bulk corrections, are refused while one runs, check `seenLastRunNo`; a late bill into a closed month is refused; `adjustmentCount`; `oldestUnpaidDue` written by the worker, `billHousehold` and `commitOpeningBalances`; one peso parser, "1,80" refused in the opening file) and **decision 8** (R1-BLOCKED-CASES-PROPOSALS Q18: the treasurer enters "Balances as of" and "First month to bill", stored as `config/billing.openingAsOf` and `firstPeriod`, checked on the server; Sol Arch MF-6 claim transaction and resumable load). Also Q5 (R3). See "Re-alignment (2026-12-13)" |
| Depends on / precedent | [REQ-003 Household directory](../requirements/REQ-003-household-directory.md) (active / deactivated, `createHousehold`, import pattern, balance "—" until the first run; **r5: `createHousehold`, `commitHouseholdImport` set `billedThrough: ""` and `activeSince`; reactivation sets `activeSince`**; **r6: deactivation is refused while anyone is linked**, so a deactivated household has nobody linked except in old-shape data), [REQ-002 r4](../requirements/REQ-002-roles-and-permissions.md) (board R1 menu gains Collections, read-only), [REQ-007 Dues and payment settings](../requirements/REQ-007-dues-and-payment-settings.md) (rate in `config/payment`; stale-preview refusal, TC-07), [REQ-006 Activity log](../requirements/REQ-006-activity-log.md) (`billing.*`), [REQ-011 Notifications](../requirements/REQ-011-in-app-notifications.md), [REQ-009 Statement](../requirements/REQ-009-statement-of-account.md) (reads bills, opening line, credit), [REQ-004](../requirements/REQ-004-invite-and-link.md) (who is linked, for notifications), [REQ-002](../requirements/REQ-002-roles-and-permissions.md) (treasurer only; board read-only). **[REQ-046 Adjust or cancel a bill](../requirements/REQ-046-adjust-or-cancel-a-bill.md) is approved (r3.1) and planned in TC-46** (v1.2; v1.1 said draft, not planned); see "REQ-046 plug-in points" |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (**Open**: no viewport meta; the treasurer may run billing from a phone, see TC-08-Q1). No defect is open in this area. The mock-up's own billing (`genBilling`, `index.html` line 1387) bills every homeowner including inactive ones, can be pressed twice and toasts "billing created for {n} households"; none of that may survive (L-002) |
| App version | **Anticipated.** No application code exists; `main` at `9ace525`. Approved UX: screens 8A–8C of [req-005-011-mockup.html](../mockups/req-005-011-mockup.html). Screen 8D is Option B (automatic billing), not approved, not planned |
| Source files / functions touched (anticipated) | **v1.1 additions:** `startBillingRun` also takes `expectedHouseholdCount` and stores `startedAt`; the worker filters `activeSince <= startedAt`; reminder id `billstop_{period}_{uid}`; `billHousehold` increments `monthlyTotals/{period}`; `commitOpeningBalances` updates household totals; developer scripts for go-live (`config/billing.goLive`, audit `billing.goLive`) and the `billedThrough` back-fill. v1: Callables `startBillingRun({period, expectedRateCentavos})`, `continueBillingRun({period})`, `billHousehold`, `skipLateBill`, `previewOpeningBalances`, `commitOpeningBalances`, `startAtZero`; the task-queue billing worker (pages of 100, one transaction per household); the reminder `onSchedule` at `0 9 1 * *` `Asia/Manila`; collections `bills/{period}_{householdId}`, `bills/opening_{householdId}`, `billingRuns/{period}`, `households/{id}` totals and `billedThrough`, `monthlyTotals/{period}`, `config/billing {firstPeriod, openingClosed, goLive}`, `importRuns/{id}`, `notifications` (ids `stmt_{period}_{householdId}_{uid}`, `billrem_{period}_{uid}`), `auditLog`; index `households (active, billedThrough)`; `shared/domain/dates.js` (Asia/Manila periods and due dates), `money.js`; REQ-003's `createHousehold` and `commitHouseholdImport` (new default field) |
| Architecture | SA-001 r3 **Final** Flow 4 (`billingRun`, deterministic `bills/{period}_{hh}`), §3, §4.4 item 1 (totals kept by functions), §7 (700-household seed), §8.3 (observability), R-8, R-15 (time zone). The callables, lease and heartbeat, `billedThrough`, `config/billing`, opening-credit kind and notification ids come from **Sol Arch's REQ-008 review**, not yet folded into SA-001; cases that assert them are tagged **Provisional — design**. v1.1 review: Sol Arch owes SA-001 r4 (Flow 4, §8.3) and LEARNINGS L-008; this changes no case |
| Environment | **Firebase Emulator Suite (Auth, Firestore, Functions with task queues and scheduler) or `hoa-portal-staging` only. Never production.** The production guard cases (L-block) use an emulator project id ending in `-prod`; they never touch a real project. All households are invented fixtures. Both brands |
| Author / date | QA, 2026-11-28 (v1); QA, 2026-11-29 (v1.1) |
| Status | **v1.2 approved by the owner, 2026-12-13 ("Approve, send gaps"), R1 re-alignment.** Ready for QE triage of the new and rewritten cases (Layer `TBD — QE`); the new BA gaps are sent to the BA and are not decided by this approval, QA 2026-12-13. Earlier: **v1.1 approved** by the owner, 2026-12-07 ("Approve all seven", in the S2 plans session). Ready for QE triage. New BA gaps NG-n are not decided by this approval. Drafted as v1.1 (2026-11-29). Aligns to REQ-008 r6: every v1 gap G-1 to G-18 is answered (see Requirement gaps) and owner decision 7 is approved; cases that waited on a gap now carry the answered rule, marked "(v1.1: G-n)"; new cases are marked "(v1.1: r5, G-n)" or "(v1.1: decision 7)"; retired cases stay in place, struck through, with the reason; new gaps NG-1 to NG-7 are for the BA (NG-3, NG-4, NG-5, NG-7 carry Sol Arch's answers). Review fixes applied (QA peer review "Pass with fixes"; Sol Arch "Supports with fixes"; see the change log). Cases tagged Blocked wait only on a decision that is still open (treasurer: first period and "as of" date; REQ-046). History: v1 approved by the owner 2026-11-28 ("Approve, send gaps"); not yet QE-triaged, so every case is `TBD — QE` |

**Tags used on cases**

- **Provisional — design**: asserts a callable, field, id shape or lease rule from Sol Arch's REQ-008 review, not yet in SA-001 Final.
- **(v1.1: G-n)**: expected result rewritten to REQ-008 r5's answer to v1 gap G-n; no longer waits for the BA. **(v1.1: r5, G-n)** / **(v1.1: decision 7)**: case new in v1.1 for that answer. **NG-n**: one named part waits on a new v1.1 gap (see Requirement gaps); the rest of the case is runnable.
- ~~**Blocked — treasurer**: depends on an open treasurer question (opening "as of" date, first period). **Blocked — REQ-046**: depends on the correction story, which has no plan yet.~~ **v1.2:** both tags retired. REQ-008 r8 decision 8 lets the treasurer enter both dates (tests use fixed values; the real ones are the treasurer's at go-live), and REQ-046 is approved with its own plan (TC-46).
- **(v1.2) Cross-ref TC-46**: REQ-008 r7 scenarios that are correction behaviour (late bill after a bulk correction, refused while one runs, stale confirm, double press after a correction, finish keeps corrections) are owned by TC-46 (M1, M5, M13, M16, M17, M18 (which runs are left out), M19–M21, G15, G20; the `billing.lateBill` log line is TC-06-H11, review PB-3, PB-17); TC-08 runs them in its regression and does not repeat them.
- **Sol Arch to confirm**: the REQ marks the rule (G-2 `activeSince` filter, G-18 month-total increment) for Sol Arch's next pass; the case asserts the stated rule.
- **Staging note**: controllable server clock (server in UTC), task-queue control (pause or kill the worker), two sessions at once, admin SDK access, a 700-household seed, data in an old shape (households without `billedThrough` or `activeSince`; people linked to a deactivated household, which REQ-003 r6 no longer allows through the app).

**One behaviour per case.** A run case checks one stored outcome (bills, totals, run record, notifications, audit) or one screen state. Screen cases don't re-prove counts; data cases name no screen wording. v1.1 review: where one case held a screen half and a server half, it is split (A5 / A13, C9 / C19, E3 / E11); where two cases proved one behaviour, one is retired (H3 into F5) or the owner is named (B2 owns "no deactivated household is billed"; S5 is only the environment-wide sweep).

**Dates rule (v1.1 review; owner's standing practice).** Every date-dependent case passes "today" in as a value (a controllable clock, never the real date) and runs in **two zones on each side**: the server in UTC and in Asia/Manila; the browser in Asia/Manila and a far-off zone (America/Los_Angeles). The expected Manila result is the same in all four. Applies to C1–C3, C5–C8, C10, C12–C14, C17, D16, F7, F11, H13, H18, H21, H25 and I29.

---

## Roles and what crosses between them

| Role | In this feature |
|---|---|
| **Treasurer** (`treasurer`) | Opens Collections → Monthly billing; previews and generates; continues a stopped run; bills or skips late additions; loads opening balances or starts at ₱0.00. Gets the reminder on the 1st |
| **Board** (`board`) | Opens Collections from the menu (REQ-002 r4, v1.1: G-1) and sees the billing card read-only with the last result and "View only. Board members can't change records." Reads run records and month totals (G-16). Reads the activity log |
| **Admin office** (`admin`) | Doesn't see Collections in R1. Adds, deactivates (only when nobody is linked, REQ-003 r6) and reactivates households (REQ-003), which feeds late additions and the preview's household count. Reads bills through a household's statement and `config/billing` (G-16); not run records or month totals |
| **Developer** | Runs the go-live script (owner's written approval, typed confirmation) and the `billedThrough` back-fill script. Outside the app; emulator only in this plan |
| **Homeowner** (linked member) | Gets "Your {period} statement is ready…"; reads the new bill and balance on Dues & Payments (REQ-009) |
| **Guard** | No access |
| **System** | Billing worker (task queue), reminder schedule |

### Test fixtures (invented; QE maps them to `.env`)

| Fixture set | Contents |
|---|---|
| **HH-623** | 623 active households "ZZ Bill Household 001 … 623" (Blk 60–89), plus 2 deactivated "ZZ Bill Inactive 1, 2". Linked people: 400 households with 1 person, 50 with 2 people, 173 with nobody |
| **HH-5-1** | Blk 5 Lot 1, inside HH-623, linked U-CARLO |
| **HH-4-12** | Blk 4 Lot 12, inside HH-623, linked U-JUAN and U-SPOUSE (two people) |
| **HH-8-2** | Blk 8 Lot 2: added at a set time per case (late addition) |
| **HH-7-1** | Blk 7 Lot 1: deactivated in October 2026, reactivated per case. Nobody linked (REQ-003 r6) |
| **HH-9-3** | Blk 9 Lot 3, inside HH-623, **nobody linked**: the household deactivated during a run, or deactivated and reactivated after billing (v1.1; REQ-003 r6 refuses deactivating a household with people linked) |
| **HH-LEG** | "ZZ Bill Legacy Inactive": deactivated, with U-ANA still linked, seeded by admin SDK in the old shape (REQ-003 r6 no longer allows it through the app) (v1.1, G-15) |
| **HH-NOMARK** | 3 households seeded by admin SDK without `billedThrough`, one of them also without `activeSince`; one with `billedThrough` "2026-11" already (v1.1, G-17, NG-5) |
| **HH-6-4** | Blk 6 Lot 4: opening credit ₱1,200.00 |
| **HH-CR** (v1.2 review, SA-7) | Blk 6 Lot 5, inside HH-623: holds a ₱2,000.00 credit and no open bill before December 2026 |
| **HH-3-9** | Blk 3 Lot 9: opening balance ₱9,000.00, months owed 5 |
| **HH-C** | Blk 2 Lot 10, linked S-TREAS-HO (treasurer who is a homeowner) |
| **BILL-1 / BILL-100 / BILL-101 / BILL-0** | Separate emulator projects with 1, 100, 101 and 0 active households (page-edge cases) |
| **SEED-700** | 700 households and 12 months of history (SA-001 §7 load seed) |
| **OB-623.csv** | Opening-balance file: 623 rows; 610 ready; 13 problems including "Blk 99 Lot 1" (not in the directory), amount "1,8OO", one lot listed twice, months owed "2.5"; Blk 6 Lot 4 at −1200.00; Blk 3 Lot 9 at 9000.00 with months owed 5. Headings `Block,Lot,Amount,Months owed` |
| **OB-ROWS.csv** (v1.1, G-10) | One row per outline line of REQ-008 "Opening balance row rules", for Blk 3 Lot 9 (one file per row, so each is checked alone), plus 1,000,000.00, months owed 0, 999, 1000 and 2.5, and Blk 7 Lot 1 (deactivated) at 3600.00 |
| **OB-623.xlsx**, **OB-HEAD.csv** (v1.1, G-9) | The same rows saved as Excel; and a CSV with headings in another order and case (`amount,LOT,months owed,block`), and one with a `Phase` column |

| Account | Who |
|---|---|
| S-TREAS | ZZ Carmela Cruz, `treasurer` |
| S-TREAS-2 | ZZ Second Treasurer, `treasurer` |
| S-TREAS-HO | ZZ Treasurer Homeowner, `treasurer` and member of HH-C |
| S-ADMIN | ZZ Paolo Aquino, `admin` |
| S-BOARD | ZZ Board D1, `board` |
| S-GUARD | ZZ Guard G1 |
| S-EXTREAS | ZZ Removed Treasurer (role removed, ID token still valid, L-004) |
| U-CARLO, U-JUAN, U-SPOUSE, U-MARIA | Homeowners; U-MARIA is in a household outside HH-5-1 and HH-4-12 |
| U-ANA | ZZ Ana Legacy, homeowner linked to HH-LEG (old shape) |
| DEV-1 | ZZ Developer, runs scripts against the emulator only |

Rate ₱1,800.00 unless a case says otherwise. "Today" is built from **local Manila today** with a controllable server clock running in UTC (R-15); the dates in cases (Dec 1, 2026 = Nov 30, 2026 16:00 UTC) show the arithmetic. Fixture names carry the ZZ prefix; no real homeowner, lot or balance is used.

### Round-trip register

Treasurer runs → worker writes → homeowners, staff and reports read. One row per field or status value.

| # | Field / status | Written where, by whom | Read back where, by whom | Cases |
|---|---|---|---|---|
| 1 | Bill `amountCentavos` (rate snapshot) | Worker / `billHousehold`, from the run's snapshot (a late bill too, never the current rate: v1.1 G-7) | Homeowner statement "billed ₱1,800.00" (REQ-009); preview and done line (treasurer); late-bill confirm (treasurer); "statement ready" notification amount | B7, H1, N2, I15 |
| 2 | Bill `dueDate` (last day, Asia/Manila; kept for a catch-up run, decision 7) | Worker, `billHousehold` | Statement due date and "Overdue" at once after a catch-up run (REQ-009); notification "due Dec 31, 2026"; preview "due Dec 31, 2026" and the overdue-at-once warning (treasurer) | B4, C5, C6, C7, C13, C15, H1 |
| 3 | Bill `period` | Worker | Statement period "December 2026"; card "Last billed: December 2026" | B7, A2 |
| 4 | Bill `adjustedCentavos` (0) | Worker; only REQ-046 changes it | Statement "Corrected: …" (REQ-009, REQ-046). In this TC always 0, **deliberately not shown** | B8 |
| 5 | Bill `kind` (`dues` / `opening`), `runId` | Worker, `commitOpeningBalances` | `opening`: statement line "Balance before {first period}". `runId`: **deliberately not shown**; data check | J8, S4 |
| 6 | Bill `monthsOwed` (opening only) | `commitOpeningBalances` | **Deliberately not shown in R1**; R2 collection notices (story 20) read it. Data check here | J11 |
| 7 | `openingCredit` record (positive credit amount) | `commitOpeningBalances` | Statement "Credit before {first period} · ₱1,200.00", applied to the first bills (REQ-009) | J10 |
| 8 | `billingRuns/{period}` `status`, `createdCount`, `heartbeatAt`, `leaseUntil`, `cursor` | `startBillingRun`, worker, `continueBillingRun` | Card: "Billing {period}… {x} of {n}"; "stopped at {x} of {n}" (derived from `heartbeatAt`); done line (treasurer; board read-only); stopped reminder "{period} billing stopped at {x} of {n}…" (treasurers, G-5). `cursor`, `leaseUntil`: **deliberately not shown**; only the lease holder writes `cursor`, `createdCount`, `heartbeatAt` (F9); the card's "stopped" equals an expired lease (F7, F11) | D1, F1, A7, A10, H18, F9, F11 |
| 8a | Run `startedAt`, households to bill (from `expectedHouseholdCount`) (v1.1, G-2) | `startBillingRun` | Progress "{x} of {n}" and done line count (treasurer, board); `startedAt` **deliberately not shown**, it gates the worker's `activeSince` filter (data check) | B15, D11, D15, D16 |
| 9 | Run `startedBy`, `finishedAt`, total | Worker | Done line "Done Dec 1, 2026 at 9:05 AM by Carmela Cruz" (treasurer, board) | D2 |
| 10 | `households.billedCentavos`, `balanceCentavos` | Worker, `billHousehold`; `commitOpeningBalances` in the same transaction as each line (v1.1, G-8: an amount raises both; a credit lowers the balance only) | Directory balance (REQ-003, "—" before the first run; ₱9,000.00 / "₱0.00 with ₱1,200.00 credit" after an opening load, NG-1); statement summary (REQ-009) | D3, N1, N6, J21, J29, J32 |
| 11 | `households.billedThrough` | Worker, `billHousehold`, `skipLateBill`; `""` from `createHousehold`, import and the back-fill script (G-17); **unchanged by opening balances** (G-8) | Late-additions list on the card and in the next preview (treasurer). **Deliberately not shown** as a value | D4, I8, J31, S1, S2 |
| 11a | `households.activeSince` (v1.1, G-2) | REQ-003 `createHousehold`, `commitHouseholdImport`, `setHouseholdActive` on reactivation; the back-fill script where missing (`createdAt` or run time; NG-5, Sol Arch) | Billing worker, in code inside each household's transaction (bills only `activeSince <= startedAt`); `startBillingRun` refuses while any active household lacks it (S7); a skipped household reappears in late additions (treasurer). **Deliberately not shown** as a value | D15, D16, D17, S7, S10 |
| 12 | `monthlyTotals/{period}.billedCentavos` | Worker at finish (set from `sum()`; **v1.2, r7: a field merge touching `billedCentavos` only**, so `adjustedCentavos` already written by REQ-046 corrections survives, TC-46-G15); `billHousehold` **increments** it by the late bill (G-18); opening lines never added (G-8) | Board and treasurer may read it (G-16); reports (R2, story 23/24). In R1 **not shown** on a screen; data check reconciles it | D5, I22, J30, S6 |
| 13 | `config/billing.firstPeriod`, `openingClosed` | `commitOpeningBalances`, `startAtZero` | Card: "Load opening balances" hidden; until set, generate disabled with "Load opening balances, or start everyone at ₱0.00, first." (G-11); first "Generate {firstPeriod} billing" offered; opening lines named "before {first period}"; admin office may read it (G-16) | A1, A11, J13, J16, C11 |
| 13a | **(v1.2, r8 decision 8)** "First month to bill" → `config/billing.firstPeriod` (`YYYY-MM`); "Balances as of" → `config/billing.openingAsOf` (`YYYY-MM-DD`, Manila; load only, absent after start at zero) | Treasurer's two fields; written by `commitOpeningBalances`' claim transaction (with `openingClosed`, `openingRunId`) or by `startAtZero` (`firstPeriod` only) | Load confirm "… as of {date}? Billing starts with {first period}. …"; card after the load "Balances as of {date} · First month billed: {first period}" (treasurer, board read-only); first "Generate {first period} billing"; opening line's `dueDate` = `openingAsOf`, so "Overdue" on the statement (homeowner, REQ-009) | J8, J9, J15, J16, C11, J42–J51, J55 |
| 13b | **(v1.2, MF-6)** `config/billing.openingRunId`; `importRuns/{id}.committedCount`; **(v1.2 review, SA-2, pending gap NG-11)** `config/billing.openingComplete` | `commitOpeningBalances` | **Deliberately not shown** as values. Read back by the retry (continues only for the same run id) and by `startBillingRun` (refused until `committedCount` equals the check's ready-row count), shown as "Generate {first period} billing" not offered yet (SA-2: read from `openingComplete`, not the import run) | J41, J52, J53, J54, J58, J59, J60 |
| 13c | **(v1.2, r7)** `households.oldestUnpaidDue` (`YYYY-MM-DD` Manila string or null) and `openBills` | Worker, `billHousehold`, `commitOpeningBalances`, from one `summariseOpenBills()` call, same transaction as each bill or line | **Deliberately not shown in R1** (REQ-018 reads it in R2; `openBills` feeds the REQ-015 dashboard, TC-15). Data check here | D18, I32, J57 |
| 4a | **(v1.2, r7)** Bill `adjustmentCount` | **Not written** on create (missing reads as 0); raised only by REQ-046 corrections | REQ-046's stale check (TC-46). **Deliberately not shown**; data check that it is absent on new bills | B8 |
| 14 | `config/billing.goLive` | Developer go-live script on the owner's written approval, typed confirmation (v1.1, G-13) | Refusal "Billing isn't switched on for this portal yet. Ask the developer." on start, continue, late bill and skip (treasurer); activity log "Developer {name} switched billing on for this portal" | L1, L2, L5–L7, L9, L10 |
| 15 | `importRuns/{id}` check results | `previewOpeningBalances` | Check result "623 rows: 610 ready, 13 with problems" and the problem rows (treasurer) | J1, J4 |
| 16 | `notifications` `stmt_{period}_{hh}_{uid}` | Worker, per linked person; `billHousehold` for a late bill, same id (v1.1, G-6) | Bell of each linked person (homeowner), opens Dues & Payments | H1, H5, H15, H23, P5 |
| 17 | `notifications` `billrem_{period}_{uid}` (v1.1 review, NG-4: Sol Arch keys it by reminder month, `billrem_{period}_{yyyymm}_{uid}`, and names the oldest unbilled period) | Reminder schedule; not written before go-live in `-prod` (NG-3) | Bell of each treasurer, opens Collections | H9, H10, H25, H26, P5 |
| 17a | `notifications` `billstop_{period}_{uid}` (v1.1, G-5) | Reminder schedule, when the run exists but is stopped at 9:00 | Bell of each treasurer: "{period} billing stopped at {x} of {n}. Open Collections to finish it."; opens Collections on the stopped card | H18, H19, P11 |
| 18 | `auditLog` `billing.run`, `billing.lateBill`, `billing.skip`, `billing.opening`, `billing.startAtZero`, **`billing.goLive`** (v1.1, G-13) | The functions; the go-live script | Activity log (treasurer, board, admin office; TC-06-A17–A19) | M-block, L10 |

No read-back cell is empty.

### Status enumerations

**Table 1: run record × action** (rule: `startBillingRun` refuses "a run that exists; a period that isn't the month after the last completed run (or `firstPeriod`); today before the 1st; a stale rate; **a stale household count (G-2)**; **any undecided late addition for the previous period (G-3)**; **no active households (G-12)**; **a first run before `firstPeriod` is set (G-11)**; `-prod` without `goLive`"; `continueBillingRun` refuses "if a live lease is held" and, **v1.1 G-13**, `-prod` without `goLive`). The reminder (v1.1, G-5) reads the same states at 9:00 on the 1st.

| Prior state of `billingRuns/{period}` ↓ / action → | Generate (start) this period | Generate the next period | Continue billing | Reminder at 9:00 on the 1st | Card shows |
|---|---|---|---|---|---|
| **Doesn't exist**, period = month after last completed, on/after the 1st | Created, worker starts (B6) | **Refused**: not the next period (C4) | **Refused** (E8) | `billrem_` "isn't billed yet" (H9) | Ready (A2) |
| **Doesn't exist**, after the period's last day (catch-up) | Created; bills keep the past due date (C5) and the preview warns (C13) | **Refused** (C4) | **Refused** | `billrem_` naming the **oldest unbilled period**, one per reminder month (H25, NG-4) | Ready, with the warning in the preview |
| **Doesn't exist** or **running / stopped**, `-prod` without `goLive` | **Refused** (L1) | **Refused** | **Refused** (L7) | **None** of either kind (H26, NG-3) | Not-live message on press |
| **Doesn't exist**, an active household lacks `activeSince` or `billedThrough` (old shape) (v1.1 review, NG-5) | **Refused** (S7) | **Refused** | **Refused** | unchanged rule | not asserted |
| **running** or **stopped**: late bill or skip **for this period** (v1.1 review, NG-7) | n/a | n/a | n/a | n/a | `billHousehold` and `skipLateBill` for this period **refused** (I31) |
| **Doesn't exist**, before the 1st | **Refused** "Available from…" (C1, C2, C3) | **Refused** (C4) | **Refused** | None (not the 1st) | Too early (C1) |
| **Doesn't exist**, previous period has an undecided late addition (v1.1, G-3) | **Refused** (I25); preview lists them (I23) and Generate is disabled (I24) | **Refused** | **Refused** | `billrem_` (unchanged rule) | Ready; preview blocks |
| **Doesn't exist**, no active households (G-12) | **Refused**, no run record (A12) | **Refused** | **Refused** | `billrem_` (rule checks existence only; not asserted) | Disabled with reason (A4) |
| **Doesn't exist**, first run, no opening choice (G-11) | **Refused** (A11) | **Refused** | **Refused** | not asserted | Disabled with reason (A1) |
| **Doesn't exist**, preview opened, household count changed since (G-2) | **Refused** "The number of households changed…" (B12, B13, B14) | n/a | n/a | n/a | Preview reloads |
| **running**, heartbeat fresh | **Refused** "already being billed" (E2) | **Refused** (C9) | **Refused**: live lease (E7) | None of either kind (H20) | Progress (D1) |
| **running**, heartbeat older than 5 minutes ("stopped", derived) | **Refused** "already being billed" (E10) | **Refused** (C9) | Lease taken, resumes from cursor (F2); refused at 4:59, accepted at 5:01 (F11); a woken old worker stops at its next page (F9); `-prod` without `goLive`: **refused** (L7) | `billstop_` "stopped at {x} of {n}" (H18), not `billrem_` (H22) | Stopped (F1) |
| **running**, stale heartbeat, two Continues at once | n/a | n/a | One worker (E6) | n/a | Progress |
| **completed** | **Refused** "already billed" (E3) | Allowed on/after the next 1st (C10), at once after a catch-up (C17), unless G-3 blocks it | **Refused** (E8) | None (H11) | Done (A7) |

**Table 2: household × late-addition action** (query `active == true && billedThrough < latestPeriod`; only the latest billed period is offered)

| Household state at the time ↓ / event → | Run for period P | Shown in late additions for P? | "Bill for P" | "Don't bill" | Next run P+1 |
|---|---|---|---|---|---|
| Active, `billedThrough` = P−1 (normal) | Billed (B7) | No | n/a | n/a | Billed |
| Added before the run (`billedThrough` = "") | Billed (I12) | No | n/a | n/a | Billed |
| Added after P was billed (`""`) | n/a | **Yes** (I2) | One bill, `billedThrough` = P (I4) | No bill, `billedThrough` = P (I8) | Billed (I9) |
| Reactivated after P was billed, last billed P−3 | n/a | **Yes**, P only (I11) | One bill for P only (I11) | `billedThrough` = P | Billed |
| Deactivated and reactivated after P was billed, already billed P | n/a | **No** (I16) | **Refused** if called (I19) | n/a | Billed |
| Deactivated during the run (nobody linked, REQ-003 r6) | At most one bill (D12) | If reactivated without one: Yes | — | — | Not billed while inactive (S5) |
| Added during the run (`activeSince` > `startedAt`) (v1.1, G-2) | **Skipped** (D11) | **Yes** (D11) | One bill (I4) | `billedThrough` = P | Billed |
| Reactivated during the run (`activeSince` > `startedAt`) (v1.1, G-2) | **Skipped** even if active when its page is read (D15) | **Yes** (D15) | One bill | `billedThrough` = P | Billed |
| `activeSince` exactly = `startedAt` (v1.1, G-2) | Billed (`<=`) (D16) | No | n/a | n/a | Billed |
| Added after P was billed, before P+1's run (e.g. Jan 2 for December) (v1.1, G-3) | n/a | **Yes**, for P (I29) | One bill for P | `billedThrough` = P | Billed once decided |
| Still listed when P+1 is due (no decision made) (v1.1, G-3) | n/a | **Yes**, and listed in P+1's preview (I23) | Allowed from the preview (I26) | Allowed from the preview (I27) | **Refused** until decided (I24, I25) |
| Lacking the `billedThrough` field (old shape) | Billed | **Never** (range filter skips it): back-filled by script (S2, S8) | — | — | — |
| Lacking the `activeSince` field (old shape) | **Run refused** until back-filled (S7); back-fill sets `createdAt` or the script time (S10) (NG-5, Sol Arch) | — | — | — | — |
| Deactivated after its page was read, before its own transaction (v1.1 review) | **No bill** (transaction re-reads `active`) (D17) | No (inactive) | Refused (I19) | n/a | Not billed |
| Deactivated with someone still linked (old shape, HH-LEG) | Not billed (H6) | No (inactive) | Refused (I19) | n/a | Not billed; nobody notified (H6) |

**Table 3: opening balances × state** (rule: "loaded once"; "refused once any run exists"; v1.1: the first run is refused until `firstPeriod` is set (G-11); opening load and start-at-zero are allowed before go-live (G-13))

| State ↓ / action → | Check file | Load (commit) | Start with everyone at ₱0.00 | Generate first period |
|---|---|---|---|---|
| Nothing loaded, no run | Allowed (J1) | Allowed (J8) | Allowed (J15) | **Disabled** with "Load opening balances, or start everyone at ₱0.00, first." (A1); server **refuses** (A11) (v1.1, G-11) |
| Nothing loaded, no run, `-prod` without `goLive` | Allowed | **Allowed** (L8) | **Allowed** (L8) | **Refused** (L1) |
| **(v1.2, MF-6) Load claimed, lines part-way** (`openingClosed` true, `committedCount` < ready rows) | Not shown | Same `openingRunId`: **continues** (J41); any other run: **refused** "Opening balances are already loaded." (J54) | **Refused** (claim set; J28) | **Not offered** (J53); server **refuses** (J52) |
| Opening loaded | Not shown (J13) | **Refused** (J13) | Not shown / **Refused** (J27) | Allowed (J16) |
| Started at ₱0.00 | Not shown | **Refused** (J17) | **Refused** second time (J27) | Allowed (J16) |
| Any run exists | Not shown | **Refused** (J17) | **Refused** | n/a |
| **(v1.2, decision 8) Dates entered, any state before the load** | — | Refused if `openingAsOf` is after today, `firstPeriod` isn't after the as-of month, is later than the month after today, or earlier than the month before today's month (J47, J49) | Same `firstPeriod` checks (J49) | — |

**(v1.2) Table 3a: what the dates make the confirm say** (r8 copy "Months never billed"; the months between the as-of month and the first month to bill)

| "Balances as of" | "First month to bill" | Months never billed | Line in the confirm | Case |
|---|---|---|---|---|
| Nov 30, 2026 | December 2026 | none | (left out) | J46 |
| Oct 31, 2026 | December 2026 | November 2026 | "November 2026 won't be billed by the portal. If households owe for it, include it in the opening balances." | J46 |
| Oct 31, 2026 | January 2027 | November and December 2026 | "November 2026 and December 2026 won't be billed by the portal. If households owe for them, include them in the opening balances." | J46 |
| Sep 30, 2026 (today Dec 2, 2026; allowed by every date check) | January 2027 | October, November and December 2026 | "October 2026, November 2026 and December 2026 won't be billed by the portal. If households owe for them, include them in the opening balances." | J46 |

---

## Test plan

### 1. Smoke

The mock-up's Collections screen exists in smoke (SMK-admin-collections) but its contents change completely. **Smoke additions for QE:**

1. **Collections → "Monthly billing"** card opens for the treasurer with "Last billed: … · Rate … per household · {n} active households" and the generate button or its disabled reason; no page error.
2. **Opening balances** card appears before the first run ("Load opening balances, then generate your first billing." with "Upload CSV file", "Check file" and "Start with everyone at ₱0.00"; generate disabled with "Load opening balances, or start everyone at ₱0.00, first.") (v1.1: G-9, G-11).
3. The board reaches **Collections from its own menu** (v1.1: G-1, REQ-002 r4) and sees the card read-only with "View only. Board members can't change records."; the admin office's menu has no Collections.

### 2. Acceptance

| REQ-008 scenario | Cases |
|---|---|
| Preview, then bill the next period | B1, D1, D2, B7, C10 |
| A period is never billed twice | E1, E2, E3, E4, E11 |
| Too early to bill a period | C1, C2, C3 |
| The rate changed after the preview opened | B9, B10 |
| The run uses the rate at the moment it starts | G1, G2 |
| An interrupted run is finished, not repeated | F1, F2, F3, F4, E6, F9, F10, F11 |
| Homeowners are told their statement is ready | H1, H2, F5 |
| A household deactivated during the run | D12 |
| Reminder when the period isn't billed | H9, H10, H11 |
| A household added after the period was billed | I1, I2, I3, I4, I5, I6 |
| Choosing not to bill a late addition | I7, I8, I9, I10 |
| A household reactivated later | I11 |
| A household added before the run is billed with everyone | I12 |
| No households to bill (`@r5-changed`: server refuses with the same words, no run record) | A4, A12 |
| The rate isn't set | A5, A13 |
| A production run before go-live is refused | L1 |
| Only the treasurer can bill | K2, K3, K4 |
| The run is logged | M1 |
| Load opening balances from a spreadsheet | J1, J2, J3 |
| Problem rows are explained | J4, J5 |
| Commit the opening balances | J8, J9, J10, J11, J12 |
| First billing without opening balances | J15, J16 |
| Opening balances are loaded once | J13, J17 |
| Loading twice by double tap loads once | J14 (and an interrupted load retried: J41) |
| **r5 (`@r5-new`)** | |
| The board reaches the billing card (G-1) | P9, A10 |
| The household count changed after the preview opened (G-2) | B12, B13, B14 |
| A household added during the run is left for the treasurer (G-2) | D11, D15 |
| A late addition must be decided before the next period is billed (G-3) | I23, I24, I25, I26, I27 |
| A period billed after it ended (G-4, decision 7) | C5, C13, C14 |
| A run that stopped before the reminder time (G-5) | H18, H19 |
| A late bill tells the household and uses the period's rate (G-6, G-7, G-18) | I15, H15, I22 |
| Opening balances change the household's totals (G-8) | J21, J29, J32 |
| The opening balance file is a CSV (G-9) | J33, J34, J35 |
| Opening balance row rules, every outline row (G-10) | J18 (0.00), J19 (₱5,400.00 / 3; 5400), J22 (1,000,000.01), J7 (−2), J36 (credit with months) |
| A deactivated household's opening balance is loaded (G-10) | J20, J40 |
| The first run waits for the opening choice (G-11) | A1, A11 |
| Billing is switched on by the developer (G-13) | L9, L10, L5, L6, L7, L8 |
| Singular and zero counts read correctly, every outline row (G-14) | B16, B3, I2, I13 |
| People linked to a deactivated household get no billing notice (G-15) | H6 |
| Homeowners and guards can't read billing records (G-16) | K10, K12 |
| Households created before the marker existed are back-filled (G-17) | S2, S8, S9; `activeSince` too (Sol Arch, NG-5): S10, S7 |
| **r7 (`@r7-new`, REQ-046 follow-ups)** | |
| Finishing a run keeps corrections already counted in its month (NG-19) | TC-46-G15 (owner), run with D5 |
| A late bill picks up a completed bulk correction | TC-46-M17, M1, M16, M18, G20 (owner); log line TC-06-H11; TC-08 I-block regression |
| A late bill can't be added while a bulk correction runs | TC-46-M5, M21 (owner) |
| The late-bill confirm is out of date (SR3-2) | TC-46-M19, M20 (owner) |
| Malformed commas in the opening balance file (SR3-4) | J56 |
| Pressing "Bill for December 2026" twice after a bulk correction | TC-46-M13 (owner); I5 for the no-correction case |
| The open-bill summary is kept up to date by billing (decision 12) | D18 (worker), I32 (late bill), J57 (opening load) |
| r7 rule text: late bill into a closed month refused; `adjustmentCount` not written on create | I33, B8 |
| **r8 (`@r8-new` / `@r8-changed`, decision 8, Q18)** | |
| Commit the opening balances (`@r8-changed`: dates in the confirm) | J55, J8, J44 |
| First billing without opening balances (`@r8-changed`: first month in the confirm) | J15, J16 |
| The dates start with sensible defaults | J42, J43 |
| The dates are stored with the load | J44, J45, J8, J9 |
| The confirm says which months will never be billed | J46 |
| Dates the server refuses (4 outline rows) | J47 (rule), J48 (form), J49 (server) |
| Start at zero with a later first month | J50 |
| Two devices load the opening balances at the same moment | J51 |
| A load that stops part-way continues on retry and never loads a line twice (MF-6) | J41, J52, J53, J54 |

No acceptance criterion is without a case.

### 3. Regression

- **REQ-003 cross-impact (approved S1 work).** `createHousehold` and `commitHouseholdImport` must now set `billedThrough: ""` (Sol Arch); Firestore range filters skip documents without the field, so a household created without it never appears in late additions. **TC-03 has no case for this**: S1 is added here and QE should add it to TC-03's regression. Re-run TC-03's add, import, deactivate and reactivate cases with the field checked.
- **REQ-003 r5 / r6 (v1.1).** `activeSince` is now written on create, import and reactivation and read by the billing worker (G-2): a reactivation that doesn't set it, or an old household without it, changes who is billed (D15, S7, NG-5). REQ-003 r6 refuses deactivation while anyone is linked, so the "deactivated during the run" cases use unlinked HH-9-3 and the G-15 case needs old-shape data (HH-LEG). Re-run TC-03's reactivate cases with `activeSince` checked.
- **REQ-002 r4 (v1.1).** The board menu gains Collections (G-1); re-run the board's NAV cases and confirm no board control can write.
- **Directory balance (REQ-003 / TC-03-K3)** shows "—" until the first run; after it, the stored `balanceCentavos`. **v1.1:** an opening load now changes the stored balance before any run (G-8), and REQ-008 says the directory shows it, which conflicts with REQ-003's "—" until the first run (NG-1). Re-run TC-03-K3 and the phone-card balance after an opening load and after a run.
- **Late additions now gate the next run (v1.1, G-3).** A household added in the days before a run (even in the new month) blocks the run until the treasurer decides; the admin office's adds now change what the treasurer must do on the 1st. This is the top regression risk.
- **Settings (REQ-007 / TC-07)**: the card reads the rate from `config/payment`; a stale preview is refused (B9). TC-07-A3 and A6 depend on this card.
- **Statement (REQ-009)**: the first consumer of bills, opening lines and credit; "No bills yet" disappears after the first run.
- **(v1.2, r7) REQ-046 changes approved billing code.** The worker's lease and page loop become one helper shared with REQ-046's bulk worker: every change to it runs both features' tests (TC-08 D, E, F blocks and TC-46 K block). `billHousehold` now applies completed bulk corrections through `applyCorrectionInTx()`, refuses while a correction runs and checks `seenLastRunNo`: re-run the whole I-block with TC-46's M-block. The finish writes `monthlyTotals` as a field merge: run D5 with TC-46-G15. **Top new risk:** a whole-document write at the finish silently wipes January's corrections.
- **(v1.2, r7) One peso parser core** (`parsePesoToCentavos()`, TC-07's PP table owns it): the opening file now refuses "1,80" (J56) and keeps "₱5,400.00" and minus-as-credit (J19, PP-11b). Re-run J5, J19, J22, J56 when the core changes.
- **(v1.2, r7) `oldestUnpaidDue`** is written by three billing writers (D18, I32, J57) and read first by REQ-018 (R2); TC-15 reads `openBills` from the same `summariseOpenBills()` call.
- **(v1.2, r8) Opening dates.** `openingAsOf` sets the opening line's due date, so it moves "Overdue" on the statement (TC-09) and, in R2, aging. The claim transaction (MF-6) changes when `openingClosed` is set: J13, J27, J28 and J41 changed meaning; re-run them together. Date checks are a plain function with today passed in (J47), run in Asia/Manila and UTC.
- **Notifications (REQ-011)**: the run is the largest fan-out in R1 (up to about 1,250 per run). REQ-011's unread count, "only the newest 30" and "never duplicated by a retry" are hit here first.
- **Activity log (TC-06-A17–A19)** reads this TC's entries.
- **Invitations and members (REQ-004)**: who gets a notification depends on `members`; a person removed after a sale must get none for later periods.
- **Shared date module** (`shared/domain/dates.js`): periods, due dates and "Available from" are the first heavy users of Manila dates on the server; a bug shifts every due date by a day.
- **REQ-046 (approved, TC-46)** reuses the worker, the run-record pattern and the bill fields; see plug-in points.
- **Open defect DEF-001**: the card at 375 px.

**Existing specs and screens QE should re-run:** `smoke.spec.js` SMK-admin-collections, SMK-admin-homeowners, SMK-owner-dues; `navigation.spec.js` NAV-03, NAV-06, NAV-07 / NAV-08 and the board's menu cases; TC-03 add, import, deactivate (r6 refusal while linked), reactivate (`activeSince`) and K3 (balance) cases; TC-04 removal cases (no notification after removal) and decision 9 deactivation cases; TC-06 activity-log sentences for `billing.goLive` and the Billing type; TC-07 A3, A6.

**Not affected:** sign-in, privacy notice, invitations' own flows, bookings, vehicles, guard screens.

### Known failure patterns, checked

| Pattern | Applies? | Cases |
|---|---|---|
| Copy promises what the code doesn't do | Yes: "a wrong bill can only be corrected afterwards" (needs REQ-046); "Bills already created won't be made again"; "2 deactivated households are not billed"; "It will be billed with everyone from January 2027"; v1.1: "they will show as overdue at once"; "Open Collections to finish it"; "{lot}: nothing owed, no line added" | R3, F3, B2, I9, C15, P11, J18 |
| A value written for one role, never shown back | Yes: `monthsOwed`, `monthlyTotals`, `runId`, `billedThrough` | Register rows 5, 6, 11, 12 (deliberately not shown, data checks) |
| Status-gated rule checked for one transition only | Yes: start and continue against every run state; late additions against every household state | Tables 1–3 |
| Same concept, different word on another screen | Yes: "Monthly billing", "Generate {period} billing", "statement", period and money formats; mock-up toast | R1, R2 |
| Dates computed in UTC where the user means local | Yes, the core risk: "Available from", the server's 1st check, due dates, reminder time, done time | C-block, H13, D2 |
| A derived figure doesn't refresh after a related write | Yes: household totals, directory balance, card sub-line, late-additions list | D3, N1, A2, I8 |
| Zero and "not set" look the same | Yes: no rate vs ₱0; no households; opening ₱0.00 row vs no row; `billedThrough` "" vs missing; v1.1: months owed 0 vs blank; 0 deactivated (sentence dropped) vs 1 | A4, A5, J18, J37, S2, B3 |
| A write silently refused by security rules | Yes: every client write to bills, runs, totals | K4, K5 |
| Double-tap / two devices create duplicates | Yes, the core risk: start, continue, late bill, skip, commit, start at zero; v1.1: late-bill notification, audit and month-total increment; a woken old worker beside the new one; an interrupted opening load retried; a run retried after the month total | E-block, J14, J27, H23, I5, I22, F9, F12, J41 |
| Stale reference | Yes: stale rate; v1.1 stale household count; household added, reactivated or deactivated during the run; late-addition decided by two treasurers | B9, B12, B13, D11, D12, D15, I21 |
| Field added for a query (v1 candidate, passed to Sol Arch by G-17) | Yes: `billedThrough` and now `activeSince` | S1, S2, S7 (NG-5) |
| Backdrop click loses work or leaves stale state | Yes: preview, late-bill, don't-bill and start-at-zero confirms (backdrop and Escape) | B5, P12, P13, P14 |
| A modal appearing mid-flow blocks the next action | Yes: announcement pop-up during the run | P8 |
| Assumed SDK/network behaviour baked into a case | Yes: worker crash and task-queue retry (F1 turns retries off; F10 relies on them); offline press | F6, F10, Q10 (assumptions marked) |
| Data leaking across households or roles | Yes: bills of other households; board and admin access; notifications to the wrong household | K11, H5, H16 |

### Scenario list by mandatory type

- **Negative**: too early; wrong period; already running; already billed; stale rate; `-prod` without go-live; no rate; no households; admin, board, homeowner, guard and removed-treasurer requests; client writes to bills, runs, totals, `config/billing`; second opening load; commit after a run; bad file rows. C1–C4, E2–E8, B9, L1, A4, A5, K-block, J4–J7, J13, J17. **v1.1:** stale household count (B12–B14); first run without the opening choice (A11); zero households at the server (A12); next run with an undecided late addition (I24, I25); continue, late bill and skip before go-live (L5–L7); wrong typed confirmation in the go-live script (L9); .xlsx file (J33); months owed negative or with a credit (J7, J36); amount over the cap (J22); homeowner, guard and admin office reads of runs and month totals (K10, K12).
- **Boundary**: 23:59:59 vs 00:00:00 Manila on the 1st; year rollover; February 28 and leap-year 29; 30-day months; 0, 1, 100, 101 and 623 households; heartbeat 4:59 vs 5:01; reminder 8:59 vs 9:00; centavo rates; opening amount 0, negative, very large; months owed 0. C-block, D6, F1, H13, B11, J18. **v1.1:** catch-up run on the due date itself vs the day after (C14); `activeSince` equal to `startedAt` (D16); heartbeat 4:59 vs 5:01 at the 9:00 reminder (H21); amount exactly ₱1,000,000.00 vs 1,000,000.01 (J22); months owed 0, 999, 1000 (J37, J38); 0, 1 and 2 deactivated, 1 and 3 late additions (B3, B16, I2, I13, I28); net-zero household change between preview and start (B17); household added on Jan 2 before January's run (I29).
- **Usability**: progress as announced text, disabled reasons visible, preview figures as text, full-width button at 375 px, late-additions rows, problem rows readable, in-flight labels, stable layout, focus in confirms. Q-block. **v1.1:** overdue-at-once warning read as part of the dialog (Q11); undecided block in the preview at 375 px (Q12); "decide first" and "opening choice first" reasons visible (Q13); the .xlsx message says what to do (J33).
- **Navigation**: Collections for treasurer and board, refused for admin, homeowner and guard; reload and leave during a run; notification links to Collections and Dues & Payments; Cancel in each confirm; what's highlighted. P-block. **v1.1:** board menu entry and highlight (P9), board reload on Collections (P10), stopped reminder opens the stopped card (P11), deciding a late addition inside the preview keeps the preview open (I26).
- **v1.1 review additions:** negative: A13, E11, I31, S7, P12–P14 (backdrop and Escape); boundary: F11 (lease 4:59 / 5:01), the two-zone dates rule; concurrency and recovery: F9, F10, F12, J41, D17. Usability and navigation: C19 (screen half of C9), P12–P14.

---

## A. Card states

#### TC-08-A1: Before the opening choice, generate is disabled with "Load opening balances, or start everyone at ₱0.00, first."
**Priority** P1 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-11, G-9)
- **Setup:** HH-623, rate set, no run, nothing loaded, "Start with everyone at ₱0.00" not pressed; today Dec 1, 2026.
- **Expected:** "Generate December 2026 billing" shown **disabled**, with "Load opening balances, or start everyone at ₱0.00, first." as visible text next to it; the Opening balances card ("Upload CSV file", "Check file") and "Start with everyone at ₱0.00".
- **Don't assert:** other explanatory text on the card (v1.1 review dropped this question from NG-2).

#### TC-08-A2: The ready card shows last period, rate and active households
**Priority** P1 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** November 2026 billed; today Dec 1, 2026; HH-623.
- **Expected:** "Last billed: November 2026 · Rate ₱1,800.00 per household · 623 active households" and an enabled "Generate December 2026 billing".
- **Don't assert:** —

#### TC-08-A3: The active-household count excludes deactivated households
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer; Admin office deactivates. **Tags:** (v1.1: REQ-003 r6, the household must have nobody linked)
- **Action:** Deactivate HH-9-3 (nobody linked); reload the card.
- **Expected:** "622 active households".
- **Don't assert:** —

#### TC-08-A4: With no active households, generate is disabled with "Add households in Homeowners before billing."
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-12) (BILL-0)
- **Expected:** Button disabled; that line visible as text next to it. The server side is A12.
- **Don't assert:** the server refusal here (A12).

#### TC-08-A5: With no rate saved, generate is disabled with "Set the monthly dues in Settings before billing."
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1 review: split; the server half is A13)
- **Setup:** No `config/payment` (TC-07 SET-NONE).
- **Expected:** Button disabled; that line visible next to it.
- **Don't assert:** the server refusal (A13).

#### TC-08-A6: While running, the progress line replaces the button
**Priority** P2 · **Type** UI/UX · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: slowed worker
- **Expected:** "Billing December 2026… {x} of 623" in the button's place; no generate button.
- **Don't assert:** update frequency.

#### TC-08-A7: After the run the card shows the done line and the next period disabled with its date
**Priority** P1 · **Type** UI/UX · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** "December 2026 billed: 623 bills, ₱1,121,400.00. Done Dec 1, 2026 at 9:05 AM by Carmela Cruz." and "Generate January 2027 billing" disabled with "Available from Jan 1, 2027".
- **Don't assert:** the time (taken from the run).

#### TC-08-A8: A start that fails says "We couldn't start billing. Nothing was created. Try again."
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: block the callable
- **Expected:** That line; no run record and no bill; button enabled again.
- **Don't assert:** —

#### TC-08-A9: Before any opening decision, the "Start with everyone at ₱0.00" choice is shown only once nothing is billed
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Present before the first run; absent afterwards.
- **Don't assert:** —

#### TC-08-A10: The board sees the card read-only with the last result
**Priority** P1 · **Type** Security · **Layer** Unit · **Writes** No
**Role:** Board. **Tags:** (v1.1: G-1)
- **Setup:** December 2026 billed. S-BOARD opens Collections from the menu (P9).
- **Expected:** Last result line and "View only. Board members can't change records."; **no buttons**: no generate, continue, late-addition ("Bill for…", "Don't bill") or opening controls, also while a run is stopped and while a late addition is listed.
- **Don't assert:** the menu path (P9).

#### TC-08-A11: The server refuses a first run before the opening choice is made
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** (v1.1: r5, G-11) · Provisional — design
- **Setup:** No run ever; no opening balances loaded; start-at-zero not pressed (`config/billing.firstPeriod` unset); rate set; today Dec 1, 2026.
- **Action:** `startBillingRun({period: "2026-12", expectedRateCentavos: 180000, expectedHouseholdCount: 623})`.
- **Expected:** Refused; no `billingRuns/2026-12`, no bill; `config/billing` unchanged (the call does not close the opening load).
- **Don't assert:** the error wording.

#### TC-08-A12: The server refuses a run with no active households, with "Add households in Homeowners before billing.", and writes no run record
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** (v1.1: r5, G-12; `@r5-changed`) (BILL-0)
- **Action:** `startBillingRun` for the next period with `expectedHouseholdCount: 0`.
- **Expected:** Refused with the same words as the card; no `billingRuns/{period}` document; no `billing.run` audit entry.
- **Don't assert:** —

#### TC-08-A13: The server refuses a run when no monthly dues are saved
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** (v1.1 review: split from A5)
- **Setup:** No `config/payment`.
- **Action:** `startBillingRun` for the next period with any `expectedRateCentavos`, including 0.
- **Expected:** Refused; no run record, no bill.
- **Don't assert:** the error wording.

## B. Preview and start

#### TC-08-B1: The preview states count, rate, total, due date and deactivated households
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** "Generate December 2026 billing".
- **Expected:** "Generate December 2026 billing? This creates 623 bills of ₱1,800.00 each, a total of ₱1,121,400.00, due Dec 31, 2026. 2 deactivated households are not billed. Check the figures: a wrong bill can only be corrected afterwards, with a reason, one household or one period at a time." with "Generate billing" and "Cancel".
- **Don't assert:** dialog layout.

#### TC-08-B2: No deactivated household gets a bill
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer; data check. **Tags:** (v1.1 review: **owns** this behaviour; S5 is only the environment-wide sweep)
- **Expected:** After the run, "ZZ Bill Inactive 1" and "2" have no December 2026 bill.
- **Don't assert:** —

#### TC-08-B3: With 0 deactivated households the deactivated sentence is left out of the preview
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-14)
- **Setup:** No deactivated households.
- **Expected:** "… due Dec 31, 2026. Check the figures: …": no "deactivated" sentence at all (never "0 deactivated households are not billed."). Singular is B16.
- **Don't assert:** —

#### TC-08-B4: The due date is the last day of the period in Manila
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; data check. **Tags:** Provisional — design
- **Expected:** Every December 2026 bill has `dueDate` "2026-12-31".
- **Don't assert:** —

#### TC-08-B5: Cancel (or dismissing the preview) creates nothing
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** Cancel; reopen and dismiss by backdrop; reopen and press Escape.
- **Expected:** No `billingRuns/2026-12`, no bill; the card unchanged.
- **Don't assert:** whether backdrop closes it.

#### TC-08-B6: "Generate billing" creates the run with the rate snapshot
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — design
- **Expected:** `billingRuns/2026-12` with rate 180000, households to bill 623, `status` running then completed, `startedBy` S-TREAS.
- **Don't assert:** timings.

#### TC-08-B7: Each active household has exactly one December 2026 bill of ₱1,800.00 due Dec 31, 2026
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check after the run. **Tags:** Provisional — design
- **Expected:** 623 documents `bills/2026-12_{householdId}`, one per active household, each `amountCentavos` 180000, `kind` dues, `period` "2026-12", `dueDate` "2026-12-31", same `runId`.
- **Don't assert:** document order.

#### TC-08-B8: New bills carry `adjustedCentavos` 0
**Priority** P3 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** Provisional — design · (v1.1 review: not blocked; Data changes fix `adjustedCentavos` at 0 on create, whatever REQ-046 later does)
- **Expected:** Every new bill has `adjustedCentavos: 0`. **(v1.2, r7)** and no `adjustmentCount` field at all (it is not written on create; a missing count reads as 0, so no back-fill). Applies to run bills, late bills with no completed correction, and opening lines. Layer kept.
- **Don't assert:** —

#### TC-08-B9: If the dues changed since the preview opened, "Generate billing" is refused and nothing is created
**Priority** P1 · **Type** Stale reference · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; second treasurer changes the rate. **Tags:** Staging note: two sessions
- **Setup:** S-TREAS opens the December preview at ₱1,800.00; S-TREAS-2 saves ₱2,000.00 (TC-07).
- **Action:** S-TREAS presses "Generate billing".
- **Expected:** "The monthly dues changed since you opened this preview. Check the new figures."; no run record, no bill; the preview reloads showing ₱2,000.00 and the new total.
- **Don't assert:** reload mechanism.

#### TC-08-B10: `startBillingRun` with a stale expected rate is refused by the server
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** Provisional — design
- **Action:** Call with `expectedRateCentavos` 180000 while `config/payment` holds 200000.
- **Expected:** Refused; no run, no bill.
- **Don't assert:** —

#### TC-08-B11: A centavo rate is totalled exactly
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** Rate ₱1,850.50.
- **Expected:** Preview and done line total "₱1,152,861.50" (623 × 185050 centavos); each bill 185050.
- **Don't assert:** —

#### TC-08-B12: A household added after the preview opened refuses "Generate billing" with "The number of households changed since you opened this preview. Check the new figures."
**Priority** P1 · **Type** Stale reference · **Layer** UI · **Writes** Yes
**Role:** Treasurer; Admin office adds. **Tags:** (v1.1: G-2) · Staging note: two sessions
- **Setup:** S-TREAS opens the December 2026 preview showing 623 bills; S-ADMIN then adds HH-8-2.
- **Action:** S-TREAS presses "Generate billing".
- **Expected:** That message; no run record, no bill; the preview reloads showing 624 bills and the new total.
- **Don't assert:** reload mechanism.

#### TC-08-B13: A household deactivated after the preview opened also refuses the start
**Priority** P2 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Treasurer; Admin office deactivates HH-9-3 (nobody linked). **Tags:** (v1.1: r5, G-2) · Staging note: two sessions
- **Expected:** Same message as B12; no run; the preview reloads with 622 bills and "3 deactivated households are not billed."
- **Don't assert:** —

#### TC-08-B14: `startBillingRun` with a stale `expectedHouseholdCount` is refused by the server
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** (v1.1: r5, G-2) · Provisional — design
- **Action:** Call with `expectedHouseholdCount` 622 and 624 while 623 are active (rate correct).
- **Expected:** Both refused; no run, no bill.
- **Don't assert:** —

#### TC-08-B15: The run record stores `startedAt` and the household count it was started with
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** (v1.1: r5, G-2) · Provisional — design
- **Expected:** `billingRuns/2026-12` has `startedAt` (server time) and households to bill 623, equal to the preview's count.
- **Don't assert:** field names beyond `startedAt`.

#### TC-08-B16: With 1 deactivated household the preview says "1 deactivated household is not billed."
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-14)
- **Setup:** One deactivated household.
- **Expected:** "… due Dec 31, 2026. 1 deactivated household is not billed. Check …"; never "1 deactivated households" or "household(s)".
- **Don't assert:** —

#### TC-08-B17: One household added and one deactivated between preview and start leaves the count unchanged and the run bills the current active set
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer; Admin office. **Tags:** (v1.1: r5, G-2) · Staging note: two sessions
- **Setup:** Preview shows 623; S-ADMIN adds HH-8-2 and deactivates HH-9-3.
- **Expected:** "Generate billing" is accepted (count still 623); exactly 623 bills; HH-8-2 has one (it was active before `startedAt`), HH-9-3 none.
- **Don't assert:** the preview's deactivated sentence after the change (the preview was not refused, so it may still say 2).

## C. Periods and dates (Asia/Manila)

#### TC-08-C1: Before the 1st, generate is disabled with "Available from Dec 1, 2026"
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: clock Nov 28, 2026
- **Setup:** November billed.
- **Expected:** "Generate December 2026 billing" disabled; "Available from Dec 1, 2026" as visible text.
- **Don't assert:** —

#### TC-08-C2: The server refuses a December run requested before Dec 1 Manila
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** Provisional — design
- **Expected:** Refused; no run.
- **Don't assert:** —

#### TC-08-C3: 23:59:59 on Nov 30 Manila is refused; 00:00:00 Dec 1 Manila is allowed, with the server clock in UTC
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** Staging note: controllable clock, server in UTC
- **Action:** Call at Nov 30, 2026 15:59:59 UTC; then at 16:00:00 UTC.
- **Expected:** First refused; second accepted.
- **Don't assert:** —

#### TC-08-C4: Only the month after the last completed run can be started
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer, direct calls. **Tags:** Provisional — design
- **Setup:** November completed; today Dec 15.
- **Action:** Start "2026-11", "2027-01", "2026-10".
- **Expected:** All refused; only "2026-12" can start.
- **Don't assert:** —

#### TC-08-C5: A missed month is billed first and keeps its own, past due date
**Priority** P1 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer; data check. **Tags:** (v1.1: G-4, decision 7)
- **Setup:** October completed; November never run; today Dec 5, 2026.
- **Expected:** The card offers "Generate November 2026 billing" (not December); every November bill has `dueDate` "2026-11-30", never a date after the run (no "15 days after the run"). The preview warning is C13.
- **Don't assert:** the warning here (C13).

#### TC-08-C6: December rolls over to January 2027, due Jan 31, 2027
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: clock Jan 1, 2027
- **Expected:** "Generate January 2027 billing"; bills `period` "2027-01", `dueDate` "2027-01-31"; "Last billed: December 2026" before, "January 2027" after.
- **Don't assert:** —

#### TC-08-C7: February is due on the 28th, and on the 29th in a leap year
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: clock
- **Expected:** February 2027 due "Feb 28, 2027"; February 2028 due "Feb 29, 2028".
- **Don't assert:** —

#### TC-08-C8: A 30-day month is due on the 30th
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** April 2027 due "Apr 30, 2027"; never May 1.
- **Don't assert:** —

#### TC-08-C9: The next period can't start while the current run is running or stopped
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** Staging note: paused worker · (v1.1 review: split; the screen half is C19)
- **Setup:** December running (or stopped); clock Jan 1, 2027.
- **Expected:** `startBillingRun` for "2027-01" refused in both states; no January run or bill.
- **Don't assert:** the card (C19).

#### TC-08-C10: After a completed run the next period opens on its 1st
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: clock Jan 1, 2027 00:00 Manila
- **Expected:** "Generate January 2027 billing" enabled at 00:00:00 Manila Jan 1 (Dec 31 16:00 UTC), disabled one second earlier.
- **Don't assert:** —

#### TC-08-C11: The first period is the one set by the opening-balance step
**Priority** P2 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** ~~Blocked — treasurer (which period is billed first)~~ **v1.2: unblocked (Q18, REQ-008 r8 decision 8)** · Provisional — design
- **Setup:** `config/billing.firstPeriod` = "2026-12", set by "First month to bill" (December 2026) when the opening balances were loaded (J44 shows how it is entered and stored).
- **Expected:** The first offer is "Generate December 2026 billing"; starting any other first period is refused.
- **Don't assert:** the real go-live value (the treasurer's, at go-live).

#### TC-08-C12: The done time shows in Manila on a laptop in another zone
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer, browser zone America/Los_Angeles. **Tags:** —
- **Expected:** "Done Dec 1, 2026 at 9:05 AM" (not Nov 30, 5:05 PM).
- **Don't assert:** —

#### TC-08-C13: A period billed after it ended warns "These bills are due Dec 31, 2026, which has passed, so they will show as overdue at once."
**Priority** P1 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: decision 7, G-4; `@r5-new`) · Staging note: clock Jan 5, 2027
- **Setup:** November 2026 completed; December 2026 not billed; today Jan 5, 2027 Manila.
- **Action:** "Generate December 2026 billing".
- **Expected:** The usual preview text (count, rate, total, "due Dec 31, 2026", deactivated sentence, correction sentence) **and** that warning sentence, inside the same dialog, before "Generate billing".
- **Don't assert:** the warning's position within the dialog.

#### TC-08-C14: The overdue-at-once warning appears only once the due date has passed in Manila
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, decision 7) · Staging note: controllable clock, server in UTC
- **Action:** Open the December 2026 preview on Dec 1, 2026 (normal); at Dec 31, 2026 23:59:59 Manila (Dec 31 15:59:59 UTC; the due date itself); at Jan 1, 2027 00:00:00 Manila (Dec 31 16:00:00 UTC).
- **Expected:** No warning on Dec 1 or at 23:59:59 on Dec 31 (the due date has not passed); the warning at 00:00:00 Jan 1.
- **Don't assert:** —

#### TC-08-C15: Bills from a catch-up run show "Overdue" on the statement at once
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: r5, decision 7) · Staging note: clock Jan 5, 2027
- **Setup:** December 2026 billed on Jan 5, 2027 (C13).
- **Expected:** U-CARLO's statement shows December 2026, due Dec 31, 2026, with REQ-009's overdue status straight after the run.
- **Don't assert:** REQ-009's summary wording.

#### TC-08-C16: The statement notification from a catch-up run states the period's past due date
**Priority** P3 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: r5, decision 7)
- **Expected:** "Your December 2026 statement is ready: ₱1,800.00 due Dec 31, 2026." (not a later date).
- **Don't assert:** —

#### TC-08-C17: After a catch-up run completes, the next period can be generated at once
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r5, decision 7) · Staging note: clock Jan 5, 2027
- **Setup:** December 2026 completed on Jan 5, 2027; no late additions listed.
- **Expected:** "Generate January 2027 billing" enabled straight away (Jan 1 has passed); its preview has **no** overdue warning (due Jan 31, 2027 has not passed).
- **Don't assert:** —

#### TC-08-C18: A catch-up bill carries no penalty or extra charge
**Priority** P3 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** (v1.1: r5, decisions 6 and 7)
- **Expected:** Each December bill from the Jan 5 run is 180000 centavos, `kind` dues, `adjustedCentavos` 0; no other bill or line is written for the household.
- **Don't assert:** —

#### TC-08-C19: While December is running or stopped on Jan 1, the card shows December's progress or stopped line, not a January button
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1 review: split from C9) · Staging note: paused worker, clock Jan 1, 2027
- **Expected:** Running: "Billing December 2026… {x} of 623". Stopped: the stopped line with "Continue billing". No "Generate January 2027 billing" in either.
- **Don't assert:** —

## D. The run itself

#### TC-08-D1: Progress counts up from "0 of 623"
**Priority** P2 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: slowed worker
- **Expected:** "Billing December 2026… 0 of 623", then increasing values, never decreasing, never above 623.
- **Don't assert:** step size.

#### TC-08-D2: The done line names the period, count, total, date, time and treasurer
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** "December 2026 billed: 623 bills, ₱1,121,400.00. Done {Manila date} at {Manila time} by Carmela Cruz."
- **Don't assert:** the time value.

#### TC-08-D3: Each billed household's billed total and balance rise by exactly ₱1,800.00
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** Provisional — design
- **Setup:** Snapshot `billedCentavos` and `balanceCentavos` of 20 sampled households and HH-5-1.
- **Expected:** Each rose by 180000 exactly; `paidCentavos` and `pendingCentavos` unchanged.
- **Don't assert:** —

#### TC-08-D4: Each billed household's `billedThrough` becomes "2026-12"
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** Provisional — design
- **Expected:** All 623; the 2 deactivated keep their previous value.
- **Don't assert:** —

#### TC-08-D5: `monthlyTotals/2026-12.billedCentavos` equals the sum of the period's bills
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** Provisional — design · **v1.2:** runs with TC-46-G15, which owns "the finish writes `billedCentavos` only, never the whole document" (REQ-008 r7, NG-19)
- **Expected:** 112140000 centavos; equal to the run's total and to the sum over `bills` where `period == "2026-12"`.
- **Don't assert:** —

#### TC-08-D6: Page edges: 1, 100, 101 and 623 households
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: BILL-1, BILL-100, BILL-101 projects
- **Expected:** Exactly 1, 100, 101 and 623 bills; each run completed; no household billed twice at the 100/101 edge.
- **Don't assert:** —

#### TC-08-D7: The run record ends `completed` with created count and total
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** Provisional — design
- **Expected:** `status` completed, `createdCount` 623, total 112140000, `finishedAt` set.
- **Don't assert:** —

#### TC-08-D8: Bill ids are `{period}_{householdId}`
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** Provisional — design
- **Expected:** Every new bill's id is "2026-12_" + its `householdId`.
- **Don't assert:** —

#### TC-08-D9: The worker updates the heartbeat after each page
**Priority** P3 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check while running. **Tags:** Provisional — design · Staging note: slowed worker
- **Expected:** `heartbeatAt` and `cursor` move after each page of 100; `createdCount` matches the bills present.
- **Don't assert:** intervals.

#### TC-08-D10: Leaving the page during a run doesn't stop it
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Action:** Start; close the tab; reopen Collections after a minute.
- **Expected:** The run continued on the server; progress or done line shown.
- **Don't assert:** —

#### TC-08-D11: A household added during the run is not billed by it and is listed under late additions
**Priority** P1 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Treasurer; Admin office adds. **Tags:** (v1.1: G-2) · Sol Arch to confirm · Staging note: paused worker
- **Action:** Pause after page 3; add HH-8-2 with an id that sorts after the cursor; resume.
- **Expected:** The run creates exactly 623 bills; HH-8-2 has no December bill from the run; progress never passes "623 of 623"; after the run the card reads "1 household added since December 2026 was billed: Blk 8 Lot 2".
- **Don't assert:** —

#### TC-08-D12: A household deactivated during the run has at most one bill
**Priority** P1 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Treasurer; Admin office deactivates. **Tags:** Staging note: paused worker · (v1.1: REQ-003 r6, only unlinked households can be deactivated)
- **Action:** Deactivate HH-9-3 (nobody linked) before its page and another unlinked household after its page.
- **Expected:** Each has 0 or 1 December bill, never 2; the "after" one has 1. The run completes.
- **Don't assert:** the "before" one's result (REQ: "may or may not").

#### TC-08-D13: A run that bills fewer than planned still completes and says what it did
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-2, "the stored count, less any deactivated during the run")
- **Setup:** As D12, the "before" household skipped.
- **Expected:** `status` completed; the done line's count and total equal the bills created (622, ₱1,119,600.00), never a stuck "stopped at 622 of 623".
- **Don't assert:** —

#### TC-08-D14: 700 households finish within one task's time
**Priority** P3 · **Type** Integration · **Layer** API (staging) · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: SEED-700
- **Expected:** Completed well within 30 minutes; reads and writes near Sol Arch's estimate (about 3 reads and 3–4 writes per household plus notifications).
- **Don't assert:** exact time or counts.

#### TC-08-D15: A household reactivated during the run is skipped even if active when its page is read, and is listed under late additions
**Priority** P1 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Treasurer; Admin office reactivates HH-7-1. **Tags:** (v1.1: r5, G-2) · Sol Arch to confirm · Staging note: paused worker
- **Action:** Start December; pause before HH-7-1's page; reactivate HH-7-1 (its `activeSince` is now after `startedAt`); resume.
- **Expected:** No December bill for HH-7-1 from the run; exactly 623 bills; after the run HH-7-1 is listed under late additions, offered for December 2026 only, with both buttons ("Bill for December 2026" and "Don't bill").
- **Don't assert:** whether the filter is a query or in code (Sol Arch: in code, inside each household's transaction).

#### TC-08-D16: A household whose `activeSince` equals the run's `startedAt` is billed
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Data check. **Tags:** (v1.1: r5, G-2, rule `activeSince <= startedAt`) · Staging note: admin SDK sets `activeSince` to the run's `startedAt` exactly, and to 1 ms after
- **Expected:** The household at `startedAt` exactly has one December bill; the one at 1 ms after has none and is listed under late additions.
- **Don't assert:** —

#### TC-08-D17: A household deactivated after its page was read but before its own transaction gets no bill
**Priority** P2 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Treasurer; Admin office deactivates HH-9-3 (nobody linked). **Tags:** (v1.1 review, Sol Arch: the transaction re-reads `active` and `activeSince`) · Provisional — design · Staging note: emulator hook that pauses the worker between the page read and HH-9-3's transaction
- **Expected:** HH-9-3 has no December bill, its totals and `billedThrough` are unchanged, and nobody is notified; the run completes with 622 bills.
- **Don't assert:** —

#### TC-08-D18: The run writes each household's oldest unpaid due date in the same transaction as its bill
**Priority** P2 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer runs December 2026; data check. **Tags:** v1.2 new · REQ-008 r7 scenario "The open-bill summary is kept up to date by billing" (REQ-046 decision 12) · Provisional — design · Staging note: kill the worker between two households · **Dates (review PB-10): today passed in; run in Asia/Manila and UTC**
- **Setup:** HH-5-1 owes nothing and has `oldestUnpaidDue` null; HH-4-12 has November 2026 unpaid (`oldestUnpaidDue` "2026-11-30"). **(SA-7)** HH-CR holds a ₱2,000.00 credit and no open bill.
- **Expected:** After the run: HH-5-1's `oldestUnpaidDue` is the string "2026-12-31" (never a timestamp); HH-4-12's stays "2026-11-30"; `openBills` moved in the same write as each bill. A household whose transaction was killed has neither its bill nor the new value. **(SA-7)** HH-CR: the ₱1,800.00 bill is covered by the credit, so `openBills` is empty and `oldestUnpaidDue` stays null. Control: a worker that writes the new bill's `dueDate` unconditionally must fail this case.
- **Don't assert:** any screen (no R1 screen shows it; REQ-018 reads it in R2). The `summariseOpenBills()` rules themselves (TC-15, TC-46 N-block).

## E. Never billed twice

#### TC-08-E1: Pressing "Generate billing" twice quickly makes 623 bills
**Priority** P1 · **Type** Concurrency · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** "Saving…" and disabled while in flight; exactly 623 December bills; one run record.
- **Don't assert:** —

#### TC-08-E2: Two treasurers pressing at once start one run; the second sees "December 2026 is already being billed."
**Priority** P1 · **Type** Concurrency · **Layer** UI · **Writes** Yes
**Role:** Treasurer and second treasurer. **Tags:** Staging note: two sessions
- **Expected:** One run; 623 bills; the second press shows "December 2026 is already being billed." (or "…already billed." if it finished first).
- **Don't assert:** which message.

#### TC-08-E3: Starting a completed period is refused with "December 2026 is already billed."
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer, stale tab. **Tags:** (v1.1 review: split; the direct call is E11)
- **Action:** From a tab opened before the run (preview open), press "Generate billing" after the run completed.
- **Expected:** "December 2026 is already billed." shown; the card then shows the done line.
- **Don't assert:** bill counts (E11).

#### TC-08-E4: Ten parallel starts create one run and 623 bills
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer, 10 parallel calls. **Tags:** Provisional — design
- **Expected:** One `billingRuns/2026-12`; 9 refusals; 623 bills; every household's balance up by 180000 once.
- **Don't assert:** which call won.

#### TC-08-E5: A notification is not duplicated by parallel starts
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Data check after E4. **Tags:** Provisional — design
- **Expected:** One `stmt_2026-12_{hh}_{uid}` per linked person.
- **Don't assert:** —

#### TC-08-E6: Two treasurers pressing "Continue billing" at once start one worker
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer and second treasurer. **Tags:** Staging note: stopped run, two sessions
- **Expected:** One lease taken; one worker; exactly 623 bills at the end; each total raised once.
- **Don't assert:** —

#### TC-08-E7: "Continue" while a live worker holds the lease is refused
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** Provisional — design
- **Setup:** Running, fresh heartbeat.
- **Expected:** `continueBillingRun` refused; no second worker.
- **Don't assert:** —

#### TC-08-E8: "Continue" on a completed or non-existent run is refused
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** —
- **Expected:** Both refused; nothing changes.
- **Don't assert:** —

#### TC-08-E9: A stale tab showing "Continue billing" after someone else continued
**Priority** P3 · **Type** Stale reference · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** Pressing it is refused or shows the progress; never a second worker.
- **Don't assert:** message.

#### TC-08-E10: "Generate" on a stopped run is refused as already being billed
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** —
- **Expected:** "December 2026 is already being billed."; the only way forward is Continue.
- **Don't assert:** —

#### TC-08-E11: The server refuses starting a completed period and creates nothing
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** (v1.1 review: split from E3)
- **Action:** `startBillingRun` for "2026-12" after it completed, with the correct rate and count.
- **Expected:** Refused; still 623 December bills; run record unchanged (status, count, total, `finishedAt`); no second `billing.run` entry.
- **Don't assert:** the error wording.

## F. An interrupted run is finished, not repeated

#### TC-08-F1: With no progress for 5 minutes after 410 of 623, the card shows the stopped line with "Continue billing"
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: kill the worker after 410 **with the task queue's automatic retries turned off or used up** (v1.1 review: otherwise a retry resumes the run, F10, and "stopped" never appears)
- **Expected:** "December 2026 billing stopped at 410 of 623. Press Continue to finish it. Bills already created won't be made again." with "Continue billing".
- **Don't assert:** —

#### TC-08-F2: "Continue billing" creates the remaining 213 bills
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** 213 new bills; run completed; done line shows 623.
- **Don't assert:** —

#### TC-08-F3: After resuming, exactly 623 bills exist
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** —
- **Expected:** 623 December bills; none duplicated.
- **Don't assert:** —

#### TC-08-F4: After resuming, each balance went up by ₱1,800.00 exactly once
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** Provisional — design
- **Expected:** For all 623, `balanceCentavos` after − before = 180000; especially the households of the page that was in progress when the worker died.
- **Don't assert:** —

#### TC-08-F5: A resumed run gives nobody a second notification
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** Provisional — design · (v1.1 review: H3 merged into this case)
- **Expected:** Each linked person has exactly one December statement notification, id `stmt_2026-12_{hh}_{uid}`, including the people of the page that was in progress when the worker died.
- **Don't assert:** —

#### TC-08-F6: A worker killed in the middle of one household leaves that household all-or-nothing
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** Staging note: kill inside a transaction · Assumption: the emulator rolls back an interrupted transaction
- **Expected:** That household has either the bill, the raised totals, `billedThrough` and its notifications, or none of them.
- **Don't assert:** which.

#### TC-08-F7: The heartbeat threshold: 4 minutes 59 seconds is still running; 5 minutes 1 second is stopped
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: controllable clock
- **Expected:** Progress line at 4:59; stopped line at 5:01. `status` stays `running` in both (stopped is not stored).
- **Don't assert:** the 5:00 exact case. The server side of the same threshold is F11.

#### TC-08-F8: A stale heartbeat older than 10 minutes raises the owner's alert
**Priority** P3 · **Type** Integration · **Layer** Manual (staging) · **Writes** No
**Role:** Observability (staging). **Tags:** Staging note: alerting policy
- **Expected:** One alert; also an alert if a period isn't billed by the 5th.
- **Don't assert:** channel.

#### TC-08-F9: A paused worker that wakes after Continue started a second worker stops at its next page
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1 review, Sol Arch) · Provisional — design · Staging note: pause worker A for more than 5 minutes after 410; press "Continue billing" (worker B); then release A
- **Expected:** A writes nothing further after its current household and stops at its next page; only the lease holder (B) writes `cursor`, `createdCount` and `heartbeatAt`; `createdCount` and the progress never exceed 623; exactly 623 bills; every total raised once.
- **Don't assert:** which household A was on when released.

#### TC-08-F10: After a worker crash, the task queue's automatic retry resumes from the cursor and raises totals once
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** (v1.1 review, Sol Arch) · Assumption: the emulator's task queue retries a failed task as configured · Staging note: crash the worker once after 410, retries on
- **Expected:** With no Continue pressed, the run completes with 623 bills; each balance up by 180000 exactly once; one notification per linked person; the card never needs "Continue billing" if the retry starts within 5 minutes.
- **Don't assert:** the retry delay.

#### TC-08-F11: `continueBillingRun` is refused at 4 minutes 59 seconds without a heartbeat and accepted at 5 minutes 1 second
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** (v1.1 review, Sol Arch) · Provisional — design · Staging note: controllable clock
- **Expected:** Refused (live lease) at 4:59; accepted and the lease taken at 5:01. The server's threshold is the card's: the card shows "stopped" exactly when the lease has expired (F7), so a treasurer never sees "Continue billing" that the server refuses, nor the reverse.
- **Don't assert:** the 5:00 exact case.

#### TC-08-F12: A worker stopped after writing the month total but before `completed` writes one `billing.run` entry on retry
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** (v1.1 review, Sol Arch) · Staging note: kill the worker between the `monthlyTotals` set and the `status: completed` write; then retry or Continue
- **Expected:** After the retry: `status` completed; `monthlyTotals/2026-12` still 112140000 (set, not added); exactly one `billing.run` entry for December.
- **Don't assert:** —

## G. The rate at the moment the run starts

#### TC-08-G1: A rate change during the run doesn't change any of its bills
**Priority** P1 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Treasurer; second treasurer changes the rate mid-run. **Tags:** Staging note: paused worker
- **Expected:** All 623 December bills ₱1,800.00, including those created after the change.
- **Don't assert:** —

#### TC-08-G2: The next period's preview uses the new rate
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** January 2027 preview "bills of ₱2,000.00 each".
- **Don't assert:** —

#### TC-08-G3: A resumed run uses the snapshot, not the current rate
**Priority** P1 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** Run stops at 410; rate changed to ₱2,000.00; Continue.
- **Expected:** The remaining 213 bills are ₱1,800.00.
- **Don't assert:** —

## H. Notifications and the reminder

#### TC-08-H1: Each linked person gets "Your December 2026 statement is ready: ₱1,800.00 due Dec 31, 2026."
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Expected:** One notification with that text in his bell.
- **Don't assert:** unread badge (H17).

#### TC-08-H2: A household with nobody linked gets a bill and no notification
**Priority** P1 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** —
- **Expected:** The 173 unlinked households each have a bill and no `stmt_` notification.
- **Don't assert:** —

#### ~~TC-08-H3: A resumed run sends no second notification~~ — Retired in v1.1
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Retired in v1.1 (review):** the same behaviour as F5 (one behaviour per case). Its id assertion `stmt_2026-12_{hh}_{uid}` moved into F5.

#### TC-08-H4: Two people in one household each get their own notification
**Priority** P2 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** U-JUAN and U-SPOUSE. **Tags:** —
- **Expected:** Each has one; reading one leaves the other unread (REQ-011).
- **Don't assert:** —

#### TC-08-H5: Nobody gets a notification about another household
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-MARIA). **Tags:** —
- **Expected:** U-MARIA has exactly one statement notification, for her own household's amount; none naming HH-5-1 or HH-4-12.
- **Don't assert:** —

#### TC-08-H6: People still linked to a deactivated household get no bill and no billing notification
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner U-ANA (linked to HH-LEG); data check. **Tags:** (v1.1: G-15) · Staging note: data in an old shape (REQ-003 r6 refuses deactivating a linked household, so HH-LEG is seeded by admin SDK)
- **Expected:** After the December run, HH-LEG has no December bill; U-ANA has no `stmt_2026-12_…` notification and no billing notification of any kind.
- **Don't assert:** —

#### TC-08-H7: A treasurer who is a homeowner gets her household's statement notification
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** S-TREAS-HO. **Tags:** —
- **Expected:** One `stmt_` notification for HH-C, seen in "My household".
- **Don't assert:** which view shows the bell.

#### TC-08-H8: A person removed from a household before the run gets no notification
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Former member of HH-5-1 (removed after a sale). **Tags:** —
- **Expected:** No December notification for the removed person; the current members get one.
- **Don't assert:** —

#### TC-08-H9: At 9:00 AM Manila on Dec 1, every treasurer gets "December 2026 isn't billed yet. Open Collections to generate it."
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** S-TREAS, S-TREAS-2, S-TREAS-HO. **Tags:** Staging note: trigger the schedule with a controllable clock
- **Setup:** No `billingRuns/2026-12` at 9:00 Manila.
- **Expected:** One reminder per treasurer with that text.
- **Don't assert:** —

#### TC-08-H10: The reminder is sent once per period
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurers. **Tags:** Provisional — design · **NG-4** (id shape, v1.1 review)
- **Action:** Run the reminder job twice on Dec 1 for December.
- **Expected:** One reminder per treasurer for that reminder month. Sol Arch's id is `billrem_{period}_{yyyymm}_{uid}` (here `billrem_2026-12_202612_{uid}`), keyed by the month the reminder is sent.
- **Don't assert:** the id string until the BA records NG-4 (REQ-008 still reads `billrem_{period}_{uid}`).

#### TC-08-H11: No reminder when the run already exists
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** Treasurers. **Tags:** (v1.1: G-5)
- **Setup:** Run started at 8:30 AM Dec 1 and completed before 9:00.
- **Expected:** No `billrem_` and no `billstop_` notification at 9:00. A run still running with a fresh heartbeat is H20; a stopped run reminds (H18).
- **Don't assert:** —

#### TC-08-H12: The admin office, board and homeowners get no reminder
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Admin office, Board, Homeowner. **Tags:** —
- **Expected:** None.
- **Don't assert:** —

#### TC-08-H13: The reminder runs at 9:00 Manila, not 9:00 UTC
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurers. **Tags:** Staging note: schedule time zone
- **Expected:** Schedule `0 9 1 * *` with `timeZone: Asia/Manila`: fires at 01:00 UTC on the 1st. A run started at 8:59 Manila suppresses it; one started at 9:01 doesn't.
- **Don't assert:** —

#### TC-08-H14: A removed treasurer gets no reminder
**Priority** P3 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-EXTREAS. **Tags:** —
- **Expected:** None.
- **Don't assert:** —

#### TC-08-H15: A late bill sends each linked person of the household "Your December 2026 statement is ready: ₱1,800.00 due Dec 31, 2026."
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner linked to HH-8-2. **Tags:** (v1.1: G-6)
- **Setup:** HH-8-2 added Dec 10 with a linked person; S-TREAS confirms "Bill for December 2026".
- **Expected:** One notification with that text, id `stmt_2026-12_{HH-8-2}_{uid}`; the amount is the late bill's.
- **Don't assert:** unread badge.

#### TC-08-H16: The statement notification amount is the household's bill, not the household's balance
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Homeowner linked to HH-3-9 (opening ₱9,000.00). **Tags:** —
- **Expected:** "Your December 2026 statement is ready: ₱1,800.00 due Dec 31, 2026." (the period's bill), not ₱10,800.00.
- **Don't assert:** —

#### TC-08-H17: The unread count rises by one per new notification
**Priority** P3 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Expected:** Bell count up by exactly 1 after the run.
- **Lane:** exclusive — asserts U-CARLO's unread badge.

#### TC-08-H18: A run stopped before 9:00 on the 1st sends every treasurer "December 2026 billing stopped at 410 of 623. Open Collections to finish it."
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** S-TREAS, S-TREAS-2, S-TREAS-HO. **Tags:** (v1.1: r5, G-5; `@r5-new`) · Staging note: kill the worker after 410 at 8:30 Manila; trigger the schedule with a controllable clock
- **Expected:** At 9:00 Manila, one notification per treasurer with that text, id `billstop_2026-12_{uid}`.
- **Don't assert:** —

#### TC-08-H19: The stopped-run reminder is sent once per period
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurers. **Tags:** (v1.1: r5, G-5) · Provisional — design
- **Action:** Run the reminder job twice for December while the run is stopped.
- **Expected:** One `billstop_2026-12_{uid}` per treasurer.
- **Don't assert:** —

#### TC-08-H20: A run still progressing at 9:00 gets no reminder of either kind
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** Treasurers. **Tags:** (v1.1: r5, G-5) · Staging note: slowed worker
- **Setup:** Run started at 8:58, heartbeat fresh at 9:00.
- **Expected:** No `billrem_` and no `billstop_` notification.
- **Don't assert:** —

#### TC-08-H21: At 9:00 a heartbeat 4 minutes 59 seconds old sends no stopped reminder; 5 minutes 1 second old sends one
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurers. **Tags:** (v1.1: r5, G-5) · Staging note: controllable clock
- **Expected:** Last heartbeat 8:55:01 → none; 8:54:59 → `billstop_`.
- **Don't assert:** the exactly-5:00 case.

#### TC-08-H22: A stopped run gets the stopped reminder, not "isn't billed yet"
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** Treasurers. **Tags:** (v1.1: r5, G-5)
- **Setup:** As H18.
- **Expected:** No `billrem_2026-12_{uid}` for any treasurer; only the `billstop_` one.
- **Don't assert:** —

#### TC-08-H23: Pressing "Bill for December 2026" twice sends the household's people one notification each
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer (double tap and a direct second call); homeowner linked to HH-8-2. **Tags:** (v1.1: r5, G-6)
- **Expected:** One `stmt_2026-12_{HH-8-2}_{uid}` per linked person; exactly one `billing.lateBill` entry (v1.1 review).
- **Don't assert:** —

#### TC-08-H24: A late bill for a household with nobody linked creates the bill and no notification
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer; data check. **Tags:** (v1.1: r5, G-6)
- **Expected:** One December bill; no `stmt_` notification for that household.
- **Don't assert:** —

#### TC-08-H25: On Jan 1 with December never billed, each treasurer gets one reminder naming December 2026
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurers. **Tags:** (v1.1: r5, decision 7) · **NG-4** (Sol Arch's answer, for the BA to record) · Staging note: clock Jan 1, 2027 09:00 Manila
- **Setup:** November 2026 completed; December 2026 never run; one December reminder already sent on Dec 1.
- **Expected:** Exactly one new reminder per treasurer on Jan 1: "December 2026 isn't billed yet. Open Collections to generate it." (the oldest unbilled period), id `billrem_2026-12_202701_{uid}`, distinct from Dec 1's; it leads to Collections, where "Generate December 2026 billing" is offered. No reminder naming January 2027.
- **Don't assert:** the id string until the BA records NG-4.

#### TC-08-H26: In a "-prod" project before go-live, no billing reminder is written
**Priority** P3 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Treasurers. **Tags:** (v1.1: r5, G-13) · **NG-3** (Sol Arch's answer: the reminder follows the go-live guard; for the BA to confirm) · Staging note: emulator project id ending `-prod`, `goLive` unset; trigger the schedule at 9:00 Manila on the 1st with no run, and again with a seeded stopped run
- **Expected:** No `billrem_` and no `billstop_` notification for any treasurer in either state.
- **Don't assert:** —

## I. Late additions

#### TC-08-I1: A household added after the period was billed gets no bill automatically
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Admin office adds HH-8-2 on Dec 10, 2026. **Tags:** —
- **Expected:** No `bills/2026-12_{HH-8-2}`; `billedThrough` "".
- **Don't assert:** —

#### TC-08-I2: The card lists it: "1 household added since December 2026 was billed: Blk 8 Lot 2"
**Priority** P1 · **Type** UI/UX · **Layer** UI (staging) · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-14, singular confirmed)
- **Expected:** That line with "Bill for December 2026" and "Don't bill"; never "household(s)".
- **Don't assert:** —

#### TC-08-I3: "Bill for December 2026" asks "Bill Blk 8 Lot 2 ₱1,800.00 for December 2026, due Dec 31, 2026?"
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** **v1.2:** December 2026 never corrected (REQ-008 r7: "otherwise as before"); the longer confirm for a corrected period, with "{period} was corrected by {signed total} per bill…" and the left-out line, is TC-46-M17 and M10
- **Expected:** That confirm; Cancel creates nothing.
- **Don't assert:** —

#### TC-08-I4: Confirming creates one December bill and updates the household
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — design
- **Expected:** One `bills/2026-12_{HH-8-2}` of 180000 due 2026-12-31; totals up by 180000; `billedThrough` "2026-12"; it leaves the list.
- **Don't assert:** —

#### TC-08-I5: Pressing it again does not create a second bill
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer (double tap; and a direct second call). **Tags:** (v1.1 review: audit added)
- **Expected:** Still one bill; totals raised once; exactly one `billing.lateBill` entry.
- **Don't assert:** —

#### TC-08-I6: The late bill is logged
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Board reads the log. **Tags:** **v1.2:** never-corrected period, so the entry has empty `appliedRunIds` / `skippedRunIds` and no suffix (REQ-006 r6); the suffix " · 1 correction left out (would go below ₱0.00)" and its plural are TC-06-A39 / TC-46-M10
- **Expected:** "Carmela Cruz (Treasurer) billed Blk 8 Lot 2 for December 2026".
- **Don't assert:** —

#### TC-08-I7: "Don't bill" asks "Don't bill Blk 8 Lot 2 for December 2026? It will be billed with everyone from January 2027."
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** That confirm.
- **Don't assert:** —

#### TC-08-I8: Confirming "Don't bill" removes it from the list with no bill
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — design
- **Expected:** No December bill; `billedThrough` "2026-12"; not listed after reload.
- **Don't assert:** —

#### TC-08-I9: A skipped household is billed with everyone the next month
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** The January 2027 run creates its bill; still no December bill.
- **Don't assert:** —

#### TC-08-I10: The skip is logged
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Board reads the log. **Tags:** —
- **Expected:** "Carmela Cruz (Treasurer) chose not to bill Blk 8 Lot 2 for December 2026".
- **Don't assert:** —

#### TC-08-I11: A household reactivated after the period was billed is listed for that period only
**Priority** P1 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer; Admin office reactivates HH-7-1 on Dec 10. **Tags:** —
- **Setup:** HH-7-1 deactivated in October (last billed September or October).
- **Expected:** Listed under late additions; only "Bill for December 2026" offered; no October or November bill can be created by any button or call.
- **Don't assert:** —

#### TC-08-I12: A household added before the run is billed with everyone
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Admin office adds HH-8-2 on Nov 20. **Tags:** —
- **Expected:** A December bill from the run; not listed as a late addition.
- **Don't assert:** —

#### TC-08-I13: Several late additions are listed together
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-14)
- **Setup:** Three added after December was billed.
- **Expected:** "3 households added since December 2026 was billed: …" with each lot and its own two buttons; never "household(s)". The singular form is I2.
- **Don't assert:** lot order.

#### ~~TC-08-I14: A late addition still undecided when the next period is billed~~ — Retired in v1.1
**Priority** P2 · **Type** Stale reference · **Layer** TBD — QE · **Writes** Yes
**Retired in v1.1:** contradicted by REQ-008 r5 (G-3): the next period can no longer be billed while a late addition is undecided, so the v1 setup ("the January run bills it") cannot happen. Replaced by I23 (preview lists it), I24 (Generate disabled), I25 (server refuses), I26 and I27 (decide from the preview).

#### TC-08-I15: A late bill after the rate changed uses the period's run snapshot, ₱1,800.00
**Priority** P1 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-7)
- **Setup:** December billed at ₱1,800.00; rate then changed to ₱2,000.00; HH-8-2 added Dec 20.
- **Expected:** The confirm reads "Bill Blk 8 Lot 2 ₱1,800.00 for December 2026, due Dec 31, 2026?"; the bill is 180000 centavos; HH-8-2's totals rise by 180000.
- **Don't assert:** —

#### TC-08-I16: A household deactivated and reactivated after it was already billed is not listed again
**Priority** P1 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Admin office; Treasurer. **Tags:** (v1.1: REQ-003 r6, an unlinked household; v1 used linked HH-5-1, which can no longer be deactivated)
- **Setup:** HH-9-3 (nobody linked) billed for December; deactivated Dec 15; reactivated Dec 20 (its `activeSince` moves to Dec 20).
- **Expected:** Not in late additions; still one December bill.
- **Don't assert:** —

#### TC-08-I17: The late-additions list appears only after a period is billed
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Before the first run, no late-additions list even though every household has `billedThrough` "".
- **Don't assert:** —

#### TC-08-I18: `billHousehold` refuses any period but the latest billed one
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer, direct calls. **Tags:** Provisional — design
- **Action:** Bill HH-7-1 for "2026-10" and "2027-01".
- **Expected:** Both refused.
- **Don't assert:** —

#### TC-08-I19: `billHousehold` refuses a household that already has the bill, or is inactive
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer, direct calls. **Tags:** —
- **Expected:** Refused (or a no-op) for HH-5-1 (already billed); refused for "ZZ Bill Inactive 1"; totals unchanged.
- **Don't assert:** which of refusal or no-op for the first.

#### TC-08-I20: `skipLateBill` refuses an already-billed household
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** —
- **Expected:** No change to its bill or totals; no `billing.skip` entry.
- **Don't assert:** —

#### TC-08-I21: Two treasurers choose "Bill" and "Don't bill" at once
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer and second treasurer. **Tags:** Staging note: two sessions
- **Expected:** One outcome only: either one bill with `billing.lateBill`, or no bill with `billing.skip`; never a bill **and** a skip entry.
- **Don't assert:** which.

#### TC-08-I22: A late bill raises December's month total by ₱1,800.00 exactly once
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer (one press, then a double tap and a direct second call); data check. **Tags:** (v1.1: r5, G-18) · ~~Sol Arch to confirm~~ **v1.2 review (SA-18):** confirmed, a field increment in `billHousehold`'s own transaction (REQ-008 G-18, r7); Layer kept
- **Setup:** December completed, never corrected; `monthlyTotals/2026-12.billedCentavos` = 112140000.
- **Expected:** After "Bill for December 2026" for HH-8-2: 112320000; unchanged by the repeat presses; equal to the sum of December `dues` bills (S6). **(SA-18)** `adjustedCentavos` on that document is unchanged (the case with corrections is TC-46-G20).
- **Don't assert:** —

#### TC-08-I23: On Jan 1 the January preview lists an undecided late addition: "Decide on 1 household added since December 2026 was billed before generating January 2027 billing: Blk 8 Lot 2"
**Priority** P1 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-3; `@r5-new`) · Staging note: clock Jan 1, 2027
- **Setup:** HH-8-2 added Dec 10; nobody decided.
- **Action:** "Generate January 2027 billing".
- **Expected:** That line in the preview, with "Bill for December 2026" and "Don't bill" for Blk 8 Lot 2.
- **Don't assert:** the rest of the preview text.

#### TC-08-I24: "Generate billing" stays disabled while a late addition is undecided
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-3)
- **Expected:** In the I23 preview, "Generate billing" is disabled; its reason is the "Decide on…" line (Q13).
- **Don't assert:** —

#### TC-08-I25: The server refuses a January run while a December late addition is undecided
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** (v1.1: r5, G-3) · Provisional — design
- **Action:** `startBillingRun` for "2027-01" with the correct rate and count.
- **Expected:** Refused; no `billingRuns/2027-01`, no January bill; HH-8-2's `billedThrough` still "".
- **Don't assert:** the error wording.

#### TC-08-I26: Pressing "Bill for December 2026" in the January preview bills December and then lets January start
**Priority** P2 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r5, G-3)
- **Action:** In the I23 preview, "Bill for December 2026", confirm; then "Generate billing".
- **Expected:** One December bill for HH-8-2 (as I4); the "Decide on…" line is gone and "Generate billing" enabled; the January run bills HH-8-2 too (624 bills).
- **Don't assert:** whether the preview stays open or reopens after the confirm.

#### TC-08-I27: Pressing "Don't bill" in the January preview skips December and then lets January start
**Priority** P2 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r5, G-3)
- **Expected:** No December bill for HH-8-2, `billedThrough` "2026-12", one `billing.skip` entry; "Generate billing" enabled; the January run bills HH-8-2.
- **Don't assert:** —

#### TC-08-I28: Three undecided late additions read "Decide on 3 households added since December 2026 was billed before generating January 2027 billing: …"
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-3, G-14)
- **Expected:** Plural wording, each lot with its own two buttons; "Generate billing" enabled only after all three are decided.
- **Don't assert:** lot order.

#### TC-08-I29: A household added on Jan 2, before January is billed, is a December late addition that must be decided first
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Admin office adds HH-8-2 on Jan 2, 2027; Treasurer. **Tags:** (v1.1: r5, G-3; query `billedThrough < previousPeriod`)
- **Expected:** HH-8-2 is listed as "added since December 2026 was billed" with "Bill for December 2026" and "Don't bill"; the January run is blocked until decided.
- **Don't assert:** which choice is sensible (the treasurer's; the HOA board's mid-month question is still open).

#### TC-08-I30: The first run ever is not blocked by households that have never been billed
**Priority** P1 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r5, G-3, "with at least one run done")
- **Setup:** Started at ₱0.00, no run yet; every household has `billedThrough` "".
- **Expected:** No "Decide on…" line; "Generate December 2026 billing" can start and completes.
- **Don't assert:** —

#### TC-08-I31: `billHousehold` and `skipLateBill` for a period are refused while that period's run is running or stopped
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer, direct calls. **Tags:** (v1.1 review, Sol Arch) · **NG-7** (Sol Arch's answer, for the BA to confirm) · Provisional — design · Staging note: paused worker; then a stopped run
- **Setup:** December running (paused before HH-8-2's page), then stopped; HH-8-2 added after `startedAt` (D11), so it will be a late addition.
- **Action:** `skipLateBill` and `billHousehold` for HH-8-2 and "2026-12", in each state.
- **Expected:** All refused; no bill, no `billedThrough` change, no `billing.skip` or `billing.lateBill`. Once December is completed, exactly one of the two succeeds (I21). Without this rule, a skip made mid-run could still be followed by a bill.
- **Don't assert:** the error wording.

#### TC-08-I32: A late bill writes the household's oldest unpaid due date in its own transaction
**Priority** P2 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer bills HH-8-2 late; data check. **Tags:** v1.2 new · REQ-008 r7 "`oldestUnpaidDue`" rule and scenario (decision 12) · Provisional — design · **Dates (review PB-10): today passed in; run in Asia/Manila and UTC**
- **Setup:** December 2026 completed, never corrected; HH-8-2 added after the run, owing nothing, `oldestUnpaidDue` null. **(SA-7)** Variant: HH-8-2 holds a ₱2,000.00 credit (opening credit, seeded).
- **Expected:** After "Bill for December 2026": `oldestUnpaidDue` "2026-12-31" and `openBills` updated in the same transaction as the bill; a refused late bill (I19) leaves both unchanged. **(SA-7)** Credit variant: `openBills` empty and `oldestUnpaidDue` still null. Control: writing the new bill's `dueDate` unconditionally must fail.
- **Don't assert:** any screen.

#### TC-08-I33: A late bill into a closed month is refused and writes nothing
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** v1.2 new · REQ-008 r7 rule "A late bill into a closed month is refused" (no Gherkin) · Staging note: `monthlyTotals/{month}.closed` seeded with the admin SDK (nothing closes a month in R1; REQ-024 is R2) · **Keeper** of both halves (review PB-2, fix plan; TC-46-M22 retires to I33(b)) · **Dates (review PB-10): today passed in (Jan 5, 2027 for (b)); run in Asia/Manila and UTC**
- **Setup:** December 2026 completed; HH-8-2 a late addition. Case (a): `monthlyTotals/2026-12.closed` true. Case (b): December open, the late bill made on Jan 5, 2027 after a bulk correction of December, with `monthlyTotals/2027-01.closed` true (the month the correction lines would be dated in).
- **Expected:** Both refused; no bill, no correction line, no `billedThrough` change, no `monthlyTotals` change, no notification, no `billing.lateBill` entry.
- **Don't assert:** the refusal copy (it comes with REQ-024, R2); what the treasurer does next (REQ-024 review open question).

## J. Opening balances

#### TC-08-J1: Checking the file reports "623 rows: 610 ready, 13 with problems" with each problem row
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-9, CSV only)
- **Action:** "Upload CSV file" with OB-623.csv; "Check file".
- **Expected:** That summary; each of the 13 rows listed with its lot and reason.
- **Don't assert:** the order of problem rows. Other formats: J33.

#### TC-08-J2: Checking saves nothing to households or bills
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** —
- **Expected:** No `opening_` bill; household totals and `config/billing` unchanged (only `importRuns/{id}`).
- **Don't assert:** —

#### TC-08-J3: A negative row reads "Blk 6 Lot 4: credit of ₱1,200.00"
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** That line in the check result, counted as ready.
- **Don't assert:** —

#### TC-08-J4: A lot not in the directory reads "Blk 99 Lot 1 isn't in the directory."
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** That reason on its row.
- **Don't assert:** —

#### TC-08-J5: A bad amount reads "Amount must be a number, like 5400.00"
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "1,8OO" → that reason.
- **Don't assert:** —

#### TC-08-J6: A lot listed twice reads "{lot} appears twice in the file."
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** That reason; neither row loaded (v1.1: G-9 adopts REQ-003's file rules, including its in-file duplicate rule).
- **Don't assert:** —

#### TC-08-J7: A negative or non-whole months owed is a problem row
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-10) · **NG-2** (wording for "2.5")
- **Action:** Rows for Blk 3 Lot 9, Amount 5400, Months owed "-2"; and "2.5".
- **Expected:** "-2" → "Months owed must be a whole number, 0 or more." "2.5" → a problem row, not loaded, never rounded.
- **Don't assert:** whether "2.5" reads "Months owed must be a whole number." or the r5 "…, 0 or more." (NG-2).

#### TC-08-J8: Loading creates one "Balance before December 2026" line per positive amount
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer; Homeowner linked to HH-3-9 reads. **Tags:** Provisional — design · ~~Blocked — treasurer (first period)~~ **v1.2: unblocked (Q18, r8 decision 8)**
- **Setup (v1.2):** "Balances as of" Nov 30, 2026; "First month to bill" December 2026.
- **Action:** "Load 610 opening balances"; confirm.
- **Expected:** `bills/opening_{HH-3-9}` with `kind` opening, 900000 centavos, `period` "2026-11" (the month before the first billed period), `dueDate` "2026-11-30" (the "as of" date); the statement shows "Balance before December 2026 · ₱9,000.00".
- **Don't assert:** —

#### TC-08-J9: An opening balance counts as overdue from the "as of" date
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner linked to HH-3-9. **Tags:** ~~Blocked — treasurer (as-of date)~~ **v1.2: unblocked (Q18)** · Clock
- **Setup (v1.2):** Loaded with "Balances as of" Oct 31, 2026 and first month November 2026 (r8 scenario "The dates are stored with the load"); today Dec 2, 2026.
- **Expected:** The opening line "Balance before November 2026", due Oct 31, 2026, reads "Overdue" (REQ-009 "The opening balance is the first line").
- **Don't assert:** —

#### TC-08-J10: A negative amount is stored as credit, not as a bill
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check; Homeowner linked to HH-6-4 reads. **Tags:** Provisional — design · depends on REQ-009 decision 2 (keep credit)
- **Expected:** `bills/opening_{HH-6-4}` with `kind` openingCredit and a positive amount 120000; no bill with a negative amount; the statement shows "Credit before December 2026 · ₱1,200.00".
- **Don't assert:** —

#### TC-08-J11: Months owed, where given, is stored
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** —
- **Expected:** HH-3-9's opening record has `monthsOwed` 5; rows without the column have none (not 0).
- **Don't assert:** —

#### TC-08-J12: Households not in the file start at ₱0.00
**Priority** P1 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Homeowner of a household not in OB-623. **Tags:** —
- **Expected:** No opening record; statement has no opening line; balance ₱0.00 before the first bill.
- **Don't assert:** —

#### TC-08-J13: After loading, "Load opening balances" is gone and the server refuses a second load
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Treasurer; direct call. **Tags:** (v1.1 review: an interrupted load's retry with the same check result is allowed, J41)
- **Setup:** OB-623 loaded completely (`openingClosed` true).
- **Expected:** Card hidden; `commitOpeningBalances` with a new file (a new check result) refused **(v1.2, r8)** with "Opening balances are already loaded.", and a repeat of the completed check result changes nothing; existing opening records, totals, `openingAsOf` and `firstPeriod` unchanged. Layer kept.
- **Don't assert:** —

#### TC-08-J14: Pressing "Load 610 opening balances" twice loads once; the second press continues the same load
**Priority** P1 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** **v1.2 review: rewritten** to Sol Arch's ruling (SA-1, must-fix), **pending gap NG-8** (must-fix before build). v1.1 Layer was API
- **Expected:** Button reads "Loading…" and is disabled in flight; one opening record per household; one `billing.opening` entry. A second press that reaches the server (same `openingRunId`, same dates) **continues** the load: it is not refused, writes no line twice, and leaves `openingAsOf` and `firstPeriod` unchanged.
- **Don't assert:** —

#### TC-08-J15: "Start with everyone at ₱0.00" asks "Start every household at ₱0.00? Billing starts with December 2026. You won't be able to load opening balances afterwards."
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** **v1.2: rewritten** to r8 `@r8-changed` scenario "First billing without opening balances" and copy "Start at zero confirm" (replaces the r1 text) · Clock
- **Setup:** Today Dec 2, 2026 (Manila).
- **Expected:** That confirm, with a "First month to bill" field set to December 2026 which she can change; changing it to January 2027 changes the sentence to "Billing starts with January 2027."; Cancel changes nothing.
- **Don't assert:** —

#### TC-08-J16: Confirming start-at-zero hides the load and makes the first billing available
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — design · ~~Blocked — treasurer (first period)~~ **v1.2: unblocked (Q18, r8 decision 8)**
- **Setup (v1.2):** The confirm's "First month to bill" left at its default, December 2026.
- **Expected:** `config/billing.openingClosed` true and `firstPeriod` "2026-12"; `openingAsOf` absent; "Load opening balances" gone; "Generate December 2026 billing" available (on/after Dec 1).
- **Don't assert:** —

#### TC-08-J17: Opening balances can't be loaded once any period is billed
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** —
- **Setup:** Started at zero, December billed.
- **Expected:** `commitOpeningBalances` refused; no opening record.
- **Don't assert:** —

#### TC-08-J18: An amount of 0.00 reads "Blk 3 Lot 9: nothing owed, no line added" and stores nothing
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer; data check after loading. **Tags:** (v1.1: G-10) · **NG-6** (whether the row counts in "{r} ready")
- **Expected:** That line in the check result (not a problem row); after loading, no `opening_` record for HH-3-9, no statement line, household totals unchanged.
- **Don't assert:** whether the row is counted in "{r} ready" and in "Load {r} opening balances" (NG-6).

#### TC-08-J19: The shared peso parser accepts a peso sign, thousands commas and spaces, and refuses three decimals
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-10, shared `parsePesos()` as TC-07 G-7) · **v1.2:** the core is now `parsePesoToCentavos()` (REQ-007 r6, REQ-008 r7); its own rows are TC-07's PP table, this case keeps only the opening-file wrapper's reading. "1,80" is J56. Layer kept
- **Action:** "₱5,400.00" with months 3; " 5400" (leading space); "5,400.00"; "5400.555".
- **Expected:** The first reads "ready, ₱5,400.00, 3 months owed"; " 5400" and "5,400.00" read "ready, ₱5,400.00"; "5400.555" is a problem row "Amount must be a number, like 5400.00" (never rounded silently).
- **Don't assert:** —

#### TC-08-J20: A row for a deactivated household is ready and marked "(inactive)"
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-10)
- **Action:** Row for Blk 7 Lot 1 (deactivated) with 3600.00; "Check file".
- **Expected:** Listed as ready with "(inactive)" after it; counted in the ready total. The statement read-back is J40.
- **Don't assert:** —

#### TC-08-J21: Loading raises an owing household's billed total and balance by the opening amount, in the same transaction
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** (v1.1: G-8)
- **Expected:** HH-3-9 `billedCentavos` and `balanceCentavos` each +900000; never an opening record without the raised totals, or totals without the record (kill test as F6). Credit is J29.
- **Don't assert:** —

#### TC-08-J22: An amount of ₱1,000,000.00 is accepted; ₱1,000,000.01 reads "Amount can't be more than ₱1,000,000.00. Check the amount."
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-10)
- **Action:** Rows with 1000000.00, 1,000,000.01 and 999999999.99.
- **Expected:** The first ready; the other two problem rows with that message.
- **Don't assert:** —

#### TC-08-J23: The check result is kept for 30 days then deleted
**Priority** P3 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Daily job. **Tags:** Staging note: controllable clock
- **Expected:** `importRuns/{id}` present at 29 days, gone after 30.
- **Don't assert:** —

#### TC-08-J24: Only the treasurer can check, load or start at zero
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Admin office, Board, Homeowner, removed treasurer. **Tags:** —
- **Expected:** `previewOpeningBalances`, `commitOpeningBalances`, `startAtZero` refused for each.
- **Don't assert:** —

#### TC-08-J25: The opening entry is logged once with its count
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Board reads the log. **Tags:** —
- **Expected:** "Carmela Cruz (Treasurer) loaded opening balances for 610 households".
- **Don't assert:** —

#### TC-08-J26: The commit button reads "Load {r} opening balances" from the check result
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "Load 610 opening balances"; with 0 ready rows the button isn't offered (or is disabled with a reason).
- **Don't assert:** the 0-ready wording.

#### TC-08-J27: "Start with everyone at ₱0.00" twice, or after a load, changes nothing more
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer (double tap; direct call after a load). **Tags:** —
- **Expected:** One `billing.startAtZero` entry; after a load, `startAtZero` refused; `firstPeriod` unchanged.
- **Don't assert:** —

#### TC-08-J28: Loading and starting at zero at the same time from two sessions
**Priority** P3 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer and second treasurer. **Tags:** Staging note: two sessions
- **Expected:** Exactly one succeeds; never both opening records **and** a start-at-zero entry. **(v1.2, MF-6)** The loser is refused by the claim on `config/billing` before writing anything ("Opening balances are already loaded." when the load won). Layer kept.
- **Don't assert:** which.

#### TC-08-J29: An opening credit lowers the household's balance only
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** (v1.1: r5, G-8)
- **Expected:** HH-6-4 `balanceCentavos` −120000; `billedCentavos` and `paidCentavos` unchanged; stored balance = billed − paid − credit.
- **Don't assert:** —

#### TC-08-J30: Opening lines are not added to any month's total
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** (v1.1: r5, G-8)
- **Expected:** After loading OB-623, no `monthlyTotals/2026-11` (the opening lines' `period`) is created or changed; after the December run, `monthlyTotals/2026-12` equals 623 × 180000 only.
- **Don't assert:** —

#### TC-08-J31: Loading opening balances leaves `billedThrough` unchanged
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** (v1.1: r5, G-8)
- **Expected:** HH-3-9 and HH-6-4 keep `billedThrough` ""; no late-additions list appears after the load (I17).
- **Don't assert:** —

#### TC-08-J32: After loading, the directory and the statement agree: Blk 3 Lot 9 ₱9,000.00; Blk 6 Lot 4 ₱0.00 with ₱1,200.00 credit
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Admin office (directory); Homeowners linked to HH-3-9 and HH-6-4 (statement). **Tags:** (v1.1: r5, G-8; `@r5-new`) · **NG-1** (directory for households not in the file)
- **Setup:** OB-623 loaded; no run yet.
- **Expected:** Directory and statement both show Blk 3 Lot 9's balance as ₱9,000.00, and Blk 6 Lot 4's as ₱0.00 with ₱1,200.00 credit.
- **Don't assert:** the directory balance of a household not in the file, "—" or "₱0.00" (NG-1).

#### TC-08-J33: Choosing an .xlsx file shows "Save your spreadsheet as CSV (comma separated), then upload that file." and checks nothing
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-9; `@r5-new`)
- **Action:** "Upload CSV file" with OB-623.xlsx.
- **Expected:** That message as visible text; no check result; no `importRuns` document.
- **Don't assert:** whether the file picker filters by type.

#### TC-08-J34: Headings are matched in any order and any case
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r5, G-9)
- **Action:** Check OB-HEAD.csv (`amount,LOT,months owed,block`).
- **Expected:** Same ready and problem counts as the same rows in the standard order.
- **Don't assert:** REQ-003's own messages for a missing heading (TC-03 owns them).

#### TC-08-J35: A Phase column is used when lots are keyed by phase
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r5, G-9) · Site-specific: only a directory keyed by phase
- **Expected:** Rows match households by phase, block and lot; a row whose phase doesn't exist reads "{lot} isn't in the directory."
- **Don't assert:** lot label format (REQ-003 normalisation).

#### TC-08-J36: Months owed on a credit row reads "Months owed can't be given for a credit."
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-10)
- **Action:** Row for Blk 3 Lot 9 with Amount -1200, Months owed 2.
- **Expected:** A problem row with that message; not loaded.
- **Don't assert:** —

#### TC-08-J37: Months owed 0 is stored as 0; a blank months owed stores none
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** (v1.1: r5, G-10; zero vs not set)
- **Expected:** A row 5400 / 0 loads with `monthsOwed` 0; a row 5400 / blank loads with no `monthsOwed` field (not 0).
- **Don't assert:** —

#### TC-08-J38: Months owed 999 is accepted; 1000 is a problem row
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-10, range 0–999) · **NG-2** (no message for above 999)
- **Expected:** 999 ready with "999 months owed"; 1000 a problem row, not loaded.
- **Don't assert:** the message for 1000 (NG-2).

#### TC-08-J39: The opening balances card tells the treasurer to save as CSV and names the columns
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-9)
- **Expected:** Before any file is chosen: "Upload CSV file", "Check file" and "Save your spreadsheet as CSV (comma separated), then upload that file. Columns: Block, Lot, Amount, Months owed (optional)." as visible text; no "Upload spreadsheet".
- **Don't assert:** —

#### TC-08-J40: A deactivated household's loaded opening balance shows on its statement
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Admin office opens Blk 7 Lot 1's statement. **Tags:** (v1.1: r5, G-10; `@r5-new`)
- **Setup:** Blk 7 Lot 1 deactivated; loaded at ₱3,600.00 (J20).
- **Expected:** Its statement shows "Balance before December 2026 · ₱3,600.00"; it gets no December bill (not active).
- **Don't assert:** —

#### TC-08-J41: An opening load interrupted after some households is finished by retrying the same check result, once per household
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; data check. **Tags:** (v1.1 review, Sol Arch) · Provisional — design · Staging note: kill `commitOpeningBalances` after 300 of 610 households · **v1.2: rewritten** to REQ-008 r8 (Sol Arch MF-6) and scenario "A load that stops part-way continues on retry and never loads a line twice". v1.1 expected `openingClosed` to be set only after the last line; r8 sets it **first**, in a claim transaction
- **Setup:** "Balances as of" Nov 30, 2026; "First month to bill" December 2026; OB-623 checked (610 ready).
- **Action:** Retry "Load 610 opening balances" with the same check result (same `importRuns/{id}`, so the same `openingRunId`).
- **Expected:**
  - Before the retry: `config/billing` already holds `openingClosed` true, `openingAsOf` "2026-11-30", `firstPeriod` "2026-12" and `openingRunId` = that check result's id; `committedCount` is 300.
  - After the retry: it continues from where it stopped; each of the 610 households has exactly one `bills/opening_{householdId}` (or credit record), and its totals rose once (the first 300 not raised again); `committedCount` is 610.
  - Exactly one `billing.opening` entry.
- **Don't assert:** how far the first attempt got beyond the staged 300. The card and the start refusal are J53 and J52; a different file is J54.

### J (v1.2): opening dates, the claim and resume, and r7 follow-ups (REQ-008 r7.1, r8 decision 8)

Dates rule applies: every case passes "today" in (controllable clock) and runs with the server in UTC and Asia/Manila, the browser in Asia/Manila and America/Los_Angeles. "Today" is Dec 2, 2026 in Manila unless a case says otherwise. The dates are test values; the real ones are the treasurer's at go-live.

#### TC-08-J42: The opening-balances card pre-fills "Balances as of" Nov 30, 2026 and "First month to bill" December 2026
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** v1.2 new · r8 scenario "The dates start with sensible defaults" (TC-08 C11, J16)
- **Setup:** Nothing billed; opening load open; today Dec 2, 2026 (Manila).
- **Action:** Open Collections → opening-balances card.
- **Expected:** "Balances as of" reads Nov 30, 2026 (last day of the previous Manila month); "First month to bill" reads December 2026 (the month after the as-of month); both can be changed before the file is loaded.
- **Don't assert:** the date picker's own format.

#### TC-08-J43: Just after Manila midnight on the 1st, the defaults follow the Manila date, not the UTC one
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** v1.2 new · Dates rule · Clock
- **Setup:** Today Dec 1, 2026 00:30 Manila (Nov 30, 2026 16:30 UTC); then Nov 30, 2026 23:59 Manila.
- **Expected:** At Dec 1 00:30: Nov 30, 2026 and December 2026. At Nov 30 23:59: Oct 31, 2026 and November 2026. The same in every zone pair.
- **Don't assert:** —

#### TC-08-J44: Loading stores the two dates once, and the first offer follows "First month to bill"
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; data check. **Tags:** v1.2 new · r8 scenario "The dates are stored with the load" (TC-08 J8, J9) · Provisional — design
- **Setup:** "Balances as of" Oct 31, 2026; "First month to bill" November 2026; OB-623 checked.
- **Action:** Load and confirm.
- **Expected:** `config/billing.openingAsOf` "2026-10-31" and `firstPeriod` "2026-11", written with `openingClosed` true; the billing card offers "Generate November 2026 billing"; HH-3-9's opening line is "Balance before November 2026", `period` "2026-10", `dueDate` "2026-10-31".
- **Don't assert:** the card text (J45).

#### TC-08-J45: After the load the card reads "Balances as of Oct 31, 2026 · First month billed: November 2026"
**Priority** P2 · **Type** UI/UX · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer; Board reads. **Tags:** v1.2 new · r8 copy "Card, after the load"
- **Setup:** As J44. Variant: started at ₱0.00 with first month December 2026.
- **Expected:** Load: "Balances as of Oct 31, 2026 · First month billed: November 2026" as text, with no date fields left. Start at zero: "First month billed: December 2026" with no "Balances as of". The board sees the same line read-only.
- **Don't assert:** —

#### TC-08-J46: The confirm names the months the portal will never bill, in the singular, the plural, or not at all
**Priority** P1 · **Type** UI/UX · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** v1.2 new · r8 scenario "The confirm says which months will never be billed"; copy "Months never billed" · Table 3a
- **Action:** Open the load confirm for each row of Table 3a.
- **Expected:** Each row's line exactly as Table 3a; with no gap the line is left out; the confirm's buttons don't move when the line appears (the space is reserved).
- **Don't assert:** —

#### TC-08-J47: The date check refuses the four outline rows and allows each edge
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** none (plain function `checkOpeningDates(asOf, first, todayManila)` in `shared/domain`, today passed in). **Tags:** v1.2 new · r8 scenario outline "Dates the server refuses"; should-fix 1 · Dates rule (two time zones)
- **Expected (today Dec 2, 2026):**
  - as of Dec 3, 2026 / January 2027 → "Pick a date up to today."
  - as of Nov 30, 2026 / November 2026 → "Pick a month after November 2026."
  - as of Nov 30, 2026 / February 2027 → "Pick a month up to January 2027."
  - as of Sep 30, 2026 / October 2026 → "Pick a month from November 2026."
  - Edges allowed: as of Dec 2, 2026 (today) / January 2027; as of Oct 31, 2026 / November 2026 (the month before today's month); as of Nov 30, 2026 / January 2027 (the month after today).
  - Start at zero (no as-of date): first October 2026 → "Pick a month from November 2026."; first February 2027 → "Pick a month up to January 2027."
- **Don't assert:** —

#### TC-08-J48: On the card, a refused date shows its message under the field and nothing is saved
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** v1.2 new · r8 outline "she sees "<message>" under the field"; UX "validated on blur"
- **Action:** Set as of Dec 3, 2026; leave the field. Then set first month February 2027; leave the field.
- **Expected:** "Pick a date up to today." under "Balances as of"; "Pick a month up to January 2027." under "First month to bill"; each announced; "Load {r} opening balances" can't complete while either shows; `config/billing` unchanged.
- **Don't assert:** whether the button is disabled or refuses on press.

#### TC-08-J49: A request sent straight to the server with refused dates is refused with the same message
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, direct calls. **Tags:** v1.2 new · r8 outline "a request sent straight to the server is refused with the same message"; MF-6 (checks inside the claim) · Provisional — design
- **Action:** `commitOpeningBalances` with each refused row of J47; `startAtZero` with first month October 2026 and February 2027.
- **Expected:** Each refused with the row's message; `config/billing` has no `openingClosed`, `openingAsOf`, `firstPeriod` or `openingRunId`; no opening line, no totals change, no audit entry. A later valid load still succeeds.
- **Don't assert:** the error code.

#### TC-08-J50: Starting at ₱0.00 with first month January 2027 offers January from Jan 1, 2027 and stores no "as of" date
**Priority** P2 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** v1.2 new · r8 scenario "Start at zero with a later first month" · Clock
- **Setup:** Today Dec 2, 2026.
- **Action:** "Start with everyone at ₱0.00"; set "First month to bill" January 2027; confirm.
- **Expected:** `firstPeriod` "2027-01"; `openingAsOf` absent; on Dec 31, 2026 generate is disabled with "Available from Jan 1, 2027"; on Jan 1, 2027 "Generate January 2027 billing" is offered; December 2026 is never offered.
- **Don't assert:** —

#### TC-08-J51: Two treasurers loading at the same moment with different dates: one load, its own dates, the other refused
**Priority** P1 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** S-TREAS and S-TREAS-2. **Tags:** v1.2 new · r8 scenario "Two devices load the opening balances at the same moment" · Staging note: two sessions · **v1.2 review (SA-1, must-fix): two variants, pending gap NG-8**
- **Setup:** S-TREAS: Nov 30, 2026 / December 2026. S-TREAS-2: Oct 31, 2026 / November 2026. Variant (a): each checked the file separately (two `importRuns` ids). Variant (b): both load **one shared check result** (same `importRuns` id), with their different dates.
- **Action:** Both press "Load 610 opening balances" at the same moment.
- **Expected:** In both variants exactly one load is saved, and `openingAsOf`, `firstPeriod` and every opening line's due date match that one treasurer's dates (never a mix); the other sees "Opening balances are already loaded." and writes nothing. In (b) the loser is refused even though its run id matches, because its dates differ (Sol Arch ruling). Control: a worker that takes `dueDate` from the request, not from the stored `openingAsOf`, must fail (b).
- **Don't assert:** which treasurer wins.

#### TC-08-J52: The first run is refused while an opening load is only part-way
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, direct call. **Tags:** v1.2 new · r8 Run record row (MF-6: `startBillingRun` refuses until `committedCount` equals the check's row count) · Provisional — design · Staging note: as J41, load stopped after 300 · **v1.2 review (SA-2): pending gap NG-11**: Sol Arch rules the refusal reads `config/billing` (`openingClosed && openingRunId && !openingComplete`), not the import run
- **Action:** `startBillingRun` for December 2026 on Dec 2, 2026.
- **Expected:** Refused; no `billingRuns/2026-12`, no bill; `config/billing.openingComplete` is not true. After the retry completes (J41), `openingComplete` is true and the same call succeeds.
- **Don't assert:** the error wording (REQ-008 gives none for this refusal; NG-9).

#### TC-08-J53: While the load is part-way, the card doesn't offer "Generate December 2026 billing"
**Priority** P2 · **Type** UI/UX · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** v1.2 new · r8 scenario "A load that stops part-way…" ("is not offered yet") · **v1.2 review (SA-2): pending gap NG-11**: the card state reads `config/billing` (`openingClosed && !openingComplete`), not `importRuns`
- **Expected:** No enabled "Generate December 2026 billing" until all 610 are loaded; afterwards it is offered. The same holds with `importRuns/{openingRunId}` unreadable or deleted (the card doesn't read it).
- **Don't assert:** what the card shows instead (not stated; NG-9).

#### TC-08-J54: During a part-way load, a different opening-balance file can't be loaded instead
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** v1.2 new · r8 scenario (last line); MF-6 "any other run id is refused"
- **Setup:** As J41 (stopped after 300). A second file checked, giving a new `importRuns/{id}`.
- **Action:** `commitOpeningBalances` with the new check result.
- **Expected:** Refused with "Opening balances are already loaded."; `openingRunId`, `openingAsOf`, `firstPeriod` and the 300 lines unchanged; retrying the original check result still continues (J41).
- **Don't assert:** —

#### TC-08-J55: The load confirm reads "Load 610 opening balances as of Nov 30, 2026? Billing starts with December 2026. You can't change these dates afterwards."
**Priority** P1 · **Type** UI/UX · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** v1.2 new · r8 `@r8-changed` scenario "Commit the opening balances"; copy "Load confirm"
- **Setup:** OB-623 checked (610 ready); Nov 30, 2026 / December 2026.
- **Expected:** That text, with "Load 610 opening balances" (in flight "Loading…") and "Cancel"; Cancel saves nothing.
- **Don't assert:** —

#### TC-08-J56: A malformed comma, "1,80", is a problem row; "₱5,400.00" is still ready
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** v1.2 new · REQ-008 r7.1 scenario "Malformed commas in the opening balance file" (SR3-4) · shared parser row PP-15 (TC-07)
- **Action:** Check a file whose Blk 3 Lot 9 row has Amount "1,80", and a file whose row has "₱5,400.00".
- **Expected:** "1,80": problem row "Amount must be a number, like 5400.00" (never read as ₱180.00 or ₱1.80). "₱5,400.00": ready, ₱5,400.00.
- **Don't assert:** —

#### TC-08-J57: Loading writes each owing household's oldest unpaid due date as the "as of" date
**Priority** P2 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; data check. **Tags:** v1.2 new · REQ-008 r7 scenario "The open-bill summary is kept up to date by billing" ("or its opening balance is loaded (its "as of" date)") · Provisional — design
- **Setup:** "Balances as of" Nov 30, 2026.
- **Expected:** HH-3-9 (₱9,000.00): `oldestUnpaidDue` "2026-11-30", written in the same transaction as its opening line. HH-6-4 (credit ₱1,200.00): `oldestUnpaidDue` stays null. A household not in the file: unchanged.
- **Don't assert:** any screen.

#### TC-08-J58: A retry with the same run id but different dates is refused, and the stored dates and lines don't change
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** v1.2 review new (SA-1, must-fix) · **pending gap NG-8** (Sol Arch ruling) · Provisional — design · Staging note: as J41, load stopped after 300
- **Setup:** Load claimed with Nov 30, 2026 / December 2026 and stopped after 300 households.
- **Action:** `commitOpeningBalances` with the same check result (same `openingRunId`) but Oct 31, 2026 / November 2026.
- **Expected:** Refused with "Opening balances are already loaded."; `openingAsOf` "2026-11-30", `firstPeriod` "2026-12" and the 300 lines (each `dueDate` "2026-11-30") unchanged; no further line written. A retry with the original dates still continues (J41). Control: a worker that takes `dueDate` from the request must fail.
- **Don't assert:** —

#### TC-08-J59: A complete load whose import run is later deleted by the 30-day clean-up still lets the first run start
**Priority** P1 · **Type** Stale reference · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; System (30-day `importRuns` clean-up). **Tags:** v1.2 review new (SA-2, must-fix) · **pending gap NG-11** (Sol Arch ruling) · Provisional — design · Staging note: controllable clock; run the clean-up job · **Dates: today passed in; run in Asia/Manila and UTC**
- **Setup:** Opening balances fully loaded on Dec 1, 2026 with first month January 2027 (`openingComplete` true).
- **Action:** On Jan 1, 2027 (31 days later) the clean-up runs and deletes `importRuns/{openingRunId}`; then `startBillingRun` for January 2027.
- **Expected:** The run starts; no refusal for a missing import run; `config/billing` unchanged.
- **Don't assert:** —

#### TC-08-J60: The clean-up keeps the import run of a part-way load, and the retry still continues afterwards
**Priority** P1 · **Type** Stale reference · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; System (30-day clean-up). **Tags:** v1.2 review new (SA-2, must-fix) · **pending gap NG-11** (Sol Arch ruling) · Provisional — design · Staging note: as J41, load stopped after 300; controllable clock · **Dates: today passed in; run in Asia/Manila and UTC**
- **Action:** Advance 31 days; run the clean-up; then retry the load with the same check result and dates.
- **Expected:** `importRuns/{openingRunId}` is not deleted (`openingComplete` not yet true); the retry continues as in J41 (610 households, each once); other import runs older than 30 days are still deleted.
- **Don't assert:** —

## K. Roles and rules

#### TC-08-K1: The treasurer's start, continue, late-bill and skip calls are allowed
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** Allowed (role decision only; outcomes are in B–I).
- **Don't assert:** —

#### TC-08-K2: The admin office doesn't see Collections or "Generate billing"
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** —
- **Expected:** No Collections in the menu; opening the address shows "You don't have access to this page".
- **Don't assert:** —

#### TC-08-K3: The billing functions refuse the admin office
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Admin office. **Tags:** —
- **Expected:** `startBillingRun`, `continueBillingRun`, `billHousehold`, `skipLateBill` all refused; nothing created.
- **Don't assert:** —

#### TC-08-K4: Firestore refuses any bill written from any browser
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, Admin office, Board, Homeowner, Guard. **Tags:** —
- **Action:** Each creates `bills/2026-12_{hh}`, updates an existing bill's amount, deletes a bill.
- **Expected:** All refused explicitly; bills unchanged.
- **Don't assert:** —

#### TC-08-K5: No client can write runs, totals, `billedThrough` or billing config
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, Admin office, Homeowner. **Tags:** Provisional — design
- **Action:** Write `billingRuns/2026-12`, `monthlyTotals/2026-12`, `households/{id}.balanceCentavos`, `.billedThrough`, `config/billing.goLive`, `.openingClosed`.
- **Expected:** All refused explicitly.
- **Don't assert:** —

#### TC-08-K6: The board's calls are refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Board. **Tags:** —
- **Expected:** All billing and opening callables refused.
- **Don't assert:** —

#### TC-08-K7: Homeowner and guard calls are refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Homeowner, Guard. **Tags:** —
- **Expected:** All refused.
- **Don't assert:** —

#### TC-08-K8: A removed treasurer with a valid token, and a claim without a staff document, are refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-EXTREAS; claim-only account. **Tags:** L-004
- **Expected:** `startBillingRun` refused for both.
- **Don't assert:** —

#### TC-08-K9: A homeowner reads her own household's bills and not another's
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Homeowner (U-MARIA). **Tags:** —
- **Expected:** Read of her own `bills/2026-12_{hh}` allowed; HH-5-1's refused; a list query over all bills refused.
- **Don't assert:** —

#### TC-08-K10: Homeowners and guards can't read run records, monthly totals or billing configuration
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Homeowner (U-JUAN), Guard (S-GUARD). **Tags:** (v1.1: G-16; `@r5-new`)
- **Action:** Each reads `billingRuns/2026-12`, lists `billingRuns`, reads `monthlyTotals/2026-12` and `config/billing`.
- **Expected:** Every read refused explicitly by Firestore (not just an empty result).
- **Don't assert:** —

#### TC-08-K11: The board can read the run record for the card
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Board. **Tags:** —
- **Expected:** `billingRuns/2026-12` readable (card read-only, Data changes "Read by: board").
- **Don't assert:** whether board can read individual bills (not stated).

#### TC-08-K12: The admin office reads `config/billing` but not run records or monthly totals
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** (v1.1: r5, G-16)
- **Expected:** `config/billing` read allowed; `billingRuns/2026-12` and `monthlyTotals/2026-12` reads refused explicitly.
- **Don't assert:** —

#### TC-08-K13: The board and the treasurer read monthly totals and billing configuration
**Priority** P3 · **Type** Security · **Layer** API · **Writes** No
**Role:** Board (S-BOARD), Treasurer (S-TREAS). **Tags:** (v1.1: r5, G-16)
- **Expected:** `monthlyTotals/2026-12` and `config/billing` readable by both; neither can write them (K5).
- **Don't assert:** —

#### TC-08-K14: `startBillingRun` refuses a caller whose token says treasurer but whose staff record says board
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** Yes
**Role:** Seeded staff account: claim `treasurer`, `staff/{uid}` role `board` (MF-1 mismatched pair, L-004). **Tags:** v1.2 review new (SA-9 (b)) · Staging note: token minted and record seeded by the Admin SDK
- **Action:** `startBillingRun` for December 2026 on Dec 2, 2026. Control: S-TREAS (claim and record agree).
- **Expected:** Refused; no `billingRuns/2026-12`, no bill. The control starts the run.
- **Don't assert:** the error code.

#### TC-08-K15: `billHousehold` refuses the mismatched treasurer/board pair
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** Yes
**Role:** As K14. **Tags:** v1.2 review new (SA-9 (b)) · Staging note: as K14
- **Setup:** December 2026 completed; HH-8-2 a late addition.
- **Action:** `billHousehold` for HH-8-2 and "2026-12". Control: S-TREAS.
- **Expected:** Refused; no bill, no `billedThrough` change, no `monthlyTotals` change, no notification, no `billing.lateBill`. The control bills it.
- **Don't assert:** the error code.

#### TC-08-K16: `commitOpeningBalances` refuses the mismatched treasurer/board pair
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** Yes
**Role:** As K14. **Tags:** v1.2 review new (SA-9 (b)) · Staging note: as K14
- **Setup:** OB-623 checked; nothing loaded; Nov 30, 2026 / December 2026.
- **Action:** `commitOpeningBalances` with that check result. Control: S-TREAS.
- **Expected:** Refused before the claim: `config/billing` has no `openingClosed`, `openingAsOf`, `firstPeriod` or `openingRunId`; no opening line; no `billing.opening`. The control loads.
- **Don't assert:** the error code.

## L. Production guard

#### TC-08-L1: In a "-prod" project without go-live, a run is refused with "Billing isn't switched on for this portal yet. Ask the developer."
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: emulator project id ending `-prod`, never a real project · Provisional — design
- **Expected:** That message; no run, no bill.
- **Don't assert:** —

#### TC-08-L2: With `config/billing.goLive` set, the same project bills
**Priority** P2 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: emulator `-prod` id
- **Expected:** The run starts.
- **Don't assert:** —

#### TC-08-L3: Staging and emulator projects bill without go-live
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** `hoa-portal-staging` and `demo-…` ids run without `goLive`.
- **Don't assert:** —

#### ~~TC-08-L4: The guard also stops a late bill and an opening load in a "-prod" project without go-live~~ — Retired in v1.1
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Retired in v1.1:** contradicted by REQ-008 r5 (G-13): opening balances and "Start with everyone at ₱0.00" are **allowed** before go-live, because they prepare it; v1's recommended expected result refused them. Split and replaced by L5 (late bill refused), L6 (skip refused), L7 (continue refused) and L8 (opening load and start-at-zero allowed).

#### TC-08-L5: In a "-prod" project without go-live, `billHousehold` is refused with the not-live message
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-13) · Staging note: emulator project id ending `-prod`, never a real project; seeded completed run and a listed late addition
- **Expected:** "Billing isn't switched on for this portal yet. Ask the developer."; no bill, totals and month total unchanged.
- **Don't assert:** —

#### TC-08-L6: In a "-prod" project without go-live, `skipLateBill` is refused
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-13) · Staging note: as L5
- **Expected:** Same message; `billedThrough` unchanged; no `billing.skip` entry.
- **Don't assert:** —

#### TC-08-L7: In a "-prod" project without go-live, "Continue billing" is refused
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-13) · Staging note: as L5, with a seeded stopped run
- **Expected:** Same message; no lease taken, no new bill.
- **Don't assert:** —

#### TC-08-L8: In a "-prod" project without go-live, opening balances and "Start with everyone at ₱0.00" are allowed
**Priority** P1 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r5, G-13) · Staging note: two fresh emulator `-prod` projects
- **Expected:** In one, `previewOpeningBalances` and `commitOpeningBalances` succeed and `config/billing.firstPeriod` is set; in the other, `startAtZero` succeeds. Neither sets `goLive`; a run is still refused (L1).
- **Don't assert:** —

#### TC-08-L9: The go-live script prints the project and sets go-live only after typed confirmation
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Developer (DEV-1). **Tags:** (v1.1: r5, G-13) · Staging note: script run against the emulator `-prod` id only; console access
- **Action:** Run the script; type a wrong confirmation; run again and type the right one.
- **Expected:** The project id is printed before the prompt; the wrong confirmation leaves `goLive` unset; the right one sets it; L2 then bills.
- **Don't assert:** the confirmation phrase.

#### TC-08-L10: Switching billing on is logged "Developer {name} switched billing on for this portal"
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Board reads the log. **Tags:** (v1.1: r5, G-13)
- **Expected:** One `billing.goLive` entry with that sentence (Billing type, TC-06); none from the aborted run in L9.
- **Don't assert:** the developer's display name.

## M. Activity log entries

#### TC-08-M1: The run is logged once with count and total
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Board reads the log. **Tags:** —
- **Expected:** One entry "Carmela Cruz (Treasurer) generated December 2026 billing: 623 bills, ₱1,121,400.00".
- **Don't assert:** —

#### TC-08-M2: A resumed run writes no second run entry
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check after F2. **Tags:** —
- **Expected:** One `billing.run` for December; its count is 623.
- **Don't assert:** whether "Continue" writes its own entry (not specified).

#### TC-08-M3: Start at zero is logged
**Priority** P3 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** —
- **Expected:** One `billing.startAtZero` entry (sentence: TC-06 G-2).
- **Don't assert:** wording.

#### TC-08-M4: No per-bill entries are written
**Priority** P3 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check. **Tags:** —
- **Expected:** The run adds exactly one `auditLog` entry, not 623.
- **Lane:** exclusive — asserts the total `auditLog` count across the run.

## N. Integration with statements and the directory

#### TC-08-N1: The directory balance changes from "—" after the first run
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Admin office. **Tags:** **NG-1** (value between an opening load and the first run)
- **Expected:** Before: "—" (REQ-003). After: "₱1,800.00" for a household with no opening balance and no payments.
- **Don't assert:** the value between an opening load and the first run (NG-1; J32 covers households in the file).

#### TC-08-N2: The homeowner's statement shows the December line
**Priority** P1 · **Type** Integration · **Layer** Journey · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Expected:** "December 2026", due Dec 31, 2026, billed ₱1,800.00, status Unpaid.
- **Don't assert:** layout (REQ-009).

#### TC-08-N3: Before any run, the statement reads "No bills yet…"
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "No bills yet. Your first statement appears when the HOA bills the next period." and "₱0.00".
- **Don't assert:** —

#### TC-08-N4: Stored household totals equal the sum of the household's bills
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** Data check after B–J. **Tags:** —
- **Expected:** For every household: `billedCentavos` = sum of its `dues` bills plus its `opening` amount (v1.1: G-8); `balanceCentavos` = billed − paid − opening credit.
- **Don't assert:** pending (REQ-010).

#### TC-08-N5: An opening balance and the first bill add up on the statement
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner linked to HH-3-9. **Tags:** —
- **Expected:** "Balance before December 2026 · ₱9,000.00" and December ₱1,800.00; balance ₱10,800.00.
- **Don't assert:** —

#### TC-08-N6: Opening credit pays the first bill
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner linked to HH-6-4. **Tags:** —
- **Expected:** December "Partly paid" with "₱600.00 left" (REQ-009 "Credit from before the portal pays the first bills").
- **Don't assert:** —

## P. Navigation and dismissing confirms

#### TC-08-P1: Collections opens on the Monthly billing card for the treasurer
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Collections highlighted (one `aria-current`); in R1 only the billing card (and opening balances before the first run); no delinquent list.
- **Don't assert:** —

#### TC-08-P2: Homeowner and guard opening the Collections address see the no-access page
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner, Guard. **Tags:** —
- **Expected:** "You don't have access to this page".
- **Don't assert:** —

#### TC-08-P3: Reloading during a run shows the server's progress
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** After reload: progress line from the run record (not the ready button, not 0 of 623 again).
- **Don't assert:** —

#### TC-08-P4: A second treasurer opening Collections mid-run sees the progress, not a button
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** Second treasurer. **Tags:** —
- **Expected:** Progress line; no "Generate" button.
- **Don't assert:** —

#### TC-08-P5: The reminder opens Collections; the statement notification opens Dues & Payments
**Priority** P2 · **Type** Navigation · **Layer** API · **Writes** Yes
**Role:** Treasurer; Homeowner. **Tags:** —
- **Expected:** Each marks read and opens that page inside the portal.
- **Don't assert:** —

#### TC-08-P6: Cancel in each confirm returns focus to the button that opened it
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer, keyboard. **Tags:** —
- **Expected:** Preview, late-bill, don't-bill, start-at-zero and load confirms each return focus on Cancel.
- **Don't assert:** —

#### TC-08-P7: After "Generate billing" the treasurer stays on the card
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** No navigation away; the progress line appears where the button was.
- **Don't assert:** —

#### TC-08-P8: An announcement pop-up during a run doesn't stop the run or the progress
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** Depends on REQ-017 (S3)
- **Expected:** After dismissing it, the card shows current progress; the run continued.
- **Don't assert:** —

#### TC-08-P9: The board opens Collections from its own menu, and Collections is highlighted
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Board (S-BOARD). **Tags:** (v1.1: r5, G-1; REQ-002 r4; `@r5-new`)
- **Expected:** The board menu reads Dashboard, Collections, Activity log (Announcements from S3); tapping Collections opens the Monthly billing card read-only (A10) with Collections marked current (one `aria-current`).
- **Don't assert:** the menu order beyond REQ-002 r4.

#### TC-08-P10: A board member reloading Collections stays on the read-only card
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Board. **Tags:** (v1.1: r5, G-1)
- **Action:** Open Collections; reload; open the Collections address in a new tab.
- **Expected:** The read-only card each time; never "You don't have access to this page"; never treasurer controls.
- **Don't assert:** —

#### TC-08-P11: The stopped-run reminder opens Collections on the stopped card with "Continue billing"
**Priority** P3 · **Type** Navigation · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r5, G-5)
- **Setup:** H18's notification.
- **Expected:** Tapping it marks it read and opens Collections showing "December 2026 billing stopped at 410 of 623…" with "Continue billing" (if the run is still stopped).
- **Don't assert:** —

#### TC-08-P12: A backdrop click or Escape on the late-bill confirm creates no bill and leaves the row as it was
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1 review: backdrop pattern)
- **Action:** "Bill for December 2026" on HH-8-2; dismiss by backdrop; reopen; press Escape.
- **Expected:** No bill, no `billing.lateBill`; the row still shows both buttons enabled (no stuck "in flight" state); focus back on the button.
- **Don't assert:** whether the backdrop closes the dialog or is ignored.

#### TC-08-P13: A backdrop click or Escape on the "Don't bill" confirm skips nothing
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1 review: backdrop pattern)
- **Expected:** `billedThrough` unchanged, no `billing.skip`; the row still listed with both buttons enabled.
- **Don't assert:** whether the backdrop closes the dialog or is ignored.

#### TC-08-P14: A backdrop click or Escape on the start-at-zero confirm closes nothing
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1 review: backdrop pattern)
- **Expected:** `config/billing` unchanged (`openingClosed` false, no `firstPeriod`); "Load opening balances" and "Start with everyone at ₱0.00" still offered; no `billing.startAtZero`.
- **Don't assert:** whether the backdrop closes the dialog or is ignored.

## Q. Usability and accessibility (WCAG 2.2 AA, 375 px)

#### TC-08-Q1: The card works at 375 px with a full-width button
**Priority** P2 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Treasurer on a phone. **Tags:** DEF-001
- **Expected:** Full-width generate button; preview dialog fits without horizontal scroll; figures readable.
- **Don't assert:** —

#### TC-08-Q2: Progress is text and is announced politely
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** Yes
**Role:** Treasurer with a screen reader. **Tags:** —
- **Expected:** "410 of 623" as text in a polite live region; not a bar alone; not announced on every single bill.
- **Don't assert:** announcement frequency.

#### TC-08-Q3: Every disabled button shows its reason as visible text beside it
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "Available from …", "Add households…", "Set the monthly dues…" and (v1.1: G-11) "Load opening balances, or start everyone at ₱0.00, first." visible and associated with the button. The "Decide on…" reason is Q13.
- **Don't assert:** —

#### TC-08-Q4: Late-addition rows at 375 px: one row per lot with two tappable buttons
**Priority** P3 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Treasurer on a phone. **Tags:** —
- **Expected:** Each button at least 44 × 44 px; the lot visible on the row.
- **Don't assert:** —

#### TC-08-Q5: Problem rows are readable on a phone
**Priority** P3 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Treasurer on a phone. **Tags:** —
- **Expected:** Lot and reason readable without horizontal scroll.
- **Don't assert:** —

#### TC-08-Q6: Every action button shows its in-flight label and is disabled
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: slowed network
- **Expected:** "Generate billing" → "Saving…"; "Load {r} opening balances" → "Loading…"; "Continue billing", "Bill for {period}", "Don't bill", "Start with everyone at ₱0.00" disabled while in flight.
- **Don't assert:** in-flight labels other than those in copy.

#### TC-08-Q7: The preview figures are text
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer, screen reader. **Tags:** —
- **Expected:** Count, rate, total and due date read out; none is an image.
- **Don't assert:** —

#### TC-08-Q8: The layout stays stable when the progress line replaces the button
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** Content below the card doesn't jump.
- **Don't assert:** pixel measures.

#### TC-08-Q9: Contrast is at least 4.5:1
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Card text, disabled reason, progress and problem rows meet 4.5:1.
- **Don't assert:** —

#### TC-08-Q10: Pressing "Generate billing" while offline
**Priority** P3 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** Assumption: callables fail offline rather than queue
- **Expected:** "We couldn't start billing. Nothing was created. Try again."; no run.
- **Don't assert:** timeout.

#### TC-08-Q11: The overdue-at-once warning is text inside the dialog and is read with it
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer with a screen reader. **Tags:** (v1.1: r5, decision 7)
- **Expected:** In C13's preview the warning sentence is plain text in the dialog's described content, read out when the dialog opens; not colour alone; fits at 375 px without horizontal scroll.
- **Don't assert:** styling.

#### TC-08-Q12: The undecided late additions in the preview work at 375 px
**Priority** P3 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Treasurer on a phone. **Tags:** (v1.1: r5, G-3)
- **Setup:** I28 (three undecided).
- **Expected:** One row per lot with its two buttons, each at least 44 × 44 px; "Generate billing" and Cancel reachable without horizontal scroll.
- **Don't assert:** —

#### TC-08-Q13: The "Decide on…" line is the visible, associated reason for the disabled "Generate billing"
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer, keyboard and screen reader. **Tags:** (v1.1: r5, G-3)
- **Expected:** The disabled button is described by the "Decide on…" line; keyboard focus reaches "Bill for December 2026" and "Don't bill" before "Generate billing"; after deciding, focus is not lost to the top of the page.
- **Don't assert:** the exact focus target after deciding.

## R. Copy consistency

#### TC-08-R1: Period, date and money formats match the rest of the app
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer, Homeowner. **Tags:** —
- **Expected:** "December 2026", "Dec 31, 2026", "₱1,121,400.00" on the card, preview, done line, notification and statement.
- **Don't assert:** —

#### TC-08-R2: The mock-up's wording is gone
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** No "billing created for {n} households" toast, no "Every homeowner gets a notification" (only linked people do), no "This creates {n} bills at …" mock-up preview.
- **Don't assert:** —

#### TC-08-R3: The preview promises corrections that REQ-046 provides
**Priority** P2 · **Type** UI/UX · **Layer** Manual · **Writes** No
**Role:** Treasurer. **Tags:** ~~Blocked — REQ-046~~ **v1.2: unblocked (Q5)**: REQ-046 is approved and planned (TC-46) for S2 with REQ-008 · Layer kept (Manual: a release check, not a screen behaviour)
- **Expected:** The preview says "a wrong bill can only be corrected afterwards, with a reason, one household or one period at a time." Check at release: REQ-046's one-bill and bulk-by-period corrections are in the same build as REQ-008 (or earlier). If REQ-008 ships without them, this case fails: the copy promises something not built.
- **Don't assert:** the correction itself (TC-46).

#### TC-08-R4: "Upload CSV file" is the only upload wording; "Upload spreadsheet" is gone
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-9)
- **Expected:** The card, empty state and any help text say "Upload CSV file"; no "Upload spreadsheet".
- **Don't assert:** —

#### TC-08-R5: "household(s)" never appears; every count uses the singular or plural form
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-14)
- **Expected:** Late additions, the "Decide on…" line and the preview's deactivated sentence read "1 household" / "{n} households"; the literal "household(s)" is never on screen.
- **Don't assert:** —

## S. Back-compat and data integrity

#### TC-08-S1: Households created by `createHousehold` and by import have `billedThrough` ""
**Priority** P1 · **Type** Back-compat · **Layer** API · **Writes** Yes
**Role:** Admin office. **Tags:** REQ-003 cross-impact (not in TC-03) · Provisional — design
- **Action:** Add one household; import a 3-row file.
- **Expected:** Each new `households` document has `billedThrough: ""`.
- **Don't assert:** —

#### TC-08-S2: After the back-fill script, the data check reports 0 households without `billedThrough`
**Priority** P1 · **Type** Back-compat · **Layer** API · **Writes** Yes
**Role:** Developer (DEV-1) runs the script; data check (before the first run in every environment; on the S2 release checklist). **Tags:** (v1.1: G-17) · Staging note: data in an old shape (HH-NOMARK), admin SDK
- **Expected:** Before: the check counts the HH-NOMARK households missing the field. After the script: every household (active and inactive) has `billedThrough`; the check reports 0.
- **Don't assert:** how the script is invoked.

#### TC-08-S3: Bills are never changed or deleted after creation
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** Data check after every block. **Tags:** —
- **Expected:** Every December bill's `amountCentavos`, `period`, `dueDate` and `kind` equal their values right after the run; none deleted.
- **Don't assert:** `adjustedCentavos` once REQ-046 ships.

#### TC-08-S4: Each household has at most one bill per period
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** Data check. **Tags:** —
- **Expected:** Grouping bills by (`householdId`, `period`) gives no count above 1; at most one `opening_` record per household.
- **Lane:** exclusive — asserts every `bills` document in the environment.

#### TC-08-S5: No inactive household gets a bill for a period it was inactive for the whole run
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** Data check. **Tags:** (v1.1 review: B2 owns the behaviour; this is the sweep over every period in the environment, run once before release, not a second test of one run)
- **Expected:** "ZZ Bill Inactive 1, 2" have no bills for any period run while they were inactive.
- **Don't assert:** —

#### TC-08-S6: Run total, monthly total and the sum of bills agree
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** Data check. **Tags:** (v1.1: G-18) · Sol Arch to confirm
- **Expected:** For each period, right after the run: run total = `monthlyTotals.billedCentavos` = sum of `dues` bills for the period. After late bills: `monthlyTotals.billedCentavos` = sum of `dues` bills (run total + late bills); the run record's own total stays the run's.
- **Don't assert:** —

#### TC-08-S7: `startBillingRun` is refused while any active household lacks `activeSince` or `billedThrough`
**Priority** P1 · **Type** Back-compat · **Layer** API · **Writes** No
**Role:** Treasurer, direct call and card. **Tags:** (v1.1: r5, G-2) · **NG-5** (Sol Arch's answer; the BA records it in r7) · Provisional — design · Staging note: data in an old shape (HH-NOMARK, before the back-fill)
- **Action:** Start December with one active household missing `activeSince`; then with one missing only `billedThrough`.
- **Expected:** Both refused; no run record, no bill. After the back-fill (S2, S10) the same start is accepted.
- **Don't assert:** the refusal wording (not in REQ-008 copy yet).

#### TC-08-S10: The back-fill sets a missing `activeSince` to the household's `createdAt`, or else to the script's run time
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Developer (DEV-1). **Tags:** (v1.1 review, Sol Arch) · **NG-5** (the BA records it in r7) · Staging note: HH-NOMARK, one household with `createdAt` and one without
- **Expected:** The household with `createdAt` gets `activeSince` = `createdAt`; the one without gets the script's run time; a household that already had `activeSince` keeps it; the zero-missing data check covers both fields and reports 0.
- **Don't assert:** the exact run time.

#### TC-08-S8: The back-fill sets `billedThrough` "" only where the field is missing
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Developer (DEV-1). **Tags:** (v1.1: r5, G-17) · Staging note: HH-NOMARK
- **Expected:** The household that already had "2026-11" keeps "2026-11"; those without the field get ""; no other field changes.
- **Don't assert:** —

#### TC-08-S9: Running the back-fill twice changes nothing the second time
**Priority** P3 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Developer (DEV-1). **Tags:** (v1.1: r5, G-17)
- **Expected:** Second run reports 0 households updated; values identical to after the first run.
- **Don't assert:** the script's output wording.

## X. Exploratory charters

#### TC-08-X1: 30 minutes trying to bill a household twice
**Priority** P1 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** Two treasurers on two devices, plus the admin office. **Tags:** Staging note: worker control
- **Charter:** Double taps, two devices, kill and resume the worker, continue twice, change the rate mid-run, add, deactivate and reactivate households mid-run, late bill and skip races, reminders at the edges. v1.1: also add or deactivate a household between preview and start, decide a late addition from the January preview in one session while starting January in another, and catch-up runs across a month end. Any household with two bills for one period, a balance or month total raised twice, or a run that bills a household added after it started, is a P1 finding. Time-box 30 min. **Tags:** (v1.1: G-2, G-3, G-18)

#### TC-08-X2: 20 minutes with a messy opening-balance spreadsheet
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Charter:** Excel-exported CSV with BOM, blank rows, lots written "B5 L1", "Blk.5 Lot 1", trailing totals row, hidden columns, negative numbers in parentheses. Note what's accepted, refused and silently changed. Time-box 20 min.

#### TC-08-X3: 15 minutes running billing from a phone
**Priority** P3 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** Treasurer at 375 px. **Tags:** DEF-001
- **Charter:** Preview, generate, switch apps mid-run, lock the phone, come back; late additions on a phone. Time-box 15 min.

---

## REQ-046 plug-in points (v1.2: REQ-046 approved and planned in TC-46)

REQ-046 (Adjust or cancel a bill) is approved (r3) and planned in [TC-46](TC-46-adjust-or-cancel-a-bill-v1.md). Where each v1.1 plug-in point landed:

| Where in TC-08 | What REQ-046 adds | Planned in |
|---|---|---|
| B8, S3 (`adjustedCentavos` 0; bills never edited) | Corrections add to `adjustedCentavos`; `amountCentavos` stays; `adjustmentCount` not written on create | B8 (v1.2: `adjustmentCount` absent); TC-46-A6 and the E-block |
| R3 (preview copy promises corrections) | One-bill and bulk-by-period corrections | R3 unblocked (Q5): release check |
| D-block worker, E-block idempotency, F-block resume | The bulk correction reuses the lease and page loop helper and deterministic ids `adj_{period}_{runNo}_{hh}` | TC-46 K-block; TC-08 D, E, F re-run when the helper changes |
| D3, D5, N4, S6 (totals reconcile) | Totals use amount + adjusted; corrections dated in the month made; the finish is a field merge (NG-19) | TC-46-G15, G18–G20; D5 runs with G15 |
| I-block (late bills) | Completed bulk corrections applied, refused while one runs, stale `seenLastRunNo`, double press after a correction | TC-46 M-block (M1, M5, M10, M13, M16, M17, M18, M19–M21); log line TC-06-H11; I3, I6 keep the never-corrected case; I32, I33 here |
| J-block (opening balances) | "Correcting an opening balance" | TC-46 (opening-line cases) |
| M-block | `bill.adjusted`, `billing.bulkAdjusted`, `billing.lateBill` `appliedRunIds` / `skippedRunIds` | TC-06-A24, A33, A39 |
| H-block | The homeowner is notified of a correction; none for a late bill's correction (decision 13 (a)) | TC-46-H-block, M9 |

## Cases that hinge on open decisions

| Open item | Who decides | Cases |
|---|---|---|
| Which period is billed first; the "as of" date of opening balances | Treasurer | **v1.2: decided (Q18, REQ-008 r8 decision 8)**: the treasurer enters both in the app at go-live; tests use fixed values. C11, J8, J9, J16 unblocked; J42–J55 new |
| Whether the office fills "Months owed" | Treasurer | J11 (stored either way) |
| Full month or nothing for a mid-month addition (recommended; no pro-rating) | HOA board | I-block assumes full month or nothing |
| Where current balances come from | Admin office and treasurer | X2 (the format itself is decided: CSV, G-9) |
| REQ-009 decision 2 (keep credit) | Owner (approved in S2) | J10, N6, J29 |
| REQ-046 plan | QA | **v1.2: done** (TC-46; Q5). R3 unblocked as a release check: it fails if REQ-008 ships without REQ-046 |
| D2 late penalty (none in R1) | Board | None: no case asserts a penalty; R1 bills are dues only (C18) |
| Decision 7 (catch-up due date) | Owner | **Decided** 2026-11-28 (keep the period's due date, warn): C5, C13–C18 runnable |
| Sol Arch confirmations (G-2 `activeSince` filter, G-18 month-total increment) | Sol Arch | D11, D15, D16, I22, S6 assert the REQ's rule; a different confirmation is a REQ change. Sol Arch owes SA-001 r4 (Flow 4, §8.3) and L-008; no case changes for that |
| New gaps NG-1 to NG-7 | BA (NG-3, NG-4, NG-5, NG-7 carry Sol Arch's answer for the BA to record) | H10, H25, H26, I31, J7, J18, J32, J38, N1, S7, S10 (one named part each) |

## v1.1 change log (for QE)

Source moved from REQ-008 **r4** to **r6** (r5: answers to G-1 to G-18 and new `@r5-new` / `@r5-changed` scenarios; r6: owner approval of decision 7). Follow-ups read where a gap answer names them: REQ-002 r4 (board menu), REQ-003 r5 (`billedThrough`, `activeSince`) and r6 (deactivation refused while anyone is linked). REQ-046 is referenced by name only.

**Layers.** This plan was never QE-triaged, so **every case, new, changed or untouched, carries `**Layer** TBD — QE`**. QE triages the whole document.

**Retired in the first pass (2), ids kept, never reused:**
- **I14** "A late addition still undecided when the next period is billed": contradicted by G-3 (the next run is refused while a late addition is undecided, so the case's setup can't happen). Replaced by I23–I27.
- **L4** "The guard also stops a late bill and an opening load…": contradicted by G-13 (opening balances and start-at-zero are allowed before go-live). Replaced by L5–L8.

**Changed: expected result now follows the r5 answer (gap tag removed)** (first pass, 27): G-1 board menu: A10 · G-2 stale count and `activeSince`: B12, D11, D13 · G-4 / decision 7: C5 · G-5 stopped reminder: H11 · G-6 late-bill notification: H15 · G-7 snapshot rate: I15 · G-8 opening totals: J21, N4 · G-9 CSV and REQ-003 file rules: J1, J6 · G-10 row rules: J7, J18, J19, J20, J22 · G-11 opening choice first: A1, Q3 · G-12 zero households: A4 (server half moved to A12) · G-14 singular / plural / zero: B3, I2, I13 · G-15: H6 · G-16 read rules: K10 · G-17 back-fill: S2 · G-18 late bill month total: S6.

**Changed for another reason** (5): REQ-003 r6 (only unlinked households can be deactivated): A3, D12, I16 (v1 deactivated linked HH-5-1; now HH-9-3). NG-1 hold on the value between an opening load and the first run: N1 (don't-assert only). Charter widened: X1. (H6 also moves to old-shape data for REQ-003 r6.)

**Priority changes:** B12, C5, D11, I15, K10 P2 → P1 (each is now an acceptance case or money / data-leak rule with a defined result); H15 P3 → P2.

**New in the first pass (64), Layer `TBD — QE`:**
- A11, A12 (server refuses a first run without the opening choice; zero households, no run record)
- B13–B17 (stale count by deactivation; server stale-count refusal; `startedAt` stored; singular deactivated; net-zero change)
- C13–C18 (decision 7: warning text, warning boundary at the due date, statement overdue at once, notification date, next period at once, no extra charge)
- D15, D16 (reactivated during the run skipped; `activeSince` = `startedAt` boundary)
- H18–H26 (stopped reminder text, once, none while progressing, heartbeat boundary at 9:00, not both kinds; late-bill notification once and for unlinked households; catch-up reminder NG-4; `-prod` reminder NG-3)
- I22–I30 (late bill month total; G-3 preview block, disabled Generate, server refusal, decide from the preview both ways, plural, Jan 2 addition, first run not blocked)
- J29–J40 (credit lowers balance only; not in month totals; `billedThrough` unchanged; directory and statement agree; .xlsx; headings; Phase; months owed with credit, 0 vs blank, 999 / 1000; CSV hint on the card; deactivated household's opening line)
- K12, K13 (admin office reads config only; board and treasurer read totals and config)
- L5–L10 (go-live guard on late bill, skip, continue; opening and start-at-zero allowed; script confirmation; `billing.goLive` log)
- P9–P11 (board menu; board reload; stopped reminder opens the stopped card)
- Q11–Q13 (warning read with the dialog; undecided rows at 375 px; "Decide on…" as the disabled reason)
- R4, R5 ("Upload CSV file"; no "household(s)")
- S7–S9 (`activeSince` present, NG-5; back-fill only where missing; back-fill rerun)

**Register and tables.** Round-trip register: rows 1, 2, 8, 10–14, 16, 18 updated; rows 8a (`startedAt`, count), 11a (`activeSince`), 17a (`billstop_`) added; no read-back cell is empty. Table 1 gains catch-up, undecided-late-addition, zero-household, no-opening-choice and stale-count rows and a reminder column; Table 2 resolves the G-2 and G-3 rows and adds reactivated-during-run, `activeSince` boundary, Jan-2 addition, missing `activeSince` (NG-5) and old-shape linked-inactive rows; Table 3 gains the go-live row.

**Fixtures added:** HH-9-3 (unlinked, for deactivation), HH-LEG and U-ANA (old-shape linked inactive household), HH-NOMARK (missing `billedThrough` / `activeSince`), OB-ROWS.csv, OB-623.xlsx, OB-HEAD.csv, DEV-1.

### v1.1 review fixes (QA peer review "Pass with fixes"; Sol Arch "Supports with fixes")

**Retired (1 more, 3 in all):** **H3** merged into F5 (the same behaviour; F5 now carries the `stmt_` id assertion).

**New (14 more, 78 in all), Layer `TBD — QE`:** A13 (server, no rate; split from A5) · C19 (card, split from C9) · E11 (server, completed period; split from E3) · D17 (deactivated between page read and transaction: no bill) · F9 (woken old worker stops; only the lease holder writes) · F10 (automatic retry resumes, totals once) · F11 (`continueBillingRun` 4:59 refused, 5:01 accepted; same as the card's "stopped") · F12 (stop between month total and `completed`: one `billing.run`) · I31 (late bill and skip refused while the period's run is running or stopped; NG-7) · J41 (interrupted opening load retried with the same check result) · S10 (`activeSince` back-fill; NG-5) · P12–P14 (backdrop and Escape on late-bill, don't-bill and start-at-zero confirms).

**Changed (13 more, 45 in all):**
- B8: **unblocked** (Data changes fix `adjustedCentavos` at 0 on create). J16: "Blocked — treasurer (first period)" now in its Tags line.
- A5, C9, E3 narrowed to one half each (split above). F5 takes H3's id assertion. B2 named owner of "no deactivated household is billed"; S5 marked as the sweep only.
- F1: retries turned off or used up. F7: points to F11 for the server half. J13: allows J41's retry of the same check result, still refuses a new file. I5: plus exactly one `billing.lateBill`. H10: reminder id keyed by reminder month (NG-4).
- Already-changed or new cases also edited: A1 (NG-2 part dropped), N1 (NG-1 tag), D15 (wording), H23 (one `billing.lateBill`), H25 (names the oldest unbilled period, one reminder on Jan 1), H26 (no `billrem_` / `billstop_` before go-live), S7 (asserts the start refusal).

**Plan-level:** dates rule added to the header (today passed in; two zones on server and browser). Register rows 8, 11a, 17 updated; Table 1 gains the `-prod` reminder, missing-field refusal and "late bill / skip during a run" rows; Table 2 gains D17's row and resolves the missing-`activeSince` row; the backdrop pattern row now cites B5, P12–P14 (v1.1 wrongly cited J28). Sol Arch owes SA-001 r4 (Flow 4, §8.3) and L-008; no case changes.

## Re-alignment (2026-12-13)

**Sources:** REQ-008 r8 (with r7.1), approved 2026-12-13; R1-BLOCKED-CASES-PROPOSALS Q5 and Q18; Sol Arch review MF-6 and should-fix 1; REQ-007 r6 (shared peso core); REQ-006 r6 (`billing.lateBill` payload); TC-46 v1.2 (owns the correction scenarios of REQ-008 r7).

| What happened | Cases |
|---|---|
| Unblocked (5) | C11, J8, J9, J16 (Q18: the treasurer's two dates, test values used); R3 (Q5: REQ-046 approved, a release check) |
| Rewritten (2, Layer TBD — QE) | J15 (r8 start-at-zero confirm with the first month); J41 (MF-6: claim first, resume by `openingRunId`, `committedCount`) |
| Updated, Layer kept (8) | B8 (`adjustmentCount` absent), D5 (runs with TC-46-G15), I3 and I6 (never-corrected case; corrected forms are TC-46's), J13 and J28 ("Opening balances are already loaded."), J14 (NG-8), J19 (shared core) |
| New (19, Layer TBD — QE) | D18, I32, J57 (`oldestUnpaidDue`); I33 (late bill into a closed month); J42–J55 (r8 dates, claim and resume); J56 ("1,80") |
| Retired | none |
| Working default | none (Q14, Q21, Q24 don't touch this plan) |
| Still blocked | none |
| Belongs elsewhere | Late bill after a bulk correction, refused while one runs, stale confirm, double press after a correction, the finish keeping corrections: TC-46 (M1, M5, M10, M13, M16, M17, M19–M21, G15, G20). The `billing.lateBill` suffix: TC-06-A39. Peso core rows: TC-07 PP table |

**Counts:** before 265 live, 124 P1, 5 blocked, 3 retired. After **284 live, 133 P1** (9 new P1: J42, J44, J46, J47, J49, J51, J52, J54, J55), **0 blocked**, 3 retired; 19 new. Register rows 4a, 13a, 13b, 13c added and row 12 updated; Table 3 gains the part-way and dates rows, Table 3a the never-billed lines. New gaps NG-8 to NG-10. After the review fixes: **290 live, 139 P1, 0 blocked, 3 retired** (see "Review fixes").

### Review fixes (2026-12-13)

Reviews: QA peer review B (PB-n), Sol Arch (SA-n, "Answers to architecture gaps"), under the coordinator's fix plan (its keeper table wins).

| Finding | What was done |
|---|---|
| SA-1 (must-fix) | Recorded in **NG-8** (must-fix before build) with "Sol Arch rules". J14 rewritten (second press continues, Layer TBD — QE); J51 gains variant (b), one shared check result with different dates, and the `dueDate`-from-request control; **new J58** (same run id, different dates refused). All marked "pending gap NG-8" |
| SA-2 (must-fix) | New **NG-11** (must-fix before build) with "Sol Arch rules". J52, J53 read `openingComplete` on `config/billing`; **new J59** (complete load, import run deleted, first run still starts) and **J60** (clean-up keeps a part-way load's import run; retry continues). Register row 13b. Marked "pending gap NG-11" |
| SA-7 | D18 and I32 gain a household in credit (new fixture HH-CR) and the unconditional-`dueDate` control |
| SA-9 (b) | **New K14, K15, K16**: the mismatched treasurer/board pair refused on `startBillingRun`, `billHousehold`, `commitOpeningBalances` |
| SA-16 | Sol Arch's layer suggestions noted for QE (J47 Unit; J49, J51, J52, J54, I32, I33, D18 API; J48, J53 UI); QA leaves Layer TBD — QE |
| SA-18 | I22: "Sol Arch to confirm" dropped; asserts `adjustedCentavos` unchanged |
| SA answers 3, 4, 5 | Added to NG-8, NG-9, NG-10 |
| PB-2 | I33 tagged Keeper of both halves; TC-46-M22 retires to I33(b) |
| PB-10 (must-fix) | D18, I32, I33 tagged "today passed in; run in Asia/Manila and UTC" (J59, J60 too) |
| PB-12 | NG-10 closed (REQ-008 SR3-6: the copy comes with REQ-024) |
| PB-13 | NG-8 widened: the claim also refuses the retry as written; J41, J54 listed |
| PB-14 | New housekeeping NG-12 (strike REQ-008's r1 start-at-zero line) |
| PB-16 | Header "Depends on", regression line and coverage preface no longer call REQ-046 a draft |
| PB-17 | TC-46-M18 and TC-06-H11 added to the tags line, acceptance r7 row and plug-in table |

**Counts after the review fixes:** 290 live · 139 P1 · 0 blocked · 3 retired · 25 new in v1.2 (19 + 6).

## Coverage summary

"Cases" = live cases (retired ids excluded). "NG-tagged" = one named part waits on a new gap; the rest is runnable. "Blocked" = waits on an open decision (v1.1: treasurer; REQ-046. v1.2: none left).

| Block | Scope | Cases | P1 | New in v1.1 | Changed | Retired | Blocked | NG-tagged |
|---|---|---|---|---|---|---|---|---|
| A | Card states | 13 | 9 | 3 | 5 | 0 | 0 | 0 |
| B | Preview and start | 17 | 10 | 5 | 4 | 0 | 0 | 0 |
| C | Periods and dates | 19 | 8 | 7 | 2 | 0 | 1 | 0 |
| D | The run itself | 17 | 7 | 3 | 3 | 0 | 0 | 0 |
| E | Never billed twice | 11 | 6 | 1 | 1 | 0 | 0 | 0 |
| F | Interrupted run | 12 | 8 | 4 | 3 | 0 | 0 | 0 |
| G | Rate at the start | 3 | 3 | 0 | 0 | 0 | 0 | 0 |
| H | Notifications and reminders | 25 | 9 | 9 | 4 | 1 | 0 | 3 |
| I | Late additions | 30 | 17 | 10 | 5 | 1 | 0 | 1 |
| J | Opening balances | 41 | 19 | 13 | 10 | 0 | 3 | 4 |
| K | Roles and rules | 13 | 10 | 2 | 1 | 0 | 0 | 0 |
| L | Production guard | 9 | 5 | 6 | 0 | 1 | 0 | 0 |
| M | Activity log entries | 4 | 1 | 0 | 0 | 0 | 0 | 0 |
| N | Statements and directory | 6 | 3 | 0 | 2 | 0 | 0 | 1 |
| P | Navigation and dismissing confirms | 14 | 2 | 6 | 0 | 0 | 0 | 0 |
| Q | Usability, WCAG 2.2 AA, 375 px | 13 | 0 | 3 | 1 | 0 | 0 | 0 |
| R | Copy consistency | 5 | 0 | 2 | 0 | 0 | 1 | 0 |
| S | Back-compat, data integrity | 10 | 6 | 4 | 3 | 0 | 0 | 2 |
| X | Exploratory charters | 3 | 1 | 0 | 1 | 0 | 0 | 0 |
| **Total** | | **265** | **124** | **78** | **45** | **3** | **5** | **11** |

v1 had 190 cases (93 P1). v1.1 after review: 190 − 3 retired + 78 new = **265 live cases** (268 ids), **124 P1** (92 kept from v1 after retiring H3, 5 raised from P2: B12, C5, D11, I15, K10; 27 new, 6 of them from the review: A13, E11, F9, F10, I31, J41). Blocked (5): R3 (REQ-046); C11, J8, J9, J16 (treasurer: first period and "as of" date). NG-tagged (11): H10, H25, H26, I31, J7, J18, J32, J38, N1, S7, S10. Every Gherkin scenario in REQ-008 r6, including each `@r5-new` / `@r5-changed` scenario and every row of the two r5 outlines, maps to at least one case (Acceptance table). Every mandatory type is covered: negative (A11–A13, B12–B14, E11, I24, I25, I31, J33, J36, L5–L7, P12–P14, K-block), boundary (C13–C14, D16, F11, H21, J22, J37, J38, B16, B17, I29), usability (Q-block, J39), navigation (P-block, P9–P14).


**v1.2 (R1 re-alignment):** the table above is v1.1's. v1.2 adds 19 live cases (D +1, I +2, J +16) and 9 P1 (all J): **284 live cases, 133 P1, 0 blocked, 3 retired**. Blocks after: D 18, I 32, J 57. See "Re-alignment (2026-12-13)". **After the review fixes: 290 live, 139 P1, 0 blocked, 3 retired** (J58–J60, K14–K16 new, all P1; J +3, K +3).

By stated type (live cases): boundary 46 · negative 44 · data integrity 37 · security / role 23 · integration 23 · happy path 20 · concurrency / stale reference 24 · usability, UI/UX and responsive 30 · navigation 12 · back-compat 3 · exploratory 3.

## Requirement gaps for the BA

### G-1 to G-18 (raised in v1): all answered by REQ-008 r5 (decision 7 approved in r6)

Every v1 gap is answered in REQ-008's "r5 gap answers (TC-08)" section and logged in [GAP-ANSWERS-TC-05-11](GAP-ANSWERS-TC-05-11.md). No v1 gap is left open; cases updated are in the v1.1 change log.

| # | Gap (v1) | Where it bit | Answered (r5 rule in brief) | v1.1 cases |
|---|---|---|---|---|
| G-1 | How the board reaches Collections | A10 | **Answered:** board R1 menu gains Collections, read-only card, no buttons (REQ-002 r4) | A10, P9, P10 |
| G-2 | Household snapshot | B12, D11, D13 | **Answered:** start refuses a stale household count; worker bills only `activeSince <= startedAt`; additions and reactivations during the run become late additions (Sol Arch to confirm) | B12–B17, D11, D13, D15, D16 |
| G-3 | Undecided late addition at the next run | I14 | **Answered:** next run refused until decided; its preview lists them with both buttons | I14 retired; I23–I30 |
| G-4 | Catch-up bills overdue at once | C5 | **Answered (owner decision 7, approved):** keep the period's due date; the preview warns "These bills are due {due date}, which has passed, so they will show as overdue at once." | C5, C13–C18, Q11 |
| G-5 | Reminder on a stopped run | H11 | **Answered:** yes, own text "{period} billing stopped at {x} of {n}. Open Collections to finish it." and id `billstop_` | H11, H18–H22, P11 |
| G-6 | Late bill notification | H15 | **Answered:** the same "statement is ready", same id, so once | H15, H23, H24 |
| G-7 | Late bill rate | I15 | **Answered:** the period's run snapshot | I15 |
| G-8 | Opening balances and totals | J21, N4 | **Answered:** same transaction; amount raises billed and balance; credit lowers balance only; `billedThrough` unchanged; not in month totals | J21, J29–J32, N4 |
| G-9 | File format | J1, X2 | **Answered:** CSV only, REQ-003 file rules; headings Block, Lot, Amount, Months owed (Phase if keyed by phase), any order, any case | J1, J6, J33–J35, J39, R4 |
| G-10 | Row rules | J7, J18–J22 | **Answered:** 0.00 accepted, no line; shared peso parser with a minus for credit; cap ₱1,000,000.00; months owed whole 0–999, not with a credit; deactivated households loaded and marked "(inactive)" | J7, J18–J20, J22, J36–J38, J40 |
| G-11 | Before the opening choice | A1 | **Answered:** generate disabled with "Load opening balances, or start everyone at ₱0.00, first."; server refuses the first run | A1, A11, Q3 |
| G-12 | Zero households | A4 | **Answered:** refused by the server too, same words, no run record | A4, A12 |
| G-13 | Go-live switch | L4, register row 14 | **Answered:** developer script on the owner's written approval, project printed, typed confirmation, audit `billing.goLive`; guard covers start, continue, late bill and skip; opening and start-at-zero allowed before go-live | L4 retired; L5–L10 |
| G-14 | Singular and zero | B3, I13 | **Answered:** "1 deactivated household is not billed."; sentence left out at 0; "1 household added…" / "{n} households added…" | B3, B16, I2, I13, I28, R5 |
| G-15 | Deactivated household's people | H6 | **Answered:** confirmed, no billing notification of any kind | H6 |
| G-16 | Read rules | K10 | **Answered:** runs and month totals: treasurer and board; `config/billing`: also the admin office; homeowners and guards none; no client writes | K10, K12, K13 |
| G-17 | Back-fill | S2 | **Answered:** developer script sets `billedThrough: ""` only where missing; zero-missing data check on the S2 release checklist; the "field added for a query" pattern passed to Sol Arch | S2, S8, S9 |
| G-18 | Late bill month total | S6 | **Answered:** `billHousehold` increments `monthlyTotals/{period}` in its transaction (Sol Arch to confirm) | I22, S6 |

### New gaps found in v1.1 (for the BA)

Only contradictions or rules QA can't test as written.

| # | Gap | Where it bites |
|---|---|---|
| NG-1 | **Directory balance between an opening load and the first run.** REQ-003 says the directory balance shows "—" until the first billing run; REQ-008 r5's G-8 scenario says the directory shows Blk 3 Lot 9 at ₱9,000.00 after the load, before any run. Which wins, and what does a household **not** in the file show in that window? **Sol Arch's view (v1.1 review):** once `openingClosed` is set, the directory shows the stored balance, and households not in the file show ₱0.00. Still a BA question (REQ-003 wording) | J32, N1, register row 10 |
| NG-2 | **Months owed messages.** The original copy "Months owed must be a whole number." and r5's "Months owed must be a whole number, 0 or more." both stand; which reads for "2.5"? And the 0–999 range (gap answer G-10) has no message for 1000 or more. (v1.1 review: the A1 question about the before-first-run lines is dropped) | J7, J38 |
| NG-3 | **Reminder before go-live.** The production guard covers start, continue, late bill and skip, but not the 9:00 reminder, so treasurers would be told to bill a portal that can't. **Sol Arch's answer:** the reminder follows the go-live guard; no `billrem_` or `billstop_` is written before go-live. For the BA to confirm in REQ-008 | H26 |
| NG-4 | **Which period the reminder names in a catch-up, and its id.** On Jan 1 with December never run, the r6 rule would say "January 2027 isn't billed yet" while the card can only offer December, and the id `billrem_{period}_{uid}` can't send a second reminder for December. **Sol Arch's answer:** name the oldest unbilled period; key the id by the reminder month, `billrem_{period}_{yyyymm}_{uid}`. The BA must change the id in REQ-008 | H10, H25, Table 1, register row 17 |
| NG-5 | **Households without `activeSince`.** G-2's filter reads a field that REQ-003 r5 adds, but G-17's back-fill only covers `billedThrough`. **Sol Arch's answer:** the G-17 script also sets `activeSince` (`createdAt` if present, else the script's run time); `startBillingRun` refuses while any active household lacks `activeSince` or `billedThrough`; the worker applies `activeSince <= startedAt` in code, inside each household's transaction, not as a query filter. The BA records this in r7 | S7, S10, D15, Tables 1 and 2 |
| NG-6 | **"Nothing owed" rows in the ready count.** A 0.00 row reads "{lot}: nothing owed, no line added" and is not a problem row; is it counted in "{n} rows: {r} ready, …" and in "Load {r} opening balances"? **Sol Arch's view:** leave 0.00 rows out of "Load {r}". Still a BA question (copy) | J18, J26 |
| NG-7 | **Late bill or skip during a run** (QA peer review; Sol Arch). The rules don't stop `billHousehold` or `skipLateBill` for period P while `billingRuns/P` is running or stopped, so a skip made mid-run can still be followed by a bill for the same household. **Sol Arch's answer:** both are refused while the period's run is running or stopped. For the BA to confirm in REQ-008 | I31, Table 1 |

**(v1.2) NG-1 to NG-7 status:** REQ-008 r7 and r8 don't record any of them; Sol Arch's answers still wait for the BA. New in v1.2:

| # | Gap | Where it bites |
|---|---|---|
| NG-8 | **Must-fix before build (Sol Arch SA-1; widened by review PB-13). A double press, a retry and a second device on "Load opening balances".** r8's `config/billing` row says the claim transaction "refuses if `openingClosed` is set", and `openingClosed` is written first; read literally, that also refuses the **retry** that the same row says continues "with the same `openingRunId`". It then says "a double press or a second device is refused ("Opening balances are already loaded.")", though a double press carries the same run id. Nothing says which dates a continuation uses. **Sol Arch rules (SA-1, answer 3):** "a call with the same run id **and** the same dates continues; a call with the same run id but different dates, or any other run id, is refused with "Opening balances are already loaded."; every line's `dueDate` comes from the stored `config/billing.openingAsOf`, never from the request." BA: replace "So a double press or a second device is refused" in REQ-008's `config/billing` row and say where the retry enters the claim. Cases written to the ruling, marked "pending gap NG-8" | J14, J41, J51, J54, J58 |
| NG-9 | **A part-way opening load has no words.** `startBillingRun` refuses until the load is complete, and the card doesn't offer "Generate {first period} billing", but REQ-008 gives no refusal message and no card text for this state, so the treasurer can't tell that she should retry the load. **Sol Arch answers (answer 4):** "The copy is the BA's. The state is derivable with no new read: `openingClosed && !openingComplete` on `config/billing` (SA-2) … The card should show the count loaded and a button that resumes the **same** run id." Open for the BA | J52, J53 |
| ~~NG-10~~ | **Closed (review PB-12).** Not a gap: REQ-008 r8 already says the closed-month refusal copy "comes with REQ-024" (SR3-6 row; Open questions r7 row). I33 leaves the copy unasserted. **Sol Arch answers (answer 5)**, for the BA to record with REQ-024: "the function refuses with a distinct reason (`failed-precondition`, reason `monthClosed`), not the generic error … "Try again" must not be the copy, because retrying never succeeds." I33 doesn't assert the reason until the BA records it | I33 |
| NG-11 | **Must-fix before build (Sol Arch SA-2). The 30-day import-run clean-up deletes what the opening load still points at.** `importRuns/{id}` is "deleted after 30 days" (REQ-008, REQ-003), but `startBillingRun` reads its `committedCount` and the resume reads its rows; valid dates allow about 30 days between the load and the first run. **Sol Arch rules (SA-2):** "(a) store `config/billing.openingComplete: true`, written in the same household transaction that brings `committedCount` up to the row count; `startBillingRun` refuses only when `openingClosed && openingRunId && !openingComplete`. (b) The 30-day clean-up skips the run named by `openingRunId` until `openingComplete` is true." Cases written to the ruling, marked "pending gap NG-11" | J52, J53, J59, J60 |
| NG-12 | **Housekeeping (review PB-14).** REQ-008's copy table still carries the r1 start-at-zero confirm "Start every household at ₱0.00? You won't be able to load opening balances afterwards." beside the r8 replacement. Strike the r1 line. J15 follows r8 | J15 |

**New failure-pattern candidate for Sol Arch (LEARNINGS):** *"A queue that skips documents missing a field"*: a Firestore range or inequality filter silently leaves out any document that lacks the field, so a new field used in a query needs a default on every writer and a back-fill (here `billedThrough`, S1, S2). Proposed table row: **Field added for a query** · every writer sets a default, old documents are back-filled, and a data check proves none is missing. **v1.1:** the BA passed this to Sol Arch (G-17), and it has already recurred: r5's `activeSince` filter has no back-fill (NG-5). QA now checks it in this plan's failure-pattern table.

---

## QE triage

*QE-owned. Triaged 2026-12-07 against TC-08 v1.1 (owner-approved 2026-12-07, on `main` at `ea1f683`; REQ-008 r6; SA-001 r3 Final, r4 owed). QA owns everything above this line. QE changed only the **Layer** field of the 265 live cases. The 3 retired cases (H3, I14, L4) keep `TBD — QE` and get no layer. No Tags line, priority, step or expected result was changed. Each case's status is in the coverage-map section `qe-tmp/TC-08-map.md`, for merging into [COVERAGE-MAP.md](COVERAGE-MAP.md).*

### Shape

| Layer | Cases | Of the 260 automated | Blocked | NG-n part held | Provisional | Notes |
|---|---|---|---|---|---|---|
| Unit | 74 | 28% | 1 (J9) | 4 (H25, J7, J38, N1) | 3 (B4, C4, F11) | `shared/domain/` and `web/src/features/collections/` (Dev). 5 of them sit in TC-09's and TC-03's modules (see Overlaps) |
| API | 148 | 57% | 3 (C11, J8, J16) | 6 (H10, H26, I31, J18, S7, S10) | 41 | 147 on the emulator, 1 on staging (D14). 3 `exclusive` (H17, M4, S4) |
| UI | 37 | 14% | 0 | 1 (J32) | 0 | 4 in the `mobile` project (Q1, Q4, Q5, Q12); 1 on staging (I2). None `exclusive` |
| Journey | 1 | <1% | 0 | 0 | 0 | N2: generate → run → homeowner's statement shows the December line |
| Manual | 5 | — | 1 (R3) | 0 | 0 | F8 on staging (alerting); R3 release-gate check; X1–X3 charters |
| **Total** | **265** | | **5** | **11** | **44** | **260 automated**; 255 runnable once the app exists (5 blocked) |

**UI is 37 of 265 live cases (14.0%), 14.2% of the automated ones**, under the 15% target (TD-004). No excess to justify.

**Unit is 28%, below the 70% guide.** The reason is the feature itself: most of REQ-008 is server behaviour, which a plain function can't prove:
- money written in transactions;
- idempotent ids and leases;
- task-queue resume;
- security rules;
- a scheduled job.

Every rule that can be pulled out is at Unit:
- period and due-date maths;
- the start rules;
- the 5-minute lease;
- `activeSince <= startedAt`;
- the reminder decision;
- opening-balance row rules;
- card and preview states;
- copy.

The API cases prove that the functions call those rules and write the right documents exactly once.

### Status rules applied

- **Blocked (5), unchanged from QA's list:**
  - R3: REQ-046 has no plan;
  - C11, J16: the treasurer's first period;
  - J8: the first period and the "as of" date;
  - J9: the "as of" date.

  No other case is blocked.
- **NG-n part held (11):**
  - H10, H25: NG-4, the reminder id string;
  - H26: NG-3;
  - I31: NG-7;
  - J7, J38: NG-2, the messages;
  - J18: NG-6, the ready count;
  - J32, N1: NG-1, households not in the file;
  - S7, S10: NG-5.

  Each is automated now, without the part its NG names. QE follows Sol Arch's answers where QA recorded them (NG-3, NG-4, NG-5, NG-7), because the cases already assert them.
- **Provisional (44):** every case tagged *Provisional — design* or *Sol Arch to confirm*. They rest on Sol Arch's REQ-008 review, which SA-001 doesn't carry yet (SA-001 r4 owed: Flow 4, §8.3; L-008). They are automated as planned. If r4 changes a rule, the case changes with it. The 44: A11, B4, B6, B7, B8, B10, B14, B15, C2, C4, C11, D3, D4, D5, D7, D8, D9, D11, D15, D17, E4, E5, E7, F4, F5, F9, F11, H10, H19, I4, I8, I18, I22, I25, I31, J8, J10, J16, J41, K5, L1, S1, S6, S7.
- **Planned with a dependency:** P8 needs REQ-017's announcement pop-up (S3, inside R1). It is planned, not blocked, and runs once REQ-017 is built.
- **Decision 7 is approved**, so C5 and C13–C18 are Planned. **REQ-009 decision 2 is approved**, so J10, J29 and N6 are Planned.
- **`exclusive` stays exclusive:** H17 (U-CARLO's unread count, now at API), M4 (the `auditLog` count across the run) and S4 (every `bills` document) each have their own `*.exclusive.spec.js`.

### Where the cases went, and why

- **Unit (74).** Rules with no server in the way. Each takes "now" as a value:
  - **periods and due dates in Manila:** last day of the period, rollover, February and leap years, 30-day months, the done time on a Los Angeles laptop (B4, C6, C7, C8, C12);
  - **the start rules:** the 1st at 00:00:00 Manila, only the month after the last completed run, go-live required only for `-prod` ids (C3, C4, L3). This is one `checkStartRun` that both the card and `startBillingRun` use;
  - **the 5-minute lease:** card "stopped" and server "Continue allowed" are one function, so F7 and F11 are one test;
  - **`activeSince <= startedAt`** at equal and +1 ms (D16);
  - **the 9:00 reminder decision:**
    - completed run → none;
    - progressing run → none;
    - heartbeat 4:59 vs 5:01;
    - stopped run → `billstop_`, not `billrem_`;
    - schedule `0 9 1 * *` Asia/Manila, with a run started at 8:59 vs 9:01;
    - catch-up names the oldest unbilled period, id keyed by reminder month.

    These are H11, H13, H20, H21, H22, H25;
  - **card states:**
    - disabled reasons;
    - done line and next period disabled;
    - start-at-zero only before the first run;
    - board read-only with no buttons;
    - before the 1st, and at 00:00 Jan 1;
    - next period at once after a catch-up;
    - running or stopped on Jan 1;
    - late list only after a period is billed;
    - a second treasurer sees progress.

    These are A1, A4, A5, A7, A9, A10, C1, C10, C17, C19, I17, P4;
  - **preview states:**
    - deactivated sentence at 0 and 1;
    - the overdue warning and its boundary at the due date;
    - the preview reads the current rate;
    - the "Decide on…" lines and Generate disabled until decided.

    These are B3, B16, C13, C14, G2, I23, I24, I28;
  - **the controller with an injected callables port:**
    - a failed start;
    - the stale-rate refusal shown and the preview reloaded;
    - the double tap;
    - the stale tab after completion or after someone else continued;
    - every in-flight label.

    These are A8, B9, E1, E3, E9, Q6;
  - **copy:** done line, confirms, late-additions line, start-at-zero confirm, "Load {r}", CSV hint, formats, mock-up wording gone, "Upload CSV file", no "household(s)" (D2, I3, I7, I13, J15, J26, J39, R1, R2, R4, R5);
  - **money:** the centavo total (B11) and the shared peso parser (J19, owned by TC-07's table);
  - **opening-balance row rules:**
    - credit;
    - not in the directory;
    - bad amount;
    - twice in the file;
    - months owed;
    - inactive;
    - the ₱1,000,000.00 cap;
    - .xlsx;
    - headings in any order and case;
    - Phase;
    - months owed on a credit;
    - 999 vs 1000.

    These are J3–J7, J20, J22, J33–J36, J38;
  - **statement and directory display**, owned by TC-09 and TC-03: overdue at once (C15), opening overdue (J9), "No bills yet" (N3), opening plus first bill (N5), credit pays the first bill (N6), directory balance after the first run (N1).
- **API (148).** What the functions, the worker, the schedule and the rules decide:
  - **start refusals,** each writing nothing:
    - no opening choice;
    - no households;
    - no rate;
    - stale rate;
    - stale count, including a real deactivation;
    - before the 1st;
    - catch-up due date kept;
    - next period while running or stopped;
    - first period;
    - already running or billed;
    - undecided late addition;
    - first run not blocked;
    - missing fields.

    These are A3, A11–A13, B6, B10, B13–B15, B17, C2, C5, C9, C11, E10, E11, I25, I30, S7;
  - **the run's outcomes:**
    - bills, ids and fields;
    - totals;
    - `billedThrough`;
    - month total;
    - page edges;
    - heartbeat;
    - additions, reactivations and deactivations during the run;
    - rate change mid-run;
    - no penalty;
    - household added before the run.

    These are B2, B7, B8, C18, D3–D13, D15, D17, G1, I12;
  - **never twice:** ten parallel starts, notifications once, two Continues, live lease, Continue on completed or missing (E4–E8);
  - **resume:** remaining bills, totals once, notifications once, all-or-nothing household, woken old worker, task-queue retry, one `billing.run` (F2–F6, F9, F10, F12, G3, M2);
  - **notifications written:** text, recipients, ids, none for unlinked or deactivated households, removed people, amount = bill (C16, H1, H2, H4–H8, H15, H16, H23, H24); H17 `exclusive`;
  - **reminder job:** written once, treasurers only, stopped text and id, `-prod` none, notification links (H9, H10, H12, H14, H18, H19, H26, P5, P11);
  - **late additions:** I1, I4, I5, I8, I9, I11, I15, I16, I18–I22, I27, I29, I31;
  - **opening balances:** J2, J8, J10–J14, J16–J18, J21, J23, J27–J31, J37, J40, J41;
  - **rules and roles:** K1, K3–K13, J24;
  - **go-live:** L1, L2, L5–L10. The go-live script runs against the emulator `-prod` id with stdin piped;
  - **audit entries written once:** I6, I10, J25, M1, M3; M4 `exclusive`;
  - **back-fill:** S1, S2, S8–S10;
  - **integrity sweeps:** N4, S3, S5, S6; S4 `exclusive`;
  - **D14 on staging** (SEED-700: time and read/write counts mean nothing on the emulator).
- **UI (37).** What only the browser shows or does:
  - **the ready card (A2)** and the preview (B1), each as the screen check that real figures reach the page;
  - **the live progress:** A6, D1, P7 and Q8 run as one flow. Also the stopped card (F1);
  - **leaving and reloading mid-run** (D10, P3);
  - **Cancel, backdrop and Escape** on the preview and every confirm (B5, P12, P13, P14), and focus returning to the opener (P6);
  - **the one wired refusal:** stale count → message → preview reloads (B12);
  - **two treasurers pressing at once,** proving the button guard (E2). The server half is E4;
  - **deciding a late addition inside the January preview** (I26);
  - **the late-additions list on the card (I2), run on staging** because the `households (active, billedThrough)` composite index exists only there; the emulator ignores indexes;
  - **file upload and check result** (J1); directory and statement agree after a load (J32);
  - **menus and route guards** for the admin office, homeowner, guard and board (K2, P2, P9, P10), and Collections highlighted (P1);
  - **an announcement pop-up mid-run** (P8);
  - **accessibility:**
    - the live region (Q2);
    - disabled reasons associated with the button (Q3);
    - figures as text (Q7);
    - contrast (Q9);
    - offline press (Q10, assumption: callables fail offline);
    - the warning read with the dialog (Q11);
    - "Decide on…" as the described reason, and focus order (Q13);
  - **375 px in the `mobile` project:** Q1, Q4, Q5, Q12.
- **Journey (1):** N2. Treasurer generates December → the worker bills → U-CARLO's statement shows "December 2026, due Dec 31, 2026, billed ₱1,800.00, Unpaid". It is the one end-to-end run for the billing flow.
- **Manual (5):**
  - F8: the owner's alerting policy, on staging;
  - R3: a release-gate check that REQ-046 ships with or before REQ-008. It is not a test, because the copy itself is B1;
  - X1–X3: exploratory charters. X3 is on a real phone.

### Legend

| Layer | Meaning here | Owner |
|---|---|---|
| **Unit** | Vitest on a plain module (no DOM, no Firebase, no network, no clock read): billing periods and due dates, start rules, lease timing, eligibility, the reminder decision, opening-balance rows, card and preview states, controllers behind an injected callables port, copy | Dev writes, QE reviews |
| **API** | Auth, Firestore and Functions emulators (callables, the task-queue worker, the `onSchedule` handler invoked directly, `@firebase/rules-unit-testing`, Admin SDK reads of function-only collections). Server time comes from an injected clock, never the real date. No browser | QE |
| **API (staging)** | The same kind of test on `hoa-portal-staging` (D14: the 700-household seed) | QE |
| **UI** | Playwright against the emulator-backed app: what only a browser shows, plus the wiring from a click to a function. *(mobile)* runs in the `mobile` project at 375 px. *(staging)* runs on `hoa-portal-staging` (I2: composite index) | QE |
| **Journey** | One end-to-end happy path crossing layers on purpose (N2) | QE |
| **Manual** | Not automatable safely: alerting (staging), a release-gate check, exploratory charters | QE |

| Status | Meaning |
|---|---|
| **Planned** | Will be automated when the app exists |
| **Blocked: …** | Waits on the named open decision (treasurer; REQ-046) |
| **NG-n part held** | Automated now. The part that NG-n names is not asserted until the BA answers |
| ***provisional*** | Rests on Sol Arch's REQ-008 review, not yet in SA-001 (r4 owed) |

**Tags:** `exclusive` = asserts an environment-wide figure and runs alone in its own spec. **Two zones** = the test runs twice: `TZ=Asia/Manila` and `TZ=UTC` (Unit, and the Functions emulator for API), and Playwright `timezoneId` Asia/Manila and America/Los_Angeles (UI).

**Dates in two zones.** Every boundary is proven at Unit with "now" passed in. API tests seed `heartbeatAt`, `startedAt`, `createdAt` and the server clock through the clock port; they never move a real clock.

| Layer | Cases run in two zones | Edges named |
|---|---|---|
| Unit | A7, B4, C1, C3, C4, C6, C7, C8, C10, C12, C13, C14, C15, C17, C19, D2, D16, F7/F11, H13, H21, H25, J9 | Midnight Manila vs UTC: Nov 30 15:59:59 / 16:00:00 UTC (C3), Dec 31 15:59:59 / 16:00:00 UTC (C10, C14). Month ends: Dec 31 → Jan 1 rollover (C6), Apr 30 (C8). Leap years: Feb 28, 2027 vs Feb 29, 2028 (C7). Jan 1: catch-up reminder (H25), next period opens (C10). 9:00 Manila = 01:00 UTC (H13). Done time on a Los Angeles laptop: Nov 30, 5:05 PM local vs Dec 1, 9:05 AM Manila (C12, run with `TZ=America/Los_Angeles` too) |
| API | C2, C5, C9, C16, H9, H18, I29, J23 | Functions emulator started with `TZ=UTC` and with `TZ=Asia/Manila`; the expected Manila result is the same in both |
| UI | B1, F1, Q11, A2 | Browser `timezoneId` Asia/Manila and America/Los_Angeles; due date and done time read the same |

### Unit scenarios for Dev

Dev writes these with the feature; QE reviews them against this list. Paths are anticipated from SA-001 §9 (`shared/domain/` lists `money.js` and `dates.js`; the billing modules are new). **Every module takes "now" as an argument** and reads no clock (TD-005). **Mutation check:** run the mutation tool (Stryker or similar) on each module. At least 85% of mutants must be killed, and survivors are listed in the review. The mutants named below must all die.

| Module (anticipated) | Cases | Seam it needs | Mutation check: these breaks must fail a test | Two zones |
|---|---|---|---|---|
| `shared/domain/dates.js` (billing periods) | B4, C6, C7, C8, C12 | `periodOf(instant)`, `nextPeriod(p)`, `dueDateFor(period)` (last day, Asia/Manila), `availableFrom(period)`, `formatManilaDate(instant)`, `formatManilaDateTime(instant)` | Last day off by one (30 vs 31, May 1 for April); leap rule broken (`% 4` removed; add Feb 2100 as an input, which is not a leap year); month index 0- vs 1-based; local `Date` instead of Manila; December → "2026-13" | Yes, plus `America/Los_Angeles` for C12 |
| `shared/domain/billingStart.js` | C3, C4, L3 | `checkStartRun({ period, now, lastCompleted, firstPeriod, run, rateCentavos, expectedRateCentavos, activeCount, expectedHouseholdCount, undecidedLate, missingFields, projectId, goLive })` → the first refusal reason or `ok`; `goLiveRequired(projectId)`. **Called by `startBillingRun` and by the card**, so the two can't disagree | `<` vs `<=` at 00:00:00 on the 1st; next-period check removed or `>=`; `-prod` suffix test inverted or `includes` instead of `endsWith`; any refusal branch deleted | Yes |
| `shared/domain/billingLease.js` | F7, F11 (one test) | `LEASE_MS = 5 * 60 * 1000`; `isLeaseExpired(heartbeatAt, now)`. Used by the card, `continueBillingRun` and the reminder | `>` vs `>=`; 5 → 4 or 6 minutes; seconds vs milliseconds | Zone-free (instants); run in both anyway |
| `shared/domain/billingEligibility.js` | D16 | `shouldBill(household, { period, startedAt })` → active, `activeSince <= startedAt`, `billedThrough < period`. **Called inside each household's transaction** (D17 at API proves it) | `<=` → `<`; `active` check removed; `billedThrough` compare as number instead of "YYYY-MM" string | Yes |
| `shared/domain/billingReminder.js` | H11, H13, H20, H21, H22, H25 | `REMINDER_SCHEDULE = { schedule: '0 9 1 * *', timeZone: 'Asia/Manila' }`; `decideReminder({ runs, now, oldestUnbilledPeriod, goLiveOk })` → `{ kind: 'billrem' \| 'billstop' \| null, period }`; `reminderId(kind, period, now, uid)` (NG-4 decides the string) | Stopped vs running swapped; completed run still reminds; names the current month instead of the oldest unbilled one; id not keyed by reminder month; time zone dropped from the schedule | Yes |
| `shared/domain/billingCopy.js` (shared by web and functions) | D2, I3, I7, I13, J15, J26, J39, R1, R2, R4, R5 | `doneLine(run)`, `lateBillConfirm(...)`, `skipConfirm(...)`, `lateAdditionsLine(n, period, lots)`, `startAtZeroConfirm()`, `commitLabel(r)`, `openingHint()`, plus the notification texts the worker writes. Plurals through one helper | Singular/plural swapped; "household(s)" returned; next period wrong in "billed with everyone from {next}"; money or date formatter swapped | Yes (D2's Manila time) |
| `shared/domain/money.js` | B11, J19 (TC-07 owns the `parsePesos` table) | `totalCentavos(count, rateCentavos)` in integers; `formatPesos(centavos)`; `parsePesos(text)` | Float multiplication; rounding a third decimal instead of refusing it; thousands separator dropped | n/a |
| `shared/domain/openingBalances.js` | J3, J4, J5, J6, J7, J20, J22, J33, J34, J35, J36, J38 | `acceptFile({ name, type })` (CSV only); `checkOpeningFile(rows, directory)` → ready rows and problem rows with reasons; headings matched case-insensitively in any order; Phase used when the directory is keyed by phase | Cap `>` vs `>=` (1,000,000.00 vs .01); 999 vs 1000 off by one; negative amount not turned into credit; duplicate check loads one of the two rows; "2.5" rounded; inactive flag lost | n/a |
| `web/src/features/collections/billing-card.js` | A1, A4, A5, A7, A9, A10, C1, C10, C17, C19, I17, P4 | `billingCardState({ role, config, rateCentavos, activeCount, runs, lateAdditions, now })` → `{ mode, action, enabled, reason, readOnly }`. The board gets `readOnly` with no actions | Reason order changed (opening choice before households before rate); board given an action; "stopped" taken from a stored field instead of the lease; next period enabled before the 1st | Yes |
| `web/src/features/collections/billing-preview.js` | B3, B16, C13, C14, G2, I23, I24, I28 | `billingPreview({ period, rateCentavos, activeCount, inactiveCount, undecided, now })` → text parts, `warning`, `generateEnabled`. Rate from `config/payment`, never the last snapshot | Warning on the due date itself (`>=` vs `>`); sentence kept at 0; plural at 1; Generate enabled with one undecided addition left | Yes |
| `web/src/features/collections/billing-controller.js` | A8, B9, E1, E3, E9, Q6 | Handlers with an injected callables port: in-flight guard and label per button; refusal reason → message and reload of the card or preview; failure → "We couldn't start billing…" with the button enabled again | Guard removed (second call made); button not re-enabled after a failure; stale-rate reason mapped to the count message | n/a |
| `shared/domain/ledger.js` (TC-09 owns) | C15, J9, N5, N6 | Bill status with today passed in; oldest-first allocation of opening credit | — (TC-09's mutation check) | Yes (C15, J9) |
| `web/src/features/dues/statement-view.js` (TC-09 owns) | N3 | Empty-state view model | — | n/a |
| `web/src/features/households/household-balance.js` (TC-03 owns) | N1 | `directoryBalance(household, billingConfig)`: "—" before the first run | — (NG-1 decides the opening-load window) | n/a |

### Locator contract (asked of Dev)

TC-01's to TC-04's hooks still apply (menu, toast, `data-action="cancel"` in every dialog, directory rows). New for Collections:

| Screen | Element | Hook |
|---|---|---|
| Menu | Collections entry (treasurer, board) | `data-testid="nav-collections"`, with `aria-current="page"` when open |
| Monthly billing card (8A) | Card, summary line, read-only note | `data-testid="billing-card"`, `billing-summary`, `billing-readonly-note` |
| | Generate button and its reason | `data-action="generate-billing"`; `data-testid="billing-disabled-reason"` (linked by `aria-describedby`) |
| | Progress, stopped line, Continue, done line, start error | `data-testid="billing-progress"` (the live region), `billing-stopped`, `data-action="continue-billing"`, `data-testid="billing-done"`, `billing-error` |
| Preview (8B) | Dialog, text, overdue warning, undecided block, confirm | `data-testid="billing-preview-dialog"`, `billing-preview-text`, `billing-preview-warning`, `billing-preview-undecided`; `data-action="confirm-generate"` |
| Late additions (8C) | List, row, actions | `data-testid="late-additions"`, `late-addition-row` with `data-household-id`; `data-action="bill-late"`, `data-action="skip-late"` (in rows and in the preview's undecided block) |
| | Confirms | `data-testid="late-bill-dialog"`, `skip-late-dialog`; `data-action="confirm-bill-late"`, `confirm-skip-late` |
| Opening balances card | Card, hint, file input, check, file error | `data-testid="opening-card"`, `opening-hint`, `opening-file-input`, `opening-file-error`; `data-action="check-opening-file"` |
| | Check result | `data-testid="opening-check-summary"`, `opening-row` with `data-row-status="ready \| problem \| nothing-owed"` and `data-lot` |
| | Load, start at zero | `data-action="commit-opening"`, `data-action="start-at-zero"`; `data-testid="start-at-zero-dialog"`, `data-action="confirm-start-at-zero"` |
| No-access page | Message | `data-testid="no-access"` |

### Spec files

**New (planned, none written yet).** API specs go in `tests/specs/api/`, staging specs in `tests/specs/staging/`, UI specs in `tests/specs/ui/`.

| File | Layer | Cases |
|---|---|---|
| `api/billing-start.spec.js` | API | A3, A11, A12, A13, B6, B10, B13, B14, B15, B17, C2, C5, C9, C11 (blocked), E10, E11, I25, I30, S7 |
| `api/billing-run.spec.js` | API | B2, B7, B8, C18, D3–D9, D11, D12 (+ D13 on the same run), D15, D17, G1, I12 |
| `api/billing-idempotency.spec.js` | API | E4 (+ E5 on the same run), E6, E7, E8 |
| `api/billing-resume.spec.js` | API | F2–F5 and M2 (one resume sequence), F6, F9, F10, F12, G3 |
| `api/billing-notifications.spec.js` | API | C16, H1, H2, H4–H8, H15, H16, H23 (+ I5 and I22's repeat presses, one test), H24 |
| `api/billing-notifications-unread.exclusive.spec.js` | API | H17 (`exclusive`) |
| `api/billing-reminder.spec.js` | API | H9, H10, H12, H14, H18, H19, H26, P5, P11 |
| `api/billing-late-additions.spec.js` | API | I1, I4, I5, I8, I9, I11, I15, I16, I18–I22, I27, I29, I31 |
| `api/billing-opening.spec.js` | API | J2, J8 (blocked), J10–J14, J16 (blocked), J17, J18, J21, J23, J27–J31, J37, J40, J41 |
| `api/rules-billing.spec.js` | API | K4, K5, K9–K13 |
| `api/billing-roles.spec.js` | API | J24, K1, K3, K6, K7, K8 |
| `api/billing-go-live.spec.js` | API | L1, L2, L5–L10 |
| `api/billing-audit.spec.js` | API | I6, I10, J25, M1, M3 |
| `api/billing-audit-count.exclusive.spec.js` | API | M4 (`exclusive`) |
| `api/billing-backfill.spec.js` | API | S1, S2, S8, S9, S10 |
| `api/billing-integrity.spec.js` | API | N4, S3, S5, S6 (runs last) |
| `api/billing-integrity.exclusive.spec.js` | API | S4 (`exclusive`) |
| `staging/billing-load.staging.spec.js` | API (staging) | D14 |
| `ui/billing-card.spec.js` | UI | A2, A6 + D1 + P7 + Q8 (one flow), B1, B5, B12, D10, F1, P1, P3, P6, P8, Q2, Q3, Q7, Q9, Q10, Q11 |
| `ui/billing-late-additions.spec.js` | UI | I26, P12, P13, Q13 |
| `staging/billing-late-additions.staging.spec.js` | UI (staging) | I2 |
| `ui/billing-two-treasurers.spec.js` | UI | E2 |
| `ui/billing-opening.spec.js` | UI | J1, J32, P14 |
| `ui/billing-access.spec.js` | UI | K2, P2, P9, P10 |
| `ui/billing-phone.spec.js` | UI (`mobile`) | Q1, Q4, Q5, Q12 |
| `ui/billing-run.journey.spec.js` | Journey | N2 |

**Smoke (when the real app exists).** The plan's three smoke items become rows in `smoke.spec.js`, all read-only:
- `SMK-treasurer-billing-card`;
- `SMK-treasurer-opening-card`;
- `SMK-board-billing-readonly`, with the admin office's menu checked for no Collections.

No button is pressed.

**Support:**
- Admin SDK seeding per test of HH-623 and the other fixtures, under the `ZZ` prefix with per-test household ids. Each spec owns its households, so specs stay parallel-safe;
- separate emulator project ids for BILL-0/1/100/101 and for the `-prod` cases (`demo-…-prod`). These are never real projects; the environment guard still applies;
- the server clock port and the worker hooks (see For Sol Arch);
- `.env.example` with variable names only.

### Automation order (highest consequence first)

1. **Harness:**
   - environment guard;
   - emulator seed and the `-prod` emulator ids;
   - server clock port;
   - worker hooks (pause, kill after N, between page read and transaction, retries on or off);
   - two-zone runners;
   - fixtures and signed-in accounts.
2. **Nobody but the treasurer moves money, and never from a browser:** K4, K5, K9–K13, K1, K3, K6–K8, J24, then the go-live guard L1, L2, L5–L10.
3. **Never billed twice:**
   - E4–E8;
   - F2–F6, F9, F10, F12, G3, M2;
   - I5, I21, I22, H23;
   - J14, J27, J28, J41;
   - D17.
4. **Start rules:** A11–A13, B10, B13–B15, B17, C2, C5, C9, E10, E11, I25, I30, S7, A3, B6.
5. **Run outcomes and integrity:** B2, B7, B8, C18, D3–D13, D15, G1, I12, then N4, S3, S5, S6, S4.
6. **Unit domain (Dev, with the feature):** `dates`, `billingStart`, `billingLease`, `billingEligibility`, `billingReminder`, `money`, `openingBalances`, `billingCopy`, card, preview, controller.
7. **Late additions and opening balances (API):** the rest of the I-block and J-block.
8. **Notifications and the reminder:** H-block API, C16, P5, P11, H17.
9. **Back-fill and audit:** S1, S2, S8–S10; I6, I10, J25, M1, M3, M4.
10. **Journey and UI wiring:** N2, A2, B1, B12, F1, the A6/D1/P7/Q8 flow, D10, P3, E2, I26, J1, J32, K2, P1, P2, P9, P10, B5, P6, P12–P14, P8.
11. **Usability and staging:** Q-block, the `mobile` project, I2 and D14 on staging.
12. **Manual:** F8 on staging, X1–X3; R3 at the release gate.

### Implementation status

2026-12-07: **nothing automated.** No application code exists, and development is on hold until the owner closes the client deal. Every row is **Planned**, **Blocked** on the decision it names, or Planned with an NG part held. No test, fixture or `.env.example` entry has been written for TC-08.

### Findings for QA

These are QE's reading of v1.1, for QA to accept or reject. QE changed no case beyond its Layer field.

1. **I3 and J15 each hold a screen half.** "Cancel creates nothing" sits beside the confirm text, which is at Unit. QE runs the Cancel button as a third dismissal inside P12's test (I3) and P14's test (J15), which already assert that nothing is created. Please split them, as you split A5/A13, so each half has its own id.
2. **Copy halves at Unit.** These are copy, so they're at Unit:
   - B3, B16 (deactivated sentence);
   - C13 (overdue warning);
   - I13, I23, I28 (plural lines);
   - I3, I7, J15 (confirms);
   - D2 (done line).

   Their screens are wired by B1, Q11, I2, Q13, I26, F1, the A6/D1/P7/Q8 flow and P12–P14.
3. **Refusal messages at Unit, one wired at UI.** B9, E3 and E9 are the controller mapping a server refusal to its message and reload. The server halves are B10, E11 and E7 at API. B12 is kept as the one browser case of a refusal shown and the preview reloaded. B13's screen half (622 bills, "3 deactivated households are not billed.") is the same mechanism, so B13 is API: the refusal after a real deactivation.
4. **Split responsibilities:**
   - E1's server half ("exactly 623 bills, one run record") is E4; E1 at Unit proves the button guard;
   - J14's "Loading…" half is Q6; J14 at API proves one load under a double call.
5. **A10 (board read-only, Security) is at Unit** as the card state for the board role. K6 proves the server refuses the board, and P9/P10 show the read-only card in a browser.
6. **Same-layer duplicates, each run as one test that reports every id:**
   - F7 + F11 (one lease function, Unit);
   - A6 + D1 + P7 + Q8 (one progress flow, UI);
   - H23 + I5 + I22's repeat presses (API);
   - E4 + E5;
   - D12 + D13;
   - F2–F5 + M2.

   B2 and S5 stay separate, as you decided (S5 is the sweep).
7. **Statement and directory display cases belong to other plans' rules:**
   - C15, J9, N3, N5 and N6 are REQ-009 status and ledger maths: TC-09's modules;
   - N1 is REQ-003's "—" rule (TC-03-K3).

   QE placed them at Unit in those modules and proposes that TC-09 and TC-03 own them. The TC-08 rows then become cross-references.
8. **H17 (unread badge) is TC-11's behaviour.** QE placed it at API: U-CARLO's unread notification documents go up by exactly 1. It stays `exclusive`. Propose that TC-11 owns the badge.
9. **P5 and P11 (notification opens a page)** are at API: the stored link target. Opening the page and marking the notification read is TC-11's.
10. **R3 is not a test.** It asks whether REQ-046 ships with or before REQ-008. QE made it Manual, Blocked on REQ-046, as a release-gate check. Consider moving it to the S2 release checklist.
11. **The plan still reads "not yet QE-triaged"** in its Status row (line 14) and in the change log's **Layers** paragraph. It has no "who fills in Layer" paragraph like TC-04's line 313. QE didn't edit QA's text, so please update those lines and add a pointer to this section.
12. **C7 leap years:** QE asks Dev to add February 2100 (not a leap year) as a mutation-guard input to the same test. The case is unchanged.

### For Sol Arch (and Dev)

- **44 cases wait on SA-001 r4** (Flow 4, §8.3) and L-008:
  - the callables;
  - lease and heartbeat;
  - `billedThrough`;
  - `config/billing`;
  - the opening-credit kind;
  - notification ids;
  - `startedAt` and the stale count;
  - the G-2 and G-18 confirmations.

  The P1s with most at stake are B7, D3, E4, F4, F5, F9, I22 and K5.
- **Plain functions the Unit layer depends on.** If any of these lives inside a function handler or screen code, its cases move up a layer. That would be a design finding against TD-004/TD-005, not a reason to test higher:
  - `checkStartRun`, shared by the card and `startBillingRun`;
  - `isLeaseExpired`, shared by the card, `continueBillingRun` and the reminder, with one 5-minute constant;
  - `shouldBill`, called inside the transaction;
  - `decideReminder` and `REMINDER_SCHEDULE`;
  - `checkOpeningFile`;
  - `billingCardState`;
  - `billingPreview`;
  - the controller behind a callables port;
  - `billingCopy`, shared so the worker's notification text and the screen's text can't drift.

  At risk: 26 Unit cases sit in the card, preview and controller alone.
- **An injectable server clock in functions** (TD-005). C2, C5, C9, C16, the H-block, I29 and J23 seed time through it. Without it, these become tests that wait for real time or can't run at all.
- **Emulator-only worker hooks:**
  - pause after page N;
  - kill after N households;
  - pause between the page read and one household's transaction (D17);
  - kill between the `monthlyTotals` set and `completed` (F12);
  - kill `commitOpeningBalances` after N (J41);
  - task-queue retries on or off (F1 vs F10).

  The hooks must refuse to load outside the emulator.
- **Composite index `households (active, billedThrough)`** goes in `firestore.indexes.json`. Only staging proves it, so I2 runs there.
- **Scheduler time zone:** H13 proves the exported config at Unit. Whether Cloud Scheduler fires at 01:00 UTC can only be seen on staging. QE adds no automated case for it. If you want one, name it and QE will add a staging check.
- **Alerting (F8)** is manual on staging until an alerting policy exists to test.
- **Shape:** Unit 28%, API 57%, UI 14%. The UI target is met. Unit is low because REQ-008 is mostly server transactions. For TD-004's register, QE sees no case that should move down beyond the 74 already placed at Unit.
- **Still open from TC-04:** the test-folder layout (`tests/rules/` and `tests/e2e/` in SA-001 vs `tests/specs/…` in the triages).

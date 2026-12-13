# TC-46: Adjust or cancel a bill (v1.2)

| | |
|---|---|
| Enhancement / fix | Enhancement: new feature. Treasurer corrects or cancels one household's bill as a dated correction line (never an edit), with a reason and a staff-only note; corrects every dues bill of a completed period in one bulk run with preview, progress, stopped, resume and left-out lots; late bills pick up completed bulk corrections; homeowners and every board member are told; a bill brought to ₱0.00 reads "Cancelled". **v1.1 added** the two reviews' fixes (see Peer review). **v1.2 (R1 re-alignment, 2026-12-13)** re-aligns every "pending NG-n" case to REQ-046 r3.1 and REQ-008 r7.1 and the REQ follow-ups now on `main`, closes the gap list, and adds the r3/r3.1 scenarios not yet covered (see "Re-alignment (2026-12-13)") |
| Source | [REQ-046 Adjust or cancel a bill](../requirements/REQ-046-adjust-or-cancel-a-bill.md), **r3.1, approved** by the owner 2026-12-13 ("Approve, D13 = (a) (Recommended)"): decisions 1 to 12 unchanged from r2 (approved 2026-12-07, "Approve all as shown": 2 (a) raise and lower, ₱100,000.00 limit, no limit on cancel; 4 (a) board sees log, billing card and notifications, not statements; 6 (a) own household refused; 7 (a) board notified; 8 (a) "Cancelled"; 9 (a) late bills apply completed bulk corrections; 10 (a) dues bills of completed periods only; 11 (a) opening-balance corrections don't move month totals; 12 (a) R1 writes `oldestUnpaidDue`, not `totals/receivables`), plus **decision 13 (a)**: no board notification for a late bill's correction. **58 Gherkin scenarios** (39 from r2, one changed and 19 new in r3/r3.1), Data changes with the seven ordered checks, the outcome table, Copy of record, Sol Arch reviews (r2 approved 2026-11-29; r3 "supports, no must-fix", applied as r3.1). Gap answers: [GAP-ANSWERS-TC-46](GAP-ANSWERS-TC-46.md) |
| Version | **v1.2** (file name unchanged). v1 was commit `33dca1f`; v1.1 approved 2026-12-13 |
| Depends on / precedent | [REQ-008](../requirements/REQ-008-monthly-billing-run.md) **r7.1 (now r8)** (bills, `kind`, `adjustedCentavos` 0 on create, `adjustmentCount` not written on create, billing worker lease and page loop shared with the bulk worker, `billHousehold` late bills applying completed runs with `seenLastRunNo`, the run finish **merges** `monthlyTotals/{period}.billedCentavos`, one peso parser core), [REQ-009](../requirements/REQ-009-statement-of-account.md) **r7** (statement, ledger `amount + adjusted`, credit oldest first, "Cancelled" for any ₱0.00 bill, "{status} · {amount} left", staff note line, PDF correction lines: decisions 6 to 11), [REQ-006](../requirements/REQ-006-activity-log.md) **r6** (`bill.adjusted`, `billing.bulkAdjusted` in the allow-list with target type `bill`, `billing.lateBill` payload `appliedRunIds` / `skippedRunIds` and its "left out" display line), [REQ-011](../requirements/REQ-011-in-app-notifications.md) **r7** (homeowner "Bill corrected" with the opening-balance wording, never for a late bill; board single and bulk notices opening `activityLog` with type `billing`), [REQ-012](../requirements/REQ-012-approve-or-reject-a-payment.md) **r9** and [REQ-014](../requirements/REQ-014-void-an-approved-payment.md) **r10** (repeat-before-stale check order; own-household refusal; board notified of every void; both now write `oldestUnpaidDue`), [REQ-015](../requirements/REQ-015-homeowner-dashboard.md) **r6** (`openBills`, overdue alert, "A cancelled overdue bill clears the alert"), [REQ-007](../requirements/REQ-007-dues-and-payment-settings.md) (`parsePesoToCentavos()` shared core), REQ-018 (R2: `oldestUnpaidDue` reader, `totals/receivables`), REQ-022 / REQ-023 / REQ-024 (R2, paused: field-only `monthlyTotals` writers, collections, `closeMonth`), [REQ-002](../requirements/REQ-002-roles-and-permissions.md) (`staff/{uid}`, board read-only) |
| Sibling test documents | [TC-08](TC-08-monthly-billing-run-v1.md) (B8, S3, R3, D/E/F worker blocks, I-block late bills, "REQ-046 plug-in points"), [TC-09](TC-09-statement-of-account-v1.md) v1.2 (owns how the statement renders correction data: C5–C14, F10, F18, H14, H17, I4, I10–I13, J12, N6, the mismatch report, register rows 2, 2a, 2b; see "Cross-plan ownership" below), [TC-06](TC-06-activity-log-v1.md) (A24, A33 seeded sentences), [TC-11](TC-11-in-app-notifications-v1.md) (catalogue delivery), [TC-12](TC-12-approve-or-reject-a-payment-v1.md) (allocation), [TC-14](TC-14-void-an-approved-payment-v1.md) (HH-J fixture, concurrent `openBills` writers), [TC-15](TC-15-homeowner-dashboard-v1.md) (overdue alert). Where a sibling owns a behaviour, the case here says "cross-reference" and checks only the correction side |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (**Open**: no viewport meta; the correction dialog and the bulk flow must fit 375 px, Q11, Q24). No other defect exists; no code yet |
| Lessons applied | LEARNINGS **L-004** (role checked against `staff/{uid}` and `members/...`; stale-token cases F6, F21, F25, L14), **L-006** (mock-up reuse: statement and billing card are ported in REQ-008/009; only the dialog, preview and result are new), **L-008** (corrections dated in the month made; closed months never change: G-block, G17, M8), **L-009** (overdue and "stopped" worked out when read, never stored: B10, K12, N5), **L-013** (`totals/receivables` owned by REQ-018, not written here: N6). **REQ-012 / REQ-014 repeat-and-stale lesson** (a retry after a lost reply must hit the repeat check before the stale and closed-month checks, **on the cancel path too**: E3 to E7, E22 to E27, status enumeration Table 2) |
| App version | **Anticipated.** No application code exists; development is on hold. Approved UX: screens 46A, 46A2–46A6, 46B, 46B2, 46B3, 46C, 46D, 46D2–46D4 of [req-005-011-mockup.html](../mockups/req-005-011-mockup.html) (REQ-046 tab). **46C2 and 46E are the rejected alternatives** (decision 8 (b), 9 (b)) and are **not** planned. Where the mock-up answers a detail the REQ doesn't (note `maxlength="300"` with no counter; overflow button "More actions for {period}"; a "Reload" button on the stale alert), the case cites the mock-up |
| Source files / functions touched (anticipated) | Callables `adjustBill({adjustmentId, billId, amountCentavos \| cancel, reasonCode, note, seenAdjustmentCount})`, `startBulkAdjustment({startRequestId, period, amountCentavos, reasonCode, note, expectedBillCount, expectedAdjustedSumCentavos})`, `continueBulkAdjustment`; the bulk task-queue worker (lease and page loop **shared** with REQ-008's billing worker); REQ-008's `billHousehold` (applies completed bulk corrections in `runNo` order, leaves out a run that would go below ₱0.00, refuses while one runs or when `lastRunNo` ≠ the confirm's `seenLastRunNo`) and its run finish (field-merge `monthlyTotals` write); **one write helper `applyCorrectionInTx()`** used by `adjustBill`, the bulk worker and `billHousehold` (returns the month-total increment for its caller); `shared/domain/corrections.js` (`parseCorrectionInput` as a thin wrapper over `shared/domain/money.js` `parsePesoToCentavos()`, `validateNote`, `dueAfter`, `largestReduction`, `bulkPreview`, `lateBillCorrections`); `shared/domain/ledger.js` `summariseOpenBills()` (also returns `oldestUnpaidDue`); `shared/domain/dates.js` (`monthMade` in Asia/Manila); collections `billAdjustments`, `billAdjustmentNotes` (always written, with `cancel`), `billAdjustmentRuns` (no note; `startRequestId`), `billAdjustmentPeriods`, **`billAdjustmentRunNotes`**, `bills` (`adjustedCentavos`, new `adjustmentCount`), `households` (`billedCentavos`, `balanceCentavos`, `openBills`, `oldestUnpaidDue`), `monthlyTotals/{m}.adjustedCentavos`, `notifications`, `auditLog` (`bill.adjusted`, `billing.bulkAdjusted`, `billing.lateBill` payload); rules and three indexes; nightly reconciliation (two new checks, plus "every line has a note document"); bulk heartbeat alert; staff statement (REQ-009), Monthly billing card and late-bill confirm (REQ-008), homeowner Dues & Payments, board Activity log |
| Architecture | SA-001 r6 Final does **not** yet carry the five new collections (with `billAdjustmentRunNotes`, NG-10), `adjustmentCount`, `adjustBill` / bulk functions, `applyCorrectionInTx()` or `oldestUnpaidDue` (Sol Arch follow-ups 1 to 3 in REQ-046; SA-001 r7 draft, R1-REQ-REVISIONS-SOL-ARCH-REVIEW item 14). Cases asserting those carry **Provisional — SA-001 follow-up** |
| Environment | **Firebase Emulator Suite (Auth, Firestore, Functions with task queues) or `hoa-portal-staging` only. Never production.** Controllable server clock; two sessions at once; admin SDK reads; fault injection in a test build; a 623-household seed for scale cases. Both brands |
| Author / date | QA, 2026-12-07 (v1); QA, 2026-12-07 (v1.1, review fixes); QA, 2026-12-13 (v1.2, R1 re-alignment) |
| Status | **v1.2 approved by the owner, 2026-12-13 ("Approve, send gaps"), R1 re-alignment.** Ready for QE triage of the new and rewritten cases (Layer `TBD — QE`); the new BA gaps are sent to the BA and are not decided by this approval All 19 gaps NG-1 to NG-19 are answered in REQ-046 r3.1 / REQ-008 r7.1; no case is pending a gap any more. One new gap for the BA (NG-20, the same finding as TC-09 NG-8) is listed at the end; it blocks no case. After the review fixes (2026-12-13): 329 live cases (172 P1), 4 Blocked (G8, K17 on REQ-024 `closeMonth`; N10, N13 on R2). Not QE-triaged; every case is `TBD — QE`. History: v1.1 approved by the owner, 2026-12-13 ("Yes, approve and send"), 305 live cases (156 P1) |

**Tags used on cases**

- **TZ-2** (owner standard, 2026-11-30): date-dependent. "Today" is passed in as a fixed server-clock instant, **never the real date**. Run with the server process in **UTC and Asia/Manila**, and the browser / runner in **Asia/Manila and America/Los_Angeles**. The expected Manila result is the same in every combination.
- **Plain function**: the rule lives (or must live) in a pure helper with inputs in and a result out (no DOM, database or clock read); "today" or the server instant is an argument. If the build puts it in screen code, that is a finding (owner standard), not a reason to test higher. Lowest-layer suggestions are in "Layer hints for QE", not in the cases.
- **Provisional — SA-001 follow-up**: asserts a REQ-046 design detail not yet in SA-001.
- **Blocked — R2**: needs a screen from REQ-018, REQ-020, REQ-023, REQ-024, REQ-034 or REQ-039. **Blocked — REQ-024**: needs `closeMonth`.
- **Pending NG-n** (v1.1, **retired in v1.2**): every NG-1 to NG-19 is answered in REQ-046 r3.1 / REQ-008 r7.1, so no case carries this tag any more. A case that held one now names the answer as **(v1.2: NG-n answered)**.
- **(v1.2: …)**: the case is new in v1.2, or its expected result changed in the re-alignment, with the source (NG-n answer, Sol Arch SR3-n, or a REQ revision).
- **Staging note**: controllable clock, task-queue control (pause, kill or duplicate a worker task), dropped reply (response discarded after the server commits), fault injection, two sessions, admin SDK, 623-household seed, data in an old or inconsistent shape.
- **Lane: exclusive — asserts {figure}**: the case asserts an app-wide figure (a month total, "no other notification"); run it alone.
- **Control**: a negative control. A test build with the named mutation must make the case fail (owner's mutation standard; see "Mutation targets").
- **(v1.1: …)**: the case is new in v1.1, or its expected result changed, with the review finding id.

**The "Refused" contract (RC, v1.1, QR-6).** A case that says **Refused (RC)** asserts all of these:
1. The callable returns an error. The code is named where the REQ or Sol Arch names one (`permission-denied`, `invalid-argument`, `failed-precondition`, `already-exists`, and the reason `nothingToCancel`, v1.2); otherwise any error code is accepted.
2. No `billAdjustments` or `billAdjustmentNotes` document exists with the request's id (for `already-exists`: the existing documents are unchanged, compared before and after).
3. The bill's `adjustedCentavos` and `adjustmentCount`, the household's `billedCentavos`, `balanceCentavos`, `openBills` and `oldestUnpaidDue`, and the `monthlyTotals/{month}` document are unchanged (compared before and after, by admin SDK).
4. No notification and no `auditLog` entry refers to the request's id.

**RC-B** (bulk calls) adds: no new `billAdjustmentRuns` document, no `billAdjustmentRunNotes` document, `billAdjustmentPeriods/{period}` unchanged (`lastRunNo` not raised), no board notification and no `billing.bulkAdjusted`. A screen case that shows a refusal asserts the copy only and cites the server case that owns RC.

**RC-L** (v1.2, a refused late bill: `billHousehold`) asserts: no `bills/{period}_{householdId}` document; no `adj_{period}_*_{householdId}` line or note document; the household's totals, `openBills`, `oldestUnpaidDue` and `billedThrough` unchanged; `monthlyTotals/{period}` and `monthlyTotals/{monthMade}` unchanged; no "statement is ready" notification and no `billing.lateBill` or `bill.adjusted` entry for the household.

**One behaviour per case.** A screen case asserts one screen outcome; a data case names no screen wording; a rule case calls the function or rules directly. v1.1 split every case that mixed them (QR-7). Where a behaviour is owned by a sibling plan, the case here is a cross-reference, not a repeat.

---

## Re-alignment (2026-12-13)

**Sources:** REQ-046 r3.1 (approved 2026-12-13, decision 13 (a)) and [GAP-ANSWERS-TC-46](GAP-ANSWERS-TC-46.md); REQ-008 r7.1 (r7 rules, now carried in r8); REQ-006 r6 (`billing.bulkAdjusted` target `bill`, `billing.lateBill` payload and display line); REQ-009 r7 decisions 6–11; REQ-011 r7 (board link `activityLog`, no notice for a late bill's correction); REQ-012 r9, REQ-014 r10, REQ-015 r6 (`oldestUnpaidDue`); R1-BLOCKED-CASES-PROPOSALS (no Q names a TC-46 case; Q14, Q21, Q24 touch none).

**Counts:** v1.1 305 live (156 P1, 5 Blocked, 47 pending NG-n) → **v1.2 333 live (174 P1, 6 Blocked, 0 pending)**. 47 rewritten and unblocked from pending, 30 new, 2 retired, 0 working default.

| What happened | Count | Case ids |
|---|---|---|
| **Rewritten, pending tag cleared** (the NG answer is now asserted) | 47 | A9, A10, B6, B15, B18, C11, C15, C21, C27, C28, D11, E8, E9, E10, E14, E20, E22, E24, E25, E26, E27, E28, F19, F26, G15, H14, J19, J21, J23, K1, K3, K10, K23, K32, L14, L18, M2, M8, M9, M10, M12, M15, P6, S1, Q8, R8, X4 |
| **Rewritten for a REQ revision** (no pending tag before) | 11 | B3 (conflict tag dropped), C10 (neither cancel nor amount), C22 (20-character cap), E3, J9 ("Pick a reason.", counter), K20, K24, M5 (RC-L), F1 (NG-20 wording), R3 (discard prompt), S2 (same id kept) |
| **New** | 30 | B20, B22, C29, C30, D12, E30, G18, G19, G20, J24, K35, L19, L20, L21, L22, L23, M16, M17, M18, M19, M20, M21, M22, P15, P16, Q26, Q27, Q28, Q29, Q30 |
| **Retired** (owned by TC-09 v1.2 now) | 2 | F18 (TC-09 C8, J12), N11 (TC-09 H14, H17) |
| **Blocked, still** | 6 (4 after the review fixes) | G8, G17, K17, M22 (REQ-024: nothing closes a month in R1), N10, N13 (R2 readers). After the review: G8, K17, N10, N13; G17 unblocked, M22 retired |
| **Working default (Q14 / Q21 / Q24)** | 0 | — |

Plan-level changes: header and Status; RC contract (`nothingToCancel`, RC-L for late bills); round-trip register rows 4, 6, 6a, 14–24 (rows 16b, 21a, 24 new; row 18 struck); Tables 1–3; acceptance (58 rows plus a REQ-008 r7 table); decision 13; regression lens; cross-plan ownership table (new); patterns; scenario list; plain functions; mutation targets; hinge table; layer hints; coverage summary; gap section (NG-1 to NG-19 closed, NG-20 new).

### Review fixes (2026-12-13)

Three reviews of the re-alignment (QA peer reviews A and B, Sol Arch's review) and the coordinator's fix plan, which decides the keeper of each duplicated scenario. **Counts after the fixes: 329 live (172 P1, 4 Blocked), 338 ids; 5 retired, 1 new.**

| Finding | What was done |
|---|---|
| PA-1 (must-fix) | N1, N2 retired: `summariseOpenBills()` cases belong to TC-15-L13 to L15. Register rows 11, 12, plain-function table, mutation row, acceptance and decision 12 rows point to TC-15 or to N3–N5 and P15 |
| PA-2 (must-fix) | B11 retired to TC-15-L12. Scenario 3 and the pattern row cite L12 |
| PB-1 (must-fix) | No change to H1, H2: the fix plan keeps the homeowner correction notice here (TC-11-C9 retires). Noted in the cross-plan table |
| PB-2 (must-fix) | M22 retired to TC-08-I33 (b). G17 unblocked as Planned on a seeded `closed` (it tests the bulk finish, which I33 doesn't). Hinge table and Table 3 row updated |
| PB-3 | M18 keeps only which runs are applied and left out, and no `bill.adjusted` for the left-out run; the log line and payload rules are TC-06-H11's |
| PB-4 | H14 kept as the owner of the board notice's stored link and type (TC-11-E16 retires); tag added |
| PB-5 | F1 rewritten to the write side only (no call, nothing written); the statement's refusal display is TC-09-I13's |
| PB-6 | R8 retired: the notification route is TC-11's one destinations case (TC-06-P8, P11 for the screen). Scenario 35 and NG-7 rows updated |
| PB-10 | TZ-2 (two zones, today passed in) added to the date-dependent new cases that lacked it: G18, G20, M9, M16. The other dated cases already carried it |
| SA-6 | G18 to G20 seed and assert `duesCentavos` instead of `collectedCentavos` |
| SA-8 | Register row 12 points to TC-14-P5 for the nightly check of `oldestUnpaidDue`; no case here (one job, one case) |
| SA-9 (b) | New F28: the mismatched pair (claim `treasurer`, `staff/{uid}` board) is refused by `adjustBill`, `startBulkAdjustment`, `continueBulkAdjustment`. `billHousehold` is TC-08's; the helper matrix (a) is TC-02's |
| SA-16 | Layer hints note Sol Arch's suggestions for F26, N3–N5, P15 (QE decides) |
| SA-20 | Mutation row now points to TC-15-L15 and keeps the "two different due dates" condition |

## Peer review (v1.1)

Two independent reviews of v1 (commit `33dca1f`), both dated **2026-12-07**, both read-only.

| Review | Reviewer | Verdict | Must-fix | Should-fix | Nit |
|---|---|---|---|---|---|
| QA peer review (QR-1 to QR-28) | Independent QA | Pass with fixes | 6 | 15 | 7 |
| Sol Arch review (SR-1 to SR-24, answers to NG-1 to NG-14, new NG-15) | Sol Arch | Strong; 6 must-fix | 6 | 10 | 8 |

**Outcome:** of 52 findings, **34 fixed in the plan**, **16 fixed in the plan and also moved to a gap** (the REQ must change; cases marked pending NG-n), **1 moved to a gap only** (QR-5), **1 not applied** (SR-24, which asks for no change). By review: **QA** 18 fixed · 9 fixed + gap · 1 gap only; **Sol Arch** 16 fixed · 7 fixed + gap · 1 not applied. "Moved to NG-n" means the cases are written against REQ-046 r2 and flagged pending NG-n. **(v1.2)** Every NG-n is now answered (REQ-046 r3.1, REQ-008 r7.1) and no case carries a pending tag; this table is kept as history.

**Must-fix check.** Every must-fix in both reviews is either fixed in the plan or carried as a **must-fix before build** gap with Sol Arch's proposed answer: QR-1 → E23–E27 + NG-16 · QR-2 → B18 + NG-3 · QR-3 → M8, M9, M15 + NG-1 · QR-4 → K23 + NG-10 · QR-5 → NG-12 · QR-6 → fixed (every case) · SR-1 → A9, A10, E28 + NG-17 · SR-2 → E24–E26 + NG-16 · SR-3 → K23, J21 + NG-10 · SR-4 → M8, M15 + NG-1 · SR-5 → G15 + NG-19 · SR-6 → fixed (K7, K28).

| Finding | Severity | Disposition |
|---|---|---|
| QR-1 Cancel path has no repeat protection | must-fix | **Fixed + moved to NG-16:** new E23 (double tap), E24 (lost reply), E25 (retry after another write), E26 (cancel then amount), E27 (ten parallel cancels); Table 2 rows; pending NG-16 |
| QR-2 NG-3 mis-stated; ₱0.00 cancel would write a ₱0.00 line | must-fix | **Fixed + moved to NG-3** (restated, must-fix before build): new B18 asserts what holds under every reading |
| QR-3 NG-1 blocks reconciliation | must-fix | **Fixed + moved to NG-1** (must-fix before build): M8, M9 rewritten, M15 added, pending NG-1; TC-08 G-18 precedent cited |
| QR-4 NG-10 privacy leak | must-fix | **Fixed + moved to NG-10** (must-fix before build): K23 rewritten as a rules case, F19 and J21 pending NG-10 |
| QR-5 NG-12 contradiction | must-fix | **Moved to NG-12** (must-fix before build per QR; Sol Arch proposes closing it). B6 unchanged |
| QR-6 89 cases without Expected; no Don't-assert | must-fix | **Fixed:** every case has an Expected and a Don't-assert line; the Refused contract (RC / RC-B) is defined once and cited |
| QR-7 Cases mix screen and server | should-fix | **Fixed:** B8→B8+B19, B9 server half dropped (C10/C26 own it), C6→C6+C25, C9→C9+C26, C11 screen only (C17 owns the server), C15→C15+C27, F22→F22+F27, J19→J19+J23, A5→A5+A17, K3→K3+K33, M2→M2+M14; F5 is screen only (F6 owns the server) |
| QR-8 NG-6 answered by the mock-up (`maxlength="300"`, no counter) | should-fix | **Fixed:** C15 cites the mock-up; NG-6 narrowed to code-point counting (SR-16) |
| QR-9 NG-5: mock-up pattern vs server pattern | should-fix | **Fixed + moved to NG-5** (should-fix before build): both patterns in NG-5; C21 pending NG-5 |
| QR-10 Copy after an unknown outcome; id lifetime | should-fix | **Fixed + moved to NG-15:** new E22 |
| QR-11 Progress count when the worker leaves out a counted bill | should-fix | **Fixed + moved to NG-18:** new K32; K10 pending NG-18 |
| QR-12 Bulk finish into a closed month | should-fix | **Fixed:** new G17 (Blocked — REQ-024) |
| QR-13 Where step 3 finds "made by the caller" | should-fix | **Fixed + moved to NG-17** (must-fix before build): A10, E9 made concrete, new E28 |
| QR-14 Bulk start retry after a lost reply | should-fix | **Fixed:** new L18 (copy pending NG-15) |
| QR-15 Removed staff reading notes with a live token | should-fix | **Fixed:** new F25 |
| QR-16 Dates on screen near midnight; TZ-2 on G13, G14 | should-fix | **Fixed:** new G16; TZ-2 added to G13, G14 |
| QR-17 SEED-623 contradicts HH-OB | should-fix | **Fixed:** fixtures split (SEED-623 first period October; HH-OB in a December-first seed; SEED-5-OB for the kind filter); J14 synthetic |
| QR-18 Gap ratings | should-fix | **Fixed:** rating column in the gap list |
| QR-19 No 375 px bulk case | should-fix | **Fixed:** new Q24 |
| QR-20 Decisions not mapped to cases | should-fix | **Fixed:** "Owner decisions → cases" table |
| QR-21 Hedged expected results | should-fix | **Fixed:** A13 (order made, REQ-009 G-8), D7 (REQ-009 wording), G6 (stored `monthMade` only), K27 (write count dropped) |
| QR-22 Duplicate pairs | nit | **Fixed:** D8 retired (A5 owns `paidCentavos`), H12 retired (RC owns it), B4 screen only (A6 owns `amountCentavos`), G1 owns January and G2 owns December, C8 kept as the Gherkin example at P2 |
| QR-23 Register rows missing | nit | **Fixed:** rows 1a, 1b, 16a, 18a, 6a |
| QR-24 TZ-2 count | nit | **Fixed:** recounted in the coverage summary |
| QR-25 "Reload" button in 46D2 | nit | **Fixed + moved to NG-11:** E14 asserts the reload control; its label is in NG-11 |
| QR-26 Overflow accessible name | nit | **Fixed:** new Q25 |
| QR-27 K18 copy; G2 lane | nit | **Fixed** |
| QR-28 Too many P1 | nit | **Fixed:** re-ranked to P2: A12, B4, C8, C13, E10, J13, K21, L3 (the coverage summary shows the new P1 count) |
| SR-1 The note document is the only record of the author | must-fix | **Fixed + moved to NG-17** (must-fix before build): A9, A10, K3, M2 assert a note document per line (pending NG-17); new E28 |
| SR-2 A cancel retry can't match its own saved line | must-fix | **Fixed + moved to NG-16** (must-fix before build): E24, E25, E26 |
| SR-3 Bulk note readable by the board | must-fix | **Fixed + moved to NG-10:** K23 rules case; J21 pending NG-10 |
| SR-4 Late-bill line breaks the month check | must-fix | **Fixed + moved to NG-1:** M8, M9, new M15 |
| SR-5 A month total can be wiped by the billing run's finish | must-fix | **Fixed + moved to NG-19** (REQ-008 revision): new G15 with a control |
| SR-6 The finish could run twice; board notifications outside K7 | must-fix | **Fixed:** K7 has five items; new K28 with a control |
| SR-7 Lowest layer per case | should-fix | **Fixed** as the "Layer hints for QE" section. Layer stays TBD in every case. C8 is kept as the Gherkin example (QR-22), and B9's server half is dropped |
| SR-8 Mutation targets | should-fix | **Fixed:** "Mutation targets" section |
| SR-9 E16's control proves nothing | should-fix | **Fixed:** E16 (stale, −500 each) and new E29 (isolation), each with its own control |
| SR-10 M12 third outcome; progress past n | should-fix | **Fixed:** M12 rewritten; the progress point moved to NG-18 |
| SR-11 Per-household worker atomicity | should-fix | **Fixed:** new K29 |
| SR-12 Worker idempotency (duplicate task, `skipped[]`) | should-fix | **Fixed:** new K30 asserts the invariants only; Sol Arch's design answer (read the run document in each household transaction) is noted in K30's Don't-assert line, not asserted |
| SR-13 Late bill pressed twice after bulk runs | should-fix | **Fixed:** new M13; M4 asserts `adjustmentCount` 2 |
| SR-14 Read-side rules matrix | should-fix | **Fixed:** new F26 (get and list, incl. list without filter) |
| SR-15 "Nothing was changed" after an unknown outcome | should-fix | **Fixed + moved to NG-15:** E22 |
| SR-16 Note length in code points vs UTF-16 | should-fix | **Fixed + moved to NG-6:** new C28 |
| SR-17 C21 should test the parser | nit | **Fixed:** C21 reframed |
| SR-18 Server type guards | nit | **Fixed:** C10 list extended |
| SR-19 `oldestUnpaidDue` type | nit | **Fixed:** N1–N3 (Provisional) |
| SR-20 No stored date-dependent answer | nit | **Fixed:** N5 |
| SR-21 Back-compat on the bulk path | nit | **Fixed:** new K31 |
| SR-22 Observability | nit | **Fixed:** new P13, P14 |
| SR-23 Missing bill: decided at step 1 or 4 | nit | **Fixed:** Table 2 note; F23 asserts RC only |
| SR-24 NG-12 wording | nit | **Not applied:** asks for no change. NG-12 stays open for the BA to record Sol Arch's answer |

**Cross-plan follow-up:** ~~TC-09's period-status table and TC-09-C7 say **"Paid"** for a bill whose due is ₱0.00.~~ **Closed in v1.2:** REQ-009 r7 decision 6 makes any ₱0.00 bill "Cancelled", and TC-09 v1.2 C7 now says "Cancelled". The two plans agree.

---

## Roles and what crosses between them

| Role | In this feature |
|---|---|
| **Treasurer** (`treasurer`, S-TREAS ZZ Carmela Cruz, linked to HH-T) | Corrects or cancels one bill from a household's statement (`#/homeowners/{id}/statement`); never on HH-T, where the refusal copy replaces the controls (decision 6). Starts and continues bulk runs on Collections → Monthly billing; HH-T **is** included in a bulk run. Sees the note line, toasts and every refusal |
| **Second treasurer** (S-TREAS-2 ZZ Noel Santos, no household) | Corrects HH-T; the concurrent partner for stale, race and Continue cases |
| **Admin office** (`admin`, S-ADMIN ZZ Paolo Aquino) | Sees corrections and notes read-only on statements with "Only the treasurer can correct bills."; no controls; functions refuse. No Collections in R1 |
| **Board** (`board`, S-BOARD ZZ Rosa Villanueva, S-BOARD-2 ZZ Ben Ramos) | Sees corrections in the Activity log, past bulk runs on the billing card (read-only, result and reason, never the note) and one notification per single correction and per bulk run, which opens the Activity log filtered to Billing (v1.2, NG-7). **No** notification for a late bill's correction (decision 13 (a)). Never statements, lines, notes or run notes (decision 4, NG-10). Functions refuse |
| **Homeowner** (linked member of the corrected household) | Gets "Your {period} bill was corrected: {signed amount}." (opening balance: "Your Balance before {month} was corrected: {signed amount}."), never for a late bill's correction, whose "statement is ready" notice states the corrected due (v1.2, NG-1); sees "Corrected: {signed amount} ({reason})", "{status} · {amount} left" and "Cancelled" on Dues & Payments. Never the note. No controls |
| **Guard**, signed-in stranger | No access to anything here |
| **System** | Bulk worker (task queue); `billHousehold` (late bills, through `applyCorrectionInTx()`); nightly reconciliation |

### Test fixtures (invented; QE maps them to `.env`)

"Today" is the seeded server clock **Dec 8, 2026 10:00 Asia/Manila (02:00 UTC)** unless a case says otherwise. Names are invented and carry the "ZZ" prefix; lots are fictional. **(v1.1, QR-17)** Fixtures come from three seeds whose first billed periods don't conflict: **SEED-DEC** (single-bill fixtures; first billed period December 2026, so opening balances read "Balance before December 2026"), **SEED-623** and **SEED-5** (bulk; first billed period October 2026, so opening balances read "Balance before October 2026" and carry period 2026-09), and **SEED-5-OB** (inconsistent shape on purpose, for the worker's `kind` filter).

| Fixture | Seed | Lot | Members | Starting state |
|---|---|---|---|---|
| **HH-A** "ZZ Test Household A" | SEED-DEC | Blk 5 Lot 1 | U-CARLO, U-CARLA | December 2026 ₱1,800.00 due Dec 31, 2026; nothing paid; no corrections; balance ₱1,800.00 |
| **HH-A1** (variant) | SEED-DEC | Blk 5 Lot 1 | as HH-A | December already corrected −₱1,000.00 (₱800.00 due) |
| **HH-A2** (variant) | SEED-DEC | Blk 5 Lot 1 | as HH-A | December fully paid by an approved ₱1,800.00 payment; balance ₱0.00 |
| **HH-A3** (variant) | SEED-DEC | Blk 5 Lot 1 | as HH-A | December cancelled (−₱1,800.00, "Billed in error") |
| **HH-O** "ZZ Test Household O" | SEED-DEC + November billed early (late-joining HOA data, admin SDK) | Blk 4 Lot 6 | U-OSCAR | Owes only November 2026 ₱1,800.00 due Nov 30, 2026, nothing paid (Overdue on Dec 8) |
| **HH-O2** (variant) | as HH-O | Blk 4 Lot 6 | U-OSCAR | November and December 2026 both open, ₱1,800.00 each |
| **HH-OB** "ZZ Test Household OB" | SEED-DEC | Blk 3 Lot 9 | U-OLGA | "Balance before December 2026" ₱108,000.00 (`kind: opening`, period 2026-11) plus December 2026 dues ₱1,800.00 |
| **HH-OB9** (variant) | SEED-DEC | Blk 3 Lot 9 | U-OLGA | Opening balance ₱9,000.00 |
| **HH-OC** "ZZ Test Household OC" | SEED-DEC | Blk 6 Lot 2 | U-OCTAVIO | `openingCredit` ₱1,200.00 record plus December dues |
| **HH-P** "ZZ Test Household P" | SEED-DEC | Blk 7 Lot 5 | U-PILAR | December ₱1,800.00, ₱1,000.00 approved (Partly paid · ₱800.00 left); a ₱500.00 payment pending |
| **HH-T** "ZZ Test Household T" | all seeds | Blk 2 Lot 7 | S-TREAS, U-TINA | December 2026 bill (₱1,800.00 in SEED-DEC, ₱2,000.00 in SEED-623). The treasurer's own household |
| **HH-L** "ZZ Test Household L" | SEED-623 / SEED-5 | Blk 8 Lot 2 | U-LITO | Added after the December run; listed under late additions |
| **HH-D** "ZZ Test Household D" | SEED-DEC and SEED-623 | Blk 9 Lot 4 | nobody | December billed, then deactivated (REQ-003 r6) |
| **HH-LEG** "ZZ Test Household LEG" | SEED-DEC; one more in SEED-5 | Blk 9 Lot 8 | U-LENI | December bill seeded **without** `adjustmentCount` (old shape) |
| **HH-OB10** "ZZ Test Household OB10" | SEED-623 | Blk 3 Lot 10 | U-OMAR | "Balance before October 2026" ₱5,400.00 (period 2026-09) plus October, November, December dues |
| **HH-M** "ZZ Test Household M" | all seeds | Blk 1 Lot 3 | U-MARIA | Untouched control household |
| **SEED-623** | — | 623 active households incl. HH-T, HH-OB10, HH-D | — | First period October 2026. October and November runs completed at ₱1,800.00; December run completed Dec 1 at **₱2,000.00** (the wrong rate). Variant **SEED-623-X**: Blk 5 Lot 1's December bill already cancelled |
| **SEED-5** | — | 5 households incl. one HH-LEG | — | As SEED-623 at small scale, for logic cases where the count doesn't matter (counts in the expected result scale) |
| **SEED-5-OB** | — | SEED-5 plus one opening bill seeded with period **2026-12** | — | Inconsistent on purpose (admin SDK): proves the worker and preview filter `kind == 'dues'` even if an opening bill shares a dues period |

| Account | Who |
|---|---|
| S-TREAS | ZZ Carmela Cruz, treasurer, linked to HH-T |
| S-TREAS-2 | ZZ Noel Santos, treasurer, no household |
| S-TREAS-R | ZZ Rene Treasurer, treasurer whose role is removed during a case |
| S-ADMIN | ZZ Paolo Aquino, admin office |
| S-ADMIN-R | ZZ Removed Admin, admin office role removed during a case (v1.1, QR-15) |
| S-BOARD, S-BOARD-2 | ZZ Rosa Villanueva, ZZ Ben Ramos, board |
| S-BOARD-X | ZZ Former Board, board role removed before the case |
| S-GUARD | ZZ Gate Guard |
| U-CARLO, U-CARLA | homeowners, HH-A |
| U-FORMER | homeowner removed from HH-A before the case |
| U-TINA, U-MARIA | homeowners, HH-T and HH-M |
| U-STRANGER | signed in, no household, no role |

### Round-trip register

Treasurer corrects → line, note, bill, household, month total, notifications and log change → homeowner, staff, board, reconciliation read. One row per field or status value. **(v1.1)** marks rows added from QR-23 or changed by a gap.

| # | Field / status | Written where, by whom | Read back where, by whom | Cases |
|---|---|---|---|---|
| 1 | `billAdjustments.amountCentavos` (signed) | `adjustBill` (treasurer), bulk worker, `billHousehold` (late bill) | Statement line "Corrected: {signed amount} ({reason})" (homeowner, treasurer, admin office); homeowner and board notifications; activity log sentence; bulk finish sum; step 3 repeat match (non-cancel) | A2, A8, B2, H1, H6, H10, K6, E3 |
| 1a | `billAdjustments.householdId` (v1.1) | Same | Rules: which members may read the line (homeowner get and list filtered by own household) | F16, F17, F26 |
| 1b | `billAdjustments.kind` (`dues` / `opening`) (v1.1) | Same, copied from the bill | Month-total exclusion for openings (decision 11); "Balance before {month}" wording on lines and notifications; reconciliation P6 excludes openings | G10, B17, H4, P6 |
| 2 | `billAdjustments.reasonCode` | Same | Reason words on the statement line (homeowner, staff); board notification "({reason})". Audit entry carries the code | A2, H6, H11 |
| 3 | `billAdjustments.at` | Same (server time) | Line order (order made, REQ-009 G-8) and the line's date on the statement ("dated Jan 4, 2027"), shown in Manila | A13, G9, G16 |
| 4 | `billAdjustments.monthMade` (`YYYY-MM`, Manila, server-made) | `adjustBill`; bulk: fixed at run start; late bill: the Manila month of the `billHousehold` transaction, never the run's (v1.2, NG-1) | `monthlyTotals/{monthMade}` key (data); nightly reconciliation; REQ-023 collections (R2). **Deliberately not shown in R1** | G1, G4, G5, G6, K16, M8, M15, P6 |
| 5 | `billAdjustments.runId` (null for single) | Bulk worker, `billHousehold` | Finish sum query (`runId == X`); `createdCount` invariant (K30); reconciliation. **Deliberately not shown** | K6, K30, P7 |
| 6 | `billAdjustmentNotes.note` (`""` when none was typed), `by`, `byName` (written with **every** line, single, bulk and late: v1.2, NG-17; `by`/`byName` name the note's author: the caller for a single correction, the run's starter for bulk and late lines, SR3-7) | `adjustBill`, bulk worker, `billHousehold`, all through `applyCorrectionInTx()` | Staff note line "Note: {note} · {name}" (treasurer, admin office only; not shown when `note` is `""`; rendering owned by TC-09 I11, C12). `by`: step 3's "made by the caller" (NG-16, NG-17). Reconciliation: every line has a note document (P16). **Never** homeowner, board, notifications, audit, function logs | A3, A9, A10, A16, E9, E28, F7, F16, H7, H11, K3, K24, M2, P16 |
| 6a | `billAdjustmentNotes.cancel` (`true` for "Cancel this bill", `false` otherwise; always `false` on bulk and late notes) (v1.2, NG-16, SR3-7) | `adjustBill`, bulk worker, `billHousehold` | Step 3 repeat match for a cancel retry. **Deliberately not shown** | A9, B22, E24, E25, E26, K3, M2 |
| 7 | `bills.adjustedCentavos` | Same, same transaction as the line | Statement due amount and status (REQ-009 ledger); `adjustBill` below-zero check; reconciliation (lines sum to it) | A6, D1, P5 |
| 8 | `bills.adjustmentCount` (new; missing = 0) | Same, raised by 1 per line | `adjustBill` stale check (step 4) against the dialog's `seenAdjustmentCount` | E12, E13, P1, P2, K31 |
| 9 | `bills.amountCentavos` (never changes) | — (REQ-008 only) | Statement "billed ₱1,800.00" | A6 |
| 10 | `households.billedCentavos`, `balanceCentavos` (`paidCentavos` untouched) | `adjustBill`, bulk worker, `billHousehold` | Statement summary and balance; directory balance (REQ-003); dashboard balance tile (REQ-015) | A5, A17, N7, N8 |
| 11 | `households.openBills` | Same, via `summariseOpenBills()` | Dashboard overdue alert (REQ-015: TC-15-L12 after a cancel); statement overdue amount | N3–N5, P15; helper cases TC-15-L13 to L15 (v1.2 review: B11, N1, N2 retired) |
| 12 | `households.oldestUnpaidDue` (Manila `YYYY-MM-DD` or null) | Same, via `summariseOpenBills()` | **Deliberately not shown in R1** (decision 12); first read by REQ-018's delinquent list (R2), REQ-020, REQ-034. Data check here; the nightly reconciliation of this field is TC-14-P5's (one job, one case; SA-8) | N3, N10, P15; helper TC-15-L15 |
| 13 | `totals/receivables` | **Not written in R1** (decision 12) | — (REQ-018 owns it) | N6 |
| 14 | `monthlyTotals/{monthMade}.adjustedCentavos` (dues only; bulk once at finish; late bill in the late bill's transaction, v1.2 NG-1). Every writer changes only its own fields (v1.2, NG-19, SR3-1) | `adjustBill`; bulk finish transaction; `billHousehold` (one write with both increments when `period` = `monthMade`, SR3-5) | **Not shown on an R1 screen**; REQ-023/024/039 (R2); nightly reconciliation. Must survive the billing run's finish (NG-19) and every other writer | G1, G10, G15, G18, G19, G20, K6, K28, M8, M15, P6 |
| 15 | `billAdjustmentPeriods/{period}` `lastRunNo`, `runningRunNo` | `startBulkAdjustment`; cleared at finish | Start check ("already running"); `billHousehold` refusal while running; **`lastRunNo` against the late-bill confirm's `seenLastRunNo`** (v1.2, SR3-2); start repeat lookup of the latest run (SR3-3). **Deliberately not shown** | L1, L2, L21, M5, M19 |
| 16 | `billAdjustmentRuns` `status`, `createdCount`, bills in scope, `heartbeatAt`, `leaseUntil`, `cursor`, started by/at, finished at | Start, worker, continue | Billing card progress "{x} of {n}" (n = the larger of bills in scope and x, v1.2 NG-18), stopped line (derived from `heartbeatAt`), done line with the actual count (treasurer, board). `cursor`, `leaseUntil` **deliberately not shown** | K1, K2, K11, K26, K32, K35, L10 |
| 16a | Run record `monthMade` and amount per bill (v1.1) | `startBulkAdjustment` | Worker (each line's `monthMade` and amount); finish (which month's total); done line and board notification ("by {signed amount} each"); late-bill confirm and `lateBillCorrections()` (amount per run) | K2, K16, K20, J21, M17 |
| 16b | `billAdjustmentRuns.startRequestId` and starter (v1.2, SR3-3) | `startBulkAdjustment` (the browser makes the id when the preview opens; keeps it after an unknown outcome; a new one only after a success or a definite refusal) | Start's repeat check: same id **and** same starter returns the run and writes nothing. **Deliberately not shown** | L18, L20, L21, L22, L23 |
| 17 | `billAdjustmentRuns.skipped[]` (`{householdId, lot}`, unique, `arrayUnion`) | Worker | "{n} left out because it would go below ₱0.00: {lots}" under the done line | K8, K9, K30 |
| 18 | ~~Bulk run note in `billAdjustmentRuns`~~ (v1.2, NG-10: the run record holds **no** note) | — | — | J21, K23 |
| 18a | `billAdjustmentRunNotes/{period}_{runNo}`: `note` (`""` if none), `by`, `byName` (v1.2, NG-10) | `startBulkAdjustment`, in the run's start transaction | Worker and `billHousehold` copy it into each line's note document (rows 6, 6a); treasurer and admin office may read it; board, homeowner and guard refused | J24, K23, K24, M2 |
| 19 | Homeowner notification "Your {period} bill was corrected: {signed amount}." (opening: "Your Balance before {month} was corrected: {signed amount}.") id `{eventCode}_{adjustmentId}_{uid}` | `adjustBill`, bulk worker. **Not** `billHousehold` (v1.2, NG-1) | Each linked person's bell; opens Dues & Payments (`dues`) | H1–H5, K18, M9, R7 |
| 20 | Board notification (single and bulk), bulk id `{eventCode}_{runId}_{uid}`, `link: 'activityLog'` with type `billing` (v1.2, NG-7, REQ-011 r7). None for a late bill's correction (decision 13 (a)) | `adjustBill`; bulk finish | Each board member's bell; opens the Activity log filtered to Billing, never a statement | H6, H8, H14, K7, K20, K28, M9; the route on tap: TC-11 (R8 retired in the review, PB-6) |
| 21 | `auditLog` `bill.adjusted` (per line, incl. late lines with actor = the treasurer who billed late and the `runId`), `billing.bulkAdjusted` (per run) | Functions | Activity log (treasurer, board, admin office) | H10, K22, M9, P12 |
| 21a | `billing.lateBill` payload `appliedRunIds`, `skippedRunIds` (ids only, never the note) (v1.2, NG-2, SR3-8) | `billHousehold` | Activity log line "… billed {lot} for {period} · {n} correction(s) left out (would go below ₱0.00)" (treasurer, board, admin office; sentence owned by TC-06) | M18 |
| 22 | Status "Cancelled" (derived: due ₱0.00, paid or not, v1.2 NG-4, REQ-009 r7 decision 6) | Nobody (derived by the ledger) | Homeowner and staff statement, statement PDF (rule owned by TC-09 C7, C11) | B2, B3, B14, D12 |
| 23 | Status "{status} · {amount} left" on a corrected period (derived) | Nobody | Homeowner and staff statement | A4, A14, A15 |
| 24 | Late-bill "statement is ready" notice amount = the due after the corrections applied (v1.2, NG-1, REQ-008 r7 item 7) | `billHousehold` | Each linked person of the late household, once | M16 |

No read-back cell is empty: rows 4, 5, 6a, 12, 14, 15, 16b are deliberately not shown in R1 and are proven by data checks. Row 18 is struck: the run record no longer holds a note (NG-10).

### Status enumerations

**Table 1: bill state × single-bill action** (REQ-009 statuses plus "Cancelled"; "past due" means today in Manila is after the due date)

| Bill state ↓ | "Correct this bill" / "Cancel this bill" shown (treasurer, not own household) | `adjustBill` lower | `adjustBill` raise | Cancel | Status after a lower to > ₱0.00 | Cases |
|---|---|---|---|---|---|---|
| Unpaid, not yet due | Both | Saved | Saved | Saved → "Cancelled" | "Unpaid · {x} left" | A1–A8, B2 |
| Overdue (nothing paid) | Both | Saved | Saved | Saved → "Cancelled", no longer overdue | "Overdue · {x} left" | A14, B10 |
| Partly paid | Both | Saved | Saved | Saved → "Cancelled"; paid part becomes credit (v1.2, NG-4) | "Partly paid · {x} left" | A15, D12 |
| Paid | Both | Saved → credit | Saved → "Partly paid · {x} left" | Saved → "Cancelled", "₱1,800.00 credit" (v1.2, NG-4) | "Paid" | D6, D9, D11, D12 |
| Cancelled (₱0.00 due, paid or not) | "Correct this bill" only; **"Cancel this bill" not offered** (v1.2, NG-3) | Refused below zero (largest ₱0.00) | Saved (undo of a cancel) | Refused at step 6, `nothingToCancel`: no ₱0.00 line, notification or log entry (v1.2, NG-3) | — | D1, B16, B18, B20 |
| Corrected earlier, still due | Both | Saved down to ₱0.00 | Saved | Saved: minus the current due | "{status} · {x} left" | A11, B5 |
| Opening balance (`kind: opening`) | Both, "Balance before {month}" wording | Saved; no month total | Saved; no month total | Saved, no limit | as dues | B7, G9, G10 |
| Opening credit (`openingCredit`) | Neither | Refused | Refused | Refused | — | F22, F27 |
| Own household (caller linked) | No dialog; refusal copy (whether the ⋯ menu is replaced or pressing it shows the copy: NG-20) | Refused | Refused | Refused | — | F1, F2 |
| Deactivated household | Both | Saved; nobody notified | Saved | Saved | as dues | F24 |
| Old shape (no `adjustmentCount`) | Both | Saved; count becomes 1 | Saved | Saved | as dues | P1, K31 |
| Late bill made after a bulk run | Both | Saved | Saved | Saved | as dues | M1 |
| Late bill with a completed run left out (would go below ₱0.00) (v1.2, NG-2) | Both | Saved | Saved | Saved | as dues | M10 |

**Table 2: `adjustBill` check order** (1 role and own household · 2 input · 3 repeat · 4 bill and stale · 5 closed month · 6 below zero · 7 write). One row per situation a request can meet. The bill (and the note document for step 3) is **read** before the steps run; the steps **decide** in the stated order (v1.1, SR-23). Cases assert the outcome, and for a missing bill only "Refused (RC)".

| Situation | Decided at | Outcome | Cases |
|---|---|---|---|
| Fresh request, all good | 7 | Saved | A1 |
| Caller not treasurer (claim or `staff/{uid}` missing) | 1 | Refused, `permission-denied` | F6, F8, F11, F13, F14 |
| Caller linked to the bill's household | 1 | Refused, own-household copy | F2, F4 |
| Repeat by a caller whose role was removed since | 1 | Refused (never "saved") | E7 |
| Bad input (amount 0, > 10,000,000, fraction, wrong type, both `cancel` and an amount, **neither** (v1.2), missing or unknown reason (NG-11), note fails `validateNote()` (NG-6), id shape) | 2 | Refused, `invalid-argument` | C10, C16, C17, C26, C27, E11 |
| Same id, same caller (`note.by`), same bill, not a cancel, `note.cancel` false, same amount | 3 | Returns the saved correction; writes nothing | E3, E4 |
| … and another correction landed in between | 3 | Still returns saved (never stale) | E5 |
| … and the month closed in between | 3 | Still returns saved (never save error) | E6 |
| **Repeat of a cancel** (same id, `note.by` = caller, same bill, request `cancel` and `note.cancel` true) (v1.2, NG-16) | 3 | Returns the saved cancel; writes nothing | E24, E27 |
| … after another correction landed in between | 3 | Still returns the saved cancel (never stale, never `nothingToCancel`) | E25 |
| Same id, different amount, bill or caller | 3 | Refused, `already-exists`; the screen shows the stale copy with "Reload" (v1.2, NG-13) | E8, E9, E10, E22 |
| Same id, first a cancel, then an amount (or the reverse) | 3 | Refused, `already-exists` (v1.2, NG-16) | E26 |
| Id exists but its note document is missing (v1.1, SR-1) | 3 | Refused, `already-exists`, never "returns saved" (v1.2, NG-17) | E28 |
| Bill missing, or `openingCredit` | 1 or 4 (build-dependent) | Refused (RC) | F23, F27 |
| `adjustmentCount` ≠ seen (cancel included, v1.2 NG-12 closed) | 4 | Stale copy | E12, E13, E16, B6 |
| `monthlyTotals/{monthMade}.closed` true | 5 | Save-error copy | G3, G14 |
| `monthlyTotals/{monthMade}` doesn't exist yet | 5 | Treated as open; saved | G13 |
| Cancel with due already ₱0.00 (v1.2, NG-3) | 6 | Refused `nothingToCancel`; never a ₱0.00 line; if it ever reaches the screen, the stale copy with "Reload" | B18 |
| Result below ₱0.00 | 6 | Below-zero copy with the largest amount | D1, D3, D4 |
| Over limit **and** below zero | 2 | Over-limit (not below-zero) | C9, C26 |
| No reply reaches the browser (dropped connection, timeout, `unavailable`, `deadline-exceeded`, `internal`, `unknown`) (v1.2, NG-15) | — (client) | Unknown-outcome copy; same `adjustmentId`, typing kept; a retry is decided at step 3 | S1, S2, E3, E22 |
| A success, then a second correction from the same statement (v1.2, NG-15 id lifetime) | — (client) | New `adjustmentId`, so the second is saved as its own line, never "returns saved" | E30 |

**Table 3: period × bulk action** (REQ-008 run state for the period; bulk run state from `billAdjustmentPeriods` / `billAdjustmentRuns`; "stopped" = running with `heartbeatAt` older than 5 minutes, derived)

| State ↓ / action → | Offered in the period list | Start | Continue | Late bill (`billHousehold`) for this period | Card shows | Cases |
|---|---|---|---|---|---|---|
| No billing run completed for any period | "Correct every bill" not shown | Refused | — | REQ-008 rules | Card without the entry | J1 |
| Period's billing run running or stopped | Not offered | Refused, save-error copy if it reaches the screen | — | REQ-008 rules | — | J5, J6, J7, J8 |
| Billing run completed, no bulk run | Offered | Allowed, `runNo = lastRunNo + 1` | Refused | Allowed, no correction line | Entry | J3, J21, M7 |
| Billing run completed, 0 bills to correct (every bill would go below ₱0.00) (v1.2, NG-8) | Offered | Refused (RC-B): no run, `runNo`, notification or log; the preview shows the 0-bill copy with "Correct bills" disabled | — | Allowed | Preview | J19, J23 |
| Bulk running, heartbeat fresh | Offered | Refused "already running" | Refused (live lease) | **Refused** ("A correction of {period} is running. Bill {lot} after it finishes.") | Progress | L1, L3, L17, M5, M21 |
| Bulk running, stopped (> 5 min) | Offered | Refused "already running" | Lease taken, resumes from cursor | **Refused** | Stopped + "Continue correcting" | K11, K13, M5 |
| Bulk stopped, two Continues at once | — | — | One worker | — | Progress | K14 |
| Two workers or a duplicated task reach the finish (v1.1) | — | — | — | — | Done once | K28 |
| Bulk completed | Offered (a second run allowed) | Allowed, next `runNo` | Refused | Allowed, **gets every completed run's line**, in `runNo` order; a run that would go below ₱0.00 is left out (v1.2, NG-2) | Done (+ left-out) | J22, L17, M1, M4, M10 |
| Bulk completed **after** the late-bill confirm opened (`lastRunNo` ≠ `seenLastRunNo`) (v1.2, SR3-2) | — | — | — | **Refused**, "… was corrected again since you opened this. …" (RC-L) | Done | M19, M20 |
| Bulk completed, its `monthMade` closed before the finish (v1.1; seeded `closed`, Planned since the v1.2 review) | — | — | — | — | Closed month unchanged | G17 |
| Preview open, count or sum changed since | — | Refused, bulk-stale copy | — | — | Preview | L4–L8 |
| Preview open, −x then +x on one bill (count and sum unchanged) | — | Allowed (the check can't see it; the result is still correct) | — | — | Progress | L9 |
| Start committed, reply lost, same treasurer retries with the same `startRequestId`, run still going **or finished** (v1.2, NG-15, SR3-3) | — | Repeat: returns the run (progress or result), writes nothing; never the bulk-stale copy | — | — | Progress or done | L18, L20, L21 |
| Another treasurer sends the same `startRequestId` (v1.2) | — | Not a repeat: the normal checks apply | — | — | — | L22 |

---

## Test plan

### 1. Smoke

No new screen, tab or menu item: REQ-046 adds controls to the staff statement (REQ-009) and the Monthly billing card (REQ-008), and new lines to the homeowner statement. **Smoke additions for QE:**

1. Treasurer opens a fixture household's statement; a period's overflow (phone) or row (desktop) shows "Correct this bill" and "Cancel this bill"; "Correct this bill" opens the dialog with Correction (₱), Reason, Note; "Go back" closes it (no page error).
2. On a completed fixture run, the Monthly billing card shows "Correct every bill"; the period picker opens.
3. Homeowner's Dues & Payments renders a fixture "Corrected: −₱200.00 (Wrong rate)" line and a "Cancelled" period.
4. Board's billing card shows a fixture completed bulk run read-only, with no "Correct every bill".

**v1.2:** smoke unchanged. r3/r3.1 adds states inside the same dialog, card and late-bill confirm (46D5, 46D6, 46F), not a new screen, tab or role-visible area.

### 2. Acceptance

Every REQ-046 r3.1 Gherkin scenario (58) maps to at least one case. A scenario with no case would block closing the story. **(v1.1)** ids changed by splits are updated. **(v1.2)** rows 24 to 36 and 52 to 58 are r3/r3.1's; row 24 replaces r2's "The correction fails to save". A sibling case is named with its plan prefix where TC-09 owns the rendering (see "Cross-plan ownership").

| # | REQ-046 scenario | Cases |
|---|---|---|
| 1 | Lower one bill | A1, A2, A3, A4, A5, A17, A6 |
| 2 | Cancel one bill | B1, B2, B3, B4 |
| 3 | A cancelled overdue bill stops counting as overdue | B10, N10, TC-15-L12 (the dashboard; B11 retired to it) |
| 4 | Cancel an opening balance larger than the correction limit (decision 2) | B7, B8, B19 |
| 5 | Raise a bill that was under-billed (decision 2) | A8 |
| 6 | A correction on a bill already paid becomes credit | D6, D7 |
| 7 | A correction can't take a bill below zero | D1, D4 |
| 8 | Missing or invalid amount and reason | C1, C2, C3, C8, C12, C13, C18 |
| 9 | Pressing Save twice saves one correction | E1, E2 |
| 10 | Saving again after the reply was lost returns the saved correction | E3, E4 |
| 11 | The bill changed while the dialog was open | E12 |
| 12 | A treasurer can't correct their own household's bill (decision 6) | F1, F2 |
| 13 | Another treasurer corrects the treasurer's household | F3 |
| 14 | The treasurer role is removed while the dialog is open | F5, F6 |
| 15 | A correction never lands in a closed month | G3, G4 |
| 16 | Undo a mistaken correction (decision 5) | A11, A12 |
| 17 | The homeowner is told | H1, F16, TC-09-C8 (F18 retired in v1.2: TC-09-C8 and J12 own "the statement never shows or asks for the note") |
| 18 | Every board member is told (decision 7) | H6, H7 |
| 19 | Corrections are logged and dated in the month they are made | H10, H11, G1, G2 |
| 20 | Correcting an opening balance doesn't change the month's totals (decision 11) | G9, G10, H4 |
| 21 | Only the treasurer can correct | F7, F8, F15 |
| 22 | The board sees corrections in the activity log, not on statements (decision 4) | F9, F10, F11 |
| 23 | A homeowner cannot correct | F12, F13 |
| 24 | `@r3-changed` The connection drops while saving (NG-15) | S1, S2, E3 |
| 25 | `@r3-new` Changing the amount after an unconfirmed save (NG-13, NG-15) | E22, E8 |
| 26 | `@r3-new` Cancel is not offered on a bill already at ₱0.00 (NG-3) | B20, B18 |
| 27 | `@r3-new` Retrying a cancel after the reply was lost returns the saved cancel (NG-16) | E24 |
| 28 | `@r3-new` A cancel is refused if the bill changed after the dialog opened (NG-12) | B6 |
| 29 | `@r3-new` Cancelling a bill that was already paid (NG-4) | D11, D12 |
| 30 | `@r3-new` Every correction records who made it, even without a note (NG-17) | A10, TC-09-C12 (no "Note:" line) |
| 31 | `@r3-new` Outline: amount forms the correction field accepts (NG-5), nine rows | C21, C29, C30 |
| 32 | `@r3-new` The note has a visible limit (NG-6) | C15, C27, C28, Q26 |
| 33 | `@r3-new` No reason picked (NG-11) | C11, C17, B15, J9 |
| 34 | `@r3-new` Escape on the correction form (NG-9) | Q8, Q27, Q28, Q29, Q30, R3 |
| 35 | `@r3-new` The board notification opens the activity log (NG-7) | H14 (stored link and type); the route on tap: TC-11's notification-destinations case (R8 retired, PB-6) |
| 36 | `@r3-new` A single correction while a bulk correction of the same period runs (NG-14) | E20, K10 |
| 37 | Choosing the period (decision 10) | J3, J4 |
| 38 | Preview, then correct the whole period | J11, K1, K2, K3, K33, K4, K6 |
| 39 | Opening balances are never part of a bulk correction (decision 10) | K5, J14 |
| 40 | A period still being billed is not offered (decision 10) | J5, J6, J7 |
| 41 | A late bill after a bulk correction gets the correction too (decision 9 (a)) | M1, M2, M3 |
| 42 | A late bill can't be added while a bulk correction is running (decision 9 (a)) | M5, M21 |
| 43 | The board is told of a bulk correction (decision 7) | K20 |
| 44 | Bills that would go below zero are left out and listed | J15, K8, K9 |
| 45 | An interrupted bulk correction is finished, not repeated | K11, K13, K14 |
| 46 | Pressing Correct bills twice runs once | L1, L2 |
| 47 | The period has changed since the preview opened | L4, L7 |
| 48 | A single correction made after the preview opened | L5, L6, L8 |
| 49 | Nothing to correct | J1 |
| 50 | Only the treasurer can start or continue a bulk correction | L10, L11, L12 |
| 51 | The bulk correction is logged once | K22 |
| 52 | `@r3-new` A late bill's correction is dated when the late bill is made (NG-1, decision 13) | M8, M15, M9, M16, G20 |
| 53 | `@r3-new` A late bill leaves out a bulk correction that would take it below ₱0.00 (NG-2) | M10, M17, M18 |
| 54 | `@r3-new` Nothing in the period can be corrected by that amount (NG-8) | J19, J23 |
| 55 | `@r3-new` The bulk note is staff-only (NG-10) | K23, F19, J21, J24, K24 |
| 56 | `@r3-new` The treasurer role is removed before starting or continuing (NG-11) | L14, L19, F6 |
| 57 | `@r3-new` Progress never reads past its total (NG-18) | K35, K32 |
| 58 | `@r3-new` Retrying "Correct bills" after the reply was lost (NG-15, SR3-3) | L18, L20, L21 |

**58/58 traced** (v1.1: 39/39). Data-changes rules without a scenario are covered too: the seven-step order (Table 2), cancel repeats (E23–E27), `adjustmentCount` (E13, P1, K31), note document always written with `cancel` (A9, B22, K3, M2, P16), note document split (F16, F10, F26), `monthMade` from the server (G6), `openBills` / `oldestUnpaidDue` (N1–N5), no `totals/receivables` (N6), bulk month total once (K6, K7, K28), every `monthlyTotals` writer touches only its own fields (G15, G18–G20), one write helper (P15), worker atomicity and idempotency (K29, K30), run note document (J24), new client id after a success (E30), a repeat key that ignores another treasurer (L22), a new `startRequestId` after a definite refusal (L23), deterministic ids (P7), indexes and allow-lists (P11, P12), reconciliation (P5, P6, P16), observability (P13, P14).

**REQ-008 r7 scenarios that are correction behaviour, owned here** (the TC-08 owner cross-references them; billing-run-only r7 scenarios stay with TC-08, see the report):

| REQ-008 r7 scenario | Cases |
|---|---|
| Finishing a run keeps corrections already counted in its month (NG-19) | G15 (with TC-08's D-block finish cases) |
| A late bill picks up a completed bulk correction (confirm copy, line, totals) | M17, M1, M16, G20 |
| A late bill can't be added while a bulk correction runs | M5, M21 |
| The late-bill confirm is out of date (SR3-2) | M19, M20 |
| Pressing "Bill for December 2026" twice after a bulk correction (SR-13) | M13 |

### Owner decisions → cases (v1.1, QR-20)

| Decision | What it settled | Cases |
|---|---|---|
| 1 | Option A: one bill or a whole period, as correction lines | The whole plan (A–M) |
| 2 (a) | Raise and lower; ₱100,000.00 per correction; no limit on cancel | A8, C6, C7, C25, B7, B8, B19, J18 |
| 3 | Four reasons; note required for "Waived by the board" and "Other"; homeowner sees the reason, never the note | C12, C13, C17, TC-09-C8 |
| 4 (a) | Board sees log, billing card and notifications, not statements; admin office read-only | F7, F9, F10, F19, K23, L10 |
| 5 | Undo is a correction the other way; nothing deleted | A11, A12, B16, J22 |
| 6 (a) | Own household refused; bulk still includes it | F1–F4, K4, R13 |
| 7 (a) | Every board member told of each single correction and each bulk run, never the note | H6, H7, H8, K20, K21, F24 |
| 8 (a) | ₱0.00 reads "Cancelled", never "Paid" (r3, NG-4: paid or not) | B2, B3, B14, D12 |
| 9 (a) | Late bills apply completed bulk corrections; refused while one runs | M1–M21 |
| 10 (a) | Bulk: dues bills of completed periods only, latest first | J3–J8, J14, K5 |
| 11 (a) | Opening-balance corrections listed but don't move month totals | G9, G10, P6 |
| 12 (a) | R1 writes `oldestUnpaidDue`, not `totals/receivables` | N3–N6, P15 |
| 13 (a) (v1.2) | No board notification for a late bill's correction; the activity log shows the line | M9 |

### 3. Regression

- **REQ-008 billing worker (top risk).** The lease and page loop are extracted into a helper shared with the bulk worker, and `billHousehold` changes (applies completed bulk corrections, refuses while one runs). A change to approved billing code. Re-run TC-08 D-block (worker), E-block (idempotency), F-block (resume, lease 4:59/5:01, woken old worker), I-block (late bills, I4, I19, I31), B8, S3, S6. TC-08 R3 unblocks (corrections exist). TC-08's "REQ-046 plug-in points" table is satisfied by this plan.
- **REQ-008 run finish and month totals (v1.1, SR-5; v1.2, NG-19 answered).** REQ-008 r7 makes the finish a field merge of `billedCentavos` only. **G15** must run with TC-08's D-block finish cases. **(v1.2, SR3-1)** every `monthlyTotals` writer changes only its own fields: G18 (`adjustBill`), G19 (bulk finish), G20 (late bill, one write with both increments). REQ-022 and REQ-024 (R2, paused) carry the same rule as follow-ups; their plans need one case per setter.
- **(v1.2) `billHousehold` now writes correction lines** through `applyCorrectionInTx()`, reads runs by id, checks `seenLastRunNo` and logs `appliedRunIds` / `skippedRunIds`. Re-run TC-08's whole I-block (late bills, including I3 confirm copy, I15 snapshot rate, I22 billed total once) with and without a completed bulk run; M-block here owns the correction side.
- **(v1.2) One peso parser core** `parsePesoToCentavos()` (REQ-007 follow-up, REQ-008 r7): malformed commas ("1,80") are now refused in the dues field and the opening-balance file too. Re-run TC-07's amount cases (gains a "1,80" row) and TC-08 G-10 (gains a "1,80" row). C30 here proves the wrapper adds only the correction rules.
- **`oldestUnpaidDue` added to four other writers** (decision 12, now in REQ-008 r7, REQ-012 r9, REQ-014 r10, REQ-015 r6): billing worker, `billHousehold`, `commitOpeningBalances`, `decidePayment` (REQ-012), `voidReceipt` (REQ-014). Each must write it from the same `summariseOpenBills()` call. Re-run TC-12 allocation cases and TC-14 F13, H11, H12 with a check that `oldestUnpaidDue` equals `openBills[0].dueDate` after each write (N5 gives the rule).
- **REQ-009 r7 statement and ledger.** "Cancelled" for any ₱0.00 bill (decision 6), "{status} · {amount} left", staff note line (decision 7), own-household refusal on the statement (decision 8), PDF correction lines, never the note (decision 11), `voidedCount` (decision 9). TC-09 v1.2 owns these and is re-aligned in the same pass (C7 now "Cancelled"). Re-run TC-09 C5–C14, F10, F18, H14, H17, I4, I10–I13, J12, the mismatch report, credit oldest first, and the statement PDF.
- **REQ-015 dashboard.** `openBills` and the overdue alert (TC-15 D5, L3; REQ-015 r6 scenarios "A cancelled overdue bill clears the alert" and "A correction updates the tile" are TC-15's).
- **REQ-006 / REQ-011 lists.** `billing.bulkAdjusted` (REQ-006 r6, target type `bill`), the `billing.lateBill` payload and "left out" display line (REQ-006 r6), the homeowner and board event codes with `link: 'activityLog'`, type `billing` (REQ-011 r7) must deploy before the functions (CS-13). Re-run TC-06 A24, A33 (now live, not seeded), TC-06's new late-bill "left out" sentence, and TC-11's catalogue delivery and board-notice route.
- **REQ-002 roles.** Treasurer-who-is-a-homeowner now has a third own-household refusal; role removal with a stale token (TC-02).
- **REQ-003 directory balance** shows the corrected balance (N7).
- **Known failure patterns** that apply: see the table below.

**Existing specs and screens QE should re-run:** `smoke.spec.js` (SMK-admin-* for Homeowners and Collections, SMK-owner-* for Dues & Payments, plus the four additions), `navigation.spec.js` NAV-06 (Escape on modals: **v1.2, NG-9**: Escape on the correction form now asks "Discard this correction?" when something is typed, so NAV-06's generic "Escape closes any modal" must allow that prompt; Q8, Q27), NAV-07 / NAV-08 (375 px, DEF-001); TC-06, TC-07 (amount parser), TC-08, TC-09, TC-11, TC-12, TC-14, TC-15 once written.

**Not affected:** sign-in (TC-01), invitations (TC-04), privacy notice (TC-05), dues settings screens other than the shared amount parser (TC-07: the rate is read, never written by a correction; N14), payment submission screens (TC-10) other than the balance they show, receipts (TC-13: a correction never touches a receipt), announcements (TC-16, TC-17), guard gate, guest passes, amenities, vehicles, requests.

### Cross-plan ownership (v1.2)

TC-09 v1.2 is unblocked in the same pass, so the two plans now overlap on what the statement shows. Rule: **TC-09 owns how the statement renders correction data** (the ledger, status words, the note line, the PDF; mostly Unit), and **TC-46 owns that a correction writes that data and the controls that make it** (dialogs, functions, rules). Where a TC-46 case shows a rendered result after a real correction, it is the one screen check the owner's standard keeps; the rule itself is tested once, in TC-09.

| Behaviour | Owner (rule) | TC-46 case kept as | Retired here |
|---|---|---|---|
| "Cancelled" for any ₱0.00 bill, never "Paid" | TC-09 C7, C11 | B3, B14, D12: end-to-end after a real cancel or ₱0.00 correction | — |
| "{status} · {amount} left" | TC-09 C6, C13 | A4, A14, A15: after a real correction | — |
| Correction lines in the order made | TC-09 C9 | A13: after three real corrections | — |
| Staff note line; none when `note` is `""` | TC-09 I11, C12 | A3 (treasurer, after save); A10 (data: the note document is written) | — |
| Homeowner never sees or asks for the note | TC-09 C8, J12 | F16 (the rules refuse the read) | **F18** |
| PDF shows correction lines and "Cancelled", never the note | TC-09 H14, H17 | — | **N11** |
| Own-household refusal on the statement | TC-09 I13 (the statement display: copy, no dialog; review fix PB-5) | F1 (write side only: no call, nothing written), F2 (function) | — |
| `summariseOpenBills()` helper (review fix PA-1) | TC-15-L13 to L15 | P15 (a correction writes its output), N3–N5 | **N1, N2** |
| Cancel clears the dashboard's overdue alert (review fix PA-2) | TC-15-L12 | — | **B11** |
| Late bill refused for a closed month (review fix PB-2) | TC-08-I33 | G17 (the bulk finish, a different writer) | **M22** |
| Board notice route on tap (review fix PB-6) | TC-11 notification destinations; TC-06-P8, P11 | H14 (stored link and type, PB-4) | **R8** |
| Left-out runs on `billing.lateBill` (review fix PB-3) | TC-06-H11 (log line, payload rules) | M18 (which runs are left out) | — |
| Homeowner correction notice text, recipients, destination (review fix PB-1) | TC-46-H1, H2 (kept here) | — | TC-11-C9 (retired in TC-11) |
| Admin office read-only copy | TC-09 I10, I11 | F7 | — |
| Live update while the statement is open | TC-09 F10 | N8 | — |
| Another lot's corrections, unfiltered list | TC-46 F17, F26 | — | TC-09 J13 retired in its v1.2 |

### Known failure patterns, checked

| Pattern | Applies? | Cases |
|---|---|---|
| Copy promises what the code doesn't do | Yes: "It will be {amount}.", "Correction saved.", "Each household is told", "Nothing was changed" (v1.2: only after a definite refusal; never after no reply, NG-15), "it won't be saved twice" / "it won't start twice", "Bills already corrected won't be corrected again", "Cancelled" vs "Paid", "Cancel … of ₱1,800.00?", the late-bill confirm's "so {lot} will owe {amount}" | A1, A7, K18, S1, S3, E22, L18, K13, B3, B6, M17, M19 |
| A value written for one role, never shown back | Yes: note, `by`, `byName`, `monthMade`, `oldestUnpaidDue`, `skipped[]`, run note | Register rows 4, 6, 12, 17, 18 |
| Status-gated rule checked for one transition only | Yes: every bill state (Table 1), every check-order situation incl. cancel repeats (Table 2), every period / run state (Table 3) | Tables 1–3 |
| Same concept, different word on another screen | Yes: "Correction" never "adjustment"; signed amounts; "Balance before {month}" with no "bill" | Q15, Q16, B17 |
| Dates computed in UTC where the user means local | Yes, sharply: `monthMade` at Manila midnight (16:00 UTC), year end, overdue after a cancel, line date and done time on screen, bulk continued across months, late-bill line month | G3–G6, G16, B10, K2, K16, M15 |
| A derived figure doesn't refresh after a related write | Yes: balance, `openBills`, overdue alert, directory balance, open statement; a month total erased by a later run finish or another writer (v1.2) | A17, TC-15-L12, N7, N8, R12, G15, G18, G19, G20 |
| Zero and "not set" look the same | Yes: ₱0.00 "Cancelled" vs no bill; `oldestUnpaidDue` null vs none; missing `adjustmentCount` = 0; missing `monthlyTotals` doc = open; no note vs empty note; a ₱0.00 cancel | B14, TC-15-L15, P1, G13, A10, B18 |
| A write silently refused by security rules | Yes: every client write to the new collections, `bills`, totals | F15 |
| Double-tap / two devices create duplicates | Yes: Save twice, Cancel twice, lost reply (correct and cancel), 10 parallel calls, Correct bills twice, two devices, two Continues, two finishers, duplicated worker task, late bill twice, start retried after a lost reply (v1.2), a second correction after a success reusing the old id (v1.2) | E1, E23, E3, E24, E15, E27, L1, L2, K14, K28, K30, M13, L18, L21, E30 |
| Stale reference | Yes: bill changed in the dialog, preview stale, role removed, month closed, worker woken late, late bill between check and start, late-bill confirm opened before another run finished (v1.2) | E12, L4, L5, F5, G3, K15, M12, M19 |
| Backdrop click loses work or leaves stale state | Yes: dialog doesn't close on backdrop; Escape and "Go back" ask before discarding typing (v1.2, NG-9) | Q7, Q8, R3 |
| A modal appearing mid-flow blocks the next action | Low: important announcements (REQ-017) target homeowners at sign-in, not the treasurer mid-dialog | X1 charter |
| Assumed SDK/network behaviour baked into a case | Yes: dropped reply simulated by discarding the response after commit (Staging note), not by assuming SDK retry behaviour | E3, E24, S1 |
| Data leaking across households or roles | Yes: note to homeowners, board, logs; other households' lines; board reading run notes; removed staff with a live token; run note ids in the `billing.lateBill` payload, never its text (v1.2) | F10, F16, F17, F25, F26, H7, H11, K23, M18 |

### Scenario list by mandatory type

- **Happy path:** A1–A8, A11, B1, B2, B7, F3, J11, K1–K4, M1.
- **Negative:** amount empty / 0 / 3 decimals / over limit / wrong type; reason missing; note missing; below zero; own household; role removed; admin, board, homeowner, guard, stranger; direct client writes; reused id (correct and cancel); `adj_` id; missing note document; `openingCredit`; missing bill; closed month; stale bill; stale preview; period not completed; 0 bills in scope; bulk already running; late bill during a run; ₱0.00 cancel. C1–C3, C7–C17, C26, C27, D1, D3, D4, E7–E12, E26, E28, F1–F27, G3, G14, J5–J8, J10, J23, L1–L8, L11–L14, M5, B18.
- **Boundary:** ₱100,000.00 accepted, ₱100,000.01 refused; −₱0.01; ₱0.00 forms; centavo parse (0.29, 1.15) and bulk totals (−₱0.50 × 623); largest reduction exact and +1 centavo; cancel ₱108,000.00 (no limit); 300 / 301 note characters and code points; 23:59:59 Dec 31 vs 00:00:00 Jan 1 Manila; stopped at 4:59 vs 5:01; 623 households; 0 eligible bills. C4–C7, C15, C22, C25, C27, C28, D2, D3, B7, B8, B19, G4, G5, G16, J16, J18, J19, K12, K27.
- **Usability:** labels and hints, minus on a phone keypad, radio group, announced result and errors, on-blur validation, typed input kept, reserved space, 44 px targets, 375 px (single and bulk), focus, loading, empty, polite progress, contrast, overflow button name. Q-block, C18, C19, S2.
- **Navigation:** treasurer to and from the statement and the billing card; Go back / Cancel; refresh mid-dialog and mid-run; homeowner from the notification; board's destination (NG-7); deep links refused for homeowner, guard, admin office; menu highlight. R-block.
- **Also:** security (F), integration (H, N), concurrency (E15–E21, E23, E27, E29, K14, K28, M12, M13), back-compat (P1–P4, K31), responsive (Q11, Q12, Q24), data integrity (K6, K7, K28–K30, M14, P5–P7, G15), exploratory (X).
- **v1.2 additions.** Negative: cancel offered at ₱0.00 (B20), `nothingToCancel` (B18), neither cancel nor amount (C10), no reason on the bulk form (J9), reused `startRequestId` by another treasurer (L22), role removed before Continue (L19), late bill against a run that finished after the confirm opened (M19), late bill while a run is running, screen (M21). Boundary: amount outline rows "1,80", ".5", "2 00", "-₱200.50", "-1,000" (C21, C29); 20-character cap (C22); 290/300 → 300/300 with a cut paste (C15); progress "624 of 624" (K35), "4 of 5" (K32); a late bill whose two runs would go below ₱0.00 (M10); `period` = `monthMade` vs a later month (G20). Usability: counter announced only at the limit (Q26), "Pick a reason." with focus to the first reason (C11), Escape and "Go back" discard prompts, focus return (Q8, Q27–Q30, R3), disabled "Bill for {period}" with visible reason (M21), Reload control (E14). Navigation: board notification → Activity log filtered to Billing (H14; the route is TC-11's since the review, R8 retired); "Reload" closes the dialog and reloads the statement (E14).

### Logic that must sit in plain functions (for QE's layer choice)

| Helper (anticipated) | Inputs → result | Cases it alone can prove |
|---|---|---|
| `parsePesoToCentavos(text)` in `money.js` (v1.2, SR3-4) | string → centavos or a format error; 20-character cap before one anchored pattern; trims; "+", "-", U+2212, optional "₱", commas only in exact groups of three, ≤ 2 decimals | C21, C22, C30 |
| `parseCorrectionInput(text)` (thin wrapper) | adds the correction rules: not 0, ≤ ₱100,000.00 either way, sign means raise or lower; integer arithmetic | C1–C8, C21, C30 |
| `validateNote(text, reasonCode)` (v1.2, NG-6) | trimmed note or error; counts code points; required for `waived` and `other`; the same function on screen and server | C14, C15, C27, C28 |
| `lateBillCorrections(bill, completedRuns)` (v1.2, NG-2) | runs in `runNo` order → `{applied[], skipped[]}`; a run that would take the bill below ₱0.00 is skipped and the next tried | M10, M17 |
| `applyCorrectionInTx(tx, …)` (v1.2, SR3-5) | not pure (writes through the transaction it is given), but takes a fake transaction: writes line, note, bill, household; **returns** the month-total increment and never writes `monthlyTotals` itself | P15 |
| `dueAfter(bill, correction)` | amount, adjusted, correction → due (never below 0) | A1 (result line), A8, D2 |
| `largestReduction(bill)` | amount + adjusted → largest amount that may be taken off | D1, D3, D5 |
| `bulkPreview(bills, amount)` | dues bills, amount → `{n, total, leftOut[]}` | J14–J19 |
| `summariseOpenBills(bills, paidCentavos)` | → `{openBills, oldestUnpaidDue}` | owned by TC-15-L13 to L15 (REQ-015); N3–N5 here assert what a correction writes (v1.2 review, PA-1) |
| `monthOf(instant, 'Asia/Manila')` (`dates.js`) | server instant → `YYYY-MM` | G4, G5 |
| Period status (REQ-009 ledger) | due, allocated paid, today (passed in) → "Cancelled" / "{status} · {x} left" | B3, B14, A4, A14, A15 |
| `adjustBill` steps (`assertCanCorrect`, `resolveRepeat`, `assertFresh`, `assertOpenMonth`, `applyCorrection`) | Each step a small function; `resolveRepeat` and `assertFresh` decide from the documents read | Table 2 rows (order) |

### Mutation targets (v1.1, SR-8)

The owner's standard asks for at least 85% of deliberate breaks to be caught. These are the mutants that matter most here, and the case that must kill each. Targets: `corrections.js`, `summariseOpenBills`, `monthOf`, the five named `adjustBill` steps, the bulk finish, and `billHousehold`'s correction branch.

| Mutant (in a test build) | Must be killed by |
|---|---|
| Swap steps 3 ↔ 4 (stale before repeat) | E5, E25 |
| Swap steps 3 ↔ 5 (closed month before repeat) | E6 |
| Swap steps 1 ↔ 3 (repeat before role) | E7 |
| Swap steps 2 ↔ 6 (below zero before input) | C9, C26 |
| Remove the `adjustmentCount` raise | E13, E16 |
| Read the bill outside the transaction | E29 |
| `<` vs `<=` in the below-zero check | D2, D3 |
| Repeat key ignores `cancel` (NG-16) | E24, E26 |
| Repeat ignores `note.by` (NG-17) | E9, E28 |
| Drop `kind == 'dues'` from the preview or the worker | J14, K5 |
| Month from UTC instead of Manila | G4, G5, G16 |
| `oldestUnpaidDue` from `openBills[last]` | TC-15-L15 (needs two open bills with different due dates, SA-20) |
| Raise `monthlyTotals` per household instead of once at the finish | K6 |
| Drop the "status is running" check at the finish | K28 |
| Whole-document set of `monthlyTotals` at the billing run's finish | G15 |
| `createdCount` raised outside the household transaction | K30 |
| Opening corrections counted in `monthlyTotals` | G10 |
| Late bill skips completed runs | M1, M4 |
| Own-household check removed | F2 |
| Over-limit check also applied to cancel | B19 |
| (v1.2) `nothingToCancel` check removed, or moved to step 2 | B18 (and E24: moved before step 3 → a cancel retry is refused) |
| (v1.2) Note document written only when a note is typed | A10, E28, P16 |
| (v1.2) A late bill dated in the run's month | M15 |
| (v1.2) A late bill applies a run that would go below ₱0.00 (or stops at the first skip) | M10 |
| (v1.2) `seenLastRunNo` check removed | M19 |
| (v1.2) Start repeat key ignores the starter | L22 |
| (v1.2) Whole-document set (or `set` without merge) by `adjustBill`, the bulk finish or `billHousehold` | G18, G19, G20 |
| (v1.2) `applyCorrectionInTx()` writes the month total itself | P15, K6 |
| (v1.2) Progress n = the preview's n only | K35 |
| (v1.2) Note counted in UTF-16 units | C28 |
| (v1.2) Client keeps the same `adjustmentId` after a success | E30 |
| (v1.2) Late bill sends "bill was corrected" or a board notice | M9 |

---

## A. Correct one bill (happy path)

#### TC-46-A1: Lowering a bill shows the confirm with the result in words
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** —
- **Setup:** HH-A.
- **Action:** Open Blk 5 Lot 1's statement, "Correct this bill" on December 2026; enter `-200`, pick "Wrong rate", note "ZZ Rate was ₱1,600 for this lot", press "Continue".
- **Expected:** "Correct Blk 5 Lot 1's December 2026 bill by −₱200.00? It will be ₱1,600.00." with "Save correction" and "Go back". No `billAdjustments` document exists yet.
- **Don't assert:** dialog styling.

#### TC-46-A2: After saving, the period shows the original billed amount and a "Corrected" line
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** —
- **Setup:** A1. **Action:** "Save correction".
- **Expected:** December 2026 shows billed ₱1,800.00 with "Corrected: −₱200.00 (Wrong rate)" under it.
- **Don't assert:** line position in pixels; the line's date format (G16).

#### TC-46-A3: The treasurer sees the staff note line under the correction
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** —
- **Setup:** A2.
- **Expected:** "Note: ZZ Rate was ₱1,600 for this lot · ZZ Carmela Cruz" directly under the correction line.
- **Don't assert:** font or colour.

#### TC-46-A4: A corrected period with something still due reads "Unpaid · ₱1,600.00 left"
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer; Homeowner (U-CARLO). **Tags:** Plain function (status) · TZ-2
- **Setup:** A2; today Dec 8, 2026.
- **Expected:** December 2026 reads "Unpaid · ₱1,600.00 left" on both the staff and the homeowner statement.
- **Don't assert:** pill colour.

#### TC-46-A5: The household's billed total and balance drop by ₱200.00; the paid total is unchanged
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none (data). **Tags:** Staging note: admin SDK · (v1.1: screen half moved to A17, QR-7; owns `paidCentavos` unchanged, QR-22)
- **Setup:** A2.
- **Expected:** `households/{HH-A}.billedCentavos` and `balanceCentavos` each 20000 lower than before; `paidCentavos` identical before and after.
- **Don't assert:** other households' figures (HH-M is checked in N5).

#### TC-46-A6: The bill's original amount is unchanged; adjusted and count are raised
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up (`adjustmentCount`) · (v1.1: owns "`amountCentavos` never changes", QR-22)
- **Setup:** A2.
- **Expected:** `bills/{id}.amountCentavos` = 180000 (unchanged); `adjustedCentavos` = −20000; `adjustmentCount` = 1.
- **Don't assert:** document update time.

#### TC-46-A7: "Correction saved." shows only after the function returns success
**Priority** P1 · **Type** UI/UX (copy honesty) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: slow the function
- **Expected:** no toast while the call is in flight; "Correction saved." appears together with the committed line; after any refusal (D1, E12, G3) no success toast appears.
- **Don't assert:** toast duration or position.

#### TC-46-A8: Raising a bill by 200 shows "+₱200.00" and "Unpaid · ₱2,000.00 left"
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** TZ-2
- **Setup:** HH-A. **Action:** Correct December 2026 by `200`, "Wrong rate", save.
- **Expected:** "Corrected: +₱200.00 (Wrong rate)" and "Unpaid · ₱2,000.00 left".
- **Don't assert:** the confirm text (A1 owns the confirm pattern).

#### TC-46-A9: A single correction writes a household-visible line and a separate staff note document
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up · (v1.2: NG-16, NG-17 answered)
- **Setup:** A2.
- **Expected:** `billAdjustments/{id}` holds `billId`, `householdId`, `period` 2026-12, `kind` dues, `amountCentavos` −20000, `reasonCode` wrongRate, `monthMade` 2026-12, `runId` null, `at`, and **no** note, `by`, `byName` or `cancel` field. `billAdjustmentNotes/{same id}` holds `note` "ZZ Rate was ₱1,600 for this lot", `by` = S-TREAS uid, `byName` "ZZ Carmela Cruz" and `cancel: false`.
- **Don't assert:** the auto id's characters.

#### TC-46-A10: A correction saved with no note still writes a note document naming its author, with `note: ""`
**Priority** P2 · **Type** Boundary (empty) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (S-TREAS); data. **Tags:** Control: write the note document only when a note is typed → must fail · (v1.1: SR-1, QR-13) · (v1.2: NG-17 answered; the screen half, no "Note:" line, is TC-09-C12)
- **Action:** Correct HH-A by −200, "Wrong rate", note left empty; save.
- **Expected:** `billAdjustmentNotes/{id}` exists with `note` exactly `""`, `by` = S-TREAS uid, `byName` "ZZ Carmela Cruz", `cancel: false`.
- **Don't assert:** the statement's rendering (TC-09-C12 owns "no 'Note:' line").

#### TC-46-A11: A mistaken correction is undone by a correction the other way, both visible
**Priority** P1 · **Type** Happy path (decision 5) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** HH-A corrected −200 by mistake. **Action:** Correct by `200`, "Other", note "ZZ Reverses the correction of Dec 8".
- **Expected:** both lines shown; December reads ₱1,800.00 due; no delete or edit control on either line.
- **Don't assert:** the order of the two lines (A13 owns order).

#### TC-46-A12: After an undo both correction records remain; adjusted is back to 0 and the count is 2
**Priority** P2 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** (v1.1: P1 → P2, QR-28)
- **Setup:** A11.
- **Expected:** two `billAdjustments` documents for the bill; `adjustedCentavos` 0; `adjustmentCount` 2.
- **Don't assert:** the household totals (A5 owns them).

#### TC-46-A13: Several corrections on one period are listed in the order made
**Priority** P2 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-CARLO); Treasurer. **Tags:** cross-reference TC-09 register row 2a · (v1.1: pinned to REQ-009 G-8, QR-21)
- **Setup:** three corrections on HH-A December at increasing `at` (−100, +50, −25).
- **Expected:** the three lines appear in the order made (`at` ascending, REQ-009 G-8: "one line per correction, in the order made"), identically on the staff and homeowner statements.
- **Don't assert:** spacing between lines.

#### TC-46-A14: A partly lowered overdue bill reads "Overdue · ₱600.00 left"
**Priority** P2 · **Type** Boundary (status) · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-OSCAR). **Tags:** TZ-2 · Plain function
- **Setup:** HH-O, today Dec 8. **Action:** treasurer corrects November by −1200.
- **Expected:** November reads "Overdue · ₱600.00 left".
- **Don't assert:** the overdue banner wording (TC-09 owns it).

#### TC-46-A15: A lowered partly paid bill reads "Partly paid · ₱600.00 left"
**Priority** P2 · **Type** Integration (ledger) · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-PILAR). **Tags:** TZ-2
- **Setup:** HH-P (₱1,000.00 paid against ₱1,800.00). **Action:** correct −200.
- **Expected:** "Partly paid · ₱600.00 left".
- **Don't assert:** the pending ₱500.00 line (D10 owns it).

#### TC-46-A16: The note line keeps the name copied at the time of the correction
**Priority** P3 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** A2, then S-TREAS's display name changes to "ZZ Carmela C. Cruz".
- **Expected:** the note line still reads "· ZZ Carmela Cruz"; `byName` unchanged.
- **Don't assert:** how the new name shows elsewhere.

#### TC-46-A17: After the correction the statement balance reads ₱1,600.00
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO); Treasurer. **Tags:** (v1.1: split from A5, QR-7)
- **Setup:** A2 (balance was ₱1,800.00).
- **Expected:** the statement summary shows a balance of ₱1,600.00 on both statements without a manual reload.
- **Don't assert:** the stored centavos (A5 owns them).

## B. Cancel a bill

#### TC-46-B1: The cancel dialog asks one question with reason and note, and no amount field
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** HH-A. **Action:** "Cancel this bill" on December 2026.
- **Expected:** "Cancel Blk 5 Lot 1's December 2026 bill of ₱1,800.00?", then Reason and Note, then "Cancel bill" and "Go back"; no Correction (₱) field.
- **Don't assert:** dialog width.

#### TC-46-B2: A cancelled bill shows the full minus line and reads "Cancelled" with ₱0.00 left
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; Homeowner (U-CARLO). **Tags:** —
- **Action:** B1, pick "Billed in error", "Cancel bill".
- **Expected:** "Corrected: −₱1,800.00 (Billed in error)"; status "Cancelled" with ₱0.00 left, on both statements.
- **Don't assert:** pill colour.

#### TC-46-B3: A cancelled bill never reads "Paid" anywhere
**Priority** P1 · **Type** UI/UX (copy honesty, decision 8) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner, Treasurer, Admin office. **Tags:** Plain function (status; rule owned by TC-09-C7) · (v1.2: the TC-09 conflict is closed, REQ-009 r7 decision 6)
- **Setup:** B2.
- **Expected:** the homeowner statement, the staff statement (treasurer and admin office) and the statement PDF show "Cancelled" for December 2026; the word "Paid" doesn't appear for that period on any of them.
- **Don't assert:** other periods' words.

#### TC-46-B4: The cancelled bill is still listed on the statement with its billed amount
**Priority** P2 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** (v1.1: screen only; A6 owns `amountCentavos`, QR-22; P1 → P2, QR-28)
- **Setup:** B2.
- **Expected:** December 2026 is still listed with "billed ₱1,800.00" above the correction line.
- **Don't assert:** stored fields.

#### TC-46-B5: Cancel sends no amount; the server takes minus the current due
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: inspect the request
- **Setup:** HH-A1 (₱800.00 due). **Action:** Cancel.
- **Expected:** the request carries `cancel: true` and no `amountCentavos`; the saved line is −80000; the bill's due is ₱0.00.
- **Don't assert:** the reason chosen.

#### TC-46-B6: A cancel is refused as stale if the bill changed after the dialog opened
**Priority** P1 · **Type** Concurrency (stale reference) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, Second treasurer. **Tags:** Staging note: two sessions · (v1.2: NG-12 closed: step 4 applies to cancel; REQ-046 `@r3-new` scenario)
- **Setup:** S-TREAS opens the cancel dialog on HH-A ("Cancel Blk 5 Lot 1's December 2026 bill of ₱1,800.00?"); S-TREAS-2 corrects −200.
- **Action:** S-TREAS presses "Cancel bill".
- **Expected:** "This bill was changed since you opened it. Reload to see the latest, then correct it again."; Refused (RC) for S-TREAS's id. The dialog's promised ₱1,800.00 is never saved as −₱1,600.00.
- **Don't assert:** S-TREAS-2's line (E12 owns the stale pattern).

#### TC-46-B7: An opening balance of ₱108,000.00 can be cancelled
**Priority** P1 · **Type** Boundary (decision 2) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** HH-OB. **Action:** "Cancel this bill" on "Balance before December 2026", "Billed in error", note, confirm.
- **Expected:** confirm "Cancel Blk 3 Lot 9's Balance before December 2026 of ₱108,000.00?"; after: "Corrected: −₱108,000.00 (Billed in error)", "Cancelled", ₱0.00 left.
- **Don't assert:** the household total (A5 pattern).

#### TC-46-B8: Cancelling above ₱100,000.00 never shows the over-limit message
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: screen half; server in B19, QR-7)
- **Setup:** B7.
- **Expected:** "A correction can't be more than ₱100,000.00." is not shown at any point of the cancel.
- **Don't assert:** server behaviour (B19).

#### TC-46-B9: A typed correction of −108,000 on the same opening balance shows the over-limit message
**Priority** P2 · **Type** Boundary (negative) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: server half dropped; C10 owns the server limit, SR-7)
- **Setup:** HH-OB. **Action:** "Correct this bill", `-108000`, leave the field.
- **Expected:** "A correction can't be more than ₱100,000.00."; "Continue" doesn't open the confirm.
- **Don't assert:** server refusal (C10).

#### TC-46-B10: A cancelled overdue bill leaves no overdue amount and a ₱0.00 balance
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-OSCAR). **Tags:** TZ-2 · Plain function (overdue worked out at read, L-009)
- **Setup:** HH-O, today Dec 8. **Action:** treasurer cancels November, "Billed in error".
- **Expected:** the statement shows no overdue amount and a balance of ₱0.00.
- **Don't assert:** the dashboard (TC-15-L12).

#### ~~TC-46-B11: After the cancel the dashboard shows no overdue alert~~ — **Retired in v1.2 (review fix PA-2)**
**Reason:** the same scenario is TC-15-L12 (REQ-015 r6 "A cancelled overdue bill clears the alert", which also asserts "You are fully paid"); TC-15 owns it. No angle is left here: the cancel's own writes are B10 and N3–N5. The id is not reused.

#### TC-46-B14: A bill brought to ₱0.00 by a typed correction also reads "Cancelled"
**Priority** P1 · **Type** Boundary (status) · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** Plain function
- **Action:** treasurer corrects HH-A by `-1800`, "Billed in error".
- **Expected:** December 2026 reads "Cancelled" with ₱0.00 left; never "Paid".
- **Don't assert:** the line text (B2 owns the pattern).

#### TC-46-B15: The cancel dialog requires a reason, and a note for "Waived by the board" or "Other"
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** (v1.2: NG-11 answered)
- **Expected:** with no reason picked, "Cancel bill" shows "Pick a reason." under the reasons and saves nothing; with "Other" and an empty note, "Add a note explaining the correction." shows under the note field and nothing is saved.
- **Don't assert:** focus movement (C11 owns it).

#### TC-46-B16: Raising a cancelled bill back undoes the cancel
**Priority** P2 · **Type** Happy path (decision 5) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** TZ-2
- **Setup:** HH-A3. **Action:** correct by `1800`, "Other", note "ZZ Cancel was a mistake".
- **Expected:** December reads "Unpaid" with ₱1,800.00 due; both lines listed.
- **Don't assert:** the line order (A13).

#### TC-46-B17: Opening balances use "Balance before {month}" with no "bill" in every message
**Priority** P2 · **Type** UI/UX (consistency) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Homeowner. **Tags:** —
- **Setup:** HH-OB9.
- **Expected:** dialog heading "Correct Blk 3 Lot 9's Balance before December 2026"; confirm "Correct Blk 3 Lot 9's Balance before December 2026 by −₱1,800.00? It will be ₱7,200.00."; the phrase "Balance before December 2026 bill" appears nowhere.
- **Don't assert:** the notification (H4 owns it).

#### TC-46-B18: A cancel of a bill already at ₱0.00 is refused `nothingToCancel` and writes nothing
**Priority** P1 · **Type** Negative (copy honesty) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** Control: drop the `nothingToCancel` check → a ₱0.00 line is written, must fail · (v1.1: QR-2) · (v1.2: NG-3 answered)
- **Setup:** HH-A3 (due ₱0.00), `seenAdjustmentCount` 1 (current), new id. **Action:** `adjustBill` with `cancel: true`.
- **Expected:** Refused (RC) with the reason `nothingToCancel` (not `invalid-argument`: the input step passes); no line with amount 0; `adjustmentCount` stays 1; no "Your December 2026 bill was corrected: ₱0.00." notification; no board notification; no `bill.adjusted`.
- **Don't assert:** screen copy (not reachable from the screen, which doesn't offer cancel at ₱0.00: B20).

#### TC-46-B20: A bill already at ₱0.00 offers "Correct this bill" and no "Cancel this bill"
**Priority** P1 · **Type** Negative (UI, NG-3) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** mock-up 46D5 · (v1.2: new, REQ-046 `@r3-new` "Cancel is not offered on a bill already at ₱0.00")
- **Setup:** HH-A3 (December 2026 cancelled). **Action:** open the actions for December 2026 (⋯ at 375 px, row actions from 760 px).
- **Expected:** "Correct this bill" is offered; "Cancel this bill" is not in the menu, the row or the accessibility tree. After a raise of +₱1.00 brings the due above ₱0.00, both are offered again.
- **Don't assert:** whether the menu shows as a one-item menu or a single button.

#### TC-46-B22: A cancel's note document stores `cancel: true`
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up · (v1.2: new, NG-16)
- **Setup:** B2 (HH-A cancelled with "Billed in error", note "ZZ Lot was vacant").
- **Expected:** `billAdjustmentNotes/{id}` holds `cancel: true`, `by` = S-TREAS uid, `byName`, and the note; the line is −180000.
- **Don't assert:** the repeat behaviour (E24 owns it).

#### TC-46-B19: The server accepts a cancel whose due is above 10,000,000 centavos
**Priority** P1 · **Type** Boundary (server) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (direct call). **Tags:** (v1.1: split from B8, QR-7) · Control: apply the limit to cancel → must fail
- **Setup:** HH-OB (due 10,800,000).
- **Expected:** `adjustBill` with `cancel: true` succeeds; the line is −10,800,000.
- **Don't assert:** screen copy (B8).

*(B12, B13 not used: their content is now TC-15-L15 and N10. B21 not used: a `nothingToCancel` refusal can't reach the screen, B18.)*

## C. The form: amount, reason, note

#### TC-46-C1: An empty amount shows the amount error on leaving the field
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function
- **Action:** focus the amount field, leave it empty, tab away.
- **Expected:** "Enter the correction in pesos, not ₱0, with at most 2 decimal places. Use a minus sign to lower the bill." under the field.
- **Don't assert:** the error's colour.

#### TC-46-C2: Every form of zero (0, 0.00, -0, -0.0) is refused with the amount error
**Priority** P1 · **Type** Boundary (zero) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function
- **Expected:** the amount error for each of the four inputs; no "It will be" figure.
- **Don't assert:** that the four are tested in one session.

#### TC-46-C3: "200.555" is refused with the amount error
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function
- **Expected:** the amount error copy (as C1); "Continue" doesn't open the confirm.
- **Don't assert:** rounding to 200.56 (it must not round).

#### TC-46-C4: Centavo amounts parse exactly, without floating point
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Plain function (`parseCorrectionInput`)
- **Expected:** "0.29" → 29, "1.15" → 115, "200.5" → 20050, "-0.07" → −7, "1800.10" → 180010. Each result is an integer.
- **Don't assert:** the function's internal method.

#### TC-46-C5: The smallest correction, −0.01, is accepted
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** confirm "… by −₱0.01? It will be ₱1,799.99."; saved; the line is −1.
- **Don't assert:** notifications (H-block).

#### TC-46-C6: Exactly ₱100,000.00 is accepted on screen
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: screen half; server in C25, QR-7)
- **Action:** HH-A, `100000` and `100000.00`.
- **Expected:** no error; "It will be ₱101,800.00."; "Continue" opens the confirm.
- **Don't assert:** the server (C25).

#### TC-46-C7: ₱100,000.01 is refused with the over-limit message
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function
- **Expected:** "A correction can't be more than ₱100,000.00."
- **Don't assert:** the server (C10).

#### TC-46-C8: 150000 shows "A correction can't be more than ₱100,000.00."
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: kept as the Gherkin example; C7 owns the boundary; P1 → P2, QR-22/QR-28)
- **Expected:** the over-limit copy; typing is kept.
- **Don't assert:** anything C7 asserts beyond the copy.

#### TC-46-C9: An amount both over the limit and below zero shows the over-limit message
**Priority** P2 · **Type** Boundary (check order) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: screen half; server in C26, QR-7)
- **Action:** HH-A, `-150000`.
- **Expected:** "A correction can't be more than ₱100,000.00.", not "That would take the bill below ₱0.00…".
- **Don't assert:** the server (C26).

#### TC-46-C10: The server refuses wrong amounts and wrong types sent directly
**Priority** P1 · **Type** Negative (server guard, CS-3) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** (v1.1: type guards added, SR-18)
- **Action:** `amountCentavos` as 0, 10,000,001, −10,000,001, 150.5, `"200"`, `NaN`, `Infinity`, `-0`, 10,000,000.5, `Number.MAX_SAFE_INTEGER + 2`; a call with **both** `cancel: true` and an amount; and (v1.2, r3 step 2) a call with **neither** `cancel` nor an amount.
- **Expected:** each Refused (RC), `invalid-argument`.
- **Don't assert:** the error message text.

#### TC-46-C11: With no reason picked, "Continue" shows "Pick a reason." and moves focus to the first reason
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** mock-up 46D5 · (v1.1: screen only; C17 owns the server, QR-7) · (v1.2: NG-11 answered; REQ-046 `@r3-new` "No reason picked")
- **Action:** enter `-200`, pick no reason, press "Continue".
- **Expected:** "Pick a reason." appears under the reason group and is announced; focus moves to "Wrong rate" (the first reason); the confirm doesn't open; `-200` and the note are kept.
- **Don't assert:** the announcement wording of a particular screen reader.

#### TC-46-C12: "Other" with an empty note shows "Add a note explaining the correction."
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** that copy under the note field; "Continue" doesn't open the confirm.
- **Don't assert:** focus movement (Q5).

#### TC-46-C13: "Waived by the board" with an empty note shows the same message
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: P1 → P2, QR-28)
- **Expected:** "Add a note explaining the correction."
- **Don't assert:** anything about a resolution reference (decision 3, board question).

#### TC-46-C14: A note of only spaces counts as empty
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function
- **Expected:** "Other" + "   " shows the note-required copy; a direct call with that note is Refused (RC).
- **Don't assert:** whether spaces are trimmed as you type.

#### TC-46-C15: The note counter reads "290/300", and a paste past 300 is cut with a message
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** mock-up 46D5 `noteField` (counter; `maxlength` dropped) · (v1.1: QR-8) · (v1.2: NG-6 answered; REQ-046 `@r3-new` "The note has a visible limit")
- **Action:** type a 290-character note; then paste 40 more characters.
- **Expected:** after typing, the counter under the note reads "290/300"; after the paste, the note holds exactly 300 characters, the counter reads "300/300", and "Notes can be up to 300 characters. The rest wasn't added." shows; typing a further letter adds nothing.
- **Don't assert:** where the counter sits; the announcement (Q26).

#### TC-46-C16: The server refuses an empty note for waived or other
**Priority** P1 · **Type** Negative (server guard) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** —
- **Expected:** `reasonCode: "waived"` and `"other"` with `note: ""` and `"   "` are each Refused (RC), `invalid-argument`.
- **Don't assert:** the message text.

#### TC-46-C17: The server refuses a missing reason or a reason code outside the four
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** (v1.1: missing reason added, QR-7)
- **Action:** `reasonCode: "lateFee"`, and a call with no `reasonCode`.
- **Expected:** both Refused (RC), `invalid-argument`.
- **Don't assert:** the message text.

#### TC-46-C18: Everything typed is kept after any field error
**Priority** P1 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** after the amount, over-limit and note errors in turn, the amount text, the chosen reason and the note text are all still there.
- **Don't assert:** cursor position.

#### TC-46-C19: Errors appear on leaving a field, not while typing
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** typing "200.5" then "5" shows no error until the field loses focus; then the amount error appears.
- **Don't assert:** debounce timing.

#### TC-46-C21: The amount parser accepts and refuses the decided input forms
**Priority** P1 · **Type** Boundary / Negative · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Plain function (`parseCorrectionInput`) · (v1.1: reframed as a parser case, SR-17) · (v1.2: NG-5 answered; REQ-046 `@r3-new` outline; P2 → P1, it is an approved scenario)
- **Action:** `parseCorrectionInput` with each input below.
- **Expected:**

  | Input | Result |
  |---|---|
  | `-200` | −20000 |
  | ` -200 ` (spaces around) | −20000 |
  | `+200` | 20000 |
  | `−200` (U+2212) | −20000 |
  | `-₱200.50` | −20050 |
  | `-1,000` | −100000 |
  | `100,000` | 10000000 |
  | `1,80` | amount error |
  | `.5` | amount error |
  | `2 00` | amount error |
  | `1,8000` | amount error (comma not in an exact group of three) |
  | `₱` alone, `-`, `+` | amount error |

  Every accepted result is an integer.
- **Don't assert:** the pattern's text.

#### TC-46-C22: An over-long amount is capped at 20 characters before the pattern and refused quickly
**Priority** P2 · **Type** Boundary (S8786) · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Plain function · (v1.2: the 20-character cap, NG-5)
- **Action:** a 10,000-character digit string; a 21-character string of digits and commas; "1000000" (7 digits).
- **Expected:** all three refused with the amount or over-limit error; the 10,000-character and 21-character inputs are refused by the length cap, before any pattern runs, and return in under 50 ms (no backtracking).
- **Don't assert:** which of the two errors the 7-digit input gets.

#### TC-46-C23: A note with markup is shown as plain text
**Priority** P2 · **Type** Security (CS-10) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Admin office. **Tags:** —
- **Action:** save note `<img src=x onerror=alert(1)>ZZ`.
- **Expected:** the note line shows the characters literally; no image element is created and no script runs.
- **Don't assert:** escaping in storage.

#### TC-46-C24: "Go back" on the confirm returns to the form with everything kept
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** the form shows the same amount, reason and note; nothing is written.
- **Don't assert:** animation.

#### TC-46-C25: The server accepts exactly 10,000,000 centavos either way
**Priority** P1 · **Type** Boundary (server) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (direct call). **Tags:** (v1.1: split from C6, QR-7)
- **Action:** +10,000,000 on HH-A; −10,000,000 on HH-OB (due 10,800,000).
- **Expected:** both saved.
- **Don't assert:** screen copy.

#### TC-46-C26: The server refuses over-limit-and-below-zero at the input step
**Priority** P2 · **Type** Boundary (check order, server) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** (v1.1: split from C9, QR-7) · Control: swap steps 2 ↔ 6
- **Action:** −15,000,000 on HH-A.
- **Expected:** Refused (RC) with `invalid-argument` (the input step), not the below-zero refusal.
- **Don't assert:** message text.

#### TC-46-C27: The server refuses a note over 300 code points for any reason
**Priority** P1 · **Type** Negative (server guard) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** (v1.1: split from C15, QR-7) · (v1.2: NG-6 answered, `validateNote()`)
- **Action:** a 301-letter note with "Wrong rate"; a note of 300 letters with leading and trailing spaces (trimmed to 300).
- **Expected:** the 301-letter note is Refused (RC), `invalid-argument`; the padded 300-letter note is saved with the trimmed text.
- **Don't assert:** the counting unit for non-Latin text (C28).

#### TC-46-C28: Screen and server count a note with an emoji in code points
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Plain function (`validateNote`) · Control: count UTF-16 units → must fail · (v1.1: SR-16) · (v1.2: NG-6 answered)
- **Action:** a note of 299 letters + one emoji (300 code points, 301 UTF-16 units); then 300 letters + one emoji.
- **Expected:** the first: the counter reads "300/300", the note saves. The second: the box stops at 300 code points (the emoji isn't added) and a direct call with the 301-code-point note is Refused (RC), `invalid-argument`.
- **Don't assert:** how a combined emoji sequence (several code points) is counted.

#### TC-46-C29: The result line follows the parser for the outline's forms
**Priority** P2 · **Type** Boundary (screen) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** (v1.2: new, REQ-046 `@r3-new` outline; one screen check, C21 owns each input)
- **Setup:** HH-A (₱1,800.00 due). **Action:** type `+200`, then `-₱200.50`, then `1,80`, leaving the field each time.
- **Expected:** "It will be ₱2,000.00."; then "It will be ₱1,599.50."; then the amount error and no "It will be" figure.
- **Don't assert:** the other outline rows (C21).

#### TC-46-C30: The correction parser is a thin wrapper over the shared peso core
**Priority** P2 · **Type** Integration (shared helper) · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Plain function (`parsePesoToCentavos`, `parseCorrectionInput`) · Control: a second copy of the format pattern in `corrections.js` that accepts "1,80" → must fail · (v1.2: new, SR3-4)
- **Action:** for each format input of C21, call both `parsePesoToCentavos()` and `parseCorrectionInput()`; also `0`, `0.00`, `100000.01`.
- **Expected:** for every format input the two agree on accept or refuse, and on the centavos when accepted; `0`, `0.00` are accepted by the core but refused by the wrapper with the amount error; `100000.01` is accepted by the core but refused by the wrapper with the over-limit error.
- **Don't assert:** REQ-007's and REQ-008's own wrapper rules (TC-07, TC-08 own them).

*(C20 not used: the result line is Q4.)* **(v1.2)** C14 (spaces only = empty) and C16 now run through `validateNote()`; their expected results are unchanged.

## D. Below zero, credit and paid bills

#### TC-46-D1: A correction below zero is refused with the largest amount allowed
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function (`largestReduction`)
- **Setup:** HH-A1. **Action:** `-1000`.
- **Expected:** "That would take the bill below ₱0.00. The most you can take off is ₱800.00."; nothing saved (no new line for the bill).
- **Don't assert:** whether the check runs on blur or on Continue.

#### TC-46-D2: Taking off exactly the largest amount is accepted
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Control: `<=` vs `<`
- **Setup:** HH-A1. **Action:** `-800`.
- **Expected:** saved; the bill's due is ₱0.00 (`adjustedCentavos` −180000).
- **Don't assert:** the status word (B14 owns it).

#### TC-46-D3: One centavo more than the largest is refused
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Control: `<=` vs `<`
- **Action:** `-800.01` on HH-A1.
- **Expected:** the below-zero copy naming ₱800.00; nothing saved.
- **Don't assert:** the server (D4).

#### TC-46-D4: The server refuses a below-zero correction sent directly
**Priority** P1 · **Type** Negative (server guard) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** —
- **Action:** −100,000 centavos on HH-A1 (due 80,000).
- **Expected:** Refused (RC).
- **Don't assert:** the error code name.

#### TC-46-D5: The largest reduction follows every earlier correction
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Plain function
- **Expected:** after −1,000 then +300 on ₱1,800.00, the largest reduction is ₱1,100.00; after +200 on a fresh ₱1,800.00 bill, ₱2,000.00.
- **Don't assert:** —

#### TC-46-D6: Lowering a paid bill leaves "₱200.00 credit" in the summary
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** HH-A2. **Action:** treasurer corrects −200.
- **Expected:** the statement summary reads "₱200.00 credit"; December reads "Paid".
- **Don't assert:** stored `paidCentavos` (A5 owns it).

#### TC-46-D7: That credit pays the next bill, oldest first
**Priority** P1 · **Type** Integration (REQ-009 decision 2) · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner. **Tags:** TZ-2 · cross-reference TC-09 credit cases · (v1.1: pinned to REQ-009 wording, QR-21)
- **Setup:** D6, then January 2027 billed ₱1,800.00 (clock Jan 1, 2027 09:00 Manila).
- **Expected:** January 2027 reads "Partly paid" with "₱1,600.00 left" (REQ-009's partly-paid wording); the summary shows no credit.
- **Don't assert:** the dashboard.

#### ~~TC-46-D8: A correction never changes the household's paid total~~ — **Retired in v1.1**
**Reason:** duplicate of A5, which owns "`paidCentavos` unchanged" (QR-22). The id is not reused.

#### TC-46-D9: Raising a paid bill reads "Partly paid · ₱200.00 left"
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner. **Tags:** TZ-2
- **Setup:** HH-A2 (today Dec 8). **Action:** +200.
- **Expected:** December 2026 reads "Partly paid · ₱200.00 left".
- **Don't assert:** the line text (A8).

#### TC-46-D10: A correction leaves the "awaiting approval" amount unchanged
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-PILAR). **Tags:** —
- **Setup:** HH-P (₱500.00 pending). **Action:** treasurer corrects December −200.
- **Expected:** the dashboard still shows "₱500.00 awaiting approval"; `pendingCentavos` unchanged.
- **Don't assert:** the balance (A17 pattern).

#### TC-46-D11: Cancelling a fully paid bill turns the payment into credit
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner. **Tags:** (v1.2: NG-4 answered; the status word moved to D12)
- **Setup:** HH-A2. **Action:** treasurer cancels December.
- **Expected:** the summary reads "₱1,800.00 credit"; `balanceCentavos` −180000.
- **Don't assert:** the period's status word (D12).

#### TC-46-D12: A paid bill that is then cancelled reads "Cancelled", never "Paid"
**Priority** P1 · **Type** Integration (status word, end-to-end) · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (linked member of HH-A2); Treasurer (S-TREAS) makes the cancel. **Tags:** rule owned by TC-09-C11 · (v1.2: new, NG-4; REQ-046 `@r3-new` "Cancelling a bill that was already paid")
- **Setup:** HH-A2 (December ₱1,800.00, fully paid). **Action:** treasurer cancels December with "Billed in error"; the homeowner opens Dues & Payments.
- **Expected:** December reads "Cancelled", not "Paid"; the summary shows "₱1,800.00 credit".
- **Don't assert:** the staff statement's rendering (TC-09-C11 owns the rule at the lower layer).

## E. Repeats, stale dialogs and concurrency (one bill)

#### TC-46-E1: Pressing "Save correction" twice quickly saves one correction
**Priority** P1 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** exactly one `billAdjustments` line for the bill; `adjustmentCount` 1.
- **Don't assert:** how many requests the browser sent.

#### TC-46-E2: While saving, the button reads "Saving…" and both buttons are disabled
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: slow the function
- **Expected:** "Saving…"; "Save correction" and "Go back" both disabled until the result returns.
- **Don't assert:** a spinner.

#### TC-46-E3: Saving again after a lost reply shows "Correction saved." and no stale message
**Priority** P1 · **Type** Data integrity (retry) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: dropped reply (discard the response after commit)
- **Action:** the first save commits and its reply is discarded; press "Save correction" again (same id).
- **Expected:** "Correction saved."; exactly one line; "This bill was changed since you opened it." is not shown.
- **Don't assert:** the screen shown between the two presses (S1 owns the unknown-outcome copy).

#### TC-46-E4: The retry writes nothing more
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Staging note
- **Setup:** E3.
- **Expected:** one notification per linked person, one per board member, one `bill.adjusted`; household totals moved once; `adjustmentCount` 1.
- **Don't assert:** the retry's response time.

#### TC-46-E5: A retry still returns the saved correction after another treasurer corrected the bill in between
**Priority** P1 · **Type** Data integrity (check order: 3 before 4) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** Staging note · Control: swap steps 3 ↔ 4
- **Setup:** S-TREAS saves −200 (reply lost); S-TREAS-2 corrects +100; S-TREAS retries.
- **Expected:** "Correction saved."; S-TREAS's line exists once; no stale copy; `adjustedCentavos` = −10000.
- **Don't assert:** S-TREAS-2's toast.

#### TC-46-E6: A retry still returns the saved correction after the month closed in between
**Priority** P1 · **Type** Data integrity (check order: 3 before 5) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** TZ-2 · Staging note (seed `closed: true` after the first commit) · Control: swap steps 3 ↔ 5
- **Expected:** "Correction saved."; no save-error copy; the closed month's document unchanged by the retry.
- **Don't assert:** how the month was closed.

#### TC-46-E7: A retry after the role was removed is refused
**Priority** P1 · **Type** Security (check order: 1 before 3) · **Layer** TBD — QE · **Writes** No
**Role:** S-TREAS-R. **Tags:** L-004 · Control: swap steps 1 ↔ 3
- **Expected:** "You no longer have permission to correct bills."; the retry writes nothing (the first line stays).
- **Don't assert:** the first save's notifications.

#### TC-46-E8: Reusing an id with a different amount is refused `already-exists`
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** (v1.2: NG-13 answered; the screen copy is E22)
- **Setup:** id X saved at −200. **Action:** same id X, −300.
- **Expected:** Refused (RC), `already-exists`; the original line and note document unchanged; no second line, notification or audit entry.
- **Don't assert:** the screen copy (E22).

#### TC-46-E9: Reusing another treasurer's id is refused, judged by the note document's `by`
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Second treasurer (direct call). **Tags:** Control: repeat check ignores `note.by` → returns saved, must fail · (v1.1: concrete, QR-13) · (v1.2: NG-13, NG-17 answered)
- **Setup:** id X saved by S-TREAS (note document `by` = S-TREAS). **Action:** S-TREAS-2 sends id X with the same bill and amount.
- **Expected:** Refused (RC), `already-exists`; never "returns saved"; the response doesn't echo the existing line.
- **Don't assert:** the screen copy (E22 pattern).

#### TC-46-E10: Reusing an id for a different bill is refused `already-exists`
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** (v1.2: NG-13 answered)
- **Expected:** Refused (RC), `already-exists`; nothing written to either bill.
- **Don't assert:** the screen copy.

#### TC-46-E11: An id starting "adj_" or not 20 characters is refused
**Priority** P1 · **Type** Negative (step 2) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** —
- **Action:** `adj_2026-12_1_xyz…`, a 19-character and a 21-character id.
- **Expected:** each Refused (RC), `invalid-argument`.
- **Don't assert:** the message.

#### TC-46-E12: A bill changed while the dialog was open shows the stale message and saves nothing
**Priority** P1 · **Type** Stale reference · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, Second treasurer. **Tags:** Staging note: two sessions
- **Expected:** "This bill was changed since you opened it. Reload to see the latest, then correct it again."; Refused (RC) for S-TREAS's id.
- **Don't assert:** the reload control (E14).

#### TC-46-E13: The stale check sees a bill corrected and reversed back to the same figure
**Priority** P1 · **Type** Stale reference (`adjustmentCount`) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, Second treasurer. **Tags:** Control: remove the `adjustmentCount` raise
- **Setup:** S-TREAS opens the dialog; S-TREAS-2 corrects −200 then +200 (adjusted back to 0).
- **Expected:** S-TREAS gets the stale copy; Refused (RC).
- **Don't assert:** —

#### TC-46-E14: After a stale refusal, "Reload" closes the dialog, reloads the statement, and a new correction saves
**Priority** P2 · **Type** Usability (recovery) / Navigation · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** mock-up 46D2 · (v1.1: QR-25) · (v1.2: NG-11 answered)
- **Expected:** the stale alert has a button labelled "Reload"; pressing it closes the dialog and reloads the statement, which shows the current due; reopening "Correct this bill" and saving a new correction succeeds (new id).
- **Don't assert:** whether the dialog reopens by itself (REQ-046: the treasurer reopens it).

#### TC-46-E15: Ten parallel calls with one id create one line
**Priority** P1 · **Type** Concurrency (CS-8) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** one line; the other nine calls return the saved correction; totals moved once; one notification per person.
- **Don't assert:** which call committed.

#### TC-46-E16: Two treasurers each sending −500 with the same seen count: one saves, the other is stale
**Priority** P1 · **Type** Concurrency (stale) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** Control: disable the stale check → both save (the case must then fail) · (v1.1: split, SR-9)
- **Setup:** HH-A; both send `seenAdjustmentCount` 0, different ids.
- **Expected:** one line; the other call refused with the stale copy; due ₱1,300.00.
- **Don't assert:** which treasurer wins.

#### TC-46-E17: A correction and a payment approval on the same household at once leave consistent totals
**Priority** P1 · **Type** Concurrency (REQ-012) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** —
- **Expected:** `balanceCentavos`, `openBills` and `oldestUnpaidDue` equal a fresh `summariseOpenBills()` over the final bills and `paidCentavos`.
- **Don't assert:** the order the two committed.

#### TC-46-E18: A correction during the next billing run for the same household leaves consistent totals
**Priority** P2 · **Type** Concurrency (REQ-008) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note
- **Expected:** as E17.
- **Don't assert:** the run's progress.

#### TC-46-E19: A correction and a void on the same household at once leave consistent totals
**Priority** P2 · **Type** Concurrency (REQ-014) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** cross-reference TC-14 H11, H12
- **Expected:** as E17.
- **Don't assert:** void-side outcomes (TC-14).

#### TC-46-E20: A single correction while a bulk run of that period is running stays consistent
**Priority** P2 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** Staging note · (v1.2: NG-14 answered, allowed; REQ-046 `@r3-new` scenario)
- **Expected:** the single correction saves (no "running" refusal for a single correction); the bill's `adjustedCentavos` equals the sum of its lines; the bill has at most one line from the run; if the single correction landed first, the run's below-zero check used the new due (it is in `skipped[]` if the result would go below zero).
- **Don't assert:** the progress count (K32).

#### TC-46-E21: The same treasurer's second tab gets the stale message after the first tab saved
**Priority** P2 · **Type** Stale reference · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** the stale copy in the second tab (different id); one line.
- **Don't assert:** the first tab's state.

#### TC-46-E22: After a lost reply, editing the amount and saving never makes a second correction unseen
**Priority** P1 · **Type** Data integrity (copy honesty) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: dropped reply · Control: make a new id after an unknown outcome → a second line is saved, must fail · (v1.1: QR-10, SR-15) · (v1.2: NG-13, NG-15 answered; REQ-046 `@r3-new` "Changing the amount after an unconfirmed save")
- **Action:** save −200 (commits, reply lost); the screen shows "We couldn't confirm the correction was saved. Try again: it won't be saved twice."; change −200 to −300; press "Save correction".
- **Expected:** the request carries the **same** `adjustmentId`; it is refused `already-exists` and the screen shows "This bill was changed since you opened it. Reload to see the latest, then correct it again." with "Reload"; exactly one line for the bill (−200); "Nothing was changed" is never shown; after "Reload" the statement shows the −200 line.
- **Don't assert:** request timings.

#### TC-46-E23: Pressing "Cancel bill" twice quickly saves one cancel
**Priority** P1 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: QR-1)
- **Setup:** HH-A. **Action:** double-tap "Cancel bill".
- **Expected:** exactly one line (−₱1,800.00); `adjustmentCount` 1; "Saving…" and both buttons disabled while in flight.
- **Don't assert:** request count.

#### TC-46-E24: Retrying a cancel after a lost reply returns the saved cancel, with no stale message
**Priority** P1 · **Type** Data integrity (retry) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: dropped reply · Control: repeat key ignores `cancel`, or `nothingToCancel` checked before step 3 → must fail · (v1.1: QR-1, SR-2) · (v1.2: NG-16 answered; REQ-046 `@r3-new` scenario)
- **Action:** cancel commits; reply discarded (the screen shows the unknown-outcome copy); press "Cancel bill" again (same id).
- **Expected:** "Correction saved."; exactly one line (−₱1,800.00); no stale copy; no `nothingToCancel` refusal although the due is now ₱0.00; no ₱0.00 line; one notification per person.
- **Don't assert:** the copy between the presses (S1 pattern).

#### TC-46-E25: A cancel retry still returns the saved cancel after another treasurer's raise
**Priority** P1 · **Type** Data integrity (check order) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** Control: swap steps 3 ↔ 4 · (v1.2: NG-16 answered)
- **Setup:** S-TREAS cancels HH-A (reply lost); S-TREAS-2 raises +100; S-TREAS retries.
- **Expected:** "Correction saved."; S-TREAS's cancel line exists once; no stale copy; due ₱100.00.
- **Don't assert:** S-TREAS-2's toast.

#### TC-46-E26: The same id sent as a cancel and then with an amount (or the reverse) is refused `already-exists`
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** (v1.2: NG-13, NG-16 answered)
- **Action:** id X as a cancel, then id X with −200; separately, id Y with −200, then id Y as a cancel.
- **Expected:** each second call Refused (RC), `already-exists`; the first line and its note document unchanged; nothing else written.
- **Don't assert:** screen copy.

#### TC-46-E27: Ten parallel cancels with one id create one line
**Priority** P1 · **Type** Concurrency (CS-8) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.2: NG-16 answered)
- **Expected:** one line (−₱1,800.00); the other nine calls return the saved cancel (none `nothingToCancel`); no ₱0.00 line; totals moved once.
- **Don't assert:** which call committed.

#### TC-46-E28: An existing id whose note document is missing is refused `already-exists`, never "returns saved"
**Priority** P2 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** Staging note: seed a line without a note document · Control: treat a missing note document as a match → must fail · (v1.1: SR-1) · (v1.2: NG-17 answered)
- **Expected:** Refused (RC), `already-exists`; nothing written (no note document created for the seeded line); the response doesn't echo the existing line.
- **Don't assert:** the reconciliation alert for the seeded line (P16).

#### TC-46-E29: Two −1,000 corrections racing on ₱1,800.00 never take the bill below zero
**Priority** P1 · **Type** Concurrency (isolation) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** Control: read the bill outside the transaction → both save and due goes below zero (the case must then fail) · (v1.1: split from E16, SR-9)
- **Setup:** HH-A; both treasurers read `adjustmentCount` 0 and send −100,000 centavos with different ids at the same moment.
- **Expected:** one line; the other refused (stale or below zero); due ₱800.00; `adjustedCentavos` never below −180000.
- **Don't assert:** which refusal the loser gets.

#### TC-46-E30: After a success, a second correction from the same statement gets a new id and is saved as its own line
**Priority** P1 · **Type** Data integrity (id lifetime) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** Control: keep the old `adjustmentId` after a success → the second save "returns saved" and writes nothing, must fail · (v1.2: new, NG-15 id lifetime)
- **Setup:** HH-A (₱1,800.00). **Action:** correct −200 ("Correction saved."); without reloading, open "Correct this bill" again and save −100.
- **Expected:** the two requests carry different `adjustmentId`s; two lines (−200, −100); due ₱1,500.00; `adjustmentCount` 2.
- **Don't assert:** the id's characters.

## F. Roles and rules

#### TC-46-F1: From their own household's statement, no correction reaches the server and nothing is written
**Priority** P1 · **Type** Security (decision 6) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS on HH-T). **Tags:** Staging note: emulator request log · (v1.2 review fix PB-5: the statement display, the copy and "no dialog", is TC-09-I13's; this case keeps only the write side) · NG-20 doesn't affect it
- **Action:** S-TREAS opens HH-T's statement and uses every control offered on December 2026.
- **Expected:** no `adjustBill` call is made from the page; HH-T's bill keeps `adjustedCentavos` and `adjustmentCount`; no `billAdjustments` or `billAdjustmentNotes` document exists for HH-T; no notification or `bill.adjusted` entry is written.
- **Don't assert:** the refusal copy or how it is reached (TC-09-I13); the server refusal of a direct call (F2).

#### TC-46-F2: The function refuses the treasurer's own household sent directly
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS, direct call). **Tags:** Control: remove the own-household check
- **Expected:** `adjustBill` with an amount and with `cancel: true` for HH-T's bill: each Refused (RC).
- **Don't assert:** the error code name.

#### TC-46-F3: Another treasurer corrects the treasurer's household
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Second treasurer (S-TREAS-2). **Tags:** —
- **Action:** HH-T December −200 "Wrong rate".
- **Expected:** saved; "Correction saved."; HH-T shows "Corrected: −₱200.00 (Wrong rate)".
- **Don't assert:** notifications (H-block).

#### TC-46-F4: A treasurer linked to the household after opening the dialog is refused at save
**Priority** P2 · **Type** Stale reference · **Layer** TBD — QE · **Writes** No
**Role:** S-TREAS-2. **Tags:** Staging note
- **Setup:** dialog open on HH-M; S-TREAS-2 is then linked to HH-M.
- **Expected:** the own-household copy; Refused (RC).
- **Don't assert:** how the link was made.

#### TC-46-F5: Role removed while the dialog is open: "You no longer have permission to correct bills."
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** S-TREAS-R. **Tags:** mock-up 46D2 · (v1.1: screen only; F6 owns the server, QR-7)
- **Expected:** that copy; the form returns with typing kept; "Continue" disabled.
- **Don't assert:** the stored records (F6).

#### TC-46-F6: A stale treasurer claim without `staff/{uid}` is refused
**Priority** P1 · **Type** Security (L-004) · **Layer** TBD — QE · **Writes** No
**Role:** S-TREAS-R with an unexpired token. **Tags:** —
- **Expected:** `adjustBill` Refused (RC), `permission-denied`; `startBulkAdjustment` and `continueBulkAdjustment` Refused (RC-B).
- **Don't assert:** token refresh behaviour.

#### TC-46-F7: The admin office sees corrections and notes read-only with no controls
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** —
- **Setup:** HH-A after A2.
- **Expected:** the correction line, the note line and "Only the treasurer can correct bills."; no "Correct this bill" or "Cancel this bill" (not even disabled).
- **Don't assert:** layout.

#### TC-46-F8: The function refuses the admin office
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Admin office (direct call). **Tags:** —
- **Expected:** `adjustBill` (amount and cancel) Refused (RC), `permission-denied`.
- **Don't assert:** message text.

#### TC-46-F9: The board sees the correction in the Activity log and no correction control anywhere
**Priority** P1 · **Type** Security (decision 4) · **Layer** TBD — QE · **Writes** No
**Role:** Board (S-BOARD). **Tags:** —
- **Expected:** "ZZ Carmela Cruz (Treasurer) corrected the December 2026 bill of Blk 5 Lot 1 by −₱200.00" in the Activity log; no correction control on any board screen.
- **Don't assert:** the log's layout (TC-06).

#### TC-46-F10: The board's reads of a household's corrections and notes are refused
**Priority** P1 · **Type** Security (rules) · **Layer** TBD — QE · **Writes** No
**Role:** Board. **Tags:** —
- **Expected:** get of `billAdjustments/{id}` (HH-A) and of `billAdjustmentNotes/{id}` each refused with `permission-denied`.
- **Don't assert:** list queries (F26).

#### TC-46-F11: The function refuses the board
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Board (direct call). **Tags:** —
- **Expected:** `adjustBill` Refused (RC), `permission-denied`.
- **Don't assert:** message text.

#### TC-46-F12: The homeowner's statement has no correction controls
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Expected:** no "Correct this bill", "Cancel this bill" or overflow menu offering them on any period.
- **Don't assert:** the correction line (TC-09-C8).

#### TC-46-F13: The function refuses a homeowner
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (direct call, own household). **Tags:** —
- **Expected:** `adjustBill` Refused (RC), `permission-denied`.
- **Don't assert:** message text.

#### TC-46-F14: The function refuses a guard and a signed-in stranger
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** S-GUARD, U-STRANGER (direct calls). **Tags:** —
- **Expected:** each Refused (RC), `permission-denied`.
- **Don't assert:** message text.

#### TC-46-F15: Firestore refuses every client write to corrections, notes, runs, periods, bills and totals
**Priority** P1 · **Type** Security (rules matrix) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, Admin office, Board, Homeowner, Guard. **Tags:** —
- **Expected:** create, update and delete each refused with `permission-denied` on `billAdjustments`, `billAdjustmentNotes`, `billAdjustmentRuns`, `billAdjustmentPeriods` (and `billAdjustmentRunNotes` if NG-10 adds it), `bills`, the `households` totals fields and `monthlyTotals`, for all five roles (treasurer included). Each refusal is asserted explicitly, not inferred from "nothing changed".
- **Don't assert:** reads (F26).

#### TC-46-F16: A homeowner reads their household's lines but not the notes
**Priority** P1 · **Type** Security (privacy) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Expected:** get of `billAdjustments/{id}` for HH-A succeeds; get of `billAdjustmentNotes/{id}` refused with `permission-denied`.
- **Don't assert:** list queries (F26).

#### TC-46-F17: A homeowner can't read another household's lines
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** U-MARIA. **Tags:** —
- **Expected:** get of an HH-A `billAdjustments/{id}` refused with `permission-denied`.
- **Don't assert:** —

#### ~~TC-46-F18: The homeowner's statement shows the reason, never the note~~ — **Retired in v1.2**
**Reason:** REQ-009 r7 now owns the rule ("Staff note vs homeowner", data: "The homeowner's page never asks for notes"); TC-09-C8 (reason shown, no "Note:" text) and TC-09-J12 (no note request in the page's network) test it once. F16 here keeps the rules refusal. The id is not reused.

#### TC-46-F19: Run records and periods are readable by treasurer and board only, and hold no note
**Priority** P2 · **Type** Security (rules) · **Layer** TBD — QE · **Writes** No
**Role:** all five. **Tags:** (v1.1: QR-4) · (v1.2: NG-10 answered; the run-note document's rules are K23)
- **Expected:** `billAdjustmentRuns` and `billAdjustmentPeriods` get and list allowed for treasurer and board; refused for admin office, homeowner and guard. A `billAdjustmentRuns` document read by the board has no `note` field (any name holding the note text).
- **Don't assert:** `billAdjustmentRunNotes` (K23).

#### TC-46-F20: An unauthenticated client can read none of the collections
**Priority** P2 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** none (signed out). **Tags:** —
- **Expected:** get and list on `billAdjustments`, `billAdjustmentNotes`, `billAdjustmentRuns`, `billAdjustmentPeriods` each refused.
- **Don't assert:** —

#### TC-46-F21: A removed member with an unexpired token can't read the household's lines
**Priority** P2 · **Type** Security (L-004) · **Layer** TBD — QE · **Writes** No
**Role:** U-FORMER. **Tags:** —
- **Expected:** get of an HH-A `billAdjustments/{id}` refused (the rule checks `members/...`, not the token).
- **Don't assert:** —

#### TC-46-F22: An opening credit line offers no correction controls
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: screen half; F27 owns the server, QR-7)
- **Setup:** HH-OC.
- **Expected:** the "Credit before …" line has no "Correct this bill" or "Cancel this bill".
- **Don't assert:** the server (F27).

#### TC-46-F23: A missing bill id is refused
**Priority** P3 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** (v1.1: RC only, SR-23)
- **Expected:** Refused (RC).
- **Don't assert:** which step refuses (1 or 4, build-dependent).

#### TC-46-F24: A deactivated household's bill can be corrected; no homeowner is notified, the board is
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; Board. **Tags:** —
- **Setup:** HH-D.
- **Expected:** saved; no homeowner notification refers to the id; each board member gets the board notification.
- **Don't assert:** the board notification's text (H6).

#### TC-46-F25: Staff whose role was removed can't read notes or lines with an unexpired token
**Priority** P1 · **Type** Security (L-004) · **Layer** TBD — QE · **Writes** No
**Role:** S-ADMIN-R, S-TREAS-R. **Tags:** (v1.1: QR-15)
- **Setup:** role removed (`staff/{uid}` deleted); token still valid.
- **Expected:** get of `billAdjustmentNotes/{id}` and of `billAdjustments/{id}` refused with `permission-denied` for both.
- **Don't assert:** screen behaviour.

#### TC-46-F26: The read rules matrix: get and list per principal, and a homeowner list without a household filter refused
**Priority** P1 · **Type** Security (rules matrix) · **Layer** TBD — QE · **Writes** No
**Role:** treasurer, treasurer linked to HH-T, admin office, board, homeowner of HH-A, homeowner of HH-M, guard, stranger, unauthenticated, former member with a live token. **Tags:** (v1.1: SR-14) · (v1.2: NG-10 answered, run-note row added)
- **Expected:** for each of `billAdjustments`, `billAdjustmentNotes`, `billAdjustmentRuns`, `billAdjustmentPeriods`, `billAdjustmentRunNotes` × each principal × get and list, the outcome matches the REQ's rules line (lines: household members, treasurer, admin office; notes and run notes: treasurer, admin office; runs and periods: treasurer, board), each allowed or refused explicitly; client writes to all five refused. A homeowner's list of `billAdjustments` filtered by `householdId == HH-A` succeeds; the same list with no filter, or filtered by HH-M, is refused. The treasurer linked to HH-T may still **read** HH-T's lines (decision 6 refuses writing, not reading).
- **Don't assert:** writes (F15).

#### TC-46-F27: The server refuses a correction of an opening credit
**Priority** P2 · **Type** Negative (server) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** (v1.1: split from F22, QR-7)
- **Expected:** `adjustBill` on HH-OC's `openingCredit` record (amount and cancel) Refused (RC).
- **Don't assert:** the step that refuses.

#### TC-46-F28: A caller whose token says treasurer but whose `staff/{uid}` says board is refused by every correction callable
**Priority** P1 · **Type** Security (role, MF-1) · **Layer** TBD — QE · **Writes** No
**Role:** S-MISMATCH (claim `treasurer`, `staff/{uid}` role `board`; direct calls). **Tags:** Staging note: set the custom claim and the staff document separately · Control: check the claim only → must fail · (v1.2 review fix SA-9 (b); the shared role helper's own matrix is TC-02's)
- **Action:** call `adjustBill` (amount and `cancel`), `startBulkAdjustment` and `continueBulkAdjustment` (on a stopped run).
- **Expected:** each Refused (RC or RC-B), `permission-denied`; nothing written.
- **Don't assert:** message text. `billHousehold` with the same caller is TC-08's (its callable).

## G. Which month a correction counts in (L-008, decision 11)

#### TC-46-G1: A correction made Jan 4, 2027 counts in January's month total
**Priority** P1 · **Type** Integration (C1) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** TZ-2 · Lane: exclusive — asserts `monthlyTotals/2027-01` · (v1.1: owns January; G2 owns December, QR-22)
- **Setup:** clock Jan 4, 2027 10:00 Manila. **Action:** HH-A December −200.
- **Expected:** the line's `monthMade` is 2027-01; `monthlyTotals/2027-01.adjustedCentavos` is 20000 lower than before.
- **Don't assert:** December's document (G2).

#### TC-46-G2: December's month total is not changed by a January correction, open or closed
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** TZ-2 · Lane: exclusive — asserts `monthlyTotals/2026-12`
- **Setup:** as G1, run twice: `monthlyTotals/2026-12.closed` false, then true.
- **Expected:** `monthlyTotals/2026-12` is identical before and after the correction in both runs.
- **Don't assert:** January (G1).

#### TC-46-G3: With December closed at 11:59 PM Dec 31, the save fails and nothing changes
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** TZ-2 · Staging note (seed closed)
- **Setup:** clock Dec 31, 2026 23:59:00 Manila (15:59 UTC); December closed.
- **Expected:** "We couldn't save the correction. Nothing was changed. Try again."; Refused (RC).
- **Don't assert:** retry behaviour (G4).

#### TC-46-G4: A correction saved at 12:00 AM Jan 1, 2027 Manila is dated January
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** TZ-2 · Plain function (`monthOf`) · Control: month from UTC
- **Setup:** clock Jan 1, 2027 00:00:00 Manila (Dec 31 16:00 UTC).
- **Expected:** the line's `monthMade` is 2027-01.
- **Don't assert:** screen date (G16).

#### TC-46-G5: A correction at 11:59:59 PM Dec 31 Manila (December open) is dated December
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** TZ-2 · Plain function · Control: month from UTC
- **Setup:** clock Dec 31, 2026 23:59:59 Manila (15:59:59 UTC).
- **Expected:** `monthMade` is 2026-12.
- **Don't assert:** —

#### TC-46-G6: `monthMade` never comes from the browser
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (direct call). **Tags:** TZ-2 · (v1.1: asserts the stored value only, QR-21)
- **Setup:** server clock Dec 8, 2026; browser clock set to Feb 2027. **Action:** a request carrying an extra `monthMade: "2026-11"`.
- **Expected:** the stored `monthMade` is 2026-12.
- **Don't assert:** whether the extra field is ignored or the call refused.

#### TC-46-G7: After the closed-month refusal, everything typed is kept
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** G3.
- **Expected:** the form shows the same amount, reason and note.
- **Don't assert:** focus.

#### TC-46-G8: In a real close-versus-correction race the closed month's total never changes after its close
**Priority** P2 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Treasurer running `closeMonth`. **Tags:** Blocked — REQ-024 · Staging note (stress run)
- **Expected:** over many runs, either the correction is refused or it lands before the close; `monthlyTotals/2026-12` never changes after `closed` becomes true.
- **Don't assert:** which wins any single run.

#### TC-46-G9: An opening-balance correction is listed and dated in the month it is made
**Priority** P1 · **Type** Happy path (decision 11) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; Homeowner. **Tags:** TZ-2
- **Setup:** HH-OB9, clock Jan 4, 2027. **Action:** −1800, "Billed in error", note.
- **Expected:** "Corrected: −₱1,800.00 (Billed in error)" on the opening line, dated Jan 4, 2027.
- **Don't assert:** month totals (G10).

#### TC-46-G10: An opening-balance correction leaves the month's billed and corrected totals unchanged
**Priority** P1 · **Type** Integration (decision 11) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** TZ-2 · Lane: exclusive — asserts `monthlyTotals/2027-01` · Control: count openings in `monthlyTotals`
- **Setup:** G9.
- **Expected:** `monthlyTotals/2027-01.billedCentavos` and `adjustedCentavos` identical before and after.
- **Don't assert:** the line (G9).

#### TC-46-G13: The first correction of a month with no month-total document yet is saved
**Priority** P2 · **Type** Boundary (not set vs closed) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** TZ-2 · (v1.1: TZ-2 added, QR-16)
- **Setup:** clock Jan 1, 2027 09:00 Manila; no `monthlyTotals/2027-01` document.
- **Expected:** saved; `monthlyTotals/2027-01` now exists with `adjustedCentavos` equal to the line; `closed` is not true.
- **Don't assert:** other fields of the new document.

#### TC-46-G14: An opening-balance correction is refused in a closed month too
**Priority** P3 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** TZ-2 · (v1.1: TZ-2 added, QR-16)
- **Setup:** clock Dec 31, 2026 23:59 Manila; December closed; HH-OB9.
- **Expected:** the save-error copy; Refused (RC) (step 5 applies to every bill kind).
- **Don't assert:** —

#### TC-46-G15: The billing run's finish doesn't erase corrections already made in its month
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** TZ-2 · Lane: exclusive — asserts `monthlyTotals/2027-01` · Control: whole-document set at the run's finish → must fail · (v1.1: SR-5) · (v1.2: NG-19 answered by REQ-008 r7 "Finishing a run keeps corrections already counted in its month"; runs with TC-08's D-block finish cases)
- **Setup:** clock Jan 1, 2027 09:00 Manila. Correct HH-A December by −200, so `monthlyTotals/2027-01.adjustedCentavos` = −20000.
- **Action:** start and finish the January 2027 billing run.
- **Expected:** `monthlyTotals/2027-01.adjustedCentavos` is still −20000, and `billedCentavos` equals the run's sum.
- **Don't assert:** other fields of the document.

#### TC-46-G18: `adjustBill` changes only `adjustedCentavos` in the month total
**Priority** P1 · **Type** Data integrity (field-only write) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** TZ-2 (review, PB-10) · Lane: exclusive — asserts `monthlyTotals/2026-12` · Control: `adjustBill` writes the whole document → must fail · (v1.2: new, SR3-1)
- **Setup:** seed `monthlyTotals/2026-12` with `billedCentavos` 112140000, `duesCentavos` 5000000, `adjustedCentavos` −10000 and an unrelated field `zzMarker: "keep"`. Clock Dec 20, 2026.
- **Action:** correct HH-A December by −200.
- **Expected:** `adjustedCentavos` −30000; `billedCentavos`, `duesCentavos` and `zzMarker` unchanged.
- **Don't assert:** `closed` (G3).

#### TC-46-G19: The bulk finish changes only `adjustedCentavos` in the month total
**Priority** P1 · **Type** Data integrity (field-only write) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** SEED-623 · Lane: exclusive — asserts `monthlyTotals/2026-12` · Control: whole-document set at the bulk finish → must fail · (v1.2: new, SR3-1)
- **Setup:** as G18, before a bulk run of December by −200 that corrects 623 bills.
- **Action:** run it to the finish.
- **Expected:** `adjustedCentavos` = −10000 + (−20000 × 623); `billedCentavos`, `duesCentavos` and `zzMarker` unchanged.
- **Don't assert:** that the total is written once (K6, K28).

#### TC-46-G20: A late bill in the month it is made writes one month-total update holding both increments
**Priority** P1 · **Type** Data integrity (field-only write) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** TZ-2 (review, PB-10) · Lane: exclusive — asserts `monthlyTotals/2026-12` · Control: two writes to the same document in one transaction, or a whole-document set → must fail · (v1.2: new, NG-1, SR3-5)
- **Setup:** clock Dec 20, 2026 Manila; run 2026-12_1 (−200 each) completed; `monthlyTotals/2026-12` seeded as G18 plus the run's total.
- **Action:** bill HH-L late for December 2026 (₱1,800.00).
- **Expected:** in one transaction, `billedCentavos` rises by 180000 and `adjustedCentavos` by −20000; `duesCentavos` and `zzMarker` unchanged. (Under the emulator: the transaction's write set holds one update for `monthlyTotals/2026-12`.)
- **Don't assert:** the other month's case (M15 owns a later `monthMade`).

#### TC-46-G16: The correction line's date shows in Manila on a browser in another zone
**Priority** P2 · **Type** Boundary (dates on screen) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Homeowner. **Tags:** TZ-2 · (v1.1: QR-16)
- **Setup:** clock Jan 1, 2027 00:30 Manila (Dec 31 08:30 PST); browser in America/Los_Angeles.
- **Action:** correct HH-A December by −200.
- **Expected:** the line reads dated "Jan 1, 2027" on both statements, not Dec 31, 2026.
- **Don't assert:** the time of day, if shown.

#### TC-46-G17: A bulk run finishing into a month already closed never changes that month
**Priority** P2 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** TZ-2 · Staging note (seed `closed: true` by the Admin SDK) · (v1.1: QR-12) · (v1.2 review fix PB-2: **unblocked, Planned**: the seed needs no `closeMonth`, and it tests the bulk finish, a writer TC-08-I33 doesn't cover)
- **Setup:** bulk run started Dec 31, 2026 (`monthMade` 2026-12), stopped; December then closed (seeded, as REQ-024 would refuse it).
- **Action:** continue the run on Jan 2, 2027 until it finishes.
- **Expected (every reading):** `monthlyTotals/2026-12` never changes after `closed` became true.
- **Don't assert:** whether the finish is refused or redirected (REQ-024 decides the copy and the path).

*(G11, G12 not used.)*

## H. Notifications and activity log (one bill)

#### TC-46-H1: Each linked person gets "Your December 2026 bill was corrected: −₱200.00."
**Priority** P1 · **Type** Integration (REQ-011) · **Layer** TBD — QE · **Writes** Yes
**Role:** U-CARLO, U-CARLA. **Tags:** —
- **Expected:** two notifications with that text, ids `{eventCode}_{adjustmentId}_{uid}`, one per person.
- **Don't assert:** the bell badge styling.

#### TC-46-H2: The homeowner notification opens Dues & Payments
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** tapping it opens Dues & Payments (link `dues`), with the Dues & Payments menu item highlighted.
- **Don't assert:** scroll position.

#### TC-46-H3: A raise is notified with "+₱200.00"
**Priority** P2 · **Type** UI/UX · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Expected:** "Your December 2026 bill was corrected: +₱200.00."
- **Don't assert:** the sign character beyond Q16.

#### TC-46-H4: An opening-balance correction notifies "Your Balance before December 2026 was corrected: −₱1,800.00."
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** U-OLGA. **Tags:** —
- **Setup:** G9.
- **Expected:** that exact text, one notification.
- **Don't assert:** link (H2).

#### TC-46-H5: Former members and other households get no notification
**Priority** P1 · **Type** Security (privacy) · **Layer** TBD — QE · **Writes** Yes
**Role:** U-FORMER, U-MARIA. **Tags:** —
- **Expected:** no notification with the correction's id exists for either.
- **Don't assert:** —

#### TC-46-H6: Every board member gets the single-correction board notification
**Priority** P1 · **Type** Integration (decision 7) · **Layer** TBD — QE · **Writes** Yes
**Role:** S-BOARD, S-BOARD-2. **Tags:** —
- **Expected:** each gets exactly one "ZZ Carmela Cruz corrected Blk 5 Lot 1's December 2026 bill by −₱200.00 (Wrong rate)."
- **Don't assert:** destination (H14).

#### TC-46-H7: No notification document carries the note
**Priority** P1 · **Type** Security (privacy, CS-14) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Expected:** the note text appears in no field of any homeowner or board notification written by the correction.
- **Don't assert:** —

#### TC-46-H8: Only current board members get the board notification
**Priority** P2 · **Type** Security · **Layer** TBD — QE · **Writes** Yes
**Role:** S-BOARD-X, S-ADMIN, S-TREAS-2, S-GUARD. **Tags:** Lane: exclusive — asserts board notifications for the id
- **Expected:** none of them has a notification for the correction's id.
- **Don't assert:** —

#### TC-46-H9: A cancel notifies "−₱1,800.00" to the household and "(Billed in error)" to the board
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner, Board. **Tags:** —
- **Setup:** B2.
- **Expected:** homeowners: "Your December 2026 bill was corrected: −₱1,800.00."; board: "ZZ Carmela Cruz corrected Blk 5 Lot 1's December 2026 bill by −₱1,800.00 (Billed in error)."
- **Don't assert:** —

#### TC-46-H10: The activity log records the correction sentence
**Priority** P1 · **Type** Integration (REQ-006) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Board, Admin office read. **Tags:** cross-reference TC-06-A24 (now live)
- **Expected:** one `bill.adjusted`; "ZZ Carmela Cruz (Treasurer) corrected the December 2026 bill of Blk 5 Lot 1 by −₱200.00".
- **Don't assert:** the log's layout.

#### TC-46-H11: The note is in neither the audit entry nor the function logs
**Priority** P1 · **Type** Security (CS-14) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Staging note: function log read
- **Expected:** the `bill.adjusted` entry holds the reason code and no note; the function logs for the call hold ids and codes only, not the note text.
- **Don't assert:** log format.

#### ~~TC-46-H12: A refused correction writes no notification and no audit entry~~ — **Retired in v1.1**
**Reason:** every refusal case now cites the Refused contract (RC), which asserts no notification and no audit entry (QR-22). The id is not reused.

#### TC-46-H14: The board correction notification is stored with `link: 'activityLog'` and type `billing`
**Priority** P2 · **Type** Integration (REQ-011 r7) · **Layer** TBD — QE · **Writes** Yes
**Role:** Board (S-BOARD). **Tags:** (v1.2: NG-7 answered; P3 → P2) · (review fix PB-4: this plan keeps the stored link; TC-11-E16 retires its billing rows to H14. The route on tap is TC-11's notification-destinations case, PB-6)
- **Setup:** A2. **Action:** read S-BOARD's notification for the correction; separately, after K20, the bulk one.
- **Expected:** both carry `link: 'activityLog'` with the type filter `billing`; neither carries a household id or statement route.
- **Don't assert:** the tap result (TC-11).

*(H13 not used: atomicity is S3.)*

## J. Correct every bill: entry, period list, preview

#### TC-46-J1: With no completed billing run, "Correct every bill" is not shown
**Priority** P1 · **Type** Boundary (empty) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** a seed where no billing run has completed.
- **Expected:** the Monthly billing card shows no "Correct every bill" entry.
- **Don't assert:** the rest of the card (TC-08).

#### TC-46-J2: Once a billing run completes, "Correct every bill" is shown
**Priority** P2 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** SEED-5 after the October run completes.
- **Expected:** "Correct every bill" is shown on the card.
- **Don't assert:** placement.

#### TC-46-J3: The period list reads December, November, October 2026, latest first
**Priority** P1 · **Type** Happy path (decision 10) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** SEED-5
- **Expected:** the Period list holds exactly "December 2026", "November 2026", "October 2026", in that order.
- **Don't assert:** the default selection.

#### TC-46-J4: No "Balance before …" is offered in the period list
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** SEED-623 (HH-OB10 has "Balance before October 2026")
- **Expected:** no option contains "Balance before"; September 2026 is not offered.
- **Don't assert:** —

#### TC-46-J5: A period still being billed is not offered
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** TZ-2
- **Setup:** January 2027 billing run running (clock Jan 1, 2027).
- **Expected:** the list reads December 2026, November 2026, October 2026; January 2027 is absent.
- **Don't assert:** —

#### TC-46-J6: The start function refuses that period sent directly, and nothing is corrected
**Priority** P1 · **Type** Negative (server guard) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** —
- **Expected:** Refused (RC-B); `lastRunNo` unchanged; no line for January 2027.
- **Don't assert:** the error code name.

#### TC-46-J7: If that refusal reaches the screen it shows the save-error copy
**Priority** P2 · **Type** UI/UX · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Staging note (stub the list)
- **Expected:** "We couldn't save the correction. Nothing was changed. Try again."
- **Don't assert:** the server (J6).

#### TC-46-J8: A period whose billing run is stopped is neither offered nor startable
**Priority** P2 · **Type** Negative (state) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** January 2027 run stopped (heartbeat older than 5 minutes).
- **Expected:** January 2027 is not in the list; a direct start for it is Refused (RC-B).
- **Don't assert:** —

#### TC-46-J9: The bulk form uses the same amount, reason and note checks as one bill
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function (shared `parseCorrectionInput`, `validateNote`; C-block owns each rule) · (v1.2: "Pick a reason." and the note counter added, NG-6, NG-11)
- **Expected:** `150000` shows "A correction can't be more than ₱100,000.00."; "Other" with an empty note shows "Add a note explaining the correction."; no reason picked shows "Pick a reason." and the preview doesn't open; the note field shows the "{n}/300" counter (the same copy and behaviour as the single dialog).
- **Don't assert:** other inputs (C-block).

#### TC-46-J10: The start function refuses an invalid amount or reason sent directly
**Priority** P1 · **Type** Negative (server guard) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** —
- **Action:** amounts 0, 10,000,001, 150.5; reason "lateFee"; "other" with an empty note.
- **Expected:** each Refused (RC-B), `invalid-argument`.
- **Don't assert:** message text.

#### TC-46-J11: The preview states count, amount each and total
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** SEED-623
- **Action:** December 2026, `-200`, "Wrong rate".
- **Expected:** "Correct 623 December 2026 bills by −₱200.00 each, −₱124,600.00 in total? Each household is told. This can't be undone except by another correction." with "Correct bills" and "Cancel"; no run record exists yet.
- **Don't assert:** layout.

#### TC-46-J12: Cancel on the preview creates nothing
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** the preview closes; no `billAdjustmentRuns` document; `billAdjustmentPeriods/2026-12` unchanged.
- **Don't assert:** where focus lands (R5).

#### TC-46-J13: The bulk button reads "Correct every December 2026 bill"
**Priority** P3 · **Type** UI/UX · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** with December 2026 picked, the button reads "Correct every December 2026 bill"; picking November changes it to "Correct every November 2026 bill".
- **Don't assert:** button styling.

#### TC-46-J14: The preview counts dues bills only
**Priority** P1 · **Type** Boundary (decision 10) · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Plain function (`bulkPreview`) · Control: drop `kind == 'dues'` · (v1.1: synthetic input, QR-17)
- **Action:** `bulkPreview` on 5 dues bills of 2026-12 plus 1 opening bill whose period is also 2026-12 (synthetic), amount −20000.
- **Expected:** n = 5; total −100000; the opening bill is neither counted nor left out.
- **Don't assert:** —

#### TC-46-J15: Bills that would go below zero are left out and listed in the preview
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** SEED-623-X
- **Expected:** "Correct 622 December 2026 bills by −₱200.00 each, −₱124,400.00 in total? …" and "1 left out because it would go below ₱0.00: Blk 5 Lot 1".
- **Don't assert:** —

#### TC-46-J16: Centavo totals are exact
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Plain function
- **Expected:** −₱0.50 × 623 = −₱311.50; −₱0.01 × 623 = −₱6.23; +₱1,799.99 × 623 = +₱1,121,393.77.
- **Don't assert:** —

#### TC-46-J17: A bulk raise leaves nothing out
**Priority** P2 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** SEED-623-X
- **Expected:** "Correct 623 December 2026 bills by +₱200.00 each, +₱124,600.00 in total? …"; no left-out line (the cancelled bill can be raised).
- **Don't assert:** —

#### TC-46-J18: The limit is per bill, not per total
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** +₱100,000.00 per bill previews "+₱62,300,000.00 in total" without the over-limit copy.
- **Don't assert:** —

#### TC-46-J19: When no bill can be corrected by the amount, the preview says so and can't be started
**Priority** P2 · **Type** Boundary (empty) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** (v1.1: screen half; J23 owns the server, QR-7) · (v1.2: NG-8 answered; REQ-046 `@r3-new` "Nothing in the period can be corrected by that amount"; P3 → P2)
- **Setup:** every December 2026 bill is at ₱1,800.00 or less (SEED-5). **Action:** December 2026, `-2,000`, "Wrong rate", "Continue".
- **Expected:** "No December 2026 bill can be corrected by −₱2,000.00: each one would go below ₱0.00. Check the amount."; "Correct bills" is shown disabled; "Cancel" works and returns to the form with the amount kept.
- **Don't assert:** the disabled button's styling.

#### TC-46-J20: While starting, "Correct bills" reads "Saving…" and both buttons are disabled
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: slow the function
- **Expected:** "Saving…"; "Correct bills" and "Cancel" disabled until the result.
- **Don't assert:** a spinner.

#### TC-46-J21: The run record holds the start facts and no note
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up · (v1.2: NG-10 answered; `startRequestId` added, SR3-3)
- **Expected:** `billAdjustmentRuns/2026-12_1` holds period, `runNo` 1 (= `lastRunNo` + 1), `monthMade` 2026-12, amount −20000, reason code, bills in scope 623, status running, started by and at, and the `startRequestId` the browser sent; it holds **no** note; `billAdjustmentPeriods/2026-12.runningRunNo` = 1.
- **Don't assert:** the run-note document (J24).

#### TC-46-J24: The run's note is written to `billAdjustmentRunNotes/{period}_{runNo}` in the start transaction
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up · (v1.2: new, NG-10)
- **Setup:** start December 2026 by −200, "Other", note "ZZ Wrong rate in the run"; separately run 2 with "Wrong rate" and no note.
- **Expected:** `billAdjustmentRunNotes/2026-12_1` holds `note` "ZZ Wrong rate in the run", `by` = S-TREAS uid, `byName` "ZZ Carmela Cruz"; `billAdjustmentRunNotes/2026-12_2` holds `note` `""`. Each exists whenever its run record exists, and neither exists when the start is refused (RC-B).
- **Don't assert:** the line notes copied from it (K3).

#### TC-46-J22: A second bulk run of a period stacks on the first with its own run number
**Priority** P2 · **Type** Happy path (undo) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** SEED-5
- **Setup:** run 1 completed (−200). **Action:** run +200.
- **Expected:** `runNo` 2; ids `adj_2026-12_2_{hh}`; each bill has both lines; each due back to ₱2,000.00.
- **Don't assert:** notifications (K18).

#### TC-46-J23: The start function refuses a run with 0 bills to correct
**Priority** P1 · **Type** Negative (server) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** Control: drop the 0-bill check → a zero-total run and board notice, must fail · (v1.1: split from J19, QR-7) · (v1.2: NG-8 answered; P2 → P1)
- **Setup:** every December bill at ₱1,800.00 or less. **Action:** `startBulkAdjustment` with −200000.
- **Expected:** Refused (RC-B): no run record, no run-note document, `lastRunNo` unchanged, no board notification, no zero-total `billing.bulkAdjusted`, no line.
- **Don't assert:** the error code name.

## K. Correct every bill: progress, done, resume, totals

#### TC-46-K1: The card counts "Correcting December 2026… 0 of 623" upward
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** SEED-623 · (v1.2: NG-18 answered; x passing n is K35)
- **Expected:** after "Correct bills" the card reads "Correcting December 2026… 0 of 623", then the first number rises (for example "… 100 of 623") without a reload.
- **Don't assert:** step sizes or timing.

#### TC-46-K2: The done line names the count, total, time in Manila and the starter
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; Board. **Tags:** TZ-2
- **Setup:** finish at Dec 8, 2026 10:12 Manila; browser in Manila and in America/Los_Angeles.
- **Expected:** "December 2026 corrected: 623 bills, −₱124,600.00. Done Dec 8, 2026 at 10:12 AM by ZZ Carmela Cruz." in both browsers.
- **Don't assert:** —

#### TC-46-K3: Every December dues bill has exactly one line from the run, each with a note document
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** SEED-623 · (v1.1: screen half in K33, QR-7) · (v1.2: NG-10, NG-16, NG-17 answered)
- **Expected:** 623 lines with `runId` 2026-12_1 and ids `adj_2026-12_1_{hh}`, one per December dues bill; each bill's `adjustedCentavos` −20000 and `adjustmentCount` 1; each line has a `billAdjustmentNotes` document with the same id holding the run note's `note` (copied from `billAdjustmentRunNotes/2026-12_1`, `""` if none), `by` / `byName` = the run's starter, and `cancel: false`.
- **Don't assert:** statement wording (K33).

#### TC-46-K4: The treasurer's own household is corrected like every other
**Priority** P1 · **Type** Happy path (decision 6) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Expected:** HH-T has a line `adj_2026-12_1_{HH-T}` of −20000.
- **Don't assert:** —

#### TC-46-K5: An opening bill sharing the period is untouched by the bulk run
**Priority** P1 · **Type** Negative (decision 10) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** SEED-5-OB (inconsistent shape on purpose) · Control: drop `kind == 'dues'` in the worker · (v1.1: QR-17)
- **Action:** bulk −200 for December 2026.
- **Expected:** the 5 dues bills get a line; the opening bill seeded with period 2026-12 gets no line and is unchanged; n = 5.
- **Don't assert:** —

#### TC-46-K6: The month total rises once, by the run's total, only when the run completes
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Lane: exclusive — asserts `monthlyTotals/2026-12` · Staging note (pause the worker at 300) · Control: raise per household
- **Expected:** at 300 of 623, `monthlyTotals/2026-12.adjustedCentavos` is unchanged; after completion it is 12,460,000 lower, written once.
- **Don't assert:** —

#### TC-46-K7: Completion, the month total, the running flag, the run log and the board notifications change together
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Staging note (fail the finish transaction once) · (v1.1: five items, SR-6)
- **Expected:** after an injected failure, none of these changed: status `completed`, `monthlyTotals/2026-12`, `runningRunNo` cleared, `billing.bulkAdjusted`, one board notification per member (id `{eventCode}_{runId}_{uid}`). After the retry, all five changed, the month total once.
- **Don't assert:** retry delay.

#### TC-46-K8: A left-out household isn't corrected and is recorded
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** SEED-623-X
- **Expected:** Blk 5 Lot 1 has no line from the run; `skipped[]` lists it once; `createdCount` 622.
- **Don't assert:** the progress line (K32).

#### TC-46-K9: The done line lists the left-out lot
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** K8.
- **Expected:** "December 2026 corrected: 622 bills, −₱124,400.00. Done Dec 8, 2026 at 10:12 AM by ZZ Carmela Cruz." with "1 left out because it would go below ₱0.00: Blk 5 Lot 1".
- **Don't assert:** —

#### TC-46-K10: A bill that would go below zero by the time the worker reaches it is left out, even if the preview counted it
**Priority** P2 · **Type** Stale reference · **Layer** TBD — QE · **Writes** Yes
**Role:** Second treasurer mid-run. **Tags:** Staging note · (v1.2: NG-14, NG-18 answered; the progress line is K32)
- **Setup:** SEED-5 run −200; before the worker reaches HH-M, S-TREAS-2 corrects HH-M by −1,900.
- **Expected:** HH-M in `skipped[]` and in the done line's left-out list; the done line's n and total are what was actually corrected (4 bills, −₱800.00).
- **Don't assert:** the progress line (K32).

#### TC-46-K11: After 5 minutes without progress the card shows the stopped line and "Continue correcting"
**Priority** P1 · **Type** Happy path (resume) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note (kill the worker at 300)
- **Expected:** "December 2026 correction stopped at 300 of 623. Press Continue to finish it. Bills already corrected won't be corrected again." and "Continue correcting".
- **Don't assert:** —

#### TC-46-K12: "Stopped" is worked out from the heartbeat: not at 4:59, yes at 5:01
**Priority** P2 · **Type** Boundary (L-009) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function (now passed in) · cross-reference TC-08 F11
- **Expected:** heartbeat 4:59 old → progress shown; 5:01 old → stopped shown. The run record has no stored "stopped" field.
- **Don't assert:** —

#### TC-46-K13: Continue corrects the remaining 323, each bill exactly once from this run
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** K11. **Action:** "Continue correcting".
- **Expected:** the run completes; 623 lines with `runId` 2026-12_1; no bill has two lines from the run.
- **Don't assert:** which worker instance did the work.

#### TC-46-K14: Two treasurers pressing Continue at once start one worker
**Priority** P1 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** —
- **Expected:** one lease holder; after completion every bill has exactly one line from the run; the other press shows the run in progress.
- **Don't assert:** which press won.

#### TC-46-K15: An old worker waking after the lease was taken stops at its next page
**Priority** P2 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** cross-reference TC-08 F9
- **Expected:** only the lease holder writes `cursor`, counts and heartbeat; no bill gets two lines.
- **Don't assert:** —

#### TC-46-K16: A run started Dec 31 and continued Jan 2 dates every line December
**Priority** P2 · **Type** Boundary (month) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** TZ-2
- **Expected:** every line has `monthMade` 2026-12; the finish lowers `monthlyTotals/2026-12`, not 2027-01.
- **Don't assert:** closed-month handling (G17).

#### TC-46-K17: Month close refuses while a bulk run dated that month is unfinished
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Blocked — REQ-024
- **Expected:** "A bill correction dated December 2026 is still running. Finish it first."; December stays open.
- **Don't assert:** the rest of the close (REQ-024).

#### TC-46-K18: Each corrected household's linked people are told; left-out households are not
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowners. **Tags:** SEED-623-X · (v1.1: text added, QR-27)
- **Expected:** each linked person of each corrected household gets "Your December 2026 bill was corrected: −₱200.00."; Blk 5 Lot 1's people get nothing from the run.
- **Don't assert:** delivery order.

#### TC-46-K19: Deactivated households in a bulk run are corrected and nobody is notified
**Priority** P3 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** SEED-623 (HH-D)
- **Expected:** HH-D has a line from the run; no homeowner notification refers to it.
- **Don't assert:** —

#### TC-46-K20: Each board member gets one notification for the bulk run, none per household
**Priority** P1 · **Type** Integration (decision 7) · **Layer** TBD — QE · **Writes** Yes
**Role:** Board. **Tags:** Lane: exclusive — counts board notifications
- **Expected:** "ZZ Carmela Cruz corrected 623 December 2026 bills by −₱200.00 each (Wrong rate)." once per board member, written at the finish; no note; no per-household board notification.
- **Don't assert:** destination (H14).

#### TC-46-K21: The count in the board notification excludes left-out bills
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Board. **Tags:** SEED-623-X · (v1.1: P1 → P2 already; kept)
- **Expected:** "ZZ Carmela Cruz corrected 622 December 2026 bills by −₱200.00 each (Wrong rate)."
- **Don't assert:** —

#### TC-46-K22: The bulk run is logged once, plus one entry per corrected household
**Priority** P1 · **Type** Integration (REQ-006) · **Layer** TBD — QE · **Writes** Yes
**Role:** Board, Treasurer read. **Tags:** cross-reference TC-06-A33
- **Expected:** one `billing.bulkAdjusted` "ZZ Carmela Cruz (Treasurer) corrected 623 December 2026 bills by −₱200.00 each"; 623 `bill.adjusted` entries, one per household.
- **Don't assert:** log layout.

#### TC-46-K23: The board can't read a bulk note
**Priority** P1 · **Type** Security (privacy, rules) · **Layer** TBD — QE · **Writes** No
**Role:** Board; Treasurer, Admin office, Homeowner, Guard. **Tags:** (v1.1: rules case, SR-3, QR-4) · (v1.2: NG-10 answered; REQ-046 `@r3-new` "The bulk note is staff-only")
- **Expected:** as S-BOARD, get `billAdjustmentRuns/2026-12_1` → allowed and the document has no note text; get and list of `billAdjustmentRunNotes/2026-12_1` → refused. Treasurer and admin office → allowed; homeowner and guard → refused.
- **Don't assert:** the billing card's rendering (the board sees result and reason only; K2, K20).

#### TC-46-K24: Each bulk-corrected statement shows the run's note to staff
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Admin office. **Tags:** (v1.2: note copied from `billAdjustmentRunNotes`, K3; the line's rendering rule is TC-09-I11)
- **Setup:** run with note "ZZ Wrong rate in the run" (J24).
- **Expected:** "Note: ZZ Wrong rate in the run · ZZ Carmela Cruz" under the run's line on HH-M's staff statement.
- **Don't assert:** the homeowner view (TC-09-C8).

#### TC-46-K26: The completed run record holds the final facts
**Priority** P2 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Expected:** status `completed`, `createdCount` = 623, `finishedAt` set; `billAdjustmentPeriods/2026-12`: `runningRunNo` cleared, `lastRunNo` = 1.
- **Don't assert:** heartbeat values.

#### TC-46-K27: A 623-household run finishes without contention errors
**Priority** P2 · **Type** Data integrity (scale) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Staging note (623 seed) · (v1.1: write count dropped, QR-21)
- **Expected:** the run completes; no transaction is aborted for contention on `monthlyTotals/2026-12`.
- **Don't assert:** duration or write counts.

#### TC-46-K28: Two finishers reach the end together and the finish happens once
**Priority** P1 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Staging note (an old worker woken, or the finish task delivered twice) · Control: drop the "status is running" check → must fail · Lane: exclusive — asserts `monthlyTotals/2026-12` · (v1.1: SR-6)
- **Expected:** `monthlyTotals/2026-12.adjustedCentavos` moved once by the run total; one `billing.bulkAdjusted`; one board notification per member.
- **Don't assert:** which finisher won.

#### TC-46-K29: A failure inside one household's worker transaction leaves that household untouched, then written once
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Staging note (inject a failure after the line write for HH-M) · (v1.1: SR-11)
- **Expected:** after the failure HH-M has no line, note, bill change, household change, notification or `bill.adjusted` from the run. After the worker retries, all are written once, and P5 is clean.
- **Don't assert:** retry delay.

#### TC-46-K30: After a kill and resume, or a duplicated page task, the run's counts stay true
**Priority** P1 · **Type** Data integrity (idempotency) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Staging note (kill before the cursor saves; deliver a page task twice) · Control: raise `createdCount` outside the household transaction · (v1.1: SR-12)
- **Setup:** SEED-623-X.
- **Expected:** `createdCount` = count of `billAdjustments` where `runId == 2026-12_1`; `skipped[]` has unique households; no household is both in `skipped[]` and corrected by the run.
- **Don't assert:** how the worker reaches this (Sol Arch's proposed design reads the run document in each household transaction).

#### TC-46-K31: A bill without `adjustmentCount` is corrected by a bulk run
**Priority** P3 · **Type** Back-compat · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** SEED-5 (HH-LEG) · (v1.1: SR-21)
- **Expected:** HH-LEG's December bill gets the run's line; `adjustmentCount` = 1.
- **Don't assert:** —

#### TC-46-K32: The progress line when the worker leaves out a bill the preview counted
**Priority** P3 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note (pause the worker after the last household) · (v1.1: QR-11) · (v1.2: NG-18 answered)
- **Setup:** K10.
- **Expected:** the last progress line reads "Correcting December 2026… 4 of 5" (n stays the preview's 5, the larger figure); the done line reads 4 bills, −₱800.00.
- **Don't assert:** intermediate values.

#### TC-46-K33: After the run, a corrected household's statement shows the run's correction
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-MARIA, HH-M in SEED-623). **Tags:** (v1.1: split from K3, QR-7)
- **Expected:** December 2026 shows billed ₱2,000.00 with "Corrected: −₱200.00 (Wrong rate)" and "Unpaid · ₱1,800.00 left".
- **Don't assert:** stored values (K3).

#### TC-46-K35: Progress never reads past its total: "624 of 624", never "624 of 623"
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** SEED-623 · Staging note (save HH-L's late bill between the start's figure check and the run start) · Control: n = the preview's count only → must fail · (v1.2: new, NG-18; REQ-046 `@r3-new` "Progress never reads past its total")
- **Setup:** preview counted 623; a late bill for Blk 8 Lot 2 is saved in the gap before the run starts.
- **Expected:** when 624 bills are corrected the card reads "Correcting December 2026… 624 of 624"; the result reads "December 2026 corrected: 624 bills, −₱124,800.00. …"; "624 of 623" never shows.
- **Don't assert:** intermediate values. Plain function: the n rule (`max(preview n, x)`) can be proved below the screen; this case keeps the one screen check.

*(K25 not used.)*

## L. Correct every bill: repeats, stale preview, roles

#### TC-46-L1: Pressing "Correct bills" twice runs once; the second press shows "already running"
**Priority** P1 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** one `billAdjustmentRuns` document for December 2026; the second press shows "A correction of December 2026 is already running."
- **Don't assert:** request count.

#### TC-46-L2: "Correct bills" on two devices at once runs once
**Priority** P1 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** Staging note: two sessions
- **Expected:** one run (`runNo` 1); the other device shows "A correction of December 2026 is already running."; each bill ends with one line from the run.
- **Don't assert:** which device won.

#### TC-46-L3: Starting while a run is running or stopped is refused "already running"
**Priority** P2 · **Type** Negative (state) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** —
- **Expected:** with the run fresh and with it stopped, a new start is Refused (RC-B), `failed-precondition`; the screen shows "A correction of December 2026 is already running."
- **Don't assert:** message text from the server.

#### TC-46-L4: A late bill added after the preview opened refuses the start
**Priority** P1 · **Type** Stale reference · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** preview open (623); HH-L billed late for December.
- **Expected:** "December 2026's bills changed since you opened this preview. Check the new figures."; nothing corrected.
- **Don't assert:** the server (L7).

#### TC-46-L5: A single correction after the preview opened refuses the start even with the same count
**Priority** P1 · **Type** Stale reference (sum) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, Second treasurer. **Tags:** —
- **Setup:** preview open; S-TREAS-2 cancels Blk 4 Lot 6's December bill.
- **Expected:** the bulk-stale copy; nothing corrected.
- **Don't assert:** the server (L8).

#### TC-46-L6: The new preview shows 622 bills and lists Blk 4 Lot 6 as left out
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** L5, preview reopened.
- **Expected:** "Correct 622 December 2026 bills by −₱200.00 each, −₱124,400.00 in total? …" and "1 left out because it would go below ₱0.00: Blk 4 Lot 6".
- **Don't assert:** —

#### TC-46-L7: The server refuses a stale `expectedBillCount`
**Priority** P1 · **Type** Negative (server guard) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** —
- **Action:** `expectedBillCount` 623 when 624 dues bills exist.
- **Expected:** Refused (RC-B).
- **Don't assert:** the code name.

#### TC-46-L8: The server refuses a stale `expectedAdjustedSumCentavos`
**Priority** P1 · **Type** Negative (server guard) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** —
- **Action:** the right count, but a sum 200,000 off the real sum.
- **Expected:** Refused (RC-B).
- **Don't assert:** the code name.

#### TC-46-L9: A correction reversed back to the same figure doesn't refuse the start, and the run is still correct
**Priority** P3 · **Type** Boundary (limit of the check) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** preview open; another treasurer corrects one bill −200 then +200.
- **Expected:** the start is accepted; every bill gets one line; none goes below zero.
- **Don't assert:** —

#### TC-46-L10: The board sees past bulk runs read-only with no start or continue control
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Board. **Tags:** —
- **Expected:** done lines and left-out lists; "Only the treasurer can correct bills."; no "Correct every bill" and no "Continue correcting" (also on a stopped run).
- **Don't assert:** layout.

#### TC-46-L11: Start and continue refuse the board
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Board (direct calls). **Tags:** —
- **Expected:** `startBulkAdjustment` and `continueBulkAdjustment` each Refused (RC-B), `permission-denied`.
- **Don't assert:** message text.

#### TC-46-L12: Start and continue refuse the admin office
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Admin office (direct calls). **Tags:** —
- **Expected:** each Refused (RC-B), `permission-denied`.
- **Don't assert:** message text.

#### TC-46-L13: Start and continue refuse homeowners and guards
**Priority** P2 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner, Guard (direct calls). **Tags:** —
- **Expected:** each Refused (RC-B), `permission-denied`.
- **Don't assert:** message text.

#### TC-46-L14: A treasurer whose role is removed between preview and start is refused
**Priority** P2 · **Type** Security (L-004) · **Layer** TBD — QE · **Writes** No
**Role:** S-TREAS-R. **Tags:** (v1.2: NG-11 answered; REQ-046 `@r3-new` "The treasurer role is removed before starting or continuing")
- **Setup:** preview open; then `staff/{uid}` for S-TREAS-R is deleted. **Action:** press "Correct bills".
- **Expected:** "You no longer have permission to correct bills."; Refused (RC-B), `permission-denied`; nothing started.
- **Don't assert:** whether the preview stays open.

#### TC-46-L17: Continue on a completed run, or on a running run with a fresh lease, is refused
**Priority** P2 · **Type** Negative (state) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** —
- **Expected:** both refused; the completed run unchanged; the fresh run keeps its lease holder.
- **Don't assert:** message text.

#### TC-46-L18: Retrying the start after a lost reply never makes a second run
**Priority** P1 · **Type** Data integrity (retry) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** Staging note: dropped reply · Control: new `startRequestId` after an unknown outcome → must fail · (v1.1: QR-14) · (v1.2: NG-15, SR3-3 answered; REQ-046 `@r3-new` "Retrying 'Correct bills' after the reply was lost")
- **Action:** "Correct bills" commits, reply discarded; the preview shows "We couldn't confirm the correction started. Try again: it won't start twice."; press "Correct bills" again while the run is still going.
- **Expected:** the retry carries the same `startRequestId`; the card shows the run's progress ("Correcting December 2026… {x} of 623"); exactly one run (`runNo` 1); "December 2026's bills changed since you opened this preview. Check the new figures." and "A correction of December 2026 is already running." are not shown.
- **Don't assert:** the progress figure.

#### TC-46-L19: Continue with the treasurer role removed shows the permission copy and continues nothing
**Priority** P2 · **Type** Security (L-004) · **Layer** TBD — QE · **Writes** No
**Role:** S-TREAS-R. **Tags:** Staging note (stopped run) · (v1.2: new, NG-11; REQ-046 `@r3-new` "The treasurer role is removed before starting or continuing")
- **Setup:** K11 (run stopped at 300 of 623), the card open; then S-TREAS-R's `staff/{uid}` is deleted. **Action:** press "Continue correcting".
- **Expected:** "You no longer have permission to correct bills."; `continueBulkAdjustment` Refused (RC-B), `permission-denied`; `leaseUntil`, `cursor` and `createdCount` unchanged.
- **Don't assert:** the card's state after the refusal.

#### TC-46-L20: Retrying the start after the run has finished shows the done line, not the stale copy
**Priority** P1 · **Type** Data integrity (retry) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** Staging note: dropped reply, then let the run finish · (v1.2: new, NG-15, SR3-3)
- **Setup:** L18's lost reply, then the run completes (623 bills). **Action:** press "Correct bills" again.
- **Expected:** "December 2026 corrected: 623 bills, −₱124,600.00. Done … by ZZ Carmela Cruz."; one run; no bulk-stale copy (although the period's sum has changed since the preview).
- **Don't assert:** the done time.

#### TC-46-L21: A repeat start (same `startRequestId`, same starter) writes nothing
**Priority** P1 · **Type** Data integrity (idempotency) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** Control: check the figures before the repeat lookup → bulk-stale refusal, must fail · (v1.2: new, SR3-3)
- **Setup:** run 2026-12_1 started with `startRequestId` R1 by S-TREAS, still running or completed. **Action:** S-TREAS calls `startBulkAdjustment` with R1 and stale `expectedBillCount` / `expectedAdjustedSumCentavos`.
- **Expected:** the call returns run 2026-12_1; no new run, run-note document, board notification or `billing.bulkAdjusted`; `lastRunNo` stays 1.
- **Don't assert:** the reply's shape beyond the run id.

#### TC-46-L22: Another treasurer sending the same `startRequestId` is not treated as a repeat
**Priority** P2 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Second treasurer (direct call). **Tags:** Control: repeat key ignores the starter → returns S-TREAS's run, must fail · (v1.2: new, SR3-3)
- **Setup:** run 2026-12_1 running, started by S-TREAS with R1. **Action:** S-TREAS-2 sends R1 with current figures.
- **Expected:** Refused (RC-B) "already running" (the normal checks apply); the response doesn't return S-TREAS's run as S-TREAS-2's.
- **Don't assert:** the code name.

#### TC-46-L23: After a definite refusal, the next "Correct bills" sends a new `startRequestId`
**Priority** P2 · **Type** Data integrity (id lifetime) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (v1.2: new, NG-15, SR3-3)
- **Setup:** L4 (start refused, bulk-stale copy). **Action:** reopen the preview (now 624 bills with HH-L) and press "Correct bills".
- **Expected:** the second start carries a `startRequestId` different from the refused one; the run starts (`runNo` 1).
- **Don't assert:** the id's characters.

*(L15, L16 not used.)*

## M. Late bills after a bulk correction (decision 9 (a))

#### TC-46-M1: A late bill after a bulk correction shows the correction and the right amount due
**Priority** P1 · **Type** Integration (REQ-008) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; Homeowner (U-LITO). **Tags:** TZ-2 · Control: late bill skips completed runs
- **Setup:** December bulk −200 on Dec 8; clock Dec 15. **Action:** bill HH-L late for December.
- **Expected:** HH-L's December 2026 shows billed ₱2,000.00 with "Corrected: −₱200.00 (Wrong rate)" and ₱1,800.00 due.
- **Don't assert:** the line's month (M8).

#### TC-46-M2: The late bill's correction is written with the run's id and a note document
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up · (v1.1: atomicity moved to M14, QR-7) · (v1.2: NG-10, NG-16, NG-17, SR3-7 answered)
- **Setup:** M1.
- **Expected:** line `adj_2026-12_1_{HH-L}` with `runId` 2026-12_1 and amount −20000; bill `adjustedCentavos` −20000, `adjustmentCount` 1; the household's billed total includes both the bill and the line; `billAdjustmentNotes/adj_2026-12_1_{HH-L}` exists with the note copied from `billAdjustmentRunNotes/2026-12_1`, `by` / `byName` = the run's starter (not the late biller), `cancel: false`.
- **Don't assert:** `monthMade` (M8).

#### TC-46-M3: The bulk run's result is unchanged by the late bill
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** M1.
- **Expected:** `createdCount`, the done line's count and total, and `skipped[]` are identical before and after.
- **Don't assert:** —

#### TC-46-M4: A late bill gets every completed run's correction
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** (v1.1: count asserted, SR-13)
- **Setup:** runs 1 (−200) and 2 (−100) completed.
- **Expected:** two lines (`adj_2026-12_1_{HH-L}`, `adj_2026-12_2_{HH-L}`); `adjustmentCount` 2; due ₱1,700.00.
- **Don't assert:** line order on screen.

#### TC-46-M5: A late bill is refused while a bulk correction of the period is running or stopped
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** (v1.2: RC-L)
- **Expected:** `billHousehold` Refused (RC-L) in both states; no December bill for HH-L; `billedThrough` unchanged.
- **Don't assert:** the screen copy (M21).

#### TC-46-M6: After the run completes, the same late bill succeeds with the correction
**Priority** P2 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** M5, then the run completes.
- **Expected:** the late bill saves with one line from the run.
- **Don't assert:** the line's month (M8).

#### TC-46-M7: A late bill for a period never bulk-corrected gets no line
**Priority** P2 · **Type** Regression (TC-08 I4) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Setup:** November 2026, no bulk run.
- **Expected:** the late bill has `adjustedCentavos` 0 and no line.
- **Don't assert:** —

#### TC-46-M8: A late bill's correction line is dated in the late bill's Manila month and lowers that month's total in the same transaction
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Lane: exclusive — asserts `monthlyTotals/2026-12` · Control: date the line in the run's `monthMade` → must fail when the months differ (M15) · (v1.1: SR-4, QR-3) · (v1.2: NG-1 answered)
- **Setup:** M1 (run made Dec 8, late bill Dec 15, 2026).
- **Expected:** the line's `monthMade` is 2026-12 (the `billHousehold` transaction's Manila month), `runId` 2026-12_1; `monthlyTotals/2026-12.adjustedCentavos` is 20000 lower, in the same transaction as the bill; after the nightly check, P6 is clean.
- **Don't assert:** the write shape (G20).

#### TC-46-M9: A late bill's correction sends no "bill was corrected" and no board notice, and logs `bill.adjusted` with the late biller as actor
**Priority** P1 · **Type** Integration (decision 13 (a)) · **Layer** TBD — QE · **Writes** Yes
**Role:** U-LITO; Board (S-BOARD, S-BOARD-2); Treasurer read. **Tags:** TZ-2 (review, PB-10; dated by M15) · Lane: exclusive — counts notifications for HH-L and the board · Control: route late lines through the bulk worker's notifier → must fail · (v1.2: NG-1 answered, decision 13 (a); P3 → P1; REQ-011 r7 "A late bill's correction sends no correction notice")
- **Setup:** M15 (late bill Jan 5, 2027 by S-TREAS).
- **Expected:** no "Your December 2026 bill was corrected" for any linked person of HH-L; no board notification for the line; one `bill.adjusted` reading "ZZ Carmela Cruz (Treasurer) corrected the December 2026 bill of Blk 8 Lot 2 by −₱200.00", with the `runId` and actor = S-TREAS.
- **Don't assert:** the "statement is ready" notice (M16).

#### TC-46-M10: A late bill leaves out a completed run that would take it below ₱0.00 and applies the rest in run order
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Plain function (`lateBillCorrections`) · Control: stop at the first skip, or apply all → must fail · (v1.2: NG-2 answered; REQ-046 `@r3-new` "A late bill leaves out a bulk correction that would take it below ₱0.00"; P3 → P1)
- **Setup:** December 2026 billed at ₱1,800.00; runs 1 (−1,000, Dec 9) and 2 (−1,000, Dec 10) completed. **Action:** bill HH-L late at ₱1,800.00.
- **Expected:** `lateBillCorrections` returns run 1 applied and run 2 skipped; HH-L has one line `adj_2026-12_1_{HH-L}` (−100000) and none for run 2; due ₱800.00; `adjustmentCount` 1; both runs' `createdCount`, `skipped[]` and done lines unchanged. Plain-function rows: runs (−500, −1,500, −200) on ₱1,800.00 → applied 1 and 3, skipped 2, due ₱1,100.00.
- **Don't assert:** the log payload (M18) or the confirm copy (M17).

#### TC-46-M12: A late bill and a bulk start at the same moment never leave a December bill without a decision
**Priority** P2 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** Staging note · (v1.1: third outcome, SR-10) · (v1.2: NG-18 answered; the progress figure is K35)
- **Expected:** every December dues bill that exists when the run completes has exactly one line from the run or is in `skipped[]`; no late bill commits while `runningRunNo` is set. All three outcomes are valid: the start refused as stale, the late bill refused, or the late bill committing between the stale check and the start and then picked up by the worker (`createdCount` = preview n + 1; the done line uses the actual count).
- **Don't assert:** which outcome happens in a given run.

#### TC-46-M13: Pressing "Bill" twice, or replaying the late bill, writes one bill and one line per run
**Priority** P2 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: SR-13)
- **Setup:** runs 1 and 2 completed. **Action:** double-tap "Bill" for HH-L, then replay the call.
- **Expected:** one December bill for HH-L; exactly `adj_2026-12_1_{HH-L}` and `adj_2026-12_2_{HH-L}`; `adjustmentCount` 2; household totals moved once.
- **Don't assert:** the screen after the second tap.

#### TC-46-M14: The late bill and its correction lines are written together or not at all
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Staging note (fault injection after the bill write) · (v1.1: split from M2, QR-7)
- **Expected:** after the injected failure, HH-L has neither the bill nor any line, and its totals are unchanged; after a retry, both exist once.
- **Don't assert:** retry timing.

#### TC-46-M15: A late bill made in a later month dates its correction line in that month
**Priority** P2 · **Type** Boundary (month) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (S-TREAS); Homeowner (U-LITO) reads. **Tags:** TZ-2 · Lane: exclusive — asserts `monthlyTotals/2026-12` and `2027-01` · (v1.1: SR-4) · (v1.2: NG-1 answered; REQ-046 `@r3-new` "A late bill's correction is dated when the late bill is made")
- **Setup:** December bulk −200 made Dec 8, 2026, completed; clock Jan 5, 2027 Manila. **Action:** bill HH-L late for December.
- **Expected:** the line's `monthMade` is 2027-01; `monthlyTotals/2027-01.adjustedCentavos` is 20000 lower; `monthlyTotals/2026-12.adjustedCentavos` unchanged; HH-L's December 2026 shows "Corrected: −₱200.00 (Wrong rate)" dated Jan 5, 2027; P6 is clean.
- **Don't assert:** the December billed total (TC-08's late-bill cases).

#### TC-46-M16: The late household's "statement is ready" notice states the corrected due, once
**Priority** P1 · **Type** Integration (copy honesty) · **Layer** TBD — QE · **Writes** Yes
**Role:** U-LITO (and every linked person of HH-L). **Tags:** TZ-2 (review, PB-10; dated by M15) · Control: notice built from the bill amount before corrections → "₱2,000.00 due", must fail · (v1.2: new, NG-1, REQ-008 r7 item 7)
- **Setup:** M15.
- **Expected:** each linked person gets "Your December 2026 statement is ready: ₱1,800.00 due Dec 31, 2026." exactly once.
- **Don't assert:** the notification's link (TC-08 / TC-11 own it).

#### TC-46-M17: The late-bill confirm states the correction and, when one is left out, says so
**Priority** P1 · **Type** UI/UX (copy of record) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** mock-up 46F · (v1.2: new, NG-1, NG-2; REQ-008 r7 "A late bill picks up a completed bulk correction")
- **Setup:** (a) one run of −200 completed; (b) M10's two −1,000 runs. **Action:** open "Bill for December 2026" for HH-L (Blk 8 Lot 2) at ₱2,000.00 in (a) and ₱1,800.00 in (b).
- **Expected:** (a) "Bill Blk 8 Lot 2 ₱2,000.00 for December 2026, due Dec 31, 2026? December 2026 was corrected by −₱200.00 per bill, so Blk 8 Lot 2 will owe ₱1,800.00." (b) "… December 2026 was corrected by −₱1,000.00 per bill, so Blk 8 Lot 2 will owe ₱800.00." and "The correction of −₱1,000.00 on Dec 10, 2026 is left out because it would take the bill below ₱0.00."
- **Don't assert:** the confirm when no run exists (TC-08 I3).

#### TC-46-M18: A late bill records which runs it applied and left out, and logs no `bill.adjusted` for the left-out run
**Priority** P1 · **Type** Integration (REQ-006 r6) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** (v1.2: new, NG-2, SR3-8) · (v1.2 review fix PB-3: the log line and the payload's no-note rule are TC-06-H11's; this case keeps only which runs are left out)
- **Setup:** M10.
- **Expected:** the `billing.lateBill` entry for HH-L names run 2026-12_1 as applied and 2026-12_2 as left out (`appliedRunIds` ["2026-12_1"], `skippedRunIds` ["2026-12_2"]); one `bill.adjusted` (run 1); none for run 2.
- **Don't assert:** the log line's text or the rest of the payload (TC-06-H11).

#### TC-46-M19: The server refuses a late bill when a run finished after the confirm opened (`seenLastRunNo`)
**Priority** P1 · **Type** Stale reference (server) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** Control: drop the `seenLastRunNo` check → bill saved without the new run's line or the treasurer's knowledge, must fail · (v1.2: new, SR3-2)
- **Setup:** run 1 completed (`lastRunNo` 1); the confirm opened (`seenLastRunNo` 1); run 2 then completes (`lastRunNo` 2). **Action:** `billHousehold` for HH-L with `seenLastRunNo` 1.
- **Expected:** Refused (RC-L). The same call with `seenLastRunNo` 2 saves the bill with both runs' lines.
- **Don't assert:** the error code name.

#### TC-46-M20: The out-of-date late-bill confirm shows the reload copy
**Priority** P2 · **Type** UI/UX (recovery) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS), Second treasurer (S-TREAS-2). **Tags:** Staging note: two sessions · mock-up 46F · (v1.2: new, SR3-2; REQ-008 r7 "The late-bill confirm is out of date")
- **Setup:** S-TREAS opens the confirm for HH-L; S-TREAS-2's second December run completes. **Action:** S-TREAS confirms.
- **Expected:** "December 2026 was corrected again since you opened this. Reload to see what Blk 8 Lot 2 will owe."; no bill for HH-L; after reloading, the confirm states the two runs' total.
- **Don't assert:** the server (M19).

#### TC-46-M21: While a run is going, "Bill for December 2026" is disabled with its reason shown; "Don't bill" still works
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** mock-up 46F · (v1.2: new, REQ-008 r7 "A late bill can't be added while a bulk correction runs")
- **Setup:** run 2026-12_1 running; HH-L listed as a late addition.
- **Expected:** "A correction of December 2026 is running. Bill Blk 8 Lot 2 after it finishes." is visible next to a disabled "Bill for December 2026"; "Don't bill" is enabled and works.
- **Don't assert:** the disabled styling; `aria-disabled` versus `disabled` (Q-block).

#### ~~TC-46-M22: A late bill whose correction month is closed is refused, and that month never changes~~ — **Retired in v1.2 (review fix PB-2)**
**Reason:** the same check, seed and outcome are TC-08-I33 (b) (`monthlyTotals/2027-01.closed`, Jan 5, 2027), which owns REQ-008's late-bill closed checks for both months. Nothing here tests an angle I33 doesn't. The id is not reused.

*(M11 not used.)*

## N. Household figures and other features

#### ~~TC-46-N1: Cancelling the only open bill empties `openBills` and sets `oldestUnpaidDue` to null~~ — **Retired in v1.2 (review fix PA-1)**
**Reason:** a `summariseOpenBills()` case; REQ-015 owns the helper and TC-15-L13 to L15 test it (L15 holds this input: no open bill → `[]` and `null`). TC-12 and TC-14 point at TC-15 too. The angle kept here is that a correction writes the helper's output: P15 (b). The id is not reused.

#### ~~TC-46-N2: Cancelling the oldest of two open bills moves `oldestUnpaidDue` to the next due date~~ — **Retired in v1.2 (review fix PA-1)**
**Reason:** as N1: TC-15-L15 holds this input (two open bills with **different** due dates, so the "`openBills[last]`" mutant dies, SA-20). The stored string shape after a real correction is P15 (b). The id is not reused.

#### TC-46-N3: Raising a paid bill puts it back in `openBills`
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up
- **Setup:** HH-A2. **Action:** +200.
- **Expected:** December 2026 is in `openBills` with 20000 due; `oldestUnpaidDue` = `"2026-12-31"`.
- **Don't assert:** —

#### TC-46-N4: A partial lower keeps the bill in `openBills` with the new amount
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Setup:** HH-A. **Action:** −200.
- **Expected:** December 2026 in `openBills` with 160000 due; `oldestUnpaidDue` unchanged at `"2026-12-31"`.
- **Don't assert:** —

#### TC-46-N5: After every kind of correction the stored figures equal a fresh recalculation, and nothing date-dependent is stored
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Plain function · L-009 · (v1.1: SR-20)
- **Expected:** after a lower, a raise, a cancel, a bulk line and a late-bill line: `balanceCentavos`, `openBills` and `oldestUnpaidDue` equal `summariseOpenBills()` over the final bills and `paidCentavos`; `oldestUnpaidDue` = `openBills[0].dueDate` (or null); HH-M's figures are unchanged. The household and run documents hold no `standing`, `overdueCount`, `overdue` or `stopped` field.
- **Don't assert:** —

#### TC-46-N6: No correction writes `totals/receivables` in R1
**Priority** P1 · **Type** Data integrity (decision 12) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Lane: exclusive — asserts `totals/receivables`
- **Expected:** after single, cancel, bulk and late-bill corrections, `totals/receivables` doesn't exist (or is identical if seeded).
- **Don't assert:** —

#### TC-46-N7: The directory shows the corrected balance
**Priority** P2 · **Type** Integration (REQ-003) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Admin office. **Tags:** —
- **Setup:** A2.
- **Expected:** HH-A's directory row shows ₱1,600.00.
- **Don't assert:** row layout.

#### TC-46-N8: A homeowner's open statement updates after a correction without a reload
**Priority** P2 · **Type** Integration (refresh) · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner. **Tags:** cross-reference TC-09 (listener)
- **Setup:** U-CARLO has Dues & Payments open; the treasurer saves A2.
- **Expected:** within the listener's refresh, the correction line appears and the balance reads ₱1,600.00, without a manual reload.
- **Don't assert:** timing.

#### TC-46-N10: Cancelled bills stop counting in the delinquent list, next notice and booking pause
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Homeowner. **Tags:** Blocked — R2 (REQ-018, REQ-020, REQ-034)
- **Setup:** B10.
- **Expected:** HH-O is not on the delinquent list, gets no next notice, and isn't paused from booking.
- **Don't assert:** those screens' wording.

#### ~~TC-46-N11: The statement PDF shows corrections and "Cancelled" but never the note~~ — **Retired in v1.2**
**Reason:** REQ-009 r7 decision 11 makes this a statement rule ("The PDF shows the correction lines, never the note"); TC-09 v1.2 H14 (correction lines and "Cancelled" on the PDF) and H17 (never the note, for any downloader) test it once. The id is not reused.

#### TC-46-N12: The statement's mismatch check stays quiet after corrections
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** cross-reference TC-09 mismatch cases
- **Setup:** HH-A after A2, A8 and A11.
- **Expected:** no mismatch report is raised.
- **Don't assert:** the report format.

#### TC-46-N13: Collections, fund summary and board report show corrections as the treasurer decides
**Priority** P3 · **Type** Integration · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, Board. **Tags:** Blocked — R2 · open question (treasurer and accountant)
- **Expected:** January 2027's figures show the corrections from G1 in the way the treasurer decides (separately or netted against billed).
- **Don't assert:** anything until the open question is answered.

#### TC-46-N14: The next billing run bills at the configured rate, unaffected by corrections
**Priority** P2 · **Type** Regression · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** TZ-2
- **Setup:** December corrected −200; clock Jan 1, 2027.
- **Expected:** January 2027 bills use `config/payment`'s rate; no correction line is copied to January.
- **Don't assert:** —

#### TC-46-N15: An approval after a correction allocates against the corrected due
**Priority** P2 · **Type** Integration (REQ-012) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Homeowner. **Tags:** —
- **Setup:** HH-A −200; a ₱1,600.00 payment approved.
- **Expected:** December reads "Paid"; the balance is ₱0.00.
- **Don't assert:** the receipt (TC-13).

*(N9 not used.)*

## P. Back-compat, reconciliation, ids and observability

#### TC-46-P1: A bill without `adjustmentCount` is corrected and its count becomes 1
**Priority** P1 · **Type** Back-compat · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: old-shape data
- **Setup:** HH-LEG.
- **Expected:** the dialog sends `seenAdjustmentCount` 0; the correction saves; `adjustmentCount` = 1.
- **Don't assert:** —

#### TC-46-P2: For a bill without the counter, a request claiming seen 1 is stale
**Priority** P2 · **Type** Back-compat · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** —
- **Setup:** HH-LEG.
- **Expected:** refused with the stale outcome (missing counts as 0); Refused (RC).
- **Don't assert:** —

#### TC-46-P4: Bills made before this ships render unchanged
**Priority** P2 · **Type** Back-compat · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner, Treasurer. **Tags:** —
- **Setup:** HH-LEG, statement captured before the deploy.
- **Expected:** after the deploy the statement shows no correction line and the same status and balance as before.
- **Don't assert:** layout changes from other stories.

#### TC-46-P5: Nightly check: each bill's lines sum to its `adjustedCentavos`, and a seeded mismatch is reported
**Priority** P1 · **Type** Data integrity (R-11) · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Staging note · Control: seeded off-by-1-centavo bill
- **Expected:** clean after the suite's corrections; the seeded mismatch is reported naming that bill.
- **Don't assert:** report format.

#### TC-46-P6: Nightly check: each month's dues lines sum to `monthlyTotals.adjustedCentavos`, opening lines excluded
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Staging note · Control: seeded mismatch · (v1.2: NG-1 answered, late-bill lines included)
- **Expected:** clean with opening corrections present (G9), after a late bill in the run's month (M1) and after a late bill in a later month (M15); a seeded mismatch is reported naming the month.
- **Don't assert:** report format.

#### TC-46-P7: Ids follow the two shapes
**Priority** P2 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Expected:** every single-correction id is 20 characters and never starts `adj_`; every bulk and late id is `adj_{period}_{runNo}_{householdId}`.
- **Don't assert:** the auto id's alphabet.

#### TC-46-P11: The statement and worker queries run against the deployed index definitions
**Priority** P3 · **Type** Integration · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Staging note
- **Expected:** the queries on `billAdjustments (householdId, at)`, `billAdjustments (runId)` and `bills (period, kind, householdId)` succeed without a missing-index error.
- **Don't assert:** query speed.

#### TC-46-P12: The new audit and event codes are accepted by the shared helpers
**Priority** P2 · **Type** Integration (CS-13) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** cross-reference TC-06, TC-11
- **Expected:** `billing.bulkAdjusted` (type Billing, target `bill`) and both event codes are accepted; the Activity log's Billing filter shows them.
- **Don't assert:** —

#### TC-46-P13: A bulk run with a heartbeat older than 10 minutes raises the alert
**Priority** P3 · **Type** Integration (observability) · **Layer** TBD — QE · **Writes** No
**Role:** none (developer alert sink). **Tags:** Staging note · (v1.1: SR-22)
- **Setup:** a seeded running run with its heartbeat 11 minutes old; another at 9 minutes.
- **Expected:** one alert, for the 11-minute run only.
- **Don't assert:** the alert channel.

#### TC-46-P14: `adjustBill` refusals are logged by reason code, never with the note
**Priority** P3 · **Type** Security (CS-14) · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Staging note: function log read · (v1.1: SR-22)
- **Setup:** refusals from D4, E12, F2, G3 with a note typed.
- **Expected:** each refusal's log entry carries a reason code; none contains the note text.
- **Don't assert:** log format.

#### TC-46-P15: The three writers produce the same shapes through `applyCorrectionInTx()`, which returns the month-total increment and never writes it
**Priority** P1 · **Type** Integration (shared helper) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up · Control: a copy of the write in one writer that drops `oldestUnpaidDue` or the note document → must fail; the helper writing `monthlyTotals` itself → must fail · (v1.2: new, SR3-5)
- **Action:** (a) the helper with a fake transaction for a −20000 line on HH-A; (b) one correction each from `adjustBill` (HH-A), the bulk worker (HH-M) and `billHousehold` (HH-L), all −200 on ₱2,000.00 December bills.
- **Expected:** (a) it writes the line, the note document, the bill's `adjustedCentavos` and `adjustmentCount`, the household totals, `openBills` and `oldestUnpaidDue`, makes **no** write to `monthlyTotals`, and returns the increment −20000. (b) the three households end with the same field set and values on bill and household (`adjustedCentavos` −20000, `adjustmentCount` 1, `openBills[0]` due 180000, `oldestUnpaidDue` "2026-12-31"), and each line has its note document.
- **Don't assert:** the helper's signature; the duplication figure (SonarQube's).

#### TC-46-P16: Nightly check: every correction line has a note document, and a seeded line without one is reported
**Priority** P2 · **Type** Data integrity (R-11) · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Staging note (seed a line without a note document) · Control: seeded orphan line · (v1.2: new, NG-17)
- **Expected:** clean after the suite's single, cancel, bulk and late corrections; the seeded orphan is reported naming the line id; the report carries no note text.
- **Don't assert:** report format.

*(P3, P8, P9, P10 not used.)*

## S. Save failures

#### TC-46-S1: When no reply comes back, the dialog shows the unknown-outcome copy, never "Nothing was changed"
**Priority** P1 · **Type** Negative (copy honesty) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** Staging note (block the request, and separately drop the reply after commit; no SDK retry behaviour assumed) · Control: map `unavailable` to the save-error copy → must fail · (v1.2: NG-15 answered; REQ-046 `@r3-changed` "The connection drops while saving")
- **Action:** press "Save correction" with (a) the request blocked before it leaves the browser; (b) the reply dropped after commit; (c) the call failing `deadline-exceeded`, `internal`, `unknown`.
- **Expected:** in every case the dialog stays on the confirm with "We couldn't confirm the correction was saved. Try again: it won't be saved twice." and the same "Save correction" button; "We couldn't save the correction. Nothing was changed. Try again." is not shown. In (a), pressing again saves exactly one line.
- **Don't assert:** how long the browser waits before giving up.

#### TC-46-S2: After the unknown-outcome copy, amount, reason, note and the correction's id are kept
**Priority** P1 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** (v1.2: NG-15, the same id kept)
- **Setup:** S1 (a).
- **Expected:** going back to the form shows the same amount, reason and note; the next save sends the same `adjustmentId`.
- **Don't assert:** focus.

#### TC-46-S3: A failure inside the transaction leaves nothing written
**Priority** P1 · **Type** Data integrity (copy honesty: "Nothing was changed") · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Staging note (fault injection after the line write)
- **Expected:** Refused (RC): no line, note, bill, household, month total, notification or audit change.
- **Don't assert:** the error code.

## Q. Usability and UI (WCAG 2.2 AA, 375 px)

#### TC-46-Q1: The amount field has a visible label and the hint, linked to it
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** visible label "Correction (₱)" and hint "Use a minus sign to lower the bill."; the field's accessible name is "Correction (₱)" and its description includes the hint.
- **Don't assert:** visual placement.

#### TC-46-Q2: A minus sign can be typed on a phone keypad
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: real Android and iOS devices
- **Expected:** on both, the amount field opens a keyboard on which "-" can be typed, and `-200` can be entered.
- **Don't assert:** which keyboard layout opens.

#### TC-46-Q3: Reasons are a labelled radio group in the stated order, usable by keyboard
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** a group labelled "Reason" with "Wrong rate", "Billed in error", "Waived by the board", "Other" in that order; arrow keys move the choice; Tab enters and leaves the group once.
- **Don't assert:** radio styling.

#### TC-46-Q4: "It will be {amount}." updates, is announced, and reserves its space
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** the line updates as a valid amount is typed and sits in a live region; "Continue" and "Go back" don't move vertically while the line is empty, invalid or filled.
- **Don't assert:** announcement wording by a particular screen reader.

#### TC-46-Q5: Field errors sit under their field and are announced
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** each error appears directly under its field, is part of the field's accessible description, and is announced when it appears.
- **Don't assert:** colour.

#### TC-46-Q6: The note field carries "Only staff see this note."
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** the hint is visible under the Note label and part of the field's accessible description, in the single dialog, the cancel dialog and the bulk form.
- **Don't assert:** font size.

#### TC-46-Q7: A backdrop click doesn't close the dialog or lose typing
**Priority** P1 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** after a click outside the dialog, it stays open with the same amount, reason and note.
- **Don't assert:** any visual "shake".

#### TC-46-Q8: Escape on a form with something typed asks "Discard this correction?" with "Keep editing" focused
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** cross-reference `navigation.spec.js` NAV-06 · (v1.2: NG-9 answered; REQ-046 `@r3-new` "Escape on the correction form"; P3 → P2)
- **Action:** type `-200` in the single correction form; press Escape; press "Keep editing"; press Escape again; press "Discard".
- **Expected:** "Discard this correction? What you typed won't be saved." with "Keep editing" (focused) and "Discard"; "Keep editing" returns to the form with `-200` kept; "Discard" closes the dialog, saves nothing, and focus returns to the control that opened it.
- **Don't assert:** the prompt's layout.

#### TC-46-Q26: The note counter is announced only when it reaches 300
**Priority** P3 · **Type** Usability (WCAG 4.1.3) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** (v1.2: new, NG-6)
- **Action:** type a note from 0 to 300 characters with a screen reader on.
- **Expected:** the "{n}/300" counter is not announced while typing below 300; at 300 it is announced politely (not assertively), once.
- **Don't assert:** the screen reader's wording.

#### TC-46-Q27: Escape on an untouched form closes it at once, with focus back on "More actions for December 2026"
**Priority** P3 · **Type** Usability / Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS) at 375 px. **Tags:** (v1.2: new, NG-9)
- **Action:** open "Correct this bill" from the ⋯ menu on December 2026; press Escape without typing.
- **Expected:** the dialog closes with no discard prompt; focus is on the button named "More actions for December 2026".
- **Don't assert:** whether the menu stays open.

#### TC-46-Q28: Escape on the confirm goes back to the form with everything kept
**Priority** P3 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** (v1.2: new, NG-9)
- **Action:** enter `-200`, "Wrong rate", a note; "Continue"; on the confirm press Escape.
- **Expected:** the form shows again with `-200`, "Wrong rate" and the note; no discard prompt; nothing saved.
- **Don't assert:** focus position within the form.

#### TC-46-Q29: Escape does nothing while "Saving…"
**Priority** P3 · **Type** Usability · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: slow the function · (v1.2: new, NG-9)
- **Action:** press "Save correction"; while "Saving…" shows, press Escape.
- **Expected:** the dialog stays open on "Saving…"; when the save returns, "Correction saved." shows and one line exists.
- **Don't assert:** timing.

#### TC-46-Q30: Escape on the bulk preview returns to the bulk form with everything kept
**Priority** P3 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** (v1.2: new, NG-9)
- **Action:** December 2026, `-200`, "Wrong rate"; "Continue"; on the preview press Escape.
- **Expected:** the bulk form shows with December 2026, `-200` and "Wrong rate" kept; no run started.
- **Don't assert:** focus position.

#### TC-46-Q9: Focus enters the dialog, stays in it, and returns to the control that opened it
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** on open, focus is in the dialog (heading or first field); Tab cycles within it; on close, focus returns to "Correct this bill" or the overflow button that opened it.
- **Don't assert:** which first element gets focus.

#### TC-46-Q10: Every control is at least 44 × 44 px
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** overflow button, menu items, radios (with label), "Continue", "Go back", "Save correction", "Cancel bill" each have a target of at least 44 × 44 CSS px.
- **Don't assert:** visual size of the radio dot.

#### TC-46-Q11: At 375 px the dialog is one column with no horizontal scroll
**Priority** P2 · **Type** Responsive · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** DEF-001 dependency
- **Expected:** at 375 px the dialog fields stack in one column; the page has no horizontal scroll; every button is visible without zooming.
- **Don't assert:** exact margins.

#### TC-46-Q12: Actions sit in the period card's overflow on a phone and as row buttons from 760 px
**Priority** P2 · **Type** Responsive · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** mock-up 46A, 46A6
- **Expected:** at 375 px, "Correct this bill" and "Cancel this bill" are in the period card's ⋯ menu; at 760 px and wider, they are buttons on the row.
- **Don't assert:** the breakpoint's exact pixel.

#### TC-46-Q13: While the bill loads, no result figure shows and the form can't be confirmed
**Priority** P3 · **Type** Usability (loading) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: slow reads
- **Expected:** until the bill loads, "It will be" shows no figure and "Continue" doesn't open the confirm.
- **Don't assert:** a loading indicator's look.

#### TC-46-Q14: Bulk progress is text, announced politely
**Priority** P3 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** the progress line is text in a polite live region (not assertive); it is not only a bar.
- **Don't assert:** how often it announces.

#### TC-46-Q15: Screens, notifications and log say "Correction" / "Corrected", never "adjustment"
**Priority** P2 · **Type** UI/UX (consistency) · **Layer** TBD — QE · **Writes** No
**Role:** all. **Tags:** —
- **Expected:** the word "adjust" (any form) appears in no visible text, notification or activity-log sentence produced by this feature.
- **Don't assert:** field names in storage.

#### TC-46-Q16: Signed amounts use the same sign characters everywhere
**Priority** P2 · **Type** UI/UX (consistency) · **Layer** TBD — QE · **Writes** No
**Role:** all. **Tags:** cross-reference TC-06 (minus character deferred here)
- **Expected:** "−₱200.00" and "+₱200.00" use the identical characters on the confirm, statement, notifications, activity log, preview and done line; screen readers announce "minus".
- **Don't assert:** which minus character, as long as it is the same everywhere.

#### TC-46-Q17: "Cancelled" and other statuses are not shown by colour alone
**Priority** P3 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** with colours removed (forced colours or greyscale), "Cancelled" and the other statuses still read as text.
- **Don't assert:** colours.

#### TC-46-Q18: Note line and secondary text meet 4.5:1 contrast
**Priority** P3 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, Admin office. **Tags:** —
- **Expected:** the note line, hints and the read-only note each measure at least 4.5:1 against their background, in both brands.
- **Don't assert:** colour values.

#### TC-46-Q20: A period with no corrections shows nothing extra
**Priority** P3 · **Type** UI/UX (empty) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** HH-M.
- **Expected:** no "Corrected:" line, no empty placeholder and no "· left" suffix on HH-M's periods.
- **Don't assert:** —

#### TC-46-Q22: The admin office sees no disabled ghost buttons, only the read-only note
**Priority** P3 · **Type** UI/UX · **Layer** TBD — QE · **Writes** No
**Role:** Admin office. **Tags:** —
- **Expected:** no disabled "Correct this bill" or "Cancel this bill" is in the page or the accessibility tree; "Only the treasurer can correct bills." is shown.
- **Don't assert:** placement.

#### TC-46-Q24: At 375 px the bulk form, preview, progress and stopped card fit without horizontal scroll
**Priority** P2 · **Type** Responsive · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** DEF-001 dependency · cross-reference TC-08 Q1 · (v1.1: QR-19)
- **Expected:** at 375 px, each of the four states shows all its text and buttons in one column with no horizontal scroll; the left-out list wraps.
- **Don't assert:** exact layout.

#### TC-46-Q25: The overflow button is named "More actions for {period}"
**Priority** P3 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** mock-up 46A · (v1.1: QR-26)
- **Expected:** at 375 px the ⋯ button on December 2026 has the accessible name "More actions for December 2026" and reports whether its menu is open.
- **Don't assert:** the icon.

*(Q19, Q21, Q23 not used.)*

## R. Navigation

#### TC-46-R1: Treasurer reaches the dialog from Homeowners → household → Statement, with Homeowners highlighted
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Homeowners → HH-A → "Statement" opens `#/homeowners/{HH-A}/statement`; "Homeowners" carries `aria-current`; "Correct this bill" opens the dialog.
- **Don't assert:** transition effects.

#### TC-46-R2: After saving, the dialog closes and the treasurer stays on the statement at that period
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** the dialog closes; the URL is unchanged; December 2026 is in view with the new line; focus is on the control that opened the dialog.
- **Don't assert:** scroll offset.

#### TC-46-R3: "Go back" on the form closes the dialog and saves nothing; with something typed it asks first
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** (v1.2: NG-9, "a key and a button never differ")
- **Expected:** on an untouched form, "Go back" closes the dialog at once; with `-200` typed, it first shows "Discard this correction? What you typed won't be saved." with "Keep editing" and "Discard", and "Discard" closes it. Either way the statement is unchanged and no `billAdjustments` document exists for that attempt.
- **Don't assert:** the prompt's layout (Q8).

#### TC-46-R4: A refresh with the dialog open saves nothing and shows the statement
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** after the refresh the statement shows with no dialog open; no line was written.
- **Don't assert:** whether typed values are restored.

#### TC-46-R5: Collections → Monthly billing → Correct every bill → preview → Cancel returns to the card
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "Collections" carries `aria-current` throughout; Cancel on the preview returns to the card with no run started.
- **Don't assert:** —

#### TC-46-R6: A refresh during a bulk run shows the current progress
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, Board. **Tags:** —
- **Expected:** after the refresh the card reads "Correcting December 2026… {x} of 623" with x at least the value before the refresh.
- **Don't assert:** x's exact value.

#### TC-46-R7: The homeowner goes from the notification to Dues & Payments and back
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** the notification opens Dues & Payments; browser Back returns to the previous screen with the notification marked read.
- **Don't assert:** the bell badge count (TC-11).

#### ~~TC-46-R8: The board goes from the correction notification to the Activity log filtered to Billing~~ — **Retired in v1.2 (review fix PB-6)**
**Reason:** "board notice opens the Activity log with its type" is one behaviour across five plans; TC-11 keeps it in its notification-destinations case (route per stored `link` and type), with TC-06-P8 as the one browser end-to-end and TC-06-P11 for the hand-over per type. What is specific to corrections, that both board notices are stored with `link: 'activityLog'` and type `billing`, stays in H14. The id is not reused.

#### TC-46-R9: A homeowner can't open a staff statement by URL
**Priority** P1 · **Type** Security / Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** `#/homeowners/{HH-M}/statement` shows the no-access page; no HH-M data is fetched.
- **Don't assert:** the no-access page's wording (TC-02).

#### TC-46-R10: A guard can't open a staff statement or Collections by URL
**Priority** P1 · **Type** Security / Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Guard. **Tags:** —
- **Expected:** both routes show the no-access page.
- **Don't assert:** wording.

#### TC-46-R11: The admin office can't reach Collections by URL in R1
**Priority** P2 · **Type** Security / Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Admin office. **Tags:** cross-reference TC-08 roles
- **Expected:** Collections is not in the admin office menu; its URL shows the no-access page.
- **Don't assert:** wording.

#### TC-46-R12: Back from the statement shows the household list with the corrected balance
**Priority** P3 · **Type** Navigation (refresh) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** A2.
- **Expected:** browser Back returns to the directory; HH-A's row shows ₱1,600.00 without a reload.
- **Don't assert:** list scroll position.

#### TC-46-R13: On the own-household statement no dialog is reachable by keyboard or URL
**Priority** P2 · **Type** Security / Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS on HH-T). **Tags:** —
- **Expected:** tabbing through HH-T's statement reaches no correction control; no URL or hash opens the dialog for HH-T.
- **Don't assert:** the refusal copy (F1).

## X. Exploratory charters

#### TC-46-X1: 30 minutes trying to break the single correction dialog
**Priority** P3 · **Type** Exploratory · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Charter:** odd input, rapid reason changes, throttled network, tab switching, an announcement arriving mid-dialog.
- **Expected:** a written session note listing anything that saved twice, lost typing or showed a wrong "It will be"; each such finding filed as a defect.
- **Don't assert:** a fixed path.

#### TC-46-X2: 30 minutes around midnight and month close, in two zones
**Priority** P3 · **Type** Exploratory · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** TZ-2. **Charter:** single and bulk corrections at Dec 31 23:59 – Jan 1 00:01 Manila with the server in UTC; retries across midnight; closed months.
- **Expected:** a session note; any line dated in the wrong month, or any change to a closed month, filed as a defect.
- **Don't assert:** a fixed path.

#### TC-46-X3: 45 minutes of bulk-run chaos at 623 households
**Priority** P3 · **Type** Exploratory · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Charter:** kill and continue the worker, Continue from two devices, late bills and single corrections mid-run, cancels during the run.
- **Expected:** a session note, followed by P5 and P6 clean; any double line, lost household or total mismatch filed as a defect.
- **Don't assert:** a fixed path.

#### TC-46-X4: 20 minutes hunting the note
**Priority** P3 · **Type** Exploratory (privacy) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner, Board, Guard. **Charter:** look for the note text in every screen, notification, log, PDF, network response and function log a non-staff role can reach, including bulk notes, `billAdjustmentRunNotes`, the run record, the `billing.lateBill` payload and late-bill note copies (v1.2: NG-2, NG-10).
- **Expected:** a session note; any place the note appears for a non-staff role filed as a security defect.
- **Don't assert:** a fixed path.

---

## Cases that hinge on open decisions or later releases

| Open item | Who decides | Cases |
|---|---|---|
| REQ-024 `closeMonth` (not built; refusal while a bulk run is unfinished carried there) | Another BA / REQ-024 | G8, K17 (G17 now runs on a seeded `closed`, PB-2) |
| R2 readers of `oldestUnpaidDue`, `adjustedCentavos` (REQ-018, REQ-020, REQ-023, REQ-024, REQ-034, REQ-039) | Treasurer with the accountant (how corrections show) | N10, N13 |
| ~~REQ-024 closed check on a late bill's correction month~~ (review fix PB-2: the check is REQ-008 r7 code, tested in TC-08-I33; M22 retired) | — | — |
| ~~REQ-009 revision ("Cancelled", correction lines) and TC-09 C7~~ | **Closed v1.2:** REQ-009 r7 decision 6; TC-09 v1.2 C7 | — |
| Board: waiver resolution reference format (decision 3) | HOA board | none yet; C13 asserts only the note rule |
| Board: name a second treasurer before go-live (decision 6) | HOA board | none: F3 uses a fixture |
| ~~NG-1 to NG-19~~ | **Closed v1.2:** all answered in REQ-046 r3.1 / REQ-008 r7.1 | — |
| NG-20: how the own-household refusal is reached (v1.2) | BA | TC-09-I13 (the display); F1 no longer depends on it after PB-5 |

No TC-46 case rests on Q14, Q21 or Q24 (the R1 working defaults), so none carries a "Working default" tag.

## Layer hints for QE (v1.1, SR-7)

**Layer stays TBD on every case**; QE assigns it at triage. These are Sol Arch's suggestions for the lowest layer that can prove each case (owner standard: each scenario once, at the lowest layer), updated for v1.1's new and split ids. They are hints, not decisions.

| Suggested lowest layer | Cases |
|---|---|
| **Unit (plain functions)** | C1–C4, C7, C14, C21, C22, C28 (validator part), D1, D3, D5, J14, J16, J18, K12, G4, G5 (`monthOf`), the status words in A4, A14, A15, B3, B14 |
| **Rules unit tests (emulator, `@firebase/rules-unit-testing`)** | F10, F15–F17, F19–F21, F25, F26, K23 (once NG-10 is answered) |
| **Function integration on the emulator** | B5, B18, B19, C10, C16, C17, C25–C27, D4, E1, E3–E13, E15–E29, F2, F4, F6, F8, F11, F13, F14, F22–F24 (server parts), F27, G1–G6, G10, G13–G15, G17, H1, H5–H8, H11, J6, J10, J21–J23, K3–K8, K10, K13–K16, K18–K22, K26–K32, L1–L9, L11–L14, L17, L18, M1–M15, N3–N6, P1, P2, P5–P7, P11–P14, S3 |
| **Browser (only what a browser alone can show)** | A1–A3, A7, A17, B1, B2, B4, B8, B9, C6, C9, C11, C12, C15, C18, C19, C23, C24, F1, F5, F7, F9, F12, F22, G7, G16, J1–J5, J7, J9, J11–J13, J15, J17, J19, J20, K1, K2, K9, K11, K33, L4–L6, L10, Q-block, R-block, S1, S2; one screen check per refusal copy |
| **Manual / exploratory** | Q2 (real devices), X1–X4, N10, N13 (R2) |

Duplicates to drop at triage, per Sol Arch: B9's server half (already dropped in v1.1; C10 owns it). C8 is kept as the Gherkin example (QR-22), so QE may merge it with C7 at the browser layer.

**v1.2 additions (QA hints only; QE decides):** plain functions: C21, C22, C30 (`parsePesoToCentavos`, `parseCorrectionInput`), C28 (`validateNote`), M10 (`lateBillCorrections`, plain-function rows), K35's n rule; fake-transaction unit: P15 (a); rules: F19, F26, K23 (now answered); emulator functions: B18, B22, E30's data half, G18–G20, J21, J23, J24, K3, L19–L23, M2, M5, M8, M9, M15, M16, M18, M19, P15 (b), P16, F28 (review, SA-9); browser: B20, C29, D12, E14, E22, J19, K35 (one screen check), L18, M17, M20, M21, Q8, Q26–Q30, R3, S1, S2. Sol Arch's SA-16 hints agree for this plan: rules F26; API N3–N5, P15 (N1, N2 retired to TC-15, which holds them as plain functions). Statement rendering rules that TC-09 owns are not repeated here (see "Cross-plan ownership").

## Coverage summary

| Block | Scope | Cases v1 | Cases v1.1 | P1 v1.1 | New in v1.1 | Cases v1.2 | P1 v1.2 | New in v1.2 | Retired (version) |
|---|---|---|---|---|---|---|---|---|---|
| A | Correct one bill | 16 | 17 | 11 | A17 | 17 | 11 | — | — |
| B | Cancel | 15 | 17 | 12 | B18, B19 | 18 | 13 | B20, B22 | B11 (v1.2 review) |
| C | Form input | 23 | 27 | 13 | C25, C26, C27, C28 | 29 | 14 | C29, C30 | — |
| D | Below zero, credit | 11 | 10 | 6 | — | 11 | 7 | D12 | D8 (v1.1) |
| E | Repeats, stale, concurrency | 21 | 29 | 20 | E22–E29 | 30 | 21 | E30 | — |
| F | Roles and rules | 24 | 27 | 19 | F25, F26, F27 | 27 | 19 | F28 (review) | F18 (v1.2) |
| G | Month dating, closed months | 12 | 15 | 9 | G15, G16, G17 | 18 | 12 | G18, G19, G20 | — |
| H | Notifications, log | 13 | 12 | 7 | — | 12 | 7 | — | H12 (v1.1) |
| J | Bulk entry, preview | 22 | 23 | 10 | J23 | 24 | 12 | J24 | — |
| K | Bulk progress, totals, resume | 26 | 32 | 19 | K28–K33 | 33 | 19 | K35 | — |
| L | Bulk repeats, stale, roles | 15 | 16 | 11 | L18 | 21 | 13 | L19–L23 | — |
| M | Late bills after bulk | 11 | 14 | 6 | M13, M14, M15 | 20 | 12 | M16–M22 | M22 (v1.2 review) |
| N | Household figures, other features | 14 | 14 | 4 | — | 11 | 2 | — | N11 (v1.2); N1, N2 (v1.2 review) |
| P | Back-compat, reconciliation, ids, observability | 8 | 10 | 3 | P13, P14 | 12 | 4 | P15, P16 | — |
| S | Save failures | 3 | 3 | 3 | — | 3 | 3 | — | — |
| Q | Usability, responsive | 20 | 22 | 1 | Q24, Q25 | 27 | 1 | Q26–Q30 | — |
| R | Navigation | 13 | 13 | 2 | — | 12 | 2 | — | R8 (v1.2 review) |
| X | Exploratory | 4 | 4 | 0 | — | 4 | 0 | — | — |
| **Total** | | **271** | **305** | **156** | **36** | **329** | **172** | **31** | **9** |

**v1.2:** 305 − 2 retired (F18, N11) + 30 new = **333 live cases** (337 ids), **174 P1** before the review fixes. P1 rose by 18: 15 new P1 cases, four raised (C21, J23 to P1 as approved scenarios or server guards; M9, M10 from P3 to P1 now that NG-1 and NG-2 are decided), one P1 retired (F18). H14, J19, Q8, R8 rose from P3 to P2. **0 pending NG-n.** 32 carry TZ-2. 58/58 Gherkin scenarios traced; all 13 owner decisions mapped.

**After the review fixes (v1.2, 2026-12-13):** 333 − 5 retired (B11, N1, N2 to TC-15; M22 to TC-08-I33; R8 to TC-11) + 1 new (F28) = **329 live cases** (338 ids), **172 P1** (B11, N1, N2 were P1; F28 is P1). **4 Blocked:** G8, K17 (REQ-024 `closeMonth`), N10, N13 (R2). G17 is Planned on a seeded `closed`. TZ-2 now on 33 live cases by tag count (G18, G20, M9, M16 added; B11, M22 retired). 58/58 Gherkin scenarios still traced (scenario 3 and 35 now cite the keeper cases in TC-15 and TC-11).

v1.1: 271 − 2 retired + 36 new = **305 live cases** (307 ids), **156 P1**. P1 rose because the new cancel-repeat, finish, atomicity, rules-matrix and month-total cases are P1; eight v1 cases were lowered to P2 (A12, B4, C8, C13, E10, J13, K21, L3; QR-28). Gaps in id numbering are deliberate (listed under each block; ids are never reused).

**By primary type:** boundary 42, integration 41, security / role 38 (plus 4 security / navigation), negative 38, data integrity 34, happy path 25, usability 22, concurrency 19, navigation 12, UI/UX 10, stale reference 7, back-compat 4, responsive 3, regression 2, exploratory 4.

v1.1 (history): all 39 Gherkin scenarios traced (39/39); all 12 owner decisions mapped; every mandatory type covered. 5 cases Blocked (G8, G17, K17 on REQ-024; N10, N13 on R2). 47 cases were marked pending NG-n (all cleared in v1.2). 31 carried TZ-2. **v1.2: Layer is TBD on all 329 live cases.** Every case has an Expected line and a Don't-assert line; every server refusal cites the Refused contract (RC / RC-B).

## Requirement gaps for the BA

### v1.2: every NG-1 to NG-19 is closed

All 19 gaps were answered by the BA in REQ-046 r3 / r3.1 (approved by the owner 2026-12-13, with decision 13 (a)) and REQ-008 r7 / r7.1; the answers are collected in [GAP-ANSWERS-TC-46](GAP-ANSWERS-TC-46.md). Three answers depart from Sol Arch's proposal: NG-2 (left-out runs are recorded on the `billing.lateBill` payload as `skippedRunIds`, not as `skippedBelowZero` `bill.adjusted` entries), NG-3 (the copy, if a `nothingToCancel` refusal ever reached the screen, is the stale copy, not the save error) and NG-5 ("₱" and exact thousands commas are **accepted**, through the shared `parsePesoToCentavos()` core).

| # | Answer (source) | Cases updated in v1.2 |
|---|---|---|
| NG-1 | Late-bill lines dated in the late bill's Manila month, raising that month's total in the same transaction; one `bill.adjusted` per line, actor = the late biller; no "bill was corrected" notice; no board notice (decision 13 (a)); the "statement is ready" notice states the corrected due (REQ-046 r3, REQ-008 r7 items 3, 6, 7) | M8, M9, M15, P6; new M16, G20 |
| NG-2 | Runs applied in `runNo` order; a run that would go below ₱0.00 is left out and the next tried; `billing.lateBill` payload `appliedRunIds` / `skippedRunIds`; confirm says which run is left out (REQ-008 r7 item 2, REQ-006 r6) | M10; new M17, M18 |
| NG-3 | "Cancel this bill" not offered at ₱0.00; server refuses `nothingToCancel` at step 6 (REQ-046 r3) | B18, Table 1; new B20 |
| NG-4 | Any ₱0.00 due reads "Cancelled", paid or not (REQ-046 r3, REQ-009 r7 decision 6) | D11, Table 1; new D12 |
| NG-5 | One parser core `parsePesoToCentavos()`; 20-character cap; accepts +, -, U+2212, "₱", exact thousands commas; refuses "1,80", ".5", "2 00" (REQ-046 r3.1, SR3-4) | C21, C22; new C29, C30 |
| NG-6 | `validateNote()` counts code points; "{n}/300" counter; cut-paste message (REQ-046 r3) | C15, C27, C28; new Q26 |
| NG-7 | Board notices open the Activity log filtered to Billing, `link: 'activityLog'`, type `billing` (REQ-046 r3, REQ-011 r7) | H14 (R8 retired to TC-11 in the review, PB-6) |
| NG-8 | Start refused at 0 bills to correct; preview copy with "Correct bills" disabled (REQ-046 r3) | J19, J23, Table 3 |
| NG-9 | Escape = the dialog's back; discard prompt when typed; nothing while saving; focus return (REQ-046 r3) | Q8, R3; new Q27–Q30 |
| NG-10 | Run note in `billAdjustmentRunNotes/{period}_{runNo}`, staff-only; the run record holds no note (REQ-046 r3) | F19, F26, J21, K23, K24; new J24 |
| NG-11 | "Pick a reason."; "Reload" button; "You no longer have permission to correct bills." for bulk start and continue (REQ-046 r3) | B15, C11, E14, J9, L14; new L19 |
| NG-12 | The stale check applies to cancel (REQ-046 r3) | B6 |
| NG-13 | An id collision shows the stale copy with "Reload" (REQ-046 r3 outcome table) | E8, E9, E10, E22, E26 |
| NG-14 | A single correction during a bulk run is allowed (REQ-046 r3) | E20, K10 |
| NG-15 | Unknown-outcome copy, same id kept; new id after a success or a definite refusal; bulk `startRequestId` (REQ-046 r3, r3.1 SR3-3) | S1, S2, E22, L18; new E30, L20–L23 |
| NG-16 | Note document stores `cancel`; step 3 matches on it (REQ-046 r3) | A9, E24–E27; new B22 |
| NG-17 | Note document always written (`note: ""`); a missing one is refused at step 3; reconciliation checks every line has one (REQ-046 r3) | A9, A10, E9, E28, K3, M2; new P16 |
| NG-18 | Progress n = the larger of the preview's n and x (REQ-046 r3) | K1, K10, K32, M12; new K35 |
| NG-19 | The billing finish merges; every `monthlyTotals` writer changes only its own fields (REQ-008 r7, SR3-1) | G15; new G18, G19, G20 |

**Also new from r3.1 without an NG number:** `seenLastRunNo` (SR3-2: M19, M20), the late-bill "running" state (M21), `applyCorrectionInTx()` (SR3-5: P15), the late bill into a closed month (TC-08-I33; M22 retired to it in the review, PB-2).

### v1.2: new gap

| # | Gap | Rating | Cases |
|---|---|---|---|
| NG-20 | **How the own-household refusal is reached.** Mock-up 46D says "the ⋯ menu is replaced by the refusal, so no dialog opens" (nothing to press). REQ-009 r7's scenario "The treasurer can't correct their own household's bill" and its UX "Roles" line say she **presses** "Correct this bill" and the copy shows "in the same place". REQ-046's UX line ("the controls show the refusal copy … instead of the dialog") reads either way. All agree no dialog opens. Same finding as TC-09 NG-8. The BA picks one and aligns the mock-up or the REQs | can follow | TC-09-I13 asserts what holds under both (copy visible, no dialog); F1 (write side only since PB-5) asserts nothing is written. Sol Arch review: no answer given (a BA copy decision) |

### v1.1 gap table (history)

Cases marked **pending NG-n** were written against REQ-046 r2 and asserted only what holds under every reading. "Sol Arch proposes" quotes the Sol Arch review of TC-46 v1 (2026-12-07). **Rating:** must-fix before build · should-fix before build · can follow (QR-18).

| # | Gap | Rating | Sol Arch proposes | Pending cases (v1.1) |
|---|---|---|---|---|
| NG-1 | **Late-bill correction line (decision 9 (a)): which `monthMade`, is a month total raised, and is anyone notified or is `bill.adjusted` logged?** The bulk finish sums the lines with `runId == X` once. A late line written afterwards with the run's id is outside that sum. Dated the run's month, the nightly month check (P6) fails or a closed month changes (L-008). Dated the late bill's month, `billHousehold` must raise that month's total, which the REQ doesn't say. Precedent: TC-08 G-18 (`billHousehold` increments `monthlyTotals/{period}.billedCentavos`) | **must-fix before build** | "Date it in the month it is made (L-008), and raise that month's total in the same transaction." `runId` = the run's id; `monthMade` = Manila month of the `billHousehold` transaction; the same closed check as step 5, and if closed the whole late bill is refused with the save-error copy. The completed run record is not changed. Note document copied from the run's staff-only note, `by`/`byName` = the run's starter. One `bill.adjusted` per line (actor = the treasurer who ran `billHousehold`, with `runId`). **No** "Your {period} bill was corrected" and **no** board notification; the BA confirms both. Flag for REQ-008/024: REQ-008's late-bill `billedCentavos` increment can land in a closed month too | M8, M9, M15, P6 |
| NG-2 | **A late bill whose completed bulk corrections would take it below ₱0.00** | should-fix before build | "Apply the completed runs in `runNo` order, each with the worker's own rule: if a run's line would take the bill below ₱0.00, skip that run for this bill, then continue." Completed runs are never changed; each skip is recorded in the late bill's `bill.adjusted` entries (code `skippedBelowZero`, `runId`) and returned to the screen. Copy is the BA's | M10 |
| NG-3 | **"Cancel this bill" on a bill whose due is already ₱0.00** (restated, QR-2). Step 2 exempts `cancel` from the amount checks and step 6 doesn't refuse 0, so as written a cancel on a ₱0.00 bill writes a ₱0.00 line, raises `adjustmentCount`, tells homeowners "Your December 2026 bill was corrected: ₱0.00." and notifies every board member | **must-fix before build** | Server: "a cancel with due = 0 is refused with its own code (`nothingToCancel`) at step 6", never as an input error; a retry of a committed cancel never reaches it (step 3 returns the saved line, NG-16). UI: don't offer "Cancel this bill" when the due is ₱0.00; keep "Correct this bill" for a raise. The direct-refusal copy is the BA's (the save error is acceptable) | B18, Table 1 |
| NG-4 | **The status word after cancelling a paid or partly paid bill.** Decision 8 says "Cancelled" when "nothing was paid" | should-fix before build | Under REQ-009's paid-total model, "the only rule the ledger can implement without a new stored field is: **due ₱0.00 → 'Cancelled'**", with the paid money shown as credit. Anything else needs per-bill allocation stored (a REQ-009 design change), not recommended for R1 | D11 |
| NG-5 | **Amount input forms: the approved mock-up and the server design disagree** (QR-9). Mock-up `amtField()` pattern `[-+]?[0-9,]+([.][0-9]{1,2})?` accepts "+" and commas. Sol Arch's `^-?\d{1,6}(\.\d{1,2})?$` refuses both. A treasurer typing "+200" (as the "+₱200.00" copy invites) or "1,800" would pass the screen and get only the generic save error | should-fix before build | One parser for the single dialog and the bulk form; cap the length, normalise, one anchored pattern (S8786); the server receives integer centavos only. **Accept** surrounding spaces (trim), a leading "+", and U+2212 "−" (mapped to "-"). **Refuse** "₱", thousands commas and ".5", with the amount error | C21 |
| NG-6 | **Note length** (narrowed, QR-8, SR-16). The mock-up answers the screen: `<textarea maxlength="300">`, no counter. Still open: "1–300 characters after trimming" is not defined alike for browser and server. JavaScript `.length` counts UTF-16 units (an emoji counts 2), and `maxlength` counts UTF-16 units too | should-fix before build | Define it once in `corrections.js` (`validateNote`: the same trim, then count code points with `[...s].length`), used by the screen and the function. Recommends a visible counter and blocking at 300 code points | C15, C27, C28 |
| NG-7 | **Where the board notification opens** (the homeowner's opens `dues`) | can follow | "Never the household statement, which the rules refuse to the board." The Activity log filtered to Billing matches REQ-014's board notice; single and bulk can share it | H14 (R8 retired in the review, PB-6) |
| NG-8 | **A bulk preview with 0 bills to correct** (every bill would go below zero) | should-fix before build | Server: "`startBulkAdjustment` refuses when the in-scope count is 0 … so no run, `runNo`, board notification or zero-total `billing.bulkAdjusted` is ever written." Add it to the REQ's "Start refuses" list. The preview copy and a disabled "Correct bills" are the BA's | J19, J23 |
| NG-9 | **Escape on the correction dialog.** The backdrop is specified; Escape isn't, and the automated NAV-06 closes any modal on Escape | should-fix before build | No architectural constraint. Recommends Escape acting as "Go back", asking first if anything has been typed | Q8 |
| NG-10 | **The bulk run's `note` is readable by the board.** It sits in `billAdjustmentRuns`, which the rules open to the board. Firestore can't hide one field, so every board member can read every bulk note, against decision 4, the Privacy note and the Gherkin ("her device's request for … notes is refused") | **must-fix before build** | "Move the note out of the run record." `startBulkAdjustment` writes it to a new staff-only `billAdjustmentRunNotes/{period}_{runNo}` (`note`, `by`, `byName`) in the run's transaction; read by treasurer and admin office only; no client writes. `billAdjustmentRuns` keeps `reasonCode` but **no** note. The worker copies the run note into each household's note document (K24 unchanged). About 0 days. Changes REQ-046 Data changes and SA-001 follow-up 1 | K23, J21, F19 |
| NG-11 | **Missing copy:** no reason picked (single, cancel, bulk); a bulk start or continue refused for a removed role; the label of the reload control on the stale alert (46D2 draws a "Reload" button that isn't in the copy of record) | should-fix before build | Functions return `invalid-argument` for a missing reason and `permission-denied` for a removed role, on every callable. Recommends reusing "You no longer have permission to correct bills." for bulk start and continue, and one "Pick a reason." line under the radio group | C11, B15, L14, E14 |
| NG-12 | **Cancel and the stale check** (QR-5). Step 4 applies `seenAdjustmentCount` to every call; Sol Arch's earlier answer said "a cancel can't go stale either" | **must-fix before build** (QR-5) | "**The stale check applies to cancel.**" The approved step 4 already says so, and the dialog promises "of ₱1,800.00". The earlier phrase meant that the amount sent can't be stale, because none is sent. Proposes closing the gap; the BA records it | B6 |
| NG-13 | **Copy for an id-collision refusal** (same id, different amount, bill or caller) | can follow | The server returns `already-exists` and writes nothing. Recommends showing the **stale copy** (true: the bill now carries the first correction), never the save error ("Nothing was changed" would be false) | E8, E9, E10, E22, E26 |
| NG-14 | **A single correction while a bulk run of that period is running** | can follow | "**Allowed, as designed.**" An existing bill can't be missed; each bulk household transaction re-reads the bill and re-checks below zero. Adds the assertion: if the single correction lands first, the run's below-zero check uses the new due | E20 |
| NG-15 | **What the screen shows after an unknown outcome, and how long the client-made id lives** (QR-10, SR-15). The client can't tell "never arrived" (S1) from "committed, reply lost" (E3), so "We couldn't save the correction. **Nothing was changed.** Try again." can be false. The REQ doesn't say when the browser makes a new `adjustmentId`. Applies to the bulk start too (L18) | should-fix before build | Keep the current copy for definite failures and add an unknown-outcome line that doesn't promise "nothing changed" (for example "We couldn't confirm the correction. Try again; it won't be saved twice."). Design rule: after an unknown-outcome failure keep the same `adjustmentId` and the typed values; make a new id only after a definite refusal or a success | E22, S1, L18 |
| NG-16 | **The repeat key for a cancel** (QR-1, SR-2). Step 3 matches "same bill and amount", but a cancel sends no amount, and after it commits the due is ₱0.00. A retry works out ₱0.00, which doesn't match the saved −₱1,800.00, so the retry is refused as a collision (or, under NG-3's gap, writes a ₱0.00 line) | **must-fix before build** | "The note document also stores `cancel: true/false`. Step 3 matches on caller = `note.by`, `billId`, and either (`cancel` and `note.cancel`) or (not cancel and same `amountCentavos`)." LEARNINGS candidate: "a server-computed amount can't be the repeat key; store the request's shape" | E24, E25, E26, E27 |
| NG-17 | **Is the note document always written?** (QR-13, SR-1). `billAdjustments` has no creator field; `by`/`byName` live only in `billAdjustmentNotes`. If it is written only when a note is typed, step 3 can't tell a repeat from someone else's id (E9), and staff can't see who made a correction with no note | **must-fix before build** | "The note document is **always** written" with every line, single, bulk and late, with `by`, `byName` and `note` empty (`""` or absent). An id whose note document is missing is refused, never "returns saved". Record it as a REQ-046 Data-changes clarification | A9, A10, E9, E28, K3, M2 |
| NG-18 | **The progress count when the worker leaves out a bill the preview counted, or picks up one it didn't** (QR-11, SR-10). Progress "{x} of {n}" uses the preview's n, so it can end at "622 of 623" (K10, E20) or briefly read past n (M12) | should-fix before build | The done line uses the actual count (copy row "Bulk counts"). The BA decides whether progress uses max(n, x) | K10, K32, M12 |
| NG-19 | **The billing run's finish must not wipe corrections in its month** (SR-5; a REQ-008 revision, raised here because only this feature exposes it). REQ-008 **sets** `monthlyTotals/{period}.billedCentavos` from a `sum()` at the finish. A correction made Jan 1–2 creates `monthlyTotals/2027-01.adjustedCentavos` before January's run finishes. A whole-document set would erase it with no error | **must-fix before build** (REQ-008 revision) | The run's finish writes `monthlyTotals` as a field merge, never a whole-document set. Add G15 to TC-08's D-block regression | G15 |

**Cross-document follow-ups (not BA gaps for REQ-046):**
- ~~TC-09's period-status table and C7 say "Paid" for a ₱0.00 bill.~~ **Done in TC-09 v1.2** (C7 "Cancelled").
- TC-08's "REQ-046 plug-in points", R3 and the "Blocked — REQ-046" tags in TC-08 and TC-09 are unblocked by this plan. TC-06 A24 and A33 can move from seeded to live entries.
- ~~REQ-008 revision: closed-month refusal and finish merge.~~ **Done in REQ-008 r7.** SA-001 follow-up 1 gains `billAdjustmentRunNotes` (NG-10 answered).
- **(v1.2) For other plan owners** (not added here, to avoid duplicates): **TC-08** — the "1,80" row in G-10; `oldestUnpaidDue` written by the billing worker, `commitOpeningBalances` and a plain late bill; the late bill's `{period}` closed check; G15 in the D-block regression; R3 unblocked; cross-reference M16–M21 for the late-bill confirm, refusals and stale copy. **TC-06** — the `billing.lateBill` " · {n} correction(s) left out (would go below ₱0.00)" display line and `billing.bulkAdjusted` target type `bill`. **TC-07** — the "1,80" row through the shared parser. **TC-11** — board notices `link: 'activityLog'` with type `billing`; no "bill was corrected" notice for a late bill. **TC-12, TC-14** — `oldestUnpaidDue` written with `openBills`. **TC-15** — "A cancelled overdue bill clears the alert" with "You are fully paid": TC-15-L12 (B11 retired to it in the review, PA-2).
- `COVERAGE-MAP.md` is QE's to update after triage.

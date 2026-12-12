# TC-46: Adjust or cancel a bill (v1.1)

| | |
|---|---|
| Enhancement / fix | Enhancement: new feature. Treasurer corrects or cancels one household's bill as a dated correction line (never an edit), with a reason and a staff-only note; corrects every dues bill of a completed period in one bulk run with preview, progress, stopped, resume and left-out lots; late bills pick up completed bulk corrections; homeowners and every board member are told; a bill brought to ₱0.00 reads "Cancelled". **v1.1 adds** the two reviews' fixes (see Peer review): an Expected and a Don't-assert line on every case, a single "Refused" contract, cancel repeat protection, the month-total wipe and double-finish cases, worker idempotency and atomicity, split screen/server cases, a decision → cases table, mutation targets and Layer hints for QE |
| Source | [REQ-046 Adjust or cancel a bill](../requirements/REQ-046-adjust-or-cancel-a-bill.md), **r2, approved** by the owner 2026-12-07 ("Approve all as shown"): Option A; decisions 1 to 12 as recommended (2 (a) raise and lower, ₱100,000.00 limit, no limit on cancel; 4 (a) board sees log, billing card and notifications, not statements; 6 (a) own household refused; 7 (a) board notified; 8 (a) "Cancelled"; 9 (a) late bills apply completed bulk corrections; 10 (a) dues bills of completed periods only; 11 (a) opening-balance corrections don't move month totals; 12 (a) R1 writes `oldestUnpaidDue`, not `totals/receivables`). 39 Gherkin scenarios, Data changes with the seven ordered checks, Copy of record, Sol Arch review (approved 2026-11-29) and cross-review note |
| Version | **v1.1** (file name unchanged). v1 was commit `33dca1f` |
| Depends on / precedent | [REQ-008](../requirements/REQ-008-monthly-billing-run.md) (bills, `kind`, `adjustedCentavos` 0 on create, billing worker lease and page loop, `billHousehold` late bills, "stopped" from `heartbeatAt`, run finish **sets** `monthlyTotals/{period}.billedCentavos` from a `sum()`), [REQ-009](../requirements/REQ-009-statement-of-account.md) (statement, ledger `amount + adjusted`, credit oldest first, status words, correction lines in the order made (G-8); **revision pending** to add "Cancelled"), [REQ-006](../requirements/REQ-006-activity-log.md) (`bill.adjusted`, new `billing.bulkAdjusted`), [REQ-011](../requirements/REQ-011-in-app-notifications.md) (two new event codes), [REQ-012](../requirements/REQ-012-approve-or-reject-a-payment.md) review answer 3 and [REQ-014](../requirements/REQ-014-void-an-approved-payment.md) (repeat-before-stale check order; own-household refusal; board notified of every void), [REQ-015](../requirements/REQ-015-homeowner-dashboard.md) (`openBills`, overdue alert), REQ-018 (R2: `oldestUnpaidDue` reader, `totals/receivables`), REQ-023 / REQ-024 (R2 drafts: collections, `closeMonth`), [REQ-002](../requirements/REQ-002-roles-and-permissions.md) (`staff/{uid}`, board read-only) |
| Sibling test documents | [TC-08](TC-08-monthly-billing-run-v1.md) (B8, S3, R3, D/E/F worker blocks, I-block late bills, "REQ-046 plug-in points"), [TC-09](TC-09-statement-of-account-v1.md) (C5, C7, C9, I4, J12, J13, mismatch report, register row 2a), [TC-06](TC-06-activity-log-v1.md) (A24, A33 seeded sentences), [TC-11](TC-11-in-app-notifications-v1.md) (catalogue delivery), [TC-12](TC-12-approve-or-reject-a-payment-v1.md) (allocation), [TC-14](TC-14-void-an-approved-payment-v1.md) (HH-J fixture, concurrent `openBills` writers), [TC-15](TC-15-homeowner-dashboard-v1.md) (overdue alert). Where a sibling owns a behaviour, the case here says "cross-reference" and checks only the correction side |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (**Open**: no viewport meta; the correction dialog and the bulk flow must fit 375 px, Q11, Q24). No other defect exists; no code yet |
| Lessons applied | LEARNINGS **L-004** (role checked against `staff/{uid}` and `members/...`; stale-token cases F6, F21, F25, L14), **L-006** (mock-up reuse: statement and billing card are ported in REQ-008/009; only the dialog, preview and result are new), **L-008** (corrections dated in the month made; closed months never change: G-block, G17, M8), **L-009** (overdue and "stopped" worked out when read, never stored: B10, K12, N5), **L-013** (`totals/receivables` owned by REQ-018, not written here: N6). **REQ-012 / REQ-014 repeat-and-stale lesson** (a retry after a lost reply must hit the repeat check before the stale and closed-month checks, **on the cancel path too**: E3 to E7, E22 to E27, status enumeration Table 2) |
| App version | **Anticipated.** No application code exists; development is on hold. Approved UX: screens 46A, 46A2–46A6, 46B, 46B2, 46B3, 46C, 46D, 46D2–46D4 of [req-005-011-mockup.html](../mockups/req-005-011-mockup.html) (REQ-046 tab). **46C2 and 46E are the rejected alternatives** (decision 8 (b), 9 (b)) and are **not** planned. Where the mock-up answers a detail the REQ doesn't (note `maxlength="300"` with no counter; overflow button "More actions for {period}"; a "Reload" button on the stale alert), the case cites the mock-up |
| Source files / functions touched (anticipated) | Callables `adjustBill({adjustmentId, billId, amountCentavos \| cancel, reasonCode, note, seenAdjustmentCount})`, `startBulkAdjustment({period, amountCentavos, reasonCode, note, expectedBillCount, expectedAdjustedSumCentavos})`, `continueBulkAdjustment`; the bulk task-queue worker (lease and page loop **shared** with REQ-008's billing worker); REQ-008's `billHousehold` (applies completed bulk corrections, refuses while one runs) and its run finish (`monthlyTotals` write); `shared/domain/corrections.js` (`parseCorrectionInput`, `dueAfter`, `largestReduction`, `bulkPreview`, and a note validator, NG-6); `shared/domain/ledger.js` `summariseOpenBills()` (now also returns `oldestUnpaidDue`); `shared/domain/dates.js` (`monthMade` in Asia/Manila); collections `billAdjustments`, `billAdjustmentNotes`, `billAdjustmentRuns`, `billAdjustmentPeriods` (and `billAdjustmentRunNotes` if NG-10 is answered as Sol Arch proposes), `bills` (`adjustedCentavos`, new `adjustmentCount`), `households` (`billedCentavos`, `balanceCentavos`, `openBills`, `oldestUnpaidDue`), `monthlyTotals/{m}.adjustedCentavos`, `notifications`, `auditLog`; rules and three indexes; nightly reconciliation (two new checks); bulk heartbeat alert; staff statement (REQ-009), Monthly billing card (REQ-008), homeowner Dues & Payments, board Activity log |
| Architecture | SA-001 r6 Final does **not** yet carry the four new collections, `adjustmentCount`, `adjustBill` / bulk functions or `oldestUnpaidDue` (Sol Arch follow-ups 1 to 3 in REQ-046). Cases asserting those carry **Provisional — SA-001 follow-up** |
| Environment | **Firebase Emulator Suite (Auth, Firestore, Functions with task queues) or `hoa-portal-staging` only. Never production.** Controllable server clock; two sessions at once; admin SDK reads; fault injection in a test build; a 623-household seed for scale cases. Both brands |
| Author / date | QA, 2026-12-07 (v1); QA, 2026-12-07 (v1.1, review fixes) |
| Status | **v1.1 approved by the owner, 2026-12-13 ("Yes, approve and send"); the 19 gaps sent to the BA.** The QA peer review ("Pass with fixes") and the Sol Arch review (6 must-fix) are applied. Every fix to the plan itself is applied. Findings that need REQ-046 to change are gaps for the BA, and the affected cases are marked **pending NG-n**. Seven gaps are **must-fix before build**: NG-1, NG-3, NG-10, NG-12, NG-16, NG-17, NG-19. 305 live cases (156 P1). Not QE-triaged; every case is `TBD — QE` |

**Tags used on cases**

- **TZ-2** (owner standard, 2026-11-30): date-dependent. "Today" is passed in as a fixed server-clock instant, **never the real date**. Run with the server process in **UTC and Asia/Manila**, and the browser / runner in **Asia/Manila and America/Los_Angeles**. The expected Manila result is the same in every combination.
- **Plain function**: the rule lives (or must live) in a pure helper with inputs in and a result out (no DOM, database or clock read); "today" or the server instant is an argument. If the build puts it in screen code, that is a finding (owner standard), not a reason to test higher. Lowest-layer suggestions are in "Layer hints for QE", not in the cases.
- **Provisional — SA-001 follow-up**: asserts a REQ-046 design detail not yet in SA-001.
- **Blocked — R2**: needs a screen from REQ-018, REQ-020, REQ-023, REQ-024, REQ-034 or REQ-039. **Blocked — REQ-024**: needs `closeMonth`.
- **Pending NG-n** (v1.1): the case is written against the current REQ-046 r2. The named part changes once the BA answers NG-n. Where the REQ is silent, the case asserts only what holds under every reading. Sol Arch's proposed answer is quoted in the gap list.
- **Staging note**: controllable clock, task-queue control (pause, kill or duplicate a worker task), dropped reply (response discarded after the server commits), fault injection, two sessions, admin SDK, 623-household seed, data in an old or inconsistent shape.
- **Lane: exclusive — asserts {figure}**: the case asserts an app-wide figure (a month total, "no other notification"); run it alone.
- **Control**: a negative control. A test build with the named mutation must make the case fail (owner's mutation standard; see "Mutation targets").
- **(v1.1: …)**: the case is new in v1.1, or its expected result changed, with the review finding id.

**The "Refused" contract (RC, v1.1, QR-6).** A case that says **Refused (RC)** asserts all of these:
1. The callable returns an error. The code is named where the REQ or Sol Arch names one (`permission-denied`, `invalid-argument`, `failed-precondition`, `already-exists`); otherwise any error code is accepted.
2. No `billAdjustments` or `billAdjustmentNotes` document exists with the request's id.
3. The bill's `adjustedCentavos` and `adjustmentCount`, the household's `billedCentavos`, `balanceCentavos`, `openBills` and `oldestUnpaidDue`, and the `monthlyTotals/{month}` document are unchanged (compared before and after, by admin SDK).
4. No notification and no `auditLog` entry refers to the request's id.

**RC-B** (bulk calls) adds: no new `billAdjustmentRuns` document, no run-note document, and `billAdjustmentPeriods/{period}` unchanged. A screen case that shows a refusal asserts the copy only and cites the server case that owns RC.

**One behaviour per case.** A screen case asserts one screen outcome; a data case names no screen wording; a rule case calls the function or rules directly. v1.1 split every case that mixed them (QR-7). Where a behaviour is owned by a sibling plan, the case here is a cross-reference, not a repeat.

---

## Peer review (v1.1)

Two independent reviews of v1 (commit `33dca1f`), both dated **2026-12-07**, both read-only.

| Review | Reviewer | Verdict | Must-fix | Should-fix | Nit |
|---|---|---|---|---|---|
| QA peer review (QR-1 to QR-28) | Independent QA | Pass with fixes | 6 | 15 | 7 |
| Sol Arch review (SR-1 to SR-24, answers to NG-1 to NG-14, new NG-15) | Sol Arch | Strong; 6 must-fix | 6 | 10 | 8 |

**Outcome:** of 52 findings, **34 fixed in the plan**, **16 fixed in the plan and also moved to a gap** (the REQ must change; cases marked pending NG-n), **1 moved to a gap only** (QR-5), **1 not applied** (SR-24, which asks for no change). By review: **QA** 18 fixed · 9 fixed + gap · 1 gap only; **Sol Arch** 16 fixed · 7 fixed + gap · 1 not applied. "Moved to NG-n" means the cases are written against REQ-046 r2 and flagged pending NG-n.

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

**Cross-plan follow-up:** TC-09's period-status table and TC-09-C7 say **"Paid"** for a bill whose due is ₱0.00. That contradicts REQ-046 decision 8 ("Cancelled"), which this plan asserts (B3, B14). TC-09 must be revised with REQ-009's pending revision. Until then, the two plans disagree on purpose.

---

## Roles and what crosses between them

| Role | In this feature |
|---|---|
| **Treasurer** (`treasurer`, S-TREAS ZZ Carmela Cruz, linked to HH-T) | Corrects or cancels one bill from a household's statement (`#/homeowners/{id}/statement`); never on HH-T, where the refusal copy replaces the controls (decision 6). Starts and continues bulk runs on Collections → Monthly billing; HH-T **is** included in a bulk run. Sees the note line, toasts and every refusal |
| **Second treasurer** (S-TREAS-2 ZZ Noel Santos, no household) | Corrects HH-T; the concurrent partner for stale, race and Continue cases |
| **Admin office** (`admin`, S-ADMIN ZZ Paolo Aquino) | Sees corrections and notes read-only on statements with "Only the treasurer can correct bills."; no controls; functions refuse. No Collections in R1 |
| **Board** (`board`, S-BOARD ZZ Rosa Villanueva, S-BOARD-2 ZZ Ben Ramos) | Sees corrections in the Activity log, past bulk runs on the billing card (read-only) and one notification per single correction and per bulk run. Never statements, lines or notes (decision 4). Functions refuse |
| **Homeowner** (linked member of the corrected household) | Gets "Your {period} bill was corrected: {signed amount}."; sees "Corrected: {signed amount} ({reason})", "{status} · {amount} left" and "Cancelled" on Dues & Payments. Never the note. No controls |
| **Guard**, signed-in stranger | No access to anything here |
| **System** | Bulk worker (task queue); `billHousehold` (late bills); nightly reconciliation |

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
| 4 | `billAdjustments.monthMade` (`YYYY-MM`, Manila, server-made) | `adjustBill`; bulk: fixed at run start; late bill: pending NG-1 | `monthlyTotals/{monthMade}` key (data); nightly reconciliation; REQ-023 collections (R2). **Deliberately not shown in R1** | G1, G4, G5, G6, K16, M8, P6 |
| 5 | `billAdjustments.runId` (null for single) | Bulk worker, `billHousehold` | Finish sum query (`runId == X`); `createdCount` invariant (K30); reconciliation. **Deliberately not shown** | K6, K30, P7 |
| 6 | `billAdjustmentNotes.note`, `by`, `byName` (always written with every line: pending NG-17) | `adjustBill`, bulk worker, `billHousehold` | Staff note line "Note: {note} · {name}" (treasurer, admin office only; hidden when the note is empty). `by`: step 3's "made by the caller" (NG-17). **Never** homeowner, board, notifications, audit, function logs | A3, A9, A10, A16, E9, E28, F7, F16, H7, H11, K24 |
| 6a | `billAdjustmentNotes.cancel` (v1.1; pending NG-16) | `adjustBill` | Step 3 repeat match for a cancel retry. **Deliberately not shown** | E24, E25, E26 |
| 7 | `bills.adjustedCentavos` | Same, same transaction as the line | Statement due amount and status (REQ-009 ledger); `adjustBill` below-zero check; reconciliation (lines sum to it) | A6, D1, P5 |
| 8 | `bills.adjustmentCount` (new; missing = 0) | Same, raised by 1 per line | `adjustBill` stale check (step 4) against the dialog's `seenAdjustmentCount` | E12, E13, P1, P2, K31 |
| 9 | `bills.amountCentavos` (never changes) | — (REQ-008 only) | Statement "billed ₱1,800.00" | A6 |
| 10 | `households.billedCentavos`, `balanceCentavos` (`paidCentavos` untouched) | `adjustBill`, bulk worker, `billHousehold` | Statement summary and balance; directory balance (REQ-003); dashboard balance tile (REQ-015) | A5, A17, N7, N8 |
| 11 | `households.openBills` | Same, via `summariseOpenBills()` | Dashboard overdue alert (REQ-015); statement overdue amount | B11, N1–N5 |
| 12 | `households.oldestUnpaidDue` (Manila `YYYY-MM-DD` or null) | Same, via `summariseOpenBills()` | **Deliberately not shown in R1** (decision 12); first read by REQ-018's delinquent list (R2), REQ-020, REQ-034. Data check here | N1, N2, N3, N10 |
| 13 | `totals/receivables` | **Not written in R1** (decision 12) | — (REQ-018 owns it) | N6 |
| 14 | `monthlyTotals/{monthMade}.adjustedCentavos` (dues only; bulk once at finish) | `adjustBill`; bulk finish transaction; late bill: pending NG-1 | **Not shown on an R1 screen**; REQ-023/024/039 (R2); nightly reconciliation. Must survive the billing run's finish (NG-19) | G1, G10, G15, K6, K28, P6 |
| 15 | `billAdjustmentPeriods/{period}` `lastRunNo`, `runningRunNo` | `startBulkAdjustment`; cleared at finish | Start check ("already running"); `billHousehold` refusal while running. **Deliberately not shown** | L1, L2, M5 |
| 16 | `billAdjustmentRuns` `status`, `createdCount`, bills in scope, `heartbeatAt`, `leaseUntil`, `cursor`, started by/at, finished at | Start, worker, continue | Billing card progress "{x} of {n}", stopped line (derived from `heartbeatAt`), done line (treasurer, board). `cursor`, `leaseUntil` **deliberately not shown** | K1, K2, K11, K26, L10 |
| 16a | Run record `monthMade` and amount per bill (v1.1) | `startBulkAdjustment` | Worker (each line's `monthMade` and amount); finish (which month's total); done line and board notification ("by {signed amount} each") | K2, K16, K20, J21 |
| 17 | `billAdjustmentRuns.skipped[]` (unique households) | Worker | "{n} left out because it would go below ₱0.00: {lots}" under the done line | K8, K9, K30 |
| 18 | Bulk run note (pending NG-10: in `billAdjustmentRuns` today; Sol Arch proposes `billAdjustmentRunNotes/{runId}`) | Start | Each corrected household's staff note line (copied per household). **Never** the board | K23, K24 |
| 18a | `billAdjustmentRunNotes/{runId}` (v1.1; exists only if NG-10 is answered as proposed) | `startBulkAdjustment` | Worker and late bills copy it into each line's note document; treasurer and admin office may read it | K23, K24 |
| 19 | Homeowner notification "Your {period} bill was corrected: {signed amount}." id `{eventCode}_{adjustmentId}_{uid}` | `adjustBill`, bulk worker | Each linked person's bell; opens Dues & Payments (`dues`) | H1–H5, K18, R7 |
| 20 | Board notification (single and bulk), bulk id `{eventCode}_{runId}_{uid}` | `adjustBill`; bulk finish | Each board member's bell; destination pending NG-7 | H6, H8, K7, K20, K28, R8 |
| 21 | `auditLog` `bill.adjusted` (per line), `billing.bulkAdjusted` (per run) | Functions | Activity log (treasurer, board, admin office) | H10, K22, P12 |
| 22 | Status "Cancelled" (derived: ₱0.00 due; NG-4 for a paid bill) | Nobody (derived by the ledger) | Homeowner and staff statement, statement PDF | B2, B3, B14 |
| 23 | Status "{status} · {amount} left" on a corrected period (derived) | Nobody | Homeowner and staff statement | A4, A14, A15 |

No read-back cell is empty: rows 4, 5, 6a, 12, 14, 15 are deliberately not shown in R1 and are proven by data checks. Row 18a exists only once NG-10 is answered.

### Status enumerations

**Table 1: bill state × single-bill action** (REQ-009 statuses plus "Cancelled"; "past due" means today in Manila is after the due date)

| Bill state ↓ | "Correct this bill" / "Cancel this bill" shown (treasurer, not own household) | `adjustBill` lower | `adjustBill` raise | Cancel | Status after a lower to > ₱0.00 | Cases |
|---|---|---|---|---|---|---|
| Unpaid, not yet due | Both | Saved | Saved | Saved → "Cancelled" | "Unpaid · {x} left" | A1–A8, B2 |
| Overdue (nothing paid) | Both | Saved | Saved | Saved → "Cancelled", no longer overdue | "Overdue · {x} left" | A14, B10 |
| Partly paid | Both | Saved | Saved | Saved; paid part becomes credit (pending NG-4 for the word) | "Partly paid · {x} left" | A15 |
| Paid | Both | Saved → credit | Saved → "Partly paid · {x} left" | Saved; pending NG-4 for the word | "Paid" | D6, D9, D11 |
| Cancelled (₱0.00 due) | Correct: yes; Cancel: pending NG-3 (Sol Arch proposes not offered) | Refused below zero (largest ₱0.00) | Saved (undo of a cancel) | Pending NG-3; under every reading no ₱0.00 line, notification or log entry | — | D1, B16, B18 |
| Corrected earlier, still due | Both | Saved down to ₱0.00 | Saved | Saved: minus the current due | "{status} · {x} left" | A11, B5 |
| Opening balance (`kind: opening`) | Both, "Balance before {month}" wording | Saved; no month total | Saved; no month total | Saved, no limit | as dues | B7, G9, G10 |
| Opening credit (`openingCredit`) | Neither | Refused | Refused | Refused | — | F22, F27 |
| Own household (caller linked) | Neither; refusal copy | Refused | Refused | Refused | — | F1, F2 |
| Deactivated household | Both | Saved; nobody notified | Saved | Saved | as dues | F24 |
| Old shape (no `adjustmentCount`) | Both | Saved; count becomes 1 | Saved | Saved | as dues | P1, K31 |
| Late bill made after a bulk run | Both | Saved | Saved | Saved | as dues | M1 |

**Table 2: `adjustBill` check order** (1 role and own household · 2 input · 3 repeat · 4 bill and stale · 5 closed month · 6 below zero · 7 write). One row per situation a request can meet. The bill (and the note document for step 3) is **read** before the steps run; the steps **decide** in the stated order (v1.1, SR-23). Cases assert the outcome, and for a missing bill only "Refused (RC)".

| Situation | Decided at | Outcome | Cases |
|---|---|---|---|
| Fresh request, all good | 7 | Saved | A1 |
| Caller not treasurer (claim or `staff/{uid}` missing) | 1 | Refused, `permission-denied` | F6, F8, F11, F13, F14 |
| Caller linked to the bill's household | 1 | Refused, own-household copy | F2, F4 |
| Repeat by a caller whose role was removed since | 1 | Refused (never "saved") | E7 |
| Bad input (amount 0, > 10,000,000, fraction, wrong type, both `cancel` and an amount, bad reason, note rules, id shape) | 2 | Refused, `invalid-argument` | C10, C16, C17, C26, C27, E11 |
| Same id, same caller, same bill and amount | 3 | Returns the saved correction; writes nothing | E3, E4 |
| … and another correction landed in between | 3 | Still returns saved (never stale) | E5 |
| … and the month closed in between | 3 | Still returns saved (never save error) | E6 |
| **Repeat of a cancel** (same id, caller, bill, `cancel: true`) (v1.1, QR-1) | 3 | Returns the saved cancel; writes nothing (pending NG-16) | E24, E27 |
| … after another correction landed in between (v1.1) | 3 | Still returns the saved cancel (pending NG-16) | E25 |
| Same id, different amount, bill or caller | 3 | Refused, `already-exists` (copy pending NG-13) | E8, E9, E10, E22 |
| Same id, first a cancel, then an amount (v1.1) | 3 | Refused (pending NG-16) | E26 |
| Id exists but its note document is missing (v1.1, SR-1) | 3 | Refused, never "returns saved" (pending NG-17) | E28 |
| Bill missing, or `openingCredit` | 1 or 4 (build-dependent) | Refused (RC) | F23, F27 |
| `adjustmentCount` ≠ seen (cancel included, NG-12) | 4 | Stale copy | E12, E13, E16, B6 |
| `monthlyTotals/{monthMade}.closed` true | 5 | Save-error copy | G3, G14 |
| `monthlyTotals/{monthMade}` doesn't exist yet | 5 | Treated as open; saved | G13 |
| Cancel with due already ₱0.00 (v1.1, QR-2) | 6 (Sol Arch proposes) | Pending NG-3; never a ₱0.00 line | B18 |
| Result below ₱0.00 | 6 | Below-zero copy with the largest amount | D1, D3, D4 |
| Over limit **and** below zero | 2 | Over-limit (not below-zero) | C9, C26 |

**Table 3: period × bulk action** (REQ-008 run state for the period; bulk run state from `billAdjustmentPeriods` / `billAdjustmentRuns`; "stopped" = running with `heartbeatAt` older than 5 minutes, derived)

| State ↓ / action → | Offered in the period list | Start | Continue | Late bill (`billHousehold`) for this period | Card shows | Cases |
|---|---|---|---|---|---|---|
| No billing run completed for any period | "Correct every bill" not shown | Refused | — | REQ-008 rules | Card without the entry | J1 |
| Period's billing run running or stopped | Not offered | Refused, save-error copy if it reaches the screen | — | REQ-008 rules | — | J5, J6, J7, J8 |
| Billing run completed, no bulk run | Offered | Allowed, `runNo = lastRunNo + 1` | Refused | Allowed, no correction line | Entry | J3, J21, M7 |
| Billing run completed, 0 bills in scope (v1.1) | Offered | Pending NG-8 (Sol Arch proposes refused) | — | Allowed | Preview | J19, J23 |
| Bulk running, heartbeat fresh | Offered | Refused "already running" | Refused (live lease) | **Refused** | Progress | L1, L3, L17, M5 |
| Bulk running, stopped (> 5 min) | Offered | Refused "already running" | Lease taken, resumes from cursor | **Refused** | Stopped + "Continue correcting" | K11, K13, M5 |
| Bulk stopped, two Continues at once | — | — | One worker | — | Progress | K14 |
| Two workers or a duplicated task reach the finish (v1.1) | — | — | — | — | Done once | K28 |
| Bulk completed | Offered (a second run allowed) | Allowed, next `runNo` | Refused | Allowed, **gets every completed run's line** | Done (+ left-out) | J22, L17, M1, M4 |
| Bulk completed, its `monthMade` closed before the finish (v1.1) | — | — | — | — | Blocked — REQ-024 | G17 |
| Preview open, count or sum changed since | — | Refused, bulk-stale copy | — | — | Preview | L4–L8 |
| Preview open, −x then +x on one bill (count and sum unchanged) | — | Allowed (the check can't see it; the result is still correct) | — | — | Progress | L9 |
| Start committed, reply lost, same treasurer retries (v1.1) | — | One run only (copy pending NG-15) | — | — | Progress | L18 |

---

## Test plan

### 1. Smoke

No new screen, tab or menu item: REQ-046 adds controls to the staff statement (REQ-009) and the Monthly billing card (REQ-008), and new lines to the homeowner statement. **Smoke additions for QE:**

1. Treasurer opens a fixture household's statement; a period's overflow (phone) or row (desktop) shows "Correct this bill" and "Cancel this bill"; "Correct this bill" opens the dialog with Correction (₱), Reason, Note; "Go back" closes it (no page error).
2. On a completed fixture run, the Monthly billing card shows "Correct every bill"; the period picker opens.
3. Homeowner's Dues & Payments renders a fixture "Corrected: −₱200.00 (Wrong rate)" line and a "Cancelled" period.
4. Board's billing card shows a fixture completed bulk run read-only, with no "Correct every bill".

### 2. Acceptance

Every REQ-046 r2 Gherkin scenario (39) maps to at least one case. A scenario with no case would block closing the story. **(v1.1)** ids changed by splits are updated.

| # | REQ-046 scenario | Cases |
|---|---|---|
| 1 | Lower one bill | A1, A2, A3, A4, A5, A17, A6 |
| 2 | Cancel one bill | B1, B2, B3, B4 |
| 3 | A cancelled overdue bill stops counting as overdue | B10, B11, N1, N10 |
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
| 17 | The homeowner is told | H1, F18, F16 |
| 18 | Every board member is told (decision 7) | H6, H7 |
| 19 | Corrections are logged and dated in the month they are made | H10, H11, G1, G2 |
| 20 | Correcting an opening balance doesn't change the month's totals (decision 11) | G9, G10, H4 |
| 21 | Only the treasurer can correct | F7, F8, F15 |
| 22 | The board sees corrections in the activity log, not on statements (decision 4) | F9, F10, F11 |
| 23 | A homeowner cannot correct | F12, F13 |
| 24 | The correction fails to save | S1, S2 |
| 25 | Choosing the period (decision 10) | J3, J4 |
| 26 | Preview, then correct the whole period | J11, K1, K2, K3, K33, K4, K6 |
| 27 | Opening balances are never part of a bulk correction (decision 10) | K5, J14 |
| 28 | A period still being billed is not offered (decision 10) | J5, J6, J7 |
| 29 | A late bill after a bulk correction gets the correction too (decision 9 (a)) | M1, M2, M3 |
| 30 | A late bill can't be added while a bulk correction is running (decision 9 (a)) | M5 |
| 31 | The board is told of a bulk correction (decision 7) | K20 |
| 32 | Bills that would go below zero are left out and listed | J15, K8, K9 |
| 33 | An interrupted bulk correction is finished, not repeated | K11, K13, K14 |
| 34 | Pressing Correct bills twice runs once | L1, L2 |
| 35 | The period has changed since the preview opened | L4, L7 |
| 36 | A single correction made after the preview opened | L5, L6, L8 |
| 37 | Nothing to correct | J1 |
| 38 | Only the treasurer can start or continue a bulk correction | L10, L11, L12 |
| 39 | The bulk correction is logged once | K22 |

**39/39 traced.** Data-changes rules without a scenario are covered too: the seven-step order (Table 2), cancel repeats (E23–E27), `adjustmentCount` (E13, P1, K31), note document split (F16, F10, F26), `monthMade` from the server (G6), `openBills` / `oldestUnpaidDue` (N1–N5), no `totals/receivables` (N6), bulk month total once (K6, K7, K28), worker atomicity and idempotency (K29, K30), deterministic ids (P7), indexes and allow-lists (P11, P12), reconciliation (P5, P6), observability (P13, P14).

### Owner decisions → cases (v1.1, QR-20)

| Decision | What it settled | Cases |
|---|---|---|
| 1 | Option A: one bill or a whole period, as correction lines | The whole plan (A–M) |
| 2 (a) | Raise and lower; ₱100,000.00 per correction; no limit on cancel | A8, C6, C7, C25, B7, B8, B19, J18 |
| 3 | Four reasons; note required for "Waived by the board" and "Other"; homeowner sees the reason, never the note | C12, C13, C17, F18 |
| 4 (a) | Board sees log, billing card and notifications, not statements; admin office read-only | F7, F9, F10, F19, K23, L10 |
| 5 | Undo is a correction the other way; nothing deleted | A11, A12, B16, J22 |
| 6 (a) | Own household refused; bulk still includes it | F1–F4, K4, R13 |
| 7 (a) | Every board member told of each single correction and each bulk run, never the note | H6, H7, H8, K20, K21, F24 |
| 8 (a) | ₱0.00 with nothing paid reads "Cancelled", never "Paid" | B2, B3, B14 (D11 pending NG-4) |
| 9 (a) | Late bills apply completed bulk corrections; refused while one runs | M1–M15 |
| 10 (a) | Bulk: dues bills of completed periods only, latest first | J3–J8, J14, K5 |
| 11 (a) | Opening-balance corrections listed but don't move month totals | G9, G10, P6 |
| 12 (a) | R1 writes `oldestUnpaidDue`, not `totals/receivables` | N1–N6 |

### 3. Regression

- **REQ-008 billing worker (top risk).** The lease and page loop are extracted into a helper shared with the bulk worker, and `billHousehold` changes (applies completed bulk corrections, refuses while one runs). A change to approved billing code. Re-run TC-08 D-block (worker), E-block (idempotency), F-block (resume, lease 4:59/5:01, woken old worker), I-block (late bills, I4, I19, I31), B8, S3, S6. TC-08 R3 unblocks (corrections exist). TC-08's "REQ-046 plug-in points" table is satisfied by this plan.
- **REQ-008 run finish and month totals (v1.1, SR-5).** The run's finish sets `monthlyTotals/{period}.billedCentavos`; if it writes the whole document, it erases corrections already made that month. **G15** must run with TC-08's D-block finish cases (NG-19).
- **`oldestUnpaidDue` added to four other writers** (decision 12): billing worker, `commitOpeningBalances`, `decidePayment` (REQ-012), `voidReceipt` (REQ-014). Each must write it from the same `summariseOpenBills()` call. Re-run TC-12 allocation cases and TC-14 F13, H11, H12 with a check that `oldestUnpaidDue` equals `openBills[0].dueDate` after each write (N5 gives the rule).
- **REQ-009 statement and ledger.** New status word "Cancelled" and "{status} · {amount} left" on corrected periods. **TC-09's period-status table and C7 still say "Paid" for a ₱0.00 bill**: they contradict decision 8 and must be revised with REQ-009's pending revision (cross-plan follow-up). Re-run TC-09 C5, C9, I4, J12, J13 (unblocked), the mismatch report, credit oldest first, and the statement PDF.
- **REQ-015 dashboard.** `openBills` and the overdue alert (TC-15 D5, L3).
- **REQ-006 / REQ-011 lists.** New audit code `billing.bulkAdjusted` and two event codes must deploy before the functions (CS-13). Re-run TC-06 A24, A33 (now live, not seeded) and TC-11's catalogue delivery.
- **REQ-002 roles.** Treasurer-who-is-a-homeowner now has a third own-household refusal; role removal with a stale token (TC-02).
- **REQ-003 directory balance** shows the corrected balance (N7).
- **Known failure patterns** that apply: see the table below.

**Existing specs and screens QE should re-run:** `smoke.spec.js` (SMK-admin-* for Homeowners and Collections, SMK-owner-* for Dues & Payments, plus the four additions), `navigation.spec.js` NAV-06 (Escape on modals, NG-9), NAV-07 / NAV-08 (375 px, DEF-001); TC-06, TC-08, TC-09, TC-11, TC-12, TC-14, TC-15 once written.

**Not affected:** sign-in (TC-01), invitations (TC-04), privacy notice (TC-05), dues settings (TC-07: the rate is read, never written by a correction; N14), payment submission screens (TC-10) other than the balance they show, receipts (TC-13: a correction never touches a receipt), announcements (TC-16, TC-17), guard gate, guest passes, amenities, vehicles, requests.

### Known failure patterns, checked

| Pattern | Applies? | Cases |
|---|---|---|
| Copy promises what the code doesn't do | Yes: "It will be {amount}.", "Correction saved.", "Each household is told", "Nothing was changed" (false after a lost reply: NG-15), "Bills already corrected won't be corrected again", "Cancelled" vs "Paid", "Cancel … of ₱1,800.00?" | A1, A7, K18, S3, E22, K13, B3, B6 |
| A value written for one role, never shown back | Yes: note, `by`, `byName`, `monthMade`, `oldestUnpaidDue`, `skipped[]`, run note | Register rows 4, 6, 12, 17, 18 |
| Status-gated rule checked for one transition only | Yes: every bill state (Table 1), every check-order situation incl. cancel repeats (Table 2), every period / run state (Table 3) | Tables 1–3 |
| Same concept, different word on another screen | Yes: "Correction" never "adjustment"; signed amounts; "Balance before {month}" with no "bill" | Q15, Q16, B17 |
| Dates computed in UTC where the user means local | Yes, sharply: `monthMade` at Manila midnight (16:00 UTC), year end, overdue after a cancel, line date and done time on screen, bulk continued across months, late-bill line month | G3–G6, G16, B10, K2, K16, M15 |
| A derived figure doesn't refresh after a related write | Yes: balance, `openBills`, overdue alert, directory balance, open statement; a month total erased by a later run finish | A17, B11, N7, N8, R12, G15 |
| Zero and "not set" look the same | Yes: ₱0.00 "Cancelled" vs no bill; `oldestUnpaidDue` null vs none; missing `adjustmentCount` = 0; missing `monthlyTotals` doc = open; no note vs empty note; a ₱0.00 cancel | B14, N1, P1, G13, A10, B18 |
| A write silently refused by security rules | Yes: every client write to the new collections, `bills`, totals | F15 |
| Double-tap / two devices create duplicates | Yes: Save twice, Cancel twice, lost reply (correct and cancel), 10 parallel calls, Correct bills twice, two devices, two Continues, two finishers, duplicated worker task, late bill twice | E1, E23, E3, E24, E15, E27, L1, L2, K14, K28, K30, M13 |
| Stale reference | Yes: bill changed in the dialog, preview stale, role removed, month closed, worker woken late, late bill between check and start | E12, L4, L5, F5, G3, K15, M12 |
| Backdrop click loses work or leaves stale state | Yes: dialog doesn't close on backdrop | Q7 |
| A modal appearing mid-flow blocks the next action | Low: important announcements (REQ-017) target homeowners at sign-in, not the treasurer mid-dialog | X1 charter |
| Assumed SDK/network behaviour baked into a case | Yes: dropped reply simulated by discarding the response after commit (Staging note), not by assuming SDK retry behaviour | E3, E24, S1 |
| Data leaking across households or roles | Yes: note to homeowners, board, logs; other households' lines; board reading run notes; removed staff with a live token | F10, F16, F17, F25, F26, H7, H11, K23 |

### Scenario list by mandatory type

- **Happy path:** A1–A8, A11, B1, B2, B7, F3, J11, K1–K4, M1.
- **Negative:** amount empty / 0 / 3 decimals / over limit / wrong type; reason missing; note missing; below zero; own household; role removed; admin, board, homeowner, guard, stranger; direct client writes; reused id (correct and cancel); `adj_` id; missing note document; `openingCredit`; missing bill; closed month; stale bill; stale preview; period not completed; 0 bills in scope; bulk already running; late bill during a run; ₱0.00 cancel. C1–C3, C7–C17, C26, C27, D1, D3, D4, E7–E12, E26, E28, F1–F27, G3, G14, J5–J8, J10, J23, L1–L8, L11–L14, M5, B18.
- **Boundary:** ₱100,000.00 accepted, ₱100,000.01 refused; −₱0.01; ₱0.00 forms; centavo parse (0.29, 1.15) and bulk totals (−₱0.50 × 623); largest reduction exact and +1 centavo; cancel ₱108,000.00 (no limit); 300 / 301 note characters and code points; 23:59:59 Dec 31 vs 00:00:00 Jan 1 Manila; stopped at 4:59 vs 5:01; 623 households; 0 eligible bills. C4–C7, C15, C22, C25, C27, C28, D2, D3, B7, B8, B19, G4, G5, G16, J16, J18, J19, K12, K27.
- **Usability:** labels and hints, minus on a phone keypad, radio group, announced result and errors, on-blur validation, typed input kept, reserved space, 44 px targets, 375 px (single and bulk), focus, loading, empty, polite progress, contrast, overflow button name. Q-block, C18, C19, S2.
- **Navigation:** treasurer to and from the statement and the billing card; Go back / Cancel; refresh mid-dialog and mid-run; homeowner from the notification; board's destination (NG-7); deep links refused for homeowner, guard, admin office; menu highlight. R-block.
- **Also:** security (F), integration (H, N), concurrency (E15–E21, E23, E27, E29, K14, K28, M12, M13), back-compat (P1–P4, K31), responsive (Q11, Q12, Q24), data integrity (K6, K7, K28–K30, M14, P5–P7, G15), exploratory (X).

### Logic that must sit in plain functions (for QE's layer choice)

| Helper (anticipated) | Inputs → result | Cases it alone can prove |
|---|---|---|
| `parseCorrectionInput(text)` | string → `{centavos}` or an error code; length cap before the pattern; integer arithmetic | C1–C8, C21, C22 |
| Note validator (NG-6) | text → trimmed note or error; same count (code points, if NG-6 is answered as proposed) on screen and server | C14, C15, C27, C28 |
| `dueAfter(bill, correction)` | amount, adjusted, correction → due (never below 0) | A1 (result line), A8, D2 |
| `largestReduction(bill)` | amount + adjusted → largest amount that may be taken off | D1, D3, D5 |
| `bulkPreview(bills, amount)` | dues bills, amount → `{n, total, leftOut[]}` | J14–J19 |
| `summariseOpenBills(bills, paidCentavos)` | → `{openBills, oldestUnpaidDue}` | N1–N5 |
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
| `oldestUnpaidDue` from `openBills[last]` | N2 |
| Raise `monthlyTotals` per household instead of once at the finish | K6 |
| Drop the "status is running" check at the finish | K28 |
| Whole-document set of `monthlyTotals` at the billing run's finish | G15 |
| `createdCount` raised outside the household transaction | K30 |
| Opening corrections counted in `monthlyTotals` | G10 |
| Late bill skips completed runs | M1, M4 |
| Own-household check removed | F2 |
| Over-limit check also applied to cancel | B19 |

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
**Role:** none. **Tags:** Provisional — SA-001 follow-up · pending NG-17 (note document always written), NG-16 (`cancel` field)
- **Setup:** A2.
- **Expected:** `billAdjustments/{id}` holds `billId`, `householdId`, `period` 2026-12, `kind` dues, `amountCentavos` −20000, `reasonCode` wrongRate, `monthMade` 2026-12, `runId` null, `at`, and **no** note, `by` or `byName` field. `billAdjustmentNotes/{same id}` holds `note`, `by` = S-TREAS uid, `byName` "ZZ Carmela Cruz".
- **Don't assert:** the auto id's characters; whether the note document carries `cancel: false` until NG-16 is answered.

#### TC-46-A10: A correction without a note shows no note line, and its note document still records the author
**Priority** P2 · **Type** Boundary (empty) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; data. **Tags:** pending NG-17 · (v1.1: SR-1, QR-13)
- **Action:** Correct HH-A by −200, "Wrong rate", note left empty.
- **Expected:** the correction line shows with no "Note:" line (not an empty "Note:  · ZZ Carmela Cruz"). `billAdjustmentNotes/{id}` exists with `by` = S-TREAS uid, `byName` "ZZ Carmela Cruz" and an empty `note` (`""` or absent) (pending NG-17; under r2, at minimum the line exists and no note line shows).
- **Don't assert:** whether an empty note is stored as `""` or left out.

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
**Role:** Homeowner, Treasurer, Admin office. **Tags:** Plain function (status) · cross-plan conflict with TC-09 C7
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
**Role:** Treasurer, Second treasurer. **Tags:** pending NG-12 (Sol Arch proposes closing it: step 4 applies) · Staging note: two sessions
- **Setup:** S-TREAS opens the cancel dialog on HH-A ("of ₱1,800.00"); S-TREAS-2 corrects −200.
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
- **Don't assert:** the dashboard (B11).

#### TC-46-B11: After the cancel the dashboard shows no overdue alert
**Priority** P1 · **Type** Integration (REQ-015) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-OSCAR). **Tags:** TZ-2 · cross-reference TC-15
- **Setup:** B10.
- **Expected:** the dashboard has no overdue alert and its balance tile reads ₱0.00.
- **Don't assert:** alert wording when present (TC-15).

#### TC-46-B14: A bill brought to ₱0.00 by a typed correction also reads "Cancelled"
**Priority** P1 · **Type** Boundary (status) · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** Plain function
- **Action:** treasurer corrects HH-A by `-1800`, "Billed in error".
- **Expected:** December 2026 reads "Cancelled" with ₱0.00 left; never "Paid".
- **Don't assert:** the line text (B2 owns the pattern).

#### TC-46-B15: The cancel dialog requires a reason, and a note for "Waived by the board" or "Other"
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** pending NG-11 (no-reason copy)
- **Expected:** with no reason picked, "Cancel bill" saves nothing; with "Other" and an empty note, "Add a note explaining the correction." shows under the note field.
- **Don't assert:** the no-reason message (NG-11).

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

#### TC-46-B18: A cancel of a bill already at ₱0.00 never writes a ₱0.00 line
**Priority** P1 · **Type** Negative (copy honesty) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** pending NG-3 (must-fix before build) · (v1.1: QR-2)
- **Setup:** HH-A3 (due ₱0.00), new id. **Action:** `adjustBill` with `cancel: true`.
- **Expected (every reading):** no `billAdjustments` line with amount 0; `adjustmentCount` unchanged; no "Your December 2026 bill was corrected: ₱0.00." notification; no board notification; no `bill.adjusted`. (Sol Arch proposes a refusal coded `nothingToCancel`, and "Cancel this bill" not offered on screen.)
- **Don't assert:** the error code or any screen copy until NG-3 is answered.

#### TC-46-B19: The server accepts a cancel whose due is above 10,000,000 centavos
**Priority** P1 · **Type** Boundary (server) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (direct call). **Tags:** (v1.1: split from B8, QR-7) · Control: apply the limit to cancel → must fail
- **Setup:** HH-OB (due 10,800,000).
- **Expected:** `adjustBill` with `cancel: true` succeeds; the line is −10,800,000.
- **Don't assert:** screen copy (B8).

*(B12, B13 not used: their content is N1 and N10.)*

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
- **Action:** `amountCentavos` as 0, 10,000,001, −10,000,001, 150.5, `"200"`, `NaN`, `Infinity`, `-0`, 10,000,000.5, `Number.MAX_SAFE_INTEGER + 2`; and a call with **both** `cancel: true` and an amount.
- **Expected:** each Refused (RC), `invalid-argument`.
- **Don't assert:** the error message text.

#### TC-46-C11: Without a reason picked, the correction can't be confirmed
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** pending NG-11 · (v1.1: screen only; C17 owns the server, QR-7)
- **Expected:** "Continue" doesn't open the confirm while no reason is picked.
- **Don't assert:** the message shown (NG-11; Sol Arch proposes "Pick a reason.").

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

#### TC-46-C15: The note box stops at 300 characters, with no counter
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** mock-up 46A2 `noteField()` (`maxlength="300"`) · pending NG-6 (counting unit, counter) · (v1.1: QR-8)
- **Action:** type 305 letters into the note box.
- **Expected:** the box holds 300 letters; no error; no counter shown (as the mock-up draws it).
- **Don't assert:** a counter, if NG-6 adds one.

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

#### TC-46-C21: The amount parser treats other input forms as decided
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Plain function · pending NG-5 (should-fix before build) · (v1.1: reframed as a parser case, SR-17)
- **Action:** `parseCorrectionInput` with "+200", "1,800", "₱200", " 200 ", "−200" (U+2212), ".5".
- **Expected (every reading):** the single dialog and the bulk form use the same parser and give the same result per input; whatever the parser accepts reaches the server as an integer. (Sol Arch proposes: accept "+200" → 20000, " 200 " → 20000, "−200" → −20000; refuse "1,800", "₱200", ".5" with the amount error.)
- **Don't assert:** which way each input goes until NG-5 is answered.

#### TC-46-C22: An over-long amount is capped before the pattern and refused quickly
**Priority** P2 · **Type** Boundary (S8786) · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Plain function
- **Action:** a 10,000-character digit string; "1000000" (7 digits).
- **Expected:** both refused with the amount or over-limit error; the 10,000-character input returns in under 50 ms (no backtracking).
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

#### TC-46-C27: The server refuses a note over 300 for any reason
**Priority** P1 · **Type** Negative (server guard) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** pending NG-6 (unit) · (v1.1: split from C15, QR-7)
- **Action:** a 301-letter note with "Wrong rate".
- **Expected:** Refused (RC), `invalid-argument`.
- **Don't assert:** the counting unit for non-Latin text (C28).

#### TC-46-C28: Screen and server count a note with an emoji the same way
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** pending NG-6 · Plain function · (v1.1: SR-16)
- **Action:** a note of 299 letters + one emoji (300 code points, 301 UTF-16 units); then 300 letters + one emoji.
- **Expected (every reading):** for each note, the screen and the server agree (both accept or both refuse). (Sol Arch proposes counting code points: the first accepted, the second refused.)
- **Don't assert:** which way until NG-6 is answered.

*(C20 not used: the result line is Q4.)*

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
**Role:** Homeowner. **Tags:** pending NG-4 (status word; Sol Arch proposes "Cancelled")
- **Setup:** HH-A2. **Action:** cancel December.
- **Expected:** the summary reads "₱1,800.00 credit".
- **Don't assert:** the period's status word until NG-4 is answered.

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
- **Don't assert:** the screen shown between the two presses (E22, NG-15).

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

#### TC-46-E8: Reusing an id with a different amount is refused
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** pending NG-13 (copy)
- **Setup:** id X saved at −200. **Action:** same id X, −300.
- **Expected:** refused, `already-exists`; the original line unchanged; no second line, notification or audit entry.
- **Don't assert:** the screen copy (NG-13; Sol Arch proposes the stale copy).

#### TC-46-E9: Reusing another treasurer's id is refused
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Second treasurer (direct call). **Tags:** pending NG-13, NG-17 · (v1.1: concrete, QR-13)
- **Setup:** id X saved by S-TREAS (note document `by` = S-TREAS). **Action:** S-TREAS-2 sends id X with the same bill and amount.
- **Expected:** refused, `already-exists`; never "returns saved"; nothing written.
- **Don't assert:** the copy.

#### TC-46-E10: Reusing an id for a different bill is refused
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** pending NG-13
- **Expected:** refused, `already-exists`; nothing written to either bill.
- **Don't assert:** the copy.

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

#### TC-46-E14: After a stale refusal, reloading and correcting again saves
**Priority** P2 · **Type** Usability (recovery) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** mock-up 46D2 · pending NG-11 (the control's label) · (v1.1: QR-25)
- **Expected:** the stale alert offers a reload control (drawn as "Reload" in 46D2); using it shows the current due in a reopened dialog; a new correction then saves.
- **Don't assert:** the control's label until NG-11 is answered.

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
**Role:** Treasurer, Second treasurer. **Tags:** pending NG-14 (Sol Arch: allowed as designed) · Staging note
- **Expected:** the single correction saves; the bill's `adjustedCentavos` equals the sum of its lines; the bill has at most one line from the run; if the single correction landed first, the run's below-zero check used the new due (it is in `skipped[]` if the result would go below zero).
- **Don't assert:** the progress count (K32).

#### TC-46-E21: The same treasurer's second tab gets the stale message after the first tab saved
**Priority** P2 · **Type** Stale reference · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** the stale copy in the second tab (different id); one line.
- **Don't assert:** the first tab's state.

#### TC-46-E22: After a lost reply, editing the amount and saving never makes a second correction unseen
**Priority** P1 · **Type** Data integrity (copy honesty) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** pending NG-15 (copy, id lifetime), NG-13 · Staging note: dropped reply · (v1.1: QR-10, SR-15)
- **Action:** save −200 (commits, reply lost); the screen shows an error; change −200 to −300; save.
- **Expected (every reading):** at most one line for the bill (−200); if a second request is refused, the screen doesn't say "Nothing was changed" while −200 is saved; reloading shows the −200 line. (Sol Arch proposes keeping the same id after an unknown outcome, so the second save is a collision refused with the stale copy.)
- **Don't assert:** the copy after the lost reply until NG-15 is answered.

#### TC-46-E23: Pressing "Cancel bill" twice quickly saves one cancel
**Priority** P1 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: QR-1)
- **Setup:** HH-A. **Action:** double-tap "Cancel bill".
- **Expected:** exactly one line (−₱1,800.00); `adjustmentCount` 1; "Saving…" and both buttons disabled while in flight.
- **Don't assert:** request count.

#### TC-46-E24: Retrying a cancel after a lost reply returns the saved cancel, with no stale message
**Priority** P1 · **Type** Data integrity (retry) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** pending NG-16 (must-fix before build) · Staging note: dropped reply · Control: repeat key ignores `cancel` · (v1.1: QR-1, SR-2)
- **Action:** cancel commits; reply discarded; press "Cancel bill" again (same id).
- **Expected:** "Correction saved."; exactly one line (−₱1,800.00); no stale copy; no ₱0.00 line; one notification per person.
- **Don't assert:** how the server matches the repeat (NG-16).

#### TC-46-E25: A cancel retry still returns the saved cancel after another treasurer's raise
**Priority** P1 · **Type** Data integrity (check order) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** pending NG-16 · Control: swap steps 3 ↔ 4
- **Setup:** S-TREAS cancels HH-A (reply lost); S-TREAS-2 raises +100; S-TREAS retries.
- **Expected:** "Correction saved."; S-TREAS's cancel line exists once; no stale copy; due ₱100.00.
- **Don't assert:** S-TREAS-2's toast.

#### TC-46-E26: The same id sent first as a cancel, then with an amount, is refused
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** pending NG-16, NG-13
- **Expected:** the second call refused, `already-exists`; the cancel line unchanged; nothing else written.
- **Don't assert:** copy.

#### TC-46-E27: Ten parallel cancels with one id create one line
**Priority** P1 · **Type** Concurrency (CS-8) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** pending NG-16
- **Expected:** one line (−₱1,800.00); no ₱0.00 line; totals moved once.
- **Don't assert:** which call committed.

#### TC-46-E28: An existing id whose note document is missing is refused, never "returns saved"
**Priority** P2 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** pending NG-17 (must-fix before build) · Staging note: seed a line without a note document · (v1.1: SR-1)
- **Expected:** the call is refused; nothing written; the response doesn't echo the existing line.
- **Don't assert:** the error code until NG-17 is answered.

#### TC-46-E29: Two −1,000 corrections racing on ₱1,800.00 never take the bill below zero
**Priority** P1 · **Type** Concurrency (isolation) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** Control: read the bill outside the transaction → both save and due goes below zero (the case must then fail) · (v1.1: split from E16, SR-9)
- **Setup:** HH-A; both treasurers read `adjustmentCount` 0 and send −100,000 centavos with different ids at the same moment.
- **Expected:** one line; the other refused (stale or below zero); due ₱800.00; `adjustedCentavos` never below −180000.
- **Don't assert:** which refusal the loser gets.

## F. Roles and rules

#### TC-46-F1: On their own household's statement the treasurer sees the refusal instead of the controls
**Priority** P1 · **Type** Security (decision 6) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS on HH-T). **Tags:** —
- **Expected:** "You can't correct your own household's bill. Another treasurer must do it."; no "Correct this bill" or "Cancel this bill"; no dialog opens.
- **Don't assert:** where on the card the refusal sits.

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
- **Don't assert:** the correction line (F18).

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

#### TC-46-F18: The homeowner's statement shows the reason, never the note
**Priority** P1 · **Type** Security (privacy) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "(Wrong rate)" shown; no "Note:" text; the note text appears nowhere in the page or its network responses.
- **Don't assert:** —

#### TC-46-F19: Run records are readable by treasurer and board only, and never carry a note the board can read
**Priority** P2 · **Type** Security (rules) · **Layer** TBD — QE · **Writes** No
**Role:** all five. **Tags:** pending NG-10 (must-fix before build) · (v1.1: QR-4)
- **Expected:** `billAdjustmentRuns` and `billAdjustmentPeriods` readable by treasurer and board; refused for admin office, homeowner and guard. Under every reading, a board read returns no bulk note text (K23 owns the note check).
- **Don't assert:** the run note document until NG-10 is answered.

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
**Role:** treasurer, treasurer linked to HH-T, admin office, board, homeowner of HH-A, homeowner of HH-M, guard, stranger, unauthenticated, former member with a live token. **Tags:** pending NG-10 (run note row) · (v1.1: SR-14)
- **Expected:** for each of `billAdjustments`, `billAdjustmentNotes`, `billAdjustmentRuns`, `billAdjustmentPeriods` × each principal × get and list, the outcome matches the REQ's rules line (lines: household members, treasurer, admin office; notes: treasurer, admin office; runs and periods: treasurer, board), each allowed or refused explicitly. A homeowner's list of `billAdjustments` filtered by `householdId == HH-A` succeeds; the same list with no filter, or filtered by HH-M, is refused. The treasurer linked to HH-T may still **read** HH-T's lines (decision 6 refuses writing, not reading).
- **Don't assert:** writes (F15).

#### TC-46-F27: The server refuses a correction of an opening credit
**Priority** P2 · **Type** Negative (server) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** (v1.1: split from F22, QR-7)
- **Expected:** `adjustBill` on HH-OC's `openingCredit` record (amount and cancel) Refused (RC).
- **Don't assert:** the step that refuses.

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
**Role:** Treasurer. **Tags:** TZ-2 · Lane: exclusive — asserts `monthlyTotals/2027-01` · Control: whole-document set at the run's finish → must fail · pending NG-19 (REQ-008 revision) · (v1.1: SR-5)
- **Setup:** clock Jan 1, 2027 09:00 Manila. Correct HH-A December by −200, so `monthlyTotals/2027-01.adjustedCentavos` = −20000.
- **Action:** start and finish the January 2027 billing run.
- **Expected:** `monthlyTotals/2027-01.adjustedCentavos` is still −20000, and `billedCentavos` equals the run's sum.
- **Don't assert:** other fields of the document.

#### TC-46-G16: The correction line's date shows in Manila on a browser in another zone
**Priority** P2 · **Type** Boundary (dates on screen) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Homeowner. **Tags:** TZ-2 · (v1.1: QR-16)
- **Setup:** clock Jan 1, 2027 00:30 Manila (Dec 31 08:30 PST); browser in America/Los_Angeles.
- **Action:** correct HH-A December by −200.
- **Expected:** the line reads dated "Jan 1, 2027" on both statements, not Dec 31, 2026.
- **Don't assert:** the time of day, if shown.

#### TC-46-G17: A bulk run finishing into a month already closed never changes that month
**Priority** P2 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Blocked — REQ-024 · TZ-2 · Staging note (seed `closed: true`) · (v1.1: QR-12)
- **Setup:** bulk run started Dec 31, 2026 (`monthMade` 2026-12), stopped; December then closed (seeded, as REQ-024 would refuse it).
- **Action:** continue the run on Jan 2, 2027 until it finishes.
- **Expected (every reading):** `monthlyTotals/2026-12` never changes after `closed` became true.
- **Don't assert:** whether the finish is refused or redirected until REQ-024 decides.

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

#### TC-46-H14: Tapping the board notification opens the agreed destination
**Priority** P3 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Board. **Tags:** pending NG-7 (Sol Arch proposes the Activity log filtered to Billing)
- **Expected (every reading):** the destination opens without a no-access page; it is never a household statement.
- **Don't assert:** the exact route until NG-7 is answered.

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
**Role:** Treasurer. **Tags:** Plain function (shared `parseCorrectionInput`; C-block owns each rule)
- **Expected:** `150000` shows "A correction can't be more than ₱100,000.00."; "Other" with an empty note shows "Add a note explaining the correction." (the same copy as the single dialog).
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

#### TC-46-J19: A preview with no bill left to correct can't be started from the screen
**Priority** P3 · **Type** Boundary (empty) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** pending NG-8 · (v1.1: screen half; J23 owns the server, QR-7)
- **Setup:** every December bill cancelled.
- **Expected (every reading):** the preview states 0 bills to correct (or blocks the start); no December bill gets a line.
- **Don't assert:** the preview copy or whether the button is disabled until NG-8 is answered.

#### TC-46-J20: While starting, "Correct bills" reads "Saving…" and both buttons are disabled
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: slow the function
- **Expected:** "Saving…"; "Correct bills" and "Cancel" disabled until the result.
- **Don't assert:** a spinner.

#### TC-46-J21: The run record holds the start facts
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up · pending NG-10 (note location)
- **Expected:** `billAdjustmentRuns/2026-12_1` holds period, `runNo` 1 (= `lastRunNo` + 1), `monthMade` 2026-12, amount −20000, reason code, bills in scope 623, status running, started by and at; `billAdjustmentPeriods/2026-12.runningRunNo` = 1.
- **Don't assert:** where the note is stored until NG-10 is answered (Sol Arch proposes `billAdjustmentRunNotes/2026-12_1` and no note on the run record).

#### TC-46-J22: A second bulk run of a period stacks on the first with its own run number
**Priority** P2 · **Type** Happy path (undo) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** SEED-5
- **Setup:** run 1 completed (−200). **Action:** run +200.
- **Expected:** `runNo` 2; ids `adj_2026-12_2_{hh}`; each bill has both lines; each due back to ₱2,000.00.
- **Don't assert:** notifications (K18).

#### TC-46-J23: The start function refuses a run with 0 bills in scope
**Priority** P2 · **Type** Negative (server) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** pending NG-8 (Sol Arch proposes refused) · (v1.1: split from J19, QR-7)
- **Setup:** every December bill cancelled.
- **Expected (every reading):** no `billAdjustments` line is written for any December bill. (If NG-8 is answered as proposed: Refused (RC-B), so no run, no board notification and no zero-total `billing.bulkAdjusted`.)
- **Don't assert:** whether a run record, board notification or log entry is created until NG-8 is answered.

## K. Correct every bill: progress, done, resume, totals

#### TC-46-K1: The card counts "Correcting December 2026… 0 of 623" upward
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** SEED-623 · pending NG-18 (whether x may pass n)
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
**Role:** none. **Tags:** SEED-623 · pending NG-17 (note document per line) · (v1.1: screen half in K33, QR-7)
- **Expected:** 623 lines with `runId` 2026-12_1 and ids `adj_2026-12_1_{hh}`, one per December dues bill; each bill's `adjustedCentavos` −20000 and `adjustmentCount` 1; each line has a `billAdjustmentNotes` document with the same id (pending NG-17).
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
**Role:** Second treasurer mid-run. **Tags:** Staging note · pending NG-18 (progress count)
- **Setup:** SEED-5 run −200; before the worker reaches HH-M, S-TREAS-2 corrects HH-M by −1,900.
- **Expected:** HH-M in `skipped[]` and in the done line's left-out list; the done line's n and total are what was actually corrected (4 bills, −₱800.00).
- **Don't assert:** the progress line's final figure until NG-18 is answered.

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
- **Don't assert:** destination (NG-7).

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
**Role:** Board; Treasurer, Admin office, Homeowner, Guard. **Tags:** pending NG-10 (must-fix before build) · (v1.1: rules case, SR-3, QR-4)
- **Expected (every reading):** no read the board can make returns the bulk note's text. **If NG-10 is answered as proposed:** as S-BOARD, get `billAdjustmentRuns/2026-12_1` → the document has no `note` field; get `billAdjustmentRunNotes/2026-12_1` → refused. Treasurer and admin office → allowed; homeowner and guard → refused.
- **Don't assert:** the run-note document's name until NG-10 is answered.

#### TC-46-K24: Each bulk-corrected statement shows the run's note to staff
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Admin office. **Tags:** —
- **Expected:** "Note: {note} · ZZ Carmela Cruz" under each run line on the staff statement.
- **Don't assert:** where the run note was copied from (NG-10).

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
**Role:** Treasurer. **Tags:** pending NG-18 · (v1.1: QR-11)
- **Setup:** K10.
- **Expected (every reading):** the done line shows the actual count (4 bills, −₱800.00); the progress line never shows a total lower than the bills already corrected.
- **Don't assert:** the progress line's last value ("4 of 5" or "5 of 5") until NG-18 is answered.

#### TC-46-K33: After the run, a corrected household's statement shows the run's correction
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-MARIA, HH-M in SEED-623). **Tags:** (v1.1: split from K3, QR-7)
- **Expected:** December 2026 shows billed ₱2,000.00 with "Corrected: −₱200.00 (Wrong rate)" and "Unpaid · ₱1,800.00 left".
- **Don't assert:** stored values (K3).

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
**Role:** S-TREAS-R. **Tags:** pending NG-11 (copy; Sol Arch proposes the permission copy)
- **Expected:** Refused (RC-B), `permission-denied`; the preview stays open.
- **Don't assert:** the copy until NG-11 is answered.

#### TC-46-L17: Continue on a completed run, or on a running run with a fresh lease, is refused
**Priority** P2 · **Type** Negative (state) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (direct call). **Tags:** —
- **Expected:** both refused; the completed run unchanged; the fresh run keeps its lease holder.
- **Don't assert:** message text.

#### TC-46-L18: Retrying the start after a lost reply never makes a second run
**Priority** P1 · **Type** Data integrity (retry) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** pending NG-15 (copy) · Staging note: dropped reply · (v1.1: QR-14)
- **Action:** "Correct bills" commits, reply discarded; press "Correct bills" again.
- **Expected:** exactly one run (`runNo` 1); each bill ends with at most one line from it.
- **Don't assert:** the copy on the retry ("already running" today; NG-15).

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
**Role:** none. **Tags:** Provisional — SA-001 follow-up · pending NG-17 · (v1.1: atomicity moved to M14, QR-7)
- **Setup:** M1.
- **Expected:** line `adj_2026-12_1_{HH-L}` with `runId` 2026-12_1 and amount −20000; bill `adjustedCentavos` −20000, `adjustmentCount` 1; the household's billed total includes both the bill and the line; a note document with the same id exists (pending NG-17).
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
**Role:** Treasurer. **Tags:** —
- **Expected:** `billHousehold` refused in both states; no December bill for HH-L; `billedThrough` unchanged.
- **Don't assert:** the screen copy (REQ-008's).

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

#### TC-46-M8: The late-bill correction line is dated and totalled so no closed month changes and the month check balances
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** pending NG-1 (must-fix before build) · Lane: exclusive — asserts `monthlyTotals/2026-12` · (v1.1: SR-4, QR-3)
- **Setup:** M1.
- **Expected (every reading):** no closed month's document changes; after the nightly check, P6 is clean. **If NG-1 is answered as proposed:** the line's `monthMade` is the Manila month of the `billHousehold` transaction (2026-12 here), `runId` is the run's id, and `monthlyTotals/2026-12.adjustedCentavos` is 20000 lower in the same transaction.
- **Don't assert:** the stored `monthMade` until NG-1 is answered.

#### TC-46-M9: The late-bill household's notifications and log for the correction
**Priority** P3 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** U-LITO; Board. **Tags:** pending NG-1
- **Expected (every reading):** U-LITO gets REQ-008's "statement ready" notification for the late bill. **If NG-1 is answered as proposed:** one `bill.adjusted` with the `runId`; no "Your December 2026 bill was corrected" and no board notification.
- **Don't assert:** the correction notifications until NG-1 is answered.

#### TC-46-M10: A late bill whose bulk corrections would take it below zero
**Priority** P3 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** pending NG-2
- **Setup:** runs 1 (−1,500) and 2 (−1,500) completed on ₱2,000.00 bills (run 2 left most bills out).
- **Expected (every reading):** HH-L's late bill never goes below ₱0.00. **If NG-2 is answered as proposed:** run 1's line is written, run 2 is skipped for HH-L and recorded with `skippedBelowZero`; due ₱500.00.
- **Don't assert:** the skip record until NG-2 is answered.

#### TC-46-M12: A late bill and a bulk start at the same moment never leave a December bill without a decision
**Priority** P2 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** Staging note · pending NG-18 (progress may pass n) · (v1.1: third outcome, SR-10)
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
**Role:** none. **Tags:** pending NG-1 · TZ-2 · Lane: exclusive — asserts `monthlyTotals/2026-12` and `2027-01` · (v1.1: SR-4)
- **Setup:** December bulk −200 made Dec 8, 2026; clock Jan 5, 2027. **Action:** bill HH-L late for December.
- **Expected (every reading):** `monthlyTotals/2026-12` doesn't change if December is closed; P6 is clean. **If NG-1 is answered as proposed:** the line's `monthMade` is 2027-01, `monthlyTotals/2027-01.adjustedCentavos` is 20000 lower, and December's total is unchanged.
- **Don't assert:** the stored `monthMade` until NG-1 is answered.

*(M11 not used.)*

## N. Household figures and other features

#### TC-46-N1: Cancelling the only open bill empties `openBills` and sets `oldestUnpaidDue` to null
**Priority** P1 · **Type** Boundary (zero vs not set) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Plain function (`summariseOpenBills`) · Provisional — SA-001 follow-up · (v1.1: type, SR-19)
- **Setup:** HH-O.
- **Expected:** `openBills` is an empty list; `oldestUnpaidDue` is `null` (not "", not 0, not the old date).
- **Don't assert:** the dashboard (B11).

#### TC-46-N2: Cancelling the oldest of two open bills moves `oldestUnpaidDue` to the next due date
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up · Control: take `openBills[last]` · (v1.1: type, SR-19)
- **Setup:** HH-O2. **Action:** cancel November.
- **Expected:** `oldestUnpaidDue` is the string `"2026-12-31"` (the same Manila `YYYY-MM-DD` as `openBills[0].dueDate`), never a timestamp.
- **Don't assert:** —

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

#### TC-46-N11: The statement PDF shows corrections and "Cancelled" but never the note
**Priority** P2 · **Type** Security (privacy) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** cross-reference TC-09
- **Setup:** B2 plus a corrected period with a note.
- **Expected:** the PDF lists "Corrected: …" lines and "Cancelled"; the note text appears nowhere in it.
- **Don't assert:** PDF layout.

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
**Role:** none. **Tags:** Staging note · pending NG-1 (late-bill lines) · Control: seeded mismatch
- **Expected:** clean with opening corrections present (G9) and after a late bill (M1); a seeded mismatch is reported naming the month.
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

*(P3, P8, P9, P10 not used.)*

## S. Save failures

#### TC-46-S1: A request that never reaches the server shows the save error
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Staging note (block the request before it leaves the browser; no SDK retry behaviour assumed) · pending NG-15
- **Expected:** "We couldn't save the correction. Nothing was changed. Try again."; no line for the bill.
- **Don't assert:** the copy for a lost reply (E22, NG-15).

#### TC-46-S2: After the save error, amount, reason and note are kept
**Priority** P1 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** S1.
- **Expected:** the form shows the same amount, reason and note.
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

#### TC-46-Q8: Escape on the dialog
**Priority** P3 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** pending NG-9 (Sol Arch proposes Escape = Go back, asking first if typed)
- **Expected (every reading):** Escape never saves, and never discards typed input without the treasurer choosing to.
- **Don't assert:** whether Escape closes the dialog until NG-9 is answered.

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

#### TC-46-R3: "Go back" on the form closes the dialog and saves nothing
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** the dialog closes; the statement is unchanged; no `billAdjustments` document exists for that attempt.
- **Don't assert:** —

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

#### TC-46-R8: The board goes from the correction notification to its destination
**Priority** P3 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Board. **Tags:** pending NG-7
- **Expected (every reading):** a board-reachable screen opens, never a no-access page; the board menu highlights the item for that screen.
- **Don't assert:** the route until NG-7 is answered.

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
**Role:** Homeowner, Board, Guard. **Charter:** look for the note text in every screen, notification, log, PDF, network response and function log a non-staff role can reach, including bulk notes.
- **Expected:** a session note; any place the note appears for a non-staff role filed as a security defect.
- **Don't assert:** a fixed path.

---

## Cases that hinge on open decisions or later releases

| Open item | Who decides | Cases |
|---|---|---|
| REQ-024 `closeMonth` (not built; refusal while a bulk run is unfinished carried there) | Another BA / REQ-024 | G8, G17, K17 |
| R2 readers of `oldestUnpaidDue`, `adjustedCentavos` (REQ-018, REQ-020, REQ-023, REQ-024, REQ-034, REQ-039) | Treasurer with the accountant (how corrections show) | N10, N13 |
| REQ-009 revision ("Cancelled", correction lines) and TC-09 C7 | BA, then QA | B3 (asserts REQ-046's decision 8) |
| Board: waiver resolution reference format (decision 3) | HOA board | none yet; C13 asserts only the note rule |
| Board: name a second treasurer before go-live (decision 6) | HOA board | none: F3 uses a fixture |
| NG-1 to NG-19 | BA (Sol Arch proposals quoted) | the pending cases listed in the gap table |

## Layer hints for QE (v1.1, SR-7)

**Layer stays TBD on every case**; QE assigns it at triage. These are Sol Arch's suggestions for the lowest layer that can prove each case (owner standard: each scenario once, at the lowest layer), updated for v1.1's new and split ids. They are hints, not decisions.

| Suggested lowest layer | Cases |
|---|---|
| **Unit (plain functions)** | C1–C4, C7, C14, C21, C22, C28 (validator part), D1, D3, D5, J14, J16, J18, K12, N1, N2 (`summariseOpenBills`), G4, G5 (`monthOf`), the status words in A4, A14, A15, B3, B14 |
| **Rules unit tests (emulator, `@firebase/rules-unit-testing`)** | F10, F15–F17, F19–F21, F25, F26, K23 (once NG-10 is answered) |
| **Function integration on the emulator** | B5, B18, B19, C10, C16, C17, C25–C27, D4, E1, E3–E13, E15–E29, F2, F4, F6, F8, F11, F13, F14, F22–F24 (server parts), F27, G1–G6, G10, G13–G15, G17, H1, H5–H8, H11, J6, J10, J21–J23, K3–K8, K10, K13–K16, K18–K22, K26–K32, L1–L9, L11–L14, L17, L18, M1–M15, N3–N6, P1, P2, P5–P7, P11–P14, S3 |
| **Browser (only what a browser alone can show)** | A1–A3, A7, A17, B1, B2, B4, B8, B9, C6, C9, C11, C12, C15, C18, C19, C23, C24, F1, F5, F7, F9, F12, F22, G7, G16, J1–J5, J7, J9, J11–J13, J15, J17, J19, J20, K1, K2, K9, K11, K33, L4–L6, L10, Q-block, R-block, S1, S2; one screen check per refusal copy |
| **Manual / exploratory** | Q2 (real devices), X1–X4, N10, N13 (R2) |

Duplicates to drop at triage, per Sol Arch: B9's server half (already dropped in v1.1; C10 owns it). C8 is kept as the Gherkin example (QR-22), so QE may merge it with C7 at the browser layer.

## Coverage summary

| Block | Scope | Cases v1 | Cases v1.1 | P1 v1.1 | New in v1.1 | Retired |
|---|---|---|---|---|---|---|
| A | Correct one bill | 16 | 17 | 11 | A17 | — |
| B | Cancel | 15 | 17 | 12 | B18, B19 | — |
| C | Form input | 23 | 27 | 13 | C25, C26, C27, C28 | — |
| D | Below zero, credit | 11 | 10 | 6 | — | D8 |
| E | Repeats, stale, concurrency | 21 | 29 | 20 | E22–E29 | — |
| F | Roles and rules | 24 | 27 | 19 | F25, F26, F27 | — |
| G | Month dating, closed months | 12 | 15 | 9 | G15, G16, G17 | — |
| H | Notifications, log | 13 | 12 | 7 | — | H12 |
| J | Bulk entry, preview | 22 | 23 | 10 | J23 | — |
| K | Bulk progress, totals, resume | 26 | 32 | 19 | K28–K33 | — |
| L | Bulk repeats, stale, roles | 15 | 16 | 11 | L18 | — |
| M | Late bills after bulk | 11 | 14 | 6 | M13, M14, M15 | — |
| N | Household figures, other features | 14 | 14 | 4 | — | — |
| P | Back-compat, reconciliation, ids, observability | 8 | 10 | 3 | P13, P14 | — |
| S | Save failures | 3 | 3 | 3 | — | — |
| Q | Usability, responsive | 20 | 22 | 1 | Q24, Q25 | — |
| R | Navigation | 13 | 13 | 2 | — | — |
| X | Exploratory | 4 | 4 | 0 | — | — |
| **Total** | | **271** | **305** | **156** | **36** | **2** |

v1.1: 271 − 2 retired + 36 new = **305 live cases** (307 ids), **156 P1**. P1 rose because the new cancel-repeat, finish, atomicity, rules-matrix and month-total cases are P1; eight v1 cases were lowered to P2 (A12, B4, C8, C13, E10, J13, K21, L3; QR-28). Gaps in id numbering are deliberate (listed under each block; ids are never reused).

**By primary type:** boundary 42, integration 41, security / role 38 (plus 4 security / navigation), negative 38, data integrity 34, happy path 25, usability 22, concurrency 19, navigation 12, UI/UX 10, stale reference 7, back-compat 4, responsive 3, regression 2, exploratory 4.

All 39 Gherkin scenarios traced (39/39); all 12 owner decisions mapped; every mandatory type covered. **Layer is TBD on all 305 cases.** 5 cases Blocked (G8, G17, K17 on REQ-024; N10, N13 on R2). 47 cases are marked pending NG-n. 31 carry TZ-2. Every case has an Expected line and a Don't-assert line; every server refusal cites the Refused contract (RC / RC-B).

## Requirement gaps for the BA

Cases marked **pending NG-n** are written against REQ-046 r2 and assert only what holds under every reading. "Sol Arch proposes" quotes the Sol Arch review of TC-46 v1 (2026-12-07). It is a proposal until the BA records it in REQ-046 r3 or an erratum; nothing here invents the answer. **Rating:** must-fix before build · should-fix before build · can follow (QR-18).

| # | Gap | Rating | Sol Arch proposes | Pending cases |
|---|---|---|---|---|
| NG-1 | **Late-bill correction line (decision 9 (a)): which `monthMade`, is a month total raised, and is anyone notified or is `bill.adjusted` logged?** The bulk finish sums the lines with `runId == X` once. A late line written afterwards with the run's id is outside that sum. Dated the run's month, the nightly month check (P6) fails or a closed month changes (L-008). Dated the late bill's month, `billHousehold` must raise that month's total, which the REQ doesn't say. Precedent: TC-08 G-18 (`billHousehold` increments `monthlyTotals/{period}.billedCentavos`) | **must-fix before build** | "Date it in the month it is made (L-008), and raise that month's total in the same transaction." `runId` = the run's id; `monthMade` = Manila month of the `billHousehold` transaction; the same closed check as step 5, and if closed the whole late bill is refused with the save-error copy. The completed run record is not changed. Note document copied from the run's staff-only note, `by`/`byName` = the run's starter. One `bill.adjusted` per line (actor = the treasurer who ran `billHousehold`, with `runId`). **No** "Your {period} bill was corrected" and **no** board notification; the BA confirms both. Flag for REQ-008/024: REQ-008's late-bill `billedCentavos` increment can land in a closed month too | M8, M9, M15, P6 |
| NG-2 | **A late bill whose completed bulk corrections would take it below ₱0.00** | should-fix before build | "Apply the completed runs in `runNo` order, each with the worker's own rule: if a run's line would take the bill below ₱0.00, skip that run for this bill, then continue." Completed runs are never changed; each skip is recorded in the late bill's `bill.adjusted` entries (code `skippedBelowZero`, `runId`) and returned to the screen. Copy is the BA's | M10 |
| NG-3 | **"Cancel this bill" on a bill whose due is already ₱0.00** (restated, QR-2). Step 2 exempts `cancel` from the amount checks and step 6 doesn't refuse 0, so as written a cancel on a ₱0.00 bill writes a ₱0.00 line, raises `adjustmentCount`, tells homeowners "Your December 2026 bill was corrected: ₱0.00." and notifies every board member | **must-fix before build** | Server: "a cancel with due = 0 is refused with its own code (`nothingToCancel`) at step 6", never as an input error; a retry of a committed cancel never reaches it (step 3 returns the saved line, NG-16). UI: don't offer "Cancel this bill" when the due is ₱0.00; keep "Correct this bill" for a raise. The direct-refusal copy is the BA's (the save error is acceptable) | B18, Table 1 |
| NG-4 | **The status word after cancelling a paid or partly paid bill.** Decision 8 says "Cancelled" when "nothing was paid" | should-fix before build | Under REQ-009's paid-total model, "the only rule the ledger can implement without a new stored field is: **due ₱0.00 → 'Cancelled'**", with the paid money shown as credit. Anything else needs per-bill allocation stored (a REQ-009 design change), not recommended for R1 | D11 |
| NG-5 | **Amount input forms: the approved mock-up and the server design disagree** (QR-9). Mock-up `amtField()` pattern `[-+]?[0-9,]+([.][0-9]{1,2})?` accepts "+" and commas. Sol Arch's `^-?\d{1,6}(\.\d{1,2})?$` refuses both. A treasurer typing "+200" (as the "+₱200.00" copy invites) or "1,800" would pass the screen and get only the generic save error | should-fix before build | One parser for the single dialog and the bulk form; cap the length, normalise, one anchored pattern (S8786); the server receives integer centavos only. **Accept** surrounding spaces (trim), a leading "+", and U+2212 "−" (mapped to "-"). **Refuse** "₱", thousands commas and ".5", with the amount error | C21 |
| NG-6 | **Note length** (narrowed, QR-8, SR-16). The mock-up answers the screen: `<textarea maxlength="300">`, no counter. Still open: "1–300 characters after trimming" is not defined alike for browser and server. JavaScript `.length` counts UTF-16 units (an emoji counts 2), and `maxlength` counts UTF-16 units too | should-fix before build | Define it once in `corrections.js` (`validateNote`: the same trim, then count code points with `[...s].length`), used by the screen and the function. Recommends a visible counter and blocking at 300 code points | C15, C27, C28 |
| NG-7 | **Where the board notification opens** (the homeowner's opens `dues`) | can follow | "Never the household statement, which the rules refuse to the board." The Activity log filtered to Billing matches REQ-014's board notice; single and bulk can share it | H14, R8 |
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
- TC-09's period-status table and C7 say "Paid" for a ₱0.00 bill. They must be revised with REQ-009's pending revision (decision 8).
- TC-08's "REQ-046 plug-in points", R3 and the "Blocked — REQ-046" tags in TC-08 and TC-09 are unblocked by this plan. TC-06 A24 and A33 can move from seeded to live entries.
- REQ-008 revision: the late-bill `billedCentavos` increment must refuse a closed month (REQ-024 draft line 280), and the finish must merge (NG-19). SA-001 follow-up 1 gains `billAdjustmentRunNotes` if NG-10 is answered as proposed.
- `COVERAGE-MAP.md` is QE's to update after triage.

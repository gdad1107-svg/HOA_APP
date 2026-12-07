# TC-46: Adjust or cancel a bill (v1)

| | |
|---|---|
| Enhancement / fix | Enhancement: new feature. Treasurer corrects or cancels one household's bill as a dated correction line (never an edit), with a reason and a staff-only note; corrects every dues bill of a completed period in one bulk run with preview, progress, stopped, resume and left-out lots; late bills pick up completed bulk corrections; homeowners and every board member are told; a bill brought to ₱0.00 reads "Cancelled" |
| Source | [REQ-046 Adjust or cancel a bill](../requirements/REQ-046-adjust-or-cancel-a-bill.md), **r2, approved** by the owner 2026-12-07 ("Approve all as shown"): Option A; decisions 1 to 12 as recommended (2 (a) raise and lower, ₱100,000.00 limit, no limit on cancel; 4 (a) board sees log, billing card and notifications, not statements; 6 (a) own household refused; 7 (a) board notified; 8 (a) "Cancelled"; 9 (a) late bills apply completed bulk corrections; 10 (a) dues bills of completed periods only; 11 (a) opening-balance corrections don't move month totals; 12 (a) R1 writes `oldestUnpaidDue`, not `totals/receivables`). 39 Gherkin scenarios, Data changes with the seven ordered checks, Copy of record, Sol Arch review (approved 2026-11-29) and cross-review note |
| Depends on / precedent | [REQ-008](../requirements/REQ-008-monthly-billing-run.md) (bills, `kind`, `adjustedCentavos` 0 on create, billing worker lease and page loop, `billHousehold` late bills, "stopped" from `heartbeatAt`), [REQ-009](../requirements/REQ-009-statement-of-account.md) (statement, ledger `amount + adjusted`, credit oldest first, status words; **revision pending** to add "Cancelled" and the correction lines), [REQ-006](../requirements/REQ-006-activity-log.md) (`bill.adjusted`, new `billing.bulkAdjusted`), [REQ-011](../requirements/REQ-011-in-app-notifications.md) (two new event codes), [REQ-012](../requirements/REQ-012-approve-or-reject-a-payment.md) review answer 3 and [REQ-014](../requirements/REQ-014-void-an-approved-payment.md) (repeat-before-stale check order; own-household refusal; board notified of every void), [REQ-015](../requirements/REQ-015-homeowner-dashboard.md) (`openBills`, overdue alert), REQ-018 (R2: `oldestUnpaidDue` reader, `totals/receivables`), REQ-023 / REQ-024 (R2 drafts: collections, `closeMonth`), [REQ-002](../requirements/REQ-002-roles-and-permissions.md) (`staff/{uid}`, board read-only) |
| Sibling test documents | [TC-08](TC-08-monthly-billing-run-v1.md) (B8, S3, R3, D/E/F worker blocks, I-block late bills, "REQ-046 plug-in points"), [TC-09](TC-09-statement-of-account-v1.md) (C5, C7, C9, I4, J12, J13, mismatch report), [TC-06](TC-06-activity-log-v1.md) (A24, A33 seeded sentences), [TC-11](TC-11-in-app-notifications-v1.md) (catalogue delivery), [TC-12](TC-12-approve-or-reject-a-payment-v1.md) (allocation), [TC-14](TC-14-void-an-approved-payment-v1.md) (HH-J fixture, concurrent `openBills` writers), [TC-15](TC-15-homeowner-dashboard-v1.md) (overdue alert). Where a sibling owns a behaviour, the case here says "cross-reference" and checks only the correction side |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (**Open**: no viewport meta; the correction dialog must fit 375 px, Q11). No other defect exists; no code yet |
| Lessons applied | LEARNINGS **L-004** (role checked against `staff/{uid}` and `members/...`, stale token cases F6, F21, L14), **L-006** (mock-up reuse: statement and billing card are ported in REQ-008/009; only the dialog, preview and result are new), **L-008** (corrections dated in the month made; closed months never change: G-block), **L-009** (overdue and "stopped" worked out when read, never stored: B10, K12), **L-013** (`totals/receivables` owned by REQ-018, not written here: N6). **REQ-012 / REQ-014 repeat-and-stale lesson** (a retry after a lost reply must hit the repeat check before the stale and closed-month checks: E3 to E7, status enumeration Table 2) |
| App version | **Anticipated.** No application code exists; development is on hold. Approved UX: screens 46A, 46A2–46A6, 46B, 46B2, 46B3, 46C, 46D, 46D2–46D4 of [req-005-011-mockup.html](../mockups/req-005-011-mockup.html) (REQ-046 tab). **46C2 and 46E are the rejected alternatives** (decision 8 (b), 9 (b)) and are **not** planned |
| Source files / functions touched (anticipated) | Callables `adjustBill({adjustmentId, billId, amountCentavos \| cancel, reasonCode, note, seenAdjustmentCount})`, `startBulkAdjustment({period, amountCentavos, reasonCode, note, expectedBillCount, expectedAdjustedSumCentavos})`, `continueBulkAdjustment`; the bulk task-queue worker (lease and page loop **shared** with REQ-008's billing worker); REQ-008's `billHousehold` (applies completed bulk corrections, refuses while one runs); `shared/domain/corrections.js` (`parseCorrectionInput`, `dueAfter`, `largestReduction`, `bulkPreview`); `shared/domain/ledger.js` `summariseOpenBills()` (now also returns `oldestUnpaidDue`); `shared/domain/dates.js` (`monthMade` in Asia/Manila); collections `billAdjustments`, `billAdjustmentNotes`, `billAdjustmentRuns`, `billAdjustmentPeriods`, `bills` (`adjustedCentavos`, new `adjustmentCount`), `households` (`billedCentavos`, `balanceCentavos`, `openBills`, `oldestUnpaidDue`), `monthlyTotals/{m}.adjustedCentavos`, `notifications`, `auditLog`; rules and three indexes; nightly reconciliation (two new checks); staff statement (REQ-009), Monthly billing card (REQ-008), homeowner Dues & Payments, board Activity log |
| Architecture | SA-001 r6 Final does **not** yet carry the four new collections, `adjustmentCount`, `adjustBill` / bulk functions or `oldestUnpaidDue` (Sol Arch follow-ups 1 to 3 in REQ-046). Cases asserting those carry **Provisional — SA-001 follow-up** |
| Environment | **Firebase Emulator Suite (Auth, Firestore, Functions with task queues) or `hoa-portal-staging` only. Never production.** Controllable server clock; two sessions at once; admin SDK reads; a 623-household seed for scale cases. Both brands |
| Author / date | QA, 2026-12-07 |
| Status | **v1 draft, for the owner's approval.** Not QE-triaged; every case is `TBD — QE` |

**Tags used on cases**

- **TZ-2** (owner standard, 2026-11-30): date-dependent. "Today" is passed in as a fixed server-clock instant, **never the real date**. Run with the server process in **UTC and Asia/Manila**, and the browser / runner in **Asia/Manila and America/Los_Angeles**. The expected Manila result is the same in every combination.
- **Plain function**: the rule lives (or must live) in a pure helper with inputs in and a result out (no DOM, database or clock read); "today" or the server instant is an argument. QE can prove it at the lowest layer. If the build puts it in screen code, that is a finding (owner standard), not a reason to test higher.
- **Provisional — SA-001 follow-up**: asserts a REQ-046 design detail not yet in SA-001.
- **Blocked — R2**: needs a screen from REQ-018, REQ-020, REQ-023, REQ-024, REQ-034 or REQ-039. **Blocked — REQ-024**: needs `closeMonth`.
- **NG-n**: one named part depends on a gap for the BA (end of document); the rest is runnable.
- **Staging note**: controllable clock, task-queue control (pause or kill the worker), dropped reply (response discarded after the server commits), two sessions, admin SDK, 623-household seed, data in an old shape.
- **Lane: exclusive**: the case asserts an app-wide figure (a month total, "no other notification"); run it alone.

**One behaviour per case.** A screen case asserts one screen outcome; a data case names no screen wording; a rule case calls the function or rules directly. Where a behaviour is owned by a sibling plan it is a cross-reference, not a repeat.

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

"Today" is the seeded server clock **Dec 8, 2026 10:00 Asia/Manila (02:00 UTC)** unless a case says otherwise. Names are invented and carry the "ZZ" prefix; lots are fictional.

| Fixture | Lot | Members | Starting state |
|---|---|---|---|
| **HH-A** "ZZ Test Household A" | Blk 5 Lot 1 | U-CARLO, U-CARLA | December 2026 ₱1,800.00 due Dec 31, 2026; nothing paid; no corrections; balance ₱1,800.00 |
| **HH-A1** (variant) | Blk 5 Lot 1 | as HH-A | December already corrected −₱1,000.00 (₱800.00 due) |
| **HH-A2** (variant) | Blk 5 Lot 1 | as HH-A | December fully paid by an approved ₱1,800.00 payment; balance ₱0.00 |
| **HH-A3** (variant) | Blk 5 Lot 1 | as HH-A | December cancelled (−₱1,800.00, "Billed in error") |
| **HH-O** "ZZ Test Household O" | Blk 4 Lot 6 | U-OSCAR | Owes only November 2026 ₱1,800.00 due Nov 30, 2026, nothing paid (Overdue on Dec 8) |
| **HH-O2** (variant) | Blk 4 Lot 6 | U-OSCAR | November and December 2026 both open, ₱1,800.00 each |
| **HH-OB** "ZZ Test Household OB" | Blk 3 Lot 9 | U-OLGA | "Balance before December 2026" ₱108,000.00 (`kind: opening`) plus December 2026 dues ₱1,800.00 |
| **HH-OB9** (variant) | Blk 3 Lot 9 | U-OLGA | Opening balance ₱9,000.00 |
| **HH-OC** "ZZ Test Household OC" | Blk 6 Lot 2 | U-OCTAVIO | `openingCredit` ₱1,200.00 record plus December dues |
| **HH-P** "ZZ Test Household P" | Blk 7 Lot 5 | U-PILAR | December ₱1,800.00, ₱1,000.00 approved (Partly paid · ₱800.00 left); a ₱500.00 payment pending |
| **HH-T** "ZZ Test Household T" | Blk 2 Lot 7 | S-TREAS, U-TINA | December 2026 ₱1,800.00. The treasurer's own household |
| **HH-L** "ZZ Test Household L" | Blk 8 Lot 2 | U-LITO | Added after the December run; listed under late additions |
| **HH-D** "ZZ Test Household D" | Blk 9 Lot 4 | nobody | December billed, then deactivated (REQ-003 r6) |
| **HH-LEG** "ZZ Test Household LEG" | Blk 9 Lot 8 | U-LENI | December bill seeded **without** `adjustmentCount` (old shape) |
| **HH-M** "ZZ Test Household M" | Blk 1 Lot 3 | U-MARIA | Untouched control household |
| **SEED-623** | 623 active households incl. HH-T, HH-OB, HH-D | — | October and November 2026 runs completed at ₱1,800.00; December 2026 run completed Dec 1 at **₱2,000.00** (the wrong rate). Variant **SEED-623-X**: Blk 5 Lot 1's December bill already cancelled |
| **SEED-5** | 5 households | — | As SEED-623 at small scale, for logic cases where the count doesn't matter (counts in the expected result scale) |

| Account | Who |
|---|---|
| S-TREAS | ZZ Carmela Cruz, treasurer, linked to HH-T |
| S-TREAS-2 | ZZ Noel Santos, treasurer, no household |
| S-TREAS-R | ZZ Rene Treasurer, treasurer whose role is removed during a case |
| S-ADMIN | ZZ Paolo Aquino, admin office |
| S-BOARD, S-BOARD-2 | ZZ Rosa Villanueva, ZZ Ben Ramos, board |
| S-BOARD-X | ZZ Former Board, board role removed before the case |
| S-GUARD | ZZ Gate Guard |
| U-CARLO, U-CARLA | homeowners, HH-A |
| U-FORMER | homeowner removed from HH-A before the case |
| U-TINA, U-MARIA | homeowners, HH-T and HH-M |
| U-STRANGER | signed in, no household, no role |

### Round-trip register

Treasurer corrects → line, note, bill, household, month total, notifications and log change → homeowner, staff, board, reconciliation read. One row per field or status value.

| # | Field / status | Written where, by whom | Read back where, by whom | Cases |
|---|---|---|---|---|
| 1 | `billAdjustments.amountCentavos` (signed) | `adjustBill` (treasurer), bulk worker, `billHousehold` (late bill) | Statement line "Corrected: {signed amount} ({reason})" (homeowner, treasurer, admin office); homeowner and board notifications; activity log sentence; bulk finish sum | A2, A8, B2, H1, H6, H10, K6 |
| 2 | `billAdjustments.reasonCode` | Same | Reason words on the statement line (homeowner, staff); board notification "({reason})". Audit entry carries the code | A2, H6, H11 |
| 3 | `billAdjustments.at` | Same (server time) | Line order and the line's date on the statement ("dated Jan 4, 2027") | A13, G9 |
| 4 | `billAdjustments.monthMade` (`YYYY-MM`, Manila, server-made) | `adjustBill`; bulk: fixed at run start | `monthlyTotals/{monthMade}` key (data); nightly reconciliation; REQ-023 collections (R2). **Deliberately not shown in R1** | G1, G4, G5, G6, K16, P6 |
| 5 | `billAdjustments.runId` (null for single) | Bulk worker, `billHousehold` | Finish sum query (`runId == X`); reconciliation. **Deliberately not shown** | K6, P7 |
| 6 | `billAdjustmentNotes.note`, `by`, `byName` | `adjustBill`, bulk worker | Staff note line "Note: {note} · {name}" (treasurer, admin office only). **Never** homeowner, board, notifications, audit, function logs | A3, A16, F7, F16, H7, H11, K24 |
| 7 | `bills.adjustedCentavos` | Same, same transaction as the line | Statement due amount and status (REQ-009 ledger); `adjustBill` below-zero check; reconciliation (lines sum to it) | A6, D1, P5 |
| 8 | `bills.adjustmentCount` (new; missing = 0) | Same, raised by 1 per line | `adjustBill` stale check (step 4) against the dialog's `seenAdjustmentCount` | E12, E13, P1, P2 |
| 9 | `bills.amountCentavos` (never changes) | — (REQ-008 only) | Statement "billed ₱1,800.00" | A6, B4 |
| 10 | `households.billedCentavos`, `balanceCentavos` (`paidCentavos` untouched) | `adjustBill`, bulk worker, `billHousehold` | Statement summary and balance; directory balance (REQ-003); dashboard balance tile (REQ-015) | A5, D8, N7, N8 |
| 11 | `households.openBills` | Same, via `summariseOpenBills()` | Dashboard overdue alert (REQ-015); statement overdue amount | B11, N1–N5 |
| 12 | `households.oldestUnpaidDue` | Same, via `summariseOpenBills()` | **Deliberately not shown in R1** (decision 12); first read by REQ-018's delinquent list (R2), REQ-020, REQ-034. Data check here | N1, N2, N3, N10 |
| 13 | `totals/receivables` | **Not written in R1** (decision 12) | — (REQ-018 owns it) | N6 |
| 14 | `monthlyTotals/{monthMade}.adjustedCentavos` (dues only; bulk once at finish) | `adjustBill`; bulk finish transaction | **Not shown on an R1 screen**; REQ-023/024/039 (R2); nightly reconciliation | G1, G10, K6, P6 |
| 15 | `billAdjustmentPeriods/{period}` `lastRunNo`, `runningRunNo` | `startBulkAdjustment`; cleared at finish | Start check ("already running"); `billHousehold` refusal while running. **Deliberately not shown** | L1, L2, M5 |
| 16 | `billAdjustmentRuns` `status`, `createdCount`, billsInScope, `heartbeatAt`, `leaseUntil`, `cursor`, started by/at, finished at | Start, worker, continue | Billing card progress "{x} of {n}", stopped line (derived from `heartbeatAt`), done line (treasurer, board). `cursor`, `leaseUntil` **deliberately not shown** | K1, K2, K11, K26, L10 |
| 17 | `billAdjustmentRuns.skipped[]` | Worker | "{n} left out because it would go below ₱0.00: {lots}" under the done line | K8, K9 |
| 18 | `billAdjustmentRuns.note` | Start | Each corrected household's staff note line (copied per household). Board can read the run record: **NG-10** | K23, K24 |
| 19 | Homeowner notification "Your {period} bill was corrected: {signed amount}." id `{eventCode}_{adjustmentId}_{uid}` | `adjustBill`, bulk worker | Each linked person's bell; opens Dues & Payments (`dues`) | H1–H5, K18, R7 |
| 20 | Board notification (single and bulk) | `adjustBill`; bulk finish | Each board member's bell; destination **NG-7** | H6, H8, K20, R8 |
| 21 | `auditLog` `bill.adjusted` (per line), `billing.bulkAdjusted` (per run) | Functions | Activity log (treasurer, board, admin office) | H10, K22, P12 |
| 22 | Status "Cancelled" (derived: ₱0.00 due, nothing paid) | Nobody (derived by the ledger) | Homeowner and staff statement, statement PDF | B2, B3, B14 |
| 23 | Status "{status} · {amount} left" on a corrected period (derived) | Nobody | Homeowner and staff statement | A4, A14, A15 |

No read-back cell is empty: rows 4, 5, 12, 14, 15 are deliberately not shown in R1 and are proven by data checks.

### Status enumerations

**Table 1: bill state × single-bill action** (REQ-009 statuses plus "Cancelled"; "past due" means today in Manila is after the due date)

| Bill state ↓ | "Correct this bill" / "Cancel this bill" shown (treasurer, not own household) | `adjustBill` lower | `adjustBill` raise | Cancel | Status after a lower to > ₱0.00 | Cases |
|---|---|---|---|---|---|---|
| Unpaid, not yet due | Both | Saved | Saved | Saved → "Cancelled" | "Unpaid · {x} left" | A1–A8, B2 |
| Overdue (nothing paid) | Both | Saved | Saved | Saved → "Cancelled", no longer overdue | "Overdue · {x} left" | A14, B10 |
| Partly paid | Both | Saved | Saved | Saved; paid part becomes credit (NG-4) | "Partly paid · {x} left" | A15 |
| Paid | Both | Saved → credit | Saved → "Partly paid · {x} left" | Saved; NG-4 for the word | "Paid" | D6, D9, D11 |
| Cancelled (₱0.00 due) | Correct: yes; Cancel: **NG-3** | Refused below zero (largest ₱0.00) | Saved (undo of a cancel) | **NG-3** | — | D1, B16 |
| Corrected earlier, still due | Both | Saved down to ₱0.00 | Saved | Saved: minus the current due | "{status} · {x} left" | A11, B5 |
| Opening balance (`kind: opening`) | Both, "Balance before {month}" wording | Saved; no month total | Saved; no month total | Saved, no limit | as dues | B7, G9, G10 |
| Opening credit (`openingCredit`) | Neither | Refused | Refused | Refused | — | F22 |
| Own household (caller linked) | Neither; refusal copy | Refused | Refused | Refused | — | F1, F2 |
| Deactivated household | Both | Saved; nobody notified | Saved | Saved | as dues | F24 |
| Old shape (no `adjustmentCount`) | Both | Saved; count becomes 1 | Saved | Saved | as dues | P1 |
| Late bill made after a bulk run | Both | Saved | Saved | Saved | as dues | M1 |

**Table 2: `adjustBill` check order** (1 role and own household · 2 input · 3 repeat · 4 bill and stale · 5 closed month · 6 below zero · 7 write). One row per situation a request can meet; the first failing step decides the outcome.

| Situation | Decided at | Outcome | Cases |
|---|---|---|---|
| Fresh request, all good | 7 | Saved | A1 |
| Caller not treasurer (claim or `staff/{uid}` missing) | 1 | Refused "You no longer have permission…" | F5, F6, F8, F11, F13 |
| Caller linked to the bill's household | 1 | Refused own-household copy | F2, F4 |
| Repeat by a caller whose role was removed since | 1 | Refused (never "saved") | E7 |
| Bad input (amount 0, > 10,000,000, fraction, bad reason, note rules, id shape) | 2 | Refused | C10, C16, C17, E11 |
| Same id, same caller, same bill and amount | 3 | Returns the saved correction; writes nothing | E3, E4 |
| … and another correction landed in between | 3 | Still returns saved (never stale) | E5 |
| … and the month closed in between | 3 | Still returns saved (never save error) | E6 |
| Same id, different amount, bill or caller | 3 | Refused, nothing written | E8, E9, E10 |
| Bill missing, or `openingCredit` | 4 | Refused | F22, F23 |
| `adjustmentCount` ≠ seen | 4 | Stale copy | E12, E13, E16, B6 |
| `monthlyTotals/{monthMade}.closed` true | 5 | Save-error copy | G3, G14 |
| `monthlyTotals/{monthMade}` doesn't exist yet | 5 | Treated as open; saved | G13 |
| Result below ₱0.00 | 6 | Below-zero copy with the largest amount | D1, D3, D4 |
| Over limit **and** below zero | 2 | Over-limit copy (not below-zero) | C9 |

**Table 3: period × bulk action** (REQ-008 run state for the period; bulk run state from `billAdjustmentPeriods` / `billAdjustmentRuns`; "stopped" = running with `heartbeatAt` older than 5 minutes, derived)

| State ↓ / action → | Offered in the period list | Start | Continue | Late bill (`billHousehold`) for this period | Card shows | Cases |
|---|---|---|---|---|---|---|
| No billing run completed for any period | "Correct every bill" not shown | Refused | — | REQ-008 rules | Card without the entry | J1 |
| Period's billing run running or stopped | Not offered | Refused, save-error copy if it reaches the screen | — | REQ-008 rules | — | J5, J6, J7, J8 |
| Billing run completed, no bulk run | Offered | Allowed, `runNo = lastRunNo + 1` | Refused | Allowed, no correction line | Entry | J3, J21, M7 |
| Bulk running, heartbeat fresh | Offered | Refused "already running" | Refused (live lease) | **Refused** | Progress | L1, L3, L17, M5 |
| Bulk running, stopped (> 5 min) | Offered | Refused "already running" | Lease taken, resumes from cursor | **Refused** | Stopped + "Continue correcting" | K11, K13, M5 |
| Bulk stopped, two Continues at once | — | — | One worker | — | Progress | K14 |
| Bulk completed | Offered (a second run allowed) | Allowed, next `runNo` | Refused | Allowed, **gets every completed run's line** | Done (+ left-out) | J22, L17, M1, M4 |
| Preview open, count or sum changed since | — | Refused bulk-stale copy | — | — | Preview | L4–L8 |
| Preview open, −x then +x on one bill (count and sum unchanged) | — | Allowed (check can't see it; result still correct) | — | — | Progress | L9 |

---

## Test plan

### 1. Smoke

No new screen, tab or menu item: REQ-046 adds controls to the staff statement (REQ-009) and the Monthly billing card (REQ-008), and new lines to the homeowner statement. **Smoke additions for QE:**

1. Treasurer opens a fixture household's statement; a period's overflow (phone) or row (desktop) shows "Correct this bill" and "Cancel this bill"; "Correct this bill" opens the dialog with Correction (₱), Reason, Note; "Go back" closes it (no page error).
2. On a completed fixture run, the Monthly billing card shows "Correct every bill"; the period picker opens.
3. Homeowner's Dues & Payments renders a fixture "Corrected: −₱200.00 (Wrong rate)" line and a "Cancelled" period.
4. Board's billing card shows a fixture completed bulk run read-only, with no "Correct every bill".

### 2. Acceptance

Every REQ-046 r2 Gherkin scenario (39) maps to at least one case. A scenario with no case would block closing the story.

| # | REQ-046 scenario | Cases |
|---|---|---|
| 1 | Lower one bill | A1, A2, A3, A4, A5, A6 |
| 2 | Cancel one bill | B1, B2, B3, B4 |
| 3 | A cancelled overdue bill stops counting as overdue | B10, B11, N1, N10 |
| 4 | Cancel an opening balance larger than the correction limit (decision 2) | B7, B8 |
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
| 26 | Preview, then correct the whole period | J11, K1, K2, K3, K4, K6 |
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

**39/39 traced.** Data-changes rules without a scenario are covered too: the seven-step order (Table 2), `adjustmentCount` (E13, P1), note document split (F16, F10), `monthMade` from the server (G6), `openBills` / `oldestUnpaidDue` (N1–N5), no `totals/receivables` (N6), bulk month total once (K6, K7), deterministic ids (P7), indexes and allow-lists (P11, P12), reconciliation (P5, P6).

### 3. Regression

- **REQ-008 billing worker (top risk).** The lease and page loop are extracted into a helper shared with the bulk worker, and `billHousehold` changes (applies completed bulk corrections, refuses while one runs). A change to approved billing code. Re-run TC-08 D-block (worker), E-block (idempotency), F-block (resume, lease 4:59/5:01, woken old worker), I-block (late bills, I4, I19, I31), B8, S3, S6. TC-08 R3 unblocks (corrections exist). TC-08's "REQ-046 plug-in points" table is satisfied by this plan.
- **`oldestUnpaidDue` added to four other writers** (decision 12): billing worker, `commitOpeningBalances`, `decidePayment` (REQ-012), `voidReceipt` (REQ-014). Each must write it from the same `summariseOpenBills()` call. Re-run TC-12 allocation cases and TC-14 F13, H11, H12 with a check that `oldestUnpaidDue` equals `openBills[0].dueDate` after each write (N5 gives the rule).
- **REQ-009 statement and ledger.** New status word "Cancelled" and "{status} · {amount} left" on corrected periods. **TC-09's period-status table and C7 still say "Paid" for a ₱0.00 bill**: they contradict decision 8 and must be revised with REQ-009's pending revision. Re-run TC-09 C5, C9, I4, J12, J13 (unblocked), the mismatch report, credit oldest first, and the statement PDF.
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
| Copy promises what the code doesn't do | Yes: "It will be {amount}.", "Correction saved.", "Each household is told", "Nothing was changed", "Bills already corrected won't be corrected again", "Cancelled" vs "Paid" | A1, A7, K18, S3, K13, B3 |
| A value written for one role, never shown back | Yes: note, `byName`, `monthMade`, `oldestUnpaidDue`, `skipped[]`, run note | Register rows 4, 6, 12, 17, 18 |
| Status-gated rule checked for one transition only | Yes: every bill state (Table 1), every check-order situation (Table 2), every period / run state (Table 3) | Tables 1–3 |
| Same concept, different word on another screen | Yes: "Correction" never "adjustment"; signed amounts; "Balance before {month}" with no "bill" | Q15, Q16, B17 |
| Dates computed in UTC where the user means local | Yes, sharply: `monthMade` at Manila midnight (16:00 UTC), year end, overdue after a cancel, done time, bulk continued across months | G3–G6, B10, K2, K16 |
| A derived figure doesn't refresh after a related write | Yes: balance, `openBills`, overdue alert, directory balance, open statement | A5, B11, N7, N8, R12 |
| Zero and "not set" look the same | Yes: ₱0.00 "Cancelled" vs no bill; `oldestUnpaidDue` null vs none; missing `adjustmentCount` = 0; missing `monthlyTotals` doc = open; no note vs empty note | B14, N1, P1, G13, A10 |
| A write silently refused by security rules | Yes: every client write to the four new collections, `bills`, totals | F15 |
| Double-tap / two devices create duplicates | Yes: Save twice, lost reply, 10 parallel calls, Correct bills twice, two devices, two Continues | E1, E3, E15, L1, L2, K14 |
| Stale reference | Yes: bill changed in the dialog, preview stale, role removed, month closed, worker woken late | E12, L4, L5, F5, G3, K15 |
| Backdrop click loses work or leaves stale state | Yes: dialog doesn't close on backdrop | Q7 |
| A modal appearing mid-flow blocks the next action | Low: important announcements (REQ-017) target homeowners at sign-in, not the treasurer mid-dialog | X1 charter |
| Assumed SDK/network behaviour baked into a case | Yes: dropped reply simulated by discarding the response after commit (Staging note), not by assuming SDK retry behaviour | E3, S1 |
| Data leaking across households or roles | Yes: note to homeowners, board, logs; other households' lines; board reading run notes | F10, F16, F17, H7, H11, K23 |

### Scenario list by mandatory type

- **Happy path:** A1–A8, A11, B1, B2, B7, F3, J11, K1–K4, M1.
- **Negative:** amount empty / 0 / 3 decimals / over limit; reason missing; note missing; below zero; own household; role removed; admin, board, homeowner, guard, stranger; direct client writes; reused id; `adj_` id; `openingCredit`; missing bill; closed month; stale bill; stale preview; period not completed; bulk already running; late bill during a run. C1–C3, C7–C17, D1, D3, D4, E7–E12, F1–F23, G3, G14, J5–J8, J10, L1–L8, L11–L14, M5.
- **Boundary:** ₱100,000.00 accepted, ₱100,000.01 refused; −₱0.01; ₱0.00 forms; centavo parse (0.29, 1.15) and bulk totals (−₱0.50 × 623); largest reduction exact and +1 centavo; cancel ₱108,000.00 (no limit); 300 / 301 note characters; 23:59:59 Dec 31 vs 00:00:00 Jan 1 Manila; stopped at 4:59 vs 5:01; 623 households; 0 eligible bills. C4–C7, C15, C22, D2, D3, B7–B9, G4, G5, J16, J18, J19, K12, K27.
- **Usability:** labels and hints, minus on a phone keypad, radio group, announced result and errors, on-blur validation, typed input kept, reserved space, 44 px targets, 375 px, focus, loading, empty, polite progress, contrast. Q-block, C18, C19, S2.
- **Navigation:** treasurer to and from the statement and the billing card; Go back / Cancel; refresh mid-dialog and mid-run; homeowner from the notification; board's destination (NG-7); deep links refused for homeowner, guard, admin office; menu highlight. R-block.
- **Also:** security (F), integration (H, N), concurrency (E15–E21, K14, M12), back-compat (P1–P4), responsive (Q11, Q12), data integrity (K6, K7, P5–P7), exploratory (X).

### Logic that must sit in plain functions (for QE's layer choice)

| Helper (anticipated) | Inputs → result | Cases it alone can prove |
|---|---|---|
| `parseCorrectionInput(text)` | string → `{centavos}` or an error code; length cap before the pattern; integer arithmetic | C1–C8, C21, C22 |
| `dueAfter(bill, correction)` | amount, adjusted, correction → due (never below 0) | A1 (result line), A8, D2 |
| `largestReduction(bill)` | amount + adjusted → largest amount that may be taken off | D1, D3, D5 |
| `bulkPreview(bills, amount)` | dues bills, amount → `{n, total, leftOut[]}` | J14–J19 |
| `summariseOpenBills(bills, paidCentavos)` | → `{openBills, oldestUnpaidDue}` | N1–N5 |
| `monthOf(instant, 'Asia/Manila')` (`dates.js`) | server instant → `YYYY-MM` | G4, G5 |
| Period status (REQ-009 ledger) | due, allocated paid, today (passed in) → "Cancelled" / "{status} · {x} left" | B3, B14, A4, A14, A15 |
| `adjustBill` steps (`assertCanCorrect`, `resolveRepeat`, `assertFresh`, `assertOpenMonth`, `applyCorrection`) | Each step a small function; `resolveRepeat` and `assertFresh` decide from the documents read | Table 2 rows (order) |

---

## A. Correct one bill (happy path)

#### TC-46-A1: Lowering a bill shows the confirm with the result in words
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** —
- **Setup:** HH-A.
- **Action:** Open Blk 5 Lot 1's statement, "Correct this bill" on December 2026; enter `-200`, pick "Wrong rate", note "ZZ Rate was ₱1,600 for this lot", press "Continue".
- **Expected:** "Correct Blk 5 Lot 1's December 2026 bill by −₱200.00? It will be ₱1,600.00." with "Save correction" and "Go back". Nothing is written yet.
- **Don't assert:** dialog styling.

#### TC-46-A2: After saving, the period shows the original billed amount and a "Corrected" line
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** —
- **Setup:** A1. **Action:** "Save correction".
- **Expected:** December 2026 shows billed ₱1,800.00 with "Corrected: −₱200.00 (Wrong rate)" under it.
- **Don't assert:** line position in pixels.

#### TC-46-A3: The treasurer sees the staff note line under the correction
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** —
- **Setup:** A2. **Expected:** "Note: ZZ Rate was ₱1,600 for this lot · ZZ Carmela Cruz" under the correction line.
- **Don't assert:** font.

#### TC-46-A4: A corrected period with something still due reads "Unpaid · ₱1,600.00 left"
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer; Homeowner (U-CARLO). **Tags:** Plain function (status) · TZ-2
- **Setup:** A2, today Dec 8, 2026. **Expected:** December 2026 reads "Unpaid · ₱1,600.00 left" on both statements.
- **Don't assert:** pill colour.

#### TC-46-A5: The household's billed total and balance drop by ₱200.00; paid total unchanged
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none (data). **Tags:** Staging note: admin SDK
- **Setup:** A2. **Expected:** `billedCentavos` and `balanceCentavos` each −20000 against before; `paidCentavos` unchanged; the statement balance reads ₱1,600.00.
- **Don't assert:** other households' figures (HH-M checked in P-block only).

#### TC-46-A6: The bill's original amount is unchanged; adjusted and count are raised
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up (`adjustmentCount`)
- **Setup:** A2. **Expected:** `bills/{id}.amountCentavos` = 180000; `adjustedCentavos` = −20000; `adjustmentCount` = 1.
- **Don't assert:** document update time.

#### TC-46-A7: "Correction saved." shows only after the function returns success
**Priority** P1 · **Type** UI/UX (copy honesty) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: slow the function
- **Expected:** No toast while in flight; "Correction saved." appears with the committed line; on any refusal no success toast appears.
- **Don't assert:** toast duration.

#### TC-46-A8: Raising a bill by 200 shows "+₱200.00" and "Unpaid · ₱2,000.00 left"
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** —
- **Setup:** HH-A. **Action:** Correct December 2026 by `200`, "Wrong rate", save.
- **Expected:** "Corrected: +₱200.00 (Wrong rate)" and "Unpaid · ₱2,000.00 left".
- **Don't assert:** —

#### TC-46-A9: A single correction writes a household-visible line and a separate staff note
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up
- **Setup:** A2. **Expected:** `billAdjustments/{id}` holds `billId`, `householdId`, `period` 2026-12, `kind` dues, `amountCentavos` −20000, `reasonCode` wrongRate, `monthMade` 2026-12, `runId` null, `at`, and **no** note field; `billAdjustmentNotes/{same id}` holds `note`, `by` = S-TREAS uid, `byName` "ZZ Carmela Cruz".
- **Don't assert:** the auto id's characters.

#### TC-46-A10: A correction without a note shows no note line
**Priority** P2 · **Type** Boundary (empty) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Action:** Correct HH-A by −200, "Wrong rate", note left empty.
- **Expected:** The correction line shows; no "Note:" line (not an empty "Note:  · ZZ Carmela Cruz").
- **Don't assert:** whether an empty note document exists.

#### TC-46-A11: A mistaken correction is undone by a correction the other way, both visible
**Priority** P1 · **Type** Happy path (decision 5) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** HH-A corrected −200 by mistake. **Action:** Correct by `200`, "Other", note "ZZ Reverses the correction of Dec 8".
- **Expected:** Both lines shown; December reads ₱1,800.00 due; no delete control anywhere.
- **Don't assert:** —

#### TC-46-A12: After an undo both correction records remain and the bill is back to 0 adjusted with count 2
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Setup:** A11. **Expected:** two `billAdjustments` for the bill; `adjustedCentavos` 0; `adjustmentCount` 2.

#### TC-46-A13: Several corrections on one period are listed in the order made
**Priority** P2 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** three corrections on HH-A December at increasing `at`. **Expected:** lines appear oldest first (or as REQ-009 orders lines: same order on staff and homeowner statements).
- **Don't assert:** which direction if REQ-009 states it elsewhere; only that both views agree and follow `at`.

#### TC-46-A14: A partly lowered overdue bill reads "Overdue · ₱600.00 left"
**Priority** P2 · **Type** Boundary (status) · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-OSCAR). **Tags:** TZ-2 · Plain function
- **Setup:** HH-O, today Dec 8. **Action:** Treasurer corrects November by −1200.
- **Expected:** November reads "Overdue · ₱600.00 left".

#### TC-46-A15: A lowered partly paid bill reads "Partly paid · ₱600.00 left"
**Priority** P2 · **Type** Integration (ledger) · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-PILAR). **Tags:** TZ-2
- **Setup:** HH-P (₱1,000.00 paid against ₱1,800.00). **Action:** correct −200.
- **Expected:** "Partly paid · ₱600.00 left".

#### TC-46-A16: The note line keeps the name copied at the time of the correction
**Priority** P3 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** A2, then S-TREAS's display name changes to "ZZ Carmela C. Cruz".
- **Expected:** the note line still reads "· ZZ Carmela Cruz".

## B. Cancel a bill

#### TC-46-B1: The cancel dialog asks one question with reason and note, and no amount field
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** HH-A. **Action:** "Cancel this bill" on December 2026.
- **Expected:** "Cancel Blk 5 Lot 1's December 2026 bill of ₱1,800.00?", then Reason and Note, then "Cancel bill" and "Go back"; no Correction (₱) field.

#### TC-46-B2: A cancelled bill shows the full minus line and reads "Cancelled" with ₱0.00 left
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; Homeowner (U-CARLO). **Tags:** —
- **Action:** B1, pick "Billed in error", "Cancel bill".
- **Expected:** "Corrected: −₱1,800.00 (Billed in error)"; status "Cancelled" with ₱0.00 left.

#### TC-46-B3: A cancelled bill never reads "Paid" anywhere
**Priority** P1 · **Type** UI/UX (copy honesty, decision 8) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner, Treasurer, Admin office. **Tags:** Plain function (status)
- **Setup:** B2. **Expected:** homeowner statement, staff statement (treasurer and admin office) and the statement PDF show "Cancelled", never "Paid". Cross-reference TC-09 C7 (to be revised).

#### TC-46-B4: The cancelled bill still exists, unchanged, and is listed
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** No
**Role:** none; Homeowner. **Tags:** —
- **Setup:** B2. **Expected:** `bills/{id}` present with `amountCentavos` 180000; December 2026 still listed on the statement with billed ₱1,800.00.

#### TC-46-B5: Cancel sends no amount; the server takes minus the current due
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: inspect request
- **Setup:** HH-A1 (₱800.00 due). **Action:** Cancel.
- **Expected:** the request carries `cancel: true` and no `amountCentavos`; the line is −80000; due ₱0.00.

#### TC-46-B6: A cancel is refused as stale if the bill changed after the dialog opened
**Priority** P2 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** NG-12 · Staging note: two sessions
- **Setup:** S-TREAS opens the cancel dialog on HH-A ("of ₱1,800.00"); S-TREAS-2 corrects −200.
- **Action:** S-TREAS presses "Cancel bill". **Expected:** stale copy; nothing saved (the dialog's promised ₱1,800.00 is no longer true).

#### TC-46-B7: An opening balance of ₱108,000.00 can be cancelled
**Priority** P1 · **Type** Boundary (decision 2) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** HH-OB. **Action:** "Cancel this bill" on "Balance before December 2026", "Billed in error", note, confirm.
- **Expected:** confirm "Cancel Blk 3 Lot 9's Balance before December 2026 of ₱108,000.00?"; after: "Corrected: −₱108,000.00 (Billed in error)", "Cancelled", ₱0.00 left.

#### TC-46-B8: Cancelling above ₱100,000.00 never shows the over-limit message and the server accepts it
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** B7. **Expected:** "A correction can't be more than ₱100,000.00." is never shown; `adjustBill` with `cancel: true` on a 10,800,000-centavo due succeeds.

#### TC-46-B9: A typed correction of −108,000 on the same opening balance is refused by the limit
**Priority** P2 · **Type** Boundary (negative) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** HH-OB. **Action:** "Correct this bill", `-108000`; also call `adjustBill` with −10,800,000 directly.
- **Expected:** over-limit copy on screen; server refuses; nothing written.

#### TC-46-B10: A cancelled overdue bill leaves no overdue amount and a ₱0.00 balance
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-OSCAR). **Tags:** TZ-2 · Plain function (overdue worked out at read, L-009)
- **Setup:** HH-O, today Dec 8. **Action:** treasurer cancels November, "Billed in error".
- **Expected:** statement shows no overdue amount; balance ₱0.00.

#### TC-46-B11: After the cancel the dashboard shows no overdue alert
**Priority** P1 · **Type** Integration (REQ-015) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-OSCAR). **Tags:** TZ-2 · cross-reference TC-15
- **Setup:** B10. **Expected:** dashboard has no overdue alert.

#### TC-46-B14: A bill brought to ₱0.00 by a typed correction also reads "Cancelled"
**Priority** P1 · **Type** Boundary (status) · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** Plain function
- **Action:** Treasurer corrects HH-A by `-1800`, "Billed in error".
- **Expected:** "Cancelled", ₱0.00 left; never "Paid".

#### TC-46-B15: The cancel dialog requires a reason, and a note for "Waived by the board" or "Other"
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** NG-11 (no-reason copy)
- **Expected:** "Cancel bill" can't save without a reason; "Other" with an empty note shows "Add a note explaining the correction."

#### TC-46-B16: Raising a cancelled bill back undoes the cancel
**Priority** P2 · **Type** Happy path (decision 5) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** TZ-2
- **Setup:** HH-A3. **Action:** correct by `1800`, "Other", note "ZZ Cancel was a mistake".
- **Expected:** December reads "Unpaid" with ₱1,800.00 due (both lines listed).

#### TC-46-B17: Opening balances use "Balance before {month}" with no "bill" in every message
**Priority** P2 · **Type** UI/UX (consistency) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Homeowner. **Tags:** —
- **Setup:** HH-OB9. **Expected:** dialog heading "Correct Blk 3 Lot 9's Balance before December 2026"; confirm "Correct Blk 3 Lot 9's Balance before December 2026 by −₱1,800.00? It will be ₱7,200.00."; never "Balance before December 2026 bill".

*(B12, B13 not used: their content is N1 and N10.)*

## C. The form: amount, reason, note

#### TC-46-C1: An empty amount shows the amount error on leaving the field
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function
- **Expected:** "Enter the correction in pesos, not ₱0, with at most 2 decimal places. Use a minus sign to lower the bill."

#### TC-46-C2: Every form of zero (0, 0.00, -0, -0.0) is refused with the amount error
**Priority** P1 · **Type** Boundary (zero) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function
- **Expected:** amount error for each.

#### TC-46-C3: "200.555" is refused with the amount error
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function

#### TC-46-C4: Centavo amounts parse exactly, without floating point
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Plain function (`parseCorrectionInput`)
- **Expected:** "0.29" → 29, "1.15" → 115, "200.5" → 20050, "-0.07" → −7, "1800.10" → 180010; stored `amountCentavos` is always an integer.

#### TC-46-C5: The smallest correction, −0.01, is accepted
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** confirm "… by −₱0.01? It will be ₱1,799.99."; saved.

#### TC-46-C6: Exactly ₱100,000.00 is accepted
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Action:** HH-A, `100000` (and `100000.00`). **Expected:** "It will be ₱101,800.00."; saved; server accepts 10,000,000.

#### TC-46-C7: ₱100,000.01 is refused with the over-limit message
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function
- **Expected:** "A correction can't be more than ₱100,000.00."

#### TC-46-C8: 150000 shows "A correction can't be more than ₱100,000.00."
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-C9: An amount both over the limit and below zero shows the over-limit message
**Priority** P2 · **Type** Boundary (check order) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** HH-A, `-150000` on screen and directly. **Expected:** over-limit copy, not the below-zero copy; server refuses at the input step.

#### TC-46-C10: The server refuses a fractional centavo, 0, or more than 10,000,000 sent directly
**Priority** P1 · **Type** Negative (server guard, CS-3) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** each refused; nothing written.

#### TC-46-C11: Without a reason picked, the correction can't be confirmed
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** NG-11
- **Expected:** "Continue" doesn't open the confirm; server refuses a missing `reasonCode`. Don't assert the screen message (NG-11).

#### TC-46-C12: "Other" with an empty note shows "Add a note explaining the correction."
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-C13: "Waived by the board" with an empty note shows the same message
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-C14: A note of only spaces counts as empty
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function
- **Expected:** "Other" + "   " → note-required copy; server refuses.

#### TC-46-C15: A 300-character note (after trimming) is accepted and shown whole
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Admin office. **Tags:** NG-6 (301 on screen)
- **Expected:** saved; note line shows all 300 characters. A 301-character note is refused by the server; the screen behaviour is NG-6.

#### TC-46-C16: The server refuses an empty note for waived/other and a note over 300 for any reason
**Priority** P1 · **Type** Negative (server guard) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-C17: The server refuses a reason code outside the four
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** `reasonCode: "lateFee"`. **Expected:** refused.

#### TC-46-C18: Everything typed is kept after any field error
**Priority** P1 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** after amount, over-limit and note errors, amount text, chosen reason and note text remain.

#### TC-46-C19: Errors appear on leaving a field, not while typing
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** typing "200.5" then "5" shows nothing until blur.

#### TC-46-C21: Other amount forms are treated the same by screen and server
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** NG-5 · Plain function
- **Action:** "+200", "1,800", "₱200", " 200 ", "−200" (U+2212), ".5".
- **Expected:** for each, screen and server agree (both accept the same centavos or both refuse). Which way is NG-5.

#### TC-46-C22: An over-long amount is capped before the pattern and refused quickly
**Priority** P2 · **Type** Boundary (S8786) · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Plain function
- **Action:** 10,000-character digit string; 7-digit integer "1000000". **Expected:** refused; parse returns in constant time (no backtracking).

#### TC-46-C23: A note with markup is shown as plain text
**Priority** P2 · **Type** Security (CS-10) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Admin office. **Tags:** —
- **Action:** note `<img src=x onerror=alert(1)>ZZ`. **Expected:** shown literally; no script runs.

#### TC-46-C24: "Go back" on the confirm returns to the form with everything kept
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

*(C20 not used: the result line is Q4.)*

## D. Below zero, credit and paid bills

#### TC-46-D1: A correction below zero is refused with the largest amount allowed
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function (`largestReduction`)
- **Setup:** HH-A1. **Action:** `-1000`.
- **Expected:** "That would take the bill below ₱0.00. The most you can take off is ₱800.00."; nothing saved.

#### TC-46-D2: Taking off exactly the largest amount is accepted
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** HH-A1. **Action:** `-800`. **Expected:** saved; due ₱0.00 (status word: B14).

#### TC-46-D3: One centavo more than the largest is refused
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** `-800.01` on HH-A1. **Expected:** below-zero copy with ₱800.00.

#### TC-46-D4: The server refuses a below-zero correction sent directly
**Priority** P1 · **Type** Negative (server guard) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** refused; no line, bill, household, notification or audit write.

#### TC-46-D5: The largest reduction follows every earlier correction
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Plain function
- **Expected:** after −1,000 then +300 on ₱1,800.00, largest = ₱1,100.00; after a raise +200 on a fresh bill, ₱2,000.00.

#### TC-46-D6: Lowering a paid bill leaves "₱200.00 credit" in the summary
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** HH-A2. **Action:** treasurer corrects −200. **Expected:** summary "₱200.00 credit".

#### TC-46-D7: That credit pays the next bill, oldest first
**Priority** P1 · **Type** Integration (REQ-009 decision 2) · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner. **Tags:** TZ-2 · cross-reference TC-09 credit cases
- **Setup:** D6, then January 2027 billed ₱1,800.00 (clock Jan 1, 2027). **Expected:** January reads "Partly paid · ₱1,600.00 left" (or REQ-009's partly paid wording) and no credit remains.

#### TC-46-D8: A correction never changes the household's paid total
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Setup:** D6. **Expected:** `paidCentavos` = 180000 before and after.

#### TC-46-D9: Raising a paid bill reads "Partly paid · ₱200.00 left"
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner. **Tags:** TZ-2
- **Setup:** HH-A2. **Action:** +200. **Expected:** "Partly paid · ₱200.00 left".

#### TC-46-D10: A correction leaves the "awaiting approval" amount unchanged
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-PILAR). **Tags:** —
- **Setup:** HH-P (₱500.00 pending). **Expected:** "₱500.00 awaiting approval" and `pendingCentavos` unchanged.

#### TC-46-D11: Cancelling a fully paid bill turns the payment into credit
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner. **Tags:** NG-4 (status word)
- **Setup:** HH-A2. **Action:** cancel. **Expected:** "₱1,800.00 credit"; balance −₱1,800.00 shown as credit. The period's word is NG-4.

## E. Repeats, stale dialogs and concurrency (one bill)

#### TC-46-E1: Pressing "Save correction" twice quickly saves one correction
**Priority** P1 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** exactly one `billAdjustments` line; `adjustmentCount` 1.

#### TC-46-E2: While saving, the button reads "Saving…" and both buttons are disabled
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: slow the function
- **Expected:** "Saving…", "Save correction" and "Go back" disabled until the result.

#### TC-46-E3: Saving again after a lost reply shows "Correction saved." and no stale message
**Priority** P1 · **Type** Data integrity (retry) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: dropped reply (discard response after commit)
- **Action:** first save commits, reply discarded; press "Save correction" again (same id).
- **Expected:** "Correction saved."; exactly one line; "This bill was changed since you opened it." is not shown.

#### TC-46-E4: The retry writes nothing more
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Staging note
- **Setup:** E3. **Expected:** one notification per linked person, one per board member, one `bill.adjusted`; household totals moved once; `adjustmentCount` 1.

#### TC-46-E5: A retry still returns the saved correction after another treasurer corrected the bill in between
**Priority** P1 · **Type** Data integrity (check order: 3 before 4) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** Staging note
- **Setup:** S-TREAS saves (reply lost); S-TREAS-2 corrects +100; S-TREAS retries.
- **Expected:** "Correction saved."; S-TREAS's line exists once; no stale copy; final adjusted = −200 + 100.

#### TC-46-E6: A retry still returns the saved correction after the month closed in between
**Priority** P1 · **Type** Data integrity (check order: 3 before 5) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** TZ-2 · Staging note (seed `closed: true` after the first commit)
- **Expected:** "Correction saved."; no save-error copy; the closed month's totals unchanged by the retry.

#### TC-46-E7: A retry after the role was removed is refused
**Priority** P1 · **Type** Security (check order: 1 before 3) · **Layer** TBD — QE · **Writes** No
**Role:** S-TREAS-R. **Tags:** L-004
- **Expected:** "You no longer have permission to correct bills."; nothing written by the retry (the first line stays).

#### TC-46-E8: Reusing an id with a different amount is refused
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** NG-13 (copy)
- **Expected:** refused; the original line unchanged; nothing else written.

#### TC-46-E9: Reusing another treasurer's id is refused
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Second treasurer. **Tags:** NG-13

#### TC-46-E10: Reusing an id for a different bill is refused
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** NG-13

#### TC-46-E11: An id starting "adj_" or not 20 characters is refused
**Priority** P1 · **Type** Negative (step 2) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** `adj_2026-12_1_xyz…`, a 19- and a 21-character id each refused.

#### TC-46-E12: A bill changed while the dialog was open shows the stale message and saves nothing
**Priority** P1 · **Type** Stale reference · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, Second treasurer. **Tags:** Staging note: two sessions
- **Expected:** "This bill was changed since you opened it. Reload to see the latest, then correct it again."; no line from S-TREAS.

#### TC-46-E13: The stale check sees a bill corrected and reversed back to the same figure
**Priority** P1 · **Type** Stale reference (`adjustmentCount`) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, Second treasurer. **Tags:** —
- **Setup:** S-TREAS opens the dialog; S-TREAS-2 corrects −200 then +200 (adjusted back to 0).
- **Expected:** S-TREAS gets the stale copy.

#### TC-46-E14: After a stale refusal, reloading and correcting again saves
**Priority** P2 · **Type** Usability (recovery) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** the reopened dialog shows the current due; the new correction saves.

#### TC-46-E15: Ten parallel calls with one id create one line
**Priority** P1 · **Type** Concurrency (CS-8) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** one line; nine calls return the saved correction; totals moved once.

#### TC-46-E16: Two treasurers racing −1,000 on a ₱1,800.00 bill: one saves, one is refused, never below zero
**Priority** P1 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** —
- **Expected:** one line; the other refused (stale); due ₱800.00. Negative control: with the stale check disabled in a test build, the race must fail.

#### TC-46-E17: A correction and a payment approval on the same household at once leave consistent totals
**Priority** P1 · **Type** Concurrency (REQ-012) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** —
- **Expected:** `balanceCentavos`, `openBills`, `oldestUnpaidDue` equal a fresh `summariseOpenBills()` over the final bills and `paidCentavos`.

#### TC-46-E18: A correction during the next billing run for the same household leaves consistent totals
**Priority** P2 · **Type** Concurrency (REQ-008) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note
- **Expected:** as E17.

#### TC-46-E19: A correction and a void on the same household at once leave consistent totals
**Priority** P2 · **Type** Concurrency (REQ-014) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** cross-reference TC-14 H11, H12
- **Expected:** as E17.

#### TC-46-E20: A single correction while a bulk run of that period is running stays consistent
**Priority** P2 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** NG-14 · Staging note
- **Expected:** the bill's `adjustedCentavos` equals the sum of its lines; the bill gets at most one line from the run; if the run would take it below zero it is in `skipped[]`.

#### TC-46-E21: The same treasurer's second tab gets the stale message after the first tab saved
**Priority** P2 · **Type** Stale reference · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** stale copy in the second tab (different id); one line.

## F. Roles and rules

#### TC-46-F1: On their own household's statement the treasurer sees the refusal instead of the controls
**Priority** P1 · **Type** Security (decision 6) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS on HH-T). **Tags:** —
- **Expected:** "You can't correct your own household's bill. Another treasurer must do it."; no "Correct this bill" or "Cancel this bill"; no dialog opens.

#### TC-46-F2: The function refuses the treasurer's own household sent directly
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** —
- **Expected:** `adjustBill` (and `cancel`) for HH-T refused; nothing written.

#### TC-46-F3: Another treasurer corrects the treasurer's household
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Second treasurer (S-TREAS-2). **Tags:** —
- **Action:** HH-T December −200 "Wrong rate". **Expected:** saved.

#### TC-46-F4: A treasurer linked to the household after opening the dialog is refused at save
**Priority** P2 · **Type** Stale reference · **Layer** TBD — QE · **Writes** No
**Role:** S-TREAS-2. **Tags:** Staging note
- **Setup:** dialog open on HH-M; S-TREAS-2 is linked to HH-M. **Expected:** own-household copy; nothing saved.

#### TC-46-F5: Role removed while the dialog is open: "You no longer have permission to correct bills."
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** S-TREAS-R. **Tags:** —
- **Expected:** that copy; nothing changes; the form returns with typing kept and "Continue" disabled.

#### TC-46-F6: A stale treasurer claim without `staff/{uid}` is refused
**Priority** P1 · **Type** Security (L-004) · **Layer** TBD — QE · **Writes** No
**Role:** S-TREAS-R with an unexpired token. **Tags:** —
- **Expected:** `adjustBill`, `startBulkAdjustment`, `continueBulkAdjustment` refused.

#### TC-46-F7: The admin office sees corrections and notes read-only with no controls
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** —
- **Setup:** HH-A after A2. **Expected:** correction line, note line, "Only the treasurer can correct bills."; no "Correct this bill" or "Cancel this bill".

#### TC-46-F8: The function refuses the admin office
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Admin office. **Tags:** —

#### TC-46-F9: The board sees the correction in the Activity log and no correction control anywhere
**Priority** P1 · **Type** Security (decision 4) · **Layer** TBD — QE · **Writes** No
**Role:** Board (S-BOARD). **Tags:** —
- **Expected:** "ZZ Carmela Cruz (Treasurer) corrected the December 2026 bill of Blk 5 Lot 1 by −₱200.00"; no control on any board screen.

#### TC-46-F10: The board's reads of a household's corrections and notes are refused
**Priority** P1 · **Type** Security (rules) · **Layer** TBD — QE · **Writes** No
**Role:** Board. **Tags:** —
- **Expected:** reads of `billAdjustments` (HH-A) and `billAdjustmentNotes` refused.

#### TC-46-F11: The function refuses the board
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Board. **Tags:** —

#### TC-46-F12: The homeowner's statement has no correction controls
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —

#### TC-46-F13: The function refuses a homeowner
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** —

#### TC-46-F14: The function refuses a guard and a signed-in stranger
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** S-GUARD, U-STRANGER. **Tags:** —

#### TC-46-F15: Firestore refuses every client write to corrections, notes, runs, periods, bills and totals
**Priority** P1 · **Type** Security (rules matrix) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, Admin office, Board, Homeowner, Guard. **Tags:** —
- **Expected:** create, update and delete refused on `billAdjustments`, `billAdjustmentNotes`, `billAdjustmentRuns`, `billAdjustmentPeriods`, `bills`, `households` totals fields, `monthlyTotals`, for all five roles (treasurer included). Each refusal asserted explicitly (not "nothing changed").

#### TC-46-F16: A homeowner reads their household's lines but not the notes
**Priority** P1 · **Type** Security (privacy) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Expected:** `billAdjustments` for HH-A readable; `billAdjustmentNotes/{id}` refused.

#### TC-46-F17: A homeowner can't read another household's lines
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** U-MARIA. **Tags:** —

#### TC-46-F18: The homeowner's statement shows the reason, never the note
**Priority** P1 · **Type** Security (privacy) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "(Wrong rate)" shown; no "Note:" text, and the note text appears nowhere in the page or its network responses.

#### TC-46-F19: Run records are readable by treasurer and board only
**Priority** P2 · **Type** Security (rules) · **Layer** TBD — QE · **Writes** No
**Role:** all five. **Tags:** —
- **Expected:** `billAdjustmentRuns` and `billAdjustmentPeriods` readable by treasurer and board; refused for admin office, homeowner, guard.

#### TC-46-F20: An unauthenticated client can read none of the four collections
**Priority** P2 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** —

#### TC-46-F21: A removed member with an unexpired token can't read the household's lines
**Priority** P2 · **Type** Security (L-004) · **Layer** TBD — QE · **Writes** No
**Role:** U-FORMER. **Tags:** —

#### TC-46-F22: An opening credit can't be corrected
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** HH-OC. **Expected:** no controls on the credit line; `adjustBill` on it refused.

#### TC-46-F23: A missing bill id is refused
**Priority** P3 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-F24: A deactivated household's bill can be corrected; no homeowner is notified, the board is
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; Board. **Tags:** —
- **Setup:** HH-D. **Expected:** saved; no homeowner notification; each board member notified.

## G. Which month a correction counts in (L-008, decision 11)

#### TC-46-G1: A correction made Jan 4, 2027 counts in January's month total, not December's
**Priority** P1 · **Type** Integration (C1) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** TZ-2 · Lane: exclusive — asserts `monthlyTotals/2027-01` and `2026-12`
- **Setup:** clock Jan 4, 2027 10:00 Manila. **Action:** HH-A December −200.
- **Expected:** line `monthMade` 2027-01; `monthlyTotals/2027-01.adjustedCentavos` −20000 more; `2026-12` unchanged.

#### TC-46-G2: A closed December is not changed by a January correction
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** TZ-2 · Lane: exclusive
- **Setup:** `monthlyTotals/2026-12.closed` true; as G1. **Expected:** December's document byte-for-byte unchanged.

#### TC-46-G3: With December closed at 11:59 PM Dec 31, the save fails and nothing changes
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** TZ-2 · Staging note (seed closed)
- **Setup:** clock Dec 31, 2026 23:59:00 Manila (15:59 UTC); December closed.
- **Expected:** "We couldn't save the correction. Nothing was changed. Try again."; December totals unchanged; no line.

#### TC-46-G4: A correction saved at 12:00 AM Jan 1, 2027 Manila is dated January
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** TZ-2 · Plain function (`monthOf`)
- **Setup:** clock Jan 1, 2027 00:00:00 Manila (Dec 31 16:00 UTC). **Expected:** `monthMade` 2027-01.

#### TC-46-G5: A correction at 11:59:59 PM Dec 31 Manila (December open) is dated December
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** TZ-2 · Plain function
- **Expected:** `monthMade` 2026-12 (UTC 15:59:59 Dec 31).

#### TC-46-G6: `monthMade` never comes from the browser
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** TZ-2
- **Action:** browser clock set to Feb 2027; request carrying `monthMade: "2026-11"`. **Expected:** stored `monthMade` from server time (2026-12); the extra field ignored or refused.

#### TC-46-G7: After the closed-month refusal, everything typed is kept
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-G8: In a real close-versus-correction race the closed month's total never changes after its close
**Priority** P2 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Treasurer running `closeMonth`. **Tags:** Blocked — REQ-024 · Staging note (stress run)

#### TC-46-G9: An opening-balance correction is listed and dated in the month it is made
**Priority** P1 · **Type** Happy path (decision 11) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; Homeowner. **Tags:** TZ-2
- **Setup:** HH-OB9, clock Jan 4, 2027. **Action:** −1800, "Billed in error", note.
- **Expected:** "Corrected: −₱1,800.00 (Billed in error)" on the opening line, dated Jan 4, 2027.

#### TC-46-G10: An opening-balance correction leaves the month's billed and corrected totals unchanged
**Priority** P1 · **Type** Integration (decision 11) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** TZ-2 · Lane: exclusive — asserts `monthlyTotals/2027-01`
- **Setup:** G9. **Expected:** `monthlyTotals/2027-01.billedCentavos` and `adjustedCentavos` unchanged.

#### TC-46-G13: The first correction of a month with no month-total document yet is saved
**Priority** P2 · **Type** Boundary (not set vs closed) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Setup:** no `monthlyTotals/2027-01` document. **Expected:** saved; document created with `adjustedCentavos` equal to the line; `closed` not set to true.

#### TC-46-G14: An opening-balance correction is refused in a closed month too
**Priority** P3 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** save-error copy (step 5 applies to every bill kind).

*(G11, G12 not used.)*

## H. Notifications and activity log (one bill)

#### TC-46-H1: Each linked person gets "Your December 2026 bill was corrected: −₱200.00."
**Priority** P1 · **Type** Integration (REQ-011) · **Layer** TBD — QE · **Writes** Yes
**Role:** U-CARLO, U-CARLA. **Tags:** —
- **Expected:** two notifications, ids `{eventCode}_{adjustmentId}_{uid}`.

#### TC-46-H2: The homeowner notification opens Dues & Payments
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** —

#### TC-46-H3: A raise is notified with "+₱200.00"
**Priority** P2 · **Type** UI/UX · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner. **Tags:** —

#### TC-46-H4: An opening-balance correction notifies "Your Balance before December 2026 was corrected: −₱1,800.00."
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** U-OLGA. **Tags:** —

#### TC-46-H5: Former members and other households get no notification
**Priority** P1 · **Type** Security (privacy) · **Layer** TBD — QE · **Writes** Yes
**Role:** U-FORMER, U-MARIA. **Tags:** —

#### TC-46-H6: Every board member gets "ZZ Carmela Cruz corrected Blk 5 Lot 1's December 2026 bill by −₱200.00 (Wrong rate)."
**Priority** P1 · **Type** Integration (decision 7) · **Layer** TBD — QE · **Writes** Yes
**Role:** S-BOARD, S-BOARD-2. **Tags:** —

#### TC-46-H7: No notification document carries the note
**Priority** P1 · **Type** Security (privacy, CS-14) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Expected:** the note text appears in no field of any homeowner or board notification.

#### TC-46-H8: Only current board members get the board notification
**Priority** P2 · **Type** Security · **Layer** TBD — QE · **Writes** Yes
**Role:** S-BOARD-X, S-ADMIN, S-TREAS-2, S-GUARD. **Tags:** Lane: exclusive — no other board notifications
- **Expected:** none of them gets it.

#### TC-46-H9: A cancel notifies "−₱1,800.00" to the household and "(Billed in error)" to the board
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner, Board. **Tags:** —

#### TC-46-H10: The activity log records the correction sentence
**Priority** P1 · **Type** Integration (REQ-006) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Board, Admin office read. **Tags:** cross-reference TC-06-A24 (now live)
- **Expected:** one `bill.adjusted`; "ZZ Carmela Cruz (Treasurer) corrected the December 2026 bill of Blk 5 Lot 1 by −₱200.00".

#### TC-46-H11: The note is in neither the audit entry nor the function logs
**Priority** P1 · **Type** Security (CS-14) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Staging note: function log read
- **Expected:** audit entry has the reason code and no note; function logs hold ids and codes only.

#### TC-46-H12: A refused correction writes no notification and no audit entry
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Lane: exclusive — no new notifications
- **Expected:** after D4, E12, F2, G3: no notification, no `bill.adjusted`.

#### TC-46-H14: Tapping the board notification opens the agreed destination
**Priority** P3 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Board. **Tags:** NG-7

*(H13 not used: atomicity is S3.)*

## J. Correct every bill: entry, period list, preview

#### TC-46-J1: With no completed billing run, "Correct every bill" is not shown
**Priority** P1 · **Type** Boundary (empty) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-J2: Once a billing run completes, "Correct every bill" is shown
**Priority** P2 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-J3: The period list reads December, November, October 2026, latest first
**Priority** P1 · **Type** Happy path (decision 10) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** SEED-5

#### TC-46-J4: No "Balance before …" is offered in the period list
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-J5: A period still being billed is not offered
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** TZ-2
- **Setup:** January 2027 billing run running. **Expected:** list reads December, November, October 2026.

#### TC-46-J6: The start function refuses that period sent directly, and nothing is corrected
**Priority** P1 · **Type** Negative (server guard) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** refused; no run record; `lastRunNo` unchanged; no line.

#### TC-46-J7: If that refusal reaches the screen it shows the save-error copy
**Priority** P2 · **Type** UI/UX · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Staging note (stub the list)
- **Expected:** "We couldn't save the correction. Nothing was changed. Try again."

#### TC-46-J8: A period whose billing run is stopped is neither offered nor startable
**Priority** P2 · **Type** Negative (state) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-J9: The bulk form uses the same amount, reason and note checks as one bill
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function (shared `parseCorrectionInput`; C-block owns each rule)
- **Expected:** one sample each (150000, empty note on "Other") shows the same copy as the single dialog.

#### TC-46-J10: The start function refuses an invalid amount or reason sent directly
**Priority** P1 · **Type** Negative (server guard) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-J11: The preview states count, amount each and total
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** SEED-623
- **Action:** December 2026, `-200`, "Wrong rate". **Expected:** "Correct 623 December 2026 bills by −₱200.00 each, −₱124,600.00 in total? Each household is told. This can't be undone except by another correction." with "Correct bills" and "Cancel"; nothing written.

#### TC-46-J12: Cancel on the preview creates nothing
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-J13: The bulk button reads "Correct every December 2026 bill"
**Priority** P3 · **Type** UI/UX · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-J14: The preview counts dues bills only
**Priority** P1 · **Type** Boundary (decision 10) · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Plain function (`bulkPreview`)
- **Setup:** SEED-5 plus HH-OB (opening bill carries period 2026-11). **Expected:** previewing November counts only dues bills; HH-OB's opening bill is not in count or sum.

#### TC-46-J15: Bills that would go below zero are left out and listed in the preview
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** SEED-623-X
- **Expected:** "Correct 622 December 2026 bills by −₱200.00 each, −₱124,400.00 in total? …" and "1 left out because it would go below ₱0.00: Blk 5 Lot 1".

#### TC-46-J16: Centavo totals are exact
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Plain function
- **Expected:** −₱0.50 × 623 = −₱311.50; −₱0.01 × 623 = −₱6.23; +₱1,799.99 × 623 = +₱1,121,393.77.

#### TC-46-J17: A bulk raise leaves nothing out
**Priority** P2 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "Correct 623 … by +₱200.00 each, +₱124,600.00 in total?"; no left-out line.

#### TC-46-J18: The limit is per bill, not per total
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** +₱100,000.00 per bill previews a ₱62,300,000.00 total without the over-limit copy.

#### TC-46-J19: A preview with no bill left to correct
**Priority** P3 · **Type** Boundary (empty) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** NG-8
- **Setup:** every December bill cancelled. **Expected:** no run can start (start refuses n = 0); screen copy NG-8.

#### TC-46-J20: While starting, "Correct bills" reads "Saving…" and both buttons are disabled
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —

#### TC-46-J21: The run record holds the start facts
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up
- **Expected:** `billAdjustmentRuns/2026-12_1`: period, `runNo` 1 (= `lastRunNo` + 1), `monthMade` 2026-12, amount −20000, reason, note, bills in scope 623, status running, started by and at; `billAdjustmentPeriods/2026-12.runningRunNo` 1.

#### TC-46-J22: A second bulk run of a period stacks on the first with its own run number
**Priority** P2 · **Type** Happy path (undo) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** run 1 completed (−200). **Action:** run +200. **Expected:** `runNo` 2, ids `adj_2026-12_2_{hh}`; each bill has both lines; due back to ₱2,000.00.

## K. Correct every bill: progress, done, resume, totals

#### TC-46-K1: The card counts "Correcting December 2026… 0 of 623" upward
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** SEED-623

#### TC-46-K2: The done line names the count, total, time in Manila and the starter
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; Board. **Tags:** TZ-2
- **Setup:** finish at Dec 8, 2026 10:12 Manila. **Expected:** "December 2026 corrected: 623 bills, −₱124,600.00. Done Dec 8, 2026 at 10:12 AM by ZZ Carmela Cruz."

#### TC-46-K3: Every December dues bill has exactly one line from the run
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** SEED-623
- **Expected:** 623 lines with `runId` 2026-12_1, ids `adj_2026-12_1_{hh}`; each statement shows "Corrected: −₱200.00 (Wrong rate)".

#### TC-46-K4: The treasurer's own household is corrected like every other
**Priority** P1 · **Type** Happy path (decision 6) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Expected:** HH-T has the line.

#### TC-46-K5: A household's opening balance is untouched by the bulk run
**Priority** P1 · **Type** Negative (decision 10) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Expected:** HH-OB's December dues bill corrected; its opening bill unchanged, no line.

#### TC-46-K6: The month total rises once, by the run's total, only when the run completes
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Lane: exclusive — asserts `monthlyTotals/2026-12` · Staging note (pause worker at 300)
- **Expected:** at 300 of 623, `monthlyTotals/2026-12.adjustedCentavos` unchanged; after completion, changed once by −12,460,000.

#### TC-46-K7: Completion, the month total, clearing the running flag and the run log happen together
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Staging note (fail the finish transaction once)
- **Expected:** after an injected failure none of the four changed; after retry all four changed, month total once.

#### TC-46-K8: A left-out household isn't corrected and is recorded
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** SEED-623-X
- **Expected:** Blk 5 Lot 1 gets no line from the run; `skipped[]` lists it; progress counts to 622.

#### TC-46-K9: The done line lists the left-out lot
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "December 2026 corrected: 622 bills, −₱124,400.00. Done …" with "1 left out because it would go below ₱0.00: Blk 5 Lot 1".

#### TC-46-K10: A bill that would go below zero by the time the worker reaches it is left out, even if the preview counted it
**Priority** P2 · **Type** Stale reference · **Layer** TBD — QE · **Writes** Yes
**Role:** Second treasurer mid-run. **Tags:** Staging note
- **Expected:** that lot in `skipped[]` and the done list; n and total reflect what was actually corrected.

#### TC-46-K11: After 5 minutes without progress the card shows the stopped line and "Continue correcting"
**Priority** P1 · **Type** Happy path (resume) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note (kill worker at 300)
- **Expected:** "December 2026 correction stopped at 300 of 623. Press Continue to finish it. Bills already corrected won't be corrected again." and "Continue correcting".

#### TC-46-K12: "Stopped" is worked out from the heartbeat: not at 4:59, yes at 5:01
**Priority** P2 · **Type** Boundary (L-009) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Plain function (now passed in) · cross-reference TC-08 F11
- **Expected:** no stored "stopped" status.

#### TC-46-K13: Continue corrects the remaining 323, each bill exactly once from this run
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —

#### TC-46-K14: Two treasurers pressing Continue at once start one worker
**Priority** P1 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** —

#### TC-46-K15: An old worker waking after the lease was taken stops at its next page
**Priority** P2 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** cross-reference TC-08 F9
- **Expected:** only the lease holder writes `cursor`, counts, heartbeat; no bill gets two lines.

#### TC-46-K16: A run started Dec 31 and continued Jan 2 dates every line December
**Priority** P2 · **Type** Boundary (month) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** TZ-2
- **Expected:** every line `monthMade` 2026-12; the finish raises `monthlyTotals/2026-12`.

#### TC-46-K17: Month close refuses while a bulk run dated that month is unfinished
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Blocked — REQ-024
- **Expected:** "A bill correction dated {month} is still running. Finish it first."

#### TC-46-K18: Each corrected household's linked people are told; left-out households are not
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowners. **Tags:** SEED-623-X
- **Expected:** one notification per linked person of each corrected household; none for Blk 5 Lot 1.

#### TC-46-K19: Deactivated households in a bulk run are corrected and nobody is notified
**Priority** P3 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Setup:** HH-D in SEED-623.

#### TC-46-K20: Each board member gets one notification for the bulk run, none per household
**Priority** P1 · **Type** Integration (decision 7) · **Layer** TBD — QE · **Writes** Yes
**Role:** Board. **Tags:** Lane: exclusive — counts board notifications
- **Expected:** "ZZ Carmela Cruz corrected 623 December 2026 bills by −₱200.00 each (Wrong rate)." once per board member, at the finish; no note.

#### TC-46-K21: The count in the board notification excludes left-out bills
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Board. **Tags:** SEED-623-X
- **Expected:** "… corrected 622 December 2026 bills …".

#### TC-46-K22: The bulk run is logged once, plus one entry per corrected household
**Priority** P1 · **Type** Integration (REQ-006) · **Layer** TBD — QE · **Writes** Yes
**Role:** Board, Treasurer read. **Tags:** cross-reference TC-06-A33
- **Expected:** one `billing.bulkAdjusted` "ZZ Carmela Cruz (Treasurer) corrected 623 December 2026 bills by −₱200.00 each"; 623 `bill.adjusted`, one per household.

#### TC-46-K23: The bulk note isn't readable by the board
**Priority** P2 · **Type** Security (privacy) · **Layer** TBD — QE · **Writes** No
**Role:** Board. **Tags:** NG-10
- **Expected (under every reading):** the note never appears on a board screen or notification. Whether the run record's `note` is readable by the board is NG-10.

#### TC-46-K24: Each bulk-corrected statement shows the run's note to staff
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Admin office. **Tags:** —
- **Expected:** "Note: {note} · ZZ Carmela Cruz" under each run line.

#### TC-46-K26: The completed run record holds the final facts
**Priority** P2 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Expected:** status completed, `createdCount` = n, finished at; `runningRunNo` cleared, `lastRunNo` = 1.

#### TC-46-K27: A 623-household run finishes without contention errors
**Priority** P2 · **Type** Data integrity (scale) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Staging note (623 seed)
- **Expected:** completes; no transaction aborted for contention on `monthlyTotals` (written once); about 5,000 writes.

*(K25 not used.)*

## L. Correct every bill: repeats, stale preview, roles

#### TC-46-L1: Pressing "Correct bills" twice runs once; the second press shows "already running"
**Priority** P1 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** one run; "A correction of December 2026 is already running."

#### TC-46-L2: "Correct bills" on two devices at once runs once
**Priority** P1 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** Staging note: two sessions

#### TC-46-L3: Starting while a run is running or stopped is refused "already running"
**Priority** P2 · **Type** Negative (state) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-L4: A late bill added after the preview opened refuses the start
**Priority** P1 · **Type** Stale reference · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "December 2026's bills changed since you opened this preview. Check the new figures."; nothing corrected.

#### TC-46-L5: A single correction after the preview opened refuses the start even with the same count
**Priority** P1 · **Type** Stale reference (sum) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, Second treasurer. **Tags:** —
- **Setup:** S-TREAS-2 corrects Blk 4 Lot 6 −1,800 (cancel). **Expected:** bulk-stale copy; nothing corrected.

#### TC-46-L6: The new preview shows 622 bills and lists Blk 4 Lot 6 as left out
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "Correct 622 December 2026 bills by −₱200.00 each, −₱124,400.00 in total? …" and "1 left out because it would go below ₱0.00: Blk 4 Lot 6".

#### TC-46-L7: The server refuses a stale `expectedBillCount`
**Priority** P1 · **Type** Negative (server guard) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-L8: The server refuses a stale `expectedAdjustedSumCentavos`
**Priority** P1 · **Type** Negative (server guard) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-L9: A correction reversed back to the same figure doesn't refuse the start, and the run is still correct
**Priority** P3 · **Type** Boundary (limit of the check) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** start accepted; every bill corrected once; per-household below-zero recheck holds.

#### TC-46-L10: The board sees past bulk runs read-only with no start or continue control
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Board. **Tags:** —
- **Expected:** done lines and left-out lists; "Only the treasurer can correct bills."; no "Correct every bill" or "Continue correcting" (also on a stopped run).

#### TC-46-L11: Start and continue refuse the board
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Board. **Tags:** —

#### TC-46-L12: Start and continue refuse the admin office
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Admin office. **Tags:** —

#### TC-46-L13: Start and continue refuse homeowners and guards
**Priority** P2 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner, Guard. **Tags:** —

#### TC-46-L14: A treasurer whose role is removed between preview and start is refused
**Priority** P2 · **Type** Security (L-004) · **Layer** TBD — QE · **Writes** No
**Role:** S-TREAS-R. **Tags:** NG-11 (copy)

#### TC-46-L17: Continue on a completed run, or on a running run with a fresh lease, is refused
**Priority** P2 · **Type** Negative (state) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

*(L15, L16 not used.)*

## M. Late bills after a bulk correction (decision 9 (a))

#### TC-46-M1: A late bill after a bulk correction shows the correction and the right amount due
**Priority** P1 · **Type** Integration (REQ-008) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer; Homeowner (U-LITO). **Tags:** TZ-2
- **Setup:** December bulk −200 on Dec 8; clock Dec 15. **Action:** bill HH-L late for December.
- **Expected:** ₱2,000.00 with "Corrected: −₱200.00 (Wrong rate)" and ₱1,800.00 due.

#### TC-46-M2: The late bill's correction is written in the same transaction with the run's id
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up
- **Expected:** line `adj_2026-12_1_{HH-L}`; bill `adjustedCentavos` −20000, `adjustmentCount` 1; household totals include both; fault injection leaves neither.

#### TC-46-M3: The bulk run's result is unchanged by the late bill
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** `createdCount`, total, done line and `skipped[]` unchanged.

#### TC-46-M4: A late bill gets every completed run's correction
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Setup:** runs 1 (−200) and 2 (−100) completed. **Expected:** two lines; due ₱1,700.00.

#### TC-46-M5: A late bill is refused while a bulk correction of the period is running or stopped
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** `billHousehold` refused; no bill.

#### TC-46-M6: After the run completes, the same late bill succeeds with the correction
**Priority** P2 · **Type** Happy path · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —

#### TC-46-M7: A late bill for a period never bulk-corrected gets no line
**Priority** P2 · **Type** Regression (TC-08 I4) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —

#### TC-46-M8: The late-bill correction's month and month total
**Priority** P2 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** NG-1
- **Expected (every reading):** no closed month's total changes; the nightly month check (P6) still balances.

#### TC-46-M9: The late-bill household's notification and log for the correction
**Priority** P3 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** U-LITO. **Tags:** NG-1

#### TC-46-M10: A late bill whose bulk corrections would take it below zero
**Priority** P3 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** NG-2
- **Expected (every reading):** the bill never goes below ₱0.00.

#### TC-46-M12: A late bill and a bulk start at the same moment never leave a late bill without the correction
**Priority** P2 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. **Tags:** Staging note
- **Expected:** either the start is refused as stale (late bill first) or the late bill is refused (run first); never a December bill outside the run with no line.

*(M11 not used.)*

## N. Household figures and other features

#### TC-46-N1: Cancelling the only open bill empties `openBills` and sets `oldestUnpaidDue` to null
**Priority** P1 · **Type** Boundary (zero vs not set) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Plain function (`summariseOpenBills`) · Provisional — SA-001 follow-up
- **Setup:** HH-O. **Expected:** `openBills` empty; `oldestUnpaidDue` null (not "", not 0, not the old date).

#### TC-46-N2: Cancelling the oldest of two open bills moves `oldestUnpaidDue` to the next due date
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Setup:** HH-O2. **Expected:** `oldestUnpaidDue` = Dec 31, 2026.

#### TC-46-N3: Raising a paid bill puts it back in `openBills`
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Setup:** HH-A2 +200. **Expected:** December in `openBills` with ₱200.00; `oldestUnpaidDue` Dec 31, 2026.

#### TC-46-N4: A partial lower keeps the bill in `openBills` with the new amount
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —

#### TC-46-N5: After every kind of correction the stored figures equal a fresh recalculation
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Plain function
- **Expected:** after lower, raise, cancel, bulk and late-bill line: `balanceCentavos`, `openBills`, `oldestUnpaidDue` = `summariseOpenBills()` on the final bills and `paidCentavos`; `oldestUnpaidDue` = `openBills[0].dueDate`.

#### TC-46-N6: No correction writes `totals/receivables` in R1
**Priority** P1 · **Type** Data integrity (decision 12) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** Lane: exclusive — asserts `totals/receivables`
- **Expected:** after single, cancel, bulk and late-bill corrections, `totals/receivables` doesn't exist (or is byte-for-byte unchanged if seeded).

#### TC-46-N7: The directory shows the corrected balance
**Priority** P2 · **Type** Integration (REQ-003) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Admin office. **Tags:** —

#### TC-46-N8: A homeowner's open statement updates after a correction without a reload
**Priority** P2 · **Type** Integration (refresh) · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner. **Tags:** cross-reference TC-09 (listener)

#### TC-46-N10: Cancelled bills stop counting in the delinquent list, next notice and booking pause
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Homeowner. **Tags:** Blocked — R2 (REQ-018, REQ-020, REQ-034)
- **Expected:** after B10, HH-O is not on the delinquent list, gets no next notice, isn't paused.

#### TC-46-N11: The statement PDF shows corrections and "Cancelled" but never the note
**Priority** P2 · **Type** Security (privacy) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** cross-reference TC-09

#### TC-46-N12: The statement's mismatch check stays quiet after corrections
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** cross-reference TC-09 mismatch cases

#### TC-46-N13: Collections, fund summary and board report show corrections as the treasurer decides
**Priority** P3 · **Type** Integration · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, Board. **Tags:** Blocked — R2 · open question (treasurer and accountant)

#### TC-46-N14: The next billing run bills at the configured rate, unaffected by corrections
**Priority** P2 · **Type** Regression · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** TZ-2
- **Expected:** January 2027 bills use `config/payment` as before; no line copied forward.

#### TC-46-N15: An approval after a correction allocates against the corrected due
**Priority** P2 · **Type** Integration (REQ-012) · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Homeowner. **Tags:** —
- **Setup:** HH-A −200; ₱1,600.00 payment approved. **Expected:** December "Paid"; balance ₱0.00.

*(N9 not used.)*

## P. Back-compat, reconciliation and ids

#### TC-46-P1: A bill without `adjustmentCount` is corrected and its count becomes 1
**Priority** P1 · **Type** Back-compat · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: old-shape data
- **Setup:** HH-LEG. **Expected:** dialog sends seen 0; saved; `adjustmentCount` 1.

#### TC-46-P2: For a bill without the counter, a request claiming seen 1 is stale
**Priority** P2 · **Type** Back-compat · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-P4: Bills made before this ships render unchanged
**Priority** P2 · **Type** Back-compat · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner, Treasurer. **Tags:** —
- **Expected:** HH-LEG's statement shows no correction line, same status and balance as before the deploy.

#### TC-46-P5: Nightly check: each bill's lines sum to its `adjustedCentavos`, and a seeded mismatch is reported
**Priority** P1 · **Type** Data integrity (R-11) · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Staging note
- **Expected:** clean after the suite's corrections; a seeded off-by-1-centavo bill is reported (negative control).

#### TC-46-P6: Nightly check: each month's dues lines sum to `monthlyTotals.adjustedCentavos`, opening lines excluded
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Staging note
- **Expected:** clean, with opening corrections present; a seeded mismatch is reported.

#### TC-46-P7: Ids follow the two shapes
**Priority** P2 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** —
- **Expected:** single: 20-character auto, never `adj_`; bulk and late: `adj_{period}_{runNo}_{householdId}`.

#### TC-46-P11: The statement and worker queries run against the deployed index definitions
**Priority** P3 · **Type** Integration · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Staging note
- **Expected:** `billAdjustments (householdId, at)`, `(runId)`, `bills (period, kind, householdId)` queries succeed without a missing-index error.

#### TC-46-P12: The new audit and event codes are accepted by the shared helpers
**Priority** P2 · **Type** Integration (CS-13) · **Layer** TBD — QE · **Writes** Yes
**Role:** none. **Tags:** cross-reference TC-06, TC-11
- **Expected:** `billing.bulkAdjusted` (type Billing, target `bill`) and both event codes accepted; the Billing filter in the Activity log shows them.

*(P3, P8, P9, P10 not used.)*

## S. Save failures

#### TC-46-S1: A dropped connection while saving shows the save error
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Staging note (request fails before reaching the server; no SDK retry behaviour assumed)
- **Expected:** "We couldn't save the correction. Nothing was changed. Try again."

#### TC-46-S2: After the save error, amount, reason and note are kept
**Priority** P1 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-S3: A failure inside the transaction leaves nothing written
**Priority** P1 · **Type** Data integrity (copy honesty: "Nothing was changed") · **Layer** TBD — QE · **Writes** No
**Role:** none. **Tags:** Staging note (fault injection after the line write)
- **Expected:** no line, note, bill, household, month total, notification or audit change.

## Q. Usability and UI (WCAG 2.2 AA, 375 px)

#### TC-46-Q1: The amount field has a visible label and the hint, linked to it
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "Correction (₱)" and "Use a minus sign to lower the bill." associated programmatically.

#### TC-46-Q2: A minus sign can be typed on a phone keypad
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: real Android and iOS devices
- **Expected:** the field opens a keyboard with "−"/"-" on both.

#### TC-46-Q3: Reasons are a labelled radio group in the stated order, usable by keyboard
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-Q4: "It will be {amount}." updates, is announced, and reserves its space
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** live region announces the result; buttons don't move while the line is empty or invalid.

#### TC-46-Q5: Field errors sit under their field and are announced
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-Q6: The note field carries "Only staff see this note."
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-Q7: A backdrop click doesn't close the dialog or lose typing
**Priority** P1 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-Q8: Escape on the dialog
**Priority** P3 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** NG-9
- **Expected (every reading):** Escape never saves and never loses typing silently.

#### TC-46-Q9: Focus enters the dialog, stays in it, and returns to the control that opened it
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-Q10: Every control is at least 44 × 44 px
**Priority** P2 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-Q11: At 375 px the dialog is one column with no horizontal scroll
**Priority** P2 · **Type** Responsive · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** DEF-001 dependency

#### TC-46-Q12: Actions sit in the period card's overflow on a phone and as row buttons from 760 px
**Priority** P2 · **Type** Responsive · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-Q13: While the bill loads, no result figure shows and the form can't be confirmed
**Priority** P3 · **Type** Usability (loading) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: slow reads

#### TC-46-Q14: Bulk progress is text, announced politely
**Priority** P3 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-Q15: Screens, notifications and log say "Correction" / "Corrected", never "adjustment"
**Priority** P2 · **Type** UI/UX (consistency) · **Layer** TBD — QE · **Writes** No
**Role:** all. **Tags:** —

#### TC-46-Q16: Signed amounts use the same sign characters everywhere
**Priority** P2 · **Type** UI/UX (consistency) · **Layer** TBD — QE · **Writes** No
**Role:** all. **Tags:** cross-reference TC-06 (minus character deferred here)
- **Expected:** "−₱200.00" and "+₱200.00" identical on confirm, statement, notifications, log, preview, done line; screen readers announce minus.

#### TC-46-Q17: "Cancelled" and other statuses are not shown by colour alone
**Priority** P3 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** —

#### TC-46-Q18: Note line and secondary text meet 4.5:1 contrast
**Priority** P3 · **Type** Usability · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, Admin office. **Tags:** —

#### TC-46-Q20: A period with no corrections shows nothing extra
**Priority** P3 · **Type** UI/UX (empty) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** —

#### TC-46-Q22: The admin office sees no disabled ghost buttons, only the read-only note
**Priority** P3 · **Type** UI/UX · **Layer** TBD — QE · **Writes** No
**Role:** Admin office. **Tags:** —

*(Q19, Q21, Q23 not used.)*

## R. Navigation

#### TC-46-R1: Treasurer reaches the dialog from Homeowners → household → Statement, with Homeowners highlighted
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-R2: After saving, the dialog closes and the treasurer stays on the statement at that period
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** —

#### TC-46-R3: "Go back" on the form closes the dialog and saves nothing
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-R4: A refresh with the dialog open saves nothing and shows the statement
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-R5: Collections → Monthly billing → Correct every bill → preview → Cancel returns to the card
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Collections highlighted throughout.

#### TC-46-R6: A refresh during a bulk run shows the current progress
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer, Board. **Tags:** —

#### TC-46-R7: The homeowner goes from the notification to Dues & Payments and back
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** —

#### TC-46-R8: The board goes from the correction notification to its destination
**Priority** P3 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Board. **Tags:** NG-7

#### TC-46-R9: A homeowner can't open a staff statement by URL
**Priority** P1 · **Type** Security / Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** `#/homeowners/{HH-M}/statement` shows the no-access page.

#### TC-46-R10: A guard can't open a staff statement or Collections by URL
**Priority** P1 · **Type** Security / Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Guard. **Tags:** —

#### TC-46-R11: The admin office can't reach Collections by URL in R1
**Priority** P2 · **Type** Security / Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Admin office. **Tags:** cross-reference TC-08 roles

#### TC-46-R12: Back from the statement shows the household list with the corrected balance
**Priority** P3 · **Type** Navigation (refresh) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** —

#### TC-46-R13: On the own-household statement no dialog is reachable by keyboard or URL
**Priority** P2 · **Type** Security / Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS on HH-T). **Tags:** —

## X. Exploratory charters

#### TC-46-X1: 30 minutes trying to break the single correction dialog
**Priority** P3 · **Type** Exploratory · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. Charter: odd input, rapid reason changes, throttled network, tab switching, an announcement arriving mid-dialog; note anything that saves twice, loses typing or shows a wrong "It will be".

#### TC-46-X2: 30 minutes around midnight and month close, in two zones
**Priority** P3 · **Type** Exploratory · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer. **Tags:** TZ-2. Charter: single and bulk corrections at Dec 31 23:59 – Jan 1 00:01 Manila with server in UTC; retries across midnight; closed months.

#### TC-46-X3: 45 minutes of bulk-run chaos at 623 households
**Priority** P3 · **Type** Exploratory · **Layer** TBD — QE · **Writes** Yes
**Role:** Treasurer, Second treasurer. Charter: kill and continue the worker, Continue from two devices, late bills and single corrections mid-run; reconcile afterwards with P5/P6.

#### TC-46-X4: 20 minutes hunting the note
**Priority** P3 · **Type** Exploratory (privacy) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner, Board, Guard. Charter: look for the note text in every screen, notification, log, PDF, network response and function log a non-staff role can reach.

---

## Cases that hinge on open decisions or later releases

| Open item | Who decides | Cases |
|---|---|---|
| REQ-024 `closeMonth` (not built; refusal while a bulk run is unfinished carried there) | Another BA / REQ-024 | G8, K17 |
| R2 readers of `oldestUnpaidDue`, `adjustedCentavos` (REQ-018, REQ-020, REQ-023, REQ-024, REQ-034, REQ-039) | Treasurer with the accountant (how corrections show) | N10, N13 |
| REQ-009 revision ("Cancelled", correction lines) and TC-09 C7 | BA, then QA | B3 (asserts REQ-046's decision 8) |
| Board: waiver resolution reference format (decision 3) | HOA board | none yet; C13 asserts only the note rule |
| Board: name a second treasurer before go-live (decision 6) | HOA board | none: F3 uses a fixture |
| NG-1 to NG-14 | BA (Sol Arch where marked) | one named part each, see below |

## Coverage summary

| Block | Scope | Cases | P1 |
|---|---|---|---|
| A | Correct one bill | 16 | 11 |
| B | Cancel | 15 | 10 |
| C | Form input | 23 | 13 |
| D | Below zero, credit | 11 | 7 |
| E | Repeats, stale, concurrency | 21 | 14 |
| F | Roles and rules | 24 | 17 |
| G | Month dating, closed months | 12 | 8 |
| H | Notifications, log | 13 | 8 |
| J | Bulk entry, preview | 22 | 10 |
| K | Bulk progress, totals, resume | 26 | 15 |
| L | Bulk repeats, stale, roles | 15 | 10 |
| M | Late bills after bulk | 11 | 4 |
| N | Household figures, other features | 14 | 4 |
| P | Back-compat, reconciliation, ids | 8 | 3 |
| S | Save failures | 3 | 3 |
| Q | Usability, responsive | 20 | 1 |
| R | Navigation | 13 | 2 |
| X | Exploratory | 4 | 0 |
| **Total** | | **271** | **140** |

Gaps in id numbering are deliberate (listed under each block; ids are never reused). **By primary type:** integration 38, boundary 35, security / role 34 (plus 4 security / navigation), negative 34, data integrity 27, happy path 24, usability 21, concurrency 14, navigation 12, UI/UX 10, stale reference 7, back-compat 3, responsive 2, regression 2, exploratory 4. All 39 Gherkin scenarios traced (39/39); every mandatory type covered; 4 cases Blocked (G8, K17 on REQ-024; N10, N13 on R2); 19 cases carry an NG tag; 24 carry TZ-2.

## Requirement gaps for the BA

Cases citing these assert only what holds under every reading.

| # | Gap | Where it bites |
|---|---|---|
| NG-1 | **Late-bill correction lines (decision 9 (a)): which `monthMade`, and is a month total raised?** The bulk run raised `monthlyTotals/{run monthMade}` once at its finish. A late line written later with the run's id: if dated the run's month, that month may be closed (L-008) and the nightly month check fails unless the total is raised; if dated the late bill's month, `billHousehold` must raise that month's total. Also: does the household get "Your {period} bill was corrected" and is `bill.adjusted` logged for it? | M8, M9, P6 |
| NG-2 | **Late bill whose completed bulk corrections would take it below ₱0.00** (e.g. a second run cancelling the period): apply each run in order and skip those that would go below zero? Listed where? | M10 |
| NG-3 | **"Cancel this bill" on a bill already at ₱0.00**: offered? The server would compute a ₱0.00 correction, which step 2 refuses for amounts. Which copy? | Table 1, B-block |
| NG-4 | **Cancelling a fully or partly paid bill:** decision 8 says "Cancelled" when "nothing was paid". Under REQ-009's paid-total model a ₱0.00 bill gets no allocation, so it would always read "Cancelled" and the payment becomes credit. Confirm the word | D11, Table 1 |
| NG-5 | **Amount input forms:** leading "+", thousands commas, "₱", surrounding spaces, U+2212 minus (some keyboards), ".5". Sol Arch's pattern refuses all but digits, point and hyphen; the copy shows "+₱200.00", inviting a typed "+" | C21 |
| NG-6 | **Note over 300 characters:** no copy of record. Input stops at 300 (like REQ-014's counter) or an error? Is there a counter? | C15 |
| NG-7 | **Board notification destination** when tapped (homeowner's is `dues`; REQ-014's board notice opens the Activity log filtered to Payments). Filtered to Billing? | H14, R8 |
| NG-8 | **Bulk preview with 0 bills to correct** (every bill would go below zero): what does the preview say, is "Correct bills" disabled? | J19 |
| NG-9 | **Escape on the correction dialog**: backdrop is specified (doesn't close), Escape isn't; NAV-06 closes modals on Escape | Q8 |
| NG-10 | **The bulk run's `note` is readable by the board**: it sits in `billAdjustmentRuns`, which the rules open to the board, while decision 4 and the scenarios refuse the board any note. Move the note out of the run record, or accept it? (Sol Arch) | K23 |
| NG-11 | **Missing copy:** no reason picked (single and cancel); a bulk start refused for a removed role (single has "You no longer have permission…") | C11, B15, L14 |
| NG-12 | **Cancel and the stale check:** step 4 applies `seenAdjustmentCount` to every call; Sol Arch's answer 4 says "a cancel can't go stale either". The dialog promises "of ₱1,800.00", so this plan asserts the stale refusal. Confirm | B6 |
| NG-13 | **Copy for an id-collision refusal** (same id, different amount, bill or caller): which message reaches the screen? | E8–E10 |
| NG-14 | **A single correction on a bill while a bulk run of its period is running**: allowed (as designed) or refused like late bills? | E20 |

**Cross-document follow-ups (not BA gaps for REQ-046):** TC-09's period-status table and C7 say "Paid" for a ₱0.00 bill and must be revised with REQ-009's pending revision; TC-08's "REQ-046 plug-in points", R3 and the "Blocked — REQ-046" tag in TC-08 / TC-09 are unblocked by this plan; TC-06 A24 / A33 can move from seeded to live entries. `COVERAGE-MAP.md` is QE's to update after triage.

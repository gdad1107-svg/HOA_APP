# TC-09: Statement of account (v1.2)

| | |
|---|---|
| Enhancement / fix | Enhancement: new feature (Dues & Payments statement for homeowners: balance summary, periods as cards on phones and a table from 760 px, payments list, "Show earlier periods", PDF built in the browser; staff "Statement" on a household). **v1.2 (R1 re-alignment, 2026-12-13):** correction lines, "Cancelled", the staff note line, the own-household refusal, correction lines on the PDF, `voidedCount` and "As of" at midnight (REQ-009 r7); see "Re-alignment (2026-12-13)" |
| Source | [REQ-009 Statement of account](../requirements/REQ-009-statement-of-account.md), **Approved** 2026-11-28, now **r7, approved 2026-12-13** ("Approve all (Recommended)"): decisions 6 to 11 (6 "Cancelled" for any ₱0.00 bill, paid or not; 7 who sees corrections and the staff note; 8 the treasurer's own household; 9 `voidedCount`, Q19; 10 "As of" moves at midnight, Q20; 11 the PDF shows correction lines, never the note). r5 answered TC-09 G-1 to G-16; r6 noted REQ-010 decision 7. **Option A** (cards on phone, table on desktop, PDF in the browser). Gap log: [GAP-ANSWERS-TC-05-11](GAP-ANSWERS-TC-05-11.md) section TC-09; R1-BLOCKED-CASES-PROPOSALS Q5, Q19, Q20, Q23 (accepted 2026-12-13) |
| Depends on / precedent | [REQ-008 Monthly billing run](../requirements/REQ-008-monthly-billing-run.md) (bills, opening balance, opening credit, due date = last day of the period, Manila), [REQ-010 Submit a QR payment](../requirements/REQ-010-submit-qr-payment.md) (payment summary, `pendingCentavos`, decision 3 (b) sale privacy), [REQ-012 Approve or reject](../requirements/REQ-012-approve-or-reject-a-payment.md) (`paidCentavos`, rejected status and reason), [REQ-014 Void](../requirements/REQ-014-void-an-approved-payment.md) (void status, balance back up), [REQ-046 Adjust or cancel a bill](../requirements/REQ-046-adjust-or-cancel-a-bill.md) (**r3.1, approved** 2026-12-13: correction lines, `billAdjustmentNotes`, "Cancelled"; its plan [TC-46](TC-46-adjust-or-cancel-a-bill-v1.md) v1.2 owns the writes and the correction controls, this plan owns how the statement renders them), [REQ-013 Official receipt](../requirements/REQ-013-official-receipt-pdf.md) decision 5 (sale rule by `submittedAt` against `linkedAt`, "unless that member submitted it"), [REQ-015 Homeowner dashboard](../requirements/REQ-015-homeowner-dashboard.md) (balance tile must equal the statement), [REQ-004](../requirements/REQ-004-invite-and-link.md) (`members.linkedAt`), [REQ-003](../requirements/REQ-003-household-directory.md) (household detail, where staff press "Statement"), [REQ-002](../requirements/REQ-002-roles-and-permissions.md) (treasurer and admin office read; board not in R1) |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (**Open**: no viewport meta, so the phone layout never applies on a real phone; the statement's 375 px cards depend on it, see TC-09-M1). No other defect exists in this area (it has no code yet) |
| App version | **Anticipated.** No application code exists; `main` holds the single-file mock-up only. Approved UX: screens 9A–9D of [req-005-011-mockup.html](../mockups/req-005-011-mockup.html). The mock-up's `ledger()` (`index.html` lines 414–425) recomputes the balance in the browser and its PDF uses jsPDF 2.5.1 from a CDN; both are replaced, not ported (L-002) |
| Source files / functions touched (anticipated) | `shared/domain/ledger.js` (oldest-bill-first allocation, period status), `shared/domain/dates.js` (Asia/Manila "today", overdue), `shared/domain/money.js`; the Dues & Payments page and its statement component (shared by the homeowner and staff views); the lazily imported PDF module (jsPDF + jspdf-autotable from npm, embedded Noto Sans subset); Firestore rules and indexes for `bills`, `payments`, `households`; the live listener on `households/{id}`; the mismatch report to error monitoring |
| Architecture | SA-001 **Final** (r3): §4.4 item 1, §4.2, §9, R-11, R-15, R-16. The REQ's Sol Arch review changes the design beyond SA-001 (one stored paid total and no per-bill paid amounts; `paymentPrivate` split). SA-001 has not yet absorbed these follow-ups, so cases that name a field, collection or function from REQ-009's Data changes are tagged **Provisional — SA-001 follow-up** |
| Environment | **Firebase Emulator Suite (Auth, Firestore, Functions, Storage) or `hoa-portal-staging` only. Never production.** Both brands (Greenfield Homes HOA, Gentri Heights HOA). Error monitoring in the emulator is a stub sink QE can read |
| Author / date | QA, 2026-11-28; QA, 2026-12-13 (v1.2, R1 re-alignment) |
| Status | **v1.2 approved by the owner, 2026-12-13 ("Approve, send gaps"), R1 re-alignment.** Ready for QE triage of the new and rewritten cases (Layer `TBD — QE`); the new BA gaps are sent to the BA and are not decided by this approval Every case blocked on REQ-046 or on Q5, Q19, Q20 is rewritten and unblocked (Layer reset to TBD for QE to re-triage); M1 and M11 become "Planned · fails until DEF-001 is fixed" (Q23); J13 retired (TC-46 owns it); 11 new cases. 189 live cases (70 P1), 0 Blocked. Gaps NG-2, NG-3, NG-7 answered; NG-1, NG-4, NG-5, NG-6 still open; two new (NG-8, NG-9). History: **v1.1 approved** by the owner, 2026-12-07 ("Approve all seven", in the S2 plans session). Ready for QE triage. New BA gaps NG-n are not decided by this approval. Drafted as v1.1 (2026-11-29; review fixes applied 2026-12-07 after QA peer review "Pass with fixes" and Sol Arch "Supports with fixes"). Aligns to REQ-009 r6: every gap G-1 to G-16 resolved to the r5 answer, 61 cases added (new block R, receipts note), 36 changed, 1 retired (H11); see the "v1.1 change log (for QE)". Cases that rest on the DPO's pending confirmation are tagged **Pending DPO**, not blocked. Seven new gaps NG-1 to NG-7 for the BA (NG-7 also needs an owner decision). History: v1 approved by the owner 2026-11-28 ("Approve, send gaps"); not yet QE-triaged, so every case is `TBD — QE`. |

**Tags used on cases**

- **Provisional — SA-001 follow-up**: asserts a field, collection, index or function named in REQ-009's Data changes (approved) that SA-001 Final does not yet describe. Re-check when Sol Arch updates SA-001.
- **Blocked — REQ-046 draft** (v1.1, **retired in v1.2**): REQ-046 r3.1 and REQ-009 r7 are approved, so no case carries this tag any more. A case that held it now says **(v1.2: unblocked, …)** and its Layer is reset to `TBD — QE`.
- **(v1.2: …)**: the case is new in v1.2, or was rewritten in the R1 re-alignment, with the source (REQ-009 r7 decision, Q-number).
- **Planned · fails until DEF-001 is fixed** (v1.2, Q23): the case runs as written and is expected to fail until DEF-001 (no viewport meta) is fixed; it is not Blocked.
- **Pending DPO — REQ-010 #3(b)** (v1 called this "Blocked — DPO"): decision 5 follows REQ-010 decision 3 (b); the DPO has still to confirm it. **Not blocking**: the case runs as written; re-check if the DPO changes the rule.
- **Pending DPO — REQ-010 #7** (v1.1): rests on REQ-010 decision 7 (approved by the owner: the household-visible payment summary keeps `refLast4`, `submittedBy` and `reason`, readable by a later member through the SDK); the DPO has still to confirm it. **Not blocking**, same handling.
- **(v1.1: G-n)**: the case was held on gap G-n in v1; its expected result now follows the r5 answer and the hold is removed.
- **Gap NG-n** (v1.1): a new gap listed at the end. QE must not automate the part of the expected result marked with it until the BA answers.
- **Sol Arch to confirm**: rests on REQ-009 r5's refresh and midnight-timer rule, which the REQ marks "*Sol Arch to confirm*". Runs as written; re-check if Sol Arch changes it.
- **Staging note**: the scenario needs special set-up (controllable clock, two sessions at once, data seeded through the Admin SDK because no R1 screen can create it, a real low-end phone).

---

## Roles and what crosses between them

| Role | In this feature |
|---|---|
| **Homeowner** (linked member of the lot) | Reads their own lot's statement, payments and balance; downloads the PDF. Read-only |
| **Second member of the same lot** (spouse, family) | Same statement and balance; sees the other member's payments as summary rows (date paid, amount, ref …last 4, status, and the rejection or void reason: v1.1, G-1) |
| **New owner after a sale** (linked after earlier payments) | Same bills and balance; payments **submitted** before their `linkedAt`, **unless they submitted them** (v1.1, G-2), show date paid, amount and status only, labelled "Made before you joined" (decision 5), with no reason and no receipt number |
| **Treasurer** (`treasurer`) | Opens any household's statement from the directory ("Statement", route `#/homeowners/{householdId}/statement`); sees every payment in full, no "Made before you joined" label (v1.1, G-14). Sees "Correct this bill" on each period (v1.1, G-13), except on a household they are linked to, where the own-household refusal shows instead (v1.2, decision 8); sees the staff note line "Note: {note} · {name}" under each correction (v1.2, decision 7); can never change a payment from here |
| **Admin office staff** (`admin`) | Opens any household's statement from the directory; every payment in full, no label (G-14); sees the staff note line and "Only the treasurer can correct bills." (v1.2, decision 7); read-only |
| **Board** (`board`) | **No access in R1** (REQ-002 open question on board access to household data; REQ-009 r7 decision 7: no statements, corrections or notes) |
| **Guard** (`guard`) | No access |
| **Homeowner of another lot** | Must be refused every read of this lot |

### Test fixtures (invented; QE maps them to `.env`)

The same fixture set is used in TC-09 to TC-12 so QE maps it once. Lots are invented; every person's name carries the `ZZ` prefix. Each case says which bills and payments to seed; the "starting state" column is the default.

| Fixture | Lot | Owner on file | Members (accounts) | Starting state |
|---|---|---|---|---|
| **HH-P** "ZZ Test Household P" | Blk 5 Lot 1 | ZZ Carlo Reyes | U-CARLO, U-CARLO-2 | Nov 2026 bill ₱1,800.00 unpaid |
| **HH-L** "ZZ Test Household L" | Blk 3 Lot 9 | ZZ Roberto Lim | U-ROBERTO | Bills Jun–Nov 2026, ₱1,800.00 each (ledger account; variants per case) |
| **HH-CR** "ZZ Test Household CR" | Blk 6 Lot 4 | ZZ Rosa Credit | U-ROSA | Credit account (variants per case) |
| **HH-A** "ZZ Test Household A" | Blk 2 Lot 7 | ZZ Ana Reyes, later ZZ Ben Torres | U-ANA (removed in the sale cases), U-BEN, U-BEN-2 | Sale fixture |
| **HH-B** "ZZ Test Household B" | Blk 4 Lot 12 | ZZ Juan Dela Cruz | U-JUAN, U-JUAN-2 | One bill, paid |
| **HH-M** "ZZ Test Household M" | Blk 1 Lot 3 | ZZ Maria Santos | U-MARIA | The "other lot" for leak cases |
| **HH-X** "ZZ Test Household X" | Blk 9 Lot 3 | ZZ Xavier Other | U-XAVIER | A payment with reference REF-X |
| **HH-F** "ZZ Test Household F" | Blk 2 Lot 10 | ZZ Carmela Cruz | S-TREAS-HO | Treasurer's own household |
| **HH-Z** "ZZ Test Household Z" | Blk 8 Lot 2 | ZZ Zero Bills | U-ZERO | No bills, no payments |
| **HH-LONG** "ZZ Test Household Long" | Blk 3 Lot 11 | ZZ Long History | U-LONG | 20 or 24 periods billed (per case) |
| **HH-D** "ZZ Test Household D" | Blk 7 Lot 1 | ZZ Dora Deactivated | U-DORA | Active; deactivated during the case |

| Account | Who | Notes |
|---|---|---|
| U-CARLO, U-CARLO-2 | zz.carlo@ / zz.carlo2@example.test | Members of HH-P |
| U-ROBERTO, U-ROSA, U-JUAN, U-JUAN-2, U-MARIA, U-XAVIER, U-ZERO, U-LONG, U-DORA | zz.…@example.test | Members of their lot only |
| U-ANA | zz.owner.a@example.test | Member of HH-A until removed |
| U-BEN | zz.newowner.a@example.test | Linked to HH-A after the sale |
| U-BEN-2 | zz.newowner.a2@example.test | Linked to HH-A after U-BEN |
| U-STRANGER | zz.stranger1@example.test | No household, no role |
| S-TREAS | ZZ Liza Santos, zz.treasurer@example.test | Treasurer, no household |
| S-TREAS-2 | ZZ Mark Tan, zz.treasurer2@example.test | Second treasurer, no household |
| S-TREAS-HO | ZZ Carmela Cruz, zz.treasurer.ho@example.test | Treasurer and member of HH-F |
| S-ADMIN | ZZ Paolo Aquino, zz.admin1@example.test | Admin office |
| S-BOARD | zz.board@example.test | Board |
| S-GUARD | zz.guard@example.test | Guard |

References: **REF-1** `4012883219554` (typed as `4012 8832 1955 4`), **REF-X** `ZZTEST990011`. "Today" in every case is built from **local Manila today** in the test; the dates below (Dec 5, 2026 and so on) show the arithmetic and are reproduced with a controllable clock (Staging note). Monthly dues ₱1,800.00 unless a case says otherwise.

### Round-trip register

Billing, payment and correction functions write; the homeowner and staff read the statement. One row per field or status value.

| # | Field / status | Written where, by whom | Read back where, by whom | Cases |
|---|---|---|---|---|
| 1 | Bill `amountCentavos`, `period`, `dueDate` | Billing worker / `billHousehold` (REQ-008), treasurer starts the run | Homeowner and staff: period card or row "Period · Due date · Billed"; PDF rows | A1, D1, H2 |
| 2 | Bill `adjustedCentavos` (sum) | `adjustBill`, the bulk worker, `billHousehold` (REQ-046 r3.1, through `applyCorrectionInTx()`), treasurer | Homeowner and staff: balance and the period's due amount count `amount + adjusted`; a due of ₱0.00 reads "Cancelled" (v1.2, decision 6); developer: a sum of correction lines differing from it is reported like a mismatch (v1.1, G-8) | C6, C7, C10, C11, C13, C14 |
| 2a | Correction line: signed amount, reason, order made (`billAdjustments`, household-visible fields) **(v1.1, G-8)** | `adjustBill`, bulk worker, `billHousehold` (REQ-046 r3.1), treasurer | Homeowner and staff: one "Corrected: {signed amount} ({reason})" line per correction under its period, in the order made; the statement PDF too (v1.2, decision 11) | C5, C8, C9, F10, H14 |
| 2b | Staff note `billAdjustmentNotes/{id}` `note`, `byName` **(v1.2, decision 7)** | Same writers (REQ-046: always written, `note: ""` when none was typed) | Treasurer and admin office: "Note: {note} · {name}" under the correction line, one `get` per line; not shown when `note` is `""`; a failed load leaves the line without a note line. **Deliberately not shown** to homeowners (never requested, J12), the board, or in the PDF for anyone (H17) | C12, F18, H17, I11, I12, J12 |
| 3 | Opening balance bill (`kind: opening`) | `commitOpeningBalances` (REQ-008), treasurer | Homeowner and staff: oldest line "Balance before {first period} · {amount} · Overdue" | C1, C2 |
| 4 | Opening credit (`kind: openingCredit`) | `commitOpeningBalances` | Homeowner and staff: oldest line "Credit before {first period} · {amount}"; pays the first bills | C3, C4 |
| 5 | `households.paidCentavos` (approved dues payments) | `decidePayment` (REQ-012), void function (REQ-014) | Homeowner and staff: each period's "Paid" and status (prefix sum in `ledger.js`); summary | A1–A8 |
| 6 | `households.balanceCentavos` | Billing, `decidePayment`, void, `adjustBill` | Homeowner and staff: summary "Balance {amount}" or "{amount} credit"; shown in place of the worked-out figure on a mismatch | B1, B5, F4 |
| 7 | `households.billedCentavos` | Billing, `adjustBill` | Developer: the mismatch report's figures. **Deliberately not shown** on screen | F4, F5 |
| 8 | `households.pendingCentavos` | `submitPayment` (REQ-010), `decidePayment` | Homeowner and staff: "{amount} awaiting approval. Your balance updates once the treasurer has checked it." | B2, B3 |
| 9 | Payment `status` `pending` / `approved` / `rejected` / `voided` (stored value `voided`, SA-001 §4.2, REQ-014 r7; the screen word is "Void") | `submitPayment`, `decidePayment`, `voidReceipt` (REQ-014) | Homeowner and staff: Payments list row status, refreshed with the totals (v1.1, G-4) | E1, E2, E3, F8 |
| 10 | Payment `refLast4` | `submitPayment` | Homeowner (submitter, other member) and staff: "ref …9554" in the list. New owner for a payment before joining: **deliberately not shown on screen**; still readable in the summary through the SDK by owner decision 7 (Pending DPO — REQ-010 #7) | E1, E5, I5, J11 |
| 11 | Payment `orNo` | `decidePayment` | Homeowner and staff: row "Approved · OR-00093" (v1.1, r5 copy). Pre-join row: **deliberately not shown** | E4, E16 |
| 12 | Rejection or void `reason` on `payments/{id}` **(v1.1, G-1)**; for a void, REQ-014 r7 names the field `voidReason` (**NG-5**) | `decidePayment` (REQ-012), `voidReceipt` (REQ-014) | Every member: "Rejected: {reason}" / "Void: {reason}"; staff in full (G-14). Pre-join rows: **deliberately not shown** | E2, E3, E16, E17, I5, R2 |
| 13 | `members.linkedAt` | `redeemInvite` (REQ-004) | The screen, compared with `submittedAt`, decides "Made before you joined" | E5–E9, E13 |
| 13a | Payment `submittedBy` **(v1.1, G-2)** | `submitPayment` | The screen: a viewer's own payment is never "before you joined". Not displayed as a name (a uid names nobody, decision 7) | E10, E13 |
| 13b | Payment date paid (typed by the payer) **(v1.1, G-10)** | `submitPayment` (REQ-010 form) | Homeowner and staff: the row's date; the list is still ordered by `submittedAt` | E1, E8, E18 |
| 14 | `config/payment.monthlyDuesCentavos` and the latest bill's amount **(v1.1, r5 TC-07 G-3)** | `saveDuesSettings` (REQ-007), treasurer; billing (REQ-008) | Homeowner: sub-heading shows the latest bill's rate, plus "{new rate} from {next period}" when the saved rate differs; with no bills, the saved rate | K6, K7, K8 |
| 15 | Mismatch report (household id, both figures) | The statement screen, to error monitoring, only if the difference survives a second refresh (v1.1, G-5) | Developer: error monitoring. **Deliberately not shown** to the homeowner beyond the stored balance | F4, F5, F6, F11 |
| 16 | Payment `kind` (`dues`, later `amenityFee`) | `submitPayment` (REQ-010; REQ-031 later) | Only `dues` reduces the balance; only `dues` is listed under Payments (v1.1, G-9). Amenity fees are read back wherever REQ-031 decides (R3), deliberately not here | B6, E19 |
| 17 | Lot label and HOA name | REQ-003 (`households`), brand config | Homeowner: sub-heading; staff: heading "Blk 3 Lot 9"; PDF header and file name. Never in the staff route (opaque id, G-15) | H1, I1, I8 |
| 18 | `households/{id}.voidedCount` (integer; missing means 0) **(v1.2, decision 9, Q19; replaces "lot has at least one voided payment")** | `voidReceipt` (REQ-014), in the void transaction | Homeowner and staff: receipts note "Receipts show how a payment was applied on the day it was issued." above Payments when `voidedCount` > 0, live through the household listener | R1–R7 |
| 19 | "As of {date}" line **(v1.2, decision 10, Q20)** | Nobody (the screen's Manila today) | Homeowner and staff: the line moves to the new date at 12:00 AM Manila on an open page; the PDF uses the date at download | D13, H15 |

No read-back cell is empty.

### Period status: enumeration

Status is worked out when read, never stored (C4). "Due" below means today (Manila) is on or before the due date; "past due" means today is at least the day after.

| Paid against this period's due amount ↓ / Today → | On or before the due date | Day after the due date or later |
|---|---|---|
| Nothing paid | **Unpaid** (A3, D1) | **Overdue** (A1, D2) |
| Some paid | **Partly paid** · "₱x left" (A2) | **Overdue · ₱x left** (A4) |
| Fully paid | **Paid** (A1) | **Paid** (A5) |
| Due amount is ₱0.00 (bill cancelled or corrected to ₱0.00, REQ-046), nothing paid | **Cancelled** (C7) | **Cancelled** (C7) |
| Due amount is ₱0.00, and payments had covered it (v1.2) | **Cancelled**; the paid money shows as credit in the summary (C11) | **Cancelled** (C11) |
| Corrected, something still due (v1.2, decision 7) | **{status} · {amount} left**, e.g. "Unpaid · ₱1,600.00 left" (C6) | "Overdue · ₱600.00 left" (C13) |
| Opening balance line (due = "as of" date, already past) | n/a | **Overdue** or **Paid** (C1, C2); **Cancelled** if corrected to ₱0.00 (C14) |
| Opening credit line | n/a | No status; never overdue, never counted (A14) |

Statuses are also recomputed at 12:00 AM Manila on a page left open, with no reads (v1.1, G-5: D7, D9, D10). **(v1.2)** "Cancelled" comes before every other status in the rule (REQ-009 r7): a ₱0.00 due is never "Paid", "Unpaid" or "Overdue", whatever was paid or whatever the date.

### Summary wording: enumeration (v1.1, G-6)

"Periods" counts months only; the opening balance line is "an earlier balance".

| Overdue months ↓ / Opening balance line → | Not overdue (paid, or none) | Overdue |
|---|---|---|
| 0 | "Nothing overdue" (A3, B7) | "Earlier balance overdue" (A12) |
| 1 | "1 period overdue" (A10, D2) | "1 period overdue and an earlier balance" (A13) |
| 2 or more | "{n} periods overdue" (A1) | "{n} periods overdue and an earlier balance" (A11) |
| Balance below zero | "{amount} credit" (B5, B8; G-7) | n/a |

**(v1.2)** An opening balance line that reads "Cancelled" counts as "not overdue" in this table (C14).

### Payment status: effect on the statement

| Payment status ↓ | Lowers the balance? | Row (submitted on or after the viewer joined, or by the viewer, or viewed by staff) | Row (pre-join, member view) | Pending note | Receipts note | Cases |
|---|---|---|---|---|---|---|
| pending (dues) | No | "{date paid} · {amount} · ref …{last 4} · Pending approval" | "… · Pending approval · Made before you joined" | Counted in "{amount} awaiting approval" | No | B2, E1 |
| approved (dues) | Yes, oldest bill first | "… · Approved · {OR no.}" | "… · Approved · Made before you joined", no OR | No | No | A1, E4, E5 |
| rejected | No | "… · Rejected: {reason}" (every member, G-1) | "… · Rejected · Made before you joined", no reason | No | **No** (R3) | B4, E3, E17 |
| `voided` (screen word "Void") | No (no longer) | "… · Void: {reason}" (reason field: NG-5) | "… · Void · Made before you joined", no reason, no OR | No | **Yes**, once `voidedCount` > 0 (v1.2, decision 9) | B4, E2, E16, R2 |
| approved, `kind` not `dues` (seeded) | **No** | **Not listed** (G-9) | Not listed | No | n/a | B6, E19 |

### Row kinds on the statement (v1.1)

| Row kind | Copy | Cases |
|---|---|---|
| Billed period | Period · Due date · Billed · Paid · Status | A-block |
| Opening balance line | "Balance before {first period} · {amount} · Overdue/Paid"; counts as one line in "last 12" (G-11) | C1, C2, G6–G8 |
| Opening credit line | "Credit before {first period} · {amount}"; counts as one line (G-11) | C3, C4, G9 |
| Correction line, under its period (also under the opening line, and on the PDF: v1.2) | "Corrected: {signed amount} ({reason})", one per correction, in order made | C5, C7, C9, C14, H14 |
| Staff note line, under a correction line (v1.2, treasurer and admin office only) | "Note: {note} · {name}"; none when `note` is `""` or fails to load | I11, C12, I12 |
| Correction control (v1.2) | Treasurer: "Correct this bill"; own household: "You can't correct your own household's bill. Another treasurer must do it."; admin office: "Only the treasurer can correct bills." | I4, I10, I13 |
| Payment row | See the payment status table | E-block |
| Receipts note | Above Payments, only once the lot has a void | R-block |
| Payments empty | "No payments yet. Payments you submit appear here." | E12 |

---

## Test plan

### 1. Smoke

The standing smoke pass checks the mock-up's homeowner and admin screens load (`SMK-owner-*`, `SMK-admin-*`). This change adds role-visible areas it doesn't cover. **Smoke additions for QE:**

1. A linked homeowner opens **Dues & Payments** and sees the "Statement of account" card with a balance summary (no page error, no "₱0.00" placeholder while loading).
2. A treasurer and an admin office account open a household from the directory and press **"Statement"**, and the statement headed with the lot opens.
3. **"Download PDF"** produces a file for a fixture household with at least one bill.

**v1.1:** smoke unchanged. r5 adds no screen or role-visible area; the Payments list, receipts note and correction lines sit inside the page smoke item 1 already opens.

**v1.2:** smoke unchanged. r7's states ("Cancelled", the staff note line, the own-household refusal) sit inside the pages smoke items 1 and 2 already open.

### 2. Acceptance

Every Gherkin scenario in REQ-009 maps to at least one case:

| REQ-009 scenario | Cases |
|---|---|
| Payments apply to the oldest period first | A1, A6 |
| A partly paid period | A2 |
| A payment waiting for approval does not lower the balance | B2, B3 |
| Rejected and void payments are not counted | B4, E2, E3 |
| Paying more than is billed leaves credit (decision 2) | B5, A7 |
| The opening balance is the first line | C1, C2 |
| A period becomes overdue at midnight, Manila time | D1, D2, D3 |
| `@r7-changed` A corrected bill shows its correction (adds "Unpaid · ₱1,600.00 left") | C5, C6 |
| An amenity fee does not pay dues | B6 |
| Credit from before the portal pays the first bills | C3, C4 |
| A new owner sees earlier payments without their details | E5, E6 |
| The balance updates while the page is open | F1, F2 |
| Nothing billed yet | K1 |
| Readable on a phone | M1, M2, M3 |
| Older periods load on request | G1, G3, G4 |
| Download the statement | H1, H2, H3, H4, H5 |
| The PDF can't be made | H8 |
| `@r7-changed` Staff open a household's statement (admin office sees "Only the treasurer can correct bills."; treasurer sees "Correct this bill", G-13) | I1, I2, I3, I4, I9, I10 |
| A homeowner cannot see another lot's statement (`@r5-changed`: staff route) | J1, J2, J3, L6 |
| The statement fails to load | K3, K4 |
| The stored balance and the worked-out balance disagree | F4, F5 |
| `@r5-new` Every member sees a rejection's reason (G-1) | E3 |
| `@r5-new` One's own payments are never "before you joined" (G-2) | E10, E13 |
| `@r5-new` The payments list in pages, and empty (G-3) | E11, E12, E14, E15 |
| `@r5-new` The page catches up when the household's totals change (G-4, G-5) | F1, F2, F3, F6, F8, F9, F10, F11 |
| `@r5-new @r7-changed` A page left open across midnight (G-5, Q20: "As of" moves; a PDF after midnight shows "As of Jan 1, 2027") | D7, D9, D10, D13, H15 |
| `@r5-new` Outline: the summary's overdue wording (G-6), four rows | A10, A11, A12, A3 (nothing overdue); A13 for the singular-with-earlier copy |
| `@r5-new` Credit reads the same as before (G-7) | B5, S1 |
| `@r5-new` Two corrections on one bill are both listed (G-8) | C9, C8 |
| `@r5-new` Only dues payments are listed (G-9) | E19 |
| `@r5-new` A payment row shows the date paid (G-10) | E1, E18 |
| `@r5-new` The opening line counts as one line (G-11) | G7, G6, G8 |
| `@r5-new` The PDF lists periods, not payments (G-12) | H13, H5 |
| `@r5-new` Staff see a sold lot's earlier payments in full (G-14) | I5, I7 |
| `@r5-new @r7-changed` The receipts note appears only once a lot has a void (S3 BA, Q19: void count 0) | R1, R2, E16 |
| Copy of record, r5: sub-heading with a changing rate (TC-07 G-3) | K7, K8 |
| r5 data rules: routes (G-15) | J1, L6, L8, L9, I8 |
| `@r7-new` The PDF shows correction lines, never the note (decision 11) | H14, H17 |
| `@r7-new` A cancelled bill reads "Cancelled", never "Paid" (decision 6) | C7, N6 |
| `@r7-new` A cancelled bill that had been paid also reads "Cancelled" (decision 6, REQ-046 NG-4) | C11 |
| `@r7-new` A cancelled opening balance (decision 6) | C14 |
| `@r7-new` A corrected overdue period still shows what is left (decision 7) | C13 |
| `@r7-new` Staff see the note under each correction; homeowners never do (decision 7) | I11, C8, J12, F18 |
| `@r7-new` No note line when no note was typed (decision 7, REQ-046 NG-17) | C12 |
| `@r7-new` The treasurer can't correct their own household's bill (decision 8) | I13 (NG-8 on wording) |
| `@r7-new` The board doesn't see household statements (decision 7) | J6 (cross-reference TC-46-F26 for the corrections and notes rules) |
| `@r7-new` A void far down the payments list still shows the receipts note (Q19) | R4 |
| `@r7-new` The receipts note appears live when a payment is voided (Q19) | R5 |
| `@r7-new` A lot whose void count is missing reads as no voids (Q19) | R7 |
| r7 data rules: staff note read (one `get` per line; failed load) | F18, I12 |

**v1.2:** every REQ-009 r7 scenario (12 new, 4 changed) traces to a case; none is Blocked.

### 3. Regression

What else could break, and why:

- **`shared/domain/ledger.js` is shared** with `decidePayment` (REQ-012), the void function (REQ-014), the billing worker's totals (REQ-008), the dashboard (REQ-015) and, in R2, the delinquent list (REQ-018). Any change to allocation or status here changes their figures. Re-run every ledger unit suite and TC-12's allocation and receipt-lines cases.
- **Household totals** (`billedCentavos`, `paidCentavos`, `balanceCentavos`, `pendingCentavos`) are written by four REQs and read here. The dashboard's balance tile (REQ-015) must equal this statement (TC-09-S1).
- **Payment rows are one shared component** (REQ-015 Sol Arch: "one shared payment-row component"), used by this page, the dashboard's recent payments and the receipt link (REQ-013). The "Made before you joined" rule must hold on all three.
- **Directory household detail (TC-03)** gains the "Statement" button; the household detail layout and the Back path must still work.
- **Linking (TC-04)**: `linkedAt` now drives what a member sees. TC-04's block L (privacy after a sale) was blocked on decision 5; it is answered by option (b) and its cases are re-expressed here as block E. TC-04's removal cases (K) should be re-run with payments present.
- **Roles (TC-02)**: the rules matrix gains `bills`, `payments`, `households` totals reads; re-run TC-02 block B for these collections and the stale-token case.
- **Dates**: `dates.js` is shared with REQ-004 invite expiry (TC-04 block E) and REQ-010's 90-day limit. Re-run their midnight cases.
- **Open defect DEF-001**: the phone layout depends on it; M1 fails until it is fixed.
- **v1.1 (r5) additions to the lens:**
  - **Rejection and void `reason` moved to `payments/{id}`** (REQ-010 r8, G-1). Every reader of the reason changes: TC-10 (submit screen list), TC-12 (reject), TC-14 (void), TC-11 (bell text, N4). Re-run their reason cases; a stale reader of `paymentPrivate.reason` would show nothing to the submitter too.
  - **Payments query adds `kind == 'dues'`** and a new index (`householdId, kind, submittedAt desc`): a missing index fails the whole list. Re-run E11, E14 and REQ-015's recent-payments list (shared payment-row component), which must apply the same G-2 and G-10 rules.
  - **Refresh on every totals snapshot** re-reads bills, corrections and the first page of payments: the cost per approval grows (Sol Arch R-11 cost estimate), and a race can cause a false mismatch report (F6, F11). The midnight timer reuses `dates.js` (REQ-004 expiry, REQ-010 90-day limit).
  - **`billAdjustments`** is REQ-046's collection (plan TC-46); its household-visible fields are read here (C5, C9). **v1.2:** the staff statement also reads `billAdjustmentNotes` (one get per line, F18); REQ-046's rules for both are tested in TC-46 (F16, F17, F26), not repeated here.
  - **Receipts note** (TC-14 G-5): **v1.2** reads `households/{id}.voidedCount` (decision 9), which `voidReceipt` now raises in the void transaction: re-run TC-14's void cases with a check on `voidedCount`; TC-13 receipts must not change.
- **v1.2 (r7) additions to the lens:**
  - **"Cancelled" is a new status in `ledger.js`**, ahead of every other: the dashboard (REQ-015 "A cancelled overdue bill clears the alert"), REQ-012's allocation and the PDF all read the same rule. Re-run the ledger unit suite, TC-15's overdue alert and TC-12's allocation cases.
  - **Three writers of corrections** (`adjustBill`, bulk worker, `billHousehold` through `applyCorrectionInTx()`, TC-46 P15): a late bill can now carry a correction line on its first render. C5–C14 cover what the statement shows whatever wrote it.
  - **Staff-only branch on a shared component:** the note line and the own-household refusal appear only on the staff route; a regression that renders them on the homeowner route is a privacy leak (C8, J12, I13).
  - **The midnight timer** now moves "As of" too (D13); re-run D7, D9–D12 and H15 in both zones.
  - **Read budget** (SA-001 §7, R-11, review): F13–F15 pin reads per open and per refresh; a regression that re-reads on every household field change shows up there first.

**Existing specs and screens QE should re-run:** `tests/specs/ui/smoke.spec.js` (SMK-owner-dues or its successor, SMK-admin-homeowners), `tests/specs/ui/navigation.spec.js` NAV-03 (one `aria-current`), NAV-05 (important announcement pop-up must not block the statement), NAV-07 / NAV-08 (375 px, DEF-001); TC-02 block B and D (household isolation); TC-03 household detail; TC-04 blocks K and M. v1.1 adds: the reason cases of TC-10, TC-12 and TC-14; TC-11's payment notification text.

**Not affected:** sign-in methods (TC-01), invitation codes and email (TC-04 blocks B–I), guard screens, amenity and vehicle screens. The statement is read-only and writes nothing.

### Known failure patterns, checked

| Pattern | Applies? | Cases |
|---|---|---|
| Copy promises what the code doesn't do | Yes: "Your balance updates once the treasurer has checked it", "This statement is not an official receipt", "As of {date}" | F1, H3, D6 |
| A value written for one role, never shown back | Yes: correction reason, rejection reason, `orNo`, monthly dues sub-heading | Register rows 2, 11, 12, 14 |
| Status-gated rule checked for one transition only | Yes: every period status and every payment status | Enumeration tables; A-block, B4, B6 |
| Same concept, different word on another screen | Yes: "Partly paid" vs mock-up "Partial"; "awaiting approval" on dashboard and here; "Balance" vs "Amount due"; v1.1: rejection reason text vs the bell, "Void" vs REQ-014. Credit wording differs from the tile and receipt **by decision** (G-7), so S1 compares amounts, not words | N1, N2, N4, N5, S1 |
| Dates computed in UTC where the user means local | Yes: overdue at Manila midnight, "As of" date, PDF file name; v1.1: the listed date cases run in Asia/Manila and in UTC (D-block note) | D1–D13, H1, H6, H15 |
| A derived figure doesn't refresh after a related write | Yes: live balance after approval, void, correction, billing run; v1.1: cards, payment rows and the receipts note refresh with the totals; statuses at midnight | F1–F3, F6, F8–F10, R5, D7 |
| Zero and "not set" look the same | Yes: no bills vs ₱0.00 paid up; ₱0.00 vs credit; loading must not show ₱0.00; v1.1: no payments yet vs payments not loaded; no void ever vs a void on a later page | K1, K2, B7, K5, E12, R1, R4 |
| A write silently refused by security rules | Yes: no client writes; cross-household reads | J4, J1 |
| Double-tap / two devices create duplicates | Only the PDF button (no writes) | H7 |
| Stale reference | Yes: payment approved, voided or bill corrected while the page is open; v1.1: with the older lists expanded; member removed while the page is open | F1, F2, F3, F16, F17, K10 |
| Backdrop click loses work or leaves stale state | No modal holds input on this page. Not applicable | — |
| A modal appearing mid-flow blocks the next action | Yes: important announcement pop-up (REQ-017) over Dues & Payments | L7 |
| Assumed SDK/network behaviour baked into a case | Yes: offline behaviour of the live listener; PDF on low-end phones; v1.1: listener failure asserts outcomes (no figures, no retry loop), not SDK internals | K4, K9, H9 (assumptions marked) |
| Data leaking across households or roles | Yes, the core risk: other lots, board, guard, previous owner's details, PDF contents; v1.1: reasons and receipt numbers on pre-join rows, the treasurer's correction note, another lot's corrections (TC-46 F17 since v1.2); v1.2: the note in a staff-downloaded PDF | J-block, E-block, E16, E17, H5, H13, H17, C8, J12 |

### Scenario list by mandatory type

- **Negative**: another lot's statement by address and by query; board, guard, stranger, signed-out reads; client writes to bills, payments, totals; rejected, void and amenity payments not counted; PDF build failure; load failure. J1–J8, B4, B6, H8, K3.
- **Boundary**: 11:59 PM vs 12:00 AM Manila on the due date; 00:00–07:59 Manila (UTC still the previous day); year end; February; exactly ₱0.00, ₱0.01 left, ₱0.01 credit; exactly 12 vs 13 periods; 20 and 24 periods; `submittedAt` equal to `linkedAt`; 759 vs 760 px. D1–D5, A8, B7, B8, G1–G3, E7, M4.
- **Usability**: balance first, status words not colour alone, tabular right-aligned amounts, skeletons not ₱0.00, error that says what to do, PDF button full-width, 375 px with no sideways scroll, screen reader order, tap targets. M-block, K5.
- **Navigation**: homeowner menu to Dues & Payments and back; staff directory to household to Statement and back; deep link and reload; board and guard by URL; notification "statement ready" lands here; treasurer-who-is-homeowner switch. L-block.
- **v1.1 additions.** Negative: pre-join rows never carry a reason or receipt number (E16, E17); a re-linked member's exception covers only her own payments (E13); amenity fees not listed (E19); rejected-only lot shows no receipts note (R3); treasurer has no payment control (I9); member can't read the correction note or another lot's corrections (J12, J13); homeowner on the staff route for their own lot refused (L6). Boundary: 10 / 11 / 14 / 25 payments (E11, E14); 11 or 12 periods plus an opening line (G6, G8); opening line plus 20 periods (G7); the four summary wordings (A10–A13); a void only on an older page (R4); midnight with a page open (D7, D10). Usability: "Show older payments" keyboard and focus (M10), long reasons at 375 px (M11), "Loading…" in flight (E15). Navigation: `#/dues` and `#/homeowners/{householdId}/statement` deep links and reload (L8, L9), opaque id (I8).
- **v1.2 (r7) additions.** Negative: note never on the homeowner page or any PDF (C8, J12, H17); admin office has no correction control (I10); own household refused (I13); a note that fails to load (I12); a rejection alone raises no void note (R3). Boundary: ₱0.00 due with and without payments (C7, C11); cancelled opening balance (C14); "Overdue · ₱600.00 left" (C13); `note: ""` (C12); `voidedCount` 0, missing, and a void on page 2 (R1, R7, R4); "As of" at midnight (D13). Usability: "Cancelled" as a word with colour second (M5); one word everywhere (N6). Navigation: unchanged (no new route).
- **Review-round additions.** Negative: listener failure and removal while open (K9, K10), non-totals household edit (F15), failed next page (E20), no `paymentPrivate` read (J14), no `overdueCount` read (S4). Boundary: two midnights, resume after sleep, PDF after midnight, "As of" at midnight (D11–D13, H15); read budget (F13, F14); expanded lists during a refresh (F16, F17). Usability: screen-reader order of correction lines and the receipts note (M12). Navigation: unchanged.

---

## Layer legend (QE)

QE filled in each case's **Layer** at triage on 2026-12-07, against this v1.1 plan (REQ-009 r6). Apart from the `Gap NG-7` tag on R3 (QE triage, finding 2), nothing else in a case was changed. The legend, the reasons, the Unit list for Dev, the locator contract, the spec list, the automation order and the findings are in **QE triage** at the end. Rows, with each case's status (Planned, Blocked, NG-n part held or Provisional), are in [COVERAGE-MAP.md](COVERAGE-MAP.md).

**v1.2 (QA):** cases rewritten or added in the R1 re-alignment have **Layer `TBD — QE`** for QE to re-triage (C5–C14, D13, F10, F18, H14, H17, I4, I10–I13, J12, N6, R1, R3, R4, R5, R7). Every other case keeps the Layer QE gave it. The QE triage section below is QE's and was not edited; its counts describe v1.1.

---

## A. Ledger: allocation and period status

#### TC-09-A1: Approved payments pay the oldest periods first
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** Staging note: controllable clock
- **Setup:** HH-L billed ₱1,800.00 for each period June–November 2026 (due the last day of each month); ₱5,400.00 of approved dues payments; today Dec 5, 2026 Manila.
- **Action:** U-ROBERTO opens Dues & Payments.
- **Expected:** June, July and August 2026 read "Paid"; September, October and November 2026 read "Overdue"; the summary reads "Balance ₱5,400.00 · 3 periods overdue".
- **Don't assert:** colours, card order beyond newest first.

#### TC-09-A2: A period not yet due with some paid reads "Partly paid" with what is left
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** Staging note: controllable clock
- **Setup:** HH-L billed every period up to December 2026 (due Dec 31, 2026); approved payments cover everything before December plus ₱1,200.00; today Dec 5, 2026.
- **Expected:** December 2026 reads "Partly paid" with "₱600.00 left".
- **Don't assert:** layout of the "left" amount.

#### TC-09-A3: A period not yet due with nothing paid reads "Unpaid"
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Staging note: controllable clock
- **Setup:** HH-P has only a December 2026 bill, nothing paid; today Dec 5, 2026.
- **Expected:** December 2026 reads "Unpaid"; summary "Balance ₱1,800.00 · Nothing overdue".
- **Don't assert:** —

#### TC-09-A4: An overdue period that is partly paid reads "Overdue · ₱600.00 left"
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** Staging note: controllable clock
- **Setup:** HH-L billed June–November; approved ₱6,600.00 (three periods plus ₱1,200.00); today Dec 5, 2026.
- **Expected:** September 2026 reads "Overdue · ₱600.00 left"; October and November read "Overdue"; the summary counts 3 periods overdue.
- **Don't assert:** —

#### TC-09-A5: A fully paid period stays "Paid" after its due date
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** HH-B's November 2026 bill fully paid; today after Nov 30, 2026.
- **Expected:** November 2026 reads "Paid", never "Overdue".
- **Don't assert:** —

#### TC-09-A6: No later period ever shows paid while an earlier one is not
**Priority** P1 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** none (ledger rule). **Tags:** —
- **Setup:** A table of seeded accounts: 1–60 bills with mixed amounts (including corrected amounts and an opening line), paid totals from ₱0.00 to more than billed, in centavos.
- **Action:** Work out every period's paid amount and status.
- **Expected:** For every account, paid amounts are non-increasing from oldest to newest except where a bill's due amount differs; no period has any paid amount while an older period still has an amount left; the sum of per-period paid equals the smaller of the paid pool and the total due.
- **Don't assert:** specific figures beyond the invariant.

#### TC-09-A7: Credit left after paying everything is applied to a bill created later
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ROSA); Treasurer runs billing (S-TREAS). **Tags:** Staging note: controllable clock
- **Setup:** HH-CR billed ₱1,800.00 in total; ₱3,000.00 approved (summary "₱1,200.00 credit").
- **Action:** Bill January 2027 at ₱1,800.00 (REQ-008); U-ROSA reopens Dues & Payments.
- **Expected:** January 2027 reads "Partly paid" with "₱600.00 left"; the summary reads "Balance ₱600.00".
- **Don't assert:** the "Nothing overdue" part (depends on the clock chosen).

#### TC-09-A8: One centavo left keeps a period from reading "Paid"
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** none (ledger rule). **Tags:** —
- **Setup:** One ₱1,800.00 bill; paid pool ₱1,799.99; then ₱1,800.00; then ₱1,800.01.
- **Expected:** ₱1,799.99 → "Partly paid" (or "Overdue · ₱0.01 left" after the due date) with "₱0.01 left"; ₱1,800.00 → "Paid", balance ₱0.00; ₱1,800.01 → "Paid" and "₱0.01 credit". Amounts are exact; no rounding to whole pesos.
- **Don't assert:** —

#### TC-09-A9: Amounts with centavos add up exactly across many periods
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** none (ledger rule). **Tags:** —
- **Setup:** 36 bills of ₱1,833.33 and a paid pool of ₱20,000.00.
- **Expected:** Balance equals 36 × 183,333 centavos − 2,000,000 centavos exactly; every displayed amount has two decimals; no floating-point residue (for example "₱0.00" never shows as "-₱0.00").
- **Don't assert:** —

#### TC-09-A10: One overdue month reads "1 period overdue" (singular)
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** (v1.1: G-6) · Staging note: controllable clock
- **Setup:** HH-L, no opening balance; November 2026 unpaid, every earlier period paid, December 2026 billed and not yet due; today Dec 5, 2026.
- **Expected:** The summary reads "Balance ₱3,600.00 · 1 period overdue"; never "1 periods overdue".
- **Don't assert:** —

#### TC-09-A11: Two overdue months and an overdue opening balance read "2 periods overdue and an earlier balance"
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** (v1.1: r5, G-6) · Staging note: controllable clock
- **Setup:** HH-L with an unpaid opening balance of ₱9,000.00 and October and November 2026 unpaid (₱1,800.00 each); nothing paid; today Dec 5, 2026.
- **Expected:** "Balance ₱12,600.00 · 2 periods overdue and an earlier balance". The opening line is not counted among the periods ("3 periods" never appears).
- **Don't assert:** —

#### TC-09-A12: Only the opening balance overdue reads "Earlier balance overdue"
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** (v1.1: r5, G-6) · Staging note: controllable clock
- **Setup:** HH-L with an unpaid ₱9,000.00 opening balance and only December 2026 billed (not yet due); today Dec 5, 2026. Payments ₱1,800.00 approved (they pay the opening line first, so ₱7,200.00 of it is left).
- **Expected:** The summary reads "Balance ₱9,000.00 · Earlier balance overdue"; not "Nothing overdue" and not "0 periods overdue".
- **Don't assert:** —

#### TC-09-A13: One overdue month and an overdue opening balance use the singular
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** (v1.1: r5, G-6; copy "{n} period(s) overdue and an earlier balance") · Staging note: controllable clock
- **Setup:** HH-L with an unpaid opening balance and only November 2026 overdue.
- **Expected:** "… · 1 period overdue and an earlier balance".
- **Don't assert:** the balance figure.

#### TC-09-A14: An opening credit line is never counted as overdue
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROSA). **Tags:** (v1.1: r5, G-6) · Staging note: controllable clock
- **Setup:** HH-CR with a ₱1,200.00 opening credit and December 2026 billed ₱1,800.00 (not yet due); today Dec 5, 2026.
- **Expected:** The summary reads "Balance ₱600.00 · Nothing overdue"; no "earlier balance" wording appears.
- **Don't assert:** —

## B. Balance, pending, rejected, void, credit, amenity fees

#### TC-09-B1: The balance equals everything billed minus approved dues payments minus opening credit
**Priority** P1 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** none (ledger rule). **Tags:** —
- **Setup:** Accounts combining bills, corrections (adjusted), an opening balance, an opening credit and approved payments.
- **Expected:** Balance = Σ(amount + adjusted) of bills − approved dues payments − opening credit, in centavos, for every account.
- **Don't assert:** —

#### TC-09-B2: A pending payment does not lower the balance
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** HH-P balance ₱3,600.00; one pending ₱3,600.00 dues payment.
- **Expected:** The balance still reads ₱3,600.00; no period changes status because of the pending payment.
- **Don't assert:** —

#### TC-09-B3: A pending amount shows the "awaiting approval" note
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** As B2.
- **Expected:** The statement shows "₱3,600.00 awaiting approval. Your balance updates once the treasurer has checked it."; with two pending payments (₱1,800.00 and ₱500.00) the note reads "₱2,300.00 awaiting approval…"; with none pending, no note.
- **Don't assert:** the note's position.

#### TC-09-B4: Rejected and void payments don't change the balance
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** HH-P balance ₱1,800.00; one ₱1,800.00 payment rejected; another ₱1,800.00 payment approved then voided (seeded or through REQ-012 and REQ-014).
- **Expected:** Balance ₱1,800.00.
- **Don't assert:** the Payments rows (E2 and E3 own them; v1.1 review: each behaviour tested once).

#### TC-09-B5: Paying more than billed shows credit, not a negative balance
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROSA). **Tags:** —
- **Setup:** HH-CR billed ₱1,800.00 in total, ₱3,000.00 approved.
- **Expected (v1.1: G-7):** The statement summary reads "₱1,200.00 credit" (REQ-009's approved wording); it never shows "−₱1,200.00" or "Balance −₱1,200.00".
- **Don't assert:** the dashboard tile's or the receipt's credit wording (they keep their own approved copy, G-7; TC-12, TC-13, TC-15).

#### TC-09-B6: An approved amenity fee payment does not reduce dues
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** Staging note: `kind: amenityFee` payment seeded by the Admin SDK (no R1 screen can create it) · (v1.1: G-9)
- **Setup:** HH-L owes ₱1,800.00 for November 2026; one approved ₱500.00 payment with `kind: amenityFee` and `paidCentavos` unchanged.
- **Expected:** November 2026 still reads "Overdue" with ₱1,800.00 left; balance ₱1,800.00.
- **Don't assert:** the list (it is not listed: E19, a separate behaviour).

#### TC-09-B7: Exactly paid up reads "Balance ₱0.00 · Nothing overdue", not credit
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** HH-B billed ₱1,800.00, ₱1,800.00 approved.
- **Expected:** "Balance ₱0.00 · Nothing overdue"; no "credit" wording; no "awaiting approval" note.
- **Don't assert:** —

#### TC-09-B8: One centavo of credit reads "₱0.01 credit"
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** none (summary wording). **Tags:** —
- **Setup:** Billed ₱1,800.00, approved ₱1,800.01.
- **Expected:** "₱0.01 credit".
- **Don't assert:** —

#### TC-09-B9: A payment the treasurer rejected after it was pending removes the awaiting note
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-CARLO); Treasurer (S-TREAS). **Tags:** (v1.1: G-4) · Staging note: two sessions at once
- **Setup:** HH-P balance ₱1,800.00, ₱1,800.00 pending; U-CARLO has the page open.
- **Action:** S-TREAS rejects the payment (REQ-012) with "Amount does not match the screenshot".
- **Expected:** Without a reload, the awaiting note disappears, the balance still reads ₱1,800.00, and the payment's row changes from "Pending approval" to "Rejected: Amount does not match the screenshot" (the totals change re-reads the first page of payments).
- **Don't assert:** how fast (seconds).

## C. Opening balance, opening credit and corrections

#### TC-09-C1: The opening balance is the oldest line and reads overdue
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** —
- **Setup:** HH-L has an opening balance of ₱9,000.00 and periods from December 2026, nothing paid.
- **Expected:** The oldest line reads "Balance before December 2026 · ₱9,000.00 · Overdue".
- **Don't assert:** the due date shown on the opening line.

#### TC-09-C2: Payments pay off the opening balance before the first billed period
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** —
- **Setup:** As C1, with ₱10,000.00 approved.
- **Expected:** The opening line reads "Paid"; December 2026 reads "Partly paid" (or "Overdue · …") with "₱800.00 left".
- **Don't assert:** —

#### TC-09-C3: Credit from before the portal is the oldest line
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROSA). **Tags:** —
- **Setup:** HH-CR opening credit ₱1,200.00; December 2026 billed ₱1,800.00; no payments.
- **Expected:** The oldest line reads "Credit before December 2026 · ₱1,200.00".
- **Don't assert:** —

#### TC-09-C4: Opening credit pays the first bill like a payment
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROSA). **Tags:** —
- **Setup:** As C3.
- **Expected:** December 2026 reads "Partly paid" with "₱600.00 left"; the balance reads ₱600.00; the opening credit line is not counted as a billed period.
- **Don't assert:** —

#### TC-09-C5: A corrected bill shows the original amount and the correction
**Priority** P1 · **Type** Happy path · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: G-8) · (v1.2: unblocked, REQ-046 r3.1 approved, Q5; Layer reset from Unit)
- **Setup:** HH-P's December 2026 bill ₱1,800.00 with one correction (`billAdjustments`) of −₱200.00, reason "Wrong rate" (seeded or via REQ-046).
- **Expected:** December 2026 shows billed ₱1,800.00 (the original amount, unchanged) and, under it, one line "Corrected: −₱200.00 (Wrong rate)" (r5 corrected the approved scenario to include the reason).
- **Don't assert:** the line's styling.

#### TC-09-C6: A corrected period with nothing paid reads "Unpaid · ₱1,600.00 left", and the balance counts ₱1,600.00
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Today passed in; run in Asia/Manila and UTC (v1.2 review, PB-10) · (v1.2: unblocked, Q5; rewritten for REQ-009 r7 `@r7-changed` "A corrected bill shows its correction", decision 7)
- **Setup:** As C5, December 2026 due Dec 31, 2026, nothing paid; today Dec 5, 2026.
- **Expected:** December 2026 reads "Unpaid · ₱1,600.00 left"; the balance counts ₱1,600.00 for December 2026.
- **Don't assert:** the overdue form (C13).

#### TC-09-C7: A bill cancelled with nothing paid reads "Cancelled", never "Paid", and is still listed
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Today passed in; run in Asia/Manila and UTC (v1.2 review, PB-10) · Control: drop the "₱0.00 → Cancelled" branch → "Paid", must fail · (v1.2: unblocked, Q5; **changed from "Paid" to "Cancelled"**, REQ-009 r7 decision 6, `@r7-new` "A cancelled bill reads 'Cancelled', never 'Paid'"; P2 → P1)
- **Setup:** HH-P's December 2026 bill ₱1,800.00 cancelled, a correction of −₱1,800.00 ("Billed in error"); nothing paid.
- **Today:** Jan 1, 2027 00:00 Asia/Manila (Dec 31, 2026 16:00 UTC), the first instant December 2026 is past due.
- **Expected:** December 2026 is still listed, shows "Corrected: −₱1,800.00 (Billed in error)" and reads "Cancelled"; it never reads "Paid", and it is not counted as overdue; the balance counts ₱0.00 for it.
- **Don't assert:** the status colour (M5).

#### TC-09-C8: The treasurer's correction note is never shown to the homeowner
**Priority** P1 · **Type** Security (privacy) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.2: unblocked, Q5; REQ-009 r7 decision 7, `@r7-new` "Staff see the note …; homeowners never do"; owns TC-46's retired F18)
- **Setup:** A correction with reason "Waived by the board" and note "ZZ Board resolution 2026-07".
- **Expected:** The homeowner's statement on screen shows "Corrected: … (Waived by the board)" with no "Note:" line; the note text appears nowhere on the page.
- **Don't assert:** the PDF (H17) or the reads (J12); each is tested once there (v1.1 review).

#### TC-09-C9: Two corrections on one bill are listed one line each, in the order made
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: G-8) · (v1.2: unblocked, Q5)
- **Setup:** December 2026 (₱1,800.00) corrected by −₱200.00 ("Wrong rate"), then by +₱200.00 ("Other"); `adjustedCentavos` = 0.
- **Expected:** The December 2026 card lists "Corrected: −₱200.00 (Wrong rate)" and then "Corrected: +₱200.00 (Other)", in that order; the positive line carries an explicit "+"; the period's due amount is ₱1,800.00; neither line shows the treasurer's note.
- **Don't assert:** layout beyond order. (v1 was P3; raised to P2 now that the rule is defined and it is an approved scenario.)

#### TC-09-C10: Correction lines that don't add up to the bill's adjusted total are reported like a mismatch
**Priority** P2 · **Type** Data integrity · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO); Developer (error monitoring sink). **Tags:** (v1.1: r5, G-8) · (v1.2: unblocked, Q5) · Provisional — SA-001 follow-up · Staging note: data seeded inconsistent by the Admin SDK
- **Setup:** December 2026 has two `billAdjustments` lines of −₱200.00 and −₱100.00 while the bill's `adjustedCentavos` is −20000.
- **Expected:** The period's due amount follows `adjustedCentavos` (₱1,600.00), as the ledger rule says; a report reaches error monitoring with the household id and both figures as numbers, and no name, lot label, reason or note text.
- **Don't assert:** the report's event name; whether the two lines still show.

#### TC-09-C11: A bill paid in full and then cancelled reads "Cancelled", and the payment shows as credit
**Priority** P1 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Plain function (ledger status) · (v1.2: new, REQ-009 r7 decision 6, `@r7-new` "A cancelled bill that had been paid also reads 'Cancelled'"; TC-46-D12 keeps one end-to-end check)
- **Setup:** HH-P has only the December 2026 bill (₱1,800.00), fully paid by an approved ₱1,800.00 payment, then cancelled (−₱1,800.00, "Billed in error").
- **Expected:** December 2026 reads "Cancelled", not "Paid"; the summary reads "₱1,800.00 credit".
- **Don't assert:** the payment row (E-block).

#### TC-09-C12: A correction saved with no note shows no "Note:" line on the staff statement
**Priority** P2 · **Type** Boundary (empty) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** (v1.2: new, REQ-009 r7 decision 7, `@r7-new` "No note line when no note was typed"; REQ-046 NG-17 writes `note: ""`)
- **Setup:** HH-P's December 2026 corrected by −₱200.00 ("Wrong rate"); its `billAdjustmentNotes` document has `note: ""`, `byName` "ZZ Carmela Cruz".
- **Expected:** the correction line shows with no "Note:" line under it (not "Note:  · ZZ Carmela Cruz").
- **Don't assert:** the homeowner view (C8).

#### TC-09-C13: A corrected overdue period partly paid reads "Overdue · ₱600.00 left"
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** Plain function · Today passed in; run in Asia/Manila and UTC (v1.2 review, PB-10) · (v1.2: new, REQ-009 r7 decision 7, `@r7-new` "A corrected overdue period still shows what is left")
- **Setup:** HH-L with only November 2026 billed ₱1,800.00, due Nov 30, 2026, corrected by −₱200.00 ("Wrong rate"); approved payments ₱1,000.00; today Dec 5, 2026.
- **Expected:** November 2026 reads "Overdue · ₱600.00 left".
- **Don't assert:** the summary wording (A-block).

#### TC-09-C14: A cancelled opening balance reads "Cancelled", and the summary counts no earlier balance overdue
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** Plain function · Control: summary counts the opening line by kind rather than by status → "… and an earlier balance", must fail · (v1.2: new, REQ-009 r7 decision 6, `@r7-new` "A cancelled opening balance")
- **Setup:** HH-L with "Balance before December 2026" of ₱9,000.00 cancelled (−₱9,000.00, "Billed in error") and no billed period overdue.
- **Expected:** the opening line shows "Corrected: −₱9,000.00 (Billed in error)" and reads "Cancelled"; the summary reads "Nothing overdue", never "Earlier balance overdue".
- **Don't assert:** the opening line's position (C1).

## D. Dates and overdue (Asia/Manila)

**Block note (v1.1, owner's standing practice on dates):** D1–D3, D6, D7, D10, H1 and H6 (and, since the v1.2 review, PB-10: C6, C7, C13, F10) each run twice: with the test process and browser in **Asia/Manila**, and in **UTC**. Expected results do not change between the two. The date rules take "today" as a value passed in; the controllable clock is for browser cases only. No case depends on the real current date.

#### TC-09-D1: At 11:59 PM Manila on the due date the period reads "Unpaid"
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Staging note: controllable clock
- **Setup:** HH-P December 2026 bill due Dec 31, 2026, unpaid.
- **Action:** Open the statement at Dec 31, 2026 23:59:59 Manila.
- **Expected:** December 2026 reads "Unpaid"; summary "Nothing overdue".
- **Don't assert:** —

#### TC-09-D2: At 12:00 AM Manila the next day the period reads "Overdue"
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Staging note: controllable clock
- **Setup:** As D1.
- **Action:** Open the statement at Jan 1, 2027 00:00:00 Manila.
- **Expected:** December 2026 reads "Overdue"; summary "Balance ₱1,800.00 · 1 period overdue" (v1.1: G-6).
- **Don't assert:** —

#### TC-09-D3: Between midnight and 8 AM Manila (still the previous day in UTC) the period is overdue
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Staging note: controllable clock
- **Setup:** As D1.
- **Action:** Open the statement at Jan 1, 2027 07:59 Manila (Dec 31, 2026 23:59 UTC).
- **Expected:** "Overdue". The UTC date is not used.
- **Don't assert:** —

#### TC-09-D4: A device set to another time zone sees the same status
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Staging note: browser time zone set to America/Los_Angeles
- **Setup:** As D1; Manila time Jan 1, 2027 06:00 (Dec 31 afternoon in Los Angeles).
- **Expected:** "Overdue"; due dates still print "Dec 31, 2026".
- **Don't assert:** —

#### TC-09-D5: February's due date is the last day of February, including a leap year
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-LONG). **Tags:** —
- **Setup:** Bills for February 2027 and February 2028 (seeded by the billing worker's due-date rule).
- **Expected:** Due dates read "Feb 28, 2027" and "Feb 29, 2028"; overdue starts Mar 1 in both years.
- **Don't assert:** —

#### TC-09-D6: "As of" shows the Manila date the statement was read
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Staging note: controllable clock
- **Setup:** Open the statement at Dec 6, 2026 00:30 Manila (Dec 5 UTC).
- **Expected:** "As of Dec 6, 2026".
- **Don't assert:** —

#### TC-09-D7: A page left open across the due-date midnight flips to "Overdue" without a reload
**Priority** P2 · **Type** Boundary · **Layer** UI · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: G-5) · Sol Arch to confirm · Staging note: controllable clock that can be advanced while the page is open
- **Setup:** HH-P December 2026 unpaid, due Dec 31, 2026. Open the statement at Dec 31, 2026 23:58 Manila; December reads "Unpaid", summary "Nothing overdue".
- **Action:** Let the clock pass Jan 1, 2027 00:00:00 Manila; do not reload.
- **Expected:** December 2026 reads "Overdue" and the summary count goes up by 1 ("1 period overdue").
- **Don't assert:** the exact second of the flip; the "As of" line (D13 owns it, v1.2). (v1 was P3; raised to P2 now that it is an approved scenario.)

#### TC-09-D8: The period label and due date use the glossary formats
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Expected:** Periods read "November 2026"; due dates "Nov 30, 2026"; never "2026-11" or "11/30/2026".
- **Don't assert:** —

#### TC-09-D9: The midnight recompute makes no Firestore reads
**Priority** P3 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: r5, G-5) · Sol Arch to confirm · Provisional — SA-001 follow-up · Staging note: as D7
- **Setup:** As D7.
- **Expected:** Across the midnight flip, no read of `bills`, `payments`, `billAdjustments` or `households` is made because of the timer (statuses are recomputed from what is already loaded).
- **Don't assert:** reads caused by an unrelated totals snapshot.

#### TC-09-D10: The midnight recompute leaves a fully paid period "Paid"
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** (v1.1: r5, G-5) · Staging note: as D7
- **Setup:** HH-B November 2026 fully paid; page opened Nov 30, 2026 23:58 Manila.
- **Action:** Pass Dec 1, 2026 00:00 Manila without a reload.
- **Expected:** November 2026 still reads "Paid"; the summary still reads "Balance ₱0.00 · Nothing overdue".
- **Don't assert:** —

#### TC-09-D11: The midnight timer re-arms: a page open across two midnights flips both times
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: Sol Arch review, G-5) · Sol Arch to confirm · Staging note: controllable clock advanced while the page is open
- **Setup:** HH-P December 2026 due Dec 31, 2026, unpaid. Open the page Dec 30, 2026 23:58 Manila.
- **Action:** Advance past Dec 31, 2026 00:00 (the first midnight: nothing is due yet) and then past Jan 1, 2027 00:00 (the second), without a reload.
- **Expected:** After the first midnight December still reads "Unpaid"; after the second it reads "Overdue" and the summary "1 period overdue", proving the timer re-armed after firing once.
- **Don't assert:** —

#### TC-09-D12: A phone that slept, or a background tab, past midnight recomputes on resume
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: Sol Arch review, G-5) · Sol Arch to confirm · Staging note: page hidden (`visibilitychange`) or device asleep while the clock passes midnight; one run on a real phone
- **Setup:** As D7 (December 2026 unpaid; page opened Dec 31, 2026 23:58 Manila).
- **Action:** Hide the tab or lock the phone; resume at Jan 1, 2027 00:10 Manila without a reload.
- **Expected:** On resume, December 2026 reads "Overdue" and the summary "1 period overdue", even if the timer did not fire while hidden.
- **Don't assert:** whether the recompute happens before or on the first paint after resume.

#### TC-09-D13: The midnight timer moves the on-screen "As of" date
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: Sol Arch review) · Staging note: as D7 · (v1.2: unblocked, NG-3 answered by REQ-009 r7 decision 10 (Q20), `@r7-changed` "A page left open across midnight"; P3 → P2)
- **Setup:** As D7: page opened at 11:58 PM on Dec 31, 2026 Manila, reading "As of Dec 31, 2026".
- **Expected:** after 12:00 AM on Jan 1, 2027 passes, without a reload, the screen reads "As of Jan 1, 2027", at the same moment as the recomputed statuses; no read is made for it.
- **Don't assert:** the PDF (H15).

## E. Payments list and privacy after a sale

#### TC-09-E1: A pending payment row shows the date paid, amount, last four of the reference and status
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: G-10)
- **Setup:** U-CARLO paid ₱1,800.00 on Nov 30, 2026 (date paid typed on the form) and submitted it with REF-1 on Dec 3, 2026; pending.
- **Expected:** "Nov 30, 2026 · ₱1,800.00 · ref …9554 · Pending approval" (the date paid, not the submission date); the full reference number is not shown in the row.
- **Don't assert:** —

#### TC-09-E2: A void payment is listed as "Void: {reason}"
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO-2, the member who did not submit). **Tags:** (v1.1: r5 copy, S3 BA; reason on the payment summary, G-1) · Gap NG-5 (which field holds the void reason; the on-screen text is asserted)
- **Setup:** U-CARLO's approved ₱1,800.00 HH-P payment voided (REQ-014) with reason "Duplicate of OR-00090".
- **Expected:** Its row reads "{date paid} · ₱1,800.00 · ref …9554 · Void: Duplicate of OR-00090", and it is still listed.
- **Don't assert:** the receipt number of the voided payment on the row (the copy shows the reason only).

#### TC-09-E3: A rejected payment is listed with its reason
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO-2, the member who did not submit, linked before the payment). **Tags:** (v1.1: G-1)
- **Setup:** U-CARLO paid ₱1,800.00 on Dec 3, 2026 with REF-1; S-TREAS rejected it with "Amount does not match the screenshot".
- **Expected:** U-CARLO-2 sees the row "Dec 3, 2026 · ₱1,800.00 · ref …9554 · Rejected: Amount does not match the screenshot" (the reason is read from the household-visible `payments/{id}.reason`).
- **Don't assert:** —

#### TC-09-E4: An approved payment row shows its receipt number
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** U-CARLO's payment approved as a fixture receipt number (for example OR-00093).
- **Expected (v1.1: r5 copy):** The row reads "… · Approved · OR-00093" (status, then the receipt number).
- **Don't assert:** the receipt link (REQ-013, TC-13).

#### TC-09-E5: A payment submitted before the viewer joined shows date, amount and status only
**Priority** P1 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** New owner (U-BEN). **Tags:** Pending DPO — REQ-010 #3(b) (v1.1: was "Blocked — DPO"; not blocking)
- **Setup:** U-ANA submitted ₱1,800.00 with REF-1 on Dec 3, 2026, approved; U-ANA removed; U-BEN linked to HH-A on Jan 10, 2027.
- **Expected:** The row reads "Dec 3, 2026 · ₱1,800.00 · Approved · Made before you joined" (Dec 3 is also the date paid in this fixture); no reference number (not even "…9554"), no screenshot, no payer name, no receipt number or link.
- **Don't assert:** —

#### TC-09-E6: Payments from before the sale still count in the new owner's balance
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** New owner (U-BEN). **Tags:** —
- **Setup:** As E5, with HH-A billed ₱3,600.00 in total.
- **Expected:** U-BEN's balance reads ₱1,800.00 (U-ANA's payment counted); the periods it paid read "Paid".
- **Don't assert:** —

#### TC-09-E7: A payment submitted at the exact moment of linking is not "before you joined"
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** New owner (U-BEN). **Tags:** Staging note: timestamps seeded by the Admin SDK
- **Setup:** Three HH-A payments with `submittedAt` 1 ms before, equal to, and 1 ms after U-BEN's `linkedAt`.
- **Expected:** Only the payment 1 ms before is labelled "Made before you joined"; the equal one shows full summary details (REQ-013: visible when `linkedAt` is on or before `submittedAt`).
- **Don't assert:** —

#### TC-09-E8: The rule uses when the payment was submitted, not the date paid typed in
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** New owner (U-BEN). **Tags:** —
- **Setup:** U-BEN linked Jan 10, 2027; U-BEN-2 linked Feb 1, 2027. U-BEN-2 submits a payment on Feb 5, 2027 with "Date paid" Jan 1, 2027 (before U-BEN's link). U-BEN views it. (v1.1: the submitter is U-BEN-2, so the own-payment exception of G-2 cannot be what keeps the label off.)
- **Expected:** It is **not** labelled "Made before you joined"; its ref …last 4 shows; the row's date is the typed date paid (v1.1: G-10), which is earlier than U-BEN's link, yet the label rule uses `submittedAt`.
- **Don't assert:** —

#### TC-09-E9: A member linked after the owner also sees the owner's earlier payments as "before you joined"
**Priority** P2 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** Second member (U-BEN-2). **Tags:** Pending DPO — REQ-010 #3(b) (v1.1: was "Blocked — DPO"; not blocking)
- **Setup:** U-BEN submitted a payment on Jan 15, 2027; U-BEN-2 linked on Feb 1, 2027.
- **Expected:** U-BEN-2 sees U-BEN's payment labelled "Made before you joined" with no reference (REQ-013 decision 5 consequence); U-BEN sees it in full.
- **Don't assert:** —

#### TC-09-E10: A member who submitted a payment before re-joining still sees its details
**Priority** P2 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ANA, removed then linked again). **Tags:** (v1.1: G-2) · Staging note: removal and re-link seeded or done through REQ-004
- **Setup:** U-ANA submitted ₱1,800.00 with REF-1 for HH-A on Dec 3, 2026 (approved); she was removed, and linked again on Jan 10, 2027 (later `linkedAt`).
- **Expected:** Her Dec 3 payment shows "… · ref …9554 · Approved · {OR no.}" in full; it is **not** labelled "Made before you joined" (`submittedBy` is the viewer).
- **Don't assert:** — (v1 was P3; raised to P2 now that it is an approved scenario.)

#### TC-09-E11: The payments list shows the 10 newest, then "Show older payments" shows the rest
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** (v1.1: G-3)
- **Setup:** HH-L with 14 dues payments.
- **Action:** Open Dues & Payments; press "Show older payments".
- **Expected:** Under "Payments" the 10 newest (by submission) show with "Show older payments" below; after pressing it, the other 4 show below the first 10 and the button goes away; the balance is the same before and after.
- **Don't assert:** scroll position.

#### TC-09-E12: No payments yet shows the empty copy
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: G-3)
- **Setup:** HH-P has bills but no payments.
- **Expected:** The periods and balance show; "Payments" reads "No payments yet. Payments you submit appear here."; no error, no spinner, no "Show older payments".
- **Don't assert:** — (v1 was P3; raised to P2: the copy of record is now defined and it is an approved scenario.)

#### TC-09-E13: A re-linked member's exception covers only her own payments
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ANA, re-linked Jan 10, 2027). **Tags:** (v1.1: r5, G-2) · Pending DPO — REQ-010 #3(b)
- **Setup:** As E10, plus a payment U-BEN submitted on Jan 5, 2027 (after U-ANA's removal, before her re-link).
- **Expected:** U-BEN's payment reads "… · {status} · Made before you joined" for U-ANA, with no reference ending; her own Dec 3 payment stays in full (E10).
- **Don't assert:** —

#### TC-09-E14: Payment paging boundaries: exactly 10, 11 and 25
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-LONG). **Tags:** (v1.1: r5, G-3)
- **Setup:** HH-LONG with 10, then 11, then 25 dues payments (separate runs).
- **Expected:** 10 → all 10 show, no "Show older payments". 11 → 10 plus the button; one press shows 1 more and the button goes. 25 → 10; first press shows 10 more and the button stays; second press shows the last 5 and the button goes. No payment appears twice or is skipped.
- **Don't assert:** —

#### TC-09-E15: "Show older payments" reads "Loading…" in flight and a double press adds each payment once
**Priority** P3 · **Type** Concurrency · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-LONG). **Tags:** (v1.1: r5, G-3) · Staging note: slow network
- **Setup:** HH-LONG with 25 dues payments.
- **Action:** Press "Show older payments" twice quickly.
- **Expected:** The button reads "Loading…" while the next page loads and does not start a second load; exactly 20 distinct rows show afterwards, with no duplicates.
- **Don't assert:** load time. A failed load is E20.

#### TC-09-E16: A pre-join void row reads "Void · Made before you joined" with no reason or receipt number
**Priority** P1 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** New owner (U-BEN). **Tags:** (v1.1: r5, S3 BA) · Pending DPO — REQ-010 #3(b) · Pending DPO — REQ-010 #7 · Gap NG-5 (void reason field name)
- **Setup:** U-ANA's approved HH-A payment (OR-00090 in the fixture) was voided with "Duplicate of OR-00090" before U-BEN linked.
- **Expected:** U-BEN's row reads "{date paid} · ₱1,800.00 · Void · Made before you joined"; the reason text, the receipt number and the reference ending appear nowhere in the row.
- **Don't assert:** that the reason is absent from the SDK summary (it is present by decision 7; J11).

#### TC-09-E17: A pre-join rejected row hides the rejection reason
**Priority** P1 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** New owner (U-BEN). **Tags:** (v1.1: r5, G-1 data rule) · Pending DPO — REQ-010 #3(b)
- **Setup:** U-ANA's HH-A payment rejected with "Amount does not match the screenshot" before U-BEN linked.
- **Expected:** U-BEN's row reads "{date paid} · ₱1,800.00 · Rejected · Made before you joined"; the reason text and reference ending do not show.
- **Don't assert:** the separator between "Rejected" and the label beyond the copy of record.

#### TC-09-E18: The list is ordered by submission while each row shows the date paid
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: r5, G-10)
- **Setup:** Payment 1 submitted Dec 1, 2026 with date paid Nov 29, 2026; payment 2 submitted Dec 3, 2026 with date paid Nov 20, 2026.
- **Expected:** Payment 2 (submitted later) is listed first, showing "Nov 20, 2026 …"; payment 1 second, showing "Nov 29, 2026 …".
- **Don't assert:** —

#### TC-09-E19: An amenity fee payment is not listed under the dues Payments
**Priority** P2 · **Type** Negative · **Layer** API (staging) · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** (v1.1: r5, G-9) · Staging note: `kind: amenityFee` payment seeded by the Admin SDK · Provisional — SA-001 follow-up (index `householdId, kind, submittedAt desc`)
- **Setup:** As B6 (one approved ₱500.00 `amenityFee` payment), plus two dues payments.
- **Expected:** "Payments" lists the two dues payments only; the ₱500.00 fee appears nowhere on the statement; paging counts dues payments only (with 10 dues payments and the fee, no "Show older payments").
- **Don't assert:** where REQ-031 lists the fee (R3).

#### TC-09-E20: A failed "Show older payments" load is caught, keeps the rows shown and lets the homeowner retry
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** (v1.1 review: NG-4 narrowed) · Gap NG-4 (the message's copy only) · Staging note: the next-page query forced to fail; error-monitoring sink readable
- **Setup:** HH-L with 14 dues payments; the first 10 shown.
- **Action:** Press "Show older payments" while the next-page read fails; then restore it and press again.
- **Expected:** The error is caught (no unhandled promise rejection in the console); the 10 rows already shown stay; the button leaves "Loading…" and works again; the second press shows the other 4. One error report reaches error monitoring with no name, lot label, email or reference number.
- **Don't assert:** the message's wording (NG-4).

## F. Live balance and the mismatch report

#### TC-09-F1: An approval made while the page is open updates the summary without a reload
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-CARLO); Treasurer (S-TREAS). **Tags:** Staging note: two sessions at once
- **Setup:** HH-P balance ₱3,600.00, ₱3,600.00 pending; U-CARLO has Dues & Payments open.
- **Action:** S-TREAS approves the payment.
- **Expected:** Without a reload, the summary changes to "Balance ₱0.00 · Nothing overdue" and the awaiting note disappears.
- **Don't assert:** how fast (seconds); the payment row (F8, v1.1: G-4).

#### TC-09-F2: A void made while the page is open raises the balance without a reload
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-CARLO); Treasurer (S-TREAS). **Tags:** Staging note: two sessions · Gap NG-5 (void reason field name)
- **Setup:** HH-P balance ₱0.00 after an approved ₱1,800.00 payment; page open.
- **Action:** S-TREAS voids it (REQ-014).
- **Expected (v1.1: G-5):** Without a reload, the summary reads "Balance ₱1,800.00", the period the payment had paid no longer reads "Paid", and the payment's row reads "Void: {reason}".
- **Don't assert:** how fast; the receipts note (R5).

#### TC-09-F3: The period cards agree with the live summary after an approval
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ROBERTO); Treasurer (S-TREAS). **Tags:** (v1.1: G-5) · Sol Arch to confirm · Staging note: two sessions
- **Setup:** HH-L with three overdue periods; page open; a pending ₱1,800.00 payment.
- **Action:** S-TREAS approves it.
- **Expected:** Without a reload, the oldest overdue period reads "Paid" and the summary "2 periods overdue". Once the refresh has rendered, the summary and the cards agree; after a reload they still agree.
- **Don't assert:** the brief moment while the refresh is reading (the page renders after the re-read).

#### TC-09-F4: When stored and worked-out balances differ, the stored balance is shown
**Priority** P1 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** Staging note: totals seeded inconsistent by the Admin SDK · Provisional — SA-001 follow-up
- **Setup:** HH-L's stored `balanceCentavos` is ₱5,400.00 while its bills and paid total work out to ₱3,600.00.
- **Expected:** The summary shows ₱5,400.00.
- **Don't assert:** the period cards' figures (they are worked out from the bills).

#### TC-09-F5: The mismatch report carries the household id and both figures, and nothing else
**Priority** P1 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** Developer (error monitoring sink). **Tags:** Staging note: as F4 · Provisional — SA-001 follow-up
- **Setup:** As F4.
- **Expected:** Exactly one report per page open with the household id, 540000 and 360000 as numbers; no name, lot label, email, uid of the viewer, or reference number.
- **Don't assert:** the report's event name.

#### TC-09-F6: A bill created while the page is open does not raise a false mismatch
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-CARLO); Treasurer (S-TREAS) runs billing. **Tags:** (v1.1: G-5) · Sol Arch to confirm · Staging note: two sessions; error-monitoring sink readable
- **Setup:** U-CARLO has the statement open with consistent totals.
- **Action:** S-TREAS bills the next period; the live listener receives the higher `billedCentavos` / `balanceCentavos`.
- **Expected:** The page re-reads the bills and renders; no mismatch report is sent for HH-P.
- **Don't assert:** the new period card (F9, a separate behaviour).

#### TC-09-F7: Agreeing figures send no report
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** Every fixture household with consistent totals.
- **Expected:** No mismatch report after opening each statement.
- **Lane:** exclusive — asserts the error-monitoring sink holds no mismatch reports.
- **Don't assert:** —

#### TC-09-F8: The payment row reads "Approved · OR-…" at the same time the summary changes
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-CARLO); Treasurer (S-TREAS). **Tags:** (v1.1: r5, G-4) · Staging note: two sessions at once
- **Setup:** As F1 (HH-P, ₱3,600.00 pending, page open, row "Pending approval").
- **Action:** S-TREAS approves it.
- **Expected:** Without a reload, the row changes to "… · Approved · {OR no.}" in the same render as the summary's "Balance ₱0.00 · Nothing overdue"; at no point does the summary read ₱0.00 while the row still reads "Pending approval" after the refresh has rendered.
- **Don't assert:** the receipt number's value (allocated by REQ-012).

#### TC-09-F9: A period billed while the page is open appears without a reload
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-CARLO); Treasurer (S-TREAS) runs billing. **Tags:** (v1.1: r5, G-5) · Sol Arch to confirm · Staging note: two sessions; controllable clock
- **Setup:** HH-P with only November 2026 billed; page open.
- **Action:** S-TREAS bills December 2026 at ₱1,800.00 (REQ-008).
- **Expected:** Without a reload, a December 2026 card appears as the newest period ("Unpaid") and the summary balance rises by ₱1,800.00.
- **Don't assert:** how fast.

#### TC-09-F10: A correction made while the page is open shows its line without a reload
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-CARLO); Treasurer (S-TREAS). **Tags:** (v1.1: r5, G-5, G-8) · Sol Arch to confirm · Staging note: two sessions · Today passed in; run in Asia/Manila and UTC (v1.2 review, PB-10) (browser and runner zones) · (v1.2: unblocked, Q5; the r7 status form)
- **Setup:** HH-P December 2026 ₱1,800.00 unpaid, due Dec 31, 2026; today Dec 5, 2026; page open.
- **Action:** S-TREAS corrects it by −₱200.00 ("Wrong rate").
- **Expected:** Without a reload, "Corrected: −₱200.00 (Wrong rate)" appears under December 2026, the period reads "Unpaid · ₱1,600.00 left", and the balance drops by ₱200.00.
- **Don't assert:** how fast.

#### TC-09-F18: The staff statement makes one note read per correction line; the homeowner's makes none
**Priority** P2 · **Type** Integration (read budget) · **Layer** TBD — QE · **Writes** No
**Role:** Admin office (S-ADMIN); Homeowner (U-CARLO). **Tags:** Staging note: count reads in the emulator · (v1.2: new, REQ-009 r7 data rule "one `get` per correction line on the staff statement")
- **Setup:** HH-P with three correction lines across two periods.
- **Expected:** opening HH-P's staff statement makes exactly three `billAdjustmentNotes` gets, one per line id, and no list/query on that collection; the homeowner's open makes zero.
- **Don't assert:** read order; other reads (F13 owns the rest of the budget).

#### TC-09-F11: A totals change landing while the page is re-reading does not send a mismatch report
**Priority** P2 · **Type** Concurrency · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-CARLO); Treasurer (S-TREAS). **Tags:** (v1.1: r5, G-5) · Sol Arch to confirm · Staging note: two sessions; a write to the household timed to land between the snapshot and the end of the bill re-read (for example a slowed bills read)
- **Setup:** HH-P consistent; page open; one pending payment.
- **Action:** S-TREAS approves the pending payment and, while the page's refresh is still reading, bills the next period.
- **Expected:** The page settles on figures that match the newest totals; no mismatch report is sent (a difference is reported only if a second refresh started by no newer snapshot gives the same difference).
- **Don't assert:** how many refreshes run.

#### TC-09-F12: The household totals listener is the only live listener on the page
**Priority** P3 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: r5, G-4/G-5) · Provisional — SA-001 follow-up
- **Expected:** With Dues & Payments open, exactly one live listener is active (on `households/{HH-P id}`); bills, corrections and payments are fetched as one-time reads.
- **Don't assert:** SDK internals beyond listener count.

#### TC-09-F13: The first open reads every bill, every correction, 10 payments and the totals once each
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** (v1.1: Sol Arch review, SA-001 §7 read budget, R-11) · Provisional — SA-001 follow-up · Staging note: emulator read counts
- **Setup:** HH-L with 20 bills, 2 corrections (REQ-046 seeded) and 14 dues payments.
- **Expected:** Opening Dues & Payments reads 20 `bills`, 2 `billAdjustments`, 10 `payments` and 1 `households` document, each document once; no read of the other 4 payments until "Show older payments"; no extra read for void detection (v1.2: `voidedCount` comes on the household document, decision 9) and no `billAdjustmentNotes` read (homeowner page, J12).
- **Don't assert:** the staff page's note reads (F18).

#### TC-09-F14: One totals change triggers exactly one refresh
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ROBERTO); Treasurer (S-TREAS). **Tags:** (v1.1: Sol Arch review, SA-001 §7) · Sol Arch to confirm · Staging note: two sessions; emulator read counts
- **Setup:** As F13, page open and settled.
- **Action:** S-TREAS approves one pending payment (one write to the totals).
- **Expected:** Exactly one refresh runs: the bills, corrections and first page of payments are each re-read once (no second round unless a mismatch needs confirming, F11).
- **Don't assert:** timing.

#### TC-09-F15: A change to a household field outside the totals causes no full re-read and no mismatch report
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ROBERTO); Admin office (S-ADMIN). **Tags:** (v1.1: Sol Arch review, SA-001 §7, R-11) · Sol Arch to confirm · Staging note: emulator read counts; error-monitoring sink readable
- **Setup:** As F13, page open and settled.
- **Action:** S-ADMIN edits HH-L's display name (REQ-003); separately, `memberCount` changes (a member linked through REQ-004).
- **Expected:** The listener fires, but no bills, corrections or payments are re-read and no mismatch report is sent; the figures on screen are unchanged.
- **Don't assert:** whether the sub-heading's lot label re-renders.

#### TC-09-F16: A refresh with the payments list expanded leaves no duplicate, skipped or stale row
**Priority** P2 · **Type** Concurrency (stale reference) · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ROBERTO); second member; Treasurer (S-TREAS). **Tags:** (v1.1: both reviews) · Gap NG-6 (whether the list stays expanded) · Sol Arch to confirm · Staging note: two or three sessions
- **Setup:** HH-L with 20 dues payments; U-ROBERTO has pressed "Show older payments" so 20 rows show.
- **Action:** Run separately: (a) another member of HH-L submits a payment; (b) S-TREAS approves a pending payment on the first page; (c) S-TREAS voids a payment that is on the second page.
- **Expected:** After each refresh, no payment shows twice, none is skipped, and no row shows a status older than the stored one (in (c) the voided row reads "Void: {reason}" if shown, never "Approved").
- **Don't assert:** whether the list is still expanded or collapses to the first 10 (NG-6).

#### TC-09-F17: A refresh with earlier periods expanded leaves no duplicate, skipped or stale period
**Priority** P2 · **Type** Concurrency (stale reference) · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-LONG); Treasurer (S-TREAS). **Tags:** (v1.1: both reviews) · Gap NG-6 (whether the periods stay expanded) · Sol Arch to confirm · Staging note: two sessions
- **Setup:** HH-LONG with 20 periods; "Show earlier periods (8)" pressed, so 20 show.
- **Action:** S-TREAS approves a payment that pays the oldest unpaid period (hidden-by-default part).
- **Expected:** Each of the 20 periods appears once, with the new status ("Paid") on the oldest one; the summary matches.
- **Don't assert:** whether the earlier periods stay expanded (NG-6).

## G. Older periods on request

#### TC-09-G1: Exactly 12 periods show without "Show earlier periods"
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-LONG). **Tags:** (v1.1: G-11)
- **Setup:** HH-LONG with 12 billed periods and **no** opening line.
- **Expected:** All 12 show; no "Show earlier periods" control.
- **Don't assert:** — (with an opening line, see G6 and G8)

#### TC-09-G2: 13 periods show 12 and "Show earlier periods (1)"
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-LONG). **Tags:** —
- **Setup:** 13 periods.
- **Expected:** The 12 newest; "Show earlier periods (1)".
- **Don't assert:** —

#### TC-09-G3: 20 periods show 12, and the rest appear below without moving the screen
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner (U-LONG). **Tags:** —
- **Setup:** 20 periods.
- **Action:** Press "Show earlier periods (8)".
- **Expected:** The 8 older periods appear below the 12; what was on screen does not move (no scroll jump); the control disappears.
- **Don't assert:** animation.

#### TC-09-G4: The balance covers all periods whether or not the earlier ones are shown
**Priority** P1 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-LONG). **Tags:** —
- **Setup:** 20 periods, the oldest 3 unpaid.
- **Expected:** The balance and overdue count include the 3 hidden periods before "Show earlier periods" is pressed, and are unchanged after.
- **Don't assert:** —

#### TC-09-G5: "Show earlier periods" makes no new request for bills
**Priority** P3 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-LONG). **Tags:** Provisional — SA-001 follow-up
- **Expected:** Pressing it performs no Firestore read of `bills` (display only).
- **Don't assert:** read counts for the payments list.

#### TC-09-G6: 12 periods and an opening line show the 12 periods and "Show earlier periods (1)"
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-LONG). **Tags:** (v1.1: r5, G-11)
- **Setup:** HH-LONG with an opening balance line and 12 billed periods (13 lines).
- **Action:** Press "Show earlier periods (1)".
- **Expected:** Before: the 12 periods, no opening line, and "Show earlier periods (1)". After: the opening line "Balance before {first period} · …" appears below the oldest period and the control goes away.
- **Don't assert:** —

#### TC-09-G7: An opening line and 20 periods show 12 and "Show earlier periods (9)"
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** (v1.1: r5, G-11)
- **Setup:** HH-L (Blk 3 Lot 9) with an opening balance and 20 billed periods.
- **Action:** Press "Show earlier periods (9)".
- **Expected:** Before: the 12 newest periods show and the control reads "Show earlier periods (9)". After: the other 8 periods and the opening line appear below, oldest last, without moving what was on screen; the balance is the same before and after.
- **Don't assert:** animation.

#### TC-09-G8: 11 periods and an opening line (12 lines) show everything with no control
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-LONG). **Tags:** (v1.1: r5, G-11)
- **Setup:** HH-LONG with an opening balance line and 11 billed periods.
- **Expected:** All 11 periods and the opening line show; no "Show earlier periods" control.
- **Don't assert:** —

#### TC-09-G9: An opening credit line counts as one line too
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROSA). **Tags:** (v1.1: r5, G-11; the copy says "the opening line", which covers "Credit before …")
- **Setup:** HH-CR with an opening credit line and 13 billed periods.
- **Expected:** 12 periods show and "Show earlier periods (2)"; pressing it shows the oldest period and "Credit before {first period} · {amount}".
- **Don't assert:** —

## H. PDF

#### TC-09-H1: "Download PDF" downloads a file named with the lot and the Manila date
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** Staging note: controllable clock
- **Setup:** HH-L, today Dec 5, 2026 Manila.
- **Expected:** A PDF named "Statement-Blk-3-Lot-9-2026-12-05.pdf" downloads.
- **Don't assert:** file size.

#### TC-09-H2: The PDF lists every period with the same amounts, statuses and balance as the screen
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-LONG). **Tags:** —
- **Setup:** HH-LONG with 20 periods, an opening line and a partly paid period, earlier periods **not** expanded on screen.
- **Expected:** The PDF lists all 20 periods and the opening line; each period's billed, paid and status equal the screen's; the balance equals the summary.
- **Don't assert:** page breaks.

#### TC-09-H3: The PDF shows "As of" and the not-a-receipt line
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** The PDF shows "As of Dec 5, 2026. This statement is not an official receipt."
- **Don't assert:** position.

#### TC-09-H4: Amounts print with the peso sign, and "ñ" prints
**Priority** P1 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: a brand or correction reason containing "ñ" (for example HOA name "ZZ Peñafrancia Test HOA")
- **Expected:** Amounts print as "₱1,800.00", never "1,800.00", "P1,800.00" or a box in place of "₱"; "ñ" prints as "ñ".
- **Don't assert:** the font name.

#### TC-09-H5: The PDF carries the lot and HOA name only, no contact details or references
**Priority** P1 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** HH-P with a contact email and mobile on file, approved and pending payments with REF-1.
- **Expected (v1.1: G-12):** The PDF text contains the lot and the HOA name; it contains no email address, no mobile number, no reference number (full or last 4), no correction note and **no person's name** (not the owner on file "ZZ Carlo Reyes", not a member's account name). The file name contains the lot, not a person's name.
- **Don't assert:** —

#### TC-09-H6: The file name and "As of" use the Manila date just after midnight
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: controllable clock
- **Setup:** Dec 6, 2026 00:30 Manila.
- **Expected:** "Statement-Blk-…-2026-12-06.pdf" and "As of Dec 6, 2026".
- **Don't assert:** —

#### TC-09-H7: Pressing "Download PDF" twice makes one file, with "Preparing…" in flight
**Priority** P2 · **Type** Concurrency · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** Press "Download PDF" twice quickly.
- **Expected:** The button reads "Preparing…" and is disabled while building; one file downloads.
- **Don't assert:** build time.

#### TC-09-H8: A PDF that fails to build shows the fallback message and leaves the screen unchanged
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: PDF module load blocked or forced to throw
- **Expected:** "We couldn't make the PDF. Try again, or take a screenshot of this page."; the statement on screen is unchanged; the button is usable again; the error goes to error monitoring without personal data.
- **Don't assert:** the error's stack.

#### TC-09-H9: A 24-period PDF builds on a real low-end Android phone
**Priority** P2 · **Type** Responsive · **Layer** Manual (staging) · **Writes** No
**Role:** Homeowner (U-LONG). **Tags:** Staging note: real low-end Android device (Sol Arch: "Uncertain but likely fine"; QA to test on a device)
- **Setup:** HH-LONG with 24 periods.
- **Expected:** The PDF builds and downloads; the page stays responsive; amounts and "₱" print correctly. Note the time taken.
- **Don't assert:** a time limit (none is set; record it for the owner).

#### TC-09-H10: The PDF library is not part of the first page load
**Priority** P3 · **Type** Data integrity · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Opening Dues & Payments fetches no PDF library or font file; pressing "Download PDF" fetches them once, **from the app's own origin** (no CDN host, unlike the mock-up's jsPDF 2.5.1) (v1.1, Sol Arch review).
- **Don't assert:** bundle sizes; what happens during the build (H16).

#### ~~TC-09-H11: A new owner's PDF does not show earlier payments' details~~ — Retired in v1.1
**Priority** P2 · **Type** Security (privacy) · **Layer** TBD — QE · **Writes** No
**Retired in v1.1:** its premise ("if the PDF lists payments") is answered by G-12: the PDF lists periods and the balance only, no payments, for every viewer. Replaced by H13 (no payments in the PDF, checked with a new owner's account among others).

#### TC-09-H12: The PDF prints in both brands
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Greenfield Homes HOA and Gentri Heights HOA builds each print their own HOA name on the PDF.
- **Don't assert:** logos.

#### TC-09-H13: The PDF lists periods and the balance, and no payments
**Priority** P1 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO); new owner (U-BEN). **Tags:** (v1.1: r5, G-12)
- **Setup:** HH-P with pending, approved, rejected and void payments (REF-1); HH-A after the sale (E5) for U-BEN.
- **Expected:** Each PDF lists every period with billed, paid, status, and the balance; it has no Payments section and no payment row, no "awaiting approval", "Pending approval", "Rejected", "Void" or "Made before you joined" text, no receipt number and no reference digits.
- **Don't assert:** layout. (The receipts note is a Payments-list note, so it is not expected in the PDF either.)

#### TC-09-H14: The PDF shows each correction line under its period, as on the screen
**Priority** P1 · **Type** Integration · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** (v1.1: r5) · (v1.2: unblocked, Q5; NG-2 answered by REQ-009 r7 decision 11, `@r7-new` "The PDF shows correction lines, never the note"; P3 → P1; owns TC-46's retired N11 with H17) · reason label and minus sign: NG-9
- **Setup:** HH-L's December 2026 bill ₱1,800.00 corrected by −₱200.00 ("Wrong rate"), nothing paid; November 2026 cancelled (−₱1,800.00, "Billed in error").
- **Expected:** the PDF's December 2026 row shows billed ₱1,800.00 with "Corrected: −₱200.00 (Wrong rate)" under it and "Unpaid · ₱1,600.00 left"; November 2026 shows "Corrected: −₱1,800.00 (Billed in error)" and "Cancelled"; the balance equals the screen's.
- **Don't assert:** layout; the note (H17).

#### TC-09-H15: A PDF downloaded after midnight from a page opened before it carries the new date
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: both reviews) · Staging note: controllable clock advanced while the page is open · (v1.2: REQ-009 r7 `@r7-changed` midnight scenario now states it)
- **Setup:** Page opened Dec 31, 2026 23:58 Manila; December 2026 unpaid.
- **Action:** After Jan 1, 2027 00:00 Manila, press "Download PDF" without a reload.
- **Expected:** The file is named "Statement-Blk-5-Lot-1-2027-01-01.pdf"; the PDF reads "As of Jan 1, 2027" and shows December 2026 as "Overdue".
- **Don't assert:** the on-screen "As of" line (D13).

#### TC-09-H17: The PDF never carries the staff note, even when staff download it
**Priority** P1 · **Type** Security (privacy) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS), Admin office (S-ADMIN). **Tags:** Control: build the PDF from the staff view's rendered lines → note appears, must fail · (v1.2: new, REQ-009 r7 decision 11 "never the staff note, whoever downloads it"; H5 already covers the homeowner's download)
- **Setup:** HH-P's December 2026 corrected by −₱200.00 ("Wrong rate") with note "ZZ Rate was ₱1,600 for this lot" by ZZ Carmela Cruz. **Action:** each staff role opens HH-P's statement (the note line shows on screen) and presses "Download PDF".
- **Expected:** each PDF shows "Corrected: −₱200.00 (Wrong rate)"; neither contains "Note:", the note text or "ZZ Carmela Cruz".
- **Don't assert:** the rest of the PDF (H13, H14).

#### TC-09-H16: Building the PDF makes no Firestore read and no request beyond the app's own library and font
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** (v1.1: Sol Arch review) · Staging note: network log and emulator read counts
- **Action:** With the statement loaded, press "Download PDF".
- **Expected:** Between the press and the download, the only network requests are the same-origin library and font files (first press only); no Firestore read and no other host is contacted. The PDF is built from the data already on the page.
- **Don't assert:** request timing.

## I. Staff view

#### TC-09-I1: Admin office staff open a household's statement from the directory
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** —
- **Action:** Open HH-L in the directory, press "Statement".
- **Expected:** The statement headed "Blk 3 Lot 9" opens, with the same periods, statuses, balance and awaiting note as U-ROBERTO sees.
- **Don't assert:** the homeowner sub-heading wording on the staff view.

#### TC-09-I2: The treasurer opens a household's statement from the directory
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** —
- **Expected:** As I1.
- **Don't assert:** REQ-046 controls (I4).

#### TC-09-I3: The admin office's statement has no way to change a bill or payment
**Priority** P1 · **Type** Security (role) · **Layer** Unit · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** —
- **Expected:** No edit, correct, cancel, approve, reject or void control anywhere on the statement.
- **Don't assert:** —

#### TC-09-I4: The treasurer sees "Correct this bill" on each period of another household
**Priority** P2 · **Type** Security (role) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS, no household). **Tags:** (v1.1: G-13) · (v1.2: unblocked, Q5; REQ-009 r7 `@r7-changed` "Staff open a household's statement")
- **Setup:** HH-L with several periods.
- **Expected:** Every period on the treasurer's statement offers "Correct this bill" (in the ⋯ menu at 375 px). What the control does is REQ-046's (TC-46), not tested here.
- **Don't assert:** REQ-046's other controls or its dialog. The payment half is I9; the own household is I13.

#### TC-09-I5: The treasurer sees a sold lot's earlier payments in full, with no label
**Priority** P2 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** (v1.1: G-14)
- **Setup:** HH-A after the sale (E5), with one approved and one rejected payment by U-ANA ("Amount does not match the screenshot").
- **Expected:** S-TREAS sees U-ANA's payments with their ref …9554, status, receipt number and the rejection reason; no "Made before you joined" label anywhere on the staff view.
- **Don't assert:** the full reference or screenshot (REQ-010 / TC-10 own them; the statement row shows the reference ending).

#### TC-09-I6: Statement works for a deactivated household
**Priority** P3 · **Type** Back-compat · **Layer** API · **Writes** No
**Role:** Admin office. **Tags:** —
- **Setup:** HH-D deactivated (REQ-003), with bills and payments.
- **Expected:** "Statement" opens from the Inactive list and shows its bills and balance.
- **Don't assert:** what HH-D's members see (TC-04 Gap G-27).

#### TC-09-I7: Admin office staff see a sold lot's earlier payments in full, with no label
**Priority** P2 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** (v1.1: r5, G-14)
- **Setup:** As I5.
- **Expected:** As I5 for S-ADMIN: reference ending, status, receipt number and reason shown; no "Made before you joined" label.
- **Don't assert:** the screenshot (treasurer-role only, REQ-010).

#### TC-09-I8: The staff statement route carries an opaque household id, never the lot or a name
**Priority** P2 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** (v1.1: r5, G-15)
- **Action:** Open HH-L from the directory and press "Statement".
- **Expected:** The address is `#/homeowners/{householdId}/statement` with HH-L's document id; it contains no "Blk", "Lot", "3-9" or person's name; the page is headed "Blk 3 Lot 9".
- **Don't assert:** the id's format.

#### TC-09-I9: The treasurer's statement offers no way to change a payment
**Priority** P1 · **Type** Security (role) · **Layer** Unit · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** (v1.1: r5, G-13)
- **Setup:** HH-P with pending, approved, rejected and void payments.
- **Expected:** No approve, reject, void, edit or delete control on any payment row of the treasurer's statement (with or without REQ-046).
- **Don't assert:** links that open the payment in its own screen elsewhere (not specified here).

#### TC-09-I10: Admin office staff see "Only the treasurer can correct bills." and no "Correct this bill"
**Priority** P2 · **Type** Security (role) · **Layer** TBD — QE · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** (v1.1: r5, G-13) · (v1.2: unblocked, Q5; REQ-009 r7 `@r7-changed` "Staff open a household's statement")
- **Setup:** HH-L.
- **Expected:** "Only the treasurer can correct bills." is shown; no "Correct this bill" or "Cancel this bill" on any period, neither visible nor disabled in the accessibility tree.
- **Don't assert:** where the line sits.

#### TC-09-I11: Admin office staff see the note line under a correction
**Priority** P1 · **Type** Happy path (round trip) · **Layer** TBD — QE · **Writes** No
**Role:** Admin office (S-ADMIN); Treasurer (S-TREAS). **Tags:** (v1.2: new, REQ-009 r7 decision 7, `@r7-new` "Staff see the note under each correction; homeowners never do")
- **Setup:** HH-P's December 2026 corrected by −₱200.00 ("Wrong rate") with note "ZZ Rate was ₱1,600 for this lot" by ZZ Carmela Cruz.
- **Expected:** on HH-P's staff statement, under "Corrected: −₱200.00 (Wrong rate)", both roles see "Note: ZZ Rate was ₱1,600 for this lot · ZZ Carmela Cruz".
- **Don't assert:** the homeowner view (C8).

#### TC-09-I12: A note that fails to load leaves the correction line in place, with no note line
**Priority** P2 · **Type** Negative (error state) · **Layer** TBD — QE · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** Staging note (make the one note `get` fail) · (v1.2: new, REQ-009 r7 data rule)
- **Setup:** HH-P with two corrections; the `get` of the first one's note fails.
- **Expected:** both correction lines show; the first has no "Note:" line; the second shows its note line; the rest of the statement (figures, statuses) is unaffected and no error banner replaces it.
- **Don't assert:** whether the failure is reported to error monitoring.

#### TC-09-I13: For a treasurer linked to the household, the statement's controls return the refusal state, not "Correct this bill"
**Priority** P1 · **Type** Security (decision 8) · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer (S-TREAS-HO, linked to HH-F Blk 2 Lot 10). **Tags:** Plain function (`statementActions`-style: role + linked households + household → offered controls) · Control: drop the linked-household check → HH-F offered "Correct this bill", must fail · (v1.2: new, REQ-009 r7 decision 8, `@r7-new` "The treasurer can't correct their own household's bill") · (v1.2 review fix PB-5: rewritten to the function's output; TC-09 keeps the statement display, TC-46-F1 the write side) · wording: NG-8
- **Setup:** S-TREAS-HO is a treasurer and a member of HH-F, not of HH-L; both households have December 2026 billed.
- **Expected:** (a) for HH-F, no period is offered "Correct this bill" and the refusal state is returned, carrying "You can't correct your own household's bill. Another treasurer must do it."; (b) for HH-L, the same account is offered "Correct this bill" on December 2026 (I4); (c) one screen check: on HH-F's statement the refusal copy is visible for December 2026 and no correction dialog opens.
- **Don't assert:** which of the two ways the copy is reached on screen until NG-8 is answered; that nothing is written (TC-46-F1).

## J. Roles, rules and data leaks

All J cases assert the refusal explicitly ("nothing showed" is not proof).

#### TC-09-J1: A homeowner opening another lot's statement address sees the no-access page
**Priority** P1 · **Type** Security (cross-household) · **Layer** UI · **Writes** No
**Role:** Homeowner (U-MARIA, HH-M only). **Tags:** (v1.1: G-15; scenario `@r5-changed`)
- **Action:** Open the staff statement route for HH-L, `#/homeowners/{HH-L id}/statement`.
- **Expected:** REQ-002's "You don't have access to this page"; no HH-L figure, lot label or payment renders, even briefly. (Firestore's refusal is J2, J3.)
- **Don't assert:** —

#### TC-09-J2: Firestore refuses a homeowner's read of another lot's bills
**Priority** P1 · **Type** Security (cross-household) · **Layer** API · **Writes** No
**Role:** U-MARIA. **Tags:** Provisional — SA-001 follow-up
- **Action:** Query `bills` where `householdId == HH-L`; get one HH-L bill by id.
- **Expected:** Both refused.
- **Don't assert:** error code text.

#### TC-09-J3: Firestore refuses a homeowner's read of another lot's payments and totals
**Priority** P1 · **Type** Security (cross-household) · **Layer** API · **Writes** No
**Role:** U-MARIA. **Tags:** Provisional — SA-001 follow-up
- **Action:** Query `payments` where `householdId == HH-L`; get `households/HH-L`.
- **Expected:** Both refused.
- **Don't assert:** —

#### TC-09-J4: A query for bills without a household filter is refused for members
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** U-CARLO. **Tags:** Provisional — SA-001 follow-up
- **Action:** Query all `bills` (no `householdId` filter), and `payments` likewise.
- **Expected:** Refused; a query filtered on HH-P is allowed.
- **Don't assert:** —

#### TC-09-J5: No client can write bills, payments or household totals, staff included
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-CARLO, S-TREAS, S-ADMIN. **Tags:** Provisional — SA-001 follow-up
- **Action:** Create or update a bill (`amountCentavos`, `adjustedCentavos`); update a payment's `status`; update `households/HH-P.balanceCentavos` or `paidCentavos`.
- **Expected:** All refused; values unchanged on re-read.
- **Don't assert:** —

#### TC-09-J6: The board has no statement in R1
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** Board (S-BOARD). **Tags:** —
- **Expected:** No "Statement" control and no Homeowners menu; the statement address shows "You don't have access to this page"; reads of `bills`, `payments` and household totals are refused.
- **Don't assert:** —

#### TC-09-J7: A guard has no statement and no financial reads
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** Guard (S-GUARD). **Tags:** —
- **Expected:** The statement address shows "You don't have access to this page"; reads of `bills`, `payments` and household totals are refused.
- **Don't assert:** —

#### TC-09-J8: A removed owner can no longer read the lot's statement
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-ANA after removal from HH-A. **Tags:** —
- **Expected:** Dues & Payments shows the not-linked screen (REQ-001), not HH-A's statement; reads of HH-A bills, payments and totals are refused.
- **Don't assert:** how quickly an already open page reacts (TC-04 Gap G-26).

#### TC-09-J9: A signed-out or no-household account reads nothing
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Anonymous; U-STRANGER. **Tags:** —
- **Expected:** Reads of `bills`, `payments`, `households` refused; U-STRANGER's Dues & Payments shows the not-linked screen.
- **Don't assert:** —

#### TC-09-J10: A staff role removed with a stale token can no longer read statements
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** S-ADMIN with role removed, old ID token. **Tags:** Provisional — SA-001 follow-up (L-004)
- **Expected:** Reads of another lot's `bills` and `payments` refused at once (rules check `staff/{uid}`).
- **Don't assert:** —

#### TC-09-J11: A new owner reading a pre-join payment directly gets the summary only, never the private part
**Priority** P2 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** New owner (U-BEN). **Tags:** (v1.1: G-16 → REQ-010 decision 7, approved: accept) · **Pending DPO — REQ-010 #7** · Provisional — SA-001 follow-up
- **Action:** Read the `payments` summary document of U-ANA's rejected payment, and its `paymentPrivate` document, through the SDK.
- **Expected:** `paymentPrivate` refused (full reference, screenshot path and payer details stay out of reach). The summary is readable and holds `refLast4`, `submittedBy` and `reason` by decision 7; it holds no full reference number, no screenshot path and no payer name.
- **Don't assert:** the absence of `refLast4`, `submittedBy` or `reason` from the summary (accepted by decision 7; re-check if the DPO does not confirm).

#### TC-09-J12: The homeowner's statement never asks for a correction note
**Priority** P1 · **Type** Security (privacy) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: r5, G-8) · (v1.2: unblocked, Q5; rewritten for REQ-009 r7 data rule "The homeowner page never asks for notes"; the rules refusal itself is TC-46-F16 / F26) · Provisional — SA-001 follow-up · Staging note: emulator request log
- **Setup:** As C8 (correction on HH-P with reason "Waived by the board" and note "ZZ Board resolution 2026-07").
- **Action:** U-CARLO opens Dues & Payments and expands every period.
- **Expected:** the page makes no read of `billAdjustmentNotes` (no get, no query) and no request is refused for it; "ZZ Board resolution 2026-07" never reaches the member's client.
- **Don't assert:** the Firestore rule's outcome on a forced read (TC-46-F16).

#### ~~TC-09-J13: Firestore refuses a homeowner's read of another lot's corrections~~ — **Retired in v1.2**
**Reason:** the same rule is tested once in TC-46 (F17: another household's lines; F26: the read-rules matrix including the unfiltered list), which owns REQ-046's rules. Kept here as a cross-reference only. The id is not reused.

#### TC-09-J14: A member's statement never reads `paymentPrivate`, so no full reference reaches the client
**Priority** P1 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO, the submitter; U-CARLO-2). **Tags:** (v1.1: Sol Arch review) · Provisional — SA-001 follow-up · Staging note: emulator request log / network inspection
- **Setup:** HH-P with payments using REF-1 (full number `4012883219554`).
- **Action:** Open Dues & Payments, press "Show older payments", download the PDF.
- **Expected:** No read of any `paymentPrivate` document is made by the statement, even for the submitter; the string "4012883219554" (or "4012 8832 1955 4") appears in no response the page receives.
- **Don't assert:** reads made by other screens (REQ-010's own payment detail).

## K. Empty, loading and error states

#### TC-09-K1: Nothing billed yet shows the empty message and ₱0.00
**Priority** P1 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ZERO). **Tags:** —
- **Setup:** HH-Z, no bills.
- **Expected:** "No bills yet. Your first statement appears when the HOA bills the next period."; the balance reads "₱0.00".
- **Don't assert:** —

#### TC-09-K2: Paid up with bills shows periods, not the "No bills yet" message
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** HH-B, one bill fully paid.
- **Expected:** The period card shows "Paid"; "No bills yet" does not appear; summary "Balance ₱0.00 · Nothing overdue".
- **Don't assert:** —

#### TC-09-K3: A load failure shows the error with "Try again" and no balance
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Staging note: bills read forced to fail
- **Expected:** "We couldn't load your statement. Check your connection and try again." with "Try again"; no balance figure is shown (not ₱0.00, not a partial figure).
- **Don't assert:** —

#### TC-09-K4: "Try again" after the connection returns loads the statement
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Assumption: offline behaviour of the Firestore SDK cache is not asserted
- **Setup:** As K3, then restore the connection.
- **Action:** Press "Try again".
- **Expected:** The statement loads with the correct balance.
- **Don't assert:** whether cached data shows while offline.

#### TC-09-K5: While loading, skeletons show and "₱0.00" never does
**Priority** P1 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Homeowner (U-CARLO, who owes money). **Tags:** Staging note: slow network
- **Expected:** A skeleton summary and three skeleton cards show until data arrives; no "₱0.00" or "Nothing overdue" appears at any moment before the real balance.
- **Don't assert:** skeleton shape.

#### TC-09-K6: The sub-heading shows the lot and the latest billed rate when the rate is not changing
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: r5 copy, TC-07 G-3)
- **Setup:** HH-P's latest bill (December 2026) is ₱1,800.00; `config/payment.monthlyDuesCentavos` = ₱1,800.00.
- **Expected:** "Blk 5 Lot 1 · Monthly dues ₱1,800.00, due on the last day of each month".
- **Don't assert:** —

#### TC-09-K7: With a new rate saved, the sub-heading shows the latest billed rate and the new rate from the next period
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: r5 copy, TC-07 G-3)
- **Setup:** HH-P's latest bill (December 2026) is ₱1,800.00; the treasurer has saved ₱2,000.00 (REQ-007), first billed for January 2027.
- **Expected:** "Blk 5 Lot 1 · Monthly dues ₱1,800.00 · ₱2,000.00 from January 2027, due on the last day of each month". The figure before "·" is the latest bill's amount, not the saved rate.
- **Don't assert:** how TC-07 decides the effective period (TC-07 owns it).

#### TC-09-K8: With no bills yet, the sub-heading shows the saved rate
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ZERO). **Tags:** (v1.1: r5 copy, TC-07 G-3)
- **Setup:** HH-Z, no bills; saved rate ₱1,800.00.
- **Expected:** "Blk 8 Lot 2 · Monthly dues ₱1,800.00, due on the last day of each month" alongside the "No bills yet…" empty message (K1).
- **Don't assert:** —

#### TC-09-K9: A failing totals listener shows the load error, no figures and no retry loop
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: Sol Arch review; variant of K3) · Staging note: the `households/{id}` listener forced to error
- **Expected:** "We couldn't load your statement. Check your connection and try again." with "Try again"; no balance, period or payment figure shows; the page does not re-subscribe in a loop (one listener attempt until "Try again" is pressed); no unhandled promise rejection in the console.
- **Don't assert:** SDK retry internals.

#### TC-09-K10: A member removed while the page is open stops seeing the lot's figures
**Priority** P1 · **Type** Security (privacy) · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-CARLO-2); Admin office (S-ADMIN) removes. **Tags:** (v1.1: Sol Arch review) · Staging note: two sessions
- **Setup:** U-CARLO-2 has HH-P's statement open.
- **Action:** S-ADMIN removes U-CARLO-2 from HH-P (REQ-004); the listener receives permission-denied; then a payment is approved for HH-P.
- **Expected:** After permission-denied, the page shows no HH-P figures (the old figures are cleared, not left on screen) and does not show the approval; no retry loop; no unhandled promise rejection.
- **Don't assert:** which screen replaces it (not-linked screen or the load error), or how fast (TC-04 Gap G-26).

## L. Navigation

#### TC-09-L1: A homeowner reaches the statement from the menu and the item is highlighted
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "Dues & Payments" in the menu opens the page headed "Dues & Payments"; exactly one menu item carries `aria-current` (NAV-03).
- **Don't assert:** —

#### TC-09-L2: Reloading Dues & Payments reopens it
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** After a reload the same page (`#/dues`) opens with the same balance; "Show earlier periods" is collapsed again, and the Payments list is back to the 10 newest with "Show older payments" (v1.1: G-3, G-15).
- **Don't assert:** —

#### TC-09-L3: Staff go directory → household → Statement → Back to the household
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Admin office. **Tags:** —
- **Expected:** Browser Back from the statement returns to the household detail, then to the directory with its filter kept (REQ-003 behaviour).
- **Don't assert:** —

#### TC-09-L4: The "statement is ready" notification lands on Dues & Payments
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** U-CARLO has the unread "Your December 2026 statement is ready…" notification (REQ-008, REQ-011).
- **Expected:** Pressing it opens Dues & Payments showing December 2026.
- **Don't assert:** marking read (TC-11).

#### TC-09-L5: A treasurer who is also a homeowner sees their own statement under "My household"
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** S-TREAS-HO. **Tags:** —
- **Expected:** In "My household", Dues & Payments shows HH-F's statement; in "Treasurer", the menu shows staff items and HH-F's statement is reachable from the directory.
- **Don't assert:** —

#### TC-09-L6: A homeowner opening the staff statement route for their own lot sees the no-access page
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: G-15)
- **Action:** Open `#/homeowners/{HH-P id}/statement`.
- **Expected:** REQ-002's "You don't have access to this page", even though HH-P is his own lot; no redirect to Dues & Payments; no staff menu or directory chrome.
- **Don't assert:** — (v1 was P3; raised to P2 now that the rule is defined.)

#### TC-09-L7: An important announcement pop-up does not hide the statement for good
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Setup:** An unacknowledged important announcement (REQ-017).
- **Action:** Deep-link to Dues & Payments; acknowledge the pop-up.
- **Expected:** After acknowledging, Dues & Payments is shown (not the dashboard) with its balance.
- **Don't assert:** pop-up wording.

#### TC-09-L8: A staff deep link to a household's statement survives a reload
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** (v1.1: r5, G-15)
- **Action:** Paste `#/homeowners/{HH-L id}/statement` into a signed-in treasurer's browser; reload.
- **Expected:** HH-L's statement headed "Blk 3 Lot 9" opens both times, with the staff menu item for Homeowners highlighted (one `aria-current`); Back goes to wherever the browser came from, with no error.
- **Don't assert:** which menu label carries `aria-current` beyond "exactly one".

#### TC-09-L9: A homeowner's `#/dues` deep link opens their own statement
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: r5, G-15)
- **Action:** Open `#/dues` directly in a signed-in session.
- **Expected:** HH-P's statement opens; the address carries no household id, lot label or name; "Dues & Payments" is the highlighted menu item.
- **Don't assert:** how the view switch is held for S-TREAS-HO (L5 covers the switch).

## M. Usability, accessibility and responsive (WCAG 2.2 AA)

#### TC-09-M1: At 375 px each period is a card and the page does not scroll sideways
**Priority** P1 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Homeowner. **Tags:** **Planned · fails until DEF-001 is fixed** (v1.2, Q23: was "DEF-001 must be fixed first"; Layer kept)
- **Expected:** Each period is a card with Period, Due date, Billed, Paid and Status; `document.scrollingElement.scrollWidth` ≤ the viewport width.
- **Don't assert:** card spacing.

#### TC-09-M2: The summary with the balance is the first thing on the page
**Priority** P1 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** At 375 px the balance summary is above the fold and before the periods in reading order; it is an `h2`-led region a screen reader reaches first in the main content.
- **Don't assert:** pixel positions.

#### TC-09-M3: "Download PDF" is a full-width secondary button below the summary on phones
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** At 375 px the button spans the content width, sits below the summary and is at least 44 × 44 px.
- **Don't assert:** colour.

#### TC-09-M4: At 759 px periods are cards; at 760 px they are a table with headers
**Priority** P2 · **Type** Boundary · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** 759 px: card list (`ul`). 760 px: a real `table` with column headers (`th`) for Period, Due date, Billed, Paid, Status.
- **Don't assert:** —

#### TC-09-M5: Status is a word, with colour only as a second signal
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** (v1.2: "Cancelled" added to the statuses checked, REQ-009 r7 UX "status word")
- **Expected:** Every period shows its status as text, "Cancelled" included; in greyscale the statuses are still distinguishable; status text meets 4.5:1 contrast; a cancelled card keeps its place in the list.
- **Don't assert:** the palette.

#### TC-09-M6: Amounts are right-aligned with tabular figures
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** In the desktop table and in cards, amount columns align on the right and use tabular figures (`font-variant-numeric: tabular-nums` or equivalent).
- **Don't assert:** the font.

#### TC-09-M7: At 200% zoom (320 CSS px) the statement reflows without loss
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** WCAG 1.4.10: no sideways scroll; every amount and status is readable.
- **Don't assert:** —

#### TC-09-M8: Keyboard users reach "Show earlier periods" and "Download PDF", with focus kept
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner (keyboard). **Tags:** —
- **Expected:** Both are reachable with Tab and work with Enter/Space; after "Show earlier periods", focus moves to the first newly shown period or stays on a sensible element (never lost to the top of the page); focus is visible.
- **Don't assert:** which of the two focus targets.

#### TC-09-M9: The load error and PDF error are announced
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner (screen reader). **Tags:** —
- **Expected:** Both messages are in a live region or receive focus; "Try again" is a button.
- **Don't assert:** —

#### TC-09-M10: Keyboard users can use "Show older payments" and focus is kept
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner (keyboard), U-ROBERTO with 14 payments. **Tags:** (v1.1: r5, G-3)
- **Expected:** "Show older payments" is a button reachable with Tab, works with Enter/Space, is at least 44 × 44 px at 375 px; after the last page loads and the button goes away, focus moves to the first newly shown payment or another sensible element (never lost to the top of the page); "Loading…" is announced or the button is marked busy.
- **Don't assert:** which focus target.

#### TC-09-M11: Long reasons, correction lines and pre-join rows wrap at 375 px without sideways scroll
**Priority** P2 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Homeowner. **Tags:** (v1.1: r5) · **Planned · fails until DEF-001 is fixed** (v1.2, Q23: was "DEF-001 must be fixed first"; Layer kept)
- **Setup:** A rejected payment with a 200-character reason; a void with "Duplicate of OR-00090"; a "Made before you joined" row; a correction "Corrected: −₱1,800.00 (Billed in error)" (REQ-046 seeded); the receipts note.
- **Expected:** At 375 px every line wraps, nothing is cut off, and `document.scrollingElement.scrollWidth` ≤ the viewport width; the status word stays readable beside or below the amount.
- **Don't assert:** where lines break.

#### TC-09-M12: Correction lines and the receipts note are read in the right order by a screen reader
**Priority** P2 · **Type** Usability (WCAG 2.2 AA) · **Layer** UI · **Writes** No
**Role:** Homeowner (screen reader). **Tags:** (v1.1: review) · (v1.2: correction half unblocked, Q5; Layer kept)
- **Setup:** December 2026 with two corrections (as C9); HH-P with a voided payment (receipts note shown).
- **Expected:** Each correction line sits inside its period's `li` (cards) or table row (from 760 px), so it is read with that period, after its billed amount; the receipts note is read after the "Payments" heading's region starts and before the first payment row, not inside a row; neither is conveyed by colour alone (WCAG 1.3.1, 1.3.2).
- **Don't assert:** the exact markup inside the `li` or row.

## N. Copy consistency

#### TC-09-N1: "Partly paid" is used everywhere; "Partial" never appears
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Homeowner, staff. **Tags:** —
- **Expected:** Screen, staff view and PDF use "Partly paid"; "Partial" appears nowhere.
- **Don't assert:** —

#### TC-09-N2: The awaiting note uses the same words as the dashboard and the submit screen
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "{amount} awaiting approval" here, on the dashboard tile (REQ-015) and after submitting (REQ-010) use the same words and amount.
- **Don't assert:** the trailing sentence on the dashboard.

#### TC-09-N3: The statement never says a pending payment is "paid" or "received"
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** No pending row, note or summary uses "paid" or "received" for a payment that is not approved (SA-001 §4.3 point 5).
- **Don't assert:** — (v1.1 note: the row's "date paid" is the payer's typed date and is not a claim the payment was received.)

#### TC-09-N4: A rejection or void reason reads the same on the statement as in the member's notification
**Priority** P3 · **Type** UI/UX · **Layer** API · **Writes** No
**Role:** Homeowner (U-CARLO-2). **Tags:** (v1.1: r5, G-1) · Gap NG-5 (for the void half: `reason` or `voidReason`)
- **Setup:** As E3 and E2.
- **Expected:** The reason text after "Rejected:" and "Void:" is character-for-character the reason in the member's bell notification (REQ-011/REQ-012/REQ-014), from the same `payments/{id}.reason`.
- **Don't assert:** the notification's surrounding sentence.

#### TC-09-N5: "Void" is the same word on the statement, the receipts note and the void screens
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Homeowner; Treasurer. **Tags:** (v1.1: r5, S3 BA)
- **Expected:** The statement uses "Void" (never "Voided", "Cancelled" or "Reversed") for a voided payment, matching REQ-014's status word.
- **Don't assert:** REQ-014's other copy.

#### TC-09-N6: "Cancelled" is the same word for a ₱0.00 bill on the homeowner screen, the staff view and the PDF, and is never used for a payment
**Priority** P2 · **Type** UI/UX (consistency) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO); Treasurer (S-TREAS). **Tags:** (v1.2: new, REQ-009 r7 decision 6 and copy "Statuses"; REQ-046 decision 8)
- **Setup:** HH-P's December 2026 cancelled (as C7); a voided payment on HH-P.
- **Expected:** December 2026 reads "Cancelled" on the homeowner screen, the treasurer's statement and the PDF; no variant ("Canceled", "Cancelled bill", "Waived", "Void") is used for it; the voided payment still reads "Void" (N5).
- **Don't assert:** colour (M5).

## R. Receipts note and void rows (v1.1: r5, S3 BA, TC-14 G-5)

The note's copy: "Receipts show how a payment was applied on the day it was issued." It shows above Payments only once the lot has at least one voided payment, read from `households/{id}.voidedCount` > 0 (v1.2, REQ-009 r7 decision 9, Q19; missing means 0).

#### TC-09-R1: A lot whose void count is 0 shows no receipts note
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-BEN). **Tags:** (v1.1: r5, S3 BA) · (v1.2: unblocked, NG-7 answered by decision 9, Q19; `@r7-changed` scenario)
- **Setup:** HH-A with approved and pending payments, none ever `voided`; `voidedCount` 0.
- **Expected:** "Receipts show how a payment was applied on the day it was issued." does not appear anywhere on the statement.
- **Don't assert:** —

#### TC-09-R2: After a void, the note shows above Payments and the row reads "Void: {reason}"
**Priority** P2 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-BEN); Treasurer (S-TREAS) voids. **Tags:** (v1.1: r5, S3 BA) · Gap NG-5 (void reason field name). Note: the row follows the copy of record (REQ-009 line 376, "ref …{last 4}" included), not the r5 scenario (line 309), which omits the reference ending
- **Setup:** HH-A with an approved ₱1,800.00 payment by U-BEN; no void yet.
- **Action:** S-TREAS voids it (REQ-014) with "Duplicate of OR-00090"; U-BEN reopens Dues & Payments.
- **Expected:** The receipts note shows directly above the Payments list; the payment's row reads "{date paid} · ₱1,800.00 · ref …{last 4} · Void: Duplicate of OR-00090".
- **Don't assert:** the note's styling.

#### TC-09-R3: A rejected payment alone does not bring up the receipts note
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: r5, S3 BA; status enumeration) · (v1.2: unblocked, NG-7 answered by decision 9, Q19: a rejection never raises `voidedCount`)
- **Setup:** HH-P with one rejected and one approved payment, no void; `voidedCount` 0 after the rejection.
- **Expected:** No receipts note; the rejected row reads "Rejected: {reason}".
- **Don't assert:** —

#### TC-09-R4: A void far down the payments list still shows the note on first open
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** (v1.1: r5, S3 BA) · (v1.2: unblocked, NG-7 answered by decision 9, Q19; `@r7-new` "A void far down the payments list still shows the receipts note")
- **Setup:** HH-L with 14 dues payments; only the oldest is void; `voidedCount` 1.
- **Expected:** with only the 10 newest payments loaded, the receipts note shows on first open, before "Show older payments" is pressed.
- **Don't assert:** the payment rows on page 2.

#### TC-09-R5: A void made while the page is open brings up the note without a reload
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-CARLO); Treasurer (S-TREAS). **Tags:** (v1.1: r5, S3 BA, G-4/G-5) · Sol Arch to confirm · Staging note: two sessions at once · (v1.2: unblocked, NG-7 answered by decision 9, Q19; `@r7-new` "The receipts note appears live when a payment is voided")
- **Setup:** HH-P with an approved payment, `voidedCount` 0; page open with no note.
- **Action:** S-TREAS voids the payment (`voidedCount` becomes 1 in the void transaction).
- **Expected:** Without a reload, the receipts note appears above Payments, in the same refresh that changes the summary and the row to "Void: {reason}"; no extra read is made for the note (it comes with the household listener).
- **Don't assert:** how fast.

#### TC-09-R6: Staff see the receipts note on a household that has a void
**Priority** P3 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** (v1.1: r5, S3 BA; staff see "the same statement")
- **Setup:** HH-A with one voided payment.
- **Expected:** The staff statement shows the receipts note above Payments, and the void row with its reason (staff see every row in full, G-14).
- **Don't assert:** —

#### TC-09-R7: A household record with no void count shows no receipts note
**Priority** P3 · **Type** Back-compat (missing vs 0) · **Layer** TBD — QE · **Writes** No
**Role:** Homeowner (U-ZERO). **Tags:** Plain function · Staging note: household seeded without the field · (v1.2: new, REQ-009 r7 decision 9, `@r7-new` "A lot whose void count is missing reads as no voids")
- **Setup:** HH-Z (Blk 8 Lot 2) whose household document has no `voidedCount` field.
- **Expected:** the statement renders with no receipts note and no error; nothing is reported to error monitoring for the missing field.
- **Don't assert:** —

## S. Back-compat and data integrity

#### TC-09-S1: The dashboard balance equals the statement balance for every fixture household
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Homeowner (each fixture). **Tags:** Depends on REQ-015 (S3) · (v1.1: G-7)
- **Expected:** For every fixture household, the dashboard's balance tile and awaiting amount equal the statement's summary **in amount**, and the dashboard's overdue count equals the statement's (both from the shared aging rule, `aging.js`) (v1.1, Sol Arch review).
- **Don't assert:** the credit wording: the statement reads "{amount} credit" while the tile keeps its own approved copy (G-7).

#### TC-09-S2: Bills created before this feature (opening balance import, first run) render
**Priority** P2 · **Type** Back-compat · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** Bills created by REQ-008 before the statement shipped (no `adjustedCentavos` field on some, if the run predates it).
- **Expected:** The statement renders them; a missing `adjustedCentavos` is treated as 0, not as a broken period.
- **Don't assert:** —

#### TC-09-S3: Stored totals reconcile with the bills and approved payments
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** none (data check after the other blocks). **Tags:** Provisional — SA-001 follow-up · Gap NG-1 (the `pendingCentavos` part)
- **Expected:** For every fixture household, `billedCentavos` = Σ(amount + adjusted) of `kind: dues` and `opening` bills; `paidCentavos` = Σ approved (not `voided`) dues payments; `balanceCentavos` = billed − paid − opening credit; `pendingCentavos` = Σ pending **dues** payments (v1.1: Sol Arch's view, NG-1).
- **Don't assert:** —

#### TC-09-S4: No screen reads a stored overdue count
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO); none (code-level check). **Tags:** (v1.1: Sol Arch review; RELEASE-PLAN conflict C4) · Provisional — SA-001 follow-up
- **Setup:** HH-L with an `overdueCount` field seeded on `households/{id}` by the Admin SDK at a wrong value (for example 7) while three periods are overdue.
- **Expected:** The statement and the dashboard both show "3 periods overdue"; nothing in the app reads `overdueCount` (the count is worked out when read).
- **Don't assert:** —

## X. Exploratory charters

#### TC-09-X1: 20 minutes trying to make the screen, the PDF and the dashboard disagree
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** Homeowner plus a treasurer in a second session. **Tags:** —
- **Charter:** With the statement open, approve, reject, void and correct payments and bills in random order, run a billing period, expand earlier periods and older payments, download PDFs, reload, and leave the page open across a (clock-advanced) midnight. Compare summary, cards, payment rows, receipts note, PDF and dashboard after each step. Time-box 20 min; note every disagreement and every mismatch report (v1.1: r5 refresh rule).

#### TC-09-X2: 15 minutes looking for another lot's or the previous owner's data
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** No
**Role:** U-BEN and U-MARIA with devtools. **Tags:** —
- **Charter:** Change ids in routes and queries, inspect network responses and the PDF text layer, use the back-forward cache after sign-out on a shared phone. Time-box 15 min.

---

## Cases that hinge on open decisions or drafts

| Open item | Who decides | Cases |
|---|---|---|
| ~~REQ-046 not approved~~ **Closed v1.2:** REQ-046 r3.1 and REQ-009 r7 approved (Q5); plan TC-46 | — | — |
| DEF-001 open (no viewport meta) (v1.2, Q23: **Planned · fails until DEF-001 is fixed**, not Blocked) | Dev (fix), QE (re-run) | M1, M11 |
| NG-8 how the own-household refusal is reached (REQ-009 r7 vs mock-up 46D) | BA | I13 (c) only, the screen check (asserts what holds under both); I13 (a), (b) are the function output and don't depend on it |
| NG-9 the decision 11 scenario's reason label and minus sign | BA | H14 (asserts REQ-046's reason and "−") |
| DPO confirmation of decision 5 / REQ-010 decision 3 (b) (**Pending DPO, not blocking**) | DPO | E5, E9, E13, E16, E17 |
| DPO confirmation of REQ-010 decision 7 (summary keeps `refLast4`, `submittedBy`, `reason`) (**Pending DPO, not blocking**) | DPO | J11, E16 |
| Sol Arch to confirm REQ-009 r5's refresh and midnight-timer rule | Sol Arch | D7, D9, D11, D12, F3, F6, F9–F11, F14–F17, R5 |
| SA-001 follow-up (one stored paid total, `paymentPrivate`, `kind` index, `billAdjustments`, indexes, read budget) | Sol Arch | C10, D9, E19, F4, F5, F12, F13, G5, J2–J5, J10–J14, S3, S4 |
| ~~NG-7 data path for "the lot has a void"~~ **Closed v1.2:** `voidedCount`, decision 9 (Q19) | — | — |
| Gaps still open from v1.1: NG-1, NG-4, NG-5, NG-6 (NG-2, NG-3, NG-7 closed in v1.2) | BA | S3 (NG-1), E20 (NG-4 copy only), E2, E16, F2, N4, R2 (NG-5), F16, F17 (NG-6) |

No TC-09 case rests on Q14, Q21 or Q24 (the R1 working defaults), so none carries a "Working default" tag. The DPO-tagged cases (E5, E9, E13, E16, E17, J11) rest on REQ-010 decisions 3 (b) and 7, not on Q24, and keep their "Pending DPO" tags.

## Coverage summary

| Block | Scope | Cases v1.1 | P1 v1.1 | Cases v1.2 | P1 v1.2 | New in v1.2 | Retired in v1.2 |
|---|---|---|---|---|---|---|---|
| A | Ledger: allocation, period status, summary wording | 14 | 5 | 14 | 5 | — | — |
| B | Balance, pending, rejected, void, credit, amenity | 9 | 6 | 9 | 6 | — | — |
| C | Opening balance, opening credit, corrections | 10 | 7 | 14 | 9 | C11–C14 | — |
| D | Dates and overdue (Manila and UTC), midnight with the page open | 13 | 3 | 13 | 3 | — | — |
| E | Payments list, paging, reasons, privacy after a sale | 20 | 7 | 20 | 7 | — | — |
| F | Live refresh, read budget, expanded lists, mismatch report | 17 | 4 | 18 | 4 | F18 | — |
| G | Older periods on request, opening line counting | 9 | 3 | 9 | 3 | — | — |
| H | PDF (H11 retired, not counted) | 15 | 7 | 16 | 9 | H17 | — |
| I | Staff view | 10 | 4 | 13 | 6 | I11, I12, I13 | — |
| J | Roles, rules, data leaks | 14 | 11 | 13 | 10 | — | J13 |
| K | Empty, loading, error, listener failure, sub-heading | 10 | 4 | 10 | 4 | — | — |
| L | Navigation | 9 | 1 | 9 | 1 | — | — |
| M | Usability, WCAG 2.2 AA, responsive | 12 | 2 | 12 | 2 | — | — |
| N | Copy consistency | 5 | 0 | 6 | 0 | N6 | — |
| R | Receipts note and void rows (new in v1.1) | 6 | 0 | 7 | 0 | R7 | — |
| S | Back-compat, data integrity | 4 | 1 | 4 | 1 | — | — |
| X | Exploratory | 2 | 0 | 2 | 0 | — | — |
| **Total** | | **179** (180 ids) | **65** | **189** (191 ids, 2 retired) | **70** | **11** | **1** |

**v1.2:** 179 − 1 retired (J13, P1) + 11 new (C11, H17, I11, I13 at P1) = **189 live, 70 P1**. Priority changes: C7 P2 → P1 (an approved scenario; the "Cancelled" rule), H14 P3 → P1 (decision 11), D13 P3 → P2. **0 Blocked** (v1.1: 19). M1 and M11 are "Planned · fails until DEF-001 is fixed". Statement rows in the TC-46 / TC-09 split: see TC-46 "Cross-plan ownership".

v1 had 119 cases and 55 P1s. v1.1: +61 new (10 P1), 1 retired (P2), so 179 active and 65 P1.

## Re-alignment (2026-12-13)

**Sources:** REQ-009 r7 (approved 2026-12-13; decisions 6–11, 12 new and 4 changed scenarios, staff-note and `voidedCount` data rules); REQ-046 r3.1 (approved 2026-12-13; `billAdjustmentNotes` always written, "Cancelled" for any ₱0.00 due); R1-BLOCKED-CASES-PROPOSALS (accepted 2026-12-13): **Q5** (TC-09 C5–C10, F10, H14, I4, I10, J12, J13 re-align), **Q19** (R1, R3, R4, R5 use `voidedCount`), **Q20** (D13, "As of" moves), **Q23** (M1, M11 "Planned · fails until DEF-001 is fixed"). Q14, Q21 and Q24 touch no TC-09 case.

**Counts:** v1.1 179 live (65 P1, 19 Blocked, 1 retired) → **v1.2 189 live (70 P1, 0 Blocked, 2 retired)**. 16 unblocked, 1 retired, 2 relabelled (Q23), 11 new, 0 working default.

| What happened | Count | Case ids |
|---|---|---|
| **Unblocked and rewritten** (Layer reset to `TBD — QE`) | 16 | C5, C6 ("Unpaid · ₱1,600.00 left"), C7 (**"Paid" → "Cancelled"**, P2 → P1), C8, C9, C10, D13 (P3 → P2), F10, H14 (correction lines on the PDF, P3 → P1), I4, I10 ("Only the treasurer can correct bills."), J12 (the homeowner page never asks for notes), R1, R3, R4, R5 (`voidedCount`) |
| **Retired** | 1 | J13 (another lot's corrections refused: TC-46 F17 and F26 own REQ-046's rules) |
| **Relabelled, Q23** (Layer kept) | 2 | M1, M11: "Planned · fails until DEF-001 is fixed" |
| **Updated, not blocked before** (Layer kept) | 6 | D7 and H15 (NG-3 don't-asserts dropped), F13 (no void-detection read, no note read), M5 ("Cancelled" added), M12 (correction half unblocked), register rows 2, 2a, 18 |
| **New** (Layer `TBD — QE`) | 11 | C11 (paid then cancelled, P1), C12 (no note line), C13 ("Overdue · ₱600.00 left"), C14 (cancelled opening balance), F18 (one note get per line), H17 (never the note in any PDF, P1), I11 (staff note line, P1), I12 (note fails to load), I13 (own household, P1), N6 ("Cancelled" one word), R7 (missing `voidedCount`) |
| **Working default (Q14 / Q21 / Q24)** | 0 | — |

Plan-level changes: header, Status, tags (Blocked tag retired; DEF-001 tag added); roles; round-trip register rows 2, 2a, 2b (new), 18 (now `voidedCount`), 19 (new, "As of"); the period-status enumeration ("Cancelled" rows; **C7 now "Cancelled"**); summary wording note; payment status table; row kinds; smoke note; acceptance table (+13 r7 rows); regression lens; patterns; scenario list; hinge table; coverage summary; gaps (NG-2, NG-3, NG-7 closed; NG-8, NG-9 new). The QE triage section was not touched.

### Review fixes (2026-12-13)

Three reviews of the re-alignment (QA peer reviews A and B, Sol Arch's review) and the coordinator's fix plan. **Counts unchanged: 189 live, 70 P1, 0 Blocked, 2 retired, 191 ids.** The QE triage section was not touched.

| Finding | What was done |
|---|---|
| PB-5 | I13 rewritten to the function's output: for a treasurer linked to HH-F, no "Correct this bill" and the refusal state; HH-L offered the control; plus one screen check of the copy. This plan keeps the statement display; TC-46-F1 keeps only the write side (nothing written) |
| PB-10 (must-fix) | C6, C7, C13, F10 tagged "Today passed in; run in Asia/Manila and UTC" and added to the D-block note. C7's check is now at Jan 1, 2027 00:00 Manila (Dec 31, 2026 16:00 UTC) |
| SA answer 12 | NG-5 now carries Sol Arch's answer (`voidReason`, never shared with `reason`); it stays open until REQ-009 reads that field |
| PA-16 | No change here: the fix belongs in TC-14-F20 (R5 is the screen side) |

## v1.1 change log (for QE)

Source moved from REQ-009 **r4** to **r6** (r5: gap answers G-1 to G-16 and the S3 BA's requests: void note only once a lot has a void, "Rejected: / Void: {reason}" rows; r6: REQ-010 decision 7 approved, DPO to confirm). Gap log: GAP-ANSWERS-TC-05-11, section TC-09. Review round (2026-12-07): QA peer review "Pass with fixes", Sol Arch "Supports with fixes"; all must-fix and should-fix items applied (marked "v1.1 review" or "Sol Arch review" in the cases).

**Layers.** This plan has **never been QE-triaged**, so every case (new, changed and untouched) carries `**Layer** TBD — QE`.

**Retired (1), id kept, never reused:**
- **H11** "A new owner's PDF does not show earlier payments' details": its premise (the PDF might list payments) is answered by G-12 (the PDF lists no payments). Replaced by H13.

**Changed: expected result now follows the r5 answer (gap hold removed):**
- G-1 reason on the payment summary: E3, E2 (also r5 "Void: {reason}" copy) · G-2 own payments: E10 (P3 → P2) · G-3 paging and empty copy: E11 (now 14 payments, "Show older payments"), E12 (P3 → P2), L2 · G-4 rows refresh with the totals: B9, F1 · G-5 refresh and midnight: D7 (P3 → P2), F2, F3, F6 · G-6 summary wording: A10 (title and setup rewritten: singular), D2 · G-7 credit wording: B5, S1 (amounts, not words) · G-8 correction lines: C5, C9 (one line per correction, P3 → P2), C8 · G-9 dues-only: B6 (list half moved to E19) · G-10 date paid: E1 · G-11 opening line counts: G1 (now "no opening line") · G-12 PDF: H5 (no person's name) · G-13: I4 (rewritten: "Correct this bill" shown; payment half moved to I9) · G-14: I5 (treasurer only; admin office moved to I7) · G-15 routes: J1, L6 (no-access page, P3 → P2) · G-16 / decision 7: J11 (rewritten, **Pending DPO — REQ-010 #7**).

**Changed for another r5 reason:** E4 ("Approved · OR-…" order) · E5 (no receipt number; date paid; DPO tag) · E8 (submitter is now U-BEN-2 so the G-2 exception can't mask the rule) · E9 (DPO tag only: "Blocked — DPO" → **Pending DPO — REQ-010 #3(b)**, not blocking) · K6 (rate is the latest bill's amount, r5 TC-07 G-3).

**Changed in the review round (v1 cases):** B4 (payments-listed clause dropped; E2, E3 own it) · C8 (trimmed to the screen; H5 has the PDF, J12 the reads) · H10 (library and font from the app's own origin, no CDN) · S1 (also compares the overdue count from `aging.js`) · S3 (`pendingCentavos` = pending **dues** only, NG-1; `voided` value). Also NG-5 tags on E2 and F2.

**36 changed v1 ids in all:** A10, B4, B5, B6, B9, C5, C8, C9, D2, D7, E1, E2, E3, E4, E5, E8, E9, E10, E11, E12, F1, F2, F3, F6, G1, H5, H10, I4, I5, J1, J11, K6, L2, L6, S1, S3. Note-only (expected result unchanged): N3 (date paid is not "received"), X1 (charter widened to paging, receipts note, midnight). New cases revised in the review round (still counted as new): E15 (failure now E20), E16 (+ Pending DPO — REQ-010 #7, NG-5), N4 (NG-5), R1, R4, R5 (NG-7), R2 (NG-5; note that "ref …{last 4}" follows the copy of record, REQ-009 line 376, not scenario line 309).

**Field value:** the stored void status is `voided` (SA-001 §4.2, REQ-014 r7) in the register, status table and S3; the on-screen word stays "Void". Pattern table: the two "Zero and not set" rows merged. D-block note: D1–D3, D6, D7, D10, H1 and H6 run in Asia/Manila and in UTC.

**Priority changes:** C9, D7, E10, E12, L6 P3 → P2 (now defined by an approved scenario or rule). No v1 case moved to or from P1.

**New (61), Layer `TBD — QE`:**
- *r5 alignment (45):* A11–A14 summary wording outline (G-6), opening credit never overdue · C10 correction lines vs `adjustedCentavos` · D9, D10 midnight timer (no reads; paid stays paid) · E13–E19 re-linked exception scope, paging boundaries, "Loading…", pre-join void and rejected rows (P1), order by submission vs date paid, amenity fee not listed · F8–F12 row refresh with the summary (P1), billing and correction while open, mid-read race, single listener · G6–G9 opening line in "last 12" (G7 P1) · H13 (P1) PDF lists no payments, H14 corrected period on the PDF (NG-2) · I7–I10 admin office sold lot, opaque route, treasurer has no payment control (P1), admin office has no "Correct this bill" · J12, J13 (P1) correction note and another lot's corrections refused · K7, K8 sub-heading with a changing rate / no bills · L8, L9 staff and homeowner deep links · M10, M11 "Show older payments" keyboard; long rows at 375 px · N4, N5 reason and "Void" wording · **block R1–R6** receipts note (S3 BA, TC-14 G-5).
- *Review round (16):* D11 timer re-arms over two midnights · D12 sleeping phone or background tab recomputes on resume · D13 on-screen "As of" moves at midnight (NG-3) · E20 failed "Show older payments" load is caught (NG-4 copy only) · F13 first-open read budget · F14 one totals change = one refresh · F15 non-totals household edit = no re-read, no report · F16 refresh with payments expanded (NG-6) · F17 refresh with periods expanded (NG-6) · H15 PDF after midnight carries the new date · H16 PDF build makes no Firestore read or foreign request · J14 (P1) the statement never reads `paymentPrivate` · K9 totals listener fails · K10 (P1) member removed while the page is open · M12 screen-reader order of correction lines and the receipts note · S4 nothing reads `overdueCount`.

**New P1s (10):** E16, E17, F8, G7, H13, I9, J12, J13, J14, K10.

**Register and tables:** round-trip rows 2 (split into 2 and 2a), 9–12, 13a, 13b, 14–18 updated or added (row 9 and 12 now name `voided` and NG-5; row 18 names NG-7); "Summary wording" and "Row kinds" enumerations; the payment status table shows both row forms (in full / pre-join), the `voided` value and the receipts note column.

## Requirement gaps for the BA

### G-1 to G-16 (raised in v1): all answered by REQ-009 r5 / r6

| # | Gap (v1) | Where it bit | Answered (rule in brief) |
|---|---|---|---|
| G-1 | Where the rejection reason lives | E3; TC-12 | **Answered:** on `payments/{id}.reason` (household-visible, REQ-010 r8), so every member sees "Rejected: / Void: {reason}"; hidden on pre-join rows. E2, E3, E17, N4. (For voids the field name conflicts with REQ-014: NG-5) |
| G-2 | "Before you joined" exception for own payments | E10 | **Answered:** never applied to payments the viewer submitted (`submittedBy`). E10, E13 |
| G-3 | Paging control and empty copy | E11, E12 | **Answered:** "Show older payments" (10 more, "Loading…"); "No payments yet. Payments you submit appear here." E11, E12, E14, E15, E20, M10 |
| G-4 | Row stays "pending" after approval | B9, F1 | **Answered:** a totals change re-reads the first page of payments; the row updates with the summary. B9, F8 |
| G-5 | Bills read once; false mismatch; midnight | D7, F2, F3, F6 | **Answered:** the same refresh re-reads bills and corrections; a mismatch is reported only if it survives a second refresh; a timer recomputes statuses at Manila midnight with no reads (Sol Arch to confirm). D7, D9–D12, F2, F3, F6, F9–F11, F14 |
| G-6 | "1 periods"; does the opening line count | A10, D2 | **Answered:** singular; "periods" counts months only; the opening line is "an earlier balance". A10–A14, D2 |
| G-7 | Credit wording | B5 | **Answered:** the statement keeps "{amount} credit"; tile and receipt keep their own approved copy. B5, S1 |
| G-8 | Correction lines | C5, C9 | **Answered:** one "Corrected: {signed amount} ({reason})" line per correction from `billAdjustments`, in the order made; a sum mismatch is reported. C5, C9, C10, F10, J12, J13, M12 |
| G-9 | Amenity fee in the dues list | B6 | **Answered:** the dues list queries `kind == dues` only. B6, E19 |
| G-10 | Row date | E1 | **Answered:** date paid; list still ordered by submission. E1, E18 |
| G-11 | Opening line in "last 12" | G1 | **Answered:** counts as one line, and in "Show earlier periods (n)". G1, G6–G9 |
| G-12 | Does the PDF list payments; names | H5, H11 | **Answered:** periods and balance only; no payments, no names. H5, H13; H11 retired |
| G-13 | "Correct this bill" vs read-only staff view | I4 | **Answered:** treasurer sees "Correct this bill" (REQ-046); nobody changes a payment from the statement. I4, I9, I10 |
| G-14 | Staff and a sold lot | I5 | **Answered:** full details within their role, no label. I5, I7, R6 |
| G-15 | Route shapes | J1, L6 | **Answered:** `#/dues` and `#/homeowners/{householdId}/statement` (opaque id); a homeowner on the staff route, even for their own lot, gets "You don't have access to this page". J1, L6, L8, L9, I8 |
| G-16 | Pre-join `refLast4` / `submittedBy` in the SDK | J11 | **Answered:** REQ-010 owner decision 7, approved: accept (DPO to confirm). J11, E16 tagged Pending DPO — REQ-010 #7 |

### v1.2 status of NG-1 to NG-7

| # | v1.2 status |
|---|---|
| NG-1 | **Open** (pending amenity fees and the awaiting note; R3 follow-up). S3, B3 unchanged |
| NG-2 | **Answered:** REQ-009 r7 decision 11: the PDF shows correction lines under each period, never the note; "Billed" stays the original amount, as on screen. H14 rewritten, H17 new |
| NG-3 | **Answered:** REQ-009 r7 decision 10 (Q20): the midnight timer moves "As of". D13 unblocked |
| NG-4 | **Open** (copy for a failed "Show older payments" load). E20 unchanged |
| NG-5 | **Open for the BA; Sol Arch answers (re-alignment review, answer 12):** the void reason is `payments/{id}.voidReason`, written by `voidReceipt`; `reason` stays the rejection reason, and the two are never shared. Both are on the payment summary that members read (REQ-010 decision 7). BA: REQ-009 reads `voidReason` for voided rows. E2, E16, F2, N4, R2 unchanged until REQ-009 says so |
| NG-6 | **Open** (expanded lists after a refresh). F16, F17 unchanged |
| NG-7 | **Answered:** REQ-009 r7 decision 9 (Q19): `households/{id}.voidedCount`, missing = 0, kept by `voidReceipt`. R1, R3, R4, R5 unblocked, R7 new |

### New gaps found in v1.2 (NG-8, NG-9)

| # | Gap | Where it bites |
|---|---|---|
| NG-8 | **How the own-household refusal is reached.** REQ-009 r7's scenario and its UX "Roles" line say the treasurer **presses** "Correct this bill" and the copy shows "in the same place"; REQ-046's mock-up 46D says "the ⋯ menu is replaced by the refusal, so no dialog opens" (nothing to press). Both agree no dialog opens. The BA picks one and aligns the mock-up or the REQ. Same finding as TC-46 NG-20 | I13 (and TC-46-F1) assert only what holds under both |
| NG-9 | **The decision 11 scenario's example doesn't match the copy of record.** It uses reason "Rate entered wrong", which is not one of REQ-046's four reasons ("Wrong rate", "Billed in error", "Waived by the board", "Other"), and a hyphen "-₱200.00" where the copy of record and REQ-046 use "−₱200.00". The BA corrects the scenario's example | H14 uses "Wrong rate" and "−₱200.00" per the copy of record |

### New gaps found in v1.1 (NG-1 to NG-7)

| # | Gap | Where it bites |
|---|---|---|
| NG-1 | **Pending amenity fees and the awaiting note.** Only dues payments are listed and counted (G-9), but the "{amount} awaiting approval" note reads `households.pendingCentavos`, which REQ-010 / REQ-031 may also raise for a pending amenity fee (R3). **Sol Arch's view:** `pendingCentavos` is dues-only in R1, and REQ-031 should add its own field. BA to write that into REQ-009 / REQ-010 | S3, B3 (R3 follow-up); TC-10 |
| NG-2 | **Corrections on the PDF.** G-12 says the PDF lists "every period with billed, paid, status and the balance", and the screen shows correction lines under a period. Does the PDF print the correction lines, and is its "Billed" the original amount (as on screen) or the corrected due amount? Without the lines, a PDF reader sees "Billed ₱1,800.00" for a period that leaves ₱1,600.00 in the balance | H14, H2 |
| NG-3 | **On-screen "As of" at the midnight timer** (narrowed in review). A PDF made after midnight takes the new date (H15). For the screen line, **Sol Arch recommends** the timer also moves "As of" to the new day; the REQ does not yet say so. BA to confirm | D13 |
| NG-4 | **"Show older payments" load failure: copy only** (narrowed in review). The behaviour is now asserted (error caught, rows kept, button usable again, report without personal data: E20); only the message's wording is undefined | E20 |
| NG-5 | **Void reason field.** REQ-014 r7 stores the void reason as `voidReason`; REQ-009 r5 and REQ-010 r8 say every member reads `payments/{id}.reason`. Which field does the statement read for a void, and is it household-visible? (The stored status value is `voided`, SA-001 §4.2; the plan now uses it) | E2, E16, F2, N4, R2 |
| NG-6 | **Expanded lists after a refresh.** REQ-009 line 331 says a totals change re-reads "the first page of payments" (and the bills). If "Show older payments" or "Show earlier periods" was expanded, does the list stay expanded (re-reading the extra pages) or collapse? No duplicates, skips or stale rows are asserted either way | F16, F17 |
| NG-7 | **No data path for "the lot has a void".** The receipts note shows once the lot has any voided payment, but the page reads only the first 10 dues payments, so a void on page 2 is invisible. **Sol Arch recommends** (for the owner): a `voidedCount` field on `households/{id}`, kept by `voidReceipt` and delivered by the existing listener. Alternative: a `limit(1)` query on `payments` where `householdId == X` and `status == 'voided'`, with an index on (householdId, status). Owner to choose; BA to record it in REQ-009 | R1, R4, R5 |

---

## QE triage

*QE-owned. Triaged 2026-12-07 against TC-09 v1.1 (owner-approved 2026-12-07, merge `95d70ac`, REQ-009 r6, SA-001 r3 Final), on `main` at `ea1f683`. QA owns everything above this line. QE changed only:*

- *the **Layer** field of all 179 live cases (H11 is retired and keeps no layer);*
- *the Tags line of R3, which gained `Gap NG-7` (finding 2);*
- *a short "Layer legend (QE)" pointer above block A.*

*Held to the owner's standing practices (each scenario once, at the lowest layer; logic in plain functions with "today" passed in; two time zones; mutation checks) and to TECH-DEBT-REGISTER TD-004 (UI at or below about 15%) and TD-005 (no clock read in `shared/domain`).*

### Shape

| Layer | Cases | Of the 176 automated | Blocked | NG-n part held | Notes |
|---|---|---|---|---|---|
| Unit | 127 | 72% | 12 | 6 | `shared/domain/` (ledger, aging, dates, money) and `web/src/features/dues/` (Dev). 1 `exclusive` (F7) |
| API | 21 | 12% | 5 | 2 | 20 on the emulator, 1 on staging (E19: the composite index, which the emulator ignores) |
| UI | 28 | 16% | 2 | 2 | 2 in the `mobile` project (M1, M11). 26 in desktop Chromium, some at a 375 px viewport |
| Journey | 0 | 0% | 0 | 0 | The pay → approve → receipt Journey belongs to TC-10 / TC-12 / TC-13. F1 is the statement's live-update check, not a Journey |
| Manual | 3 | — | 0 | 0 | H9 on staging with a real low-end Android phone; X1, X2 charters |
| **Total** | **179** | | **19** | **10** | **160** runnable once the app exists; 19 *provisional*; 14 *Sol Arch to confirm*; 6 Pending DPO (not blocking) |

**UI is 15.6% of the 179 live cases (28), about one case over the 15% line.** The reason: 19 of the 28 are WCAG and responsive checks (block M, 11 cases, plus K5 and G3) or route-and-history navigation (I1, L1–L5, L7, L8). Only a browser can show those: focus, the accessibility tree, computed styles, scroll position, reflow, history, and the window between the first paint and the data arriving. The other 9 are one screen check per wired behaviour:

- J1: the route guard renders nothing first;
- F1: the live listener drives the page;
- D7: the real midnight timer fires;
- H1 and H10: the download and the lazy library;
- R2: the note sits above Payments;
- M9: the error messages are announced.

Every rule under those cases is at Unit. Moving any of the 28 down would leave a browser-only claim untested.

### Status rules applied

- **Blocked (19):**
  - **REQ-046 r2 alignment (12):** C5–C10, F10, H14, I4, I10, J12, J13. The plan tags them `Blocked — REQ-046 draft`. REQ-046 was approved on 2026-12-07, after this plan, as r2, and r2 changes what the statement shows (finding 1). They stay blocked until QA re-aligns them to REQ-046 r2 and REQ-009 takes its decisions.
  - **NG-3 (1):** D13. Its whole expected result is the on-screen "As of" line at midnight.
  - **NG-7 (4):** R1, R3, R4, R5. Lot-wide void detection: `households/{id}.voidedCount` kept by `voidReceipt`, or a `limit(1)` query on `status == 'voided'`. The owner decides, then the BA records it. The layer of R1, R3 and R4 holds either way (API, where the flag or query is derived). Only the spec's set-up changes.
  - **DEF-001 (2):** M1 and M11. They run in the `mobile` project (`isMobile: true`), which honours the viewport meta. Without the meta the page lays out at 980 px, so both fail until DEF-001 is fixed.
- **NG-n part held (10):** the case is automated now, without the part its NG names.
  - **NG-5 (5):** E2, E16, F2, N4, R2. Which field holds a void reason. The on-screen text is asserted; the input field name waits.
  - **NG-1 (1):** S3, the `pendingCentavos` clause.
  - **NG-4 (1):** E20, the message's wording.
  - **NG-6 (2):** F16, F17, whether the list stays expanded.
  - **REQ-046 (1):** M12, the correction-line half. The receipts-note half runs now.
  - H14 (NG-2) and M11 (REQ-046 seeding) are blocked anyway.
- **Provisional (19):** C10, D9, E19, F4, F5, F12, F13, G5, J2–J5, J10–J14, S3, S4. These rest on REQ-009's Data changes that SA-001 r3 Final doesn't carry yet:
  - one stored paid total;
  - the `paymentPrivate` split;
  - the `householdId, kind, submittedAt desc` index;
  - `billAdjustments`;
  - the read budget.

  They run as written and are re-checked when Sol Arch updates SA-001.
- ***Sol Arch to confirm* (14):** D7, D9, D11, D12, F3, F6, F9–F11, F14–F17, R5. These rest on r5's refresh and midnight-timer rule. They run as written and are not blocking.
- **Pending DPO (6):** E5, E9, E13, E16, E17 (REQ-010 decision 3 (b)), and J11, E16 (decision 7). The plan says the DPO's pending confirmation is **not blocking**, so these are **Planned**. If the DPO changes either rule, they are re-checked.
- **`exclusive` (1):** F7 stays `exclusive` at Unit. It runs in its own serial Vitest file (`statement-refresh.exclusive.test.js` or a `sequence` group) against a sink stub no other test writes to. At Unit that costs nothing, but the lane is kept as asked.
- **Two time zones (23 cases):** every Unit file that touches a date runs under `TZ=Asia/Manila` and `TZ=UTC` (a Vitest matrix in CI): A1–A4, A10–A12, A14, D1–D6, D9–D13, H6, H15. The two UI cases run with Playwright `timezoneId` set to each zone: D7 and H1. D4 adds a third run under `America/Los_Angeles`. The named boundaries:
  - D1: 23:59:59 Manila on the due date;
  - D2: 00:00:00;
  - D3: 07:59 Manila, which is still 23:59 the previous day in UTC;
  - D6, H6: 00:30 Manila for "As of" and the file name;
  - D7, D10: a page opened at 23:58 that crosses midnight;
  - D11: two midnights;
  - D12: sleep past midnight, resumed at 00:10;
  - H15: a PDF made after midnight from a page opened before it.

  No case reads the real date. "Today" and "now" are values passed in at Unit, and the Playwright clock (`page.clock`) at UI.

### Where the cases went, and why

- **Unit (127): the statement is a read-only screen, so almost every rule is a function of loaded data plus "now".**
  - **Ledger** (`shared/domain/ledger.js`): oldest-first allocation, period paid and left, period status, exact centavos, credit carried to a later bill, the invariant table, and pending, rejected, void and amenity payments not counted. Also a missing `adjustedCentavos` read as 0 (A1–A9, B1, B2, B4, B6, C2, C4, C6, C7, S2). A7 is "Writes Yes" in the plan, but its claim is the allocation. The billing write is TC-08's.
  - **Aging** (`shared/domain/aging.js`): the overdue count and the earlier-balance flag behind the four summary wordings. The opening credit is never overdue, and the Manila-midnight boundaries are here. So is S1: the dashboard and the statement take the same count and amount from the same functions (A10–A14, D1–D4, S1).
  - **Dates** (`shared/domain/dates.js`): end of February and leap years, "As of" from a passed-in instant, glossary formats (D5, D6, D8).
  - **Statement view model** (`web/src/features/dues/`):
    - summary and awaiting note (B3, B5, B7, B8, E6, F4, K1, K2, N2, N3, S4);
    - lines and "last 12" with the opening line counted (C1, C3, C5, C8, C9, G1, G2, G4, G6–G9, N1);
    - the one payment-row model shared with the dashboard and receipts: the date paid; "Rejected: / Void: {reason}"; the `submittedAt` against `linkedAt` rule with the `submittedBy` exception; staff in full; no payment controls (E1–E5, E7–E10, E13, E16, E17, I5, I7, I9, N5);
    - paging and its guard (E11, E12, E14, E15, E20, F16);
    - the sub-heading (K6–K8);
    - access by role and route (I3, I4, I8, I10, L6, L9, R6).
  - **Refresh controller** (`statement-refresh.js`), with an injected reader port, clock, timer, visibility source and error reporter:
    - every "while the page is open" case: B9, F2, F3, F8–F11, F14, F15, F17, R5, K10;
    - the mismatch rule and its report: C10, F5, F6, F7, F11;
    - the midnight timer: D9–D13;
    - load and listener failure: K3, K4, K9.

    The other session's write (approve, void, bill, correct) is proven in TC-10, TC-12, TC-14 and TC-08. What the statement owns is what it does with the next totals snapshot, which a fake snapshot drives at Unit.
  - **Reader** (`statement-reader.js`) with a recording Firestore port: one listener only, the first-open read plan, no read on expand, never a `paymentPrivate` path (F12, F13, G5, J14). J14 is Unit because the submitter *may* read `paymentPrivate` by the rules. Only the client's own query plan can prove the statement never does.
  - **PDF content and builder** (`statement-pdf.js`, run in Node with jsPDF from npm). All periods whatever is expanded; "As of" and the not-a-receipt line; ₱ and ñ in the text layer, with the embedded subset's glyph coverage checked; no personal data; no payments; both brands. Also the file name from a passed-in date, and no data access during the build (H2–H6, H12–H14, H16).
  - **Download controller:** "Preparing…" and one build per press, failure handling, the date taken at press time (H7, H8, H15).
- **API (21): what the rules and the data decide.**
  - The rules matrix for every role on `bills`, `payments`, `households` totals and `billAdjustments`: allowed for the treasurer and for a deactivated household, refused cross-household, for unfiltered queries, for any client write, and for the board, the guard, a removed owner, an anonymous user and a stale staff token. The summary-only read of a pre-join payment and the note refusal (I2, I6, J2–J13).
  - The payments query ordered by `submittedAt` (E18), and on staging the dues-only query with its composite index (E19).
  - The same reason string on the payment summary and the bell (N4).
  - The lot-wide void flag or query (R1, R3, R4).
  - The stored totals reconciling (S3).

  **I2 is API** because its only claim beyond I1 is that the treasurer's role may read the lot. **I6 is API** because a deactivated household's statement is a read the rules must allow. Opening it from the Inactive list is TC-03's navigation.
- **UI (28): see Shape.** One test per browser-only claim. **J1 stays UI** because "nothing renders, even briefly" is a paint-order claim; L6's decision (own lot, staff route, no access) is the same guard function at Unit. **F1 stays UI** as the one proof that the real `households/{id}` listener drives the page. F8's "same render" is proven at Unit. **D7 stays UI** as the one proof that the real timer is armed, using `page.clock`. **G3 stays UI** for the scroll position; G7's counts are Unit. **R2 stays UI** because "directly above Payments" is layout; the note rule is at Unit (R6) and the flag at API (R1).
- **Manual (3):** H9 needs a real low-end Android phone. QE suggests the same device session also does D12's "one run on a real phone" (finding 4). X1 and X2 are exploratory charters.

### Legend

| Layer | Meaning here | Owner |
|---|---|---|
| **Unit** | Vitest on a plain module, with no DOM, Firebase or network. Ledger, aging, dates and money in `shared/domain/`; the statement view model, payment-row model, pager, refresh controller (injected reader port, clock, timer, visibility, reporter), reader query plan, PDF content and builder, and download controller in `web/src/features/dues/` | Dev writes, QE reviews |
| **API** | `@firebase/rules-unit-testing` and the Admin SDK against the Firestore and Functions emulators. No browser | QE |
| **API (staging)** | The same kind of test on `hoa-portal-staging`, because only staging enforces composite indexes | QE |
| **UI** | Playwright against the emulator-backed app: what only a browser shows, plus one wiring check per behaviour | QE |
| **UI (mobile)** | The same, in the `mobile` project (`isMobile: true`, honours the viewport meta) | QE |
| **Journey** | One end-to-end happy path crossing layers on purpose. None in TC-09 | QE |
| **Manual (staging)** | By hand on staging with a real device (H9) | QE |
| **Manual** | Exploratory charter | QE |

| Status / tag (coverage map) | Meaning |
|---|---|
| **Planned** | Will be automated when the app exists. Nothing is automated yet (development hold) |
| **Blocked: …** | Not automated until the named item closes: REQ-046 r2 alignment, NG-3, NG-7 or DEF-001 |
| **NG-n part held** | Automated now, without the part the named gap covers |
| ***provisional*** | Rests on a REQ-009 data change SA-001 r3 Final doesn't carry yet. Runs as written; re-checked when SA-001 is updated |
| ***Sol Arch to confirm*** | Rests on r5's refresh and midnight-timer rule. Runs as written |
| **Pending DPO (not blocking)** | Rests on REQ-010 decision 3 (b) or 7. Runs as written |
| **`exclusive`** | Must not share its sink with a parallel test |
| **two zones** | Runs under Asia/Manila and UTC (D4 also under America/Los_Angeles) |

### Unit scenarios for Dev

Dev writes these with the feature, and QE reviews them against this list. Paths follow SA-001 r3 §9 (`shared/domain/` holds ledger.js, aging.js, money.js and dates.js; screens live in `web/src/features/dues/`). **No module reads the clock, the DOM or Firestore** (TD-005): "now" and the data come in as arguments or through an injected port.

| Module (anticipated) | Cases | Seam it needs |
|---|---|---|
| `shared/domain/ledger.js` | A1–A9, B1, B2, B4, B6, C2, C4, C6, C7, S2 | `allocate({ bills, adjustments, paidCentavos, openingCreditCentavos })` gives per-line due, paid and left; `periodStatus(line, todayManila)`; `workedOutBalance(...)`. Only approved `dues` paid totals go in (callers pass `households.paidCentavos`). A missing `adjustedCentavos` is 0. **The same functions run inside `decidePayment`, the void function and the billing worker** (Regression lens), and REQ-046 r2's `summariseOpenBills()` lands here too. A6 is a table-driven invariant over 1–60 bills |
| `shared/domain/aging.js` | A10–A14, D1–D4, S1 | `overdueSummary(lines, todayManila)` gives `{ overdueMonths, earlierBalanceOverdue }`. The opening credit is never counted. **The dashboard tile (REQ-015) calls the same function** (S1 is one table over every fixture, building both screen models) |
| `shared/domain/dates.js` | D5, D6, D8 (and the date half of D1–D4, H6, H15) | `manilaDate(instant)` returns year, month and day in Asia/Manila; `isPastDue(dueDate, todayManila)`; `msToNextManilaMidnight(instant)`; `formatPeriod`, `formatDueDate`, `fileDate`. Calendar-date arithmetic, never local `Date` (TD-005) |
| `shared/domain/money.js` | Exercised through A8, A9, B8, H4 | `formatPeso(centavos)`: never "-₱0.00", always two decimals, the ₱ sign |
| `web/src/features/dues/statement-summary.js` | B3, B5, B7, B8, E6, F4, K1, K2, N2, N3, S4 | `statementSummary({ household, lines, todayManila })`. Shows the stored `balanceCentavos` (F4) and ignores any stored `overdueCount` (S4). Gives the copy-of-record wordings and the "No bills yet…" state. **`awaitingLine(amount)` is one shared copy function for the statement, dashboard and submit screen** (N2). The balance never depends on who is viewing (E6) |
| `web/src/features/dues/statement-lines.js` | C1, C3, C5, C8, C9, G1, G2, G4, G6–G9, N1 | `statementLines({ bills, adjustments, ... })` gives lines newest first, with the opening line counted as one line. `visibleLines(lines, expanded)` gives the 12 plus "Show earlier periods (n)". Correction lines carry signed amount and reason, in order made; the note is never in the model (C8). One status-label table for screen and PDF ("Partly paid", N1) |
| `web/src/features/dues/payment-row.js` | E1–E5, E7–E10, E13, E16, E17, I5, I7, I9, N5 | `paymentRow(payment, viewer)`, where viewer is `{ uid, linkedAt, isStaff }`. Pre-join when `submittedAt < linkedAt` and `submittedBy !== uid` and not staff. The date shown is the date paid. Pre-join rows carry no reason, OR number or reference. No action controls for any role. **Shared with REQ-015's recent payments and REQ-013's receipt link** (Regression lens). E2/E16's input field is NG-5 |
| `web/src/features/dues/payments-pager.js` | E11, E12, E14, E15, E20, F16 | A pager over an injected `fetchPage(cursor)`: 10 per page, the button while more remain, one load in flight ("Loading…"), a failure caught with the rows kept and a retry allowed, merge by id so a refresh never duplicates or skips (F16; the expanded-or-collapsed part waits on NG-6) |
| `web/src/features/dues/statement-refresh.js` | B9, C10, D9–D13, F2, F3, F5–F11, F14, F15, F17, K3, K4, K9, K10, R5 | `createStatementController({ reader, clock, timer, visibility, report })`. A totals snapshot starts one refresh (bills, corrections, first page). Non-totals fields start none (F15). A mismatch is reported only when a second refresh with no newer snapshot gives the same difference (F6, F11), with the payload household id plus two numbers (F5, C10). The midnight timer recomputes without reads and re-arms (D9–D11); `visibilitychange` recomputes on resume (D12). Permission-denied clears figures and stops (K10). A listener error shows the error once, with no re-subscribe loop (K9). F7 is `exclusive` |
| `web/src/features/dues/statement-reader.js` | F12, F13, G5, J14 | All Firestore access goes through one port, so a recording fake proves the read plan: one listener on `households/{id}`; one-time reads of bills, `billAdjustments` and 10 `dues` payments; no read on expand; **no `paymentPrivate` path ever** (J14) |
| `web/src/features/dues/statement-pdf.js` | H2–H6, H12–H14, H16 | `buildStatementPdf(model, { brand, now, libs })` gives bytes. It runs in Node with jsPDF, jspdf-autotable and the embedded Noto Sans subset. Tests read the text layer back (pdf.js) for ₱, ñ, the absence of personal data and of payments, and the file name. It takes no reader, so it can't read Firestore (H16) |
| `web/src/features/dues/pdf-download.js` | H7, H8, H15 | An in-flight guard ("Preparing…", disabled, one build); a builder failure gives the fallback line, the screen unchanged, the button re-enabled and a report without personal data; `now` read from the injected clock at press time (H15) |
| `web/src/features/dues/subheading.js` | K6, K7, K8 | `subheading({ lot, latestBill, savedRateCentavos, nextPeriod })` |
| `web/src/features/dues/statement-access.js` | I3, I4, I8, I10, L6, L9, R6 | `statementRoute(householdId)` (opaque id); `canOpen(route, viewer)` (a homeowner on the staff route gets no access, even for their own lot; `#/dues` resolves to the viewer's own household); `statementActions(viewer)` ("Correct this bill" for the treasurer only, once REQ-046 r2 is aligned; nothing for payments); the receipts note shown to staff as to members (R6) |

**Mutation check:** each module above is mutated (Stryker or an equivalent). At least 85% of deliberate breaks must be caught, per module, not averaged. Breaks the list must catch:
- off-by-one at the due date (`<` against `<=`) and at the 12-line and 10-payment limits;
- dropping the opening line from the count;
- allocating newest first;
- counting pending or amenity payments;
- `submittedAt` against `linkedAt` with `<=` in place of `<`;
- losing the `submittedBy` exception;
- reporting on the first refresh instead of the second;
- re-arming the timer only once;
- reading `paymentPrivate`.

The date-dependent modules (ledger status, aging, dates, refresh timer, PDF date) run the mutation check under both zones.

### Locator contract (asked of Dev)

TC-01 to TC-04's hooks still apply (navigation, `aria-current`, the toast, the no-access page).

| Screen | Element | Hook |
|---|---|---|
| Dues & Payments (9A–9C) and staff Statement (9D) | Page, heading, sub-heading | `data-testid="screen-statement"` (with `data-household-id` on the staff view), `statement-heading`, `statement-subheading` |
| | Summary, balance, overdue wording, awaiting note, "As of" | `data-testid="statement-summary"`, `statement-balance`, `statement-overdue`, `awaiting-note`, `statement-as-of` |
| | Skeletons, load error, Try again | `data-testid="statement-skeleton"`, `statement-error`; `data-action="retry-statement"` |
| | Period card (phone) / row (from 760 px), with status, left and correction lines | `data-testid="period-card"` / `period-row`, each with `data-period="YYYY-MM"` or `data-line="opening" \| "opening-credit"`; `data-testid="period-status"`, `period-left`, `correction-line` |
| | Show earlier periods, empty state | `data-action="show-earlier-periods"`; `data-testid="statement-empty"` |
| | Payments list, row, row status, Show older payments, empty, list error, receipts note | `data-testid="payments-list"`, `payment-row` (with `data-payment-id`), `payment-status`, `payments-empty`, `payments-error`, `receipts-note`; `data-action="show-older-payments"` |
| | Download PDF, PDF error | `data-action="download-statement-pdf"`; `data-testid="pdf-error"` |
| | "Correct this bill" (REQ-046) | `data-action="correct-bill"` inside each period (asserted absent for the admin office) |
| Household detail (TC-03) | Statement | `data-action="open-statement"` |
| Routes | Homeowner and staff | `#/dues`, `#/homeowners/{householdId}/statement` (r5, G-15) |

### Spec files

**New (planned, none written yet).** API specs go in `tests/specs/api/`, staging in `tests/specs/staging/`, UI in `tests/specs/ui/`. Unit files are Dev's, beside each module.

| File | Layer | Cases |
|---|---|---|
| `api/rules-statement.spec.js` | API | I2, I6, J2–J11, J12, J13 (blocked) |
| `api/statement-queries.spec.js` | API | E18 |
| `api/payment-reason.spec.js` | API | N4 |
| `api/void-flag.spec.js` | API | R1, R3, R4 (blocked: NG-7) |
| `api/statement-integrity.spec.js` | API | S3 (runs last; one test also reports TC-08-N4 and TC-14-F9 if those triages agree) |
| `staging/statement-indexes.staging.spec.js` | API (staging) | E19 |
| `ui/statement-live.spec.js` | UI | F1 (two contexts) |
| `ui/statement-midnight.spec.js` | UI | D7 (two zones, `page.clock`) |
| `ui/statement-pdf.spec.js` | UI | H1 (two zones), H10 |
| `ui/statement-access.spec.js` | UI | J1 |
| `ui/statement-navigation.spec.js` | UI | I1, L1, L2, L3, L4, L5, L7, L8 |
| `ui/statement-usability.spec.js` | UI | G3, K5, M2–M10, M12 (375 px viewport where the case says so) |
| `ui/statement-receipts-note.spec.js` | UI | R2 |
| `ui/statement-phone.spec.js` | UI (`mobile`) | M1, M11 (blocked: DEF-001) |

**Smoke.** The plan's three additions become `SMK-owner-statement`, `SMK-admin-statement`, `SMK-treasurer-statement` and `SMK-owner-statement-pdf` in `smoke.spec.js`. They are read-only, and the PDF is downloaded but nothing is sent.

**Changed (when the real app exists):**
- `navigation.spec.js`: NAV-03, NAV-05, NAV-07 and NAV-08 re-run on Dues & Payments.
- Support:
  - an Admin SDK seed for HH-P, HH-L, HH-CR, HH-A, HH-B, HH-M, HH-X, HH-F, HH-Z, HH-LONG and HH-D, with every account in the fixture table mapped to `.env` names (`.env.example` with names only, no values);
  - seeders for `kind: amenityFee` payments, inconsistent totals (F4), `submittedAt` ± 1 ms around `linkedAt` (E7) and a stray `overdueCount` (S4, at Unit as an input);
  - an error-monitoring sink stub readable by tests;
  - Playwright `timezoneId` projects for Asia/Manila and UTC.

### Automation order (highest consequence first)

1. **Harness:** environment guard, emulator seed and fixtures, signed-in accounts, the sink stub, the two-zone projects.
2. **Household isolation and no client writes (the core risk):** J2–J5, J6–J10, I2, I6, J11; then J1.
3. **Money is right (Unit, Dev, with the feature):** ledger (A1–A9, B1, B2, B4, B6, C2, C4, S2), aging and dates (A10–A14, D1–D6, D8, S1), summary (B3, B5, B7, B8, F4, K1, K2, S4).
4. **Privacy after a sale and what reaches the client:** payment-row (E1–E5, E7–E10, E13, E16, E17, I5, I7, I9), reader (J14, F12, F13, G5), PDF content (H5, H13, H2–H4).
5. **The page stays true while open:** refresh controller (F2, F3, F5–F9, F11, F14, F15, F17, B9, K3, K4, K9, K10, D9–D12), then F1 and D7 at UI.
6. **Payments list and lines:** pager (E11, E12, E14, E15, E20, F16), lines (C1, C3, G1, G2, G4, G6–G9, N1), E18, E19 on staging, S3.
7. **PDF and download:** H6, H7, H8, H12, H15, H16 (Unit); H1, H10 (UI).
8. **Navigation and usability:** I1, L1–L5, L7, L8, G3, K5, M2–M10, M12, R2; plus Unit access cases I3, I8, L6, L9, R6, sub-heading K6–K8, copy N2, N3, N5, and N4 at API.
9. **When unblocked:** REQ-046 r2 cases (C5–C10, F10, H14, I4, I10, J12, J13), NG-7 cases (R1, R3, R4, R5), NG-3 (D13), DEF-001 (M1, M11).
10. **Manual:** H9 (with D12's real-phone run), X1, X2.

### Implementation status

2026-12-07: **nothing automated.** Development is on hold, and no application code exists (`main` holds only the mock-ups). Every row is **Planned** or **Blocked** on the item it names.

### Findings for QA

These are QE's reading of v1.1, for QA to accept or reject. Apart from finding 2, QE didn't change any case.

1. **REQ-046 is now approved (r2, 2026-12-07), and it changes cases this plan holds as "Blocked — REQ-046 draft".**
   - **C7** expects a fully cancelled bill to read "Paid". REQ-046 decision 8 makes it **"Cancelled"**, a new period status that REQ-009 must add to its enumeration, and so must `ledger.js` / `aging.js`.
   - **C8, J12:** the note now lives in a staff-only document, and **the admin office sees notes** ("Note: {note} · {name}" under correction lines, staff only). TC-09 has no case for the staff view of the note.
   - **I4:** the treasurer's own household shows the refusal copy instead of the dialog (decision 6).

   QE keeps all 12 REQ-046 cases **Blocked: REQ-046 r2 alignment** until you re-align them and REQ-009 takes decisions 4, 6 and 8. The tag text "draft" is now stale.
2. **R3 had no NG-7 tag.** "A rejected payment alone does not bring up the note" is proven where the lot-wide flag is derived: `voidReceipt` keeping `voidedCount`, or a `status == 'voided'` query. That is NG-7, like R1. QE added `Gap NG-7` to its Tags line.
3. **Same-layer duplicates, each run as one test reporting every id:**
   - K2's summary clause ("Balance ₱0.00 · Nothing overdue" for HH-B) is B7's (`statement-summary`);
   - H3 and H6 share the "As of" builder (`statement-pdf`);
   - I3 and I9 share `statementActions`.
4. **D12's "one run on a real phone"** can't be automated. QE proposes it joins H9's manual device session rather than becoming a separate case. Please confirm.
5. **M2, M3 and M10's 375 px checks run in a desktop-Chromium 375 px window,** which ignores the viewport meta. So they are not blocked by DEF-001, but they don't prove a real phone either. Only M1 and M11 (the `mobile` project) do. If you want M2 and M3 on the phone path too, tag them `DEF-001 must be fixed first`.
6. **J6, J7 and J8 are API.** Their screen halves (no Homeowners menu, the no-access page, the not-linked screen) are TC-02's role menus, the shared route guard (L6 at Unit) and TC-04-K19's membership listener. If you want a browser check per role here, add it as a separate UI case.
7. **H4's "no box in place of ₱" is proven at Unit** by the embedded subset's glyph coverage and the text layer. The visual check on a real phone is in H9.

### For Sol Arch (and Dev)

- **19 cases wait on an SA-001 follow-up** for REQ-009's Data changes: one stored paid total, the `paymentPrivate` split, the `householdId, kind, submittedAt desc` index, `billAdjustments`, the read budget and no stored `overdueCount`. J2–J5 and J11–J14 carry the most P1s.
- **The statement needs five seams, or 54 Unit cases move up a layer:**
  - the refresh controller with an injected reader port, clock, timer, visibility source and reporter (24 cases);
  - all Firestore access through one reader port (F12, F13, G5, J14);
  - `paymentRow(payment, viewer)` as one function shared with REQ-015 and REQ-013;
  - `aging.js` called by both the statement and the dashboard (S1);
  - the PDF builder runnable in Node with the font passed in (H2–H6, H12–H16).

  If the refresh rule lives in screen code, the "while open" cases become two-browser UI tests. That would be the TD-004 shape: a design finding, not a reason to move them.
- **NG-7 decides R1, R3, R4 and R5.** With `voidedCount`, `voidReceipt` gains a write (TC-14 re-run) and R4 needs no extra read. With the `limit(1)` query, F13's read budget gains one read and a (householdId, status) index, which needs staging like E19.
- **The midnight timer and visibility resume (D7, D9–D12)** rest on r5's "Sol Arch to confirm". Please confirm or change them in SA-001.
- **REQ-046 r2 adds "Cancelled" to the period statuses and `summariseOpenBills()` to `ledger.js`.** Both change the shared ledger that the statement, dashboard and REQ-018 read (finding 1).
- **SA-001 §9 says official PDFs are made by functions.** The statement PDF is built in the browser because it is not official ("This statement is not an official receipt"). Please state that exception in §9, so H10's same-origin library check has a design line to point to.

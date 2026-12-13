# TC-12: Approve or reject a payment (v1.2)

| | |
|---|---|
| Enhancement / fix | Enhancement: new feature (Approvals → Payments queue for treasurers, oldest first; one-at-a-time review with the screenshot; "Approve" issues a gap-free receipt number and updates the household's totals in one `decidePayment` transaction; "Reject" with a reason frees the reference number; self-approval, stale-screen and concurrency guards). **v1.1 adds** (REQ-012 r7, r8): the answers to G-1 to G-18 (no per-bill paid amounts, reason on the payment summary, REQ-011's notification texts with the "made before you joined" variant, "Submitted by mistake", conflict / closed-month / load-failure / reject-failure / changed-since-opened / role-removed / submitter / voided copy, badge, reference as typed with "Copy", "Balance now" and "Also awaiting approval", the next-payment rule, working days Monday to Friday Asia/Manila, the read-only review and "This payment can't be found."), decision 7 approved (a), the own-household waiting scenario, and "Received from on the receipt" on the review (REQ-013 decision 8 (a)). **v1.2 adds** (REQ-012 r9, R1 re-alignment): approval refused while the receipt title in `config/receipt` is blank (Q25) with rejecting unaffected; the Approvals-page notice (Sol Arch ruling (e)); `oldestUnpaidDue` written by approval (REQ-046 decision 12); the role-removed page is now the sign-in page (REQ-002 r5, ruling (c)); the reservation found through `refKey()`; screenshot cases become working defaults (Q24) and reference-key cases working defaults (Q21) |
| Source | [REQ-012 Approve or reject a payment](../requirements/REQ-012-approve-or-reject-a-payment.md), **r9** (v1.2; approved by the owner 2026-12-13, "Approve all (Recommended)": R1-BLOCKED-CASES-PROPOSALS Q24 and Q25, REQ-046 r3.1 follow-up `oldestUnpaidDue`, Sol Arch ruling (c) and (e), should-fix 2 and 8). Before v1.2: **r8**. Approved by the owner 2026-11-28 (r4, "Approve all as shown"); r5 and r6 applied after approval; r7 answers TC-12 G-1 to G-18 and TC-14 G-9 ([GAP-ANSWERS-TC-12-17](GAP-ANSWERS-TC-12-17.md)); r8 records **decision 7 approved as (a)** (owner, 2026-11-28, "Approve all": the payment waits for a second treasurer), adds the own-household waiting scenario and the review's "Received from on the receipt". **Option A** (review screen, one payment at a time) |
| Version | **v1.2** (file name unchanged) |
| Depends on / precedent | [REQ-002](../requirements/REQ-002-roles-and-permissions.md) (treasurer only, decision 3; removal "at once"; **r5 (v1.2):** after a removal the portal shows the sign-in page with "Your access has changed. Sign in again." within a minute, Sol Arch ruling (c); the no-access page stays for addresses opened without the role), [REQ-006](../requirements/REQ-006-activity-log.md) (activity log, ids only), [REQ-010](../requirements/REQ-010-submit-qr-payment.md) **r9** (submitted payments, `kind`, `paymentRefs` deleted on reject, `receivedFromName`, `qrUploadId`, screenshot rule; r8 moved `reason` to `payments/{id}` and added `updatedAt`), [REQ-011](../requirements/REQ-011-in-app-notifications.md) **r5** (catalogue is the copy of record; one per linked member; "made before you joined" approval row; no rejection notice to later members; "Receipt ready" only to members who may see the details), [REQ-009](../requirements/REQ-009-statement-of-account.md) **r3/r5** (no per-bill paid amounts: all bills plus one stored paid total; "Made before you joined" rows hide the reason; credit wording "₱x credit"), [REQ-013](../requirements/REQ-013-official-receipt-pdf.md) (receipt record and series `counters/or`, decisions 3, 4, 6; **decision 8 (a)**: the review shows "Received from on the receipt"), [REQ-014](../requirements/REQ-014-void-an-approved-payment.md) (a void never frees the reference; voids queue on the household; "Void" on the approved read-only review), [REQ-015](../requirements/REQ-015-homeowner-dashboard.md) (reads `pendingCentavos`, `openBills`; credit tile "₱0.00" plus "₱x credit"), [REQ-003](../requirements/REQ-003-household-directory.md) / [REQ-004](../requirements/REQ-004-invite-and-link.md) decision 9 (c) (a household is deactivated only once nobody is linked), [REQ-023](../requirements/REQ-023-collections-by-month.md) (monthly totals by approval date, Manila) |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (**Open**: no viewport meta; the treasurer's phone cards and thumb-reach buttons depend on it, see TC-12-K1). No other defect exists in this area |
| App version | **Anticipated.** No application code exists. Approved UX: screens 12A–12H of [req-012-017-mockup.html](../mockups/req-012-017-mockup.html), with REQ-012 r7/r8's copy of record where the mock-up differs (this plan follows the copy of record). The mock-up's `approvePay` (`index.html` line 1369) never checks the current status, so a second click issues a second receipt number (SA-001 R-2, L-002); not ported |
| Source files / functions touched (anticipated) | Callable `decidePayment` (steps `assertCanDecide`, `resolveRepeat`, `allocate`, `buildReceipt`, `applyTotals`); `shared/domain/ledger.js` `allocate()` (run twice: paid total before and after); `counters/or`; `receipts/{orNo}`; `monthlyTotals/{period}` (read for `closed`; written on approve only); `households` (`paidCentavos`, `balanceCentavos`, `pendingCentavos`, `openBills`); bills **read only**; `paymentRefs` delete on reject; `notify()`; `auditLog`; Firestore rules for `payments`, `paymentPrivate`, `receipts`, `counters`, `paymentRefs`, `monthlyTotals`; Storage read of `proofs/…` for treasurers; **(v1.2)** `config/receipt` read in the transaction (check 4a: blank title refuses approval) and once by the Approvals page (notice), written only by REQ-013's `saveReceiptSettings`; `summariseOpenBills()` in `shared/domain/ledger.js`, returning `openBills` and `oldestUnpaidDue`; the shared `refKey()` (REQ-010 r10) for the reservation; the Approvals list and badge count query, review route `#/approvals/payments/{id}` (pending and read-only), reject dialog (`sessionStorage` for a typed reason), the "Needs another treasurer" working-day helper |
| Architecture | SA-001 **Final** (r6; content unchanged since r3 for this area) §3, §4.2, Flow 1, §4.4 item 2, §8.1, R-2, R-11, R-12, R-16; CODING-STANDARDS CS-5, CS-8, CS-9, CS-12; LEARNINGS L-002, L-004. **SA-001 already carries:** `payments` `status` / `orNo` / `decidedBy` / `decidedAt` / `reason`, `decidePayment(…, seenUpdatedAt)`, `receipts` (number, payment, household, amount), `paymentRefs`, `households.paidCentavos` / `balanceCentavos`, `monthlyTotals.duesCentavos` / `closed`. **Not yet in SA-001** (cases say **Provisional — SA-001 follow-up: {item}**): `decidedByName` / `voidedByName`; REQ-012's check order (SA-001 Flow 1 refuses anything not pending before any repeat check); `paymentRefs` deleted on reject; the receipt snapshot fields (lines, balance after, received-from, approved by, issue date); `pendingCentavos`; `openBills`. SA-001's Storage row still lists "that household, admin, treasurer" for `proofs/…`, against decision 6 (B8, B17) |
| Environment | **Firebase Emulator Suite (Auth, Firestore, Functions, Storage) or `hoa-portal-staging` only. Never production.** Each project keeps its own `counters/or` (separate counters per project); receipt numbers below (OR-00092 …) are fixture values set by the developer script in the test project only. Screenshots are invented images |
| Author / date | QA, 2026-11-28 (v1); QA, 2026-11-29 (v1.1); QA, 2026-12-07 (v1.1 review fixes: peer review and Sol Arch review, see Reviews (v1.1)); QA, 2026-12-13 (v1.2, R1 re-alignment) |
| Status | **v1.2 approved by the owner, 2026-12-13 ("Approve, send gaps"), R1 re-alignment.** Ready for QE triage of the new and rewritten cases (Layer `TBD — QE`); the new BA gaps are sent to the BA and are not decided by this approval See "Re-alignment (2026-12-13)" near the end. Before: **v1.1 approved** by the owner, 2026-12-07 ("Approve all six"). Drafted by QA 2026-11-29; peer review (and Sol Arch review for TC-12 to TC-14) applied 2026-12-07. Ready for QE triage; the NG-n gaps are not decided by this approval. History: v1 (against REQ-012 r4–r6) was approved by the owner, 2026-11-28 ("Approve, send gaps"); not yet QE-triaged. |

**Tags used on cases**

- **Provisional — SA-001 follow-up: {item}** (narrowed in v1.1): asserts a field, order of checks or document named in REQ-012 / REQ-010 Data changes that SA-001 Final does not yet describe. Only the named item is provisional. Re-check when SA-001 takes the follow-up.
- ~~**Blocked — DPO**~~ (retired in v1.2, Q24): replaced by the working-default tag below.
- **Working default (Q24): confirm with DPO** (v1.2): decision 6 (screenshots to the uploader while still a member, and treasurer-role holders only) is built and tested now as the stricter rule. The DPO's confirmation is pending, **not blocking**. If the DPO widens access, the rule is loosened later and the case changes.
- **Working default (Q21): confirm with treasurer** (v1.2): the reference reservation key is the single normalised reference, built by the shared `refKey()` (`paymentRefs/{refKey(ref)}`, no provider). The treasurer confirms from the collection account's statements, before go-live, that references never repeat across providers. If they do, the key becomes `{provider}_{ref}` before any real data exists, and the case changes.
- **NG-n** (v1.1): one named part of the expected result depends on a new gap for the BA (listed at the end). Everything else in the case is runnable.
- **(v1.1: …)**: the case is new or changed in v1.1, with the REQ revision and gap or decision behind it. See the v1.1 change log.
- **Staging note**: special set-up (two treasurer sessions, parallel callers, dropped replies, a controllable **browser** clock, Admin SDK reads and seeds).
- **Emulator only** (v1.1 review, Sol Arch S-MF-3): needs the **server** clock set or a fault injected mid-transaction, which can't be done on `hoa-portal-staging`. Depends on Dev providing an injectable server clock and a fault-injection hook in `decidePayment` (SA-001 follow-up for CODING-STANDARDS). Never runs against real today.
- **Two time zones** (owner standard, 2026-11-30): a date-dependent case runs with the clock (browser or emulator process) in **Asia/Manila** and again in **UTC** (and, for browser cases, America/Los_Angeles), at fixed seeded instants; the expected result is the same in every zone. No case depends on today's real date.
- **Cross-reference {TC-n-id}** (v1.1 review): the same scenario is owned by another document; run it once and report it under both ids.
- **Retired in v1.1**: kept in place, struck through, with the reason; the id is never reused.
- *v1's "Blocked — decision 7" and "Gap G-n" tags are retired: decision 7 is approved (a) and every G-n is answered.*

---

## Roles and what crosses between them

| Role | In this feature |
|---|---|
| **Treasurer** (`treasurer`) | Sees Approvals with the pending count; reviews each payment with its screenshot; approves or rejects; can't decide their own household's or their own submitted payment; opens decided payments read-only |
| **Second treasurer** | Same; decides the first treasurer's household payments; races the first on the same payment |
| **Treasurer who is also a homeowner** (S-TREAS-HO) | Decides other households' payments; sees "This is your own household's payment…" on hers; her own household's payments count in her badge and are skipped by "Approve and next" |
| **Treasurer who submitted a payment, then left the lot** (S-TREAS-2 on HH-MT) | Sees "You submitted this payment. Another treasurer must decide it."; server refuses (v1.1) |
| **Treasurer whose role is removed mid-review** | Refused at once (role re-read in the transaction), with "You no longer have the treasurer role, so nothing was changed." |
| **Homeowner** (submitter) and **members linked at submission** | Read the outcome: status, receipt number, balance, reason, notification with "ref …{last 4}" |
| **Member linked after the payment was submitted** (incl. the new owner after a sale) | Gets "A payment of {amount} made before you joined was approved. Your balance is updated." only; no "Receipt ready"; no rejection notice; sees the row as "Made before you joined" without the reason (v1.1, G-4) |
| **Admin office** (`admin`) | No payment approvals in R1: no menu, server refuses; no screenshot access |
| **Board** (`board`) | No approvals; reads the activity log. (Decision 7 (b), board notified of self-approvals, was **not chosen**) |
| **Guard** | Nothing |

### Test fixtures (invented; QE maps them to `.env`)

Same fixture set as TC-09 to TC-12 ([TC-09 fixtures](TC-09-statement-of-account-v1.md#test-fixtures-invented-qe-maps-them-to-env)). Default for this document:

| Fixture | Lot | Owner on file | Members | Default state |
|---|---|---|---|---|
| **HH-P** | Blk 5 Lot 1 | ZZ Carlo Reyes | U-CARLO, U-CARLO-2 | U-CARLO submitted ₱1,800.00 with REF-1 on Nov 27, 2026 (**PAY-1**); balance ₱1,800.00 (November 2026). **(v1.1)** Variant **PAY-1T**: same, but the reference typed as "4012 8832 1955 4" |
| **HH-CR** | Blk 6 Lot 4 | ZZ Rosa Credit | U-ROSA | Owes October and November 2026 at ₱1,800.00 each. **(v1.1)** Variant: **PAY-CR1** ₱1,800.00 and **PAY-CR2** ₱1,000.00 both pending |
| **HH-A** | Blk 2 Lot 7 | ZZ Ana Reyes → ZZ Ben Torres | U-ANA, U-BEN | Sale fixture. **(v1.1)** U-BEN's `linkedAt` is after the payment's `submittedAt` (pre-join cases) |
| **HH-F** | Blk 2 Lot 10 | ZZ Carmela Cruz | S-TREAS-HO | A pending payment submitted by S-TREAS-HO (**PAY-F**) |
| **HH-D** | Blk 7 Lot 1 | ZZ Dora Deactivated | (none at approval) | **(v1.1)** U-DORA submitted a pending payment (**PAY-D**), was then removed, and HH-D was deactivated (REQ-004 decision 9 (c): deactivation is refused while anyone is linked) |
| **HH-MT** (v1.1) | Blk 4 Lot 3 | ZZ Mark Tan | (none at approval) | S-TREAS-2 submitted ₱1,800.00 (**PAY-M**) while a member, then was removed from HH-MT |

**Receipt settings (v1.2, REQ-012 r9, ruling (e)):** every fixture seeds `config/receipt` with `title` "Official Receipt" (the emulator and staging seed; there is no built-in default, so without it every approval is refused). Variants: **CFG-BLANK** (`title` "   ", only spaces) and **CFG-NONE** (no `config/receipt` document), seeded with the Admin SDK, because `saveReceiptSettings` refuses a blank title (TC-13).

Staff: **S-TREAS** ZZ Liza Santos, **S-TREAS-2** ZZ Mark Tan, **S-TREAS-HO** ZZ Carmela Cruz (member of HH-F), **S-TREAS-REMOVED** (role removed mid-case), **S-ADMIN** ZZ Paolo Aquino, **S-BOARD**, **S-GUARD**. `counters/or`: prefix "OR-", width 5, next 93 (last issued **OR-00092**). REF-1 `4012883219554` (last 4: 9554). **No case uses today's real date** (owner standard, 2026-11-30): browser-dated cases use a controllable browser clock, server-dated cases an injected emulator clock (Emulator only), and date-dependent cases run in two time zones; dates show the arithmetic. **The REQ's Liza-as-homeowner scenario is played by S-TREAS-HO** (Carmela), so the two treasurer names in conflict messages stay distinct. Calendar used: Nov 27, 2026 and Dec 4, 2026 are Fridays; Dec 29, 2026 is a Tuesday; Jan 1, 2027 is a Friday.

### Round-trip register

Treasurer decides → household and treasurer read it back. One row per field or status value. **(v1.1)** marks a row added or changed for r7/r8.

| # | Field / status | Written where, by whom | Read back where, by whom | Cases |
|---|---|---|---|---|
| 1 | `payments.status = approved` | `decidePayment`, treasurer "Approve" | Household: payment history "Approved" (REQ-009); dashboard recent payments (REQ-015); treasurer: no longer in the queue; **read-only review "Approved · OR-00093 · by {name} on {date}" (v1.1)** | C3, C4, I3 |
| 2 | `payments.status = rejected` | `decidePayment`, treasurer "Reject payment" | Household: "Rejected: {reason}"; treasurer: no longer in the queue; **read-only review "Rejected by {name} on {date}: {reason}" (v1.1)** | D7, I7 |
| 3 | `payments.orNo` | `decidePayment` | Household: history "Approved" with OR-00093; approve toast; notification (members linked at submission only, v1.1); receipt (REQ-013) | C2, C4, C9 |
| 4 | `decidedBy`, `decidedByName`, `decidedAt` | `decidePayment` | Other treasurer: conflict message "…already approved by ZZ Liza Santos…"; read-only review outcome line (v1.1); activity log (who, when) | F3, F4, C10, I3, I7 |
| 5 | Rejection `reason` **on `payments/{id}`** (v1.1, G-1; not in `paymentPrivate`) | `decidePayment` | Every member linked at submission: history "Rejected: {reason}" and the bell; treasurer: read-only review. **Members linked later: deliberately not shown** (row "Made before you joined", no notice) | D7, D8, D20, D21, D22, I7 |
| 6 | `receipts/{orNo}` (number, payment, household, amount, payment date, issue date, received-from, lines, balance after, approved by) | `decidePayment`, same transaction | REQ-013 receipt PDF (homeowner, treasurer). In TC-12 checked at data level; the PDF is TC-13 | C6, C7, C28 |
| 7 | `counters/or.next` | `decidePayment` | Next approval's number; reconciliation (receipts run first to `next − 1`) | F6, N1 |
| 8 | `households.paidCentavos`, `balanceCentavos`, **`openBills`** (v1.1, G-2) | `decidePayment` (approve), recalculated from all bills and the new paid total | Household: statement and dashboard balance, live (REQ-009); **per-bill amounts owing derived from the paid total, never stored** (October "₱800.00 still owing"); dashboard reads `openBills` (REQ-015); treasurer: "Balance now" (v1.1) | C5, C11, C16, C24, B1 |
| 9 | `households.pendingCentavos` (− on approve **and** reject) | `decidePayment` | Household: "awaiting approval" note; **treasurer: "Also awaiting approval from this lot" = `pendingCentavos` − this payment (v1.1, G-12)** | C12, D9, B11, B12 |
| 10 | `monthlyTotals/{period}.duesCentavos` (approval date, Manila); **approval refused if `closed`; reject neither reads nor writes it** (v1.1, G-8) | `decidePayment` | Collections by month (REQ-023, R2). In R1 checked at data level | C13, F13, F14, F15, D23 |
| 11 | `paymentRefs/{ref}` deleted on reject | `decidePayment` | `submitPayment` accepts the same reference again (REQ-010) | E1, E2, E7 |
| 12 | Notification per linked member (approved / rejected), **REQ-011 catalogue text; "made before you joined" approval variant for members linked after submission; no rejection notice to them** (v1.1, G-3, G-4) | `decidePayment`, same transaction | Each member's bell (REQ-011) | C9, D10, D21, H4, H7 |
| 13 | `auditLog` `payment.approved` / `payment.rejected` (ids, receipt number) | `decidePayment` | Board, treasurer: activity log (REQ-006) | C10, D11 |
| 14 | Queue marker "Needs another treasurer" (**own household of a treasurer, from 12:00 AM Manila on the third working day after the submission day; Monday to Friday; holidays not excluded**, v1.1, G-16) | Worked out on the list from `submittedAt` and the household | Every treasurer: Approvals list | G4, G12, G13, G14, G16 |
| 15 | `paymentPrivate.qrUploadId` (from REQ-010) | `submitPayment` | Treasurer: "Paid using the QR code replaced on {date}" | B4, B5 |
| 16 | `paymentPrivate.receivedFromName` (from REQ-010) | `submitPayment` at submission | `receipts/{orNo}` received-from; receipt PDF (REQ-013); **treasurer: review "Received from on the receipt: {name}" (v1.1, REQ-013 decision 8 (a))** | C7, H3, B15, B16 |
| 17 | **`payments.updatedAt`** (v1.1, G-15) | Every payment writer (`submitPayment`, `decidePayment`, `voidReceipt`, receipt-file mirror) | `decidePayment` check 4 against the screen's `seenUpdatedAt`: "This payment changed since you opened it…" | F8, F16 |
| 18 | **Reference as typed** and its normalised form (v1.1, G-10) | `submitPayment` | Treasurer: card "Ref 4012 8832 1955 4" and review; "Copy" copies "4012883219554" | A3, B13, B14 |
| 19 | **`voidedByName`** (v1.1, G-6) | `voidReceipt` (REQ-014) | Treasurer: conflict "approved and then voided by {name}"; read-only review "Void · … by {name}" | F9, F17, I8 |
| 20 | **`payments.kind`** (v1.1, G-7) | `submitPayment` (always `dues` in R1) | Queue and badge list `dues` only; `decidePayment` refuses others; review route shows "This payment can't be found." | H2, H5, I10 |
| 21 | **Bills** (v1.1, G-2) | **Deliberately never written** by `decidePayment` | n/a: proven by a data check that no bill changes | C23 |
| 22 | **`paymentRefs/{ref}` kept on approve** (v1.1 review) | `decidePayment` leaves it unchanged | `submitPayment` refuses the same reference again (REQ-010, TC-10-C1) | E4 |
| 23 | **`paymentRefs/{ref}` kept on void** (v1.1 review) | `voidReceipt` (REQ-014) never deletes it | `submitPayment` refuses the same reference again (TC-10-C5) | E5 |
| 24 | **`households.oldestUnpaidDue`** (v1.2, REQ-046 decision 12) | `decidePayment` (approve), from the same `summariseOpenBills()` call as `openBills`, same transaction | **Deliberately not shown in R1:** first read by REQ-018's delinquent list (R2), accepted in REQ-046 decision 12 and Sol Arch's risk checklist ("written in R1, read first in R2"). In R1 checked at data level | C32, C33 |
| 25 | **`config/receipt.title`** (v1.2, Q25) | `saveReceiptSettings`, treasurer in Settings (REQ-013, TC-13) | `decidePayment` check 4a (approval refused when blank) and the receipt snapshot (TC-13); treasurer: Approvals-page notice when blank or missing | C29, C30, C31, A12, A13, D24 |

No read-back cell is empty.

### Payment status: enumeration for `decidePayment`

Rule under test: a payment can be decided only while `pending` and `kind == dues`; the checks run in the order (1) role / not member / not submitter, (2) same caller's same decision → return the existing result, (3) not pending → conflict with status and name, (4) changed since opened → refuse, (5) decide (approve also refused if the month is closed or the range exhausted). One row per prior state; **refused** cells are cases too, and every refused cell in the approved, rejected and voided rows names its case. **(v1.1)** marks changed rows or cells; the columns were regrouped in the v1.1 review (P-MF-1) so each cell matches its header.

| Prior state ↓ / request → | Approve / Reject — other treasurer | Approve / Reject — same decider (same decision \| other decision) | Approve or reject by the household's own treasurer / submitter | Approve or reject by admin, board, guard, homeowner, removed treasurer |
|---|---|---|---|---|
| **pending, `kind: dues`** | Approve: approved, next OR (C1–C13) · Reject: rejected, ref freed (D7–D12) | n/a (not yet decided) | **Refused** (G1, G2, G3, G11) | **Refused** (G6–G9) |
| **pending, changed since the screen loaded** (`seenUpdatedAt` differs) | Approve: **refused** "This payment changed since you opened it. Check it again, then decide.", review reloads (F8) · Reject: **refused**, same copy (F16) (v1.1) | n/a | Refused, step 1 runs first (as G2, G3) | Refused, step 1 runs first (as G6–G9) |
| **pending, `kind` not `dues`** (seeded) (v1.1) | Approve and reject: **refused**, nothing changes (H2) | n/a | Refused | Refused |
| **pending, household deactivated** (nobody linked, v1.1) | Approve: approved as usual, OR issued, no notification (H1) · Reject: rejected as usual (H1 variant; toast NG-4) | n/a | Refused | Refused |
| **pending, month of approval closed** (`monthlyTotals.closed`) (v1.1) | Approve: **refused** "Couldn't approve. The month has just closed. Try again." (F13); retry in the new month approved (F14) · Reject: **rejected as usual**, no monthly total read or written (D23) | n/a | Refused | Refused |
| **pending, `next == rangeEnd`** (last number in the range) (v1.1 review) | Approve: approved with the last number (F22) · Reject: as usual | n/a | Refused | Refused |
| **pending, receipt title blank or `config/receipt` missing** (v1.2, Q25; check 4a, after checks 1 to 4) | Approve: **refused** "Couldn't approve. Add a receipt title in Settings before approving.", nothing written, no number used (C29, C30); after a title is saved, approved with the next number (C31) · Reject: **rejected as usual** (D24) | Approve repeat of a completed approval: the original OR returned, not the title refusal (F23) | Refused at check 1 | Refused at check 1 |
| **approved by another treasurer, receipt title now blank** (v1.2) | Approve: the conflict "already approved by {name}", not the title refusal (F24) | — | — | — |
| **pending, receipt range exhausted** (`next > rangeEnd`, REQ-013) | Approve: **refused**, nothing written (F11) · Reject: rejected as usual (F11 variant) | n/a | Refused | Refused |
| **pending, approve and reject arrive at once** (v1.1 review) | Exactly one outcome (F20) | n/a | — | — |
| **approved** | Approve or reject: conflict "This payment was already approved by {name}. Nothing was changed." (F3, F3 variant) | Same (approve): **same OR returned, nothing written** (F2, F5) \| Other (reject): "You already approved this payment as OR-00093. Nothing was changed." (F1) | **Refused** at step 1, before the repeat check (G18; F19 variant: approver since linked to the lot) | **Refused** at step 1 (F19: the approver's role removed, retry gets no success toast; G19) |
| **rejected** | Approve or reject: conflict "This payment was rejected by {name} while you had it open. Nothing was changed." (F4, F4 variant) | Same (reject): **same result returned, nothing written** (F5 variant) \| Other (approve): **refused**, nothing written (F18; copy NG-6) | **Refused** (G18) | **Refused** (G19) |
| **voided** (REQ-014) (v1.1) | Approve or reject: conflict "This payment was approved and then voided by {name}. Nothing was changed." (F9, F9 variant) | Original approver, approve: same voided conflict, **not** the success toast (F17) \| Original approver, reject: same voided conflict (F21) | **Refused** (G18) | **Refused** (G19) |

### Review route: what opens, by state (v1.1, G-18)

| Payment at `#/approvals/payments/{id}` | Treasurer sees | Cases |
|---|---|---|
| pending, decidable | Review with Approve and Reject | B1, I2 |
| pending, own household / own submission | Review with the note in place of the buttons | G1, G11 |
| approved | Read-only: "Approved · OR-00093 · by ZZ Liza Santos on Nov 28, 2026", REQ-014's "Void", no Approve / Reject, "Back to payments to approve" | I3, I12 |
| rejected | Read-only: "Rejected by {name} on {date}: {reason}", no Void, back link | I7, I12 |
| voided | Read-only: "Void · {OR no.} · by {name} on {date}: {reason}", no Void, back link | I8, I12 |
| unknown id | "This payment can't be found." with "Back to payments to approve" | I9 |
| `kind` not `dues` | "This payment can't be found." with the back link | I10 |

---

## Test plan

### 1. Smoke

**Smoke additions for QE** (unchanged in v1.1; the read-only review is reached only by deep link and isn't a new screen for the standing pass):

1. A treasurer sees **Approvals** in the menu with a numeric badge, opens it, and sees "Payments to approve · Check each reference number in the collection account before you approve." with the pending list or the empty message.
2. Opening one pending payment shows the review screen with the screenshot area, the details and **Approve** / **Reject**.
3. An admin office account has **no** payment approvals in its menu.

### 2. Acceptance

Every Gherkin scenario in REQ-012 r8 maps to at least one case. **(v1.1)** marks scenarios added in r7/r8.

| REQ-012 scenario | Cases |
|---|---|
| The treasurer sees what is waiting | A1, A2, A3 |
| The badge counts every pending payment and refreshes after each decision (v1.1, G-9) | A10, A6, A9 |
| The reference number is shown as the homeowner typed it (v1.1, G-10) | A3, B13, B14 |
| The review shows the balance now and any other money waiting (v1.1, G-12) | B1, B11, B12 |
| The list can't load (v1.1, G-11) | A7, A11 |
| Approve a payment | C1, C2, C3, C4, C5, C9, C10 |
| "Approve and next" skips payments the treasurer can't decide (v1.1, G-13) | C25, C26, C27 |
| A member who joined after the payment gets a notice without its details (v1.1, G-4) | H4, H6, H7 |
| Nobody who joined after a payment is told it was rejected (v1.1, G-4) | D21 |
| A partial payment is applied to the oldest bill | C14, C15, C16, C23 |
| The lot is sold while the payment is pending | H3, B16 |
| The same treasurer acts on a stale screen | F1, F18 (v1.1 review) |
| Pressing Approve twice issues one receipt | F2 |
| Two treasurers approve the same payment at once | F3, F6 |
| A payment rejected by someone else while it was open | F4, F20 (v1.1 review: approve and reject at once) |
| A payment voided while it was open (v1.1, G-6) | F9, F17, F21 |
| The payment changed since it was opened (v1.1, G-15) | F8, F16 |
| Approving at the moment a month closes (v1.1, G-8) | F13, F14 |
| Rejecting is not affected by a closed month (v1.1, G-8) | D23 |
| Receipt numbers have no gaps | F7, N1, F22 |
| A dropped connection does not issue a second receipt | F5 |
| Rejecting needs a reason | D1, D2, D7, D8, D9, D10, D11, D12 |
| A payment submitted by mistake (v1.1, G-14) | D2, D19, E7 |
| The rejection can't be saved (v1.1, G-11) | L2 |
| Other reason, typed | D3, D4 |
| A typed rejection reason is not lost | D13, D14, D15 |
| A rejected reference number can be submitted again | E1 |
| The treasurer can't approve their own household's payment | G1, G2 |
| A treasurer can't decide a payment they submitted (v1.1, TC-14 G-9) | G11, G3 |
| The treasurer's own household's payment waits for another treasurer (v1.1, decision 7 (a)) | G10, G5 |
| The treasurer's own household's payment waits too long (decision 7) | G4, G16 |
| Working days are Monday to Friday, Manila time (v1.1, G-16) | G4, G12, G13, G14 |
| The treasurer role is removed while a payment is open (**r9 changed**: sign-in page with "Your access has changed. Sign in again.") | G6, G15, F19, G17 |
| **(v1.2, r9)** Approval is refused while the receipt title is blank (Q25) | C29, C30, C31, F23, F24 |
| **(v1.2, r9)** Rejecting works while the receipt title is blank (Q25) | D24 |
| **(v1.2, r9)** The Approvals page says when the receipt title is missing (ruling (e)) | A12, A13 |
| **(v1.2, r9)** Approval keeps the oldest unpaid due date in step (REQ-046 decision 12) | C32, C33 |
| Opening a payment that is no longer pending (v1.1, G-18) | I3, I7, I8, I11, I12 |
| A payment from a deactivated household | H1 |
| Only dues payments in R1 (v1.1: reject refused too, G-7) | H2, H5 |
| Admin office staff can't approve payments | G7, G8 |
| Nothing waiting | A4 |
| The list is loading | A5 |
| The screenshot won't load | B6, B7 |
| The save fails | L1 |

Not a Gherkin scenario but in r9 Data changes (v1.2): a refused blank-title approval is logged as a warning (C34); the reservation is found through `refKey()` (E8). Not a Gherkin scenario but in r7 Clarifications / Data changes: unknown id or non-dues id (I9, I10); "Balance now" in credit (B18, NG-3); decided payments refused at check 1 for non-deciders (G18, G19); "Received from on the receipt" (B15); bills never written and `openBills` recalculated (C23, C24); credit shown in each screen's own copy (C21, C22); reason on the payment summary (D20).

### 3. Regression

- **`shared/domain/ledger.js` `allocate()`** is shared with REQ-009 (statement), REQ-014 (void) and REQ-018 (R2). **v1.1:** G-2 is settled: no per-bill paid amounts anywhere; `decidePayment` runs `allocate` twice (paid total before and after) and the receipt's lines are the difference. Re-run every ledger suite, TC-09 blocks A–C (per-bill amounts derived from the paid total) and TC-14's void recalculation (same helper, opposite direction). TC-12-C14, C16, C23, C28 and TC-09-A6 must agree.
- **Household totals** feed the statement (TC-09 B, F), the dashboard (REQ-015, now also `openBills`) and the directory. Re-run TC-09-F1 (live balance), S3 (reconciliation) and TC-15's balance, credit and "awaiting approval" tiles.
- **Receipt series** (`counters/or`) is shared with REQ-013 (PDF, `rangeEnd`, and the r6 **95% range warning line on the approval toast**, TC-13 G-4: C2's toast gains a line near the end of a range) and REQ-014 (void never reuses a number). Re-run TC-13's numbering, range and warning cases and TC-14's "number never reused".
- **`paymentRefs`** delete on reject is the other half of REQ-010's reservation; re-run TC-10 block C, especially C4 (reuse after reject) and C5 (void stays used).
- **Notifications** (TC-11 C4, C5, D1, G3 and REQ-011 r5's pre-join rows): approval and rejection go to current members only; members linked after submission get the variant or nothing. TC-13's "Receipt ready" recipient rule is the same split (H6).
- **"Made before you joined"** (REQ-009 r5, REQ-010 decision 3 (b), REQ-015 r5): the reason now lives on `payments/{id}`, readable by every member, and the screen hides it on pre-join rows. Re-run TC-09's pre-join row cases and TC-15's shared payment row.
- **Roles (TC-02)**: Approvals hidden for admin and board; `decidePayment` and rules refuse them; stale-token removal (L-004: G6, F19, G17); the sign-in page with "Your access has changed. Sign in again." within a minute (G15, one test with TC-02-I17; v1.2).
- **Activity log (TC-06)**: new actions `payment.approved` / `payment.rejected`, ids only, no reason.
- **Household deactivation (TC-03 block H, TC-04 J19–J20)**: decision 9 (c) means a deactivated household has nobody linked, so a decision on its pending payment notifies nobody (H1, NG-4).
- **Shared reject dialog**: "the same reject dialog shape later serves bookings and vehicles", and REQ-014's void dialog reuses it. The mock-up's vehicle rejection (VEH-02) uses the existing modal; if Dev builds a shared component, re-run VEH-02, NAV-06 and TC-14's void dialog cases.
- **Open defect DEF-001**.
- **(v1.2) `config/receipt` (REQ-013 r8)** is a new document shared by three readers: `decidePayment` (check 4a and the snapshot), the Approvals-page notice, and the Settings receipt card that writes it through `saveReceiptSettings`. Re-run TC-13's receipt-settings cases (save, refusal, read rule) and TC-13-A17/A18 (title in force at issue). The emulator and staging seed must hold a title, or every approval case fails for the wrong reason (ruling (e)).
- **(v1.2) `summariseOpenBills()`** now returns `openBills` and `oldestUnpaidDue` for six writers (billing run, `billHousehold`, opening load, `decidePayment`, `voidReceipt`, REQ-046 corrections). Re-run C24, TC-14's void recalculation, TC-15's tile and alert cases and TC-46's household-totals cases. TC-15 owns the helper's own unit cases (cancelled bills excluded, null when nothing is open); this plan owns only `decidePayment`'s wiring (C32, C33).
- **(v1.2) Role removal (REQ-002 r5)**: the forced token refresh now ends on the sign-in page. Re-run G15 with TC-02-I3.
- **(v1.2) `refKey()` (REQ-010 r10)** is shared by `submitPayment`, `decidePayment` and `reinstatePayment`; re-run TC-10 block C with E-block.

**Existing specs and screens QE should re-run:** `smoke.spec.js` SMK-admin-nav and SMK-admin-* (menu changes for treasurer vs admin), `navigation.spec.js` NAV-03, NAV-04 (reload keeps the screen; here the review route), NAV-05, NAV-06 (Escape: the reject dialog must **not** close once a reason is typed), NAV-07/08; `vehicle-registration.spec.js` VEH-02 if the reject dialog is shared; TC-09 A–C, F and pre-join rows; TC-10 C; TC-11 C–D and pre-join rows; TC-13 numbering, range warning and "Receipt ready" recipients; TC-14 void; TC-15 balance and payment rows.

**Not affected:** sign-in methods (TC-01), invitations (TC-04 B–I), billing run creation of bills (TC-08) other than reading bills, announcements (TC-16, TC-17) except the K7 pop-up interaction.

### Known failure patterns, checked

| Pattern | Applies? | Cases |
|---|---|---|
| Copy promises what the code doesn't do | Yes: "Receipt OR-00093 issued", "{lot} has been notified in the portal" (false for a household with nobody linked: NG-4), "Nothing was changed", "Nothing was approved", "Nothing was rejected", "Your balance is updated" | C2, D12, F1, L1, L2, H1, H4 |
| A value written for one role, never shown back | Yes: `decidedByName`, `voidedByName`, reason, `orNo`, `monthlyTotals`, `qrUploadId`, `receivedFromName`, `updatedAt` | Register rows 4, 5, 10, 15, 16, 17, 19 |
| Status-gated rule checked for one transition only | Yes, the core rule; v1.1 adds voided-by-the-same-approver (approve and reject), changed-since-opened for reject, a decider reversing her own decision, and check 1 before check 2 | Enumeration table; F-block, H-block, F16, F17, F18, F19, F21, G18, G19 |
| Same concept, different word on another screen | Yes: "Rejected: {reason}" on history, dashboard and read-only review; notification "wasn't approved" (REQ-011 catalogue); credit in each screen's copy of record | M1, M3, C21, C22 |
| Dates computed in UTC where the user means local | Yes: approval month for monthly totals, the third working day from 12:00 AM Manila, date submitted. Every such case runs in two time zones (owner standard) | C13, F13, F14, F15, D23, G4, G12, G13, G14 |
| A derived figure doesn't refresh after a related write | Yes: menu badge (count query, not live), queue, household balance, `openBills`, pending note, "Also awaiting approval" | A6, A9, C5, C12, C24, B12 |
| Zero and "not set" look the same | Yes: empty queue vs failed load; credit vs ₱0.00; "Also awaiting approval" hidden at ₱0.00; **(v1.2)** a title of only spaces vs no `config/receipt` at all (both refuse); `oldestUnpaidDue` null vs a date | A4, A7, C17, C21, C22, B1, C29, C33 |
| A write silently refused by security rules | Yes: assert every refusal; **(v1.2)** a blank-title approval is refused with its own copy and nothing written | G-block, H2, N2, G17, C29 |
| Double-tap / two devices create duplicates | Yes, the core risk (R-2); F6 and F7 carry the CS-8 negative control | F2, F3, F5, F6, F7, F20 |
| Stale reference | Yes: decided or voided by another while open; changed since opened; role removed (incl. a still-valid token); household deactivated; sold while pending | F1, F4, F8, F9, F16, F17, F18, F19, F21, G6, G17, H1, H3 |
| Backdrop click loses work or leaves stale state | Yes: reject dialog; failed reject keeps the reason | D13, D14, L2 |
| A modal appearing mid-flow blocks the next action | Yes: important announcement pop-up during review | K7 |
| Assumed SDK/network behaviour baked into a case | Yes: dropped connection, `sessionStorage` across app switch, badge refresh timing | F5, D15, A9 (assumptions marked) |
| Data leaking across households or roles | Yes: screenshot to admin, non-uploading members and a removed treasurer; "ref …" and OR number to a member who joined later; reason in the log; the reason readable through the SDK by a later member (NG-7) | B8, B9, B17, G17, C10, H4, H6, D21, D22 |

### Scenario list by mandatory type

- **Negative** (v1.2 adds: approval with a blank or missing receipt title, C29; the title refusal never hides a repeat or a conflict, F23, F24): own household, own submission, admin, board, guard, homeowner, removed role, signed out; not pending (approved, rejected, voided); changed since opened (approve and reject); non-dues kind (approve and reject, not listed); closed month; exhausted range; reject without a reason; "Other" empty; direct client writes (households, notifications, audit log, `paymentPrivate`, decision fields, screenshots); unknown id; load failure; reject failure; a decider reversing her own decision; a removed treasurer with a valid token. G-block, F-block (incl. F9, F13, F18, F19, F21), H2, H5, D1, D3, N2, I9, I10, A7, L2, G17–G19.
- **Boundary** (v1.2 adds: a title of only spaces, C29; the approval that clears the last open bill sets `oldestUnpaidDue` to null, C33): first and last receipt in a range (`next == rangeEnd` succeeds, F22; past it refused, F11); approve and reject at the same instant (F20); 200 approvals gap-free; reason 200 vs 201 characters; the marker at 11:59:59 PM Tuesday vs 12:00 AM Wednesday Manila, a weekend submission, a holiday and the year end; approval at 23:59:59 vs 00:00:00 Manila on the last day of the month; partial, exact, over-payment and a second partial allocation; last pending payment approved; only undecidable payments left; "Also awaiting approval" at ₱0.00. F7, F11, D5, G4, G12, G13, G14, F15, C14–C17, C28, A8, C27, B1, B12.
- **Usability** (v1.2 adds: the Approvals-page notice tells the treasurer what to fix before pressing Approve, A12; the refusal says where to go, C30): cards at 375 px with one Review button; screenshot above details on phone, side by side on desktop; Approve and Reject within thumb reach and ≥ 44 px; alt text; full-size screenshot by keyboard; "Copy" as a real button; reject dialog focus in and back; live-region toast; in-flight labels announced; stable layout; error messages that say what to do. K-block, A7, L1, L2.
- **Navigation** (v1.2 changes: role removed → sign-in page, G15): Approvals from the menu with the badge; review route with the payment id and reload; Back to the list; after approve the next decidable payment opens; after the last, the list or the empty state; read-only review of decided payments with "Back to payments to approve"; unknown id; admin and board can't reach Approvals by URL; treasurer-who-is-homeowner switch; notification "payment submitted" lands here. I-block, C3, C25–C27, G15.

---

## Layer legend (QE)

QE set each live case's **Layer** at triage on 2026-12-07, against TC-12 v1.1 (owner-approved 2026-12-07, REQ-012 r8, SA-001 r6 Final). QE changed only the **Layer** field of the 167 live cases, plus one Tags addition on G4 (QE triage, finding 2). The retired F10's Layer field now reads `n/a (retired)`, and three change-log lines that quoted the placeholder were reworded (finding 1). The reasons, the Unit list for Dev, the locator contract, the spec list, the automation order and the findings are in **QE triage** at the end. The rows, with each case's status (Planned, Blocked, NG-n part held, *provisional*), are in [COVERAGE-MAP.md](COVERAGE-MAP.md).

| Layer | Meaning here | Owner |
|---|---|---|
| **Unit** | Vitest on a plain module (no DOM, no Firebase, no network, no clock read): oldest-first allocation and receipt lines (`ledger.js`), the Manila month of an instant, the working-day marker, REQ-012's check order, the review and queue presenters, "Approve and next", the reject form, the reason draft, in-flight guards behind an injected port, and decision copy | Dev writes, QE reviews |
| **API** | The Auth, Firestore, Functions and Storage emulators, called directly: the `decidePayment` callable, `@firebase/rules-unit-testing` for rules and Storage, the app's own list and count queries run as a signed-in treasurer, and Admin SDK reads of function-only documents (`receipts`, `counters/or`, `monthlyTotals`, `notifications`, `auditLog`, `paymentRefs`). No browser. *Emulator only* cases use Dev's injectable server clock and the fault-injection hook | QE |
| **UI** | Playwright against the emulator-backed app: what only a browser shows (screens, focus, dialogs, clipboard, 375 px), plus the wiring from a click to `decidePayment`. *(mobile)* rows run in the `mobile` project. *exclusive* rows assert a project-wide count | QE |
| **Journey** | One end-to-end happy path for the pay-dues flow, crossing layers on purpose: the homeowner submits → the treasurer approves → the household reads "Approved" with OR-00093 (C4) | QE |
| **Manual** | A real phone or an exploratory charter | QE |

**Money and numbers are asserted at data level** (Admin SDK reads of `receipts`, `counters/or`, `households`, `monthlyTotals`). UI tests check only that a figure is *shown*. **No notification or message ever leaves the emulator**: notifications are in-app documents, asserted as written. **Time:** no case reads the real date. Exact boundaries (Manila midnight, the third working day, the month edge) are proven at Unit with `now` passed in, under `TZ=Asia/Manila`, `TZ=UTC` and `TZ=America/Los_Angeles`. *Emulator only* API cases set the injected server clock, with the functions emulator process run in Asia/Manila and again in UTC. G4, the one browser-clock case, uses Playwright's fixed clock in three `timezoneId`s.

---

## A. Queue

#### TC-12-A1: The menu badge shows the number of pending payments, the same as the list
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** (v1.1: G-9)
- **Setup:** 3 pending dues payments project-wide (one of them PAY-F).
- **Expected:** "Approvals" in the menu shows "3", and the list shows 3 payments.
- **Lane:** exclusive — asserts the project-wide pending count.
- **Don't assert:** —

#### TC-12-A2: Pending payments are listed oldest first
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** Three payments submitted Nov 25, Nov 27 and Dec 1, 2026.
- **Expected:** Listed Nov 25, Nov 27, Dec 1.
- **Don't assert:** —

#### TC-12-A3: Each card shows the lot, amount, reference number as typed and date submitted
**Priority** P1 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-10)
- **Setup:** PAY-1T (reference typed "4012 8832 1955 4").
- **Expected:** "Blk 5 Lot 1 · ₱1,800.00 · Ref 4012 8832 1955 4 · Submitted Nov 27, 2026 · Review" (full reference, as typed, for the treasurer).
- **Don't assert:** —

#### TC-12-A4: No pending payments shows the empty message
**Priority** P1 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "All payments are reviewed. New ones appear here as homeowners submit them."; the badge shows no number.
- **Lane:** exclusive — asserts that no payment is pending project-wide.
- **Don't assert:** —

#### TC-12-A5: On a slow connection, placeholder rows show, never a blank page
**Priority** P2 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: throttled network
- **Expected:** Placeholder rows until the list arrives; never the empty message while loading.
- **Don't assert:** —

#### TC-12-A6: The badge and list go down after the treasurer's own decision, without a reload
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-9)
- **Setup:** 3 pending.
- **Action:** Approve one of three.
- **Expected:** The badge reads "2" without a reload (the count is re-run after each decision); the list shows 2.
- **Lane:** exclusive — asserts the project-wide pending count.
- **Don't assert:** another treasurer's session (A9).

#### TC-12-A7: A list load failure says so and offers "Try again", never "All payments are reviewed"
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-11) · Staging note: list query forced to fail, or connection cut
- **Expected:** "Couldn't load the payments. Check your connection and try again." with a "Try again" button; the empty message is not shown.
- **Don't assert:** —

#### TC-12-A8: Approving the last pending payment shows the empty message
**Priority** P2 · **Type** Boundary · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** One pending payment.
- **Action:** Approve it.
- **Expected:** The toast, then the empty message (no "next payment" error).
- **Don't assert:** —

#### TC-12-A9: Another treasurer's badge catches up on their next page change
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** S-TREAS decides; S-TREAS-2 has the portal open. **Tags:** (v1.1: r7, G-9) · Staging note: two sessions · Assumption: the badge is a count query run on menu load, page change and after one's own decision, not a live listener
- **Setup:** 3 pending; both badges read "3".
- **Action:** S-TREAS approves one; S-TREAS-2 then moves to another page.
- **Expected:** After the page change, S-TREAS-2's badge reads "2".
- **Lane:** exclusive — asserts the project-wide pending count.
- **Don't assert:** whether S-TREAS-2's badge changes before a page change (not a live listener; neither outcome is promised).

#### TC-12-A10: A treasurer's badge counts her own household's payment, which she can't decide
**Priority** P1 · **Type** Boundary · **Layer** API · **Writes** No
**Role:** S-TREAS-HO. **Tags:** (v1.1: r7, G-9)
- **Setup:** 3 pending dues payments, one of them PAY-F (her household).
- **Expected:** Her badge reads "3", equal to the list, which includes PAY-F.
- **Lane:** exclusive — asserts the project-wide pending count.
- **Don't assert:** the marker (G4).

#### TC-12-A11: "Try again" after a load failure loads the list
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r7, G-11) · Staging note: failure removed before the retry
- **Setup:** As A7.
- **Action:** Restore the connection; press "Try again".
- **Expected:** The pending list (or the empty message, if none) replaces the error; no reload of the whole page needed.
- **Don't assert:** —

#### TC-12-A12: With no receipt title saved, the Approvals page says so above the list
**Priority** P1 · **Type** Usability · **Layer** TBD · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** (v1.2: REQ-012 r9, Sol Arch ruling (e), should-fix 2) · Two runs: CFG-BLANK and CFG-NONE
**Lane:** exclusive — writes `config/receipt` (blank, missing or saved), which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Setup:** PAY-1 pending; `config/receipt` per variant.
- **Action:** Open Approvals.
- **Expected:** "Add a receipt title in Settings before approving payments." shows above the list of payments; the list shows PAY-1; opening PAY-1 and pressing "Reject" still works (the dialog opens).
- **Don't assert:** the notice's styling or whether it links to Settings (not in the copy of record). Approval's own refusal: C29, C30.

#### TC-12-A13: Once a receipt title is saved, the Approvals notice is gone the next time the page opens
**Priority** P2 · **Type** Navigation · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (v1.2: REQ-012 r9, ruling (e))
**Lane:** exclusive — writes `config/receipt` (blank, missing or saved), which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Setup:** As A12 (CFG-NONE); notice showing.
- **Action:** Go to Settings, save the receipt title "Official Receipt" on the receipt card (TC-13 owns the save), then open Approvals again.
- **Expected:** No "Add a receipt title…" notice; the list is unchanged.
- **Don't assert:** that the notice disappears without reopening the page (REQ-012 reads `config/receipt` once when the page opens).

## B. Review screen

#### TC-12-B1: The review shows lot, submitter, amount, reference, date paid and "Balance now"
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-12)
- **Setup:** PAY-1, the only pending payment of HH-P.
- **Expected:** "Lot Blk 5 Lot 1 · Submitted by {U-CARLO's name} · Amount ₱1,800.00 · Reference number 4012883219554 · Copy · Date paid Nov 27, 2026 · Balance now ₱1,800.00"; **no** "Also awaiting approval from this lot" line (nothing else pending, ₱0.00 is not shown).
- **Don't assert:** the "Received from" line (B15).

#### TC-12-B2: The screenshot is shown with its alt text and opens full size by keyboard
**Priority** P1 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Alt text "Payment screenshot from Blk 5 Lot 1, submitted Nov 27, 2026"; Enter on it opens it full size; Escape closes the full view.
- **Don't assert:** —

#### TC-12-B3: The submitter's name shows, not the owner on file, when a family member submitted
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** U-CARLO-2 submitted.
- **Expected:** "Submitted by" shows U-CARLO-2's name; the receipt name (C7) still uses the owner on file.
- **Don't assert:** —

#### TC-12-B4: A payment made with a replaced QR shows "Paid using the QR code replaced on {date}"
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** The payment's `qrUploadId` is the QR replaced on Dec 2, 2026 (TC-10-I3).
- **Expected:** "Paid using the QR code replaced on Dec 2, 2026".
- **Don't assert:** —

#### TC-12-B5: A payment made with the current QR shows no "replaced" line
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** No such line.
- **Don't assert:** —

#### TC-12-B6: A screenshot that won't load says so in its area
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: Storage object missing or read blocked
- **Expected:** "Couldn't load the screenshot. Try again." in the screenshot area, which keeps its height.
- **Don't assert:** —

#### TC-12-B7: Approve and Reject still work when the screenshot won't load
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** As B6.
- **Action:** Approve.
- **Expected:** Approved as usual with a receipt number.
- **Don't assert:** —

#### TC-12-B8: The admin office can't open a payment screenshot
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** S-ADMIN. **Tags:** Working default (Q24): confirm with DPO (v1.2: was Blocked — DPO; pending, not blocking) · (v1.1: SA-001's Storage row still lists admin for `proofs/…`; REQ-010 r6 and decision 6 say treasurer-role holders only; v1.2: SA-001 r7 follow-up corrects both the Storage row and §8.2)
- **Expected:** Storage refuses S-ADMIN's read of `proofs/HH-P/{PAY-1}.jpg`; no screen offers it.
- **Don't assert:** —

#### TC-12-B9: Board and guard can't open a payment screenshot
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** S-BOARD, S-GUARD. **Tags:** —
- **Expected:** Storage refuses both.
- **Don't assert:** —

#### TC-12-B10: Every treasurer can open the screenshot, including a second treasurer
**Priority** P2 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** S-TREAS, S-TREAS-2. **Tags:** —
- **Expected:** Both can read it.
- **Don't assert:** —

#### TC-12-B11: With other money pending from the lot, the review shows "Balance now" and "Also awaiting approval from this lot"
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r7, G-12)
- **Setup:** HH-CR balance ₱3,600.00; PAY-CR1 (₱1,800.00) and PAY-CR2 (₱1,000.00) pending.
- **Action:** Open PAY-CR1.
- **Expected:** "Balance now ₱3,600.00"; "Also awaiting approval from this lot: ₱1,000.00".
- **Don't assert:** layout of the two lines.

#### TC-12-B12: "Also awaiting approval" leaves out the payment being reviewed
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r7, G-12)
- **Setup:** As B11.
- **Action:** Open PAY-CR2 instead.
- **Expected:** "Also awaiting approval from this lot: ₱1,800.00" (`pendingCentavos` 280000 minus this payment's 100000); "Balance now" still ₱3,600.00.
- **Don't assert:** —

#### TC-12-B13: The review shows the reference number as the homeowner typed it
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r7, G-10)
- **Setup:** PAY-1T.
- **Expected:** "Reference number 4012 8832 1955 4" (spaces kept, matching the screenshot).
- **Don't assert:** —

#### TC-12-B14: "Copy" copies the reference without spaces or dashes
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r7, G-10) · Staging note: clipboard permission granted in the browser
- **Setup:** PAY-1T.
- **Action:** Press "Copy" next to the reference.
- **Expected:** The clipboard holds "4012883219554".
- **Don't assert:** any "Copied" confirmation (not in the copy of record).

#### TC-12-B15: The review shows "Received from on the receipt" from the name copied at submission
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r8, REQ-013 decision 8 (a)) · Provisional — SA-001 follow-up: `paymentPrivate.receivedFromName`
- **Setup:** PAY-1; `paymentPrivate/PAY-1.receivedFromName` "ZZ Carlo Reyes"; U-CARLO-2 submitted it (so the submitter's name differs).
- **Expected:** "Received from on the receipt: ZZ Carlo Reyes", not U-CARLO-2's account name.
- **Don't assert:** —

#### TC-12-B16: After a sale while pending, the review shows the earlier owner's name, so it can be caught
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** No
**Role:** Treasurer; Admin office changed the owner. **Tags:** (v1.1: r8, REQ-013 decision 8 (a))
- **Setup:** HH-A payment submitted with owner on file "ZZ Ana Reyes"; owner changed to "ZZ Ben Torres" before review.
- **Expected:** "Received from on the receipt: ZZ Ana Reyes" (what the receipt will print, H3), not "ZZ Ben Torres".
- **Don't assert:** what the treasurer then does (REQ-013's process: reject with "Other").

#### TC-12-B17: A household member who didn't upload the screenshot can't open it
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-CARLO-2 (member of HH-P; U-CARLO uploaded). **Tags:** (v1.1: decision 6, a v1 omission) · Working default (Q24): confirm with DPO (v1.2: was Blocked — DPO; pending, not blocking) · Cross-reference TC-10-K3 (REQ-010 owns the Storage rule; run once, report both)
- **Expected:** Storage refuses U-CARLO-2's read of `proofs/HH-P/{PAY-1}.jpg`; U-CARLO's own read is allowed.
- **Don't assert:** the household screen (TC-09, TC-10).

#### TC-12-B18: "Balance now" for a lot in credit doesn't read as money owed
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1 review, peer should-fix) · NG-3
- **Setup:** HH-P with `balanceCentavos` −180000 (₱1,800.00 credit after C17) and a new pending ₱1,800.00 payment.
- **Action:** Open the new payment.
- **Expected:** "Balance now" is shown and does not read "₱1,800.00" as an amount owed (no bare positive figure); the review still offers Approve and Reject.
- **Don't assert:** the wording for credit ("₱0.00" plus "₱1,800.00 credit", "₱1,800.00 credit" or "−₱1,800.00"): NG-3.

## C. Approve

#### TC-12-C1: "Approve" reads "Approving…" and is disabled until the save finishes
**Priority** P1 · **Type** UI/UX · **Layer** Unit · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** Staging note: slow function
- **Expected:** While in flight, Approve reads "Approving…" and both buttons are disabled.
- **Don't assert:** —

#### TC-12-C2: Approving shows the toast naming the receipt number and lot
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** Last issued OR-00092.
- **Expected:** "Approved. Receipt OR-00093 issued to Blk 5 Lot 1."
- **Don't assert:** toast duration; any range-warning line (TC-13).

#### TC-12-C3: After approving, the oldest payment the treasurer can decide opens
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Treasurer (S-TREAS, no own-household payments pending). **Tags:** (v1.1: G-13)
- **Setup:** Two more pending payments from other households.
- **Expected:** The oldest remaining payment's review opens.
- **Don't assert:** — (skipping rules: C25, C26)

#### TC-12-C4: The household's payment history shows "Approved" with the receipt number
**Priority** P1 · **Type** Integration · **Layer** Journey · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Expected:** PAY-1 reads "₱1,800.00 · Approved" with OR-00093.
- **Don't assert:** —

#### TC-12-C5: The household's balance reads ₱0.00 after approval
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Expected:** Statement and dashboard read ₱0.00; the period reads "Paid".
- **Don't assert:** —

#### TC-12-C6: One receipt record is created with the approved fields
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (Admin SDK read). **Tags:** Provisional — SA-001 follow-up: receipt snapshot fields (issue date, lines, balance after, approved by) (v1.1: narrowed)
- **Expected:** `receipts/OR-00093` with payment PAY-1, household HH-P, amount 180000, payment date Nov 27, 2026, issue date = the server clock's Manila date at approval, lines applied, balance after 0, approved by S-TREAS; `counters/or.next` = 94.
- **Don't assert:** field names beyond these.

#### TC-12-C7: The receipt's received-from is the name copied at submission
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up: `paymentPrivate.receivedFromName`, receipt snapshot (v1.1 review: tag added)
- **Expected:** `receipts/OR-00093` received-from equals `paymentPrivate/PAY-1.receivedFromName` ("ZZ Carlo Reyes"), never the submitter's account name.
- **Don't assert:** —

#### TC-12-C8: The payment records who decided, their name and when
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up: `decidedByName` (v1.1: narrowed)
- **Expected:** `decidedBy` S-TREAS's uid, `decidedByName` "ZZ Liza Santos", `decidedAt` server time, `orNo` "OR-00093".
- **Don't assert:** —

#### TC-12-C9: Every member linked at submission gets "Payment approved: … Receipt … is being prepared."
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-CARLO, U-CARLO-2 (both linked before PAY-1 was submitted). **Tags:** (v1.1: G-3)
- **Expected:** Each has exactly one notification "Payment approved: ₱1,800.00 (ref …9554). Receipt OR-00093 is being prepared.", written in the same transaction.
- **Don't assert:** the "Receipt ready" notification (TC-13).

#### TC-12-C10: The activity log records who approved, the receipt number and when, with ids only
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Board reads the log. **Tags:** —
- **Expected:** One `payment.approved` entry with S-TREAS as actor, OR-00093 and the time; no homeowner name, no reference number.
- **Don't assert:** the log's display wording (TC-06).

#### TC-12-C11: An open statement updates live after the approval
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** U-CARLO with Dues & Payments open; S-TREAS approves. **Tags:** Staging note: two sessions
- **Expected:** "Balance ₱0.00 · Nothing overdue" without a reload (REQ-009 live listener).
- **Don't assert:** the payment row (TC-09).

#### TC-12-C12: The awaiting amount goes down by the approved amount
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** Provisional — SA-001 follow-up: `pendingCentavos` (v1.1: tag added)
- **Setup:** HH-P with PAY-1 (₱1,800.00) and another pending ₱500.00.
- **Expected:** After approving PAY-1, "₱500.00 awaiting approval"; `pendingCentavos` = 50000.
- **Don't assert:** —

#### TC-12-C13: The month's dues collected rise in the approval month, Manila, and no other field of that month changes
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** none (data). **Tags:** (v1.1: Provisional tag dropped; SA-001 carries `monthlyTotals.duesCentavos` and Flow 1's update) · Emulator only (v1.1 review: needs the server date) · Two time zones (emulator process in Asia/Manila and in UTC) · **v1.2 review fix (SA-3, L-008):** extended to prove a field-only write, as TC-46-G18 does for REQ-046's writers (Layer kept)
- **Setup:** PAY-1 dated paid Nov 27; injected server clock Dec 3, 2026, 10:00 AM Manila. `monthlyTotals/2026-12` seeded with `duesCentavos` 360000, `billedCentavos` 612000, `adjustedCentavos` −20000 and `zzMarker` "keep".
- **Expected:** `monthlyTotals/2026-12.duesCentavos` rises by 180000; `billedCentavos`, `adjustedCentavos` and `zzMarker` are unchanged; November's document does not change. **Control:** an approval that sets the whole document (no merge, no field increment) must make this case fail.
- **Don't assert:** —

#### TC-12-C14: A partial payment pays the oldest bill
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; Homeowner (U-ROSA). **Tags:** (v1.1: G-2)
- **Setup:** HH-CR owes October and November 2026 at ₱1,800.00; U-ROSA submitted ₱1,000.00.
- **Action:** Approve as OR-00093.
- **Expected:** The receipt's lines read "Association dues · October 2026 ₱1,000.00" and nothing for November; `paidCentavos` up by 100000.
- **Don't assert:** — (that no bill is written: C23)

#### TC-12-C15: After a partial payment the balance reads ₱2,600.00
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** U-ROSA. **Tags:** —
- **Expected:** Balance ₱2,600.00.
- **Don't assert:** —

#### TC-12-C16: After a partial payment October shows ₱800.00 still owing, derived from the paid total
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** U-ROSA. **Tags:** (v1.1: G-2, REQ-009 r3)
- **Expected:** The statement shows October 2026 with ₱800.00 left and November unchanged; the October bill document carries no paid amount (the figure is worked out from `households.paidCentavos`).
- **Don't assert:** status word (depends on the clock).

#### TC-12-C17: A payment larger than owed gives a credit line on the receipt and a negative stored balance
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; data. **Tags:** (v1.1: G-5; display split into C21, C22)
- **Setup:** HH-P owes ₱1,800.00; submitted ₱3,600.00.
- **Expected:** Receipt lines "Association dues · November 2026 ₱1,800.00" and "Advance payment (credit) ₱1,800.00"; `balanceCentavos` = −180000.
- **Don't assert:** the receipt PDF's credit wording (TC-13).

#### TC-12-C18: A payment covering several months lists each month oldest first
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** HH-CR owes October and November; submitted ₱3,600.00.
- **Expected:** Lines October 2026 ₱1,800.00, then November 2026 ₱1,800.00; balance ₱0.00.
- **Don't assert:** —

#### TC-12-C19: An approval applies to the opening balance before billed periods
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** A household with an opening balance ₱9,000.00 and December 2026 billed; ₱1,800.00 approved.
- **Expected:** The receipt's line is the opening balance ("Balance before December 2026"), not December.
- **Don't assert:** the line's label wording (TC-13).

#### TC-12-C20: An approval doesn't touch another household's figures
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none. **Tags:** —
- **Expected:** Every other fixture household's totals, bills and payments are unchanged.
- **Don't assert:** —

#### TC-12-C21: After an over-payment, the statement summary reads "₱1,800.00 credit"
**Priority** P2 · **Type** UI/UX · **Layer** UI · **Writes** Yes
**Role:** U-CARLO. **Tags:** (v1.1: r7, G-5)
- **Setup:** As C17.
- **Expected:** The statement summary reads "₱1,800.00 credit" (REQ-009's copy); no "−₱1,800.00" anywhere.
- **Don't assert:** the rest of the summary line (TC-09).

#### TC-12-C22: After an over-payment, the dashboard balance tile reads "₱0.00" with "₱1,800.00 credit"
**Priority** P2 · **Type** UI/UX · **Layer** UI · **Writes** Yes
**Role:** U-CARLO. **Tags:** (v1.1: r7, G-5)
- **Setup:** As C17.
- **Expected:** Tile "₱0.00" and "₱1,800.00 credit" (REQ-015's copy).
- **Don't assert:** the tile's other lines (TC-15).

#### TC-12-C23: An approval writes no bill document
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (Admin SDK read before and after). **Tags:** (v1.1: r7, G-2)
- **Setup:** As C14 (partial) and, separately, C18 (two months paid in full).
- **Expected:** Every bill document of HH-CR is byte-for-byte unchanged after the approval (no paid amount, status or timestamp written).
- **Don't assert:** —

#### TC-12-C24: An approval recalculates the household's `openBills` summary in the same transaction
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** none (data); U-ROSA reads the dashboard. **Tags:** (v1.1: r7, G-2) · Provisional — SA-001 follow-up: `openBills`
- **Setup:** As C14.
- **Expected:** `households/HH-CR.openBills` changes in the same write as `paidCentavos` and reflects October with ₱800.00 left and November ₱1,800.00; the dashboard's dues figures agree with the statement.
- **Don't assert:** the internal shape of `openBills`.

#### TC-12-C25: "Approve and next" skips the treasurer's own household's payment
**Priority** P1 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** S-TREAS-HO. **Tags:** (v1.1: r7, G-13)
- **Setup:** Pending, oldest first: PAY-1 (HH-P), PAY-F (HH-F, hers), then a payment from HH-CR.
- **Action:** Approve PAY-1.
- **Expected:** The HH-CR payment opens, not PAY-F.
- **Don't assert:** —

#### TC-12-C26: "Approve and next" skips a payment the treasurer submitted
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** S-TREAS-2. **Tags:** (v1.1: r7, G-13)
- **Setup:** Pending, oldest first: PAY-1, PAY-M (submitted by S-TREAS-2, who has left HH-MT), then a payment from HH-CR.
- **Action:** Approve PAY-1.
- **Expected:** The HH-CR payment opens, not PAY-M.
- **Don't assert:** —

#### TC-12-C27: When only undecidable payments are left, the list opens
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** S-TREAS-HO. **Tags:** (v1.1: r7, G-13) · NG-2
- **Setup:** Pending: PAY-1 and PAY-F only.
- **Action:** Approve PAY-1.
- **Expected:** The Approvals list opens showing PAY-F; no review opens and no error shows.
- **Don't assert:** whether PAY-F carries "Needs another treasurer" when it is younger than the working-day threshold (NG-2).

#### TC-12-C28: A second partial payment's receipt lists only what that payment covered
**Priority** P1 · **Type** Data integrity · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; data. **Tags:** (v1.1: r7, G-2: lines are the difference between the allocation before and after)
- **Setup:** HH-CR owes October and November at ₱1,800.00; ₱1,000.00 already approved (OR-00093, `paidCentavos` 100000); U-ROSA submits ₱1,800.00.
- **Action:** Approve as OR-00094.
- **Expected:** OR-00094's lines are "October 2026 ₱800.00" and "November 2026 ₱1,000.00"; balance after ₱800.00; OR-00093's record is unchanged.
- **Don't assert:** line label wording (TC-13).

#### TC-12-C29: An approval is refused while the receipt title is blank or missing, and writes nothing
**Priority** P1 · **Type** Negative · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS), direct `decidePayment` call and the UI. **Tags:** (v1.2: REQ-012 r9 check 4a, R1-BLOCKED Q25) · Two runs: CFG-BLANK and CFG-NONE
**Lane:** exclusive — writes `config/receipt` (blank, missing or saved), which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Setup:** PAY-1 pending; `counters/or.next` 93; Admin SDK snapshot of `payments`, `receipts`, `counters/or`, `households/HH-P`, `monthlyTotals`, `notifications`, `auditLog`, `paymentRefs`.
- **Action:** Call `decidePayment` approve for PAY-1 with a current `seenUpdatedAt`.
- **Expected:** Refused (`failed-precondition`); PAY-1 still `pending`; `counters/or.next` still 93; no `receipts` document; household totals, `monthlyTotals`, notifications, activity log and the reservation unchanged.
- **Don't assert:** the server log line (C34).

#### TC-12-C30: The blank-title refusal tells the treasurer where to fix it
**Priority** P1 · **Type** Usability · **Layer** TBD · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** (v1.2: REQ-012 r9, copy of record)
**Lane:** exclusive — writes `config/receipt` (blank, missing or saved), which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Setup:** CFG-BLANK; PAY-1 open on the review.
- **Action:** Press "Approve".
- **Expected:** "Couldn't approve. Add a receipt title in Settings before approving." on the review; the Approve and Reject buttons are usable again; no success toast.
- **Don't assert:** where on the screen the message sits.

#### TC-12-C31: After the title is saved, the same payment is approved with the next number, none skipped
**Priority** P2 · **Type** Data integrity · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (v1.2: REQ-012 r9 scenario, second half)
**Lane:** exclusive — writes `config/receipt` (blank, missing or saved), which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Setup:** As C29 (CFG-BLANK), after the refusal.
- **Action:** Save the title "Official Receipt" (Settings, TC-13), then approve PAY-1 again.
- **Expected:** Approved as OR-00093; the receipt's snapshot title is "Official Receipt"; `counters/or.next` 94 (the refusal used no number).
- **Don't assert:** the PDF (TC-13).

#### TC-12-C32: An approval writes the household's oldest unpaid due date in the same transaction
**Priority** P1 · **Type** Integration · **Layer** TBD · **Writes** Yes
**Role:** none (Admin SDK reads); Treasurer approves. **Tags:** (v1.2: REQ-012 r9, REQ-046 decision 12) · **Two time zones** (functions emulator in Asia/Manila and UTC; today passed in; v1.2 review fix PA-12, as TC-14-F22)
- **Setup:** HH-CR owes October and November 2026 at ₱1,800.00, due Oct 31 and Nov 30, 2026; `oldestUnpaidDue` "2026-10-31"; U-ROSA's ₱1,800.00 pending.
- **Action:** Approve it.
- **Expected:** `households/HH-CR.oldestUnpaidDue` reads "2026-11-30", written in the same write as `paidCentavos` and `openBills`; it equals the `dueDate` of `openBills[0]`.
- **Don't assert:** any screen (no R1 screen reads it, register row 24); `totals/receivables` (not written in R1).

#### TC-12-C33: An approval that pays the last open bill leaves the oldest unpaid due date empty
**Priority** P1 · **Type** Boundary · **Layer** TBD · **Writes** Yes
**Role:** none (Admin SDK reads); Treasurer approves. **Tags:** (v1.2: REQ-012 r9, REQ-046 decision 12) · **Two time zones** (as C32; v1.2 review fix PA-12)
- **Setup:** After C32: HH-CR owes November only; a second ₱1,800.00 payment pending.
- **Action:** Approve it.
- **Expected:** `oldestUnpaidDue` is null (REQ-012 r9: "`YYYY-MM-DD` Manila date string or null"; not "", not the paid bill's date) and `openBills` is empty, in the same write.
- **Don't assert:** any screen.

#### TC-12-C34: A blank-title refusal is logged as a warning
**Priority** P3 · **Type** Data integrity · **Layer** TBD · **Writes** No
**Role:** none (function logs). **Tags:** (v1.2: REQ-012 r9 Data changes, "logged as a warning, so a missed go-live step shows")
**Lane:** exclusive — writes `config/receipt` (blank, missing or saved), which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Setup:** As C29.
- **Expected:** One warning-level log entry for the refusal, with the payment id and no personal data (as N5).
- **Don't assert:** the log message text.

#### TC-12-C35: The first approval in a month creates that month's totals with dues collected only
**Priority** P2 · **Type** Boundary · **Layer** TBD · **Writes** Yes
**Role:** none (data); Treasurer approves. **Tags:** (v1.2 review fix SA-3, the TC-46-G13 pattern) · Emulator only (needs the server date) · Two time zones (emulator process in Asia/Manila and in UTC; the server date is injected, never today's real date)
- **Setup:** No `monthlyTotals/2027-01` document; injected server clock Jan 4, 2027, 10:00 AM Manila; PAY-1 pending.
- **Action:** Approve PAY-1.
- **Expected:** `monthlyTotals/2027-01` now exists with `duesCentavos` 180000; it has no `billedCentavos` or `adjustedCentavos` written by the approval, and `closed` is not true.
- **Don't assert:** other fields the billing run may add later.

## D. Reject

#### TC-12-D1: "Reject payment" stays disabled until a reason is picked
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** Press "Reject".
- **Expected:** The dialog "Reject this payment?" opens with "Reason the homeowner will see" and the reasons; "Reject payment" is disabled.
- **Don't assert:** —

#### TC-12-D2: The preset reasons include "Submitted by mistake"
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-14)
- **Expected:** "Reference number not found in the collection account", "Amount does not match the screenshot", "Screenshot is unreadable", "Submitted by mistake", "Other".
- **Don't assert:** order beyond the copy of record.

#### TC-12-D3: "Other" with an empty box keeps "Reject payment" disabled
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Disabled with "Other" picked and nothing typed, or only spaces typed.
- **Don't assert:** the spaces case wording.

#### TC-12-D4: Typing an "Other" reason enables "Reject payment"
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** Type "Paid to the old GCash number".
- **Expected:** Enabled.
- **Don't assert:** —

#### TC-12-D5: "Other" accepts 200 characters and stops at 200, with a counter
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** A counter shows characters used; 200 accepted; a 201st character can't be entered (or is refused by the function if sent directly).
- **Don't assert:** counter format.

#### TC-12-D6: The "Other" box shows the privacy hint
**Priority** P2 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "The homeowner sees this. Don't include other people's names or account numbers."
- **Don't assert:** —

#### TC-12-D7: The household's history shows "Rejected: {reason}"
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Action:** Reject with "Amount does not match the screenshot".
- **Expected:** PAY-1 reads "Rejected: Amount does not match the screenshot".
- **Don't assert:** —

#### TC-12-D8: The other member sees the same rejection reason in her history
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** U-CARLO-2 (linked before PAY-1 was submitted; didn't submit it). **Tags:** (v1.1: G-1; P2 → P1)
- **Expected:** PAY-1 reads "Rejected: Amount does not match the screenshot" in U-CARLO-2's payment history.
- **Don't assert:** —

#### TC-12-D9: Rejection leaves the balance unchanged and lowers the awaiting amount
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-CARLO. **Tags:** Provisional — SA-001 follow-up: `pendingCentavos` (v1.1 review: tag added)
- **Expected:** Balance still ₱1,800.00; awaiting amount down by ₱1,800.00; `paidCentavos` unchanged.
- **Don't assert:** —

#### TC-12-D10: Every member linked at submission gets "Payment of … wasn't approved: {reason}"
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-CARLO, U-CARLO-2. **Tags:** (v1.1: G-3)
- **Expected:** One notification each: "Payment of ₱1,800.00 (ref …9554) wasn't approved: Amount does not match the screenshot".
- **Don't assert:** —

#### TC-12-D11: Rejection uses no receipt number, and the log holds no reason
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none. **Tags:** —
- **Expected:** `counters/or.next` unchanged; no `receipts` document; one `payment.rejected` log entry with ids only and **no** reason text.
- **Don't assert:** —

#### TC-12-D12: The reject toast says the lot was notified in the portal
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** "Payment rejected. Blk 5 Lot 1 has been notified in the portal."; true because D10's notifications exist.
- **Don't assert:** —

#### TC-12-D13: With a reason typed, clicking outside or Escape keeps the dialog and the text
**Priority** P1 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** The dialog stays open with the reason; it closes only with "Cancel" or "Reject payment".
- **Don't assert:** —

#### TC-12-D14: Before anything is picked, Escape closes the dialog
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** With nothing picked or typed, Escape (and a backdrop click) closes it and focus returns to "Reject".
- **Don't assert:** —

#### TC-12-D15: A typed reason survives switching to the collection-account app
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer on a phone. **Tags:** Staging note: real phone; tab unloaded by the OS, or a reload · Assumption: `sessionStorage` survives a tab reload, not a closed tab
- **Expected:** After returning (or a reload of `#/approvals/payments/{id}`), the same payment opens and the reject dialog's reason is still typed.
- **Don't assert:** behaviour after the tab is closed.

#### TC-12-D16: "Cancel" clears the kept reason
**Priority** P3 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** After Cancel and reopening Reject, the box is empty.
- **Don't assert:** —

#### TC-12-D17: "Rejecting…" shows in flight and both buttons are disabled
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** "Reject payment" reads "Rejecting…"; disabled until the answer.
- **Don't assert:** —

#### TC-12-D18: The function refuses a reject with no reason sent directly
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-TREAS, scripted. **Tags:** —
- **Action:** Call `decidePayment(reject)` with no reason, an empty reason, and 201 characters.
- **Expected:** All refused; the payment stays pending.
- **Don't assert:** —

#### TC-12-D19: Rejecting with "Submitted by mistake" shows that reason in the history
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer; Homeowner (U-CARLO). **Tags:** (v1.1: r7, G-14; REQ-010 decision 4)
- **Setup:** U-CARLO submitted the same payment twice by mistake (PAY-1 and a second with another reference) and asked the office to cancel one.
- **Action:** Reject the duplicate with the preset "Submitted by mistake" (nothing typed).
- **Expected:** U-CARLO's history shows "Rejected: Submitted by mistake"; the other payment is still pending.
- **Don't assert:** — (reference freed: E7)

#### TC-12-D20: The rejection reason is stored on the payment summary, not in `paymentPrivate`
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (Admin SDK read); U-CARLO-2's client read. **Tags:** (v1.1: r7, G-1)
- **Expected:** `payments/PAY-1.reason` = "Amount does not match the screenshot"; `paymentPrivate/PAY-1` has no reason field; U-CARLO-2 (not the submitter) can read `payments/PAY-1` under the rules.
- **Don't assert:** —

#### TC-12-D21: A member linked after the payment was submitted gets no rejection notice
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-BEN (linked to HH-A after the payment was submitted); the submitter. **Tags:** (v1.1: r7, G-4)
- **Setup:** HH-A payment submitted by U-ANA (still linked) before U-BEN's `linkedAt`.
- **Action:** Reject it.
- **Expected:** U-BEN has no notification for this payment; U-ANA has the usual "wasn't approved" notification.
- **Don't assert:** —

#### TC-12-D22: The reason is not shown on screen on a "Made before you joined" row
**Priority** P2 · **Type** UI/UX · **Layer** UI · **Writes** Yes
**Role:** U-BEN. **Tags:** (v1.1: r7, G-1; REQ-009 r5 owns the row; v1.1 review: retyped from Security, it is a screen-only rule) · NG-7 · Cross-reference TC-09's pre-join row cases
- **Setup:** As D21, after the rejection.
- **Expected:** U-BEN's payment history shows the payment as rejected and "Made before you joined", with no reason text and no reference ending.
- **Don't assert:** the row wording (TC-09); that U-BEN can't read `payments/{id}.reason` through the SDK: he can, by design (REQ-010 decision 7, NG-7).

#### TC-12-D23: Rejecting in a closed month works as usual and writes no monthly total
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r7, G-8) · Emulator only (v1.1 review, S-MF-3) · Two time zones (emulator process in Asia/Manila and in UTC) · Staging note: injected server clock Dec 1, 2026, 9:00 AM Manila; `monthlyTotals/2026-11.closed` and `monthlyTotals/2026-12.closed` seeded true in two runs
- **Action:** Reject PAY-1.
- **Expected:** Rejected with the usual toast; no `monthlyTotals` document changes in either run.
- **Don't assert:** —

#### TC-12-D24: Rejecting works as usual while the receipt title is blank
**Priority** P1 · **Type** Negative · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (v1.2: REQ-012 r9 check 4a is approve-only) · Two runs: CFG-BLANK and CFG-NONE
**Lane:** exclusive — writes `config/receipt` (blank, missing or saved), which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Setup:** PAY-1 pending.
- **Action:** Reject with "Screenshot is unreadable".
- **Expected:** PAY-1 `rejected` with that reason; the reservation is deleted; `pendingCentavos` down by ₱1,800.00; the rejection toast shows; no title message.
- **Don't assert:** — (the rest of a rejection: D7 to D12)

## E. Reference number freed on reject, kept on approve and void

#### TC-12-E1: A rejected payment's reference can be submitted again
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer; Homeowner (U-CARLO). **Tags:** Working default (Q21): confirm with treasurer (v1.2)
- **Setup:** PAY-1 rejected.
- **Action:** U-CARLO submits ₱1,500.00 with REF-1.
- **Expected:** Accepted as a new pending payment.
- **Don't assert:** —

#### TC-12-E2: Rejecting deletes the reservation in the same transaction
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up: `paymentRefs` deleted on reject (v1.1: narrowed) · Working default (Q21): confirm with treasurer (v1.2)
- **Expected:** `paymentRefs/4012883219554` no longer exists after the reject.
- **Don't assert:** —

#### TC-12-E3: A reservation already pointing at a newer payment is not deleted
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none. **Tags:** Staging note: reservation re-pointed by the Admin SDK · Provisional — SA-001 follow-up: `paymentRefs` deleted on reject (v1.1: narrowed) · Working default (Q21): confirm with treasurer (v1.2)
- **Setup:** REF-1's reservation points at payment PAY-NEW, not PAY-1 (pending).
- **Action:** Reject PAY-1.
- **Expected:** The reservation still exists and points at PAY-NEW.
- **Don't assert:** —

#### TC-12-E4: Approving keeps the reservation
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none. **Tags:** Working default (Q21): confirm with treasurer (v1.2)
- **Expected:** After approval, REF-1's reservation exists; submitting REF-1 again is refused (TC-10-C1).
- **Don't assert:** —

#### TC-12-E5: Voiding an approved payment keeps the reservation
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer voids (REQ-014). **Tags:** Working default (Q21): confirm with treasurer (v1.2)
- **Expected:** REF-1's reservation exists after the void; resubmitting REF-1 is refused (TC-10-C5).
- **Don't assert:** the refusal wording (TC-10).

#### TC-12-E6: Two members resubmitting a freed reference at once create one payment
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** U-CARLO and U-CARLO-2. **Tags:** Staging note: two sessions · Working default (Q21): confirm with treasurer (v1.2)
- **Setup:** PAY-1 rejected.
- **Expected:** Exactly one new payment; the other gets the "already submitted … waiting" message.
- **Don't assert:** which wins.

#### TC-12-E7: The reference of a payment rejected as "Submitted by mistake" can be submitted again
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: r7, G-14) · Working default (Q21): confirm with treasurer (v1.2)
- **Setup:** As D19, after the rejection.
- **Action:** U-CARLO submits a new payment with the rejected payment's reference.
- **Expected:** Accepted as a new pending payment.
- **Don't assert:** —

#### TC-12-E8: Rejecting a payment whose reference was typed with spaces deletes the normalised reservation
**Priority** P2 · **Type** Data integrity · **Layer** TBD · **Writes** Yes
**Role:** none (Admin SDK reads); Treasurer rejects. **Tags:** (v1.2: REQ-012 r9, Sol Arch should-fix 8: the reservation is found through the shared `refKey()`) · Working default (Q21): confirm with treasurer
- **Setup:** PAY-1T pending (typed "4012 8832 1955 4"); reservation `paymentRefs/4012883219554` points at PAY-1T.
- **Action:** Reject PAY-1T.
- **Expected:** `paymentRefs/4012883219554` is deleted; no other `paymentRefs` document is created or deleted; U-CARLO can then submit "4012-8832-1955-4" (accepted, same key).
- **Don't assert:** how `refKey()` is called inside the function (a code-review point, not a test).

#### TC-12-E9: A second payer's payment (reservation `~2`) is approved with every normal check, and both reservations stay
**Priority** P1 · **Type** Integration · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (v1.2 review fix SA-4, SA-5, PB-8; REQ-010 r10 decision 12) · **Pending gap NG-10** (Sol Arch's `refDocId` and `pendingCentavos` rules, not yet in a REQ) · Working default (Q21): confirm with treasurer · Staging note: the payment is made by the TC-10-C17 script on the emulator
- **Setup:** After TC-10-C17: HH-X's approved payment holds `paymentRefs/4012883219554`; HH-P's script-made payment **PAY-2P** is pending, ₱1,800.00, reference "4012883219554", `paymentPrivate.refDocId` "4012883219554~2"; `paymentRefs/4012883219554~2` points at PAY-2P; HH-P's `pendingCentavos` was raised by 180000 by the script.
- **Action:** S-TREAS opens PAY-2P from Approvals and approves it.
- **Expected:** PAY-2P is in the queue like any other payment; it is approved with the next OR number and a receipt; HH-P's paid total rises by 180000 and `pendingCentavos` returns to its value before the script; `paymentRefs/4012883219554` still points at HH-X's payment and `paymentRefs/4012883219554~2` still points at PAY-2P.
- **Don't assert:** the script's own writes (TC-10-C17); the audit sentence for the script (TC-10, TC-06).

#### TC-12-E10: Rejecting the second payer's payment frees only the `~2` reservation
**Priority** P1 · **Type** Data integrity · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (v1.2 review fix SA-4, PB-9) · **Pending gap NG-10** · Working default (Q21): confirm with treasurer · Staging note: as E9
- **Setup:** As E9, PAY-2P pending.
- **Action:** Reject PAY-2P with reason "Wrong amount".
- **Expected:** `paymentRefs/4012883219554~2` is deleted in the same transaction; `paymentRefs/4012883219554` is unchanged and still points at HH-X's payment; HH-P's `pendingCentavos` returns to its value before the script. A new submission of "4012883219554" for HH-P still gets the duplicate-reference message. **Control:** a reject that deletes `paymentRefs/{refKey(ref)}` (the base key) must make this case fail.
- **Don't assert:** whether the script may then be run again for the same collision (TC-10).

## F. Repeats, stale screens and concurrency

#### TC-12-F1: The same treasurer rejecting on a stale screen after approving is told so
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS on laptop and phone. **Tags:** Staging note: two sessions · Provisional — SA-001 follow-up: check order (repeat check before the not-pending conflict) (v1.1: tag added)
- **Setup:** S-TREAS approved PAY-1 as OR-00093 on her laptop; her phone still shows it pending.
- **Action:** Press "Reject" and confirm a reason on the phone.
- **Expected:** "You already approved this payment as OR-00093. Nothing was changed."; status still approved; no extra notification or log entry.
- **Don't assert:** —

#### TC-12-F2: Pressing Approve twice issues one receipt number
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Action:** Double-tap "Approve".
- **Expected:** Exactly one receipt (OR-00093); `counters/or.next` = 94; one notification per member; one log entry.
- **Don't assert:** —

#### TC-12-F3: Two treasurers approving at once issue one receipt, and the second is told who
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS and S-TREAS-2. **Tags:** Staging note: two sessions at once · Provisional — SA-001 follow-up: `decidedByName` (v1.1: tag added)
- **Expected:** Exactly one receipt; the loser sees "This payment was already approved by {winner's name}. Nothing was changed."
- **Don't assert:** which treasurer wins.

#### TC-12-F4: Approving a payment someone rejected while it was open is refused
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS-2 (Mark) has PAY-1 open; S-TREAS (Liza) rejects it. **Tags:** Staging note: two sessions · Provisional — SA-001 follow-up: `decidedByName` (v1.1: tag added)
- **Action:** Mark presses "Approve".
- **Expected:** "This payment was rejected by ZZ Liza Santos while you had it open. Nothing was changed."; no receipt number issued.
- **Don't assert:** —

#### TC-12-F5: A retry after a dropped reply returns the same receipt and writes nothing
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: callable response dropped after commit · Provisional — SA-001 follow-up: check order (SA-001 Flow 1 refuses anything not pending first) (v1.1: tag added)
- **Action:** Press "Approve" again.
- **Expected:** "Approved. Receipt OR-00093 issued to Blk 5 Lot 1."; no OR-00094; no second notification or log entry. A repeated reject by the same treasurer likewise returns success without writing.
- **Don't assert:** —

#### TC-12-F6: Ten parallel approvals of one payment issue one receipt
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS and S-TREAS-2, scripted, 10 calls. **Tags:** Staging note: parallel callers
- **Expected:** One receipt, counter +1, one set of notifications; every other call returns either the same OR (same caller) or the conflict (other caller).
- **Negative control (CS-8, v1.1 review):** the same run against a build with the status check disabled must produce **more than one** receipt; if it doesn't, the test can't detect the defect and is not valid.
- **Don't assert:** which call wins.

#### TC-12-F7: 200 approvals by two treasurers, some at once, run OR-00093 to OR-00292 with no gaps
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** S-TREAS and S-TREAS-2, scripted. **Tags:** Staging note: 200 pending payments seeded; bursts of parallel calls
- **Expected:** Exactly 200 receipts numbered OR-00093…OR-00292, none skipped or repeated; `counters/or.next` = 293; each receipt matches one payment.
- **Negative control (CS-8, v1.1 review):** the same run against a build with the status check disabled must produce **more than one** receipt for at least one payment (or a repeated number); otherwise the run can't detect the defect.
- **Don't assert:** which payment got which number.

#### TC-12-F8: Approving a payment changed since the screen loaded is refused and the review reloads
**Priority** P2 · **Type** Concurrency · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-15) · Provisional — SA-001 follow-up: `payments.updatedAt` (v1.1 review) · Staging note: `payments/PAY-1.updatedAt` changed by the Admin SDK after the review loaded, status left `pending`
- **Action:** Press "Approve".
- **Expected:** "This payment changed since you opened it. Check it again, then decide."; the review reloads with the current record; nothing approved, no receipt number issued, `counters/or.next` unchanged.
- **Don't assert:** —

#### TC-12-F9: Approving a payment that was voided while open says who voided it
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** S-TREAS-2 with a stale screen; S-TREAS voids. **Tags:** (v1.1: G-6) · Provisional — SA-001 follow-up: `voidedByName` · Staging note: approve call sent from the stale screen or scripted
- **Setup:** PAY-1 approved as OR-00093, then voided by S-TREAS while S-TREAS-2's screen still showed an "Approve" button.
- **Expected:** "This payment was approved and then voided by ZZ Liza Santos. Nothing was changed."; no new receipt; status still voided.
- **Don't assert:** —

#### ~~TC-12-F10: An approval at the month boundary counts in the Manila month; a closed month is refused~~ — Retired in v1.1
**Priority** P2 · **Type** Boundary · **Layer** n/a (retired) · **Writes** Yes
**Retired in v1.1:** it mixed three behaviours and asserted only "Try again" for the closed month (v1 G-8). r7 gives the full copy and a retry rule. Replaced by F13 (closed month refused, with the copy), F14 (the retry lands in the new month) and F15 (Manila month boundary).

#### TC-12-F11: An approval when the receipt range has run out is refused and writes nothing
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — SA-001 follow-up: `counters/or.rangeEnd` (v1.1 review) · Staging note: `rangeEnd` = 93, `next` = 94
- **Expected:** The approval is refused (REQ-013 message); the payment stays pending; the counter unchanged. A rejection still works.
- **Don't assert:** the message (TC-13).

#### TC-12-F12: An approval and a void on the same household at once both apply, in order
**Priority** P3 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS approves PAY-2 while S-TREAS-2 voids OR-00093 on HH-P. **Tags:** Staging note: two sessions
- **Expected:** Both succeed (queued on the household document); final totals equal the result of applying both.
- **Don't assert:** order.

#### TC-12-F13: An approval while its month is closed is refused with "The month has just closed"
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r7, G-8; replaces F10) · Emulator only (v1.1 review, S-MF-3) · Two time zones (emulator process in Asia/Manila and in UTC) · Staging note: injected server clock Nov 30, 2026 23:59:59 Manila (15:59:59 UTC); `monthlyTotals/2026-11.closed` set true by the fault-injection hook after the transaction reads the period and before it commits
- **Action:** Press "Approve" on PAY-1.
- **Expected:** "Couldn't approve. The month has just closed. Try again."; PAY-1 still pending; no receipt number used (`counters/or.next` unchanged); no `monthlyTotals` change.
- **Don't assert:** —

#### TC-12-F14: Pressing "Approve" again after the closed-month refusal approves it in the new month
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r7, G-8; replaces F10) · Emulator only (v1.1 review, S-MF-3) · Two time zones (emulator process in Asia/Manila and in UTC) · Staging note: injected server clock moved to Dec 1, 2026 00:00:05 Manila (Nov 30, 16:00:05 UTC) before the retry
- **Setup:** As F13, after the refusal.
- **Action:** Press "Approve" again (same screen).
- **Expected:** Approved as OR-00093 (the refusal used no number); `monthlyTotals/2026-12.duesCentavos` rises by 180000; November's is unchanged.
- **Don't assert:** —

#### TC-12-F15: An approval at 23:59:59 counts in November, at 00:00:00 Manila in December
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: split from F10) · Emulator only (v1.1 review, S-MF-3) · Two time zones (emulator process in Asia/Manila and in UTC) · Staging note: injected server clock; neither month closed
- **Expected:** Approved at Nov 30, 2026 23:59:59 Manila → counted in `monthlyTotals/2026-11`; another approved at Dec 1, 2026 00:00:00 Manila (Nov 30, 16:00 UTC) → `2026-12`.
- **Don't assert:** —

#### TC-12-F16: Rejecting a payment changed since the screen loaded is refused the same way
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r7, G-15) · NG-5 · Provisional — SA-001 follow-up: `payments.updatedAt` (v1.1 review) · Staging note: `updatedAt` changed by the Admin SDK after load
- **Action:** Pick "Screenshot is unreadable" and press "Reject payment".
- **Expected:** "This payment changed since you opened it. Check it again, then decide."; PAY-1 still pending; reservation still exists; no notification.
- **Don't assert:** whether the dialog and the picked reason survive the review's reload (NG-5).

#### TC-12-F17: The treasurer who approved a payment, after someone else voided it, gets the voided conflict
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS approved PAY-1 (OR-00093); S-TREAS-2 voided it; S-TREAS approves again from a stale screen or a retry. **Tags:** (v1.1: r7, G-6; enumeration "voided × same approver") · Provisional — SA-001 follow-up: check order, `voidedByName`
- **Expected:** "This payment was approved and then voided by ZZ Mark Tan. Nothing was changed."; **not** the "Approved. Receipt OR-00093 issued…" toast; no new receipt.
- **Don't assert:** —

#### TC-12-F18: A treasurer who rejected a payment can't approve it from a stale screen
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS on laptop and phone. **Tags:** (v1.1 review, P-MF-1: enumeration "rejected × same decider, other decision") · NG-6 · Staging note: two sessions · Provisional — SA-001 follow-up: check order
- **Setup:** S-TREAS rejected PAY-1 on her laptop ("Amount does not match the screenshot"); her phone still shows it pending.
- **Action:** Press "Approve" on the phone.
- **Expected:** Refused; PAY-1 status still `rejected`; no receipt number issued (`counters/or.next` unchanged); no `paymentRefs` reservation recreated; no notification and no activity-log entry written.
- **Don't assert:** the message wording (NG-6).

#### TC-12-F19: The role check runs before the repeat check: a former treasurer's retry gets no success toast
**Priority** P1 · **Type** Security (role) · **Layer** Unit · **Writes** Yes
**Role:** S-TREAS. **Tags:** (v1.1 review, Sol Arch S-MF-2) · Provisional — SA-001 follow-up: check order · Staging note: callable reply dropped after commit, then role change before the retry
- **Setup:** S-TREAS approved PAY-1 as OR-00093 (reply lost); her treasurer role is then removed (REQ-002). **Variant:** instead of losing the role, she is linked to HH-P as a member.
- **Action:** She presses "Approve" again (retry).
- **Expected:** Refused at check 1; she does **not** see "Approved. Receipt OR-00093 issued to Blk 5 Lot 1."; nothing written (no second receipt, no notification, no log entry). Main case: "You no longer have the treasurer role, so nothing was changed." (as G6).
- **Don't assert:** the message in the variant (no copy of record for "now a member of an already-decided payment's household").

#### TC-12-F20: Approve and reject arriving at the same moment give exactly one outcome
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS approves, S-TREAS-2 rejects PAY-1, scripted to arrive together. **Tags:** (v1.1 review, peer should-fix) · Staging note: parallel callers; repeat 20 times
- **Expected:** Exactly one decision stands each time. **If reject wins:** status `rejected`, no receipt, `counters/or.next` unchanged, `paymentRefs/4012883219554` deleted, the approver gets the "rejected by ZZ Mark Tan while you had it open" conflict. **If approve wins:** status `approved`, one receipt, reservation kept, the reject is refused with the "already approved by ZZ Liza Santos" conflict. Never both a receipt and a deleted reservation.
- **Don't assert:** which wins.

#### TC-12-F21: The treasurer who approved a payment, after someone else voided it, can't reject it either
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS approved PAY-1 (OR-00093); S-TREAS-2 voided it; S-TREAS presses "Reject" on a stale screen. **Tags:** (v1.1 review, P-MF-1: enumeration "voided × original approver, reject"; F17 variant) · Provisional — SA-001 follow-up: check order, `voidedByName`
- **Expected:** "This payment was approved and then voided by ZZ Mark Tan. Nothing was changed."; status still voided; reservation kept; no notification.
- **Don't assert:** —

#### TC-12-F22: The last number in the receipt range is issued
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1 review, peer should-fix) · Provisional — SA-001 follow-up: `counters/or.rangeEnd` · Staging note: `rangeEnd` = 93, `next` = 93
- **Action:** Approve PAY-1.
- **Expected:** Approved as OR-00093; `counters/or.next` = 94. The next approval is then refused (F11).
- **Don't assert:** any range warning on the toast (TC-13).

#### TC-12-F23: A repeat of a completed approval returns the original receipt number even if the title is now blank
**Priority** P1 · **Type** Negative · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS), scripted repeat call. **Tags:** (v1.2: REQ-012 r9, check 4a sits after the idempotent-return step 2; Sol Arch verdict) · Staging note: title blanked by the Admin SDK between the calls
**Lane:** exclusive — writes `config/receipt` (blank, missing or saved), which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Setup:** PAY-1 approved by S-TREAS as OR-00093; then `config/receipt` set to CFG-BLANK.
- **Action:** S-TREAS repeats the same approve call (as after a dropped reply, F5).
- **Expected:** Returns OR-00093 and the success result; nothing written; `counters/or.next` unchanged; no title refusal.
- **Don't assert:** —

#### TC-12-F24: Approving a payment another treasurer already approved shows the conflict, not the title refusal
**Priority** P2 · **Type** Negative · **Layer** TBD · **Writes** No
**Role:** S-TREAS-2. **Tags:** (v1.2: REQ-012 r9, check 3 before check 4a)
**Lane:** exclusive — writes `config/receipt` (blank, missing or saved), which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Setup:** PAY-1 approved by S-TREAS (ZZ Liza Santos) as OR-00093; then CFG-BLANK; S-TREAS-2 had PAY-1 open.
- **Action:** S-TREAS-2 presses "Approve".
- **Expected:** "This payment was already approved by ZZ Liza Santos. Nothing was changed."; not the title message.
- **Don't assert:** —

## G. Self-approval and roles

#### TC-12-G1: The treasurer's own household's payment shows the note instead of the buttons
**Priority** P1 · **Type** Security (role) · **Layer** UI · **Writes** No
**Role:** S-TREAS-HO (member of HH-F). **Tags:** —
- **Action:** Open PAY-F.
- **Expected:** No Approve or Reject; "This is your own household's payment. Another treasurer must decide it." in the same space.
- **Don't assert:** —

#### TC-12-G2: The server refuses a self-approval sent anyway
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-TREAS-HO, scripted. **Tags:** —
- **Action:** Call `decidePayment` approve and reject on PAY-F.
- **Expected:** Both refused; PAY-F pending; no number used.
- **Don't assert:** —

#### TC-12-G3: The server refuses a decision by the payment's submitter even after leaving the lot
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-TREAS-2, scripted (submitted PAY-M for HH-MT while a member, since removed from HH-MT). **Tags:** (v1.1 review, P-MF-2: re-pointed from S-TREAS-HO / PAY-F, whose removal from HH-F broke A10, C25, C27, G1 and G10) · Provisional — SA-001 follow-up: `payments.submittedBy`
- **Action:** Call `decidePayment` approve on PAY-M; then call it with reject and a reason.
- **Expected:** Both refused (submitter check); PAY-M still pending; no receipt number used (`counters/or.next` unchanged); its `paymentRefs` reservation kept; no notification or log entry.
- **Don't assert:** — (the screen note: G11)

#### TC-12-G4: A treasurer's own-household payment is marked "Needs another treasurer" from the third working day
**Priority** P2 · **Type** Boundary · **Layer** UI · **Writes** No
**Role:** Any treasurer (S-TREAS). **Tags:** (v1.1: G-16; decision 7 (a)) · Staging note: controllable browser clock, set to each instant · Two time zones (browser in Asia/Manila, UTC and America/Los_Angeles; same result) · Provisional — SA-001 follow-up: how the Approvals list learns that a household has a treasurer member (QE triage, finding 2)
- **Setup:** PAY-F `submittedAt` seeded at 4:00 PM on Friday, Dec 4, 2026, Manila time (08:00 UTC).
- **Expected:** Not marked on Monday Dec 7 or Tuesday Dec 8, 2026; marked "Needs another treasurer" on Wednesday Dec 9, 2026.
- **Don't assert:** —

#### TC-12-G5: Another treasurer can decide the first treasurer's household payment
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** S-TREAS (not a member of HH-F). **Tags:** —
- **Expected:** S-TREAS approves PAY-F normally.
- **Don't assert:** —

#### TC-12-G6: A role removed while the payment is open is refused with "You no longer have the treasurer role"
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-TREAS-REMOVED (ZZ Mark Tan in REQ-012). **Tags:** (v1.1: G-17)
- **Setup:** PAY-1 open; role removed (REQ-002), old ID token still valid.
- **Action:** Press "Approve".
- **Expected:** "You no longer have the treasurer role, so nothing was changed." on the review; nothing changes; no receipt number issued.
- **Don't assert:** — (the page change: G15)

#### TC-12-G7: The admin office has no payment approvals in the menu
**Priority** P1 · **Type** Security (role) · **Layer** UI · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Expected:** No payment approvals entry; the review route shows "You don't have access to this page".
- **Don't assert:** whether "Approvals" shows for other kinds later.

#### TC-12-G8: The server refuses an approval from the admin office
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-ADMIN, scripted. **Tags:** —
- **Expected:** `decidePayment` refused; nothing changes.
- **Don't assert:** —

#### TC-12-G9: Board, guard, homeowners and signed-out callers are refused
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-BOARD, S-GUARD, U-CARLO (own payment), anonymous. **Tags:** **v1.2 review fix (PA-7):** the board's `decidePayment` call is TC-02-C1 (one test, two ids; report both); this case runs it once for both plans
- **Expected:** All refused; no menu entry; review route shows no-access.
- **Don't assert:** —

#### TC-12-G10: With only one treasurer, her own household's payment stays pending and can't be self-approved
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** S-TREAS-HO as the only person with the treasurer role. **Tags:** (v1.1: decision 7 approved (a), r8 scenario) · Staging note: S-TREAS and S-TREAS-2 have no treasurer role for this case
- **Setup:** PAY-F pending (submitted by S-TREAS-HO for HH-F).
- **Action:** S-TREAS-HO opens it, then also calls `decidePayment` approve directly.
- **Expected:** PAY-F stays pending; the review shows the own-household note, no buttons; the direct call is refused; no activity-log entry or board notification is written (decision 7 (b) not chosen). Once a second treasurer is given the role, that treasurer can approve it (as G5).
- **Don't assert:** —

#### TC-12-G11: A treasurer opening a payment they submitted sees "You submitted this payment" instead of the buttons
**Priority** P1 · **Type** Security (role) · **Layer** Unit · **Writes** No
**Role:** S-TREAS-2 (submitted PAY-M for HH-MT, since removed from HH-MT). **Tags:** (v1.1: r7, TC-14 G-9) · Provisional — SA-001 follow-up: `payments.submittedBy`
- **Action:** Open PAY-M.
- **Expected:** No Approve or Reject; "You submitted this payment. Another treasurer must decide it." in the same space.
- **Don't assert:** — (server refusal: G3)

#### TC-12-G12: The marker appears at 12:00 AM Manila on the third working day, not at UTC midnight
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r7, G-16; v1.1 review: UTC arithmetic corrected) · Staging note: controllable browser clock · Two time zones (browser in Asia/Manila, UTC and America/Los_Angeles; same result)
- **Setup:** As G4.
- **Expected:** Not marked at Tuesday Dec 8, 2026 11:59:59 PM Manila (15:59:59 UTC); marked at Wednesday Dec 9, 2026 12:00:00 AM Manila (Dec 8, 16:00 UTC), and still marked at Dec 9, 7:59 AM Manila (Dec 8, 23:59 UTC). A UTC-midnight version wrongly shows no marker until 8:00 AM Manila on Dec 9 (Dec 9, 00:00 UTC).
- **Don't assert:** —

#### TC-12-G13: A payment submitted on a Saturday is marked from the Wednesday after
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r7, G-16) · Staging note: controllable browser clock · Two time zones (browser in Asia/Manila, UTC and America/Los_Angeles; same result)
- **Setup:** PAY-F submitted Saturday Dec 5, 2026, 10:00 AM Manila.
- **Expected:** Not marked on Tuesday Dec 8; marked from 12:00 AM Wednesday Dec 9, 2026 (weekend days don't count).
- **Don't assert:** —

#### TC-12-G14: Public holidays count as working days in R1, across the year end
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r7, G-16) · Staging note: controllable browser clock · Two time zones (browser in Asia/Manila, UTC and America/Los_Angeles; same result)
- **Setup:** PAY-F submitted Tuesday Dec 29, 2026, 10:00 AM Manila.
- **Expected:** Marked from 12:00 AM Friday Jan 1, 2027 (Dec 30 and Jan 1 are holidays but still count: Dec 30, Dec 31, Jan 1); not marked on Thursday Dec 31, 2026.
- **Don't assert:** —

#### TC-12-G15: After a role removal the portal shows the sign-in page with "Your access has changed. Sign in again." within a minute
**Priority** P2 · **Type** Navigation · **Layer** TBD · **Writes** No
**Role:** S-TREAS-REMOVED with Approvals open. **Tags:** (v1.1: r7, G-17; **v1.2 rewritten**: REQ-012 r9 `@r9-changed`, REQ-002 r5, Sol Arch ruling (c); REQ-002 owns the mechanism) · **Cross-reference TC-02-I17** (first half: treasurer on Approvals, role removed; one test, two ids, report both; v1.2 review fix PA-8, was wrongly paired with TC-02-I3, the admin office on Homeowners) · Staging note: role removed by `setRole` while the page is open, online. Sol Arch is *uncertain* whether the Auth emulator reproduces a failed refresh after `revokeRefreshTokens`; if not, this runs on `hoa-portal-staging`
- **Expected:** Within 60 seconds the portal shows the sign-in page with "Your access has changed. Sign in again."; signing in again shows no Approvals in the menu.
- **Don't assert:** the exact second; "You don't have access to this page" (that page is now for addresses opened without the role, G7).

#### TC-12-G16: An old payment from a household with no treasurer in it is not marked
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r7, G-16) · Staging note: controllable browser clock · Two time zones (browser in Asia/Manila and UTC)
- **Setup:** PAY-1 (HH-P, no treasurer member) pending since Friday Dec 4, 2026; clock Thursday Dec 10, 2026, 10:00 AM Manila.
- **Expected:** No "Needs another treasurer" marker on PAY-1 (the marker is for a treasurer's own household only).
- **Don't assert:** any other age indicator.

#### TC-12-G17: A removed treasurer with a still-valid ID token can't read the screenshot or `paymentPrivate`
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** S-TREAS-REMOVED. **Tags:** (v1.1 review, Sol Arch should-fix; L-004) · Provisional — SA-001 follow-up: screenshot Storage rule, `paymentPrivate` · Staging note: role removed by `setRole`, token not refreshed (still within its hour)
- **Action:** With the old token, read `proofs/HH-P/{PAY-1}.jpg` and `paymentPrivate/PAY-1`.
- **Expected:** Both refused (rules re-check `staff/{uid}`, not only the token claim).
- **Don't assert:** — (the generic stale-token check for other collections: TC-02)

#### TC-12-G18: The household's own treasurer or the submitter is refused on an approved, rejected or voided payment
**Priority** P2 · **Type** Security (role) · **Layer** Unit · **Writes** Yes
**Role:** S-TREAS-HO (HH-F) and S-TREAS-2 (submitter of PAY-M), scripted. **Tags:** (v1.1 review, S-MF-2: refused cells of the enumeration) · Provisional — SA-001 follow-up: check order
- **Setup:** Three runs: PAY-F (and PAY-M) approved by S-TREAS as OR-00093; rejected by S-TREAS; approved then voided by S-TREAS.
- **Action:** Call `decidePayment` approve, then reject, on each.
- **Expected:** Every call refused at check 1 (own household / submitter), not a conflict or a repeat result; nothing written; status unchanged.
- **Don't assert:** the message.

#### TC-12-G19: Admin, board, guard, homeowner and a removed treasurer are refused on an approved, rejected or voided payment
**Priority** P2 · **Type** Security (role) · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN, S-BOARD, S-GUARD, U-CARLO, S-TREAS-REMOVED (old token), scripted. **Tags:** (v1.1 review, S-MF-2: refused cells of the enumeration) · Provisional — SA-001 follow-up: check order
- **Setup:** PAY-1 approved (OR-00093), then a run with it rejected, then a run with it voided.
- **Action:** Each caller calls `decidePayment` approve and reject.
- **Expected:** Every call refused at check 1; none receives the conflict text with the decider's name or the receipt number; nothing written.
- **Don't assert:** the message.

## H. Special payments

#### TC-12-H1: A payment from a deactivated household (nobody linked) is approved as usual and notifies nobody
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: REQ-004 decision 9 (c), was TC-04 G-27) · NG-4 (reject variant)
- **Setup:** HH-D: U-DORA submitted PAY-D, was removed, then HH-D was deactivated.
- **Expected:** Approved with a receipt number; HH-D's totals updated; no notification is written (no linked members). The reject variant also succeeds and writes no notification.
- **Don't assert:** the reject toast's "has been notified in the portal" (NG-4).

#### TC-12-H2: A payment whose kind isn't dues is refused for approve and for reject
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Treasurer, scripted. **Tags:** (v1.1: G-7) · Provisional — SA-001 follow-up: `payments.kind` · Staging note: `kind: amenityFee` payment seeded
- **Expected:** Approve refused and reject refused; no number used; reservation, status and totals unchanged.
- **Don't assert:** the refusal text (a data error for the developer; no copy of record).

#### TC-12-H3: A lot sold while the payment was pending names the earlier owner on the receipt
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer; Admin office changes the owner. **Tags:** Provisional — SA-001 follow-up: `paymentPrivate.receivedFromName`, receipt snapshot (v1.1 review: tag added)
- **Setup:** Owner on file "ZZ Ana Reyes" at submission; changed to "ZZ Ben Torres" before approval.
- **Action:** Approve as OR-00093.
- **Expected:** `receipts/OR-00093` received-from "ZZ Ana Reyes"; the receipt shows "Received from: ZZ Ana Reyes · Blk 2 Lot 7" (TC-13).
- **Don't assert:** —

#### TC-12-H4: A member linked after the payment was submitted gets the "made before you joined" approval notice
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-ANA (removed), U-BEN (linked after submission). **Tags:** (v1.1: G-4)
- **Setup:** U-ANA's ₱1,800.00 payment pending; she is removed; U-BEN linked.
- **Action:** Approve as OR-00093.
- **Expected:** U-BEN has exactly one notification "A payment of ₱1,800.00 made before you joined was approved. Your balance is updated." (no "ref …", no OR number); U-ANA gets none.
- **Don't assert:** —

#### TC-12-H5: A non-dues payment is neither listed nor counted in the badge
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r7, G-7) · Staging note: `kind: amenityFee` payment seeded pending, plus 2 pending dues payments
- **Expected:** The list shows the 2 dues payments only; the badge reads "2".
- **Lane:** exclusive — asserts the project-wide pending count.
- **Don't assert:** —

#### TC-12-H6: A member linked after the payment gets no "Receipt ready" for its receipt
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-BEN. **Tags:** (v1.1: r7, G-4; TC-13 owns "Receipt ready")
- **Setup:** As H4, then the receipt file becomes ready.
- **Expected:** U-BEN has no notification naming OR-00093 at any point.
- **Don't assert:** who else gets "Receipt ready" (TC-13).

#### TC-12-H7: In one approval, members linked at submission get the full text and a later member the variant
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-CARLO (submitter), U-CARLO-2 (linked before), a third member U-CARLO-3 linked after submission. **Tags:** (v1.1: r7, G-4) · NG-1
- **Action:** Approve PAY-1 as OR-00093.
- **Expected:** U-CARLO and U-CARLO-2: "Payment approved: ₱1,800.00 (ref …9554). Receipt OR-00093 is being prepared."; U-CARLO-3: "A payment of ₱1,800.00 made before you joined was approved. Your balance is updated."; three notifications in total.
- **Don't assert:** the text for a submitter who left and was re-linked after submitting (NG-1).

## I. Navigation

#### TC-12-I1: Approvals is reached from the menu and highlighted
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "Approvals" opens "Payments to approve…"; one `aria-current` item.
- **Don't assert:** —

#### TC-12-I2: The review route carries the payment id and a reload reopens it
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** The address is `#/approvals/payments/{id}`; reloading opens the same payment.
- **Don't assert:** —

#### TC-12-I3: Opening an approved payment's review shows it read-only with its outcome
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer (S-TREAS-2). **Tags:** (v1.1: G-18; P2 → P1)
- **Setup:** PAY-1 approved as OR-00093 by S-TREAS on Nov 28, 2026; opened from a bookmark or a notification.
- **Expected:** "Approved · OR-00093 · by ZZ Liza Santos on Nov 28, 2026"; no Approve or Reject; "Back to payments to approve" shown.
- **Don't assert:** — (the Void button: I12)

#### TC-12-I4: Back from the review returns to the list
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Browser Back (and any on-screen back) returns to the list in the same order.
- **Don't assert:** —

#### TC-12-I5: The "payment submitted" notification lands on Approvals
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** Pressing it opens Approvals.
- **Don't assert:** whether it opens the payment itself.

#### TC-12-I6: A treasurer who is also a homeowner sees Approvals only in the Treasurer view
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** S-TREAS-HO. **Tags:** —
- **Expected:** In "My household", no Approvals in the menu; the review route redirects or shows the staff view switch (REQ-002).
- **Don't assert:** which.

#### TC-12-I7: Opening a rejected payment's review shows who rejected it, when and why
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r7, G-18)
- **Setup:** PAY-1 rejected by S-TREAS on Nov 28, 2026 with "Amount does not match the screenshot".
- **Expected:** "Rejected by ZZ Liza Santos on Nov 28, 2026: Amount does not match the screenshot"; no Approve, Reject or Void; "Back to payments to approve".
- **Don't assert:** —

#### TC-12-I8: Opening a voided payment's review shows the void line
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r7, G-18) · Provisional — SA-001 follow-up: `voidedByName`
- **Setup:** OR-00093 voided by S-TREAS-2 on Dec 2, 2026 with the reason "Approved against the wrong lot".
- **Expected:** "Void · OR-00093 · by ZZ Mark Tan on Dec 2, 2026: Approved against the wrong lot"; no Approve, Reject or Void.
- **Don't assert:** —

#### TC-12-I9: An unknown payment id shows "This payment can't be found."
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r7, G-18)
- **Action:** Open `#/approvals/payments/ZZ-NO-SUCH-ID`.
- **Expected:** "This payment can't be found." with "Back to payments to approve"; no empty review, no error stack.
- **Don't assert:** —

#### TC-12-I10: A non-dues payment's review address shows "This payment can't be found."
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r7, G-7, G-18) · Provisional — SA-001 follow-up: `payments.kind` · Staging note: `kind: amenityFee` payment seeded
- **Action:** Open its review address.
- **Expected:** "This payment can't be found." with the back link; no Approve or Reject.
- **Don't assert:** —

#### TC-12-I11: "Back to payments to approve" returns to the list
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r7, G-18)
- **Setup:** On the read-only review of I3 (and the "can't be found" page of I9).
- **Action:** Press "Back to payments to approve".
- **Expected:** The Approvals list opens with "Approvals" highlighted.
- **Don't assert:** —

#### TC-12-I12: Only an approved payment's read-only review offers "Void"
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** Treasurer (not of the household, not the submitter). **Tags:** (v1.1: r7, G-18; REQ-014 owns what Void does)
- **Expected:** I3's review shows "Void"; I7's (rejected) and I8's (voided) don't.
- **Don't assert:** the void flow (TC-14).

## K. Usability and accessibility (WCAG 2.2 AA, 375 px)

#### TC-12-K1: At 375 px the queue is cards with one "Review" button each, no sideways scroll
**Priority** P1 · **Type** Responsive · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** DEF-001 must be fixed first
- **Expected:** Cards with lot, amount, reference, date and "Review"; page width ≤ viewport.
- **Don't assert:** —

#### TC-12-K2: On a phone the screenshot is above the details and the buttons are at the bottom
**Priority** P2 · **Type** Responsive · **Layer** UI · **Writes** No
**Role:** Treasurer at 375 px. **Tags:** —
- **Expected:** Screenshot, then details, then Approve and Reject within thumb reach at the bottom; desktop shows screenshot and details side by side.
- **Don't assert:** —

#### TC-12-K3: Approve and Reject are real buttons at least 44 px tall
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** `button` elements, ≥ 44 px tall, with ≥ 8 px between them.
- **Don't assert:** —

#### TC-12-K4: The reject dialog takes focus and returns it to the payment when closed
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer (keyboard). **Tags:** —
- **Expected:** Focus moves into the dialog (the reason group); the reasons are a labelled radio group; the "Other" box is labelled; on close focus returns to the payment (the Reject button).
- **Don't assert:** —

#### TC-12-K5: "Approving…" and the decision toast are announced
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** Yes
**Role:** Treasurer (screen reader). **Tags:** —
- **Expected:** The in-flight label is announced; the toast is in a live region.
- **Don't assert:** —

#### TC-12-K6: The screenshot area keeps its height while loading
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** The details and buttons don't move when the screenshot finishes loading.
- **Don't assert:** —

#### TC-12-K7: An important announcement pop-up mid-review doesn't lose a typed reason
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** If a pop-up appears, after acknowledging it the reject dialog and reason are still there.
- **Don't assert:** whether it appears mid-session.

#### TC-12-K8: Approving 30 payments in a row is practical on a phone
**Priority** P3 · **Type** Usability · **Layer** Manual · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: real phone
- **Expected:** Each approve lands on the next payment with the screenshot visible; note time per payment and any scroll needed to reach the buttons.
- **Don't assert:** a time target.

#### TC-12-K9: "Copy" is a real button with an accessible name, reachable by keyboard
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer (keyboard, screen reader). **Tags:** (v1.1: r7, G-10)
- **Expected:** A `button` reached by Tab after the reference; its accessible name says it copies the reference number; ≥ 24 × 24 px target (WCAG 2.2 AA 2.5.8).
- **Don't assert:** the exact accessible name; any copied confirmation.

## L. Errors

#### TC-12-L1: A failed save says nothing was approved and leaves the payment pending
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: connection cut before the call reaches the server
- **Expected:** "Couldn't save. Nothing was approved. Check your connection and try again."; the payment is still pending; no number used; buttons enabled again.
- **Don't assert:** —

#### TC-12-L2: A failed reject says nothing was rejected and keeps the dialog and the reason
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-11; P2 → P1) · Staging note: connection cut before the call reaches the server
- **Setup:** "Other" picked with "Paid to the old GCash number" typed.
- **Action:** Press "Reject payment".
- **Expected:** "Couldn't save. Nothing was rejected. Check your connection and try again."; the dialog stays open with "Other" picked and the text still typed; the payment is still pending; its reservation still exists.
- **Don't assert:** —

## M. Copy consistency

#### TC-12-M1: Decision words are "Approved", "Rejected" and "issued", never "paid" or "sent"
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** Yes
**Role:** Treasurer, homeowner. **Tags:** —
- **Expected:** Toasts, history and notifications say "Approved", "Rejected", "Receipt … issued" (or REQ-011's "is being prepared" / "wasn't approved"); none says "paid", "Receipt sent" or "emailed".
- **Don't assert:** —

#### TC-12-M2: The treasurer's names in conflict messages match the decider
**Priority** P3 · **Type** UI/UX · **Layer** API · **Writes** Yes
**Role:** Treasurers. **Tags:** Provisional — SA-001 follow-up: `decidedByName` (v1.1: tag added)
- **Expected:** The name shown is `decidedByName` copied at the decision (it doesn't change if the treasurer's name is later edited).
- **Don't assert:** —

#### TC-12-M3: "Rejected: {reason}" reads the same on the history, the dashboard row and the read-only review
**Priority** P2 · **Type** UI/UX · **Layer** UI · **Writes** Yes
**Role:** U-CARLO (history, dashboard); Treasurer (read-only review). **Tags:** (v1.1: r7, G-1; REQ-015 r5 shared row)
- **Setup:** PAY-1 rejected with "Amount does not match the screenshot".
- **Expected:** The reason text is identical on all three; the household screens use "Rejected: Amount does not match the screenshot"; none says "Declined" or "Not approved".
- **Don't assert:** the read-only line's prefix (I7 owns it).

## N. Data integrity and rules

#### TC-12-N1: Receipts run from the first number to `next − 1` with none missing
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** none (data check after the run). **Tags:** —
- **Expected:** Every number from the series start to `counters/or.next − 1` has exactly one receipt; every approved payment has one; no rejected payment has one.
- **Don't assert:** —

#### TC-12-N2: No client can write the decision's documents, treasurer included
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-TREAS, S-ADMIN, U-CARLO, U-CARLO-2 (direct SDK writes). **Tags:** Provisional — SA-001 follow-up: `paymentPrivate`, `paymentRefs` and the screenshot's create-only Storage rule only (v1.1 review, S-MF-1: narrowed again; `receipts` and `counters` are covered by SA-001's deny-by-default with only `decidePayment` writing them, and households by SA-001 §3 "Clients never write households")
- **Action:** Each of these as each role:
  - set a payment's `status`; U-CARLO sets `reason`, `decidedBy` or `decidedByName` on his own payment PAY-1
  - create `receipts/OR-99999`; change `counters/or.next`
  - delete `paymentRefs/…`; edit `monthlyTotals`
  - U-CARLO writes `households/HH-P` `paidCentavos`, `balanceCentavos`, `pendingCentavos` or `openBills`
  - U-CARLO creates a notification addressed to U-CARLO-2
  - write an `auditLog` entry
  - write `paymentPrivate/PAY-1`
  - U-CARLO overwrites, then deletes, `proofs/HH-P/{PAY-1}.jpg` after submission (cross-reference TC-10-J8)
- **Expected:** Every write refused; each target re-read afterwards is unchanged.
- **Don't assert:** —

#### TC-12-N3: Household totals reconcile after the approve and reject cases
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** none. **Tags:** Provisional — SA-001 follow-up: `pendingCentavos` (v1.1: tag added)
- **Expected:** For each fixture household, `paidCentavos` = Σ approved non-void dues payments; `pendingCentavos` = Σ pending; `balanceCentavos` = Σ every bill line of the household, **including** the opening balance's "Balance before {first period}" line (REQ-008 decision 3) − (`paidCentavos` + opening credit, which joins the payment pool, REQ-009 r3). (v1.1 review: v1's "billed − paid − opening credit" left out the opening line.)
- **Don't assert:** —

#### TC-12-N4: The decision transaction writes all or nothing
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Emulator only (v1.1 review, S-MF-3: needs Dev's fault-injection hook) · Staging note: fault injected in the notification or log write
- **Expected:** With a failure mid-transaction, no receipt, no counter change, no status change, no totals change, no reservation delete, no notification.
- **Don't assert:** —

#### TC-12-N5: Function logs hold ids and receipt numbers only
**Priority** P2 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** none (log read). **Tags:** Staging note: function log access
- **Expected:** No names, full references, proof paths or rejection reasons in logs.
- **Don't assert:** —

## X. Exploratory charters

#### TC-12-X1: 20 minutes trying to get two receipts for one payment
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** Two treasurers on two phones and a laptop. **Tags:** —
- **Charter:** Double-tap, airplane mode at each step, reload mid-approve, approve and reject from different devices, approve during a void, switch to another app and back. Time-box 20 min; check receipts and counter after each attempt.

#### TC-12-X2: 15 minutes as a treasurer who is also a homeowner
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** S-TREAS-HO. **Tags:** —
- **Charter:** Use the switch, deep links, the "Approve and next" flow and direct calls to try to decide your own household's payment. Time-box 15 min.

---

## Cases that hinge on open decisions or drafts

| Open item | Who decides | Cases |
|---|---|---|
| Decision 2: the board names a second treasurer before go-live (now **required** under decision 7 (a)) | HOA board | Process only; G5 and the F-block assume two treasurers |
| Decision 6 DPO confirmation (screenshot access): **working default (Q24), pending, not blocking** (v1.2); REQ-010 decision 7 (pre-join data readable through the SDK) DPO confirmation | DPO | B8, B17; D22 (NG-7) |
| **(v1.2)** Q21: do e-wallet references repeat across providers? **Working default:** single key; the treasurer confirms before go-live | Treasurer | E1 to E8 |
| **(v1.2)** Go-live checklist: the treasurer saves the receipt title (D5's answer) before go-live; until then every approval is refused (ruling (e)) | Treasurer | Process only; C29 to C31, A12, A13 prove the refusal and the notice |
| D5 (BIR receipt vs invoice): the title, not the numbering | Accountant via the board | None here (TC-13) |
| SA-001 follow-up (see Reviews (v1.1) for Sol Arch's list) | Sol Arch | Every case tagged Provisional |
| Dev test hooks: an injectable server clock and a fault-injection hook in `decidePayment` (CODING-STANDARDS follow-up) | Sol Arch / Dev | Every case tagged Emulator only: C13, D23, F13, F14, F15, N4 |
| New gaps NG-1 to NG-7 | BA | As tagged (only the named part waits) |
| *Closed in v1.1:* decision 7 (approved (a), 2026-11-28); G-1 to G-18 (REQ-012 r7) | — | — |

## Re-alignment (2026-12-13)

**v1.2, R1 re-alignment.** Sources: [R1-BLOCKED-CASES-PROPOSALS](../requirements/R1-BLOCKED-CASES-PROPOSALS.md) (owner: "Accept all (Recommended)", 2026-12-13; Q21, Q24, Q25 and "Cases with one part held (S3)"), [R1-REQ-REVISIONS-SOL-ARCH-REVIEW](../requirements/R1-REQ-REVISIONS-SOL-ARCH-REVIEW.md) (rulings (c), (e); should-fix 2, 8), REQ-012 **r9**, REQ-013 r8 (`config/receipt`), REQ-002 r5 (sign-in page after removal), REQ-010 r10 (`refKey()`), REQ-046 r3.1 decision 12 (`oldestUnpaidDue`), REQ-015 r6 (`summariseOpenBills()`). Layers on triaged cases are kept; new and rewritten cases read **Layer TBD** for QE.

| Case | What happened | Why |
|---|---|---|
| B8 | **Unblocked**: Working default (Q24), confirm with DPO | Q24: build the stricter rule now; DPO pending, not blocking |
| B17 | **Unblocked**: Working default (Q24), confirm with DPO | Q24 (same test as TC-10-K3) |
| G15 | **Rewritten** (Layer TBD): sign-in page with "Your access has changed. Sign in again." | REQ-012 r9 `@r9-changed`, REQ-002 r5, ruling (c) |
| E1, E2, E3, E4, E5, E6, E7 | **Working default (Q21)**, confirm with treasurer (tag only; Layer kept) | Single reference key |
| A12, A13 | **New**: Approvals-page notice, and gone after a title is saved | r9 scenario, ruling (e) |
| C29, C30, C31 | **New**: blank-title approval refused at the server, its copy, then approved with no number skipped | r9 check 4a, Q25 |
| C32, C33 | **New**: `oldestUnpaidDue` written by approval; null when nothing is open | REQ-046 decision 12 |
| C34 | **New**: blank-title refusal logged as a warning | r9 Data changes |
| D24 | **New**: reject unaffected by a blank title | r9 scenario |
| E8 | **New**: reservation found by the normalised key (Working default Q21) | Should-fix 8, `refKey()` |
| F23, F24 | **New**: check 4a after the repeat (check 2) and conflict (check 3) steps | r9 check order |

**Counts.** Before (v1.1): 167 live, 88 P1, 2 Blocked (B8, B17), 1 retired (F10). After the re-alignment: 179 live, 95 P1, 0 Blocked, 1 retired; 12 new (7 P1); 1 rewritten; 2 unblocked. **After the review fixes: 182 live, 97 P1, 0 Blocked, 1 retired; 15 new (9 P1); 12 working-default cases** (B8, B17 for Q24; E1 to E10 for Q21; corrected from "9", PA-9).

### Review fixes (2026-12-13)

Sources: QA-R1-REALIGN-PEER-REVIEW-A (PA-n), SA-R1-REALIGN-REVIEW (SA-n and answers), QA-R1-REALIGN-PEER-REVIEW-B (PB-8, PB-9), and the coordinator's fix plan.

| Finding | What I did |
|---|---|
| PA-7 | G9: the board's `decidePayment` call is TC-02-C1, one test with two ids |
| PA-8 | G15 now pairs with TC-02-I17 (treasurer on Approvals), not I3; Regression and "Not added here" updated |
| PA-9 | Working-default count corrected (now 12 with E9, E10) |
| PA-12 | C32, C33 tagged to run in two time zones |
| PA-15 | Old "role removed → no-access page" phrase removed from the Navigation bullet |
| SA-3 | C13 extended: other `monthlyTotals` fields unchanged, with a whole-document-set control; new **C35** (first approval of a month) |
| SA-4, SA-5, PB-8, PB-9 | New **E9** (approve the `~2` payment, `pendingCentavos` restored) and **E10** (reject frees only `~2`, with control); new BA gap **NG-10, must-fix before build**, quoting Sol Arch |
| SA-10 | `Lane: exclusive — config/receipt` added to every CFG-BLANK / CFG-NONE case (A12, A13, C29, C30, C31, C34, D24, F23, F24). The QE spec table is QE's |
| Answer 11 | "Sol Arch answers" added under NG-8 |
| SA-16 | **Not applied:** QA leaves Layer TBD on new cases (QE assigns layers). Sol Arch's suggested layers for QE: API for C29, C32, C33, E8 (and E9, E10, C35 by the same reasoning); UI only for C30 |

**Cases with one part held (S3), unchanged:** B18 (NG-3), C27 (NG-2), D22 (NG-7), F16 (NG-5), F18 (NG-6), H1 (NG-4), H7 (NG-1). No Q answered these; they still run without the named part.

**Not added here (owned elsewhere):** the `saveReceiptSettings` cases, the `config/receipt` read and write rules and the receipt-card copy are TC-13's; `summariseOpenBills()`'s own unit cases (cancelled bills excluded, null when nothing open) are TC-15's; the void-side `oldestUnpaidDue` is TC-14's; the sign-in page mechanism is TC-02's (G15 is one test with TC-02-I17).

**Register, enumeration, plan:** register rows 24 (`oldestUnpaidDue`, deliberately not read in R1) and 25 (`config/receipt.title`); enumeration rows for a blank title and for a conflict with a blank title; Acceptance gains four r9 scenarios; Regression gains `config/receipt`, `summariseOpenBills()`, sign-in page and `refKey()`; fixtures gain the seeded title and CFG-BLANK / CFG-NONE. **Smoke:** unchanged (the notice sits on an existing page).

## v1.1 change log (for QE)

Source moved from REQ-012 **r4–r6** to **r8** (r7: TC-12 G-1 to G-18 and TC-14 G-9 answered; r8: decision 7 approved (a), own-household waiting scenario, "Received from on the receipt" from REQ-013 decision 8 (a)). Related REQs read: REQ-009 r3/r5 (no per-bill paid amounts; pre-join rows), REQ-010 r8/r9 (`reason` on the summary, `updatedAt`, decision 7), REQ-011 r5 (catalogue and pre-join rows), REQ-013 decision 8 (a), REQ-004 decision 9 (c), REQ-008 decision 3 (opening line). v1 was not QE-triaged, so **every case, new or changed, carried the `TBD` layer placeholder for QE** (set at QE triage, 2026-12-07).

**Retired (1), id kept, never reused:**
- **F10** "An approval at the month boundary counts in the Manila month; a closed month is refused": mixed three behaviours and asserted only "Try again" (v1 G-8). Replaced by F13, F14, F15.

**Changed: expected result now follows the r7/r8 answer (gap or blocked tag removed)** (21):
- A1 (G-9: badge counts every pending dues payment, equals the list) · A3 (G-10: reference as typed) · A6 (G-9: refreshes without a reload after one's own decision) · A7 (G-11: load-failure copy and "Try again") · B1 (G-12: "Balance now"; "Also awaiting" hidden at ₱0.00) · C3 (G-13: the oldest payment the treasurer can decide) · C9 (G-3: REQ-011 catalogue text, members linked at submission) · C14 (G-2: lines; paid total up; no per-bill amount) · C17 (G-5: receipt lines and stored negative balance; screen wording moved to C21, C22) · D2 (G-14: "Submitted by mistake" is a preset) · D8 (G-1: spouse sees the reason; P2 → P1) · D10 (G-3: catalogue text) · F8 (G-15: copy, review reloads) · F9 (G-6: voided copy) · G4 (G-16 and decision 7 (a): Friday Dec 4 → marked Wednesday Dec 9) · G6 (G-17: role-removed copy) · G10 (decision 7 (a): waits; option (b) removed) · H2 (G-7: reject refused too) · H4 (G-4: "made before you joined" text) · I3 (G-18: read-only outcome line; P2 → P1) · L2 (G-11: reject-failure copy; P2 → P1).

**Changed for another r7/r8 reason** (2):
- C16: October's "₱800.00 still owing" is now asserted as derived from the paid total, with no paid amount on the bill (REQ-009 r3). H1: HH-D has nobody linked when deactivated (REQ-004 decision 9 (c), was TC-04 G-27), so no notification is written; the reject toast is NG-4.

**Tag-only** (14): Provisional narrowed to the item SA-001 lacks: C6, C8, E2, E3, N2. Provisional dropped (SA-001 carries `monthlyTotals.duesCentavos`): C13. Provisional added (check order or `decidedByName`, never tagged in v1): F1, F3, F4, F5, M2. Provisional added (`pendingCentavos` isn't in SA-001): C12, N3. B8: note that SA-001's Storage row still lists admin.

**Priority changes:** D8, I3, L2 P2 → P1.

**New (46), Layer `TBD` for QE:**
- A9 (other treasurer's badge on page change), A10 (own household counted), A11 (Try again).
- B11, B12 ("Balance now" / "Also awaiting approval"), B13, B14 (reference as typed, Copy), B15, B16 ("Received from on the receipt"), B17 (non-uploader member refused; a v1 omission under decision 6).
- C21, C22 (credit in each screen's copy), C23 (no bill written), C24 (`openBills`), C25, C26, C27 (next-payment rule), C28 (second partial: lines are the before/after difference).
- D19 ("Submitted by mistake"), D20 (reason on the payment summary), D21 (no rejection notice to a later member), D22 (reason hidden on a pre-join row), D23 (reject in a closed month).
- E7 (reference freed after "Submitted by mistake").
- F13, F14, F15 (replace F10), F16 (reject when changed since opened), F17 (voided conflict for the original approver).
- G11 (submitter note), G12, G13, G14 (working-day marker: Manila midnight, weekend, holiday and year end), G15 (no-access page within a minute), G16 (marker only for a treasurer's own household).
- H5 (non-dues not listed or counted), H6 (no "Receipt ready" for a later member), H7 (mixed recipients in one approval).
- I7, I8 (rejected and voided read-only), I9, I10 ("This payment can't be found."), I11 (back link), I12 (Void only on approved).
- K9 (Copy button accessibility). M3 ("Rejected: {reason}" the same on every screen).

**Register and enumeration:** register rows 1–5, 8, 9, 10, 12, 14, 16 changed; rows 17–21 added (`updatedAt`, reference as typed, `voidedByName`, `kind`, bills never written). Enumeration rows changed: changed-since-opened (reject now F16), voided (copy; same-approver cell F17), non-dues (reject refused), deactivated (nobody linked), closed month (reject as usual, D23). New table: what the review route opens, by state.

**Fixtures added or changed:** PAY-1T (reference typed with spaces); PAY-CR1, PAY-CR2; HH-MT and PAY-M (Mark's own submission); HH-D now has nobody linked; U-BEN's `linkedAt` after submission; U-CARLO-3 (H7 only). `COVERAGE-MAP.md` is QE's to update.

**Smoke:** unchanged.

### Review fixes (2026-12-07)

Applied after the two reviews below. Ids for new cases were given by the coordinator (F18, F19, F20) or taken above the block's maximum; none reused.

**New (9), Layer `TBD` for QE:** B18 ("Balance now" in credit, NG-3 placeholder) · F18 (decider reverses her own rejection, NG-6) · F19 (check 1 before check 2: no success toast after role removal or linking) · F20 (approve and reject at the same instant) · F21 (original approver rejects a voided payment; F17 variant) · F22 (`next == rangeEnd` issues the last number) · G17 (removed treasurer with a valid token can't read the screenshot or `paymentPrivate`) · G18, G19 (refused cells of the approved, rejected and voided rows). New P1: F18, F19, F20, G17.

**Changed (v1 cases, not already in the lists above)** (8): G3 (re-pointed to S-TREAS-2 / PAY-M; approve **and** reject refused, reservation kept) · F6, F7 (CS-8 negative control) · F11 (Provisional `rangeEnd`) · N4 (Emulator only) · C7, H3 (Provisional `receivedFromName`) · D9 (Provisional `pendingCentavos`).

**Changed again (already v1.1 changes or new):** N2 (six more client writes, tag narrowed) · N3 (formula includes the opening "Balance before…" line) · C13, F13, F14, F15, D23 (Emulator only, injected server clock, two time zones; "controllable clock" staging note removed) · G4, G12, G13, G14, G16 (browser clock, two time zones; G12's UTC arithmetic corrected) · D22 (retyped UI/UX; NG-7) · F8, F16, H2, I10, G11, B15 (Provisional tags) · B17, G15 (cross-references to TC-10-K3, TC-02-I3).

**Plan sections:** enumeration columns regrouped (P-MF-1) and every refused cell in the approved, rejected and voided rows names a case; new rows for `next == rangeEnd` and simultaneous approve/reject; register rows 22, 23 (reservation kept on approve and on void); Acceptance, failure patterns and mandatory types updated (F9, F13 under Negative); tag legend gains Emulator only, Two time zones and Cross-reference.

**Cross-references (no second test; run once, report both):** B17 ≡ TC-10-K3 · G15 ≡ TC-02-I3 · N2's screenshot overwrite/delete ≡ TC-10-J8 · D22 with TC-09's pre-join rows · H6 with TC-13's "Receipt ready" recipients.

## Reviews (v1.1)

**Peer review: Pass with must-fix (independent QA, 2026-11-29).** All applied.

| Item | Applied |
|---|---|
| P-MF-1 Enumeration columns mismatched; add F18 (decider reverses her rejection, NG-6) and the voided × original approver × reject cell | Applied: columns regrouped; F18, F21; NG-6 |
| P-MF-2 G3 removed S-TREAS-HO from HH-F, breaking A10, C25, C27, G1, G10; "Refused" for which action | Applied: re-pointed to S-TREAS-2 / PAY-M, approve and reject both refused |
| G12 UTC arithmetic wrong | Applied (Dec 8, 23:59 UTC = Dec 9, 7:59 AM Manila, marked; UTC-midnight version late until 8:00 AM Manila) |
| F20 approve and reject at once | Applied |
| NG-3 placeholder case | Applied: B18 |
| F6, F7 CS-8 negative control | Applied |
| `next == rangeEnd` succeeds | Applied: F22 |
| N3 formula vs REQ-008 opening line | Applied |
| D22 screen-only; raise NG-7 | Applied |
| Register row 11: kept on approve and void | Applied: rows 22, 23 |
| Mandatory types: F13, F9 under Negative | Applied |

**Sol Arch review: Pass with must-fix (2026-11-29).** All applied.

| Item | Applied |
|---|---|
| S-MF-1 N2: households totals, notifications to others, `auditLog`, `paymentPrivate`, decision fields on own payment, screenshot overwrite/delete; narrow the tag | Applied |
| S-MF-2 F19 (check 1 before check 2); a case id in every refused cell of the approved, rejected, voided rows | Applied: F19, G18, G19 |
| S-MF-3 Emulator only for F13, F14, F15, D23, N4; injectable server clock and fault injection; G4, G12–G14 keep the browser clock | Applied (C13 also marked: it needs the server date) |
| Provisional tags where SA-001 lacks the item (H2, I10, G3, G11, B15, C7, H3, F11, F8, D9) | Applied (F16, F22 also tagged for the same fields) |
| Removed treasurer with a valid token reads screenshot / `paymentPrivate` (L-004) | Applied: G17 |

**Owner standards (2026-11-30), applied:** every date-dependent case names two or more time zones and seeds fixed instants (C13, D23, F13–F15, G4, G12–G14, G16); scenarios owned elsewhere are cross-referenced, not repeated (see Cross-references above).

**SA-001 follow-ups raised by Sol Arch** (architecture document changes, not plan changes; the Provisional tags lift when these land):
- The screenshot Storage rule: uploader and treasurer-role holders only, create-only (SA-001's Storage row still says "that household, admin, treasurer").
- Flow 1: the actor (treasurer only, not "Treasurer or Admin"), REQ-012's check order (role → repeat → not pending → changed since opened → decide), and member notifications written in the same transaction.
- §4.2 data model fields: `payments` `kind`, `submittedBy`, `updatedAt`, `decidedByName`, `voidedByName`; `paymentPrivate`; the receipt snapshot (issue date, lines, balance after, received-from, approved by); `counters/or` `prefix`, `width`, `rangeEnd`; `households` `pendingCentavos`, `openBills`; `paymentRefs` deleted on reject, kept on void.
- An explicit functions-only list of collections (no client writes).
- An injectable server clock (and a fault-injection hook) in CODING-STANDARDS.

## Coverage summary

| Block | Scope | Cases (live) | P1 | New in v1.1 | Changed in v1.1 | Retired |
|---|---|---|---|---|---|---|
| A | Queue | 11 | 5 | 3 | 4 | 0 |
| B | Review screen | 18 | 11 | 8 | 2 | 0 |
| C | Approve | 28 | 19 | 8 | 10 | 0 |
| D | Reject | 23 | 13 | 5 | 4 | 0 |
| E | Reference freed or kept | 7 | 5 | 1 | 2 | 0 |
| F | Repeats, stale screens, concurrency | 21 | 11 | 10 | 9 | 1 |
| G | Self-approval and roles | 19 | 10 | 9 | 4 | 0 |
| H | Special payments | 7 | 6 | 3 | 4 | 0 |
| I | Navigation, read-only review | 12 | 2 | 6 | 1 | 0 |
| K | Usability, WCAG 2.2 AA, 375 px | 9 | 1 | 1 | 0 | 0 |
| L | Errors | 2 | 2 | 0 | 1 | 0 |
| M | Copy consistency | 3 | 0 | 1 | 1 | 0 |
| N | Data integrity, rules | 5 | 3 | 0 | 3 | 0 |
| X | Exploratory | 2 | 0 | 0 | 0 | 0 |
| **Total** | | **167** | **88** | **55** | **45** | **1** |
| **v1.2** (R1 re-alignment) | A +2, C +6, D +1, E +1, F +2 | **179** | **95** | 12 new | G15 rewritten; B8, B17 unblocked | 1 |
| **v1.2 review fixes** | C +1 (C35), E +2 (E9, E10); C13 extended | **182** | **97** | 15 new | as above, plus C13 | 1 |

"Changed in v1.1" counts v1 cases whose text changed in v1.1 (including the review fixes); new cases are counted only as new. v1 had 113 cases (64 P1). v1.1: 113 − 1 retired + 55 new = **167 live cases** (168 ids), **88 P1** (64 from v1 + 3 raised + 21 new; F10 was P2). Every Gherkin scenario in REQ-012 r8 maps to at least one case (Acceptance table). Every mandatory type is covered: negative (G, H2, H5, F incl. F9, F13, F18, F19, F21, D1, D3, I9, I10, A7, L), boundary (F7, F11, F13–F15, F20, F22, D5, G4, G12–G14, C14–C17, C27, C28, A8, A10, B12, B18), usability (K, A7, L1, L2), navigation (I, C3, C25–C27, G15).

## Requirement gaps for the BA

### G-1 to G-18 (raised in v1): all answered by REQ-012 r7

Every v1 gap is answered in REQ-012 r7 (Data changes, Clarifications from the test plan, scenarios and copy of record) and [GAP-ANSWERS-TC-12-17](GAP-ANSWERS-TC-12-17.md). Decision 7 is approved (a) in r8. No v1 gap is left open; cases updated are listed in the v1.1 change log.

| # | Gap (v1) | r7 answer | Cases |
|---|---|---|---|
| G-1 | Where the rejection reason is stored | `payments/{id}`, household-readable; hidden on pre-join rows | D8, D20, D22 |
| G-2 | Per-bill paid amounts | None; bills read only; paid total, balance and `openBills` recalculated; lines = before/after difference | C14, C16, C23, C24, C28 |
| G-3 | Notification texts | REQ-011 catalogue wins | C9, D10 |
| G-4 | Reference to a new owner | "Made before you joined" approval text; no "Receipt ready"; no rejection notice | H4, H6, H7, D21 |
| G-5 | Credit display | Each screen's own copy (statement "₱x credit", dashboard "₱0.00" + "₱x credit", receipt "₱x credit") | C17, C21, C22 |
| G-6 | Conflict copy for voided | "This payment was approved and then voided by {name}. Nothing was changed." | F9, F17 |
| G-7 | Non-dues reject | Refused for approve and reject; not listed | H2, H5, I10 |
| G-8 | Closed-month copy; reject | "Couldn't approve. The month has just closed. Try again."; reject skips the check | F13, F14, D23 |
| G-9 | Badge | Counts every pending dues payment incl. own household; count query, not live | A1, A6, A9, A10 |
| G-10 | Reference display | As typed; "Copy" copies normalised | A3, B13, B14, K9 |
| G-11 | Load and reject failure copy | Two sentences; dialog keeps the reason | A7, A11, L2 |
| G-12 | Balance before this payment | "Balance now" plus "Also awaiting approval from this lot" | B1, B11, B12 |
| G-13 | Next payment | Oldest the treasurer can decide; else the list | C3, C25, C26, C27 |
| G-14 | "Submitted by mistake" | Fourth preset | D2, D19, E7 |
| G-15 | Changed since opened | Only another decision in R1; QA seeds `updatedAt`; copy given | F8, F16 |
| G-16 | Working days | Monday to Friday, Manila; from 12:00 AM on the third working day; holidays not excluded | G4, G12, G13, G14 |
| G-17 | Role removed copy | "You no longer have the treasurer role, so nothing was changed."; no-access page within a minute | G6, G15 |
| G-18 | Review of a decided payment | Read-only outcome line, back link, Void on approved; unknown id "can't be found" | I3, I7–I12 |

### New gaps found in REQ-012 r8 (v1.1)

Cases citing these assert only what holds under every reading.

| # | Gap | Where it bites |
|---|---|---|
| NG-1 | **A submitter re-linked after submitting.** REQ-012 Data changes give the "made before you joined" text to anyone whose `linkedAt` is later than `submittedAt`; REQ-011 r5's catalogue row and REQ-009 r5 (G-2) exempt the payment's submitter ("and didn't submit it", "unless the viewer submitted it"). A submitter who was removed and linked again before the decision gets different texts under the two rules. Which wins? | H7 |
| NG-2 | **"Needs another treasurer" in the G-13 scenario.** The scenario shows Blk 9 Lot 3's payment marked when it is the only one left, with no age stated; the G-16 rule marks it only from the third working day. Is the marker purely age-based (and the scenario assumes an old payment), or also shown to a treasurer who can't decide it? | C27, G4 |
| NG-3 | **"Balance now" when the lot is in credit.** The review has no copy for a negative `balanceCentavos` (REQ-012 r7 G-5 lists the statement, dashboard and receipt wordings only). "₱0.00" plus "₱x credit", "₱x credit", or "−₱x"? This matters most when the treasurer is deciding whether a payment overpays | B1, B11 (no case asserts the credit case yet) |
| NG-4 | **Reject toast for a household with nobody linked.** "Payment rejected. {lot} has been notified in the portal." is false when no member is linked: every deactivated household under REQ-004 decision 9 (c), and any lot whose members were all removed, while REQ-012 says such payments are still decided. Copy for this case, or should the toast drop the claim? | H1, D12 |
| NG-5 | **Changed-since-opened on reject.** "The review reloads", but the reject dialog and a typed reason (kept in `sessionStorage`): does the dialog stay open with the reason after the reload, or close with the reason kept for a second try, or cleared? | F16 |
| NG-6 | **A decider who changes her own decision.** No copy for a treasurer who rejected a payment and then presses Approve on a stale screen. The opposite direction has copy ("You already approved this payment as {OR no.}. Nothing was changed."), this one has none. Check 3's "This payment was rejected by {name} while you had it open" would name herself. Copy, e.g. "You already rejected this payment. Nothing was changed."? (v1.1 review) | F18 |
| NG-7 | **Privacy risk: the reason is hidden on screen only.** A member linked after a rejected payment (D21, D22) can still read `payments/{id}.reason` through the SDK, because the reason now lives on the household-readable summary (G-1). REQ-010 decision 7 accepted pre-join `refLast4`, `submittedBy` and `reason` in the SDK, with the DPO still to confirm. Please record in REQ-012 that this is covered by REQ-010 decision 7, and keep it on the DPO's list; "Other" reasons are free text and may name people despite the hint (v1.1 review) | D22, D21 |

### New gaps found in REQ-012 r9 (v1.2)

| # | Gap | Where it bites |
|---|---|---|
| NG-8 | **The Approvals notice when `config/receipt` can't be read.** REQ-012 r9 shows the notice "when the trimmed title is empty or the document is missing". A failed read (offline, permission) is neither. Show nothing, show the notice, or show the page's load-failure copy? Showing nothing hides a missed go-live step until the first refusal. **Sol Arch answers (v1.2 review, answer 11):** "Show nothing and log a client warning. The server refusal (C29, C30) is the real guard. A blocked notice must not block the queue, and a permission error here means misconfiguration, which the warning surfaces." Open for the BA until REQ-012 says so | A12 (asserts only the two stated states) |
| NG-10 | **Must-fix before build. The second payer's reservation and pending total (REQ-010 decision 12).** REQ-012 frees a reservation found through `refKey(ref)`, which is the base key and points at the first payer's payment, so `paymentRefs/{key}~2` is never freed; and REQ-010 doesn't say the script raises `pendingCentavos`, which approval then lowers. **Sol Arch rules (SA-4):** "at create, the payment stores the id of its reservation (`paymentPrivate.refDocId`: `refKey(ref)` for `submitPayment`, `refKey(ref) + "~2"` for the script). `decidePayment` deletes `paymentRefs/{refDocId}` only if it points at this payment. BA: one line each in REQ-010, REQ-012 and REQ-014." **Sol Arch rules (SA-5):** "Answer 2 makes the script write exactly what `submitPayment` writes", including "`households.pendingCentavos` raised by the amount" | E9, E10 (written to the ruling, "pending gap NG-10"); E2, E3, E8 still hold under it |
| NG-9 | **The notice on the review screen.** The notice is "above the list of payments". A treasurer who opens a payment from a "payment submitted" notification lands on the review, not the list, and learns only from C30's refusal. Is the review meant to show it too? | A12, C30 |

## QE triage

*QE-owned. Triaged 2026-12-07 against TC-12 v1.1 (owner-approved 2026-12-07, "Approve all six"), REQ-012 r8 and SA-001 r6 Final. v1 was never triaged, so this is the first triage. QA owns everything above this line. QE changed only:*

- *the **Layer** field of all 167 live cases;*
- *the Tags line of G4, which gained `Provisional — SA-001 follow-up: how the Approvals list learns that a household has a treasurer member` (finding 2).*

*Retired F10's Layer field reads `n/a (retired)`; three change-log lines were reworded (finding 1).*

### Shape

| Layer | Cases | P1 | Of the 164 automated | Blocked | NG-n part held | *Provisional* | Notes |
|---|---|---|---|---|---|---|---|
| Unit | 40 | 16 | 24% | 0 | 2 | 5 | `shared/domain/` (ledger, dates, working days, check order) and `web/src/features/approvals/` (Dev) |
| API | 72 | 52 | 44% | 2 | 4 | 26 | all on the emulator. 5 *Emulator only* (injected server clock or fault hook). 5 are cross-references run by another plan's test |
| UI | 51 | 19 | 31% | 0 | 1 | 4 | 2 in the `mobile` project (K1, K2). 4 `exclusive` (A4, A6, A8, A9). 6 are cross-references run by another plan's test |
| Journey | 1 | 1 | <1% | 0 | 0 | 0 | C4: submit → approve → "Approved · OR-00093" for the household |
| Manual | 3 | 0 | — | 0 | 0 | 0 | K8 real phone, X1 and X2 charters |
| **Total** | **167** | **88** | | **2** | **7** | **35** | **165** runnable once the app exists. 11 rows are cross-references owned elsewhere |

**The shape is API-heavy, and that fits the feature.** REQ-012 is one transactional callable guarding money, a gap-free series and personal data. Most of its promises are "nothing else was written", and only the emulator can prove that. Unit carries every rule that has no server in the way:

- the allocation and receipt lines;
- the Manila month;
- the working-day marker;
- the check order;
- the presenters;
- the next-payment pick;
- the reject form.

UI carries what the treasurer sees and presses. Against the 70/20/10 aim, Unit is low. **Raised with Sol Arch:** if `decidePayment`'s outcome selection (the enumeration table: conflict, repeat, refuse) is one plain function `decisionCheck` (see the Unit list), F1, F3, F4, F9, F17, F18 and F21's *outcome* could move to Unit. Each would then keep one API test per enumeration row for "nothing written". QE kept them at API for now because their expected results are mostly writes that must not happen.

### Status rules applied

- **Nothing is Automated:** the real app doesn't exist (`main` holds the mock-ups only). Every row is **Planned**, **Blocked** or carries a held part.
- **Blocked (2): B8 and B17**, both P1, both `Blocked — DPO` (decision 6: screenshots to the uploader and treasurer-role holders only). Their specs are written, but their expected result isn't automated until the DPO confirms. B17 is run by TC-10-K3's test.
- **NG-n part held (7):** the case is automated now, without the part its NG names:
  - B18 (NG-3: the credit wording);
  - C27 (NG-2: the marker on a young payment);
  - D22 (NG-7, named under *Don't assert*, given the same treatment as in TC-04);
  - F16 (NG-5: the dialog after the reload);
  - F18 (NG-6: the message);
  - H1 (NG-4: the reject toast);
  - H7 (NG-1: the re-linked submitter).
- ***Provisional* (35):** every `Provisional — SA-001 follow-up` tag stays (34 from QA, plus G4's). SA-001 r6 still lacks:
  - `decidedByName` and `voidedByName`;
  - REQ-012's check order;
  - `paymentRefs` deleted on reject;
  - the receipt snapshot;
  - `pendingCentavos` and `openBills`;
  - `kind`, `submittedBy` and `updatedAt`;
  - `counters/or.rangeEnd`;
  - `paymentPrivate` and the screenshot Storage rule.

  Only the named item waits; the rest of each case is built now.
- ***Emulator only* (6):** C13, D23, F13, F14 and N4 at API need Dev's injectable server clock and fault-injection hook (CODING-STANDARDS follow-up). Until those exist they are **Planned (needs Dev hook)**. F15 is now Unit (finding 7), which meets the tag's intent because no real clock is ever read.
- **K1** is **Planned (needs DEF-001 fixed)**, as its tag says. It is a defect dependency, not an owner decision, so it isn't Blocked.
- **Decision 7 is option (a), approved.** G10 tests (a): the payment waits, and no board notification is written. Option (b) is not tested.

### Where the cases went, and why

- **Unit (40).** Rules with no server in the way:
  - **allocation and receipt lines** through `ledger.js`: partial (C14), balance after (C15), October's ₱800.00 derived from the paid total (C16), over-payment credit line and negative balance (C17), several months oldest first (C18), opening balance first (C19), a second partial payment's before/after difference (C28). C14, C15 and C16 share one fixture and run as one test that reports three ids. **`decidePayment` must call this same `allocate`**: C6 and C24 prove the wiring at API;
  - **the Manila month of an instant** at 23:59:59 and 00:00:00 (F15);
  - **the working-day marker** (G12, G13, G14, G16): Manila midnight versus UTC midnight, a weekend, holidays and the year end, a household with no treasurer;
  - **REQ-012's check order** (F19, G18, G19): check 1 (role, own household, submitter) runs before the repeat and conflict checks for every prior state;
  - **the review and queue presenters:**
    - the card line with the reference as typed (A3);
    - the review details, with "Also awaiting" hidden at ₱0.00 (B1);
    - the submitter's name rather than the owner on file (B3);
    - the replaced-QR line (B4, B5);
    - "Also awaiting" minus this payment (B12);
    - the reference as typed (B13);
    - credit not read as owed (B18);
    - the submitter mode (G11);
    - the rejected outcome line (I7);
    - a non-dues id treated as not found (I10);
    - "Void" offered on approved payments only (I12);
  - **"Approve and next"** (C25, C26, C27): skip the own household and own submissions; open the list when nothing decidable is left;
  - **in-flight guards** (C1, D17);
  - **decision copy:** the approve toast (C2), the reject toast (D12), the banned words (M1);
  - **the reject form:** presets (D2), "Other" empty or spaces (D3), typed (D4), 200 characters and the counter (D5);
  - **the reason draft** cleared on Cancel (D16).
- **API (72).** What `decidePayment`, the rules and Storage decide:
  - **approve:** status, totals, receipt record, received-from, decider fields, notifications, log, `pendingCentavos`, another household untouched, no bill written, `openBills`, reservation kept, deactivated household, a sale while pending, members who joined later (C5–C10, C12, C20, C23, C24, E4, H1, H3, H4, H7);
  - **reject:** balance and pending, notifications, no number and no reason in the log, server reason checks, "Submitted by mistake", reason on the summary, no notice to later members, the reservation freed or kept (D9–D11, D18–D21, E1–E3, E7);
  - **repeats and stale screens:** F1–F5, F9, F16–F18, F21, M2;
  - **races:** F6 and F20, with F6's CS-8 negative control;
  - **the receipt series:** F7 (with its negative control), F11, F22, N1;
  - **clock and fault cases, *Emulator only*:** C13, D23, F13, F14, N4;
  - **roles:** G2, G3, G5, G6, G8, G9, G10, H2;
  - **the list and badge queries** run as a treasurer (A1, A2, A10, H5, in the exclusive file);
  - **Storage** (B8, B9, B10);
  - **client writes refused and the stale-token read** (N2, G17);
  - **reconciliation and function logs** (N3, N5);
  - **cross-references** run by another plan's test: B17, E5, E6, F12, H6 (see *Cross-plan overlaps*).
- **UI (51).** What only the browser shows or does:
  - **the queue:** placeholders (A5), load failure and Try again (A7, A11), the empty message and the badge refreshing (A4, A6, A8, A9, `exclusive`);
  - **the review:**
    - screenshot alt text and full view (B2), screenshot failure (B6), Approve working without it (B7);
    - "Balance now" and "Also awaiting" read from the household (B11);
    - the clipboard (B14);
    - "Received from on the receipt" (B15, B16);
    - the next payment opening (C3);
    - the changed-since-opened reload (F8);
    - the own-household note (G1);
    - the marker on the list with a fixed browser clock (G4);
  - **the reject dialog:** D1, D6, D7, D13–D15, K4, K7, L2;
  - **navigation and the read-only review:** I1–I6, I8, I9, I11;
  - **access:** G7, plus G9's menu and route half;
  - **usability:** K1–K3, K5, K6, K9;
  - **the failed approve** (L1);
  - **the same reason on three screens** (M3);
  - **cross-references** run by another plan's test: C11, C21, C22, D8, D22, G15.

  **F8 stays UI** because its promise is that the screen sends `seenUpdatedAt` and reloads. If the client never sends it, the server check is useless, and only a browser proves the client sends it. The same test reads `counters/or` and the payment with the Admin SDK. F16 proves the server's refusal for reject at API. **G4 stays UI** as the one check that the list shows the marker; its boundaries are at Unit. **D15** automates the reload variant (the stated `sessionStorage` assumption). An app unloaded by the phone's OS is tried by hand in X1.
- **Journey (1): C4.** The homeowner submits PAY-1 (TC-10's screen), S-TREAS approves it, and U-CARLO's history reads "₱1,800.00 · Approved" with OR-00093. This is the pay-dues journey for the whole of R1's money flow. TC-10 and TC-13 should reference it instead of adding a second journey for the same flow (finding 12).
- **Manual (3):** K8 (30 approvals on a real phone), X1, X2.

### Unit scenarios for Dev

Dev writes these with the feature; QE reviews them against this list. Paths follow SA-001 §9 (`shared/domain/`, `web/src/features/approvals/`, `functions/src/payments/`). **Mutation check:** every module below must have **at least 85% of deliberate breaks caught** (for example Stryker on `shared/domain/` and `web/src/features/approvals/`). Planned mutants include: oldest-first order reversed; `>=` and `>` swapped at the third working day and at 200 characters; the Manila offset dropped; "Also awaiting" not subtracting this payment; check 1 moved after the repeat check; the reason trim removed; the skip rule ignoring `submittedBy`. Date modules run under `TZ=Asia/Manila`, `TZ=UTC` and `TZ=America/Los_Angeles`, with `now` passed in, never read.

| Module (anticipated) | Cases | Seam it needs |
|---|---|---|
| `shared/domain/ledger.js` | C14, C15, C16, C17, C18, C19, C28 | `allocate(bills, paidTotal)` → each bill's amount owing, oldest first, opening line first; `receiptLines(bills, paidBefore, paidAfter)` → the difference, plus "Advance payment (credit)"; `balanceFor`; `openBillsFor`. **`decidePayment` and the void function call these same functions.** C17's credit line and TC-13-B10 are the same rule: one table-driven test reports both |
| `shared/domain/dates.js` | F15 | `manilaPeriod(instant)` → `"2026-11"` / `"2026-12"` at 23:59:59 / 00:00:00 Manila. `decidePayment` uses it for `monthlyTotals` (C13, F14 prove that at API) |
| `shared/domain/workingDays.js` (on `dates.js`) | G12, G13, G14, G16 | `thirdWorkingDayStart(submittedAt)` (Monday to Friday, Manila, holidays not excluded); `needsAnotherTreasurer({ submittedAt, householdHasTreasurer, now })` |
| `shared/domain/paymentDecision.js` | F19, G18, G19 | `decisionCheck({ caller, staffRecord, memberships, payment, request, seenUpdatedAt })` → the first outcome in REQ-012's order: refuse (role, own household, submitter) → repeat (same result) → conflict (status, name) → changed since opened → proceed. **`decidePayment` must call it inside the transaction**, with the staff record re-read (G6 proves that at API). *Provisional: check order* |
| `web/src/features/approvals/approval-view.js` | A3, B1, B3, B4, B5, B12, B13, B18, G11, I7, I10, I12 | `queueCard(payment)`; `reviewDetails({ payment, paymentPrivate, household, qrHistory })`; `alsoAwaiting(pendingCentavos, amountCentavos)` (hidden at 0); `reviewMode({ payment, caller })` → decidable / own household / submitter / approved / rejected / voided / not found, with the controls each mode offers. Dates are formatted in Manila (finding 4) |
| `web/src/features/approvals/next-payment.js` | C25, C26, C27 | `nextDecidable(pendingOldestFirst, caller)` → the payment id, or `null` (open the list) |
| `web/src/features/approvals/review-controller.js` | C1, D17 | Approve and reject handlers with an injected decisions port: "Approving…" / "Rejecting…", both buttons disabled until the answer, one call per press |
| `web/src/features/approvals/decision-messages.js` | C2, D12, M1 | `decisionMessage(result)` and `decisionError(code, params)`: the copy of record for success, conflict, refusal and failure. **It also carries the copy half** of the API cases F1, F3, F4, F9, F13, F17, F21 and G6 (finding 5); the API tests assert the code and parameters (name, OR no.) |
| `web/src/features/approvals/reject-form.js` | D2, D3, D4, D5 | `REJECT_REASONS` (five presets in the copy-of-record order); `canSubmit({ choice, otherText })` (trimmed); `counter(otherText)` and the 200 limit |
| `web/src/features/approvals/reason-draft.js` | D16 | `saveDraft` / `loadDraft` / `clearDraft(storage, paymentId)` over an injected storage; a key that can't collide with TC-10's draft |

### Locator contract (asked of Dev)

TC-01's to TC-04's hooks still apply (menu items, `data-testid="toast"`, `data-action="cancel"`).

| Screen | Element | Hook |
|---|---|---|
| Menu | Approvals entry and badge | `data-action="nav-approvals"`, `data-testid="approvals-badge"` |
| Approvals list (12A) | Screen, intro line, list, card, placeholder, empty, error, Try again | `data-testid="screen-approvals"`, `approvals-intro`, `approvals-list`, `approval-card` (with `data-payment-id`), `approvals-loading`, `approvals-empty`, `approvals-error`; `data-action="approvals-retry"` |
| | Card's Review button, marker | `data-action="review-payment"`; `data-testid="needs-another-treasurer"` |
| Review (12B) | Screen, screenshot, full view, screenshot error | `data-testid="screen-payment-review"` (with `data-payment-id`), `review-screenshot`, `screenshot-full`, `screenshot-error` |
| | Detail rows | `data-testid="review-lot"`, `review-submitter`, `review-amount`, `review-reference`, `review-date-paid`, `review-balance-now`, `review-also-awaiting`, `review-received-from`, `review-qr-replaced` |
| | Copy, Approve, Reject, note in place of buttons | `data-action="copy-reference"`, `approve-payment`, `reject-payment`; `data-testid="review-note"` (with `data-note="own-household \| submitter"`) |
| | Error line on the review | `data-testid="review-error"` (conflict, changed since opened, role removed, closed month, failed save) |
| Read-only review | Outcome line, Void, back link, not found | `data-testid="review-outcome"` (with `data-status`), `data-action="void-payment"` (REQ-014), `data-action="back-to-approvals"`, `data-testid="payment-not-found"` |
| Reject dialog (12C) | Dialog, reasons, Other box, hint, counter, confirm, error | `data-testid="reject-dialog"`, `reject-reason` (radio group; each with `data-reason`), `reject-other-text`, `reject-other-hint`, `reject-other-counter`, `reject-error`; `data-action="confirm-reject"` |
| Routes | List and review | `#/approvals`, `#/approvals/payments/{id}` (as REQ-012) |

### Spec files

**New (planned, none written yet).** API specs go in `tests/specs/api/`, UI specs in `tests/specs/ui/`. Each API file runs against its **own emulator project id**, so `counters/or` and the project-wide pending count are file-local (finding 10).

| File | Layer | Cases |
|---|---|---|
| `api/decide-payment-approve.spec.js` | API | C5, C6, C7, C8, C9, C10, C12, C20, C23, C24, E4, H1, H3, H4, H7 |
| `api/decide-payment-reject.spec.js` | API | D9, D10, D11, D18, D19, D20, D21, E1 (with E7), E2, E3, E7 |
| `api/decide-payment-repeat.spec.js` | API | F1, F2, F3, F4, F5, F9, F16, F17 (with F21's setup), F18, F21, M2 |
| `api/decide-payment-race.spec.js` | API | F6 (with its negative control), F20 |
| `api/receipt-series.spec.js` | API | F7 (with its negative control), F11, F22, N1 (runs last) |
| `api/decide-payment-clock.spec.js` | API (*Emulator only*) | C13, D23, F13, F14, N4 |
| `api/decide-payment-roles.spec.js` | API | G2, G3, G5, G6, G8, G9, G10, H2 |
| `api/approvals-queue.exclusive.spec.js` | API | A1, A2, A10, H5 (project-wide pending count) |
| `api/storage-proofs.spec.js` | API | B8 (Blocked — DPO), B9, B10 |
| `api/rules-payment-decision.spec.js` | API | N2, G17 |
| `api/decide-payment-integrity.spec.js` | API | N3, N5 |
| `ui/approvals-queue.spec.js` | UI | A5, A7, A11, I1, I4, I5 |
| `ui/approvals-queue.exclusive.spec.js` | UI | A4, A6, A8, A9 (two contexts) |
| `ui/payment-review.spec.js` | UI | B2, B6, B7, B11, B14, B15, B16, C3, F8, G1, G4, I2, I3, I8, I9, I11, K3, K5, K6, K9, L1 |
| `ui/reject-dialog.spec.js` | UI | D1, D6, D7, D13, D14, D15, K4, K7, L2 |
| `ui/approvals-access.spec.js` | UI | G7 (with G9's menu and route rows), I6 |
| `ui/payment-review-phone.spec.js` | UI (`mobile`) | K1, K2 |
| `ui/decision-readback.spec.js` | UI | M3 |
| `ui/pay-approve-receipt.journey.spec.js` | Journey | C4 |

**Run by another plan's test** (no TC-12 file): B17 → TC-10-K3; C11 → TC-09-F1; C21 → TC-09-B5; C22 → TC-15-B3; D8 → TC-09-E3; D22 → TC-09-E17; E5 → TC-14-K2 (resubmission half: TC-10-C5); E6 → TC-10-C6; F12 → TC-14-H5; G15 → TC-02-I3 (`role-change-live.spec.js`, with Approvals open as a second page); H6 → TC-13-K9 (also TC-11-C16).

**Smoke.** The plan's three items:

1. **`SMK-treasurer-approvals`:** the menu item with a numeric badge; the intro line; the list or the empty message.
2. **`SMK-treasurer-payment-review`:** a seeded pending payment opens with the screenshot area, details, Approve and Reject. **Read-only: neither button is pressed.**
3. Admin has no payment approvals: **an assertion added to the existing `SMK-admin-nav`**, not a new row.

**Changed (when the real app exists):**

- `smoke.spec.js`: the rows above.
- `navigation.spec.js`: NAV-03 (one `aria-current`: I1, I11), NAV-04 (reload keeps the review route: I2), NAV-06 (the reject dialog doesn't close on Escape once a reason is typed: D13).
- Support:
  - fixtures HH-P, HH-CR, HH-A, HH-F, HH-D, HH-MT; PAY-1, PAY-1T, PAY-CR1, PAY-CR2, PAY-F, PAY-D, PAY-M; U-CARLO-3; the staff accounts including S-TREAS-REMOVED;
  - `counters/or` seeded per project (next 93, width 5, `rangeEnd` where a case sets it);
  - invented screenshots;
  - Admin SDK helpers for `updatedAt`, `linkedAt`, `kind`, `monthlyTotals.closed`, `paymentRefs`;
  - a role-removal helper that keeps the old ID token;
  - Dev's injectable server clock and fault hook;
  - a `page.route` hook that cuts the callable before it leaves (L1, L2);
  - a CS-8 build switch that disables the status check (emulator only) for the negative controls;
  - `.env.example` with names only.

### Automation order (highest consequence first)

1. **Harness:** environment guard, a per-file emulator project, seeded `counters/or`, fixtures and signed-in accounts, Admin SDK helpers, the old-token role removal, and Dev's clock and fault hooks.
2. **One receipt per payment, numbers without gaps (R-2):** F2, F5, F6, F7, F20, F3, N1, F11, F22, N4.
3. **Who may decide:**
   - G2, G3, G8, G9, G6, G10, G5, G17;
   - Unit `decisionCheck` (F19, G18, G19);
   - N2, B9, B10, H2.
4. **What an approval writes:** C6, C7, C5, C12, C23, C24, C20, C8, C9, C10, E4, H1, H3; Unit `ledger` (C14–C19, C28).
5. **What a rejection writes:** D18, D9, D11, E2, E3, D20, D10, D19, E1, E7.
6. **Stale screens:** F1, F4, F9, F16, F17, F18, F21, M2.
7. **Privacy of later members:** H4, H7, D21; C13, F13, F14, D23 (*Emulator only*).
8. **Unit (Dev, with the feature):** `dates`, `workingDays`, `approval-view`, `next-payment`, `review-controller`, `decision-messages`, `reject-form`, `reason-draft`.
9. **UI and the Journey:** C4, smoke, B7, B11, B15, B16, C3, F8, G1, D1, D7, L1, L2, I2, I3, I8, I9, G7.
10. **Queue and badge:** A1, A2, A10, H5, then A4, A6, A8, A9 (exclusive).
11. **Navigation and usability:** I1, I4, I5, I6, I11, G4, K-block, D6, D13–D15, A5, A7, A11, B2, B6, B14, M3, N3, N5.
12. **Manual:** K8, X1, X2.
13. **When the DPO confirms decision 6:** B8, and B17 through TC-10-K3.

### Implementation status

2026-12-07: **nothing automated.** The real app doesn't exist yet (`main` holds the mock-ups only, and Development is on hold). Every row is **Planned**, **Blocked** (B8, B17), or carries a held part as listed under *Status rules applied*.

### Cross-plan overlaps

No scenario is proven twice. Where two plans hold the same scenario, the plan whose REQ writes the data or owns the screen keeps the test, and the other id is reported by that same test. **TC-12 keeps:**

- B15 ≡ TC-13-C9, and B16 ≡ TC-13-C10 (the review screen, REQ-012).
- C9 ≡ TC-11-C4, D10 ≡ TC-11-C5, H4 ≡ TC-11-C15, D21 ≡ TC-11-C17 (`decidePayment` writes these notifications). H7 runs C4 and C15 together. TC-11 keeps only the "opens Dues & Payments" half at its own routing layer.
- D20 ≡ TC-10-K15 (REQ-012 writes the reason).
- E1 (with E7) ≡ TC-10-C4 (the reject path frees the reference).
- F22 ≡ TC-13-H4. F11 carries TC-13-H3's server half (status, counter, totals, no notification), and TC-13 keeps the run-out message. F7 carries TC-13-H2's numbering half (*proposed*; TC-13's header already defers gap-free numbers and run-out to TC-12).
- I8 ≡ TC-14-P6 (the read-only review, REQ-012 G-18).
- I5 carries TC-11-C3's "opens Approvals" half.
- N2 carries TC-10-J8 (screenshot overwrite and delete) and TC-13-F12's create-receipt and counter halves. TC-13-F12 keeps update and delete of receipts and `receiptPdfStatus`.
- C23 carries TC-15-L11's approval half; C24 carries TC-15-L9's approval steps.
- C17 and TC-13-B10 are one table-driven Unit test in `ledger.test.js`.

**Another plan keeps** (TC-12's row is a cross-reference):

- B17 → TC-10-K3;
- C11 → TC-09-F1;
- C21 → TC-09-B5;
- C22 → TC-15-B3;
- D8 → TC-09-E3;
- D22 → TC-09-E17;
- E5 → TC-14-K2 (the resubmission half: TC-10-C5);
- E6 → TC-10-C6;
- F12 → TC-14-H5;
- G15 → TC-02-I3;
- H6 → TC-13-K9 (also TC-11-C16).

**Partial, not duplicates:**

- H3 (the receipt record) with TC-13-C6 (the PDF);
- C6 (REQ-012's fields) with TC-13-C8 (REQ-013's snapshot fields);
- M3 with TC-15-D13. M3 adds the treasurer's read-only review; TC-15-D13 owns dashboard against statement.

TC-09 to TC-11 are not yet triaged, and TC-13 to TC-15 are being triaged now. The parent should reconcile these choices with those triages.

### Findings for QA

These are QE's reading of v1.1, for QA to accept or reject. Apart from finding 2, QE didn't change any case.

1. **Placeholder text.** So that a search for the placeholder layer finds nothing, the retired F10's Layer field now reads `n/a (retired)`, and three v1.1 change-log lines that quoted the placeholder were reworded with the same meaning, as in TC-13 to TC-17. No live case was affected.
2. **G4 gained a provisional tag.** Any treasurer sees the marker on PAY-F, so the list must know that HH-F has a treasurer member. SA-001 names no field or query for that, and a treasurer can't read other households' `members`. QE added `Provisional — SA-001 follow-up: how the Approvals list learns that a household has a treasurer member`. G12–G16 are Unit and take it as an input, so they stay untagged.
3. **A8 needs `Lane: exclusive`.** Its empty message is project-wide. QE runs it in `ui/approvals-queue.exclusive.spec.js`.
4. **Dates from timestamps without a two-zones tag.** The read-only lines (I3, I7, I8) and "Submitted …" (A3, B1, B2) show a Manila date from a timestamp. QE runs `approval-view`'s formatter in three zones anyway; QA may add the tag.
5. **Copy halves at Unit.** The conflict and refusal copy of F1, F3, F4, F9, F13, F17, F21 and G6 is asserted in `decision-messages.test.js`. Those API tests assert the error code and the parameters the copy needs. L1, L2 and F8 assert their copy on screen, at UI.
6. **Check order at Unit** (F19, G18, G19) through one `decisionCheck` that `decidePayment` calls. Single refusals at API (G2, G3, G6, G8, F1) prove the function uses it. If the order lives inside the handler, these three move to API.
7. **F15 is Unit**, not *Emulator only*. The boundary is `manilaPeriod(instant)`; C13 and F14 prove at API that `decidePayment` uses the injected clock's Manila month.
8. **G9's menu and route half** (board, guard, homeowner) runs as parameter rows in G7's UI test, reporting G9. The server half is the API row.
9. **NG-3's "where it bites" column** still says "no case asserts the credit case yet". B18 now does.
10. **Every approval asserts exact OR numbers** on the shared `counters/or`. Without a per-file emulator project, every approve spec would be `exclusive`.
11. **D15's real-phone OS unload** isn't automated (the reload variant is). X1's charter covers switching apps.
12. **One Journey per flow.** C4 is proposed as the pay-dues journey (submit → approve → "Approved · OR-00093"). TC-10's and TC-13's triages should reference it rather than add their own.

### For Sol Arch (and Dev)

- **35 cases wait on SA-001 follow-ups**, the list under *Status rules applied*. The check order, `decidedByName` / `voidedByName` and `paymentRefs`-on-reject carry the most P1s (F1, F3, F4, F5, F19, E2, E3).
- **Pure functions this triage depends on:**
  - `ledger.allocate` / `receiptLines`, called by `decidePayment`;
  - `paymentDecision.decisionCheck`;
  - `dates.manilaPeriod`;
  - `workingDays.needsAnotherTreasurer`.

  If any of them lives inside a handler or a screen, its Unit cases move up a layer. That is a design finding, not a test choice.
- **Test hooks:**
  - an injectable server clock and a fault-injection point in `decidePayment` (C13, D23, F13, F14, N4);
  - an emulator-only switch that disables the status check, for the CS-8 negative controls (F6, F7);
  - functions emulator logs captured for N5.
- **The marker's data source** (finding 2), and whether "Also awaiting" reads `households.pendingCentavos` directly (B11).
- **Shape:** Unit is 24% of the automated cases. QE recommends `decisionCheck` return the whole enumeration outcome, so F1, F3, F4, F9, F17, F18 and F21's outcome selection can drop to Unit.

### Cross-plan reconciliation (2026-12-07)

*Added when the six S3 triages (TC-12 to TC-17, run in parallel) were assembled. Where two triages claimed the same scenario, one test proves it; the rows in [COVERAGE-MAP.md](COVERAGE-MAP.md) carry the result. Layers are unchanged: a cross-reference keeps its own plan's layer, and its status names the test that proves it.*

- **Pay dues → approve → receipt has one Journey test.** TC-12-C4 and TC-13-B19 both proposed to be the only Journey. They run as one test in `pay-approve-receipt.journey.spec.js`, reporting both ids.
- **F22 is a cross-reference to TC-13-H4 (Unit).** The lower layer wins. The server's last-number wiring is already covered by F7 and F11 at API.
- **C23 and C24 keep the approval step.** TC-15-L11's approval half and TC-15-L9's approval step are reported by these tests; the plan whose requirement writes the data keeps the test.
- **After S2 was merged (2026-12-13):** I5's routing half is proven by TC-11-E4 (Unit), so I5 asserts only the landing on Approvals. D11 also reports TC-06-H5's reject half. TC-06-A21 and A22 own the activity-log sentences; C10 and D11 prove only that the entry is written.

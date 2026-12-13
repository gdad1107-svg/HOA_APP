# TC-14: Void an approved payment (v1.2)

| | |
|---|---|
| Enhancement / fix | Enhancement: new feature (treasurer voids an approved payment with a reason; balance recalculated; receipt kept, stamped and never reused; void counted in the month it is made). **v1.1 adds** (REQ-014 r7 to r9): the household paid-total design (bills never written; balance and `openBills` recalculated), reason-length copy and counter, the "Payment voided" notification rows and routes including "made before you joined", the board notice of every void (decision 8), the developer reinstatement script (decision 7 (a)), the same-treasurer retry toast, the statement note's condition, void-file states and the treasurer's two files, the submitter note, voids on a deactivated household, the credit toast, and the activity-log rule (who and when, pointing to the payment, never the reason). **v1.2 adds** (REQ-014 r10, R1 re-alignment): `households.voidedCount`, raised once in the void transaction and left alone by reinstatement (Q19, decision 9); `oldestUnpaidDue` written by the void (REQ-046 decision 12); the board void alert confirmed unconditional in REQ-011 r7 (Q6, closing NG-9) with the notice opening route `activityLog` (MF-5); reference-key cases become working defaults (Q21) |
| Source | [REQ-014 Void an approved payment](../requirements/REQ-014-void-an-approved-payment.md), **r10** (v1.2; approved by the owner 2026-12-13, "Approve all (Recommended)": R1-BLOCKED-CASES-PROPOSALS Q19, REQ-046 r3.1 follow-up `oldestUnpaidDue`, Sol Arch should-fix 8). Also REQ-011 **r7** (Q6: board void row unconditional; route `activityLog`). Before v1.2: **r9**. r6 was **approved** by the owner on 2026-11-28 ("Approve all as shown"), Option A. r7 answers TC-14 gaps G-1 to G-12 ([GAP-ANSWERS-TC-12-17](GAP-ANSWERS-TC-12-17.md)); r8 aligns the activity log to REQ-006; r9 records owner decisions **7 (a)** (`reinstatePayment` developer script) and **8 (yes)** (board notified of every void), approved 2026-11-28 ("Approve all") |
| Version | **v1.2** (file name unchanged) |
| Depends on / precedent | [REQ-012](../requirements/REQ-012-approve-or-reject-a-payment.md) r8 (approval transaction, self-decision refusal, stale-screen messages, read-only review of a voided payment, `paymentRefs` freed only on rejection), [REQ-013](../requirements/REQ-013-official-receipt-pdf.md) r7 (issued and void files, `getReceiptUrl`, `receiptPdfStatus` / `voidPdfStatus`, "Preparing receipt…", treasurer's two buttons, no "Receipt ready" for the void file), [REQ-009](../requirements/REQ-009-statement-of-account.md) **r3+** (all bills plus one stored paid total, no per-bill paid amounts; the receipts note only once a lot has a void; "Made before you joined" rows), [REQ-010](../requirements/REQ-010-submit-qr-payment.md) (reference reservation messages), [REQ-011](../requirements/REQ-011-in-app-notifications.md) r5 (catalogue rows "Payment voided", "made before you joined", board), [REQ-006](../requirements/REQ-006-activity-log.md) (`payment.voided` sentence "{actor} voided {OR no.} ({amount}, {lot})", reasons never in the log), [REQ-015](../requirements/REQ-015-homeowner-dashboard.md) r5 (`openBills`, balance tile, shared row "Void: {reason}"), [REQ-003](../requirements/REQ-003-household-directory.md) r6 (a household can only be deactivated once nobody is linked), [REQ-023](../requirements/REQ-023-collections-by-month.md) and [REQ-024](../requirements/REQ-024-fund-summary-and-close-month.md) (C1: minus line in the month of the void; R2 screens, both still Draft) |
| Sibling test documents | [TC-06](TC-06-activity-log-v1.md) (TC-06-A22, TC-06-H5: the void sentence and no reason), [TC-09](TC-09-statement-of-account-v1.md) (TC-09-B4, E2, F2), [TC-11](TC-11-in-app-notifications-v1.md) (TC-11-C10: catalogue delivery), [TC-12](TC-12-approve-or-reject-a-payment-v1.md) (TC-12-E5, F9, F12), [TC-13](TC-13-official-receipt-pdf-v1.md) (void-file states), [TC-15](TC-15-homeowner-dashboard-v1.md) (TC-15-D5, L3). Where a sibling owns a behaviour, the case here says "cross-reference" and checks only the void side |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (Open: the dialog must fit 375 px, TC-14-M3). No defect is open in this area (no code yet) |
| App version | **Anticipated.** No application code exists; the mock-up has no void. Approved UX: screens 14A–14C of [req-012-017-mockup.html](../mockups/req-012-017-mockup.html). **14A–14C still show the pre-C1 wording** (REQ-014 Sol Arch change 9, not applied) and none of the r7 copy: where they disagree with REQ-014 r9, REQ-014 wins |
| Source files / functions touched (anticipated) | `voidReceipt` callable; `shared/domain/ledger.js` (recalculates `balanceCentavos` and `openBills` from all bills and the new `paidCentavos`; bills are read, never written; **v1.2:** `summariseOpenBills()` returns `openBills` and `oldestUnpaidDue`); **(v1.2)** `households.voidedCount` (+1 in the void transaction); the shared `refKey()` used by `reinstatePayment` (REQ-010 r10); receipt PDF trigger (void branch, `void.pdf`, `voidPdfStatus`); `getReceiptUrl` (void version only for homeowners; refuses while preparing or failed); **`reinstatePayment` developer script** (v1.1); REQ-011 notify helper (member, "made before you joined" and board rows); Firestore rules for `payments`, `receipts`, `households`, `bills`, `monthlyTotals`, `paymentRefs`, `notifications`, `auditLog`; treasurer payment detail, void dialog and the two file buttons; Dues & Payments payment row and statement note; dashboard balance tile and recent payments; board Activity log route |
| Architecture | SA-001 r3 **Final** (§3 `voidReceipt`, §4.2 `receipts.voided`, `voidReason`, `households.paidCentavos` and `balanceCentavos`, Flow 1 point 2, §4.4 item 12, R-1, R-11). Re-checked 2026-11-29: SA-001 still does **not** carry `voidPeriod`, `voidedByName`, the closed-period check (nor the closed flag's field name), `void.pdf` / `voidPdfStatus` / `receiptPdfStatus` reset, `openBills`, `reinstatePayment` / `reinstatedFrom`, or the board notice. Cases asserting those keep **Provisional — SA-001 follow-up** |
| Environment | **Firebase Emulator Suite (Auth, Firestore, Functions, Storage) or `hoa-portal-staging` only. Never production.** Month-boundary cases need a controllable server clock (Staging note). The reinstatement script runs only against the emulator or staging. Both brands |
| Author / date | QA, 2026-11-28 (v1); QA, 2026-11-29 (v1.1); QA, 2026-12-07 (v1.1 review fixes, see Reviews (v1.1)); QA, 2026-12-13 (v1.2, R1 re-alignment) |
| Status | **v1.2 approved by the owner, 2026-12-13 ("Approve, send gaps"), R1 re-alignment.** Ready for QE triage of the new and rewritten cases (Layer `TBD — QE`); the new BA gaps are sent to the BA and are not decided by this approval See "Re-alignment (2026-12-13)" near the end. Before: **v1.1 approved** by the owner, 2026-12-07 ("Approve all six"). Drafted by QA 2026-11-29; peer review (and Sol Arch review for TC-12 to TC-14) applied 2026-12-07. Ready for QE triage; the NG-n gaps are not decided by this approval. History: v1 (against REQ-014 r6) was approved by the owner, 2026-11-28 ("Approve, send gaps"); not yet QE-triaged. |

**Tags used on cases**

- **Provisional — SA-001 follow-up**: asserts a design detail from REQ-014's Sol Arch review not yet in SA-001 (re-checked in v1.1, see Architecture row).
- **Blocked — D5**: the accountant's answer on "stamp VOID, keep the number" (go-live only, not the build). **Blocked — R2**: needs a screen from story 23 or 24. (v1's *Blocked — decision 7* and *Blocked — decision 8* are retired: both decisions are approved.)
- **NG-n** (v1.1): one named part of the expected result depends on a new gap for the BA (listed at the end); everything else in the case is runnable.
- **Working default (Q21): confirm with treasurer** (v1.2): the reference reservation key is the single normalised reference built by `refKey()`, no provider. The treasurer confirms before go-live that references never repeat across providers; if they do, the key becomes `{provider}_{ref}` and the case changes. (v1's *Gap G-n* tags are all resolved, see the change log.)
- **(v1.1: …)** in the Tags line: the case is new in v1.1, or its expected result changed in v1.1, with the source (r7 G-n, r8, r9 decision).
- **Retired in v1.1**: kept for the record with the reason; the id is never reused.
- **Staging note**: controllable server clock, admin SDK reads, two sessions at once, seeded closed month, script run.
- **TZ-2** (review fix, owner standard 2026-11-30): the case is date-dependent. Run it with the server clock **set to the stated fixed instant** (never today's real date) and with the test runner's machine in **at least two time zones: Asia/Manila (UTC+8) and UTC**; the expected result must be the same in both.

---

## Roles and what crosses between them

| Role | In this feature |
|---|---|
| **Treasurer** (`treasurer`) | The only role that voids, and not a payment of their own household (decision 4) or one they submitted (G-9). Sees the success, credit, conflict, failure, own-household and submitter messages. Downloads "Receipt PDF (void copy)" or "Original as issued". Sees "Reinstated from {OR no.}" on a reinstated payment and approves it normally |
| **Second treasurer** | Voids the first treasurer's household payments; the "two treasurers at once" partner; sees the conflict naming the voider |
| **Homeowner, currently linked, linked before the payment was submitted** (`linkedAt` before submission) | Reads "Void: {reason}" on payment history and the dashboard; gets "Payment voided: {amount}, {OR no.}. Reason: {reason}."; downloads the stamped receipt once ready; sees the balance go back up and the statement note |
| **Homeowner, currently linked, linked after the payment was submitted** (v1.1; includes someone removed and linked again, `linkedAt` decides) | Gets "A payment of {amount} made before you joined was voided. Your balance is updated."; sees "Void · Made before you joined" with no reason and no receipt number; no receipt download |
| **Former member, incl. a removed submitter** (review fix) | Gets no void notice of any kind (A7, A19) |
| **Board** (`board`) (v1.1) | Can't void. Gets "Payment voided by {name}: {amount}, {OR no.}, {lot}." for **every** void (decision 8), which opens the Activity log filtered to Payments. Reads the activity log entry |
| **Admin office staff**, **guard** | Can't void; no board notice |
| **Developer** (v1.1) | Runs `reinstatePayment` on the board's written request (decision 7 (a)): a new pending payment linked by `reinstatedFrom` |

### Test fixtures (invented; QE maps them to `.env`)

| Fixture | Lot | Members | Starting state |
|---|---|---|---|
| **HH-A** "ZZ Test Household A" | Blk 2 Lot 7 | U-ANA, U-CARLO (both linked before R-93 was submitted) | R-93: ₱1,800.00 approved Manila today, reference "9000000000093", submitted Manila today − 1 by U-CARLO; balance ₱0.00 |
| **HH-A2** (variant of HH-A) | Blk 2 Lot 7 | as HH-A | R-93 and a later R-94 (₱1,800.00), each covering one month |
| **HH-B** "ZZ Test Household B" | Blk 4 Lot 12 | U-JUAN | Paid ₱2,000.00 against ₱1,800.00 (₱200.00 credit), then a ₱1,800.00 bill: ₱1,600.00 due |
| **HH-C** "ZZ Test Household C" | Blk 6 Lot 4 | U-ROBERTO | Partial ₱1,000.00 approved against October |
| **HH-K** "ZZ Test Household K" | Blk 8 Lot 8 | U-KAREN | Large credit: ₱5,000.00 overpaid; one ₱1,800.00 receipt to void |
| **HH-K0** (v1.1) "ZZ Test Household K0" | Blk 8 Lot 9 | U-KAREN-2 | Credit of exactly ₱1,800.00; the ₱1,800.00 receipt R-98 to void (result ₱0.00) |
| **HH-P** (v1.1) "ZZ Test Household P" | Blk 7 Lot 1 | U-PEDRO | No bills yet; paid ₱1,800.00 ahead (R-97), so ₱1,800.00 credit |
| **HH-J** (v1.1) "ZZ Test Household J" | Blk 7 Lot 2 | U-JOY | Opening credit ₱500.00 (REQ-008), one bill corrected by −₱200.00 (REQ-046), two approved payments |
| **HH-D** (v1.1) "ZZ Test Household D" | Blk 3 Lot 5 | nobody (removed before deactivation, REQ-003 r6) | R-96 ₱1,800.00 approved, then household deactivated |
| **HH-R** (v1.1) "ZZ Test Household R" | Blk 5 Lot 3 | U-RITA | One rejected payment, never a void |
| **HH-S** (v1.1) "ZZ Test Household S" | Blk 4 Lot 1 | U-SARA | R-99 submitted by S-TREAS-2 while a member, approved by S-TREAS; S-TREAS-2 since removed from HH-S |
| **HH-T** "ZZ Test Household T" | Blk 9 Lot 3 | S-TREAS-HO, U-TINA (review fix) | Treasurer's own household, two approved payments: **R-101** submitted by U-TINA (own-household rule only: J5, J6, M9) and **R-102** submitted by S-TREAS-HO (own household **and** submitter: J10) |
| **HH-M** "ZZ Test Household M" | Blk 5 Lot 1 | U-MARIA | Untouched, never voided; checks that other households don't change |

| Account | Who |
|---|---|
| S-TREAS | ZZ Liza Santos, treasurer, no household |
| S-TREAS-2 | ZZ Mark Tan, treasurer, no household now (formerly HH-S) |
| S-TREAS-HO | Treasurer and member of HH-T |
| S-ADMIN, S-BOARD, S-BOARD-2, S-GUARD | ZZ Paolo Aquino, ZZ Rosa Board, ZZ Second Board, guard |
| S-BOARD-X (v1.1) | ZZ Former Board, board role removed before the void |
| S-MIXED (v1.2 review fix SA-9) | ZZ Mixed Roles: ID token claim `treasurer`, `staff/{uid}` role `board` (TC-02-B53's mismatched pair) |
| U-TINA (review fix) | ZZ Tina Member, homeowner, member of HH-T |
| U-ANA-RL (review fix) | ZZ Ana Relinked: was linked to HH-A before R-93 was submitted, removed, then linked again after it (new `linkedAt`) |
| U-STRANGER (review fix) | Signed-in account with no household and no staff role |
| U-BEN | ZZ Ben Cruz, linked to HH-A **after** R-93 was submitted (the REQ's "joined after" member; also stands in for a new owner after a sale) |
| DEV | The developer running `reinstatePayment` (staging service account) |

Reasons are invented ("ZZ Duplicate of R-90"). Receipt numbers below are written R-93, R-94 for the fixture's numbers; the real prefix comes from the series fixture. **"Today" means the seeded server clock's Manila date, never the real date** (review fix): fixtures are seeded relative to a fixed clock (default Nov 28, 2026 10:00 Asia/Manila = 02:00 UTC); dates in the REQ (Nov 28, Dec 3, 2026) show the arithmetic.

### Round-trip register

Treasurer voids → household, board, statement, receipt files, totals and log change; developer reinstates → treasurer approves. One row per field or status value. **(v1.1)** marks a row added or changed for r7–r9.

| # | Field / status | Written where, by whom | Read back where, by whom | Cases |
|---|---|---|---|---|
| 1 | `payments.status = voided` | `voidReceipt`, treasurer pressing "Void payment" | Treasurer payment detail "Void"; REQ-012 read-only review "Void · {OR no.} · by {name} on {date}: {reason}" (v1.1); household payment history and dashboard recent payments | A1, A2, P2, P6 |
| 2 | `voidReason` (v1.1: trimmed, 5–200) | `voidReceipt` from the dialog | Household history and dashboard "Void: {reason}" (**except** "Made before you joined" rows: "Void" only); member notification; PDF stamp; treasurer detail. **Never** in `auditLog` or the board notice | A2, A6, A13, A18, E1, E10, C18 |
| 3 | `voidedBy`, `voidedByName`, `voidedAt` | `voidReceipt` | `voidedByName`: the second treasurer's conflict message and the board notice "{name}" (v1.1). `voidedAt`: PDF stamp date, "Voided {date}" marker (REQ-023, R2). `voidedBy`: audit entry actor, **and read by `voidReceipt` itself on a repeat to choose the success result (same caller) or the conflict (anyone else)** (review fix) | H2, A12, E8, A8, D3, H3, H8 |
| 4 | `receipts.voided`, `voidReason`, `voidedAt`, `voidedBy`; number and snapshot unchanged | `voidReceipt` | Receipt PDF trigger (void branch); staff | A9, E2 |
| 5 | `receipts.voidPeriod` (`YYYY-MM`, Manila) | `voidReceipt` | REQ-023 collections (R2); proven at data level in R1 | G1, G2, H9 |
| 6 | Storage `void.pdf` (beside the kept `issued.pdf`) | Receipt PDF trigger | Homeowner (linked at submission) via `getReceiptUrl`; treasurer "Receipt PDF (void copy)" and "Original as issued" (v1.1, G-7) | E1–E5, E7 |
| 7 | ~~Bills' paid amounts (recalculated)~~ — **Retired in v1.1** | — | **Retired:** REQ-014 r7 (G-1) and REQ-009 r3: bills carry no paid amount and are never written by a void. Replaced by rows 7a and 8 | — |
| 7a | **Bills: read only, never written** (v1.1) | Nobody (the void reads them) | Each bill's paid amount is derived by `ledger.js` from bills and `paidCentavos` on the statement (REQ-009), oldest first. Proven by F12 (no write) and F2 (oldest-first) | F2, F12 |
| 8 | `households.paidCentavos` (down by the amount), `balanceCentavos`, `openBills` (recalculated) (v1.1) | `voidReceipt` via `ledger.js` | Statement balance and periods, dashboard tile and overdue warning, success or credit toast | A3, A4, F6, F8, F11, F13, P1 |
| 8a | **`households.oldestUnpaidDue`** (v1.2, REQ-046 decision 12) | `voidReceipt`, from the same `summariseOpenBills()` call as `openBills` | **Deliberately not shown in R1:** first read by REQ-018 (R2), accepted in REQ-046 decision 12. Checked at data level | F22, F23 |
| 9 | `households.pendingCentavos` (must **not** change) | — | Dashboard "awaiting approval" | A11, H13 |
| 10 | `monthlyTotals/{voidPeriod}.duesCentavos` (−amount) | `voidReceipt` | REQ-023/024 (R2); proven at data level in R1 | G1, G3, G4 |
| 11 | `paymentRefs/{ref}` (kept) | — (never deleted by a void) | `submitPayment`: "This reference number was already submitted on {date}…" | K1, K2, K4 |
| 12 | Notification "Payment voided", one per **currently linked** person, split by link time: those linked before the submission get this row (v1.1; reworded in review), id `payvoid_{paymentId}_{uid}` | `voidReceipt` | That person's bell "Payment voided: {amount}, {OR no.}. Reason: {reason}."; opens Dues & Payments | A6, A7, A19, P4 |
| 12a | Notification "Payment voided (joined after it was made)" (v1.1) | `voidReceipt` | Each currently linked person whose `linkedAt` is after the submission (incl. removed and linked again): "A payment of {amount} made before you joined was voided. Your balance is updated."; opens Dues & Payments | A13 |
| 13 | Board notification, one per board member (v1.1: unconditional, decision 8) | `voidReceipt` | Each board member's bell "Payment voided by {name}: {amount}, {OR no.}, {lot}."; opens Activity log, type Payments | A12, A14, A15, A16 |
| 14 | `auditLog` `payment.voided` (ids; who and when; points to the payment) (v1.1, r8) | `voidReceipt` | Board, treasurer: activity log "{actor} voided {OR no.} ({amount}, {lot})" (REQ-006, TC-06-A22) | A8, A18 |
| 15 | `payments.receiptPdfStatus` back to `preparing`; `receipts.voidPdfStatus` (v1.1) | `voidReceipt` (reset), PDF trigger (ready / failed) | Homeowner row: disabled "Preparing receipt…", then "Receipt PDF"; failure message | E6, E11, E12, E13, E14 |
| 16 | Statement note "Receipts show how a payment was applied on the day it was issued." (derived: lot has ≥ 1 voided payment; **v1.2:** read as `households.voidedCount > 0`, REQ-009 r7) (v1.1) | Nobody (derived from row 16a) | Every member's statement on Dues & Payments; staff statement | F4, F17, F18 |
| 16a | **`households.voidedCount`** (v1.2, Q19, decision 9; integer, missing means 0) | `voidReceipt`, +1 in the void transaction, once per void; never by reinstatement; no client writes | REQ-009's statement note through the existing household listener (TC-09-R1, R3 to R5 own the screen side) | F20, F21, N14, J14, F24 |
| 17 | `payments.reinstatedFrom` on a new **pending** payment (v1.1: unconditional, decision 7 (a)) | `reinstatePayment` developer script | Treasurer: Approvals and review show "Reinstated from {OR no.}". Household: NG-4 | N1, N4 |
| 18 | Reinstated payment's own receipt (new number) (v1.1) | `decidePayment` on approval | Treasurer and household like any receipt; the voided number stays void | N2, N6 |

No read-back cell is empty. Row 17's household side is NG-4 (not "deliberately not shown" until the BA says so).

### Status enumeration: "Only approved payments can be voided"

One row per status a payment can hold; columns are what the treasurer sees and what the server does. **(v1.1)** marks rows changed or added.

| Prior status | "Void" shown? | Server on `voidReceipt` | Cases |
|---|---|---|---|
| **pending** | No | Refused, nothing changes | D1 |
| **pending**, reinstated (`reinstatedFrom` set) (v1.1) | No (it's pending) | Refused as pending | N1, D1 |
| **rejected** | No | Refused, nothing changes | D2 |
| **approved** (another household) | **Yes** | Voids | A1 |
| **approved**, caller's own household | No; "This is your own household's payment. Another treasurer must void it." | Refused | J5, J6 |
| **approved**, caller is the submitter, no longer a member (v1.1) | No; "You submitted this payment. Another treasurer must void it." | Refused | J11, J7 |
| **approved**, caller is the submitter **and** still a member (v1.1) | No; which note is NG-7 | Refused | J10 |
| **approved**, household deactivated (v1.1, G-10) | Yes | Voids as usual | D5, D6 |
| **approved**, receipt PDF still preparing or failed | Yes | Voids; void file made from the snapshot | E9, E14 |
| **approved**, receipt dated in a closed month (v1.1) | Yes | Voids; closed month unchanged | G4 |
| **approved**, the void's own period already closed at the call (v1.1; set-up reworded in review) | Yes | Refused "Couldn't void. Try again."; retry lands in the new month; in a real race, the closed month's total never changes after its close | G5, G7 |
| **approved**, a reinstated payment after its approval (v1.1) | Yes | Voids like any approved payment | N10 |
| **voided**, by someone else, screen stale | Stale screen still shows Void | Refused: "{OR no.} was already voided by {name}. Nothing was changed." | H2, H7 |
| **voided**, same treasurer retrying (v1.1, G-4) | n/a (or stale tab) | Returns the original result, writes nothing; screen shows the success toast, **even if the void's month has closed since** (review fix) | H3, H8, H9, H10 |
| **voided**, another treasurer, void's month closed since (review fix) | No (or stale) | Conflict "{OR no.} was already voided by {name}…", never the closed-period refusal | D3, H2 |
| **voided**, caller is a homeowner (review fix) | No | Plain refusal (role check first): never the conflict or the success result | J3 |
| **voided** (fresh screen) | No | Refused (conflict for another treasurer) | D3 |
| **voided**, then reinstated (v1.1) | No | Stays voided, number kept; **v1.2:** `voidedCount` unchanged | N5, N14 |

---

## Test plan

### 1. Smoke

Adds a control on an existing treasurer screen, and (v1.1) a board-visible entry point. **Smoke additions for QE:**

1. The treasurer opens an approved fixture payment on REQ-012's review route `#/approvals/payments/{id}` (the treasurer payment detail) and sees **"Void"**; pressing it opens the dialog with the reason box, the counter "0/200" and "Void payment" disabled (no page error). Cancel closes it.
2. A homeowner's Dues & Payments shows a fixture **voided** payment as "Void: {reason}".
3. **(v1.1)** A board member's bell shows a fixture "Payment voided by …" notice; tapping it opens the Activity log filtered to Payments (no no-access page).
4. **(v1.1)** On a voided fixture payment the treasurer sees both "Receipt PDF (void copy)" and "Original as issued".

### 2. Acceptance

| REQ-014 r9 scenario | Cases |
|---|---|
| Void a payment approved by mistake | A1–A8, A18 |
| A member who joined after the payment is told without the details (G-3, G-8) | A13, E10, E16 |
| The void leaves a credit (G-11) | F6, F19 |
| Board members are told of every void (decision 8) | A12, A14, A15 |
| The number is never reused | B1, B2 |
| A mistaken void is reinstated by the developer (decision 7 (a)) | N1, N2, N4, N5 |
| A voided receipt is marked | E1, E2, E3, E4 |
| While the stamped file is being made (G-6) | E6, E7, E12 |
| Voiding needs a reason | C2, C3 |
| The reason must be 5 to 200 characters (G-2) | C4, C5, C6, C7, C14, C16 |
| The dialog says what will happen | C1, C9 |
| Pressing twice voids once | H1 |
| A dropped connection does not void twice (G-4) | H3, H10, H9 |
| Two treasurers void the same receipt | H2 |
| Only approved payments can be voided | D1, D2, D3 |
| The reference number stays used | K1, K2 |
| A void with a later payment already on the account | F1–F4 |
| The statement note shows only once the lot has a void (G-5) | F17 |
| Voiding an overpayment whose credit was already used | F5 |
| The treasurer role is removed while the receipt is open | H6 |
| A void at the month boundary | G5 |
| Admin office staff and board members can't void | J1, J2 |
| The treasurer can't void their own household's payment | J5, J6 |
| The treasurer can't void a payment they submitted (G-9) | J11, J7 |
| A payment from a deactivated household can be voided (G-10) | D5 |
| A void counts in the month it is made | G1, G2 |
| Voiding a receipt from a closed month | G4 |
| The save fails | L1, L2 |
| **(v1.2, r10)** A void is counted on the household, once (decision 9, Q19) | F20 (count, double press); the live note on an open statement: cross-reference TC-09-R5 |
| **(v1.2, r10)** A void that fails or is refused doesn't change the count | F21 |
| **(v1.2, r10)** Reinstatement leaves the void count unchanged | N14 |
| **(v1.2, r10)** A void keeps the oldest unpaid due date in step (REQ-046 decision 12) | F22, F23 |

Every r9 and r10 scenario maps to at least one case (v1.2: also the client-write refusal of `voidedCount`, J14, and a second void counting 2, F24). Data-changes rules without a scenario are covered too: bills never written (F12), `paidCentavos` (F11), `openBills` (F13), `receiptPdfStatus` reset (E13), notification ids (H10), audit without reason (A18).

### 3. Regression

- **Ledger (`shared/domain/ledger.js`) and `openBills`.** A void lowers `paidCentavos` and recalculates `balanceCentavos` and `openBills` from **all** bills. The same helper and fields are written by `decidePayment` (REQ-012), the billing run (REQ-008) and bill corrections (REQ-046), and read by REQ-009's statement, REQ-015's tile and overdue warning and REQ-018 (R2). Re-run TC-09 (B4, E2, F2; credit; opening credit), TC-12 (partial and multi-month approval, F12 void-and-approve), TC-15 (D5, L3 overdue) and TC-08's `openBills` cases after the void lands. **Top risk (v1.1):** two writers recalculating `openBills` and the balance on the same household at once (void + billing run, void + approval, two voids) or a retry that lands after midnight; any of them leaving the stored figures out of step with a fresh recalculation, or moving a total twice (H9–H12, F13, P5).
- **Receipt files and `getReceiptUrl` (TC-13).** A void adds the second file, resets `receiptPdfStatus` and switches what homeowners get. Re-run TC-13's file-state and access blocks with a voided receipt in the fixture, including the late issued render (E14) and "Receipt ready" not sent for the void file (E15).
- **Gap-free numbering (TC-12, TC-13-H2).** A void must not touch `counters/or`; a reinstated payment takes a new number (N2).
- **Reference reservation (TC-10, TC-12-E5).** A rejection deletes `paymentRefs`; a void must not; a reinstatement reuses the reference as an exception (NG-1). Re-run TC-12's "rejected reference can be submitted again" to prove the paths stay distinct.
- **Notifications (TC-11-C10)**: per-person fan-out with the "made before you joined" split (REQ-011 r5), the new board row, deterministic ids; removed members and removed board members get none. **(v1.2)** REQ-011 r7 drops the "only if decision 8" condition (Q6) and names the board route `activityLog` with type Payments handed over in memory (REQ-006 r6, MF-5): A14 asserts it; TC-06-P10 runs the same tap (cross-reference).
- **(v1.2) `voidedCount` and the statement note (TC-09-R1, R3 to R5).** The note now reads the household's `voidedCount` instead of the first page of payments. A void that forgets the increment, or a reinstatement that lowers it, makes the note wrong for every member. Re-run TC-09's R-cases with F20, F21, N14.
- **(v1.2) `summariseOpenBills()`** has six writers; the void is one. Re-run TC-12-C32/C33, TC-15's helper cases and TC-46's household-totals cases.
- **Activity log (TC-06-A22, H5)**: the void sentence and no reason.
- **Monthly totals and C1** feed R2's collections and month close: data-level cases in R1 (G-block); REQ-023/024 test plans will reuse G-block fixtures.
- **REQ-012 stale screens (TC-12-F9)**: "This payment was approved and then voided by {name}"; and the read-only review (P6).
- **Treasurer-who-is-a-homeowner switch (TC-02)**: the own-household rule now exists on two actions, plus the submitter rule.
- **Deactivated households (TC-03 block H)**: voids still work after deactivation (D5).

**Existing specs and screens QE should re-run:** `smoke.spec.js` (SMK-admin-* for Approvals and the payment detail, SMK-owner-* for Dues & Payments, plus the new board-bell item), `navigation.spec.js` NAV-06 (Escape on modals: the void dialog is an exception once text is typed) and NAV-07/NAV-08 (375 px, DEF-001); TC-06, TC-08, TC-09, TC-10, TC-11, TC-12, TC-13, TC-15 once written.

**Not affected:** sign-in (TC-01), directory search and import (TC-03 except block H), invitations (TC-04), privacy notice (TC-05), dues settings (TC-07), announcements (TC-16, TC-17), billing run generation (REQ-008) other than concurrent `openBills` writes (H11).

### Known failure patterns, checked

| Pattern | Applies? | Cases |
|---|---|---|
| Copy promises what the code doesn't do | Yes: "balance is back to {amount}", "now has {amount} credit", "goes back up by", "kept and never reused", "Nothing was changed", "Your balance is updated", retry toast | A4, F6, F15, C1, B1, H2, L2, A13, H14 |
| A value written for one role, never shown back | Yes: reason, `voidedByName`, `voidPeriod`, board notice, `reinstatedFrom` | Register; A2, H2, A12, G1, N4 (household side NG-4) |
| Status-gated rule checked for one transition only | Yes: pending, reinstated pending, rejected, voided (incl. after its month closed, and by a homeowner), own household, submitter (two rows), deactivated, closed months | Status enumeration; D-block, J5–J11, G4, G5 |
| Same concept, different word on another screen | Yes: "Void" vs "Voided" vs "reverse/delete"; REQ-011 catalogue vs REQ-014 copy; REQ-012 review line | M10, A6, P6 |
| Dates computed in UTC where the user means local | Yes, sharply: `voidPeriod` near midnight Manila (16:00 UTC), year end, retry after midnight, stamp date | G2, G6, H9, E8 |
| A derived figure doesn't refresh after a related write | Yes: balance, `openBills`, dashboard tile, statement note, "Preparing receipt…" to "Receipt PDF"; **(v1.2)** `voidedCount`, `oldestUnpaidDue` | A3, F8, F13, F17, H4, E12, P1, F20, F22 |
| Zero and "not set" look the same | Yes: ₱0.00 after a void vs credit vs no bills; empty reason vs whitespace; **(v1.2)** a missing `voidedCount` counts as 0; `oldestUnpaidDue` null after a void that leaves credit | F15, F16, F6, C8, C18, F20, F23 |
| A write silently refused by security rules | Yes: client writes to `payments`, `receipts`, totals, notifications, `auditLog`, `reinstatedFrom` | J8, J9, J12 |
| Double-tap / two devices create duplicates | Yes: double press, two treasurers, two tabs, retry, script run twice; **(v1.2)** the void count raised once under a double press and a refused second void | H1, H2, H8, H3, H10, N7, F20, F21 |
| Stale reference | Yes: stale screen after another's void; role removed; month closed before the call or before a retry (check order: same voider succeeds, others get the conflict); issued render after void; member removed during void | H6, H7, G5, E14, H15 |
| Backdrop click loses work or leaves stale state | Yes: the reason dialog | C9, C10 |
| A modal appearing mid-flow blocks the next action | Low: the treasurer view gets no pop-up (REQ-017) | M11 |
| Assumed SDK/network behaviour baked into a case | Yes: dropped connection during a callable | L1, H3 (assumption marked) |
| Data leaking across households or roles | Yes: reason and receipt shown to a later-linked member; other households untouched; board notice text; removed submitter | A13, E10, A19, E16, F10, A15 |

### Scenario list by mandatory type

- **Negative** (v1.2 adds: a refused void leaves `voidedCount` alone, F21; client write of `voidedCount`, J14): void of pending, reinstated-pending, rejected, voided; own household; submitter; admin, board, guard, homeowner; direct client writes (incl. notifications, audit, `reinstatedFrom`); blank, short, long reason; resubmitting the reference (also after reinstatement); role removed; closed period; void-file failure; script on a non-voided payment. D1–D3, J-block, C2, C4, C7, C12, K1, K4, H6, G5, E11, N8.
- **Boundary** (v1.2 adds: `voidedCount` missing → 1, then 2, F20, F24; void that leaves nothing owing vs one that reopens a bill, F22, F23): reason 4/5/200/201 characters, trimmed spaces, paste over 200, non-Latin characters; void at 23:59:59 vs 00:00:00 Manila; retry across midnight; Dec 31 vs Jan 1; credit already used; still in credit; exactly ₱0.00; no bills; same-month void; void of the only and of the last payment. C4–C7, C17, C18, C20, G2, G3, G6, H9, F5, F6, F15, F16.
- **Usability** (v1.2: no new screen copy; the note's display is TC-09's): dialog states the money effect, labelled reason box with "{n}/200" counter, hint and "Write at least 5 characters." announced, focus in and back, pill not colour alone, 375 px dialog, Void away from other buttons, errors keep the typed reason, two distinguishable file buttons. C-block, M-block, L1, G7.
- **Navigation** (v1.2 changes: the board notice opens route `activityLog` with type Payments, nothing in the address, A14): treasurer on the review route `#/approvals/payments/{id}` → Void → stays there, "Back to payments to approve" (how a row links to it: NG-10); Cancel; Escape with and without typing; refresh after void; non-treasurers can't reach the dialog; homeowner from the notification to Dues & Payments; board from the notice to the Activity log (Payments). M6–M9, P4, A14.

---

## Layer legend (QE)

QE filled in every live case's **Layer** at triage on 2026-12-07, against TC-14 v1.1 (owner-approved 2026-12-07) and REQ-014 r9. No case is retired, so all 162 have a layer. Apart from adding the `void.pdf` provisional tag to E4, E9, E11, E15, E16 and E17 (QE triage, finding 1), nothing else in a case was changed. Two change-log sentences that quoted the old placeholder were reworded. The reasons, the Unit list for Dev, the locator contract, the spec list, the automation order and the findings are in **QE triage** at the end. The rows, with each case's status, are in [COVERAGE-MAP.md](COVERAGE-MAP.md).

| Layer | Meaning here | Owner |
|---|---|---|
| **Unit** | Vitest on a plain module, with no DOM, Firebase or network. Covers the reason rules (trim, count, 5 to 200), the ledger after a void (`shared/domain/ledger.js`), the Manila month and date of a void (`dates.js`), which control replaces "Void", dialog, toast and copy text, the reason field's message, counter and enable state, the in-flight guard behind an injected port, the void stamp built from the receipt snapshot, and the shared payment row. "Now" is always passed in, never read | Dev writes, QE reviews |
| **API** | The Auth, Firestore, Functions and Storage emulators, called directly: `voidReceipt`, `getReceiptUrl`, `decidePayment` and `submitPayment` as callables; `@firebase/rules-unit-testing` for client writes; Admin SDK reads of function-only fields, `notifications`, `auditLog`, `monthlyTotals`, `counters/or` and Storage objects; the billing run, PDF trigger and reconciliation job run on the emulator. **The `reinstatePayment` developer script is tested here too.** It is a Node script with no screen, so its entry function is called against the emulator under the same environment guard. Month-boundary cases use the **test-only injectable server clock** (ADR-005, emulator only). No browser | QE |
| **UI** | Playwright against the emulator-backed app. Covers only what a browser shows or does: the dialog (disabled button, backdrop, Escape, focus, maxlength and paste), toasts, live listeners, stale tabs, navigation from notices, 375 px, and the click-to-callable wiring. *(mobile)* rows run in the `mobile` project | QE |
| **Journey** | One end-to-end happy path for the void flow, crossing layers on purpose: the treasurer voids R-93 through the dialog, and the household's Dues & Payments shows "Void: {reason}" and the raised balance (A2) | QE |
| **Manual** | Exploratory charters X1 to X3 | QE |

**Notifications are asserted as stored documents** (event code, parameters, deterministic id, recipient), never as delivered messages. Their on-screen text comes from TC-11's catalogue. **Time:** exact boundaries (23:59:59 vs 00:00:00 Manila, Dec 31 vs Jan 1, the stamp date at 00:30 Manila) are proven at Unit with "now" passed in. API cases that need a month to have closed or a clock at a boundary use the emulator's injected server clock and seeded `monthlyTotals`. Every TZ-2 case runs with the runner and the emulator process in **Asia/Manila and UTC**, and never uses today's real date.

---

## A. Void a payment (happy path, notifications, log)

#### TC-14-A1: Voiding an approved payment marks it "Void" in the treasurer's payment detail
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (review fix: route named)
- **Setup:** HH-A, R-93 approved, balance ₱0.00.
- **Action:** Open R-93 on the review route `#/approvals/payments/{id}` (REQ-012 G-18: the treasurer payment detail), press "Void", type "ZZ Duplicate of R-90", press "Void payment".
- **Expected:** The detail now reads "Void" with the reason; "Void" is no longer offered.
- **Don't assert:** the pill's colour.

#### TC-14-A2: The household's payment history shows "Void: {reason}"
**Priority** P1 · **Type** Integration · **Layer** Journey · **Writes** No
**Role:** Homeowner (U-CARLO, HH-A). **Tags:** —
- **Setup:** A1.
- **Expected:** On Dues & Payments the payment reads "Void: ZZ Duplicate of R-90"; the amount is struck through and still readable.
- **Don't assert:** strike-through style details.

#### TC-14-A3: The household's balance goes back up by the voided amount
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** No
**Role:** Homeowner (U-CARLO); treasurer. **Tags:** —
- **Setup:** A1.
- **Expected:** Statement and dashboard read ₱1,800.00 for HH-A; the treasurer's view of HH-A agrees.
- **Don't assert:** —

#### TC-14-A4: The success toast states the new balance from the save
**Priority** P1 · **Type** UI/UX (copy honesty) · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** "R-93 is void. Blk 2 Lot 7's balance is back to ₱1,800.00." The figure equals the stored balance after the transaction, not a figure worked out in the browser.
- **Don't assert:** toast duration.

#### TC-14-A5: While saving, the button reads "Voiding…" and is disabled
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: slow the function
- **Expected:** "Voiding…", disabled, until the result returns; Cancel can't undo a save in flight.
- **Don't assert:** spinner.

#### TC-14-A6: Every person linked when the payment was submitted gets "Payment voided"
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowners U-ANA and U-CARLO. **Tags:** (v1.1: G-3 answered, r7; REQ-011 r5 catalogue) · cross-reference TC-11-C10
- **Expected:** Each bell shows "Payment voided: ₱1,800.00, R-93. Reason: ZZ Duplicate of R-90."; one notification per person (two documents, ids `payvoid_{paymentId}_{uid}`); reading one doesn't mark the other's read.
- **Don't assert:** the bell's badge styling.

#### TC-14-A7: People not linked to the household at the void get no notification
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-MARIA (other household), U-ANA after removal. **Tags:** —
- **Setup:** Remove U-ANA from HH-A, then void a HH-A payment.
- **Expected:** Only current members are notified; U-ANA and U-MARIA get nothing.
- **Don't assert:** —

#### TC-14-A8: The activity log records who voided which receipt and when, pointing to the payment
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Board (S-BOARD) reads; treasurer acted. **Tags:** (v1.1: r8, REQ-006 sentence) · cross-reference TC-06-A22
- **Expected:** One `payment.voided` entry with the actor, time and ids that point to R-93's payment, receipt and household; the Activity log (type Payments) shows "ZZ Liza Santos voided R-93 (₱1,800.00, Blk 2 Lot 7)".
- **Don't assert:** entry layout on the log page; whether names are stored or looked up (REQ-006's rule).

#### TC-14-A9: The receipt record is marked voided while its number and snapshot stay the same
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (data check). **Tags:** Staging note: admin SDK read of `receipts` · Provisional — SA-001 follow-up (`voidPeriod`)
- **Expected:** `receipts/R-93` has `voided` true, `voidReason`, `voidedAt`, `voidedBy`, `voidPeriod`; every snapshot field equals its value before the void.
- **Don't assert:** —

#### TC-14-A10: The voider's name is stored with the void
**Priority** P3 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up
- **Expected:** `payments.voidedByName` = "ZZ Liza Santos" at the time of the void, unchanged if her display name changes later.
- **Don't assert:** —

#### TC-14-A11: A void doesn't change the household's "awaiting approval" amount
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** HH-A also has a ₱500.00 pending payment.
- **Action:** Void R-93.
- **Expected:** Dashboard still shows "₱500.00 awaiting approval"; `pendingCentavos` unchanged.
- **Don't assert:** —

#### TC-14-A12: Every board member is told of every void, naming the treasurer who voided
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-BOARD, S-BOARD-2. **Tags:** (v1.1: decision 8 approved, r9; was Blocked, P2; **v1.2:** REQ-011 r7 drops the "only if decision 8" condition, R1-BLOCKED Q6, closing NG-9; expected result unchanged) · Provisional — SA-001 follow-up · Cross-reference TC-11-C10, C19 (catalogue delivery)
- **Action:** S-TREAS voids R-93; then S-TREAS-2 voids R-94 (HH-A2).
- **Expected:** Each board bell shows "Payment voided by ZZ Liza Santos: ₱1,800.00, R-93, Blk 2 Lot 7." and then "Payment voided by ZZ Mark Tan: ₱1,800.00, R-94, Blk 2 Lot 7."; one per board member per void. The board notice carries no reason.
- **Don't assert:** order in the bell list.

#### TC-14-A13: A member linked after the payment was submitted gets the "made before you joined" notice, without receipt number or reason
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-BEN (linked to HH-A after R-93 was submitted); U-ANA-RL (removed and linked again after it). **Tags:** (v1.1, new: r7 G-3, G-8; REQ-011 r5; review fix: relinked member)
- **Action:** S-TREAS voids R-93.
- **Expected:** U-BEN's bell shows "A payment of ₱1,800.00 made before you joined was voided. Your balance is updated."; the text has no "R-93" and no reason; U-BEN gets no "Payment voided: …" notice. U-ANA-RL gets the same "made before you joined" notice and not the full one (her current `linkedAt` decides, not her earlier link). U-ANA and U-CARLO get the full notice (A6).
- **Don't assert:** —

#### TC-14-A14: Tapping the board notice opens the Activity log filtered to Payments, with nothing in the address
**Priority** P2 · **Type** Navigation · **Layer** TBD · **Writes** No
**Role:** S-BOARD. **Tags:** (v1.1, new: r7 G-3, decision 8; **v1.2 rewritten:** R1-BLOCKED Q6 with TC-06 NG-3's answer, REQ-006 r6 and REQ-011 r7 route `activityLog`, Sol Arch MF-5) · Provisional — SA-001 follow-up (board notice; SA-001 r7 follow-up 5, route) · Cross-reference TC-06-P10 (run once, report both)
- **Setup:** A12.
- **Action:** Tap the notice; then reload the page.
- **Expected:** The Activity log opens with type Payments selected and the void entry visible; the Activity log menu item is highlighted; no payment screen and no no-access page opens. The address holds no type filter (the type is handed over in memory); after the reload the Activity log shows with no type selected.
- **Don't assert:** the address text beyond "no filter in it".

#### TC-14-A15: Only board members get the board notice
**Priority** P2 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-ADMIN, S-GUARD, S-TREAS-2, U-MARIA. **Tags:** (v1.1, new: decision 8) · Provisional — SA-001 follow-up (board notice)
- **Action:** S-TREAS voids R-93.
- **Expected:** None of these accounts gets "Payment voided by …"; S-TREAS gets no notice of her own void.
- **Don't assert:** —

#### TC-14-A16: A former board member gets no board notice
**Priority** P3 · **Type** Security (stale reference) · **Layer** API · **Writes** Yes
**Role:** S-BOARD-X (board role removed). **Tags:** (v1.1, new: decision 8; REQ-011 removed staff) · Provisional — SA-001 follow-up (board notice)
- **Expected:** After a void, S-BOARD-X has no "Payment voided by …" notice; current board members do.
- **Don't assert:** —

#### TC-14-A17: A refused void sends no notification of any kind
**Priority** P2 · **Type** Negative (copy honesty) · **Layer** API · **Writes** Yes
**Role:** S-ADMIN (refused), S-TREAS on a pending payment (refused); homeowners and board read. **Tags:** (v1.1, new: decision 8)
- **Action:** Attempt J1's and D1's refused voids.
- **Expected:** No member, "made before you joined" or board notification exists for those payments; no audit entry.
- **Don't assert:** —

#### TC-14-A18: The void reason never appears in the activity log
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** Board and treasurer read; data check. **Tags:** (v1.1, new: r8, split from A8) · cross-reference TC-06-H5 · Staging note: admin SDK read of `auditLog`
- **Action:** Void with the distinctive reason "ZZ reason marker 7731".
- **Expected:** No `auditLog` document contains "ZZ reason marker 7731" in any field; the Activity log page doesn't show it; the reason is still on the payment (A2).
- **Don't assert:** —

#### TC-14-A19: A removed submitter gets no member notice when their payment is voided
**Priority** P2 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** S-TREAS voids; S-TREAS-2 (submitted R-99 while a member of HH-S, since removed) and U-SARA read. **Tags:** (review fix: register row 12 "currently linked")
- **Setup:** HH-S, R-99 approved.
- **Action:** S-TREAS voids R-99.
- **Expected:** U-SARA gets "Payment voided: ₱1,800.00, R-99. Reason: …"; S-TREAS-2 gets neither member notice (being the submitter doesn't count once removed). S-TREAS-2 gets no board notice either (not board).
- **Don't assert:** —

## B. Number never reused

#### TC-14-B1: The next approval after a void takes the next number, not the voided one
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** R-93 is the last issued; void it.
- **Action:** Approve another payment.
- **Expected:** R-94; R-93 still exists as voided.
- **Don't assert:** —

#### TC-14-B2: A void doesn't touch the receipt counter
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none. **Tags:** Staging note: admin SDK
- **Expected:** `counters/or.next` is the same before and after the void.
- **Don't assert:** —

#### TC-14-B3: Voided receipts stay in the gap-free run
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (data check after the run). **Tags:** —
- **Expected:** All receipt numbers from the first to the last are present, voided ones included; none missing, none repeated.
- **Don't assert:** —

## C. The void dialog and the reason

#### TC-14-C1: The dialog states the amount, the balance effect, and that the number is kept
**Priority** P1 · **Type** UI/UX (copy honesty) · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** Press "Void" on R-93.
- **Expected:** "Void R-93 for ₱1,800.00? The balance of Blk 2 Lot 7 goes back up by ₱1,800.00. The receipt number is kept and never reused. The homeowner will see this reason."; a labelled "Reason" box; "Cancel" and "Void payment".
- **Don't assert:** line breaks.

#### TC-14-C2: "Void payment" stays disabled while the reason is blank
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Disabled with an empty box; pressing it (keyboard or click) does nothing.
- **Don't assert:** —

#### TC-14-C3: The reason box carries the privacy hint
**Priority** P2 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "The homeowner sees this reason. Don't include other people's names or account numbers." is visible and tied to the box (`aria-describedby`).
- **Don't assert:** —

#### TC-14-C4: A reason of exactly 4 characters keeps "Void payment" disabled
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-2 answered, r7)
- **Action:** Type "Dupl" (4 characters).
- **Expected:** "Void payment" stays disabled; nothing can be sent.
- **Don't assert:** the message timing (C14).

#### TC-14-C5: A reason of exactly 5 characters is accepted
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Action:** Type "Dupli"; void.
- **Expected:** Saved; reason shown as "Void: Dupli".
- **Don't assert:** —

#### TC-14-C6: A reason of exactly 200 characters is accepted and shown whole
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; homeowner reads. **Tags:** —
- **Expected:** Saved; the homeowner's history, the notification and the PDF stamp show all 200 characters (wrapped, not cut).
- **Don't assert:** wrap points.

#### TC-14-C7: Typing a 201st character is not accepted and the counter stays at "200/200"
**Priority** P2 · **Type** Boundary · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-2 answered, r7)
- **Action:** With 200 characters in the box, type one more.
- **Expected:** The box still holds 200 characters; the counter reads "200/200"; no message is needed and nothing is saved by the keystroke.
- **Don't assert:** —

#### TC-14-C8: A reason of only spaces counts as blank
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "Void payment" stays disabled; the server also refuses a whitespace-only reason.
- **Don't assert:** —

#### TC-14-C9: Clicking outside the dialog doesn't close it
**Priority** P1 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** Open the dialog, type a reason, click the backdrop; repeat with an empty box.
- **Expected:** The dialog stays open both times, reason kept.
- **Don't assert:** —

#### TC-14-C10: Escape doesn't close the dialog once a reason is typed
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** With text typed, Escape leaves it open with the text; with nothing typed, Escape closes it (UX note) and nothing is saved.
- **Don't assert:** —

#### TC-14-C11: Cancel closes the dialog, saves nothing and returns focus to "Void"
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Payment still Approved; balance unchanged; focus on the "Void" button; reopening shows an empty reason.
- **Don't assert:** —

#### TC-14-C12: The server refuses a reason under 5 or over 200 characters sent directly
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer's browser bypassing the form. **Tags:** —
- **Action:** Call `voidReceipt` with a 4-character and a 201-character reason.
- **Expected:** Both refused; payment still approved.
- **Don't assert:** error code.

#### TC-14-C13: A reason containing markup is shown as plain text everywhere
**Priority** P2 · **Type** Security · **Layer** UI · **Writes** Yes
**Role:** Treasurer; homeowner reads. **Tags:** —
- **Action:** Void with the reason "<b>ZZ test</b> & more".
- **Expected:** History, bell and PDF show the literal characters; nothing renders bold; no script runs.
- **Don't assert:** —

#### TC-14-C14: "Write at least 5 characters." shows on leaving the box with fewer than 5 characters, not while typing
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1, new: r7 G-2)
- **Action:** Type "Dup"; check before leaving the box; then Tab out.
- **Expected:** No message while typing; after leaving the box "Write at least 5 characters." shows under it; "Void payment" stays disabled.
- **Don't assert:** message colour.

#### TC-14-C15: The message clears and "Void payment" enables once the reason reaches 5 characters
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1, new: r7 G-2)
- **Setup:** C14 (message showing).
- **Action:** Return to the box and type "li" (now "Dupli").
- **Expected:** "Void payment" enables; the message is gone (at the latest on leaving the box again).
- **Don't assert:** whether it clears on the 5th keystroke or on blur.

#### TC-14-C16: The counter reads "{n}/200" and follows the typing
**Priority** P3 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1, new: r7 G-2)
- **Expected:** "0/200" on open; "5/200" after "Dupli"; "200/200" at the limit.
- **Don't assert:** whether the counter counts trimmed or raw characters (C18 asserts only the button and server).

#### TC-14-C17: Pasting more than 200 characters leaves at most 200 in the box
**Priority** P2 · **Type** Boundary · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1, new: r7 G-2)
- **Action:** Paste a 250-character reason; void if enabled.
- **Expected:** The box holds at most 200 characters and the counter never exceeds "200/200"; if voided, the saved reason is ≤ 200 characters and the server accepts it.
- **Don't assert:** whether the paste is cut or refused.

#### TC-14-C18: Leading and trailing spaces don't count toward the 5, and the saved reason is trimmed
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1, new: r7 Data "after trimming")
- **Action:** Type "  Dup  " (3 characters inside spaces); then "  Dupli  " and void.
- **Expected:** First: "Void payment" stays disabled (the server would refuse it too). Second: saved; history reads "Void: Dupli" with no surrounding spaces.
- **Don't assert:** —

#### TC-14-C19: Leaving the box empty shows "Write at least 5 characters."
**Priority** P3 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1, new; review fix: NG-6 withdrawn, 0 is "under 5" in the copy of record)
- **Action:** Focus the empty box, then Tab out.
- **Expected:** "Write at least 5 characters." shows under the box; "Void payment" stays disabled; the privacy hint stays visible.
- **Don't assert:** message colour.

#### TC-14-C20: Screen and server count non-Latin characters the same way
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1, new: r7 G-2)
- **Action:** Try a 5-character reason "Niño!" and a reason of 199 Latin characters plus one emoji.
- **Expected:** Whenever "Void payment" is enabled, the server accepts the reason; whenever the server would refuse, the button is disabled. No "Couldn't void" for a reason the screen allowed.
- **Don't assert:** whether an emoji counts as one or two characters.

## D. Status gating

#### TC-14-D1: A pending payment has no "Void", and the server refuses to void it
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** No "Void" on the pending payment's detail; `voidReceipt` refused; payment still pending, `pendingCentavos` unchanged.
- **Don't assert:** —

#### TC-14-D2: A rejected payment has no "Void", and the server refuses to void it
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** No "Void"; refused; status and reason unchanged; its reference stays free (not re-reserved).
- **Don't assert:** —

#### TC-14-D3: A voided payment has no "Void", and another treasurer's direct void gets the conflict
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** S-TREAS-2 (a fresh screen) after S-TREAS voided. **Tags:** (v1.1: r7 G-4, only a different treasurer gets the conflict) · (review fix: closed-month order) · TZ-2 (closed-month half)
- **Expected:** No "Void" on the detail; a direct `voidReceipt` call returns the conflict naming ZZ Liza Santos; nothing written; balance did not go up a second time. **Also after the void's month has closed** (void Nov 30 23:59:58 Manila, `monthlyTotals/2026-11` seeded closed at 00:00 Dec 1, call at 00:00:10): still the conflict, never "Couldn't void. Try again." (status check runs before the closed-period check; the same-caller side is H9).
- **Don't assert:** error code.

#### TC-14-D4: An approved payment from another household shows "Void" at the bottom of the detail
**Priority** P2 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (review fix: route named)
- **Expected:** On the review route `#/approvals/payments/{id}`, "Void" is the last control on the page, separated from other buttons and from "Back to payments to approve".
- **Don't assert:** pixel spacing.

#### TC-14-D5: A payment from a deactivated household is voided as usual
**Priority** P2 · **Type** Negative (state) · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-10 answered, r7; P3 → P2) · NG-10 (entry path only)
- **Setup:** HH-D: R-96 approved, nobody linked, household deactivated (REQ-003 r6).
- **Action:** Void R-96.
- **Expected:** Saved; HH-D's balance goes back up by ₱1,800.00; R-96 reads "Void"; the toast states the new balance.
- **Don't assert:** how the treasurer finds the payment's review route (NG-10); open it by id.

#### TC-14-D6: A void on a deactivated household notifies no homeowner and still notifies the board
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-BOARD, S-BOARD-2 read. **Tags:** (v1.1, new: r7 G-10, decision 8) · Provisional — SA-001 follow-up (board notice)
- **Setup:** D5.
- **Expected:** No member notification for R-96 (nobody is linked); each board member gets "Payment voided by ZZ Liza Santos: ₱1,800.00, R-96, Blk 3 Lot 5."
- **Don't assert:** —

#### TC-14-D7: After a void on a deactivated household, the billing run still skips it
**Priority** P2 · **Type** Integration (back-compat of state) · **Layer** API · **Writes** Yes
**Role:** none (billing run); treasurer voided. **Tags:** (review fix: a void writes to an inactive household) · cross-reference TC-08 (inactive households skipped) · TZ-2 · Staging note: controllable server clock; run the billing run
- **Setup:** D5 done (HH-D voided, still deactivated). Server clock at the next billing date (e.g. Jan 1, 2027 00:05 Asia/Manila).
- **Action:** Run the billing run.
- **Expected:** HH-D stays inactive (`active` false); no new bill for HH-D; its `billedCentavos` unchanged; its balance is still the post-void figure. The void's household write didn't make it billable.
- **Don't assert:** how the run reports skipped households (TC-08 owns it).

## E. Voided receipt files

#### TC-14-E1: After a void, the household downloads a receipt stamped "VOID" with the date and reason
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Provisional — SA-001 follow-up · Blocked — D5 (go-live only)
- **Expected:** "Receipt PDF" returns a file with "VOID · {date voided} · ZZ Duplicate of R-90".
- **Don't assert:** stamp position or angle.

#### TC-14-E2: Everything else on the voided receipt is unchanged
**Priority** P1 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Number, dates, received-from, amounts, lines, balance line and signature match the issued file's text exactly; only the stamp is added.
- **Don't assert:** —

#### TC-14-E3: "Original as issued" gives the treasurer the unstamped file
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** Provisional — SA-001 follow-up · (v1.1: G-7 answered, r7)
- **Setup:** R-93 voided; both files ready.
- **Expected:** The payment detail shows "Original as issued"; it returns the issued file (same hash as before the void) with no "VOID" text.
- **Don't assert:** button order.

#### TC-14-E4: "Receipt PDF (void copy)" gives the treasurer the stamped file
**Priority** P2 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-7 answered, r7) · Provisional — SA-001 follow-up (`void.pdf` / void-file status; QE triage finding 1)
- **Expected:** "Receipt PDF (void copy)" sits beside "Original as issued" and returns the same stamped file the household gets.
- **Don't assert:** —

#### TC-14-E5: The issued file is not overwritten by the void
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up · Staging note: Storage access
- **Expected:** `issued.pdf` keeps its generation and hash; `void.pdf` is a new object.
- **Don't assert:** —

#### TC-14-E6: While the void copy is being made, the household sees "Void" and a disabled "Preparing receipt…"
**Priority** P2 · **Type** Negative (state) · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: G-6 answered, r7; REQ-013 G-9) · Staging note: pause render · Provisional — SA-001 follow-up (`receiptPdfStatus` reset)
- **Expected:** The row shows "Void" and a disabled "Preparing receipt…" in place of "Receipt PDF"; the unstamped file is never offered.
- **Don't assert:** —

#### TC-14-E7: A homeowner can never get the unstamped file after a void
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Homeowner (U-CARLO, U-ANA). **Tags:** Provisional — SA-001 follow-up · (v1.1: G-6 answered, r7)
- **Action:** Call `getReceiptUrl` for R-93 while `void.pdf` is preparing, after it failed, and after it is ready; ask for the issued version explicitly if the call takes a parameter.
- **Expected:** Preparing and failed: refused, with no fallback to `issued.pdf`. Ready: the void version only. Never a link to `issued.pdf`.
- **Don't assert:** the refusal's error code.

#### TC-14-E8: The stamp's date is the Manila date of the void
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: controllable server clock · TZ-2
- **Setup:** Server clock Dec 3, 2026 00:30 Asia/Manila (Dec 2 16:30 UTC); void.
- **Expected:** The stamp shows Dec 3, 2026, not Dec 2.
- **Don't assert:** —

#### TC-14-E9: Voiding a receipt whose issued file failed still produces a void file
**Priority** P3 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: force render failure · Provisional — SA-001 follow-up (`void.pdf` / void-file status; QE triage finding 1)
- **Setup:** R-93 `pdfStatus` `failed`.
- **Action:** Void it; let renders succeed.
- **Expected:** `void.pdf` is made from the snapshot; the household gets the stamped file; the sweep job may still make `issued.pdf` for the treasurer.
- **Don't assert:** order of the two renders.

#### TC-14-E10: A member linked after the payment sees it as "Void · Made before you joined", with no reason and no receipt number
**Priority** P2 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** U-BEN; U-ANA-RL. **Tags:** (v1.1: G-8 answered, r7; REQ-009 and REQ-015 rows; review fix: relinked member)
- **Setup:** R-93 (submitted before U-BEN linked) voided.
- **Expected:** On Dues & Payments and the dashboard's recent payments the row reads date, amount, "Void · Made before you joined"; no reason text, no "R-93", no "Receipt PDF". The same for U-ANA-RL (removed and linked again after the submission).
- **Don't assert:** —

#### TC-14-E11: When the void copy fails, the household is told and offered no file
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1, new: r7 G-6; REQ-013 G-9) · Staging note: force void render failure · Provisional — SA-001 follow-up (`void.pdf` / void-file status; QE triage finding 1)
- **Expected:** "R-93 is void, but the void copy of the receipt isn't ready yet. Try again later, or contact the admin office."; no download button offers either file.
- **Don't assert:** where on the row the message sits.

#### TC-14-E12: When the void copy becomes ready, "Receipt PDF" appears without a reload
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-CARLO) with Dues & Payments open. **Tags:** (v1.1, new: r7 G-6; REQ-013 scenario) · Provisional — SA-001 follow-up (`receiptPdfStatus` reset)
- **Setup:** E6 (preparing); release the render.
- **Expected:** "Preparing receipt…" turns into "Receipt PDF" through the payment listener; pressing it returns the stamped file.
- **Don't assert:** delay.

#### TC-14-E13: The void transaction resets the payment's receipt status to "preparing"
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (data check). **Tags:** (v1.1, new: r7 Data "Receipt files") · Provisional — SA-001 follow-up · Staging note: admin SDK; pause render
- **Expected:** Right after the void commits, `payments/{id}.receiptPdfStatus` = `preparing` and the receipt's void-file status starts at `preparing`; `issued.pdf`'s own status is unchanged.
- **Don't assert:** field names beyond REQ-013's.

#### TC-14-E14: An issued-file render finishing after the void doesn't make the homeowner's status read ready
**Priority** P2 · **Type** Concurrency (stale reference) · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1, new: REQ-013 "mirrors the file homeowners get") · Provisional — SA-001 follow-up · Staging note: hold the issued render until after the void, keep the void render paused
- **Action:** Approve R-93, void it while `issued.pdf` is still rendering, then let the issued render finish.
- **Expected:** `receiptPdfStatus` still mirrors the void file (`preparing`); the row still shows "Preparing receipt…"; no "Receipt PDF" leads to the unstamped file.
- **Don't assert:** —

#### TC-14-E15: No "Receipt ready" notification is sent for the void copy
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-ANA, U-CARLO. **Tags:** (v1.1, new: REQ-013 G-1) · Provisional — SA-001 follow-up (`void.pdf` / void-file status; QE triage finding 1)
- **Setup:** Void R-93; let `void.pdf` become ready.
- **Expected:** No new "Receipt ready" notification for R-93; members have only "Payment voided".
- **Don't assert:** —

#### TC-14-E16: A member linked after the payment can't get the voided receipt in any form
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-BEN. **Tags:** (v1.1, new: r7 G-8; REQ-013 G-6) · Provisional — SA-001 follow-up (`void.pdf` / void-file status; QE triage finding 1)
- **Action:** Call `getReceiptUrl` for R-93 as U-BEN, before and after `void.pdf` is ready.
- **Expected:** Refused both times; no file (the receipt carries the previous payer's name).
- **Don't assert:** error code.

#### TC-14-E17: The treasurer's file buttons while the void copy is preparing or failed
**Priority** P3 · **Type** Negative (state) · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1, new) · NG-5 · Staging note: pause, then fail the void render · Provisional — SA-001 follow-up (`void.pdf` / void-file status; QE triage finding 1)
- **Expected:** "Original as issued" still returns the issued file; the treasurer is never given a broken or missing void copy as if ready. What "Receipt PDF (void copy)" shows meanwhile is NG-5.
- **Don't assert:** the void-copy button state until NG-5.

## F. Balance recalculation

#### TC-14-F1: Voiding an earlier receipt when a later one exists raises the balance by the voided amount
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; homeowner reads. **Tags:** —
- **Setup:** HH-A2: R-93 (October) then R-94 (November), balance ₱0.00.
- **Action:** Void R-93.
- **Expected:** Balance ₱1,800.00.
- **Don't assert:** —

#### TC-14-F2: After the void, the remaining payment covers the oldest bill
**Priority** P1 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Homeowner (statement). **Tags:** (v1.1: G-1 answered, r7: derived from the paid total)
- **Setup:** F1.
- **Expected:** Statement shows October "Paid" and November unpaid (or overdue by date); never November paid while October is unpaid. The split is worked out from the bills and `paidCentavos`, not read from the bills.
- **Don't assert:** status words beyond REQ-009's.

#### TC-14-F3: The later receipt's file is unchanged
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** R-94 still reads "Association dues · November 2026"; same hash as before the void.
- **Don't assert:** —

#### TC-14-F4: Once the lot has a void, the statement notes that receipts show how a payment was applied on the day it was issued
**Priority** P2 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Homeowner (U-CARLO); staff statement. **Tags:** (v1.1: G-5 answered, r7; REQ-009 scenario)
- **Setup:** F1.
- **Expected:** "Receipts show how a payment was applied on the day it was issued." shows above the Payments list, for the homeowner and on the staff statement.
- **Don't assert:** styling.

#### TC-14-F5: Voiding an overpayment whose credit was already used
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; homeowner (U-JUAN). **Tags:** —
- **Setup:** HH-B: ₱2,000.00 paid against ₱1,800.00; December ₱1,800.00 billed, ₱1,600.00 due.
- **Action:** Void the ₱2,000.00 payment.
- **Expected:** Balance ₱3,600.00; no credit shown.
- **Don't assert:** —

#### TC-14-F6: A void that leaves the household still in credit shows the credit, in the toast and on the screens
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; homeowner (U-KAREN). **Tags:** (v1.1: G-11 answered, r7)
- **Setup:** HH-K has ₱5,000.00 credit made of several receipts; void a ₱1,800.00 one (R-95).
- **Expected:** Toast "R-95 is void. Blk 8 Lot 8 now has ₱3,200.00 credit."; statement "₱3,200.00 credit"; dashboard "₱0.00" with "₱3,200.00 credit".
- **Don't assert:** toast duration.

#### TC-14-F7: Voiding a partial payment restores the full bill
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; homeowner (U-ROBERTO). **Tags:** —
- **Setup:** HH-C: ₱1,000.00 against October.
- **Expected:** October owing ₱1,800.00 again; balance up by ₱1,000.00.
- **Don't assert:** —

#### TC-14-F8: The overdue warning reflects the void at once
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** cross-reference TC-15-L3 · Provisional — SA-001 follow-up (`openBills`) · TZ-2
- **Setup:** Server clock fixed at Dec 3, 2026 10:00 Manila; R-93 paid the November bill due Nov 30, 2026.
- **Action:** Void R-93; open the dashboard.
- **Expected:** "1 month overdue · ₱1,800.00" appears (from the recalculated `openBills`), with no billing run.
- **Don't assert:** —

#### TC-14-F9: After any void, the statement's worked-out balance equals the stored balance
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** none (data check over F1–F7, F14–F16). **Tags:** (v1.1: G-1 answered, r7) · Staging note: admin SDK · Provisional — SA-001 follow-up (`openBills`)
- **Expected:** For every household touched, `ledger.js` over its bills and `paidCentavos` gives `balanceCentavos`; `paidCentavos` equals the sum of its remaining approved dues payments; `openBills` matches the unpaid periods; no "mismatch" report (REQ-009).
- **Don't assert:** —

#### TC-14-F10: A void changes no other household
**Priority** P1 · **Type** Security (data integrity) · **Layer** API · **Writes** No
**Role:** none. **Tags:** —
- **Expected:** HH-M's bills, totals and notifications are byte-for-byte unchanged across the run.
- **Lane:** exclusive — asserts that nothing else changed.

#### TC-14-F11: A void lowers the household's paid total by exactly the payment's amount
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (data check). **Tags:** (v1.1, new: r7 G-1) · Staging note: admin SDK
- **Action:** Void R-93 (₱1,800.00).
- **Expected:** `households/HH-A.paidCentavos` is 180000 lower than before; `billedCentavos` unchanged.
- **Don't assert:** —

#### TC-14-F12: A void writes no bill document
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (data check). **Tags:** (v1.1, new: r7 G-1, "Bills: read only, never written") · Staging note: admin SDK
- **Action:** Record every HH-A2 bill's update time; void R-93.
- **Expected:** Every bill's update time and content are unchanged.
- **Don't assert:** —

#### TC-14-F13: `openBills` after a void equals a fresh recalculation from all bills and the new paid total
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (data check). **Tags:** (v1.1, new: r7 G-1) · Provisional — SA-001 follow-up (`openBills`) · Staging note: admin SDK
- **Setup:** HH-A2; void R-93.
- **Expected:** `openBills` lists the period(s) left unpaid by oldest-first allocation (here November, ₱1,800.00 outstanding) with their due dates, and equals `ledger.js` run over the bills and new `paidCentavos`; never "October open, November paid".
- **Don't assert:** array order beyond oldest first.

#### TC-14-F14: A void on a lot with an opening credit and a corrected bill still gives the ledger's balance
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; homeowner (U-JOY). **Tags:** (v1.1, new: r7 G-1; REQ-009 r3 ledger rules)
- **Setup:** HH-J.
- **Action:** Void one of its two payments.
- **Expected:** Stored balance and statement both equal billed (after the −₱200.00 correction) − opening credit − remaining paid total; the toast states that figure (or the credit wording if negative).
- **Don't assert:** the computed figure as a fixed constant (derive it from the fixture).

#### TC-14-F15: A void that leaves exactly ₱0.00 uses the "balance is back to" toast, not the credit one
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; homeowner (U-KAREN-2). **Tags:** (v1.1, new: r7 G-11)
- **Setup:** HH-K0, credit exactly ₱1,800.00.
- **Action:** Void R-98 (₱1,800.00).
- **Expected:** "R-98 is void. Blk 8 Lot 9's balance is back to ₱0.00."; no "credit" in the toast; statement and tile show ₱0.00 with no credit line.
- **Don't assert:** —

#### TC-14-F16: Voiding the only payment of a lot with no bills leaves ₱0.00, not a credit and not a due amount
**Priority** P2 · **Type** Boundary (zero vs not set) · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; homeowner (U-PEDRO). **Tags:** (v1.1, new: REQ-015 G-4)
- **Setup:** HH-P: no bills, R-97 ₱1,800.00 paid ahead (credit).
- **Action:** Void R-97.
- **Expected:** Stored balance 0; the dashboard tile shows its "No dues billed yet" state (credit no longer wins); the toast reads "… balance is back to ₱0.00."
- **Don't assert:** —

#### TC-14-F17: The statement note is not shown on a lot that has never had a void
**Priority** P2 · **Type** UI/UX (negative) · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-MARIA). **Tags:** (v1.1, new: r7 G-5)
- **Setup:** HH-M, approved payments, never voided.
- **Expected:** "Receipts show how a payment was applied on the day it was issued." is not on Dues & Payments.
- **Don't assert:** —

#### TC-14-F18: A rejected payment alone doesn't bring up the statement note
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-RITA). **Tags:** (v1.1, new: r7 G-5)
- **Setup:** HH-R (one rejected payment, no void).
- **Expected:** The note is not shown.
- **Don't assert:** —

#### TC-14-F19: When the lot is in credit, the dialog still says "goes back up by {amount}"
**Priority** P3 · **Type** UI/UX (copy) · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1, new: r7 G-11)
- **Setup:** HH-K.
- **Action:** Press "Void" on R-95.
- **Expected:** "The balance of Blk 8 Lot 8 goes back up by ₱1,800.00." (unchanged wording); no credit wording in the dialog.
- **Don't assert:** —

#### TC-14-F20: A void raises the household's void count from nothing to 1, once, even on a double press
**Priority** P1 · **Type** Data integrity · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS); Admin SDK reads. **Tags:** (v1.2: REQ-014 r10 decision 9, R1-BLOCKED Q19; `@r10-new` "A void is counted on the household, once") · Provisional — SA-001 follow-up (`households.voidedCount`, SA-001 r7 follow-up 8) · Related: TC-09-R5 (the screen side: the live note on an open statement); a separate test (v1.2 review fix PA-16)
- **Setup:** HH-A has never had a void; `households/HH-A` has **no** `voidedCount` field (missing means 0).
- **Action:** Void R-93, pressing "Void payment" twice quickly.
- **Expected:** `households/HH-A.voidedCount` is 1, written in the same transaction as the void (`paidCentavos` and `voidedCount` change together); exactly one `payment.voided` entry.
- **Don't assert:** the statement screen (TC-09-R5).

#### TC-14-F21: A refused second void of the same receipt leaves the void count at 1
**Priority** P1 · **Type** Negative · **Layer** TBD · **Writes** Yes
**Role:** S-TREAS-2 (refused); Admin SDK reads. **Tags:** (v1.2: REQ-014 r10 decision 9, `@r10-new` "A void that fails or is refused doesn't change the count")
- **Setup:** After F20 (`voidedCount` 1); S-TREAS-2 had R-93 open before the void.
- **Action:** S-TREAS-2 presses "Void payment".
- **Expected:** "R-93 was already voided by ZZ Liza Santos. Nothing was changed." (as H2); `voidedCount` still 1. Same for a void refused by a closed period (G5 set-up): the count is unchanged.
- **Don't assert:** —

#### TC-14-F22: A void that reopens a bill writes its due date as the oldest unpaid due date
**Priority** P1 · **Type** Integration · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS); Admin SDK reads. **Tags:** (v1.2: REQ-014 r10, REQ-046 decision 12; `@r10-new`) · TZ-2
- **Setup:** HH-A's only bill is November 2026, ₱1,800.00, due Nov 30, 2026, paid by R-93; `oldestUnpaidDue` null; server clock Dec 2, 2026 10:00 Manila.
- **Action:** Void R-93.
- **Expected:** `households/HH-A.oldestUnpaidDue` reads "2026-11-30", written in the same transaction as the void, and equals `openBills[0].dueDate`. Same with the runner in UTC.
- **Don't assert:** any screen (no R1 screen reads it); `totals/receivables` (not written in R1).

#### TC-14-F23: A void that leaves the lot in credit keeps the oldest unpaid due date empty
**Priority** P2 · **Type** Boundary · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS); Admin SDK reads. **Tags:** (v1.2: REQ-046 decision 12)
- **Setup:** HH-K (₱5,000.00 overpaid; no open bill; `oldestUnpaidDue` null).
- **Action:** Void HH-K's ₱1,800.00 receipt.
- **Expected:** Still in credit; `openBills` empty and `oldestUnpaidDue` null after the void.
- **Don't assert:** —

#### TC-14-F24: A second void on the same lot raises the count to 2
**Priority** P3 · **Type** Boundary · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (v1.2: decision 9, "goes up by 1" per void)
- **Setup:** HH-A2 (R-93 and R-94), neither voided.
- **Action:** Void R-93, then R-94.
- **Expected:** `voidedCount` 1 after the first, 2 after the second.
- **Don't assert:** —

## G. Which month a void counts in (decision 5, C1)

#### TC-14-G1: A void made in a later month reduces that month's total, not the receipt's month
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — SA-001 follow-up · Staging note: controllable server clock · TZ-2
- **Setup:** R-93 dated Nov 28, 2026; server clock set to Dec 3, 2026 10:00 Asia/Manila (02:00 UTC). **(v1.2 review fix SA-3, L-008; Layer kept)** `monthlyTotals/2026-12` seeded with `duesCentavos` 360000, `billedCentavos` 612000, `adjustedCentavos` −20000 and `zzMarker` "keep".
- **Action:** Void R-93.
- **Expected:** `voidPeriod` = 2026-12; `monthlyTotals/2026-12.duesCentavos` down by 180000; its `billedCentavos`, `adjustedCentavos` and `zzMarker` unchanged; `monthlyTotals/2026-11` unchanged. **Control:** a void that sets the whole month document (no merge, no field increment) must make this case fail.
- **Don't assert:** the R2 collections screen (Blocked — R2).

#### TC-14-G2: A void at 23:59:59 Manila on the last day counts in that month; at 00:00:00 in the next
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: controllable server clock · Provisional — SA-001 follow-up (`voidPeriod`) · TZ-2
- **Setup:** Two receipts; voids at Nov 30 23:59:59 and Dec 1 00:00:00 Manila (15:59:59 and 16:00:00 UTC).
- **Expected:** `voidPeriod` 2026-11 and 2026-12 respectively.
- **Don't assert:** —

#### TC-14-G3: A void in the same month as the receipt nets that month to zero
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** TZ-2
- **Setup:** Server clock fixed; approve and void both on Nov 28, 2026 (Manila).
- **Expected:** `monthlyTotals/2026-11.duesCentavos` is the same as before the approval.
- **Don't assert:** how REQ-023 displays it (R2).

#### TC-14-G4: A receipt from a closed month can be voided without reopening it
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: runnable at data level in R1; was Blocked — R2) · Provisional — SA-001 follow-up (closed flag) · Staging note: seed a closed `monthlyTotals/2026-10`; controllable server clock · TZ-2
- **Setup:** October 2026 seeded closed with Dues ₱30,600.00; R-90 dated Oct 12; clock Nov 8.
- **Expected:** Void saved; `monthlyTotals/2026-10` unchanged in every field and still closed; `monthlyTotals/2026-11.duesCentavos` down by 180000; `voidPeriod` 2026-11.
- **Don't assert:** R2 screens (Blocked — R2).

#### TC-14-G5: A void whose month is already closed is refused, and the retry counts in the new month
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — SA-001 follow-up · (review fix: set-up made reproducible) · TZ-2 · Staging note: controllable server clock; seed `monthlyTotals/2026-11` closed
- **Setup:** Server clock Nov 30, 2026 23:59:59 Asia/Manila (15:59:59 UTC); November 2026 **already closed** before the call (seeded).
- **Action:** Press "Void payment"; then move the clock to Dec 1, 2026 00:00:05 Manila (16:00:05 UTC Nov 30) and retry.
- **Expected:** First attempt: "Couldn't void. Try again."; nothing changed (payment approved, totals, notifications, audit as before). Retry: saved with `voidPeriod` 2026-12.
- **Real race (stress run):** run voids and a November close concurrently many times; whichever commits first, `monthlyTotals/2026-11` never changes after its close.
- **Don't assert:** which side wins any single race.

#### TC-14-G6: A void just after midnight on Jan 1 counts in January of the new year
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: controllable server clock · Provisional — SA-001 follow-up (`voidPeriod`) · TZ-2
- **Expected:** Jan 1, 2027 00:00:05 Manila → `voidPeriod` 2027-01; Dec 31, 2026 23:59:55 → 2026-12.
- **Don't assert:** —

#### TC-14-G7: After the closed-period refusal the dialog stays open with the typed reason
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1, new: REQ-014 UX "failure with typed reason kept") · Staging note: as G5 · TZ-2
- **Setup:** G5's first attempt.
- **Expected:** "Couldn't void. Try again." shows; the dialog is still open with "ZZ Duplicate of R-90" in the box; "Void payment" is enabled for the retry.
- **Don't assert:** —

## H. Concurrency, retries and stale screens

#### TC-14-H1: Pressing "Void payment" twice voids once
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** One void; balance up by ₱1,800.00 once; one notification per member; one board notice per board member; one audit entry; one `monthlyTotals` decrement.
- **Don't assert:** —

#### TC-14-H2: When two treasurers void the same receipt, the second is told who did it
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS and S-TREAS-2, two sessions. **Tags:** Staging note: two sessions at once · (review fix: closed-month order, cross-reference D3)
- **Expected:** One void. The second sees "R-93 was already voided by ZZ Liza Santos. Nothing was changed." (or the other name if Mark won); totals moved once. If the loser's call lands after the void's month has closed, it still gets this conflict, not "Couldn't void. Try again." (see D3 for the seeded version).
- **Don't assert:** which treasurer wins.

#### TC-14-H3: The same treasurer retrying after a dropped connection sees the success toast, and nothing is written twice
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (v1.1: G-4 answered, r7) · Assumption: the callable's reply is lost after commit
- **Setup:** First call committed, reply dropped.
- **Action:** Press "Void payment" again.
- **Expected:** "R-93 is void. Blk 2 Lot 7's balance is back to ₱1,800.00." (not the conflict); balance went up by ₱1,800.00 once; nothing written by the second call.
- **Don't assert:** —

#### TC-14-H4: A homeowner with Dues & Payments open sees the void without reloading
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-CARLO) with the page open; treasurer voids. **Tags:** cross-reference TC-09-F2
- **Expected:** Balance and the row update through the household listener; "Receipt PDF" then gives the void version.
- **Don't assert:** delay.

#### TC-14-H5: A void and an approval for the same household at the same moment both land correctly
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS voids R-93; S-TREAS-2 approves a new HH-A payment. **Tags:** (v1.1: `openBills` instead of bills, r7 G-1) · cross-reference TC-12-F12 · Staging note: two sessions · Provisional — SA-001 follow-up (`openBills`)
- **Expected:** Final `paidCentavos` = before − R-93 + the new payment; `balanceCentavos` and `openBills` equal a fresh recalculation over the bills and that paid total; `pendingCentavos` down only by the approved one.
- **Don't assert:** order of commit.

#### TC-14-H6: A treasurer whose role was removed while the receipt was open is refused
**Priority** P1 · **Type** Security (stale reference) · **Layer** API · **Writes** Yes
**Role:** S-TREAS-2. **Tags:** —
- **Setup:** Detail open; role removed by `setRole`; token not yet refreshed.
- **Expected:** "Void payment" refused; nothing changes.
- **Don't assert:** message wording (not specified beyond "refused").

#### TC-14-H7: A stale screen still showing "Void" gets the conflict message
**Priority** P2 · **Type** Stale reference · **Layer** UI · **Writes** Yes
**Role:** S-TREAS-2 with R-93 open from before S-TREAS voided it. **Tags:** —
- **Expected:** "R-93 was already voided by ZZ Liza Santos. Nothing was changed."; the screen then shows "Void".
- **Don't assert:** —

#### TC-14-H8: The same treasurer voiding again from a second, stale tab sees the success toast, not the conflict
**Priority** P2 · **Type** Concurrency · **Layer** UI · **Writes** Yes
**Role:** S-TREAS in two tabs. **Tags:** (v1.1, new: r7 G-4) · Staging note: two tabs, same account
- **Action:** Void R-93 in tab 1; in tab 2 (still showing "Void") type a reason and press "Void payment".
- **Expected:** Tab 2 shows "R-93 is void. Blk 2 Lot 7's balance is back to ₱1,800.00."; the stored reason is tab 1's; nothing written by tab 2.
- **Don't assert:** —

#### TC-14-H9: A retry after midnight and a month close returns success and writes nothing
**Priority** P1 · **Type** Boundary (idempotency) · **Layer** API · **Writes** Yes
**Role:** S-TREAS. **Tags:** (v1.1, new: r7 G-4 with decision 5; review fix S-MF-1: check order) · Provisional — SA-001 follow-up (`voidPeriod`, check order) · TZ-2 · Staging note: controllable server clock; reply dropped; seed the close
- **Setup:** First void commits at Nov 30, 2026 23:59:58 Asia/Manila (15:59:58 UTC); reply lost. `monthlyTotals/2026-11` is then closed at Dec 1 00:00 Manila (seeded).
- **Action:** Retry at Dec 1, 2026 00:00:10 Manila (16:00:10 UTC Nov 30).
- **Expected:** The success toast "R-93 is void. Blk 2 Lot 7's balance is back to ₱1,800.00." — **not** "Couldn't void. Try again." (the same-voider branch runs before the closed-period check). Nothing written: `voidPeriod` stays 2026-11, `voidedAt` unchanged, `monthlyTotals/2026-11` decremented once and still closed, `monthlyTotals/2026-12` untouched.
- **Don't assert:** the toast's balance figure if it changed in between (NG-8).

#### TC-14-H10: A retry creates no second member notification, board notice or audit entry
**Priority** P1 · **Type** Concurrency (idempotency) · **Layer** API · **Writes** Yes
**Role:** S-TREAS; U-ANA, U-CARLO, U-BEN, S-BOARD read. **Tags:** (v1.1, new: r7 G-4, deterministic ids) · Staging note: reply dropped · Provisional — SA-001 follow-up (board notice)
- **Action:** H3's retry.
- **Expected:** Exactly one notification per member (including U-BEN's "made before you joined" one), one per board member, and one `payment.voided` entry; read state of an already-read notification is not reset.
- **Don't assert:** —

#### TC-14-H11: A void and a billing run on the same household at once leave the balance and `openBills` right
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS voids R-93 while the billing run bills December for HH-A. **Tags:** (v1.1, new: r7 G-1; REQ-015 `openBills` writers) · Provisional — SA-001 follow-up (review fix S-MF-4: SA-001 says the billing run writes bills and household totals "in batches" and doesn't say it recalculates `openBills` in a transaction that reads `households/{hh}`; this expected result depends on it doing so) · Staging note: run both at once
- **Expected:** `billedCentavos` includes December once; `paidCentavos` is lower by R-93 once; `balanceCentavos` and `openBills` equal a fresh recalculation over all bills (December included) and the new paid total.
- **Don't assert:** which commits first.

#### TC-14-H12: Two treasurers voiding two different receipts of one household at once both land
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS voids R-93; S-TREAS-2 voids R-94 (HH-A2). **Tags:** (v1.1, new: Sol Arch "voids queue on households") · Staging note: two sessions · Provisional — SA-001 follow-up (`openBills`)
- **Expected:** Both voided; `paidCentavos` down by ₱3,600.00; balance ₱3,600.00; `openBills` lists both months; two `monthlyTotals` decrements; each treasurer sees their own success toast.
- **Don't assert:** which balance each toast shows (each states its own transaction's result).

#### TC-14-H13: A void while a homeowner submits a payment leaves "awaiting approval" raised by the new payment only
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS voids R-93; U-ANA submits ₱500.00 at the same moment. **Tags:** (v1.1, new) · Staging note: two sessions
- **Expected:** `pendingCentavos` = before + 50000; the void didn't touch it; balance reflects the void only.
- **Don't assert:** —

#### TC-14-H14: A retry after the balance changed again: what the toast states
**Priority** P3 · **Type** UI/UX (copy honesty) · **Layer** API · **Writes** Yes
**Role:** S-TREAS; S-TREAS-2 approves a new HH-A payment in between. **Tags:** (v1.1, new: r7 G-4) · NG-8 · Staging note: reply dropped
- **Action:** Void (reply lost); S-TREAS-2 approves a ₱1,800.00 HH-A payment; S-TREAS retries.
- **Expected:** Success toast; nothing written by the retry. Whether the toast states the balance just after the void (₱1,800.00) or the current one (₱0.00) is NG-8.
- **Don't assert:** the figure until NG-8.

#### TC-14-H15: A member removed at the same moment as the void ends up with no void notification
**Priority** P3 · **Type** Concurrency (stale reference) · **Layer** API · **Writes** Yes
**Role:** U-ANA removed by staff while S-TREAS voids R-93. **Tags:** (v1.1, new: REQ-011 removal clean-up) · Staging note: two sessions
- **Expected:** Within a minute U-ANA has no "Payment voided" notification for R-93 (either never written or cleaned up); U-CARLO has his.
- **Don't assert:** which path removed it.

## J. Roles and rules

All J cases assert the refusal explicitly.

#### TC-14-J1: Admin office staff see no "Void" and the server refuses them
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-ADMIN. **Tags:** —
- **Expected:** No payment detail with "Void" reachable; `voidReceipt` refused; nothing changes.
- **Don't assert:** —

#### TC-14-J2: Board members see no "Void" and the server refuses them
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-BOARD. **Tags:** —
- **Expected:** As J1.
- **Don't assert:** —

#### TC-14-J3: Guards and homeowners are refused
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-GUARD, U-CARLO. **Tags:** (review fix: voided-payment call)
- **Expected:** `voidReceipt` refused for both. **Also** U-CARLO calling it on an already voided R-93: a plain refusal, never the conflict naming the voider and never the success result (the role check runs before the status check).
- **Don't assert:** —

#### TC-14-J4: A signed-out or no-household caller is refused
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** anonymous, U-STRANGER. **Tags:** —
- **Expected:** Refused.
- **Don't assert:** —

#### TC-14-J5: The treasurer's own household's payment shows the note instead of "Void"
**Priority** P1 · **Type** Security (role) · **Layer** Unit · **Writes** No
**Role:** S-TREAS-HO, treasurer view. **Tags:** (review fix: R-101 isolates the rule)
- **Setup:** R-101 (HH-T, submitted by U-TINA), so only the own-household rule applies.
- **Expected:** "This is your own household's payment. Another treasurer must void it." in place of "Void", same position.
- **Don't assert:** —

#### TC-14-J6: The server refuses a void of the caller's own household's payment
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-TREAS-HO. **Tags:** (review fix: R-101 isolates the rule)
- **Action:** Call `voidReceipt` for R-101 (HH-T, submitted by U-TINA) directly.
- **Expected:** Refused; nothing changes. S-TREAS can void it.
- **Don't assert:** —

#### TC-14-J7: The server refuses a void by the payment's submitter
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-TREAS-2 (submitted R-99 while a member of HH-S, since removed). **Tags:** (v1.1: G-9 answered, r7; screen note moved to J11) · Staging note: seed `submittedBy`
- **Action:** Call `voidReceipt` for R-99 directly.
- **Expected:** Refused; nothing changes. S-TREAS can void it.
- **Don't assert:** error code.

#### TC-14-J8: No client can set a payment to voided
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-TREAS, U-CARLO. **Tags:** (review fix S-MF-3: function-only fields)
- **Action:** Client update of `payments/{id}` `status: voided` and `voidReason`; and, separately, of each function-only field: `voidedBy`, `voidedByName`, `voidedAt`, `receiptPdfStatus` on the payment, and `voidPeriod` on `receipts/{orNo}`.
- **Expected:** Every write refused; documents unchanged.
- **Don't assert:** —

#### TC-14-J9: No client can change receipts, bills, household totals or monthly totals
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-TREAS. **Tags:** (review fix S-MF-3: `paymentRefs`)
- **Expected:** Writes to `receipts`, `bills`, `households` totals and `monthlyTotals` refused; **update and delete of `paymentRefs/{ref}`** (e.g. deleting "9000000000093" to free a voided reference) refused; the reservation still exists afterwards.
- **Don't assert:** —

#### TC-14-J10: A treasurer who submitted the payment and is still a member: refused, with one note
**Priority** P3 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-TREAS-HO, on R-102 (HH-T, submitted by S-TREAS-HO). **Tags:** (v1.1, new) · NG-7
- **Expected:** No "Void"; exactly one note in its place; a direct `voidReceipt` call is refused. Which of the two notes shows is NG-7.
- **Don't assert:** the note's text until NG-7.

#### TC-14-J11: The submitter sees "You submitted this payment. Another treasurer must void it." instead of "Void"
**Priority** P2 · **Type** Security (role) · **Layer** Unit · **Writes** No
**Role:** S-TREAS-2, on R-99 (HH-S). **Tags:** (v1.1, new: r7 G-9)
- **Expected:** The note sits where "Void" would be; no "Void" button; nothing else shifts.
- **Don't assert:** —

#### TC-14-J12: No client can write void notifications, void audit entries or a `reinstatedFrom` link
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-TREAS, U-CARLO. **Tags:** (v1.1, new: decisions 7 (a) and 8)
- **Action:** Client create of a `notifications` document with id `payvoid_{paymentId}_{uid}`; client create of an `auditLog` `payment.voided` entry; client create or update of a payment with `reinstatedFrom`.
- **Expected:** All refused; nothing written.
- **Don't assert:** —

#### TC-14-J13: No client can write, replace or delete either receipt file
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-TREAS, U-CARLO. **Tags:** (review fix S-MF-3: Storage rules) · Provisional — SA-001 follow-up (`void.pdf`) · Staging note: Storage emulator
- **Action:** From the client, upload to, overwrite and delete `receipts/R-93/issued.pdf` and `receipts/R-93/void.pdf`; also create `void.pdf` for a receipt that isn't voided.
- **Expected:** Every write and delete refused; both objects keep their generation and hash.
- **Don't assert:** error code.

#### TC-14-J15: A caller whose token says treasurer but whose staff record says board can't void
**Priority** P1 · **Type** Security (role) · **Layer** TBD · **Writes** Yes
**Role:** S-MIXED (claim `treasurer`, `staff/{uid}` role `board`). **Tags:** (v1.2 review fix SA-9 (b): each callable checks roles in its own code; REQ-002 r5 claim **and** `staff/{uid}`, Sol Arch MF-1)
- **Action:** Call `voidReceipt` for R-93 with reason "ZZ mixed roles test".
- **Expected:** Refused; R-93 stays approved; no void file, no `monthlyTotals`, `voidedCount` or activity-log change.
- **Don't assert:** the error text. The shared role helper's matrix is TC-02's.

#### TC-14-J14: No client can write a household's void count
**Priority** P1 · **Type** Security (rules) · **Layer** TBD · **Writes** Yes
**Role:** S-TREAS, U-CARLO (member of HH-A), from the browser SDK. **Tags:** (v1.2: REQ-014 r10, "Not client-writable")
- **Action:** Update `households/HH-A.voidedCount` to 0, and to 5.
- **Expected:** Every write refused; `voidedCount` unchanged.
- **Don't assert:** —

## K. The reference number stays used

#### TC-14-K1: Resubmitting a voided payment's reference is refused with the original date
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO, HH-A). **Tags:** TZ-2 · Working default (Q21): confirm with treasurer (v1.2)
- **Setup:** Server clock fixed at Nov 28, 2026 10:00 Manila; R-93 with reference "9000000000093" submitted Nov 27, 2026 (Manila), voided.
- **Action:** Submit a payment with reference "9000000000093".
- **Expected:** "This reference number was already submitted on Nov 27, 2026. Check the number on your screenshot." (the Manila date, also with the runner in UTC); no payment created.
- **Don't assert:** —

#### TC-14-K2: A void leaves the reference reservation in place
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** none. **Tags:** Staging note: admin SDK · Working default (Q21): confirm with treasurer (v1.2)
- **Expected:** `paymentRefs/9000000000093` still exists and points at R-93's payment.
- **Don't assert:** —

#### TC-14-K3: Another household submitting the voided reference is refused without the date
**Priority** P2 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-MARIA. **Tags:** Working default (Q21): confirm with treasurer (v1.2)
- **Expected:** Refused with REQ-010's other-household message, which shows no date, lot or status.
- **Don't assert:** —

#### TC-14-K4: A reinstatement leaves the reference reservation untouched, and a homeowner still can't submit the reference again
**Priority** P2 · **Type** Negative · **Layer** TBD · **Writes** Yes
**Role:** Developer runs the script; Homeowner (U-CARLO) submits. **Tags:** (v1.1, new: decision 7 (a), "recorded exception" is the script's only) · Working default (Q21): confirm with treasurer (v1.2) · **v1.2 review fix SA-15, PB-8 (a): rewritten to Sol Arch's answer 7, pending gap NG-1** (REQ-014 r10 still says "re-created")
- **Setup:** R-93 voided; `paymentRefs/9000000000093` points at R-93's payment.
- **Action:** Run `reinstatePayment` for R-93 (N1); then U-CARLO submits a payment with reference "9000000000093".
- **Expected:** The script writes nothing to `paymentRefs`: `paymentRefs/9000000000093` still points at R-93's (voided) payment, and no other `paymentRefs` document is created. The submission is refused with REQ-010's same-household message, dated from the original payment; no third payment is created.
- **Don't assert:** —

## L. Save failures

#### TC-14-L1: A lost connection shows how to recover, and keeps the reason
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: network cut before the call
- **Expected:** "Couldn't void. Nothing was changed. Check your connection and try again."; the dialog stays open with the typed reason.
- **Don't assert:** —

#### TC-14-L2: After a failed void nothing changed
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** No
**Role:** none (data check). **Tags:** —
- **Expected:** Payment approved; balance, bills, totals, notifications and audit as before.
- **Don't assert:** —

#### TC-14-L3: Retrying after the connection returns voids once
**Priority** P2 · **Type** Concurrency · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** One void with the kept reason.
- **Don't assert:** —

## M. Navigation and usability (WCAG 2.2 AA, 375 px)

#### TC-14-M1: Focus moves into the dialog and returns to the payment after closing
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer, keyboard only. **Tags:** —
- **Expected:** On open, focus in the dialog (heading or reason box); Tab stays inside; after Cancel focus is on "Void"; after a void, on the payment's status or heading.
- **Don't assert:** —

#### TC-14-M2: The reason box has a visible label and a "{n}/200" counter
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: counter format from r7 G-2)
- **Expected:** Label "Reason"; a counter in the form "{n}/200" that a screen reader can reach.
- **Don't assert:** how often the counter is announced.

#### TC-14-M3: The dialog fits 375 px with both buttons reachable
**Priority** P2 · **Type** Responsive · **Layer** UI · **Writes** No
**Role:** Treasurer on a phone. **Tags:** DEF-001
- **Expected:** No sideways scroll; "Void payment" and "Cancel" visible with the on-screen keyboard open (scrolling within the dialog is fine).
- **Don't assert:** —

#### TC-14-M4: "Void" is shown with text and a strike-through amount, not colour alone
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner and treasurer. **Tags:** —
- **Expected:** A pill with the word "Void"; the amount struck through and still readable; meets 4.5:1 contrast.
- **Don't assert:** —

#### TC-14-M5: Buttons in the dialog and "Void" are at least 44 px
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Each target ≥ 44 × 44 px.
- **Don't assert:** —

#### TC-14-M6: After a void the treasurer stays on the review route showing "Void", with "Back to payments to approve"
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** (review fix P-MF-1: REQ-012 G-18 answers the back link)
- **Expected:** No jump to another payment (unlike "Approve and next"); the page stays on `#/approvals/payments/{id}` showing "Void"; its back link reads "Back to payments to approve" and opens Approvals.
- **Don't assert:** —

#### TC-14-M7: Refreshing after a void shows "Void", not "Void" offered again
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Status "Void"; no "Void" button.
- **Don't assert:** —

#### TC-14-M8: A non-treasurer can't open the void dialog by address
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** S-ADMIN, S-BOARD, U-CARLO. **Tags:** —
- **Action:** Open the treasurer's payment-detail address directly.
- **Expected:** The no-access page; no dialog.
- **Don't assert:** —

#### TC-14-M9: The "own household" note keeps the layout stable
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** S-TREAS-HO, on R-101 (submitted by U-TINA). **Tags:** (review fix: R-101 isolates the rule)
- **Expected:** The note sits where "Void" would be; nothing else shifts.
- **Don't assert:** —

#### TC-14-M10: Every screen uses "Void", never "delete" or "reverse"
**Priority** P3 · **Type** UI/UX (consistency) · **Layer** Unit · **Writes** No
**Role:** Treasurer, homeowner, board. **Tags:** —
- **Expected:** Dialog, toast, pill, history, notifications (member, "made before you joined", board), file buttons and stamp say "Void"/"voided"; none says "delete", "deleted", "reverse" or "cancelled".
- **Don't assert:** —

#### TC-14-M11: No announcement pop-up interrupts the treasurer view mid-void
**Priority** P3 · **Type** Integration · **Layer** UI · **Writes** No
**Role:** S-TREAS-HO with an unread important announcement. **Tags:** —
- **Expected:** In the treasurer view no pop-up appears while voiding (REQ-017 "Staff are not interrupted").
- **Don't assert:** —

#### TC-14-M12: "Write at least 5 characters." is tied to the box and announced
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer with a screen reader. **Tags:** (v1.1, new: r7 G-2; WCAG 3.3.1)
- **Setup:** C14.
- **Expected:** The message is referenced by the box (`aria-describedby`) and announced when it appears; the box is marked invalid while it shows.
- **Don't assert:** the exact ARIA technique beyond that.

#### TC-14-M13: The treasurer's two file buttons are told apart by text and are large enough
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1, new: r7 G-7)
- **Expected:** "Receipt PDF (void copy)" and "Original as issued" are separate controls with those accessible names, each ≥ 44 × 44 px, usable at 375 px.
- **Don't assert:** order.

## N. Reinstating a mistaken void (decision 7 (a), approved)

#### TC-14-N1: The reinstatement script creates a new pending payment linked to the voided one
**Priority** P2 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** DEV runs the script; treasurer reads. **Tags:** (v1.1: decision 7 (a) approved, r9; was Blocked) · Provisional — SA-001 follow-up · Staging note: script run
- **Setup:** R-93 voided.
- **Action:** Run `reinstatePayment` for R-93.
- **Expected:** One new payment: status pending, ₱1,800.00, HH-A, reference "9000000000093", `reinstatedFrom` = R-93's payment; it appears in the treasurer's Approvals.
- **Don't assert:** the new payment's screenshot handling.

#### TC-14-N2: The reinstated payment gets a new receipt number when approved
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (v1.1: decision 7 (a) approved, r9; was Blocked)
- **Action:** Approve N1's payment.
- **Expected:** It gets the next number from `counters/or` (not R-93); R-93 still exists as voided; the run stays gap-free.
- **Don't assert:** —

#### TC-14-N3: No screen offers to undo a void
**Priority** P3 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer, homeowner, board. **Tags:** (v1.1: decision 3 with 7 (a): reinstatement is script-only; was Blocked)
- **Expected:** No "Undo", "Unvoid" or "Reinstate" control on any treasurer, homeowner or board screen; resubmitting the reference stays refused (K1).
- **Don't assert:** —

#### TC-14-N4: The treasurer sees "Reinstated from {OR no.}" on the reinstated payment
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1, new: r9 scenario)
- **Setup:** N1.
- **Expected:** The payment in Approvals and on its review reads "Reinstated from R-93".
- **Don't assert:** placement.

#### TC-14-N5: Reinstating leaves the voided receipt, its month totals and the balance untouched
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (data check). **Tags:** (v1.1, new: r9 "OR-00093 stays void") · Staging note: admin SDK · Provisional — SA-001 follow-up (`voidPeriod`)
- **Setup:** N1.
- **Expected:** R-93's payment and receipt still voided with the same `voidReason`, `voidedAt`, `voidPeriod`; `monthlyTotals` unchanged; `households.paidCentavos` and `balanceCentavos` unchanged (a pending payment never changes the balance); `counters/or` unchanged.
- **Don't assert:** `pendingCentavos` (NG-2).

#### TC-14-N6: Approving the reinstated payment lowers the balance and counts in the approval month
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer; homeowner reads. **Tags:** (v1.1, new: r9) · Provisional — SA-001 follow-up (`openBills`) · TZ-2
- **Setup:** N1; approve it in a later month than R-93's void.
- **Expected:** `paidCentavos` up by 180000; balance and `openBills` recalculated; `monthlyTotals/{approval month}.duesCentavos` up by 180000; the void's minus line stays in its own month.
- **Don't assert:** —

#### TC-14-N7: Running the script twice for the same void creates one pending payment
**Priority** P1 · **Type** Concurrency (idempotency) · **Layer** API · **Writes** Yes
**Role:** DEV. **Tags:** (v1.1, new: decision 7 (a)) · NG-3 · Staging note: script run twice, and twice at once
- **Expected:** Exactly one payment with `reinstatedFrom` = R-93's payment in both runs. What the second run reports is NG-3.
- **Don't assert:** the script's output until NG-3.

#### TC-14-N8: The script refuses a payment that isn't voided
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** DEV. **Tags:** (v1.1, new: decision 7 (a) "linked to the voided one") · NG-3
- **Action:** Run `reinstatePayment` for an approved, a pending and a rejected payment.
- **Expected:** No new payment for any of them.
- **Don't assert:** the refusal text until NG-3.

#### TC-14-N9: Rejecting a reinstated payment frees nothing: the reservation still points at the voided payment
**Priority** P2 · **Type** Integration · **Layer** TBD · **Writes** Yes
**Role:** Treasurer rejects N1's payment; homeowner (U-CARLO) then submits "9000000000093". **Tags:** (v1.1, new) · **v1.2 review fix SA-15: rewritten to Sol Arch's answer 7, pending gap NG-1** · Working default (Q21): confirm with treasurer
- **Setup:** After K4's reinstatement: the reinstated payment is pending; `paymentRefs/9000000000093` points at R-93's payment.
- **Action:** Reject the reinstated payment with reason "Wrong amount"; then U-CARLO submits reference "9000000000093".
- **Expected:** The reinstated payment reads "Rejected: {reason}"; R-93 stays voided; `paymentRefs/9000000000093` still exists and still points at R-93's payment; the new submission is refused with the duplicate message. **Control:** a reinstatement that re-points the reservation to the new payment must make this case fail (the reject would then free it).
- **Don't assert:** —

#### TC-14-N10: A reinstated payment, once approved, can be voided like any other
**Priority** P3 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** S-TREAS-2. **Tags:** (v1.1, new: status enumeration)
- **Setup:** N2.
- **Expected:** "Void" shown; voiding it works as A1; R-93 is unaffected.
- **Don't assert:** —

#### TC-14-N11: A reinstated payment's effect on "awaiting approval"
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1, new) · NG-2
- **Setup:** N1; then approve it.
- **Expected:** After approval, `pendingCentavos` is back to its value before the script ran (never negative). Whether the script adds ₱1,800.00 to it meanwhile is NG-2.
- **Don't assert:** the value between script and approval until NG-2.

#### TC-14-N12: What the household sees of a reinstated payment
**Priority** P3 · **Type** Integration · **Layer** UI · **Writes** No
**Role:** U-CARLO, U-BEN. **Tags:** (v1.1, new) · NG-4
- **Setup:** N1.
- **Expected:** R-93 still reads "Void: ZZ Duplicate of R-90" (U-BEN: "Void · Made before you joined"). Whether the new payment shows as "Pending approval", with any "Reinstated" marker, and whether anyone is notified is NG-4.
- **Don't assert:** the new row until NG-4.

#### TC-14-N13: A treasurer who is a member of the household can't approve the reinstated payment
**Priority** P2 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-TREAS-HO, for a reinstated HH-T payment. **Tags:** (v1.1, new: REQ-012 decision 3 applies to every pending payment)
- **Expected:** The own-household note instead of Approve; `decidePayment` refused; S-TREAS can approve it.
- **Don't assert:** —

#### TC-14-N14: Reinstating a voided payment leaves the household's void count unchanged
**Priority** P1 · **Type** Data integrity · **Layer** TBD · **Writes** Yes
**Role:** DEV runs the script; Admin SDK reads. **Tags:** (v1.2: REQ-014 r10 decision 9 with 7 (a), `@r10-new` "Reinstatement leaves the void count unchanged") · Staging note: script run
- **Setup:** R-93 void; `households/HH-A.voidedCount` 1.
- **Action:** Run `reinstatePayment` for R-93.
- **Expected:** `voidedCount` still 1 (R-93 stays void); the statement note still shows for HH-A's members.
- **Don't assert:** the reinstated payment's other fields (N1 to N5; NG-2).

## P. Integration

#### TC-14-P1: The dashboard balance tile shows the new balance after a void
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** cross-reference TC-15
- **Expected:** "₱1,800.00" and its due date; equal to the statement.
- **Don't assert:** —

#### TC-14-P2: The dashboard's recent payments show the voided payment as "Void: {reason}"
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** cross-reference TC-15-D5 · (v1.1: G-12 answered, r7; REQ-015 r5)
- **Expected:** The shared payment row reads "Void: ZZ Duplicate of R-90", the same as on Dues & Payments.
- **Don't assert:** —

#### TC-14-P3: The statement doesn't count the voided payment
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** No
**Role:** Homeowner. **Tags:** cross-reference TC-09-B4
- **Expected:** REQ-009's "Rejected and void payments are not counted" holds with a real void.
- **Don't assert:** —

#### TC-14-P4: The member's void notification opens Dues & Payments
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner (U-CARLO; U-BEN for the "made before you joined" one). **Tags:** (v1.1: G-3 answered, r7)
- **Expected:** Tapping either notice opens Dues & Payments with the voided payment visible and the Dues & Payments tab highlighted.
- **Don't assert:** route code.

#### TC-14-P5: Nightly reconciliation finds no drift after voids
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** none (job). **Tags:** (v1.1: no per-bill amounts to recount, r7 G-1) · Staging note: run the job · Provisional — SA-001 follow-up (`openBills`)
- **Expected:** The reconciliation job (R-11) reports no difference in `paidCentavos`, balances, `openBills`, `pendingCentavos`, **`oldestUnpaidDue`** (v1.2 review fix SA-8: must equal `openBills[0].dueDate`, or null when nothing is open) or `monthlyTotals` for households and months touched by voids (including H11, H12 and N6). **Seeded drift (v1.2):** a household whose `oldestUnpaidDue` is set to "2026-10-31" while its `openBills` is empty is reported.
- **Don't assert:** job schedule; the report's wording. (R-11 covering `oldestUnpaidDue` is an SA-001 r7 follow-up.)

#### TC-14-P6: The review route (the treasurer payment detail) of a voided payment shows the void line
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1, new: REQ-012 G-18; review fix: same screen as A1's detail) · cross-reference TC-12
- **Setup:** A1. `#/approvals/payments/{id}` is the same screen A1 voids on, not a second one.
- **Action:** Reload R-93's review route.
- **Expected:** "Void · R-93 · by ZZ Liza Santos on {date}: ZZ Duplicate of R-90" and "Back to payments to approve"; no Approve, Reject or Void.
- **Don't assert:** —

## X. Exploratory charters

#### TC-14-X1: 20 minutes trying to make the books disagree
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** Two treasurers and a homeowner. **Tags:** —
- **Charter:** Void, approve, reject and submit on one household in random orders across two sessions, with dropped connections; after each step compare statement, dashboard, receipt files and stored totals. Time-box 20 min.

#### TC-14-X2: 15 minutes on the void dialog with keyboard, screen reader and phone
**Priority** P3 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Charter:** Use NVDA or VoiceOver, keyboard only, and a 375 px phone with the on-screen keyboard; paste long and odd reasons. Time-box 15 min.

#### TC-14-X3: 15 minutes on voids around midnight, closed months and a reinstatement
**Priority** P3 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** Two treasurers, developer script. **Tags:** (v1.1, new) · Staging note: controllable server clock; seeded closed month · TZ-2
- **Charter:** Move the clock across month and year ends while voiding, retrying, closing a seeded month and reinstating; after each step compare `voidPeriod`, `monthlyTotals`, balances and notifications. Time-box 15 min.

---

## Cases that hinge on open decisions or later releases

| Open item | Who decides | Cases |
|---|---|---|
| D5 (decision 6): BIR accepts "stamp VOID, keep the number" | HOA board with its accountant | E1 (go-live only) |
| Accountant accepts C1 (void counts in the month made) | Treasurer with the accountant | G-block runs as approved; a change reopens it |
| Second treasurer named (REQ-012 decision 7 (a): must be named before go-live) | HOA board | J5, J6, J7, N13 need a second treasurer fixture; in production, HH-T's payments can't be voided without one |
| Month closing (story 24, R2) | — | G4 and G5 run on seeded closed months; R2 screens Blocked — R2 |
| S3 follow-ups not yet in SA-001 | Sol Arch | Every case tagged Provisional — SA-001 follow-up |
| New gaps NG-1 to NG-10 (NG-6 withdrawn; **NG-9 closed in v1.2** by Q6, REQ-011 r7) | BA; NG-1 to NG-3 and NG-8 also Sol Arch (SA-001 follow-ups) | Cases tagged NG-n (one named part each) |
| **(v1.2)** Q21: do e-wallet references repeat across providers? **Working default:** single key | Treasurer, before go-live | K1, K2, K3, K4 |

*Decisions 7 and 8 are approved (r9) and no longer listed.*

## v1.1 change log (for QE)

Source moved from REQ-014 **r6** to **r9** (r7: answers to G-1 to G-12; r8: activity log aligned to REQ-006; r9: decisions 7 (a) and 8 approved). v1 was approved but **not yet QE-triaged**, so every case, new or changed, was left for QE to give a Layer (filled at QE triage, 2026-12-07; see **QE triage**).

**Retired (0 cases, 1 register row):** no case is contradicted outright. Register **row 7** "Bills' paid amounts (recalculated)" is struck through: REQ-014 r7 / REQ-009 r3 store no per-bill paid amount and a void never writes a bill. Replaced by rows 7a and 8 and cases F11–F13.

**Changed: gap answered, gap tag removed (17)** (v1.1 draft said 16; review nit fixed):
- G-1 paid-total design: **F2** (oldest-first derived from the total), **F9** (ledger over bills and `paidCentavos`)
- G-2 reason length: **C4** (now exactly 4 characters, disabled), **C7** (201st character not accepted, "200/200")
- G-3 catalogue and routes: **A6** (exact text, recipients linked before the submission), **P4** (opens Dues & Payments, both variants)
- G-4 same-treasurer retry: **H3** (success toast, not conflict)
- G-5 note condition: **F4** (shown once the lot has a void)
- G-6 void-file states: **E6** ("Preparing receipt…"), **E7** (refused while preparing or failed, no fallback)
- G-7 treasurer's files: **E3** ("Original as issued"), **E4** ("Receipt PDF (void copy)")
- G-8 joined-later rows: **E10** (no reason, no receipt number)
- G-9 submitter: **J7** (server refusal only; the note is now J11)
- G-10 deactivated household: **D5** (voided as usual; P3 → P2)
- G-11 credit: **F6** (credit toast)
- G-12 dashboard row: **P2** ("Void: {reason}")

**Changed: decision approved, block removed (4):** **A12** (decision 8; P2 → P1; both voiders named), **N1**, **N2**, **N3** (decision 7 (a); N3 now "no screen offers undo").

**Changed for another r7–r9 reason (6):** **A8** (r8: who, when, points to the payment; REQ-006 sentence; the reason check split out to A18) · **D3** (only another treasurer gets the conflict) · **G4** (runnable at data level on a seeded closed month; Provisional tag for the closed flag) · **H5** and **P5** (`openBills` and `paidCentavos`, no per-bill amounts) · **M2** (counter "{n}/200").

**Changed in review (2026-12-07), v1 cases not listed above (11):** **A1**, **D4** (review route `#/approvals/payments/{id}` named, P-MF-1) · **M6** (expects "Back to payments to approve", P-MF-1) · **J5**, **J6**, **M9** (R-101 submitted by U-TINA isolates the own-household rule, P-MF-2) · **H2** (conflict, not the closed-period refusal, S-MF-1) · **G5** (reproducible set-up: November already closed at the call; real race as a stress run, S-MF-2) · **J8**, **J9** (function-only fields; `paymentRefs` update and delete, S-MF-3) · **J3** (homeowner on a voided payment gets a plain refusal). Also changed again in review: D3 (closed-month half), D5 (NG-10 tag), E10 (relinked member).

**v1 cases changed in total: 38** (17 + 4 + 6 + 11). Minor wording only (no behaviour change): A2 ("Void: {reason}"), H1 (board notice counted once), M10 (board and file-button copy). **Tag or fixed-clock set-up only** (review: S-MF-5 and the owner's two-time-zone standard): A9, E8, F8, G1, G2, G3, G6, K1.

**New v1.1 cases changed in review (no new id):** A13 (relinked member), C14 (retitled "fewer than 5"), C19 (asserts the message; NG-6 withdrawn), H9 (retry after the month closed returns success, S-MF-1), H11 (dependency on the billing run's transaction, S-MF-4), J10 (R-102), P6 (same screen as A1's detail); tags only: A14–A16, D6, E6, E12, G7, H10, H12, N5, N6, X3.

**Priority changes:** A12 P2 → P1; D5 P3 → P2.

**Provisional — SA-001 follow-up re-checked:** SA-001 r3 Final still lacks `voidPeriod`, `voidedByName`, the closed-period check, `void.pdf` / void-file status, `openBills`, `reinstatePayment` and the board notice. Kept on A10, E1, E3, E5, E7, G1, G5; added in the draft on A12, E13, E14, F13, G4, N1; **added in review (S-MF-4, S-MF-5)** on `openBills`: F8, F9, H5, H11, H12, N6, P5 · `voidPeriod`: A9, G2, G6, H9, N5 · board notice: A14, A15, A16, D6, H10 · `receiptPdfStatus` reset: E6, E12 · `void.pdf`: J13. `households.paidCentavos` **is** in SA-001, so F11 is not provisional.

**TZ-2 (owner standard, 2026-11-30):** every date-dependent case now runs against a fixed server clock with the runner in Asia/Manila and UTC: D3 (closed half), D7, E8, F8, G1–G7, H9, K1, N6, X3. Fixture "today" is the seeded clock, never the real date.

**New (60), Layer left for QE (filled at QE triage):**
- **A13–A19** (7): "made before you joined" notice, board route, board-only recipients, former board member, no notice on a refused void, reason never in the log, **removed submitter gets no notice (review)**.
- **C14–C20** (7): length message on blur, message clears, counter, paste over 200, trimming, empty-box message, non-Latin characters.
- **D6, D7** (2): deactivated household notifies board only; **billing run still skips it after a void (review)**.
- **E11–E17** (7): void-copy failure message, ready without reload, `receiptPdfStatus` reset, late issued render, no "Receipt ready", joined-later member gets no receipt, treasurer buttons meanwhile (NG-5).
- **F11–F19** (9): `paidCentavos`, bills never written, `openBills`, opening credit and correction, exactly ₱0.00, no bills, note absent (never voided; rejected only), dialog wording in credit.
- **G7** (1): reason kept after the closed-period refusal.
- **H8–H15** (8): same treasurer second tab, retry after midnight and a close, retry writes no duplicates, void + billing run, two voids of one household, void + submission, retry toast figure (NG-8), member removed during the void.
- **J10–J13** (4): submitter-and-member (NG-7), submitter note, no client writes of notifications / audit / `reinstatedFrom`, **no client writes to either receipt file (review, S-MF-3)**.
- **K4** (1): reference still refused after reinstatement.
- **M12, M13** (2): length message announced, two file buttons.
- **N4–N13** (10): "Reinstated from" marker, original untouched, approval effects, script twice (NG-3), non-voided refused (NG-3), rejecting a reinstated payment (NG-1), void again, "awaiting approval" (NG-2), household view (NG-4), own-household rule on the reinstated payment.
- **P6** (1): review-route void line.
- **X3** (1): midnight, closed months and reinstatement charter.

**Fixtures added:** HH-K0, HH-P, HH-J, HH-D, HH-R, HH-S; S-BOARD-X; DEV; U-BEN redefined as "linked after R-93 was submitted". **Review:** U-TINA, U-ANA-RL, U-STRANGER; HH-T now has two members and two approved payments (R-101 by U-TINA, R-102 by S-TREAS-HO); "today" is the seeded server clock. `COVERAGE-MAP.md` is QE's to update.

**Smoke:** two items added (board bell → Activity log; treasurer's two file buttons); item 1 now names the review route.

**Gaps:** NG-6 withdrawn in review (answered by the copy of record); NG-10 narrowed to the entry path.

## Re-alignment (2026-12-13)

**v1.2, R1 re-alignment.** Sources: [R1-BLOCKED-CASES-PROPOSALS](../requirements/R1-BLOCKED-CASES-PROPOSALS.md) (owner: "Accept all (Recommended)", 2026-12-13): Q6 (board void alerts), Q19 (`voidedCount`), Q21 (single reference key, working default), "Cases with one part held (S3)"; [R1-REQ-REVISIONS-SOL-ARCH-REVIEW](../requirements/R1-REQ-REVISIONS-SOL-ARCH-REVIEW.md) (MF-5 route `activityLog`; should-fix 8 `refKey()`); REQ-014 **r10**; REQ-011 r7; REQ-006 r6; REQ-046 r3.1 decision 12. Layers on triaged cases are kept; new and rewritten cases read **Layer TBD** for QE. TC-14 had **no Blocked case** before this pass.

| Case | What happened | Why |
|---|---|---|
| A12 | **Updated** (tag only, Layer kept): the board alert is unconditional in REQ-011 r7 too | Q6; NG-9 closed |
| A14 | **Rewritten** (Layer TBD): route `activityLog`, type handed over in memory, nothing in the address, a reload clears it; cross-reference TC-11-E11 (TC-06-P10 retired, PB-6) | Q6 with TC-06 NG-3's answer; MF-5 |
| K1, K2, K3, K4 | **Working default (Q21)**, confirm with treasurer (tag only; Layer kept) | Single reference key |
| F20 | **New**: `voidedCount` missing → 1, once under a double press | r10 `@r10-new`, Q19 |
| F21 | **New**: refused void leaves the count alone | r10 `@r10-new` |
| F22 | **New**: void writes `oldestUnpaidDue` | r10 `@r10-new`, REQ-046 decision 12 |
| F23 | **New**: void leaving credit keeps it null | REQ-046 decision 12 boundary |
| F24 | **New**: second void → 2 | decision 9 |
| J14 | **New**: no client write of `voidedCount` | r10 Data changes |
| N14 | **New**: reinstatement leaves the count | r10 `@r10-new` |

**Counts after the review fixes: 170 live, 70 P1, 0 Blocked, 0 retired; 8 new (6 P1, J15 added).** Re-alignment counts before the review: Before (v1.1): 162 live, 64 P1, 0 Blocked, 0 retired. After (v1.2): **169 live, 69 P1, 0 Blocked, 0 retired**; 7 new (5 P1: F20, F21, F22, J14, N14); 1 rewritten (A14); 4 working-default cases (K1 to K4).

### Review fixes (2026-12-13)

Sources: QA-R1-REALIGN-PEER-REVIEW-A (PA-n), SA-R1-REALIGN-REVIEW (SA-n and answers), QA-R1-REALIGN-PEER-REVIEW-B (PB-8), and the coordinator's fix plan.

| Finding | What I did |
|---|---|
| PA-16 | F20: "related: TC-09-R5 (screen side)", no longer "run once" |
| PA-17 (applied here too) | Fixture names aligned with TC-12: "ZZ Paolo Aquino", "ZZ Mark Tan" |
| SA-3 | G1 extended (Layer kept): other `monthlyTotals` fields unchanged, with a whole-document-set control. G3 is the same write path; no own change |
| SA-8 | P5: `oldestUnpaidDue` added to the reconciliation fields, with a seeded drift that must be reported |
| SA-9 (b) | New **J15**: `voidReceipt` refuses the mismatched pair; fixture S-MIXED |
| SA-15, PB-8 (a), answer 7 | **K4 and N9 rewritten** (Layer TBD) to Sol Arch's answer: the reinstatement writes nothing to `paymentRefs`; the reservation still points at the voided payment after reinstatement and after the reinstated payment is rejected. PB-8 (a)'s "reserves under `refKey(ref)`" is superseded by answer 7. **NG-1 now "must-fix before build"** (REQ-014 r10 says "re-created") |
| Answers 7, 8 | "Sol Arch answers" added under NG-1, NG-3, NG-11 |
| SA-16 | **Not applied:** QA leaves Layer TBD (QE assigns) |

**Q6 in this plan.** TC-14-A12 was already Planned against decision 8; TC-14 NG-9 (REQ-011 still saying "if") is closed by REQ-011 r7. The Blocked case Q6 names, TC-06-P10, belongs to TC-06; A14 cross-references it so the tap is run once.

**Cases with one part held (S3), unchanged:** K4, N9 (NG-1); N5, N11 (NG-2); N7, N8 (NG-3); N12 (NG-4); E17 (NG-5); J10 (NG-7); H9, H14 (NG-8); D5 (NG-10). REQ-014 r10 adds that the reinstated payment's reservation is re-created through `refKey()` (should-fix 8), but still doesn't say whether it is re-pointed to the new payment, so NG-1 stays open.

**Owned elsewhere, not added here:** the statement note's display and live update (TC-09-R1, R3 to R5, unblocked by Q19 in TC-09); `summariseOpenBills()`'s own unit cases (TC-15); the approval side of `oldestUnpaidDue` (TC-12-C32, C33).

**Register, plan:** register rows 8a (`oldestUnpaidDue`, deliberately not read in R1), 16 (note now from `voidedCount`) and 16a (`voidedCount`); enumeration "voided, then reinstated" names N14; Acceptance gains four r10 scenarios; Regression gains `voidedCount` and the board route. **Smoke:** unchanged.

## Coverage summary

| Block | Scope | Cases | P1 | New in v1.1 | Retired | NG-tagged |
|---|---|---|---|---|---|---|
| A | Void, notifications, log | 19 | 12 | 7 | 0 | 0 |
| B | Number never reused | 3 | 2 | 0 | 0 | 0 |
| C | Dialog and reason | 20 | 4 | 7 | 0 | 0 |
| D | Status gating, deactivated | 7 | 3 | 2 | 0 | 1 |
| E | Voided receipt files | 17 | 6 | 7 | 0 | 1 |
| F | Balance recalculation | 19 | 10 | 9 | 0 | 0 |
| G | Month of the void | 7 | 2 | 1 | 0 | 0 |
| H | Concurrency, retries, stale screens | 15 | 8 | 8 | 0 | 1 |
| J | Roles and rules | 13 | 9 | 4 | 0 | 1 |
| K | Reference stays used | 4 | 2 | 1 | 0 | 1 |
| L | Save failures | 3 | 2 | 0 | 0 | 0 |
| M | Navigation, usability | 13 | 0 | 2 | 0 | 0 |
| N | Reinstating (decision 7 (a)) | 13 | 2 | 10 | 0 | 5 |
| P | Integration | 6 | 2 | 1 | 0 | 0 |
| X | Exploratory | 3 | 0 | 1 | 0 | 0 |
| **Total** | | **162** | **64** | **60** | **0** | **10** |
| **v1.2** (R1 re-alignment) | F +5, J +1, N +1; A14 rewritten | **169** | **69** | 7 new | 0 | **9** (NG-9 closed) |
| **v1.2 review fixes** | J +1 (J15); K4, N9 rewritten; G1, P5 extended | **170** | **70** | 8 new | 0 | 9 |

v1 had 102 cases (49 P1). v1.1: 102 + 60 new = **162 cases**, **64 P1** (49 from v1, A12 raised, 14 new: A13, A18, E16, F11, F12, F13, H9, H10, H11, H12, J12, J13, N5, N7). No case is blocked by an owner decision; E1 waits on D5 for go-live only. Every Gherkin scenario in REQ-014 r9 maps to at least one case. Every mandatory type is covered: negative (D, J, C2/C4/C7/C12, K1/K4, H6, G5, E11, N8), boundary (C4–C7, C17–C20, G2/G3/G6, H9, F5/F6/F15/F16), usability (C, M, L1, G7), navigation (M6–M9, P4, A14).

## Reviews (v1.1)

Both reviews are of the v1.1 draft, dated 2026-11-29. Fixes applied 2026-12-07 (work paused 2026-11-29 to 2026-12-07). Every item below is **applied**.

**Independent QA peer review: Pass with must-fix.**

| Item | What | Applied in |
|---|---|---|
| P-MF-1 | REQ-012 r7 G-18 already puts "Void" on the review route `#/approvals/payments/{id}` with "Back to payments to approve" | Applied: M6, smoke item 1, A1, D4, P6 (same screen), NG-10 narrowed to the entry path |
| P-MF-2 | HH-T's only payment hit both the own-household and submitter rules; "U-other" undefined | Applied: U-TINA added; R-101 (by U-TINA) for J5, J6, M9; R-102 (by S-TREAS-HO) for J10 |
| Should-fix | "Currently linked, split by link time" wording; removed submitter gets no notice | Applied: Roles table, register rows 12 and 12a; new A19 |
| Should-fix | NG-6 answered by the copy row | Applied: C19 asserts the message, C14 retitled, NG-6 withdrawn |
| Should-fix | `voidReceipt` reads `voidedBy` to pick success or conflict | Applied: register row 3 |
| Should-fix | Homeowner calling `voidReceipt` on a voided payment | Applied: J3 (plain refusal) and a status-enumeration row |
| Should-fix | Member removed and linked again (`linkedAt` decides) | Applied: A13, E10 (U-ANA-RL) |
| Should-fix | A void on a deactivated household, then the billing run | Applied: new D7 |
| Nit | "Gap answered (16)" listed 17 | Applied: count 17; changed totals recomputed |
| Nit | U-STRANGER missing from fixtures | Applied: fixture table |
| Nit | D5 tag NG-10 | Applied: still applies after narrowing (entry path for a deactivated household) |

**Sol Arch review: Supports, with changes.**

| Item | What | Applied in |
|---|---|---|
| S-MF-1 | Same-voider branch runs before the closed-period check; others get the conflict | Applied: H9 (success after the close, no write), D3 and H2 (conflict, not "Couldn't void. Try again."); status enumeration rows |
| S-MF-2 | "Seed closed between read and commit" not reproducible | Applied: G5 set-up (clock Nov 30 23:59:59 Manila, November already closed); real race as a stress run asserting the closed total never changes |
| S-MF-3 | More client writes to refuse | Applied: J8 (function-only fields), J9 (`paymentRefs` update and delete), new J13 (Storage files) |
| S-MF-4 | Billing run writes "in batches"; `openBills` transaction not stated | Applied: H11 tagged Provisional with the dependency stated |
| S-MF-5 | Missing Provisional tags | Applied: see change log, Provisional re-check |

**Owner standards (2026-11-30):** applied. TZ-2 tag on every date-dependent case; fixture "today" is a seeded clock. Scenarios are tested once: sibling-owned behaviours are cross-references (TC-06, TC-08, TC-09, TC-11, TC-12, TC-13, TC-15), not repeats.

**SA-001 follow-ups raised by Sol Arch** (architecture document changes, not plan changes; the cases tagged Provisional wait on them):
1. `voidReceipt` check order: role and membership, then status (the same voider gets success, anyone else the conflict), then the closed period. State where `voidPeriod` is computed when the transaction retries (H9, D3, G5).
2. Where the original result for a retry is stored (NG-8, H14).
3. The `openBills` shape, and every writer of it (void, approval, billing run, bill correction) running in a transaction on `households/{hh}` (H5, H11, H12, F13).
4. `reinstatePayment` invariants: NG-1, NG-2 and NG-3 are architecture questions; NG-4 is for the BA.
5. Missing fields: `voidPeriod`, `voidedByName`, the closed flag field, `void.pdf` and `voidPdfStatus`, the late issued-render guard (E14), the board notice.
6. A test-only server clock, blocked from production by configuration (ADR-005) — needed by every TZ-2 case.

## Requirement gaps for the BA

### G-1 to G-12 (raised in v1): all answered by REQ-014 r7

| # | Gap (v1) | r7 answer |
|---|---|---|
| G-1 | Per-bill paid amounts vs REQ-009 r3 | Household paid-total design; bills never written; balance and `openBills` recalculated |
| G-2 | Reason-length copy | Disabled under 5; "Write at least 5 characters." on leaving the box; "{n}/200"; input stops at 200 |
| G-3 | No "Payment voided" catalogue row | Three rows (members, joined after, board) with routes; REQ-011 r5 carries them |
| G-4 | Retry by the same treasurer | Success toast; only someone else gets the conflict |
| G-5 | When the statement note shows | Only once the lot has a voided payment |
| G-6 | Void file preparing or failed | "Preparing receipt…", failure message, refusal with no fallback |
| G-7 | Treasurer's choice of file | "Receipt PDF (void copy)" and "Original as issued" |
| G-8 | Reason shown to a later-linked member | No: "Void · Made before you joined", no reason, no receipt number |
| G-9 | Submitter note | "You submitted this payment. Another treasurer must void it." |
| G-10 | Deactivated household | Voided as usual |
| G-11 | Toast when still in credit | "{OR no.} is void. {lot} now has {amount} credit." |
| G-12 | Dashboard row | "Void: {reason}" |

### New gaps found in REQ-014 r9 (v1.1)

Cases citing these assert only what holds under every reading.

| # | Gap | Where it bites |
|---|---|---|
| NG-1 | **Must-fix before build (v1.2 review).** **Reinstatement and the reference reservation.** The reinstated payment reuses the reference "as a recorded exception". Does `paymentRefs/{ref}` get repointed to the new payment? If so, rejecting the reinstated payment frees the reference (REQ-012 deletes it "only if it still points at this payment"), and money already known to be in doubt can be submitted again; if not, which payment does the "already submitted on {date}" message date from? **Sol Arch answers (answer 7, NG-1):** "`reinstatePayment` writes nothing to `paymentRefs`. It checks that `paymentRefs/{refKey(ref)}` exists and points at the voided payment (`reinstatedFrom`), and refuses otherwise. The reinstated payment's `refDocId` is that key, which points at the original. So rejecting the reinstated payment frees nothing (REQ-012's guard), and a void still never frees a reference. A new submission is dated from the original payment. BA: in REQ-014 r10, "re-created" becomes "checked and left pointing at the voided payment"." | N9, K4 (written to the answer, "pending gap NG-1") |
| NG-2 | **Reinstated payment's data:** is it added to `pendingCentavos` ("awaiting approval"), and who is its submitter (`submittedBy`: the original submitter, the developer, none)? The submitter decides the self-decision refusal and which members get the full vs "made before you joined" approval notice | N5, N11 |
| NG-3 | **Reinstatement script safety:** what happens when it is run twice for the same void (or twice at once), or for a payment that isn't voided; and is the run recorded in the activity log with the board request it cites (REQ-002's `setRole` script records both; REQ-014 and REQ-006 have no code for it). **Sol Arch answers (answer 7, NG-3):** "the new payment's id is deterministic (`reinst_{voidedPaymentId}`), so a second run, or two at once, fails the create. The script refuses unless the source is `voided`. It writes the audit code `payment.reinstated` with the board request reference, which needs REQ-006's allow-list." Open for the BA | N7, N8 |
| NG-4 | **What the household sees of a reinstated payment:** a "Pending approval" row, a "Reinstated" marker, any notification to members or the board? REQ-014's Data row names only the treasurer as reader of `reinstatedFrom` | N12, register row 17 |
| NG-5 | **Treasurer's file buttons while the void copy is preparing or failed.** REQ-013's scenario assumes both files are ready; the homeowner states are defined, the treasurer's aren't | E17 |
| ~~NG-6~~ | ~~Empty reason box on leaving it~~ — **Withdrawn in review (2026-12-07):** 0 characters is "under 5", so the copy of record ("(under 5 characters, on leaving the box) Write at least 5 characters.") already answers it. C19 now asserts the message | C19 |
| NG-7 | **Submitter who is also still a member** of the household: which note replaces "Void" ("own household" or "You submitted this payment")? | J10 |
| NG-8 | **Retry toast figure.** Data changes: a repeat "returns the original result (the balance after the void)". If another write changed the balance between the void and the retry, that toast states a balance no longer true (copy-honesty pattern). Stored original, or the current balance? | H14 |
| NG-9 | ~~**REQ-011 r5 still makes the board row conditional**~~ **Closed in v1.2** by R1-BLOCKED Q6: REQ-011 r7 removes the condition in the catalogue and scenario G-2 | A12, TC-11-C10 |
| NG-10 | **Entry path to the review route** (narrowed in review). REQ-012 r7 G-18 already puts "Void" on the read-only review route `#/approvals/payments/{id}` with "Back to payments to approve". Still open: does a payment row on the staff statement (REQ-009 "#/homeowners/{id}/statement", which says a treasurer has "no way to change a payment" there) link to that route, including for a **deactivated** household's payment? Without it, a treasurer can reach an approved payment only by its id | D5, D7 (set-up), smoke item 1 (entry) |

### New gaps found in REQ-014 r10 (v1.2)

| # | Gap | Where it bites |
|---|---|---|
| NG-11 | **`voidedCount` and the R2 void list.** `voidedCount` only ever goes up (reinstatement leaves it). When the R2 monthly void list or a board report reads it, will it be taken as "voids that stand" or "voids ever made"? Say which, so a later reader doesn't treat a reinstated void as live. **Sol Arch answers (answer 8):** "It is a monotonic count of **void events ever made**, used only to show the receipts note. It is not "voids that stand". R2 readers that need standing voids query `payments` where `status == 'voided'`. Put that sentence in REQ-014's Data row so R2 can't misuse it." Open for the BA | F24, N14 |

## QE triage

*QE-owned. Triaged 2026-12-07 against TC-14 v1.1 (owner-approved 2026-12-07, "Approve all six"), REQ-014 r9 and SA-001 r3 Final. v1 was never triaged, so this is the first triage. QA owns everything above this line. QE changed only:*

- *the **Layer** field of all 162 cases;*
- *the Tags line of E4, E9, E11, E15, E16 and E17, which gained `Provisional — SA-001 follow-up (void.pdf / void-file status)` (finding 1);*
- *two change-log sentences that quoted the old placeholder (wording only).*

### Shape

| Layer | Cases | P1 | Of the 159 automated | Hosted by a sibling plan | Blocked | NG part held | Provisional | Notes |
|---|---|---|---|---|---|---|---|---|
| Unit | 33 | 8 | 21% | 2 (TC-09: F17, F18) | 0 | 0 | 3 | `shared/domain/`, `web/src/features/payments/`, `web/src/features/dues/`, `web/src/ui/`, `functions/src/receipts/` (Dev) |
| API | 81 | 47 | 51% | 3 (TC-13: E7, E14, E15) | 0 | 10 | 28 | Emulator only. Includes the `reinstatePayment` script (N-block) and the injected-clock cases. F10 is `exclusive` |
| UI | 44 | 8 | 28% | 9 (TC-13: E3, E4, E6, E11, E12; TC-09: F4, H4; TC-11: A14; TC-12: P6) | 0 | 2 | 8 | 1 in the `mobile` project (M3). H7 and H8 are two-context |
| Journey | 1 | 1 | <1% | 0 | 0 | 0 | 0 | A2: void through the dialog, then the household row reads "Void: {reason}" and shows the raised balance |
| Manual | 3 | 0 | — | 0 | 0 | 0 | 0 | X1–X3 charters (X3 on the emulator clock) |
| **Total** | **162** | **64** | | **14** | **0** | **12** | **39** | 15 rows carry TZ-2 |

**TC-14 is API-heavy (51% against the 20% target).** A void is one callable doing function-only writes, guarded by rules, with notifications, audit, totals and files as side effects. Nearly every P1 is a statement about what the server wrote or refused. Those are API by the pyramid rule, and they can't move to Unit without losing the "nothing else was written" half. **UI is 28% against the 10% target.** Nine of the 44 UI rows are tests a sibling plan hosts. Most of the rest are dialog behaviours only a browser has: backdrop, Escape, focus, `maxlength`, paste, the disabled button and the stale tab. Where a rule could leave the browser, it went to Unit: the reason rules, the message timing, the counter and the toast copy. That's why C14, C15, C16 and C19 are Unit, not UI. Sol Arch is told (see *For Sol Arch*).

### Status rules applied

- **Nothing is Automated.** The real app doesn't exist, so every row is **Planned**.
- **Blocked (0).** No open owner or BA decision blocks a case as a whole:
  - decisions 7 (a) and 8 are approved (r9);
  - **E1** carries *Blocked — D5 (go-live only)*. The accountant's answer gates go-live sign-off, not the build or the test, so E1 is **Planned** with "go-live sign-off waits on D5" in its row;
  - the *Blocked — R2* screens appear only under *Don't assert* in G1, G3 and G4, so the data-level case runs now;
  - the second-treasurer fixture (REQ-012 decision 7 (a)) is a fixture need for J5, J6, J7 and N13, not a block.
- **NG-n part held (12).** The case is automated now without the part its NG names:
  - D5 (NG-10, entry path; open by id);
  - E17 (NG-5);
  - H9 and H14 (NG-8);
  - J10 (NG-7);
  - K4 and N9 (NG-1);
  - N5 and N11 (NG-2);
  - N7 and N8 (NG-3);
  - N12 (NG-4).

  As in TC-04, H9 and N5 name their NG only under *Don't assert*, and they get the same treatment.
- **Provisional (39).** SA-001 r3 Final still names none of these: `voidPeriod`, `voidedByName`, the closed flag, `void.pdf` and `voidPdfStatus`, the `receiptPdfStatus` reset, `openBills`, `reinstatePayment` / `reinstatedFrom`, or the board notice. So every *Provisional — SA-001 follow-up* tag stays: A9, A10, A12, A14, A15, A16, D6, E1, E3, E5, E6, E7, E12, E13, E14, F8, F9, F13, G1, G2, G4, G5, G6, H5, H9, H10, H11, H12, J13, N1, N5, N6, P5. QE added the tag to six more (finding 1): E4, E9, E11, E15, E16, E17. F11 is not provisional (`households.paidCentavos` is in SA-001).
- **TZ-2 (15):** D3, D7, E8, F8, G1–G7, H9, K1, N6, X3.
  - **At Unit** (E8, G2, G6): "now" is passed in, and Vitest runs twice, with `TZ=Asia/Manila` and `TZ=UTC`.
  - **At API and UI:** the emulator's test-only server clock is set to the stated instant (ADR-005, never deployable), and the runner and the Functions emulator process run in both zones.

  No test reads today's real date.

### Where the cases went, and why

- **Unit (33).** Rules with no server in the way:
  - **the reason** (`voidReason`): exactly 4 refused, exactly 5 accepted, spaces only counts as blank, trimming, and screen and server counting the same way (C4, C5, C8, C18, C20);
  - **the reason field's state** (`void-reason-field`): no message while typing, the message on leaving the box (including when it's empty), clearing at 5, and "{n}/200" (C14, C15, C16, C19). The browser half (the message tied to the box and announced) is M12, at UI;
  - **the ledger after a void** (`ledger.js`): the later receipt is kept and the remaining payment covers the oldest bill; an overpayment whose credit was used; a partial payment; opening credit plus a corrected bill; no bills leaves ₱0.00 (F1, F2, F5, F7, F14, F16);
  - **copy** (`void-messages`): the dialog text, including in credit; the "back to" toast vs the "credit" toast at exactly ₱0.00 and below it; and "Void" never "delete" or "reverse" across the catalogue (C1, F19, F6, F15, M10). The screens are wired by A1, A4 and C2;
  - **the Manila month and date** (`dates.js`): 23:59:59 vs 00:00:00, and Dec 31 vs Jan 1 (G2, G6). G1 proves that `voidReceipt` uses the rule;
  - **the void stamp** (`void-stamp`): "VOID · {date} · {reason}", everything else equal to the issued file built from the same snapshot, the Manila stamp date, and 200 characters laid out without cutting (E1, E2, E8, C6);
  - **which control replaces "Void"** (`voidRules.voidActionFor`): the own-household note and the submitter note (J5, J11). This table also proves the "no Void shown" half of D1–D3 and N10 (finding 5);
  - **the shared payment row** (`payment-row`): "Void: {reason}" on both screens, and "Void · Made before you joined" with no reason, number or receipt control (P2, E10);
  - **the in-flight guard** (A5);
  - **whether the receipts note shows** (F17, F18, hosted by TC-09).
- **API (81).** What `voidReceipt`, the rules, the trigger, the jobs and the script decide:
  - **status, role and household refusals**, including the check order with nothing written (D1–D3, D5, J1–J4, J6, J7, J10, H6, N10);
  - **every client write refused** by Firestore and Storage rules (J8, J9, J12, J13);
  - **server reason limits** (C12; its positive control saves "  Dupli  " as "Dupli", the stored half of C18);
  - **stored effects:** `paidCentavos`, `balanceCentavos` and `openBills`; bills never written; `pendingCentavos` untouched; receipt fields; `voidedByName`; counter; gap-free run; reservation kept (A3, A9–A11, F9, F11–F13, P3, B1–B3, K1–K3);
  - **notifications and audit:** recipients split by `linkedAt`, board only, former members and board none, none on a refusal, never the reason in the log (A6–A8, A12, A13, A15–A19, D6, H15);
  - **repeat triggers and races:** N concurrent calls give one save, with a negative control (H1, H2, H3, H5, H9–H14);
  - **months:** `voidPeriod` and `monthlyTotals` on the injected clock, the closed-month refusal, and the stress race (G1, G3, G4, G5, D7);
  - **files and `getReceiptUrl`:** issued file kept, void file from a failed issued file, status reset, a later-linked member refused (E5, E9, E13, E16, F3, plus E7, E14 and E15 hosted by TC-13);
  - **the `reinstatePayment` script:** its entry function is called against the emulator. A script has no screen, and its promises are all stored state: one pending payment linked by `reinstatedFrom`, the original untouched, idempotent, refusing non-voided payments (N1, N2, N5–N9, N11, N13);
  - **fault injection:** a failed save writes nothing (L2);
  - **reconciliation** (P5) and **isolation** (F10, `exclusive`).
- **UI (44).** What only the browser shows or does:
  - **the dialog:** opens and voids (A1), toast from the save (A4), disabled button against click and keyboard (C2), hint tied with `aria-describedby` (C3), input stops at 200 (C7), backdrop and Escape (C9, C10), Cancel and focus (C11), paste (C17), "Void" last on the page (D4), reason kept after a refusal or a lost connection (G7, L1, L3), focus, label, counter, 44 px and the announced message (M1, M2, M5, M12);
  - **stale screens:** the conflict on a stale screen (H7); the same treasurer's second tab gets the success toast (H8, two-context);
  - **effects:** markup shown as text (C13); the treasurer's file buttons while preparing or failed (E17); the overdue warning and tile at once (F8 with P1); the pill not colour alone (M4); the two file buttons (M13); the notice opens Dues & Payments (P4);
  - **navigation:** M6–M9 and M11; M3 at 375 px (`mobile`);
  - **reinstatement screens:** no undo anywhere (N3), "Reinstated from" (N4), the household's view (N12, NG-4 held);
  - **hosted by siblings:** A14, E3, E4, E6, E11, E12, F4, H4, P6.

  **A4 stays UI.** The callable returning the committed balance is part of A3's API test. A4 proves that the toast shows that returned figure, which the Admin SDK compares with the stored balance. **H8 stays UI** because H3 already proves the server's same-caller result; only the browser shows which toast a stale tab gets. **C7 and C17 stay UI** because the cap on input is a browser property. C20's Unit test proves the counting the cap must use (finding 3).
- **Journey (1).** A2: S-TREAS voids R-93 through the dialog; U-CARLO's Dues & Payments shows "Void: ZZ Duplicate of R-90" and the balance at ₱1,800.00. It deliberately crosses A1, A3 and P2; it is the flow's one end-to-end check.
- **Manual (3).** X1–X3 charters, each time-boxed. X3 runs on the emulator with the injected clock.

### Unit scenarios for Dev

Dev writes these with the feature, and QE reviews them against this list. Paths follow SA-001 r3 §9 (`shared/domain/`, `web/src/features/<area>/`, `web/src/ui/`, `functions/src/<area>/`).

| Module (anticipated) | Cases | Seam it needs |
|---|---|---|
| `shared/domain/voidReason.js` | C4, C5, C8, C18, C20 | `normaliseVoidReason(raw)` (trim); `voidReasonLength(text)` (**one counting unit**, code points); `validateVoidReason(raw)` → `{ ok, value }`. **The same functions in the dialog and inside `voidReceipt`** |
| `shared/domain/ledger.js` (SA-001) | F1, F2, F5, F7, F14, F16 | `allocate({ bills, paidCentavos, openingCentavos })` → `{ balanceCentavos, openBills, perBill }`, oldest first. A void is `paidCentavos − amount` through the same function. Bills are input only |
| `shared/domain/dates.js` (SA-001) | G2, G6 | `manilaPeriod(instant)` → `YYYY-MM`; `manilaDate(instant)`. "Now" passed in; run in `TZ=Asia/Manila` and `TZ=UTC` |
| **new** `shared/domain/voidRules.js` | J5, J11 (and the "Void shown?" column for D1–D3, N10) | `voidActionFor({ caller, payment, household })` → `void` / `note-own-household` / `note-submitter` / `none`. Also `voidCheckOrder(...)` → the first refusal in role → own household → submitter → status (same voider: repeat-success; anyone else: conflict) → closed period. `voidReceipt` must call it (finding 4) |
| `web/src/features/payments/void-messages.js` | C1, F6, F15, F19, M10 | `voidDialogText({ orNo, amountCentavos, lot })` (never reads the balance); `voidSuccessMessage({ orNo, lot, balanceCentavos })` (> 0 and 0: "back to"; < 0: "credit"); the conflict and failure lines. M10 scans every void string (this module, TC-11's catalogue rows and the stamp) for "delete", "reverse" and "cancelled" |
| `web/src/features/payments/void-reason-field.js` | C14, C15, C16, C19 | `reasonFieldState(value, { blurred })` → `{ message, canSubmit, counterText }`, built on `voidReason.js` |
| `web/src/features/payments/void-controller.js` | A5 | Submit handler with an injected payments port: "Voiding…", disabled, one call while in flight, reason kept on failure |
| `functions/src/receipts/void-stamp.js` (REQ-013's PDF module) | E1, E2, E8, C6 | `buildVoidPdf(snapshot, { voidedAt, reason })` → bytes, with no Storage access; text extraction in the test. Same layout function as the issued file |
| `web/src/features/dues/payment-row.js` (REQ-015 r5 shared row; path aligned with TC-13 and TC-15) | P2, E10 | `paymentRow(payment, viewer)` → status text and receipt control. `isPreLink(payment, viewer)` compares `viewer.linkedAt` with the submission time. **One function, also used by the notify helper and `getReceiptUrl`** (finding 6) |
| `web/src/features/dues/receipts-note.js` (TC-09 hosts) | F17, F18 | `showReceiptsNote(householdSummary)`: true only once the lot has at least one voided payment. Depends on TC-09 NG-7 (data path) |

**Mutation check (owner standard, 2026-11-30).** Before any of these rows moves to Automated, QE runs a mutation pass on each module and records the score. **At least 85% of deliberate breaks must be caught.** The breaks QE expects the tests to catch:

- **`voidReason.js`:** 4/5/200/201 off by one; trim removed; `.length` in place of code points;
- **`ledger.js`:** newest-first in place of oldest-first; the void adding instead of subtracting; the credit sign flipped;
- **`dates.js`:** UTC in place of Manila; the 16:00 UTC edge;
- **`voidRules.js`:** two checks swapped; the same-voider branch dropped;
- **`void-messages.js`:** `<= 0` in place of `< 0` for the credit wording;
- **`void-reason-field.js`:** the message on input instead of on leaving the box;
- **`void-controller.js`:** the guard removed;
- **`void-stamp.js`:** the date taken from UTC;
- **`payment-row.js`:** `>` swapped with `>=` on `linkedAt`.

New-code coverage must be at least 80% (SonarQube, from Dev's `coverage/lcov.info`). A test with no assertion that can fail is a finding.

### Locator contract (asked of Dev)

TC-12's review-route hooks and TC-13's receipt hooks apply wherever this screen reuses them. New for the void:

| Screen | Element | Hook |
|---|---|---|
| Treasurer payment detail (review route `#/approvals/payments/{id}`) | Screen, status | `data-testid="screen-payment-review"`; `data-testid="payment-status"` with `data-status="pending \| approved \| rejected \| voided"` |
| | Void, note in its place | `data-action="void-payment"`; `data-testid="void-blocked-note"` with `data-reason="own-household \| submitter"` |
| | Void line, reinstated marker, back link | `data-testid="void-line"`, `data-testid="reinstated-from"`, `data-action="back-to-approvals"` |
| | File buttons | `data-action="download-void-copy"`, `data-action="download-original"` |
| Void dialog (14B) | Dialog, text, reason, hint, counter, message | `data-testid="void-dialog"`, `void-dialog-text`, `void-reason`, `void-reason-hint`, `void-reason-counter`, `error-void-reason` |
| | Void payment, Cancel, dialog error | `data-action="confirm-void"`, `data-action="cancel"`, `data-testid="void-dialog-error"` |
| Every screen | Toast | `data-testid="toast"` |
| Shared payment row (Dues & Payments, dashboard; TC-15 owns) | Row, status, receipt control | `data-testid="payment-row"` with `data-payment-id` and `data-status`; `data-testid="payment-row-status"`; `data-action="download-receipt"`, `data-testid="receipt-preparing"`, `data-testid="receipt-error"` |
| Statement (TC-09 owns) | Receipts note | `data-testid="receipts-note"` |
| Dashboard (TC-15 owns) | Tile, overdue warning | `data-testid="balance-tile"`, `data-testid="overdue-warning"` |
| Bell (TC-11 owns) | Notification | `data-testid="notification-item"` with `data-event` (`payment.voided`, `payment.voided.prelink`, `payment.voided.board`) |
| Activity log (TC-06 owns) | Type filter | `data-testid="activity-type-filter"` |

**Emulator-only test hooks** (Sol Arch and Dev, never deployed):

- the injectable server clock;
- pause, release and fail for the PDF trigger's issued and void renders;
- a `voidReceipt` fault point between its reads and its commit (L2, G5);
- a "close month" seed for `monthlyTotals`.

### Spec files

**New (planned, none written yet).** API specs are in `tests/specs/api/`, UI specs in `tests/specs/ui/`. Every write-capable spec opens with the environment guard and its `// Concurrency:` line.

| File | Layer | Cases |
|---|---|---|
| `api/void-receipt.spec.js` | API | A3, A9, A10, A11, C12, D1, D2, D3, L2, N10 |
| `api/void-notifications.spec.js` | API | A6, A7, A12, A13, A15, A16, A17, A19, H15 (reports TC-11-C10, C18, C19, C20) |
| `api/void-audit-log.spec.js` | API | A8, A18 (reports TC-06-H5, void half) |
| `api/void-numbering.spec.js` | API | B1, B2, B3, N2 |
| `api/void-ledger.spec.js` | API | F11 (+ P3), F12, F13, P5, F9 (runs last) (reports TC-15-L11 void half, TC-15-L9 void step) |
| `api/void-month.spec.js` | API | G1, G3, G4, G5, H9 (injected clock, TZ-2; G5's real race in a `@stress` describe, run before release, not per push) |
| `api/void-concurrency.spec.js` | API | H1, H2, H3, H5, H10, H11, H12, H13, H14 (reports TC-12-F12) |
| `api/void-roles-rules.spec.js` | API | H6, J1, J2, J3, J4, J6, J7, J8, J9, J10, J12, J13 |
| `api/void-deactivated.spec.js` | API | D5, D6, D7 |
| `api/void-receipt-files.spec.js` | API | E5, E9, E13, E16, F3 |
| `api/void-reference.spec.js` | API | K1, K2, K3, K4 (reports TC-12-E5 and the reservation half of TC-10-C5, C15) |
| `api/reinstate-payment.spec.js` | API | N1, N5, N6, N7, N8, N9, N11, N13 |
| `api/void-isolation.exclusive.spec.js` | API | F10 (`exclusive`: asserts nothing else in the project changed) |
| `ui/void-dialog.spec.js` | UI | A1, A4, C2, C3, C7, C9, C10, C11, C17, D4, G7, L1, L3, M1, M2, M5, M12 |
| `ui/void-stale-screens.spec.js` | UI | H7, H8 (two contexts) |
| `ui/void-effects.spec.js` | UI | C13, E17, F8 (+ P1), M4, M13, P4 (reports TC-15-L3) |
| `ui/void-navigation.spec.js` | UI | M6, M7, M8, M9, M11 |
| `ui/void-dialog-phone.spec.js` | UI (`mobile`) | M3 |
| `ui/reinstate-screens.spec.js` | UI | N3, N4, N12 |
| `ui/void-payment.journey.spec.js` | Journey | A2 |

**Run by a sibling plan's test** (one test, reporting both ids; the file name follows that plan's triage):

- **TC-13:** D15 (E3, E4), D10 (E6), D11 with D19 (E7), D13 (E11), D12 (E12), D17 (E14), K12 (E15);
- **TC-09:** R2 with R6 (F4), R1 (F17), R3 (F18), F2 (H4);
- **TC-11:** E11 (A14; TC-06-P10 retired to E11, PB-6);
- **TC-12:** I8 (P6).

**Smoke** (all read-only; "Void payment" is never pressed). TC-14 lists four items:

1. **`SMK-treasurer-void-dialog`**: the review route of an approved fixture payment shows "Void"; the dialog opens with the reason box, "0/200" and a disabled "Void payment"; Cancel closes it.
2. **`SMK-owner-void-row`**: Dues & Payments shows a seeded voided fixture payment as "Void: {reason}".
3. **`SMK-board-void-notice`**: a seeded board notice opens the Activity log filtered to Payments.
4. **`SMK-treasurer-void-files`**: a seeded voided payment shows "Receipt PDF (void copy)" and "Original as issued" (presence and enabled state only).

**Changed (when the real app exists):**

- `smoke.spec.js`: the four SMK rows above.
- `navigation.spec.js`: NAV-06 (Escape: the void dialog stays open once text is typed) and NAV-07 / NAV-08 (375 px, DEF-001) re-run on the dialog.
- Support:
  - fixtures as in TC-14's table, seeded per run on the emulator: HH-A … HH-M, the accounts, R-93 … R-102, and a voided-payment fixture for smoke;
  - helpers for the injected clock, render control, fault point and closed-month seed;
  - Admin SDK readers for `notifications`, `auditLog`, `monthlyTotals`, `counters/or` and Storage hashes;
  - `.env.example` with names only.

### Automation order (highest consequence first)

1. **Harness:**
   - the environment guard;
   - the emulator seed and fixtures;
   - the injectable server clock and render, fault and close-month hooks;
   - Admin SDK readers;
   - a two-context helper;
   - `.env.example`.
2. **Money can't be moved by the wrong hand:** J8, J9, J12, J13, J1–J4, J6, J7, J10, H6, C12, D1–D3.
3. **The void writes the right money once:**
   - A3, F11 (+ P3), F12, F13, A11, B1, B2, K2;
   - then H1, H2, H3, H10, H5, H11, H12, H9, H13, H14, H15.
4. **Privacy:**
   - A7, A13, A19, A18, E16;
   - TC-13's E7 and E14;
   - A6, A12, A15, A16, A17, D6.
5. **Unit domain (Dev, with the feature):** `voidReason`, `ledger`, `dates`, `voidRules`, `void-messages`, `void-reason-field`, `void-controller`, `void-stamp`, `payment-row`.
6. **Months and references:** G1, G3, G4, G5, D5, D7, K1, K3, K4.
7. **Files:** E5, E9, E13, F3, then the TC-13-hosted E-cases.
8. **Reinstatement:** N1, N5, N7, N8, N2, N6, N9, N11, N13, N10.
9. **UI and the Journey:** A2, A1, A4, C2, C3, C7, C9–C11, C17, D4, G7, L1, L3, H7, H8, F8 (+ P1), C13, E17, P4, N3, N4, N12, smoke.
10. **Navigation and usability:** M1–M9, M11–M13.
11. **Integrity sweeps:** F9, B3, P5, L2, then F10 (`exclusive`, last).
12. **Manual:** X1–X3.

### Implementation status

2026-12-07: **nothing automated.** Development is on hold, and `main` holds only the mock-ups. Every row is **Planned**, with its NG part held or *provisional* marker where one applies.

### Cross-plan overlaps

Each scenario is proven once. "Reports" means one test carries both ids. If a sibling's triage picked a different layer for a shared scenario, the lower layer wins.

**TC-14 hosts these:**

| TC-14 | Sibling | Why TC-14 |
|---|---|---|
| A6, A13, A12, A15 | TC-11-C10, C18, C19, C20 | `voidReceipt` writes them. TC-11's catalogue Unit test owns the on-screen text |
| A18 | TC-06-H5 (void half) | The writer's test proves no reason reaches `auditLog` |
| F8 (+ P1) | TC-15-L3 | Same scenario; TC-14's has the fixed clock and exact figures |
| F12 | TC-15-L11 (void half) | The approval half stays with TC-12 / TC-15 |
| F13 | TC-15-L9 (void step) | L9 keeps its billing, approval and correction steps |
| H5 | TC-12-F12 | Same race, with the `openBills` assertion |
| K1, K3 | TC-10-C5, C15 (reservation half) | TC-10 keeps the on-screen message under the field |
| K2 | TC-12-E5 | Same assertion |
| E10, P2 | TC-13-D18, TC-15-D17; TC-15-D5 and TC-09-E2 (row text) | One shared row formatter at Unit (`payment-row.js`) |

**A sibling hosts these:** E3, E4, E6, E7, E11, E12, E14, E15 (TC-13, which owns the homeowner row and `getReceiptUrl`; TC-14 owns the stamp and the void itself), F4, F17, F18, H4 (TC-09, which owns the statement and its note), A14 (TC-11-E11, also TC-06-P10), P6 (TC-12-I8).

**Related, not duplicates (both kept):**

- A8 (stored entry) vs TC-06-A36 (the sentence);
- B3 vs TC-13-H2 (approvals only);
- E16 vs TC-13-G3 (no void file);
- C13 vs TC-15-D18 (rejection reason);
- C6 vs TC-15-D19 (wrap at 375 px);
- H7 vs TC-12-F9 (approve on a voided payment);
- D7 vs TC-08 (inactive households skipped);
- M10 vs TC-09-N5;
- M11 vs TC-17 (staff not interrupted).

**Partial overlaps for the sibling triages to trim:**

- TC-13-D10's `receiptPdfStatus` read repeats E13: keep it in E13.
- TC-13-E8 and J13 both upload to `receipts/{orNo}/issued.pdf`: run one rules test reporting both.
- TC-15-L10's re-allocation rule is F2 at Unit: L10 should check only the dashboard display.
- TC-12-I12 renders the same `voidActionFor` output J5 and J11 prove.

### Findings for QA

These are QE's reading of v1.1, for QA to accept or reject. Apart from finding 1, QE didn't change any case.

1. **Six cases were missing the provisional tag.** E4, E9, E11, E15, E16 and E17 assert `void.pdf` or the void-file status, which SA-001 doesn't carry; E5, E7 and J13 already had the tag. QE added it, so 39 cases are provisional.
2. **Strike-through conflicts with TC-15.** A2's expected result and M4 call for a struck-through amount. TC-15-D5 says REQ-015 r5's copy no longer mentions striking through. It's one shared row, so it can only do one of the two. QE automates A2 and M4 as written, and `payment-row.test.js` (P2, E10) leaves styling alone. If the BA sides with REQ-015 r5, A2 and M4 need a QA edit. Please align TC-14 and TC-15.
3. **Character counting (C7, C16, C20).** HTML `maxlength` and JavaScript `.length` count UTF-16 units, so an emoji counts as 2. If the dialog caps by `maxlength` and the server counts code points, or the other way round, the counter, the button and the server can disagree. C20 is Unit on one `voidReasonLength`, and C7 / C17 prove that the browser cap uses it. Say so in REQ-014 or the coding standard.
4. **The check order should be a plain function** (`voidRules.voidCheckOrder`). D3, J3 and H9 stay API because each asserts nothing was written. If the order lives inline in the handler, the mutation check can't reach it.
5. **The status enumeration's "Void shown?" column is proven once, at Unit.** D1, D2, D3 and N10 each pair a server refusal (API, their layer) with "no Void on the screen". That screen half is a row in J5 / J11's `voidActionFor` table, not a second UI test. This is a split, not an overlap.
6. **One "made before you joined" test** (`isPreLink`) should serve the row, the notify helper and `getReceiptUrl` (A13, E10, E16, TC-11, TC-13). Three copies of the rule would drift.
7. **No case checks that the `reinstatePayment` script refuses a non-test target.** The Environment row says it runs only against the emulator or staging, but no case asserts it. QE suggests N14 (API): the script refuses a production project id and writes nothing.
8. **Simulating a lost reply (H3, H10, H14).** At API, the server can't tell a lost reply from a retry, so the test calls twice with the same caller after the first commit. The plan's assumption is marked on H3. The browser half (the toast after a retry) is H8.
9. **L2 needs a fault point.** "Nothing changed after a failed void" requires `voidReceipt` to fail after its reads and before its commit. That's an emulator-only hook, like TC-12-F13's. Without it, L2 proves only a network cut, which never reaches the server.
10. **C6's other halves.** C6 (Unit) proves the stamp lays out 200 characters. The history and dashboard wrap is TC-15-D19 (UI). A6's API test adds a 200-character variant so the stored notification parameter is shown to be uncut.
11. **F9 and F13 share one helper,** `expectLedgerConsistent(hh)`, on different fixtures. F13 is HH-A2's void. F9 sweeps every household touched in the run and runs last. Both are kept.
12. **E1 isn't blocked.** D5 gates go-live sign-off, not the build.

### For Sol Arch (and Dev)

- **39 cases wait on SA-001 follow-ups.** The fields are `voidPeriod`, `voidedByName`, the closed flag, `void.pdf` / `voidPdfStatus`, the `receiptPdfStatus` reset, `openBills` and its writers, `reinstatePayment` / `reinstatedFrom`, and the board notice. `openBills` and the board notice carry the most P1s (F13, H10, H11, H12, A12).
- **`shared/domain/` has to carry three more shared rules:**
  - `voidReason` (screen and server count alike);
  - `voidRules` (`voidActionFor`, `voidCheckOrder`);
  - `isPreLink`.

  If any of them lives inside a handler or a screen, that's a design finding: the Unit cases don't move up a layer.
- **The test-only server clock (ADR-005)** is needed by all 15 TZ-2 rows. It must be impossible to deploy.
- **H6 (role removed, token not refreshed).** If `voidReceipt` trusts the claim in a stale ID token, H6 fails. Say how a removed treasurer is refused before the token refreshes: revoked refresh tokens, or a role read in the transaction.
- **H11 depends on the billing run** recalculating `openBills` in a transaction on `households/{hh}` (S-MF-4).
- **Shape.** API 51% and UI 28% against the 70 / 20 / 10 target, for the reasons under *Shape*. QE sees nothing else that can move down without the shared rules above. If `voidRules` and `isPreLink` don't become plain functions, about six more cases climb to API.
- **The emulator-only hooks** listed under the locator contract: the render control, the fault point and the close-month seed.

### Cross-plan reconciliation (2026-12-07)

*Added when the six S3 triages (TC-12 to TC-17, run in parallel) were assembled. Where two triages claimed the same scenario, one test proves it; the rows in [COVERAGE-MAP.md](COVERAGE-MAP.md) carry the result. Layers are unchanged: a cross-reference keeps its own plan's layer, and its status names the test that proves it.*

- **E11 is reported by TC-13-D13's test** (receipt-void-files), as this triage proposed.
- **F8 (with P1) also reports TC-15-L3**, which becomes a cross-reference. **F12 and F13 keep the void step** of TC-15-L11 and TC-15-L9.
- **The payment row module is `web/src/features/dues/payment-row.js`**, shared with TC-13 and TC-15 (renamed from `web/src/ui/payment-row.js` in the Unit list above).
- **After S2 was merged (2026-12-13):** J12's notification half is proven by TC-11-F3 and F5 (S2's rules tests), so J12 asserts the audit-entry and `reinstatedFrom` halves. TC-06-A36 owns the void sentence; A8 proves only that the entry is written.

# TC-15: Homeowner dashboard (v1.2)

| | |
|---|---|
| Enhancement / fix | Enhancement: new screen (homeowner landing page: greeting, overdue warning, balance tile, last 3 payments, latest 3 announcements). **v1.1 adds** (REQ-015 r5): `openBills` recalculated from all bills and the household's paid total; the first-name rule and its fallback; which due date the tile shows ("Due" / "Was due"); every fully paid, credit and awaiting-approval combination; "Pay with QR" always shown; the alert counting overdue bills only; payment-row statuses with reasons and the "Made before you joined" rows; per-card error copy; `config/features` not read by people with no household. Also the announcement footer and live banner from REQ-016 r6 / REQ-017 r7. **v1.2 adds** (REQ-015 r6, R1 re-alignment): the overdue alert has no "notices" line in R1 (Q26, decision 5); guards can't read `config/features`, members need a non-empty `memberOf` list (Q27, decision 6, should-fix 6); `summariseOpenBills()` returns `openBills` and `oldestUnpaidDue`, a ₱0.00 (cancelled) bill is not an open bill, and REQ-046's writers join (REQ-046 decision 12); a cancelled overdue bill clears the alert and a correction updates the tile |
| Source | [REQ-015 Homeowner dashboard](../requirements/REQ-015-homeowner-dashboard.md), **r6** (v1.2; approved by the owner 2026-12-13, "Approve all (Recommended)": R1-BLOCKED-CASES-PROPOSALS Q26 and Q27, REQ-046 r3.1 follow-up; Sol Arch should-fix 6). Before v1.2: **r5** (gap answers G-1 to G-9, plus TC-12 G-2 and TC-14 G-12), on top of r4, which the owner **approved** on 2026-11-28 ("Approve all as shown"). Option A. Answers: [GAP-ANSWERS-TC-12-17](GAP-ANSWERS-TC-12-17.md) |
| Version | **v1.2** (file name unchanged) |
| Depends on / precedent | [REQ-009](../requirements/REQ-009-statement-of-account.md) r3 and **r5** (stored balance, one stored paid total, oldest bill first, overdue rule, credit, "Made before you joined" and r5's exception for one's own payments, "Rejected: / Void: {reason}" rows, "periods overdue" and "earlier balance" wording), [REQ-010](../requirements/REQ-010-submit-qr-payment.md) (pending payments, "Pay with QR", QR not set up), [REQ-011](../requirements/REQ-011-in-app-notifications.md) (bell, lazy list), [REQ-012](../requirements/REQ-012-approve-or-reject-a-payment.md) r7 (rejection reason on the payment, `paidCentavos`, G-2), [REQ-013](../requirements/REQ-013-official-receipt-pdf.md) (receipt button states, sale rule), [REQ-014](../requirements/REQ-014-void-an-approved-payment.md) r7 (void lowers the paid total; "Void: {reason}", G-12; pre-link "Void · Made before you joined", G-8), [REQ-016](../requirements/REQ-016-post-an-announcement.md) r6 (card query, payment-account footer on the dashboard card, live banner, decision 8 b) / [REQ-017](../requirements/REQ-017-important-announcement-on-sign-in.md) r7 (pop-up before the dashboard, order of blocking screens), [REQ-001](../requirements/REQ-001-sign-in.md) / [REQ-004](../requirements/REQ-004-invite-and-link.md) (land on the dashboard; not-linked screen; decision 9 c: no linked member in an inactive lot), [REQ-002](../requirements/REQ-002-roles-and-permissions.md) ("My household" view), [REQ-007](../requirements/REQ-007-dues-and-payment-settings.md) (QR set up or not), [REQ-046](../requirements/REQ-046-adjust-or-cancel-a-bill.md) (bill corrections change the balance) |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (Open: no viewport meta, so the one-column phone layout never applies; the dashboard is phone-first, see TC-15-K1). No other defect in the area |
| App version | **Anticipated.** No application code exists. Approved UX: screens 15A–15E of [req-012-017-mockup.html](../mockups/req-012-017-mockup.html). **15F is Option B, not approved, not planned.** The mock-up dashboard's booking, request and vehicle tiles and its sideways-scrolling payments table are not expected. Where r5's copy of record differs from the mock-up ("Was due", reasons on payment rows, per-card errors), this plan follows the copy of record. **(v1.2)** The mock-up's overdue alert (`req-012-017-mockup.html` line 558) still shows "Please settle your balance to avoid further notices."; REQ-015 r6 removes it for R1, and this plan follows r6 |
| Source files / functions touched (anticipated) | Dashboard route and view; shared payment-row component (with Dues & Payments); `shared/domain/aging.js` (shared with REQ-009, REQ-018, REQ-034); `shared/domain/ledger.js` (recalculates `openBills` in `decidePayment`, `voidReceipt`, the billing run and REQ-046 corrections); first-name helper (with the REQ-017 pop-up); shared announcement fetch (with REQ-016 banner and REQ-017 pop-up) and the card query; `config/features` read; `households/{id}` live listener (`balanceCentavos`, `pendingCentavos`, `openBills`); Firestore rules for `households`, `payments`, `announcements`, `config/features` (**v1.2:** members with a non-empty `memberOf/{uid}.householdIds`, or staff with role admin, treasurer or board; guards refused unless members); **(v1.2)** `summariseOpenBills()` in `shared/domain/ledger.js`, returning `openBills` and `oldestUnpaidDue`, called by the billing worker and `billHousehold`, `commitOpeningBalances`, `decidePayment`, `voidReceipt`, `adjustBill` and REQ-046's bulk worker (through `applyCorrectionInTx()`) |
| Architecture | SA-001 r3 **Final** (§4.2 `households` totals including `paidCentavos`, §4.4 item 1, §7, R-11, R-16; `shared/domain/ledger.js` and `aging.js` are listed). Re-checked for v1.1: `paidCentavos`, `ledger.js` and `aging.js` **are** in SA-001, so cases about them carry no provisional tag. `openBills`, `config/features` and `memberOf/{uid}` are **still not in SA-001**: cases asserting them at data or rules level are tagged **Provisional — SA-001 follow-up** |
| Environment | **Firebase Emulator Suite or `hoa-portal-staging` only. Never production.** "Today" for the overdue warning and the tile's date comes from the **phone's clock** (REQ-015 Out of scope), so the midnight cases set the browser clock (Playwright clock) rather than the server clock (Staging note). **Fixed clock (v1.1, owner rule 2026-11-30):** every case runs on a fixed test clock, by default **Nov 15, 2026 09:00 Asia/Manila**, with fixtures seeded against it; no case depends on today's real date. Every case whose result depends on the date is tagged **TZ×2**. Both brands (Greenfield Homes HOA, Gentri Heights HOA) |
| Author / date | QA, 2026-11-28 (v1); QA, 2026-11-29 (v1.1); peer-review fixes and the owner's 2026-11-30 test rules applied 2026-12-07; QA, 2026-12-13 (v1.2, R1 re-alignment) |
| Status | **v1.2 approved by the owner, 2026-12-13 ("Approve, send gaps"), R1 re-alignment.** Ready for QE triage of the new and rewritten cases (Layer `TBD — QE`); the new BA gaps are sent to the BA and are not decided by this approval See "Re-alignment (2026-12-13)" near the end. Before: **v1.1 approved** by the owner, 2026-12-07 ("Approve all six"). Drafted by QA 2026-11-29; peer review (and Sol Arch review for TC-12 to TC-14) applied 2026-12-07. Ready for QE triage; the NG-n gaps are not decided by this approval. History: v1 (against REQ-015 r4) was approved by the owner, 2026-11-28 ("Approve, send gaps"); not yet QE-triaged. |

**Tags used on cases**

- **Provisional — SA-001 follow-up**: asserts `openBills`, `config/features` or `memberOf` at data or rules level before SA-001 carries them.
- **Blocked — D2**: penalties and grace period (board). The dashboard follows the statement, so a D2 answer changes what "overdue" means for the C-block; cases are written for R1's "no grace period, overdue the day after the due date".
- ~~**Blocked — owner question**~~ (retired in v1.2): answered by R1-BLOCKED Q26 and REQ-015 r6 decision 5: no "notices" line in R1.
- **(v1.1: r5, G-n)**: the expected result now follows r5's answer to v1 gap G-n; the gap tag is gone.
- **(v1.1: new)**: case added in v1.1.
- **NG-n** (v1.1): one part of the expected result depends on a new gap for the BA (listed at the end). The case says which part; everything else in it is runnable.
- **Staging note**: browser clock control, network throttling, two sessions, admin SDK.
- **TZ×2** (v1.1, owner rule 2026-11-30): run on the fixed test clock (never today's real date), twice: with the browser time zone set to **Asia/Manila** and to **America/Los_Angeles**. The expected result is the same in both runs, because "today" is the Manila date of the device's instant, whatever zone the browser is set to. C5 adds Pacific/Kiritimati for its second instant.
- **Retired in v1.1**: kept for the record with the reason; the id is never reused. One case is retired (C7, a duplicate; see the change log).

---

## Roles and what crosses between them

The dashboard only reads, but every figure on it is written by another role. The register traces each one back.

| Role | In this feature |
|---|---|
| **Homeowner** (member of a household) | Sees the dashboard for their own household only |
| **Staff who is also a homeowner** | Sees it under "My household" (REQ-002 switch); the staff view shows no homeowner dashboard |
| **Treasurer** | Writes the figures (approve, reject with a reason, void with a reason); doesn't read this screen as staff |
| **Admin office staff** | Posts announcements; changes the owner on file; doesn't read this screen as staff |
| **Signed-in person with no household**, **guard**, **board** (no household) | No homeowner dashboard. A person with no household doesn't read `config/features` either (r5, G-9) |
| **Developer** | Sets `config/features` per project |

### Test fixtures (invented; QE maps them to `.env`)

| Fixture | Lot | Member | State |
|---|---|---|---|
| **HH-B** "ZZ Test Household B" | Blk 4 Lot 12 | U-JUAN (account name **"ZZJuan Dela Cruz"**, v1.1) | Owes November 2026, ₱1,800.00, due Nov 30, 2026 |
| **HH-C** "ZZ Test Household C" | Blk 6 Lot 4 | U-ROBERTO | September and October 2026 unpaid, ₱1,800.00 each (due Sep 30 and Oct 31), ₱3,600.00, both overdue; nothing current |
| **HH-M** "ZZ Test Household M" | Blk 5 Lot 1 | U-MARIA | Balance ₱0.00, all bills paid |
| **HH-CR** "ZZ Test Household CR" | Blk 4 Lot 14 | U-JUAN-CR | ₱200.00 credit |
| **HH-A** "ZZ Test Household A" | Blk 2 Lot 7 | U-CARLO, U-ANA | Owes ₱1,800.00; ₱1,800.00 pending approval. 5 payments, **newest first** (peer review MF-1): 1 pending ₱1,800.00 · 2 approved, receipt preparing · 3 approved, receipt ready · 4 rejected · 5 voided. The dashboard's 3 newest are therefore pending, approved preparing, approved ready |
| **HH-A2** "ZZ Test Household A2" (v1.1, MF-1) | Blk 2 Lot 9 | U-CARLA (account name "ZZCarla Reyes") | Owes ₱1,800.00, nothing pending. Exactly 3 payments, **newest first**: 1 rejected "ZZ Screenshot is unreadable" · 2 voided "ZZ Duplicate of OR-00090" · 3 approved OR-00093, receipt ready (REQ-015's "Rejected and void" scenario) |
| **HH-N** "ZZ Test Household N" | Blk 1 Lot 1 | U-NEWLY | Newly linked; no bills, no payments |
| **HH-P** "ZZ Test Household P" | Blk 3 Lot 3 | U-PART | October 2026 partly paid (₱800.00 outstanding, due Oct 31, overdue) and November 2026 unpaid (₱1,800.00, due Nov 30), not yet due |
| **HH-OB** "ZZ Imported Household" | Blk 9 Lot 9 | U-OB | Opening balance owed, imported (R-8), past due, no billing run yet |
| **HH-OC** "ZZ Imported Credit Household" (v1.1) | Blk 9 Lot 10 | U-OC | ₱1,200.00 opening credit from before the portal, no bills |
| **HH-T** "ZZ Test Household T" | Blk 9 Lot 3 | S-TREAS-HO | Treasurer's own household |
| **HH-S1** "ZZ Sold Household S1" (v1.1, MF-1; replaces "HH-A after sale") | Blk 7 Lot 1 | U-BEN, linked Nov 10, 2026 after a sale | Bills from before and after the sale. 3 payments, all **made before he joined**, newest first: 1 approved (Nov 8, receipt ready) · 2 rejected "ZZ Amount does not match" (Nov 6) · 3 voided "ZZ Entered twice" (Nov 4) |
| **HH-CX** "ZZ Cancelled Bill Household" (v1.2) | Blk 4 Lot 6 | U-CX (account name "ZZCora Ramos") | Owes only November 2026, ₱1,800.00, due Nov 30, 2026; at the clock Dec 5, 2026 09:00 Manila it is overdue. The treasurer cancels it with reason "Billed in error" (REQ-046) in L12 |
| **HH-S2** "ZZ Sold Household S2" (v1.1, MF-1) | Blk 7 Lot 2 | U-BEA, linked Nov 10, 2026 after a sale | 3 payments, newest first: 1 approved after she joined (Nov 12, receipt ready) · 2 pending, made before she joined (Nov 9) · 3 approved, made before she joined (Nov 5) |

Each case states which of its household's 3 newest payments it needs; a case that writes a payment (D12, D18, L1, L2) runs after the read-only cases on that household or on a fresh seed.

| Account | Notes |
|---|---|
| U-STRANGER | Signed in, no household, no role |
| S-ADMIN (no household), S-BOARD, S-GUARD, S-TREAS-HO | Staff roles |
| S-ADMIN-X (v1.2 review fix SA-17) | Admin office member removed by `setRole` (`staff/{uid}` gone) whose old ID token still says `admin`; no household |
| S-GUARD-HO (v1.2) | Guard who is also linked to HH-B (REQ-015 r6's "Lito"): reads `config/features` as a member |
| U-EMPTY (v1.2) | Signed in; was removed from every household, so `memberOf/{uid}` exists with an **empty** `householdIds` list (should-fix 6) |
| S-TREAS (v1.1) | Treasurer with no household (writes approvals, rejections, voids; G2) |
| U-ANA (v1.1) | Second member of HH-A (H8); in D21 she was removed and linked again |
| U-NONAME | Member of HH-M whose account was made with Google and whose Google profile had no name, so `users/{uid}.name` is empty (v1.1: r5, G-1) |

"Today" is the **Manila date** of the fixed test clock (default Nov 15, 2026 09:00 Manila); fixture states above hold at that clock, and a case that needs another instant sets it in its Setup. Never today's real date. **Fixture names (v1.1):** the greeting uses the **first word** of the account name (r5, G-1), so test account names put the prefix inside the first word ("ZZJuan Dela Cruz"), never as a word of its own ("ZZ Juan" would greet "ZZ").

### Round-trip register

One row per figure or item. **(v1.1)** marks a row added or changed for r5.

| # | Figure / item on the dashboard | Written where, by whom | Read back here, by whom | Cases |
|---|---|---|---|---|
| 1 | First name in "Welcome back, {first name}"; "Welcome back" when there is no name (v1.1) | `users/{uid}.name` by the person at sign-up, or from the Google profile (REQ-001); the dashboard takes the first word | Homeowner: dashboard heading. Also the REQ-017 pop-up (TC-17) | A1, A2, A7 |
| 2 | Lot "{lot}" and HOA name | `households/{id}` by the office (REQ-003); HOA name per brand | Homeowner | A1 |
| 3 | Balance (`balanceCentavos`; negative = credit) | Billing run (REQ-008), `decidePayment` (REQ-012), `voidReceipt` (REQ-014), bill corrections (REQ-046) | Balance tile; must equal the statement (REQ-009) | B1–B4, B10, L1–L5, L7, L8, L10 |
| 4 | **`paidCentavos`** (household total of approved dues payments) (v1.1) | `decidePayment` raises it on approve; `voidReceipt` lowers it (REQ-012 r7 G-2, REQ-014 r7 G-1) | **Deliberately not shown** on the dashboard; read back through rows 3 and 5 (each writer recalculates them from it) and on the statement's per-period "paid" | L7–L11 |
| 5 | `openBills` `[{period, dueDate, outstandingCentavos}]`, **recalculated in full from all bills and `paidCentavos` with `ledger.js` by each writer; no per-bill paid amount; bills never written by `decidePayment` or `voidReceipt`** (v1.1); **(v1.2)** built by `summariseOpenBills()`; a bill whose due is ₱0.00 (cancelled) is not an open bill | Billing run and `billHousehold`, `decidePayment`, `voidReceipt`, REQ-046 corrections (`adjustBill`, bulk worker), opening-balance import (R-8) | Read through `aging.js` against Manila today into rows 6 and 7 | C16, L9, L11, L12, L13, L15 |
| 5a | **`oldestUnpaidDue`** (v1.2, REQ-046 decision 12): `openBills[0].dueDate` or null, returned by the same `summariseOpenBills()` call | Same writers as row 5, same transaction | **Deliberately not read by this screen** (REQ-015 r6: "REQ-018 (R2) reads it first"); proven at Unit here and at data level by each writer's plan (TC-12-C32, TC-14-F22, TC-46) | L13, L14, L15 |
| 6 | Overdue alert "{n} month(s) overdue · {amount}": **overdue bills only** (v1.1: r5, G-6) | Derived from row 5 on read | Overdue warning, homeowner | C1–C6, C8, C14, C18–C21, B18 |
| 7 | Tile date: **"Due {earliest due date among open bills not yet due}"**, or **"Was due {earliest unpaid due date}"** when every open bill is overdue (v1.1: r5, G-2) | Derived from row 5 on read | Balance tile, homeowner | B1, B9, B16, C4, C18–C21 |
| 8 | "{amount} awaiting approval" (`pendingCentavos`), shown with any tile state (v1.1: r5, G-3) | `submitPayment` adds; `decidePayment` subtracts on approve and reject; void doesn't touch | Balance tile | B5–B8, B17, B18, L2 |
| 9 | Recent payments (3 newest `payments`): date, amount, status word, OR number, receipt state (`receiptPdfStatus`) | REQ-010, REQ-012, REQ-013, REQ-014 | Recent payments card (shared row, same words as Dues & Payments) | D1–D15, D21 |
| 10 | **Rejection reason and void reason** on the payment row: "Rejected: {reason}", "Void: {reason}" (v1.1: r5, G-7; TC-14 G-12) | Treasurer in the reject dialog (REQ-012, stored on `payments/{id}`, TC-12 G-1) and the void dialog (REQ-014, `voidReason`) | Homeowner: dashboard card and Dues & Payments. **Deliberately hidden** on "Made before you joined" rows (screen only; a direct read still returns it, accepted by REQ-010 decision 7, DPO to confirm) | D4, D5, D13, D16–D20 |
| 11 | **"Made before you joined"** label (payment `submittedAt` before the viewer's `members.linkedAt`) (v1.1) | Derived on read from REQ-010's `submittedAt` and REQ-004's `linkedAt` | Homeowner linked after a sale: status and the label only, no reason, no OR number, no "Receipt PDF". Never on the viewer's own payments (REQ-009 r5, G-2) | D10, D15–D17, D21 |
| 12 | Announcements (3 newest live) | Staff (REQ-016) | Announcements card | E1–E7, E9 |
| 13 | **Payment-account footer** "The HOA never changes its payment account by announcement. Pay only through Pay with QR." (v1.1, REQ-016 decision 7) | Not stored: drawn by the portal | Under every announcement on the dashboard card, homeowner | E8 |
| 14 | `config/features` (v1.1: read by members and staff only, never by a person with no household; **v1.2:** staff means admin, treasurer or board; guards refused unless members; an empty `memberOf` list is not a member) | Developer | Which tiles appear | G1–G8 |
| 15 | "No dues billed yet" vs "You are fully paid" vs "₱x credit" (**credit wins over "No dues billed yet"**, v1.1: r5, G-4) | Derived from the bills existing or not and the balance's sign | Balance tile | B2, B3, B4, B15, B20 |
| 16 | **QR set up** (v1.1: "Pay with QR" always shown unless the QR isn't set up, r5 G-5) | Payment settings (REQ-007), by staff | "Pay with QR" on the tile, homeowner | B2–B4, B19 |

No read-back cell is empty; rows 4 and 10 (pre-link) are deliberately not shown, as stated.

### Balance tile: state enumeration

One row per combination the tile can be in; each needs its own case because two can look alike. **(v1.1)** marks a row added or changed for r5. Every row also shows "Pay with QR" unless the QR isn't set up (row 13).

| # | Balance | Open bills | Pending | Tile shows | Case |
|---|---|---|---|---|---|
| 1 | > 0 | none overdue | none | "₱x" · "Due {earliest not-yet-due date}" · Pay with QR | B1, B16 |
| 2 | > 0 | some overdue, some not yet due (v1.1) | none | Warning (overdue bills only) above; "₱x" (full balance) · "Due {earliest not-yet-due date}" | C18, C6, B9 |
| 3 | > 0 | **all overdue** (v1.1) | none | Warning above; "₱x" · "Was due {earliest unpaid due date}" | C19, C20, C21 |
| 4 | > 0 | any | > 0 | "₱x" · its date line · "₱y awaiting approval" | B5, B6 |
| 5 | > 0 | all overdue (v1.1) | > 0 | Warning **still shown** (pending doesn't lower it) · "Was due {date}" · "₱y awaiting approval" | B18 |
| 6 | 0 | none (bills exist) | none | "₱0.00" · "You are fully paid", no warning, no date line · Pay with QR (v1.1) | B2 |
| 7 | 0 | none (bills exist) | > 0 | "₱0.00" · "You are fully paid" · "₱y awaiting approval" (v1.1: r5, G-3) | B7 |
| 8 | < 0 (credit) | none | none | "₱0.00" · "₱x credit" · Pay with QR (v1.1) | B3 |
| 9 | < 0 | none | > 0 | "₱0.00" · "₱x credit" · "₱y awaiting approval" | B8 |
| 10 | 0 | **no bills ever** | none | "₱0.00" · "No dues billed yet" · Pay with QR (v1.1) | B4 |
| 11 | 0 | no bills ever (v1.1) | > 0 | "₱0.00" · "No dues billed yet" · "₱y awaiting approval" | B17 |
| 12 | < 0 (opening credit) | no bills ever | none | "₱0.00" · "₱x credit"; **not** "No dues billed yet" (v1.1: r5, G-4) | B15 |
| 12a | > 0 | **opening balance only, overdue**, no bills ever (v1.1, peer review MF-2) | none | Warning above; "₱x" · "Was due {opening balance's due date}"; **never** "No dues billed yet" | B20, C16 |
| 13 | any | any | any | QR not set up: no "Pay with QR" (v1.1; what replaces it: NG-3) | B19 |
| 14 | any | any | any | Lot inactive: **not reachable** for a linked member (REQ-004 decision 9 c refuses deactivation while anyone is linked), so not tested here (v1.1) | — |
| 15 | load failed | — | — | Error text and "Try again", no figure | F2 |
| 16 | ≤ 0 | any outstanding open bill | any | **Impossible** (v1.1, peer review): credit and payments go to the oldest bills first, so a balance of zero or less leaves no outstanding bill. C8 tests the move into credit instead | — |
| 17 | > 0 | **no open bills** | any | **Impossible in normal operation** (v1.1, peer review): reachable only through a stored-data mismatch (B11). The tile shows the stored figure; the date line isn't defined for this state and isn't asserted | B11 |

### Recent payments: status enumeration (v1.1)

One row per status the shared payment row can show, for a payment made after the viewer joined and for one made before. Copy from r5's copy of record (G-7) and REQ-014 r7 (G-8, G-12).

| Status | Made after the viewer joined | Made before the viewer joined ("Made before you joined") | Cases |
|---|---|---|---|
| Pending | "Pending approval"; no receipt control | "Pending approval · Made before you joined"; no receipt control | D3, D15 |
| Approved, receipt being made | "Approved · {OR no.}"; disabled "Preparing receipt…" | "Approved · Made before you joined"; no OR number, no receipt control | D6, D10 |
| Approved, receipt ready | "Approved · {OR no.}"; "Receipt PDF" | as above | D2, D10 |
| Approved, receipt failed | The shared row's failure state (TC-13 G-9 answer) | as above | D14 |
| Rejected | "Rejected: {reason}"; no receipt control | "Rejected · Made before you joined"; **no reason** | D4, D16 |
| Voided | "Void: {reason}"; "Receipt PDF" gives the VOID-stamped copy once ready | "Void · Made before you joined"; **no reason**, no receipt control | D5, D17 |

---

## Test plan

### 1. Smoke

The standing smoke pass already opens the mock-up's homeowner dashboard (SMK-owner-*). This change **replaces** its contents. **Smoke changes for QE** (unchanged in v1.1, except that item 1 now holds for every fixture, because "Pay with QR" always shows):

1. A homeowner fixture lands on the dashboard after sign-in and sees "Welcome back", the balance tile with a figure and "Pay with QR", "Recent payments" and "Announcements" (no page error).
2. The dashboard shows **no** "Next booking", "Open requests" or "Vehicles" tile (the mock-up's SMK assumptions about those tiles must be dropped).

### 2. Acceptance

Every REQ-015 r5 Gherkin scenario maps to at least one case. **(v1.1)** marks scenarios added in r5.

| REQ-015 scenario | Cases |
|---|---|
| An account with an amount due | A1, B1 |
| An account with overdue dues (**r6 changed**: no second line about notices, decision 5) | C1, C10 |
| The overdue alert counts overdue bills only; the tile shows the next due date (v1.1) | C18, C6, B9 |
| Everything owed is overdue (v1.1) | C19, C21 |
| A fully paid account | B2 |
| Fully paid with a payment waiting (v1.1) | B7 |
| A credit | B3 |
| Credit from before the portal and nothing billed yet (v1.1) | B15 |
| No name on the account (v1.1) | A2 |
| A payment waiting for approval | B5, D3 |
| The dashboard agrees with the statement | B10, B11 |
| Recent payments | D1, D2, D7 |
| Rejected and void payments show their reason (v1.1) | D4, D5, D13 |
| Nothing billed yet | B4, D8 |
| Only tiles for released features | G1 |
| No announcements | E2 |
| Loading | F1 |
| The balance can't load | F2 |
| The payments or announcements card can't load (v1.1) | F4, F5 |
| A person with no household doesn't reach the dashboard (v1.1) | H6, G3, G4 |
| A bill falls due overnight | C3, C4, C5 |
| A new owner after a sale | D10, B12 |
| **(v1.2, r6)** Who can read the released-features settings (decision 6, Q27) | G5, G6, G7, G3 |
| **(v1.2, r6)** A cancelled overdue bill clears the alert (REQ-046) | L12 |
| **(v1.2, r6)** A correction updates the tile (REQ-046) | L4 |

**(v1.2)** Not Gherkin but in r6 Data changes: `summariseOpenBills()` returns `oldestUnpaidDue` (L13, L14) and leaves out a ₱0.00 bill (L15).

### 3. Regression

- **Shared aging helper (`aging.js`)** with the statement (REQ-009), delinquency (REQ-018, R2) and booking pause (REQ-034, R3). Any fix here moves "overdue" and now also the tile's "Due" / "Was due" date on every screen: re-run TC-09's overdue and midnight cases alongside the C-block.
- **(v1.1) Shared ledger recalculation (`ledger.js`)**: `decidePayment`, `voidReceipt`, the billing run and REQ-046 corrections each rebuild `openBills` from all bills and `paidCentavos`. A writer that "patches" one entry instead of recalculating would leave the alert or the date wrong after a partial payment or a void. Re-run TC-12's approve cases (partial and over-payment), TC-14's void cases (TC-14-F8), TC-08 billing run and TC-46 corrections with L7–L11.
- **Shared payment row** with Dues & Payments: re-run TC-10's history cases, TC-12's rejection-reason row, TC-13's receipt-state and sale-rule cases, TC-14-P2 and TC-14's "Void: {reason}" / "Void · Made before you joined" rows, TC-09's "Made before you joined" rows. (v1.1) Reasons now cross from a staff dialog onto a homeowner screen: escaping and privacy (D18, D20).
- **Shared announcement fetch** with the banner and pop-up: re-run TC-16's banner cases (including the live banner, decision 8 b, and the payment-account footer, decision 7) and TC-17's pop-up cases (order of blocking screens, REQ-017 r6); a fetch error must not blank the dashboard.
- **First-name helper** (v1.1) shared with the REQ-017 pop-up: re-run TC-17's greeting/heading case if the pop-up uses it.
- **Landing route** after sign-in and invite redemption (REQ-001, REQ-004): re-run TC-01's post-sign-in landing, TC-04's "lands on the dashboard" (C5, F3) and the not-linked screen for people with no household.
- **Role switch** (REQ-002 / TC-02): "My household" for staff who are homeowners.
- **Writers of the figures**: TC-08 billing run, TC-12 approve/reject, TC-14 void, TC-46 bill correction: each must refresh the tile (L-block).
- **(v1.1) `config/features` and `memberOf` rules**: TC-16-J9 / J10 / J13 (members read via `memberOf`; back-fill) alongside G3–G5. The same document also holds `emailInvites` (REQ-004, Sol Arch answer 15), so a rules or shape change here must re-run TC-04's email-invite switch cases (register row 26 and the step-1 server-guard cases that set `config/features.emailInvites` off).
- **(v1.1) Payment settings (REQ-007)**: switching the QR off hides "Pay with QR" here as well as on Dues & Payments (TC-07, TC-10's QR-not-set-up case) with B19.
- **(v1.2) `summariseOpenBills()`** is the one helper for six writers. This plan owns the helper's own cases (L13 to L15); each writer's plan owns its wiring: TC-12-C32/C33 (approval), TC-14-F22/F23 (void), TC-08 (billing run, `billHousehold`, opening load), TC-46 (`adjustBill`, bulk worker). A change to the helper re-runs all of them. A writer that leaves a ₱0.00 bill in `openBills` shows a cancelled bill as overdue here (L12) and, in R2, in the delinquent list.
- **(v1.2) `config/features` read rule** narrowed to a role list: re-run TC-04's email-invite switch reads (same document) as admin and treasurer, and TC-16's `memberOf` cases (an empty list must not count as a member).

**Existing specs and screens QE should re-run:** `smoke.spec.js` SMK-owner-nav and SMK-owner-dashboard (update for removed tiles), `navigation.spec.js` NAV-01 (opens as homeowner on the dashboard), NAV-05 (important pop-up on load), NAV-07 / NAV-08 (375 px, DEF-001); TC-01, TC-04, TC-07 (QR setting), TC-08 to TC-14, TC-16, TC-17, TC-46.

**Not affected:** staff screens (Approvals, Homeowners directory, Settings other than the QR), the guard app, invite slips and email.

### Known failure patterns, checked

**(v1.1)** marks rows whose cases changed.

| Pattern | Applies? | Cases |
|---|---|---|
| Copy promises what the code doesn't do | Yes: "You are fully paid" (also with a payment waiting), "awaiting approval", "Was due", "Pay with QR" when the QR isn't set up (v1.1); **(v1.2)** no promise of "further notices" while R1 sends none (C10) | B2, B5, B7, B19, C10, C19 |
| A value written for one role, never shown back | Yes: every figure here is written by staff or functions; (v1.1) rejection and void reasons typed by the treasurer read back on the homeowner card | Register; D4, D5 |
| Status-gated rule checked for one transition only | Yes: payment statuses × made before / after joining (v1.1 enumeration); tile states | Both enumerations; D2–D6, D10, D14–D17 |
| Same concept, different word on another screen | Yes: "Balance due", "credit", "awaiting approval", "overdue", status words and reasons vs Dues & Payments; (v1.1) dashboard "months overdue" vs statement "periods overdue" (NG-2); announcements load-failure wording vs the Announcements page (NG-7) | D13, K6, C14, F4 |
| Dates computed in UTC where the user means local | **Yes, the main risk**: overdue at Manila midnight (16:00 UTC), month and year end; (v1.1) the "Due" → "Was due" switch at the same instant | C3–C5, C17, C20 |
| A derived figure doesn't refresh after a related write | **Yes**: balance, pending, overdue, tile date after approve, reject, void, correction, billing run; (v1.1) partial approvals and voids re-allocated from the total | L1–L5, L7–L10, C9 |
| Zero and "not set" look the same | **Yes**: **(v1.2)** a bill cancelled to ₱0.00 reads "You are fully paid", not "No dues billed yet" and not overdue (L12, L15); `oldestUnpaidDue` null vs a date (L14); an empty `memberOf` list vs no document (G7); ₱0.00 fully paid vs no dues billed vs opening credit; no payments vs payments failed to load; no announcements vs announcements failed; error vs ₱0.00; (v1.1) no name vs blank name | B2, B4, B15, D8, F2, F4, F5, A2 |
| A write silently refused by security rules | Read-only screen; `config/features` client write; (v1.1) a no-household read refused explicitly; **(v1.2)** a guard's read refused explicitly | G2, G3, G5, G7 |
| Double-tap / two devices create duplicates | n/a: no writes (Pay with QR and Receipt PDF are covered by TC-10 and TC-13) | — |
| Stale reference | Yes: a payment approved or voided while the dashboard is open; an announcement deleted while it is open (NG-1 for the card) | L1, L3, E4 |
| Backdrop click loses work or leaves stale state | n/a: no modal with input on this screen | — |
| A modal appearing mid-flow blocks the next action | Yes: the REQ-017 pop-up shows before the dashboard, after the privacy notice (v1.1) | J5 |
| Assumed SDK/network behaviour baked into a case | Yes: offline cache may show last figures rather than an error | F2 (assumption marked) |
| Data leaking across households or roles | Yes: household document readable by all members; previous owner's data; (v1.1) previous owner's rejection and void reasons | H1, H2, H8, D16, D17, D20 |

### Scenario list by mandatory type

- **Negative** (v1.2 adds: guard read of `config/features`, G5; empty `memberOf`, G7; a cancelled bill isn't overdue, L12): other household's figures; no household; guard; staff without household; balance, payments or announcements fail to load; `config/features` write and no-household read; QR not set up; previous owner's reasons. H-block, F2, F4, F5, G2–G4, B19, D16, D17, D20.
- **Boundary** (v1.2 adds: the only open bill cancelled to ₱0.00, L12, L15; nothing open → `oldestUnpaidDue` null, L14; guard who is also a member, G6): 23:59:59 vs 00:00:00 Manila on the due date ("Due" → "Was due" and the warning); Dec 31 → Jan 1; exactly 1 month overdue; partly paid overdue month, also as the earliest unpaid bill; overdue plus not-yet-due; every bill overdue; two not-yet-due bills; 0, 1, 2, 3 and 5 payments; balance exactly ₱0.00 vs −₱0.01 credit; pending equal to and greater than the balance; pending with no bills; opening credit with no bills; a one-word, an empty and a space-padded name; a 200-character reason. C2–C6, C17–C21, B20, D1, D11, D19, B2, B3, B6, B15–B17, A2, A7.
- **Usability** (v1.2: the alert is one line plus "Pay now", C10; nothing else new): one column at 375 px, "Pay with QR" in the first screenful, labelled balance, alert with words, 44 px, contrast, placeholders keep size, errors say what to do, per-card "Try again", zoom, long reasons wrap. K-block, F1, F6–F8, A3, A4, D19.
- **Navigation** (v1.2: unchanged; Q8's view-only note is for board pages, TC-02-E1, not this homeowner screen, see NG-8): landing after sign-in and after redeeming an invite; menu highlight; Pay with QR and back; See all payments; See all announcements; Pay now; staff "My household"; refresh; role without a household can't reach it; pop-up before the dashboard. J-block, B13, C11, D7, E3, H3–H6.

---

## Layer legend (QE)

QE filled in each live case's **Layer** at triage on 2026-12-07, against TC-15 v1.1 (owner-approved 2026-12-07, REQ-015 r5, SA-001 r3 Final). Apart from a provisional tag on L2, L4, L5, L7, L8 and L10 (QE triage, finding 1), nothing else in a case was changed. The retired C7 is not triaged. The reasons, the Unit list for Dev, the locator contract, the spec list, the automation order and the findings are in **QE triage** at the end. Rows, with each case's status (Planned, Blocked, NG-n part held, *provisional*), are in [COVERAGE-MAP.md](COVERAGE-MAP.md).

| Layer | Meaning here | Owner |
|---|---|---|
| **Unit** | Vitest on a plain module (no DOM, no Firebase, no network, no clock read): the dashboard summary (overdue alert, balance-tile state, "Due" / "Was due" line) on `aging.js` and `dates.js`, the first-name rule, the shared payment row's words and controls (including "Made before you joined"), the card states (loading, empty, error) and the dashboard's glossary words. **"Today" is passed in** as a Manila date the caller derives from an instant | Dev writes, QE reviews |
| **API** | The Auth, Firestore and Functions emulators, called directly: `@firebase/rules-unit-testing` for reads and refusals, callable writers (`decidePayment`, `voidReceipt`, billing run, REQ-046 correction) followed by Admin SDK reads of `households/{id}`, and the app's own announcement-card query run under a homeowner's rules context. No browser | QE |
| **UI** | Playwright against the emulator-backed app: what only a browser shows (layout, focus, accessible names, contrast, tap targets, navigation, per-card fault isolation, live refresh through the listeners, text rendered as text, nothing private in the DOM). *(mobile)* rows run in the `mobile` project; *(exclusive)* rows change or assert an app-wide document | QE |
| **Journey** | None in TC-15. The dashboard isn't a critical flow of its own: the "pay dues → approve → receipt" journey belongs to TC-10 / TC-12 / TC-13 | — |
| **Manual** | The two exploratory charters (X1, X2) | QE |

**Time.** Every Unit date case runs on an injected instant, never today's real date, with the Vitest process time zone set to **Asia/Manila** and to **America/Los_Angeles** (C5 adds **Pacific/Kiritimati**). UI date cases use Playwright's clock (`page.clock`) at the case's instant, in two projects whose `timezoneId` is Asia/Manila and America/Los_Angeles. API cases that need a date use the **test-only injectable server clock** (emulator only), with the functions emulator started once per time zone. **Mutation check:** the Unit modules listed in QE triage must catch at least 85% of deliberate breaks.

---

## A. Greeting and layout

#### TC-15-A1: The greeting shows the first word of the account name and the lot
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN, account name "ZZJuan Dela Cruz", HH-B). **Tags:** (v1.1: r5, first word of `users/{uid}.name`)
- **Expected:** "Welcome back, ZZJuan", "Blk 4 Lot 12" and the brand's HOA name (e.g. "Greenfield Homes HOA").
- **Don't assert:** greeting font size; the separator characters between lot and HOA name.

#### TC-15-A2: An account with no name gets "Welcome back" with no name
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** U-NONAME (Google account whose profile had no name). **Tags:** (v1.1: r5, G-1; P3 → P2, the only case for an r5 scenario)
- **Expected:** The heading reads exactly "Welcome back", with no comma, no blank, no "undefined" and not the email address; lot and HOA name still show.
- **Don't assert:** —

#### TC-15-A3: At 375 px the dashboard is one column in the order warning, balance, recent payments, announcements
**Priority** P2 · **Type** Responsive · **Layer** UI · **Writes** No
**Role:** Homeowner (U-ROBERTO), 375 px. **Tags:** DEF-001
- **Expected:** That order top to bottom; no sideways scroll.
- **Don't assert:** spacing.

#### TC-15-A4: "Pay with QR" is visible without scrolling on a phone
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner with an overdue warning, 375 × 667, no live banner. **Tags:** DEF-001
- **Expected:** "Pay with QR" (and "Pay now" in the warning) inside the first screenful.
- **Don't assert:** —

#### TC-15-A5: The dashboard is the first item in the homeowner menu
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** R1 homeowner menu: Dashboard, Dues & Payments, Announcements, in that order (REQ-002).
- **Don't assert:** icons.

#### TC-15-A6: A live banner sits above the dashboard content and covers none of it
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Homeowner (U-ROBERTO) with one live non-important announcement, 375 px. **Tags:** (v1.1: new, REQ-016 r5 G-5) · Cross-reference TC-16
- **Expected:** The banner shows above the greeting, warning and tiles; no tile, button or the warning is overlapped; "Pay now" and "Pay with QR" respond to the first tap.
- **Don't assert:** banner styling (TC-16 owns it); whether "Pay with QR" stays in the first screenful with banner and warning together.

#### TC-15-A7: A name with extra spaces still greets by its first word
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner whose account name is "  ZZMono  " (one word, padded with spaces). **Tags:** (v1.1: new, r5 G-1)
- **Expected:** "Welcome back, ZZMono"; no leading comma-space gap, no empty name.
- **Don't assert:** how the name is stored.

## B. Balance tile

#### TC-15-B1: An amount due shows the figure, the due date and "Pay with QR"
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** TZ×2
- **Expected:** "Balance due", "₱1,800.00", "Due Nov 30, 2026", and a "Pay with QR" button.
- **Don't assert:** tile colour.

#### TC-15-B2: A fully paid account reads "₱0.00" and "You are fully paid", still offers "Pay with QR", and shows no warning
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-MARIA). **Tags:** (v1.1: r5, G-5)
- **Expected:** "₱0.00", "You are fully paid"; no overdue warning; no "Due" or "Was due" line; "Pay with QR" shown (paying ahead is allowed).
- **Don't assert:** —

#### TC-15-B3: A credit reads "₱0.00" and "₱200.00 credit", with "Pay with QR"
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN-CR). **Tags:** (v1.1: r5, G-5)
- **Expected:** "₱0.00" and "₱200.00 credit"; never "−₱200.00"; no "You are fully paid"; no date line; "Pay with QR" shown.
- **Don't assert:** —

#### TC-15-B4: A household with no bills reads "No dues billed yet", not "You are fully paid", with "Pay with QR"
**Priority** P1 · **Type** Boundary (not set) · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-NEWLY). **Tags:** (v1.1: r5, G-5)
- **Expected:** "₱0.00" and "No dues billed yet"; "You are fully paid" is not shown; "Pay with QR" shown.
- **Don't assert:** —

#### TC-15-B5: A pending payment shows "awaiting approval" without changing the balance
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: setup stated, peer review MF-1)
- **Setup:** HH-A as seeded; its newest payment is the ₱1,800.00 pending one.
- **Expected:** "₱1,800.00" and "₱1,800.00 awaiting approval"; the balance is not reduced and nothing says "paid".
- **Don't assert:** —

#### TC-15-B6: Pending larger than the balance is shown as submitted
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** Balance ₱1,800.00; ₱2,000.00 pending.
- **Expected:** "₱1,800.00" and "₱2,000.00 awaiting approval".
- **Don't assert:** —

#### TC-15-B7: A fully paid household with a pending payment shows both "You are fully paid" and the amount awaiting approval
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-MARIA with ₱1,800.00 pending). **Tags:** (v1.1: r5, G-3)
- **Expected:** "₱0.00", "You are fully paid" and "₱1,800.00 awaiting approval"; no warning.
- **Don't assert:** line order.

#### TC-15-B8: A credit and a pending payment show together
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN-CR with ₱500.00 pending). **Tags:** —
- **Expected:** "₱0.00", "₱200.00 credit", "₱500.00 awaiting approval".
- **Don't assert:** line order.

#### TC-15-B9: With an overdue bill and a bill not yet due, the tile shows the not-yet-due date
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-PART). **Tags:** (v1.1: r5, G-2) · TZ×2
- **Setup:** Default test clock (Nov 15, 2026 Manila): October partly paid and overdue; November unpaid, due Nov 30, 2026.
- **Expected:** "Due Nov 30, 2026" (the earliest due date among open bills not yet due); not "Oct 31, 2026" and not "Was due".
- **Don't assert:** —

#### TC-15-B10: The dashboard balance equals the statement balance for every fixture household
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Each fixture homeowner. **Tags:** —
- **Expected:** For HH-A, A2, B, C, M, CR, N, P, OB, OC, S1, S2: dashboard figure and credit/due wording equal the statement of account's.
- **Don't assert:** —

#### TC-15-B11: When bills and the stored balance disagree, the dashboard shows the stored balance, as the statement does
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: seed a mismatch with the admin SDK · (v1.1: date line stated, peer review)
- **Setup:** Stored balance ₱5,400.00; bills add to ₱3,600.00 (REQ-009's mismatch scenario); `openBills` left as the bills give it.
- **Expected:** Dashboard and statement both show ₱5,400.00. The tile's date line follows `openBills` (the stored summary), not the stored balance. A second seed with `openBills` empty and the balance above zero (enumeration row 17) still shows ₱x and no fake "You are fully paid" or "No dues billed yet".
- **Don't assert:** the mismatch report's content; the date line when `openBills` is empty (not defined).

#### TC-15-B12: A new owner after a sale sees the lot's full balance
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** No
**Role:** U-BEN (HH-S1). **Tags:** (v1.1: fixture HH-S1, peer review MF-1)
- **Expected:** The same balance the treasurer sees for HH-S1, including bills from before the sale.
- **Don't assert:** —

#### TC-15-B13: "Pay with QR" opens the payment screen
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Expected:** The REQ-010 pay screen opens; Back returns to the dashboard.
- **Don't assert:** pay-screen content.

#### TC-15-B14: The balance is labelled text, not only a large number
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner with a screen reader. **Tags:** —
- **Expected:** The figure is read with its label "Balance due" (or "credit" wording).
- **Don't assert:** —

#### TC-15-B15: An imported opening credit with no bills reads "₱1,200.00 credit", not "No dues billed yet"
**Priority** P2 · **Type** Back-compat · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-OC, HH-OC). **Tags:** (v1.1: r5, G-4; P3 → P2, now defined)
- **Expected:** "₱0.00" and "₱1,200.00 credit"; "No dues billed yet" and "You are fully paid" are not shown; "Pay with QR" shown.
- **Don't assert:** —

#### TC-15-B16: With two open bills not yet due, the tile shows the earlier date
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** (v1.1: new, r5 G-2) · Staging note: seed two future-dated bills · TZ×2
- **Setup:** Nothing overdue; at the default test clock, open bills due Nov 30, 2026 and Dec 31, 2026.
- **Expected:** "Due Nov 30, 2026"; balance is the sum of both.
- **Don't assert:** —

#### TC-15-B17: Nothing billed yet with a payment waiting shows both lines
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-NEWLY after submitting ₱1,800.00 ahead). **Tags:** (v1.1: new, r5 copy "awaiting approval … shown with any of these")
- **Expected:** "₱0.00", "No dues billed yet" and "₱1,800.00 awaiting approval"; no "You are fully paid".
- **Don't assert:** line order.

#### TC-15-B18: A payment waiting doesn't lower the overdue warning
**Priority** P2 · **Type** UI/UX (copy honesty) · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ROBERTO after submitting ₱3,600.00). **Tags:** (v1.1: new, r5 G-3 / G-6) · TZ×2
- **Expected:** Warning still "2 months overdue · ₱3,600.00"; tile "₱3,600.00", "Was due {earliest unpaid due date}" and "₱3,600.00 awaiting approval"; nothing says "paid".
- **Don't assert:** —

#### TC-15-B19: When the QR isn't set up, the tile offers no "Pay with QR"
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-JUAN); payment settings with no QR (REQ-007, seeded). **Tags:** (v1.1: new, r5 G-5) · NG-3
- **Expected:** No "Pay with QR" button on the tile; the balance and date lines still show.
- **Don't assert:** what shows in its place, and whether the warning's "Pay now" also hides (NG-3).

#### TC-15-B20: An imported opening balance owed, with no bills yet, reads "Was due {date}", never "No dues billed yet"
**Priority** P2 · **Type** Back-compat · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-OB, HH-OB). **Tags:** (v1.1: new, peer review MF-2; enumeration row 12a) · Provisional — SA-001 follow-up (`openBills` from the R-8 import) · TZ×2
- **Setup:** HH-OB's imported opening balance, past due at the test clock; no billing run yet.
- **Expected:** Tile "₱{opening amount}" and "Was due {the opening balance's due date}"; "No dues billed yet" and "You are fully paid" are not shown; the figure equals the statement's. (The warning is C16.)
- **Don't assert:** —

## C. Overdue warning

Cases assume R1's rule: overdue from the day after the due date, Manila time, no grace period (Blocked — D2 if the board adds one). The alert's amount is the outstanding amount of **overdue bills only** (r5, G-6).

#### TC-15-C1: Two overdue months show "2 months overdue · ₱3,600.00" with "Pay now" above the tiles
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** TZ×2
- **Expected:** The warning above the balance tile reads "2 months overdue · ₱3,600.00" with a "Pay now" button.
- **Don't assert:** colour.

#### TC-15-C2: One overdue month uses the singular
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** TZ×2
- **Expected:** "1 month overdue · ₱1,800.00", not "1 months".
- **Don't assert:** —

#### TC-15-C3: A bill falls due overnight with no save or billing run
**Priority** P1 · **Type** Boundary · **Layer** UI · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** Staging note: browser clock · TZ×2
- **Setup:** HH-B's November 2026 bill, due Nov 30, 2026, unpaid; no writes after midnight.
- **Action:** Open the dashboard with the clock at Dec 1, 2026 00:00:05 Manila.
- **Expected:** "1 month overdue · ₱1,800.00" with "Pay now". (The tile's "Was due" at the same instant is C20.)
- **Don't assert:** —

#### TC-15-C4: On the due date itself, until 23:59:59 Manila, there is no warning and the tile reads "Due {date}"
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** Staging note: browser clock · TZ×2
- **Expected:** At Nov 30, 2026 23:59:59 Manila: no warning; "Due Nov 30, 2026" shown.
- **Don't assert:** —

#### TC-15-C5: Overdue follows Manila's date, not UTC's or any other zone's
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN, bill due Nov 30, 2026). **Tags:** Staging note: browser clock and time zone · (v1.1: instants re-chosen, peer review) · TZ×2 (plus Pacific/Kiritimati for instant b)
- **Arithmetic:** Manila is UTC+8 all year (no daylight saving). Overdue starts at Dec 1 00:00 Manila = Nov 30 16:00 UTC. A "today" taken in UTC (or in the browser's own zone, if that is behind Manila) lags Manila, so it is wrong only in the hours just after Manila midnight; a "today" taken in a zone ahead of Manila (or with the +8 h added twice) runs early, so it is wrong only in the hours just before Manila midnight. Any instant on the due date's morning (e.g. 07:30 or 08:30 Manila on Nov 30) gives "not overdue" under every reading, so it proves nothing.
- **Action and expected:**
  - (a) Clock at **Dec 1, 2026 07:30 Manila = Nov 30, 2026 23:30 UTC** (= Nov 30 15:30 in Los Angeles): Manila says Dec 1, UTC and Los Angeles say Nov 30. **Expected: overdue**, "1 month overdue · ₱1,800.00".
  - (b) Clock at **Nov 30, 2026 23:30 Manila = Nov 30, 2026 15:30 UTC** (= Dec 1 05:30 in Pacific/Kiritimati, UTC+14; = Dec 1 07:30 if +8 h is applied twice): Manila says Nov 30, a reading running ahead says Dec 1. **Expected: not overdue**, "Due Nov 30, 2026".
  - Run (a) with the browser time zone at Asia/Manila and America/Los_Angeles, and (b) at Asia/Manila and Pacific/Kiritimati; same result in each.
- **Don't assert:** —

#### TC-15-C6: A partly paid overdue month counts as one month with its outstanding amount
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-PART). **Tags:** TZ×2
- **Expected:** At the default test clock (Nov 15, 2026 Manila): "1 month overdue · ₱800.00" (November is not yet due). The tile for the same state is B9.
- **Don't assert:** —

#### ~~TC-15-C7: The alert amount excludes a bill not yet due while the tile shows the full balance~~ — Retired in v1.1
**Priority** P2 · **Type** Boundary · **Layer** — (retired; not triaged) · **Writes** No
**Retired in v1.1:** duplicate scenario (owner rule, 2026-11-30: test each scenario once). "Overdue bills only on the alert, full balance and next due date on the tile" is REQ-015's r5 scenario, tested by C18; the partly paid amount is C6 and U-PART's tile date is B9.

#### TC-15-C8: Paying more than everything owed removes the warning and leaves a credit, never an outstanding bill
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ROBERTO, HH-C) with the dashboard open; S-TREAS approves ₱4,000.00. **Tags:** (v1.1: rewritten, peer review: v1's "credit covers an overdue bill" can't exist, since credit goes to the oldest bills first, enumeration row 16) · TZ×2
- **Expected:** Without reload: no warning; tile "₱0.00" and "₱400.00 credit"; no "Due" or "Was due" line; no "You are fully paid".
- **Don't assert:** delay.

#### TC-15-C9: The warning disappears when the overdue bills are paid, without reloading
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-ROBERTO) with the dashboard open; treasurer approves ₱3,600.00. **Tags:** TZ×2
- **Expected:** Through the household listener, the warning goes and the tile updates.
- **Don't assert:** delay.

#### TC-15-C10: In R1 the overdue alert has no second line about notices
**Priority** P2 · **Type** UI/UX (copy honesty) · **Layer** TBD · **Writes** No
**Role:** Homeowner (U-ROBERTO, HH-C). **Tags:** (v1.2: **unblocked and rewritten**, R1-BLOCKED Q26, REQ-015 r6 decision 5, `@r6-changed`; P3 → P2, part of an acceptance scenario) · TZ×2
- **Setup:** HH-C at the fixed clock (September and October 2026 overdue, ₱3,600.00).
- **Action:** Open the dashboard.
- **Expected:** The alert reads "2 months overdue · ₱3,600.00" with "Pay now", and nothing else: no "Please settle your balance to avoid further notices." and no other text mentioning notices.
- **Don't assert:** the R2 wording (added with collection notices, story 20).

#### TC-15-C11: "Pay now" opens the payment screen
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** —
- **Expected:** The REQ-010 pay screen; Back returns to the dashboard.
- **Don't assert:** —

#### TC-15-C12: The warning is a labelled alert with words, not colour alone
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner with a screen reader. **Tags:** —
- **Expected:** Role alert (or a labelled region) whose text carries the meaning; readable in greyscale.
- **Don't assert:** ARIA role choice.

#### TC-15-C13: The warning doesn't push the page down after it has rendered
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Homeowner, slow network. **Tags:** Staging note: throttling
- **Expected:** No layout shift of the balance tile after first paint (the warning is placed before the tiles render).
- **Don't assert:** CLS figure.

#### TC-15-C14: The dashboard and the statement agree on overdue months and amount
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Homeowners U-ROBERTO, U-PART, U-JUAN. **Tags:** TZ×2
- **Expected:** Same months marked Overdue on the statement as counted in the warning; same amount.
- **Don't assert:** the count wording (statement "periods", dashboard "months": NG-2).

#### TC-15-C15: No penalty or interest is added to the overdue amount in R1
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO). **Tags:** Blocked — D2 (if penalties are added) · TZ×2
- **Expected:** Warning amount = sum of unpaid dues only.
- **Don't assert:** —

#### TC-15-C16: An imported opening balance produces the right overdue warning before any billing run
**Priority** P2 · **Type** Back-compat · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-OB). **Tags:** Provisional — SA-001 follow-up · NG-2 (v1.1) · TZ×2
- **Setup:** Opening balance with a past due date imported (R-8 fills `openBills`).
- **Expected:** A warning shows with the opening balance's outstanding amount and "Pay now". (The tile for this state is B20.)
- **Don't assert:** the count wording for an overdue opening balance ("1 month overdue" vs the statement's "Earlier balance overdue": NG-2).

#### TC-15-C17: A December bill becomes overdue on Jan 1 Manila
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (seeded copy of HH-B with a December 2026 bill due Dec 31, 2026). **Tags:** Staging note: browser clock · TZ×2
- **Expected:** Dec 31, 2026 23:59:59 Manila: not overdue; Jan 1, 2027 00:00:05 Manila: "1 month overdue".
- **Don't assert:** —

#### TC-15-C18: Two overdue months plus a current bill: the alert counts the two, the tile shows the full balance and the current due date
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-ROBERTO, seeded copy of HH-C). **Tags:** (v1.1: new, r5 scenario G-2 / G-6) · Staging note: browser clock; seed the bills · TZ×2
- **Setup:** Clock at Dec 5, 2026 09:00 Manila. The household owes October and November 2026, ₱1,800.00 each, past due, and December 2026, ₱1,800.00, due Dec 31, 2026.
- **Expected:** Warning "2 months overdue · ₱3,600.00"; tile "₱5,400.00" and "Due Dec 31, 2026".
- **Don't assert:** —

#### TC-15-C19: When every open bill is overdue, the tile reads "Was due {earliest unpaid due date}"
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO, HH-C: September and October 2026 unpaid, nothing current). **Tags:** (v1.1: new, r5 scenario G-2) · TZ×2
- **Expected:** At the default test clock: tile "₱3,600.00" and "Was due Sep 30, 2026"; no "Due {date}" line.
- **Don't assert:** —

#### TC-15-C20: At Manila midnight after the only bill's due date, the tile's "Due" becomes "Was due"
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** (v1.1: new, r5 G-2) · Staging note: browser clock · TZ×2
- **Expected:** At Dec 1, 2026 00:00:05 Manila: "Was due Nov 30, 2026". (The "Due Nov 30, 2026" side at 23:59:59 is asserted by C4, and the warning at this instant by C3; not repeated here.)
- **Don't assert:** —

#### TC-15-C21: A partly paid month that is the earliest unpaid one sets the "Was due" date
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-PART). **Tags:** (v1.1: new, r5 G-2 / G-6) · Staging note: browser clock · TZ×2
- **Setup:** Clock at Dec 1, 2026 09:00 Manila, so both of HH-P's bills (October, ₱800.00 left, and November) are overdue.
- **Expected:** Warning "2 months overdue · ₱2,600.00"; tile "₱2,600.00" and "Was due Oct 31, 2026" (the partly paid one).
- **Don't assert:** —

## D. Recent payments

#### TC-15-D1: With 5 payments, the 3 newest show, newest first
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner (U-CARLO, HH-A). **Tags:** (v1.1: setup stated, peer review MF-1)
- **Setup:** HH-A as seeded: newest first, pending · approved preparing · approved ready · rejected · voided.
- **Expected:** 3 cards in this order: the pending one, the approved one whose receipt is preparing, the approved one whose receipt is ready; the rejected and voided ones are not on the dashboard. Each card has date, amount and status.
- **Don't assert:** the date field used on the card (date paid vs submitted; same as Dues & Payments).

#### TC-15-D2: An approved payment's card reads "Approved · {OR no.}" with "Receipt PDF"
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLA, HH-A2). **Tags:** (v1.1: r5, G-7 copy; fixture HH-A2, peer review MF-1)
- **Setup:** HH-A2's third-newest payment is approved, OR-00093, receipt ready.
- **Expected:** "Approved · OR-00093" and an enabled "Receipt PDF" that opens the file (TC-13).
- **Don't assert:** the OR number's value.

#### TC-15-D3: A pending payment's card reads "Pending approval" with no receipt
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO, HH-A). **Tags:** (v1.1: setup stated, peer review MF-1)
- **Setup:** HH-A's newest payment is the ₱1,800.00 pending one.
- **Expected:** "Pending approval"; no receipt control.
- **Don't assert:** —

#### TC-15-D4: A rejected payment's card reads "Rejected: {reason}" with no receipt
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLA, HH-A2). **Tags:** (v1.1: r5, G-7; P2 → P1, acceptance; fixture HH-A2, peer review MF-1)
- **Setup:** HH-A2's newest payment is the rejected one.
- **Expected:** "Rejected: ZZ Screenshot is unreadable"; no receipt control.
- **Don't assert:** —

#### TC-15-D5: A voided payment's card reads "Void: {reason}" and its receipt is the void copy
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLA, HH-A2). **Tags:** (v1.1: r5, G-7; TC-14 G-12; P2 → P1, acceptance; fixture HH-A2, peer review MF-1)
- **Setup:** HH-A2's second-newest payment is the voided one.
- **Expected:** "Void: ZZ Duplicate of OR-00090"; "Receipt PDF" gives the VOID-stamped file once ready (TC-14, REQ-013).
- **Don't assert:** amount styling (r5's copy no longer mentions striking through).

#### TC-15-D6: A payment whose receipt is still being made shows "Preparing receipt…"
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** No
**Role:** Homeowner (U-CARLO, HH-A). **Tags:** (v1.1: setup stated, peer review MF-1)
- **Setup:** HH-A's second-newest payment is approved with its receipt still preparing.
- **Expected:** "Approved · {OR no.}" with a disabled "Preparing receipt…", becoming "Receipt PDF" without reload (TC-13-D2).
- **Don't assert:** —

#### TC-15-D7: "See all payments" opens Dues & Payments
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Dues & Payments opens; its menu item is highlighted; Back returns to the dashboard.
- **Don't assert:** —

#### TC-15-D8: No payments reads "No payments yet."
**Priority** P1 · **Type** Boundary (not set) · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-NEWLY). **Tags:** —
- **Expected:** "No payments yet."; no empty card frames.
- **Don't assert:** —

#### TC-15-D9: Payments are cards on a phone, with no sideways scroll
**Priority** P2 · **Type** Responsive · **Layer** UI · **Writes** No
**Role:** Homeowner, 375 px. **Tags:** DEF-001
- **Expected:** Cards, not a table; nothing scrolls sideways (the mock-up's review finding 2).
- **Don't assert:** —

#### TC-15-D10: A new owner's pre-link approved payment reads "Approved · Made before you joined", with no OR number or receipt
**Priority** P1 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** U-BEN (HH-S1); U-BEA (HH-S2) for the post-link half. **Tags:** (v1.1: r5, G-7 pre-link copy; fixtures HH-S1 / HH-S2, peer review MF-1)
- **Setup:** HH-S1's newest payment is approved and made before U-BEN joined. HH-S2's newest is approved after U-BEA joined; its third is approved before.
- **Expected:** Pre-link approved cards (HH-S1 #1, HH-S2 #3): date, amount, "Approved · Made before you joined"; no OR number, no "Receipt PDF". HH-S2's post-link card: "Approved · {OR no.}" with "Receipt PDF".
- **Don't assert:** —

#### TC-15-D11: With 1 or 2 payments, only those show
**Priority** P3 · **Type** Boundary · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** 1 and 2 cards respectively; no placeholders left; "See all payments" still offered.
- **Don't assert:** —

#### TC-15-D12: A new submission appears at the top
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Action:** Submit a payment (REQ-010); return to the dashboard.
- **Expected:** It is the first card, "Pending approval"; the oldest of the previous three drops off.
- **Don't assert:** —

#### TC-15-D13: Status words and reasons match Dues & Payments exactly
**Priority** P2 · **Type** UI/UX (consistency) · **Layer** UI · **Writes** No
**Role:** Homeowner (U-CARLO, U-CARLA; U-BEN and U-BEA for pre-link rows). **Tags:** (v1.1: r5, G-7; P3 → P2, it carries the r5 scenario's "the same rows on Dues & Payments read the same"; fixtures per peer review MF-1)
- **Setup:** The 3 newest payments of HH-A, HH-A2, HH-S1 and HH-S2 as seeded (together they cover every row in the status enumeration except "receipt failed", D14).
- **Expected:** For the same payment, both screens read the same: "Pending approval", "Approved · {OR no.}", "Rejected: {reason}", "Void: {reason}", and the "{status} · Made before you joined" forms.
- **Don't assert:** layout differences between the two screens.

#### TC-15-D14: A receipt that failed to generate shows the same failure state as on Dues & Payments
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** (v1.1: new, shared row) · Cross-reference TC-13 (G-9 answer) · Staging note: force the PDF function to fail
- **Expected:** The dashboard card shows the shared row's failure message and control exactly as Dues & Payments does; no "Receipt PDF" that leads nowhere.
- **Don't assert:** the failure copy (TC-13 owns it).

#### TC-15-D15: A pre-link pending payment reads "Pending approval · Made before you joined"
**Priority** P2 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** U-BEA (HH-S2). **Tags:** (v1.1: new, r5 G-7)
- **Setup:** HH-S2's second-newest payment is pending and was made before U-BEA joined.
- **Expected:** Date, amount, "Pending approval · Made before you joined"; no reference ending, no receipt control.
- **Don't assert:** what the row reads after a later approval beyond the label staying (TC-13 sale rule).

#### TC-15-D16: A pre-link rejected payment shows no rejection reason
**Priority** P1 · **Type** Security (privacy) · **Layer** UI · **Writes** No
**Role:** U-BEN (HH-S1). **Tags:** (v1.1: new, r5 G-7; TC-12 G-1)
- **Setup:** HH-S1's second-newest payment, rejected "ZZ Amount does not match", made before U-BEN joined.
- **Expected:** "Rejected · Made before you joined"; the previous owner's reason does not appear on the card, in its accessible name or tooltip.
- **Don't assert:** —

#### TC-15-D17: A pre-link voided payment shows no void reason and no receipt
**Priority** P1 · **Type** Security (privacy) · **Layer** UI · **Writes** No
**Role:** U-BEN (HH-S1). **Tags:** (v1.1: new, REQ-014 r7 G-8)
- **Setup:** HH-S1's third-newest payment, voided "ZZ Entered twice", made before U-BEN joined.
- **Expected:** "Void · Made before you joined"; no reason, no OR number, no "Receipt PDF".
- **Don't assert:** —

#### TC-15-D18: A reason is shown as text, not HTML
**Priority** P2 · **Type** Security · **Layer** UI · **Writes** Yes
**Role:** S-TREAS rejects HH-A's newest (pending) payment with the reason "<b>ZZ blurry</b><img src=x onerror=alert(1)>"; U-CARLO reads. **Tags:** (v1.1: new)
- **Expected:** The card shows the literal characters after "Rejected: "; nothing bold, no image, no script runs.
- **Don't assert:** —

#### TC-15-D19: A 200-character void reason wraps on a phone
**Priority** P3 · **Type** Responsive · **Layer** UI · **Writes** Yes
**Role:** Homeowner, 375 px; treasurer voids with a 200-character reason with no spaces in the first 40 characters. **Tags:** (v1.1: new) · DEF-001
- **Expected:** The full reason is readable; no sideways scroll; the receipt button stays tappable.
- **Don't assert:** truncation style if the design truncates with a way to read it all.

#### TC-15-D20: A new owner's direct read of a pre-link payment returns only the accepted fields
**Priority** P2 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-BEN (HH-S1), client read of the pre-link rejected `payments/{id}`. **Tags:** (v1.1: new) · Accepted exposure: REQ-010 decision 7 (owner approved "accept" 2026-11-28; DPO to confirm)
- **Expected:** The read succeeds (U-BEN is a current member) and may hold the reason, the reference's last 4 digits and the submitter's uid, as REQ-010 decision 7 accepts; it holds no full reference number, screenshot path, name, email or phone of the previous owner. The screen still hides the reason (D16).
- **Don't assert:** field names.

#### TC-15-D21: A member's own payment is never "Made before you joined", even after being removed and linked again
**Priority** P2 · **Type** Security (privacy rule edge) · **Layer** Unit · **Writes** Yes
**Role:** U-ANA (HH-A). **Tags:** (v1.1: new, REQ-009 r5 G-2, shared row) · Staging note: seed the removal and re-link
- **Setup:** Clock at Jan 15, 2027 09:00 Manila. U-ANA submitted a payment for HH-A on Dec 3, 2026, which was approved; she was removed and linked again on Jan 10, 2027; that payment is among HH-A's 3 newest.
- **Expected:** Her Dec 3 card reads "Approved · {OR no.}" with "Receipt PDF", not "Made before you joined".
- **Don't assert:** how the other members' rows read.

## E. Announcements card

#### TC-15-E1: The 3 newest live announcements show, newest first
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** 5 live announcements.
- **Expected:** The 3 newest by posting time, each with date and title (and message preview).
- **Don't assert:** preview length.

#### TC-15-E2: No announcements reads "No announcements yet."
**Priority** P2 · **Type** Boundary (not set) · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "No announcements yet."
- **Don't assert:** —

#### TC-15-E3: "See all" opens the Announcements page
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Announcements opens and its menu item is highlighted.
- **Don't assert:** —

#### TC-15-E4: A deleted announcement isn't on the card
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Admin deletes; homeowner reads. **Tags:** NG-1 (v1.1)
- **Expected:** On the next open, the deleted one is gone and the next newest takes its place.
- **Don't assert:** whether an already-open dashboard's card updates: REQ-016 decision 8 (b) keeps the banner and pop-up live, but doesn't say the card (NG-1).

#### TC-15-E5: An announcement whose banner ended still shows on the card
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** The card lists live announcements by posting date regardless of banner end date.
- **Don't assert:** —

#### TC-15-E6: Dismissing the banner doesn't remove the announcement from the card
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Expected:** After × on the banner, the card still lists it.
- **Don't assert:** —

#### TC-15-E7: Announcement text on the card is shown as text, not HTML
**Priority** P2 · **Type** Security · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** A live announcement with "<b>Pool closed</b>".
- **Expected:** Literal text; nothing bold; no script runs.
- **Don't assert:** —

#### TC-15-E8: Every announcement on the card carries the payment-account footer
**Priority** P2 · **Type** Security (fraud guard) · **Layer** UI · **Writes** No
**Role:** Homeowner, 3 live announcements. **Tags:** (v1.1: new, REQ-016 r6 decision 7) · Cross-reference TC-16
- **Expected:** Under each announcement on the card (or once under the card's list, if the design groups it), "The HOA never changes its payment account by announcement. Pay only through Pay with QR."; not shown when the card reads "No announcements yet." or its error.
- **Don't assert:** per-item vs once-per-card placement (REQ-016 says "under every announcement": report a single footer as a finding, not a failure).

#### TC-15-E9: An important announcement appears on the card after "Got it"
**Priority** P3 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner who pressed "Got it" on an important announcement. **Tags:** (v1.1: new, REQ-017 r5 G-1) · NG-5
- **Expected:** It is listed on the card in posting order like any live announcement.
- **Don't assert:** an "Important" label on the card (NG-5).

## F. Loading and error states

#### TC-15-F1: While loading, placeholders show where the balance and payments will be
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner, throttled network. **Tags:** Staging note: throttling
- **Expected:** Placeholder tiles; no "₱0.00" or "No payments yet." shown while still loading.
- **Don't assert:** placeholder style.

#### TC-15-F2: When the balance can't load, the tile says so and shows no figure
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Homeowner (U-JUAN), offline before first load. **Tags:** Assumption: no cached household document from an earlier session
- **Expected:** "Couldn't load your balance. Check your connection and try again." with "Try again"; no ₱ figure, no "You are fully paid".
- **Don't assert:** what shows if the SDK serves a cached figure (assumption).

#### TC-15-F3: "Try again" loads the balance once the connection is back
**Priority** P2 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** The tile fills in; the error goes.
- **Don't assert:** —

#### TC-15-F4: If announcements fail, the card says so and the balance and payments still show
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: fault injection on the announcements query · (v1.1: r5, G-8) · NG-7
- **Expected:** Balance and recent payments render; the announcements card reads "Couldn't load announcements. Try again." with "Try again", not "No announcements yet."
- **Don't assert:** that the wording matches the Announcements page's load-failure line, which differs ("… Check your connection and try again."): NG-7.

#### TC-15-F5: If payments fail, the card says so and doesn't claim "No payments yet."
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: fault injection on the payments query · (v1.1: r5, G-8)
- **Expected:** The payments card reads "Couldn't load your payments. Try again." with "Try again"; the balance still shows.
- **Don't assert:** —

#### TC-15-F6: Tiles keep their size while loading
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Homeowner, throttled. **Tags:** —
- **Expected:** No visible jump when content replaces placeholders.
- **Don't assert:** —

#### TC-15-F7: The payments card's "Try again" reloads the payments only
**Priority** P2 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** (v1.1: new, r5 G-8) · Staging note: fault injection, then remove it
- **Expected:** After pressing "Try again", the 3 newest payments show and the error goes; the balance tile and announcements card don't flash back to placeholders.
- **Don't assert:** —

#### TC-15-F8: The announcements card's "Try again" reloads the announcements only
**Priority** P3 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** (v1.1: new, r5 G-8) · Staging note: fault injection, then remove it
- **Expected:** The 3 newest live announcements show and the error goes; the other cards are untouched.
- **Don't assert:** —

## G. Released features

#### TC-15-G1: With bookings, requests and vehicles unreleased, their tiles don't appear
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** Provisional — SA-001 follow-up
- **Setup:** `config/features` with the four dashboard flags (`bookings`, `requests`, `vehicles`, `guestPasses`) false; `emailInvites` left as the project has it (TC-04 owns it). (v1.1, peer review)
- **Expected:** No "Next booking", "Open requests", "Vehicles" or guest-pass tile; no empty frames where they were in the mock-up.
- **Don't assert:** —

#### TC-15-G2: No client can change `config/features`
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Homeowner, S-ADMIN, S-TREAS. **Tags:** Provisional — SA-001 follow-up
- **Expected:** Every write refused; the document unchanged.
- **Don't assert:** —

#### TC-15-G3: Members, admin office, treasurer and board can read `config/features`; a person with no household is refused
**Priority** P2 · **Type** Security · **Layer** TBD · **Writes** No
**Role:** U-JUAN, S-ADMIN, S-TREAS, S-BOARD, U-STRANGER. **Tags:** Provisional — SA-001 follow-up · (v1.1: r5, G-9; **v1.2 rewritten:** REQ-015 r6 decision 6 names the staff roles, claim **and** `staff/{uid}`)
- **Expected:** Readable by U-JUAN (via `memberOf`), S-ADMIN, S-TREAS and S-BOARD; U-STRANGER's direct read is **refused** (assert the permission error, not just an empty result).
- **Don't assert:** — (guards: G5, G6)

#### TC-15-G4: The not-linked screen doesn't ask for `config/features` and shows no feature tiles
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** U-STRANGER after sign-in. **Tags:** Provisional — SA-001 follow-up · (v1.1: new, r5 G-9) · Staging note: emulator request log
- **Expected:** No read of `config/features` is attempted (so no permission error in the console); no feature tiles on the not-linked screen.
- **Don't assert:** —

#### TC-15-G5: A guard who isn't a household member is refused `config/features`
**Priority** P2 · **Type** Security (rules) · **Layer** TBD · **Writes** No
**Role:** S-GUARD (no household; REQ-015 r6's "Jun"). **Tags:** Provisional — SA-001 follow-up · (v1.1: new; **v1.2: unblocked and rewritten**, R1-BLOCKED Q27, REQ-015 r6 decision 6, `@r6-new`; NG-4 closed; P3 → P2)
- **Action:** Read `config/features` with the browser SDK.
- **Expected:** Refused (assert the permission error).
- **Don't assert:** — (the guard app's screens: H5)

#### TC-15-G6: A guard who is also a household member reads `config/features` as a member
**Priority** P2 · **Type** Security (rules) · **Layer** TBD · **Writes** No
**Role:** S-GUARD-HO (guard, linked to HH-B; REQ-015 r6's "Lito"). **Tags:** Provisional — SA-001 follow-up · (v1.2: REQ-015 r6 decision 6, `@r6-new`)
- **Action:** Read `config/features`.
- **Expected:** Allowed.
- **Don't assert:** —

#### TC-15-G7: An account whose `memberOf` list is empty is refused `config/features`
**Priority** P2 · **Type** Security (rules) · **Layer** TBD · **Writes** No
**Role:** U-EMPTY. **Tags:** Provisional — SA-001 follow-up · (v1.2: REQ-015 r6, Sol Arch should-fix 6: `removeMember` can leave an empty document)
- **Setup:** `memberOf/{U-EMPTY}` exists with `householdIds: []`; no staff role.
- **Action:** Read `config/features`.
- **Expected:** Refused, the same as for U-STRANGER (G3), who has no `memberOf` document at all.
- **Don't assert:** —

#### TC-15-G8: A removed admin office member with a still-valid `admin` token is refused `config/features`
**Priority** P2 · **Type** Security (rules, stale token) · **Layer** TBD · **Writes** No
**Role:** S-ADMIN-X. **Tags:** (v1.2 review fix SA-17, the TC-06-D15 pattern; REQ-015 r6 decision 6 "claim **and** `staff/{uid}`"; L-004) · Provisional — SA-001 follow-up
- **Action:** Read `config/features` with the old token.
- **Expected:** Refused (assert the permission error). A rule that checks only the token's claim would allow it, so this case must fail against such a rule.
- **Don't assert:** —

## H. Roles and privacy

All H cases assert refusals explicitly.

#### TC-15-H1: A homeowner sees only their own household's figures
**Priority** P1 · **Type** Security · **Layer** UI · **Writes** No
**Role:** U-MARIA (HH-M). **Tags:** —
- **Expected:** The dashboard shows HH-M only.
- **Don't assert:** —

#### TC-15-H2: A homeowner's direct read of another household's document and payments is refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** U-MARIA. **Tags:** —
- **Action:** Client read of `households/{HH-B}` and a `payments` query for HH-B.
- **Expected:** Both refused.
- **Don't assert:** —

#### TC-15-H3: A treasurer who is also a homeowner sees the dashboard under "My household"
**Priority** P2 · **Type** Security (role) · **Layer** UI · **Writes** No
**Role:** S-TREAS-HO. **Tags:** —
- **Expected:** "My household" shows HH-T's dashboard; the "Treasurer" view shows the staff dashboard, not this one.
- **Don't assert:** staff dashboard content.

#### TC-15-H4: A staff member with no household has no homeowner dashboard
**Priority** P2 · **Type** Security (role) · **Layer** UI · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Expected:** No "My household" switch; the homeowner dashboard address shows the staff dashboard or the no-access page, never another household's data.
- **Don't assert:** which of the two.

#### TC-15-H5: A guard can't open the homeowner dashboard
**Priority** P2 · **Type** Security (role) · **Layer** UI · **Writes** No
**Role:** S-GUARD. **Tags:** —
- **Expected:** No-access page; household reads refused.
- **Don't assert:** —

#### TC-15-H6: A signed-in person with no household lands on the not-linked screen
**Priority** P1 · **Type** Security · **Layer** UI · **Writes** No
**Role:** U-STRANGER. **Tags:** —
- **Expected:** "Enter your invite code" flow (REQ-001); no dashboard, no figures.
- **Don't assert:** —

#### TC-15-H7: The household document holds nothing about a previous owner except the owner name on file
**Priority** P2 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-BEN (reads `households/{HH-S1}`). **Tags:** (v1.1: fixture HH-S1, peer review MF-1)
- **Expected:** No contact details, no previous owner's uid, email or payment details in the readable document.
- **Don't assert:** field names.

#### TC-15-H8: A removed member loses the dashboard
**Priority** P1 · **Type** Security · **Layer** UI · **Writes** Yes
**Role:** U-ANA, removed from HH-A while the dashboard is open. **Tags:** —
- **Expected:** Within a minute (REQ-011 decision 3 timing) reads are refused and the screen stops showing HH-A's figures; on next open, the not-linked screen.
- **Don't assert:** exact delay.

## J. Navigation

#### TC-15-J1: After sign-in a homeowner lands on the dashboard
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner, each sign-in method (REQ-001). **Tags:** —
- **Expected:** The dashboard, with "Dashboard" highlighted in the menu (one `aria-current`).
- **Don't assert:** —

#### TC-15-J2: After redeeming an invite the new member lands on the dashboard
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Newly linked homeowner (REQ-004). **Tags:** —
- **Expected:** Dashboard with "No dues billed yet" or the lot's balance.
- **Don't assert:** —

#### TC-15-J3: Refreshing the dashboard keeps the person on it
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Same screen, still signed in.
- **Don't assert:** —

#### TC-15-J4: Back from Announcements returns to the dashboard with the menu highlight on "Dashboard"
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** (v1.1: narrowed, owner rule "test each scenario once": Back from the pay screen is asserted by B13 and C11, Back from Dues & Payments by D7)
- **Expected:** After "See all" (E3) and Back: the dashboard, with "Dashboard" as the only highlighted menu item.
- **Don't assert:** —

#### TC-15-J5: The important-announcement pop-up opens before the dashboard, after any privacy notice, and the dashboard works after "Got it"
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Homeowner with an unread important announcement and, in a second run, a pending privacy notice. **Tags:** Cross-reference TC-17 (order of blocking screens, REQ-017 r6) · (v1.1: order added)
- **Expected:** Privacy notice (if pending) first, then the pop-up, then the dashboard; after "Got it", "Pay with QR" and "See all payments" respond to the first tap (no overlay left).
- **Don't assert:** the order beyond the dashboard's part (TC-17 owns it).

## K. Usability (WCAG 2.2 AA)

#### TC-15-K1: The dashboard has no sideways scroll at 375 px and 320 px
**Priority** P2 · **Type** Responsive · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** DEF-001
- **Expected:** No horizontal scroll at either width; long lot names and amounts wrap.
- **Don't assert:** —

#### TC-15-K2: Text on the balance tile meets 4.5:1 contrast
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** White on the tile's green (mock-up claims 5.3:1) and every other text ≥ 4.5:1, in both brands.
- **Don't assert:** —

#### TC-15-K3: Every button on the dashboard is at least 44 px
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "Pay with QR", "Pay now", "Receipt PDF", "See all payments", "See all", "Try again" ≥ 44 × 44 px.
- **Don't assert:** —

#### TC-15-K4: A screen reader reads the dashboard in a sensible order with headings
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner with NVDA or VoiceOver. **Tags:** —
- **Expected:** Greeting, warning, balance, "Recent payments", "Announcements", each card heading navigable.
- **Don't assert:** —

#### TC-15-K5: At 200% zoom nothing is cut off
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner, desktop. **Tags:** —
- **Expected:** All text and buttons usable; reflow to one column.
- **Don't assert:** —

#### TC-15-K6: Glossary words are used exactly
**Priority** P3 · **Type** UI/UX (consistency) · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "Balance due", "credit", "awaiting approval", "overdue" as on the statement; never "paid" for a pending payment.
- **Don't assert:** —

## L. Derived figures refresh after related writes

#### TC-15-L1: An approval while the dashboard is open updates the tile, pending amount and recent payments
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-CARLO) open; treasurer approves. **Tags:** —
- **Expected:** Without reload: balance down, "awaiting approval" gone, the card shows "Approved" and the receipt state.
- **Don't assert:** delay.

#### TC-15-L2: A rejection removes the pending amount and leaves the balance
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner open; treasurer rejects. **Tags:** Provisional — SA-001 follow-up (QE triage: `pendingCentavos` asserted at API)
- **Expected:** "awaiting approval" gone; balance unchanged; card "Rejected".
- **Don't assert:** —

#### TC-15-L3: A void raises the balance and may bring back the overdue warning
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Homeowner open; treasurer voids. **Tags:** Cross-reference TC-14-F8
- **Expected:** Balance up; warning appears if the restored bill is past due.
- **Don't assert:** —

#### TC-15-L4: A correction of −₱200.00 shows "₱1,600.00" and the same due date on the tile
**Priority** P2 · **Type** Integration · **Layer** TBD · **Writes** Yes
**Role:** Homeowner (U-JUAN) with the dashboard open; treasurer corrects the bill (REQ-046). **Tags:** Provisional — SA-001 follow-up (QE triage: `openBills` asserted at API) · (**v1.2 rewritten** to REQ-015 r6's `@r6-new` scenario "A correction updates the tile") · TZ×2
- **Setup:** HH-B seeded with only December 2026, ₱1,800.00, due Dec 31, 2026; clock Dec 5, 2026 09:00 Manila.
- **Action:** The treasurer corrects that bill by −₱200.00.
- **Expected:** The tile reads "₱1,600.00" and "Due Dec 31, 2026" without a reload; equal to the statement; no overdue alert.
- **Don't assert:** REQ-046's own screens and log (TC-46).

#### TC-15-L5: A new billing run adds the new month and due date
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner; treasurer runs billing (REQ-008). **Tags:** TZ×2 · Provisional — SA-001 follow-up (QE triage: `openBills` asserted at API)
- **Expected:** Balance up by the new bill; "Due {new date}"; "No dues billed yet" replaced for a new household.
- **Don't assert:** —

#### TC-15-L6: Opening the dashboard costs a bounded number of reads
**Priority** P3 · **Type** Data integrity (cost) · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: emulator request log · NG-1 (v1.1)
- **Expected:** About 9–13 document reads per open (REQ-015); the banner and pop-up query runs once per session (not again when the dashboard is reopened in the same session); the card's newest-3 query runs at most once per open.
- **Don't assert:** an exact number; whether the card shares the banner's query (REQ-015 says one shared fetch, REQ-016's review gives the card its own query: NG-1).

#### TC-15-L7: A partial approval is applied to the oldest overdue month first
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-ROBERTO) open; treasurer approves ₱1,000.00. **Tags:** (v1.1: new, TC-12 G-2) · TZ×2 · Provisional — SA-001 follow-up (QE triage: `openBills` asserted at API)
- **Expected:** Without reload: warning "2 months overdue · ₱2,600.00"; tile "₱2,600.00", "Was due Sep 30, 2026"; the statement shows September 2026 with ₱800.00 left.
- **Don't assert:** —

#### TC-15-L8: An approval that clears the oldest month drops it from the count
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-ROBERTO) open; treasurer approves ₱1,800.00. **Tags:** (v1.1: new, TC-12 G-2) · TZ×2 · Provisional — SA-001 follow-up (QE triage: `openBills` asserted at API)
- **Expected:** Warning "1 month overdue · ₱1,800.00"; tile "Was due Oct 31, 2026".
- **Don't assert:** —

#### TC-15-L9: After every writer, `openBills` equals a full recalculation from the bills and the paid total
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer writes; QE reads with the admin SDK. **Tags:** Provisional — SA-001 follow-up · (v1.1: new, r5 Data changes; TC-12 G-2, TC-14 G-1) · Staging note: admin SDK
- **Action:** On one fixture household, in turn: billing run, partial approval, full approval, void, REQ-046 correction.
- **Expected:** After each, `openBills` equals the oldest-first allocation of `paidCentavos` over all the household's bills (periods, due dates, outstanding amounts), and `balanceCentavos` agrees with it.
- **Don't assert:** array order beyond due date; field names other than those in REQ-015.

#### TC-15-L10: Voiding an older payment re-allocates from the total, not by undoing its own lines
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-ROBERTO) open; treasurer approves ₱1,800.00 then ₱1,000.00, then voids the ₱1,800.00. **Tags:** (v1.1: new, REQ-014 r7 G-1) · Cross-reference TC-14 · TZ×2 · Provisional — SA-001 follow-up (QE triage: `openBills` asserted at API)
- **Expected:** After the void: warning "2 months overdue · ₱2,600.00" (the ₱1,000.00 now goes to September first); tile "₱2,600.00"; equal to the statement.
- **Don't assert:** —

#### TC-15-L11: Approvals and voids write no per-bill paid amount and don't change bill documents
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer writes; QE reads with the admin SDK. **Tags:** Provisional — SA-001 follow-up · (v1.1: new, r5; TC-12 G-2) · Staging note: admin SDK
- **Expected:** `openBills` entries carry only period, due date and outstanding amount; no bill document's fields change on approve or void.
- **Don't assert:** —

#### TC-15-L12: Cancelling the only overdue bill clears the alert and shows "You are fully paid"
**Priority** P1 · **Type** Integration · **Layer** TBD · **Writes** Yes
**Role:** Homeowner (U-CX, HH-CX) with the dashboard open; treasurer cancels the bill (REQ-046). **Tags:** (v1.2: REQ-015 r6 `@r6-new` "A cancelled overdue bill clears the alert"; REQ-046 r3 "any bill at ₱0.00 reads Cancelled") · Provisional — SA-001 follow-up (`openBills`) · **Owner of this scenario** (v1.2 review fix PA-2): TC-46-B11 is retired to this case; TC-46 keeps the cancel action itself · TZ×2
- **Setup:** HH-CX at Dec 5, 2026 09:00 Manila: the alert reads "1 month overdue · ₱1,800.00".
- **Action:** The treasurer cancels the November 2026 bill with reason "Billed in error".
- **Expected:** Without a reload: no overdue alert; the tile reads "₱0.00" and "You are fully paid" (not "No dues billed yet", since a bill exists; no "Due" or "Was due" line); equal to the statement.
- **Don't assert:** the statement's "Cancelled" row (TC-09).

#### TC-15-L13: `summariseOpenBills()` returns the oldest unpaid due date with the open bills
**Priority** P1 · **Type** Data integrity · **Layer** TBD · **Writes** No
**Role:** none (plain function, no clock read). **Tags:** (v1.2: REQ-015 r6 Data changes, REQ-046 decision 12) · **Owner of the helper's cases** (v1.2 review fix PA-1: L13 to L15 own `summariseOpenBills()`; TC-46-N1 and N2 are retired to L15) · Two time zones (run under `TZ=Asia/Manila` and `TZ=UTC`; due dates are Manila `YYYY-MM-DD` strings, so the result is the same)
- **Input:** Bills October 2026 (₱1,800.00, due "2026-10-31") and November 2026 (₱1,800.00, due "2026-11-30"); paid total ₱1,000.00.
- **Expected:** `openBills` is October ₱800.00 then November ₱1,800.00; `oldestUnpaidDue` is "2026-10-31", equal to `openBills[0].dueDate`.
- **Don't assert:** the order of fields inside an entry.

#### TC-15-L14: With nothing open, `summariseOpenBills()` returns no open bills and a null oldest unpaid due date
**Priority** P2 · **Type** Boundary · **Layer** TBD · **Writes** No
**Role:** none (plain function). **Tags:** (v1.2: REQ-046 decision 12) · Two time zones (as L13)
- **Input:** As L13, with paid total ₱3,600.00; then again with ₱4,000.00 (credit).
- **Expected:** Both times `openBills` is empty and `oldestUnpaidDue` is null (not "", not "2026-11-30").
- **Don't assert:** —

#### TC-15-L15: A bill cancelled to ₱0.00 is not an open bill and never the oldest unpaid due date
**Priority** P1 · **Type** Boundary · **Layer** TBD · **Writes** No
**Role:** none (plain function). **Tags:** (v1.2: REQ-015 r6 Data changes "A bill whose due is ₱0.00 (cancelled) is not an open bill"; REQ-046 r3) · Two time zones (as L13) · **v1.2 review fix PA-1:** also proves TC-46-N1 (cancel the only open bill) and N2 (cancel the oldest of two), which are retired to this case
- **Input:** October 2026 billed ₱1,800.00 and corrected by −₱1,800.00 (due ₱0.00); November 2026 ₱1,800.00 open; paid total ₱0.00. Second input: October as before and November also cancelled to ₱0.00. Third input (TC-46-N1's): November 2026 only, cancelled to ₱0.00.
- **Expected:** First: `openBills` is November only; `oldestUnpaidDue` "2026-11-30" (the two bills have **different** due dates, so a helper that took `openBills[last]` or the cancelled bill's date fails; SA-20). Second and third: `openBills` empty; `oldestUnpaidDue` null.
- **Don't assert:** —

## X. Exploratory charters

#### TC-15-X1: 20 minutes trying to make the dashboard and statement disagree
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** Homeowner with a treasurer in a second session. **Tags:** (v1.1: charter widened)
- **Charter:** Submit, approve (full and partial), reject, void and correct while switching between dashboard and statement, around a due date and with the phone clock moved; watch the "Due" / "Was due" date as well as the figures; note any moment the two differ. Time-box 20 min.

#### TC-15-X2: 15 minutes on a cheap Android phone on 3G
**Priority** P3 · **Type** Exploratory · **Layer** Manual · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Charter:** Cold start, background and resume, airplane mode, rotate; watch for fake zeros, stale figures, frozen placeholders. Time-box 15 min.

---

## Cases that hinge on open decisions

| Open item | Who decides | Cases |
|---|---|---|
| D2: penalties and grace period | HOA board | C-block written for "no grace period"; C15 |
| ~~Overdue alert mentions notices before R2~~ **Closed in v1.2** (Q26, REQ-015 r6 decision 5: no) | Owner | C10 (unblocked) |
| DPO confirms decision 4 (sale rule) and REQ-010 decision 7 (pre-link summary readable) | HOA board | D10, D15–D17, D20, B12 run as approved |
| `openBills`, `config/features`, `memberOf` not in SA-001 | Sol Arch | Provisional: B20, C16, G1–G8, L9, L11, L12 |
| New gaps NG-1 to NG-3, NG-5, NG-7 (NG-6 withdrawn; **NG-4 closed in v1.2** by Q27) and NG-8 (v1.2) | BA | See Requirement gaps; each case names only the part that waits |

## Re-alignment (2026-12-13)

**v1.2, R1 re-alignment.** Sources: [R1-BLOCKED-CASES-PROPOSALS](../requirements/R1-BLOCKED-CASES-PROPOSALS.md) (owner: "Accept all (Recommended)", 2026-12-13): Q26 (C10), Q27 (G5), Q8 (checked: not this screen), "Cases with one part held (S3)"; [R1-REQ-REVISIONS-SOL-ARCH-REVIEW](../requirements/R1-REQ-REVISIONS-SOL-ARCH-REVIEW.md) (REQ-015 r6: supports; should-fix 6); REQ-015 **r6**; REQ-046 r3.1 decisions 8 and 12 and its "Changes to other REQs" row for REQ-015. Layers on triaged cases are kept; new and rewritten cases read **Layer TBD** for QE.

| Case | What happened | Why |
|---|---|---|
| C10 | **Unblocked and rewritten** (Layer TBD; P3 → P2): the alert has no notices line in R1 | Q26, decision 5 |
| G5 | **Unblocked and rewritten** (Layer TBD; P3 → P2): a guard who isn't a member is refused | Q27, decision 6; NG-4 closed |
| G3 | **Rewritten** (Layer TBD): adds treasurer and board as allowed readers | r6 role list |
| L4 | **Rewritten** (Layer TBD) to r6's concrete scenario: −₱200.00 → "₱1,600.00", "Due Dec 31, 2026" | r6 `@r6-new` "A correction updates the tile" |
| G6 | **New**: guard who is also a member is allowed | r6 `@r6-new` |
| G7 | **New**: empty `memberOf` list refused | should-fix 6 |
| L12 | **New**: cancelled overdue bill clears the alert; "You are fully paid" | r6 `@r6-new` |
| L13, L14, L15 | **New**: `summariseOpenBills()` returns `oldestUnpaidDue`; null when nothing open; a ₱0.00 bill isn't open | r6 Data changes, REQ-046 decision 12 |

**Counts after the review fixes: 129 live, 46 P1, Blocked 2 → 1 (C15 on D2; no Q answers it), 1 retired; 7 new (3 P1).** Re-alignment counts before the review: Before (v1.1): 122 live, 43 P1, 2 Blocked (C10 owner question; G5 held by QE on NG-4; QA's C15 "Blocked — D2" tag is run as Planned by QE), 1 retired (C7). After (v1.2): **128 live, 46 P1, Blocked 2 → 1 (C15 on D2), 1 retired**; 6 new (3 P1: L12, L13, L15); 4 rewritten (C10, G3, G5, L4); 2 unblocked (C10, G5). **C15 keeps "Blocked — D2"** (the board's penalties decision; no Q answers it; QE runs it as Planned under R1's rule). No working-default case (Q14, Q21, Q24 don't touch this screen).

### Review fixes (2026-12-13)

Sources: QA-R1-REALIGN-PEER-REVIEW-A (PA-n), SA-R1-REALIGN-REVIEW (SA-n), and the coordinator's fix plan.

| Finding | What I did |
|---|---|
| PA-1 | The fix plan keeps L13 to L15 here (REQ-015 owns the helper); L13 and L15 say so; L15 gains TC-46-N1's input; TC-46-N1, N2 are retired to L15 in TC-46 |
| PA-2 | L12 is the owner; TC-46-B11 is retired to it in TC-46 |
| PA-18 | Blocked reported as "2 → 1 (C15 on D2, no Q answers it)" here and in the coverage row |
| SA-17 | New **G8**: a removed admin office member with a stale `admin` token is refused; fixture S-ADMIN-X |
| SA-20 | L15 states why its two due dates differ |
| SA-16 | **Not applied:** QA leaves Layer TBD (QE assigns). Sol Arch's suggestions for QE: rules for G3, G5 to G8; Unit for L13 to L15 |

**Q8 (board view-only note) in this plan:** no change. The note is for board pages (TC-02-E1 owns the board's Dashboard); this is the homeowner dashboard. Whether it shows on "My household" for a board member who is also a homeowner is NG-8.

**Cases with one part held (S3), unchanged:** E4, L6 (NG-1); C14, C16, K6 (NG-2); B19 (NG-3); E9 (NG-5); F4 (NG-7, same as TC-16 NG-5). No Q answered them.

**Owned elsewhere, not added here:** each writer's own `oldestUnpaidDue` wiring (TC-12-C32/C33, TC-14-F22/F23, TC-08, TC-46); the cancel and correction actions (TC-46); the statement's "Cancelled" row (TC-09).

**Register, plan:** register rows 5 (helper, ₱0.00 bills), 5a (`oldestUnpaidDue`, deliberately not read here) and 14 (role list); fixtures gain HH-CX, S-GUARD-HO, U-EMPTY; Acceptance gains three r6 scenarios and the changed overdue scenario; Regression gains the helper's writers and the narrowed read rule. **Smoke:** unchanged.

## v1.1 change log

Source moved from REQ-015 **r4** to **r5** (answers to v1 gaps G-1 to G-9, TC-12 G-2 and TC-14 G-12). Also checked against REQ-016 r6 (footer on the dashboard card, live banner, card query) and REQ-017 r7 (order of blocking screens). SA-001 r3 Final re-checked: `paidCentavos`, `ledger.js`, `aging.js` are in it; `openBills`, `config/features`, `memberOf` are not, so the provisional tag stays on those cases only.

**Layers.** v1 was never QE-triaged, so every case, new or changed, kept the Layer placeholder for QE. *(QE triage, 2026-12-07: every live case now has its layer; see Layer legend and QE triage.)*

**Retired (1), id kept, never reused:**
- **C7** "The alert amount excludes a bill not yet due while the tile shows the full balance": duplicate scenario (owner rule 2026-11-30, test each scenario once). Covered by C18 (r5 scenario), C6 (partly paid amount) and B9 (U-PART's tile date). No v1 case is contradicted by r5.

**Changed: expected result now follows r5's answer (gap tag removed)** (15):
- A2 G-1: heading is "Welcome back" with no name; P3 → P2 (peer review).
- B2, B3, B4 G-5: "Pay with QR" shown when fully paid, in credit and with nothing billed.
- B7 G-3: "You are fully paid" shows beside "awaiting approval".
- B9 G-2: tile shows the earliest not-yet-due date.
- B15 G-4: credit wins over "No dues billed yet"; P3 → P2; uses new fixture HH-OC.
- D2, D10, D13 G-7: "Approved · {OR no.}"; pre-link "Approved · Made before you joined", no OR number; D13 adds reasons and pre-link forms, P3 → P2 (peer review).
- D4, D5 G-7 / TC-14 G-12: "Rejected: {reason}", "Void: {reason}"; both P2 → P1 (acceptance); D5 drops the struck-through amount.
- F4, F5 G-8: per-card error copy and "Try again"; F4 also tagged NG-7 (peer review).
- G3 G-9: a person with no household is refused.
- (C7, the ninth G-6 case, is retired above.)

**Changed for another r5 / REQ-016 / REQ-017 reason** (8):
- A1: greeting uses the first word of the name; fixture U-JUAN renamed "ZZJuan Dela Cruz" (v1's "ZZ Juan" would greet "ZZ").
- C10: re-checked, **still Blocked — owner question** (r5 lists the line, Open questions still asks).
- C16: NG-2 tag (opening balance count wording); the tile half moved to B20. C14: "Don't assert" now cites NG-2.
- E4, L6: NG-1 tag (card liveness; card query vs "one shared fetch"); L6 no longer asserts "one query, not three".
- J5: privacy notice comes before the pop-up (REQ-017 r6).
- X1: charter widened to partial payments and "Was due".

**Changed for the peer review or the owner's 2026-11-30 rules** (11):
- B5, D1, D3, D6: Setup names which of HH-A's 3 newest payments the case needs (MF-1).
- B11: the tile's date line when stored data disagrees (enumeration row 17).
- B12, H7: fixture HH-S1 in place of "HH-A after sale" (MF-1).
- C5: instants re-chosen so they separate Manila from UTC and from a reading that runs ahead, with the arithmetic (peer review; verified, the reviewer's 08:30 suggestion didn't separate them either).
- C8: rewritten as the move into credit (v1's "credit covering an overdue bill" can't exist).
- G1: only the four dashboard flags set false; `emailInvites` left alone.
- J4: narrowed to Back from Announcements; the other Back paths are B13, C11, D7 (test each scenario once).

**Fixed clock and TZ×2 only (owner rule 2026-11-30; not counted as changed)** (10): B1, C1, C2, C3, C4, C6, C9, C15, C17, L5 now name concrete dates on the fixed test clock and carry TZ×2. Every other date-dependent case got the same while it was being changed or added (25 cases carry TZ×2 in all).

**New (30), Layer left for QE (filled in at QE triage, 2026-12-07):**
- A6 banner above content · A7 space-padded name.
- B16 two not-yet-due bills · B17 nothing billed plus pending · B18 pending doesn't lower the warning · B19 QR not set up (NG-3) · **B20** owed opening balance, no bills, "Was due" (peer review MF-2).
- C18 overdue plus current (r5 scenario) · C19 "Was due" (r5 scenario) · C20 "Due" → "Was due" at Manila midnight (the before-midnight half is C4's) · C21 partly paid earliest bill sets "Was due".
- D14 receipt failed · D15 pre-link pending · D16 pre-link rejected, no reason · D17 pre-link void, no reason · D18 reason escaped · D19 long reason wraps · D20 direct read of a pre-link payment (accepted exposure, REQ-010 decision 7) · **D21** own payment never "Made before you joined" (REQ-009 r5 G-2).
- E8 payment-account footer on the card · E9 important announcement on the card (NG-5).
- F7, F8 per-card "Try again".
- G4 not-linked screen makes no `config/features` read · G5 guard read (NG-4).
- L7 partial approval oldest first · L8 approval clears a month · L9 `openBills` equals full recalculation · L10 void re-allocates from the total · L11 no per-bill paid amount.

**Fixtures:** U-JUAN renamed; HH-A given a newest-first order; HH-A2, HH-S1, HH-S2, HH-OC added ("HH-A after sale" replaced by HH-S1 / HH-S2); S-TREAS and U-ANA added to the accounts table; U-NONAME defined as a Google account with no profile name; every fixture's dates fixed against the test clock (Nov 15, 2026 09:00 Manila).

**Register and enumerations:** register rows 1, 3, 5–11, 13–16 added or changed (v1.1); the balance-tile enumeration gains rows 2, 3, 5, 11–14, 12a and the impossible rows 16–17; a recent-payments status enumeration is new.

## Peer review (v1.1)

**Verdict:** Pass with must-fix (independent QA, 2026-11-29). All items applied on 2026-12-07, after the owner's go to resume.

| # | Item | Applied? |
|---|---|---|
| MF-1 | HH-A can't serve every case; give it a newest-first order, sequence or add households, state each case's top 3 | **Applied.** HH-A ordered (pending, approved preparing, approved ready, rejected, voided); new HH-A2 carries REQ-015's rejected / void / OR-00093 trio; HH-S1 / HH-S2 replace "HH-A after sale" so each pre-link status is in someone's top 3; B5, D1–D6, D10, D13, D15–D17, D20 state the payment they need; writing cases run last or on a fresh seed |
| MF-2 | Enumeration row for an owed opening balance with no bills | **Applied.** Row 12a; new case B20; C16 keeps the warning |
| SF-1 | Mark impossible combinations; is C8 hollow? | **Applied.** Rows 16 and 17; C8 was hollow and is rewritten as the move into credit; B11 says what the date line does |
| SF-2 | S-TREAS and U-ANA missing from the accounts table | **Applied.** Both added |
| SF-3 | `config/features` also holds `emailInvites` | **Applied.** G1 limited to the four dashboard flags; TC-04's email-invite switch cases added to Regression (cited as REQ-004 Sol Arch answer 15; it is not an owner decision) |
| SF-4 | A2 to at least P2; look again at D13 | **Applied.** A2 P2; D13 P2 (it carries part of an r5 scenario) |
| SF-5 | C5's instants | **Applied, differently from the suggestion.** Checked: Manila is UTC+8, so 07:30 and 08:30 Manila on the due date both fall on the due date in UTC too and separate nothing. C5 now uses Dec 1 07:30 Manila (= Nov 30 23:30 UTC; overdue, catches a UTC or behind-Manila "today") and Nov 30 23:30 Manila (= Dec 1 05:30 in UTC+14; not overdue, catches a "today" running ahead), with the arithmetic in the case |
| Nit | Cite REQ-009 r5 in Depends on | **Applied** |
| Nit | Mention NG-7 in F4's body | **Applied** |
| Nit | Change-log category for D2, D10, D13 to match their tags | **Applied.** Moved under the gap answers (G-7) |
| Owner rule | Date cases in two time zones; never today's real date | **Applied.** Fixed test clock; TZ×2 tag (Asia/Manila and America/Los_Angeles) on 25 cases |
| Owner rule | Test each scenario once | **Applied.** C7 retired; C20 and J4 narrowed to their own behaviour; C16 / B20 split warning and tile |
| Found while fixing | NG-6 is already answered: REQ-010 decision 7 (owner, "accept", 2026-11-28; DPO to confirm) | **Applied.** NG-6 withdrawn; D20 asserts the accepted exposure |

## Coverage summary

| Block | Scope | Cases | P1 | New in v1.1 | Changed in v1.1 | Retired | Blocked | NG-tagged |
|---|---|---|---|---|---|---|---|---|
| A | Greeting and layout | 7 | 1 | 2 | 2 | 0 | 0 | 0 |
| B | Balance tile | 20 | 8 | 5 | 9 | 0 | 0 | 1 |
| C | Overdue warning | 20 | 9 | 4 | 5 | 1 | 2 | 2 |
| D | Recent payments | 21 | 9 | 8 | 8 | 0 | 0 | 0 |
| E | Announcements card | 9 | 2 | 2 | 1 | 0 | 0 | 2 |
| F | Loading and error states | 8 | 1 | 2 | 2 | 0 | 0 | 1 |
| G | Released features | 5 | 2 | 2 | 2 | 0 | 0 | 1 |
| H | Roles and privacy | 8 | 4 | 0 | 1 | 0 | 0 | 0 |
| J | Navigation | 5 | 1 | 0 | 2 | 0 | 0 | 0 |
| K | Usability | 6 | 0 | 0 | 0 | 0 | 0 | 0 |
| L | Derived figures refresh | 11 | 6 | 5 | 1 | 0 | 0 | 1 |
| X | Exploratory | 2 | 0 | 0 | 1 | 0 | 0 | 0 |
| **Total** | | **122** | **43** | **30** | **34** | **1** | **2** | **8** |
| **v1.2** (R1 re-alignment) | G +2, L +4; C10, G3, G5, L4 rewritten | **128** | **46** | 6 new | 4 rewritten | 1 | **2 → 1** (C15 on D2; no Q answers it) | **7** (NG-4 closed: G5) |
| **v1.2 review fixes** | G +1 (G8) | **129** | **46** | 7 new | 4 rewritten | 1 | 1 | 7 |

"Cases" counts live cases; the retired C7 keeps its id (123 ids). v1 had 93 cases (34 P1). v1.1: 93 − 1 retired + 30 new = **122 live cases**, **43 P1** (34 from v1, D4 and D5 raised to P1, and 7 new: C18, C19, D16, D17, L7, L9, L10). "Changed" = 34 (15 gap answers + 8 other REQ reasons + 11 peer review or owner rule); the 10 fixed-clock-only cases aren't counted. "Blocked" = C10 (owner question) and C15 (D2); the C-block as a whole is written for R1's rule. Every Gherkin scenario in REQ-015 r5 maps to at least one case (Acceptance table). Every mandatory type is covered: negative (H, F2, F4, F5, G2–G4, B19, D16, D17, D20), boundary (C2–C6, C17–C21, B2, B3, B6, B15–B17, B20, D1, D11, D19, A2, A7), usability (K, F1, F6–F8, A3, A4, D19), navigation (J, B13, C11, D7, E3, H3–H6).

## Requirement gaps for the BA

### G-1 to G-9 (raised in v1): all answered by REQ-015 r5

| # | Gap (v1) | r5 answer | Cases updated |
|---|---|---|---|
| G-1 | First name and fallback | First word of `users/{uid}.name`; "Welcome back" with no name | A1, A2, A7 |
| G-2 | Which due date | Earliest not-yet-due; "Was due {earliest unpaid}" when all are overdue | B9, B16, C18–C21 |
| G-3 | Fully paid with pending | Both lines | B7 |
| G-4 | Opening credit, no bills | Credit wins | B15 |
| G-5 | "Pay with QR" when nothing is owed | Always shown, unless the QR isn't set up or the lot is inactive | B2–B4, B19 |
| G-6 | Alert amount | Overdue bills only | C18 (C7 retired as a duplicate) |
| G-7 | Payment-row words and reasons | "Pending approval / Approved · {OR no.} / Rejected: {reason} / Void: {reason}"; pre-link status and label only | D2, D4, D5, D10, D13, D15–D17 |
| G-8 | Per-card error copy | "Couldn't load your payments. Try again." / "Couldn't load announcements. Try again." with "Try again" | F4, F5, F7, F8 |
| G-9 | `config/features` for no household | Not read; rules allow members and staff only | G3, G4 |

### New gaps found in REQ-015 r5 (v1.1)

Cases citing these assert only what holds under every reading.

| # | Gap | Where it bites |
|---|---|---|
| NG-1 | **The announcements card: live, and shared?** REQ-016 decision 8 (b) keeps the banner and pop-up live while the portal is open; it doesn't say whether the dashboard card also updates when an announcement is deleted or edited. REQ-015 says the card uses "one shared fetch with the banner and the pop-up", but REQ-016's Sol Arch review gives the card its own query (`status == 'live'` by `postedAt`, limit 3), which it must be, since the card lists announcements whose banner has ended (E5) | E4, L6 |
| NG-2 | **An overdue opening balance on the alert.** The statement says "2 periods overdue and an earlier balance" / "Earlier balance overdue" (REQ-009); the dashboard alert only has "{n} month(s) overdue". Is an overdue opening balance counted as a month, and does the dashboard keep "months" while the statement says "periods" for the same count? | C14, C16, K6 |
| NG-3 | **When the QR isn't set up**, "Pay with QR" hides: does anything replace it on the tile (REQ-010's "Online payment isn't set up yet. Pay at the admin office for now."?), and does the overdue alert's "Pay now" hide too? Also, "or the lot is inactive" can't arise for a linked member under REQ-004 decision 9 (c); drop it or say when it applies | B19, C11 |
| NG-4 | ~~**Does "staff" in `config/features`' read rule include the guard role?**~~ **Closed in v1.2** by R1-BLOCKED Q27 and REQ-015 r6 decision 6: no; admin office, treasurer and board only, guards only as members | G5, G6 |
| NG-5 | **Does the dashboard card label important announcements** "Important", as the Announcements list does (REQ-017)? | E9 |
| ~~NG-6~~ | **Withdrawn (peer-review round, 2026-12-07):** already answered by REQ-010 decision 7 (owner approved "accept", 2026-11-28; DPO to confirm): the household-visible payment summary keeps the reason, the reference's last 4 digits and the submitter's uid, hidden on screen only. Not a gap | D20 asserts the accepted behaviour |
| NG-7 | **Two wordings for one announcements load failure:** the dashboard card "Couldn't load announcements. Try again." and the Announcements page "Couldn't load announcements. Check your connection and try again." (REQ-016 G-14). Intended, or align? | F4 |

### New gaps found in REQ-015 r6 (v1.2)

| # | Gap | Where it bites |
|---|---|---|
| NG-8 | **The board's "View only" note on "My household".** R1-BLOCKED Q8 puts "View only. Board members can't change records." on every board page (REQ-002 r5). A board member who is also a homeowner switches to "My household" and sees this dashboard, where "Pay with QR" works. Recommended reading: the household view is not a board page, so no note; please state it in REQ-002 or REQ-015 | H-block (no case asserts the note either way) |
| NG-9 | **A cancelled bill with money waiting.** REQ-015 r6's scenario covers a cancel with nothing pending. If a ₱1,800.00 payment is pending when the only bill is cancelled, the tile reads "₱0.00", "You are fully paid" and "₱1,800.00 awaiting approval" (enumeration row 7), and approving it later leaves ₱1,800.00 credit. Is any hint wanted that the waiting payment is now an advance? | L12 (asserts the case with nothing pending) |

## QE triage

*QE-owned. Triaged 2026-12-07 against TC-15 v1.1 (owner-approved 2026-12-07, "Approve all six"), REQ-015 r5, REQ-016 r6, REQ-017 r7 and SA-001 r3 Final. QA owns everything above this line. QE changed only:*

- *the **Layer** field of the 122 live cases (C7 is retired and not triaged);*
- *the Tags line of L2, L4, L5, L7, L8 and L10, which gained `Provisional — SA-001 follow-up (QE triage: …)` (finding 1);*
- *two words in the v1.1 change log that named the Layer placeholder, so the file no longer carries it.*

### Shape

| Layer | Cases | P1 | Of the 120 automated | Blocked | NG-n part held | Provisional | Notes |
|---|---|---|---|---|---|---|---|
| Unit | 43 | 18 | 36% | 1 (C10) | 3 | 2 | `shared/domain/`, `web/src/features/dashboard/`, `web/src/features/dues/` (Dev). 17 run in two time zones (C5 in three) |
| API | 18 | 8 | 15% | 1 (G5) | 2 | 11 | Emulator only. 4 use the injectable server clock in two time zones (L5, L7, L8, L10) |
| UI | 59 | 17 | 49% | 0 | 3 | 2 | 6 in the `mobile` project (A3, A4, A6, D9, D19, K1); 9 `exclusive` (A6, B19, E1, E6, E7, E8, G1, J5, L6); 3 add no new test (A5, J2, H8 run in TC-02's and TC-04's tests); 4 use the browser clock in two time zones (B1, C1, C3, C9) |
| Journey | 0 | 0 | — | 0 | 0 | 0 | The dashboard isn't a critical flow of its own |
| Manual | 2 | 0 | — | 0 | 0 | 0 | X1, X2 charters |
| **Total** | **122** | **43** | | **2** | **8** | **15** | **118** automated cases runnable once the app exists, plus 2 charters |

**The shape is UI-heavy (49%), above the 10% aim.** Most of the 59 are things only a browser can show: layout at 375 px and 320 px, contrast, 44 px targets, headings, focus, menu highlight and Back, per-card fault isolation ("Try again" reloads one card only), live refresh through the listeners, markup rendered as text, and nothing private in the DOM. Everything that is a rule went to Unit or API. Finding 9 names the cases that could still move down, and QE is raising the shape with Sol Arch.

### Status rules applied

- **Nothing is Automated.** The real app doesn't exist (`main` holds only the mock-ups). Every row is Planned, Blocked, NG-n part held or *provisional*.
- **Blocked (2):**
  - **C10:** the owner question "Does the overdue alert mention notices before notices exist?" is still open in REQ-015 r5. Its layer is **Unit** (the alert's second line is copy in the dashboard summary), so the test is one assertion to add when the owner answers.
  - **G5:** NG-4 (does "staff" in the `config/features` read rule include the guard?). The case's only other assertion, that the guard app shows no homeowner tiles, is already H5's, so nothing is left to run until NG-4 is answered (finding 4).
- **Not blocked: C15 and the rest of the C-block.** QA tagged C15 *Blocked — D2*. D2 (penalties and grace period) would change "overdue" for the whole C-block if the board adds them, but R1's rule is defined: no grace period, no penalty. C15 asserts that rule, like C1–C21. QE runs C15 now as **Planned** and re-triages the C-block if D2 is answered with penalties (finding 3).
- **NG-n part held (8):** the case is automated now without the part its NG names:
  - B19 (NG-3: what replaces "Pay with QR", and whether "Pay now" hides);
  - C14, C16 (NG-2: "months" vs "periods", an overdue opening balance's wording);
  - K6 (NG-2: the "Where it bites" table names it; its "overdue" word check holds back the count wording);
  - E4, L6 (NG-1: whether the card is live, and whether it shares the banner's query);
  - E9 (NG-5: an "Important" label on the card);
  - F4 (NG-7: the dashboard and page wordings for one failure).
- **Provisional (15):** the case asserts a field or rule SA-001 r3 Final doesn't carry yet:
  - QA's nine: B20, C16 (`openBills` from the R-8 import); G1–G5 (`config/features`, `memberOf`); L9, L11 (`openBills`);
  - **six added at triage** (finding 1): L2 (`pendingCentavos`), L4, L5, L7, L8, L10 (`openBills`), because at API they read the stored summary.

  At Unit, B20 and C16 don't read Firestore, but they keep the tag: the shape of the import's `openBills` entry is what's provisional.
- **Owner-accepted exposure:** D20 asserts REQ-010 decision 7 as approved ("accept", 2026-11-28; DPO to confirm). If the DPO refuses, D20 and D16/D17 are re-triaged.
- **Writes field unchanged.** B11, B16–B18, C18, D14 and D21 say *Writes Yes* because QA planned them as staging seeds. At Unit they write nothing; the field is QA's and is left as written.

### Where the cases went, and why

- **Unit (43).** Every rule with no server in the way. These run in milliseconds and carry most of the boundary cases.
  - **Balance-tile state** (enumeration rows 1–12a, 16, 17): B2–B9, B11, B15–B18, B20. Each row is one input to `dashboardSummary`. B11's "stored balance wins" is a rule on what the tile reads, so it is Unit, not a seeded mismatch.
  - **Overdue alert and the date line:** C2, C4, C6, C10 (blocked), C14 (with B10), C15–C21. The alert counts **overdue bills only**; "Due" takes the earliest not-yet-due date, and "Was due" the earliest unpaid one.
  - **Manila dates:** C4 (23:59:59), C5 (the instants that separate Manila from UTC and from a "today" that runs ahead), C17 (year end), C20 (midnight flip). All run on an injected instant in two time zones (C5 in three).
  - **C8 is Unit** because its point is enumeration row 16, "never an outstanding bill with a credit": `ledger.allocate` over HH-C's bills with ₱4,000.00 paid gives no open bill, and the summary of that gives no warning, a ₱400.00 credit and no date line. The live update after approval is proved by C9 and L1.
  - **Dashboard and statement agree** (B10, C14): both summaries over every fixture household's seeded state, in two time zones. One test reports both ids, and TC-09-S1 too (Cross-plan overlaps).
  - **First name:** A1 (the heading from name, lot and HOA name), A2 (no name), A7 (padded name). TC-01-A1 already proves at UI that the greeting shows on screen after sign-in, and H1 proves the lot.
  - **Shared payment row:** D2–D5, D10, D14, D15, D21. The row's words, OR number and receipt control follow from the payment, the viewer's uid and `linkedAt`, and its receipt state. D21 ("your own payment is never 'Made before you joined'") is one condition in the same rule.
  - **Card states:** D8 and E2 ("No payments yet." and "No announcements yet." only when loaded and empty, never while loading or after an error).
  - **Glossary words:** K6, in the copy module.
- **API (18).** What rules, writers and queries decide.
  - **Reads and refusals:** H2 (another household's document and payments), H7 (nothing of the seller in the household document), D20 (a pre-link payment's readable fields), B12 (a new owner reads the lot's full stored balance), G2 (no client writes `config/features`), G3 (members and staff read it; no household is refused, with the permission error asserted), G5 (blocked).
  - **The announcement-card query**, run as the app runs it under a homeowner's rules: E4 (a deleted one is gone and the next newest takes its place), E5 (a banner end date doesn't remove it), E9 (an important one is listed in posting order).
  - **The household summary after each writer**, in one seeded writer sequence: L2 (reject: pending down, balance and `openBills` unchanged), L4 (REQ-046 correction), L5 (billing run), L7 (partial approval: September ₱800.00 left first), L8 (an approval clears the oldest month), L9 (`openBills` equals a full recalculation after every writer), L10 (voiding an older payment re-allocates from the total), L11 (no per-bill paid amount; bills untouched). How the summary *looks* on the dashboard is the Unit summary's job; the server's job is to store the right summary.
- **UI (59).** What only the browser shows or does:
  - **wiring, one per card:** B1 (tile), C1 (alert above the tile with "Pay now"), D1 (payments card: 3 newest, order, fields), E1 (announcements card), H1 (own household only, by lot);
  - **the device clock:** C3 is the single wiring proof that the screen passes the phone's instant to the summary and derives "overdue" on read, with no write after midnight, run in Asia/Manila and America/Los_Angeles. At Dec 1 00:00:05 Manila, Los Angeles is still Nov 30, so a screen that takes its own local date fails;
  - **live refresh through the listeners:** C9 (the warning goes), L1 (approve: tile, pending and card), L3 (void: the warning comes back), D6 ("Preparing receipt…" becomes "Receipt PDF");
  - **privacy in the DOM:** D16, D17. The pre-link rejection and void reasons are in the client's data by design (REQ-010 decision 7), so only the DOM can prove they're absent from the card text, accessible name and `title`. D10 and D15 assert the row's label and controls, at Unit;
  - **text, not HTML:** D18 (a reason), E7 (an announcement);
  - **the QR setting's wiring:** B19 is UI, not Unit, because the risk is the dashboard not reading the payment settings at all. Hiding the button on a false flag is trivial;
  - **released features:** G1 (no tiles and no empty frames), G4 (the not-linked screen makes no `config/features` request);
  - **loading and errors:** F1–F8 (placeholders, offline, per-card errors and per-card "Try again");
  - **navigation:** A5, B13, C11, D7, E3, J1–J5, H3–H6, H8;
  - **layout and usability:** A3, A4, A6, B14, C12, C13, D9, D11, D12, D13, D19, E6, E8, K1–K5;
  - **cost:** L6 (read count from the emulator request log, `exclusive`).
- **Manual (2).** X1 and X2 are exploratory charters.

### Unit scenarios for Dev

Dev writes these with the feature; QE reviews them against this list. Paths follow SA-001 r3 §9 where it names them (`shared/domain/ledger.js`, `aging.js`, `dates.js`, `money.js`); `web/src/features/dashboard/` and `shared/domain/names.js` are proposed, since the §9 tree has no dashboard folder and no name helper (finding 6).

| Module (anticipated) | Cases | Seam it needs |
|---|---|---|
| `web/src/features/dashboard/dashboard-summary.js` (on `shared/domain/aging.js`, `dates.js`, `money.js`) | B2–B9, B11, B15–B18, B20, C2, C4, C5, C6, C8, C10 (blocked), C15–C21 | `dashboardSummary({ balanceCentavos, pendingCentavos, openBills, billsExist, qrSetUp, today })` → `{ alert: { months, amountCentavos, text } \| null, tile: { amountText, status: 'due' \| 'fully-paid' \| 'credit' \| 'no-bills', dateLine: { kind: 'due' \| 'was-due', date } \| null, pendingText \| null, payWithQr } }`. `today` is a Manila date the caller gets from `dates.manilaDate(instant)`; **no `Date.now()` inside**. C5 calls `manilaDate` with the case's instants, so the conversion and the summary are proved together. `billsExist` needs a source: SA-001's `billedCentavos > 0` would do (finding 2) |
| `web/src/features/dashboard/statement-agreement.test.js` (test only) | B10, C14 (also reports TC-09-S1) | Runs `dashboardSummary` and REQ-009's `statementSummary` over every fixture household's seeded state (HH-A, A2, B, C, M, CR, N, P, OB, OC, S1, S2) in both time zones. **Needs REQ-009's summary to be a plain function too** (TC-09's triage) |
| `web/src/features/dashboard/dashboard-heading.js` | A1 | `dashboardHeading({ name, lot, hoaName })` → heading text, using `firstName` |
| `shared/domain/names.js` (proposed; shared with the REQ-017 pop-up) | A2, A7 | `firstName(name)` → the first word after trimming, or `null` for empty or blank. The pop-up must call the same helper (TC-17-A2, finding 8) |
| `web/src/features/dues/payment-row.js` (shared with Dues & Payments) | D2, D3, D4, D5, D10, D14, D15, D21 | `paymentRow(payment, viewer)` → `{ statusText, orNo \| null, receiptControl: 'pdf' \| 'preparing' \| 'failed' \| 'void-pdf' \| null }`; `madeBeforeJoined(payment, viewer)` = `submittedAt < viewer.linkedAt` **and** `submittedBy !== viewer.uid`. The pre-link form carries no reason and no OR number. The failure state's copy is TC-13's |
| `web/src/features/dashboard/card-state.js` | D8, E2 | `cardState({ loading, error, items })` → `'loading' \| 'error' \| 'empty' \| 'items'` with each card's copy; empty only when loaded with no items |
| `web/src/features/dashboard/dashboard-copy.js` | K6 | The dashboard's glossary words ("Balance due", "credit", "awaiting approval", "overdue"), checked against the statement's copy module; never "paid" for a pending payment |

**Mutation check (owner rule 2026-11-30).** Run on `dashboard-summary.js`, `payment-row.js`, `names.js`, `card-state.js` and the parts of `aging.js` and `dates.js` these call. At least **85%** of deliberate breaks must be caught. The breaks QE expects the tests to catch include:

- `<` vs `<=` on the due date (C4, C20);
- UTC or local date in place of Manila (C5, C17);
- the latest date in place of the earliest, for both "Due" and "Was due" (B16, C19, C21);
- counting every open bill instead of overdue ones only (C18, C6);
- the plural (C2);
- the sign of the credit (B3, B15);
- "credit" losing to "No dues billed yet" (B15);
- dropping the pending line in any state (B7, B8, B17, B18);
- `<` vs `<=` on `linkedAt`, and removing the `submittedBy` check (D10, D21);
- printing the reason on a pre-link row (D16's model half, through D10/D15's assertions on `statusText`);
- "empty" while loading (D8, E2).

### Locator contract (asked of Dev)

TC-01's hooks (sign-in, not-linked screen) and TC-02's (menus, role switch, no-access page) still apply.

| Screen | Element | Hook |
|---|---|---|
| Dashboard | Screen, heading, lot, HOA name | `data-testid="screen-dashboard"`, `dashboard-heading`, `dashboard-lot`, `dashboard-hoa-name` |
| | Overdue alert, Pay now | `data-testid="overdue-alert"` (with its role or label), `data-action="pay-now"` |
| Balance tile | Tile, figure, status line, date line, pending line, Pay with QR | `data-testid="balance-tile"`, `balance-amount`, `balance-status` with `data-status="due \| fully-paid \| credit \| no-bills"`, `balance-date-line` with `data-date-kind="due \| was-due"`, `balance-pending`; `data-action="pay-with-qr"` |
| | Error, Try again, placeholder | `data-testid="balance-error"`, `data-action="retry-balance"`, `data-testid="placeholder-balance"` |
| Recent payments | Card, row, status text, OR number, receipt control | `data-testid="recent-payments"`, `payment-row` (with `data-payment-id`, `data-payment-status`, `data-pre-link="true \| false"`), `payment-status-text`, `payment-or-no`; `data-action="receipt-pdf"` (disabled while preparing) — **the same hooks as on Dues & Payments** (shared row) |
| | Empty, error, Try again, See all, placeholder | `data-testid="payments-empty"`, `payments-error`, `data-action="retry-payments"`, `data-action="see-all-payments"`, `data-testid="placeholder-payments"` |
| Announcements card | Card, item, footer | `data-testid="announcements-card"`, `announcement-item` (with `data-announcement-id`), `announcement-footer` |
| | Empty, error, Try again, See all, placeholder | `data-testid="announcements-empty"`, `announcements-error`, `data-action="retry-announcements"`, `data-action="see-all-announcements"`, `data-testid="placeholder-announcements"` |
| Banner (TC-16's) | Banner, × | `data-testid="announcement-banner"`, `data-action="dismiss-banner"` |
| Menu | Items | One `aria-current="page"`; TC-02's `data-testid="nav-<page>"` |
| Routes | Dashboard, Dues & Payments, Announcements, pay screen | Stable paths, named by Dev |

Loading placeholders carry `aria-busy="true"` so tests wait on state, never on sleeps.

### Spec files

**New (planned, none written yet).** API specs are in `tests/specs/api/`, UI specs in `tests/specs/ui/`. Every write-capable spec carries the environment guard. Writing UI cases (C9, D12, D18, D19, L1, L3) use their own `Automation `-prefixed seeded household, never HH-A's shared top 3.

| File | Layer | Cases | Concurrency |
|---|---|---|---|
| `api/dashboard-rules.spec.js` | API | B12, D20, H2, H7 | parallel-safe (own seed per file) |
| `api/config-features-rules.spec.js` | API | G2, G3, G5 (blocked) | parallel-safe (emulator reset per file; refused writes leave the document unchanged) |
| `api/dashboard-announcement-query.spec.js` | API | E4, E5, E9 | parallel-safe (own seed per file; asserts the newest 3 in its own reset emulator) |
| `api/dashboard-figures.spec.js` | API | L2, L4, L5, L7, L8, L9, L10, L11 (one serial writer sequence on one seeded household, one test per id; also reports TC-12-D9 and TC-12-C24, see overlaps) | parallel-safe (own seeded household) |
| `ui/dashboard-balance.spec.js` | UI | B1, B13, B14, C1, C3, C11, C12 | parallel-safe |
| `ui/dashboard-live.spec.js` | UI | C9, L1, L3 | parallel-safe (own seeded households) |
| `ui/dashboard-recent-payments.spec.js` | UI | D1, D6, D7, D11, D12, D13, D16, D17, D18 | parallel-safe |
| `ui/dashboard-announcements.exclusive.spec.js` | UI | E1, E6, E7, E8, A6, J5 (J5 also reports TC-17-J8) | exclusive: live announcements and the banner are app-wide |
| `ui/dashboard-loading-errors.spec.js` | UI | F1–F8 (fault injection with `page.route`, per page) | parallel-safe |
| `ui/dashboard-access.spec.js` | UI | G4, H1, H3, H4, H5, H6 | parallel-safe |
| `ui/dashboard-layout.spec.js` | UI | C13, E3, J1, J3, J4, K2, K3, K4, K5 | parallel-safe |
| `ui/dashboard-phone.spec.js` | UI (`mobile`) | A3, A4, D9, D19, K1 | parallel-safe |
| `ui/dashboard-config.exclusive.spec.js` | UI | B19, G1 | exclusive: they change `config/payment` and `config/features`, read by every session |
| `ui/dashboard-reads.exclusive.spec.js` | UI | L6 | exclusive: the emulator request log is project-wide |
| *(existing, no new test)* `ui/role-menus.spec.js::TC-02-A1` | UI | A5 | — |
| *(existing, no new test)* `ui/join-code-entry.spec.js::TC-04-C5` | UI | J2 | — |
| *(existing, no new test)* `ui/join-access.spec.js::TC-04-K18` | UI | H8 | — |

A6 runs in the `mobile` project inside the exclusive announcements spec.

**Smoke.** TC-15's two smoke items change existing rows; they add no cases:

1. **`SMK-owner-dashboard`** (rewrite): a homeowner fixture lands on the dashboard and sees "Welcome back", the balance tile with a figure and "Pay with QR", "Recent payments" and "Announcements", with no page error. Read-only; "Pay with QR" is not pressed.
2. **`SMK-owner-dashboard-no-tiles`** (new row; replaces the mock-up's tile assumptions in `SMK-owner-nav` / `SMK-owner-dashboard`): no "Next booking", "Open requests" or "Vehicles" tile.

**Support:** fixtures HH-A, A2, B, C, M, CR, N, P, OB, OC, T, S1, S2 and the accounts table mapped to `.env` names (`.env.example` with names only); an Admin SDK seed for `openBills`, `linkedAt` and `submittedAt`; Playwright projects for Asia/Manila and America/Los_Angeles; a Vitest script that runs the Unit suite under `TZ=Asia/Manila`, `TZ=America/Los_Angeles` and, for C5, `TZ=Pacific/Kiritimati`; the injectable server clock (emulator only); `page.route` fault-injection helpers per card.

### Automation order (highest consequence first)

1. **Harness:** environment guard, fixture seed against the fixed clock (Nov 15, 2026 09:00 Manila), Admin SDK helpers, time-zone projects, injectable server clock, fault-injection helpers.
2. **Household isolation and privacy (API):** H2, H7, D20, B12, G2, G3.
3. **Unit domain (Dev, with the feature):** `dashboardSummary` (B- and C-block rules), `paymentRow` (D-block), `firstName`, `cardState`, the statement-agreement test; then the mutation check.
4. **The stored summary after every writer (API):** the `dashboard-figures` sequence, L9 first, then L2, L4, L5, L7, L8, L10, L11.
5. **P1 wiring and privacy in the browser:** B1, C1, C3, D1, E1, H1, H6, J1, F2, D16, D17, G1, C9, L1, L3, B13.
6. **Announcement query (API):** E4, E5, E9.
7. **Errors, navigation and usability (UI):** F-block, D6, D7, D11–D13, D18, E3, E6–E8, A6, J3–J5, H3–H5, G4, B14, B19, C11–C13, K-block, the phone spec, L6.
8. **Manual:** X1 and X2 once the UI runs. C10 and G5 when their decisions land.

### Implementation status

2026-12-07: **nothing automated.** No application code exists, and Dev is on hold until the owner closes the client deal. Every row is Planned, NG-n part held, *provisional*, or Blocked on the decision it names.

### Cross-plan overlaps

None of TC-09, TC-10, TC-12, TC-13, TC-14, TC-16 or TC-17 is triaged on `main` yet, and five of them are being triaged now. QE's proposal for each pair is below; the parent reconciles with the sibling triages.

| TC-15 case | Sibling case | Decision |
|---|---|---|
| B10, C14 | TC-09-S1 (dashboard equals statement for every fixture, overdue count included) | **One Unit test** (`statement-agreement.test.js`) reports TC-15-B10, TC-15-C14 and TC-09-S1. TC-09-S1 becomes a cross-reference |
| C4, C5, C20 | TC-09-D1, D2, D3 (statement status at Manila midnight) | Same `aging.js` / `dates.js` boundary on two screens. The bare `isOverdue` and `manilaDate` boundaries are tested once, in `shared/domain/aging.test.js` / `dates.test.js` (TC-09's triage owns them). TC-15's cases assert the dashboard's alert and date line at those instants, not the helper |
| D16, D17, D21 | TC-09-E17, E16, E13; TC-12-D22 | One shared row rule (`payment-row.js`). TC-15 proves the dashboard's DOM (D16, D17 at UI) and the own-payment exception (D21 at Unit). **TC-12-D22** ("reason not shown on a pre-link row") is a cross-reference to TC-15-D16 for the dashboard and TC-09-E17 for the statement. **TC-09-E13** can report from D21's unit test if its expectation is the same row rule |
| K6 | TC-09-N2 ("awaiting approval" reads the same on the dashboard, statement and submit screen) | K6's copy test covers the dashboard half; TC-09-N2 keeps the statement and submit-screen halves |
| C8, B3 | TC-12-C22 (after an over-payment the tile reads "₱0.00" and the credit) | TC-12-C22 becomes a cross-reference to TC-15-B3 / C8; TC-12 keeps the server's credit (its C17) |
| L2 | TC-12-D9 (reject: balance unchanged, awaiting down) | **One API test** in `dashboard-figures.spec.js` reports both. If TC-12's triage hosts it instead, L2's row points there |
| L7, L9 | TC-12-C24 (`openBills` recalculated in the approval's transaction), TC-12-C14–C16 (partial payment oldest first) | TC-12-C24 is reported by L9's approval step (same assertion). TC-12-C14–C16 stay TC-12's: they read the bills and the statement on TC-12's fixture, while L7 reads the stored summary on HH-C |
| D13, D14, D6 | TC-13-K4 (dashboard receipt states equal Dues & Payments), TC-13-D2 | TC-13-K4 is reported by D13's test (preparing, ready, none) and D14's (failed). TC-13-D2 stays TC-13's (Dues & Payments); D6 is the dashboard's own listener |
| D5, D13 | TC-14-P2 ("Void: {reason}" on the dashboard row) | Cross-reference to TC-15-D5 (words) and D13 (same as Dues & Payments) |
| L3 | TC-14-P1 (tile after a void), TC-14-F8 (overdue warning after a void) | TC-14-P1 becomes a cross-reference to L3. TC-14-F8 should be triaged as the **API** half (stored `openBills` after a void, server clock fixed), leaving the display to L3; or L3's test reports it. TC-14's triage decides |
| E8 | TC-16-N4 (the dashboard card shows the footer) | **One UI test** (E8's) reports both; TC-16-N4 becomes a cross-reference |
| E1, E4 | TC-16-P1 (a new post is first on the card), TC-16-H3 (deleted: not on the dashboard) | TC-16-P1 can be reported by E1's test with one extra post, or proved at API with the card query (TC-16's call). TC-16-H3's dashboard half is a cross-reference to E4 |
| J5 | TC-17-J8 (after "Got it", the dashboard's first tap works), TC-17-J1 (privacy notice first) | J5's test reports TC-17-J8 (same assertion). TC-17-J1 owns the order of blocking screens |
| A1, A2, A7 | TC-17-A2 (the pop-up greets by first name) | The rule is tested once, in `names.test.js`. TC-17-A2 is a wiring check only. Its expectation conflicts with the rule (finding 8) |
| J1 | TC-01-A1, TC-01-B1 (landing after Google and email sign-in) | Landing per method is TC-01's. J1 adds the single `aria-current` on "Dashboard" and runs for one method |
| J2 | TC-04-C5 ("Yes, link my account" lands on the dashboard) | **Same scenario.** No new test: TC-04-C5's test reports J2 |
| H8 | TC-04-K18 (a removed person's open screen changes within a minute) | **Same scenario** (U-ANA, HH-A open). No new test: TC-04-K18's test reports H8 |
| A5 | TC-02-A1 (homeowner sees exactly the R1 menu) | **Same scenario.** No new test: TC-02-A1's test reports A5 (it asserts the order too) |
| G3 | TC-16-J9, J10 (members read through `memberOf`) | Related, not duplicate: TC-16 reads announcements, G3 reads `config/features`. Regression runs them together |

Same-layer duplicates inside TC-15, each run once:

- **No sideways scroll at 375 px** is asserted once, in K1's test. A3 keeps the order of the sections, D9 keeps "cards, not a table".
- **The L-block writer sequence:** L2, L4, L5, L7, L8, L10 and L11 share L9's seeded sequence, with one test per id.

### Findings for QA

These are QE's reading of v1.1, for QA to accept or reject. Apart from finding 1, QE didn't change any case.

1. **Six cases gained a provisional tag.** At API, L2 reads `pendingCentavos`, and L4, L5, L7, L8 and L10 read `openBills`. SA-001 r3's `households` entity carries neither (§4.2 lists `billedCentavos`, `paidCentavos`, `balanceCentavos`, `overdueCount`, `standing`). TC-12 already tags `pendingCentavos` provisional. The plan's header says only `openBills`, `config/features` and `memberOf` are missing; `pendingCentavos` is missing too.
2. **SA-001 stores `overdueCount` "kept by functions".** REQ-015 r5 derives the overdue alert on read against the phone's Manila date, and TC-09-S4 asserts no screen reads a stored overdue count. For Sol Arch: drop it, or say who may read it. Also, `billsExist` ("No dues billed yet") needs a named source; `billedCentavos > 0` would do.
3. **C15 runs now (Planned), not Blocked.** It asserts R1's defined rule (no penalty), as the whole C-block does under the D2 note. If QA wants D2 to block it, the Blocked count becomes 3.
4. **G5 is Blocked as a whole on NG-4.** Its only other assertion ("the guard app shows no homeowner tiles") is H5's.
5. **The same three scenarios exist in TC-02, TC-04 and TC-15:** A5 ≡ TC-02-A1, J2 ≡ TC-04-C5, H8 ≡ TC-04-K18. They're kept as ids, with no new test. QA may prefer to retire A5, J2 and H8 as duplicates, like C7.
6. **Logic placement is the condition for this shape.** `dashboardSummary`, `paymentRow`/`madeBeforeJoined`, `firstName` and `cardState` must be plain modules with "today" passed in. If any lives inside the view, its cases (43 Unit) move up only after a design finding to Dev and Sol Arch, never quietly. The §9 tree has no `features/dashboard/` and no name helper; the first-name helper is shared with the REQ-017 pop-up.
7. **TC-13-K4's cross-reference says "TC-15-C-block"**; recent payments and receipt states are TC-15's **D-block** (D6, D13, D14).
8. **TC-17-A2 expects "Hi ZZ Juan, …"**. Under r5's first-word rule a "ZZ Juan" account greets "ZZ", which is why TC-15 renamed its fixture "ZZJuan Dela Cruz". TC-17's fixture or expectation needs the same fix.
9. **UI is 49% of the automated cases.** Cases that could move down if Dev exposes them as plain functions: F1 and F6 (a "loading" card state never shows "₱0.00"), D11 (the row count, if the card takes a list), E1 (newest 3, at API with the card query, as E5 already is). QE is raising the shape with Sol Arch.
10. **Exclusive specs need a slot in the run order:** live announcements, the banner and the two config documents are app-wide, so A6, B19, E1, E6, E7, E8, G1, J5 and L6 can't run beside other UI specs on one emulator.

### Cross-plan reconciliation (2026-12-07)

*Added when the six S3 triages (TC-12 to TC-17, run in parallel) were assembled. Where two triages claimed the same scenario, one test proves it; the rows in [COVERAGE-MAP.md](COVERAGE-MAP.md) carry the result. Layers are unchanged: a cross-reference keeps its own plan's layer, and its status names the test that proves it.*

- **L3 is a cross-reference to TC-14-F8's test** (with TC-14-P1): the void's plan owns it.
- **L11 is a cross-reference:** the approval half is TC-12-C23's test, the void half TC-14-F12's.
- **L9 runs the writers other than approval and void.** Its approval step is TC-12-C24's test and its void step TC-14-F13's; each writer's plan owns its step.

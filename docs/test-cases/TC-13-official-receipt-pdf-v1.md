# TC-13: Official receipt PDF (v1.2)

| | |
|---|---|
| Enhancement / fix | Enhancement: new feature (server-made receipt PDF, kept once and served by a short-lived link; receipt series with an optional registered range; sale privacy on receipts). **v1.1 adds** (REQ-013 r6 and r7): the "Receipt ready" notification; the "not a BIR document" Settings switch; the amount-in-words rules; where and how the 95% warning shows (`rangeStart`); HOA name, payee and approver in the snapshot; "Made before you joined" rows without a receipt number; current membership required even for the submitter; the void-file states with no fallback to the unstamped file; receipt-title validation; numbers longer than `width`; "Received from on the receipt" on the treasurer's review (decision 8 (a)). **v1.2 adds** (REQ-013 r8, R1 re-alignment, Q25): the receipt settings move to a new `config/receipt`, written only by the treasurer-only callable `saveReceiptSettings` (server trims and checks the title 1 to 60, closed key list, field checks on the switch, TIN and address, stale-save check, one audit entry per changed field, its own "Save settings" on its own card); no built-in default title (approval is refused until one is saved, REQ-012 r9, TC-12) |
| Source | [REQ-013 Official receipt PDF](../requirements/REQ-013-official-receipt-pdf.md), **r8** (v1.2; approved by the owner 2026-12-13, "Approve all (Recommended)": R1-BLOCKED-CASES-PROPOSALS Q25 in Sol Arch's version, decision 9; Sol Arch review MF-7, MF-8, ruling (e)). Before v1.2: **r7**. r5 was **approved** by the owner on 2026-11-28 ("Approve all as shown"), Option A, decision 3 in Sol Arch's version, decision 6 "at submission". r6 answers TC-13 gaps G-1 to G-11 and TC-14 G-6, G-7 ([GAP-ANSWERS-TC-12-17](GAP-ANSWERS-TC-12-17.md), TC-13 and TC-14 sections). r7 records **decision 8 approved as (a)** (owner, 2026-11-28, "Approve all"): a process rule plus "Received from on the receipt: {name}" on the review screen; option (b), editing the name, is not built |
| Version | **v1.2** (file name unchanged) |
| Depends on / precedent | [REQ-012 Approve or reject a payment](../requirements/REQ-012-approve-or-reject-a-payment.md) (receipt record, snapshot, `counters/or`, gap-free numbers; review detail "Received from on the receipt: {name}"; approve toast; "Other" reject reason), [REQ-010 Submit a QR payment](../requirements/REQ-010-submit-qr-payment.md) (decision 3 (b), `submittedAt`, `paymentPrivate.receivedFromName`, minimum above ₱0, removed person's screenshots, aligned to TC-04-L5), [REQ-009 Statement of account](../requirements/REQ-009-statement-of-account.md) (credit display, "Made before you joined" and its submitter exception, opening-balance line, shared PDF stack), [REQ-007 Dues and payment settings](../requirements/REQ-007-dues-and-payment-settings.md) (HOA name, payee), [REQ-011 In-app notifications](../requirements/REQ-011-in-app-notifications.md) **r5** ("Receipt ready" row; who gets which payment notice), [REQ-014 Void](../requirements/REQ-014-void-an-approved-payment.md) (void file, `voidPdfStatus`, treasurer's two buttons), [REQ-004](../requirements/REQ-004-invite-and-link.md) (`members.linkedAt`, removal; the office updates the owner on file before inviting a new owner, decision 8 (a); approved TC-04-L5), [REQ-002](../requirements/REQ-002-roles-and-permissions.md) (treasurer only; admin office not in payments in R1) |
| Sibling test documents | [TC-12](TC-12-approve-or-reject-a-payment-v1.md) (review screen, gap-free numbers, TC-12-F11 run-out, TC-12-C19 opening balance), [TC-14](TC-14-void-an-approved-payment-v1.md) E-block (stamp content, TC-14-E3/E4/E6/E7/E10 overlap with D10–D18 here: run once, report both), [TC-11](TC-11-in-app-notifications-v1.md) (bell and badge mechanics), [TC-15](TC-15-homeowner-dashboard-v1.md) (shared payment row), [TC-04](TC-04-invite-and-link-v1.md) L5 (removed owner) |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (Open: no viewport meta; the Dues & Payments receipt button and the Approvals banner must work at 375 px, see TC-13-J9, J18). No defect is open in the receipt area (it has no code yet) |
| App version | **Anticipated.** No application code exists. The approved UX is screens 13A–13E of [req-012-017-mockup.html](../mockups/req-012-017-mockup.html). The mock-up's `receiptPDF` (`index.html` line 1049) draws live data and prints "PHP": it is **not** the expected behaviour. Where r6/r7 copy differs from the mock-up, this plan follows the REQ's copy of record |
| Source files / functions touched (anticipated) | `decidePayment` (receipt record, snapshot incl. HOA name, payee, approver, `printNotBirNotice`; `counters/or` with `rangeStart`; range check; "nearly used" flag for the toast and the staff-readable banner flag); receipt PDF trigger `onDocumentCreated(receipts/{orNo})`, the void render, and the hourly sweep job; `notify()` for "Receipt ready" (`rcpt_{orNo}_{uid}`); `getReceiptUrl(orNo, variant)` callable (current membership check); `shared/pdf/` layout module (shared with REQ-009); `money.toWords`; Firestore rules for `receipts`, `counters`, `payments`, `paymentPrivate`, **(v1.2)** `config/receipt` (no client writes; read by treasurer, admin office and board, claim and `staff/{uid}` role), `notifications`; Storage rules for `receipts/`; **(v1.2)** `config/receipt` (was `config/settings`): `title` (1–60, trimmed), `printNotBirNotice`, `hoaTin`, `hoaAddress`, `updatedAt`, written only by the callable `saveReceiptSettings({changes, seenUpdatedAt})`; the shared audit helper's `settings.changed` allow-list (REQ-006 r6: `receiptTitle`, `printNotBirNotice` with values, `hoaTin`, `hoaAddress` as field name only); Dues & Payments payment row (shared with REQ-015), treasurer payment detail and review, Approvals banner, Settings |
| Architecture | SA-001 r3 **Final** (§3, §4.2, §4.3 Flow 1 points 2 and 4, §8.2, R-1, R-16). Re-checked for v1.1: SA-001 still carries **none** of REQ-013's Sol Arch follow-ups, and two of its lines **conflict** with REQ-013: §4.2 Storage paths lists `receipts/{orNo}.pdf` as readable by "owning household, admin" (REQ-013: `receipts/{orNo}/issued.pdf` and `void.pdf`, no client read), and Flow 1 renders to `receipts/OR-n.pdf`. Cases asserting any of these are tagged **Provisional — SA-001 follow-up**: `getReceiptUrl` and its `variant`, `issued.pdf` / `void.pdf`, `receiptPdfStatus`, `pdfStatus` / `voidPdfStatus`, the sweep job, `rangeEnd` / `rangeStart`, the "nearly used" flags, the snapshot fields, `printNotBirNotice`, the `rcpt_{orNo}_{uid}` id, Storage read refusal. Sol Arch to take these into SA-001 (see "Cases that hinge") |
| Environment | **Firebase Emulator Suite (Auth, Firestore, Functions, Storage) or `hoa-portal-staging` only. Never production.** Signed URLs need the functions' service account to sign blobs (IAM `signBlob`): the 15-minute expiry cases run on staging (Staging note). Both brands (Greenfield Homes HOA, Gentri Heights HOA) |
| Author / date | QA, 2026-11-28 (v1); QA, 2026-11-29 (v1.1 draft); QA, 2026-12-07 (v1.1 revised for the peer and Sol Arch reviews, see Reviews (v1.1)); QA, 2026-12-13 (v1.2, R1 re-alignment) |
| Status | **v1.2 approved by the owner, 2026-12-13 ("Approve, send gaps"), R1 re-alignment.** Ready for QE triage of the new and rewritten cases (Layer `TBD — QE`); the new BA gaps are sent to the BA and are not decided by this approval See "Re-alignment (2026-12-13)" near the end. Before: **v1.1 approved** by the owner, 2026-12-07 ("Approve all six"). Drafted by QA 2026-11-29; peer review (and Sol Arch review for TC-12 to TC-14) applied 2026-12-07. Ready for QE triage; the NG-n gaps are not decided by this approval. History: v1 (against REQ-013 r5) was approved by the owner, 2026-11-28 ("Approve, send gaps"); not yet QE-triaged. |

**Tags used on cases**

- **Provisional — SA-001 follow-up**: asserts a design detail from REQ-013's Sol Arch review (or r6) that SA-001 does not carry yet, or where SA-001 r3 still says otherwise. A bracket names the item where it isn't obvious.
- **Blocked — D5**: the board's accountant has not answered (decision 2); the build goes ahead, go-live waits. No case's expected result is blocked by D5 in v1.1: A19 tests the switch, and D5 only decides whether it is turned on in production.
- **NG-n** (v1.1): one part of the expected result depends on a new gap for the BA (listed at the end). The case says which part; everything else in it is runnable.
- **(v1.1: r6, G-n)** / **(v1.1: r7, decision 8 (a))**: the case is new or changed in v1.1, and the REQ answer it follows. v1's **Gap G-n** tags are all removed: every G-1 to G-11 is answered.
- **Retired in v1.1**: kept for the record, struck through, with the reason; the id is never reused. (v1.1: D14 and E11, both new in the v1.1 draft, folded into D13 and E1 after review. No v1 case is retired.)
- **Staging note**: needs special set-up (controllable server clock, admin SDK or console access to read `receipts`, Storage or logs, two sessions at once, a developer script run, a forced or paused render).
- **Lane: exclusive**: the case asserts an app-wide figure (an unread badge count).
- **Two time zones** (v1.1, owner standard 2026-11-30): run the case twice, with the runner in Asia/Manila and in UTC, on the injected clock (see Clock under Test fixtures). **Real-time staging exception**: the case must wait real time on staging (signed-URL expiry only: E1, E2).
- **Unit-layer candidate** (v1.1, owner standard): the behaviour is a plain rule that Sol Arch proposes to keep in a plain module; a hint for QE only. QA set no layer; QE set every layer at triage (see Layer legend (QE)).

---

## Roles and what crosses between them

| Role | In this feature |
|---|---|
| **Treasurer** (`treasurer`) | Approves (REQ-012), which creates the receipt; **(v1.1)** sees "Received from on the receipt: {name}" on the review and rejects with "Other" when it is out of date. Downloads any receipt from the payment's detail (**(v1.1)** a void one as "Receipt PDF (void copy)" or "Original as issued"). Changes the receipt **title**, **(v1.1)** the "not a BIR" switch, TIN and address in Settings. Sees **(v1.1)** the 95% line on approval toasts and the Approvals banner, and the run-out refusal |
| **Homeowner, member of the payment's household** | Downloads the receipt from Dues & Payments, subject to decision 5 (**current** member, and linked on or before the payment's `submittedAt` or its submitter). **(v1.1)** Gets "Receipt {OR no.} is ready to download." once |
| **Homeowner, member of another household** | Must be refused every receipt of this lot, and gets none of its notifications |
| **New owner, or anyone linked after the payment was submitted** | Sees the lot's balance; such payments read "Made before you joined" with date, amount and status only: **(v1.1)** no receipt number, reason or reference, no receipt, no "Receipt ready" |
| **(v1.1) Person removed from the lot** | Loses every receipt of the lot, including ones they submitted (r6, G-8; TC-04-L5). A link copied before removal dies within 15 minutes |
| **Admin office staff** (`admin`) | No access in R1 (REQ-002 decision 3): no button, `getReceiptUrl` refuses; can't change receipt settings (**v1.2:** `saveReceiptSettings` refuses; may **read** `config/receipt`, REQ-013 r8). Changes the owner on file (REQ-003) and, under decision 8 (a), does so **before** inviting a new owner |
| **Board** (`board`) | No access in R1 (payments are not on the board's R1 menu; "read-only, if the board role sees payments in R2"). **(v1.2)** May read `config/receipt`; `saveReceiptSettings` refuses; reads the `settings.changed` entries in the activity log |
| **Guard** (`guard`) | No access (**v1.2:** `config/receipt` read refused) |
| **Developer** (script, not a screen) | Sets the series `{prefix, next, width, rangeStart, rangeEnd}` in `counters/or` on the treasurer's written instruction; **(v1.1)** setting a new range clears the Approvals banner |

### Test fixtures (invented; QE maps them to `.env`)

| Fixture | Lot | Owner on file | Members (account, linked) | Starting state |
|---|---|---|---|---|
| **HH-A** "ZZ Test Household A" | Blk 2 Lot 7 | ZZ Ana Reyes | U-ANA (owner, linked before any payment), U-CARLO (family, linked before any payment) | Owes October 2026, ₱1,800.00 |
| **HH-B** "ZZ Test Household B" | Blk 4 Lot 12 | ZZ Juan Dela Cruz | U-JUAN | Owes ₱1,800.00 |
| **HH-C** "ZZ Test Household C" | Blk 6 Lot 4 | ZZ Roberto Peña (the "ñ" is deliberate) | U-ROBERTO | Owes October and November 2026 |
| **HH-M** "ZZ Test Household M" | Blk 5 Lot 1 | ZZ Maria Santos | U-MARIA | Fully paid; the "other household" for leak checks |
| **HH-T** "ZZ Test Household T" | Blk 9 Lot 3 | ZZ Liza Santos | S-TREAS-HO | The treasurer's own household |
| **HH-O** "ZZ Test Household O" (v1.1) | Blk 3 Lot 9 | ZZ Olivia Ramos | U-OLIVIA | Opening balance ₱9,000.00, periods from December 2026 (B20) |

| Account | Who | Notes |
|---|---|---|
| U-ANA, U-CARLO, U-JUAN, U-ROBERTO, U-MARIA | zz.*@example.test | Homeowners as above |
| U-OLIVIA (v1.1) | zz.owner.o@example.test | Member of HH-O |
| U-BEN | zz.newowner.a@example.test | Linked to HH-A **after** the sale (REQ-004 removal of U-ANA first). Decision 8 (a): the office sets the owner on file to ZZ Ben Cruz before inviting him; C11 seeds the case where it didn't |
| U-ELLA | zz.family.a3@example.test | Linked to HH-A after U-BEN (the "spouse linked later" consequence) |
| U-STRANGER | zz.stranger1@example.test | Signed in, no household, no role |
| S-TREAS | ZZ Liza Santos, zz.treasurer@example.test | Treasurer, no household |
| S-TREAS-HO | zz.treasurer.ho@example.test | Treasurer and member of HH-T |
| S-TREAS-2 | ZZ Mark Tan, zz.treasurer2@example.test (v1.2 review fix PA-17: same name as TC-12's fixture) | Second treasurer, no household |
| S-ADMIN | ZZ Paolo Aquino (v1.2 review fix PA-17: same name as TC-12's fixture) | `admin` |
| S-MIXED (v1.2 review fix SA-9) | ZZ Mixed Roles | ID token claim `treasurer`, but `staff/{uid}` role `board`: the mismatched pair from TC-02-B53 |
| S-BOARD | ZZ Rosa Board | `board` |
| S-GUARD | zz.guard@example.test | `guard` |

**Settings fixtures (v1.1):** HOA name "ZZ Villa Verde HOA" and payee "ZZ Villa Verde HOA · GCash" where a case changes them (C5); otherwise the brand under test. TIN "000-000-000-000", address "ZZ Test Address".

**Receipt settings fixtures (v1.2, REQ-013 r8, ruling (e)):** the emulator and staging seed write `config/receipt` with `title` "Official Receipt", `printNotBirNotice` false, no TIN or address (there is no built-in default title; without the seed every approval is refused, TC-12-C29). **RCPT-NONE**: no `config/receipt` document (first-save cases). The second treasurer **S-TREAS-2** is used for the stale-save cases.

Reference numbers are invented test values (digit-only fixtures such as "9000000000001"). Screenshots are a generated placeholder image, never a real transfer. **Clock (v1.1, review fix 2; owner standard 2026-11-30).** No case reads today's real date. Every date-dependent case runs on a **fixed, injected clock**: payment submitted 2026-11-27 09:00 Asia/Manila, date paid typed "Nov 27, 2026", approval 2026-11-28 10:00 Asia/Manila (02:00 UTC), unless the case sets its own instant. The server clock (functions, sweep job) and the browser clock are both injected. Cases tagged **Two time zones** run twice, with the test runner's time zone set to **Asia/Manila** and to **UTC**, and must give the same result both times. **Real-time staging exception:** E1 and E2 test the expiry of V4 signed URLs, which Cloud Storage checks against Google's real clock; no fake clock reaches it, so these wait real minutes on staging and assert only "within / past 15 minutes".

### Round-trip register

Treasurer approves → receipt and file are made → household and treasurer download it; the household is told when it is ready. One row per field or status value. **(v1.1)** marks a row added or changed for r6/r7.

| # | Field / status | Written where, by whom | Read back where, by whom | Cases |
|---|---|---|---|---|
| 1 | `receipts/{orNo}` record and snapshot (number, amount, date paid, date issued, received-from, lines applied, balance after, approved by, title, TIN, address) **plus HOA name, payee, approver's display name, "not a BIR" setting** (v1.1, G-5) | `decidePayment`, by the treasurer pressing Approve | The PDF (homeowner and treasurer, through `getReceiptUrl`), including a late first render; staff and functions only read the record itself | A1–A12, C1, C5, C8 |
| 2 | Received-from name (`paymentPrivate.receivedFromName`, copied at **submission**) | `submitPayment` (REQ-010) copies `households.displayName`; `decidePayment` copies it into the receipt | PDF "Received from: {name} · {lot}"; **treasurer's review "Received from on the receipt: {name}"** (v1.1, decision 8 (a)). Not editable by anyone (C13) | A3, C6, C7, C9–C13 |
| 3 | `counters/or` `{prefix, next, width, rangeStart, rangeEnd}` (v1.1: `rangeStart` added, `width` is a minimum) | Developer script (on the treasurer's written instruction); `decidePayment` takes numbers | Receipt number on the PDF, file name, payment row "Approved · OR-nnnnn", toast, notification; the 95% and run-out messages | H1–H7, H12, H13, H22–H31 |
| 4 | Receipt title (**v1.2:** `config/receipt.title`, was `config/settings`), **1–60 characters, trimmed** (v1.1, G-10), **checked by the server** (v1.2, decision 9) | Treasurer, in Settings, through `saveReceiptSettings` (v1.2) | PDF title on receipts issued **after** the change (through the snapshot); never on earlier receipts. Settings field shows the stored value | A17, A18, H10, H14–H18 |
| 5 | `hoaTin`, `hoaAddress` (optional; **v1.2:** in `config/receipt`, TIN ≤ 20 digits and dashes, address ≤ 200, `""` clears) | Treasurer, in Settings, through `saveReceiptSettings` (v1.2) | PDF header line, only when set, only on receipts issued after setting; **(v1.2)** activity log names the field only, never the value | A15, A16, H40, H43 to H46 |
| 6 | **`printNotBirNotice`** (default off) (v1.1, G-2; **v1.2:** in `config/receipt`, boolean only) | Treasurer, in Settings, through `saveReceiptSettings` (v1.2) | PDF line "This is not a BIR official receipt or invoice." on receipts issued while on (through the snapshot); Settings switch shows the stored state | A19–A21, H32, J15 |
| 7 | Storage `receipts/{orNo}/issued.pdf` | Receipt PDF trigger, sweep job | Homeowner and treasurer via `getReceiptUrl` until a void; after a void, the treasurer only ("Original as issued") | A1, C2, C4, D15 |
| 8 | **Storage `receipts/{orNo}/void.pdf`; `voidPdfPath`, `voidPdfStatus`** (v1.1, G-9) | Receipt PDF trigger on the void, sweep job | Homeowner via `getReceiptUrl` (stamped file only); treasurer "Receipt PDF (void copy)" | D10–D17 |
| 9 | `receipts/{orNo}.pdfPath`, `pdfStatus` (`preparing` / `ready` / `failed`) | Trigger, sweep job | Staff (treasurer payment detail states); the sweep job; the "Receipt ready" sender | D1–D6, K1, K6, K7 |
| 10 | `payments/{id}.receiptPdfStatus` (mirror) **of the file homeowners get: issued file until a void, then the void file** (v1.1, G-9) | Trigger, sweep job, `voidReceipt` (sets `preparing`) | Homeowner: "Preparing receipt…" / "Receipt PDF" / failed message (issued or void wording) on Dues & Payments and the dashboard (REQ-015) | D1–D3, D10, D13, K2, K4 |
| 11 | Structured log `receipt.pdf_failed` (`orNo` only) | Trigger, final failure | Developer alert (§8.3); deliberately not shown to any role | D5 |
| 12 | Signed URL (15 minutes) | `getReceiptUrl` on each press | The caller's browser or PDF viewer; deliberately never logged or stored | E1–E4, E10 |
| 13 | `members.linkedAt` vs `payments.submittedAt` (decision 5), **and the membership existing now** (v1.1, G-8) | `redeemInvite`, `removeMember` (REQ-004); `submitPayment` (REQ-010) | Dues & Payments row (receipt button or "Made before you joined" **without number, reason or reference**, v1.1 G-6); `getReceiptUrl` refusal "You don't have access to this receipt."; who gets "Receipt ready" | G1–G16, K9, K10 |
| 14 | **"Receipt ready" notification, id `rcpt_{orNo}_{uid}`** (v1.1, G-1) | Receipt PDF trigger or sweep job, once, when `issued.pdf` first becomes `ready` | Homeowner bell "Receipt {OR no.} is ready to download.", opening Dues & Payments; only members who may download it | K1, K5–K12, J17 |
| 15 | **95% "nearly used" flag returned with the approval** (v1.1, G-4) | `decidePayment` | The approving treasurer: warning line on that approval's toast | H5, H6, H19, H22–H24, H27 |
| 16 | **`staffStatus/receiptSeries {nearlyUsed, exhausted, updatedAt}`** (v1.1, G-4; named by Sol Arch in the v1.1 review, not yet in SA-001) | `decidePayment`, in the counter's transaction and only when a value changes; the developer range script resets it. Functions only | Every treasurer: banner above the Approvals list (`exhausted` also lets the banner say numbers have run out, NG-5). Homeowners, admin, board, guard: deliberately never (read refused) | H20, H21, H24, H25, H34, J18 |
| 17 | Run-out refusal | `decidePayment` | Treasurer: "Receipt numbers have run out. Ask the developer to add the next registered range."; payment stays pending | H3, H26, H28 |
| 18 | **`config/receipt.updatedAt`** (v1.2, decision 9) | `saveReceiptSettings`, each save | The next save's `seenUpdatedAt` stale check: "Someone else changed these settings since you opened them. Reload to see the latest, then make your change again." (treasurer) | H47, H48 |
| 19 | **`auditLog` `settings.changed`, one per changed field** (v1.2, MF-7) | `saveReceiptSettings`, same transaction | Board, treasurer, admin office: activity log, type "Settings" ("{name} changed the receipt title from "{old}" to "{new}"", "turned the "not a BIR document" line on / off", "changed the HOA TIN", "changed the HOA address"; **v1.2 review:** with or without "(Treasurer)" is NG-9) | TC-06-A41 to A43, H10 (H38 to H40 retired to them); H50, H51 here |

No read-back cell is empty. v1's row 12 (writer missing, G-1) is now row 14 with its writer.

### Status enumeration 1: what the homeowner's payment row shows

Rule under test: a receipt download exists only for an **approved** payment whose homeowner-facing file is `ready`, for a caller allowed by decision 5 and current membership. One row per state the payment can hold.

| Payment status ↓ / `receiptPdfStatus` → | (none) | `preparing` | `ready` | `failed` |
|---|---|---|---|---|
| **pending** | No button (D7); `getReceiptUrl` has no receipt to serve | n/a | n/a | n/a |
| **rejected** | No button, no number (D8) | n/a | n/a | n/a |
| **approved** | n/a (a receipt always exists after approval) | "Approved · OR-nnnnn", disabled "Preparing receipt…" (D1) | "Receipt PDF" (A1) | "Your receipt OR-nnnnn is issued, but the file isn't ready yet. …" (D3) |
| **approved / rejected / voided, "Made before you joined"** (viewer linked after `submittedAt`, not the submitter) (v1.1) | "{date} · {amount} · {status} · Made before you joined"; no number, reason, reference or button (G2, G14, G15, D18) | Same | Same; direct call refused (G3) | Same |
| **voided** (REQ-014) (v1.1, G-9) | n/a | "Void", disabled "Preparing receipt…"; direct call refused, never `issued.pdf` (D10, D11) | "Receipt PDF" gives the stamped file (D12) | "OR-nnnnn is void, but the void copy of the receipt isn't ready yet. …"; refused (D13) |

Treasurer's payment detail: the same states with the number (D9); a void receipt with both files ready shows "Receipt PDF (void copy)" and "Original as issued" (D15).

### Status enumeration 2 (v1.1): who `getReceiptUrl` serves

| Caller | Issued file, before a void | After a void |
|---|---|---|
| Current member, linked on or before `submittedAt` | Served (A1, F14) | Void file only, refused while preparing or failed (D11, D13) |
| Current member who submitted it, `linkedAt` after `submittedAt` (re-linked) | Served (G9, G16) | As above |
| Current member linked after `submittedAt`, not the submitter | Refused (G3, G6, G8) | Refused |
| Removed person, including the submitter | Refused (G9, G11, G13); a copied link dies within 15 minutes (E1, second run) | Refused |
| Member of another household; signed in with no household; signed out | Refused (F1–F3, F9, F10) | Refused |
| Admin, board, guard | Refused (F6–F8) | Refused |
| Treasurer (role still valid now) | Served (F4) | Either file by `variant` (D15) |
| Treasurer whose role was removed | Refused (F13) | Refused |

### Status enumeration 3 (v1.1): when "Receipt ready" is sent

Rule under test: sent **once** per eligible member, when `issued.pdf` **first** becomes `ready`.

| File transition | Notification |
|---|---|
| created → `preparing` | None (K5) |
| `preparing` → `ready` (trigger) | One per eligible member (K1) |
| `preparing` → `failed`, and every failed sweep try | None (K6) |
| `failed` → `ready` (sweep) | One per eligible member, once (K7) |
| `ready` again (retried trigger, replayed event, sweep racing the trigger) | None extra (K8) |
| Void: `voidPdfStatus` `preparing` → `ready` / `failed` | None (K12) |
| `issued.pdf` becomes `ready` after a void was committed | None: no homeowner may download the issued file after a void (D17; NG-1 withdrawn after review) |
| (v1.1) Crash after the upload, before `ready`; retry or sweep finishes it | One per eligible member, once; file not rewritten (C14) |
| (v1.1) Impossible: issued `ready` → `preparing` or `failed` | Never happens; the sweep skips a `ready` issued file and never re-renders it (C4, D4, D6) |
| Member removed, or linked after submission, at the time the file becomes ready | None for that member (K9, K10) |

---

## Test plan

### 1. Smoke

The standing smoke pass (`smoke.spec.js`) loads each mock-up screen; it doesn't cover receipts. **Smoke additions for QE:**

1. A homeowner with one approved fixture payment opens **Dues & Payments** and sees the payment row with an enabled **"Receipt PDF"**, and pressing it returns a PDF (no page error).
2. The treasurer opens an **approved payment's detail** and sees "Receipt PDF".
3. Settings shows the **receipt title** field **and (v1.1) the "Print "This is not a BIR official receipt or invoice." on new receipts" switch** for the treasurer (and no prefix or first-number field), **(v1.2) on their own receipt card with its own "Save settings" button, separate from the dues card.** Read-only: don't save.

(v1.1) The other new screen parts (the Approvals banner, the void row states, the review line "Received from on the receipt") need seeded state or belong to TC-12's review-screen smoke; they are not smoke items.

### 2. Acceptance

Every Gherkin scenario in REQ-013 r7 maps to at least one case. **(v1.1)** rows are new or changed in r6/r7.

| REQ-013 scenario | Cases |
|---|---|
| Download a receipt | A1–A8 |
| The lot is sold while the payment is pending | C6 |
| (v1.1) The treasurer sees the name the receipt will carry (decision 8 (a)) | C9, C10, C11, C12 |
| Centavos are written out | B2 (rule), B19 (printed) |
| (v1.1) Amount in words (G-3), 6 rows | ₱1.00, ₱1.25, ₱0.50 → B6; ₱99.00, ₱1,021.00 → B16; ₱100,000.00 → B4; printed on a receipt: B19 (one end-to-end check of the words line) |
| (v1.1) Members are told when the receipt file is ready (G-1) | K1, K9, J17 |
| (v1.1) No "ready" notice while the file has failed (G-1) | K6, K7 |
| One payment covers several months, oldest first | B8 |
| An overpayment becomes a credit | B10, B11 |
| The same receipt every time | C1, C2 |
| (v1.1) A late first render uses the values at approval (G-5) | C5, C8 |
| (v1.1) The "not a BIR document" line is a setting (G-2) | A19, A20 |
| The PDF is still being prepared | D1, D2 |
| The PDF can't be prepared | D3 |
| No receipt for a payment that isn't approved | D7, D8 |
| Another household's receipt | F1, F2, F3 |
| A new owner after a sale (decision 5), (v1.1) "Made before you joined", no receipt number | G1, G2, G3, G10 |
| (v1.1) A person removed from the lot loses its receipts, including ones they submitted (G-8) | G11, G13, E1 (second run) |
| The sale rule uses when the payment was submitted | G4 |
| Receipt numbers run out in a registered range | H3 |
| The treasurer is warned before the range runs out | H5 |
| (v1.1) Where the 95% warning shows, and for how long (G-4) | H19, H20, H21 |
| (v1.1) A range that continues a paper booklet (G-4) | H22 |
| (v1.1) Numbers longer than the set width (G-11) | H13 |
| The receipt number series can't be changed in Settings | H8 |
| (v1.1) The receipt title is required (G-10) | H10, H14, H16 |
| **(v1.2, r8)** The server refuses a blank or too-long title (decision 9) | H18, H35 |
| **(v1.2, r8)** Only the treasurer can change the receipt settings (decision 9) | H11, H36, H54 |
| **(v1.2, r8)** Saving the receipt settings is logged (decision 9) | H37; the log sentence is TC-06-A41 (H38 retired to it) |
| **(v1.2, r8)** Each receipt setting has its own log sentence (MF-7) | TC-06-A41, A42, A43, H10 (H39, H40 retired to them) |
| **(v1.2, r8)** The save function refuses unknown or malformed fields (MF-8) | H41, H42, H43, H44, H45, H46 |
| **(v1.2, r8)** Two first saves at the same moment (MF-8) | H47 |
| **(v1.2, r8)** Someone else saved the receipt settings first | H48 |
| **(v1.2, r8)** Saving the receipt card doesn't block the dues card | H49 |
| **(v1.2, r8)** Pressing Save twice saves once | H50 |
| The treasurer downloads any receipt | F4 |
| (v1.1) After a void, homeowners get only the stamped file (G-9) | D10, D11, D12 |
| (v1.1) The stamped file can't be made (G-9) | D13 |
| (v1.1) The treasurer picks which file of a void receipt (TC-14 G-7) | D15 |
| TIN and address print only when set | A15, A16 |
| The download link doesn't last | E1, E3 |
| Download on a weak connection | E6 |

No criterion is without a case. **(v1.2)** Not Gherkin but in r8 Data changes: a save with no changed field writes nothing (H51); the read list for `config/receipt` (H52); the save-failed copy and the typed values kept (H53). The approval refusal for a blank title and the Approvals-page notice are REQ-012 r9's scenarios and live in **TC-12** (C29 to C31, A12, A13), not here.

### 3. Regression

What else could break, and why:

- **Approval transaction (REQ-012 / TC-12).** The receipt record, the snapshot (now also HOA name, payee, approver, the "not a BIR" setting), `counters/or` with `rangeStart`, the range check and the two "nearly used" flags all sit inside `decidePayment`. A range refusal must leave the payment pending **and** the counter untouched, or the gap-free promise breaks. Re-run TC-12's gap-free and concurrency cases (two treasurers, double press, dropped connection), TC-12-F11 and the approve-toast cases (the 95% line joins that toast: NG-4).
- **Treasurer review screen (REQ-012 / TC-12).** New detail line "Received from on the receipt: {name}" (decision 8 (a)); re-run TC-12's review-detail and reject-with-"Other" cases.
- **Shared PDF stack (`shared/pdf/`) with REQ-009's statement PDF (TC-09).** Font embedding, header and footer are shared: re-run the statement PDF cases (₱ and ñ print, "This statement is not an official receipt."). `money.toWords` changes (singular, zero, hyphens) are receipt-only, but re-check any statement text that uses it.
- **Shared payment row (REQ-010 / REQ-015).** Receipt button, void states, "Made before you joined" (now hiding number, reason, reference) live in one component used by Dues & Payments and the dashboard: re-run TC-10's payment-history cases, TC-15's recent payments and TC-09's "Made before you joined" rows.
- **`members.linkedAt` and removal (REQ-004 / TC-04).** `getReceiptUrl` now also requires the membership to exist now. Re-run TC-04's K-block (removal after a sale) and TC-04-L5 (removed owner loses every record, including her own uploads), which this answer aligns with; TC-10's removed-person screenshot case (REQ-010 aligned to L5).
- **Notifications (REQ-011 / TC-11).** New writer of "Receipt ready" with a deterministic id; the "made before you joined" approval notice (TC-12 G-4). Re-run TC-11's catalogue, unread-badge and deterministic-id cases.
- **Settings (REQ-007 / TC-07).** New switch and title validation; the treasurer-only financial settings boundary (admin office edits non-financial settings only). **(v1.2)** The receipt fields leave `config/settings`, which becomes REQ-007's closed key list for the admin office (invitation expiry only in R1); re-run TC-07's `config/settings` key-list cases and its dues-card save (H49 proves the two cards don't refuse each other). `saveReceiptSettings` is a new callable beside REQ-007's `saveDuesSettings`.
- **(v1.2) Activity log (REQ-006 r6 / TC-06).** The shared audit helper's allow-list gains `receiptTitle`, `printNotBirNotice`, `hoaTin`, `hoaAddress`; without them every receipt save throws (MF-7). Re-run TC-06's "Settings" type filter and its allow-list refusal case; if TC-06 also plans the four receipt sentences from REQ-006's catalogue, run H39 once and report both.
- **(v1.2) Approval (REQ-012 r9 / TC-12).** `decidePayment` now reads the receipt settings from `config/receipt` and refuses a blank title; re-run TC-12-C29 to C31, A12, A13 and every approval case with the seeded title.
- **Void (REQ-014 / TC-14)** reuses the trigger, the sweep job, `receiptPdfStatus` and `getReceiptUrl`; TC-14's E-block covers the stamp. Run the overlapping cases once (Sibling test documents).
- **Anything that orders receipts** must sort by number once numbers pass `width` (H31): any staff list or export in the build that shows receipts.
- **(v1.1) Plain functions (owner standard 2026-11-30; Sol Arch).** The 95% check (in whole numbers, 20 × (next − rangeStart) ≥ 19 × (rangeEnd − rangeStart + 1)), zero-padding to a minimum width, the run-out check and number-order sorting should live in a plain module with no database, DOM or clock read: Sol Arch proposes `shared/domain/receiptSeries.js` with `takeNumber`, `formatOrNo` and `compareOrNo`, plus `money.toWords`; dates come from an injectable clock. Cases B1–B10, B12, B14–B18, H5, H6, H13, H22–H24 (and H31 for `compareOrNo`) are marked **unit-layer candidates** for QE; B19 is deliberately the one end-to-end print check, and B11, B13 cross screens or data. QA sets no layer. A floating-point `0.95 ×` check was checked for a range size where it misjudges the exact boundary: none exists (0.95 is stored a hair low, but the error is smaller than half a unit in the last place, so 0.95 × N rounds back to the exact 19N/20 when that is whole), so no boundary case is added and the whole-number rule is simply stated.

**Existing specs and screens QE should re-run:** `tests/specs/ui/smoke.spec.js` (SMK-owner-* for Dues & Payments, SMK-admin-* for Settings and Approvals), `navigation.spec.js` NAV-07 / NAV-08 (375 px, DEF-001); TC-09, TC-10, TC-11, TC-12, TC-14, TC-15 once their specs exist; TC-04 K-block and L5.

**Not affected:** sign-in (TC-01), the household directory and import (TC-03) except the owner-name edit used as a fixture step, invite codes and slips (TC-04 except removal and `linkedAt`), billing run generation (REQ-008) except the opening-balance fixture, announcements (TC-16, TC-17) except the pop-up order check J14.

### Known failure patterns, checked

| Pattern | Applies? | Cases |
|---|---|---|
| Copy promises what the code doesn't do | Yes: "Receipt PDF" must yield the file; "Preparing receipt…" must become ready without reload; "issued electronically after the treasurer matched…"; **(v1.1)** "Receipt … is ready to download" only when it is; the void row never says "issued, but the file isn't ready"; the 95% banner after run-out (NG-5) | A8, D2, D3, D13, K5, K6, H24 |
| A value written for one role, never shown back | Yes: title, switch, TIN, address, received-from (now also on the review), `receiptPdfStatus`, "Receipt ready", the banner flag | Register; A3, A15–A21, C9, D2, K1, H20 |
| Status-gated rule checked for one transition only | Yes: button by status × file status × sale rule × void; access by caller state; notification by file transition | Status enumerations 1–3; D1–D18, G-block, K5–K12 |
| Same concept, different word on another screen | Yes: "official receipt", "receipt OR-nnnnn", never "e-receipt"; "Made before you joined" everywhere; review name vs printed name | J10, G10, C12 |
| Dates computed in UTC where the user means local | Yes: date issued, date of payment, balance-line "as of" just after Manila midnight (16:30 UTC the day before), link date vs submission | **A22**, A2, A9, G4–G6 |
| (v1.1) Tests that read the real date or run in one time zone only (owner standard 2026-11-30) | Yes: every date-dependent case runs on the injected clock, in Asia/Manila and UTC; signed-URL expiry is the stated real-time exception | A1, A2, A9, A22, G4–G6, D6 (two zones); E1, E2 (real time) |
| A derived figure doesn't refresh after a related write | Yes: button state after the file (or void file) is ready; the banner after a new range; balance-line snapshot | D2, D12, H21, A9 |
| Zero and "not set" look the same | Yes: TIN unset; switch unset vs `false`; `rangeEnd` unset; "Fully paid" vs credit; **₱0.50 "Zero Pesos"** | A10, A11, A15, A20, H7, B6, B15 |
| A write silently refused by security rules | Yes: client reads and writes of `receipts`, Storage, `counters/or`, `receivedFromName`, the switch, the title; **(v1.2)** every client write to `config/receipt`, the treasurer's included; callable refusals asserted, not inferred | E7, E8, F11, F12, H9, H18, H32, C13, H36, H41 to H45 |
| Double-tap / two devices create duplicates | Yes: **two treasurers at the last number, at 95%, at OR-99999**; one notification per member under retries; **(v1.2)** double press on "Save settings" (one log entry); two first saves at once (one wins) | H26, H27, H29, K8, E5, H47, H50 |
| Stale reference | Yes: receipt voided while preparing; person removed with the button open; late render after settings change; sale while pending; **(v1.2)** receipt settings saved by another treasurer since the card opened; treasurer role removed with a valid token | D17, G13, C5, C10, H48, H54 |
| Backdrop click loses work or leaves stale state | No modal holds input here (Settings is a page form; the reject dialog is TC-12's) | n/a |
| A modal appearing mid-flow blocks the next action | Yes: the important-announcement pop-up (REQ-017) on opening Dues & Payments | J14 |
| Assumed SDK/network behaviour baked into a case | Yes: signed URL expiry and non-revocability, signBlob, PDF viewers, `pdf-lib` tagging | E1, J5 (assumptions marked) |
| Data leaking across households or roles | Yes, the core privacy risk: previous owner's name after a sale; removed person; notification recipients; banner to non-treasurers | F-block, G-block, K9–K11, H25 |

### Scenario list by mandatory type

- **Negative** (v1.2 adds: blank and 61-character title sent directly, H18; unknown key, non-boolean switch, bad TIN, long address, H41 to H45; admin and board callers, H11; client writes, H36; stale save, H48; removed treasurer, H54): pending and rejected payments; other household; no household; admin, board, guard; signed out; direct Firestore and Storage access; past `rangeEnd`; stale treasurer token; pre-link payment; expired link; **(v1.1)** removed person (incl. submitter); void file preparing or failed; homeowner asking for `variant: 'issued'`; blank, spaces-only and 61-character title; editing the received-from name; non-treasurer changing the switch; failed file sends no notification. D7, D8, D11, D13, E1, F1–F13, G3, G9, G11, G13, H3, H9, H10, H14, H16, H18, H32, C13, K6, K12.
- **Boundary** (v1.2 adds: TIN 20 vs 21 characters, H43, H44; address 200 vs 201, H45; empty TIN clears, H46; first save with no document, H47; save with nothing changed, H51): ₱0.01, ₱0.50, ₱0.99, ₱1.00, ₱1.01, ₱1.25, ₱2.00, ₱21/₱20, ₱99, ₱1,021, ₱1,850.50, ₱100,000.00; last number in range and one past; 95% exactly and one below, at `rangeStart` 1 and 1001, fractional threshold; OR-99999 → OR-100000; title 60/61, trimmed; `linkedAt` equal to `submittedAt` and one second after; 15 minutes; sweep at 15 minutes; 5th failed retry; switch unset vs false. B1–B7, B14–B17, D5, D6, E2, G5, G6, G16, H4–H6, H13, H15–H17, H22–H24, A20.
- **Usability** (v1.2 adds: "Saving…" while in flight, H50; saved, stale and failed copy that says what to do, H37, H48, H53; typed values kept after an error, H53): button accessible name, 44 px, "Preparing receipt…" keeps width, phone viewer, real text and reading order, 9 pt, contrast, A4 and Letter, plain error messages; **(v1.1)** switch label and keyboard, title messages under the field, banner at 375 px, void failure message. J-block (J15, J16, J18, J19 new).
- **Navigation** (v1.2: no new route; the receipt card is a card on the existing Settings page; after "Save settings" the treasurer stays on Settings, H37): Dues & Payments to the PDF and back; treasurer detail to PDF; deep link to a receipt route; refresh while preparing; admin and board can't reach the button; **(v1.1)** "Receipt ready" opens Dues & Payments highlighted. J1, J2, J11, J12, J17, F6, F7.

---

## Layer legend (QE)

QE set each live case's **Layer** at triage on 2026-12-07, against TC-13 v1.1 (owner-approved 2026-12-07), REQ-013 r7 and SA-001 r3 Final. Nothing else in a live case changed. The two retired cases (D14, E11) read `n/a (retired)`, and four prose lines that quoted the placeholder now say QE set the layers (QE triage, finding 1). The reasons, the Unit list for Dev, the specs, the locator contract, the automation order, the overlaps and the findings are in **QE triage** at the end. Rows, with each case's status (Planned, Blocked, NG part held, *provisional*), are in [COVERAGE-MAP.md](COVERAGE-MAP.md).

| Layer | Meaning here | Owner |
|---|---|---|
| **Unit** | Vitest on a plain module (no DOM, no Firebase, no network, no clock read): amount in words, oldest-first allocation, the receipt series (`takeNumber`, `formatOrNo`, `compareOrNo`, the whole-number 95% rule), title validation, the receipt-access rule, the sweep's pick list, the payment-row and treasurer-detail view models, the receipt snapshot builder with "now" passed in, and **the receipt PDF itself**: the `shared/pdf/` receipt template rendered in Node from a snapshot fixture, its text extracted and its layout measured (reading order, font size, contrast, the printable area on A4 and Letter, a ₱ glyph in the embedded font) | Dev writes, QE reviews |
| **API** | The Auth, Firestore, Functions and Storage emulators, called directly: `decidePayment`, `getReceiptUrl`, the receipt PDF trigger and the sweep job (run on demand), `@firebase/rules-unit-testing` for Firestore and Storage rules, Admin SDK reads of `receipts`, `counters/or`, `staffStatus/receiptSeries`, `notifications` and Storage object generations. Render pause, forced failure, crash after upload and event replay are **emulator-only test hooks**. The server clock is the test-only injectable clock. No browser | QE |
| **API (staging)** | The same kind of test on `hoa-portal-staging`. Only real Cloud Storage checks a V4 signed URL's expiry, against Google's clock (E1, E2, E3). Real minutes pass, with no fake clock | QE |
| **UI** | Playwright against the emulator-backed app: what only a browser shows (states that change without a reload, messages on screen, focus and announcements, navigation, 375 px), plus the wiring from a click to a function. *(mobile)* rows run in the `mobile` project | QE |
| **Journey** | One end-to-end happy path that crosses layers on purpose: the homeowner pays, the treasurer approves, and the homeowner downloads the receipt and reads the amount in figures and in words (B19) | QE |
| **Manual** | Real phones' PDF viewers (J8) and the exploratory charters (X1–X3) | QE |

**The receipt's content is proven at Unit, not by downloading files in a browser.** The template is a plain function of the snapshot, so a Unit test can render it and read its text. API cases prove that the right snapshot is written and the same file is served. UI cases prove only that the button gets the file. **Visual checks** (J5 reading order, J6 9 pt and 4.5:1, J7 A4 and Letter) are Unit checks on the rendered layout, because they are measurable and must fail when broken. The look on real devices and real printers stays Manual (J8, X2). **Time:** every date case runs on an injected instant, never today's date. Every case tagged Two time zones runs twice at Unit, under `TZ=Asia/Manila` and `TZ=UTC`. Emulator clock cases (C5, C14, D4, D5) move the test-only injectable server clock. Only E1–E3 wait real time, on staging.

---

## A. Receipt content

#### TC-13-A1: Pressing "Receipt PDF" on an approved payment opens a file named after the receipt number
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner (U-CARLO, HH-A). **Tags:** Provisional — SA-001 follow-up
- **Setup:** Injected clock: U-CARLO submitted ₱1,800.00 at 2026-11-27 09:00 Asia/Manila; S-TREAS approved it at 2026-11-28 10:00 Asia/Manila; `receiptPdfStatus` is `ready`. (v1.1: fixed clock replaces "Manila today", review fix 2)
- **Action:** U-CARLO opens Dues & Payments and presses "Receipt PDF" on that payment.
- **Expected:** A PDF opens or downloads; its file name is `{receipt number}.pdf` (for example `OR-00093.pdf`), the same number shown on the row.
- **Don't assert:** the exact number (it depends on the counter); whether the browser opens or downloads.

#### TC-13-A2: The receipt shows the title, number, date of payment and date issued
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Two time zones (Asia/Manila, UTC) · (v1.1: review fix 2)
- **Setup:** As A1 (injected clock); date paid typed "Nov 27, 2026"; approved 2026-11-28 10:00 Asia/Manila; title setting "Official Receipt".
- **Action:** Read the PDF text; repeat with the runner in UTC.
- **Expected:** "Official Receipt", "{title} No. OR-nnnnn", "Date of payment Nov 27, 2026", "Date issued Nov 28, 2026", identical in both runs.
- **Don't assert:** layout positions.

#### TC-13-A3: "Received from" is the owner on file at submission, with the lot, not the submitter
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO submits; U-CARLO reads). **Tags:** —
- **Setup:** HH-A's owner on file is ZZ Ana Reyes; U-CARLO (a family member) submits and S-TREAS approves.
- **Action:** Read the PDF.
- **Expected:** "Received from: ZZ Ana Reyes · Blk 2 Lot 7"; U-CARLO's name does not appear anywhere on the receipt.
- **Don't assert:** punctuation spacing around "·".

#### TC-13-A4: The amount appears in figures with the ₱ sign and in words
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** ₱1,800.00 approved.
- **Expected:** "Amount received ₱1,800.00" and "The sum of One Thousand Eight Hundred Pesos Only"; "Total ₱1,800.00".
- **Don't assert:** letter case of the words beyond the copy of record.

#### TC-13-A5: "Applied to" lists the period and amount the payment covered
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** HH-A owes October 2026 only; ₱1,800.00 approved.
- **Expected:** One line "Association dues · October 2026 ₱1,800.00".
- **Don't assert:** column alignment.

#### TC-13-A6: The receipt shows the payment method, the full reference number and the payee
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** Reference "9000000000001"; payee set in REQ-007 settings.
- **Expected:** "Payment method: QR Ph transfer", "Reference no. 9000000000001" (full, not last 4), "Paid to {payee}".
- **Don't assert:** the payee text value (fixture-dependent).

#### TC-13-A7: The signature block names the approving treasurer, with no signature image
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** S-TREAS (ZZ Liza Santos) approved.
- **Expected:** "Approved by ZZ Liza Santos, Treasurer"; the PDF contains no image object in the signature area.
- **Don't assert:** font weight.

#### TC-13-A8: The note says the receipt was issued after the treasurer matched the reference, not that the portal verified it
**Priority** P2 · **Type** UI/UX (copy honesty) · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "This receipt was issued electronically by the {HOA name} portal after the treasurer matched the reference number with the collection account. Keep it for your records." No text claims the portal verified or confirmed the payment.
- **Don't assert:** line wrapping.

#### TC-13-A9: The balance line shows the amount still due as of the date issued
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO, HH-C). **Tags:** Two time zones (Asia/Manila, UTC) · (v1.1: review fix 2)
- **Setup:** HH-C owes October and November (₱3,600.00); ₱1,800.00 approved at 2026-11-28 10:00 Asia/Manila (injected clock).
- **Expected:** "Account balance after this payment, as of Nov 28, 2026: ₱1,800.00 due", identical with the runner in Asia/Manila and in UTC.
- **Don't assert:** that this equals today's balance (it is a snapshot).

#### TC-13-A10: The balance line reads "Fully paid" when the payment clears the account
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** HH-A owes ₱1,800.00; ₱1,800.00 approved.
- **Expected:** "…as of {date issued}: Fully paid"; not "₱0.00 due" and not "₱0.00 credit".
- **Don't assert:** —

#### TC-13-A11: The balance line reads "₱x credit" after an overpayment
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN, HH-B). **Tags:** —
- **Setup:** HH-B owes ₱1,800.00; ₱2,000.00 approved.
- **Expected:** "…as of {date issued}: ₱200.00 credit".
- **Don't assert:** —

#### TC-13-A12: The footer carries the HOA name, the receipt number and the lot
**Priority** P3 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "{HOA name} · OR-nnnnn · Blk 2 Lot 7" on every page of the PDF; the HOA name matches the brand under test (Greenfield Homes HOA or Gentri Heights HOA).
- **Don't assert:** page count (one page expected, but not asserted).

#### TC-13-A13: The peso sign prints as "₱" and reads back as U+20B1, never "PHP"
**Priority** P1 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** Any approved receipt.
- **Action:** Extract the PDF text.
- **Expected:** Every amount starts with the character U+20B1; the string "PHP " appears nowhere; no box or missing-glyph character appears when the PDF is rendered.
- **Don't assert:** which font is embedded.

#### TC-13-A14: A name with "ñ" prints correctly
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ROBERTO, HH-C, owner on file "ZZ Roberto Peña"). **Tags:** —
- **Expected:** "Received from: ZZ Roberto Peña · Blk 6 Lot 4" with "ñ" in both the rendered page and extracted text.
- **Don't assert:** —

#### TC-13-A15: With TIN and address unset, the receipt has no TIN or address line
**Priority** P2 · **Type** Boundary (not set) · **Layer** Unit · **Writes** No
**Role:** Treasurer sets nothing; homeowner reads. **Tags:** —
- **Setup:** `hoaTin` and `hoaAddress` absent from settings.
- **Expected:** No "TIN" text and no address line; no empty label such as "TIN " or a blank header row.
- **Don't assert:** header height.

#### TC-13-A16: TIN and address set later print on new receipts only
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** —
- **Setup:** Receipt R1 issued with TIN and address unset.
- **Action:** S-TREAS sets an invented TIN ("000-000-000-000") and address ("ZZ Test Address"); approves another payment, receipt R2.
- **Expected:** R2 shows "TIN 000-000-000-000 · ZZ Test Address"; R1, downloaded again, still has no TIN or address line.
- **Don't assert:** TIN format validation (not specified).

#### TC-13-A17: The receipt title comes from the title setting in force at issue
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** Title "Official Receipt".
- **Action:** Change the title to "Acknowledgement Receipt"; approve a payment.
- **Expected:** The new receipt's title and number label read "Acknowledgement Receipt" / "Acknowledgement Receipt No.".
- **Don't assert:** —

#### TC-13-A18: Changing the title doesn't change receipts already issued
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Setup:** R1 issued as "Official Receipt"; title then changed (A17).
- **Action:** Download R1 again.
- **Expected:** R1 still reads "Official Receipt".
- **Don't assert:** —

#### TC-13-A19: With "Print 'This is not a BIR official receipt or invoice.'" turned on, new receipts carry the line and earlier ones don't
**Priority** P2 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer (S-TREAS) sets; homeowner (U-CARLO) reads. **Tags:** Provisional — SA-001 follow-up (`printNotBirNotice`) · (v1.1: r6, G-2)
- **Setup:** Receipt R1 issued with the switch off (the default).
- **Action:** S-TREAS turns on "Print "This is not a BIR official receipt or invoice." on new receipts" in Settings and saves; approves another payment, receipt R2.
- **Expected:** R2's PDF contains "This is not a BIR official receipt or invoice."; R1, downloaded again, does not.
- **Don't assert:** where on the page the line sits. D5 decides only whether the switch is turned on in production; the behaviour itself is testable now.

#### TC-13-A20: With the switch never set, receipts carry no "not a BIR" line
**Priority** P2 · **Type** Boundary (not set) · **Layer** Unit · **Writes** Yes
**Role:** Treasurer approves; homeowner reads. **Tags:** Provisional — SA-001 follow-up (`printNotBirNotice`) · (v1.1: r6, G-2)
- **Setup:** `config/receipt` (v1.2, was `config/settings`) has a title but no `printNotBirNotice` value at all (seeded by the Admin SDK), as opposed to an explicit `false`.
- **Action:** Approve a payment; read the PDF. Repeat with the setting stored as `false`.
- **Expected:** Neither receipt contains "BIR"; the Settings switch shows off in both cases.
- **Don't assert:** — (v1.2: the field is named `printNotBirNotice` in REQ-013 r8)

#### TC-13-A21: Turning the switch off again stops the line on later receipts only
**Priority** P3 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r6, G-2)
- **Setup:** A19 done (R2 carries the line).
- **Action:** Turn the switch off; approve a payment, receipt R3.
- **Expected:** R3 has no line; R2, downloaded again, still has it.
- **Don't assert:** —

#### TC-13-A22: An approval just after midnight Manila time is dated with the Manila date, not the UTC date
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer (S-TREAS) approves; homeowner (U-ROBERTO, HH-C) reads. **Tags:** Two time zones (Asia/Manila, UTC) · (v1.1: review fix 3)
- **Setup:** Injected clock. HH-C owes October and November 2026 (₱3,600.00); U-ROBERTO submitted ₱1,800.00 at 2026-11-28 20:00 Asia/Manila. S-TREAS approves at **2026-11-29 00:30 Asia/Manila**, which is **2026-11-28 16:30 UTC** (Manila is UTC+8, no daylight saving).
- **Action:** Read the PDF; repeat the whole case with the runner in UTC.
- **Expected:** "Date issued Nov 29, 2026" and "Account balance after this payment, as of Nov 29, 2026: ₱1,800.00 due", in both runs; "Nov 28, 2026" appears only if it is the typed date paid.
- **Don't assert:** the time of day (not printed).

## B. Amount in words and allocation

*(v1.1, review should-fix) B1–B7 and B14–B18 test the `money.toWords` rule on its own, and B8–B10, B12 the oldest-first allocation (`shared/domain/ledger.js`): all are **unit-layer candidates** for QE (plain functions, no DOM, database or clock). B11 (three screens) and B13 (data check over the run) are not. B19 is the only end-to-end print check of the words line, so it is deliberately not a unit candidate.*

#### TC-13-B1: Whole pesos are written "… Pesos Only"
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** none (amount-to-words rule). **Tags:** Unit-layer candidate · (v1.1: review fix 4, garbled example replaced)
- **Expected:** ₱1,800.00 → "One Thousand Eight Hundred Pesos Only"; ₱2,000.00 → "Two Thousand Pesos Only"; ₱1,000.00 → "One Thousand Pesos Only". ₱1,000,000.00 can't occur: REQ-010 decision 5 caps one payment at ₱100,000.00, refused at submission ("That's more than ₱100,000.00. …", TC-10).
- **Don't assert:** —

#### TC-13-B2: Centavos are written as "and nn/100"
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** none (amount-to-words rule). **Tags:** Unit-layer candidate · (v1.1: now the rule only; the printed copy is B19, review should-fix "each scenario once")
- **Expected:** ₱1,850.50 → "One Thousand Eight Hundred Fifty Pesos and 50/100 Only".
- **Don't assert:** —

#### TC-13-B3: Single-digit centavos keep two digits
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** none. **Tags:** Unit-layer candidate
- **Expected:** ₱1,001.05 → "One Thousand One Pesos and 05/100 Only"; ₱1,800.10 → "… and 10/100 Only".
- **Don't assert:** —

#### TC-13-B4: The largest accepted payment, ₱100,000.00, is written correctly
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** none. **Tags:** Unit-layer candidate
- **Expected:** "One Hundred Thousand Pesos Only"; ₱99,999.99 → "Ninety-Nine Thousand Nine Hundred Ninety-Nine Pesos and 99/100 Only" (hyphenated, r6 G-3).
- **Don't assert:** — **(v1.1: gap tag G-3 removed)**

#### TC-13-B5: Teens, tens and hundreds are written without gaps or doubled words
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** none. **Tags:** Unit-layer candidate
- **Expected:** ₱100.00 → "One Hundred Pesos Only"; ₱10,010.00 → "Ten Thousand Ten Pesos Only"; ₱19,000.00 → "Nineteen Thousand Pesos Only"; ₱11,111.11 → "Eleven Thousand One Hundred Eleven Pesos and 11/100 Only"; no "Zero" inside a number, no double spaces. (v1.1: expected strings added, review fix 4)
- **Don't assert:** —

#### TC-13-B6: One peso is singular, and an amount under one peso starts "Zero Pesos"
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** none (amount-to-words rule). **Tags:** Unit-layer candidate · (v1.1: r6, G-3)
- **Expected:** ₱1.00 → "One Peso Only"; ₱1.25 → "One Peso and 25/100 Only"; ₱0.50 → "Zero Pesos and 50/100 Only". REQ-010 accepts any amount above ₱0 (minimum ₱0.01), so these can occur.
- **Don't assert:** —

#### TC-13-B7: The amount in words never disagrees with the figure
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** none. **Tags:** Unit-layer candidate
- **Setup:** A table of at least 50 amounts from ₱0.01 to ₱100,000.00 including every boundary above.
- **Expected:** Converting the words back gives the same centavos for every row.
- **Don't assert:** —

#### TC-13-B8: A payment covering several months lists each month, oldest first
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Treasurer approves; homeowner (U-ROBERTO) reads. **Tags:** Unit-layer candidate (allocation, `ledger.js`)
- **Setup:** HH-C owes October and November 2026 at ₱1,800.00 each; pays ₱3,600.00.
- **Expected:** "Association dues · October 2026 ₱1,800.00" then "Association dues · November 2026 ₱1,800.00"; Total ₱3,600.00.
- **Don't assert:** —

#### TC-13-B9: A partial payment is applied to the oldest bill only
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; homeowner. **Tags:** Unit-layer candidate (allocation, `ledger.js`)
- **Setup:** HH-C owes October and November; pays ₱1,000.00.
- **Expected:** One line "Association dues · October 2026 ₱1,000.00"; no November line; balance line "₱2,600.00 due".
- **Don't assert:** —

#### TC-13-B10: An overpayment adds an "Advance payment (credit)" line
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; homeowner (U-JUAN). **Tags:** Unit-layer candidate (allocation, `ledger.js`)
- **Setup:** HH-B owes ₱1,800.00; pays ₱2,000.00.
- **Expected:** "Association dues · {period} ₱1,800.00" and "Advance payment (credit) ₱200.00"; Total ₱2,000.00.
- **Don't assert:** —

#### TC-13-B11: After the overpayment, the statement reads "₱200.00 credit"
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** B10.
- **Action:** Open Dues & Payments (statement, REQ-009) and the dashboard (REQ-015).
- **Expected:** Statement balance "₱200.00 credit"; dashboard "₱0.00" with "₱200.00 credit"; the receipt's balance line "₱200.00 credit". The same word "credit" in all three.
- **Don't assert:** layout.

#### TC-13-B12: A payment made entirely in advance, with nothing owed, is all credit
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; homeowner (U-MARIA, HH-M, fully paid). **Tags:** Unit-layer candidate (allocation, `ledger.js`)
- **Setup:** HH-M owes nothing; pays ₱1,800.00.
- **Expected:** One line "Advance payment (credit) ₱1,800.00"; no "Association dues" line; balance line "₱1,800.00 credit".
- **Don't assert:** —

#### TC-13-B13: Lines applied always add up to the receipt total
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** none (data check over every receipt the run created). **Tags:** Staging note: admin SDK read of `receipts`
- **Expected:** For every receipt, the sum of lines equals the amount received, in centavos.
- **Don't assert:** —

#### TC-13-B14: "Peso" is singular only when the whole-peso part is exactly one
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** none (amount-to-words rule). **Tags:** Unit-layer candidate · (v1.1: r6, G-3)
- **Expected:** ₱1.01 → "One Peso and 01/100 Only"; ₱2.00 → "Two Pesos Only"; ₱101.00 → "One Hundred One Pesos Only"; ₱1,001.00 → "One Thousand One Pesos Only"; ₱21.00 → "Twenty-One Pesos Only" (all plural: the whole part is not exactly one).
- **Don't assert:** —

#### TC-13-B15: The smallest and largest amounts under one peso
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** none. **Tags:** Unit-layer candidate · (v1.1: r6, G-3)
- **Expected:** ₱0.01 → "Zero Pesos and 01/100 Only"; ₱0.99 → "Zero Pesos and 99/100 Only". Never "Pesos and …" with no leading number, never "Zero Peso".
- **Don't assert:** —

#### TC-13-B16: Compounds from 21 to 99 are hyphenated; round tens and teens are not
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** none. **Tags:** Unit-layer candidate · (v1.1: r6, G-3)
- **Expected:** ₱21.00 "Twenty-One", ₱99.00 "Ninety-Nine Pesos Only", ₱1,021.00 "One Thousand Twenty-One Pesos Only", ₱45,067.00 "Forty-Five Thousand Sixty-Seven Pesos Only"; ₱20.00 "Twenty", ₱90.00 "Ninety", ₱19.00 "Nineteen", ₱11.00 "Eleven" with no hyphen.
- **Don't assert:** —

#### TC-13-B17: "and" appears only before the centavos, never between hundreds and tens
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** none. **Tags:** Unit-layer candidate · (v1.1: r6, G-3)
- **Expected:** ₱150.00 → "One Hundred Fifty Pesos Only" (not "One Hundred and Fifty"); ₱1,150.50 → "One Thousand One Hundred Fifty Pesos and 50/100 Only" (exactly one "and"); ₱100,000.00 contains no "and".
- **Don't assert:** —

#### TC-13-B18: Every word is in title case, including both halves of a compound
**Priority** P3 · **Type** UI/UX (consistency) · **Layer** Unit · **Writes** No
**Role:** none. **Tags:** Unit-layer candidate · (v1.1: r6, G-3)
- **Expected:** "Twenty-One", "Ninety-Nine" (not "Twenty-one"); "Pesos", "Peso", "Only", "Zero" capitalised; "and" lower case.
- **Don't assert:** —

#### TC-13-B19: An approved receipt prints the amount in words from the rule, next to the matching figure
**Priority** P1 · **Type** Happy path (acceptance, end to end) · **Layer** Journey · **Writes** Yes
**Role:** Homeowner (U-JUAN, HH-B) submits; treasurer (S-TREAS) approves; homeowner reads the PDF. **Tags:** (v1.1: r6, G-3; narrowed after review: the one print check of the words line)
- **Setup:** U-JUAN pays ₱1,850.50; approved.
- **Action:** Read the PDF's "Amount received" and "The sum of …" lines.
- **Expected:** "Amount received ₱1,850.50" and "The sum of One Thousand Eight Hundred Fifty Pesos and 50/100 Only", the words exactly as the rule cases give them (no truncation, no font substitution, hyphens and "/" intact).
- **Don't assert:** line wrapping. The Scenario Outline's six rows are proven by the rule cases, not re-printed here: ₱1.00, ₱1.25, ₱0.50 → B6; ₱99.00, ₱1,021.00 → B16; ₱100,000.00 → B4.

#### TC-13-B20: A payment that falls on an opening balance prints a line for it
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer approves; homeowner reads. **Tags:** NG-3 (the line's wording) · cross-reference TC-12-C19
- **Setup:** HH-O (opening balance ₱9,000.00, December 2026 billed, REQ-008); U-OLIVIA pays ₱1,800.00; approved.
- **Expected:** One "Applied to" line of ₱1,800.00 for the opening balance, not for December 2026; Total ₱1,800.00; balance line "₱9,000.00 due" (₱7,200.00 left on the opening balance plus December's ₱1,800.00).
- **Don't assert:** the line's label (REQ-013's Lines copy has only "Association dues · {Period}" and "Advance payment (credit)"; REQ-009 uses "Balance before {first period}": NG-3).

## C. The same receipt every time

#### TC-13-C1: A receipt downloaded after the dues rate changed and the owner was renamed shows the same content
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** —
- **Setup:** R1 downloaded; then the dues rate changed (REQ-007) and HH-A's owner on file renamed (REQ-003).
- **Action:** S-TREAS downloads R1 again (a later day on the staging clock, or simply later).
- **Expected:** Receipt number, received-from name, amounts, lines applied, balance line and date issued are the same as the first download.
- **Don't assert:** download time.

#### TC-13-C2: Two downloads of the same receipt return the same file
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** Homeowner and treasurer. **Tags:** Provisional — SA-001 follow-up
- **Action:** Download R1 as U-CARLO and as S-TREAS; compare.
- **Expected:** Byte-identical files (same hash); the PDF's creation and modification dates equal the receipt's `issuedAt`, not the download time.
- **Don't assert:** the hash value.

#### TC-13-C3: A re-render of the same receipt produces the same file
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** Yes
**Role:** none (trigger). **Tags:** Provisional — SA-001 follow-up · Staging note: force a retry
- **Setup:** R1 `ready`, `issued.pdf` stored. Render R1 again from its snapshot to a scratch location (not the receipt's path), and separately run the trigger a second time for R1 (a retried event).
- **Expected:** A fresh render from the snapshot hashes the same as the stored file; the second trigger run leaves the Storage generation of `issued.pdf` unchanged (it is never rewritten, C4); `pdfStatus` stays `ready`.
- **Don't assert:** retry timing. (v1.1: expected rewritten so it no longer implies a second write, review fix 6)

#### TC-13-C4: The issued file is never overwritten
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (trigger, sweep job). **Tags:** Provisional — SA-001 follow-up · Staging note: Storage access
- **Setup:** R1 `ready`, `issued.pdf` stored with a known generation number.
- **Action:** Run the sweep job; replay the create event.
- **Expected:** `issued.pdf` keeps its generation and hash.
- **Don't assert:** —

#### TC-13-C5: A late first render prints the values in force at approval, not the values at render time
**Priority** P1 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Treasurer (S-TREAS, display name "ZZ Liza Santos"). **Tags:** Provisional — SA-001 follow-up (sweep job) · Staging note: force render failure · (v1.1: r6, G-5)
- **Setup:** HOA name setting "ZZ Villa Verde HOA", payee "ZZ Villa Verde HOA · GCash", title "Official Receipt", "not a BIR" switch off, TIN and address unset. Approve R1 while rendering is forced to fail.
- **Action:** Change the HOA name to "ZZ Renamed HOA", the payee to "ZZ Renamed HOA · Bank", S-TREAS's display name to "ZZ Liza S. Cruz", the title to "Acknowledgement Receipt", turn the switch on and set a TIN; S-ADMIN renames the lot's owner on file; approve a second payment for the same lot (R2); then remove the forced failure and run the sweep job.
- **Expected:** R1 shows "ZZ Villa Verde HOA" (note and footer), "Paid to ZZ Villa Verde HOA · GCash", "Approved by ZZ Liza Santos, Treasurer", "Official Receipt", no "not a BIR" line and no TIN line; R1's "Received from" and its balance line are those at R1's approval, unchanged by the rename and by R2. (v1.1: second payment and rename added, review should-fix)
- **Don't assert:** how long the sweep takes.

#### TC-13-C6: A sale while the payment is pending doesn't change "Received from"
**Priority** P1 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Homeowner submits; admin office changes owner; treasurer approves. **Tags:** —
- **Setup:** U-CARLO submits when the owner on file is ZZ Ana Reyes; S-ADMIN then changes it to ZZ Ben Cruz (REQ-003).
- **Action:** S-TREAS approves.
- **Expected:** The receipt reads "Received from: ZZ Ana Reyes · Blk 2 Lot 7".
- **Don't assert:** —

#### TC-13-C7: A rename after approval doesn't change an issued receipt
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Admin office; treasurer downloads. **Tags:** —
- **Setup:** R1 issued to ZZ Ana Reyes; S-ADMIN renames the owner on file.
- **Expected:** R1 still reads ZZ Ana Reyes; the next receipt for a payment **submitted** after the rename uses the new name.
- **Don't assert:** —

#### TC-13-C8: The receipt record's snapshot holds every printed value that could change later
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (data check after an approval by S-TREAS). **Tags:** Provisional — SA-001 follow-up (snapshot fields; SA-001 §4.2's `RECEIPTS` lists none of them) · Staging note: admin SDK read of `receipts` · (v1.1: r6, G-5)
- **Setup:** Approve one payment with every receipt setting set (title, switch on, TIN, address).
- **Action:** Read `receipts/{orNo}` with the admin SDK.
- **Expected:** The record itself carries the title, the "not a BIR" setting, TIN, address, HOA name, payee (account name and the account shown in Pay with QR) and the approver's display name, each equal to the value in force at approval, besides REQ-012's number, amounts, dates, received-from, lines and balance after.
- **Don't assert:** field names or nesting (SA to name them).

#### TC-13-C9: The treasurer's review of a pending payment shows "Received from on the receipt: {name}"
**Priority** P1 · **Type** Happy path (acceptance) · **Layer** UI · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** (v1.1: r7, decision 8 (a)) · cross-reference TC-12 (review screen)
- **Setup:** U-CARLO submitted a payment for HH-A while the owner on file was ZZ Ana Reyes.
- **Action:** S-TREAS opens the pending payment from Approvals.
- **Expected:** The review details include "Received from on the receipt: ZZ Ana Reyes"; U-CARLO appears as "Submitted by", not as the received-from name.
- **Don't assert:** the order of the review details.

#### TC-13-C10: After a sale while pending, the review shows the name copied at submission, not the new owner on file
**Priority** P1 · **Type** Stale reference · **Layer** UI · **Writes** Yes
**Role:** Homeowner submits; admin office (S-ADMIN) changes the owner; treasurer reviews. **Tags:** (v1.1: r7, decision 8 (a))
- **Setup:** As C6: U-CARLO submits under ZZ Ana Reyes; S-ADMIN then changes HH-A's owner on file to ZZ Ben Cruz.
- **Action:** S-TREAS opens the pending payment.
- **Expected:** "Received from on the receipt: ZZ Ana Reyes" (the same name C6's receipt then prints).
- **Don't assert:** —

#### TC-13-C11: A stale name is caught by rejecting with "Other", and the resubmitted payment's receipt carries the updated name
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer, admin office, homeowner (U-BEN). **Tags:** (v1.1: r7, decision 8 (a))
- **Setup:** Seeded against decision 8's process rule: U-BEN linked to HH-A while the owner on file still reads ZZ Ana Reyes; U-BEN submits ₱1,800.00 with reference "9000000000021".
- **Action:** S-TREAS sees "Received from on the receipt: ZZ Ana Reyes", rejects with "Other" and the reason "Owner name on file needs updating"; S-ADMIN changes the owner on file to ZZ Ben Cruz; U-BEN submits again with the same reference; S-TREAS approves.
- **Expected:** The rejection used no receipt number (the next number is unchanged); the second submission is accepted (a rejection frees the reference, REQ-012); its review and its receipt read ZZ Ben Cruz.
- **Don't assert:** the rejection notification wording (TC-12).

#### TC-13-C12: The review-screen name and the printed name are the same text, special characters included
**Priority** P2 · **Type** UI/UX (consistency) · **Layer** UI · **Writes** Yes
**Role:** Treasurer; homeowner (U-ROBERTO, HH-C, owner on file "ZZ Roberto Peña"). **Tags:** (v1.1: r7, decision 8 (a))
- **Action:** Review U-ROBERTO's pending payment; approve; read the PDF.
- **Expected:** "Received from on the receipt: ZZ Roberto Peña" and "Received from: ZZ Roberto Peña · Blk 6 Lot 4", with "ñ" in both.
- **Don't assert:** —

#### TC-13-C13: The treasurer can't change the "Received from" name (decision 8 option (b) is not built)
**Priority** P2 · **Type** Negative (security) · **Layer** API · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (v1.1: r7, decision 8 (a))
- **Action:** Look for an edit control next to "Received from on the receipt"; try a client write of `receivedFromName` on the payment's private details.
- **Expected:** No edit control; the write is refused and the stored name is unchanged.
- **Don't assert:** error code.

#### TC-13-C14: A crash after uploading the file but before marking it ready is finished without rewriting the file, and "Receipt ready" goes out once
**Priority** P1 · **Type** Data integrity (recovery) · **Layer** API · **Writes** Yes
**Role:** none (trigger, sweep job); homeowners U-CARLO and U-ANA read. **Tags:** Provisional — SA-001 follow-up (upload-then-`ready` order, `ifGenerationMatch: 0`, sweep) · Staging note: inject a crash between the upload and the status write · (v1.1: review fix 8)
- **Setup:** Approve one HH-A payment; the trigger uploads `issued.pdf` (note its generation and hash) and is then killed before setting `pdfPath` / `pdfStatus: ready`; `pdfStatus` is still `preparing`.
- **Action:** Let the trigger's retry run; if it doesn't, advance the injected sweep clock past 15 minutes and run the sweep job.
- **Expected:** `pdfStatus` and `receiptPdfStatus` become `ready`; `issued.pdf` keeps the same generation and hash (the existing file is accepted, not overwritten); exactly one `rcpt_{orNo}_{uid}` notification per eligible member.
- **Don't assert:** whether the retry or the sweep finished it.

#### TC-13-C15: The receipt's snapshot doesn't change after a void or any sweep run
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (data check); S-TREAS voids. **Tags:** Provisional — SA-001 follow-up (snapshot fields) · Staging note: admin SDK read of `receipts` · (v1.1: review should-fix)
- **Setup:** Read R1's snapshot fields (C8's list) and hash them in a stable field order.
- **Action:** Run the sweep job three times; void R1 (REQ-014); let the void render finish; run the sweep again.
- **Expected:** The snapshot hash is the same after every step; only the void fields (`voided`, `voidReason`, `voidedAt`, `voidedBy`, `voidPeriod`) and the void file status fields are added.
- **Don't assert:** the stored field names.

## D. File states (v1.1: void file states, r6 G-9)

#### TC-13-D1: While the file is being made, the row shows "Approved · OR-nnnnn" and a disabled "Preparing receipt…"
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Provisional — SA-001 follow-up
- **Setup:** Payment approved; `receiptPdfStatus` held at `preparing` (render paused in the emulator).
- **Expected:** "Approved · OR-nnnnn" and a disabled control reading "Preparing receipt…" where "Receipt PDF" will be; pressing it does nothing.
- **Don't assert:** spinner presence.

#### TC-13-D2: "Preparing receipt…" turns into "Receipt PDF" without reloading
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** Provisional — SA-001 follow-up
- **Setup:** D1 with the page open.
- **Action:** Let the render finish.
- **Expected:** Within a few seconds the control becomes an enabled "Receipt PDF" with no reload; pressing it opens the file.
- **Don't assert:** exact delay.

#### TC-13-D3: A failed file shows the issued number and a plain message
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** Provisional — SA-001 follow-up · Staging note: force render failure
- **Setup:** Render forced to fail past its retries; `receiptPdfStatus` `failed`.
- **Expected:** "Your receipt OR-nnnnn is issued, but the file isn't ready yet. Try again later, or contact the admin office."; the payment still reads Approved; the balance is reduced; the receipt record and number exist unchanged.
- **Don't assert:** where on the row the message sits.

#### TC-13-D4: The sweep job re-renders a failed receipt and the button becomes available
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** none (sweep job); homeowner reads. **Tags:** Provisional — SA-001 follow-up · Staging note
- **Setup:** D3, then remove the forced failure.
- **Action:** Run the sweep job.
- **Expected:** `pdfStatus` and `receiptPdfStatus` become `ready`; the homeowner sees "Receipt PDF".
- **Don't assert:** the hourly schedule itself.

#### TC-13-D5: After five failed sweep tries the receipt stays failed and one alert log carries the number only
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up · Staging note: log access
- **Setup:** Render always fails.
- **Action:** Run the sweep job six times.
- **Expected:** Renders are tried up to 5 times by the sweep, not a 6th; status stays `failed`; the structured log `receipt.pdf_failed` carries `orNo` and no name, lot, amount or reference.
- **Don't assert:** alert delivery.

#### TC-13-D6: A receipt stuck in "preparing" for over 15 minutes is picked up by the sweep job
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** none. **Tags:** Provisional — SA-001 follow-up (sweep, injectable clock) · Two time zones (Asia/Manila, UTC) · Staging note: seed timestamps · (v1.1: injected sweep clock, review fix 2)
- **Setup:** Injected sweep clock at 2026-11-28 10:30 Asia/Manila. Issued files: two receipts `preparing` with `issuedAt` 10:16 and 10:14 (14 and 16 minutes before the sweep clock; lost trigger event simulated). Void files: two receipts issued days earlier (`issuedAt` 2026-11-20) with `voidPdfStatus` `preparing`, voided at 10:16 and 10:14: their age is timed **from the void**, not from `issuedAt` (Sol Arch).
- **Action:** Run the sweep job; repeat the case with the runner in UTC.
- **Expected:** Only the two 16-minute files (the issued one with `issuedAt` 10:14 and the void one voided at 10:14) are rendered and become `ready`; the 14-minute ones are left alone, the void one although its `issuedAt` is days old. Same result in both time zones.
- **Don't assert:** —

#### TC-13-D7: A pending payment has no "Receipt PDF" button
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** A payment "Pending approval".
- **Expected:** No "Receipt PDF" and no "Preparing receipt…" on its row.
- **Don't assert:** —

#### TC-13-D8: A rejected payment has no "Receipt PDF" button
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** A payment "Rejected" with a reason.
- **Expected:** No receipt control on its row; no receipt number shown.
- **Don't assert:** —

#### TC-13-D9: The treasurer's payment detail shows the same file states
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** Provisional — SA-001 follow-up
- **Setup:** Three approved payments: preparing, ready, failed.
- **Expected:** "Preparing receipt…" disabled, "Receipt PDF" enabled, and the failed message respectively, each with its receipt number.
- **Don't assert:** wording of any extra staff-only detail.

*(v1.1) D10 to D18: after a void (r6, G-9; TC-14 G-6, G-7). TC-14's E-block owns the stamp's content and the void itself; these cases own what the homeowner row and `getReceiptUrl` do. Where TC-14-E6 / E7 prove the same behaviour, QE runs it once and reports both.*

#### TC-13-D10: While the void file is being made, the homeowner row shows "Void" and a disabled "Preparing receipt…"
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** Provisional — SA-001 follow-up (`void.pdf`, `voidPdfStatus`) · Staging note: pause render · (v1.1: r6, G-9)
- **Setup:** OR-nnnnn `ready`; S-TREAS voids it (REQ-014); the void render is paused.
- **Action:** U-CARLO opens Dues & Payments.
- **Expected:** The row reads "Void" with a disabled "Preparing receipt…" where "Receipt PDF" was; pressing it does nothing; the payment's `receiptPdfStatus` reads `preparing`.
- **Don't assert:** the void reason's position on the row (TC-14).

#### TC-13-D11: While the void file is being made, a direct request is refused rather than served the unstamped file
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Provisional — SA-001 follow-up (`getReceiptUrl`) · Staging note: pause render · (v1.1: r6, G-9)
- **Setup:** D10.
- **Action:** Call `getReceiptUrl` for the voided number (no variant, and with `variant: 'issued'`).
- **Expected:** Both refused; no URL returned; nothing pointing at `issued.pdf` reaches the browser.
- **Don't assert:** the refusal's error code.

#### TC-13-D12: When the void file is ready, "Receipt PDF" returns without a reload and gives the file stamped "VOID"
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** Provisional — SA-001 follow-up · (v1.1: r6, G-9)
- **Setup:** D10 with the page open.
- **Action:** Let the void render finish; press "Receipt PDF".
- **Expected:** The control becomes enabled with no reload; the file carries the "VOID" stamp; its file name is still `{receipt number}.pdf`.
- **Don't assert:** the stamp's date and reason text (TC-14-E1, E8).

#### TC-13-D13: A failed void file shows the void failure message and offers no unstamped file
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** Provisional — SA-001 follow-up · Staging note: force render failure · (v1.1: r6, G-9)
- **Setup:** The void render forced to fail past its retries; `voidPdfStatus` and `receiptPdfStatus` `failed`.
- **Expected:** "OR-nnnnn is void, but the void copy of the receipt isn't ready yet. Try again later, or contact the admin office." and never the issued-file wording "… is issued, but the file isn't ready yet …" (folded in from D14); no "Receipt PDF"; a direct `getReceiptUrl` call is refused.
- **Don't assert:** where on the row the message sits.

#### ~~TC-13-D14: The void failure message differs from the issued-file failure message~~ — Retired in v1.1
**Priority** P3 · **Type** UI/UX (copy honesty) · **Layer** n/a (retired) · **Writes** Yes
**Retired in v1.1** (review should-fix, "each scenario once"): D3 already asserts the issued-file wording and D13 now asserts the void wording and the absence of the issued wording, so D14 tested nothing of its own.

#### TC-13-D15: The treasurer sees "Receipt PDF (void copy)" and "Original as issued", each giving its own file
**Priority** P2 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** Provisional — SA-001 follow-up (`variant`) · cross-reference TC-14-E3, E4 · (v1.1: r6; TC-14 G-7)
- **Setup:** A void receipt with both files `ready`.
- **Action:** Open the payment's detail; press each button.
- **Expected:** "Receipt PDF (void copy)" gives the stamped file; "Original as issued" gives the unstamped file, byte-identical to the download before the void (C2's hash).
- **Don't assert:** button order.

#### TC-13-D16: The sweep job retries a failed or stuck void file as it does an issued file
**Priority** P3 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** none (sweep job); homeowner reads. **Tags:** Provisional — SA-001 follow-up · Staging note · (v1.1: r6, G-9)
- **Setup:** D13, then remove the forced failure.
- **Action:** Run the sweep job.
- **Expected:** `voidPdfStatus` and `receiptPdfStatus` become `ready`; the homeowner row offers "Receipt PDF" (stamped file); `issued.pdf` is untouched (C4).
- **Don't assert:** the 5-try limit (D5 covers the shape).

#### TC-13-D17: A void before the issued file was ever ready never exposes the unstamped file to homeowners
**Priority** P2 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO); treasurer voids. **Tags:** Provisional — SA-001 follow-up · Staging note: pause render · (v1.1: r6, G-9; NG-1 withdrawn after review, notification now asserted)
- **Setup:** Approve; hold the issued render at `preparing`; S-TREAS voids; then let both renders finish in either order.
- **Expected:** The homeowner row goes from "Preparing receipt…" to "Void" with "Preparing receipt…", then "Receipt PDF" giving only the stamped file; at no point does `getReceiptUrl` return `issued.pdf` to U-CARLO, and `receiptPdfStatus` never shows `ready` for the issued file once the void is committed. **No "Receipt ready" is sent** when `issued.pdf` finishes after the void: REQ-013 sends it only "to each linked member who may download it", and after a void no homeowner may download the issued file (no `rcpt_{orNo}_*` document).
- **Don't assert:** which render finishes first.

#### TC-13-D18: A homeowner's "Made before you joined" void row shows no receipt control at all
**Priority** P2 · **Type** Security (privacy) · **Layer** Unit · **Writes** Yes
**Role:** U-BEN (linked to HH-A after the payment was submitted). **Tags:** cross-reference TC-14-E10 · (v1.1: TC-14 G-8)
- **Setup:** A pre-link HH-A payment, approved, then voided.
- **Expected:** "Void · Made before you joined", with no reason, no receipt number and no "Preparing receipt…" or "Receipt PDF", whatever the void file's status.
- **Don't assert:** —

#### TC-13-D19: Once the void file is ready, a homeowner asking for the issued variant never gets the unstamped file
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Provisional — SA-001 follow-up (`getReceiptUrl` `variant`) · (v1.1: review fix 7; D11 covers only the preparing state)
- **Setup:** A void receipt with `voidPdfStatus` `ready` (D12).
- **Action:** Call `getReceiptUrl` for the number with `variant: 'issued'`, with `variant: 'void'` and with no variant.
- **Expected:** Each call either returns a link to the stamped `void.pdf` or is refused; none returns a link to `issued.pdf` (check the signed URL's object path and the downloaded file's hash against the issued file's).
- **Don't assert:** whether `variant: 'issued'` is refused or silently served the void file (REQ-013 says only that homeowners get the void version).

## E. Download link

#### TC-13-E1: A copied download address stops working after 15 minutes
**Priority** P1 · **Type** Security · **Layer** API (staging) · **Writes** No
**Role:** Homeowner (U-CARLO); and U-ANA, removed by S-ADMIN right after copying. **Tags:** Provisional — SA-001 follow-up · Staging note: signed URLs need staging (signBlob) · **Real-time staging exception** (no fake clock reaches Storage's expiry check) · (v1.1: E11 folded in, review should-fix)
- **Setup:** U-CARLO presses "Receipt PDF" and copies the address the browser opened. Second run: U-ANA does the same on a receipt she submitted, and S-ADMIN removes her from HH-A (REQ-004) right after.
- **Action:** Open each address again after 15 minutes and a few seconds of real time.
- **Expected:** Both refused by Storage (no PDF content returned). Removal adds no earlier cut-off and none is promised ("stops working within 15 minutes"); U-ANA's fresh press or call is refused (G11, G13).
- **Don't assert:** the exact error page; whether U-ANA's address still works in the minutes before expiry (a signed URL can't be revoked).

#### TC-13-E2: The address works within 15 minutes
**Priority** P2 · **Type** Boundary · **Layer** API (staging) · **Writes** No
**Role:** Homeowner. **Tags:** Provisional — SA-001 follow-up · Staging note · **Real-time staging exception** (v1.1)
- **Action:** Open the copied address at about 14 minutes of real time.
- **Expected:** The same PDF is returned.
- **Don't assert:** second-level precision of the expiry.

#### TC-13-E3: Pressing "Receipt PDF" again after expiry gives a fresh working link
**Priority** P1 · **Type** Happy path · **Layer** API (staging) · **Writes** No
**Role:** Homeowner. **Tags:** Provisional — SA-001 follow-up · Staging note
- **Setup:** E1.
- **Action:** Press "Receipt PDF" again.
- **Expected:** The file opens; the new address differs from the expired one.
- **Don't assert:** URL format.

#### TC-13-E4: The link is a time-limited signed address, not a permanent token link
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Homeowner. **Tags:** Provisional — SA-001 follow-up
- **Action:** Inspect the address returned by `getReceiptUrl`.
- **Expected:** It carries an expiry (V4 signature with a 900-second lifetime); it is not a Firebase `getDownloadURL()` token address (`…?alt=media&token=…`).
- **Don't assert:** the signing key id.

#### TC-13-E5: Repeated presses change nothing
**Priority** P3 · **Type** Concurrency · **Layer** API · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** Press "Receipt PDF" five times quickly.
- **Expected:** At most five downloads; no Firestore document is created or changed; no audit entry (downloads aren't logged in R1).
- **Don't assert:** how many viewer tabs open.

#### TC-13-E6: A dropped connection during download shows how to recover
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Staging note: network throttling
- **Action:** Press "Receipt PDF" with the connection cut before the link returns.
- **Expected:** "Couldn't download the receipt. Check your connection and try again."; the row keeps "Receipt PDF" enabled; pressing again after reconnecting works.
- **Don't assert:** behaviour of a download already handed to the phone's viewer (outside the app).

#### TC-13-E7: No client can read `receipts/` in Storage directly
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** U-CARLO, S-TREAS, S-ADMIN. **Tags:** Provisional — SA-001 follow-up (v1.1: SA-001 r3 §4.2 still lists `receipts/{orNo}.pdf` as readable by the owning household and admin; REQ-013 says no client read)
- **Action:** Each tries a Storage client read of `receipts/{orNo}/issued.pdf`.
- **Expected:** Every read refused, the treasurer's included (downloads go only through `getReceiptUrl`).
- **Don't assert:** error code names.

#### TC-13-E8: No client can write or delete in `receipts/` in Storage
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-CARLO, S-TREAS. **Tags:** Provisional — SA-001 follow-up (v1.1: path `receipts/{orNo}/issued.pdf` is not in SA-001 r3, which has `receipts/{orNo}.pdf`)
- **Action:** Upload a file to `receipts/{orNo}/issued.pdf`; delete it.
- **Expected:** Both refused; the stored file is unchanged (same hash).
- **Don't assert:** —

#### TC-13-E9: File name, Storage path and link carry no personal data
**Priority** P2 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** Homeowner. **Tags:** Provisional — SA-001 follow-up (v1.1: the `receipts/{orNo}/…` folder shape)
- **Expected:** File name is the receipt number only; the path is `receipts/{orNo}/…`; neither contains a name, lot, email or reference number.
- **Don't assert:** —

#### TC-13-E10: Signed links never appear in logs
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** none (log check after E1–E6). **Tags:** Staging note: log access
- **Expected:** No function log line contains a signed URL or its signature parameter.
- **Don't assert:** —

#### ~~TC-13-E11: A download address copied before the person's removal stops working within 15 minutes~~ — Retired in v1.1
**Priority** P2 · **Type** Security (stale reference) · **Layer** n/a (retired) · **Writes** Yes
**Retired in v1.1** (review should-fix, "each scenario once"): the signed URL expires the same way whoever holds it, and removal changes nothing about the link. Folded into E1 as a second run; the removed person's fresh requests are G11 and G13.

## F. Access and roles

All F cases assert the refusal explicitly ("no button" alone is not proof).

#### TC-13-F1: A member of another household is refused a receipt by number
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Homeowner (U-MARIA, HH-M). **Tags:** —
- **Action:** Call `getReceiptUrl` with HH-A's receipt number.
- **Expected:** Refused; the screen shows "You don't have access to this receipt."; no URL returned.
- **Don't assert:** error code.

#### TC-13-F2: Guessing neighbouring receipt numbers is refused for each one
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** U-MARIA. **Tags:** —
- **Action:** Request the 10 receipt numbers before and after her own.
- **Expected:** Only HH-M's receipts succeed; every other is refused with the same message, whether the number exists or not (no difference that reveals which numbers exist).
- **Don't assert:** —

#### TC-13-F3: Opening another household's receipt by link is refused
**Priority** P1 · **Type** Security · **Layer** UI · **Writes** No
**Role:** U-MARIA. **Tags:** —
- **Action:** Open the app route a "Receipt PDF" press uses for an HH-A receipt (if the app has one), and a fresh HH-A signed link expired by E1's wait.
- **Expected:** "You don't have access to this receipt." for the route; the expired link refused.
- **Don't assert:** whether the app has a receipt route at all.

#### TC-13-F4: The treasurer can download any household's receipt from the payment detail
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** —
- **Action:** Open HH-A's approved payment; press "Receipt PDF".
- **Expected:** The same file the household gets (same hash as C2).
- **Don't assert:** —

#### TC-13-F5: A treasurer who is also a homeowner can download receipts in the treasurer view
**Priority** P2 · **Type** Security (role) · **Layer** UI · **Writes** No
**Role:** S-TREAS-HO. **Tags:** —
- **Expected:** In "Treasurer" view, any household's receipt downloads; in "My household" view, HH-T's own receipts download as for any member.
- **Don't assert:** —

#### TC-13-F6: Admin office staff see no receipt button and are refused by the server
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** Admin office staff (S-ADMIN). **Tags:** —
- **Expected:** No payment detail with "Receipt PDF" in the admin menu; `getReceiptUrl` for any receipt refused.
- **Don't assert:** —

#### TC-13-F7: Board members are refused receipts in R1
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** S-BOARD. **Tags:** —
- **Expected:** No receipt button reachable; `getReceiptUrl` refused.
- **Don't assert:** R2 behaviour.

#### TC-13-F8: Guards are refused receipts
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** S-GUARD. **Tags:** —
- **Expected:** `getReceiptUrl` refused; no payments screen reachable.
- **Don't assert:** —

#### TC-13-F9: A signed-in person with no household is refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** U-STRANGER. **Tags:** —
- **Expected:** `getReceiptUrl` refused for every fixture receipt.
- **Don't assert:** —

#### TC-13-F10: A signed-out caller is refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** anonymous. **Tags:** —
- **Expected:** `getReceiptUrl` refused as unauthenticated.
- **Don't assert:** —

#### TC-13-F11: Homeowners can't read `receipts/{orNo}` in Firestore, even their own
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-CARLO, U-ANA. **Tags:** Provisional — SA-001 follow-up
- **Action:** Client read of their own receipt document and a query on `receipts` by household.
- **Expected:** Both refused (homeowners read status only through `payments.receiptPdfStatus`).
- **Don't assert:** —

#### TC-13-F12: No client can write a receipt or the counter
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-CARLO, S-TREAS, S-ADMIN. **Tags:** Provisional — SA-001 follow-up (`receiptPdfStatus`) (v1.1)
- **Action:** Create, update or delete a `receipts` document; update `counters/or`; set `receiptPdfStatus` on a payment.
- **Expected:** Every write refused; documents unchanged.
- **Don't assert:** —

#### TC-13-F13: A treasurer whose role was removed is refused, even with a still-valid token
**Priority** P1 · **Type** Security (stale reference) · **Layer** API · **Writes** No
**Role:** S-TREAS-2 after `setRole` removal. **Tags:** —
- **Setup:** S-TREAS-2 has a payment detail open; the developer removes the treasurer role (`staff/{uid}` gone, token not yet refreshed).
- **Action:** Press "Receipt PDF".
- **Expected:** Refused with "You don't have access to this receipt."
- **Don't assert:** —

#### TC-13-F14: A household member who didn't submit, linked before submission, can download
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** No
**Role:** Homeowner (U-ANA, HH-A). **Tags:** —
- **Setup:** U-CARLO submitted; U-ANA was linked before that.
- **Expected:** U-ANA sees "Receipt PDF" and gets the same file.
- **Don't assert:** —

## G. Privacy after a sale and after removal (decision 5, option (b); v1.1: r6 G-6, G-8)

#### TC-13-G1: A new owner sees the lot's full current balance
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** No
**Role:** U-BEN, linked to HH-A after U-ANA's removal. **Tags:** —
- **Setup:** HH-A has receipts from before the sale and an unpaid bill.
- **Expected:** Dues & Payments shows the same balance the treasurer sees for HH-A.
- **Don't assert:** the figure.

#### TC-13-G2: Payments submitted before the new owner's link date show date, amount and status only, with no receipt number
**Priority** P1 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** U-BEN. **Tags:** (v1.1: r6, G-6)
- **Expected:** Each pre-link approved payment reads "{date} · {amount} · Approved · Made before you joined"; the receipt number appears nowhere on the row (text, link, accessible name or tooltip); no "Receipt PDF", no "Preparing receipt…".
- **Don't assert:** —

#### TC-13-G3: A new owner asking for a pre-link receipt directly is refused
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-BEN. **Tags:** —
- **Action:** Call `getReceiptUrl` with a pre-link HH-A receipt number.
- **Expected:** Refused; "You don't have access to this receipt."
- **Don't assert:** —

#### TC-13-G4: The rule uses submission time, not the typed date paid
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** U-BEN. **Tags:** Staging note: seed `submittedAt` · Two time zones (Asia/Manila, UTC) · (v1.1: fixed instants, review fix 2)
- **Setup:** Injected clock. U-BEN linked at 2026-12-10 09:00 Asia/Manila; a payment submitted at 2026-12-08 21:00 Asia/Manila (13:00 UTC) with a typed date paid of "Dec 12, 2026", approved. Run with the runner in Asia/Manila and in UTC.
- **Expected:** That payment shows date, amount and status only, no "Receipt PDF"; `getReceiptUrl` refused.
- **Don't assert:** —

#### TC-13-G5: A payment submitted at exactly the link time is visible
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** U-BEN. **Tags:** Staging note: seed timestamps · Two time zones (Asia/Manila, UTC) · (v1.1: review fix 2)
- **Setup:** `members.linkedAt` and the payment's `submittedAt` both seeded as 2026-12-10 00:00:00.000 Asia/Manila (2026-12-09 16:00:00.000 UTC), a Manila-midnight instant where a date-only comparison in UTC would disagree. Run with the runner in Asia/Manila and in UTC.
- **Expected:** Receipt available ("linkedAt on or before submittedAt").
- **Don't assert:** —

#### TC-13-G6: A payment submitted one second before the link time is not
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** U-BEN. **Tags:** Staging note · Two time zones (Asia/Manila, UTC) · (v1.1: review fix 2)
- **Setup:** `linkedAt` 2026-12-10 00:00:00 Asia/Manila; `submittedAt` = `linkedAt` − 1 s (2026-12-09 23:59:59 Asia/Manila, 15:59:59 UTC). Run with the runner in Asia/Manila and in UTC.
- **Expected:** No receipt; direct request refused.
- **Don't assert:** —

#### TC-13-G7: Payments submitted after the new owner linked have receipts
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** U-BEN. **Tags:** (v1.1: r7, decision 8 (a))
- **Setup:** Following decision 8's process rule, S-ADMIN changed HH-A's owner on file to ZZ Ben Cruz **before** inviting U-BEN; U-BEN submits after linking; approved.
- **Expected:** "Receipt PDF" available; "Received from: ZZ Ben Cruz · Blk 2 Lot 7". (When the office skipped the rule, the review screen is the safeguard: C11.)
- **Don't assert:** —

#### TC-13-G8: A family member linked after the owner loses the earlier receipts (accepted consequence)
**Priority** P2 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-ELLA, linked to HH-A after U-BEN. **Tags:** —
- **Setup:** U-BEN submitted a payment before U-ELLA linked; approved.
- **Expected:** U-ELLA sees that payment as date, amount, status only, no receipt; U-BEN still sees its receipt.
- **Don't assert:** —

#### TC-13-G9: A removed submitter is refused their own receipt, and gets it back once re-linked
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** U-CARLO. **Tags:** (v1.1: r6, G-8; title changed, v1's "keeps access" no longer holds while removed)
- **Setup:** U-CARLO submitted and the payment was approved; S-ADMIN removes U-CARLO from HH-A; later he is re-linked (new `linkedAt` after the submission).
- **Expected:** While removed, `getReceiptUrl` refuses with "You don't have access to this receipt." (current membership is required even for the submitter). After re-linking he gets the receipt again (current member **and** submitter), although his new `linkedAt` is after the submission.
- **Don't assert:** —

#### TC-13-G10: The pre-link row uses the label "Made before you joined", as on the statement
**Priority** P3 · **Type** UI/UX (consistency) · **Layer** UI · **Writes** No
**Role:** U-BEN. **Tags:** (v1.1: r6, G-6)
- **Expected:** The payment row on Dues & Payments reads "{date} · {amount} · {status} · Made before you joined" (REQ-009, REQ-010 copy), the same words on the dashboard's recent payments (TC-15) and the statement.
- **Don't assert:** —

#### TC-13-G11: The removed previous owner can't download any of the lot's receipts
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-ANA after removal. **Tags:** (v1.1: r6, G-8; TC-04-L5 wins)
- **Setup:** U-ANA was the owner and a member; she submitted one payment herself (approved); U-CARLO submitted others; then she was removed.
- **Action:** Call `getReceiptUrl` for every HH-A receipt number, her own submission included.
- **Expected:** Every call refused with "You don't have access to this receipt.", including the receipt for the payment she submitted.
- **Don't assert:** —

#### TC-13-G12: Staff still download every receipt of the lot after a sale
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** No
**Role:** S-TREAS. **Tags:** —
- **Expected:** Every HH-A receipt, before and after the sale, downloads.
- **Don't assert:** —

#### TC-13-G13: A removed person pressing the "Receipt PDF" button still open on their screen is refused
**Priority** P1 · **Type** Security (stale reference) · **Layer** UI · **Writes** Yes
**Role:** U-ANA (HH-A); admin office removes her. **Tags:** Staging note: two sessions · (v1.1: r6, G-8)
- **Setup:** U-ANA has Dues & Payments open with "Receipt PDF" on a payment she submitted; in another session S-ADMIN removes her from HH-A.
- **Action:** U-ANA presses "Receipt PDF" before her screen refreshes.
- **Expected:** "You don't have access to this receipt."; no file and no URL.
- **Don't assert:** whether the page has already been replaced by the not-linked page (TC-04 owns that timing).

#### TC-13-G14: A rejected payment made before the viewer joined shows no rejection reason
**Priority** P2 · **Type** Security (privacy) · **Layer** Unit · **Writes** Yes
**Role:** U-BEN. **Tags:** (v1.1: r6, G-6)
- **Setup:** A pre-link HH-A payment rejected with reason "Reference number not found".
- **Expected:** "{date} · {amount} · Rejected · Made before you joined"; the reason text appears nowhere on the row.
- **Don't assert:** —

#### TC-13-G15: A "Made before you joined" row shows no reference number, not even the last four digits
**Priority** P2 · **Type** Security (privacy) · **Layer** Unit · **Writes** No
**Role:** U-BEN. **Tags:** (v1.1: r6, G-6)
- **Setup:** A pre-link approved payment with reference "9000000000001".
- **Expected:** Neither "9000000000001" nor "…0001" appears on the row or in its accessible name.
- **Don't assert:** —

#### TC-13-G16: The submitter's own pre-link payment is not labelled "Made before you joined"
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** U-CARLO (still a member). **Tags:** Staging note: seed `linkedAt` · (v1.1: r6, G-6; REQ-009 r5 exception)
- **Setup:** U-CARLO's `linkedAt` seeded after the `submittedAt` of a payment he submitted (as after a re-link, G9), approved.
- **Expected:** The row reads "Approved · OR-nnnnn" with "Receipt PDF"; no "Made before you joined" label.
- **Don't assert:** —

## H. Receipt number series, 95% warning and receipt settings (v1.1: r6 G-2, G-4, G-10, G-11)

#### TC-13-H1: The receipt number is the prefix plus the next number, padded to the set width
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Developer script sets the series; treasurer approves. **Tags:** Staging note: developer script run
- **Setup:** Series `{prefix: "OR-", next: 93, width: 5}`.
- **Action:** Approve one payment.
- **Expected:** OR-00093; the next approval gives OR-00094.
- **Don't assert:** —

#### TC-13-H2: Approvals take consecutive numbers with none skipped or repeated
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Two treasurers. **Tags:** Cross-reference TC-12 (gap-free under concurrency)
- **Setup:** 50 approvals, some at the same moment, plus some rejections between them.
- **Expected:** Receipt numbers form a consecutive run within each registered range (the jump between ranges set by the developer script, H28, is not a gap); rejections use none; every receipt has a file once `ready`.
- **Don't assert:** which treasurer got which number.

#### TC-13-H3: Past the end of a registered range the approval is refused and the payment stays pending
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** Provisional — SA-001 follow-up · Staging note: developer script
- **Setup:** `rangeEnd` = 5000; OR-05000 already issued; one payment pending.
- **Action:** Approve it.
- **Expected:** "Receipt numbers have run out. Ask the developer to add the next registered range."; the payment stays "Pending approval"; no receipt created; `counters/or.next` unchanged; balance and `pendingCentavos` unchanged; no notification.
- **Don't assert:** —

#### TC-13-H4: The last number in the range can be issued
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — SA-001 follow-up · Staging note
- **Setup:** `rangeEnd` = 5000; `next` = 5000.
- **Expected:** Approval succeeds as OR-05000.
- **Don't assert:** —

#### TC-13-H5: The approval that reaches 95% of the range adds the warning line to its toast
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** Provisional — SA-001 follow-up (`rangeStart`, "nearly used" flag) · Unit-layer candidate (`takeNumber`) · NG-4 (toast layout) · Staging note · (v1.1: r6, G-4)
- **Setup:** `rangeStart` 1, `rangeEnd` 5000, `next` 4750. REQ-013's rule `(next − rangeStart) ≥ 0.95 × (rangeEnd − rangeStart + 1)`, checked in whole numbers as **20 × (next − rangeStart) ≥ 19 × (rangeEnd − rangeStart + 1)** and evaluated on `next` after this approval takes its number: 20 × 4750 = 95,000 ≥ 19 × 5000 = 95,000.
- **Action:** Approve one payment (OR-04750).
- **Expected:** The approval succeeds as OR-04750 and its toast carries the line "95% of receipt numbers in this range are used. Ask the developer to add the next registered range."
- **Don't assert:** how the line is joined to REQ-012's "Approved. Receipt … issued to …" text (NG-4).

#### TC-13-H6: The approval just below 95% carries no warning line
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — SA-001 follow-up · Unit-layer candidate (`takeNumber`) · Staging note · (v1.1: r6, G-4; priority P2 → P1, the pair with H5)
- **Setup:** As H5 with `next` = 4749: 20 × 4749 = 94,980 < 95,000.
- **Expected:** OR-04749 issued; the toast has no 95% line; Approvals shows no banner.
- **Don't assert:** —

#### TC-13-H7: With no range end set there is no warning and no refusal
**Priority** P2 · **Type** Boundary (not set) · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — SA-001 follow-up (`rangeEnd`) (v1.1) · Staging note
- **Setup:** `rangeEnd` absent; `next` = 99990.
- **Expected:** Approvals succeed with no warning line and no Approvals banner.
- **Don't assert:** what happens past the width (H13, H29).

#### TC-13-H8: Settings has no field for the receipt prefix or first number
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** Open Settings.
- **Expected:** A receipt title field; no prefix, first number, width or range field anywhere in Settings.
- **Don't assert:** —

#### TC-13-H9: A treasurer can't change the series, from the browser or through the receipt settings
**Priority** P1 · **Type** Security · **Layer** TBD · **Writes** Yes
**Role:** S-TREAS. **Tags:** (v1.2 rewritten: the receipt settings moved to `config/receipt`, written only by `saveReceiptSettings`, REQ-013 r8)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** Client write to `counters/or` (`next`, `prefix`, `rangeEnd`); a `saveReceiptSettings` call whose `changes` holds a `prefix` key.
- **Expected:** Both refused; the series is unchanged; `config/receipt` is unchanged.
- **Don't assert:** — (the closed key list in general: H41)

#### TC-13-H10: The treasurer can change the receipt title, and an empty title isn't saved
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r6, G-10; v1.2: "save" is the receipt card's own "Save settings", REQ-013 r8; behaviour unchanged)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** Clear the title and leave the field; try to save; then type "Official Receipt" and save.
- **Expected:** "Add a receipt title" shows under the field on leaving it, and the empty title is not saved (the stored title is unchanged); "Official Receipt" then saves.
- **Don't assert:** —

#### TC-13-H11: Only the treasurer can change the receipt settings: admin office, board, guard and homeowner are refused
**Priority** P1 · **Type** Security (role) · **Layer** TBD · **Writes** Yes
**Role:** S-ADMIN (ZZ Paolo Aquino), S-BOARD, S-GUARD, U-CARLO. **Tags:** (v1.2 rewritten: REQ-013 r8 decision 9 scenario "Only the treasurer can change the receipt settings"; **v1.2 review fixes PA-10, SA-9:** board leg is the no-access page, guard and homeowner added)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** S-ADMIN opens Settings; S-BOARD opens the Settings address; each of the four calls `saveReceiptSettings` directly with a new title.
- **Expected:** S-ADMIN has no way to change the receipt settings in Settings (no editable receipt card); S-BOARD gets the no-access page on Settings (TC-02-E6 owns that page; asserted here only as "no receipt card"); all four calls are refused (role check, claim and `staff/{uid}`); `config/receipt` and the activity log are unchanged.
- **Don't assert:** whether the admin office's card is hidden or shown read-only (NG-7). Direct Firestore writes: H36.

#### TC-13-H12: A series set to start after a paper booklet issues that number first
**Priority** P2 · **Type** Back-compat · **Layer** Unit · **Writes** Yes
**Role:** Developer script; treasurer. **Tags:** Staging note: developer script
- **Setup:** Script sets `next` = 1251 (booklet ended at 1250).
- **Expected:** First approval gives OR-01251; no lower number is ever issued.
- **Don't assert:** —

#### TC-13-H13: After OR-99999 the next receipt is OR-100000, with nothing skipped or repeated
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — SA-001 follow-up (`width` as a minimum) · Unit-layer candidate (`formatOrNo`) · Staging note: developer script · (v1.1: r6, G-11; priority P3 → P1, receipt numbering)
- **Setup:** `width` 5, `next` 99999, no `rangeEnd`.
- **Action:** Approve two payments one after the other.
- **Expected:** OR-99999 then OR-100000 (width is a minimum: no truncation to "OR-00000", no refusal); `counters/or.next` ends at 100001.
- **Don't assert:** —

#### TC-13-H14: A title of spaces only is treated as empty
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r6, G-10)
- **Action:** Replace the title with four spaces and leave the field; try to save.
- **Expected:** "Add a receipt title"; not saved; the next receipt still carries the previous title.
- **Don't assert:** —

#### TC-13-H15: A title of exactly 60 characters saves and prints in full
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; homeowner reads. **Tags:** (v1.1: r6, G-10)
- **Action:** Save a 60-character title (for example "ZZ Acknowledgement Receipt of Association Dues Collection 60" padded to exactly 60); approve a payment.
- **Expected:** No message; saved; the PDF title and the "{title} No." label show all 60 characters, unclipped on A4 and US Letter (J7).
- **Don't assert:** where the title wraps.

#### TC-13-H16: A title of 61 characters shows the limit message and isn't saved
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r6, G-10)
- **Action:** Type a 61-character title.
- **Expected:** "Receipt title can be up to 60 characters" under the field; the setting is not saved; deleting one character clears the message.
- **Don't assert:** whether the field also stops input at 61.

#### TC-13-H17: Spaces around the title are trimmed, and the 60 limit counts the trimmed title
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r6, G-10, "1–60 characters, trimmed")
- **Action:** Save "  Official Receipt  "; then a 60-character title with two spaces before and after.
- **Expected:** Both save; the stored and printed titles have no leading or trailing spaces; no limit message for the padded 60-character title.
- **Don't assert:** —

#### TC-13-H18: The save function refuses a blank or 61-character title sent directly
**Priority** P1 · **Type** Security · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS), calling `saveReceiptSettings` directly, bypassing the form. **Tags:** (v1.2: **unblocked and rewritten**, R1-BLOCKED Q25, REQ-013 r8 decision 9; was Blocked on NG-2; P2 → P1, an official receipt's title)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Setup:** `config/receipt.title` "Official Receipt"; current `seenUpdatedAt`.
- **Action:** Three calls with `changes.title` "", "   " and a 61-character title.
- **Expected:** Each refused; `config/receipt.title` still "Official Receipt"; no activity-log entry.
- **Don't assert:** the error code. Approval's backstop for a blank title is TC-12-C29.

#### TC-13-H19: Every later approval at or above 95% repeats the warning line
**Priority** P2 · **Type** Boundary · **Layer** UI · **Writes** Yes
**Role:** Treasurer (S-TREAS and S-TREAS-2). **Tags:** Provisional — SA-001 follow-up · Staging note · (v1.1: r6, G-4)
- **Setup:** H5 done (OR-04750 issued).
- **Action:** Approve OR-04751 as S-TREAS and OR-04752 as S-TREAS-2.
- **Expected:** Both toasts carry the 95% line.
- **Don't assert:** —

#### TC-13-H20: Once 95% is reached, Approvals shows the warning banner above the list for every treasurer
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Treasurer S-TREAS-2 (did not make the approval). **Tags:** Provisional — SA-001 follow-up (`staffStatus/receiptSeries.nearlyUsed`) · NG-4 · Staging note · (v1.1: r6, G-4)
- **Setup:** S-TREAS approved OR-04750 (H5).
- **Action:** S-TREAS-2 signs in afterwards and opens Approvals; reload the page.
- **Expected:** A banner above the list reads "95% of receipt numbers in this range are used. Ask the developer to add the next registered range.", before and after the reload, with the list still usable below it.
- **Don't assert:** banner colour.

#### TC-13-H21: The banner goes away only when the developer script sets a new range
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Developer script; treasurers. **Tags:** Provisional — SA-001 follow-up · Staging note: developer script · (v1.1: r6, G-4)
- **Setup:** H20 (banner showing).
- **Action:** Sign out and in, approve further payments below `rangeEnd` (banner stays); then the developer script sets a new range `rangeStart` 7001, `next` 7001, `rangeEnd` 9000.
- **Expected:** The banner stays through sign-out, sign-in and approvals; after the script it is gone for both treasurers, and the next approval (OR-07001) has no warning line.
- **Don't assert:** how fast the banner disappears on an already-open page.

#### TC-13-H22: A range that continues a paper booklet warns at 95% of its own size
**Priority** P1 · **Type** Boundary (acceptance) · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — SA-001 follow-up (`rangeStart`) · Unit-layer candidate (`takeNumber`) · Staging note: developer script · (v1.1: r6, G-4)
- **Setup:** `rangeStart` 1001, `next` 2899, `rangeEnd` 3000 (2,000 numbers; 95% = 1,900).
- **Action:** Approve three payments.
- **Expected:** OR-02899 has no warning line (2900 − 1001 = 1899); OR-02900 has it (2901 − 1001 = 1900); OR-02901 has it too (1901, above 95% with `rangeStart` ≠ 1).
- **Don't assert:** —

#### TC-13-H23: When 95% of the range isn't a whole number, the threshold is not rounded down
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — SA-001 follow-up · Unit-layer candidate (`takeNumber`) · Staging note · (v1.1: r6, G-4)
- **Setup:** `rangeStart` 1, `next` 950, `rangeEnd` 1001 (1,001 numbers; 95% = 950.95).
- **Action:** Approve two payments.
- **Expected:** OR-00950 has no warning line (950 < 950.95; in whole numbers 20 × 950 = 19,000 < 19 × 1001 = 19,019); OR-00951 has it (20 × 951 = 19,020 ≥ 19,019).
- **Don't assert:** —

#### TC-13-H24: The last number in the range carries the warning line
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — SA-001 follow-up (`staffStatus/receiptSeries.exhausted`) · Unit-layer candidate · NG-5 (banner copy only) · Staging note · (v1.1: r6, G-4)
- **Setup:** As H4 (`rangeStart` 1, `rangeEnd` 5000, `next` 5000).
- **Expected:** OR-05000 is issued with the 95% line; `staffStatus/receiptSeries` then reads `nearlyUsed: true`, `exhausted: true`; the banner stays after it, and after the next approval is refused (H3).
- **Don't assert:** the banner's wording once `exhausted` is true (NG-5).

#### TC-13-H25: Nobody but treasurers sees the warning, and homeowners can't read its flag
**Priority** P2 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** S-ADMIN, S-BOARD, U-CARLO, S-GUARD; S-TREAS as the allowed reader. **Tags:** Provisional — SA-001 follow-up (`staffStatus/receiptSeries`, named in Sol Arch's v1.1 review, not yet in SA-001) · (v1.1: r6, G-4)
- **Setup:** Banner condition true (H20): `staffStatus/receiptSeries` `{nearlyUsed: true, exhausted: false, updatedAt}`.
- **Expected:** No warning on any screen these roles can reach. Client reads of `staffStatus/receiptSeries`: S-TREAS allowed; S-ADMIN, S-BOARD, S-GUARD and U-CARLO refused. Client writes by every role, S-TREAS included, refused (functions only). A homeowner read of `counters/or` is refused.
- **Don't assert:** —

#### TC-13-H33: A one-character title saves and prints
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; homeowner reads. **Tags:** (v1.1: review fix 5, lower edge of 1–60)
- **Action:** Save "R" and approve a payment; then save " R " and approve another.
- **Expected:** No validation message either time; both save as "R" (the second trimmed); both receipts read "R" as the title and "R No. OR-nnnnn".
- **Don't assert:** —

#### TC-13-H34: The "nearly used" status changes only when its value changes, and the range script resets it
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (data check); treasurer approves; developer script. **Tags:** Provisional — SA-001 follow-up (`staffStatus/receiptSeries`) · Staging note: admin SDK · (v1.1: Sol Arch review)
- **Setup:** `rangeStart` 1, `rangeEnd` 5000, `next` 4748; note `staffStatus/receiptSeries.updatedAt`.
- **Action:** Approve OR-04748 and OR-04749 (below 95%), OR-04750 (reaches it), OR-04751; then the script sets a new range.
- **Expected:** `updatedAt` is unchanged after OR-04748 and OR-04749; `nearlyUsed` becomes true in the same transaction as OR-04750 (never true without that receipt existing); unchanged after OR-04751; reset to `nearlyUsed: false`, `exhausted: false` by the script.
- **Don't assert:** the `updatedAt` value.

#### TC-13-H26: Two treasurers approving at once with one number left: one gets the last number, the other is refused and nothing else changes
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS and S-TREAS-2, two sessions. **Tags:** Provisional — SA-001 follow-up · Staging note: two sessions at once, developer script · (v1.1: new, money-critical boundary)
- **Setup:** `rangeEnd` 5000, `next` 5000; two different pending payments from different lots.
- **Action:** Both press Approve at the same moment.
- **Expected:** Exactly one approval succeeds, as OR-05000; the other sees "Receipt numbers have run out. Ask the developer to add the next registered range." and its payment stays "Pending approval"; exactly one receipt document exists for OR-05000, none for OR-05001; `counters/or.next` is 5001; only the approved lot's balance changed.
- **Don't assert:** which treasurer wins.

#### TC-13-H27: Two approvals at once across the 95% threshold get consecutive numbers, and only the one that reaches 95% warns
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS and S-TREAS-2, two sessions. **Tags:** Provisional — SA-001 follow-up · Staging note: two sessions at once · (v1.1: r6, G-4)
- **Setup:** `rangeStart` 1, `rangeEnd` 5000, `next` 4749.
- **Action:** Both approve at the same moment.
- **Expected:** OR-04749 and OR-04750, one each, no gap or repeat; the approval that took OR-04750 shows the warning line, the one that took OR-04749 doesn't; the banner shows afterwards for both.
- **Don't assert:** which treasurer gets which number.

#### TC-13-H28: After the developer adds the next range, a payment refused at run-out can be approved and takes the new range's first number
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Developer script; treasurer. **Tags:** Provisional — SA-001 follow-up · Staging note: developer script · (v1.1: new)
- **Setup:** H3 (OR-05000 issued, a payment refused and still pending).
- **Action:** The script sets `rangeStart` 7001, `next` 7001, `rangeEnd` 9000; S-TREAS approves the pending payment.
- **Expected:** Approved as OR-07001; no number between 05001 and 07000 is ever issued; the gap between ranges is the registered ranges', not a missing receipt.
- **Don't assert:** —

#### TC-13-H29: Two approvals at once at OR-99999 give OR-99999 and OR-100000
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS and S-TREAS-2, two sessions. **Tags:** Provisional — SA-001 follow-up (`width` as a minimum) · Staging note: two sessions at once, developer script · (v1.1: r6, G-11)
- **Setup:** `width` 5, `next` 99999, no `rangeEnd`; two pending payments from different lots.
- **Action:** Both approve at the same moment.
- **Expected:** One OR-99999 and one OR-100000; no repeat, no gap; `next` ends at 100001.
- **Don't assert:** which treasurer gets which.

#### TC-13-H30: OR-100000 is shown whole everywhere it appears
**Priority** P2 · **Type** Boundary · **Layer** UI · **Writes** No
**Role:** Homeowner and treasurer. **Tags:** Provisional — SA-001 follow-up (`width` as a minimum) · Staging note · (v1.1: r6, G-11)
- **Setup:** H13 done.
- **Expected:** File name `OR-100000.pdf`; PDF "{title} No. OR-100000" and footer; homeowner row "Approved · OR-100000"; the approval toast; the "Receipt ready" notification; the button's accessible name "Download receipt OR-100000". The row still fits 375 px (J9).
- **Don't assert:** —

#### TC-13-H31: Anything that lists receipts in order sorts by number, not by text
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** Yes
**Role:** Treasurer (and any staff list or export that shows receipts in number order in this build). **Tags:** Provisional — SA-001 follow-up (`width` as a minimum) · Unit-layer candidate (`compareOrNo`) · Staging note: seed receipts · (v1.1: r6, G-11)
- **Setup:** Receipts OR-09999, OR-10001, OR-99999, OR-100000 (text order would put OR-100000 before OR-10001).
- **Expected:** Every list ordered by receipt number shows OR-09999, OR-10001, OR-99999, OR-100000; the data check over the run (H2) treats OR-99999 → OR-100000 as consecutive.
- **Don't assert:** which screens order by number (QE lists the ones the build has).

#### TC-13-H32: Only the treasurer can change the "not a BIR" switch
**Priority** P1 · **Type** Security (role) · **Layer** TBD · **Writes** Yes
**Role:** S-ADMIN, S-BOARD, U-CARLO; S-TREAS as the allowed role. **Tags:** Provisional — SA-001 follow-up (`config/receipt`) · (v1.1: r6, G-2; v1.2 rewritten: the write is a `saveReceiptSettings` call, REQ-013 r8)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** Each looks for the switch in Settings; each calls `saveReceiptSettings` with `printNotBirNotice: true`.
- **Expected:** Only S-TREAS sees it and saves it; the others see no switch, their calls are refused, and the stored value is unchanged.
- **Don't assert:** — (direct Firestore writes: H36)

#### TC-13-H35: The save function trims spaces around the title before saving
**Priority** P2 · **Type** Boundary · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS), direct call. **Tags:** (v1.2: REQ-013 r8 scenario "The server refuses a blank or too-long title", third step)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** Call `saveReceiptSettings` with `changes.title` " Acknowledgement Receipt ".
- **Expected:** Saved; `config/receipt.title` is "Acknowledgement Receipt" (no leading or trailing space). A 60-character title with spaces on both sides is also accepted (length counted after trimming).
- **Don't assert:** — (the form's own trim: H17)

#### TC-13-H36: Firestore refuses every client write to the receipt settings, the treasurer's included
**Priority** P1 · **Type** Security (rules) · **Layer** TBD · **Writes** Yes
**Role:** S-TREAS, S-TREAS-2, S-ADMIN, S-BOARD, S-GUARD, U-CARLO, from the browser SDK. **Tags:** (v1.2: REQ-013 r8 decision 9, "No client writes") · Provisional — SA-001 follow-up (`config/receipt`, SA-001 r7 follow-up 9)
- **Action:** Each tries to create, update (title "ZZ Hacked") and delete `config/receipt`.
- **Expected:** Every write refused; `config/receipt` unchanged.
- **Don't assert:** —

#### TC-13-H37: Saving the receipt card shows "Saved. New receipts will use these settings."
**Priority** P2 · **Type** Usability · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS, ZZ Liza Santos). **Tags:** (v1.2: REQ-013 r8 scenario "Saving the receipt settings is logged", copy of record)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** Change the title from "Official Receipt" to "Acknowledgement Receipt"; press "Save settings" on the receipt card.
- **Expected:** "Saved. New receipts will use these settings."; the field shows "Acknowledgement Receipt"; the treasurer stays on Settings. The promise holds: the next approval's receipt carries the new title (A17).
- **Don't assert:** how long the message stays.

#### ~~TC-13-H38: A title change is recorded in the activity log under "Settings"~~ — Retired in v1.2 (review fix PA-3)
**Priority** P1 · **Type** Integration · **Layer** n/a (retired) · **Writes** Yes
**Retired in v1.2** ("each scenario once", coordinator's fix plan): the sentence is **TC-06-A41**'s (REQ-006 owns entry sentences). The "written in the same transaction, no save without its entry" angle is TC-06-B1 and B2 (the shared helper), so nothing is left here. The expected text disagreed with TC-06 on "(Treasurer)": NG-9.

#### ~~TC-13-H39: Changing all four receipt settings writes four log sentences~~ — Retired in v1.2 (review fix PA-3)
**Priority** P1 · **Type** Integration · **Layer** n/a (retired) · **Writes** Yes
**Retired in v1.2:** the four sentences are **TC-06-A41, A42, A43** (one save, four entries). No angle left here.

#### ~~TC-13-H40: The activity log never shows the TIN or the address itself~~ — Retired in v1.2 (review fix PA-3)
**Priority** P1 · **Type** Security (privacy) · **Layer** n/a (retired) · **Writes** Yes
**Retired in v1.2:** the stored entry is **TC-06-H10** and the page is **TC-06-A43**. No angle left here.

#### TC-13-H41: The save function refuses a key outside the four receipt fields
**Priority** P1 · **Type** Security · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS), direct call. **Tags:** (v1.2: REQ-013 r8, MF-8 closed key list)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** Call `saveReceiptSettings` with `changes` holding `title` "Official Receipt" plus `hoaName` "ZZ Other HOA" (not one of `title`, `printNotBirNotice`, `hoaTin`, `hoaAddress`).
- **Expected:** Refused as a whole; nothing saved (the title is not saved either); no log entry.
- **Don't assert:** —

#### TC-13-H42: The save function refuses a switch value that isn't true or false
**Priority** P2 · **Type** Negative · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS), direct call. **Tags:** (v1.2: MF-8)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** Call with `printNotBirNotice` "yes", then with 1.
- **Expected:** Both refused; the stored switch unchanged.
- **Don't assert:** —

#### TC-13-H43: The save function refuses a TIN over 20 characters, or one with letters
**Priority** P2 · **Type** Negative · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS), direct call. **Tags:** (v1.2: MF-8: "at most 20 characters of digits and dashes", length before pattern)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** Call with `hoaTin` "000-000-000-000-00000" (21 characters), then "000-ABC-000".
- **Expected:** Both refused; the stored TIN unchanged.
- **Don't assert:** —

#### TC-13-H44: A TIN of exactly 20 digits and dashes is saved
**Priority** P3 · **Type** Boundary · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (v1.2: MF-8, upper edge)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** Save `hoaTin` "000-000-000-00000000" (20 characters).
- **Expected:** Saved unchanged; the next receipt's header shows "TIN 000-000-000-00000000".
- **Don't assert:** —

#### TC-13-H45: The save function refuses an address over 200 characters and accepts 200
**Priority** P2 · **Type** Boundary · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS), direct call. **Tags:** (v1.2: MF-8)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** Call with a 201-character `hoaAddress` (starting "ZZ Test Address"), then a 200-character one.
- **Expected:** 201 refused, nothing saved; 200 saved as sent (trimmed only).
- **Don't assert:** how the PDF wraps a long address.

#### TC-13-H46: An empty TIN clears it, and the next receipt prints no TIN
**Priority** P2 · **Type** Boundary (not set) · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS); homeowner reads. **Tags:** (v1.2: REQ-013 r8 scenario, MF-8: `""` clears)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Setup:** TIN "000-000-000-000" saved; receipt R1 issued with it.
- **Action:** Save `hoaTin` ""; approve another payment, R2.
- **Expected:** The stored TIN is cleared; R2's header has no TIN line; R1, downloaded again, still shows its TIN (snapshot).
- **Don't assert:** whether the field is stored as "" or removed.

#### TC-13-H47: Two first saves at the same moment: exactly one succeeds
**Priority** P1 · **Type** Concurrency · **Layer** TBD · **Writes** Yes
**Role:** S-TREAS (ZZ Liza Santos) and S-TREAS-2 (ZZ Mark Tan), two sessions. **Tags:** (v1.2: REQ-013 r8 scenario, MF-8: first save sends `seenUpdatedAt` null) · Staging note: RCPT-NONE; two sessions at once
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Setup:** RCPT-NONE; both open Settings.
- **Action:** Both press "Save settings" on the receipt card at the same moment, with different titles.
- **Expected:** Exactly one save succeeds and `config/receipt` holds its title; the other sees "Someone else changed these settings since you opened them. Reload to see the latest, then make your change again."; one set of log entries.
- **Don't assert:** which treasurer wins.

#### TC-13-H48: A save on a card opened before another treasurer's save is refused as stale
**Priority** P1 · **Type** Concurrency · **Layer** TBD · **Writes** Yes
**Role:** S-TREAS and S-TREAS-2. **Tags:** (v1.2: REQ-013 r8 scenario "Someone else saved the receipt settings first")
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Setup:** Both open Settings; S-TREAS-2 saves the title "Acknowledgement Receipt".
- **Action:** S-TREAS changes the title to "ZZ Receipt" and presses "Save settings".
- **Expected:** "Someone else changed these settings since you opened them. Reload to see the latest, then make your change again."; the stored title stays "Acknowledgement Receipt"; S-TREAS's typed "ZZ Receipt" is still in the field.
- **Don't assert:** —

#### TC-13-H49: Saving the receipt card doesn't make the dues card's save stale
**Priority** P1 · **Type** Integration · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (v1.2: REQ-013 r8 scenario, decision 9: separate `updatedAt`) · Cross-reference TC-07 (dues card)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Setup:** Settings open with both cards loaded.
- **Action:** Save the receipt title; then, without reloading, change the monthly dues and save the dues card.
- **Expected:** Both saves succeed; no stale message on either; `config/payment` and `config/receipt` each hold the new value. Repeat in the other order: both succeed.
- **Don't assert:** the dues card's own copy (TC-07).

#### TC-13-H50: Pressing "Save settings" twice quickly saves once
**Priority** P1 · **Type** Concurrency · **Layer** TBD · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (v1.2: REQ-013 r8 scenario "Pressing Save twice saves once")
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** Change the title; double-press "Save settings".
- **Expected:** The button reads "Saving…" and is disabled until the save finishes; exactly one "changed the receipt title" log entry; no stale message.
- **Don't assert:** —

#### TC-13-H51: A save with nothing changed writes nothing
**Priority** P3 · **Type** Boundary · **Layer** TBD · **Writes** No
**Role:** Treasurer (S-TREAS), direct call. **Tags:** (v1.2: REQ-013 r8 Data changes, "a save with no changed field writes nothing")
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** Call `saveReceiptSettings` with `changes.title` equal to the stored title.
- **Expected:** No activity-log entry; `config/receipt.updatedAt` unchanged (so another open card is not made stale).
- **Don't assert:** the reply's shape.

#### TC-13-H52: Treasurer, admin office and board can read the receipt settings; guards and homeowners can't
**Priority** P1 · **Type** Security (rules) · **Layer** TBD · **Writes** No
**Role:** S-TREAS, S-ADMIN, S-BOARD (allowed); S-GUARD, U-CARLO, U-STRANGER, S-TREAS-2 after `setRole` removal with a stale `treasurer` token (refused, as F13). **Tags:** (v1.2: REQ-013 r8 read list, confirmed by Sol Arch MF-8; claim **and** `staff/{uid}` role) · Provisional — SA-001 follow-up (`config/receipt`)
- **Action:** Each reads `config/receipt` from the browser SDK.
- **Expected:** The first three are allowed; the rest refused.
- **Don't assert:** —

#### TC-13-H53: A failed save says nothing was changed and keeps what was typed
**Priority** P2 · **Type** Usability · **Layer** TBD · **Writes** No
**Role:** Treasurer (S-TREAS). **Tags:** (v1.2: REQ-013 r8 copy of record and UX notes) · Staging note: network cut before the call returns
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** Change the title and the TIN; cut the network; press "Save settings".
- **Expected:** "Couldn't save. Nothing was changed. Check your connection and try again."; both typed values are still in their fields; "Save settings" is enabled again; `config/receipt` unchanged.
- **Don't assert:** — (an unknown outcome after a lost reply is retried safely by H48's stale check)

#### TC-13-H54: A treasurer whose role was removed can't save receipt settings with a still-valid token
**Priority** P2 · **Type** Security (role) · **Layer** TBD · **Writes** Yes
**Role:** S-TREAS-2 after `setRole` removal, as F13 (old ID token still says `treasurer`; `staff/{uid}` gone). **Tags:** (v1.2: REQ-013 r8 "claim **and** `staff/{uid}`", L-004; Sol Arch MF-1)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** Call `saveReceiptSettings` with a new title.
- **Expected:** Refused; `config/receipt` and the activity log unchanged.
- **Don't assert:** —

#### TC-13-H55: A caller whose token says treasurer but whose staff record says board can't save the receipt settings
**Priority** P1 · **Type** Security (role) · **Layer** TBD · **Writes** Yes
**Role:** S-MIXED (claim `treasurer`, `staff/{uid}` role `board`). **Tags:** (v1.2 review fix SA-9 (b): each callable checks roles in its own code, so TC-02-B53 and I10 prove nothing for this one; REQ-013 r8 "claim **and** `staff/{uid}`", Sol Arch MF-1)
**Lane:** exclusive — writes `config/receipt`, which every approval reads; run alone or in its own emulator project (v1.2 review fix SA-10)
- **Action:** Call `saveReceiptSettings` with the title "ZZ Mixed Title".
- **Expected:** Refused; `config/receipt` and the activity log unchanged.
- **Don't assert:** the error text. The shared role helper's own matrix is TC-02's (SA-9 (a)).

## J. Navigation and usability (WCAG 2.2 AA, 375 px)

#### TC-13-J1: From Dues & Payments a homeowner opens the receipt and returns to the same place
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Action:** Open Dues & Payments, scroll to a payment, press "Receipt PDF", close the viewer or press Back.
- **Expected:** Back on Dues & Payments, the menu item "Dues & Payments" still highlighted, no sign-out, no lost state.
- **Don't assert:** scroll position to the pixel.

#### TC-13-J2: From Approvals the treasurer opens an approved payment's receipt and returns
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Payment detail → "Receipt PDF" → back to the same payment detail.
- **Don't assert:** —

#### TC-13-J3: The receipt button names the receipt for screen readers
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Accessible name "Download receipt OR-nnnnn"; the disabled state is announced as unavailable with "Preparing receipt…".
- **Don't assert:** —

#### TC-13-J4: The button is at least 44 px and "Preparing receipt…" keeps its width
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner, 375 px. **Tags:** —
- **Expected:** Target ≥ 44 × 44 px; switching from preparing to ready moves nothing else on the row (no layout shift).
- **Don't assert:** colours.

#### TC-13-J5: The PDF has real, selectable text in the reading order number → date → received from → amount → lines
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Assumption: `pdf-lib` may not write tagged PDF (Sol Arch, uncertain)
- **Expected:** Text extracts in that order; the PDF has a document title; no page is a single image.
- **Don't assert:** PDF tags (not promised).

#### TC-13-J6: Type is at least 9 pt and text contrast at least 4.5:1
**Priority** P3 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** No text run below 9 pt; all text colours against their background ≥ 4.5:1.
- **Don't assert:** —

#### TC-13-J7: The receipt prints on A4 and US Letter without clipping
**Priority** P3 · **Type** Responsive · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Printed (or print-previewed) on both paper sizes, every line, the footer and the signature block are inside the printable area.
- **Don't assert:** margins.

#### TC-13-J8: On a phone the PDF opens in the phone's viewer
**Priority** P3 · **Type** Responsive · **Layer** Manual · **Writes** No
**Role:** Homeowner on an Android and an iPhone. **Tags:** —
- **Expected:** The file opens in the built-in viewer or browser PDF view, readable without horizontal scrolling at fit-to-width.
- **Don't assert:** which app opens it.

#### TC-13-J9: The payment row with its receipt control fits 375 px
**Priority** P2 · **Type** Responsive · **Layer** UI · **Writes** No
**Role:** Homeowner, 375 px. **Tags:** DEF-001 (re-check once fixed)
- **Expected:** "Approved · OR-nnnnn" and the button fit in one card with no sideways scroll.
- **Don't assert:** wrap points.

#### TC-13-J10: Screens say "official receipt" or "receipt OR-nnnnn", never "e-receipt"
**Priority** P3 · **Type** UI/UX (consistency) · **Layer** Unit · **Writes** No
**Role:** Homeowner and treasurer. **Tags:** —
- **Expected:** No "e-receipt", "E-Receipt" or "OR PDF" in any receipt-related screen, toast or message.
- **Don't assert:** —

#### TC-13-J11: Refreshing while "Preparing receipt…" shows the current state
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** Refresh during D1; then after the file is ready.
- **Expected:** Preparing state after the first refresh, "Receipt PDF" after the second; never a missing row.
- **Don't assert:** —

#### TC-13-J12: An admin or board member can't reach a receipt by typing a payment address
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** S-ADMIN, S-BOARD. **Tags:** —
- **Action:** Open the treasurer's payment-detail address directly.
- **Expected:** The no-access page (REQ-002) "You don't have access to this page"; no receipt control.
- **Don't assert:** —

#### TC-13-J13: The failed-file message tells the homeowner what to do, in plain words
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** D3's message is text (not only an icon or colour), is announced to screen readers when it appears, and keeps the receipt number visible.
- **Don't assert:** —

#### TC-13-J14: The important-announcement pop-up doesn't block downloading a receipt afterwards
**Priority** P3 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Homeowner with an unread important announcement (REQ-017). **Tags:** —
- **Action:** Open the portal, press "Got it", go to Dues & Payments, press "Receipt PDF".
- **Expected:** The receipt opens; no leftover overlay intercepts the press.
- **Don't assert:** —

#### TC-13-J15: The "not a BIR" switch has a visible label and works by keyboard
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** Yes
**Role:** Treasurer, 375 px and desktop. **Tags:** (v1.1: r6, G-2)
- **Expected:** Label "Print "This is not a BIR official receipt or invoice." on new receipts" tied to the control; Tab reaches it, Space toggles it, its on/off state is announced; tap target ≥ 44 px.
- **Don't assert:** control style (switch or checkbox).

#### TC-13-J16: Title validation messages sit under the field and are announced
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r6, G-10)
- **Expected:** "Add a receipt title" and "Receipt title can be up to 60 characters" appear under the title field as text, are linked to it for screen readers, and focus stays in the field; the field is marked invalid while a message shows.
- **Don't assert:** colour.

#### TC-13-J17: Tapping "Receipt ready" opens Dues & Payments with that menu item highlighted
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** (v1.1: r6, G-1)
- **Action:** Open the bell; tap "Receipt OR-nnnnn is ready to download."
- **Expected:** Dues & Payments opens with "Dues & Payments" highlighted; the payment shows an enabled "Receipt PDF"; Back returns to the previous page.
- **Don't assert:** scrolling to the row (not promised).

#### TC-13-J18: The 95% banner fits a phone and doesn't hide the list's controls
**Priority** P3 · **Type** Responsive · **Layer** UI · **Writes** No
**Role:** Treasurer, 375 px. **Tags:** DEF-001 (re-check once fixed) · (v1.1: r6, G-4)
- **Expected:** The banner text wraps without sideways scroll; it sits above the list, not over it; Approve / open controls stay reachable; the message is text, not colour alone.
- **Don't assert:** banner height.

#### TC-13-J19: The void failure message is text, announced, and keeps the receipt number visible
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** (v1.1: r6, G-9)
- **Expected:** D13's message is real text (not an icon or colour only), is announced when it appears, and includes the receipt number.
- **Don't assert:** —

## K. Integration and the "Receipt ready" notification

#### TC-13-K1: Each member who may download the receipt is told when its file is ready
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO submitter, U-ANA linked before submission). **Tags:** (v1.1: r6, G-1; priority P2 → P1, acceptance)
- **Setup:** U-CARLO submits; S-TREAS approves; the file renders.
- **Expected:** Once `pdfStatus` is `ready`, U-CARLO's and U-ANA's bells each show "Receipt OR-nnnnn is ready to download.", with the same number as the row and the file.
- **Don't assert:** delivery delay.

#### TC-13-K2: The payment's mirrored status always matches the receipt's file status
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** none (data check after D-block). **Tags:** Provisional — SA-001 follow-up · Staging note: admin SDK
- **Expected:** For every receipt, `payments/{id}.receiptPdfStatus` equals `receipts/{orNo}.pdfStatus` until a void, then `voidPdfStatus`; `ready` only when that file (`issued.pdf`, or `void.pdf` after a void) exists. (v1.1: void half added, review fix 1, REQ-013 G-9)
- **Don't assert:** —

#### TC-13-K3: The statement PDF still prints "₱" after the shared PDF module lands
**Priority** P2 · **Type** Integration (regression) · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** REQ-009's "Download PDF" still shows ₱ and "This statement is not an official receipt."; header and footer as before.
- **Don't assert:** —

#### TC-13-K4: The dashboard's recent payments show the same receipt states as Dues & Payments
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** Cross-reference TC-15-C-block
- **Expected:** For the same three payments, preparing / ready / failed / none appear identically on both screens.
- **Don't assert:** —

*(v1.1) K5 to K12: the "Receipt ready" notification (r6, G-1; REQ-011 r5). One `notifications` document per member, id `rcpt_{orNo}_{uid}`.*

#### TC-13-K5: No "Receipt ready" while the file is still being prepared
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** Staging note: pause render · (v1.1: r6, G-1)
- **Setup:** Approved; render paused at `preparing`.
- **Expected:** U-CARLO's bell has REQ-012's "Payment approved: … Receipt OR-nnnnn is being prepared." and no "Receipt ready".
- **Don't assert:** the approval notification's text beyond its presence (TC-12, TC-11).

#### TC-13-K6: A failed file sends no "Receipt ready"
**Priority** P1 · **Type** Negative (copy honesty) · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO, U-ANA). **Tags:** Provisional — SA-001 follow-up · Staging note: force render failure · (v1.1: r6, G-1)
- **Setup:** Render forced to fail past every retry, including five sweep tries (D5).
- **Expected:** No `rcpt_{orNo}_*` notification exists for any member; the bell shows none.
- **Don't assert:** —

#### TC-13-K7: When the hourly retry makes a failed file, "Receipt ready" is sent once
**Priority** P1 · **Type** Integration (acceptance) · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO, U-ANA). **Tags:** Provisional — SA-001 follow-up (sweep job) · Staging note · (v1.1: r6, G-1)
- **Setup:** D3 (failed), then remove the forced failure.
- **Action:** Run the sweep job; run it again.
- **Expected:** After the first run each eligible member has exactly one "Receipt OR-nnnnn is ready to download."; U-CARLO then reads his; the second run adds none and U-CARLO's stays read (not reset to unread).
- **Don't assert:** —

#### TC-13-K8: A retried trigger, a replayed event and the sweep together still make one notification per member
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** none (trigger, sweep job); homeowners read. **Tags:** Provisional — SA-001 follow-up (`rcpt_{orNo}_{uid}`) · Staging note: replay the create event, run the sweep while the trigger finishes · (v1.1: r6, G-1)
- **Setup:** One receipt for HH-A (two eligible members).
- **Action:** Replay the `receipts/{orNo}` create event and run the sweep job while the first render is completing.
- **Expected:** Exactly two notification documents, `rcpt_{orNo}_{U-CARLO uid}` and `rcpt_{orNo}_{U-ANA uid}`; each bell shows one entry and the unread badge rises by one, not two. U-ANA then reads hers; a further replay and sweep run leave it read.
- **Don't assert:** which run wrote them.
**Lane:** exclusive — asserts each test member's unread badge count.

#### TC-13-K9: A member linked after the payment was submitted gets no "Receipt ready"
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-BEN (linked to HH-A after U-CARLO submitted, before approval). **Tags:** Provisional — SA-001 follow-up (`rcpt_{orNo}_{uid}`) · cross-reference TC-12 (the "made before you joined" approval notice) · (v1.1: r6, G-1)
- **Setup:** U-CARLO submits; U-BEN is linked; S-TREAS approves; the file becomes ready.
- **Expected:** U-CARLO gets "Receipt ready"; U-BEN gets none (no `rcpt_{orNo}_{U-BEN uid}` document), only REQ-011's "A payment of ₱1,800.00 made before you joined was approved. Your balance is updated."
- **Don't assert:** the wording of the "made before you joined" notice (TC-12).

#### TC-13-K10: A member removed before the file is ready gets no "Receipt ready"
**Priority** P2 · **Type** Security (stale reference) · **Layer** API · **Writes** Yes
**Role:** U-ANA, removed by S-ADMIN. **Tags:** Provisional — SA-001 follow-up (`rcpt_{orNo}_{uid}`) · Staging note: pause render · (v1.1: r6, G-1, G-8)
- **Setup:** Approved; render paused; S-ADMIN removes U-ANA from HH-A.
- **Action:** Let the render finish.
- **Expected:** U-CARLO gets "Receipt ready"; there is no `rcpt_{orNo}_{U-ANA uid}` document (she may no longer download it).
- **Don't assert:** —

#### TC-13-K11: "Receipt ready" never goes to another household or to staff without a household
**Priority** P2 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** U-MARIA (HH-M), S-TREAS (no household), S-ADMIN, S-GUARD; S-TREAS-HO as a member of HH-T. **Tags:** Provisional — SA-001 follow-up (`rcpt_{orNo}_{uid}`) · (v1.1: r6, G-1)
- **Setup:** A receipt for HH-A becomes ready; separately one for HH-T.
- **Expected:** None of U-MARIA, S-TREAS, S-ADMIN, S-GUARD gets the HH-A notification; S-TREAS-HO gets the HH-T one (as a member) and not the HH-A one. The notification text carries the receipt number only, no name, lot or amount.
- **Don't assert:** —

#### TC-13-K12: The void file becoming ready sends no "Receipt ready"
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** Provisional — SA-001 follow-up · cross-reference TC-14 (void notification) · (v1.1: r6, G-1)
- **Setup:** K1 done (one "Receipt ready" exists); S-TREAS voids the receipt; the void file renders.
- **Expected:** Still exactly one `rcpt_{orNo}_{U-CARLO uid}` document, unchanged (not re-sent, not marked unread again); no second "Receipt ready". The void notice itself is TC-14's.
- **Don't assert:** the void notification's text.

## X. Exploratory charters

#### TC-13-X1: 20 minutes trying to get a receipt you shouldn't have
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** No
**Role:** U-MARIA and U-BEN with devtools. **Tags:** —
- **Charter:** Replay `getReceiptUrl` calls with other numbers, share links between sessions, open links after sign-out, after removal, after the 15 minutes, in another browser; look for any path that returns a file or a name. Time-box 20 min.

#### TC-13-X2: 15 minutes with the receipt on real phones and printers
**Priority** P3 · **Type** Exploratory · **Layer** Manual · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Charter:** Open, share, save and print receipts from 2 Android and 1 iPhone, inside Messenger/Gmail in-app browsers; note anything unreadable, clipped or missing (₱, ñ, long names, long payee). Time-box 15 min.

#### TC-13-X3: 20 minutes trying to make the receipt counter skip, repeat or pass its range end
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** S-TREAS and S-TREAS-2 in two browsers, plus the developer script. **Tags:** Staging note: two sessions, developer script · (v1.1)
- **Charter:** With the series set near its edges (one number before `rangeEnd`, at 95% with a booklet `rangeStart`, at OR-99999), approve, reject, double-press, drop the connection mid-approval and approve from both browsers at once; after each burst, list `receipts` by number and check for a gap, a repeat, a number past `rangeEnd` or a pending payment that lost its place. Time-box 20 min.

---

## Cases that hinge on open decisions or open architecture

| Open item | Who decides | Cases |
|---|---|---|
| **D5** (decision 2): may the portal issue this document, what title, BIR range | HOA board with its accountant, in writing | Go-live of every receipt case. No build-time case is blocked; A19 tests the switch, D5 decides only its production value |
| Data Protection Officer to confirm decision 5 | HOA board | G-block runs as approved; a DPO change reopens it |
| Series prefix, first number and any registered range from the treasurer | Treasurer, in writing | H-block uses fixtures; production values are not a test input |
| **S3 follow-ups not yet in SA-001**, and SA-001 r3 lines that conflict with REQ-013 (§4.2 Storage path `receipts/{orNo}.pdf` "owning household, admin"; Flow 1 render path) | Sol Arch (list below, "SA-001 follow-ups from Sol Arch's review") | Every case tagged Provisional — SA-001 follow-up; E7 and E8 in particular assert the opposite of SA-001 §4.2's read column |
| NG-3 to NG-5 (below; NG-1 withdrawn; **NG-2 closed in v1.2** by Q25, REQ-013 r8 decision 9) | BA (REQ-013 owner; NG-4 with REQ-012) | B20, H5, H20, H24 (one named part each) |
| **(v1.2)** Go-live checklist: the treasurer saves the receipt title (D5's answer); no built-in default (ruling (e)) | Treasurer | Process only; the refusal while it is missing is TC-12-C29 |
| **(v1.2)** SA-001 r7 follow-up 9: `config/receipt`, its fields and readers, `saveReceiptSettings` | Sol Arch | H32, H36, H52 (Provisional) |

### SA-001 follow-ups from Sol Arch's review (architecture changes, not plan changes)

1. §4.2 Storage path and read rule for receipts: `receipts/{orNo}/issued.pdf` and `void.pdf`, written by functions only, no client read.
2. Flow 1: `pdfStatus` and the sweep job.
3. Missing fields: `getReceiptUrl` `variant`; `receiptPdfStatus` and `voidPdfStatus`; the try count; the snapshot fields; `rangeStart` and `rangeEnd`; `width` as a minimum; the 95% formula; `staffStatus/receiptSeries`; `printNotBirNotice`; `rcpt_{orNo}_{uid}`; `ifGenerationMatch: 0` on the upload.
4. `shared/domain/receiptSeries` and an injectable clock.
5. Proposed LEARNINGS L-008: a functions-only counter still needs a named, staff-readable status document when the UI shows its state.

When SA-001 takes these, QA drops the matching Provisional tags.

## Re-alignment (2026-12-13)

**v1.2, R1 re-alignment.** Sources: [R1-BLOCKED-CASES-PROPOSALS](../requirements/R1-BLOCKED-CASES-PROPOSALS.md) Q25 (owner: "Accept all (Recommended)", with Sol Arch's change: `config/receipt`) and "Cases with one part held (S3)"; [R1-REQ-REVISIONS-SOL-ARCH-REVIEW](../requirements/R1-REQ-REVISIONS-SOL-ARCH-REVIEW.md) MF-7, MF-8, ruling (e); REQ-013 **r8** (decision 9, nine `@r8-new` scenarios, copy of record); REQ-012 r9 (approval backstop, notice: TC-12's); REQ-006 r6 (allow-list); REQ-007 r6 (`config/settings` closed key list). Layers on triaged cases are kept; new and rewritten cases read **Layer TBD** for QE.

| Case | What happened | Why |
|---|---|---|
| H18 | **Unblocked and rewritten** (Layer TBD; P2 → P1): `saveReceiptSettings` refuses "", "   " and 61 characters sent directly | Q25, decision 9; NG-2 closed |
| H9 | **Rewritten** (Layer TBD): the settings half is now a `saveReceiptSettings` call with a `prefix` key | Settings moved to `config/receipt` |
| H11 | **Rewritten** (Layer TBD): admin office **and board** refused by the callable; no editable card | r8 scenario "Only the treasurer can change the receipt settings" |
| H32 | **Rewritten** (Layer TBD): the switch write is a callable call | r8 |
| A20 | **Updated** (Layer kept): `config/receipt` in place of `config/settings`; field name now known | r8 |
| H10 | **Updated** (tag only, Layer kept): "save" is the receipt card's "Save settings" | r8 UX notes |
| H35 to H54 | **New** (20, Layer TBD): server trim (H35); client writes refused (H36); saved copy (H37); log entries (H38, H39) and no TIN or address in the log (H40); closed key list (H41); switch type (H42); TIN length and pattern (H43, H44); address length (H45); empty TIN clears (H46); two first saves (H47); stale save (H48); cards independent (H49); double press (H50); no-change save (H51); read list (H52); save-failed copy (H53); removed treasurer (H54) | r8 `@r8-new` scenarios and Data changes (MF-7, MF-8) |

**Counts after the review fixes: 201 live, 87 P1, 0 Blocked, 5 retired (D14, E11, H38, H39, H40); 18 live new (8 P1) plus H55 (P1) = 21 new ids.** Re-alignment counts before the review, for the record: Before (v1.1): 183 live, 78 P1, 1 Blocked (H18), 2 retired (D14, E11). After (v1.2): **203 live, 89 P1, 0 Blocked, 2 retired**; 20 new (10 P1: H36, H38, H39, H40, H41, H47, H48, H49, H50, H52), and H18 raised to P1; 4 rewritten (H9, H11, H18, H32); 1 unblocked (H18). No working-default case (Q14, Q21, Q24 don't touch receipts).

**Cases with one part held (S3), unchanged:** B20 (NG-3), H5 and H20 (NG-4), H24 (NG-5). No Q answered them.

**Owned elsewhere, not added here:** the blank-title approval refusal and its copy (TC-12-C29 to C31), the Approvals-page notice (TC-12-A12, A13), TC-07's `config/settings` closed key list. **For QE:** the triage notes below still name `config/settings` for `api/receipt-snapshot.spec.js` and `ui/receipt-settings.spec.js`; read it as `config/receipt` written through `saveReceiptSettings` (QE's section, not edited here).

**Register, plan:** register rows 4, 5, 6 now point at `config/receipt` and `saveReceiptSettings`; rows 18 (`updatedAt`, stale check) and 19 (`settings.changed` entries) added. Fixtures gain the seeded title and RCPT-NONE. Smoke item 3 names the receipt card's own "Save settings". Acceptance gains nine r8 scenarios.

### Review fixes (2026-12-13)

Sources: QA-R1-REALIGN-PEER-REVIEW-A (PA-n), SA-R1-REALIGN-REVIEW (SA-n and answers), and the coordinator's fix plan.

| Finding | What I did |
|---|---|
| PA-3 | **H38, H39, H40 retired** to TC-06-A41, A42, A43 and H10 (the fix plan names TC-06 the keeper); register row 19 and Acceptance point there; new BA gap **NG-9** (REQ-013 r8 leaves "(Treasurer)" out of the sentence, REQ-006 has "Name (Role)") |
| PA-10 | H11: the board gets the no-access page on Settings (TC-02-E6); NG-7 narrowed to the admin office |
| PA-17 | Fixture names aligned with TC-12: S-ADMIN "ZZ Paolo Aquino", S-TREAS-2 "ZZ Mark Tan" |
| SA-9 | H11 gains the guard and a homeowner; new **H55** (mismatched pair: claim `treasurer`, `staff` role `board`); new fixture S-MIXED. Part (a), the shared role helper's matrix, is TC-02's |
| SA-10 | `Lane: exclusive — config/receipt` added to every case that calls `saveReceiptSettings` |
| SA-10, SA-21 (spec rows) | **Not applied:** the spec table naming `config/settings` is in the QE triage section, which QE owns |
| Answer 10 | "Sol Arch answers" added under NG-6 and NG-8 |
| SA-16 | **Not applied:** QA leaves Layer TBD (QE assigns). Sol Arch's suggestions for QE: rules for H36, H52; API for H18, H41 to H47 (and H55) |

## v1.1 change log (for QE)

Source moved from REQ-013 **r5** to **r7** (r6: answers to TC-13 G-1 to G-11 and TC-14 G-6, G-7; r7: decision 8 approved as (a), review-screen scenario). v1 was approved by the owner but **not yet QE-triaged**, so every case, new or changed, carried a Layer still to be set by QE (set at QE triage, 2026-12-07). The draft was then revised for the two v1.1 reviews (2026-12-07, see Reviews); those revisions are folded into the lists below and marked "review".

**Retired (2), ids kept, never reused.** Both were new in the v1.1 draft; no v1 case is retired.
- **D14** "The void failure message differs from the issued-file failure message": folded into D13 (review, each scenario once).
- **E11** "A download address copied before the person's removal stops working within 15 minutes": folded into E1 as a second run (review, each scenario once).

**Changed v1 cases (34):**
- From r6/r7 (gap tag removed or tag corrected), 18: **A19** (G-2 switch; Blocked — D5 dropped) · **B4** (G-3 hyphenation) · **B6** (G-3; P3 → P2) · **C5** (G-5; P2 → P1; review: second payment and owner rename added) · **E7, E8, E9** (Provisional tag for the SA-001 §4.2 conflict) · **G2** (G-6) · **G7** (decision 8 (a)) · **G9** (G-8; title changed; P2 → P1) · **G10** (G-6) · **G11** (G-8) · **H5** (G-4; review: whole-number formula) · **H6** (G-4; P2 → P1) · **H7** (no banner; review: Provisional tag) · **H10** (G-10) · **H13** (G-11; P3 → P1; review: Provisional tag) · **K1** (G-1; P2 → P1).
- From the reviews, 16: **A1, A2, A9** (injected clock; A2, A9 two time zones) · **B1** (garbled example replaced; ₱100,000.00 cap) · **B2** (now the rule only, Writes No; the printed copy is B19) · **B5** (expected strings) · **C3** (fresh render hashes the same; no rewrite, consistent with C4) · **D6** (injected sweep clock, void files timed from the void, two time zones) · **E1** (E11 folded in; real-time exception) · **E2** (real-time exception) · **F12** (Provisional tag) · **G4, G5, G6** (fixed instants at Manila midnight, two time zones) · **H2** (gap between ranges exempt) · **K2** (mirror follows `voidPdfStatus` after a void).

**New (68 ids, 66 live), Layer left to QE (set at QE triage):**
- **A20, A21**: switch unset vs `false`; turning it off again (G-2). **A22** (review, P1): approval at 00:30 Manila / 16:30 UTC the day before is dated with the Manila date.
- **B14–B20**: singular/plural near one, under one peso, hyphenation, no inner "and", title case; **B19** (P1) the one end-to-end print check (narrowed in review); B20 opening-balance line (NG-3).
- **C8–C13**: snapshot data check (P1); "Received from on the receipt" (P1), after a sale while pending (P1), stale name caught by "Other", same text as the PDF, no edit control. **C14** (review, P1): crash after upload, before `ready`. **C15** (review): snapshot hash unchanged after a void and sweeps.
- **D10–D19**: void row "Preparing receipt…" (P1), refusal while preparing (P1), void ready, void failure copy (P1), ~~D14~~ (retired), treasurer's two buttons, sweep on void files, void before first render (now asserts no "Receipt ready"), pre-link void row; **D19** (review, P1): `variant: 'issued'` once the void file is ready.
- **~~E11~~** (retired, folded into E1).
- **G13–G16**: removed person with the button open (P1); pre-link rows hide reason and reference; submitter's own pre-link payment.
- **H14–H34**: title spaces-only, 60, 61, trimmed, server enforcement (NG-2); 95% repeats, banner for every treasurer (P1), banner cleared by a new range, booklet range (P1; review: third approval OR-02901), fractional threshold, last number (`exhausted`), non-treasurers can't read `staffStatus/receiptSeries`; concurrency at the last number (P1), across 95%, at OR-99999 (P1); new range after run-out; OR-100000 whole; sort by number; switch treasurer-only (P1). **H33** (review): one-character title. **H34** (review): the status document changes only when its value changes, reset by the script.
- **J15–J19**: switch label, title messages, "Receipt ready" navigation, banner at 375 px, void failure message.
- **K5–K12**: none while preparing; none for a failed file (P1); once after a sweep retry (P1; review: read stays read); once under retries and races (P1; review: read stays read); none for a member linked after submission (P1); none after removal; never to other households or staff; none for the void file (P1).
- **X3**: 20-minute charter on the counter's edges.

**Priority changes (6):** C5, G9, H6, H13, K1 → P1; B6 P3 → P2.

**Register and enumerations:** register rows 1, 2, 3, 4, 10, 12, 13 changed; rows 6, 8, 14, 15, 16, 17 added (v1 row 12 is now row 14, with its writer; row 16 now names `staffStatus/receiptSeries`). Status enumeration 1 updated; enumerations 2 and 3 added; enumeration 3 (review) closes the NG-1 row and adds the crash-recovery row and the impossible transitions.

**Fixtures:** HH-O / U-OLIVIA (opening balance); settings fixtures for C5; (review) the injected clock and the two runner time zones.

**Smoke:** item 3 extended to the new Settings switch; no new smoke screen.

**Cross-references (run once, report both):** D10/D11 ≡ TC-14-E6/E7; D15 ≡ TC-14-E3/E4; D18 ≡ TC-14-E10; C9 overlaps TC-12's review-detail case; K9's "made before you joined" notice is TC-12's to word. `COVERAGE-MAP.md` is QE's to update.

## Reviews (v1.1)

**Peer review: Pass with must-fix (independent QA, 2026-12-07).** **Sol Arch review: Pass with must-fix (2026-12-07)** ("approve with fixes"). Every item below is **applied** in this revision.

| # | Item | From | Applied in |
|---|---|---|---|
| M1 | K2's mirror follows `voidPdfStatus` after a void | Both | Applied: K2 |
| M2 | Injected clock, no real date; two runner time zones (Asia/Manila, UTC); D6 seeded against the sweep clock, void files timed from the void; signed-URL expiry as a stated real-time exception; failure-pattern row | Peer (owner standard), Sol Arch (D6) | Applied: Test fixtures "Clock", tag legend, A1, A2, A9, G4–G6, D6, E1, E2, failure-pattern table |
| M3 | New A22: approval at 00:30 Asia/Manila (16:30 UTC the day before) | Peer | Applied: A22; UTC-date pattern row points at it |
| M4 | B1 garbled example; B5 expected strings | Peer | Applied: B1 (cap verified in REQ-010 decision 5), B5 |
| M5 | New H33: one-character title | Peer | Applied: H33 |
| M6 | C3 contradicted C4 | Both | Applied: C3 |
| M7 | Homeowner `variant: 'issued'` once the void file is ready | Both | Applied: D19 |
| M8 | Crash after upload, before `ready` | Sol Arch | Applied: C14 |
| S1 | Each scenario once: B19 single print check; D14, E11 folded | Peer (owner standard) | Applied: B19, B2, acceptance map; D14 and E11 retired |
| S2 | Impossible transitions in status enumeration 3 | Peer | Applied |
| S3 | H22 third approval (OR-02901) | Peer | Applied |
| S4 | NG-1 answered by "who may download it" | Both | Applied: D17 asserts no notification; NG-1 withdrawn |
| S5 | Provisional tags on K9–K11, H7, H13, H29–H31, F12 (D14 retired) | Sol Arch | Applied |
| S6 | C5: second payment and owner rename before the sweep | Peer | Applied: C5 |
| S7 | Snapshot hash unchanged after a void and sweeps | Sol Arch | Applied: C15 |
| S8 | K7, K8: a read notification stays read | Peer | Applied |
| S9 | `staffStatus/receiptSeries {nearlyUsed, exhausted, updatedAt}`: treasurer read, functions write, written only on change, reset by the script; `exhausted` vs NG-5 | Sol Arch | Applied: register row 16, H20, H24, H25, new H34; NG-5 narrowed to the banner copy |
| S10 | Whole-number 95% check; a floating-point boundary case if one exists | Sol Arch | Applied: H5, H6, plan note. None exists (see Regression, "Plain functions"), so the rule is stated |
| S11 | Plain functions; unit-layer candidates | Sol Arch (owner standard) | Applied: plan note; tags on B1–B10, B12, B14–B18, H5, H6, H13, H22–H24, H31. Not marked: B19 (the end-to-end print check, S1), B11 (three screens), B13 (data check over the run). Layers were left to QE (set at QE triage) |
| N1 | H2 exempts the gap between ranges | Peer | Applied: H2 |

## Coverage summary

| Block | Scope | Cases (live) | P1 | New in v1.1 (live) | Changed v1 cases | Retired | NG-tagged |
|---|---|---|---|---|---|---|---|
| A | Receipt content, "not a BIR" switch, dates | 22 | 9 | 3 | 4 | 0 | 0 |
| B | Amount in words, allocation | 20 | 6 | 7 | 5 | 0 | 1 |
| C | The same receipt every time, received-from on the review, recovery | 15 | 8 | 8 | 2 | 0 | 0 |
| D | File states, void file states | 18 | 9 | 9 | 1 | 1 | 0 |
| E | Download link | 10 | 5 | 0 | 5 | 1 | 0 |
| F | Access and roles | 14 | 12 | 0 | 1 | 0 | 0 |
| G | Privacy after a sale, removal | 16 | 8 | 4 | 8 | 0 | 0 |
| H | Receipt number series, 95% warning, title | 34 | 15 | 21 | 6 | 0 | 4 |
| J | Navigation, usability | 19 | 0 | 5 | 0 | 0 | 0 |
| K | Integration, "Receipt ready" | 12 | 6 | 8 | 2 | 0 | 0 |
| X | Exploratory | 3 | 0 | 1 | 0 | 0 | 0 |
| **Total** | | **183** | **78** | **66** | **34** | **2** | **5** |
| **v1.2** (R1 re-alignment) | H +20 new; H9, H11, H18, H32 rewritten | **203** | **89** | 20 new | 4 rewritten, A20 and H10 updated | 2 | **4** (NG-2 closed) |
| **v1.2 review fixes** | H −3 retired (H38 to H40), +1 new (H55); H11 extended | **201** | **87** | 18 live new + H55 | as above, H11 again | **5** | **4** |

v1 had 117 cases (52 P1). v1.1: 117 + 66 new live cases = **183 live cases** (185 ids; D14 and E11 retired), **78 P1** (52 from v1, 5 raised to P1, 21 new). NG-tagged: B20, H5, H18, H20, H24. Every Gherkin scenario in REQ-013 r7 maps to at least one case. Every mandatory type is covered (Scenario list by mandatory type).

## Requirement gaps for the BA

### G-1 to G-11 (raised in v1): all answered by REQ-013 r6 and r7

| # | Gap (v1) | Answer (REQ-013) | Cases updated |
|---|---|---|---|
| G-1 | "Receipt ready" unspecified | Sent once, id `rcpt_{orNo}_{uid}`, when `issued.pdf` first becomes ready (incl. after a sweep retry), to members who may download it; never for a failed or void file (r6) | K1, new K5–K12, J17, D17 |
| G-2 | Nothing switches the "not a BIR" line on | `printNotBirNotice`, default off, snapshotted, new receipts only (r6) | A19, new A20, A21, H32, J15 |
| G-3 | Singular, under ₱1, hyphenation | "One Peso", "Zero Pesos and cc/100", hyphenated 21–99, no "and" between hundreds and tens (r6) | B4, B6, new B14–B19 |
| G-4 | Where and how the 95% warning shows; ranges not starting at 1 | Toast line on every approval at or above 95%, Approvals banner for every treasurer until a new range; formula with `rangeStart` (r6) | H5, H6, new H19–H27, H34 |
| G-5 | HOA name, payee, approver not snapshotted | They are (r6) | C5, new C8, C15 |
| G-6 | Label and receipt number on pre-link rows | "Made before you joined"; no receipt number, reason or reference (r6) | G2, G10, new G14, G15, D18 |
| G-7 | Previous owner's name on a new owner's receipt | Decision 8, approved (a): process rule plus "Received from on the receipt" on the review (r7) | G7, new C9–C13 |
| G-8 | Submitter exception vs TC-04-L5 | TC-04-L5 wins: current membership required even for the submitter (r6) | G9, G11, new G13, E1 (second run), K10 |
| G-9 | Void file preparing or failed; fallback | "Void" + "Preparing receipt…"; void failure copy; refuse, never `issued.pdf` (r6) | Status enumeration 1, new D10–D19 |
| G-10 | Title validation | "Add a receipt title" (also spaces only); max 60, "Receipt title can be up to 60 characters" (r6) | H10, new H14–H17, H33, J16 |
| G-11 | `next` outgrows `width` | `width` is a minimum: OR-100000; sort by number (r6) | H13, new H29–H31 |

### New gaps found in REQ-013 r7 (v1.1)

Cases citing these assert only what holds under every reading.

| # | Gap | Where it bites |
|---|---|---|
| NG-1 | ~~"Receipt ready" when `issued.pdf` first becomes ready after a void~~ **Withdrawn after review (2026-12-07).** REQ-013 sends the notification only "to each linked member who may download it", and after a void no homeowner may download the issued file, so none is sent. D17 asserts that | — |
| NG-2 | ~~**Who enforces the title's 1–60 rule.**~~ **Closed in v1.2** by R1-BLOCKED Q25 and REQ-013 r8 decision 9: the server (`saveReceiptSettings`, treasurer only, in a new `config/receipt`), with approval refusing a blank title as a backstop (REQ-012 r9) | H18 (rewritten), H35 to H54 |
| NG-3 | **Receipt line for an opening balance.** REQ-013's Lines copy has only "Association dues · {Period}" and "Advance payment (credit)". A payment applied to an opening balance (REQ-008/REQ-009 "Balance before {first period}", or an opening credit "Credit before {first period}") has no receipt wording; TC-12-C19 defers the label to TC-13 | B20; TC-12-C19 |
| NG-4 | **REQ-012 doesn't carry the 95% toast line or the Approvals banner.** REQ-012's copy of record has the approve toast as "Approved. Receipt {OR no.} issued to {lot}." and no Approvals banner; the warning lives only in REQ-013's Series copy. How is the line joined to the toast (second line? same live region?), and where does the banner sit relative to REQ-012's empty and loading states? TC-12 asserts the toast text and could fail on the extra line | H5, H20; TC-12 toast cases |
| NG-5 | **Banner copy once numbers have run out** (narrowed after review). Sol Arch's `staffStatus/receiptSeries.exhausted` gives the screen what it needs to tell "nearly used" from "run out"; the open question is only the **copy**: the banner still reads "95% of receipt numbers in this range are used…" when 100% are used and approvals are refused. Should it show the run-out text while `exhausted` is true? | H24 |

### New gaps found in REQ-013 r8 (v1.2)

| # | Gap | Where it bites |
|---|---|---|
| NG-6 | **The 1–60 count: characters or code points?** REQ-013 r8 checks "1–60 characters, length before any pattern", but doesn't say how an emoji or "ñ" typed as two code points counts. REQ-046 r3 settled this for notes ("code points, so an emoji counts 1"). The form and `saveReceiptSettings` must count the same way, or a 60-character title passes one and fails the other. **Sol Arch answers (v1.2 review, answer 10):** "count code points (`[...s].length`), as REQ-046 does for notes. Use one `validateReceiptSettings()` in `shared/domain`, shared by the form and the callable." Open for the BA until REQ-013 says so | H15, H35 |
| NG-7 | **What an admin office user sees on the receipt card** (v1.2 review fix PA-10: narrowed; the board gets the no-access page on Settings, TC-02-E6). Decision 9 says the admin office has "no way to change the receipt settings", and the read list lets it read `config/receipt`. Is the card hidden, or shown read-only? | H11 (asserts only "no way to change") |
| NG-8 | **Title rules the server doesn't state.** Does `saveReceiptSettings` refuse line breaks or control characters in the title (it prints on an official receipt, and REQ-013 says "plain text" for the address only)? **Sol Arch answers (v1.2 review, answer 10):** "refuse control and format characters (Unicode `Cc` and `Cf`: line breaks, tabs, U+2028/2029, and the bidirectional overrides such as U+202E) in the title and the address. A bidi override can make an official receipt read differently from what is stored. Use one character-class test with no quantifier nesting (S8786), after the length check." Open for the BA until REQ-013 says so | H18, H35 |
| NG-9 | **The receipt-settings log sentence leaves out the role** (v1.2 review fix PA-3). REQ-013 r8's scenarios read "Liza Santos changed the receipt title from …", but REQ-006, the copy of record for entry sentences, defines `{actor}` as "Name (Role)", and TC-06-A41 expects "… (Treasurer) changed the receipt title …". One of the two REQs must change; this plan follows REQ-006 (the keeper, TC-06, asserts it) | TC-06-A41 to A43 (H38 to H40 retired to them) |

## QE triage

*QE-owned. Triaged 2026-12-07 against TC-13 v1.1, which the owner approved on 2026-12-07 ("Approve all six"), with REQ-013 r7 and SA-001 r3 Final. v1 was never triaged, so this triage covers every live case. QA owns everything above this line. QE changed only these things:*

- *the **Layer** field of the 183 live cases;*
- *the Layer field of the retired D14 and E11, now `n/a (retired)`;*
- *four prose lines that quoted the placeholder layer (the tag legend, the change log twice, Reviews row S11), so a search for it finds nothing (finding 1).*

*No tag, expected result or priority changed.*

### Shape

| Layer | Cases | P1 | Of the 179 automated | New in v1.1 | Blocked | NG part held | Provisional | Notes |
|---|---|---|---|---|---|---|---|---|
| Unit | 69 | 22 | 39% | 22 | 0 | 3 (B20, H5, H24) | 15 | `shared/domain/`, `shared/pdf/`, `functions/src/payments/`, `functions/src/receipts/`, `web/src/features/` (Dev) |
| API | 75 | 46 | 42% | 27 | 1 (H18) | 0 | 40 | 72 on the emulator, 3 on staging (E1–E3, real time); 1 `exclusive` lane (K8) |
| UI | 34 | 9 | 19% | 15 | 0 | 1 (H20) | 8 | 3 in the `mobile` project (J4, J9, J18) |
| Journey | 1 | 1 | <1% | 1 | 0 | 0 | 0 | B19: pay → approve → download → amount in words |
| Manual | 4 | 0 | — | 1 | 0 | 0 | 0 | J8 real phones; X1–X3 charters |
| **Total** | **183** | **78** | | **66** | **1** | **4** | **63** | 178 automated cases runnable once the app exists |

**The shape is heavier at API than the 70/20/10 aim** (Unit 39%, API 42%, UI 19%), for two reasons:

- **The feature is mostly functions and rules.** It is made of a trigger, a sweep job, a callable that decides who gets a signed link, Storage rules and a counter in a transaction. Every access, recovery and concurrency case needs the server.
- **The J-block is browser-only by nature.** 14 of the 34 UI cases are focus, announcements, navigation and 375 px.

UI is still below the API and Unit layers, and no UI case re-checks a value a lower layer proves. QE raises the shape with Sol Arch below; no case should move down without a design change.

### Status rules applied

- **Nothing is Automated.** The real app doesn't exist. Every case is **Planned**, **Blocked**, or Planned with an NG part held.
- **Blocked (1): H18.** Its whole expected result depends on **NG-2**, which asks who enforces the title's 1–60 rule. Its fallback ("`decidePayment` never snapshots a blank title") is a different test, depending on the answer. No P1 is blocked. **D5 blocks no case:** the accountant's answer decides go-live and the switch's production value only (A19 tests the switch).
- **NG-n part held (4):** these cases are automated now, without the part their NG names.
  - B20: the opening-balance line's label (NG-3); the amount and allocation are asserted.
  - H5: how the warning line joins REQ-012's toast (NG-4); the rule and the line's text are asserted.
  - H20: where the banner sits relative to REQ-012's empty and loading states (NG-4); its text and persistence are asserted.
  - H24: the banner copy once `exhausted` is true (NG-5).
- ***provisional* (63):** every case tagged *Provisional — SA-001 follow-up* keeps its tag. SA-001 r3 still carries none of these: REQ-013's Sol Arch follow-ups (`getReceiptUrl` and `variant`, `issued.pdf` / `void.pdf`, `pdfStatus` / `voidPdfStatus` / `receiptPdfStatus`, the sweep job, `rangeStart` / `rangeEnd`, `width` as a minimum, `staffStatus/receiptSeries`, `printNotBirNotice`, the snapshot fields, `rcpt_{orNo}_{uid}`, `ifGenerationMatch: 0`, the injectable clock). §4.2's Storage read column still contradicts E7 and E8.
- **Two time zones.** A2, A9, A22, D6, G4, G5 and G6 are Unit cases. Each runs twice, under `TZ=Asia/Manila` and `TZ=UTC`, with a fixed instant passed in. None reads today's date.
- **Emulator clock.** C5, C14, D4 and D5 move the test-only injectable server clock. The sweep runs on demand, not by waiting for the hourly schedule.
- **Real time.** Only E1, E2 and E3 wait real minutes, on staging (the plan's stated exception).
- **"No control, and the server refuses" cases are API** (C13, F6, F7, F8, H11, H25, H32), because the refusal is the security promise. The control's absence is one assertion in the UI spec of that screen, recorded there under the same id, not a second scenario:
  - C13 in `receipt-review-name.spec.js`;
  - F6 and F7 in J12's test;
  - H11 and H32 in `receipt-settings.spec.js`;
  - H25 in `receipt-series-warning.spec.js`.

  F8's "no payments screen" is TC-02's role-menu test.
- **On-screen copy for API cases rides on one UI case each:**
  - "You don't have access to this receipt." (F1, F13, G3, G9, G11) is shown by G13;
  - D3's failed-file message by J13;
  - D13's void failure message by J19.

### Where the cases went, and why

- **Unit (69).** Rules and renderings with no server in the way.
  - **QA's 23 unit-layer candidates: all accepted, each weighed on its own.**
    - B1–B7 and B14–B18 test `money.toWords`. B7 counts only alongside the fixed strings (finding 6).
    - B8, B9, B10 and B12 test `ledger.js` allocation, plus the balance-line copy.
    - H5, H6, H22, H23 and H24 test the whole-number 95% rule in `takeNumber`. H5 also covers the warning line's text in the toast copy module. Its on-screen toast is H19's, and H24's `staffStatus` write is H34's (API).
    - H13 tests `formatOrNo`, where `width` is a minimum, with `next` ending at 100001.
    - H31 tests `compareOrNo`.
  - **Added beyond QA's list, each a plain function by SA-001 §9 or the owner's standard:**
    - **the receipt PDF's content** (A2–A15) and its **layout** (J5, J6, J7): render the `shared/pdf/` receipt template in Node from a snapshot fixture, extract the text and measure the boxes;
    - **C3**: a fresh render from the snapshot hashes the same, with the injected clock moved between the two renders. This proves no "now" is read. Its "retried trigger doesn't rewrite" half is C4's API test (finding 4);
    - **A20 and A22**: the snapshot builder with "now" passed in. Unset vs `false` defaults to off, and 00:30 Manila gives the Manila date. The handler's wiring is proven by running C8's API approval at A22's instant (2026-11-29 00:30 Asia/Manila);
    - **B20**: opening balance first, NG-3 part held;
    - **G4, G5 and G6**: the receipt-access rule. Submission time, not the typed date. `linkedAt` equal to `submittedAt` is allowed (it kills a `<` for `<=` mutant). One second earlier is refused;
    - **H1, H4, H7 and H12**: padding, the last number, no `rangeEnd`, and a booklet start;
    - **H14–H17 and H33**: title validation, plus the 60- and 1-character titles laid out in the template;
    - **D1, D7, D8, D10, D18, G2 and G14–G16**: the payment-row view model, which is status enumeration 1 as a function. It shows no number, reason or reference before the viewer joined, and the submitter exception applies;
    - **D9**: the treasurer-detail model;
    - **D6**: the sweep's pick list. 14 vs 16 minutes; void files are timed from the void;
    - **J10**: a copy scan for "e-receipt";
    - **K3**: the statement template still prints ₱ through the shared `shared/pdf/` module.
  - **Not moved down:**
    - B11 crosses three screens (UI);
    - B13 is a data sweep over the run's receipts that catches handler errors as well as ledger errors (API);
    - B19 is the Journey.
- **API (75).** What the functions and rules decide:
  - **the snapshot through the file:** each setting printed only on receipts issued after it changed (A16–A19, A21); the same content after a rename and rate change (C1, C7); a late render (C5); the sale while pending (C6); the record's fields (C8); the stale name caught by "Other" (C11, done entirely with callables); the snapshot hash after a void and sweeps (C15);
  - **files:** byte-identical downloads (C2), never overwritten (C4), crash recovery (C14), forced failure leaves the approval and record intact (D3), the sweep and its five tries with an `orNo`-only log (D4, D5, D16);
  - **void files:** refusal while preparing or failed (D11, D13); void before the first render, with no "Receipt ready" (D17); `variant: 'issued'` once the void file is ready (D19);
  - **who `getReceiptUrl` serves:** status enumeration 2 row by row (F1, F2, F4, F6–F10, F13, F14, G1, G3, G7–G9, G11, G12), plus the URL's shape and name (E4, E9) and five presses writing nothing (E5);
  - **rules:** Firestore and Storage, client reads and writes (E7, E8, F11, F12, C13, H9, H11, H25, H32, H18 blocked);
  - **logs:** E10;
  - **the series in the transaction:** run-out (H3), the race at the last number (H26), the race across 95% (H27), the new range (H28), the race at OR-99999 (H29), the `staffStatus` write on change only (H34), gap-free numbering (H2, shared with TC-12-F7);
  - **"Receipt ready" as written documents:** K1, K5–K12 (K8 `exclusive`), and the mirror check K2;
  - **link expiry on staging:** E1, E2, E3 (E3 is the fresh press in E1's run).
- **UI (34).** What only the browser shows or does:
  - the button gets a file named `{orNo}.pdf` (A1);
  - states change without a reload (D2, D12);
  - the treasurer's two void buttons (D15);
  - the dropped-connection message (E6);
  - the receipt route (F3);
  - the dual-role view switch (F5);
  - "Made before you joined" on Dues & Payments, the dashboard and the statement (G10, which is also the wiring proof of the row model);
  - a removed person pressing an open button (G13);
  - the review line, including ñ (C9, C10, C12);
  - Settings: no series fields, title validation on leaving the field (H8, H10);
  - the toast line and the banner (H19, H20, H21, H30);
  - the credit word across screens (B11);
  - the dashboard's row states (K4);
  - the J-block's navigation and usability, except J5–J7 and J10 (Unit) and J8 (Manual).
- **Journey (1): B19.** QA wrote it as the single end-to-end print check. It is the one Journey for the critical flow **pay dues → approve → receipt** (cross-plan note under Overlaps).
- **Manual (4).** J8 opens the file in real Android and iPhone viewers. X1–X3 are charters (X3 on the emulator with the developer script).

### Unit scenarios for Dev

Dev writes these with the feature, and QE reviews them against this list. Paths are anticipated from SA-001 r3 §9 and REQ-013's Sol Arch notes. `shared/domain/receiptSeries.js`, `receiptAccess.js`, `receiptTitle.js` and `shared/pdf/` aren't in SA-001 yet.

**Mutation check (owner standard 2026-11-30):** each module below must catch **at least 85%** of deliberate breaks (Stryker on the module, results in the PR). Breaks it must catch include:

- `19` → `18`, or `≥` → `>`, in the 95% rule;
- `padStart` truncating instead of widening;
- singular "Peso" on `≤ 1` instead of `== 1`;
- a missing hyphen, or "and" between hundreds and tens;
- a `+08:00` offset dropped, or `toISOString().slice(0, 10)` used for the date;
- `<=` → `<` on `linkedAt`;
- `>` → `≥` on the 15-minute sweep age;
- a void file aged from `issuedAt`.

| Module (anticipated) | Cases | Seam it needs |
|---|---|---|
| `shared/domain/money.js` (`toWords`) | B1–B7, B14–B18 | `toWords(centavos)` → string; integer centavos in, no floats |
| `shared/domain/ledger.js` (allocation) | B8, B9, B10, B12, B20 | `allocate({ openingBalance, openBills, credit }, amountCentavos)` → lines, credit, balance after. **The same function `decidePayment` calls.** B8 and B20 are shared with TC-12-C18 and C19 (one test, both ids) |
| `shared/domain/receiptSeries.js` | H1, H4, H5, H6, H7, H12, H13, H22, H23, H24, H31 | `takeNumber(counter)` → `{ orNo, next, nearlyUsed, exhausted }` or a run-out refusal; `formatOrNo(prefix, n, width)` (width is a minimum); `compareOrNo(a, b)`; the 95% rule as `20 × (next − rangeStart) ≥ 19 × (rangeEnd − rangeStart + 1)` in integers; `seriesStatusChange(prev, taken)` → whether `staffStatus/receiptSeries` must be written (H34 proves the write at API) |
| `web/src/features/approvals/approve-toast.js` | H5 (with `receiptSeries`) | `approveToast({ orNo, lot, nearlyUsed })` → lines; the join between them waits on NG-4 |
| `shared/domain/receiptTitle.js` | H14, H15, H16, H17, H33 | `validateReceiptTitle(raw)` → `{ value: trimmed }` or the message ("Add a receipt title", "Receipt title can be up to 60 characters"). The same function in the Settings form and, if NG-2 says so, server-side |
| `functions/src/payments/receiptSnapshot.js` (on `shared/domain/dates.js`) | A20, A22 | `buildReceiptSnapshot({ payment, paymentPrivate, household, settings, approver, orNo, allocation, now })` → the snapshot. `now` is passed in; the Manila date comes from `dates.js`; an absent `printNotBirNotice` becomes `false` |
| `shared/pdf/receipt.js` (layout module shared with REQ-009) | A2–A15, A22 (printed half), C3, J5, J6, J7 | `renderReceipt(snapshot, { fonts })` → bytes, plus `receiptLayout(snapshot)` → ordered text runs with box, font size and colour. Tests extract the text with a PDF parser in Node. They check the boxes against A4 and US Letter printable areas, and check that the embedded font has the U+20B1 and ñ glyphs. PDF dates come from `issuedAt`, never from "now". Parametrise A2's number row with OR-100000 (H30's printed half) |
| `shared/pdf/statement.js` | K3 | The statement still prints ₱ and "This statement is not an official receipt." through the shared module (one test with TC-09's ₱ case) |
| `shared/domain/receiptAccess.js` | G4, G5, G6 | `mayGetReceipt({ role, membership, payment, uid, variant, fileStatus })` → allow, or refuse with the reason. **One rule for three callers:** `getReceiptUrl`, the payment-row model and the "Receipt ready" recipient list |
| `web/src/features/dues/payment-row.js` (shared with REQ-015's dashboard) | D1, D7, D8, D10, D18, G2, G14, G15, G16 | `paymentRowModel({ payment, viewer })` → status text, number or none, the receipt control's state. Before the viewer joined it shows no number, reason or reference; the submitter exception applies. D10 and D18 are shared with TC-14-E6 and E10 |
| `web/src/features/approvals/payment-detail-receipt.js` | D9 | The treasurer's file states with the number; both void buttons' availability (TC-14-E17's NG-5 part excluded) |
| `functions/src/receipts/sweepSelect.js` | D6 | `selectForSweep(receipts, now)`: issued files aged from `issuedAt`, void files from `voidedAt`; over 15 minutes; failed with fewer than 5 tries |
| `web/src/features/receipt-copy.test.js` (copy scan) | J10 | Receipt copy lives in message modules (finding 9). The test scans them and the functions' notification copy for "e-receipt", "E-Receipt" and "OR PDF" |

### Spec files

These are planned; none is written yet. API specs go in `tests/specs/api/`, the staging spec in `tests/specs/staging/`, UI specs in `tests/specs/ui/`. Every write-capable spec starts with the environment guard. **`counters/or`, `config/settings` and `staffStatus/receiptSeries` are single, app-wide documents**, so the specs that set them are `exclusive`. Every other spec approves payments without asserting a particular receipt number, as the plan's *Don't assert* lines require.

| File | Layer | Concurrency | Cases |
|---|---|---|---|
| `api/receipt-snapshot.spec.js` | API | exclusive: changes `config/settings` (title, switch, TIN, HOA name, payee) | A16, A17, A18, A19, A21, C1 (+ C7's first half), C5, C6 (shared with TC-12-H3), C7, C8 (at A22's instant), C11, C15 |
| `api/receipt-files.spec.js` | API | parallel-safe: own households, render hooks keyed by `orNo` | C2, C4 (+ C3's retry half), C14, D3, D4, D5, D16 |
| `api/receipt-void-files.spec.js` | API | parallel-safe | D11, D13, D19 (one parametrised test also reports TC-14-E7), D17 (shared with TC-14-E14) |
| `api/receipt-url-access.spec.js` | API | parallel-safe | E4, E5, E9, F1, F2, F4, F6–F10, F13, F14, G1, G3, G7, G8, G9, G11, G12 |
| `api/rules-receipts.spec.js` | API | parallel-safe: rules-unit-testing contexts | C13, E7, E8, F11, F12, H9, H11, H18 (blocked), H25, H32 |
| `api/receipt-logs.spec.js` | API | parallel-safe | E10 |
| `api/receipt-series.spec.js` | API | exclusive: sets `counters/or` and `staffStatus/receiptSeries` | H2 (shared with TC-12-F7), H3 (shared with TC-12-F11), H26, H27, H28, H29, H34 |
| `api/receipt-ready-notify.spec.js` | API | parallel-safe | K1, K5, K6, K7, K9, K10, K11, K12 |
| `api/receipt-ready-notify.exclusive.spec.js` | API | exclusive: the plan's lane for unread counts (finding 7) | K8 |
| `api/receipt-integrity.spec.js` | API | exclusive: reads every receipt; runs last | B13, K2 |
| `staging/receipt-link-expiry.staging.spec.js` | API (staging) | parallel-safe; real 15-minute waits | E1 (both runs), E2, E3 |
| `ui/receipt-download.spec.js` | UI | parallel-safe | A1, D2, D12 (shared with TC-14-E12), E6, F3, G13, J1, J3, J11, J13, J14, J19 |
| `ui/receipt-treasurer.spec.js` | UI | parallel-safe | D15 (shared with TC-14-E3, E4), F5, J2, J12 (+ F6, F7 absent controls) |
| `ui/receipt-review-name.spec.js` | UI | parallel-safe | C9, C10, C12 (shared with TC-12-B15, B16), + C13's absent edit control |
| `ui/receipt-settings.spec.js` | UI | exclusive: saves `config/settings` | H8, H10, J15, J16 (+ H11, H32 absent for admin office staff) |
| `ui/receipt-series-warning.spec.js` | UI | exclusive: seeds `counters/or` and `staffStatus/receiptSeries` | H19, H20, H21, H30 (+ H25 nothing shown to other roles) |
| `ui/receipt-phone.spec.js` | UI (`mobile`) | parallel-safe | J4, J9, J18 (J9 and J18 re-checked once DEF-001 is fixed) |
| `ui/receipt-cross-screen.spec.js` | UI | parallel-safe | B11, G10, J17, K4 |
| `ui/pay-approve-receipt.journey.spec.js` | Journey | parallel-safe | B19 |

**Smoke.** The plan's three additions become rows in `smoke.spec.js`. They are read-only: nothing is saved and nothing is approved.

- `SMK-owner-receipt-download`: Dues & Payments shows an enabled "Receipt PDF" on a seeded approved payment, and pressing it returns a PDF. `getReceiptUrl` is read-only, so this is safe.
- `SMK-treasurer-receipt-detail`: an approved payment's detail shows "Receipt PDF".
- `SMK-treasurer-receipt-settings`: Settings shows the receipt title and the "not a BIR" switch, with no prefix or first-number field. Save is not pressed.

**Support (when the real app exists):**

- fixtures HH-A, HH-B, HH-C, HH-M, HH-T and HH-O and the accounts in the plan's table, mapped to `.env` names (listed in `.env.example`, no values);
- emulator-only hooks: render pause, forced failure, crash after upload, create-event replay, run the sweep now, and the injectable server clock;
- a signer for `getReceiptUrl` on the emulator (finding for Sol Arch);
- Admin SDK helpers that seed `counters/or`, `staffStatus/receiptSeries`, `members.linkedAt` and `payments.submittedAt`;
- a Node PDF text extractor for the API and Journey specs that read a downloaded file.

### Locator contract (asked of Dev)

| Screen | Element | Hook |
|---|---|---|
| Dues & Payments (and the dashboard's recent payments) | Payment row, status text | `data-testid="payment-row"` with `data-payment-id`; `data-testid="payment-status"` |
| | Receipt control (enabled or disabled) | `data-action="download-receipt"` with `data-or-no`; `aria-disabled` while preparing |
| | Row message (failed, void failed), download error | `data-testid="receipt-message"`; `data-testid="receipt-error"` (connection lost, "You don't have access to this receipt.") |
| | "Made before you joined" label | `data-testid="made-before-joined"` |
| Treasurer payment detail | Receipt buttons | `data-action="download-receipt"`, `data-action="download-receipt-void"` ("Receipt PDF (void copy)"), `data-action="download-receipt-original"` ("Original as issued") |
| Treasurer review | Received-from line, submitted-by line | `data-testid="review-received-from"`, `data-testid="review-submitted-by"` (no edit control exists to hook) |
| Approvals | 95% banner; approve toast's warning line | `data-testid="receipt-series-banner"`; `data-testid="toast"` with the warning line as `data-testid="toast-series-warning"` (NG-4 may change how it joins) |
| Settings (receipts) | Title, error, switch, TIN, address, Save | `data-testid="receipt-title"`, `error-receipt-title`, `print-not-bir`, `receipt-tin`, `receipt-address`; `data-action="save-receipt-settings"` |
| Bell | Notification row | `data-testid="notification-row"` with `data-notification-id` (`rcpt_{orNo}_{uid}`) |
| Routes | Dues & Payments, payment detail, any receipt route | Stable paths, named by Dev |

### Automation order (highest consequence first)

1. **Harness:**
   - the environment guard;
   - the emulator seed (fixtures, staff roles, `counters/or`);
   - the emulator-only render, sweep, replay and clock hooks;
   - the emulator signer;
   - the PDF text extractor;
   - signed-in accounts.
2. **Nobody gets a receipt they shouldn't (privacy, P1):** F1, F2, F6–F13, G3, G9, G11, E7, E8, D11, D13, D19, D17, H25, H32, C13, plus G4–G6 at Unit.
3. **Receipt numbering and money (P1):** H3, H26, H29, H2, H27, H28, H34, H9, plus `receiptSeries` and `ledger` at Unit (H1, H4–H7, H12, H13, H22–H24, H31, B8–B12, B20).
4. **The receipt is what was approved, once:** C8, C6, C5, C4, C14, C2, C1, C7, C15, A16–A19, A21, C11, plus the template at Unit (A2–A15, A20, A22, C3) and `toWords` (B1–B7, B14–B18).
5. **File states and recovery:** D3, D4, D5, D16, K2, plus D1, D6–D10, D18 at Unit.
6. **"Receipt ready":** K6, K1, K7, K8, K9, K10, K11, K12, K5.
7. **Journey and the core UI:** B19, A1, D2, D12, D15, G13, C9, C10, C12, H19, H20, H21, H8, H10, smoke rows.
8. **Remaining access and link cases:** F4, F14, G1, G7, G8, G12, E4, E5, E9, E10, F3, F5, B13; then E1–E3 on staging.
9. **Navigation and usability:** the J-block's UI cases, E6, G10, B11, K4, H30; J5–J7, J10, K3 at Unit.
10. **Manual:** J8, X1–X3.
11. **When NG-2 is answered:** H18.

### Implementation status

As of 2026-12-07, **nothing is automated.** The real app doesn't exist yet, and development is on hold. Every row is **Planned**, **Blocked** (H18), or Planned with an NG part held.

### Overlaps with other plans

Each scenario is proven once. Where two plans describe the same scenario, one test reports both ids. The parent session should reconcile file names with the TC-11, TC-12 and TC-14 triages running in parallel.

| TC-13 | Other plan | Decision |
|---|---|---|
| H2 | TC-12-F7 (gap-free under concurrency, with its negative control) | **TC-12's test proves it.** H2 adds only the jump between ranges (H28) and "every receipt has a file once ready" (K2), so H2 reports from TC-12-F7's test, written in `receipt-series.spec.js` or TC-12's race spec, whichever lands first |
| H3 | TC-12-F11 (run-out writes nothing) | **One test in `receipt-series.spec.js`, reporting both.** TC-13 owns the message; TC-12 adds "a rejection still works" as one more step |
| H4 | TC-12-F22 (the last number is issued) | **TC-13-H4 proves the rule at Unit.** TC-12-F22 should be a cross-reference. If TC-12's triage keeps it at API, it runs as the first step of H3's test |
| C6 | TC-12-H3 (sale while pending names the earlier owner) | **One API test in `receipt-snapshot.spec.js`:** the record (TC-12) and the downloaded text (TC-13) |
| A3 | TC-12-C7 (record's received-from) | Not a duplicate: TC-12-C7 proves the record at API, A3 the printing at Unit |
| C9, C10 | TC-12-B15, B16 (review screen) | **One UI test each, in `receipt-review-name.spec.js` or TC-12's review spec, reporting both ids.** TC-12 owns the review screen |
| B8, B10, B20 | TC-12-C18, C17, C19 | **The allocation rule is one Unit test in `ledger.test.js`, reporting both ids.** TC-12-C17's `balanceCentavos` half and C28's "difference of allocations" are TC-12's at API. B20's label waits on NG-3 for both plans |
| K9 | TC-12-H6, TC-11-C16 | **K9's API test proves it,** and reports all three ids. TC-13 owns the writer |
| K1 | TC-11-C6 | **K1's API test** (the writer and recipients). C6's "opens Dues & Payments" is J17 (UI) |
| K6, K12 | TC-11-C33, TC-14-E15 | **K6 and K12** prove it. TC-11-C33 and TC-14-E15 report from them |
| K7 | TC-11-H6 | **K7** proves it |
| D10 | TC-14-E6 | **D10 at Unit (row model).** TC-14-E13's `receiptPdfStatus` reset is TC-14's at API |
| D11, D13, D19 | TC-14-E7 (preparing, failed, ready) | **One parametrised API test**: D11 preparing, D13 failed, D19 ready. It reports TC-14-E7 |
| D12 | TC-14-E12 | **D12** (UI) proves it |
| D15 | TC-14-E3, E4 | **D15** (UI) proves it. TC-14-E3's "no VOID text" and E4's stamp content are TC-14's (stamp content) |
| D17 | TC-14-E14 | **D17** (API) proves it |
| D18 | TC-14-E10 | **D18 at Unit (row model).** TC-14-E10's re-linked member and the dashboard ride on the same shared row model and on G10's UI |
| C4 | TC-14-E5 | Not a duplicate: C4 covers the sweep and replay, E5 the void render. Both assert the same generation, so one helper serves both |
| K3 | TC-09 (statement prints ₱) | **One Unit test in `shared/pdf/statement.test.js`,** reporting K3 and TC-09's ₱ case |
| G10, B11, K4 | TC-09, TC-15 (same words on the statement and dashboard) | TC-13's UI tests; TC-15's C-block and TC-09's "Made before you joined" rows should cross-reference them rather than re-run them |
| B19 | TC-10, TC-12 (the same critical flow) | **B19 is the single Journey for pay dues → approve → receipt.** TC-10's and TC-12's triages should not add another for this flow |

**Inside TC-13:**

- C3's "retried trigger doesn't rewrite" half is C4's replay, so it is run in C4's test.
- C7's first half (R1 unchanged after a rename) is C1's, so one test reports both.
- A16–A21 (each setting through the downloaded file) and C8 (the record's fields) are different contracts, and both stay.

### Findings for QA

These are QE's reading of v1.1, for QA to accept or reject. QE changed no case beyond the Layer fields and finding 1.

1. **Placeholder text.** So that a search for the placeholder layer finds nothing, the retired D14 and E11 now read `**Layer** n/a (retired)`. Four prose lines that quoted it now say the layers were left to QE and set at triage: the tag legend's "Unit-layer candidate" line, two change-log lines and Reviews row S11. No meaning changed.
2. **Pre-link privacy is only on screen.** G2, G14, G15 and D18 prove that the row *shows* no receipt number, rejection reason or reference to a later member. But if the household-readable `payments/{id}` document carries `orNo`, the reason or the reference, U-BEN can read them with devtools, which defeats decision 5 and G-6. No case asserts what a later-linked member's **client can read**; only charter X1 looks. Please add an API case (a rules read by U-BEN of a pre-link payment returns none of the three), and ask Sol Arch where those fields live.
3. **D6 has no exactly-15-minutes case.** REQ-013 says "over 15 minutes", and D6 tests 14 and 16. A `>` vs `≥` break survives. Add a 15:00 row, or accept that it isn't specified.
4. **Same-plan duplicates run as one test** (C3's retry half in C4; C7's first half in C1).
5. **"No control, and the server refuses" cases are API.** The control's absence is asserted in that screen's UI spec under the same id (Status rules). Split them if you prefer one id per layer.
6. **B7 (words back to centavos)** needs a parser in the test, which could mirror the bug it checks. It counts only alongside the fixed expected strings of B1–B6 and B14–B18.
7. **K8's "Lane: exclusive".** At API, "the unread badge rises by one" is a count of that member's own unread documents. It is parallel-safe if K8's members are dedicated to it. QE keeps it `exclusive` until per-spec accounts exist. Drop the lane tag if you agree.
8. **H30's PDF half** ("No. OR-100000") is a parametrised row in A2's Unit test. The UI test reads only the browser surfaces.
9. **J10 needs the receipt copy in message modules,** not inline in templates. Otherwise the scan has to visit every screen in a browser.
10. **H18 is Blocked by NG-2**, because its expected result changes with the answer.
11. **F3** asserts nothing at the route if the app has none. Its expired-link half is E1's.

### For Sol Arch (and Dev)

- **Plain functions this triage relies on.** If any of these lands inside a handler or a screen, its cases move up a layer, and the shift goes the wrong way:
  - `buildReceiptSnapshot(…, now)`: A20 and A22 would move to API;
  - `mayGetReceipt`: G4–G6 would become seeded-timestamp API cases;
  - `selectForSweep(receipts, now)`: D6 would move to API;
  - `paymentRowModel`: nine cases would move to UI;
  - `receiptSeries`: eleven cases would move to API;
  - the receipt template, rendered in Node from a snapshot: A2–A15, J5–J7 and C3 would become download-and-extract API cases.
- **One access rule, three callers.** `getReceiptUrl`, the payment row and the "Receipt ready" recipient list should all call `mayGetReceipt`. If they don't, they can drift apart, and K9, G3 and G2 test three copies of one rule.
- **Emulator-only test hooks:**
  - render pause, forced failure, crash between upload and `ready`;
  - create-event replay;
  - "run the sweep now";
  - an injectable server clock.

  These must not exist in production builds. Please name them in SA-001.
- **Signed URLs on the emulator.** `getReceiptUrl` needs a signer the emulator can use (a test-only key or a signer port). Without one, E4, E9 and the F-block's "allowed" halves can't run off staging.
- **Still conflicting in SA-001 r3:** §4.2's `receipts/{orNo}.pdf` "owning household, admin" read rule (E7 and E8 assert the opposite) and Flow 1's render path. Also still unnamed: `staffStatus/receiptSeries`, `rangeStart`, `printNotBirNotice`, `rcpt_{orNo}_{uid}` and the snapshot fields (63 provisional cases).
- **`shared/pdf/` and `shared/domain/receiptSeries.js` / `receiptAccess.js` / `receiptTitle.js`** aren't in §9's module list. The test-folder layout still differs: SA-001 has `tests/rules/` and `tests/e2e/`, while the triages use `tests/specs/…`.
- **Shape:** 39% Unit, 42% API, 19% UI against the 70/20/10 aim. QE sees no case that can move down without one of the design changes above. The UI share is mostly the J-block's browser-only checks.

### Cross-plan reconciliation (2026-12-07)

*Added when the six S3 triages (TC-12 to TC-17, run in parallel) were assembled. Where two triages claimed the same scenario, one test proves it; the rows in [COVERAGE-MAP.md](COVERAGE-MAP.md) carry the result. Layers are unchanged: a cross-reference keeps its own plan's layer, and its status names the test that proves it.*

- **B19 and TC-12-C4 are one Journey test** (`pay-approve-receipt.journey.spec.js`), reporting both ids.
- **H4 also reports TC-12-F22**, which becomes a cross-reference (the lower layer wins).
- **D13 also reports TC-14-E11.**
- **The payment row module is `web/src/features/dues/payment-row.js`** for TC-13, TC-14 and TC-15 (TC-14 had named `web/src/ui/payment-row.js`).
- **After S2 was merged (2026-12-13):** J17 runs in TC-11-E1's UI test, which S2 chose to own (both press an item and land on Dues & Payments).

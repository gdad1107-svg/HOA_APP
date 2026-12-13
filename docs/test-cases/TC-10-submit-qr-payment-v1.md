# TC-10: Submit a QR payment for approval (v1.2)

| | |
|---|---|
| Enhancement / fix | Enhancement: new feature ("Pay with QR" on Dues & Payments: amount, reference number, date paid and screenshot, all required; `submitPayment` with the reference reservation, client-made payment id, treasurer notifications and activity log in one transaction; screenshot compression and Storage rules; privacy after a sale, option (b)). **v1.1 adds** (REQ-010 r6 to r9): screenshot reads for the uploader and treasurer-role holders only; `receivedFromName`; every G-1 to G-14 answer; `updatedAt` and the household-visible `reason` on `payments/{id}`; the submitter's reads need a current membership; typing kept in `sessionStorage`; a treasurer not notified of her own payment; decision 7 (pre-join summary fields readable through the SDK, accepted) and decision 8 (no submitter detail screen in R1) |
| Source | [REQ-010 Submit a QR payment for approval](../requirements/REQ-010-submit-qr-payment.md), **Approved** 2026-11-28. v1 was written against **r5** (r6 and r7 partly applied); **v1.1 aligns to r9** (r8: answers to G-1 to G-14 and the S3 BA requests; r9: owner approval of decisions 7 and 8). **Option A**; decision 3 **option (b)**, DPO to confirm; decision 5 the **₱100,000.00** cap; decision 6 `kind` always `dues` in R1; decision 7 **accept** (DPO to confirm); decision 8 **no submitter detail screen in R1**. **v1.2 aligns to r10** (approved 2026-12-13): decision 9 single reference key through `refKey()` (**working default, Q21**, the treasurer confirms before go-live); decision 10 members of an inactive lot keep their reads, submitting refused (Q22); decision 11 the stricter screenshot rule built now (**working default, Q24**, the DPO confirms; pending, not blocking), treasurer branch = claim **and** `staff/{uid}` (Sol Arch should-fix 3); decision 12 the developer script for a genuine second payer; G-7 amount through `parsePesoToCentavos()` (MF-10). See "Re-alignment (2026-12-13)" |
| Version | **v1.2** (file name unchanged) |
| Depends on / precedent | [REQ-007](../requirements/REQ-007-dues-and-payment-settings.md) (QR image, payee, `config/payment`, "QR not set up" message, `qrUploadId`), [REQ-009](../requirements/REQ-009-statement-of-account.md) (payment list, awaiting note, credit), [REQ-011](../requirements/REQ-011-in-app-notifications.md) (`paysub_{paymentId}_{uid}` notification, current role holders), [REQ-006](../requirements/REQ-006-activity-log.md) (activity entry names the lot, not the person), [REQ-012](../requirements/REQ-012-approve-or-reject-a-payment.md) (rejection frees the reference; decision 6 screenshot access; decision 7 a lone treasurer's own payment waits for a second treasurer; `reason` and `updatedAt` on `payments/{id}`), [REQ-013](../requirements/REQ-013-official-receipt-pdf.md) decision 6 ("Received from" = owner on file **at submission**), [REQ-014](../requirements/REQ-014-void-an-approved-payment.md) (a void does **not** free the reference), [REQ-003](../requirements/REQ-003-household-directory.md) (`displayName`, deactivation), [REQ-004](../requirements/REQ-004-invite-and-link.md) (membership, removal after a sale; TC-04-L5: a removed person loses access to everything of the lot), [REQ-002](../requirements/REQ-002-roles-and-permissions.md) (staff can't use the form; treasurer-who-is-homeowner switch) |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (**Open**: no viewport meta; the form is phone-first, see TC-10-N1). No other defect exists in this area |
| App version | **Anticipated.** No application code exists. Approved UX: screens 10A–10E of [req-005-011-mockup.html](../mockups/req-005-011-mockup.html). The mock-up's `FORMS.pay` (`index.html` line 1444) has no in-flight guard and accepts a used reference (backlog review finding 3); not ported (L-002) |
| Source files / functions touched (anticipated) | Callable `submitPayment`; the daily orphan clean-up job; Firestore rules for `payments`, `paymentPrivate`, `paymentRefs`, `notifications`, `auditLog`, `households` (`pendingCentavos`); Storage rules for `proofs/{householdId}/{paymentId}.jpg` (create-only, `uploaderUid` metadata, treasurer-role read); `config/payment.maxPaymentCentavos`; the Pay with QR form (compression to JPEG ≤ 1,000 px, HEIC fallback, upload progress, client-made id); `shared/domain/money.js` (`parsePesos()`, REQ-007), `dates.js`, the reference normaliser; `notify()` helper (excludes the submitter, v1.1); the form's `sessionStorage` draft (v1.1); error-monitoring report for a reservation without a payment (v1.1) |
| Architecture | SA-001 **Final** (r3) Flow 1, §4.2, §4.3 point 5, R-12, R-16; CODING-STANDARDS CS-5, CS-8, CS-12, CS-14. REQ-010's Sol Arch review changes Flow 1 (payment split into `payments` / `paymentPrivate`; `paymentRefs` without status, deleted on rejection; client-made id). SA-001 has not absorbed these, so cases naming them are tagged **Provisional — SA-001 follow-up** |
| Environment | **Firebase Emulator Suite (Auth, Firestore, Functions, Storage) or `hoa-portal-staging` only. Never production.** Screenshots are invented images (a fixture "ZZ TEST PAYMENT" confirmation), never a real payment screenshot. Both brands. Real-device cases (iPhone Safari and Chrome, Android) on staging |
| Author / date | QA, 2026-11-28 (v1); QA, 2026-11-29 (v1.1) |
| Status | **v1.2 approved by the owner, 2026-12-13 ("Approve, send gaps"), R1 re-alignment.** Ready for QE triage of the new and rewritten cases (Layer `TBD — QE`); the new BA gaps are sent to the BA and are not decided by this approval, QA 2026-12-13. Earlier: **v1.1 approved** by the owner, 2026-12-07 ("Approve all seven", in the S2 plans session). Ready for QE triage. New BA gaps NG-n are not decided by this approval. Drafted as v1.1 (2026-11-29). Aligns to REQ-010 r9 (r6 screenshot reads for treasurer-role holders only; r7 `receivedFromName`; r8 answers to G-1 to G-14, `reason` and `updatedAt` on `payments/{id}`, submitter reads need a current membership, "removed owner keeps own screenshots" dropped, new decisions 7 and 8; r9 owner approval of 7 and 8, decision 7 still for the DPO) and to [GAP-ANSWERS-TC-05-11](GAP-ANSWERS-TC-05-11.md) (TC-10). Every G-n tag is resolved; cases the r8 rules contradict are struck through in place. **Review fixes applied (2026-12-07)**: QA peer review "Pass with fixes" and Sol Arch "Supports with fixes" on commit 9bb1f5d (change log, round 2). Open BA gaps: NG-1, NG-3, NG-4, NG-5 (NG-2 answered). History: v1 approved by the owner 2026-11-28 ("Approve, send gaps"); not yet QE-triaged, so every case is `TBD — QE`. |

**Tags used on cases**

- **Provisional — SA-001 follow-up**: asserts a field, collection, function or rule named in REQ-010's Data changes (approved) that SA-001 Final does not yet describe.
- ~~**Blocked — provider question**: REQ-010 Open questions, "before build": if reference numbers repeat across e-wallets, the key becomes `{provider}_{ref}` and the form gains a provider field. The case stands for the single-key design; re-check when the treasurer answers.~~ **v1.2:** retired; replaced by the next tag (REQ-010 r10 decision 9).
- **Working default (Q21): confirm with treasurer** (v1.2): asserts the single reference key built by `refKey()` (decision 9). Runnable now. If the treasurer's go-live answer is "numbers repeat across providers", the key becomes `{provider}_{ref}` with a provider field and these cases are rewritten before go-live.
- **Working default (Q24): confirm with DPO** (v1.2): asserts the stricter screenshot rule (decision 11: the uploader while still a member, and treasurer-role holders with the claim **and** `staff/{uid}`). Runnable now; DPO confirmation pending, not blocking. If the DPO widens access, a rule is loosened and these cases are revised.
- **Pending DPO — decision 3** (v1.1, replaces v1's *Blocked — DPO*): asserts option (b) as approved; runnable now; re-check if the DPO does not confirm. (r8 dropped the "removed owner keeps her own screenshots" part, so it no longer applies.)
- **Pending DPO — decision 7** (v1.1): asserts decision 7 as approved (the pre-join summary keeps `refLast4`, `submittedBy` and `reason` readable to later members through the SDK); runnable now; re-check if the DPO does not confirm.
- ~~**Gap G-n**~~ (v1): every G-n is answered by REQ-010 r8; the tag is gone. Cases name the answer as "(v1.1: G-n)".
- **NG-n** (v1.1): one part of the expected result depends on a new gap for the BA (listed at the end). The case says which part; the rest is runnable.
- **Staging note**: special set-up (controllable clock, two sessions or devices at once, network throttling or a dropped reply, Admin SDK reads of function-only collections, a real phone, seeded data in a shape the app never makes).
- **Retired in v1.1**: kept, struck through, with the reason; the id is never reused.
- **Run per removal path** (v1.1 review): run once after "Remove" and once after "Change of owner" (REQ-004 decision 7); both runs must give the same result.

---

## Roles and what crosses between them

| Role | In this feature |
|---|---|
| **Homeowner** (linked member) | Submits payments for their own lot; sees the payment list with "ref …{last 4}". **(v1.1, decision 8)** No R1 screen shows them their full reference or screenshot; the rules still let them read both **while they are a member** (r8) |
| **Second member of the same lot** | Sees the payment's date, amount, "ref …last 4", status and (after a rejection or void) the reason; **not** the screenshot or full reference (decision 3 (b), r6) |
| **New owner after a sale** | Sees earlier payments as date, amount, status, "Made before you joined"; no screenshot, reference or receipt on screen. **(v1.1, decision 7, DPO to confirm)** Can still read those payments' summary fields (`refLast4`, `submittedBy` uid, `reason`) through the SDK; never `paymentPrivate` or the screenshot |
| **Removed previous owner** | **(v1.1, r8, G-14)** No access to the lot, **including her own screenshots and payment details** (TC-04-L5). v1's "keeps her own screenshots" is dropped |
| **Treasurer** (`treasurer`) | Receives "{lot} submitted a payment of {amount}." **except for a payment she submitted herself** (v1.1, G-13); reads every screenshot and `paymentPrivate`; can't submit through the form for a lot they're not a member of |
| **Admin office** (`admin`) | Reads payment summaries and `paymentPrivate` (staff); **no screenshot access**; can't submit; gets no submission notification |
| **Board** (`board`) | No `paymentPrivate`, no screenshots in R1; reads the activity log |
| **Guard** (`guard`) | Nothing |

### Test fixtures (invented; QE maps them to `.env`)

Same fixture set as TC-09 to TC-12 (see [TC-09](TC-09-statement-of-account-v1.md#test-fixtures-invented-qe-maps-them-to-env) for the full table). Used here:

| Fixture | Lot | Owner on file | Members | Starting state |
|---|---|---|---|---|
| **HH-P** | Blk 5 Lot 1 | ZZ Carlo Reyes | U-CARLO, U-CARLO-2 | Owes ₱1,800.00 (November 2026) |
| **HH-A** | Blk 2 Lot 7 | ZZ Ana Reyes → ZZ Ben Torres | U-ANA (removed in sale cases), U-BEN, U-BEN-2 | Sale fixture |
| **HH-M** | Blk 1 Lot 3 | ZZ Maria Santos | U-MARIA | The other lot |
| **HH-X** | Blk 9 Lot 3 | ZZ Xavier Other | U-XAVIER | Owns a payment with REF-X |
| **HH-F** | Blk 2 Lot 10 | ZZ Carmela Cruz | S-TREAS-HO | Treasurer's own household |
| **HH-Z** | Blk 8 Lot 2 | ZZ Zero Bills | U-ZERO | Balance ₱0.00 |
| **HH-D** | Blk 7 Lot 1 | ZZ Dora Deactivated | U-DORA | Set inactive **by the Admin SDK** during the case, with U-DORA still linked (v1.1 review: the app refuses this deactivation under REQ-004 decision 9 (c), so it is a seeded shape; NG-5) |

**(v1.2)** DEV-1 (ZZ Developer; runs the decision 12 and go-live scripts against the emulator only). Staff: S-TREAS (ZZ Liza Santos), S-TREAS-2 (ZZ Mark Tan), S-TREAS-HO (ZZ Carmela Cruz, member of HH-F), S-TREAS-REMOVED (treasurer role removed during the case; **v1.1 review** keeps a still-valid ID token issued while she held the role, for K17), **(v1.1) TREAS-SOLO** set-up: S-TREAS-HO is the only treasurer-role holder (S-TREAS and S-TREAS-2 have the role removed for the case), S-ADMIN (ZZ Paolo Aquino), S-BOARD, S-GUARD. U-STRANGER: no household, no role. U-RACE-01…10: ten sessions of members of HH-P for parallel submits (or ten tokens for U-CARLO).

References: **REF-1** `4012883219554` (typed `4012 8832 1955 4`); **REF-2** `GCASH-77ZZ01`; **REF-X** `ZZTEST990011` (HH-X). Images: **IMG-OK** 1,200 × 2,400 PNG 800 KB; **IMG-BIG** JPEG 15.1 MB; **IMG-15** JPEG of exactly 15,728,640 bytes (15 × 1024 × 1024; v1.1: G-6); **IMG-15P1** JPEG of 15,728,641 bytes (v1.1); **IMG-HEIC** a HEIC file; **IMG-PDF** a PDF; **IMG-BROKEN** a `.jpg` with corrupt data. "Today" is built from local Manila today; Dec 3, 2026 below shows the arithmetic (controllable clock).

### Round-trip register

Homeowner submits → treasurer reviews (REQ-012) → household reads. One row per field or status value. **(v1.1)** marks a row added or changed for r6–r9.

| # | Field / status | Written where, by whom | Read back where, by whom | Cases |
|---|---|---|---|---|
| 1 | `payments.amountCentavos` | `submitPayment`, homeowner's form | Homeowner: list row "₱1,800.00"; treasurer: Approvals card and review (REQ-012); treasurer notification "{amount}" | B2, B6 |
| 2 | `payments.refLast4` | `submitPayment` | Homeowner and other members: "ref …9554"; activity log "ref ending 9554"; notifications (REQ-012). New owner, pre-join payment: **deliberately not shown on screen**; readable through the SDK (decision 7, DPO to confirm) **(v1.1)** | B2, B9, K13 |
| 3 | Full reference (as typed and normalised) in `paymentPrivate` **(v1.1)** | `submitPayment` | Treasurer: review screen "Reference number" (REQ-012). Submitter: **deliberately not shown in R1** (decision 8, G-3); the rule allows her read only while she is a member. Other members, new owner, removed person: **deliberately not shown and refused** | K5, K6, K10, K11 |
| 4 | `payments.datePaid` | `submitPayment` | Treasurer: review "Date paid"; homeowner list row date (TC-09 G-10, answered in REQ-009 r5) | B2 |
| 5 | `payments.status = pending` | `submitPayment` | Homeowner: "Pending approval"; treasurer: Approvals queue | B2 |
| 6 | `payments.submittedAt` (server) | `submitPayment` | Treasurer: "Submitted {date}"; the screen's "Made before you joined" rule; REQ-012 "Needs another treasurer" age | B4, K-block |
| 7 | `payments.submittedBy` (uid) **(v1.1)** | `submitPayment` | Treasurer: review "Submitted by" (name resolved, REQ-012); `paymentPrivate` read rule (with current membership, r8); `notify()` skips this uid (G-13); screenshot is matched via Storage metadata instead. Homeowners: **deliberately not shown**; a later member can read the uid through the SDK but can't resolve it (decision 7) | B4, K3, J11, K13, K14 |
| 8 | `payments.kind = dues` | `submitPayment` (allow-list) | Treasurer: Approvals shows it applied to dues, oldest bill first (REQ-012); `decidePayment` refuses other kinds | B7, J9 |
| 9 | `paymentPrivate.receivedFromName` (owner on file at submission) | `submitPayment`, copied from `households.displayName` | Homeowner and treasurer: receipt "Received from" (REQ-013, via REQ-012's receipt snapshot) | B8, I6 |
| 10 | `paymentPrivate.qrUploadId` | `submitPayment`, from the QR the form showed | Treasurer: "Paid using the QR code replaced on {date}" when not current (REQ-012) | I3, I4 |
| 11 | `paymentPrivate.proofPath` and the Storage object (`uploaderUid` metadata) **(v1.1)** | Homeowner's upload; `submitPayment` **builds** the path from household and payment id and checks the object and its uploader (v1.1 review, J15) | Treasurer-role holders (claim and `staff/{uid}` agreeing, K17): review screenshot (REQ-012). Uploader: **deliberately not shown in R1** (decision 8); Storage allows her read only while she is a member (r8). Other members, new owner, removed uploader, admin office, board, guard: **refused** | G-block, J15, K1–K4, K9, K11, K16, K17, K20 |
| 12 | `paymentRefs/{normalisedRef}` `{paymentId, householdId}` (**v1.2:** key built by the shared `refKey()`, decision 9, working default Q21) | `submitPayment`; deleted by `decidePayment(reject)` | Functions only: next `submitPayment` reads it to choose the duplicate message. **Deliberately not readable** by clients | C-block, J6 |
| 13 | `households.pendingCentavos` | `submitPayment` (+), `decidePayment` (−) | Homeowner: "₱1,800.00 awaiting approval" (REQ-009), dashboard (REQ-015) | B3 |
| 14 | Notification `paysub_{paymentId}_{uid}` per current treasurer, **except the submitter** **(v1.1)** | `submitPayment`, same transaction | Each other treasurer: bell "{lot} submitted a payment of {amount}.", live, opening Approvals (REQ-011). The submitting treasurer: **deliberately none** (G-13) | B5, B6, B13, J11, J14 |
| 15 | `auditLog` `payment.submitted` (amount, last 4) | `submitPayment` | Treasurer, board, admin office: activity log "Blk 5 Lot 1 submitted ₱1,800.00 (ref ending 9554)" (REQ-006) | B9 |
| 16 | Typed values kept after an error | The form (browser state) | Homeowner: fields still filled after any error | D-block, H2, I8 |
| 17 | **(v1.1)** `payments.updatedAt` (server time) | `submitPayment` at create; every later function that writes the payment (REQ-012, REQ-014) | `decidePayment` compares it to refuse a stale decision (REQ-012). Homeowners: deliberately not shown | B4, H4 |
| 18 | **(v1.1)** `payments.reason` (rejection or void reason) | `decidePayment` / the void function (REQ-012, REQ-014), never `submitPayment` | Every member of the household: the payment row and the notification (REQ-012, REQ-014). New owner, pre-join payment: not on screen, readable through the SDK (decision 7) | B4, B14, K13, K15 |
| 19 | **(v1.1)** Draft of amount, reference and date in `sessionStorage` (this tab) | The form, while typing (G-10) | The same homeowner in the same tab after the page reloads: fields refilled, "We kept what you typed. Attach the screenshot again." Cleared on success, on leaving Dues & Payments, on tab close | H6, H10–H14, M7, S7 |
| 20 | **(v1.1)** Error-monitoring report for a reservation without a payment (payment id, reference ending) | `submitPayment` (G-2) | The developer's error monitoring. Homeowners: **deliberately not shown** (they get the undated message) | C12, C14 |
| 21 | **(v1.2, decision 12)** Second-payer payment: `payments/{id}` (`pending`) and reservation `paymentRefs/{refKey}~2`; **(v1.2 review, pending gap NG-6)** also `paymentPrivate` with `refDocId`, `pendingCentavos` raised and `paysub_` notices, as `submitPayment` | Developer script, on the treasurer's written request (emulator only in this plan) | Homeowner of that lot: list row "Pending approval" (REQ-009); treasurer: Approvals queue, approved through `decidePayment` with every normal check (REQ-012, TC-12). The `~2` key: functions only, **deliberately not readable** by clients | C17, C18, C23, C24 |
| 22 | **(v1.2, decision 12)** Audit entry naming the developer and the treasurer's written request | Developer script | Activity log (treasurer, board, admin office), **once REQ-006 lists the event** (NG-6: no event code or sentence yet). Until then a data check only | C17 |
| 23 | **(v1.2 review, SA-4, pending gap NG-6)** `paymentPrivate.refDocId` (the payment's own reservation id) | `submitPayment` (`refKey(ref)`), the decision 12 script (`refKey(ref) + "~2"`) | `decidePayment(reject)` deletes `paymentRefs/{refDocId}` only if it points at this payment (TC-12). **Deliberately not shown** to anyone | C20, C17 |

No read-back cell is empty.

### Reference reservation: status enumeration

Rule under test: a normalised reference is refused while its reservation exists; the payment it points to decides the message (dated only for the same household); rejection deletes it; approval and void keep it.

| Reservation state ↓ / submitter → | Same household, other member | Same household, same person, **same payment id** (retry) | Different household | Message |
|---|---|---|---|---|
| None | Accepted (B1) | n/a | Accepted (B1) | Success toast |
| Points at a **pending** payment | Refused, dated "…waiting for the treasurer" (C2) | **Success**, same payment returned (H4) | Refused, undated (C3) | C2 / C3 |
| Points at an **approved** payment | Refused, dated "Check the number on your screenshot" (C1) | The existing payment is returned; nothing new (H15) | Refused, undated (C3) | C1 / C3 |
| Points at a **void** payment (REQ-014: not freed) **(v1.1: G-1)** | Refused, dated with the **"approved"** wording "…already submitted on {date}. Check the number on your screenshot." (C5) | The void payment is returned; nothing new (H17; screen copy NG-4) | Refused, undated (C15) | C5 / C15 |
| **Deleted** because its payment was rejected | Accepted as a new pending payment (C4) | Same id: the rejected payment is returned; no new payment, no new reservation (H16; screen copy NG-4) | Accepted (C4) | Success |
| Any of the above, the retrying submitter **since removed** | — | The existing payment is returned; nothing new (H18; screen copy NG-4) | — | — |
| Points at a payment id that does not exist (orphan, only after a manual edit) **(v1.1: G-2)** | Refused, **undated** (no date to give); reservation unchanged; reported to error monitoring (C12, C14) | n/a | Refused, undated; same (C12) | Undated "already used" |

**(v1.1)** A reservation whose payment is `pending` or `approved` and was submitted by a person since removed from the lot behaves as its status row (the message depends on the household, not the person). Covered by C2 / C1 with the fixture's submitter removed; no separate case.

### Screenshot and details access: one row per viewer state (v1.1)

Rule under test (r6, r8; **v1.2: r10 decision 11, Working default (Q24): confirm with DPO**): Storage read if uploader **and** still a member, or treasurer role (checked on `staff/{uid}`, not only the token claim); `paymentPrivate` read if submitter **and** still a member, or staff (not board); summary read by members, treasurer and admin office only (REQ-010 Data changes).

| Viewer ↓ | Screenshot (Storage) | `paymentPrivate` | Summary `payments/{id}` | Any R1 screen showing full reference or screenshot | Cases |
|---|---|---|---|---|---|
| Uploader / submitter, still a member | Allowed | Allowed | Allowed | **None** (decision 8) | K1, K5, K11 |
| Uploader / submitter, **removed** (either removal path) | **Refused** | **Refused** | **Refused** (not a member) | None | K9, K10 |
| Uploader removed, then **re-linked** to the same lot | Allowed (rule as written) | Allowed (rule as written) | Allowed | None | K16 |
| Member of an **inactive** lot (only a seeded / legacy shape: REQ-004 decision 9 is option (c), deactivation refused while anyone is linked; **v1.2: decided, REQ-010 r10 decision 10**, reads kept, submitting refused) | Allowed (own upload; rule as written, membership exists) | Allowed (own submission; rule as written) | Allowed | None; submitting refused (I1) | K19 |
| Other current member (spouse) | Refused | Refused | Allowed, incl. `reason` | None | K3, K20, K5, K6, K15 |
| New owner, pre-join payment | Refused | Refused | **Allowed through the SDK, incl. `refLast4`, `submittedBy`, `reason`** (decision 7, DPO to confirm); screen hides them | None | K7, K13, K14 |
| Treasurer role (also when the uploader was since removed) | Allowed | Allowed | Allowed | Review screen (REQ-012) | K2, K5, K12 |
| Former treasurer with a still-valid token (`staff/{uid}` deleted), claim/record mismatch, or record without claim | **Refused** | **Refused** | — | None | K17 |
| Admin office | Refused | Allowed | Allowed | None for the screenshot | K4, K5 |
| Board | Refused | Refused | **Refused** | None | K4, K5, K18 |
| Guard | Refused | Refused | Refused | None | K4, K5 |
| Other lot, no household, signed out | Refused | Refused | Refused | None | J5, X2 |

### Amount pre-fill: one row per balance / awaiting state (v1.1: G-4)

| Balance | Awaiting approval | Amount pre-fill | Line shown | Cases |
|---|---|---|---|---|
| ₱1,800.00 | ₱0.00 | 1,800.00 | none | A1 |
| ₱3,600.00 | ₱1,800.00 | 1,800.00 | none | A2 |
| ₱1,800.00 | ₱1,800.00 | **empty** | "₱1,800.00 is already awaiting approval. You don't need to pay it again." | A4 |
| ₱1,800.00 | ₱3,600.00 (more than owed) | Not defined (NG-3) | Not defined (NG-3) | A11 |
| ₱0.00 or credit | ₱0.00 | monthly dues, 1,800.00 | "You don't owe anything right now. You can still pay ahead." | A3 |
| ₱0.00 | ₱1,800.00 (paying ahead) | monthly dues, 1,800.00 | "You don't owe anything right now…" (balance rule wins) | A14 |

---

## Test plan

### 1. Smoke

The standing smoke pass loads the mock-up's Dues & Payments only. **Smoke additions for QE:**

1. A linked homeowner sees **"Pay with QR"** on Dues & Payments with the QR labelled "SCAN TO PAY", the payee line, the three steps and the four fields, when a QR is set up.
2. With no QR set up, Dues & Payments shows "Online payment isn't set up yet. Pay at the admin office for now." and no form.
3. A fixture payment submitted through the form appears in the homeowner's list as "Pending approval" (the one write in smoke; uses a unique fixture reference per run).

**(v1.1)** Smoke unchanged by r6–r9: no new screen, tab or role-visible area (decision 8 removes one rather than adding it).

### 2. Acceptance

Every Gherkin scenario in REQ-010 r9 maps to at least one case. **(v1.1)** rows are new or changed in r6–r9. **(v1.2)** rows map r10.

| REQ-010 scenario | Cases |
|---|---|
| Submit a payment (**v1.1**, r8 changed: Approvals lists it next open; bell live) | A1, A5, B1, B2, B3, B4, B5, B6, B8, B10, B11, B13 |
| Pressing twice creates one payment | H1, H2 |
| A reference number already submitted and approved for the same lot | C1, C10 |
| A reference number waiting for approval for the same lot | C2 |
| A reference number used by another lot reveals nothing about it | C3 |
| Two people submit the same reference at the same moment | C6, C7, C8 |
| A rejected payment's reference can be used again | C4 |
| Spaces and dashes in the reference don't matter | C9 |
| A missing screenshot keeps what was typed | G1 |
| An unusable file | G2, G3 |
| Invalid amounts | D1–D8 |
| Paying more than is owed | A6, A7 |
| Nothing is owed | A3 |
| A date in the future or too far back | E1–E6 |
| Reference number format | F1–F7 |
| An image type the phone can't read | G5, G6 |
| The connection drops while sending | H3, H5 |
| The payment was saved but the reply was lost | H4, (v1.1 review) H15–H18 for a retry after a later status change |
| A lot that is no longer active | I1 (seeded shape; v1.2: NG-5 answered, decision 10) |
| The QR code isn't set up | A8 |
| Only members of the household can submit for it | J1, J2, (v1.1 review) J15 |
| Staff can't submit a payment through the homeowner form | J3, J4 |
| Every payment from this form is a dues payment (decision 6) | B7, J9 |
| A submission is logged | B9 |
| The payment records which QR code was shown | I3, I4 |
| A new owner sees the lot's balance but not the previous owner's payment details | K7, TC-09-E5, TC-09-E6 |
| Screenshots are seen only by the uploader and the treasurer (**v1.1**, r8: uploader only while linked; no R1 homeowner screen) | K1, K2, K3, K20, K11, M8, (v1.1 review) K17 |
| Other staff can't open a screenshot | K4, (v1.1 review) K17 |
| (v1.1, `@r8-new`) A voided payment's reference stays used (G-1) | C5, C15 |
| (v1.1, `@r8-new`) A reservation whose payment is missing (G-2) | C12, C14 |
| (v1.1, `@r8-new`) Everything owed is already awaiting approval (G-4) | A4, D2 (A12 merged), A13, A15 |
| (v1.1, `@r8-new`) Limits are exact (G-6, G-8, G-9), 6 rows | G4, G11, E3, E7, E8, F9, F10 |
| (v1.1, `@r8-new`) How a typed amount is read (G-7), 4 rows | D8, D10, D12, (v1.1 review) D11, D13, D14 |
| (v1.1, `@r8-new`) Typing survives the phone unloading the tab (G-10) | H6 (M3 merged), H10, H11, H12, M7 |
| (v1.1, `@r8-new`) Removed from the lot after opening the form (G-11) | I2, I10, I11 (each per removal path), I8, I9 |
| (v1.1, `@r8-new`) The QR code setup disappeared after the form opened (G-12) | I5, I7, I8 |
| (v1.1, `@r8-new`) A treasurer paying for her own lot isn't told about her own payment (G-13) | J11, J14 |
| (v1.1, `@r8-new`) A removed person can't read their old screenshots (G-14) | K9, K10 (each per removal path) |
| (v1.1 review) Summary readers are members, treasurer and admin office only (Data changes) | K18, K10 |
| (v1.1) Decision 7: pre-join summary fields stay readable through the SDK (DPO to confirm) | K13, K14 |
| (v1.1) Decision 8: no submitter detail screen in R1 | K11, M8 |
| (v1.1) Data changes r8: `reason` on `payments/{id}`, `updatedAt` | B4, B14, K15 |
| (v1.1) Rules r8: G-9's 60-character field; G-6's 5,242,880-byte upload limit | F8, F11, F12, J13 |
| **(v1.2, `@r10-changed`)** How a typed amount is read (G-7), 7 rows incl. "1,80", "1 800", "-1800" | D8, D10, D13, D11 |
| **(v1.2, `@r10-changed`)** A lot that is no longer active: server guard for legacy data (decision 10) | I1 |
| **(v1.2, `@r10-new`)** Members of an inactive lot keep reading their own payments (decision 10) | K19, K21, I1 |
| **(v1.2, `@r10-new`)** The same reference number from a different e-wallet is treated as a duplicate (decision 9, working default Q21) | C13 |
| **(v1.2, `@r10-new`)** Screenshot access follows the stricter rule until the DPO confirms (decision 11, working default Q24) | K1, K2, K3, K4, K17 |
| **(v1.2)** r10 rules: `refKey()`; go-live inactive-lot check; decision 12 developer script (no Gherkin) | C16; K22; C17, C18, C19 |

### 3. Regression

- **`paymentRefs` is one shared index** for dues and, from R3, amenity fees (REQ-031). The normaliser and reservation logic are reused by REQ-012 (free on reject) and REQ-014 (keep on void); re-run TC-12 block E and TC-14's "reference stays used".
- **Household totals**: `pendingCentavos` feeds REQ-009's awaiting note and REQ-015's dashboard tile; re-run TC-09 B2/B3 and the dashboard pending scenario.
- **Notifications**: `submitPayment` is the first writer of staff notifications through `notify()`; re-run TC-11 blocks C (catalogue), D (recipients) and H (deterministic ids).
- **Storage rules**: first user-uploaded files in the project. The QR image path (REQ-007, `config/payment-qr.png`) shares the rules file; re-run TC-07's "Storage refuses an upload to the QR image path" for admin and homeowner.
- **Membership checks** (`isMember`, `members/{hh}_{uid}`) from TC-04: removal after a sale must also stop submits and Storage uploads (I2, J7).
- **Activity log**: new action `payment.submitted`; REQ-006's "homeowner's own action names the lot, not the person" (TC-06).
- **QR settings**: `qrUploadId` ties a payment to the QR shown; REQ-007's replace flow (TC-07) must keep the previous image so the treasurer's "replaced on {date}" line can be worked out.
- **Open defect DEF-001**: phone layout.
- **(v1.1) Membership in Storage and Firestore read rules** (r8, TC-04-L5): the uploader's screenshot read and the submitter's `paymentPrivate` read now call `firestore.exists(members/…)`. Every removal path (REQ-004 remove after a sale, "Change of owner") must cut both reads; a rules change here can also break the treasurer's read. Re-run TC-04-L5 and TC-04 U-block (Change of owner) with a payment on file; TC-12's screenshot view for the treasurer.
- **(v1.1) `payments/{id}` gains `reason` and `updatedAt`** (r8): written by REQ-012 and REQ-014, read by every member and by `decidePayment`'s stale check. `submitPayment` must set `updatedAt` at create or REQ-012's stale-decision check has nothing to compare. Re-run TC-12 (reject, stale decision) and TC-14 (void reason).
- **(v1.1) `notify()` excludes the submitter** (G-13): the shared helper now takes an exclusion; a wrong exclusion silences every treasurer. Re-run TC-11 D (recipients) and B5 here.
- **(v1.1) `parsePesos()` is shared with REQ-007** (G-7): a change to accept "₱" and spaces also changes the dues-settings amount fields. Re-run TC-07's amount validation cases.
- **(v1.1) `sessionStorage` drafts** (G-10): REQ-012 already keeps a reason the same way; keys must not collide, and sign-out must leave nothing behind on a shared phone. Re-run TC-12's reason-kept case.
- **(v1.1) Decision 7 and TC-09**: the statement's "Made before you joined" rows still hide `refLast4` on screen though the SDK returns it; re-run TC-09-E5, E6.
- **(v1.2, r10) `refKey()` is one shared function** used by `submitPayment`, `decidePayment` (REQ-012) and `reinstatePayment` (REQ-014). A change to it (for example `{provider}_{ref}` if the treasurer answers Q21 "numbers repeat") moves every reservation key at once: re-run the whole C-block with TC-12 block E and TC-14's reinstate cases. **Top new risk:** one of the three callers building its own key.
- **(v1.2, r10) The payment amount uses `parsePesoToCentavos()`**, the core shared with REQ-007 dues, REQ-008 opening balances and REQ-046 corrections: a change to the core moves all four. Re-run TC-07's PP table, D8–D14 here, TC-08 J19 and J56, and TC-46's amount cases.
- **(v1.2, r10) Storage rule treasurer branch reads `staff/{uid}`** (claim and record): each screenshot open costs Firestore reads; K2 and K17 together prove it. TC-12's screenshot view (B17) runs the same rule.
- **(v1.2, decision 12) A developer script writes a pending payment** outside `submitPayment`: TC-12's Approvals queue and `decidePayment` must treat it as any pending payment.

**Existing specs and screens QE should re-run:** `smoke.spec.js` SMK-owner-dues (or its successor); `navigation.spec.js` NAV-03, NAV-05 (important announcement pop-up over the form), NAV-06 (Escape on modals), NAV-07/08 (375 px); TC-04 K-block (removal) and M-block; TC-07 QR upload and replace; TC-09 B, E; TC-11 C, D, H. **(v1.1)** add: TC-04-L5 and U-block; TC-07 amount validation (`parsePesos()`); TC-12 reject (reason on `payments/{id}`), stale decision (`updatedAt`), reason kept in `sessionStorage`, treasurer screenshot view; TC-14 void reason.

**Not affected:** sign-in methods (TC-01), invitation codes (TC-04 B–I), billing run (TC-08) except through `pendingCentavos` not being touched by billing, guard screens.

### Known failure patterns, checked

| Pattern | Applies? | Cases |
|---|---|---|
| Copy promises what the code doesn't do | Yes: "Payment submitted for checking", "We'll notify you…", "Nothing was saved", "Your details are kept", "You don't need to send it again"; **(v1.1)** "We kept what you typed", "You don't need to pay it again", "this payment wasn't submitted", "Nothing was saved" (G-12) | B1, H3, D9, C2, P1, H10, A4, I2, I5 |
| A value written for one role, never shown back | Yes: `receivedFromName`, `qrUploadId`, full reference, `submittedBy`; **(v1.1)** full reference and screenshot are now deliberately not shown to the submitter (decision 8); `updatedAt`, `reason` | Register rows 3, 7, 9, 10, 11, 17, 18 |
| Status-gated rule checked for one transition only | Yes: reservation against pending, approved, void, rejected, orphan; **(v1.1)** read access against current, removed, re-linked membership; pre-fill against every balance / awaiting state | Three enumeration tables; C-block, K-block, A-block |
| Same concept, different word on another screen | Yes: "Pending approval" vs "awaiting approval"; "Proof of payment" vs "screenshot"; never "paid" | P1, P2 |
| Dates computed in UTC where the user means local | Yes: "Date paid" default, future and 90-day limits, **(v1.1)** across a year end | A5, E1–E8 |
| A derived figure doesn't refresh after a related write | Yes: `pendingCentavos`, Approvals badge, treasurer bell | B3, B10, B5 |
| Zero and "not set" look the same | Yes: balance ₱0.00 vs no QR; amount 0 vs empty; **(v1.1)** "nothing left to pay" (empty amount) vs "nothing owed" (monthly dues); QR config missing at submit vs never set up | A3, A4, A8, A14, D1, D2, I5 |
| A write silently refused by security rules | Yes: Storage and Firestore refusals asserted explicitly | J-block, K-block |
| Double-tap / two devices create duplicates | Yes: double press, retry, two members, ten parallel | H1, H4, C6, C7 |
| Stale reference | Yes: lot deactivated, member removed, QR replaced or missing while the form is open | I1, I2, I3, I5, I7 |
| Backdrop click loses work or leaves stale state | Yes: switching to the e-wallet app and back; the file picker cancelled; **(v1.1)** a draft left behind after success, sign-out or in another tab | H6, G9, H11–H14 |
| A modal appearing mid-flow blocks the next action | Yes: important announcement pop-up while the form is filled | M6 |
| Assumed SDK/network behaviour baked into a case | Yes: offline upload, lost reply, HEIC decoding per browser | H3, H4, G5, G7 (assumptions marked) |
| Data leaking across households or roles | Yes: duplicate message across lots, screenshots, full reference, previous owner; **(v1.1)** removed person, decision 7's SDK-visible summary, a draft reference left in a shared tab | C3, K-block, J-block, H14 |

### Scenario list by mandatory type

- **Negative**: used, pending, void and another lot's references; missing screenshot; wrong file types and sizes; unreadable images; invalid amounts, dates and reference formats; inactive lot; removed member; non-member, staff, board, guard, signed-out submitters; non-dues kind; direct client writes; screenshot reads by spouse, admin, board, new owner. C1–C5, D-block, E-block, F-block, G1–G6, I1, I2, J-block, K-block. **(v1.1)** orphan reservation (C12); void from another lot (C15); "1,80,0" (D10); 15,728,641 bytes (G11); 61st typed character (F8); QR config missing at submit (I5, I7); removed person's screenshot and details reads (K9, K10); submitting an empty amount when all is awaiting (D2, A12 merged); guessed detail route (M8).
- **Boundary (v1.1)**: 15,728,640 vs 15,728,641 bytes (G4, G11); 5,242,880 vs 5,242,881 bytes uploaded (J13); exactly 90 vs 91 days, also across the year end (E3, E7, E8); 6 vs 5 characters after normalising, 40 normalised in 44 or 60 typed (F4, F9–F11); 60 typed characters (F8); "₱100,000" through the parser (D12); balance minus awaiting = ₱0.00, < ₱0.00, balance ₱0.00 with awaiting (A4, A11, A14); sole treasurer (J14); re-linked uploader (K16).
- **Boundary**: amount ₱0.01 and ₱100,000.00 vs ₱100,000.01; 2 vs 3 decimals; date today vs tomorrow, 90 vs 91 days back, Manila midnight; reference 5/6 and 40/41 characters (typed vs normalised); image exactly 15 MB; 24-hour orphan boundary; ₱0.00 owed; owed minus pending. D3–D6, E1–E5, F1–F4, G4, S4, A3, A4.
- **Usability**: labels, input modes, attach button with name and thumbnail, upload progress, errors under each field and announced, typing kept after every error, 44 px targets, single column at 375 px, long-press save of the QR, stable layout for the over-payment hint. N-block. **(v1.1)** "already awaiting" line tied to Amount (A15); restored-typing hint announced (N9); G-11 / G-12 messages say what to do and keep typing (N10, I8); copy consistency of the new lines (P3).
- **Navigation**: Dues & Payments from the menu and the dashboard; success stays on the page with the row; switching apps and back; refresh mid-form; treasurer-who-is-homeowner switch; staff can't reach the form; deep link. M-block. **(v1.1)** reload restores typing (H6, M3 merged); leaving and returning clears it (M7); no homeowner route to a payment's details (M8).
- **Role / security (v1.1)**: treasurer not notified of her own payment (J11, J14); removed person loses reads (K9, K10); decision 7 SDK reads and unresolvable uid (K13, K14); household-visible reason (K15); draft gone after sign-out (H14). **(v1.1 review)** server-built proof path (J15); stale role token (K17); board refused the summary (K18); deactivated lot keeps read-only access (K19); same-id retry against every later status (H15–H18).
- **Negative (v1.1 review)**: negative amount and "1800,50" on screen (D13, D14); `"180000"`, NaN, Infinity, 1e21, −0 sent directly (D7); upload without `uploaderUid`, `updateMetadata` (J10, J8); made-up `qrUploadId` (B15).

### Plan-level notes (v1.1 review)

- **Dates are values, never the real clock.** A1, A5 and E1–E8 take "today" (and the current instant) as an injected value; none depends on the real date. Each runs twice: with the device / runner in **Asia/Manila**, and in **UTC or America/Los_Angeles**; the expected Manila dates are the same in both.
- **Kept typing has one owning case: H9** (a server refusal keeps amount, reference, date and the attached screenshot, and re-enables the button). The others add only what H9 can't show: **C10** the error is placed under the reference field (duplicate); **D9** client-side amount errors before any upload; **G1** the screenshot is the missing field, so only three fields are kept; **G11** a size refusal before upload; **H3** the offline message mid-upload; **I8** the G-11 and G-12 refusals and their own messages; **M6** a pop-up, not an error; **H6 / H10** survival across a tab unload (`sessionStorage`), where the screenshot is *not* kept.
- **Removal paths.** REQ-004 removes a person two ways: "Remove" (after a sale) and "Change of owner" (decision 7). Cases marked *Run per removal path* (I2, I10, I11, K9, K10) run once for each; both must give the same result.

---

## A. Form, pre-fill and QR

#### TC-10-A1: Amount is pre-filled with what is owed and Date paid with Manila today
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Staging note: controllable clock
- **Setup:** HH-P owes ₱1,800.00, nothing pending; QR set up; today Dec 3, 2026 Manila.
- **Expected:** "Amount" reads "1,800.00"; "Date paid" reads Dec 3, 2026.
- **Don't assert:** the date control's native format.

#### TC-10-A2: Amount pre-fill subtracts what is already awaiting approval
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** HH-P owes ₱3,600.00 with ₱1,800.00 pending.
- **Expected:** "Amount" is pre-filled with "1,800.00" (never more than balance minus pending).
- **Don't assert:** —

#### TC-10-A3: Nothing owed pre-fills the monthly dues and says so
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ZERO). **Tags:** —
- **Setup:** HH-Z balance ₱0.00 (or in credit); monthly dues ₱1,800.00.
- **Expected:** "Amount" reads "1,800.00"; the form reads "You don't owe anything right now. You can still pay ahead."
- **Don't assert:** —

#### TC-10-A4: When everything owed is awaiting approval, Amount is empty and says so (v1.1: G-4)
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** HH-P owes ₱1,800.00 with ₱1,800.00 pending.
- **Expected:** "Amount" is empty; the form reads "₱1,800.00 is already awaiting approval. You don't need to pay it again."; "You don't owe anything right now" is **not** shown.
- **Don't assert:** where on the card the line sits.

#### TC-10-A5: Date paid defaults to the Manila date just after midnight
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: controllable clock; device time zone UTC
- **Setup:** Dec 4, 2026 00:30 Manila (Dec 3 in UTC).
- **Expected:** "Date paid" defaults to Dec 4, 2026.
- **Don't assert:** —

#### TC-10-A6: Paying more than owed shows the credit hint and still submits
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** HH-P owes ₱1,800.00.
- **Action:** Enter 3600, complete the form, submit.
- **Expected:** The hint "That's ₱1,800.00 more than you owe. Once approved, the extra is kept as credit for your next bills." shows; the submit succeeds as Pending approval.
- **Don't assert:** —

#### TC-10-A7: The over-payment hint reserves its line so the button doesn't move
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** Type 1800, then 3600, then 1800.
- **Expected:** The "Submit for approval" button's position does not change as the hint appears and disappears.
- **Don't assert:** —

#### TC-10-A8: With no QR set up, the form is hidden and the office message shows
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** No QR uploaded (REQ-007).
- **Expected:** "Online payment isn't set up yet. Pay at the admin office for now."; no amount, reference, date or attach controls.
- **Don't assert:** —

#### TC-10-A9: The QR, payee line and steps show first, in order
**Priority** P2 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Card "Pay with QR": the QR labelled "SCAN TO PAY", "Pay to · {payee name} · {account label}", the three steps, then the fields; no "SAMPLE QR" anywhere.
- **Don't assert:** —

#### TC-10-A10: The QR image can be saved with a long press
**Priority** P3 · **Type** Usability · **Layer** Manual (staging) · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: real phone (Android Chrome, iPhone Safari)
- **Expected:** A long press on the QR offers "Save image" (it is a real `img`, not a CSS background or canvas).
- **Don't assert:** the browser's menu wording.

#### TC-10-A11: More awaiting approval than is owed (v1.1)
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** NG-3
- **Setup:** HH-P owes ₱1,800.00 with ₱3,600.00 pending (an earlier pay-ahead submission).
- **Expected:** "Amount" is not pre-filled with a negative or ₱0.00 value, and "You don't owe anything right now" is not shown (the balance isn't ₱0.00). Whether Amount is empty with the "already awaiting" line, and which amount that line names (₱3,600.00 awaiting or ₱1,800.00 owed), is NG-3. (Sol Arch's view, recorded in NG-3: the pre-fill is computed in `shared/domain`, in centavos, floored at 0, which would give the empty-with-line state.)
- **Don't assert:** the line's amount until NG-3 is answered.

#### ~~TC-10-A12: Submitting the empty Amount left by the "already awaiting" state shows the amount message~~ — Retired in v1.1 (review)
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Retired in v1.1 (review):** merged into D2 (one behaviour, one case): D2 now runs with the A4 state as a second set-up. Kept typing is H9's (plan-level note).

#### TC-10-A13: A homeowner in the "already awaiting" state can still type an amount and submit (v1.1: G-4)
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** As A4.
- **Action:** Type 1800, REF-2, attach IMG-OK, submit.
- **Expected:** Accepted as "Pending approval"; the awaiting note reads "₱3,600.00 awaiting approval" (REQ-009).
- **Don't assert:** —

#### TC-10-A14: A ₱0.00 balance with a pay-ahead payment awaiting still pre-fills the monthly dues (v1.1: G-4)
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-ZERO). **Tags:** —
- **Setup:** HH-Z balance ₱0.00, ₱1,800.00 pending (paid ahead); monthly dues ₱1,800.00.
- **Expected:** "Amount" reads "1,800.00" with "You don't owe anything right now. You can still pay ahead."; the "already awaiting approval" line is **not** shown (the balance rule applies first).
- **Don't assert:** —

#### TC-10-A15: The "already awaiting" line is tied to Amount and read by a screen reader (v1.1: G-4)
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner (screen reader). **Tags:** —
- **Setup:** As A4.
- **Expected:** The "Amount (₱)" label stays visible with the field empty; the line is programmatically associated with the field (read when Amount takes focus); it is not styled or announced as an error.
- **Don't assert:** the exact ARIA technique.

## B. Submit and what it saves

#### TC-10-B1: A complete form submits and shows the "submitted for checking" toast
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Action:** Enter reference "4012 8832 1955 4", attach IMG-OK, press "Submit for approval".
- **Expected:** "Payment submitted for checking. We'll notify you when the treasurer has checked it."
- **Don't assert:** toast duration.

#### TC-10-B2: The new payment shows in the list as pending with the last four digits
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup / Action:** As B1.
- **Expected:** The list shows "Dec 3, 2026 · ₱1,800.00 · ref …9554 · Pending approval" without a reload.
- **Don't assert:** —

#### TC-10-B3: The balance is unchanged and the awaiting note appears
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup / Action:** As B1.
- **Expected:** Balance still ₱1,800.00, with "₱1,800.00 awaiting approval" (REQ-009); `households/HH-P.pendingCentavos` rose by 180000.
- **Don't assert:** —

#### TC-10-B4: The payment summary holds the approved fields, with a server time and uid only
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (Admin SDK read after B1). **Tags:** Provisional — SA-001 follow-up
- **Expected:** `payments/{id}` has `householdId` HH-P, `kind` `dues`, `amountCentavos` 180000, `refLast4` "9554", `datePaid` 2026-12-03, `status` `pending`, `submittedAt` a server timestamp, `submittedBy` U-CARLO's uid, **(v1.1, r8)** `updatedAt` a server timestamp; **no `reason`** (only REQ-012 / REQ-014 write it) and no `orNo`; no name, email, full reference or proof path on the summary.
- **Don't assert:** the id's format.

#### TC-10-B5: Each current treasurer gets the submission notification
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-TREAS, S-TREAS-2, S-TREAS-HO. **Tags:** —
- **Setup / Action:** As B1.
- **Expected:** Each of the three treasurers has exactly one notification "Blk 5 Lot 1 submitted a payment of ₱1,800.00." with id `paysub_{paymentId}_{uid}`; S-ADMIN and S-BOARD have none.
- **Don't assert:** bell timing (TC-11).

#### TC-10-B6: Payment, reservation and notifications are saved together or not at all
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** Staging note: fault injected in the notification write · Provisional — SA-001 follow-up
- **Action:** Submit with the notification write forced to fail inside the transaction.
- **Expected:** No `payments`, `paymentPrivate`, `paymentRefs`, notification **or `auditLog` `payment.submitted` entry** (v1.1 review) exists for the payment id; `pendingCentavos` unchanged.
- **Don't assert:** the server error code; the screen message (v1.1 review split: the homeowner's "We couldn't submit… Nothing was saved" and kept typing are H9).

#### TC-10-B7: The payment is a dues payment
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Setup / Action:** As B1.
- **Expected:** `kind` is `dues`; the treasurer's Approvals shows it applied to dues, oldest bill first (REQ-012).
- **Don't assert:** the Approvals layout (TC-12).

#### TC-10-B8: The owner on file at submission is saved as the receipt name
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** U-CARLO-2 (a family member) submits. **Tags:** Provisional — SA-001 follow-up
- **Setup:** HH-P's owner on file "ZZ Carlo Reyes".
- **Action:** U-CARLO-2 submits.
- **Expected:** `paymentPrivate/{id}.receivedFromName` = "ZZ Carlo Reyes" (the owner on file), not U-CARLO-2's account name.
- **Don't assert:** —

#### TC-10-B9: The submission is logged by lot and last four digits
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer reads the activity log. **Tags:** —
- **Setup / Action:** As B1.
- **Expected:** One activity entry "Blk 5 Lot 1 submitted ₱1,800.00 (ref ending 9554)", action `payment.submitted`; it carries no person's name, full reference or proof path.
- **Don't assert:** the entry's timestamp format (TC-06).

#### TC-10-B10: The new payment is listed the next time a treasurer opens Approvals (v1.1: G-5)
**Priority** P2 · **Type** Integration · **Layer** API (staging) · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** —
- **Action:** U-CARLO submits; S-TREAS then opens Approvals.
- **Expected:** The payment (Blk 5 Lot 1, ₱1,800.00, ref ending 9554) is listed as pending.
- **Don't assert:** the Approvals badge count or whether it updates live (REQ-012's to decide; TC-12). v1's exclusive-lane badge assertion is dropped.

#### TC-10-B11: The payment records the QR code the form showed
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** Provisional — SA-001 follow-up
- **Expected:** `paymentPrivate/{id}.qrUploadId` equals the id of the QR image the form rendered.
- **Don't assert:** —

#### TC-10-B12: A second payment with a different reference on the same day is accepted
**Priority** P2 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Action:** Submit REF-1, then REF-2 for ₱500.00.
- **Expected:** Two pending payments; awaiting note "₱2,300.00 awaiting approval"; two notifications per treasurer.
- **Don't assert:** —

#### TC-10-B13: Each treasurer's bell shows the new submission without a reload (v1.1, r8 changed scenario)
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Treasurer (S-TREAS) signed in with the bell visible; Homeowner (U-CARLO). **Tags:** Staging note: two sessions at once
- **Action:** U-CARLO submits while S-TREAS's session stays open.
- **Expected:** S-TREAS's bell gains "Blk 5 Lot 1 submitted a payment of ₱1,800.00." without a reload (REQ-011's live listener).
- **Don't assert:** how many seconds it takes (TC-11).

#### TC-10-B14: The payment details hold the full reference, proof path, QR id and receipt name, and no reason (v1.1, r8)
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (Admin SDK read after B1). **Tags:** Provisional — SA-001 follow-up
- **Expected:** `paymentPrivate/{id}` holds the reference as typed ("4012 8832 1955 4") and normalised ("4012883219554"), `proofPath`, `qrUploadId` and `receivedFromName`; it has **no rejection-reason field** (r8 moved it to `payments/{id}`). **(v1.1 review)** The fields its read rule needs are available to the rule: either `submittedBy` (U-CARLO's uid) and `householdId` (HH-P) are copied onto `paymentPrivate/{id}`, or the rule reads them from `payments/{id}`. Record which the design chose; if copied, they equal the summary's values.
- **Don't assert:** field names for the two reference forms; which of the two designs.

#### TC-10-B15: A scripted call with a made-up `qrUploadId` doesn't store it (v1.1 review)
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** U-CARLO, scripted. **Tags:** Provisional — SA-001 follow-up
- **Action:** Call `submitPayment` with valid fields and `qrUploadId` "ZZ-NOT-A-QR".
- **Expected:** Either refused with nothing saved, or saved with `paymentPrivate.qrUploadId` replaced by the current (or a previously used) QR id. Never stored as "ZZ-NOT-A-QR". Record which behaviour the build has.
- **Don't assert:** which of the two.

## C. Reference reservation and duplicates

#### TC-10-C1: A reference already approved for the same lot is refused with its date
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** REF-1 belongs to an approved HH-P payment submitted Nov 25, 2026.
- **Action:** Submit "4012 8832 1955 4".
- **Expected:** Under the reference field: "This reference number was already submitted on Nov 25, 2026. Check the number on your screenshot."; no payment, reservation or notification created.
- **Don't assert:** —

#### TC-10-C2: A reference pending for the same lot is refused with "waiting for the treasurer"
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Second member (U-CARLO-2). **Tags:** —
- **Setup:** REF-1 on an HH-P payment pending since Dec 2, 2026 (submitted by U-CARLO).
- **Action:** U-CARLO-2 submits REF-1.
- **Expected:** "This reference number was already submitted on Dec 2, 2026 and is waiting for the treasurer. You don't need to send it again."; nothing saved.
- **Don't assert:** —

#### TC-10-C3: A reference used by another lot is refused without date, lot or status
**Priority** P1 · **Type** Security (cross-household) · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** REF-X belongs to an HH-X payment (try with it pending, then approved).
- **Action:** U-CARLO submits "ZZTEST990011".
- **Expected:** "This reference number was already used. Check the number on your screenshot, or contact the treasurer."; the message and the function response contain no date, lot, household id or status; nothing saved.
- **Don't assert:** —

#### TC-10-C4: A rejected payment's reference can be used again
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO); Treasurer rejects. **Tags:** —
- **Setup:** REF-1 on an HH-P payment the treasurer rejected (REQ-012), so its reservation was deleted.
- **Action:** Submit REF-1 with the right amount.
- **Expected:** A new payment, "Pending approval"; the reservation now points at the new payment id; the rejected payment is unchanged.
- **Don't assert:** —

#### TC-10-C5: A voided payment's reference stays used, with the dated "approved" message for the same lot (v1.1: G-1)
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** REF-1 on an HH-P payment submitted Nov 25, 2026, approved, then voided (REQ-014).
- **Action:** U-CARLO submits "4012 8832 1955 4".
- **Expected:** "This reference number was already submitted on Nov 25, 2026. Check the number on your screenshot." under the reference field; no payment, notification or `pendingCentavos` change; the reservation still points at the void payment.
- **Don't assert:** —

#### TC-10-C6: Two members submitting the same reference at once create exactly one payment
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** U-CARLO and U-CARLO-2. **Tags:** Staging note: two sessions at once
- **Action:** Both submit REF-1 at the same moment with different payment ids.
- **Expected:** Exactly one payment and one reservation; the other sees the "already submitted … waiting for the treasurer" message; `pendingCentavos` rose once; each treasurer has one notification.
- **Don't assert:** which member wins.

#### TC-10-C7: Ten parallel submits of one reference create one payment
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** U-RACE-01…10 (members of HH-P). **Tags:** Staging note: parallel callers
- **Action:** Ten `submitPayment` calls with REF-1 and ten different payment ids at once.
- **Expected:** Exactly one `payments` document with REF-1; nine refusals; one reservation; `pendingCentavos` up by one amount.
- **Don't assert:** which call wins.

#### TC-10-C8: Negative control: ten parallel submits of ten different references all succeed
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** As C7. **Tags:** —
- **Expected:** Ten payments, ten reservations, `pendingCentavos` up by the sum. **(v1.1 review)** Also record the number of transaction aborts / retries on the shared `households/HH-P` document (contention on `pendingCentavos`) and any call that failed after retries; all ten must still succeed.
- **Don't assert:** order; an abort count (recorded, not asserted).

#### TC-10-C9: Spaces, dashes and letter case don't make a new reference
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Setup:** "4012883219554" already submitted; "GCASH-77ZZ01" already submitted.
- **Action:** Submit "4012-8832-1955-4", " 4012 8832 1955 4 ", "gcash 77zz01".
- **Expected:** Each is treated as the existing reference and refused.
- **Don't assert:** —

#### TC-10-C10: A refused duplicate keeps amount, date and screenshot
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** As C1.
- **Expected:** After the refusal the amount, date and attached screenshot (name and thumbnail) are still there; only the reference field shows the error.
- **Don't assert:** —

#### TC-10-C11: An approval leaves the reservation in place
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (data check after a REQ-012 approval). **Tags:** Provisional — SA-001 follow-up
- **Expected:** `paymentRefs/4012883219554` still exists and points at the approved payment.
- **Don't assert:** —

#### TC-10-C12: A reservation whose payment is missing is refused with the undated message and left unchanged (v1.1: G-2)
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO, same household as the reservation); then U-MARIA (another lot). **Tags:** Staging note: reservation `{paymentId: "ZZ-MISSING-01", householdId: HH-P}` for REF-1 seeded by the Admin SDK, no such payment
- **Action:** U-CARLO submits REF-1; U-MARIA submits REF-1.
- **Expected:** Both see "This reference number was already used. Check the number on your screenshot, or contact the treasurer." (undated, **even for the same household**); no payment, notification or `pendingCentavos` change; `paymentRefs/4012883219554` is byte-for-byte unchanged (not repaired or replaced).
- **Don't assert:** —

#### TC-10-C13: The same reference number from a different e-wallet is refused as a duplicate (decision 9)
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** Yes
**Role:** Homeowner (U-CARLO, HH-P) after U-XAVIER (HH-X, Blk 9 Lot 3). **Tags:** ~~Blocked — provider question~~ **v1.2: rewritten and unblocked** to REQ-010 r10 `@r10-new` scenario "The same reference number from a different e-wallet is treated as a duplicate" · **Working default (Q21): confirm with treasurer**
- **Setup:** U-XAVIER submitted "4012883219554" for Blk 9 Lot 3, noting a fixture e-wallet "ZZ Wallet One" in the test data only (the form has no provider field).
- **Action:** U-CARLO submits "4012883219554" for Blk 5 Lot 1, from fixture e-wallet "ZZ Wallet Two".
- **Expected:** "This reference number was already used. Check the number on your screenshot, or contact the treasurer." (undated, no lot or status); nothing saved: no payment, reservation change, notification or `pendingCentavos` change. The form shows no provider field.
- **Don't assert:** how a real provider numbers its references (unverified, decision 9). If the treasurer answers "numbers repeat", this case is rewritten for `{provider}_{ref}`.

#### TC-10-C16: One shared `refKey()` builds the reservation key from the normalised reference
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** No
**Role:** none (plain function in `shared/domain`). **Tags:** v1.2 new · REQ-010 r10 rule "Reference key (Q21, decision 9)" · **Working default (Q21): confirm with treasurer**
- **Action:** `refKey()` on "4012 8832 1955 4", "4012-8832-1955-4", "4012883219554" and "gcash-77zz01".
- **Expected:** "4012883219554" for the first three; "GCASH77ZZ01" for the last (upper case, spaces and dashes removed). `submitPayment` reserves under exactly that key (one reservation per normalised reference).
- **Don't assert:** that `decidePayment` (REQ-012) and `reinstatePayment` (REQ-014) call the same function: their plans own it (TC-12, TC-14). Raised as a cross-plan item.

#### TC-10-C17: The developer's second-payer script writes exactly what `submitPayment` writes, under `{refKey}~2`, with an audit entry naming the developer and the treasurer's request
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** Developer (DEV-1, emulator only), on a written request from S-TREAS naming U-CARLO. **Tags:** v1.2 new · REQ-010 r10 decision 12 (no Gherkin) · **Working default (Q21): confirm with treasurer** (review PB-11) · **v1.2 review: rewritten to Sol Arch's ruling (SA-4, SA-5, answer 2), pending gap NG-6** (must-fix before build) · Staging note: Admin SDK script, emulator only
- **Setup:** HH-X's payment reserves "4012883219554"; U-CARLO's genuine HH-P payment with the same number was refused (C13). Treasurers S-TREAS and S-TREAS-2; `households/HH-P.pendingCentavos` 0.
- **Action:** DEV-1 runs the script for HH-P, U-CARLO, ₱1,800.00, reference "4012883219554", date paid Dec 2, 2026, citing the treasurer's request "ZZ-REQ-001".
- **Expected, in one transaction:**
  - `payments/second_4012883219554` for HH-P: `status` `pending`, `kind` `dues`, `amountCentavos` 180000, `refLast4` "9554".
  - `paymentPrivate/second_4012883219554`: `submittedBy` U-CARLO, `receivedFromName` HH-P's owner on file, `datePaid` "2026-12-02", `qrUploadId` null, `refDocId` "4012883219554~2".
  - `paymentRefs/4012883219554~2` points at it with `householdId` HH-P; `paymentRefs/4012883219554` still points at HH-X's payment, unchanged.
  - `households/HH-P.pendingCentavos` up by 180000 (SA-5).
  - One `paysub_` notice per treasurer (S-TREAS, S-TREAS-2).
  - One audit entry naming DEV-1, HH-P and "ZZ-REQ-001", with no contact details.
  - The payment is **not** approved and no receipt exists (ADR-005: the developer never approves money).
- **Don't assert:** the audit event code and sentence (NG-6: REQ-006 has none yet); a screenshot (optional per the ruling). The treasurer approving or rejecting it (and `~2` freed on rejection) is TC-12's (SA-4).

#### TC-10-C18: After the script, the same reference typed by any homeowner is still refused
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** Yes
**Role:** U-CARLO-2 (HH-P), then U-MARIA (HH-M). **Tags:** v1.2 new · decision 12 · **Working default (Q21): confirm with treasurer**
- **Setup:** As C17 after the script.
- **Action:** Each submits "4012883219554".
- **Expected:** Both refused with the reservation's message for HH-X's payment (undated for both, since `paymentRefs/4012883219554` points at HH-X); nothing saved; the `~2` reservation and its payment unchanged.
- **Don't assert:** —

#### TC-10-C19: A typed reference can never reach a `~2` key
**Priority** P2 · **Type** Security · **Layer** TBD — QE · **Writes** Yes
**Role:** U-CARLO, direct call. **Tags:** v1.2 new · decision 12 · server rule "`[A-Z0-9]` after normalising" · **Working default (Q21): confirm with treasurer** (review PB-11)
- **Action:** Submit "4012883219554~2" through the form and straight to `submitPayment`.
- **Expected:** Both refused with the reference format message; no `paymentRefs/4012883219554~2` written or read as free.
- **Don't assert:** —

#### TC-10-C20: A homeowner's payment stores the id of its own reservation
**Priority** P1 · **Type** Data integrity · **Layer** TBD — QE · **Writes** Yes
**Role:** U-CARLO. **Tags:** v1.2 review new (SA-4, must-fix) · **pending gap NG-6** (Sol Arch ruling: "at create, the payment stores the id of its reservation") · **Working default (Q21): confirm with treasurer** · Provisional — SA-001 follow-up
- **Action:** Submit "4012 8832 1955 4" for HH-P.
- **Expected:** `paymentPrivate/{id}.refDocId` is "4012883219554", the same key `refKey()` returns and the reservation's document id. REQ-012's rejection reads this field (TC-12).
- **Don't assert:** —

#### TC-10-C21: On the production project the second-payer script prints the project and waits for a typed confirmation
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** No
**Role:** Developer (DEV-1). **Tags:** v1.2 review new (SA-12) · pattern of TC-02-H6 to H8 (`setRole`) · Staging note: an emulator project id ending in `-prod`; never the real production project
- **Action:** Run the script against the `-prod`-named emulator project; answer the prompt wrongly, then not at all.
- **Expected:** It prints the target project id before anything else and writes nothing until the exact confirmation is typed; a wrong or empty answer ends it with nothing written.
- **Don't assert:** the prompt's wording.

#### TC-10-C22: The script refuses to run without the treasurer's request reference
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** Yes
**Role:** Developer (DEV-1, emulator). **Tags:** v1.2 review new (SA-12)
- **Action:** Run it for HH-P with no request reference (and with an empty one).
- **Expected:** Refused; no payment, reservation, notice, `pendingCentavos` change or audit entry.
- **Don't assert:** the message.

#### TC-10-C23: A second run for the same collision is refused and writes nothing more
**Priority** P1 · **Type** Concurrency · **Layer** TBD — QE · **Writes** Yes
**Role:** Developer (DEV-1, emulator). **Tags:** v1.2 review new (SA-12) · **pending gap NG-6** (deterministic id `second_{refKey(ref)}`, answer 2)
- **Setup:** As C17 after the script.
- **Action:** Run the same command again (and, separately, twice at once).
- **Expected:** Exactly one `payments/second_4012883219554`; `pendingCentavos` raised once; one `paysub_` per treasurer; one audit entry. The repeat is refused.
- **Don't assert:** the message.

#### TC-10-C24: A third payer with the same reference is refused because `~2` is already used
**Priority** P2 · **Type** Boundary · **Layer** TBD — QE · **Writes** Yes
**Role:** Developer (DEV-1, emulator), for HH-M. **Tags:** v1.2 review new (SA-12) · **pending gap NG-6** ("a third collider is a known limit, recorded in REQ-010") · **Working default (Q21): confirm with treasurer**
- **Setup:** As C17 after the script.
- **Action:** Run the script for HH-M with "4012883219554" and a new request reference.
- **Expected:** Refused with a message that says the second slot is already used; no `~3` key, no payment, no `pendingCentavos` change for HH-M; HH-P's `~2` payment unchanged.
- **Don't assert:** the exact message (not in any REQ).

#### TC-10-C25: The script refuses a homeowner who isn't a current member of the lot
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** Yes
**Role:** Developer (DEV-1, emulator). **Tags:** v1.2 review new (SA-12, answer 2: "the homeowner named in the treasurer's request, who must be a current member of the household") · **pending gap NG-6**
- **Action:** Run it for HH-P naming U-MARIA (HH-M's member), then U-ANA after her removal from HH-A naming HH-A.
- **Expected:** Both refused; nothing written.
- **Don't assert:** the message.

#### TC-10-C14: A reservation without a payment is reported with the payment id and reference ending only (v1.1: G-2)
**Priority** P2 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** none (error-monitoring read after C12). **Tags:** Staging note: error-monitoring access
- **Expected:** One report per refused submit naming the payment id "ZZ-MISSING-01" and reference ending "9554"; it contains no full reference, proof path, name, email or uid.
- **Don't assert:** the monitoring tool's format or grouping.

#### TC-10-C15: A voided payment's reference from another lot gets the undated message (v1.1: G-1)
**Priority** P1 · **Type** Security (cross-household) · **Layer** API · **Writes** Yes
**Role:** U-MARIA (HH-M). **Tags:** —
- **Setup:** As C5 (REF-1 on a void HH-P payment).
- **Action:** U-MARIA submits REF-1.
- **Expected:** "This reference number was already used. Check the number on your screenshot, or contact the treasurer."; the message and response carry no date, lot or status (not "void"); nothing saved.
- **Don't assert:** —

## D. Amount validation

#### TC-10-D1: Amount 0 is refused with the amount message
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "Enter the amount you paid, more than ₱0, with at most 2 decimal places" under Amount; nothing uploaded or saved.
- **Don't assert:** —

#### TC-10-D2: An empty amount is refused with the same message
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup (v1.1 review, merged from A12):** run twice: Amount cleared by the homeowner; and Amount left empty by the "already awaiting" state (A4), with reference and screenshot filled.
- **Expected:** As D1, in both runs; nothing uploaded or saved.
- **Don't assert:** —

#### TC-10-D3: Three decimal places are refused; two are accepted
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "1800.555" refused with the amount message; "1800.55" and "1800.5" accepted (as 180055 and 180050 centavos).
- **Don't assert:** —

#### TC-10-D4: ₱0.01 is the smallest accepted amount
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Expected:** "0.01" is accepted and saved as 1 centavo.
- **Don't assert:** —

#### TC-10-D5: ₱100,000.00 is accepted; ₱100,000.01 is refused with the limit message
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Expected:** "100000" and "100,000.00" accepted; "100000.01" and "180000" show "That's more than ₱100,000.00. Check the amount, or pay at the admin office."
- **Don't assert:** —

#### TC-10-D6: The limit comes from `config/payment.maxPaymentCentavos`
**Priority** P3 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: config value changed by the developer script · Provisional — SA-001 follow-up
- **Setup:** Set the limit to ₱50,000.00.
- **Expected:** ₱50,000.01 is refused on screen and by the function, and the message reads "That's more than ₱50,000.00…".
- **Don't assert:** —

#### TC-10-D7: The submit function refuses the same bad amounts sent directly
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-CARLO, scripted call. **Tags:** Provisional — SA-001 follow-up
- **Action:** Call `submitPayment` with `amountCentavos` 0, −100, 1800.5 (not an integer), 10000001, a string "abc", missing, and **(v1.1 review, NG-2 answered: the callable takes integer centavos)** `"180000"` (a numeric string), NaN, Infinity, 1e21 and −0.
- **Expected:** Every call refused; no payment, reservation, Storage reference or notification remains. A numeric string is not coerced to a number; −0 is refused as not more than 0. **(v1.2 review, SA-11) Controls:** `amountCentavos` 10000000 (₱100,000.00, the cap) and 1 (₱0.01) are each **accepted** by the server, so a `<` written for `<=` fails this case. Layer kept.
- **Don't assert:** error codes; how the SDK serialises NaN / Infinity (the refusal is what counts).

#### TC-10-D8: Commas, a peso sign and spaces in the amount are read as pesos (v1.1: G-7)
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Action:** Type "1,800.00", "₱1,800", " 1800 ", **(v1.1 review)** "₱ 1,800.00" (each in turn) and submit one of them.
- **Expected:** Each is read as ₱1,800.00 (no amount message; the saved payment has `amountCentavos` 180000), through REQ-007's shared `parsePesos()` on the phone. The parser's full input table is TC-07's (B-block enumeration, B20–B26); this case checks only that the payment form uses it. **(v1.2, r10 G-7)** the core is now `parsePesoToCentavos()` through the payment-amount wrapper; its rows are TC-07's PP table. Layer kept.
- **Don't assert:** whether the field reformats what was typed. **(v1.2)** "₱ 1,800.00" (a space after the sign): held, the core's rule for it is open (TC-07 NG-8); the other three inputs stand.

#### TC-10-D9: Every amount error keeps the reference, date and screenshot
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** After D1, D3 or D5 errors, reference, date and screenshot stay filled.
- **Don't assert:** —

#### TC-10-D10: Misplaced commas are refused with the amount message (v1.1: G-7)
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** Type "1,80,0". **(v1.2, r10 `@r10-changed` outline rows)** then "1,80" and "1 800".
- **Expected:** "Enter the amount you paid, more than ₱0, with at most 2 decimal places" for each (never read as ₱180.00, ₱1.80 or ₱1,800.00); nothing uploaded or saved. Layer kept.
- **Don't assert:** —

#### TC-10-D11: The screen's parsed centavos and the server's rule agree (v1.1: G-7; v1.1 review, NG-2 answered)
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-CARLO, scripted. **Tags:** Provisional — SA-001 follow-up
- **Action:** For each D8, D10, D13 and D14 input, take `parsePesos()`'s output (`shared/domain/money.js`); where it yields centavos, send exactly those centavos to `submitPayment`.
- **(v1.2)** `parsePesos()` here means the r10 core `parsePesoToCentavos()` with the payment-amount wrapper; inputs now include "1,80" and "1 800" (D10). Layer kept. r10 also says "The same core runs on the server", while NG-2's answer has the callable take integer centavos: NG-7.
- **Expected:** Whenever `parsePesos()` plus the form's range check accept an input, the server accepts the same centavos and stores them unchanged; whenever the form refuses on range (0, negative, over the cap), the server refuses the same centavos. No input is accepted by one side and refused by the other.
- **Don't assert:** —

#### TC-10-D13: A negative amount is refused on screen (v1.1 review)
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** Type "-1800" and "−1,800.00".
- **Expected:** The amount message "Enter the amount you paid, more than ₱0, with at most 2 decimal places"; nothing uploaded or saved (the minus sign `parsePesos()` allows for REQ-008 opening balances is not allowed here). **(v1.2)** "-1800" is now an r10 outline row; the wrapper of `parsePesoToCentavos()` refuses any sign. Layer kept.
- **Don't assert:** —

#### TC-10-D14: "1800,50" (a comma used as a decimal point) is refused, not read as another amount (v1.1 review)
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** Type "1800,50".
- **Expected:** The amount message (commas are only thousands separators in groups of three, TC-07's `parsePesos()` table); never read silently as ₱1,800.50 or ₱180,050.00.
- **Don't assert:** —

#### TC-10-D12: "₱100,000" typed with a sign and comma is accepted at the cap; "₱100,000.01" is refused (v1.1: G-7, decision 5)
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Expected:** "₱100,000" accepted as 10000000 centavos; "₱100,000.01" shows "That's more than ₱100,000.00. Check the amount, or pay at the admin office."
- **Don't assert:** —

## E. Date paid validation (Asia/Manila)

#### TC-10-E1: Today is accepted
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: controllable clock
- **Expected:** Dec 3, 2026 accepted when today is Dec 3, 2026 Manila.
- **Don't assert:** —

#### TC-10-E2: Tomorrow is refused as a future date
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: controllable clock
- **Expected:** Dec 4, 2026 shows "The date paid can't be in the future."
- **Don't assert:** —

#### TC-10-E3: Exactly 90 days back is accepted; 91 days back is refused
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: controllable clock
- **Setup:** Today Dec 3, 2026 (Manila).
- **Expected (v1.1: G-8, both ends inclusive):** Sep 4, 2026 (exactly 90 days back) accepted; Sep 3, 2026 (91 days back) shows "For payments older than 90 days, contact the treasurer."
- **Don't assert:** —

#### TC-10-E4: Just after Manila midnight, the new Manila day is "today" for the server too
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: controllable clock
- **Setup:** Dec 4, 2026 00:10 Manila (Dec 3, 16:10 UTC).
- **Action:** Submit with Date paid Dec 4, 2026.
- **Expected:** Accepted by the screen and by `submitPayment` (not refused as future by a UTC check).
- **Don't assert:** —

#### TC-10-E5: The submit function refuses future and too-old dates sent directly
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-CARLO, scripted. **Tags:** Provisional — SA-001 follow-up
- **Action:** Call with `datePaid` tomorrow (Manila), 91 days back, an invalid date ("2026-02-30"), and missing.
- **Expected:** All refused; nothing saved.
- **Don't assert:** —

#### TC-10-E6: A form opened before midnight and submitted after keeps a valid date
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: controllable clock
- **Setup:** Open the form Dec 3, 23:58 Manila (default Dec 3).
- **Action:** Submit at Dec 4, 00:01.
- **Expected:** Accepted; `datePaid` is Dec 3 as shown.
- **Don't assert:** —

#### TC-10-E7: The submit function accepts exactly 90 days back, in Manila dates (v1.1: G-8)
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** U-CARLO, scripted. **Tags:** Staging note: controllable clock · Provisional — SA-001 follow-up
- **Setup:** Dec 3, 2026 00:20 Manila (Dec 2 in UTC).
- **Action:** Call with `datePaid` 2026-09-04, then 2026-09-03.
- **Expected:** Sep 4 accepted; Sep 3 refused (the 90 days count back from the **Manila** date, not the UTC one).
- **Don't assert:** error codes.

#### TC-10-E8: The 90-day limit counts across the year end (v1.1: G-8)
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: controllable clock
- **Setup:** Today Jan 2, 2027 (Manila).
- **Expected:** Oct 4, 2026 (exactly 90 days back) accepted; Oct 3, 2026 shows "For payments older than 90 days, contact the treasurer."
- **Don't assert:** —

## F. Reference number format

#### TC-10-F1: Five characters are refused; six are accepted
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Expected:** "ZZ123" shows "Enter the reference number exactly as it appears on your confirmation (at least 6 characters)."; "ZZ1234" accepted.
- **Don't assert:** —

#### TC-10-F2: Forty characters are accepted; forty-one are refused
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Expected:** A 40-character alphanumeric reference accepted; 41 refused with the format message.
- **Don't assert:** —

#### TC-10-F3: Characters other than letters, numbers, spaces and dashes are refused
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** "4012/8832", "REF#12345", "4012.8832.19", "ñ12345", an emoji.
- **Expected:** Each shows the format message; nothing uploaded.
- **Don't assert:** —

#### TC-10-F4: A reference of 40 characters typed with spaces (44 typed) is accepted, on screen and by the server (v1.1: G-9)
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Action:** Type a 40-character alphanumeric reference with 4 spaces in it (44 typed) and submit.
- **Expected:** No format message; accepted by `submitPayment`; the length counted is the normalised one (40).
- **Don't assert:** —

#### TC-10-F5: A reference of only spaces and dashes is refused
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** "------" and "      ".
- **Expected:** Refused with the format message (screen) and by the server.
- **Don't assert:** —

#### TC-10-F6: The submit function refuses bad references sent directly, length checked first
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-CARLO, scripted. **Tags:** Provisional — SA-001 follow-up
- **Action:** Call with a 10,000-character reference, a 5-character one, one with "/" and a missing one.
- **Expected:** All refused; the 10,000-character call returns promptly (length checked before any pattern, no slow regex).
- **Don't assert:** exact timings.

#### TC-10-F7: Letters are accepted in a reference and the field allows them
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Expected:** "Reference number" has `inputmode="text"` (a phone shows a full keyboard); "GCASH-77ZZ01" is accepted.
- **Don't assert:** —

#### TC-10-F8: The reference field takes at most 60 typed characters (v1.1: G-9)
**Priority** P3 · **Type** Boundary · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** Type (and separately paste) 61 characters.
- **Expected:** The field holds the first 60; the 61st is not entered.
- **Don't assert:** whether the field shows a counter.

#### TC-10-F9: "40-12 88" (6 characters once spaces and dashes go) is accepted (v1.1: G-9)
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Expected:** No format message on screen; accepted by `submitPayment`; `refLast4` "1288".
- **Don't assert:** —

#### TC-10-F10: "40 12 8" and "12-3-45" (5 characters once spaces and dashes go) are refused (v1.1: G-9)
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Both show "Enter the reference number exactly as it appears on your confirmation (at least 6 characters)." though 7 characters were typed; the server refuses them too (F6 style call).
- **Don't assert:** —

#### TC-10-F11: 60 typed characters that normalise to 41 are refused (v1.1: G-9)
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** 41 alphanumerics with 19 spaces and dashes between them (60 typed).
- **Expected:** The format message shows; the server refuses the same.
- **Don't assert:** —

#### TC-10-F12: A reference over 60 typed characters can't be entered on screen, and the server answers a huge one promptly (v1.1: G-9; v1.1 review, NG-1 open)
**Priority** P3 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Homeowner (screen); U-CARLO, scripted (server). **Tags:** NG-1 · Provisional — SA-001 follow-up
- **Action:** On screen, paste 61+ characters (F8 shows the cap). Scripted: call `submitPayment` with 10,000 dashes around a valid 13-character reference, and with 61 typed characters that normalise to 40.
- **Expected (what both views agree on):** the screen can't send more than 60 typed characters; both scripted calls return promptly, with no slow pattern matching (S8786), and nothing is saved twice. Whether they are accepted is recorded, not asserted: Sol Arch says both are refused (raw length over 60, checked before normalising); the QA reading of G-9 says both are accepted (13 and 40 characters after normalising). NG-1.
- **Don't assert:** the outcome of the 61-typed call until NG-1 is answered; exact timings.

## G. Screenshot

#### TC-10-G1: Submitting without a screenshot shows the message and keeps the typing
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "Attach the screenshot of your payment confirmation" under the attach field; amount, reference and date still filled; nothing saved.
- **Don't assert:** —

#### TC-10-G2: A PDF is refused before upload
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** Attach IMG-PDF.
- **Expected:** "Attach a photo or screenshot (JPG or PNG)."; no Storage request is made.
- **Don't assert:** —

#### TC-10-G3: An image over 15 MB is refused before upload
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** Attach IMG-BIG (15.1 MB).
- **Expected:** "That image is too large. Take a screenshot instead of a photo."; no Storage request.
- **Don't assert:** —

#### TC-10-G4: An image of exactly 15,728,640 bytes is accepted and compressed (v1.1: G-6)
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Action:** Attach IMG-15 and submit.
- **Expected:** No size message; the uploaded object is a JPEG ≤ 5,242,880 bytes (the size check is on the phone, before compression).
- **Don't assert:** the compressed size.

#### TC-10-G5: An image the browser can't decode is refused with the screenshot advice
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: desktop Chrome with IMG-HEIC; also IMG-BROKEN
- **Expected:** "We can't read this image type. Take a screenshot of your confirmation and attach that."; nothing uploaded; the raw file is never sent.
- **Don't assert:** —

#### TC-10-G6: An iPhone screenshot or photo attaches and uploads as JPEG
**Priority** P1 · **Type** Responsive · **Layer** Manual (staging) · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: real iPhone, Safari and Chrome; a HEIC photo from the library and a PNG screenshot · Assumption: iOS hands the page a JPEG for `accept="image/*"` (Sol Arch: uncertain)
- **Expected:** Either the image uploads as JPEG, or the G5 message shows. Never a raw HEIC upload and never a silent failure. Record which happens per browser.
- **Don't assert:** which of the two (assumption).

#### TC-10-G7: An Android screenshot attaches and uploads
**Priority** P2 · **Type** Responsive · **Layer** Manual (staging) · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: real Android, Chrome
- **Expected:** Uploads as JPEG; the thumbnail and file name show before submit.
- **Don't assert:** —

#### TC-10-G8: The upload is a JPEG of at most 1,000 px and 5 MB, with the uploader's uid
**Priority** P1 · **Type** Data integrity · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** Provisional — SA-001 follow-up
- **Setup:** Attach IMG-OK (1,200 × 2,400 PNG).
- **Expected:** `proofs/HH-P/{paymentId}.jpg` exists with `contentType` `image/jpeg`, longest side ≤ 1,000 px, size ≤ 5 MB, `metadata.uploaderUid` = U-CARLO's uid; `paymentPrivate.proofPath` matches.
- **Don't assert:** exact byte size or JPEG quality.

#### TC-10-G9: Cancelling the file picker keeps the chosen screenshot
**Priority** P3 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** A screenshot attached.
- **Action:** Press "Change screenshot", then cancel the picker.
- **Expected:** The earlier screenshot is still attached (name and thumbnail).
- **Don't assert:** —

#### TC-10-G10: Upload progress shows on the button
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: throttled network
- **Expected:** The button reads "Uploading screenshot… {n}%" with n rising, then "Saving…", then the toast.
- **Don't assert:** the percentages seen.

#### TC-10-G11: An image of 15,728,641 bytes is refused before upload (v1.1: G-6)
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** Attach IMG-15P1.
- **Expected:** "That image is too large. Take a screenshot instead of a photo."; no Storage request; amount, reference and date kept.
- **Don't assert:** —

## H. Double submit, network and retries

#### TC-10-H1: Pressing "Submit for approval" twice creates one payment
**Priority** P1 · **Type** Concurrency · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Action:** Double-tap "Submit for approval".
- **Expected:** Exactly one payment, one reservation, one notification per treasurer; one toast.
- **Don't assert:** —

#### TC-10-H2: The button reads "Saving…" and is disabled until the save finishes
**Priority** P1 · **Type** UI/UX · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: slow function
- **Expected:** While in flight the button is disabled and reads "Saving…" (after any upload progress); enabled again after an error.
- **Don't assert:** —

#### TC-10-H3: Going offline during upload shows the offline message, keeps details and saves nothing
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: network cut mid-upload · Assumption: the Storage SDK reports the failure rather than retrying silently
- **Expected:** "You're offline. Your details are kept. Press Submit again when you're back online."; amount, reference, date and screenshot kept; no `payments` document.
- **Don't assert:** whether a partial Storage object exists (cleaned up by S3/S4).

#### TC-10-H4: A saved payment whose reply was lost returns success on retry, not "already submitted"
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** Staging note: drop the callable's response after commit
- **Action:** Press "Submit for approval" again (same payment id).
- **Expected:** "Payment submitted for checking. We'll notify you when the treasurer has checked it."; exactly one payment; no second notification; `pendingCentavos` rose once; **(v1.1)** the existing payment is unchanged, including `updatedAt`.
- **Don't assert:** —

#### TC-10-H5: Submitting again once back online creates exactly one payment
**Priority** P1 · **Type** Concurrency · **Layer** UI · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: as H3
- **Action:** After H3, reconnect and press "Submit for approval".
- **Expected:** Exactly one payment; one screenshot object referenced by it.
- **Don't assert:** —

#### TC-10-H6: Switching to the e-wallet app and back keeps amount, reference and date, even if the tab was unloaded (v1.1: G-10)
**Priority** P1 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** Staging note: real phone; force the tab to unload (or reload the tab in the emulator to simulate it)
- **Action:** Type amount 1800, reference REF-1, date Dec 2, 2026, attach IMG-OK; then reload the page by each route: **(a)** switch to another app and return so the page reloads; **(b)** (v1.1 review, merged from M3) an explicit reload (F5 / pull-to-refresh).
- **Expected:** In both, the page loads on Dues & Payments with amount, reference and date filled with what was typed; the screenshot is not attached (a file can't be kept; the H10 line shows); no payment exists.
- **Don't assert:** whether the tab was actually unloaded on a given phone (OS behaviour, an assumption).

#### TC-10-H7: A retry with the same payment id by a different person is refused
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-CARLO-2, scripted. **Tags:** Provisional — SA-001 follow-up
- **Setup:** U-CARLO's payment id P exists.
- **Action:** U-CARLO-2 calls `submitPayment` with id P and a different reference.
- **Expected:** Refused; P unchanged (create-only; "same id by the same person" is the only success path).
- **Don't assert:** —

#### TC-10-H8: A retry with the same id but changed details does not change the saved payment
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** U-CARLO, scripted. **Tags:** Provisional — SA-001 follow-up
- **Action:** Call again with id P and a different amount.
- **Expected:** The stored amount is unchanged; the response is the existing payment or a refusal, never an overwrite.
- **Don't assert:** which response.

#### TC-10-H9: A server error says nothing was saved and keeps the typing
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: function forced to fail
- **Expected:** "We couldn't submit your payment. Nothing was saved. Try again."; all fields kept; no payment exists.
- **Don't assert:** —

#### TC-10-H10: After a reload with a draft, "Proof of payment" asks for the screenshot again (v1.1: G-10)
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Setup:** As H6 (amount, reference, date typed; screenshot attached; page reloaded).
- **Expected:** Under "Proof of payment" the page reads "We kept what you typed. Attach the screenshot again."; the attach button reads "Attach screenshot" (not "Change screenshot"). Pressing "Submit for approval" now shows "Attach the screenshot of your payment confirmation".
- **Don't assert:** —

#### TC-10-H11: After a successful submit, a reload shows a fresh form (draft cleared) (v1.1: G-10)
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Action:** Submit successfully (B1), then reload.
- **Expected:** Reference empty; amount re-pre-filled from the new balance and awaiting (A-block rule), date today; no "We kept what you typed" line; `sessionStorage` holds no draft.
- **Don't assert:** the storage key's name.

#### TC-10-H12: Closing the tab discards the draft (v1.1: G-10)
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** Type amount, reference and date; close the tab; open the portal in a new tab and go to Dues & Payments.
- **Expected:** A fresh form: reference empty, amount pre-filled, no "We kept what you typed" line.
- **Don't assert:** —

#### TC-10-H13: A draft in one tab doesn't appear in another tab (v1.1: G-10)
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: two tabs, same account
- **Action:** Type a reference in tab 1; open Dues & Payments in tab 2.
- **Expected:** Tab 2's reference is empty and shows no "We kept what you typed" line.
- **Don't assert:** —

#### TC-10-H14: Signing out leaves no draft for the next person on a shared phone (v1.1: G-10)
**Priority** P1 · **Type** Security (privacy) · **Layer** UI · **Writes** No
**Role:** U-CARLO, then U-MARIA in the same tab. **Tags:** —
- **Action:** U-CARLO types REF-1 and an amount, signs out (leaving Dues & Payments); U-MARIA signs in in the same tab and opens Dues & Payments.
- **Expected:** U-MARIA's form shows none of U-CARLO's typing; `sessionStorage` holds no draft with REF-1.
- **Don't assert:** —

#### TC-10-H15: A same-id retry after the payment was approved returns the existing payment (v1.1 review)
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** U-CARLO, scripted retry. **Tags:** Provisional — SA-001 follow-up · Staging note: reply dropped, then S-TREAS approves (REQ-012) before the retry
- **Action:** U-CARLO calls `submitPayment` again with the same payment id P and the same details.
- **Expected:** The call succeeds returning payment P (status `approved`); no second payment, reservation, notification or `pendingCentavos` change; P unchanged, including `updatedAt` and `orNo`.
- **Don't assert:** the screen copy (NG-4).

#### TC-10-H16: A same-id retry after the payment was rejected returns that payment and creates no new one (v1.1 review)
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** U-CARLO, scripted retry. **Tags:** Provisional — SA-001 follow-up · NG-4
- **Setup:** P submitted with REF-1; reply dropped; S-TREAS rejects P (REQ-012), which deletes the REF-1 reservation.
- **Action:** U-CARLO retries with id P.
- **Expected:** Payment P (status `rejected`) is returned; no new payment; **no new `paymentRefs/4012883219554`** (the retry doesn't re-reserve the freed reference); `pendingCentavos` unchanged by the retry; no notification.
- **Don't assert:** what the screen says (a "submitted for checking" toast would be wrong for a rejected payment; NG-4).

#### TC-10-H17: A same-id retry after the payment was voided returns that payment and creates no new one (v1.1 review)
**Priority** P3 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** U-CARLO, scripted retry. **Tags:** Provisional — SA-001 follow-up · NG-4
- **Setup:** P approved, then voided (REQ-014) before the retry.
- **Expected:** Payment P (status `void`) is returned; nothing created or changed; the reservation still points at P.
- **Don't assert:** the screen copy (NG-4).

#### TC-10-H18: A same-id retry by a submitter removed since the save returns that payment and creates no new one (v1.1 review)
**Priority** P3 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** U-ANA, scripted retry. **Tags:** Provisional — SA-001 follow-up · NG-4 · Staging note: removal (either path) between the save and the retry
- **Setup:** U-ANA's payment P for HH-A saved, reply dropped; S-ADMIN removes her.
- **Expected:** Payment P is returned (Sol Arch: the same-id check comes first); no new payment, notification or audit entry; P unchanged. The response carries none of `paymentPrivate`'s fields (full reference, proof path, `receivedFromName`), which she may no longer read (K10).
- **Don't assert:** the screen copy (NG-4).

## I. Stale state while the form is open

#### TC-10-I1: A lot deactivated after the form opened is refused
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-DORA). **Tags:** ~~NG-5 (set-up only)~~ **v1.2: NG-5 answered** by REQ-010 r10 decision 10: the scenario stays as a server guard for legacy or seeded data only; Layer kept · Staging note: HH-D set inactive by the Admin SDK
- **Setup:** U-DORA opens the form; HH-D is set inactive with U-DORA still linked. **(v1.1 review)** The app can't make this shape (REQ-004 decision 9 (c) refuses deactivation while anyone is linked), so it is seeded; whether REQ-010's scenario is still reachable is NG-5. The server check stays worth proving as a guard.
- **Action:** U-DORA submits.
- **Expected:** "This lot is no longer active. Contact the admin office."; nothing saved; the uploaded screenshot is deleted on the refusal path or by the daily job.
- **Don't assert:** which clean-up removes it.

#### TC-10-I2: A member removed after the form opened sees "You're no longer linked to this lot…"
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** U-ANA (screen); Admin office removes her from HH-A. **Tags:** Run per removal path ("Remove", "Change of owner")
- **Setup:** U-ANA opens the form; S-ADMIN removes her (REQ-004), by each path in turn.
- **Action:** U-ANA submits.
- **Expected (v1.1: G-11):** "You're no longer linked to this lot, so this payment wasn't submitted. Contact the admin office." (not the inactive-lot or generic error message).
- **Don't assert:** the data side (v1.1 review split: I10 function refusal, I11 Storage upload refusal).

#### TC-10-I3: A form opened before the QR was replaced records the QR it showed
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO); Treasurer replaces the QR. **Tags:** Staging note: two sessions · Provisional — SA-001 follow-up
- **Setup:** U-CARLO opens the form; S-TREAS replaces the QR on Dec 2, 2026 (REQ-007).
- **Action:** U-CARLO submits.
- **Expected:** `qrUploadId` is the old QR's id; the treasurer's Approvals shows "Paid using the QR code replaced on Dec 2, 2026" (REQ-012).
- **Don't assert:** whether the homeowner's form is told of the new QR (not specified).

#### TC-10-I4: A form opened after the replacement shows no "replaced" line to the treasurer
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner; Treasurer. **Tags:** —
- **Expected:** `qrUploadId` is the current QR; the review shows no "Paid using the QR code replaced…" line.
- **Don't assert:** —

#### TC-10-I5: A QR configuration missing at submit is refused with its own message (v1.1: G-12)
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner (U-CARLO). **Tags:** Staging note: `config/payment.qrUploadId` removed by the Admin SDK after the form opened (REQ-007 has no "remove QR" action)
- **Action:** Press "Submit for approval" with a complete form.
- **Expected:** "Online payment isn't set up right now. Nothing was saved. Pay at the admin office, or try again later."; no payment, reservation, notification or `pendingCentavos` change; the uploaded screenshot is removed on the refusal path or by the daily job.
- **Don't assert:** which clean-up removes the screenshot.

#### TC-10-I6: The owner on file is copied at submission even if it changes before approval
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Homeowner; Admin office edits the owner name. **Tags:** —
- **Setup:** HH-A owner on file "ZZ Ana Reyes"; U-ANA submits.
- **Action:** S-ADMIN changes the owner on file to "ZZ Ben Torres".
- **Expected:** `paymentPrivate.receivedFromName` still "ZZ Ana Reyes" (TC-12 checks the receipt).
- **Don't assert:** —

#### TC-10-I7: The submit function refuses when `config/payment.qrUploadId` is missing (v1.1: G-12)
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** U-CARLO, scripted. **Tags:** Provisional — SA-001 follow-up
- **Setup:** `config/payment` exists without `qrUploadId`.
- **Action:** Call `submitPayment` with valid fields and a `qrUploadId` the client remembers from before.
- **Expected:** Refused; nothing saved (a stale client-sent id does not stand in for the missing configuration).
- **Don't assert:** error codes.

#### TC-10-I8: Refusals for "no longer linked" and "QR missing" keep what was typed (v1.1: G-11, G-12)
**Priority** P3 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** As I2, then as I5.
- **Expected:** After each message, amount, reference, date and the attached screenshot are still shown; "Submit for approval" is enabled again.
- **Don't assert:** —

#### TC-10-I9: A removed member's uploaded screenshot doesn't stay behind (v1.1: G-11)
**Priority** P3 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (Storage check after I2, where the upload finished before the removal). **Tags:** Staging note: removal timed between upload and submit
- **Expected:** The `proofs/HH-A/{paymentId}.jpg` object is deleted on the refusal path or by the next daily job (no `payments/{id}` exists).
- **Don't assert:** which clean-up removes it.

#### TC-10-I10: `submitPayment` refuses a member removed after the form opened and saves nothing (v1.1 review, split from I2)
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-ANA, scripted (or captured from I2). **Tags:** Run per removal path ("Remove", "Change of owner")
- **Setup:** U-ANA's screenshot uploaded while she was a member; then removed.
- **Action:** Call `submitPayment` with valid fields and a new payment id.
- **Expected:** Refused by the membership re-check in the transaction; no payment, `paymentPrivate`, reservation, notification, audit entry or `pendingCentavos` change.
- **Don't assert:** error codes.

#### TC-10-I11: Storage refuses a new upload by a member removed after the form opened (v1.1 review, split from I2)
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-ANA, scripted upload. **Tags:** Run per removal path ("Remove", "Change of owner") · Provisional — SA-001 follow-up
- **Action:** After the removal, upload a valid JPEG with her own `uploaderUid` to `proofs/HH-A/{newId}.jpg`.
- **Expected:** Refused (the create rule needs a current membership).
- **Don't assert:** —

## J. Roles and rules

All J cases assert the refusal explicitly.

#### TC-10-J1: A homeowner of another lot can't submit for this lot
**Priority** P1 · **Type** Security (cross-household) · **Layer** API · **Writes** Yes
**Role:** U-MARIA (HH-M only), scripted. **Tags:** —
- **Action:** Call `submitPayment` with `householdId` HH-P.
- **Expected:** Refused; nothing saved for HH-P.
- **Don't assert:** —

#### TC-10-J2: Storage refuses an upload to another lot's proof folder
**Priority** P1 · **Type** Security (cross-household) · **Layer** API · **Writes** Yes
**Role:** U-MARIA. **Tags:** Provisional — SA-001 follow-up
- **Action:** Upload a JPEG to `proofs/HH-P/{newId}.jpg` with her own uid in metadata.
- **Expected:** Refused.
- **Don't assert:** —

#### TC-10-J3: A treasurer who isn't a member can't submit for the lot
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-TREAS, scripted. **Tags:** —
- **Expected:** `submitPayment` for HH-P refused; nothing saved.
- **Don't assert:** the screen (v1.1 review split: "no form in staff views" is M4).

#### TC-10-J4: Admin office, board and guard can't submit
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-ADMIN, S-BOARD, S-GUARD, scripted. **Tags:** —
- **Expected:** Each `submitPayment` call refused; no Storage upload allowed to any `proofs/` path.
- **Don't assert:** —

#### TC-10-J5: Signed-out and no-household callers can't submit or upload
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Anonymous; U-STRANGER. **Tags:** —
- **Expected:** Calls and uploads refused.
- **Don't assert:** —

#### TC-10-J6: No client can read or write reference reservations
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-CARLO, S-TREAS. **Tags:** Provisional — SA-001 follow-up
- **Action:** Get `paymentRefs/4012883219554`; list `paymentRefs`; create or delete one.
- **Expected:** All refused (otherwise anyone could test whether a reference exists).
- **Don't assert:** —

#### TC-10-J7: No client can create or change a payment or its details
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-CARLO, S-TREAS, S-ADMIN. **Tags:** Provisional — SA-001 follow-up
- **Action:** Create `payments/{id}`; update an existing payment's `status` to `approved` or `amountCentavos`; write `paymentPrivate/{id}`; change `households/HH-P.pendingCentavos`.
- **Expected:** All refused; values unchanged.
- **Don't assert:** —

#### TC-10-J8: Storage refuses overwriting or deleting a screenshot, even by its uploader
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-CARLO. **Tags:** Provisional — SA-001 follow-up
- **Action:** Upload again to his existing `proofs/HH-P/{id}.jpg`; delete it; **(v1.1 review)** call `updateMetadata` on it (for example changing `uploaderUid` to U-CARLO-2's uid, or adding a field).
- **Expected:** All three refused; original object and metadata unchanged.
- **Don't assert:** —

#### TC-10-J9: The submit function refuses any kind other than dues in R1
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** U-CARLO, scripted. **Tags:** —
- **Action:** Call with `kind` `amenityFee`, `""`, `"DUES"` and an unknown value.
- **Expected:** All refused; nothing saved. A call without `kind` either defaults to `dues` or is refused (record which).
- **Don't assert:** the no-kind outcome.

#### TC-10-J10: Storage refuses an upload with someone else's uid, a non-JPEG type or over 5 MB
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-CARLO. **Tags:** Provisional — SA-001 follow-up
- **Action:** Upload to `proofs/HH-P/{newId}.jpg` with `uploaderUid` = U-CARLO-2; with `contentType` `image/png`; with a 5.1 MB JPEG; **(v1.1 review)** with no `uploaderUid` metadata at all.
- **Expected:** All four refused.
- **Don't assert:** —

#### TC-10-J11: A treasurer who is also a homeowner isn't notified of her own payment; the other treasurers are (v1.1: G-13)
**Priority** P2 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-TREAS-HO in "My household"; S-TREAS, S-TREAS-2 read their bells. **Tags:** —
- **Action:** S-TREAS-HO submits ₱1,800.00 for HH-F (Blk 2 Lot 10).
- **Expected:** Accepted as pending. S-TREAS and S-TREAS-2 each have exactly one "Blk 2 Lot 10 submitted a payment of ₱1,800.00."; there is **no** `paysub_{paymentId}_{S-TREAS-HO uid}` document.
- **Don't assert:** —

#### TC-10-J12: A removed treasurer gets no submission notification
**Priority** P2 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-TREAS-REMOVED. **Tags:** —
- **Setup:** Role removed (REQ-002) before U-CARLO submits.
- **Expected:** No `paysub_…_{S-TREAS-REMOVED uid}` document; the remaining treasurers get theirs.
- **Don't assert:** —

#### TC-10-J13: Storage accepts a 5,242,880-byte JPEG and refuses 5,242,881 bytes (v1.1: G-6)
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** U-CARLO. **Tags:** Provisional — SA-001 follow-up
- **Action:** Upload directly to two new `proofs/HH-P/{newId}.jpg` paths, `image/jpeg`, own `uploaderUid`: one of exactly 5,242,880 bytes, one of 5,242,881.
- **Expected:** The first is stored; the second is refused.
- **Don't assert:** —

#### TC-10-J14: The only treasurer submitting for her own lot is accepted, notifies nobody, and waits (v1.1: G-13, REQ-012 decision 7)
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** S-TREAS-HO under TREAS-SOLO. **Tags:** —
- **Action:** S-TREAS-HO submits for HH-F.
- **Expected:** Accepted as "Pending approval"; no `paysub_{paymentId}_*` document exists at all; the submission is logged (B9 style). The payment waits for a second treasurer (REQ-012 decision 7; TC-12 covers the approval side).
- **Don't assert:** anything about board notifications (not in REQ-010).

#### TC-10-J15: `submitPayment` builds and checks the screenshot path itself (v1.1 review, Sol Arch)
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-CARLO, scripted. **Tags:** Provisional — SA-001 follow-up (SA-001 Flow 1: the function builds `proofs/{householdId}/{paymentId}.jpg` and checks the object exists)
- **Setup:** U-CARLO-2 has uploaded `proofs/HH-P/{P2}.jpg`; U-MARIA has uploaded `proofs/HH-M/{PM}.jpg`; U-CARLO has uploaded nothing for id P9.
- **Action:** U-CARLO calls `submitPayment` with valid fields and, in turn: **(a)** a `proofPath` (or id) naming `proofs/HH-P/{P2}.jpg` (another payment's object); **(b)** naming `proofs/HH-M/{PM}.jpg` (another household's); **(c)** payment id P9, whose object doesn't exist; **(d)** id P2, whose object's `uploaderUid` is U-CARLO-2, not the caller; **(e)** a payment id containing `/`, one containing `..`, and one longer than the allowed id length.
- **Expected:** Every call refused; no payment, `paymentPrivate`, reservation, notification, audit entry or `pendingCentavos` change; no existing object is moved, overwritten or deleted. Any client-sent path is ignored or refused; the stored `proofPath` of a later valid call is always `proofs/{caller's householdId}/{that payment id}.jpg`.
- **Don't assert:** error codes; the maximum id length (the design's value).

## K. Screenshot and detail privacy (decision 3 (b))

**(v1.1 review)** K1–K4 carry *Provisional — SA-001 follow-up*: SA-001 §4.3 still lets "that household, admin, treasurer" read screenshots; REQ-010 r6 / r8 narrowed it to the uploader (while a member) and treasurer-role holders.

#### TC-10-K1: Storage allows the uploader to read his own screenshot while he is linked (v1.1: G-3, r8)
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-BEN (uploader, current member of HH-A), scripted read. **Tags:** Provisional — SA-001 follow-up · **Working default (Q24): confirm with DPO** (r10 decision 11)
- **Expected:** Storage allows U-BEN to read his `proofs/HH-A/{id}.jpg`. No R1 screen shows it to him (decision 8; K11 proves the absence).
- **Don't assert:** any UI path to the file.

#### TC-10-K2: Any treasurer-role holder can open the screenshot
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** S-TREAS, S-TREAS-2. **Tags:** Provisional — SA-001 follow-up · **Working default (Q24): confirm with DPO** (r10 decision 11; claim **and** `staff/{uid}`, should-fix 3: the mismatch cases are K17)
- **Expected:** Both can read it.
- **Don't assert:** —

#### TC-10-K3: Storage refuses another household member's read of the screenshot
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-BEN-2 (spouse), scripted read. **Tags:** Provisional — SA-001 follow-up · **Working default (Q24): confirm with DPO** (r10 `@r10-new` "Screenshot access follows the stricter rule"; same test as TC-12-B17, Q24)
- **Expected:** Storage refuses her read of U-BEN's `proofs/HH-A/{id}.jpg`, though she is a current member.
- **Don't assert:** the screen (v1.1 review split: K20).

#### TC-10-K4: Admin office, board and guard can't open the screenshot
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** S-ADMIN, S-BOARD, S-GUARD. **Tags:** Provisional — SA-001 follow-up · **Working default (Q24): confirm with DPO** (r10 decision 11)
- **Expected:** No screenshot shown to S-ADMIN on any payment view; Storage refuses all three.
- **Don't assert:** —

#### TC-10-K5: Payment details are readable by the submitter (while a member) and staff only
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-BEN, U-BEN-2, S-TREAS, S-ADMIN, S-BOARD, S-GUARD. **Tags:** Provisional — SA-001 follow-up
- **Action:** Read `paymentPrivate/{id}` of U-BEN's payment.
- **Expected:** Allowed for U-BEN (a current member of HH-A, **v1.1: r8**), S-TREAS, S-ADMIN; refused for U-BEN-2, S-BOARD and **(v1.1 review)** S-GUARD. The removed-submitter row is K10.
- **Don't assert:** —

#### TC-10-K6: Other members never see the full reference number
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-BEN-2. **Tags:** —
- **Expected:** Every screen shows "ref …{last 4}" only; the full reference does not appear in any response she can read.
- **Don't assert:** —

#### TC-10-K7: A new owner can't open the previous owner's screenshot
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-BEN after the sale. **Tags:** Pending DPO — decision 3 (v1.1: was *Blocked — DPO*)
- **Setup:** U-ANA uploaded a screenshot for HH-A on Nov 25, 2026; she was removed Dec 10; U-BEN linked Dec 12.
- **Expected:** Storage refuses U-BEN's read of U-ANA's file; `paymentPrivate` of that payment refused (statement rows: TC-09-E5).
- **Don't assert:** —

#### ~~TC-10-K8: A removed owner keeps access to her own screenshot~~ — Retired in v1.1
**Priority** P2 · **Type** Security (privacy) · **Layer** TBD — QE · **Writes** No
**Retired in v1.1:** contradicted by REQ-010 r8 (G-14, TC-04-L5, S3 BA TC-13 G-8): "a removed owner keeps own screenshots" is dropped; a removed person loses access to her own screenshots and payment details. Replaced by K9 (Storage refuses) and K10 (Firestore refuses).

#### TC-10-K9: Storage refuses a removed person's read of her own screenshot (v1.1: G-14)
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-ANA after removal from HH-A, scripted read. **Tags:** Provisional — SA-001 follow-up · **Working default (Q24): confirm with DPO** (review PB-11) · Run per removal path ("Remove", "Change of owner")
- **Setup:** U-ANA uploaded `proofs/HH-A/{id}.jpg` (metadata `uploaderUid` = U-ANA) on Nov 25, 2026; S-ADMIN removed her Dec 10, by each path in turn.
- **Action:** Read the object with U-ANA's token (the path is known).
- **Expected:** Refused, although `uploaderUid` still matches; the same read before the removal was allowed (control).
- **Don't assert:** the error code.

#### TC-10-K10: Firestore refuses a removed submitter's read of her payment details (v1.1: G-14, r8)
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-ANA after removal, scripted read. **Tags:** Provisional — SA-001 follow-up · **Working default (Q24): confirm with DPO** (review PB-11) · Run per removal path ("Remove", "Change of owner")
- **Setup:** As K9.
- **Action:** Get `paymentPrivate/{id}` of her payment; **(v1.1 review)** get `payments/{id}` (the summary).
- **Expected:** Both refused: `paymentPrivate` although `submittedBy` equals her uid (the rule also needs `members/HH-A_{U-ANA uid}`); the summary because she is no longer a member.
- **Don't assert:** —

#### TC-10-K11: The submitter's own rows show "ref …{last 4}" with no details link or screenshot (v1.1: decision 8)
**Priority** P1 · **Type** Security (privacy) · **Layer** UI · **Writes** No
**Role:** U-CARLO (the submitter). **Tags:** —
- **Setup:** U-CARLO's pending payment with REF-1 and IMG-OK.
- **Expected:** His row reads "Dec 3, 2026 · ₱1,800.00 · ref …9554 · Pending approval", the same as U-CARLO-2 sees; no "Details", "View screenshot" or full reference ("4012883219554" or as typed) appears anywhere on Dues & Payments or the dashboard.
- **Don't assert:** —

#### TC-10-K12: The treasurer can still read a screenshot and details whose uploader was since removed (v1.1: r8 regression)
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** S-TREAS (not a member of HH-A). **Tags:** Provisional — SA-001 follow-up
- **Setup:** As K9 (U-ANA's pending payment; U-ANA removed).
- **Expected:** Storage allows S-TREAS's read of `proofs/HH-A/{id}.jpg`; `paymentPrivate/{id}` readable; the treasurer's review shows the screenshot (REQ-012). The r8 membership condition applies to the uploader branch only.
- **Don't assert:** the review layout (TC-12).

#### TC-10-K13: A new owner can read a pre-join payment's summary fields through the SDK, as accepted (v1.1: decision 7)
**Priority** P2 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-BEN after the sale, scripted read. **Tags:** Pending DPO — decision 7 · Provisional — SA-001 follow-up
- **Setup:** As K7; U-ANA's Nov 25 payment, plus a second pre-join HH-A payment rejected with reason "Amount doesn't match".
- **Action:** Get both `payments/{id}` documents with U-BEN's token.
- **Expected:** Allowed: each returns the summary, including `refLast4`, `submittedBy` (U-ANA's uid) and, on the rejected one, `reason`. Neither returns a full reference, proof path or name. The screen still shows "Made before you joined" with no reference ending (TC-09-E5).
- **Don't assert:** — (if the DPO does not confirm decision 7, this case flips to "fields not returned" and is rewritten)

#### TC-10-K14: A later member can't turn `submittedBy` into a person (v1.1: decision 7)
**Priority** P2 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-BEN after the sale, scripted read. **Tags:** Pending DPO — decision 7
- **Action:** Get `users/{U-ANA uid}` and `staff/{U-ANA uid}`, and query `members` for that uid.
- **Expected:** All refused or empty; no name, email or phone for the uid is returned (decision 7's reason for accepting the uid).
- **Don't assert:** —

#### TC-10-K15: A rejection reason is on the payment summary and every current member can read it (v1.1: r8)
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-TREAS rejects (REQ-012); U-CARLO-2 reads. **Tags:** Provisional — SA-001 follow-up
- **Setup:** U-CARLO's pending payment; S-TREAS rejects it with reason "Amount doesn't match".
- **Expected:** `payments/{id}.reason` = "Amount doesn't match" and `updatedAt` is later than at submission; `paymentPrivate/{id}` has no reason; U-CARLO-2 (not the submitter) can read the summary including the reason.
- **Don't assert:** how the reason is shown on screen (TC-12).

#### TC-10-K16: A removed uploader who is linked again to the same lot can read her screenshot again (rule as written) (v1.1: r8)
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** U-ANA: removed Dec 10, invited and linked again to HH-A Dec 20 (REQ-004). **Tags:** Provisional — SA-001 follow-up · **Working default (Q24): confirm with DPO** (review PB-11)
- **Action:** Read her own `proofs/HH-A/{id}.jpg` and `paymentPrivate/{id}` after re-linking.
- **Expected:** Both allowed (uploader / submitter and a current member). No screen shows them (decision 8).
- **Don't assert:** how the statement labels that payment for her (TC-09).

#### TC-10-K17: A treasurer token that no longer matches `staff/{uid}` is refused screenshot and details reads (v1.1 review, L-004, SA-001 §8.1, R-17)
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** S-TREAS-REMOVED and two seeded staff accounts, scripted reads. **Tags:** Provisional — SA-001 follow-up · **v1.2:** now written into REQ-010 r10's Storage rule (Sol Arch should-fix 3: claim **and** `staff/{uid}` role); expected unchanged, Layer kept · **Working default (Q24): confirm with DPO** · Staging note: tokens minted and records seeded by the Admin SDK
- **Setup:** U-CARLO's payment P with a screenshot. Three callers, each with a still-valid ID token: **(a)** S-TREAS-REMOVED, whose `staff/{uid}` was deleted after her token (claim `treasurer`) was issued; **(b)** a staff account whose claim says `treasurer` while `staff/{uid}` holds `admin`; **(c)** a staff account whose `staff/{uid}` says `treasurer` but whose token has no role claim.
- **Action:** Each reads `proofs/HH-P/{P}.jpg` and `paymentPrivate/{P}`.
- **Expected:** All six reads (two per caller) refused: the treasurer branch needs the claim **and** `staff/{uid}` to say `treasurer` (SA-001 §8.1). Control: S-TREAS (claim and record agree) is allowed both.
- **Don't assert:** error codes.

#### TC-10-K18: The board can't read the payment summary (v1.1 review)
**Priority** P2 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** S-BOARD, scripted read. **Tags:** Provisional — SA-001 follow-up
- **Action:** Get `payments/{P}`; query `payments` where `householdId == HH-P`.
- **Expected:** Both refused (REQ-010 Data changes: summary readers are members of the household, treasurer and admin office). If REQ-012 / REQ-020 later grant the board a read, this case is revised there.
- **Don't assert:** —

#### TC-10-K19: A member of an inactive lot keeps her own reads (rule as written) (v1.1 review)
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** No
**Role:** U-DORA, scripted reads. **Tags:** ~~NG-5~~ **v1.2: unblocked (Q22)**: REQ-010 r10 decision 10 and `@r10-new` "Members of an inactive lot keep reading their own payments" ("Firestore allows his read"); expected unchanged, Layer kept · Staging note: HH-D set inactive by the Admin SDK with U-DORA linked (the app can't make this shape)
- **Setup:** U-DORA's pending payment P with a screenshot, then HH-D set inactive.
- **Action:** Read `payments/{P}`, `paymentPrivate/{P}` and `proofs/HH-D/{P}.jpg`.
- **Expected:** All three allowed (membership exists; no rule checks `active` on reads). Submitting is refused (I1).
- **Don't assert:** any screen (K21).

#### TC-10-K21: A member of an inactive lot sees Dues & Payments load as usual
**Priority** P2 · **Type** Back-compat · **Layer** TBD — QE · **Writes** No
**Role:** U-DORA. **Tags:** v1.2 new · REQ-010 r10 `@r10-new` "Members of an inactive lot keep reading their own payments" ("his payment list and statement load as usual") · Staging note: as K19
- **Action:** U-DORA opens Dues & Payments.
- **Expected:** Her payment list (P "Pending approval") and statement load with no error or empty-state message.
- **Don't assert:** any "inactive" notice (none is specified; decision 9 (a)'s read-only notice was not chosen). The refusal on submit is I1.

#### TC-10-K22: The go-live check lists inactive households that still have members
**Priority** P2 · **Type** Data integrity · **Layer** TBD — QE · **Writes** No
**Role:** Developer (DEV-1, emulator only). **Tags:** v1.2 new · REQ-010 r10 rule "Inactive lot (Q22, decision 10)": go-live checklist script, run beside REQ-008's go-live script · Staging note: Admin SDK · **Keeper** (review PA-5, fix plan): TC-04-J33 retires to this case and brings TC-04 NG-16 · **v1.2 review (SA-13, answer 6): pending gap NG-8**: the check counts `members` documents, never `memberCount`
- **Setup:** (a) Fixture set with HH-D seeded inactive with U-DORA linked. (b) The same set without HH-D's seeded shape. **(c) Stale count:** HH-D seeded inactive with `memberCount` 0 and one `members/HH-D_{U-DORA uid}` document. **(d) Mismatch on an active lot:** HH-P with `memberCount` 1 and two `members` documents.
- **Action:** Run the check script.
- **Expected:** (a) Lists HH-D (Blk 7 Lot 1) only. (b) Lists none. (c) Lists HH-D (the real count, 1, is used). (d) Reports HH-P's `memberCount` mismatch (1 stored, 2 counted); HH-P is not listed as an inactive lot with members. It writes nothing. Control: a check that reads `memberCount` must fail (c).
- **Don't assert:** the script's output format.

#### TC-10-K20: The spouse's screen shows date, amount, "ref …{last 4}" and status, with no screenshot control (v1.1 review, split from K3)
**Priority** P1 · **Type** Security (privacy) · **Layer** UI · **Writes** No
**Role:** U-BEN-2 (spouse). **Tags:** —
- **Setup:** U-BEN's pending payment with a screenshot.
- **Expected:** Her Dues & Payments row reads "{date} · {amount} · ref …{last 4} · Pending approval"; no "View screenshot", thumbnail or link to the file.
- **Don't assert:** —

## M. Navigation

#### TC-10-M1: A homeowner reaches Pay with QR from Dues & Payments
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "Dues & Payments" in the menu shows the statement and "Pay with QR" on the same page; the menu item is highlighted.
- **Don't assert:** whether Pay with QR is above or below the statement (mock-up order).

#### TC-10-M2: After a successful submit the homeowner stays on Dues & Payments with a fresh form
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Expected:** The page stays; the new row is visible; the form is reset (reference and screenshot cleared, amount re-pre-filled).
- **Don't assert:** scroll position.

#### ~~TC-10-M3: Reloading mid-form restores the typing and creates nothing~~ — Retired in v1.1 (review)
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Retired in v1.1 (review):** merged into H6 (route (b), explicit reload): same behaviour, one case. The restored line is H10.

#### TC-10-M4: Staff views never show Pay with QR
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** S-TREAS, S-ADMIN on a household's Statement. **Tags:** —
- **Expected:** No Pay with QR card on the staff statement.
- **Don't assert:** —

#### TC-10-M5: The treasurer-who-is-homeowner sees the form only in "My household"
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** S-TREAS-HO. **Tags:** —
- **Expected:** "My household" → Dues & Payments shows the form for HH-F; the Treasurer view has no form.
- **Don't assert:** —

#### TC-10-M6: An important announcement pop-up doesn't lose the typing
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Setup:** An important announcement is published (REQ-017) while the form is half filled.
- **Expected:** If the pop-up appears, acknowledging it returns to the form with typing intact.
- **Don't assert:** whether it appears mid-session (REQ-017 shows it on sign-in).

#### TC-10-M7: Leaving Dues & Payments and coming back shows a fresh form (v1.1: G-10)
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Action:** Type amount, reference and date; open Dashboard (or any other menu item); return to Dues & Payments; then reload.
- **Expected:** Both times the reference is empty, the amount is pre-filled, and there is no "We kept what you typed" line (the draft was cleared on leaving).
- **Don't assert:** —

#### TC-10-M8: No homeowner route opens a single payment's details (v1.1: decision 8)
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner (U-CARLO). **Tags:** —
- **Action:** Tap his own payment row; then open the treasurer's review route `#/approvals/payments/{id}` for his payment by URL.
- **Expected:** Tapping the row opens nothing showing a full reference or screenshot; the review route is refused for a homeowner (lands on his own home or a not-allowed page) and shows none of the payment's details.
- **Don't assert:** which landing page.

## N. Usability and accessibility (WCAG 2.2 AA, 375 px)

#### TC-10-N1: At 375 px the form is one column with the button full-width at the bottom
**Priority** P1 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Homeowner. **Tags:** DEF-001 must be fixed first
- **Expected:** QR and payee first, then steps, then fields in one column; "Submit for approval" full-width; no sideways scroll.
- **Don't assert:** spacing.

#### TC-10-N2: Every field has a visible label; placeholders are examples only
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Labels "Amount (₱)", "Reference number", "Date paid", "Proof of payment (screenshot)" are visible and programmatically tied to their inputs; the reference hint "Exactly as it appears on your confirmation, e.g. 4012 8832 1955 4" shows.
- **Don't assert:** —

#### TC-10-N3: Amount uses the decimal keypad
**Priority** P3 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** `inputmode="decimal"` on Amount.
- **Don't assert:** —

#### TC-10-N4: The attach control is a large labelled button showing the file name and a thumbnail
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "Attach screenshot", at least 44 × 44 px; after choosing, the file name and a thumbnail show and the button reads "Change screenshot".
- **Don't assert:** —

#### TC-10-N5: Errors appear under their field, are announced and validate on blur
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner (screen reader). **Tags:** —
- **Expected:** Leaving a bad field shows its error under it (inline on blur); errors are associated (`aria-describedby`) and announced; focus moves to the first error on submit.
- **Don't assert:** —

#### TC-10-N6: Keyboard users can complete the form
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** Yes
**Role:** Homeowner (keyboard). **Tags:** —
- **Expected:** Tab order: amount, reference, date, attach, submit; the file chooser opens with Enter/Space; focus is visible throughout.
- **Don't assert:** —

#### TC-10-N7: The success toast is announced
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** Yes
**Role:** Homeowner (screen reader). **Tags:** —
- **Expected:** The toast is in a polite live region and stays long enough to read (WCAG 2.2.1 adjustable or ≥ 5 s plus the list row as a lasting record).
- **Don't assert:** duration.

#### TC-10-N8: A homeowner pays and submits on one phone in under two minutes
**Priority** P3 · **Type** Usability · **Layer** Manual (staging) · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: real phone, fixture e-wallet screenshot in the gallery
- **Charter-style check:** save the QR, open the gallery, return, type the reference, attach, submit. Note every point of hesitation.
- **Don't assert:** a time limit.

#### TC-10-N9: The restored-typing line is announced and focus lands on the attach button (v1.1: G-10)
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner (screen reader). **Tags:** —
- **Setup:** As H6 (reload with a draft).
- **Expected:** "We kept what you typed. Attach the screenshot again." is associated with the "Proof of payment" field and read by the screen reader; it is not presented as an error; "Attach screenshot" is reachable as the next step without re-entering anything.
- **Don't assert:** whether focus moves automatically.

#### TC-10-N10: The "no longer linked" and "QR missing" messages are announced and say what to do (v1.1: G-11, G-12)
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner (screen reader). **Tags:** —
- **Setup:** As I2, then as I5.
- **Expected:** Each message is announced (alert or live region), stays on screen until the next action, and names the next step ("Contact the admin office." / "Pay at the admin office, or try again later.").
- **Don't assert:** the ARIA role.

## P. Copy consistency

#### TC-10-P1: Nothing says "paid" or "received" for a submitted payment
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** Yes
**Role:** Homeowner, treasurer. **Tags:** —
- **Expected:** The toast, list row, notifications and awaiting note never say "paid" or "received" for a pending payment (SA-001 §4.3 point 5).
- **Don't assert:** —

#### TC-10-P2: Glossary terms are used throughout
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "Reference number", "Proof of payment", "Pending approval", "Submit for approval" exactly; "Pending approval" (row) and "awaiting approval" (balance note) are used as the copy of record assigns them.
- **Don't assert:** —

#### TC-10-P3: The r8 lines use the same words as the rest of the page (v1.1: G-4, G-10, G-12)
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "₱1,800.00 is already awaiting approval…" uses the same amount and "awaiting approval" as REQ-009's note on the same page; the restored-typing line sits under the field labelled "Proof of payment"; "Online payment isn't set up right now…" (at submit) is distinct from "Online payment isn't set up yet…" (form hidden) and each appears only in its own state.
- **Don't assert:** —

## S. Logs, clean-up and data integrity

#### TC-10-S1: Function logs carry the payment id and last four digits only
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** none (log read after C- and H-blocks). **Tags:** Staging note: function log access
- **Expected:** No log line contains a full reference number, a proof path, an email or a name (CS-14).
- **Don't assert:** log format.

#### TC-10-S2: A refused submit deletes its uploaded screenshot (best effort)
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** Provisional — SA-001 follow-up
- **Setup:** A duplicate-reference refusal after the upload.
- **Expected:** The uploaded object is gone shortly after the refusal.
- **Don't assert:** timing.

#### TC-10-S3: The daily job deletes a screenshot older than 24 hours with no payment
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** Yes
**Role:** none (job). **Tags:** Staging note: object seeded with an old timestamp
- **Setup:** An orphan object 24 h 1 min old; another 23 h 59 min old; one with a payment and 30 days old.
- **Expected:** Only the first is deleted.
- **Don't assert:** —

#### TC-10-S4: The daily job never deletes a screenshot that has a payment
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (job). **Tags:** —
- **Setup (v1.1 review, narrowed):** the fixture payments of HH-P, HH-A and HH-F, one in each status (pending, approved, rejected, void), each with its screenshot, backdated more than 24 hours.
- **Expected:** Each of those fixture payments' screenshot objects survives the job.
- **Don't assert:** anything about objects outside the fixture payments.

#### TC-10-S5: The pending total equals the sum of pending payments
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** none (data check after the run). **Tags:** —
- **Expected:** For every fixture household, `pendingCentavos` = Σ `amountCentavos` of its `pending` payments.
- **Don't assert:** —

#### TC-10-S6: Each fixture reference's reservation points at a payment with the same household and reference
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** none (data check). **Tags:** Provisional — SA-001 follow-up
- **Expected (v1.1 review, narrowed to fixture references):** for each `paymentRefs` document of the run's fixture references (REF-1, REF-2, REF-X and the per-run smoke references; C12's deliberate orphan excluded), the payment exists, has that `householdId`, its normalised reference equals the document id, and its status is pending, approved or void (never rejected).
- **Don't assert:** anything about `paymentRefs` documents outside the fixture references.

#### TC-10-S7: The `sessionStorage` draft holds amount, reference and date only (v1.1: G-10)
**Priority** P3 · **Type** Security (privacy) · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** Amount, reference, date typed and a screenshot attached.
- **Expected:** The draft in `sessionStorage` contains the three typed values and nothing else (no image data, file name, household id beyond what the page needs, or token); nothing is written to `localStorage` or IndexedDB for the draft.
- **Don't assert:** the key name or encoding.

## X. Exploratory charters

#### TC-10-X1: 20 minutes trying to get two payments for one transfer
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** Two members of one household on two phones. **Tags:** —
- **Charter:** Double-tap, airplane mode at each step, back button during upload, two tabs, reference variants (spaces, dashes, case, look-alikes O/0, I/1), reject-then-resubmit races. Time-box 20 min; note every duplicate or stuck state.

#### TC-10-X2: 15 minutes trying to learn about another lot's payments
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** U-MARIA with devtools. **Tags:** —
- **Charter:** Probe reference messages and response bodies, Storage paths, timing differences between "used" and "unused" references. Time-box 15 min.

#### TC-10-X3: 15 minutes trying to lose or leak a draft (v1.1: G-10)
**Priority** P3 · **Type** Exploratory · **Layer** Manual (staging) · **Writes** No
**Role:** Homeowner on a real phone; a second account on the same phone. **Tags:** Staging note: real phone
- **Charter:** Type, then switch apps, lock the phone, rotate, use the back button, open a notification, sign out and in, switch the treasurer-who-is-homeowner view, open a second tab. Note every case where typing is lost when it should be kept, or kept (or visible to another account) when it should be gone. Time-box 15 min.

---

## Cases that hinge on open decisions or drafts

| Open item | Who decides | Cases |
|---|---|---|
| Do reference numbers repeat across providers (**v1.2:** before go-live; working default single key, r10 decision 9, Q21) | Treasurer | C13, C16, C18 tagged **Working default (Q21): confirm with treasurer**; every C case if the key changes |
| DPO confirmation of decision 3 (b) (**v1.2:** pending, not blocking; the stricter rule is built now, r10 decision 11, Q24) | DPO | K7 (K8 retired in v1.1); K1–K4, K17 tagged **Working default (Q24): confirm with DPO** |
| **(v1.1)** DPO confirmation of decision 7 (pre-join `refLast4`, `submittedBy`, `reason` readable through the SDK) | DPO | K13, K14 (runnable; rewrite K13 if the DPO refuses) |
| Screenshot retention (SA-001 Q10) | DPO with the treasurer | No case yet; S3/S4 cover orphans only |
| SA-001 follow-up (split document, `paymentRefs` without status, client-made id; **v1.1** `updatedAt`, `reason` on `payments/{id}`, membership in the uploader / submitter read rules; **v1.1 review** §4.3 screenshot readers, server-built proof path, claim-and-record check) | Sol Arch | Every Provisional case |
| ~~Gaps G-1 to G-14~~ | BA | **All answered** by REQ-010 r8 / r9 (v1.1) |
| **(v1.1)** Open new gaps NG-1, NG-3, NG-4 (NG-2 answered in review; **v1.2:** NG-5 answered by r10 decision 10); **(v1.2)** NG-6, NG-7 | BA | F12; A11; H16–H18; C17; D11 |

## Re-alignment (2026-12-13)

**Sources:** REQ-010 r10 (approved 2026-12-13): decisions 9 (Q21), 10 (Q22), 11 (Q24), 12 (Sol Arch ruling (d)); G-7 through `parsePesoToCentavos()` (MF-10); Storage rule should-fix 3. R1-BLOCKED-CASES-PROPOSALS Q21, Q22, Q24 (TC-10-K3 is the same test as TC-12-B17). REQ-007 r6 (shared core).

| What happened | Cases |
|---|---|
| Unblocked (2) | C13 (Q21, rewritten, Layer TBD — QE); K19 (Q22, expected unchanged, Layer kept) |
| Updated, Layer kept (7) | D8, D10, D11, D13 (r10 amount rows, core renamed; D8's "₱ 1,800.00" held on TC-07 NG-8); I1 (NG-5 answered); K17 (rule now in REQ-010); K1–K4 tags |
| New (6, Layer TBD — QE) | C16 (`refKey()`), C17, C18, C19 (decision 12 script and its edges), K21 (inactive lot's screen loads), K22 (go-live inactive-lot check) |
| Working default (Q21): confirm with treasurer | C13, C16, C18 |
| Working default (Q24): confirm with DPO | K1, K2, K3, K4, K17 (K7, K13, K14 keep their *Pending DPO* tags for decisions 3 and 7) |
| Retired | none; the tag *Blocked — provider question* is retired |
| Still blocked | none |
| Belongs elsewhere | The treasurer approving the script-made payment, and `decidePayment` freeing the key through `refKey()`: TC-12. `reinstatePayment` through `refKey()`: TC-14. Peso core rows: TC-07 PP table |

**Counts:** before 182 active, 85 P1, 2 blocked, 3 retired (185 ids). After **188 active, 87 P1, 0 blocked, 3 retired** (191 ids); 6 new. After the review fixes: **194 active, 90 P1, 0 blocked, 3 retired** (197 ids). Register rows 21 and 22 added and row 12 updated. NG-5 answered; new NG-6, NG-7.


### Review fixes (2026-12-13)

Reviews: QA peer review A (PA-n) and B (PB-n), Sol Arch (SA-n, "Answers to architecture gaps"), under the coordinator's fix plan (its keeper table wins).

| Finding | What was done |
|---|---|
| SA-4 (must-fix) | Recorded in **NG-6** (must-fix before build) with "Sol Arch rules"; **new C20** (`refDocId` stored at submit); C17 asserts `refDocId` "…~2"; register row 23. TC-12 owns approve and reject of the `~2` payment |
| SA-5 (must-fix) | C17 **rewritten** to assert `pendingCentavos` raised, `paymentPrivate` and one `paysub_` per treasurer, in one transaction; pending gap NG-6 |
| SA-11 | D7 gains the server accepts at 10000000 and 1 (controls) |
| SA-12 | **New C21** (prints project, typed confirmation on `-prod`), **C22** (no request reference refused), **C23** (second run refused), **C24** (third collider refused), **C25** (named homeowner not a member refused) |
| SA-13 / PA-5 | K22 is the **Keeper** (TC-04-J33 retires to it): adds the stale-count row (c) and the mismatch report (d); new **NG-8** with Sol Arch's answer 6 |
| SA-16 | Sol Arch suggests Unit for C16 and API for C17 to C19; noted for QE, Layer stays TBD — QE |
| SA answers 1, 2 | Added to NG-7 and NG-6 |
| PB-8 | Cross-plan: TC-12 (approve the script's payment) and TC-14 (`reinstatePayment` through `refKey()`) are those plans' items; still listed under "Belongs elsewhere" |
| PB-9 | NG-6 widened: `~2` is never freed on rejection |
| PB-11 | Q21 tags on C17, C19; Q24 tags on K9, K10, K16 |

**Counts after the review fixes:** 194 active · 90 P1 (new P1: C20, C21, C23) · 0 blocked · 3 retired (197 ids) · 12 new in v1.2 (6 + 6).
## Coverage summary

v1.1 counts after the review fixes. "Ids" includes retired ids (kept, never reused); "Active" and "P1" exclude them. v1 had 126 cases, 70 P1.

| Block | Scope | Ids | Active | P1 | v1.1 new ids |
|---|---|---|---|---|---|
| A | Form, pre-fill, QR | 15 | 14 | 4 | 5 (A12 since merged) |
| B | Submit and what it saves | 15 | 15 | 9 | 3 |
| C | Reference reservation, duplicates | 15 | 15 | 9 | 2 |
| D | Amount validation | 14 | 14 | 5 | 5 |
| E | Date paid validation | 8 | 8 | 5 | 2 |
| F | Reference format | 12 | 12 | 6 | 5 |
| G | Screenshot | 11 | 11 | 7 | 1 |
| H | Double submit, network, retries, kept typing | 18 | 18 | 7 | 9 |
| I | Stale state | 11 | 11 | 6 | 5 |
| J | Roles and rules | 15 | 15 | 11 | 3 |
| K | Screenshot and detail privacy | 20 | 19 | 13 | 12 |
| M | Navigation | 8 | 7 | 0 | 2 |
| N | Usability, WCAG 2.2 AA | 10 | 10 | 1 | 2 |
| P | Copy consistency | 3 | 3 | 0 | 1 |
| S | Logs, clean-up, data integrity | 7 | 7 | 2 | 1 |
| X | Exploratory | 3 | 3 | 0 | 1 |
| **Total** | | **185** | **182** | **85** | **59** |

QE triaged the 182 active cases on 2026-12-07 (layers, statuses and reasons in **QE triage** at the end; rows in [COVERAGE-MAP.md](COVERAGE-MAP.md)). The three retired ids keep `**Layer** TBD — QE` and get no layer.

**v1.2 (R1 re-alignment):** the table above is v1.1's. v1.2 adds 6 ids (C16–C19, K21, K22; 2 P1: C16, C17): **191 ids, 188 active, 87 P1, 0 blocked, 3 retired**. Blocks after: C 19 ids and active (11 P1), K 22 ids, 21 active (13 P1). See "Re-alignment (2026-12-13)". **After the review fixes: 197 ids, 194 active, 90 P1, 0 blocked, 3 retired** (C20–C25 new; C block 25).

## v1.1 change log (for QE)

Source moved from REQ-010 **r5** (with r6 and r7 partly applied) to **r9**: r6 screenshot reads for treasurer-role holders only; r7 `paymentPrivate.receivedFromName`; r8 answers to G-1 to G-14, S3 BA requests (`reason` moves to `payments/{id}`, `updatedAt`, "removed owner keeps own screenshots" dropped, submitter reads need a current membership), new decisions 7 and 8; r9 owner approval of decisions 7 and 8 (7 still for the DPO). r6 and r7 were already reflected in v1 (K2, K4, B8, I6); no change needed for them beyond the register. A second round applies the **QA peer review ("Pass with fixes") and Sol Arch review ("Supports with fixes")** of commit 9bb1f5d; it is listed separately below.

**Layers.** Not triaged: every new, changed and untouched case carries `**Layer** TBD — QE`.

**Overall (v1 → v1.1):** 59 ids added (one, A12, since merged), 30 v1 cases changed, 3 ids retired (K8, M3, A12). 185 ids, 182 active, 85 P1.

### Round 1 (commit 9bb1f5d)

**Retired (1), id kept, never reused:**
- **K8** "A removed owner keeps access to her own screenshot": contradicted by r8 (G-14, TC-04-L5). Replaced by K9 (Storage refuses) and K10 (Firestore refuses).

**Changed: expected result now follows the r8 answer (gap tag removed)** (15):
- G-1: **C5** (dated "approved" wording for the same lot; split, the other-lot half is new C15) · G-2: **C12** (undated even for the same household, reservation unchanged; P3 → P2) · G-3 / decision 8: **K1** (Storage read only while linked; no UI) · G-4: **A4** (empty, "already awaiting" line; P3 → P2) · G-5: **B10** (Approvals lists it on next open; badge assertion and exclusive lane dropped) · G-6: **G4** (15,728,640 bytes accepted; P3 → P2) · G-7: **D8** ("₱" and spaces accepted; P3 → P2) · G-8: **E3** (exactly 90 days accepted) · G-9: **F4** (counted after normalising) · G-10: **H6** (restored from `sessionStorage`; P2 → P1, now a Gherkin scenario), **M3** (reload restores; P3 → P2; retired in round 2) · G-11: **I2** (own message) · G-12: **I5** (own message; P3 → P2) · G-13: **J11** (not notified of her own payment; type Happy path → Security (role)) · G-14: **K7** retagged *Pending DPO — decision 3* (no expected-result change).

**Changed for another r8 reason** (3): **B4** `updatedAt` set at create, no `reason`, no `orNo`. **H4** the retry leaves the payment unchanged, including `updatedAt`. **K5** the submitter's read needs a current membership.

**New (45):** A11–A15 · B13, B14 · C14, C15 · D10–D12 · E7, E8 · F8–F12 · G11 · H10–H14 · I7–I9 · J13, J14 · K9–K16 · M7, M8 · N9, N10 · P3 · S7 · X3. New P1s: C15, F9, F10, G11, H14, K9, K10, K11, K12; H6 raised to P1 (70 → 80).

### Round 2 (review fixes)

**Must-fix, Sol Arch:**
- **A1 → new J15** (P1): `submitPayment` builds `proofs/{householdId}/{paymentId}.jpg` itself; another payment's or household's object, a missing object, a foreign `uploaderUid`, and ids with `/`, `..` or over-long are all refused.
- **A2 → new K17** (P1): stale treasurer token after `staff/{uid}` is deleted; claim/record mismatch; record without claim. All refused, with a control.
- **A3 → NG-2 answered** (integer centavos; `parsePesos()` on the phone). **D7** changed: peso-string alternative dropped; `"180000"`, NaN, Infinity, 1e21, −0 added. **D11** rewritten as `parsePesos()` output → the same server outcome; NG-2 tag removed.
- **A4 → NG-1 kept open** with both views recorded; **F12** rewritten to assert only the shared ground (no more than 60 typed on screen; prompt answer, no slow matching).

**Must-fix, QA peer review:**
- **Q1:** I2, K9, K10 (and the new I10, I11) run once per removal path, "Remove" and "Change of owner"; plan-level note added.
- **Q2 → new H15**: same-id retry while approved returns the existing payment; reservation table cites it.
- **Q3:** **S6** narrowed to the fixture references; **S4** narrowed to the fixture payments (no exclusive lane needed).

**Should-fix:**
- Same-id retry after reject / void / removal: **new H16, H17, H18**; screen copy is **NG-4**.
- **K1–K4** tagged *Provisional — SA-001 follow-up* (SA-001 §4.3 still lists "that household, admin, treasurer").
- **K5** adds S-GUARD refused; **K10** adds the removed person's summary read refused.
- Board summary read: **new K18** (refused, per REQ-010 Data changes).
- Deactivated-lot row: added to the access table as **new K19**, but as a *seeded* shape: REQ-004 decision 9 is option **(c)** (deactivation refused while anyone is linked), not the read-only option (a) the review cited. **I1** and fixture HH-D re-set as an Admin SDK seed; reachability is **NG-5**.
- **B6** asserts no `auditLog` entry; its screen half moves to H9. **B14** asserts the fields the `paymentPrivate` read rule needs (copied or read from the payment; record which). **New B15**: made-up `qrUploadId` refused or replaced (record which). **C8** records transaction aborts on `households/HH-P`.
- **NG-3** records Sol Arch's view (computed in `shared/domain`, centavos, floored at 0).
- Money: **D8** adds "₱ 1,800.00" and points to TC-07's `parsePesos()` table; **new D13** (negative on screen), **new D14** ("1800,50").
- Storage: **J10** adds an upload with no `uploaderUid`; **J8** adds `updateMetadata`.
- One behaviour per case: **J3** keeps the function refusal (screen half is M4); **B6** data only (screen half H9); **K3** Storage refusal, **new K20** the spouse's screen (P1); **I2** screen message, **new I10** function refusal (P1), **new I11** Storage upload refusal (P1).
- Merges: **M3 → H6** (H6 gains an explicit-reload route; M3 retired); **A12 → D2** (D2 gains the A4 set-up; A12 retired). "Typing kept" owned by **H9**, with what each other case adds in the plan-level note.
- Dates: plan-level note — A1, A5, E1–E8 take "today" as a value and run in Asia/Manila and in UTC or America/Los_Angeles.

**Round 2 counts:** 14 new ids (B15, D13, D14, H15–H18, I10, I11, J15, K17–K20), 2 retired (A12, M3), 24 cases changed (A11 note, B6, B14, C8, D2, D7, D8, D11, F12, H6, I1, I2, J3, J8, J10, K1, K2, K3, K4, K5, K9, K10, S4, S6). New P1s: I10, I11, J15, K17, K20 (80 → 85).

**Tables updated:** round-trip register (rows 2, 3, 7, 11, 14 changed and 17–20 new in round 1; row 11 again in round 2), reservation enumeration (void, orphan, approved-retry, rejected-retry, removed-submitter rows), **screenshot and details access** table (removed summary, inactive lot, stale token, board summary, guard rows), **amount pre-fill** table, acceptance map, regression lens, failure-pattern table, scenario list.

## Requirement gaps for the BA

### G-1 to G-14 (raised in v1): all answered by REQ-010 r8 / r9

Every v1 gap is answered in REQ-010's **r8 gap answers** section and [GAP-ANSWERS-TC-05-11](GAP-ANSWERS-TC-05-11.md) (TC-10); G-3 went to the owner as decision 8, approved in r9. No v1 gap is left open; cases updated are listed in the v1.1 change log.

| # | Gap (v1) | Answer (REQ-010 r8 / r9) | Cases now |
|---|---|---|---|
| G-1 | Void reference message | **Answered:** same dated "approved" message for the same lot; undated for another | C5, C15 |
| G-2 | Reservation without a payment | **Answered:** refused with the undated message, never repaired, reported to error monitoring (ids and reference ending only) | C12, C14 |
| G-3 | Where the submitter sees the full number and screenshot | **Answered by decision 8 (approved):** no R1 screen; promise dropped; rule access stays (while a member) | K1, K11, M8 |
| G-4 | Pre-fill when all is awaiting | **Answered:** empty, "{amount} is already awaiting approval. You don't need to pay it again."; no "don't owe" line | A4, D2, A13–A15 (A12 merged into D2; A11: NG-3) |
| G-5 | Approvals badge live? | **Answered:** REQ-012's to decide; REQ-010 asserts only that Approvals lists it and the bell is live | B10, B13 |
| G-6 | 15 MB | **Answered:** 15,728,640 bytes, inclusive, checked before compression; upload ≤ 5,242,880 bytes | G4, G11, J13 |
| G-7 | Comma, ₱, spaces | **Answered:** accepted through the shared `parsePesos()` (on the phone; the callable takes integer centavos, NG-2) | D8, D10–D14 |
| G-8 | Exactly 90 days | **Answered:** today − 90 to today, both inclusive, Manila | E3, E7, E8 |
| G-9 | Reference length | **Answered:** 6–40 after normalising, screen and server; field takes 60 typed characters | F4, F8–F11 (F12: NG-1) |
| G-10 | Tab unloaded | **Answered:** amount, reference, date in `sessionStorage`; screenshot asked again; cleared on success, leaving, tab close | H6, H10–H14, M7, S7 (M3 merged into H6) |
| G-11 | Removed after opening | **Answered:** "You're no longer linked to this lot, so this payment wasn't submitted. Contact the admin office." | I2, I10, I11, I8, I9 |
| G-12 | QR config missing at submit | **Answered:** "Online payment isn't set up right now. Nothing was saved. Pay at the admin office, or try again later."; `submitPayment` refuses without `qrUploadId` | I5, I7, I8 |
| G-13 | Treasurer submits for her own lot | **Answered:** `notify()` skips the submitter; sole treasurer: REQ-012 decision 7 | J11, J14 |
| G-14 | Removed owner's screenshots | **Answered:** no route and, from r8, no access (TC-04-L5) | K8 retired; K9, K10 |

### New gaps found in v1.1

| # | Gap | Where it bites |
|---|---|---|
| NG-1 | **Open — reviewers disagree.** G-9: the field takes at most 60 typed characters and the 6–40 limit counts the normalised reference; the server rule says "length checked before any pattern". **Sol Arch:** the server refuses any raw reference over 60 characters before normalising (S8786). **QA peer review:** G-9 counts the normalised reference, so 61 typed characters that normalise to 40 would be accepted. The BA must pick one. F12 asserts only what both agree on | F12 (and F6's "returns promptly") |
| ~~NG-2~~ | **Answered (review, Sol Arch):** the callable takes **integer centavos**; `parsePesos()` runs on the phone from `shared/domain/money.js`. G-7's "the same on the server" means the same range rules, not a second parse | D7, D11 updated |
| NG-3 | **Open.** G-4 when more is awaiting than is owed. Balance ₱1,800.00 with ₱3,600.00 awaiting (a pay-ahead submission): balance − awaiting is negative. The rule covers "above ₱0.00" and "₱0.00 but the balance isn't" only. Empty with the "already awaiting" line? And does that line name the awaiting total (₱3,600.00) or the balance? *Sol Arch's view:* the pre-fill is computed in `shared/domain`, in centavos, floored at 0 (which gives the empty-with-line state); the wording stays a BA question | A11 |
| NG-4 | **Open.** A same-id retry after the payment was **rejected**, **voided**, or after the submitter was **removed**, returns that payment (Sol Arch). What does the screen say? The approved success toast ("Payment submitted for checking…") would be wrong for a rejected or void payment, and the G-11 message would contradict a payment that was in fact saved | H16, H17, H18 |
| NG-5 | **v1.2: Answered** by REQ-010 r10 decision 10 (Q22): the scenario stays as a server guard for legacy or seeded data; members keep their reads, no notice; go-live check lists inactive lots with members (I1, K19, K21, K22). *Was:* **Open — contradiction.** REQ-010's scenario "A lot that is no longer active … deactivated after Carlo opened the form" can't happen through the app: REQ-004 decision 9 is option **(c)**, which refuses deactivation while anyone is linked. Keep the scenario as a server guard for seeded or legacy data only, or drop it? And if a legacy inactive lot still has members, what may they see? (The "read-only" notice was option (a), not chosen.) | I1, K19, fixture HH-D |
| NG-6 | **Must-fix before build (v1.2; Sol Arch SA-4, SA-5; widened by review PB-9). Decision 12's script says what it writes only in part, and its reservation is never freed.** It writes a pending payment under `{refKey}~2` and an audit entry naming the developer and the treasurer's written request. Silent on: the audit event code and sentence (REQ-006 has none, so the allow-list may refuse the entry); `households.pendingCentavos` and `paysub_` notices (without the raise, `decidePayment` drives the pending total below the real figure, SA-5); `paymentPrivate` (`receivedFromName`, `submittedBy`, `datePaid`, `qrUploadId`) and a screenshot; a second run and a third colliding payer. **(PB-9)** `decidePayment(reject)` finds the reservation through `refKey(ref)`, the **base** key, which points at HH-X's payment, so `{refKey}~2` is never freed; if the "still points at this payment" guard is ever dropped, rejecting the second payer frees the first payer's reference. **Sol Arch rules (SA-4, SA-5, answer 2):** "at create, the payment stores the id of its reservation (`paymentPrivate.refDocId`: `refKey(ref)` for `submitPayment`, `refKey(ref) + "~2"` for the script). `decidePayment` deletes `paymentRefs/{refDocId}` only if it points at this payment." The script "writes exactly what `submitPayment` writes, through the same domain function": deterministic id `second_{refKey(ref)}` (a second run fails the create); `paymentPrivate` with `submittedBy` a current member named in the request, `refDocId` `refKey(ref) + "~2"`, `qrUploadId` null; `pendingCentavos` raised; one `paysub_` per treasurer; `~2` created; a new audit code (for example `payment.recordedForSecondPayer`) added to REQ-006's allow-list. "Refuse when `~2` already exists: a third collider is a known limit, recorded in REQ-010." Environment guards as `setRole` (SA-12). BA: one line each in REQ-010, REQ-012 and REQ-014. Cases written to the ruling, marked "pending gap NG-6" | C17, C18, C20, C23, C24, C25; TC-12 (approve and reject the `~2` payment) |
| NG-7 | **(v1.2) Where the peso core runs for a payment.** r10 G-7 says "The same core runs on the server", while NG-2's answer (v1.1 review) has `submitPayment` take integer centavos, parsed only on the phone. Does the callable now take the typed text? **Sol Arch answers (answer 1):** "`submitPayment` takes **integer centavos** … On the server, the payment wrapper's **range rules** run on the integer (`Number.isSafeInteger`, more than 0, at most 10000000). BA: REQ-010 line 404 "The same core runs on the server" should read "The server takes integer centavos and applies the same range rules."" D7 and D11 stand. Open for the BA | D11 |
| NG-8 | **(v1.2 review, SA-13, PA-5) The go-live inactive-lot check trusts `memberCount`.** REQ-010 r10 says the script "lists households where `active == false` and `memberCount > 0`", but `memberCount` is the denormalised field whose correctness the check exists to catch (carried from TC-04 NG-16 with J33's retirement). **Sol Arch answers (answer 6):** "Count the `members` documents (query by `householdId` for each household where `active == false`). Don't trust `memberCount` … Also report every household where `memberCount` differs from the real count." K22 is written to that answer, marked "pending gap NG-8". Open for the BA | K22 |

---

## QE triage

*QE-owned. Triaged 2026-12-07 against TC-10 v1.1 (owner-approved 2026-12-07, merge `95d70ac`; REQ-010 r9; SA-001 r3 Final), held to the owner's standing practices (test once at the lowest layer; logic in plain functions with "now" passed in; mutation-checked Unit tests; dates in two time zones) and to TECH-DEBT-REGISTER TD-004 and TD-005. QA owns everything above this line. QE changed only:*

- *the **Layer** field of the 182 active cases (the retired A12, K8 and M3 keep `TBD — QE` and get no layer);*
- *the sentence under **Coverage summary** that said the plan was not yet triaged.*

*No tag, expected result or priority was changed. Where a finding argues for a tag (H15, finding 1), it is QA's to add.*

### Shape

| Layer | Cases | Of the 175 automated | Blocked | NG part held | Notes |
|---|---|---|---|---|---|
| Unit | 58 | 33% | 0 | 1 (A11) | Ten modules in `shared/domain/`, `web/src/features/dues/` and `functions/src/jobs/` (Dev) |
| API | 87 | 50% | 2 (C13, K19) | 6 (F12, H15–H18, I1) | 86 on the emulator, 1 on staging (B10: composite index) |
| UI | 30 | 17% | 0 | 0 | 1 in the `mobile` project (N1); 3 carry `@smoke` (A8, A9, B2) |
| Journey | 0 | — | 0 | 0 | TC-10 does not own the pay → approve → receipt Journey; proposed for TC-12 (overlaps) |
| Manual | 7 | — | 0 | 0 | 5 on staging with real phones (A10, G6, G7, N8, X3); charters X1, X2 |
| **Total** | **182** | | **2** | **7** | **173 runnable once the app exists** (7 with an NG part held); 46 provisional; 3 pending the DPO (K7, K13, K14) |

**UI is 30 of 182 active cases (16.5%; 17.1% of the 175 automated), about three cases over the 15% target.** The reason, case by case: every remaining UI case is something only a real browser shows.

- **Accessibility wiring (8):** A15, N2, N4, N5, N6, N7, N9, N10 assert label and description association, announcements, focus order and tap-target size. No DOM exists at Unit, and these attributes are where an accessibility regression lands.
- **Browser storage and network (6):** S7 (which storage holds the draft), H6 (a real reload restores it), H14 (sign-out leaves none, P1 privacy), H3 and H5 (a real offline cut mid-upload and the retry; H5 is the only check that a half-finished upload doesn't block the retry under J8's create-only rule), G5 (whether the real browser can decode HEIC).
- **Rendering and layout (5):** A7 (the button doesn't move), F8 (`maxlength` on typing and paste), G8 (canvas compression output), N1 (375 px), M6 (a pop-up over a half-filled form).
- **Privacy on screen (3):** K11, K20 (no screenshot control, last four only; run as one test with two viewers) and M8 (no homeowner route to the details).
- **One screen check per result (5):** A1 (pre-fill and Manila date shown), A8 and A9 (`@smoke`), B2 (the new row), H9 (a refusal's message and kept typing; the owning case for kept typing).
- **Navigation and live update (3):** M1, M5 (the treasurer-who-is-homeowner view switch) and B13 (the bell updating live; overlap with TC-11).

Moving any of these down would test something other than what the case promises. What was moved down is under *Where the cases went*.

### Status rules applied

- **Blocked (2):**
  - C13: *Blocked — provider question* (do reference numbers repeat across e-wallets);
  - K19: NG-5. Whether a legacy inactive lot's members may still read their payments is NG-5's open question. REQ-004 decision 9 is option (c), so the app can't make the shape.
- **NG-n part held (7):** the case is automated now, without the part its NG names:
  - A11 (NG-3): asserts no negative or ₱0.00 pre-fill and no "don't owe" line; holds which line shows and the amount it names;
  - F12 (NG-1): asserts the prompt answer and the 60-typed cap; records, doesn't assert, the outcome of the 61-typed call;
  - H15, H16, H17, H18 (NG-4): the data side runs; the screen copy is held. H15 names NG-4 only under *Don't assert*, and gets the same treatment (finding 1);
  - I1 (NG-5): the server refusal and nothing-saved run on the seeded HH-D shape; whether REQ-010's scenario stays is held.
- **Pending DPO (3), runnable:** K7 (decision 3), K13 and K14 (decision 7). Rewrite K13 if the DPO refuses decision 7.
- **Provisional (46):** every case tagged *Provisional — SA-001 follow-up* keeps the tag. They run as written and are re-checked when SA-001 takes REQ-010's Data changes (split document, `paymentRefs` without status, client-made id, `updatedAt`, `reason`, membership in read rules, §4.3 screenshot readers, server-built proof path, claim-and-record check). K1–K4 are among them.
- **No `**Lane:** exclusive` case exists in the plan.** S5 and S6 ("data check after the run") stay parallel-safe: they run at the end of `api/payments-integrity.spec.js` against that file's own writer sequence on a freshly seeded emulator, never as an app-wide sweep.
- **Everything else is Planned.** DEF-001 is about the mock-up; N1 needs the real app to ship a viewport meta, so it is Planned, not Blocked.

### Where the cases went, and why

- **Unit (58).** Rules with no server in the way:
  - **reference normalising and validation, one module for the screen and `submitPayment`:** 6 and 40 counted after normalising, the allowed characters, only spaces or dashes, `refLast4` (F1–F5, F9–F11). C9 (API) proves the function keys reservations by the same normaliser;
  - **the payment amount rule on top of `parsePesos()`:** 0, empty, 3 decimals, the cap at ₱100,000.00, negatives, "1,80,0", "1800,50", "₱100,000" (D1–D3, D5, D10, D12–D14);
  - **the pre-fill, in centavos and floored at 0** (Sol Arch's NG-3 view), and the over-payment hint (A2–A4, A6, A11, A14);
  - **Manila dates with "now" passed in:** default date after midnight, today, tomorrow, 90 and 91 days, across midnight and the year end (A5, E1–E4, E7, E8);
  - **the file check before any upload:** PDF, 15,728,640 vs 15,728,641 bytes, 15.1 MB (G2–G4, G11);
  - **the form controller behind injected ports:** the toast after success (B1), the in-flight guard and its words (H1, H2), upload progress (G10), errors kept under their field with the rest of the typing kept (C10, D9, G1, I8), the picker cancelled (G9), the amount read through `parsePesos()` (D8), the date fixed when the form opens (E6), the draft restored, cleared on success, absent in a new tab or a fresh one (H10–H13), reset after success (M2), cleared on leaving (M7), and typing allowed in the "already awaiting" state (A13);
  - **copy of record** (P1–P3), **field definitions** (`inputmode`, F7, N3), **whether the card shows for a staff view** (M4);
  - **the orphan clean-up's age rule** at 23 h 59 min, 24 h 1 min, and with a payment (S3).
- **API (87).** What the callable, the rules and the triggers decide:
  - **what one submit saves, in one transaction:** summary, details, `pendingCentavos`, notifications, audit, `kind`, `receivedFromName`, `qrUploadId` (B3–B9, B11, B12, B14, B15, I3, I4, I6);
  - **one payment per transfer:** every reservation state, the orphan, the race and its negative control, the same-id retries (C1–C9, C11, C12, C15, H4, H7, H8, H15–H18);
  - **server validation that mirrors the screen:** amounts, dates, references, kind (D4, D6, D7, D11, E5, F6, F12, J9). The Unit layer proves the rules and the API proves that `submitPayment` applies them;
  - **stale state:** inactive lot, removed member, QR replaced or missing (I1, I2, I5, I7, I9–I11). I2 and I5 assert the refusal *reason* the function returns; the words are `pay-copy.js` (P3);
  - **roles and household isolation:** callable, Firestore and Storage (J1–J15, K1–K7, K9, K10, K12–K19);
  - **logs and clean-up:** C14, S1 (captured emulator function logs), S2, S4, and S5, S6 at the end of the integrity file;
  - **B10 on staging:** the treasurer's Approvals query (`status == pending`, ordered by submission) needs a composite index, which the emulator ignores.
- **UI (30):** as listed under *Shape*. **H9 stays UI** as the plan's owning case for kept typing; C10, D9, G1, I8 prove the controller keeps state at Unit. **A1 stays UI** as the one pre-fill screen check, run in two browser time zones; the arithmetic is at Unit.
- **Manual (7):** A10 (a real long-press menu), G6 (a real iPhone hands the page HEIC or JPEG), G7 (the real Android picker), N8 (the two-minute charter on a phone), and X1–X3. The Playwright `mobile` project emulates a viewport, not iOS's photo handoff, so G6 and G7 can't be `(mobile)` UI.
- **Moved below where the plan's wording points:** B1 (toast: the controller's success branch; B2 is the screen check), H1 (double tap: the controller's in-flight guard; H4 is the server's same-id proof), H12 and H13 (closing the tab or opening a second one: the controller sees an empty draft store; S7 proves the store is `sessionStorage`), M4 (`payFormState` for a staff view; A9 is the screen check), F7 and N3 (field definitions as data; N2 proves the form renders from them), C14 (API, not staging: the report is read from the emulator's captured log).

### Legend

| Layer | Meaning here | Owner |
|---|---|---|
| **Unit** | Vitest on a plain module (no DOM, no Firebase, no network, no clock read): reference normalising, amount and pre-fill rules, Manila dates, the file check, copy, the form controller behind injected ports, the orphan age rule | Dev writes, QE reviews |
| **API** | The Auth, Firestore, Functions and Storage emulators, called directly: `submitPayment`, `@firebase/rules-unit-testing` for Firestore and Storage, Admin SDK reads of function-only collections, the clean-up job run on demand. No browser | QE |
| **API (staging)** | The same kind of test on `hoa-portal-staging`, because only real Firestore enforces composite indexes (B10) | QE |
| **UI** | Playwright against the emulator-backed app: what only a browser shows, plus the wiring from a click to the callable. *(mobile)* rows run in the `mobile` project | QE |
| **Journey** | None in TC-10 (the pay → approve → receipt Journey is proposed for TC-12) | — |
| **Manual (staging)** | By hand on staging with a real iPhone or Android phone | QE |
| **Manual** | Exploratory charter | QE |

| Status | Meaning |
|---|---|
| **Planned** | Runnable once the app exists; nothing automated yet (development hold) |
| **Blocked: …** | Waits on the named open item; written but not run until it is answered |
| **NG-n part held** | Automated now without the part the NG names |
| **Pending DPO — decision n** | Runs now as approved; rewritten if the DPO doesn't confirm |
| *provisional* | Rests on a REQ-010 design detail SA-001 Final doesn't carry yet (*Provisional — SA-001 follow-up*) |

**Two time zones.** A1 runs in Playwright with `timezoneId` `Asia/Manila` and `UTC`. A5, E1–E4, E6, E7 and E8 run in the Vitest suite twice, with `TZ=Asia/Manila` and `TZ=UTC`, with "now" passed in as a fixed instant. The expected Manila dates are the same in both. E5 runs its API calls from a runner in each zone; until functions take an injectable clock, its "tomorrow" comes from the server's real date (Sol Arch item 3).

### Unit scenarios for Dev

Dev writes these with the feature; QE reviews them against this list. Paths follow SA-001 r3 §9 (`shared/domain/`, `web/src/features/dues/`, `functions/src/`). SA-001 names `money.js` and `dates.js` but no reference, pre-fill or payment-amount module, so those names are QE's proposal.

| Module (anticipated) | Cases | Seam it needs | Mutation check (≥ 85% of breaks caught) | Two zones |
|---|---|---|---|---|
| `shared/domain/paymentRef.js` | F1, F2, F3, F4, F5, F9, F10, F11 | `normaliseRef(raw)`, `validateRef(raw)` → ok or a reason, `refLast4(normalised)`. **The same module inside `submitPayment`** (C9, F6 prove it) | Off-by-one at 5/6 and 40/41; skip the case fold; strip only spaces or only dashes; count typed, not normalised; allow `/` or `#` | No dates |
| `shared/domain/paymentAmount.js` (on `money.js`) | D1, D2, D3, D5, D10, D12, D13, D14 | `readPaymentAmount(text, { maxCentavos })` → `{ centavos }` or `{ error: 'amount' \| 'over-limit', maxCentavos }`; `checkAmountCentavos(c, max)` shared with `submitPayment` (D7, D11 prove it). The parser's table is TC-07's PP rows | `>` vs `≥` at 0 and at the cap; let a minus through (PP-11 is TC-08-only); accept 3 decimals; hard-code ₱100,000.00 instead of `max` | No dates |
| `shared/domain/paymentPrefill.js` | A2, A3, A4, A6, A11 (NG-3 part held), A14 | `prefillAmount({ balanceCentavos, pendingCentavos, monthlyDuesCentavos })` → `{ amountCentavos \| null, line }`, floored at 0; `overpaymentHint({ amountCentavos, balanceCentavos })` | Drop the floor; swap the balance-first rule (A14); subtract pending twice; show the hint at exactly the balance | No dates |
| `shared/domain/dates.js` (Manila helpers) | A5, E1, E2, E3, E4, E7, E8 | `manilaToday(now)`, `validateDatePaid(isoDate, now)` → ok, `future`, `too-old` or `invalid`. **`now` is a parameter; no clock read inside** (TD-005) | Use UTC instead of Manila; 90 vs 91 days; exclusive vs inclusive ends; month arithmetic across the year end | **Yes**: `TZ=Asia/Manila` and `TZ=UTC` |
| `web/src/features/dues/proof-file.js` | G2, G3, G4, G11 | `checkProofFile({ type, size })` → ok, `not-image` or `too-large` (15,728,640 inclusive) | `<` vs `≤` at 15,728,640; MB vs MiB; accept `application/pdf` | No dates |
| `web/src/features/dues/pay-form-controller.js` | A13, B1, C10, D8, D9, E6, G1, G9, G10, H1, H2, H10, H11, H12, H13, I8, M2, M7 | Submit and attach handlers with injected **ports**: `payments.submit`, `uploader` (with progress events), `imageDecoder`, `draftStore`, `clock`, `toast`, `router` (leave events). No DOM | Remove the in-flight guard; clear a field on an error; upload before validating; recompute the date at submit; forget to clear the draft on success or leave; keep the file in the draft | **Yes** for E6, H11 and M2 (date default), both zones |
| `web/src/features/dues/pay-copy.js` | P1, P2, P3 | The copy of record, keyed by state and refusal reason (also the words for I2, I5, C1–C3, C5, C12) | Swap "set up yet" and "set up right now"; say "paid" for pending; change a glossary term | No dates |
| `web/src/features/dues/pay-fields.js` | F7, N3 | Field definitions as data: label, `inputmode`, `maxlength` 60, hint | Wrong `inputmode`; `maxlength` 40 | No dates |
| `web/src/features/dues/pay-form-state.js` | M4 | `payFormState({ view, isMember, qrConfig })` → `form`, `not-set-up` or `hidden` | Show the form in a staff view; show it with no QR | No dates |
| `functions/src/jobs/orphan-proofs.js` (rule only) | S3 | `orphanProofsToDelete(objects, paymentIds, now)` | 24 h `>` vs `≥`; delete when a payment exists | Instants only; run both zones anyway |

**Same-layer duplicates, run as one test reporting every id:** D5 with D12 (the cap; D12 adds the sign and comma), E3 with E7 (90 days; E7 adds the 00:20 Manila instant), G3 with G11 (over the size limit). D3, D10 and D13 also hit TC-07's PP-10, PP-5 and PP-11 rows (overlaps).

### Locator contract (asked of Dev)

TC-09's hooks for the statement and awaiting note, TC-11's for the bell and TC-02's for the view switch still apply.

| Screen | Element | Hook |
|---|---|---|
| Pay with QR card (10A) | Card, QR image, payee line, steps | `data-testid="pay-qr-card"`, `pay-qr-image` (an `img`, with `data-qr-upload-id`), `pay-qr-payee`, `pay-qr-steps` |
| | "Not set up yet" message (no form) | `data-testid="pay-qr-not-set-up"` |
| Fields | Amount, reference, date, file input | `data-testid="pay-amount"`, `pay-reference`, `pay-date`, `pay-proof-input` |
| | Attach / Change screenshot, file name, thumbnail | `data-action="attach-proof"`; `data-testid="pay-proof-name"`, `pay-proof-thumb` |
| | Amount line, over-payment hint, restored-typing line | `data-testid="pay-amount-line"` with `data-line="nothing-owed \| already-awaiting"`; `pay-overpay-hint`; `pay-draft-restored` |
| | Field errors, form-level error | `data-testid="error-pay-amount"`, `error-pay-reference`, `error-pay-date`, `error-pay-proof`; `error-pay-form` (offline, not linked, QR missing, server error) |
| | Submit | `data-action="submit-payment"` with `data-state="idle \| uploading \| saving"` |
| Payment list (10D) | Row, last four | `data-testid="payment-row"` with `data-payment-id` and `data-status`; `payment-ref-last4` |
| Every screen | Toast | `data-testid="toast"` |
| Routes | Dues & Payments, treasurer review | Stable paths named by Dev (M8 opens `#/approvals/payments/{id}` as a homeowner) |

**Emulator-only test seams (not locators), each gated so it can't exist in a staging or production build:** a fault switch that fails the notification write inside `submitPayment`'s transaction (B6); the clean-up job callable on demand (S2, S4, I9); error-monitoring reports written to the function log in emulator mode (C14, S1).

### Spec files

**New (planned, none written yet).** API specs are in `tests/specs/api/`, the staging spec in `tests/specs/staging/`, UI specs in `tests/specs/ui/`. Every spec gets the environment guard and a `// Concurrency:` line; all are planned parallel-safe (own fixtures, own payment ids and references per run).

| File | Layer | Cases |
|---|---|---|
| `api/submit-payment.spec.js` | API | B3, B4, B5, B7, B8, B9, B11, B12, B14, B15, D4, D6, D7, D11, E5, F6, F12, I6, J9, J11, J12, J14, J15 |
| `api/submit-payment-atomic.spec.js` | API | B6 (fault switch) |
| `api/payment-refs.spec.js` | API | C1, C2, C3, C4, C5, C9, C11, C12, C13 (blocked), C15 |
| `api/payment-refs-race.spec.js` | API | C6, C7, C8 |
| `api/submit-payment-retry.spec.js` | API | H4, H7, H8, H15, H16, H17, H18 |
| `api/submit-payment-stale.spec.js` | API | I1, I2, I3, I4, I5, I7, I9, I10, I11 (I2, I10, I11 per removal path; I5 and I7 share one set-up) |
| `api/submit-payment-roles.spec.js` | API | J1, J3, J4, J5 |
| `api/rules-payments.spec.js` | API | J6, J7, K5, K6, K10, K13, K14, K15, K18, K19 (blocked) |
| `api/storage-proofs.spec.js` | API | J2, J8, J10, J13, K1, K2, K3, K4, K7, K9, K12, K16, K17 |
| `api/payment-logs.spec.js` | API | C14, S1 |
| `api/proof-cleanup.spec.js` | API | S2, S4 |
| `api/payments-integrity.spec.js` | API | S5, S6 (at the end of the file's own sequence) |
| `staging/approvals-query.staging.spec.js` | API (staging) | B10 |
| `ui/pay-qr-form.spec.js` | UI | A1 (two zones), A7, A8 `@smoke`, A9 `@smoke`, F8, M1, M5, M6 |
| `ui/pay-qr-submit.spec.js` | UI | B2 `@smoke`, B13, G5, G8, H9 |
| `ui/pay-qr-offline.spec.js` | UI | H3, H5 |
| `ui/pay-qr-draft.spec.js` | UI | H6, H14, S7 |
| `ui/pay-qr-privacy.spec.js` | UI | K11 with K20 (one test, two viewers), M8 |
| `ui/pay-qr-a11y.spec.js` | UI | A15, N2, N4, N5, N6, N7, N9, N10 |
| `ui/pay-qr-phone.spec.js` | UI (`mobile`) | N1 |

**Smoke.** The plan's three smoke additions are cases, not new rows: item 1 is A9, item 2 is A8 and item 3 is B2, each tagged `@smoke` in its own spec. B2 is smoke's one write and uses a unique fixture reference per run.

**Changed (when the real app exists):** `navigation.spec.js` NAV-03, NAV-05, NAV-06 and NAV-07/08 re-run over the Pay with QR card. Support: fixtures HH-P, HH-A, HH-M, HH-X, HH-F, HH-Z, HH-D (seeded inactive), the staff set with TREAS-SOLO and S-TREAS-REMOVED's minted token, U-RACE-01…10; invented images IMG-OK, IMG-BIG, IMG-15, IMG-15P1, IMG-HEIC, IMG-PDF, IMG-BROKEN ("ZZ TEST PAYMENT", never a real screenshot); Admin SDK helpers for reservations, orphans with an old custom time and config edits; `.env.example` with names only.

### Automation order (highest consequence first)

1. **Harness:** environment guard, emulator seed (Auth, Firestore, Functions, Storage), fixtures and tokens, Admin SDK helpers, the fault switch, log capture.
2. **Household isolation and screenshot privacy:** J1–J8, J10, J13, J15, I10, I11, K1–K7, K9, K10, K12, K17, K18.
3. **One payment per transfer (money):** C1–C9, C12, C15, H4, H7, H8, H15–H18, B6, D7, D11, E5, F6, F12, J9, B15, I7.
4. **What a submit saves and who is told:** B3–B5, B7–B9, B11, B12, B14, I3, I4, I6, J11, J12, J14, D4, D6, K13–K16, C11, C14, S1.
5. **Unit domain (Dev, with the feature):** reference, amount, pre-fill, dates, file check, controller, copy, fields, form state, orphan rule.
6. **UI submit and smoke:** A8, A9, B2, A1, G8, H9, H3, H5, H6, H14, S7, K11, K20, M8, G5.
7. **Stale state, clean-up and integrity:** I1, I2, I5, I9, S2, S4, S5, S6; B10 on staging.
8. **Navigation and accessibility:** M1, M5, M6, A7, F8, B13, A15, N1, N2, N4–N7, N9, N10.
9. **Manual:** A10, G6, G7, N8 on real phones on staging; X1–X3.
10. **When answered:** C13 (provider question), K19 (NG-5); the held parts of A11 (NG-3), F12 (NG-1), H15–H18 (NG-4), I1 (NG-5).

### Implementation status

2026-12-07: **nothing automated.** Development is on hold until the owner closes the client deal, and the real app doesn't exist (`main` holds only the mock-ups). Every row is **Planned**, **Blocked** on the item it names, or Planned with an NG part held.

### Findings for QA

These are QE's reading of v1.1, for QA to accept or reject. QE changed no case beyond its Layer.

1. **H15 names NG-4 only under *Don't assert*,** while H16–H18 carry the NG-4 tag. QE treats H15 as NG-4 part held, the same as the others. Add the tag if you agree.
2. **Same-layer duplicates, each run as one test reporting every id:**
   - Unit: D5 with D12, E3 with E7, G3 with G11;
   - UI: K11 with K20 (same row, two viewers);
   - API: I5 and I7 share one set-up (I5 adds the cleanup and the refusal reason).
3. **`parsePesos()` rows are TC-07's (PP table).** D3 = PP-10, D10 = PP-5, D13 = PP-11 (the "refused here" half is TC-10's payment rule), D8 = PP-2 to PP-4. TC-10's Unit tests check only that the payment form uses the parser and applies the payment range. **D14 ("1800,50") has no PP row:** propose adding it to TC-07's table as PP-13. D10 and D3 then become cross-references reported by TC-07's tests.
4. **I2 and I5 assert the refusal reason at API, not the words on screen.** The words live in `pay-copy.js` (P3) and H9 is the one UI check that a refusal's message renders under the form. If you want the G-11 and G-12 messages shown in a browser, add one UI case; QE thinks H9 plus P3 are enough.
5. **B1, H1, H12, H13 and M4 moved below the layer their wording suggests** (reasons under *Where the cases went*). Their screens are covered by B2, H4 (server) and S7, and A9.
6. **A6's "still submits":** no API case submits more than is owed on its own, but B12 (₱2,300.00 against ₱1,800.00 owed) proves the server doesn't cap at the balance. A6 stays Unit for the hint.
7. **C14 and S1 name staging for log access.** QE plans them on the emulator, reading the captured function log, if Sol Arch confirms where error monitoring lands in emulator mode. Otherwise they become API (staging).
8. **Treasurer-screen halves belong to TC-12:** B7 (applied to dues), B10 (the Approvals list), I3 ("replaced on"), K12 (the review shows the screenshot). TC-10 asserts their data only.
9. **B13 (live bell) duplicates TC-11's live-listener check** in kind. See overlaps; QE keeps it at UI here until TC-11's triage says whether its test can report B13.

### For Sol Arch (and Dev)

1. **46 cases wait on an SA-001 follow-up** for REQ-010's Data changes. The most P1s are the Storage read rules (K1–K4, K9, K12, K17), the server-built proof path (J15) and the split document (B4, B14, K5, K10).
2. **`shared/domain/` has to carry three more rules, imported by both the form and `submitPayment`:**
   - `paymentRef.js` (normalise, validate, last four);
   - `paymentAmount.js` (range on top of `parsePesos()`);
   - `paymentPrefill.js` (centavos, floored at 0, your NG-3 view).

   If the reference or amount rule lives inside the function handler or the screen, 16 Unit cases move up to API or UI. Name the modules in SA-001 §9.
3. **An injectable `now()` in functions** (emulator-only override). Without it, E5 depends on the server's real date and can't run near Manila midnight, and E4, E7 can be proven only through the shared function at Unit. Still open from TC-04.
4. **The form controller needs ports** (callable, uploader with progress, image decoder, draft store, clock, toast, router). Without them, 18 Unit cases become browser tests and UI rises to about 26% of the plan.
5. **Emulator-only seams:** the transaction fault switch (B6), the clean-up job on demand (S2, S4, I9), and where error-monitoring reports land in emulator mode (C14, S1). Each must be unreachable outside the emulator.
6. **The Approvals query's composite index** goes into `firestore.indexes.json`; B10 proves it on staging.
7. **The orphan job's rule** as a plain function (S3), separate from the Storage listing.
8. **The real app needs a viewport meta** (DEF-001's lesson; N1).
9. **Journey ownership:** QE proposes that TC-12 owns the one pay by QR → approve → receipt Journey, because the approval is where the receipt is made and both roles meet. TC-10 contributes no Journey row.
10. **Still open from TC-04:** the test-folder layout (`tests/rules/` and `tests/e2e/` in SA-001 vs `tests/specs/…` in the triages).

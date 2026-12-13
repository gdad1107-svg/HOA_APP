# TC-07: Dues rate and QR payment settings (v1.2)

| | |
|---|---|
| Enhancement / fix | Enhancement: Settings → "Dues and payment" card (monthly dues, payee name, account label, payment instructions) and "Payment QR code" card, written by two callables; typed confirmation and officer alerts on a QR replacement; advisory QR read-back; homeowner Pay card reads the result. **v1.1 adds** (REQ-007 r5): first-upload alerts and "set up" wording, the first-run toast, the homeowner sub-heading with the billed and the next rate, one log entry per field, "No changes to save.", the 25% rule both ways and on the first save, the shared peso parser, field limits and copy, the exact 2 MB limit, the forgiving typed confirmation, the whole-image hint, putting back an earlier upload, the server's file-signature check, the `config/settings` closed key list, the unsaved-changes prompt, alert targets by role and the Escape rule |
| Version | **v1.2** (file name unchanged) |
| Source | [REQ-007 Dues rate and QR payment settings](../requirements/REQ-007-dues-and-payment-settings.md), **Approved** 2026-11-28 (r4, "Approve all as shown"), Option A; decisions 2 (all three QR protections), 3 (read-back, advisory), 4 (treasurer only); Sol Arch's changes applied in r3. **v1.1: r5** (gap answers G-1 to G-20, no new owner decision; [GAP-ANSWERS-TC-05-11](GAP-ANSWERS-TC-05-11.md) § TC-07). Follow-ups read: REQ-006 r5 (G-4, G-5 sentences), REQ-009 r5 (sub-heading), REQ-011 r5 (QR alert routes). **v1.2 plans against r6** (approved 2026-12-13): R1-BLOCKED-CASES-PROPOSALS Q3 (`config/settings` holds only the two invitation expiry fields in R1), Q16 (tag 59 working default), Q17 (P6 Planned for S3), Q25's effect (receipt settings live in `config/receipt`, never `config/settings`); REQ-046 r3.1 SR3-4 (shared core `parsePesoToCentavos()`: "1,80", "1 800" and "-1800" refused; 20-character cap). Also read: REQ-011 r7 (board notices to `activityLog`), REQ-013 r8. See "Re-alignment (2026-12-13)" |
| Depends on / precedent | [REQ-002 Roles](../requirements/REQ-002-roles-and-permissions.md) (treasurer only, `staff/{uid}` check, L-004; admin "non-financial Settings"), [REQ-006 Activity log](../requirements/REQ-006-activity-log.md) (`settings.changed`, `settings.qrReplaced`), [REQ-011 Notifications](../requirements/REQ-011-in-app-notifications.md) (QR alerts). Readers: [REQ-008 Billing](../requirements/REQ-008-monthly-billing-run.md) (rate snapshot, stale-preview refusal: TC-08), [REQ-009 Statement](../requirements/REQ-009-statement-of-account.md) (Dues & Payments), [REQ-010 Submit payment](../requirements/REQ-010-submit-qr-payment.md) (QR shown, `qrUploadId` recorded, `maxPaymentCentavos`), [REQ-004](../requirements/REQ-004-invite-and-link.md) (invitation expiry lives on `config/settings`, not here) |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (**Open**: no viewport meta; the homeowner Pay card and the treasurer's card must work at 375 px, see TC-07-Q1, Q2). No defect is open in this area |
| App version | **Anticipated.** No application code exists; `main` at `9ace525` holds the mock-up, whose settings form (`index.html` lines 870–877, handler line 1469) writes `S.settings` in the browser, offers "Use sample QR" (`clearQr`, line 1409) and shows "SAMPLE QR" (line 607). This REQ replaces all of that. Approved UX: screens 7A–7E of [req-005-011-mockup.html](../mockups/req-005-011-mockup.html) |
| Source files / functions touched (anticipated) | Callables `saveDuesSettings({changes, seenUpdatedAt})`, `replacePaymentQr({uploadId, seenUpdatedAt})`; Firestore document `config/payment` (read by every signed-in user, written only by functions); `config/settings` (admin cards, unchanged); Storage path `config/payment-qr/{uploadId}` with `uploaderUid` metadata and create-only rules (cross-service `firestore.get()` on `staff/{uid}`); QR decoder (jsQR / `BarcodeDetector`) and the EMVCo tag-59 / CRC parser; `notifications` writes; `auditLog` through the shared helper; the daily job that deletes orphaned uploads; Settings card, QR dialog, homeowner Pay card on Dues & Payments |
| Architecture | SA-001 r3 **Final** §3, §4.2 (`config/settings`, Storage `config/payment-qr.png`), §8.3. **REQ-007 departs from SA-001**: settings move to `config/payment`, written by callables; the QR path gains an upload id. These come from **Sol Arch's REQ-007 review**, not yet folded into SA-001; cases that assert them are tagged **Provisional — design**. **(v1.1 review)** SA-001 §4.2 still lists `config/payment-qr.png` as written by the admin office; folding REQ-007's shape into SA-001 is Sol Arch's own follow-up. Until then every *Provisional — design* tag stays |
| Environment | **Firebase Emulator Suite (Auth, Firestore, Functions, Storage) or `hoa-portal-staging` only. Never production.** Every QR image is a test image; staging's sample QR is marked "TEST, DO NOT PAY". No real HOA, bank or e-wallet QR code is used in any case. Both brands |
| Author / date | QA, 2026-11-28 (v1); QA, 2026-11-29 (v1.1) |
| Status | **v1.2 approved by the owner, 2026-12-13 ("Approve, send gaps"), R1 re-alignment.** Ready for QE triage of the new and rewritten cases (Layer `TBD — QE`); the new BA gaps are sent to the BA and are not decided by this approval, QA 2026-12-13. Earlier: **v1.1 approved** by the owner, 2026-12-07 ("Approve all seven", in the S2 plans session). Ready for QE triage. New BA gaps NG-n are not decided by this approval. Drafted as v1.1 (2026-11-29). Aligns to REQ-007 r5: every v1 gap G-1 to G-20 is answered and resolved in its cases (tag "(v1.1: G-n)"); 67 cases added, 47 changed, 3 retired (209 ids, 206 active, 84 P1), including the fixes from the v1.1 QA peer review ("Pass with fixes") and Sol Arch's review ("Supports with fixes"), 2026-12-07; new BA gaps NG-1 to NG-7 are listed at the end and hold only the part of a case they name. History: v1 approved by the owner 2026-11-28 ("Approve, send gaps"); not yet QE-triaged, so every case is `TBD — QE` |

**Tags used on cases**

- **Provisional — design**: asserts a name or shape from Sol Arch's REQ-007 review, not yet in SA-001 Final. **(v1.1)** Also used for the server's file-signature check (G-14), which Sol Arch confirmed in the v1.1 review but SA-001 doesn't carry yet.
- **(v1.1: G-n)**: the expected result follows REQ-007 r5's answer to v1 gap G-n; the v1 "waits for BA" hold is removed. **(v1.1: r5)**: a case added for a new r5 scenario or rule.
- **NG-n** (v1.1): one part of the expected result depends on a new gap for the BA (listed at the end). The case says which part; the rest is runnable.
- **Blocked — spike**: depends on the QR Ph tag-59 spike (REQ-007 open question).
- **Staging note**: controllable server clock, two sessions at once, injected failure, admin SDK access, a direct Storage upload.
- **Lane: exclusive — asserts {figure}** (v1.1 review): `config/payment` is one document for the whole app, so a case asserting an app-wide figure from it (or the app-wide officer roster) can't share a run with cases that write it.
- **Clock** (v1.1 review): date cases take "now" passed in or from the controllable clock, never the real date, and run in Asia/Manila and in UTC.
- **Server half `…s`** (v1.1 review): where a case checked both the screen message and the callable refusal, the screen half keeps the id and the server half takes the same id with `s` (e.g. C1 and C1s). Server halves name no screen wording.

**One behaviour per case.** A validation case checks one rule; a permission case one decision; a screen case one display. Callable cases state the stored outcome and name no screen wording.

---

## Roles and what crosses between them

| Role | In this feature |
|---|---|
| **Treasurer** (`treasurer`) | Edits dues, payee name, account label, instructions; uploads and replaces the QR code. Gets the self-alert. Other treasurers get the officer alert |
| **Board** (`board`) | Doesn't see the card. Gets the officer alert. Reads the activity log entries |
| **Admin office** (`admin`) | Sees the card read-only with "Only the treasurer can change dues and payment settings." Edits other Settings cards (`config/settings`). Reads the activity log |
| **Homeowner** | Reads the result on Dues & Payments: QR with "SCAN TO PAY", "QR code updated {date}", payee name, account label, instructions; or "Online payment isn't set up yet…" |
| **Guard** | Reads `config/payment` as a signed-in user (see M10); no screen |
| **Developer** (script) | Sets `maxPaymentCentavos` |

### Test fixtures (invented; QE maps them to `.env`)

| Account | Who |
|---|---|
| S-TREAS | ZZ Carmela Cruz, `treasurer` |
| S-TREAS-2 | ZZ Second Treasurer, `treasurer` |
| S-TREAS-HO | ZZ Treasurer Homeowner, `treasurer` and member of HH-C |
| S-ADMIN | ZZ Paolo Aquino, `admin` |
| S-BOARD-1, S-BOARD-2 | ZZ Board D1, ZZ Board D2, `board` |
| S-GUARD | ZZ Guard G1 |
| S-EXTREAS | ZZ Removed Treasurer (role removed, ID token still valid, L-004) |
| U-JUAN | ZZ Juan Dela Cruz, homeowner, member of HH-A (Blk 4 Lot 12) |
| U-MARIA | ZZ Maria Santos, homeowner, member of HH-B |

| Settings state | Contents |
|---|---|
| **SET-NONE** | No `config/payment` document (never saved) |
| **SET-RATE** | Dues ₱1,800.00, payee "ZZ Greenfield Homes HOA", account label "ZZ HOA Collection Account", instructions set; no QR |
| **SET-FULL** | SET-RATE plus a current QR (QR-HOA), uploaded by S-TREAS on Dec 2, 2026 |
| **BILLED-NOV** | November 2026 billed at ₱1,800.00 for the fixture households (TC-08 fixtures) |
| **NO-RUN** (v1.1) | No period ever billed and no `config/billing.firstPeriod` |
| **FIRST-DEC** (v1.1) | No period ever billed; `config/billing.firstPeriod` = December 2026 |

| Image | What it is |
|---|---|
| **QR-HOA** | Generated EMVCo test payload with tag 59 = "ZZ GREENFIELD HOA", valid CRC, PNG 40 KB |
| **QR-HOA-2** | Different valid test payload, tag 59 = "ZZ GREENFIELD HOA INC", JPEG 60 KB |
| **QR-P2P** | Valid test payload with no tag 59 |
| **QR-NOQR** | A photo with no QR code |
| **QR-DAMAGED** | QR-HOA with the CRC (tag 63) altered |
| **QR-LONGNAME** | Tag 59 at the profile's maximum length (cut-off name) |
| **QR-MARKUP** | Tag 59 = `<img src=x onerror=alert(1)>` |
| **QR-TWO** | One image containing two different QR codes |
| **FILE-9MB**, **FILE-PDF**, **FILE-HEIC**, **FILE-WEBP**, **FILE-SVG**, **FILE-GIF** | Wrong size or type |
| **FILE-2MB-EXACT**, **FILE-2MB-PLUS1** | Valid QR PNG of exactly 2,097,152 bytes, and one of 2,097,153 bytes (v1.1: G-9) |
| **FILE-SPOOF** | PDF bytes with a `.png` name and `image/png` content type |
| **QR-TEST** | Staging sample QR marked "TEST, DO NOT PAY" |
| **FILE-SIGSPOOF** (v1.1) | PDF bytes stored as `image/png`, under 2 MB, with the caller's `uploaderUid` (placed by direct upload or admin SDK), for the server's signature check |

All payloads are generated test strings, not any real account's code. "Today" is built from local Manila today; dates show the arithmetic, reproduced with a controllable server clock.

### Round-trip register

Treasurer writes → homeowners, billing, other officers and staff read. One row per field. **(v1.1)** marks a row added or changed for r5.

| # | Field | Written where, by whom | Read back where, by whom | Cases |
|---|---|---|---|---|
| 1 | `config/payment.monthlyDuesCentavos` | `saveDuesSettings`, treasurer | Settings card field (treasurer; admin read-only) after reload; saved toast "{period} will bill {amount}" or, before the first run, "The first billing run will bill {amount}" (v1.1, G-2); billing card "Rate {amount} per household" and preview (treasurer, TC-08); every new bill's amount (homeowner statement, TC-08 / REQ-009); **homeowner sub-heading** "Monthly dues {latest billed rate} · {new rate} from {next period}" while the saved rate differs from the latest bill, the saved rate alone when there are no bills (v1.1, G-3; REQ-009 r5); activity log "from {old} to {new}" (staff) | A1, A2, A4, A6, A7, A13, A14, A15, A20, J1 |
| 2 | `payeeName` (trimmed, 1–80, v1.1) | `saveDuesSettings` | Homeowner Pay card "Pay to {payee}"; QR alt text "Payment QR code for {payee name}"; activity log with old and new value (staff; v1.1, G-4) | A8, C10, F4, F7, J2 |
| 3 | `accountLabel` (trimmed, ≤ 60, optional, v1.1) | `saveDuesSettings` | Homeowner Pay card under the payee; activity log with old and new value (staff; v1.1, G-4) | A9, C6, J7 |
| 4 | `instructions` (trimmed, ≤ 500, line breaks kept, plain text, v1.1) | `saveDuesSettings` | Homeowner Pay card; statement PDF footer (REQ-009, the mock-up's line 1029 shows it there). Activity log: **field name only, deliberately no text** (v1.1, REQ-006 r5 G-5) | A10, C12, J6 |
| 5 | `qrPath`, `qrUploadId` | `replacePaymentQr` | Homeowner Pay card image (every signed-in homeowner), on the next open or reload, never live (v1.1, G-12); REQ-010 payment records `qrUploadId` → treasurer's Approvals "Paid using the QR code replaced on {date}" (S3, REQ-012) | D1, F2, F8 |
| 6 | `qrUpdatedAt` | `replacePaymentQr`, server time | Homeowner "QR code updated {date}"; notification text "…on {date}" (officers, replacer) | F3, E1, E2, T3 |
| 7 | `qrUpdatedBy` | `replacePaymentQr` | Officer alert "replaced by {name}" / "set up by {name}" (other treasurers, board; v1.1, G-1); activity log actor (staff). **Deliberately not shown** to homeowners | E1, E6, J3, J5 |
| 8 | `updatedAt` | Both callables; **not moved by a save with no changed field** (v1.1, G-5) | **Deliberately not shown**; the stale-edit refusal "Someone else changed these settings…" (treasurer). Once the document exists, `seenUpdatedAt` must be present and not in the future (v1.1 review) | G1, A12, A17, G8–G12 |
| 9 | `maxPaymentCentavos` | Developer script only; `saveDuesSettings` refuses it and every other key outside its closed list (v1.1 review, S5) | REQ-010 amount validation (homeowner payment form; TC for REQ-010). **Not shown** on this card | S5 |
| 10 | Storage `config/payment-qr/{uploadId}` (previous images kept) | Treasurer upload, create only | Current: homeowner Pay card. Previous: **deliberately not shown** (no history screen, out of scope); kept for put-back (by re-upload, or an earlier own upload id by call, v1.1, G-13) and the audit entry | D9, D10, H8, K2 |
| 11 | `notifications` QR alert (other treasurers, every board member), **on the first upload too, "set up" wording** (v1.1, G-1); route `settings` for treasurers, `activityLog` type Settings for board (v1.1, G-19) | `replacePaymentQr`, same transaction | Bell of each recipient (REQ-011); pressing it opens Settings → Dues and payment (treasurer) or the Activity log filtered to Settings (board); the stored route code is checked (v1.1 review). Removed officers get none (E15) | E1, E3, E4, E6, E15, P7, P12 |
| 12 | `notifications` self-alert (the replacer), "You set up…" on the first upload (v1.1) | `replacePaymentQr` | Bell of the replacer | E2, E13 |
| 13 | `auditLog` `settings.changed`, **one per changed field** (v1.1, G-4), `settings.qrReplaced` (`before: null` on the first upload, v1.1, G-1) | Both callables, same transaction | Activity log (treasurer, board, admin office; TC-06-A13–A16) | J1–J7 |
| 14 | QR read-back name (tag 59), **first code found** (v1.1, G-11) | Nothing stored (screen only) | The treasurer's preview "This QR code says it pays: {name}" | D5, D18 |
| 15 | `config/billing.firstPeriod` (v1.1, read only here) | REQ-008 billing setup (treasurer) | This card's toast before the first run (treasurer) | A13, A14 |
| 16 | Unsaved typing on the card (v1.1, G-18) | Treasurer, on screen | "Leave without saving?" prompt; browser leave warning | P5, P8–P11 |

No read-back cell is empty.

### QR state enumeration

Rule under test (Storage, v1.1 review): create only, signed in, by an active treasurer, PNG or JPEG content type, metadata never rewritten (H1–H5, H16–H18). Rule under test (callable): `replacePaymentQr` makes an upload current only if the object exists at `config/payment-qr/{uploadId}`, is PNG or JPEG by declared type **and by its first bytes** (v1.1, G-14), ≤ 2,097,152 bytes (v1.1, G-9), uploaded by the caller, **is not already current** (v1.1, G-13), and `updatedAt` hasn't moved. One row per prior state of the QR setting; one column per event.

| Prior state ↓ / event → | Upload a valid image and confirm | Cancel the dialog after upload | Confirm with someone else's uploadId | Confirm with an uploadId that doesn't exist | Confirm with an older, previously current uploadId of one's own | Confirm with the current uploadId (v1.1) | Daily clean-up job | Homeowner opens Dues & Payments |
|---|---|---|---|---|---|---|---|---|
| **No QR** (SET-NONE / SET-RATE) | Becomes current; "set up" alerts, self-alert, owner alert, `settings.qrReplaced` with `before: null` (v1.1, G-1: D1, E6, E13, J5) | Stays "No QR"; upload orphaned (D11) | **Refused** (H6) | **Refused** (H7) | n/a | n/a | Orphan > 168 h deleted (K1, K5) | "Online payment isn't set up yet…" (F1) |
| **Current QR A** | B current, A kept, "replaced" alerts sent (D2, E1) | A stays current; upload orphaned (D11) | **Refused**; A stays (H6) | **Refused**; A stays (H7) | Not offered on screen; by call: **allowed** with the usual alerts and entry if own upload (v1.1, G-13: H8), else refused (H6) | **Refused** "This is already the payment QR code."; no alert, no entry (H14) | A kept (current) (K2) | A with "SCAN TO PAY" and A's date (F2, F3) |
| **Current B, previous A** (A named in an audit entry) | C current; A and B kept (D9) | B stays | **Refused** | **Refused** | Put-back by uploading A's image again (D10), or A's own id by call (H8) | **Refused** (H14) | A kept (in audit), B kept (current) (K2) | B (F2) |
| **Upload made but never confirmed** (orphan, ≤ 168 h, exactly 168 h included) | n/a | n/a | n/a | n/a | n/a | n/a | Kept (K3, v1.1: G-17) | Not shown |
| **Orphan, > 168 h** | n/a | n/a | n/a | n/a | n/a | n/a | Deleted (K1, K5) | Not shown |

**Dues amount enumeration** (B-block; v1.1, G-7 shared `parsePesos()`): empty · 0 · 0.01 · 1,800.00 · "1,800.00" · " 1800 " · "₱1,800" · "₱₱1800" · "1,80,0" · 1,850.50 · 1,850.555 · 100,000.00 · 100,000.01 · "1,800,000.00" · 150,000 · −1 · "1e3" · "18OO" · **(v1.2, r6 core)** "1,80" · "1 800" · "-1800" · "−1800" (U+2212) · "+1800" · ".5" · 20 and 21 characters. **25% check (v1.1, G-6, strictly more than 25%, both ways):** 1,800 → 2,250.00 (exactly +25%, no ask), 2,250.01 and 2,251 (ask), 1,350.00 (exactly −25%, no ask), 1,349.99 and 180 (ask), first-ever save (always asks).

---

## Test plan

### 1. Smoke

No new menu item: the cards live in Settings, which smoke already opens for the treasurer (SMK-admin-settings, mock-up). **Smoke additions for QE:**

1. Settings shows the **"Dues and payment"** and **"Payment QR code"** cards for the treasurer (fields and buttons present, no page error).
2. The same cards render **read-only** for the admin office with "Only the treasurer can change dues and payment settings."
3. The homeowner's **Dues & Payments** shows either the QR with "SCAN TO PAY" or "Online payment isn't set up yet. Pay at the admin office for now." and never "SAMPLE QR" (the mock-up's sample canvas must be gone).

**(v1.1)** Smoke unchanged by r5: no new screen, tab or role-visible area (the unsaved-changes prompt and the board's alert target are inside screens smoke already opens).

### 2. Acceptance

| REQ-007 scenario | Cases |
|---|---|
| A new rate applies from the next billing run only | A1, A2, A3, A4; stale preview refusal: TC-08-B9 |
| A large change is confirmed first | B10, B11, B12 |
| An invalid rate is not saved | B1, B2, B2s, B3 |
| Centavos are kept exactly | B5, B6 |
| A rate above the sanity cap is refused | B8, B9 |
| (v1.1, `@r5-changed`) Uploading the real QR code | D1, D21, F2, F3, F5, E6, E13, J5 |
| Replacing the QR code alerts the other officers | E1, E2, J3, E5, D9 |
| No other officer has an account to alert | E7, E8 |
| Shows what the QR code says it pays to | D5, D6, D7, D8 |
| A file that is too big or not an image | D12, D13 |
| Before any QR code is set up | F1 |
| Two treasurers edit at once | G1, G2; (v1.1 review) G8, G10 |
| Pressing Save twice saves once | G3, G4; (v1.1 review) G8, G9, G12 |
| The admin office sees the settings read-only | P3, M3, M4, H3 |
| A homeowner cannot change settings | M1, M4, H4 (M5 retired) |
| Every settings change is logged | J2 |
| (v1.1) Saving the rate before the first billing run (G-2) | A13, A14 |
| (v1.1) Homeowners see the rate they were billed and the next one (G-3) | A7, A15, A16, A20 |
| (v1.1) One log entry per changed field (G-4) | J7, A11, J6 |
| (v1.1) Saving with nothing changed (G-5) | A12, A17, A18, A19 |
| (v1.1) When a dues change is confirmed first (outline, 5 rows) | B13 (2250, 2251), B17 (1350), B18 (180), B14 (never set); B19 |
| (v1.1) How a typed amount is read (outline, 5 rows) | B20 ("1,800.00"), B21 (" 1800"), B22 ("₱1,800"), B23 ("1,80,0"), B15 ("1e3"); B24, B25; shared table PP-1 to PP-12 |
| **(v1.2) `@r6-changed` outline rows "1,80", "1 800", "-1800"; shared core `parsePesoToCentavos()`** | B27 ("1,80"), B28 ("1 800"), B16 ("-1800"); length cap B29; shared table PP-11 to PP-19 |
| **(v1.2) r6 Data changes: `config/settings` in R1 is the two invitation expiry fields; receipt settings never there (Q3, Q25)** | M12 (allowed, both fields), M7 (receipt keys refused), M13 |
| **(v1.2) r6 Open questions: tag 59 working default (Q16)** | D5 (runs now), D6; X2 stays Blocked on test codes |
| (v1.1) Payee name, account label and instructions limits (G-8) | C1, C2, C3, C4, C6, C10, C11, S3, S6; server halves C1s, C2s, C3s, C4s, C6s, C10s, S3s, S6s |
| (v1.1) The 2 MB limit is exact (G-9) | D14, H12, H13 |
| (v1.1) The typed confirmation forgives case and spaces (G-10) | D3, D23 |
| (v1.1) The whole image is shown before confirming (G-11) | D22, D18 |
| (v1.1) Putting back an earlier QR code (G-13) | D10, H8, H14 |
| (v1.1) A file that is not really an image (G-14) | H15, H17, H10 (on-screen message: NG-1), H19 (NG-1) |
| (v1.1) Leaving with unsaved changes (G-18) | P5, P8, P9, P10, P11 |
| (v1.1) A board member's QR alert opens the Activity log (G-19) | P12; TC-06-P8, TC-11-E11 (v1.2: P7 retired, PB-6) |
| (v1.1) Escape on the QR dialog (G-20) | Q10, Q5, Q11, D11 |

No acceptance criterion is without a case. H10's on-screen message waits on NG-1; the server refusal that the scenario requires (H15) is runnable.

### 3. Regression

- **Billing (REQ-008, TC-08)** reads `config/payment.monthlyDuesCentavos` for the card, the preview and the run's rate snapshot, and refuses a stale preview. A wrong rate here bills 623 households wrong. Run TC-08's A, B and G blocks after any change to this card.
- **Homeowner Dues & Payments (REQ-009 / REQ-010)**: the Pay card, the "not set up" state, the payment form being hidden without a QR, and REQ-010's `qrUploadId` recording. The mock-up's `qrwrap` block (`index.html` 607–608) and the payment form must be re-checked once ported.
- **`config/settings` vs `config/payment` split.** REQ-004's invitation-expiry card and the booking pause (story 34) stay on `config/settings`, which the admin office edits. Re-run TC-04's expiry-settings cases (E11–E15) to prove the split didn't break them, and M7 here to prove no admin rule widens into dues.
- **Storage rules** gain a cross-service `firestore.get()` for the first time. A mistake could block every other Storage path (payment proofs in REQ-010). Re-run REQ-010's upload rules once they exist.
- **Notifications (REQ-011)**: officer alerts are the first staff-to-staff notifications; REQ-011's "Staff get notifications for their role" and "A removed staff member gets no new notifications" apply.
- **Activity log (TC-06)**: A13–A16 depend on this TC's writes.
- **Shared money formatting** (`shared/domain/money.js`): centavos ↔ pesos conversion is new here (1850.50 → 185050). Every peso figure in the app uses the same module.
- **(v1.1) Shared peso parser `parsePesos()` (G-7)** is used by this card, REQ-008's opening balances (minus allowed) and REQ-010's payment amount. A change to commas, "₱" or spaces here changes what homeowners can type as a payment and what an opening balance stores. TC-08 and TC-10 reference the shared PP table (B block) instead of repeating its rows; re-run their opening-balance and amount cases alongside B20–B25. **(v1.2, r6)** The parser is now one core, `parsePesoToCentavos()`, with four wrappers (dues, payment amount, opening balance, REQ-046 correction). A change to the core moves all four: re-run PP-1 to PP-19 with TC-08-J19, TC-10's D-block amount cases and TC-46's correction-amount outline. Behaviour that changed from r5: inner spaces ("1 800") were removed and are now refused; "1,80" is refused.
- **(v1.2, Q25) Receipt settings moved to `config/receipt`** (REQ-013 r8, treasurer-only `saveReceiptSettings`). The admin office's `config/settings` rule must keep refusing them (M7); TC-13 owns the receipt card.
- **(v1.1) Homeowner sub-heading (REQ-009 r5, G-3)** now reads both the household's latest bill and `config/payment`; re-run TC-09's header / sub-heading cases with A7, A15, A16, A20.
- **(v1.1) Notification route codes (REQ-011 r5, G-19)**: the QR alerts route by role (treasurer Settings, board Activity log). Re-run TC-11's "open a notification" cases for staff; TC-06's Settings type filter is the board's landing page.
- **(v1.1) NAV-06 Escape rule** now has a stated exception for dialogs holding input (G-20, same as REQ-012's reject dialog); re-run NAV-06 so the general rule still holds for empty modals.
- **(v1.1) `config/settings` closed key list (G-15)**: a closed list can refuse a legitimate key the admin office needs (invitation expiry; the booking pause later). Re-run TC-04 E11–E15 and V-block expiry cases.
- **Open defect DEF-001**: the homeowner Pay card at 375 px.

**Existing specs and screens QE should re-run:** `smoke.spec.js` SMK-admin-settings, SMK-owner-dues; `navigation.spec.js` NAV-06 (Escape closes a modal; **v1.1:** the QR dialog is an exception once it holds input, G-20, see Q5 / Q10), NAV-07 / NAV-08; TC-04 E11–E15; TC-02 rules matrix rows for `config/*` (new rows for `config/payment` and Storage `config/payment-qr/`); **(v1.1)** TC-08 opening-balance input, TC-09 sub-heading, TC-10 amount validation, TC-11 staff notification routing, TC-06 Settings type filter.

**Not affected:** invitations themselves, the household directory, bookings, vehicles, guard screens.

### Known failure patterns, checked

| Pattern | Applies? | Cases |
|---|---|---|
| Copy promises what the code doesn't do | Yes: "The next billing run (December 2026) will bill ₱2,000.00"; "The other treasurers and the board will be told"; "the previous image is kept"; "Bills already created keep their amount" | A2, A3, E1, D9, A4 |
| A value written for one role, never shown back | Yes: account label, instructions, `qrUpdatedBy`, previous images | Register rows 3, 4, 7, 10 |
| Status-gated rule checked for one transition only | Yes: QR replacement from each prior state | QR state enumeration; D, H blocks |
| Same concept, different word on another screen | Yes: "Payee name shown to homeowners" vs the mock-up's "Payee name shown on the QR"; "Upload QR code" vs "Replace QR code"; "Monthly dues"; **(v1.1)** "set up" vs "replaced" across dialog, alerts and log | R1, R2, R3 |
| Dates computed in UTC where the user means local | Yes: "QR code updated {date}" and alert dates near Manila midnight; the toast's "next billing run" period on the 1st | T1, T2, T3, A5 |
| A derived figure doesn't refresh after a related write | Yes: billing card rate, homeowner sub-heading (billed vs next rate, v1.1), homeowner QR image after replace | A6, A7, A15, F6, F8 |
| Zero and "not set" look the same | Yes: no rate vs ₱0 (refused); no QR vs a QR; **(v1.1)** no bills vs billed (sub-heading), no change vs a change (A12), first save vs later save (B14) | B2, S1, F1, A20, A12, B14 |
| A write silently refused by security rules | Yes: admin and homeowner writes; stale edit; **(v1.1)** `config/settings` keys outside the closed list; "No changes to save." must be a stated outcome, not silence | M-block, H-block, G1, M7, A12 |
| Double-tap / two devices create duplicates | Yes: Save twice; "Use this QR code" twice; two treasurers | G3, G4, G5 |
| Stale reference | Yes: settings changed since opened; QR replaced while a homeowner's page is open | G1, F8 |
| Backdrop click loses work or leaves stale state | Yes: QR dialog holds an upload; large-change dialog; **(v1.1)** leaving the card with unsaved typing | Q5, Q10, Q11, B12, D11, P5, P8, P9 |
| A modal appearing mid-flow blocks the next action | Low: announcement pop-up during the QR dialog | P6 |
| Assumed SDK/network behaviour baked into a case | Yes: `BarcodeDetector` availability, offline save | D15, Q8 |
| Data leaking across households or roles | Yes: guard and signed-out reads of `config/payment` (v1.1: guard and not-linked reads intended, G-16); QR alert recipients; **(v1.1)** instruction text kept out of the log | M8, M9, M10, E4, J6 |

### Scenario list by mandatory type

- **Negative**: empty, zero, negative, non-numeric, exponent, misplaced commas, two "₱", 3 decimals, over the cap; payee empty, spaces only or 81 characters; label 61; instructions 501; first save missing payee or dues; wrong file types and sizes, spoofed type (screen and server signature check), SVG; no QR found, damaged QR; wrong typed confirmation (misspelt, internal space); the current upload id again; stale edit; admin, board, guard, homeowner and removed-treasurer writes; someone else's or a missing upload id; overwrite and delete in Storage; dues and QR keys in `config/settings`. **(v1.1 review)** Keys outside `saveDuesSettings`'s closed list; `seenUpdatedAt` absent, null or in the future; two direct calls at once; lost response then retry; metadata rewrite, `application/pdf` upload and signed-out upload in Storage; signed-out callable calls; board, homeowner and guard writes of an allowed `config/settings` key; clean-up reaching outside its folder. B, C, D, G, H, K, M, S blocks.
- **Boundary**: ₱0.01, ₱100,000.00 vs ₱100,000.01; 25% exactly vs just over, both directions; first-ever save; payee 1 and 80 characters (and 80 plus surrounding spaces); label 60; instructions 500; file of 2,097,152 vs 2,097,153 bytes on screen, in Storage and in the callable; orphan at exactly 168 hours vs 168 h + 1 min; alert and "updated" date at 23:59 / 00:00 Manila; toast on the 1st vs the 2nd, before the first run with and without `firstPeriod`; sub-heading with no bills, with saved = billed, and saved ≠ billed; change reverted to the original value. A, B, C, D, H, K, T blocks.
- **Usability**: labels and hints, ₱ prefix outside the field, decimal keypad, errors under the field and announced, validate on blur, typing kept on error, instructions counter, dialog focus, typed confirmation labelled, whole-image hint, alt text, 375 px, loading and empty states, tap targets, "No changes to save." instead of silence. Q-block, C11, D22, A12.
- **Navigation**: Settings for treasurer and admin; board has no card; homeowner and guard can't open Settings; dialog Cancel, Escape (empty dialog only) and backdrop; after save; leaving with unsaved typing (Stay, Leave, browser warning, no prompt when clean); the QR alert opens Settings for a treasurer and the Activity log for a board member. P-block, Q10, Q11.

---

## A. Dues rate: save and what it applies to

#### TC-07-A1: Saving 2000 stores ₱2,000.00 as 200000 centavos
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** Provisional — design
- **Setup:** SET-RATE, BILLED-NOV.
- **Action:** Change "Monthly dues" to 2000; "Save settings"; read `config/payment`.
- **Expected:** `monthlyDuesCentavos` = 200000; the field reads "2,000.00" after reload.
- **Don't assert:** `updatedAt` value.

#### TC-07-A2: The rate-change toast names the next period and the new amount
**Priority** P1 · **Type** UI/UX · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
**Clock:** "now" is passed in or set on the controllable clock, never the real date; run with the runner's zone at Asia/Manila and again at UTC (review, owner's date rule).
- **Setup:** As A1; November 2026 is the last billed period; today Nov 28, 2026.
- **Expected:** "Saved. The next billing run (December 2026) will bill ₱2,000.00 per household."
- **Don't assert:** toast duration.

#### TC-07-A3: The toast's promise holds: the next billing preview uses the new rate
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Lane:** exclusive — asserts the billing card's rate and the December preview, both read from the single `config/payment`
**Role:** Treasurer. **Tags:** —
- **Action:** After A1, open Collections → Monthly billing and "Generate December 2026 billing".
- **Expected:** Card sub-line "Rate ₱2,000.00 per household"; preview "… bills of ₱2,000.00 each …".
- **Don't assert:** totals (TC-08).

#### TC-07-A4: Bills already created keep their amount after a rate change
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer; data check. **Tags:** —
- **Setup:** BILLED-NOV.
- **Action:** Save ₱2,000.00; read every November 2026 bill; U-JUAN opens Dues & Payments.
- **Expected:** Every November bill's `amountCentavos` is still 180000; U-JUAN's November line still reads ₱1,800.00.
- **Don't assert:** —

#### TC-07-A5: The toast names the period correctly on the 1st, before that period is billed
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: controllable server clock · (v1.1: G-2)
**Clock:** "now" is passed in or set on the controllable clock, never the real date; run with the runner's zone at Asia/Manila and again at UTC (review, owner's date rule).
- **Setup:** Today Dec 1, 2026 08:00 Manila; November billed, December not yet.
- **Expected:** "…The next billing run (December 2026)…". The no-run cases are A13 and A14 (v1.1: G-2).
- **Don't assert:** —

#### TC-07-A6: The billing card's rate line updates after a save
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Lane:** exclusive — asserts the billing card's rate line, read from the single `config/payment`
**Role:** Treasurer. **Tags:** —
- **Action:** Save ₱2,000.00; open Collections.
- **Expected:** "Rate ₱2,000.00 per household" without signing out.
- **Don't assert:** live update of an already-open Collections tab.

#### TC-07-A7: After a rate change, the homeowner sub-heading shows the billed rate and "₱2,000.00 from December 2026"
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN, HH-A). **Tags:** (v1.1: G-3; REQ-009 r5)
- **Setup:** BILLED-NOV; S-TREAS saves ₱2,000.00 (A1); December not billed.
- **Action:** U-JUAN opens Dues & Payments.
- **Expected:** Sub-heading "Blk 4 Lot 12 · Monthly dues ₱1,800.00 · ₱2,000.00 from December 2026, due on the last day of each month"; his November line still ₱1,800.00.
- **Don't assert:** the sub-heading's position on the page.

#### TC-07-A8: A payee name change is shown on the homeowner's Pay card
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Treasurer saves; Homeowner (U-JUAN) reads. **Tags:** —
- **Setup:** SET-FULL.
- **Action:** Payee "ZZ Greenfield Homes HOA Inc."; save; U-JUAN opens Dues & Payments.
- **Expected:** "Pay to ZZ Greenfield Homes HOA Inc."; toast "Saved." (no rate wording).
- **Don't assert:** —

#### TC-07-A9: An account label change is shown on the Pay card
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; Homeowner. **Tags:** —
- **Expected:** The new label under the payee name.
- **Don't assert:** —

#### TC-07-A10: An instructions change is shown on the Pay card
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; Homeowner. **Tags:** (v1.1: G-8)
- **Expected:** The new instructions on U-JUAN's Pay card, as plain text. Line breaks: C12.
- **Don't assert:** —

#### TC-07-A11: Saving a rate and the payee together shows the rate toast and saves both
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-4)
- **Expected:** Both stored; the rate toast "Saved. The next billing run ({period}) will bill {amount} per household." (not plain "Saved."). The two log entries are J7.
- **Don't assert:** entry count here (J7).

#### TC-07-A12: Saving with nothing changed shows "No changes to save." and sends nothing
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-5)
- **Action:** Open the card; press "Save settings" with no edits.
- **Expected:** "No changes to save."; no call to `saveDuesSettings`; `config/payment` values and `updatedAt` unchanged; no `settings.changed` entry.
- **Don't assert:** how the message is shown (toast or inline).

### A (v1.1: r5, G-2, G-3, G-5): first-run toast, homeowner sub-heading, no-change saves

#### TC-07-A13: Before any run and with no first period, the toast says "The first billing run will bill ₱1,800.00 per household."
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (v1.1: r5, G-2)
**Clock:** "now" is passed in or set on the controllable clock, never the real date; run with the runner's zone at Asia/Manila and again at UTC (review, owner's date rule).
- **Setup:** SET-RATE with a different saved rate (e.g. ₱1,700.00), NO-RUN.
- **Action:** Save 1800 (confirm if asked).
- **Expected:** "Saved. The first billing run will bill ₱1,800.00 per household."; no month named.
- **Don't assert:** toast duration.

#### TC-07-A14: Before any run with the first period set to December 2026, the toast names December 2026
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r5, G-2)
**Clock:** "now" is passed in or set on the controllable clock, never the real date; run with the runner's zone at Asia/Manila and again at UTC (review, owner's date rule).
- **Setup:** As A13 but FIRST-DEC.
- **Expected:** "Saved. The next billing run (December 2026) will bill ₱1,800.00 per household."
- **Don't assert:** —

#### TC-07-A15: Once the new rate is billed, the sub-heading shows one rate
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** (v1.1: r5, G-3) · uses TC-08 billing fixtures
- **Setup:** After A7, December 2026 billed at ₱2,000.00.
- **Expected:** "Blk 4 Lot 12 · Monthly dues ₱2,000.00, due on the last day of each month"; no "from {period}" part.
- **Don't assert:** —

#### TC-07-A16: A saved rate equal to the latest bill shows no "from" part
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer saves; Homeowner reads. **Tags:** (v1.1: r5, G-3)
- **Setup:** BILLED-NOV; save ₱2,000.00, then save ₱1,800.00 back.
- **Expected:** U-JUAN's sub-heading reads "Monthly dues ₱1,800.00, due on the last day of each month" ("while they differ" no longer holds).
- **Don't assert:** —

#### TC-07-A17: `saveDuesSettings` called with no changed field writes nothing and reports no change
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** (v1.1: r5, G-5) · Provisional — design
- **Action:** Call with `changes: {}`; then with `changes` holding the values already stored.
- **Expected:** Both report no change; `updatedAt` unchanged; no `settings.changed` entry; no error.
- **Don't assert:** the shape of the "no change" response.

#### TC-07-A18: A field changed and changed back counts as no change
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-5)
- **Action:** Type 2000 in "Monthly dues", then type 1800 back (the saved rate); "Save settings".
- **Expected:** "No changes to save."; no large-change dialog; nothing sent.
- **Don't assert:** —

#### TC-07-A19: Spaces added around the payee name count as no change
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-5 with G-8 trimming)
- **Action:** Add two spaces before and after the saved payee name; save.
- **Expected:** "No changes to save."; no `settings.changed` entry for the payee.
- **Don't assert:** —

#### TC-07-A20: With no bills yet, the sub-heading shows the saved rate alone
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** (v1.1: r5, G-3; REQ-009 r5 "with no bills, the saved rate")
- **Setup:** SET-RATE (₱1,800.00), NO-RUN.
- **Expected:** "Blk 4 Lot 12 · Monthly dues ₱1,800.00, due on the last day of each month". With no saved rate either (SET-NONE): NG-2, see S2.
- **Don't assert:** the SET-NONE wording (NG-2).

## B. Dues: validation and boundaries

#### TC-07-B1: An empty rate shows "Enter the monthly dues in pesos, more than ₱0"
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** Clear "Monthly dues"; "Save settings".
- **Expected:** That message under the field; no call to the server.
- **Don't assert:** —

#### TC-07-B2: A rate of 0 is refused like an empty one
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1 review: screen half)
- **Action:** Enter 0; "Save settings".
- **Expected:** "Enter the monthly dues in pesos, more than ₱0" under the field; no call sent; the saved rate unchanged. (Server half: B2s.)
- **Don't assert:** —

#### TC-07-B2s: `saveDuesSettings` refuses `monthlyDuesCentavos: 0`
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** (v1.1 review: server half of B2) · Provisional — design
- **Setup:** SET-RATE (₱1,800.00).
- **Action:** Call with `changes: {monthlyDuesCentavos: 0}` and the current `seenUpdatedAt`.
- **Expected:** Refused; `monthlyDuesCentavos` still 180000; `updatedAt` unchanged; no `settings.changed` entry.
- **Don't assert:** error code.

#### TC-07-B3: An invalid rate keeps the other fields as typed
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** Change payee and instructions, clear dues, save.
- **Expected:** Payee and instructions still show what she typed; the saved values unchanged.
- **Don't assert:** —

#### TC-07-B4: The smallest rate, ₱0.01, is accepted
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** Stored as 1 centavo (after the large-change confirm, B10).
- **Don't assert:** —

#### TC-07-B5: 1850.50 is kept exactly and shown "1,850.50"
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — design
- **Expected:** `monthlyDuesCentavos` = 185050; the field reads "1,850.50" after reload (no 1850.4999 drift).
- **Don't assert:** —

#### TC-07-B6: 1850.555 shows "Use at most 2 decimal places"
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** That message; nothing saved; no rounding to 1,850.56.
- **Don't assert:** —

#### TC-07-B7: A non-integer centavo value sent straight to the callable is refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** Provisional — design
- **Action:** `saveDuesSettings` with `monthlyDuesCentavos` 185050.5; "185050" (string); −100; null.
- **Expected:** All refused; saved rate unchanged.
- **Don't assert:** —

#### TC-07-B8: ₱100,000.00 is accepted; ₱100,000.01 is refused with the cap message
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Action:** Save 100000 (confirm the large change); then 100000.01.
- **Expected:** 100000 stored as 10000000; 100000.01 shows "Monthly dues can't be more than ₱100,000.00. Check the amount." and the rate stays ₱100,000.00.
- **Don't assert:** whether the cap message comes from the screen or the server.

#### TC-07-B9: 150000 is refused by the server even if the screen check is bypassed
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** Provisional — design
- **Action:** `saveDuesSettings` with 15000000 centavos.
- **Expected:** Refused; saved rate unchanged; no audit entry.
- **Don't assert:** —

#### TC-07-B10: A change of more than 25% asks "Is that right?" before saving
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** Rate ₱1,800.00.
- **Action:** Enter 18000; save.
- **Expected:** Dialog "You're changing monthly dues from ₱1,800.00 to ₱18,000.00. Is that right?" with "Yes, save ₱18,000.00" and "Go back"; nothing saved yet.
- **Don't assert:** —

#### TC-07-B11: "Yes, save ₱18,000.00" saves; "Go back" saves nothing and keeps the typed value
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** "Go back": dialog closes, field still reads 18000, rate still ₱1,800.00. "Yes, save": stored ₱18,000.00 and the rate toast.
- **Don't assert:** —

#### TC-07-B12: Escape closes the large-change dialog and saves nothing
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Treasurer, keyboard. **Tags:** (v1.1 review: NAV-06 and G-20; the dialog holds no input) · NG-6
- **Setup:** Rate ₱1,800.00; 18000 typed; "Save settings" opened the dialog.
- **Action:** Press Escape.
- **Expected:** The dialog closes; the rate stays ₱1,800.00; no call sent; the field still reads 18000; focus back on "Save settings".
- **Don't assert:** what a backdrop click does (NG-6).

#### TC-07-B13: An increase of exactly 25% saves without asking; just over 25% asks
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-6)
- **Setup:** Rate ₱1,800.00.
- **Action:** Save 2250 (exactly +25%); reset to ₱1,800.00; enter 2250.01; then 2251.
- **Expected:** 2250 saves with no dialog. 2250.01 asks "You're changing monthly dues from ₱1,800.00 to ₱2,250.01. Is that right?"; 2251 asks "…to ₱2,251.00. Is that right?"
- **Don't assert:** —

#### TC-07-B14: The first-ever rate save always asks "You're setting monthly dues to ₱1,800.00 per household. Is that right?"
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-6)
- **Setup:** SET-NONE.
- **Action:** Enter 1800 and a payee name; save.
- **Expected:** That dialog with "Yes, save ₱1,800.00" and "Go back"; no "from {old}" with an empty or ₱0.00 old value; after "Yes, save ₱1,800.00", stored as 180000.
- **Don't assert:** —

#### TC-07-B15: Letters and exponents are refused with the dues error
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-7)
**Parser row:** PP-7, PP-8 (shared table).
- **Action:** Type "18OO" (letter O), then "1e3"; leave the field each time.
- **Expected:** "Enter the monthly dues in pesos, more than ₱0" for each; "1e3" is never read as ₱1,000.00; nothing saved. Accepted forms are B20–B22.
- **Don't assert:** —

#### TC-07-B16: A negative rate is refused
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-7: the minus sign is allowed only in REQ-008's opening balances)
**Parser row:** PP-11 (shared table); **(v1.2)** also PP-16, PP-17.
- **Expected:** −1800 shows the dues error; nothing saved. **(v1.2, r6 outline row "-1800")** The same for "-1800" (hyphen), "−1800" (U+2212) and "+1800": "Enter the monthly dues in pesos, more than ₱0". Layer kept.
- **Don't assert:** —

### B (v1.1: r5, G-6, G-7): decreases, first-save Go back, the shared peso parser

**Shared peso parser scenarios (v1.1 review; v1.2: REQ-007 r6 core `parsePesoToCentavos()`).** One table for the parser in `shared/domain/money.js`. TC-07 owns it; TC-08 (opening balances), TC-10 (payment amount) and TC-46 (corrections) reference these rows by id and add only their own screen check. **(v1.2, r6, REQ-046 SR3-4)** The core replaces `parsePesos()`: it caps the length at 20 characters before any pattern, trims surrounding spaces, maps U+2212 "−" to "-", and accepts an optional sign, an optional "₱", digits with either no commas or commas exactly every three digits, and up to 2 decimals. Each caller has a thin **wrapper** with its own rules: dues (no sign, more than ₱0, at most ₱100,000.00), payment amount (the same, REQ-010 r10), opening balance (minus means credit, 0.00 allowed, ₱1,000,000.00 limit, REQ-008 r7.1), correction (REQ-046). The "Parser result" column is the core's; "Dues wrapper" is this card. Each row is one parser behaviour; the B cases are this card's screen checks for them.

| Row | Typed | Parser result (core) | Dues wrapper | This card | Note |
|---|---|---|---|---|---|
| PP-1 | `1800` | 180000 centavos | accepted | A1 | — |
| PP-2 | `1,800.00` | 180000 | accepted | B20 | thousands comma |
| PP-3 | ` 1800 ` | 180000 | accepted | B21 | surrounding spaces trimmed |
| PP-4 | `₱1,800` | 180000 | accepted | B22 | one leading ₱ |
| PP-5 | `1,80,0` | refused | refused | B23 | groups of three only |
| PP-6 | `₱₱1800` | refused | refused | B24 | one ₱ only |
| PP-7 | `1e3` | refused | refused | B15 | exponent |
| PP-8 | `18OO` | refused | refused | B15 | letters |
| PP-9 | `1,800,000.00` | 180000000 | refused by the cap | B25 | — |
| PP-10 | `1850.555` | refused | refused | B6 | at most 2 decimals |
| PP-11 | `-1800` | −180000 (v1.2: the core accepts a sign) | refused (no sign) | B16 | refused here and in TC-10; TC-08's opening wrapper keeps it as credit (PP-11b) |
| PP-11b | `-1800` with the opening-balance wrapper | −180000 (credit) | n/a | — | v1.2 (QE finding 3): TC-08-J19 keeps its screen line only |
| ~~PP-12~~ | ~~`1 800`, `1800.`, `.50`~~ | **v1.2: split** (NG-3 answered by r6) into PP-12a, PP-12b, PP-12c | | | |
| PP-12a | `1 800` | refused (space inside the number) | refused | B28 | r6 outline row |
| PP-12b | `.50` / `.5` | refused (no digit before the point) | refused | B15 | r6 core text |
| PP-12c | `1800.` | not stated by r6 | — | — | NG-8 (trailing point) |
| PP-13 | `1800,50` | refused (comma not in a group of three) | refused | B23 | v1.2 (QE finding 3, TC-10-D14) |
| PP-14 | `₱ 1,800.00` | not stated by r6 (space between ₱ and the digits) | — | — | v1.2 (QE finding 3, TC-10-D8); NG-8 |
| PP-15 | `1,80` | refused (malformed comma) | refused | B27 | v1.2: r6 outline row; REQ-046 SR3-4 |
| PP-16 | `−1800` (U+2212 minus) | −180000 (mapped to "-") | refused (no sign) | B16 | v1.2: r6 core |
| PP-17 | `+1800` | 180000 (optional sign) | refused (no sign) | B16 | v1.2: r6 dues wrapper "accepts no sign" |
| PP-18 | 20 characters with no spaces: `-₱100,000,000,000.00` | −10000000000000 (core level; the dues wrapper then refuses the sign) | refused (sign) | B29 | v1.2: Sol Arch nit, length cap 20; **review PB-15**: no padding, so the cap-or-trim order doesn't matter (NG-8 (c)) |
| PP-19 | 21 characters with no spaces: `-₱1,000,000,000,000.0` (valid in every other way) | refused (over 20 before the pattern) | refused | B29 | v1.2: TC-07 tests 20 accepted, 21 refused at core level |

#### TC-07-B17: A decrease of exactly 25% saves without asking; just over 25% asks
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r5, G-6)
- **Setup:** Rate ₱1,800.00.
- **Action:** Save 1350 (exactly −25%); reset; enter 1349.99.
- **Expected:** 1350 saves with no dialog; 1349.99 asks "You're changing monthly dues from ₱1,800.00 to ₱1,349.99. Is that right?"
- **Don't assert:** —

#### TC-07-B18: A dropped zero (1,800 → 180) asks before saving
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-6)
- **Action:** Enter 180; save.
- **Expected:** "You're changing monthly dues from ₱1,800.00 to ₱180.00. Is that right?" with "Yes, save ₱180.00"; nothing saved yet.
- **Don't assert:** —

#### TC-07-B19: "Go back" on the first-ever confirm saves nothing and keeps the typing
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-6)
- **Setup:** SET-NONE; dues 1800 and payee typed.
- **Action:** Save; "Go back".
- **Expected:** No `config/payment` document created; both fields still hold what she typed.
- **Don't assert:** —

#### TC-07-B20: "1,800.00" with a thousands comma is read as ₱1,800.00
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r5, G-7)
**Parser row:** PP-2 (shared table).
- **Setup:** Rate ₱1,700.00.
- **Action:** Type "1,800.00"; save.
- **Expected:** Stored as 180000 (never 180 or 1.80); field reads "1,800.00" after reload.
- **Don't assert:** —

#### TC-07-B21: Spaces around the amount are removed
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r5, G-7)
**Parser row:** PP-3; PP-12 (shared table).
- **Action:** Type " 1800 " (leading and trailing spaces); leave the field; save.
- **Expected:** Read as ₱1,800.00; no error. Spaces inside the number ("1 800"): **(v1.2)** refused, NG-3 answered by r6; that is B28.
- **Don't assert:** —

#### TC-07-B22: A typed "₱" is accepted: "₱1,800" is read as ₱1,800.00
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r5, G-7)
**Parser row:** PP-4 (shared table).
- **Expected:** Stored as 180000; the field shows "1,800.00" without a second ₱ inside it (the prefix stays outside, Q3).
- **Don't assert:** —

#### TC-07-B23: Commas not in groups of three ("1,80,0") are refused
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-7)
**Parser row:** PP-5 (shared table).
- **Expected:** "Enter the monthly dues in pesos, more than ₱0"; nothing saved; the typed text kept.
- **Don't assert:** —

#### TC-07-B24: Two "₱" signs are refused
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-7 "remove one leading ₱")
**Parser row:** PP-6 (shared table).
- **Action:** Type "₱₱1800".
- **Expected:** The dues error; nothing saved.
- **Don't assert:** —

#### TC-07-B25: "1,800,000.00" is read as one million eight hundred thousand and refused by the cap
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-7)
**Parser row:** PP-9 (shared table).
- **Action:** Type "1,800,000.00"; save (confirm the large change).
- **Expected:** "Monthly dues can't be more than ₱100,000.00. Check the amount."; the saved rate unchanged (not read as ₱1,800.00 by dropping a group).
- **Don't assert:** —

#### ~~TC-07-B26: The same typed text gives the same amount in REQ-008 and REQ-010 inputs~~ — Retired in v1.1
**Priority** P2 · **Type** Integration · **Layer** TBD — QE · **Writes** No
**Retired in v1.1 (review):** repeated the parser rows on two other screens. Replaced by the shared `parsePesos()` table (PP-1 to PP-12, B block), which TC-08 (opening balance) and TC-10 (payment amount) reference instead of repeating.

#### TC-07-B27: A malformed comma, "1,80", is refused with the dues error
**Priority** P1 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** v1.2 new · REQ-007 r6 outline row "1,80" (`@r6-changed`), REQ-046 SR3-4
**Parser row:** PP-15 (shared table).
- **Setup:** Rate ₱1,800.00.
- **Action:** Type "1,80"; save.
- **Expected:** "Enter the monthly dues in pesos, more than ₱0"; nothing saved; the rate stays ₱1,800.00; never read as ₱180.00 or ₱1.80 (and so never reaches the 25% dialog).
- **Don't assert:** —

#### TC-07-B28: A space inside the number, "1 800", is refused with the dues error
**Priority** P2 · **Type** Negative · **Layer** TBD — QE · **Writes** No
**Role:** Treasurer. **Tags:** v1.2 new · REQ-007 r6 outline row "1 800" (r5 said spaces were removed; r6 refuses them)
**Parser row:** PP-12a (shared table).
- **Action:** Type "1 800"; save.
- **Expected:** "Enter the monthly dues in pesos, more than ₱0"; nothing saved.
- **Don't assert:** —

#### TC-07-B29: The shared core takes a 20-character amount and refuses a 21-character one
**Priority** P3 · **Type** Boundary · **Layer** TBD — QE · **Writes** No
**Role:** none (shared core `parsePesoToCentavos()`, no wrapper). **Tags:** v1.2 new · REQ-007 r6 Data changes (length cap 20, Sol Arch nit) · **review PB-15: rewritten** so the result doesn't depend on whether the cap comes before or after trimming (that order is NG-8 (c)); v1.2 draft used padded inputs
**Parser row:** PP-18, PP-19 (shared table).
- **Action:** Parse "-₱100,000,000,000.00" (20 characters, no spaces), then "-₱1,000,000,000,000.0" (21 characters, no spaces, valid in every other way).
- **Expected:** 20 → −10000000000000 centavos; 21 → refused for length.
- **Don't assert:** the refusal code's name; padded inputs (NG-8 (c)); the dues card (the dues wrapper refuses any sign, B16).

## C. Payee name, account label, instructions

#### TC-07-C1: On screen, an empty payee name shows "Enter the payee name homeowners will see in their e-wallet or bank app."
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-8) · (v1.1 review: screen half)
- **Expected:** That message under "Payee name shown to homeowners"; no call sent; saved payee unchanged. (Server half: C1s.)
- **Don't assert:** —

#### TC-07-C1s: `saveDuesSettings` refuses an empty `payeeName`
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** (v1.1 review: server half of C1; G-8) · Provisional — design
- **Setup:** SET-RATE.
- **Action:** Call with `changes: {payeeName: ""}`.
- **Expected:** Refused; stored `payeeName` unchanged; `updatedAt` unchanged; no entry.
- **Don't assert:** error code.

#### TC-07-C2: On screen, a payee name of only spaces is refused like an empty one
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-8) · (v1.1 review: screen half)
- **Expected:** The C1 message under the field; no call sent; saved payee unchanged. (Server half: C2s.)
- **Don't assert:** —

#### TC-07-C2s: `saveDuesSettings` refuses a `payeeName` of only spaces
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** (v1.1 review: server half of C2; G-8) · Provisional — design
- **Action:** Call with `changes: {payeeName: "   "}`.
- **Expected:** Refused (empty after trimming); stored `payeeName` unchanged; no entry.
- **Don't assert:** error code.

#### TC-07-C3: On screen, payee names of 1 and 80 characters are accepted; 81 shows "Use at most 80 characters (you have 81)."
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-8) · (v1.1 review: screen half)
- **Expected:** 1 and 80 saved; 80 characters with spaces before and after is accepted (length counted after trimming); 81 shows that message and no call is sent. (Server half: C3s.)
- **Don't assert:** —

#### TC-07-C3s: `saveDuesSettings` accepts an 80-character payee and refuses 81
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** (v1.1 review: server half of C3; G-8) · Provisional — design
- **Action:** Call with an 80-character `payeeName`; then with 81; then with 80 plus two spaces each side.
- **Expected:** 80 stored; 81 refused and the stored value stays the 80; 80 with padding stored as the 80 characters.
- **Don't assert:** error code.

#### TC-07-C4: On screen, instructions of 500 characters are accepted; 501 shows "Use at most 500 characters (you have 501)."
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-8) · (v1.1 review: screen half)
- **Expected:** 500 saved; 501 shows that message and no call is sent. (Server half: C4s.)
- **Don't assert:** —

#### TC-07-C4s: `saveDuesSettings` accepts 500-character instructions and refuses 501
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** (v1.1 review: server half of C4; G-8) · Provisional — design
- **Expected:** 500 stored; 501 refused, stored value unchanged, no entry.
- **Don't assert:** error code.

#### TC-07-C5: Empty instructions are accepted
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** Saved; the homeowner Pay card shows no empty instruction block or placeholder text.
- **Don't assert:** —

#### TC-07-C6: On screen, an account label may be empty or 60 characters; 61 shows "Use at most 60 characters (you have 61)."
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-8) · (v1.1 review: screen half)
- **Expected:** Empty and 60 saved (empty shows no blank label line on the Pay card); 61 shows that message and no call is sent. (Server half: C6s.)
- **Don't assert:** —

#### TC-07-C6s: `saveDuesSettings` accepts an empty or 60-character `accountLabel` and refuses 61
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** (v1.1 review: server half of C6; G-8) · Provisional — design
- **Expected:** "" and 60 characters stored; 61 refused, stored value unchanged, no entry.
- **Don't assert:** error code.

#### TC-07-C7: A 100,000-character payee sent straight to the callable is refused quickly
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** Provisional — design
- **Expected:** Refused on length before any pattern check; the call returns within normal time.
- **Don't assert:** exact time.

#### TC-07-C8: Markup in the payee name or instructions is shown as text on the Pay card
**Priority** P1 · **Type** Security · **Layer** UI · **Writes** Yes
**Role:** Treasurer saves; Homeowner reads. **Tags:** —
- **Action:** Payee `ZZ <img src=x onerror=alert(1)>`; instructions `<script>alert(1)</script>`.
- **Expected:** Shown literally on the Pay card, the QR alt text and the activity log; no script runs; no element created from them.
- **Don't assert:** —

#### TC-07-C9: "ñ" and other accented characters are stored and shown unchanged
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer; Homeowner. **Tags:** —
- **Expected:** "ZZ Asociación de Peñafrancia HOA" round-trips exactly.
- **Don't assert:** —

### C (v1.1: r5, G-8): trimming, counter, line breaks

#### TC-07-C10: Spaces typed around payee, label and instructions are not saved
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; Homeowner reads. **Tags:** (v1.1: r5, G-8) · (v1.1 review: screen half)
- **Action:** Type "  ZZ Greenfield HOA  ", "  ZZ Collection  ", "  Pay by the 25th.  "; "Save settings"; reload.
- **Expected:** After reload the card shows them without the spaces; the Pay card shows no padding. (Server half: C10s.)
- **Don't assert:** —

#### TC-07-C10s: `saveDuesSettings` stores payee, label and instructions trimmed
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** (v1.1 review: server half of C10; G-8) · Provisional — design
- **Action:** Call with the three padded values from C10.
- **Expected:** Stored as "ZZ Greenfield HOA", "ZZ Collection", "Pay by the 25th." (the server trims even when the screen didn't).
- **Don't assert:** —

#### TC-07-C11: "Payment instructions" shows a "{n} of 500" counter that follows the typing
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer, keyboard and screen reader. **Tags:** (v1.1: r5, G-8)
- **Action:** Open the card with 120-character instructions; type 5 more; paste to 501.
- **Expected:** "120 of 500", then "125 of 500", then "501 of 500" with the C4 error; the counter is associated with the field (described-by) and does not interrupt typing with an announcement on every key.
- **Don't assert:** announcement timing.

#### TC-07-C12: Line breaks in the instructions are kept on the Pay card, shown as plain text
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Treasurer saves; Homeowner (U-JUAN) reads. **Tags:** (v1.1: r5, G-8)
- **Action:** Save instructions of three lines ("1. Scan the code" / "2. Enter your lot" / "3. Upload the receipt").
- **Expected:** Three lines on the Pay card, in that order; no HTML interpreted (see C8).
- **Don't assert:** line spacing.

## D. Uploading and replacing the QR code

#### TC-07-D1: The first QR upload with "REPLACE" typed becomes the current QR
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — design
- **Setup:** SET-RATE (no QR).
- **Action:** "Upload QR code"; choose QR-HOA; type REPLACE; "Use this QR code".
- **Expected:** `config/payment.qrPath` = `config/payment-qr/{uploadId}`, `qrUploadId` set, `qrUpdatedAt` server time, `qrUpdatedBy` S-TREAS.
- **Don't assert:** uploadId format.

#### TC-07-D2: Replacing makes the new image current
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — design
- **Setup:** SET-FULL (QR-HOA current).
- **Action:** "Replace QR code"; QR-HOA-2; REPLACE; confirm.
- **Expected:** `qrUploadId` is QR-HOA-2's id; `qrUpdatedAt` moved.
- **Don't assert:** —

#### TC-07-D3: "Use this QR code" stays disabled until REPLACE is typed, in any case and with spaces around it
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-10)
- **Action:** Leave empty; type "REPLAC"; "REPLACE"; " replace "; "Replace".
- **Expected:** Disabled for empty and "REPLAC"; enabled for "REPLACE", " replace " and "Replace" (trimmed, case ignored). Misspellings and inner spaces: D23.
- **Don't assert:** —

#### TC-07-D4: The replacement dialog carries the copy of record
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-1: replacement only; the first-upload dialog is D21)
- **Setup:** SET-FULL.
- **Expected:** "Replace the payment QR code? Every homeowner will pay into the account in the new code. The other treasurers and the board will be told." · field labelled "Type REPLACE to confirm" · "Use this QR code" · "Cancel".
- **Don't assert:** —

#### TC-07-D5: A code with a merchant name shows "This QR code says it pays: {name}" next to the entered payee
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** ~~Blocked — spike~~ **v1.2: unblocked (Q16; REQ-007 r6 Open questions, working default).** Runs now at Unit on QR-HOA, a made-up payload that includes tag 59. The spike (waits with the development hold) only tells which line the HOA's real code will show; it never blocks this case
- **Action:** Choose QR-HOA.
- **Expected:** "This QR code says it pays: ZZ GREENFIELD HOA" shown beside "Payee name shown to homeowners: ZZ Greenfield Homes HOA".
- **Don't assert:** layout.

#### TC-07-D6: A code without a merchant name can still be saved, with a warning
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Action:** QR-P2P; REPLACE; confirm.
- **Expected:** "We couldn't read a name from this code. Scan it with your own e-wallet app and check the name before saving." shown; saving still allowed and succeeds.
- **Don't assert:** —

#### TC-07-D7: An image with no QR code is refused and the current QR is unchanged
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** SET-FULL.
- **Action:** Choose QR-NOQR.
- **Expected:** "We couldn't find a QR code in this image. Upload the QR image from your bank or e-wallet."; "Use this QR code" not available; `qrUploadId` unchanged.
- **Don't assert:** —

#### TC-07-D8: A damaged QR (CRC fails) is refused like no QR
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** QR-DAMAGED.
- **Expected:** The "couldn't find a QR code" message; current QR unchanged.
- **Don't assert:** —

#### TC-07-D9: After a replacement the previous image is still in Storage
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Data check after D2. **Tags:** Staging note: admin SDK read
- **Expected:** QR-HOA's object still exists at its path, unchanged; QR-HOA-2's object exists.
- **Don't assert:** —

#### TC-07-D10: A mistaken replacement is put back by uploading the old image again
**Priority** P2 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-13)
- **Action:** After D2, upload QR-HOA's image again; REPLACE; confirm.
- **Expected:** A new upload id becomes current showing the QR-HOA code; "replaced" alerts, self-alert and a `settings.qrReplaced` entry as for any replacement. Re-uploading the image that is **already** current is the same kind of replacement, with alerts (NG-4, recorded as intended: every confirm alerts; this case is not held).
- **Don't assert:** —

#### TC-07-D11: Cancelling the dialog after choosing an image leaves the current QR unchanged
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Action:** Choose QR-HOA-2; "Cancel".
- **Expected:** `qrUploadId` unchanged; no alert; no log entry. (The uploaded object may remain as an orphan, K-block.)
- **Don't assert:** whether the object was uploaded before confirm.

#### TC-07-D12: A 9 MB file or a PDF shows "Upload a PNG or JPG image under 2 MB."
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** FILE-9MB; FILE-PDF.
- **Expected:** That message for each; current QR unchanged.
- **Don't assert:** —

#### TC-07-D13: HEIC, WebP, GIF and SVG are refused with the same message
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "Upload a PNG or JPG image under 2 MB." for each (SVG especially: it can carry script).
- **Don't assert:** —

#### TC-07-D14: On screen, a 2,097,152-byte image is accepted; 2,097,153 bytes shows "Upload a PNG or JPG image under 2 MB."
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-9)
- **Action:** FILE-2MB-EXACT through the dialog, confirm; then FILE-2MB-PLUS1.
- **Expected:** The exact file becomes current; the one-byte-over file shows that message and the current QR is unchanged. Storage rule and callable at the same edge: H12, H13.
- **Don't assert:** —

#### TC-07-D15: The QR is read in browsers with and without `BarcodeDetector`
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** No
**Role:** Treasurer in Chromium, Firefox and WebKit. **Tags:** Assumption: Chromium has `BarcodeDetector`, others fall back to jsQR
- **Expected:** QR-HOA's name is read in each.
- **Don't assert:** which decoder ran.

#### TC-07-D16: A cut-off merchant name is shown as read, not padded or guessed
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** QR-LONGNAME.
- **Expected:** The name as encoded; no "…" added as if it were complete; saving allowed.
- **Don't assert:** —

#### TC-07-D17: A merchant name containing markup is shown as text
**Priority** P1 · **Type** Security · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Action:** QR-MARKUP.
- **Expected:** "This QR code says it pays: <img src=x onerror=alert(1)>" literally; no script.
- **Don't assert:** —

#### TC-07-D18: An image with two QR codes shows the read-back of the first code found and is not refused
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-11)
- **Action:** QR-TWO.
- **Expected:** "This QR code says it pays: {name of one of the two codes}"; "Use this QR code" becomes available after REPLACE; no "two codes" warning (not detected; the whole-image view, D22, is the safeguard).
- **Don't assert:** which of the two codes the decoder reads first.

#### TC-07-D19: The QR button reads "Upload QR code" the first time and "Replace QR code" after
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** SET-RATE: "Upload QR code" with "No QR code yet. Homeowners see 'Pay at the admin office' until you upload one."; SET-FULL: "Replace QR code".
- **Don't assert:** —

#### TC-07-D20: There is no control to go back to a sample QR or remove the QR
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** No "Use sample QR" (mock-up `clearQr`) or delete control on the card.
- **Don't assert:** —

### D (v1.1: r5, G-1, G-10, G-11): first-upload dialog, whole-image view, typed confirmation edges

#### TC-07-D21: The first-upload dialog reads "Use this QR code for payments?" and still needs REPLACE
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-1)
- **Setup:** SET-RATE (no QR).
- **Action:** "Upload QR code"; choose QR-HOA.
- **Expected:** "Use this QR code for payments? Every homeowner will pay into the account in this code. The other treasurers and the board will be told." · "Type REPLACE to confirm" · "Use this QR code" disabled until REPLACE · "Cancel"; no "Replace the payment QR code?" heading.
- **Don't assert:** —

#### TC-07-D22: Every chosen image is shown whole, at full width, with "Check that the image shows only the HOA's QR code."
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer, at 375 px and on a laptop. **Tags:** (v1.1: r5, G-11)
- **Action:** Choose QR-TWO; then QR-HOA.
- **Expected:** For each, the entire image is visible inside the dialog (not cropped to the code; both codes of QR-TWO visible) at the dialog's full width, with that hint next to it, before "Use this QR code" can be pressed.
- **Don't assert:** pixel size.

#### TC-07-D23: A misspelt or split confirmation keeps "Use this QR code" disabled
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-10: only surrounding spaces are trimmed)
- **Action:** Type "RE PLACE", "REPLACED", "REPLACE." in turn.
- **Expected:** Disabled for each.
- **Don't assert:** —

## E. Officer alerts

#### TC-07-E1: Every other treasurer and every board member gets the replacement alert
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer replaces; S-TREAS-2, S-BOARD-1, S-BOARD-2 read. **Tags:** —
**Clock:** "now" is passed in or set on the controllable clock, never the real date; run with the runner's zone at Asia/Manila and again at UTC (review, owner's date rule).
- **Setup:** SET-FULL; replace on Dec 2, 2026 (Manila).
- **Expected:** Each of the three has one notification "The payment QR code was replaced by ZZ Carmela Cruz on Dec 2, 2026. If you didn't expect this, contact the board." Stored route code: `settings` on S-TREAS-2's, `activityLog` with type Settings on each board member's (v1.1 review; G-19).
- **Don't assert:** unread badge count (exclusive lane elsewhere).

#### TC-07-E2: The person who replaced it gets the self-alert
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** —
- **Expected:** One notification "You replaced the payment QR code on Dec 2, 2026. If this wasn't you, contact the board now." and not the officer alert.
- **Don't assert:** —

#### TC-07-E3: The admin office does not get an alert
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Admin office. **Tags:** —
- **Expected:** No new notification for S-ADMIN.
- **Don't assert:** —

#### TC-07-E4: Homeowners and guards do not get an alert
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Homeowner, Guard. **Tags:** —
- **Expected:** No new notification for U-JUAN, U-MARIA or S-GUARD.
- **Don't assert:** —

#### TC-07-E5: The QR, the log entry and the alerts are saved together or not at all
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: inject a failure on the notification write · Provisional — design
- **Expected:** With the failure: `qrUploadId` unchanged, no `settings.qrReplaced` entry, no notifications. Without: all three present.
- **Don't assert:** error text.

#### TC-07-E6: The first-ever upload alerts every other treasurer and board member with "set up" wording
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer (S-TREAS) uploads; S-TREAS-2, S-BOARD-1, S-BOARD-2 read. **Tags:** (v1.1: G-1)
- **Setup:** SET-RATE; first upload (D1) on Dec 2, 2026 (Manila).
- **Expected:** Each of the three has one notification "The payment QR code was set up by ZZ Carmela Cruz on Dec 2, 2026. If you didn't expect this, contact the board."; none reads "replaced". Self-alert: E13; log: J5.
- **Don't assert:** unread badge count.

#### TC-07-E7: With no other officer, the dialog says "No other officer will be alerted. Ask the board to set up accounts."
**Priority** P1 · **Type** Boundary · **Layer** UI · **Writes** No
**Lane:** exclusive — asserts the app-wide officer roster (no other active treasurer or board account)
**Role:** Treasurer, the only treasurer, no board accounts. **Tags:** Staging note: environment with one treasurer
- **Expected:** That line inside the QR dialog. Removed officers don't count as officers (E15).
- **Don't assert:** —

#### TC-07-E8: With no other officer, the replacer still gets the self-alert
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Lane:** exclusive — asserts the app-wide officer roster (no other active treasurer or board account) (QE triage, finding 1)
**Role:** Treasurer, alone. **Tags:** —
- **Expected:** After confirming, one self-alert; no officer alerts.
- **Don't assert:** —

#### TC-07-E9: With another officer present, the no-officer line is not shown
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer with S-BOARD-1 present. **Tags:** —
- **Expected:** No "No other officer will be alerted" line.
- **Don't assert:** —

#### TC-07-E10: A removed board member or treasurer gets no alert
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-EXTREAS (removed). **Tags:** —
- **Expected:** No new notification for the removed account (REQ-011 "A removed staff member gets no new notifications").
- **Don't assert:** —

#### TC-07-E11: A treasurer who is also a homeowner gets the officer alert once
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** S-TREAS-HO. **Tags:** —
- **Expected:** One officer alert, visible in the treasurer view; not duplicated in "My household".
- **Don't assert:** which view shows the bell.

#### TC-07-E12: Every QR replacement, and the first upload, raises the owner's alert
**Priority** P3 · **Type** Integration · **Layer** Manual (staging) · **Writes** Yes
**Role:** Treasurer. **Tags:** Staging note: alerting policy on staging · (v1.1: G-1)
- **Expected:** One owner alert per `settings.qrReplaced`, including the first upload (`before: null`).
- **Don't assert:** channel.

### E (v1.1: r5, G-1): first-upload self-alert and the lone treasurer

#### TC-07-E13: The first uploader gets "You set up the payment QR code on Dec 2, 2026. If this wasn't you, contact the board now."
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Treasurer (S-TREAS). **Tags:** (v1.1: r5, G-1)
- **Setup:** As E6.
- **Expected:** One self-alert with that text; she gets no "set up by" officer alert.
- **Don't assert:** —

#### TC-07-E14: A lone treasurer's first upload shows the no-officer line and still self-alerts
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Lane:** exclusive — asserts the app-wide officer roster and the "no QR yet" state of `config/payment`
**Role:** Treasurer, the only treasurer, no board accounts. **Tags:** (v1.1: r5, G-1) · Staging note: environment with one treasurer
- **Setup:** SET-RATE (no QR).
- **Expected:** (Removed officers don't count, E15.) The first-upload dialog (D21) also says "No other officer will be alerted. Ask the board to set up accounts."; after confirming, the "You set up…" self-alert only.
- **Don't assert:** —

#### TC-07-E15: Officers whose staff record was removed count as "no other officer"
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Lane:** exclusive — asserts the app-wide officer roster (only removed officers besides the replacer)
**Role:** Treasurer (S-TREAS), the only active officer; S-EXTREAS and a removed board account (no `staff/{uid}`). **Tags:** (v1.1 review) · Staging note: environment with one active treasurer
- **Expected:** The QR dialog shows "No other officer will be alerted. Ask the board to set up accounts."; after confirming, only S-TREAS's self-alert is written; no notification for either removed account.
- **Don't assert:** —

## F. What homeowners see

#### TC-07-F1: Before any QR, Dues & Payments says "Online payment isn't set up yet. Pay at the admin office for now." and hides the payment form
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** SET-RATE.
- **Expected:** That line in place of the QR; no payment form (REQ-010) and no reference-number field.
- **Don't assert:** —

#### TC-07-F2: With a QR set, the homeowner sees it labelled "SCAN TO PAY"
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** SET-FULL.
- **Expected:** The current image with "SCAN TO PAY" under it; the payment form shown.
- **Don't assert:** —

#### TC-07-F3: Under the QR: "QR code updated Dec 2, 2026"
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
**Clock:** "now" is passed in or set on the controllable clock, never the real date; run with the runner's zone at Asia/Manila and again at UTC (review, owner's date rule).
- **Expected:** "QR code updated Dec 2, 2026"; no name of who replaced it.
- **Don't assert:** —

#### TC-07-F4: The QR image's alt text is "Payment QR code for {payee name}"
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Homeowner, screen reader. **Tags:** —
- **Expected:** "Payment QR code for ZZ Greenfield Homes HOA".
- **Don't assert:** —

#### TC-07-F5: "SAMPLE QR" appears nowhere in the portal
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Lane:** exclusive — asserts no "SAMPLE QR" on any screen, app-wide, with and without a QR in `config/payment`
**Role:** Homeowner, Treasurer, Admin office. **Tags:** —
- **Expected:** No "SAMPLE QR" label or sample canvas on any screen, with or without a QR set.
- **Don't assert:** —

#### TC-07-F6: After a replacement, the homeowner sees the new QR and date on the next open
**Priority** P1 · **Type** Integration · **Layer** Journey · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Action:** After D2, U-JUAN opens (or reloads) Dues & Payments.
- **Expected:** The QR-HOA-2 image (decoding it gives QR-HOA-2's payload, never the old cached image) and the new date.
- **Don't assert:** —

#### TC-07-F7: The Pay card shows payee, account label and instructions as saved
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "Pay to {payee}", the account label, and the instructions, all from `config/payment`.
- **Don't assert:** —

#### TC-07-F8: A Dues & Payments page open during a replacement shows the new QR only after a reload
**Priority** P2 · **Type** Stale reference · **Layer** UI · **Writes** Yes
**Role:** Homeowner. **Tags:** (v1.1: G-12) · Staging note: two sessions
- **Expected:** The open page keeps showing the old QR and date (no live update, no warning); after a reload or the next open, the new QR and date. REQ-010's "records which QR code was shown" covers a payment made from the open page.
- **Don't assert:** —

#### TC-07-F9: Staging shows the "TEST, DO NOT PAY" sample
**Priority** P2 · **Type** Integration · **Layer** Manual (staging) · **Writes** No
**Role:** Homeowner on `hoa-portal-staging`. **Tags:** Staging only
- **Expected:** The staging QR is QR-TEST with "TEST, DO NOT PAY" visible in the image.
- **Don't assert:** —

## G. Two treasurers, double taps, stale screens

#### TC-07-G1: A save after someone else's save is refused with the stale-edit message
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer and second treasurer. **Tags:** Staging note: two sessions
- **Action:** Both open Settings; S-TREAS-2 saves; S-TREAS changes dues and saves.
- **Expected:** "Someone else changed these settings since you opened them. Reload to see the latest, then make your change again."; S-TREAS-2's values stay.
- **Don't assert:** —

#### TC-07-G2: After a stale refusal, the typing is kept and nothing typed is saved
**Priority** P1 · **Type** Concurrency · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** S-TREAS's typed values still on screen; `config/payment` holds S-TREAS-2's values; no audit entry for S-TREAS's attempt.
- **Don't assert:** —

#### TC-07-G3: Pressing "Save settings" twice saves and logs once
**Priority** P1 · **Type** Concurrency · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** Button reads "Saving…" and is disabled in flight; one `settings.changed` entry for the change; no stale-edit message from the second tap.
- **Don't assert:** —

#### TC-07-G4: Pressing "Use this QR code" twice replaces once and alerts once
**Priority** P1 · **Type** Concurrency · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** —
- **Expected:** One `settings.qrReplaced` entry; each officer has one alert; the replacer one self-alert.
- **Don't assert:** —

#### TC-07-G5: Two treasurers replacing the QR at once leave one winner
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer and second treasurer. **Tags:** Staging note: two sessions, confirm within a second
- **Expected:** One replacement succeeds; the other gets the stale-edit message; one set of alerts.
- **Don't assert:** which wins.

#### TC-07-G6: A dues save after a QR replacement in another session is refused as stale
**Priority** P3 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer and second treasurer. **Tags:** —
- **Expected:** Stale-edit message (both share `updatedAt`); the dues change is not saved.
- **Don't assert:** —

#### TC-07-G7: A save that fails to reach the server shows the save error and keeps the typing
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Staging note: block the callable
- **Expected:** "We couldn't save. Check your connection and try again."; fields kept; button enabled again.
- **Don't assert:** —

### G (v1.1 review, Sol Arch A2, A3): direct-call concurrency, `seenUpdatedAt`, lost response

#### TC-07-G8: Two `saveDuesSettings` calls at once with the same `seenUpdatedAt` save once
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer, two direct calls in parallel. **Tags:** (v1.1 review, Sol Arch A2; CS rule 5, SA-001 §9) · Staging note: two parallel calls · Provisional — design
- **Setup:** SET-RATE.
- **Action:** Fire two calls together, both with `changes: {monthlyDuesCentavos: 200000}` and the same `seenUpdatedAt`.
- **Expected:** One write; one `settings.changed` entry; the other call refused as stale. (The screen guard is G3.)
- **Don't assert:** which call wins.

#### TC-07-G9: Two `replacePaymentQr` calls at once with the same `seenUpdatedAt` replace once
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer, two direct calls in parallel. **Tags:** (v1.1 review, Sol Arch A2; CS rule 5, SA-001 §9) · Staging note: two parallel calls · Provisional — design
- **Setup:** SET-FULL; two unconfirmed own uploads (QR-HOA-2 and a second copy).
- **Action:** Fire two calls together with the same `seenUpdatedAt`: once both with the same upload id, once with the two ids.
- **Expected:** One upload current; one `settings.qrReplaced` entry; one set of officer alerts and one self-alert; the other call refused. (The screen guard is G4.)
- **Don't assert:** which call wins.

#### TC-07-G10: Once `config/payment` exists, a call with `seenUpdatedAt` absent, null or in the future is refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer, direct calls to both callables. **Tags:** (v1.1 review, Sol Arch A3) · Provisional — design
- **Setup:** SET-FULL.
- **Action:** Call each callable with a valid change and `seenUpdatedAt` left out; then `null`; then a time one day after the stored `updatedAt`.
- **Expected:** All six calls refused; nothing written; no entry; no alert.
- **Don't assert:** error code.

#### TC-07-G11: Before `config/payment` exists, the first save with `seenUpdatedAt: null` is accepted
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** (v1.1 review, Sol Arch A3) · Provisional — design
- **Setup:** SET-NONE.
- **Action:** Call `saveDuesSettings` with dues and payee and `seenUpdatedAt: null`.
- **Expected:** The document is created with both values and an `updatedAt`; one entry per field. (A second null call afterwards is G10.)
- **Don't assert:** —

#### TC-07-G12: A save whose response is lost, then retried, is stored once
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1 review) · NG-7 · Staging note: drop the first response (proxy or injected fault) after the transaction commits
- **Action:** Save ₱2,000.00; the first response never arrives; the client retries, or she presses "Save settings" again, with the same `seenUpdatedAt`.
- **Expected:** `monthlyDuesCentavos` = 200000; exactly one `settings.changed` entry; the retry refused as stale on the server. What the treasurer then sees (the stale-edit message although her own change landed, or a "Saved" outcome): NG-7.
- **Don't assert:** the screen message (NG-7).

## H. Storage rules and server checks on the QR

#### TC-07-H1: The treasurer can create an object under `config/payment-qr/` with her own `uploaderUid`
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct upload. **Tags:** Provisional — design
- **Expected:** Allowed.
- **Don't assert:** —

#### TC-07-H2: The treasurer cannot overwrite or delete an existing QR object
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct Storage calls. **Tags:** Provisional — design
- **Expected:** Upload to an existing path refused; delete refused; the object unchanged.
- **Don't assert:** —

#### TC-07-H3: The admin office cannot upload to the QR path
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Admin office. **Tags:** —
- **Expected:** Refused explicitly.
- **Don't assert:** —

#### TC-07-H4: Homeowner, board and guard cannot upload to the QR path
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Homeowner, Board, Guard. **Tags:** —
- **Expected:** Each refused explicitly.
- **Don't assert:** —

#### TC-07-H5: An upload whose `uploaderUid` names someone else is refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** Provisional — design
- **Action:** Upload with `uploaderUid` = S-TREAS-2's uid; and with no `uploaderUid`.
- **Expected:** Both refused.
- **Don't assert:** —

#### TC-07-H6: `replacePaymentQr` refuses another treasurer's upload id
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** Provisional — design
- **Setup:** S-TREAS-2 uploaded an object but didn't confirm.
- **Action:** S-TREAS calls `replacePaymentQr` with that id.
- **Expected:** Refused; current QR unchanged; no alert, no entry.
- **Don't assert:** —

#### TC-07-H7: `replacePaymentQr` refuses an upload id with no object
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** Provisional — design
- **Expected:** Refused; unchanged.
- **Don't assert:** —

#### TC-07-H8: `replacePaymentQr` with an older upload of one's own puts it back, with alerts and a log entry
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** (v1.1: G-13) · Provisional — design
- **Action:** After D2, call with QR-HOA's original upload id (hers) and the current `seenUpdatedAt`.
- **Expected:** Allowed: `qrUploadId` is QR-HOA's id again, `qrUpdatedAt` moves; "replaced" officer alerts, the self-alert and one `settings.qrReplaced` entry, as for any replacement. Never a change without alerts and an entry.
- **Don't assert:** —

#### TC-07-H9: `replacePaymentQr` refuses an object over the size limit or of the wrong type, even if Storage accepted it
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct calls. **Tags:** Staging note: object placed with the admin SDK · Provisional — design
- **Action:** Objects of 3 MB PNG and of type `application/pdf` at the QR path; call with each id.
- **Expected:** Both refused; current QR unchanged.
- **Don't assert:** —

#### TC-07-H10: A PDF named and typed as PNG, chosen in the dialog, never becomes current
**Priority** P2 · **Type** Security · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: G-14) · NG-1
- **Action:** FILE-SPOOF through the dialog.
- **Expected:** Refused on screen with a message; current QR unchanged; no alert, no entry. Which message (the scenario's "Upload a PNG or JPG image under 2 MB." after confirming, or the read-back's "We couldn't find a QR code in this image…" before confirm is possible): NG-1. Sol Arch recommends the screen check the first bytes before decoding, so the file error wins. The server's own refusal is H15.
- **Don't assert:** the message wording and the step it appears at (NG-1).

#### TC-07-H11: Any signed-in user can read the current QR; a signed-out visitor can't
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Homeowner, Guard; Signed-out. **Tags:** —
- **Expected:** Signed-in reads allowed; signed-out refused.
- **Don't assert:** —

### H (v1.1: r5, G-9, G-13, G-14): the exact size edge, "already current", the signature check

#### TC-07-H12: The Storage rule accepts 2,097,152 bytes and refuses 2,097,153
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct upload with her `uploaderUid`. **Tags:** (v1.1: r5, G-9) · Provisional — design
- **Action:** Upload FILE-2MB-EXACT and FILE-2MB-PLUS1 straight to `config/payment-qr/{new id}`.
- **Expected:** The first allowed; the second refused explicitly.
- **Don't assert:** —

#### TC-07-H13: `replacePaymentQr` accepts a 2,097,152-byte object and refuses 2,097,153
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** (v1.1: r5, G-9) · Staging note: objects placed with the admin SDK (bypassing the Storage rule) · Provisional — design
- **Expected:** The exact object becomes current; the one-byte-over object is refused, current QR unchanged, no alert, no entry.
- **Don't assert:** —

#### TC-07-H14: `replacePaymentQr` with the current upload id is refused with "This is already the payment QR code."
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** (v1.1: r5, G-13) · Provisional — design
- **Setup:** SET-FULL (QR-HOA current, her upload).
- **Action:** Call with QR-HOA's upload id and the current `seenUpdatedAt`.
- **Expected:** Refused with that message; `qrUpdatedAt` and `updatedAt` unchanged; no alert; no entry.
- **Don't assert:** error code.

#### TC-07-H15: `replacePaymentQr` refuses an object whose first bytes are not a PNG or JPEG signature
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** (v1.1: r5, G-14) · Provisional — design (Sol Arch confirmed the check in the v1.1 review) · Staging note: FILE-SIGSPOOF placed at the QR path
- **Action:** Call with FILE-SIGSPOOF's upload id (declared `image/png`, under 2 MB, her `uploaderUid`).
- **Expected:** Refused; current QR unchanged; no alert; no `settings.qrReplaced` entry. A valid PNG (8-byte header `89 50 4E 47 0D 0A 1A 0A`) and a valid JPEG (`FF D8 FF`) with matching metadata are accepted (control).
- **Don't assert:** that the server decodes the QR (it doesn't; read-back stays in the browser).

#### TC-07-H16: Rewriting an existing QR object's metadata is refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer and Second treasurer, direct Storage calls. **Tags:** (v1.1 review, Sol Arch A4a) · Provisional — design
- **Action:** Update the metadata of an existing object under `config/payment-qr/`: S-TREAS sets `uploaderUid` on her own object to S-TREAS-2's uid; S-TREAS-2 sets it on S-TREAS's object to his own.
- **Expected:** Both refused explicitly; metadata unchanged (so H6's ownership check can't be dodged).
- **Don't assert:** —

#### TC-07-H17: A direct upload with content type `application/pdf` is refused by the Storage rule
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct upload with her `uploaderUid`. **Tags:** (v1.1 review, Sol Arch A4b) · Provisional — design
- **Expected:** Refused explicitly; no object created.
- **Don't assert:** —

#### TC-07-H18: An upload to the QR path while signed out is refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Signed-out visitor. **Tags:** (v1.1 review, Sol Arch A4c)
- **Expected:** Refused explicitly; no object created.
- **Don't assert:** —

#### TC-07-H19: An image whose declared type and first bytes disagree never becomes current silently
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** (v1.1 review) · NG-1 · Provisional — design
- **Setup:** A valid JPEG QR stored as `image/png`, and a valid PNG QR stored as `image/jpeg`, each with her `uploaderUid`.
- **Action:** Call `replacePaymentQr` with each id.
- **Expected:** Never current without alerts and an entry. Whether a real image with the wrong declared type is accepted or refused: NG-1.
- **Don't assert:** accept or refuse (NG-1).

## M. Who can change settings

#### TC-07-M1: Firestore refuses every client write to `config/payment`, including the treasurer's
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, Admin office, Board, Homeowner, Guard. **Tags:** Provisional — design
- **Action:** Each tries set, update and delete on `config/payment`.
- **Expected:** All refused explicitly; document unchanged.
- **Don't assert:** —

#### ~~TC-07-M2: The treasurer's callables succeed~~ — Retired in v1.1
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** Yes
**Retired in v1.1 (review):** restated A1 and D2 with no assertion of its own. The treasurer's allowed calls are owned by A1 (`saveDuesSettings`) and D2 (`replacePaymentQr`).

#### TC-07-M3: The admin office's callable requests are refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Admin office. **Tags:** —
- **Expected:** Both callables refused; nothing changes; no entry; no alert.
- **Don't assert:** error code.

#### TC-07-M4: Board, homeowner and guard callable requests are refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Board, Homeowner, Guard. **Tags:** —
- **Expected:** All refused.
- **Don't assert:** —

#### ~~TC-07-M5: A homeowner cannot change settings by any route~~ — Retired in v1.1
**Priority** P1 · **Type** Security · **Layer** TBD — QE · **Writes** Yes
**Retired in v1.1 (review):** re-ran M1, M4 and H4 from one account. The acceptance scenario "A homeowner cannot change settings" is owned by M1 (Firestore), M4 (callables) and H4 (Storage), each run as U-MARIA.

#### TC-07-M6: A removed treasurer with a valid token, and a claim without a staff document, are refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-EXTREAS; claim-only account. **Tags:** L-004
- **Expected:** Callables refused; Storage upload refused (rule's `firestore.get()` on `staff/{uid}`).
- **Don't assert:** —

#### TC-07-M7: An admin write of dues or QR keys to `config/settings` is refused by the closed key list
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Admin office (S-ADMIN); also Treasurer. **Tags:** (v1.1: G-15) · Provisional — design
- **Action:** Write `monthlyDuesCentavos: 1`; then `qrPath: "x"`; then a key not on the list (`zzExtra: 1`) into `config/settings`. **(v1.2, r6 Q25)** Then each receipt key: `title` (or `receiptTitle`), `printNotBirNotice`, `hoaTin`, `hoaAddress`.
- **Expected:** Each refused explicitly; `config/settings` unchanged. (Reads from `config/settings` are M11.) **(v1.2)** The receipt keys are refused for the treasurer too: they live only in `config/receipt`, written by `saveReceiptSettings` (REQ-013, TC-13 owns that callable). Layer kept.
- **Don't assert:** the full list of allowed keys (it grows with the booking pause in R3).

#### TC-07-M8: A signed-out visitor cannot read `config/payment`
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Signed-out. **Tags:** —
- **Expected:** Refused explicitly.
- **Don't assert:** —

#### TC-07-M9: Every signed-in account, linked or not yet linked, can read `config/payment`
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Homeowner (U-JUAN, linked); a signed-in account with no household. **Tags:** (v1.1: G-16)
- **Expected:** Both reads allowed (intended: no personal data; given to every household anyway).
- **Don't assert:** —

#### TC-07-M10: A guard can read `config/payment`
**Priority** P3 · **Type** Security · **Layer** API · **Writes** No
**Role:** Guard (S-GUARD). **Tags:** (v1.1: G-16)
- **Expected:** Read allowed (intended, G-16). The guard has no screen showing it (P4) and can't read any household's bills (TC-02).
- **Don't assert:** —

#### TC-07-M11: Dues or QR values found in `config/settings` are never used by billing or the Pay card
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Lane:** exclusive — asserts the app-wide `config/payment` and `config/settings` documents and what billing and the Pay card read from them
**Role:** Data setup; Treasurer and Homeowner read. **Tags:** (v1.1: r5, G-15) · Staging note: admin SDK write
- **Setup:** SET-FULL; seed `config/settings.monthlyDuesCentavos = 100` and `config/settings.qrPath` pointing at QR-HOA-2 with the admin SDK.
- **Expected:** The billing card still says "Rate ₱1,800.00 per household"; U-JUAN's Pay card still shows QR-HOA.
- **Don't assert:** —

#### TC-07-M12: The admin office can still change the allowed invitation-expiry key in `config/settings`
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Admin office (S-ADMIN); Treasurer (S-TREAS). **Tags:** (v1.1 review, Sol Arch A5: positive control for M7) · Provisional — design · **v1.2 (Q3, REQ-007 r6):** in R1 the closed list is exactly the two invitation expiry fields (REQ-004 decision 6); this case writes each of the two. TC-02-B19 cross-refers here (Q3) rather than repeating it
- **Action:** Change the invitation expiry by the route REQ-004 defines (TC-04 V-block).
- **Expected:** Allowed and stored for the admin office. **Also allowed for the treasurer:** REQ-004 decision 6 (approved) lets both the admin office and the treasurer change it (TC-04-M18). The review asked for the treasurer to be refused; that would contradict decision 6, so it isn't asserted.
- **Don't assert:** —

#### TC-07-M13: Board, homeowner and guard writes of the invitation-expiry key are refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Board, Homeowner, Guard. **Tags:** (v1.1 review, Sol Arch A5) · Provisional — design
- **Action:** Each writes the invitation-expiry key to `config/settings`.
- **Expected:** Each refused explicitly; `config/settings` unchanged.
- **Don't assert:** —

#### TC-07-M14: A signed-out call to either callable is refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** Signed-out visitor. **Tags:** (v1.1 review, Sol Arch A6)
- **Action:** Call `saveDuesSettings` and `replacePaymentQr` with no auth.
- **Expected:** Both refused; nothing written; no entry; no alert.
- **Don't assert:** error code.

## J. Activity log entries

#### TC-07-J1: A dues change writes `settings.changed` with field, before and after
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer; data check. **Tags:** Provisional — design
- **Expected:** One entry: field monthly dues, before 180000, after 200000, actor S-TREAS (Treasurer). (Sentence: TC-06-A13.)
- **Don't assert:** —

#### TC-07-J2: A payee change is logged with the old and new value
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer; Board reads the log. **Tags:** (v1.1: G-4; TC-06 G-4, REQ-007 wins)
- **Action:** Change payee from "ZZ Greenfield Homes HOA" to "ZZ Greenfield Homes HOA Inc."; save.
- **Expected:** One `settings.changed` entry, field payee name, before and after holding those values; the log reads "ZZ Carmela Cruz (Treasurer) changed the payee name from "ZZ Greenfield Homes HOA" to "ZZ Greenfield Homes HOA Inc."".
- **Don't assert:** —

#### TC-07-J3: A QR replacement writes `settings.qrReplaced`
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer; data check. **Tags:** Provisional — design
- **Expected:** One entry with actor S-TREAS and the new upload id (so the clean-up job keeps the image, K2); log reads "ZZ Carmela Cruz (Treasurer) replaced the payment QR code".
- **Don't assert:** —

#### TC-07-J4: A refused save writes no entry
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer (stale), Admin office (refused). **Tags:** —
- **Expected:** No `settings.*` entry from either attempt.
- **Don't assert:** —

### J (v1.1: r5, G-1, G-4): first upload, instructions, one entry per field

#### TC-07-J5: The first upload is logged as `settings.qrReplaced` with `before: null`, read "set up the payment QR code"
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer; Board reads the log. **Tags:** (v1.1: r5, G-1) · Provisional — design
- **Setup:** SET-RATE; first upload (D1).
- **Expected:** One `settings.qrReplaced` entry, `before` null, the new upload id, actor S-TREAS; the log reads "ZZ Carmela Cruz (Treasurer) set up the payment QR code" (not "replaced").
- **Don't assert:** —

#### TC-07-J6: An instructions change is logged with the field name only, no text
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer; Board and Admin office read the log. **Tags:** (v1.1: r5, G-4; REQ-006 r5 G-5)
- **Action:** Change the instructions to "ZZ Pay before the 25th and text ZZ-TEST-PHONE-000"; save.
- **Expected:** One `settings.changed` entry naming the payment instructions field with no before or after text; the log reads "ZZ Carmela Cruz (Treasurer) changed the payment instructions"; neither the old nor the new instruction text appears anywhere in the entry.
- **Don't assert:** —

#### TC-07-J7: Dues and account label changed in one save write two entries, saved together with the change
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r5, G-4) · Staging note: inject a failure on the second audit write · Provisional — design
- **Action:** Change dues to 2000 and the account label in one save; then repeat with an injected failure.
- **Expected:** Without the failure: exactly two `settings.changed` entries (monthly dues 180000 → 200000; account label old → new with values), one per changed field, none for the unchanged fields. With the failure: neither field changed and no entry.
- **Don't assert:** entry order.

## K. Daily clean-up of orphaned uploads

#### TC-07-K1: An orphaned upload older than 7 days is deleted
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** Daily job. **Tags:** Staging note: controllable clock, admin SDK · Provisional — design
- **Setup:** An object uploaded 8 days ago, never current, not in any audit entry.
- **Expected:** Deleted after the job runs.
- **Don't assert:** job schedule.

#### TC-07-K2: The current image and every image named in an audit entry are kept
**Priority** P1 · **Type** Data integrity · **Layer** Unit · **Writes** Yes
**Role:** Daily job. **Tags:** Provisional — design
- **Setup:** Current QR-HOA-2 (uploaded 30 days ago); previous QR-HOA (in a `settings.qrReplaced` entry, 60 days ago).
- **Expected:** Both kept.
- **Don't assert:** —

#### TC-07-K3: Orphans of 6 days and of exactly 168 hours are kept
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Daily job. **Tags:** (v1.1: G-17) · Staging note: controllable clock
**Clock:** "now" is passed in or set on the controllable clock, never the real date; run with the runner's zone at Asia/Manila and again at UTC (review, owner's date rule).
- **Setup:** Two orphans, created 6 days and exactly 168 hours before the job's run time.
- **Expected:** Both kept after the run.
- **Don't assert:** job schedule.

#### TC-07-K4: An upload in an open dialog isn't deleted from under the treasurer
**Priority** P3 · **Type** Stale reference · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; daily job. **Tags:** —
- **Setup:** Upload chosen just now; job runs; confirm.
- **Expected:** The confirm succeeds (the object is younger than 7 days).
- **Don't assert:** —

#### TC-07-K5: An orphan of 168 hours and 1 minute is deleted on that run
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Daily job. **Tags:** (v1.1: r5, G-17) · Staging note: controllable clock · Provisional — design
**Clock:** "now" is passed in or set on the controllable clock, never the real date; run with the runner's zone at Asia/Manila and again at UTC (review, owner's date rule).
- **Setup:** An orphan created 168 h 1 min before the job's run time, never current, in no audit entry.
- **Expected:** Deleted by that run.
- **Don't assert:** job schedule.

#### TC-07-K6: The clean-up job touches nothing outside `config/payment-qr/`
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Daily job. **Tags:** (v1.1 review) · Staging note: controllable clock, admin SDK · Provisional — design
**Clock:** "now" is passed in or set on the controllable clock, never the real date; run with the runner's zone at Asia/Manila and again at UTC (review, owner's date rule).
- **Setup:** Objects older than 168 hours, never current and in no audit entry, under the REQ-010 payment-proof path, under `config/` beside the QR folder, and under a path that only starts with the same letters (`config/payment-qr-old/`).
- **Expected:** After the run every one of them still exists, unchanged.
- **Don't assert:** job schedule.

## P. Navigation

#### TC-07-P1: The treasurer reaches Settings → Dues and payment from the menu
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Settings highlighted (one `aria-current`); both cards visible.
- **Don't assert:** card order.

#### TC-07-P2: The board has no Dues and payment card
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** Board. **Tags:** —
- **Expected:** No Settings item in the board menu (REQ-002 R1); opening the Settings address shows the no-access page or no payment card.
- **Don't assert:** which.

#### TC-07-P3: The admin office sees the card read-only with the note
**Priority** P1 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Admin office (S-ADMIN). **Tags:** —
- **Expected:** Values shown; "Only the treasurer can change dues and payment settings."; no editable field; no "Save settings" or "Upload/Replace QR code".
- **Don't assert:** styling of read-only fields.

#### TC-07-P4: Homeowner and guard opening the Settings address see the no-access page
**Priority** P1 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** Homeowner, Guard. **Tags:** —
- **Expected:** "You don't have access to this page".
- **Don't assert:** —

#### TC-07-P5: Leaving the card with unsaved typing asks "Leave without saving?"
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-18)
- **Action:** Type a new rate; open Homeowners from the menu.
- **Expected:** "Leave without saving? Your changes to dues and payment settings will be lost." with "Stay" and "Leave"; still on Settings until she chooses; nothing saved.
- **Don't assert:** —

#### TC-07-P6: An announcement pop-up appearing while the QR dialog is open doesn't lose the upload
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Treasurer. **Tags:** Depends on REQ-017 (S3) · **v1.2: Planned (needs REQ-017, S3)** (Q17; was Blocked), matching TC-08-P8
- **Expected:** After the pop-up, the dialog still holds the chosen image and typed REPLACE; confirm works.
- **Don't assert:** stacking.

#### ~~TC-07-P7: A board member's QR alert opens the Activity log filtered to Settings~~ — Retired in v1.2 (review PB-6)
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Retired in v1.2 (review PB-6, fix plan):** the board QR alert landing on the Activity log filtered to Settings is **TC-06-P8** (the one browser end to end); the stored route `activityLog` with type `settings` is **TC-11-E11**. The writer's side (who gets the alert, its text) stays in this plan's E-block. Kept below for the record.
**Role:** Board (S-BOARD-1). **Tags:** (v1.1: G-19; REQ-011 r5) · NG-5 (REQ-011 catalogue row) · **v1.2:** REQ-011 r7's "Board notices" paragraph and decision 9 say every board notice opens the Activity log with its type, handed over in memory (route `activityLog`, MF-5); NG-5 is now wording housekeeping only and holds nothing here
- **Action:** After E1 (and separately after E6), press the QR alert.
- **Expected:** The notification's stored route code is `activityLog` with type Settings; marked read; the Activity log opens with the type filter on Settings and the QR entry visible; Activity log highlighted in the menu; never the no-access page.
- **Don't assert:** whether other filters are preset.

#### TC-07-P12: A treasurer's QR alert opens Settings → Dues and payment
**Priority** P3 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** Second treasurer (S-TREAS-2). **Tags:** (v1.1: r5, G-19)
- **Action:** After E1, press the QR alert.
- **Expected:** The notification's stored route code is `settings`; marked read; Settings opens at the Dues and payment / Payment QR code cards; Settings highlighted.
- **Don't assert:** scroll position.

### P (v1.1: r5, G-18): Stay, Leave, browser warning, clean card

#### TC-07-P8: "Stay" keeps the treasurer on the card with her typing
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-18)
- **Action:** As P5; press "Stay".
- **Expected:** Prompt closes; still on Settings; the typed rate still in the field; Settings still highlighted; focus back on the card.
- **Don't assert:** —

#### TC-07-P9: "Leave" discards the typing, saves nothing and opens the chosen page
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-18)
- **Action:** As P5; press "Leave"; come back to Settings.
- **Expected:** Homeowners opens; `config/payment` unchanged; on return the card shows the saved values, not the typing.
- **Don't assert:** —

#### TC-07-P10: Closing or reloading the tab with unsaved typing shows the browser's leave warning
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-18) · Staging note: browser-native dialog, check by hand in each browser
- **Action:** Type a new rate; reload; then close the tab.
- **Expected:** The browser's own leave warning each time (not the in-app prompt); choosing to stay keeps the typing.
- **Don't assert:** the browser's wording.

#### TC-07-P11: No leave prompt when nothing was typed or after a successful save
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** Treasurer. **Tags:** (v1.1: r5, G-18)
- **Action:** Open the card and leave at once; then type a change, save successfully, and leave; then reload.
- **Expected:** No in-app prompt and no browser warning in any of the three.
- **Don't assert:** —

## Q. Usability and accessibility (WCAG 2.2 AA, 375 px)

#### TC-07-Q1: The card is one column at 375 px and every control is usable
**Priority** P2 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Treasurer on a phone. **Tags:** DEF-001
- **Expected:** No horizontal scroll; dialogs fit; typed confirmation reachable above the keyboard.
- **Don't assert:** —

#### TC-07-Q2: The homeowner Pay card at 375 px
**Priority** P1 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Homeowner on a phone. **Tags:** DEF-001
- **Expected:** QR large enough to scan from another phone or to save; "SCAN TO PAY" and "QR code updated" visible; no horizontal scroll.
- **Don't assert:** pixel size.

#### TC-07-Q3: "Monthly dues" opens the decimal keypad, with "₱" outside the field
**Priority** P3 · **Type** Usability · **Layer** UI (mobile) · **Writes** No
**Role:** Treasurer on a phone. **Tags:** —
- **Expected:** `inputmode="decimal"`; the ₱ prefix is not part of the value.
- **Don't assert:** —

#### TC-07-Q4: Errors sit under their field, are announced, and validate on blur
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer, screen reader. **Tags:** —
- **Expected:** Leaving an empty dues field shows the error under it, linked to the field and announced.
- **Don't assert:** —

#### TC-07-Q5: With an image chosen, neither the backdrop nor Escape closes the QR dialog
**Priority** P1 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-20)
- **Action:** Choose an image, type REPLACE, click the backdrop; then press Escape.
- **Expected:** Both times the dialog stays open with the image, the read-back and the typed REPLACE kept; "Cancel" then closes it (D11).
- **Don't assert:** —

#### TC-07-Q6: Focus moves into the dialogs and returns to the button afterwards
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Treasurer, keyboard. **Tags:** —
- **Expected:** On open, focus in the dialog; on close, back on "Replace QR code" or "Save settings".
- **Don't assert:** —

#### TC-07-Q7: Loading shows a skeleton card
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Skeleton card, not empty fields that could be saved.
- **Don't assert:** —

#### TC-07-Q8: Saving while offline doesn't leave "Saving…" forever
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** Assumption: callables fail when offline rather than queue
- **Expected:** The save error shows; fields kept.
- **Don't assert:** timeout.

#### TC-07-Q9: Labels and hints are visible and contrast meets 4.5:1
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** Each field has a visible label and the dues hint "Applies to the next billing run. Bills already created keep their amount."
- **Don't assert:** —

#### TC-07-Q10: Escape on the QR dialog with nothing chosen or typed closes it and returns focus to the button
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Treasurer, keyboard. **Tags:** (v1.1: r5, G-20)
- **Action:** SET-FULL: "Replace QR code", press Escape at once. SET-RATE: "Upload QR code", press Escape.
- **Expected:** Dialog closes; focus on "Replace QR code" (or "Upload QR code" on the first-upload card); nothing uploaded.
- **Don't assert:** —

#### TC-07-Q11: One typed letter with no image is enough to stop Escape closing the QR dialog
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Treasurer, keyboard. **Tags:** (v1.1: r5, G-20 "anything is typed")
- **Action:** Open the dialog; type "R" in the confirmation field without choosing an image; press Escape; click the backdrop; press "Cancel".
- **Expected:** Escape and backdrop leave it open with "R" kept; "Cancel" closes it.
- **Don't assert:** —

## R. Copy consistency

#### TC-07-R1: Field labels match the copy of record, not the mock-up
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Expected:** "Monthly dues per household (₱)", "Payee name shown to homeowners" (not the mock-up's "Payee name shown on the QR"), "Account label", "Payment instructions"; dues hint as Q9 (not the mock-up's "Past bills stay the same.").
- **Don't assert:** —

#### TC-07-R2: Dates read "Dec 2, 2026" in the alert, the self-alert and "QR code updated"
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Treasurer, Board, Homeowner. **Tags:** —
- **Expected:** The same date in the same format in all three.
- **Don't assert:** —

#### TC-07-R3: A first upload says "set up" everywhere; a later replacement says "replaced" everywhere
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** Yes
**Role:** Treasurer, Board. **Tags:** (v1.1: r5, G-1)
- **Action:** First upload (D1), then a replacement (D2).
- **Expected:** First: "Use this QR code for payments?" dialog, "set up by" officer alert, "You set up" self-alert, "set up the payment QR code" log line. Second: "Replace the payment QR code?", "replaced by", "You replaced", "replaced the payment QR code". No screen mixes the two words for one event.
- **Don't assert:** —

## S. Back-compat and environments

#### TC-07-S1: Before the first save, the card shows its "no rate" and "no QR" states
**Priority** P1 · **Type** Back-compat · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** —
- **Setup:** SET-NONE.
- **Expected:** Dues field empty (not "0.00"); "No QR code yet…"; the billing card shows "Set the monthly dues in Settings before billing." (TC-08).
- **Don't assert:** —

#### TC-07-S2: Before the first save, the homeowner sees the "not set up" state, not an error
**Priority** P2 · **Type** Back-compat · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Setup:** SET-NONE (no `config/payment` document at all).
- **Expected:** "Online payment isn't set up yet. Pay at the admin office for now."; no load error; no "₱0.00" in the sub-heading.
- **Don't assert:** the sub-heading's dues part with no rate and no bills (v1.1: G-3 answered for the other states, A7, A15, A16, A20; this state is NG-2).

#### TC-07-S3: The first save with dues but no payee shows the payee message and saves nothing
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: G-8) · (v1.1 review: screen half)
- **Setup:** SET-NONE.
- **Action:** Enter dues 1800 only; "Save settings".
- **Expected:** "Enter the payee name homeowners will see in their e-wallet or bank app." under the payee field, before any first-save confirm; no call sent. (Server half: S3s.)
- **Don't assert:** —

#### TC-07-S3s: The first `saveDuesSettings` call with dues but no payee is refused
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** (v1.1 review: server half of S3; G-8) · Provisional — design
- **Setup:** SET-NONE.
- **Action:** Call with `changes: {monthlyDuesCentavos: 180000}` and `seenUpdatedAt: null`.
- **Expected:** Refused; no `config/payment` document; no entry.
- **Don't assert:** error code.

#### TC-07-S4: No production QR is ever in staging data, and staging's QR is never in production
**Priority** P3 · **Type** Integration · **Layer** Manual (staging) · **Writes** No
**Role:** Go-live checklist (manual). **Tags:** Staging only
- **Expected:** Staging's `config/payment-qr/` holds only test images; the go-live checklist has the line "the treasurer uploads the production QR in production only".
- **Don't assert:** production contents (never read).

#### TC-07-S5: A `saveDuesSettings` call carrying a key outside its closed list is refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** Treasurer, direct call. **Tags:** Provisional — design · (v1.1 review, Sol Arch A1: `changes` takes a closed key list)
- **Setup:** SET-FULL with `maxPaymentCentavos` set by the developer script.
- **Action:** One call each with `changes` holding `maxPaymentCentavos`, `qrPath`, `qrUploadId`, `qrUpdatedBy` or `updatedAt`, each beside a valid dues change.
- **Expected:** Every call refused as a whole (the dues change isn't saved either); all stored values unchanged; no `notifications` written; no entry. A normal dues save leaves `maxPaymentCentavos` unchanged.
- **Don't assert:** error code.

#### TC-07-S6: The first save with a payee but no dues shows the dues error and saves nothing
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Treasurer. **Tags:** (v1.1: r5, G-8 "the first-ever save needs both") · (v1.1 review: screen half)
- **Setup:** SET-NONE.
- **Action:** Enter a payee only; "Save settings".
- **Expected:** "Enter the monthly dues in pesos, more than ₱0" under the dues field; no call sent. (Server half: S6s.)
- **Don't assert:** —

#### TC-07-S6s: The first `saveDuesSettings` call with a payee but no dues is refused
**Priority** P3 · **Type** Security · **Layer** API · **Writes** No
**Role:** Treasurer, direct call. **Tags:** (v1.1 review: server half of S6; G-8) · Provisional — design
- **Setup:** SET-NONE.
- **Action:** Call with `changes: {payeeName: "ZZ Greenfield HOA"}` and `seenUpdatedAt: null`.
- **Expected:** Refused; no `config/payment` document; no entry.
- **Don't assert:** error code.

## T. Dates in Manila

#### TC-07-T1: A replacement at 11:30 PM Manila is dated that day everywhere
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; Board; Homeowner. **Tags:** Staging note: controllable clock, server in UTC
**Clock:** "now" is passed in or set on the controllable clock, never the real date; run with the runner's zone at Asia/Manila and again at UTC (review, owner's date rule).
- **Setup:** Dec 2, 2026 23:30 Manila (15:30 UTC).
- **Expected:** Alerts and "QR code updated" say Dec 2, 2026.
- **Don't assert:** —

#### TC-07-T2: A replacement at 12:30 AM Manila is dated the new day, though UTC is the day before
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Treasurer; Board; Homeowner. **Tags:** Staging note: controllable clock
**Clock:** "now" is passed in or set on the controllable clock, never the real date; run with the runner's zone at Asia/Manila and again at UTC (review, owner's date rule).
- **Setup:** Dec 3, 2026 00:30 Manila (Dec 2 16:30 UTC).
- **Expected:** Dec 3, 2026 in the alert, the self-alert and "QR code updated".
- **Don't assert:** —

#### TC-07-T3: A homeowner on a phone in another time zone sees the Manila date
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner, browser zone America/Los_Angeles. **Tags:** —
**Clock:** "now" is passed in or set on the controllable clock, never the real date; run with the runner's zone at Asia/Manila and again at UTC (review, owner's date rule).
- **Setup:** As T2.
- **Expected:** "QR code updated Dec 3, 2026".
- **Don't assert:** —

## X. Exploratory charters

#### TC-07-X1: 20 minutes trying to swap the QR without anyone noticing
**Priority** P1 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** Treasurer, admin office and homeowner with devtools. **Tags:** —
- **Charter:** Upload under other paths, reuse ids, race confirm and cancel, call callables with crafted payloads, upload from the admin account, try a replacement that skips the alert or the log. Any route that changes what homeowners scan without an entry and an alert is a P1 finding. Time-box 20 min.

#### TC-07-X2: 15 minutes with real-looking QR images from phones
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** No
**Role:** Treasurer on a phone and a laptop. **Tags:** Blocked — spike (needs sample test codes from GCash, Maya and a bank, generated for testing, never a live account) · **v1.2: still Blocked (Q16):** waits for codes made for testing; the spike waits with the development hold (developer, with the treasurer's QR, before build)
- **Charter:** Screenshots with borders, rotated, low light, compressed by chat apps, cropped. Note which read, which give a name, which are refused. Time-box 15 min.

---

## Cases that hinge on open decisions

| Open item | Who decides | Cases |
|---|---|---|
| Do QR Ph person-to-person codes carry tag 59? (15-minute spike) | Developer, with the treasurer's QR | D5, X2 (test payloads exercise the parser either way). **v1.2 (Q16):** D5 runs now on a made-up payload; X2 stays Blocked on sample test codes |
| **(v1.2)** Announcement pop-up (REQ-017) not built until S3 | Build order (Q17) | P6: Planned (needs REQ-017, S3) |
| **(v1.2)** New gap NG-8 (trailing point; space after "₱") | BA | PP-12c, PP-14 (no case asserts them) |
| Staff two-step verification before the real QR is uploaded | Owner | None here (TC-01/TC-02 scope); X1 notes the risk |
| More than one collection account | Treasurer | None (one QR in R1) |
| Rate change needs a board resolution reference | HOA board | None until decided |
| Charges other than monthly dues | Treasurer | None (out of scope) |
| (v1.1) Server file-signature check (G-14) | Sol Arch: **confirmed** in the v1.1 review (PNG 8-byte header, JPEG `FF D8 FF`) | H15 (still *Provisional — design* until SA-001 carries it) |
| (v1.1) SA-001 §4.2 still lists `config/payment-qr.png` as written by the admin office | Sol Arch (own follow-up) | Every *Provisional — design* case |
| (v1.1) New gaps NG-1 to NG-7 | BA (NG-4: recorded as intended) | See Requirement gaps; each case names only the part that waits (H10, H19, S2, A20, B21, B12, G12, P7) |

## Coverage summary

Counts are active cases; retired ids are kept struck through and not counted.

| Block | Scope | Cases | P1 |
|---|---|---|---|
| A | Dues rate: save and what it applies to; (v1.1) first-run toast, homeowner sub-heading, no-change saves | 20 | 5 |
| B | Dues validation and boundaries; (v1.1) 25% both ways, first-save confirm, shared `parsePesos()` table (B26 retired) | 26 | 11 |
| C | Payee, account label, instructions; (v1.1) limits copy, trimming, counter, line breaks, server halves | 18 | 3 |
| D | Upload and replace the QR; (v1.1) first-upload dialog, whole-image view, typed confirmation edges | 23 | 11 |
| E | Officer alerts; (v1.1) first-upload alerts and self-alert, removed officers, route codes | 15 | 7 |
| F | What homeowners see | 9 | 5 |
| G | Two treasurers, double taps, stale; (v1.1) direct-call concurrency, `seenUpdatedAt`, lost response | 12 | 7 |
| H | Storage rules and server checks; (v1.1) exact size edge, "already current", signature check, metadata, PDF type, signed out | 19 | 12 |
| M | Who can change settings; (v1.1) closed key list both ways, signed-out calls (M2, M5 retired) | 12 | 8 |
| J | Activity log entries; (v1.1) "set up" entry, instructions field only, one entry per field | 7 | 5 |
| K | Orphan clean-up; (v1.1) 168-hour edge, nothing outside the QR folder | 6 | 2 |
| P | Navigation; (v1.1) leave prompt, alert targets by role | 12 | 2 |
| Q | Usability, WCAG 2.2 AA, 375 px; (v1.1) Escape rule | 11 | 2 |
| R | Copy consistency; (v1.1) "set up" vs "replaced" | 3 | 0 |
| S | Back-compat, environments; (v1.1) first save needs both fields, closed `changes` list | 8 | 2 |
| T | Dates in Manila | 3 | 1 |
| X | Exploratory charters | 2 | 1 |
| **Total** | | **206** active, 209 ids (v1: 142; +67, 3 retired) | **84** (v1: 68) |

**v1.2 (2026-12-13):** 3 new cases in B (B27 P1, B28, B29), so **209 active, 85 P1**, 212 ids (3 retired). Blocked: **1** (X2), was 3. See "Re-alignment (2026-12-13)". **After the review fixes: 208 active, 85 P1, 1 blocked, 4 retired (P7, PB-6).**

By stated type: boundary 45 · security / role 39 · negative 29 · usability, UI/UX and responsive 20 · integration 19 · happy path 14 · data integrity 14 · concurrency / stale reference 11 · navigation 11 · back-compat 2 · exploratory 2.

QE filled in every active case's **Layer** at triage on 2026-12-07 (see **QE triage** at the end; rows and statuses in [COVERAGE-MAP.md](COVERAGE-MAP.md)); the three retired cases keep `TBD — QE` and get no layer. **Lanes:** 7 cases were `exclusive` (A3, A6, E7, E14, E15, F5, M11); QE triage added E8 (finding 1), so 8. **Clock:** 12 cases take "now" passed in and run in Asia/Manila and UTC (A2, A5, A13, A14, E1, F3, K3, K5, K6, T1, T2, T3).

## v1.1 change log (for QE)

Source moved from REQ-007 **r4** to **r5** (gap answers G-1 to G-20; no new owner decision). Follow-ups read for exact copy: REQ-006 r5 (Settings sentences, instructions field only), REQ-009 r5 (homeowner sub-heading), REQ-011 r5 (QR alert routes and "set up" catalogue row). SA-001 still lacks Sol Arch's REQ-007 shape (§4.2 still lists `config/payment-qr.png` written by the admin office), so *Provisional — design* stays.

**Layers.** No case has been triaged, so every case, new, changed or untouched, is `TBD — QE`.

**Added in the r5 pass (44)**, each tagged "(v1.1: r5, G-n)":
- A13, A14 first-run toast without and with `firstPeriod` (G-2) · A15, A16, A20 homeowner sub-heading after billing, when equal, with no bills (G-3) · A17, A18, A19 no-change save by call, by revert, by added spaces (G-5).
- B17 decrease threshold, B18 dropped zero, B19 first-save "Go back" (G-6) · B20–B25 parser: thousands comma (P1), spaces, typed ₱, bad comma groups, two ₱, million with commas against the cap; B26 (since retired, below) (G-7).
- C10 trimming, C11 "{n} of 500" counter, C12 line breaks kept (G-8).
- D21 first-upload dialog copy (G-1), D22 whole image with hint (G-11), D23 misspelt / split confirmation (G-10).
- E13 "You set up…" self-alert (P1), E14 lone treasurer's first upload (G-1).
- H12 Storage rule and H13 callable at 2,097,152 / 2,097,153 bytes (G-9) · H14 current upload id refused "This is already the payment QR code." (G-13) · H15 server signature check (P1, G-14).
- M11 dues / QR values in `config/settings` never used (G-15).
- J5 first upload logged "set up", `before: null` (P1, G-1) · J6 instructions logged by field name only (P1, G-4 / REQ-006 G-5) · J7 two entries for two fields, all or nothing (G-4).
- K5 168 h + 1 min deleted (G-17).
- P8 Stay, P9 Leave, P10 browser warning, P11 no prompt when clean (G-18) · P12 treasurer's alert opens Settings (G-19).
- Q10 Escape on an empty dialog closes and returns focus, Q11 one typed letter blocks Escape (G-20).
- R3 "set up" vs "replaced" consistent (G-1).
- S6 first save with payee but no dues (G-8).

**Added from the reviews (23)**, each tagged "(v1.1 review)":
- Server halves (QA peer review Q2, one behaviour per case): B2s (P1), C1s (P1), C2s, C3s, C4s, C6s, C10s, S3s, S6s. Each asserts the stored outcome only, no screen wording.
- G8 (P1), G9 (P1): two direct calls at once with the same `seenUpdatedAt` give one write, one entry, one set of alerts (Sol Arch A2; CS rule 5, SA-001 §9).
- G10 (P1): `seenUpdatedAt` absent, null or in the future refused once the document exists; G11: null accepted on the very first save (Sol Arch A3).
- G12: lost response then retry is stored once; the screen outcome is NG-7.
- H16 (P1) metadata rewrite refused, H17 (P1) `application/pdf` upload refused, H18 (P1) signed-out upload refused (Sol Arch A4a–c); H19 declared type and first bytes disagree (NG-1).
- M12 positive control for M7 (allowed key still writable), M13 (P1) board, homeowner and guard refused that key (Sol Arch A5); M14 (P1) signed-out calls refused (Sol Arch A6).
- E15 removed officers count as "no other officer".
- K6 (P1) clean-up job touches nothing outside `config/payment-qr/`.

**Changed: expected result now follows r5's answer, hold removed (34):**
- G-1: E6 (now asserts the "set up by" alert; **P2 → P1**), E12 (owner alert on the first upload too), D4 (replacement dialog only; first upload is D21).
- G-2: A5 (first-run halves moved to A13 / A14).
- G-3: A7 (asserts the two-rate sub-heading; title changed; P3 → P2), S2 (no-rate-no-bill state moved to NG-2).
- G-4: A11 (toast only; entries moved to J7; P3 → P2), J2 (asserts old and new values).
- G-5: A12 ("No changes to save.", nothing sent; title changed; P3 → P2).
- G-6: B13 (increase only, 2250 / 2250.01 / 2251; title changed; Writes now Yes), B14 (asserts the "You're setting…" confirm).
- G-7: B15 (letters and exponent only; accepted forms moved to B20–B22), B16 (tag: minus sign is REQ-008 only).
- G-8: C1, C2, C3, C4, C6 (copy of record; C3 adds the trim-then-count edge; C6 adds the 60 limit), A10 (plain text; line breaks moved to C12), S3 (refused with the payee message; title changed; P3 → P2; Writes now No).
- G-9: D14 (exact bytes on screen; Storage and callable edges are H12, H13).
- G-10: D3 (" replace " and "Replace" enable).
- G-11: D18 (read-back of the first code, not refused; title changed).
- G-12: F8 (no live update; title changed).
- G-13: D10 (tag; NG-4 note), H8 (allowed with alerts and entry; title changed; P3 → P2).
- G-14: H10 (screen refusal asserted; message wording held by NG-1; server refusal moved to H15; title changed).
- G-15: M7 (refusal asserted; title changed).
- G-16: M9, M10 (reads allowed and intended; titles changed).
- G-17: K3 (exactly 168 h kept; title changed).
- G-18: P5 (asserts the prompt; title changed; P3 → P2).
- G-19: P7 (Activity log filtered to Settings; title changed; P3 → P2).
- G-20: Q5 (Escape now asserted to stay open; title changed).

**Changed by the reviews (13 more v1 cases; 47 in all), plus the v1.1 cases revised:**
- Screen halves now screen only, server half split out (Q2): B2, C1, C2, C3, C4, C6, S3 (v1 cases); C10, S6 (v1.1 cases); titles prefixed "On screen" where needed.
- B12 (Q3): Escape asserted to close the large-change dialog and save nothing; title changed; backdrop held by NG-6.
- S5 (Sol Arch A1): now asserts refusal of any key outside `saveDuesSettings`'s closed list (`maxPaymentCentavos`, `qrPath`, `qrUploadId`, `qrUpdatedBy`, `updatedAt`) and no notifications; title changed; **P2 → P1**; Type Security.
- Lanes added (Q1): A3, A6, F5, E7 (v1 cases); E14, M11 (v1.1 cases).
- Clock line added (owner's date rule): A2, F3, E1, T1, T2, T3 (v1 cases, not otherwise changed); A5, K3 (already changed); A13, A14, K5 (v1.1 cases).
- E1 (and P7, P12): stored route code `settings` / `activityLog` asserted. E7, E14: removed officers don't count (E15).
- H15: "Sol Arch to confirm" dropped; signature bytes named. H10: Sol Arch's view recorded under NG-1.
- B15, B16, B20–B25: cite their shared parser row (PP-n).
- D10: NG-4 recorded as intended, no longer held. J6: invented phone replaced with "ZZ-TEST-PHONE-000".

**Retired (3), ids kept, never reused:**
- **B26** "The same typed text gives the same amount in REQ-008 and REQ-010 inputs": repeated the parser rows on other screens. Replaced by the shared `parsePesos()` table PP-1 to PP-12, which TC-08 and TC-10 reference.
- **M2** "The treasurer's callables succeed": restated A1 and D2 with no assertion of its own. Owned by A1 and D2.
- **M5** "A homeowner cannot change settings by any route": re-ran M1, M4 and H4. Owned by M1, M4, H4 (acceptance table updated).

**Review item not applied as written:** Sol Arch A5 asked that a **treasurer** writing the invitation-expiry key be refused. REQ-004 decision 6 (approved by the owner) lets the admin office **and** the treasurer change invitation expiry (TC-04-E15 was retired for this, replaced by TC-04-M18). M12 therefore asserts the treasurer is allowed, and M13 covers board, homeowner and guard only. If the reviewers meant a different key, it needs the owner, not this plan.

**Also updated:** header (SA-001 §4.2 note), tags (lane, clock, server-half convention), fixtures (NO-RUN, FIRST-DEC, FILE-SIGSPOOF; exact byte sizes), round-trip register (rows 1–14 updated; rows 15, 16 added; review: rows 8, 9, 11), QR state enumeration (Storage rule line; signature, size and "already current" in the callable rule; new column for the current upload id; 168-hour rows), dues enumeration, shared `parsePesos()` table, acceptance table (15 r5 rows; review: G8–G12, B2s, server halves, H17, H19; M5 → M4), regression lens (shared parser, sub-heading, route codes, NAV-06, closed key list), failure-pattern table, scenario lists.

## Re-alignment (2026-12-13)

**Sources:** REQ-007 r6 (approved 2026-12-13); R1-BLOCKED-CASES-PROPOSALS Q3, Q16, Q17, Q25 (owner: "Accept all (Recommended)"); REQ-046 r3.1 SR3-4 and GAP-ANSWERS-TC-46 NG-5 (one peso parser); R1-REQ-REVISIONS-SOL-ARCH-REVIEW (REQ-007 nit: 20-character cap; MF-5 route `activityLog`); REQ-011 r7 (board notices), REQ-013 r8 (`config/receipt`). No case rests on Q14, Q21 or Q24. D5 rests on REQ-007's own Q16 working default (both outcomes specified; the spike only says which line the real code shows).

**Counts:** before 206 active · 84 P1 · 3 Blocked (D5, X2, P6) · 3 retired. After **209 active · 85 P1 · 1 Blocked (X2) · 3 retired · 3 new**. After the review fixes: **208 active · 85 P1 · 1 Blocked · 4 retired**.

| Case | What happened |
|---|---|
| D5 | **Unblocked** (Q16): Unit on a made-up payload with tag 59; Layer kept |
| P6 | **Unblocked** (Q17): Planned (needs REQ-017, S3), as TC-08-P8; Layer kept |
| X2 | **Still Blocked** (Q16): waits for sample codes made for testing; the spike waits with the development hold |
| PP table | Rewritten for the shared core and wrappers: PP-11 core accepts a sign (dues refuses); PP-11b, PP-13, PP-14 added (QE finding 3); PP-12 split into PP-12a/b/c (NG-3 answered except "1800."); PP-15 to PP-19 added ("1,80", "−1800", "+1800", 20 / 21 characters) |
| B16 | Changed: also "-1800", "−1800", "+1800" (r6 outline row); Layer kept |
| B21 | Changed: inner space no longer held (refused, B28); Layer kept |
| M7 | Changed: receipt keys written to `config/settings` refused for every role (Q25); Layer kept |
| M12 | Changed tag: R1's list is exactly the two invitation expiry fields (Q3); TC-02-B19 cross-refers here; Layer kept |
| P7 | Tag only: NG-5 holds nothing now (REQ-011 r7 "Board notices") |
| B27 | **New** (P1): "1,80" refused with the dues error |
| B28 | **New**: "1 800" refused with the dues error |
| B29 | **New**: parser length cap, 20 accepted and 21 refused |

**Not added here (belongs elsewhere):** the receipt settings card and `saveReceiptSettings` (TC-13); the `settings.changed` receipt sentences (TC-06-A41 to A43); the payment-amount and opening-balance screen lines for the new PP rows (TC-10 D-block, TC-08-J19 and the "1,80" opening row, which TC-08 v1.2 adds); the correction field's rows (TC-46).

**New gap for the BA:** NG-8 ("1800." and "₱ 1,800.00"). NG-3 answered; NG-5 now wording housekeeping.

QE: the new cases carry `TBD — QE`; triaged cases keep their Layer. The QE triage section below is v1.1's and is not edited by QA.


### Review fixes (2026-12-13)

| Finding | What was done |
|---|---|
| PB-6 | **P7 retired** to TC-06-P8 (browser end to end) and TC-11-E11 (route and type); acceptance row updated |
| PB-15 | B29, PP-18, PP-19 rewritten with unpadded 20- and 21-character inputs at core level, so the cap-or-trim order doesn't matter; the order is raised as NG-8 (c) |
| SA answer 16 | Added to NG-8 ("Sol Arch answers"); stays open for the BA, PP-12c and PP-14 still held |

**Counts after the review fixes:** 208 active · 85 P1 · 1 Blocked (X2) · 4 retired (P7 added) · 3 new.
## Requirement gaps for the BA

### G-1 to G-20 (raised in v1): all answered by REQ-007 r5

| # | Gap | Answer (REQ-007 r5) | Cases |
|---|---|---|---|
| G-1 | First-ever QR upload: alerts, self-alert, log wording | **Answered:** treated as a replacement for safety; "set up" wording in dialog, both alerts and log; `settings.qrReplaced` with `before: null`; owner alert too | D4, D21, E6, E12, E13, E14, J5, R3 |
| G-2 | Toast before the first billing run | **Answered:** names `config/billing.firstPeriod` if set, else "The first billing run will bill {amount} per household." | A5, A13, A14 |
| G-3 | Header shows the new rate too early | **Answered:** sub-heading shows the latest billed rate plus "{new} from {next period}" while they differ; saved rate when there are no bills | A7, A15, A16, A20, S2 (rest: NG-2) |
| G-4 | Log entries per field or per save; payee values | **Answered:** one entry per changed field in the save's transaction; dues, payee and label with values; instructions field name only | A11, J2, J6, J7 |
| G-5 | Save with no change | **Answered:** "No changes to save."; nothing sent; the callable writes nothing for an empty change | A12, A17, A18, A19 |
| G-6 | 25% check: decreases, exactly 25%, first save | **Answered:** both directions, strictly more than 25%; the first-ever save always asks | B13, B14, B17, B18, B19 |
| G-7 | Comma, spaces, exponent | **Answered:** shared `parsePesos()`: thousands commas in groups of three, one leading ₱ and spaces removed, exponent and letters refused | PP table; B15, B16, B20–B25 (rest: NG-3) |
| G-8 | Field limits, copy, payee on first save, trimming | **Answered:** payee required on every save, 1–80 after trimming; label ≤ 60; instructions ≤ 500 with line breaks kept, plain text; copy added; first save needs dues and payee | A10, C1–C4, C6, C10–C12 and their `s` halves, S3, S3s, S6, S6s |
| G-9 | "2 MB" | **Answered:** 2,097,152 bytes inclusive, in the screen, the Storage rule and the callable | D14, H12, H13 |
| G-10 | Typed confirmation case and spaces | **Answered:** trimmed and case-insensitive | D3, D23 |
| G-11 | Two QR codes in one image | **Answered:** not detected; whole image shown at full width with a hint; read-back names the first code | D18, D22 |
| G-12 | Open homeowner page during a replacement | **Answered:** no live update; next open or reload; the payment records the QR shown | F8 |
| G-13 | Older own upload id by call | **Answered:** allowed with alerts and entry (the undo path); refused if already current or someone else's | D10, H8, H14 (NG-4 recorded as intended) |
| G-14 | Server checks content? | **Answered:** the callable checks the PNG / JPEG signature in the first bytes; **Sol Arch confirmed** in the v1.1 review | H10, H15, H19 (on-screen message and type mismatch: NG-1) |
| G-15 | `config/settings` closed field list | **Answered:** closed key list in the rule; dues and QR never read from there | M7, M11, M12, M13 |
| G-16 | Not-linked accounts and guards read `config/payment` | **Answered:** intended; no personal data | M9, M10 |
| G-17 | Orphan at exactly 7 days | **Answered:** more than 168 hours is deleted; exactly 168 hours is kept until the next run | K3, K5 |
| G-18 | Unsaved changes when leaving | **Answered:** in-app "Leave without saving?" with Stay / Leave; browser warning on close or reload | P5, P8–P11 |
| G-19 | Board member's QR alert target | **Answered:** Activity log filtered to Settings for board; Settings for treasurers | E1, P7, P12 (catalogue row: NG-5) |
| G-20 | Escape vs backdrop on the QR dialog | **Answered:** Escape closes only while nothing is chosen or typed; then only "Cancel" | Q5, Q10, Q11, B12 (large-change dialog; backdrop: NG-6) |

### NG-1 to NG-7 (new in v1.1)

| # | Gap | Sol Arch's view (v1.1 review) | Where it bites |
|---|---|---|---|
| NG-1 | **Contradiction.** Scenario G-14 says a PDF renamed "qr.png" is uploaded **and confirmed**, then shows "Upload a PNG or JPG image under 2 MB." But the read-back rule refuses an image with no QR code found **before** confirm, with "We couldn't find a QR code in this image…", and the browser can't decode a PDF. Which message does the treasurer see, and at which step? **Also (review):** a real image whose declared type and first bytes disagree (a JPEG stored as `image/png`): accepted or refused? | The screen should check the first bytes before decoding, so the file error wins; the G-14 scenario wording needs a BA rewrite. The type-mismatch outcome is a BA question | H10 (message only), H19; H15 is runnable |
| NG-2 | **Untestable state.** The homeowner sub-heading with **no bills and no saved rate** (SET-NONE): REQ-009 r5 says "with no bills, the saved rate", but there is no saved rate. Is the "Monthly dues …" part left out, or something else shown? | None; BA question | S2, A20 |
| NG-3 | **Untestable rule.** `parsePesos()` "remove one leading ₱ and spaces": are spaces **inside** the number removed ("1 800" → 1800) or refused? Is a trailing or bare decimal point accepted ("1800." / ".50")? **v1.2: answered by REQ-007 r6** (shared core): inner spaces and ".5" refused (PP-12a, PP-12b; B28). "1800." is not stated: moved to NG-8 | Refuse inner spaces, "1800." and ".50" | PP-12a, PP-12b, B21, B28 (and TC-08 / TC-10 through the PP table) |
| NG-4 | **Recorded as intended (no hold).** Re-uploading the byte-identical current image gets a new upload id, so it is a full replacement with alerts and an entry; "This is already the payment QR code." appears only on a direct call with the current id. BA to confirm the copy is wanted for that case only | Intended: every confirm alerts; no content comparison | D10, H14 (both runnable) |
| NG-5 | **Contradiction in REQ-011.** Its catalogue rows "QR code replaced" and the self-alert still give the route as **Settings** for every recipient, while REQ-007 r5 (G-19) and REQ-011's own r5 note send **board members to the Activity log**. The row should say "Settings (treasurers); Activity log, type Settings (board)" as the r5 "set up" row does. Cases follow the r5 note | None; BA question. **v1.2:** REQ-011 r7's "Board notices" paragraph (every board notice opens the Activity log, type handed over in memory) settles the behaviour; the catalogue rows at REQ-011 lines 85–86 still read "Settings" for every recipient, so the row wording is housekeeping for the BA | P7, E1 (both runnable in full) |
| NG-6 | **Unstated rule (review Q3).** A backdrop click on the large-change dialog ("You're changing monthly dues from … Is that right?"): close and save nothing like Escape, or stay open? REQ-007 states the backdrop rule only for the QR dialog | None | B12 (backdrop only) |
| NG-7 | **Unstated outcome (review).** A save whose response is lost after the server committed: the retry is refused as stale, so the treasurer may see "Someone else changed these settings…" although the change was her own and it landed. What should she see? (For example, the callable could treat a retry carrying the same change as success.) | None recorded | G12 (screen message only) |
| NG-8 | **(v1.2, new) Two inputs the r6 core doesn't settle.** REQ-007 r6 describes `parsePesoToCentavos()` as "an optional sign, an optional "₱", digits … and up to 2 decimals", and lists "1,80", "1,80,0", ".5" and "1 800" as refused. It doesn't say whether (a) a trailing point, "1800.", is accepted, or (b) a space between "₱" and the digits, "₱ 1,800.00" (TC-10-D8), is refused like an inner space. Both reach the dues field, the payment amount and the opening-balance file. **(c) (review PB-15)** r6 says the core "caps the length at 20 characters before any pattern; trims surrounding spaces" but not which comes first, so a padded 20-character input flips with the order. **Sol Arch answers (answer 16):** "Refuse "1800.": a point needs 1 or 2 digits after it … Accept "₱ 1,800.00": after the optional sign, the core removes one "₱" and the spaces right after it, then applies the existing rules, so inner spaces ("1 800") are still refused. All four callers inherit this. Add PP rows for both." (c) is not answered. Open for the BA; PP-12c and PP-14 stay held until the BA records it | — | PP-12c, PP-14, PP-18, PP-19, B29; TC-10-D8 |

**No new failure pattern** beyond the owner's table was found. (The lost-response case, G12, is a variant of "Double-tap / two devices create duplicates"; the table covers it.)

---

## QE triage

*QE-owned. Triaged 2026-12-07 against TC-07 v1.1 (owner-approved 2026-12-07; `main` at `ea1f683`; REQ-007 r5; SA-001 r3 Final, which doesn't yet carry REQ-007's shape). QA owns everything above this line. QE changed only:*

- *the **Layer** field of the 206 active cases. The three retired cases (B26, M2, M5) keep `TBD — QE` and get no layer;*
- *E8, which gained a `**Lane:** exclusive` line (finding 1);*
- *the Lanes sentence in the Coverage summary, which said every case was `TBD — QE`.*

*Nothing else in a case changed. Each case's status (Planned, Blocked, NG-n part held, provisional) is in the TC-07 section of [COVERAGE-MAP.md](COVERAGE-MAP.md), as for TC-04.*

### Shape

| Layer | Cases | Of the 201 automated | Blocked | NG part held | Provisional | Notes |
|---|---|---|---|---|---|---|
| Unit | 90 | 44.8% | 1 (D5) | 4 | 4 | `shared/domain/`, `web/src/features/settings/`, `web/src/features/dues/`, `web/src/app/`, `functions/src/jobs/` (Dev). 1 `exclusive` (F5) |
| API | 79 | 39.3% | 0 | 2 | 45 | All on the emulator (Auth, Firestore, Functions, Storage). 4 `exclusive` (A3, E8, E14, E15). None needs staging |
| UI | 31 | 15.4% | 1 (P6) | 1 | 0 | 3 in the `mobile` project (Q1, Q2, Q3); D22 runs in both projects; D15 in Chromium, Firefox and WebKit. 3 `exclusive` (A6, E7, M11) |
| Journey | 1 | 0.5% | 0 | 0 | 0 | F6: the treasurer replaces the QR, then the homeowner opens Dues & Payments and the image decodes to the new payload |
| Manual | 5 | — | 1 (X2) | 0 | 0 | E12, F9, S4 on staging; X1, X2 charters |
| **Total** | **206** | | **3** | **7** | **49** | **203** runnable once the app exists (7 with an NG part held); 8 `exclusive` |

**UI is 31 of 206 live cases, 15.0%**, at the TD-004 line, so no excess needs a reason. Unit and API carry 84%, because the feature is two callables, one Storage rule set, one daily job and a set of plain rules: the peso parser, the field validator, the 25% prompt, the next-period and sub-heading wording, the Escape rule, the orphan selector. The shape is not 70/20/10: about 80 cases are rules, Storage and callable refusals that only the emulator can prove (H-block, M-block, the server halves, the concurrency block).

### Status rules applied

- **Planned** unless one of the lines below applies.
- **Blocked (3):**
  - D5 and X2: the QR Ph tag-59 spike. QA's tag is kept (finding 2: D5's parser half could run now on the test payloads);
  - P6: REQ-017's announcement pop-up (S3), which doesn't exist yet.

  One is P1 (D5).
- **NG-n part held (7):** automated now, without the part the NG names.
  - A20 and S2 (NG-2: the sub-heading with no rate and no bills);
  - B21 (NG-3: inner spaces; PP-12 in the shared table waits the same way);
  - B12 (NG-6: backdrop click);
  - G12 (NG-7: the screen message);
  - H10 (NG-1: which message, at which step) and H19 (NG-1: accept or refuse a type mismatch).
- **NG-4 holds nothing** (recorded as intended): D10 and H14 are Planned. **NG-5 holds nothing**: E1 and P7 follow REQ-011 r5's note (board → Activity log, type Settings). If the BA's catalogue fix chooses differently, E1's route-code assertion and P7 change.
- **Provisional (49):** every *Provisional — design* case stays provisional until SA-001 carries REQ-007's shape: `config/payment` written only by the two callables, the `config/payment-qr/{uploadId}` path with `uploaderUid`, and the server's signature check. SA-001 §4.2 still lists `config/payment-qr.png` as written by the admin office. 45 of the 49 are API; 4 are Unit (B5, K1, K2, K5).
- **Needs a seam (2):** E5 and J7 prove all-or-nothing transactions with an injected failure. They're Planned at API on an emulator-only fault hook. If Dev can't give one that is impossible to turn on in production, they become Manual (staging).
- **DEF-001:** Q1 and Q2 are Planned and will fail until the ported app has its viewport meta.
- **Lanes:** the 7 `exclusive` cases stay `exclusive` wherever they landed (A3, E14, E15 at API; A6, E7, M11 at UI; F5 at Unit, where the lane costs nothing). E8 joins them (finding 1).
- **Staging notes moved to the emulator.** The emulator does everything these cases' staging notes asked for: a controllable clock, two sessions, parallel calls, Admin SDK reads and writes, direct Storage uploads, one-treasurer rosters. So these run on the emulator, or at Unit with "now" passed in:
  - A5, T1, T2, K1, K3, K5;
  - D9, G1, G5, G8, G9, G12;
  - H9, H13, H15, K6, M11, F8;
  - E7, E14, E15.

  G12's dropped response is reproduced by retrying with the same `seenUpdatedAt` after the first call commits, with no proxy. Only E12, F9 and S4 need `hoa-portal-staging`, all Manual. No case depends on a composite index.
- **Two time zones (Asia/Manila and UTC):**
  - **Unit:** A2, A5, A13, A14 (next period); F3, R2, T1, T2 (Manila date); K1, K3, K4, K5 (the 168-hour edge). T3 also runs in America/Los_Angeles;
  - **API:** the functions emulator is started once with `TZ=Asia/Manila` and once with `TZ=UTC` for E1, E2, E6 and E13 (the date in the alert text) and for K6 (the job's run time). Their expected date is computed from the stored `qrUpdatedAt` with `formatManilaDate`, never from the real date.

  QA's clock list was A2, A5, A13, A14, E1, F3, K3, K5, K6, T1, T2, T3. QE adds R2, K1, K4, E2, E6 and E13.

### Where the cases went, and why

- **Unit (90).** Rules with no server in the way:
  - **the shared peso parser and money formatting:** B5, and the parser-row screen checks B6, B8, B15, B16, B20–B25 (field text → centavos or the dues message). The PP-1 to PP-12 table itself is one table test in `shared/domain/money.test.js`, owned here;
  - **the field validator shared by screen and callables:** B4 (₱0.01), C5 (empty instructions), C10 (trimming);
  - **screen halves, through the controller with an injected settings port** (the message under the field, and the port never called): B1, B2, B3, C1, C2, C3, C4, C6, S3, S6;
  - **no-change saves:** A12, A18, A19;
  - **the 25% prompt:** B10, B13, B14, B17, B18. B19 is the first-save "Go back" in the controller;
  - **the toast and the next period, with "now" passed in:** A2, A5, A11, A13, A14;
  - **the homeowner sub-heading:** A7, A15, A16, A20 (TC-09-K6 to K8 test the same function: see Overlaps in COVERAGE-MAP);
  - **the Pay card's view model:** F2, F3, F4, F7 (with A9 and A10), S2;
  - **the QR file check and the EMVCo parser:** D8, D16, D12, D13, D14, H10 (signature check before decoding), and D5 (blocked);
  - **read-back states from a decoder result:** D6, D7, D18;
  - **the QR dialog:** copy (D4, D21, E9), the typed confirmation (D3, D23), the Escape rule (Q11), Cancel never confirming (D11), the in-flight guard (G4);
  - **controller behaviour:** the in-flight guard (G3), save failure and offline (G7, with Q8), the dirty check behind the leave prompt (P11);
  - **the card view:** R1 labels, S1 empty state, Q7 loading, D19 "Upload" vs "Replace";
  - **copy:** R2 one date format, R3 "set up" vs "replaced" from one wording module that the functions use too;
  - **Manila dates:** T1, T2, T3;
  - **the orphan selector, with "now" passed in:** K1, K2, K3, K4, K5;
  - **routes:** P2, P4 (role route table), P12 (notification route for a treasurer);
  - **a static scan of `web/src` and the built bundle:** F5 (no "SAMPLE QR" anywhere, in any state) and D20 (no "Use sample QR", `clearQr` or delete-QR action).
- **API (79).** What the callables, rules and job decide:
  - **the treasurer's allowed calls:** A1 (`saveDuesSettings`) and D1, D2 (`replacePaymentQr`), which own retired M2's ground;
  - **the server halves and direct-call refusals:** B2s, B7, B9, C1s, C2s, C3s, C4s, C6s, C7, C10s, S3s, S5, S6s, A17; C9 (accents round-trip);
  - **bills keep their amount:** A4. **The billing preview uses the new rate:** A3 (`exclusive`);
  - **stale and concurrent writes:** G1, G6, G8, G10, G11, G12, and G9 with G5;
  - **QR replacement rules:** D9, D10, H6–H9, H13–H15, H19;
  - **Storage rules:** H1–H5, H11, H12, H16–H18;
  - **Firestore rules and the closed key lists:** M1, M7–M10, M12, M13;
  - **callable roles:** M3, M4, M6, M14;
  - **alerts:** E1–E4, E6, E10, E11, E13, plus E8, E14, E15 (`exclusive`, roster);
  - **all-or-nothing:** E5, J7;
  - **audit entries:** J1–J6, the stored entry only. The log sentence is TC-06's;
  - **the job's real deletes stay inside the folder:** K6, with one in-folder orphan as the control.
- **UI (31).** What only a browser shows or does:
  - **the round trip to the homeowner's screen:** A8 (save through the card, then the Pay card shows it);
  - **the not-set-up state hiding the payment form:** F1, wiring between REQ-007 and REQ-010;
  - **no live update on an open page:** F8;
  - **the billing card refreshing after a save:** A6 (`exclusive`). **Neither screen reads `config/settings`:** M11 (`exclusive`);
  - **escaping:** C8 and D17 (script must not run); **line breaks:** C12;
  - **dialog behaviour:** B11 (Yes / Go back wiring), B12 (Escape and focus), Q5 (Escape and backdrop with an image), Q10 (Escape on an empty dialog, focus back);
  - **the whole image at full width:** D22. **The decoders in three browsers:** D15;
  - **the no-officer line from the real roster:** E7 (`exclusive`);
  - **typing kept after a refusal:** G2, the one check that a re-render doesn't wipe the fields (B3, G7 and Q8 prove the state at Unit);
  - **navigation:** P1, P3 (the admin office's read-only card), P5, P8, P9 (leave prompt), P10 (browser `beforeunload`), P7 (board alert → Activity log);
  - **accessibility:** C11 (counter described-by, no announcement per key), Q4 (errors linked and announced on blur), Q6 (focus), Q9 (labels and contrast);
  - **375 px:** Q1, Q2, Q3 (`mobile`).

  **A8 stays UI and A9 and A10 go to Unit,** because one round trip proves the wiring. The label and instructions mapping is the Pay card view model, in F7's test. **G2 stays UI** for the browser half; its data half (S-TREAS-2's values stay, no entry) is G1 at API.
- **Journey (1):** F6. This is the money-critical flow: what homeowners scan to pay.
- **Manual (5):**
  - E12: the owner alert is a Cloud Monitoring policy, which the emulator lacks;
  - F9: what a staging image shows is a visual check;
  - S4: a go-live checklist line, read-only;
  - X1, X2: charters.

### Legend

| Layer | Meaning here | Owner |
|---|---|---|
| **Unit** | Vitest on a plain module (no DOM, no Firebase, no network, no clock read): the peso parser, the shared validator, the 25% prompt, the period and wording functions, the Pay card view model, the QR file and EMVCo checks, the dialog rules, the controllers behind an injected port, the orphan selector, a static scan of the source | Dev writes, QE reviews |
| **API** | The Auth, Firestore, Functions and Storage emulators, called directly: the two callables, `@firebase/rules-unit-testing` for Firestore and Storage rules, Admin SDK reads and seeding, the job's handler with "now" passed in. No browser | QE |
| **UI** | Playwright against the emulator-backed app: what only a browser shows, plus the wiring from a click to a callable. *(mobile)* rows run in the `mobile` project | QE |
| **Journey** | One end-to-end happy path crossing layers on purpose (F6) | QE |
| **Manual (staging)** | Run by hand on `hoa-portal-staging`, read-only where it touches the environment | QE |
| **Manual** | An exploratory charter | QE |

| Status or tag (in COVERAGE-MAP) | Meaning |
|---|---|
| **Planned** | Will be automated as written once the app exists |
| **Blocked: {item}** | Waits on the named open item; not automated until it closes |
| **NG-n part held** | Automated now without the part the NG names; that part is added when the BA answers |
| *provisional* | Rests on Sol Arch's REQ-007 shape, which SA-001 doesn't carry yet. Automated as written and re-checked when SA-001 is updated |
| `exclusive` | Asserts an app-wide figure in `config/payment` or the officer roster. Runs in its own lane, never beside a spec that writes it |
| **Runs in X's test** | A same-layer duplicate: one test reports both ids |

**No email or SMS** leaves the building in this feature: alerts are `notifications` documents, asserted as written. **No real QR code** is used: every image is a generated test payload.

### Unit scenarios for Dev

Dev writes these with the feature; QE reviews them against this list. Paths are anticipated from SA-001 §9 (`shared/domain/`, `web/src/features/settings/`, `web/src/features/dues/`, `functions/src/jobs/`). Every module gets a **mutation check: at least 85% of deliberate breaks caught** (owner's standard; TD-005). The likely breaks are named.

| Module (anticipated) | Cases | Seam it needs | Mutation check: breaks to catch | Zones |
|---|---|---|---|---|
| `shared/domain/money.js` | PP-1 to PP-12 (one table test, owned by TC-07, referenced by TC-08 and TC-10), B5 | `parsePesos(text, { allowNegative })` → centavos or a refusal code; `formatPesos(centavos)`. Integer centavos only, no float maths | Group-of-three comma rule, the one-₱ rule, the 2-decimal limit, the minus-sign option, exponent refusal, `1850.50` → 185050 drift | — |
| `shared/domain/duesSettings.js` | B4, C5, C10 (and, through the controller, every screen half) | `validateDuesChanges(changes, stored)` → codes: dues 1–10,000,000 centavos, payee 1–80 after trimming, label ≤ 60, instructions ≤ 500, lengths before pattern, both fields on the first save, the closed key list; `diffDuesChanges(form, stored)` (trimmed; a revert is no change). **The same function inside `saveDuesSettings`** | 0 vs 1 centavo, 10,000,000 vs 10,000,001, 80/81, 60/61, 500/501, trim before count, the first-save rule | — |
| `web/src/features/settings/dues-form.js` | B6, B8, B15, B16, B20–B25 | Field text → `parsePesos` → validator → the copy-of-record message | Each code → its message; the cap message vs the dues message | — |
| `web/src/features/settings/large-change.js` | B10, B13, B14, B17, B18 | `largeChangePrompt(oldCentavos or null, newCentavos)` → null or { text, yesLabel }. Screen-only (G-6) | `>` vs `≥` 25%, both ways; the first save always asks; no "from" part when there's no old rate | — |
| `shared/domain/billingPeriod.js` + `web/src/features/settings/dues-messages.js` | A2, A5, A11, A13, A14 | `nextBillingPeriod({ lastBilledPeriod, firstPeriod, now })`; `saveToast({ changedFields, newCentavos, nextPeriod })`. **"now" passed in** (TD-005). TC-08's first-period cases should call the same function | Month roll-over (Dec → Jan), the 1st of the month, `firstPeriod` vs no run, plain "Saved." when the rate didn't change | Asia/Manila, UTC |
| `web/src/features/dues/subheading.js` | A7, A15, A16, A20 (shared with TC-09-K6 to K8) | `duesSubheading({ lot, latestBillCentavos, savedCentavos, nextPeriod })` | Equal vs different rates; no bills; the "from" part | — |
| `web/src/features/dues/pay-card.js` | F2, F3, F4, F7 (+ A9, A10), S2 | `payCardView(configPayment)` → payee, label (left out when empty), instructions (left out when empty), alt text, "QR code updated {date}", not-set-up flag, show-payment-form flag; never `qrUpdatedBy` | A missing document vs one without a QR; an empty label line; alt text from the payee | Asia/Manila, UTC (F3) |
| `shared/domain/dates.js` | T1, T2, T3, R2 | `formatManilaDate(instant)` → "Dec 2, 2026", explicit Asia/Manila | 15:30Z vs 16:30Z; the runner's zone leaking in | Asia/Manila, UTC; T3 also America/Los_Angeles |
| `shared/domain/emvQr.js` | D8, D16, D5 (blocked) | `parseEmv(payload)` → { crcOk, merchantName } (tag 59, CRC tag 63) | A CRC that's ignored; the name cut or padded; a tag length off by one | — |
| `shared/domain/imageSignature.js` + `web/src/features/settings/qr-file.js` | D12, D13, D14, H10 | `sniffImageType(firstBytes)` (PNG 8-byte header, JPEG `FF D8 FF`); `validateQrFile({ size, type, firstBytes })`, 2,097,152 bytes inclusive. **The same `sniffImageType` inside `replacePaymentQr`** (H15) | 2,097,152 vs 2,097,153; the declared type trusted over the bytes; SVG, HEIC, WebP or GIF let through | — |
| `web/src/features/settings/qr-readback.js` | D6, D7, D18 | `readBackState(decodeResults)` → read-back line, warning or refusal, `canConfirm`. The decoder adapter (jsQR / `BarcodeDetector`) stays outside | No code vs a code without a name; the first of two codes | — |
| `web/src/features/settings/qr-dialog.js` | D3, D4, D11, D21, D23, E9, G4, Q11 | `qrDialogCopy({ hasCurrent, otherOfficerCount })`; `isConfirmTyped(text)` (trimmed, case-insensitive); `canDismiss({ hasImage, typed })`; the confirm handler behind an injected port with an in-flight guard; Cancel never calls the port | Inner spaces accepted; a case-sensitive compare; Escape allowed with one letter typed; a second confirm while one is in flight | — |
| `web/src/features/settings/dues-controller.js` | B1, B2, B3, B19, C1, C2, C3, C4, C6, S3, S6, A12, A18, A19, G3, G7 (+ Q8), P11 | Submit handler with an **injected settings port**: no call on any validation code or no change; Go back keeps the form; one call in flight ("Saving…"); a failed call shows the save error, keeps the form and re-enables Save; `isDirty(form, saved)` | A call sent despite an error; the form reset on error; the guard released too early; dirty after a successful save | — |
| `web/src/features/settings/dues-card.js` | R1, S1, Q7, D19 | Card view from state: labels and hint of record, an empty dues field (not "0.00") with no rate, the "No QR code yet…" line, "Upload" vs "Replace", a skeleton while loading (no saveable fields) | "0.00" shown for no rate; Save offered while loading | — |
| `shared/domain/qrWording.js` | R3 | One "set up" / "replaced" vocabulary for the dialog, both alerts and the log line, used by web and functions | Mixed words for one event; `before: null` not read as "set up" | — |
| `functions/src/jobs/qr-orphans.js` | K1, K2, K3, K4 (in K3's test), K5 | `selectOrphans({ objects, currentUploadId, auditedUploadIds, now })` → ids to delete, only under `config/payment-qr/`. **"now" passed in** | 168 h kept vs 168 h + 1 min deleted; the current or an audited image deleted; a prefix without the slash | Asia/Manila, UTC |
| `web/src/app/routes.js` | P2, P4, P12 | The role route table (shared with TC-02); `notificationRoute(code, role)` (shared with TC-11) | Board or guard let into Settings; `settings` resolving to the wrong card | — |
| `web/src/no-sample-qr.test.js` (static scan) | F5, D20 | Reads `web/src` and the built bundle | A "SAMPLE QR" string, `clearQr`, "Use sample QR" or a delete-QR action put back | — |

### Locator contract (asked of Dev)

TC-01's and TC-04's hooks still apply (`data-testid="toast"`; `data-action="cancel"` on every dialog).

| Screen | Element | Hook |
|---|---|---|
| Settings → Dues and payment | Card, read-only note, skeleton | `data-testid="settings-dues-card"`, `dues-readonly-note`, `dues-skeleton` |
| | Fields | `data-testid="dues-monthly"`, `dues-payee`, `dues-account-label`, `dues-instructions`, `dues-instructions-counter` |
| | Field errors; form error (stale, save failed, no change) | `data-testid="error-dues-monthly"`, `error-dues-payee`, `error-dues-account-label`, `error-dues-instructions`; `dues-form-error` |
| | Save | `data-action="save-dues-settings"` |
| Large-change dialog | Dialog, Yes / Go back | `data-testid="large-change-dialog"`; `data-action="confirm-large-change"` (Go back is `data-action="cancel"`) |
| Settings → Payment QR code | Card, current image, empty line, open the dialog | `data-testid="settings-qr-card"`, `qr-current-image`, `qr-empty-note`; `data-action="open-qr-dialog"` (label "Upload QR code" / "Replace QR code") |
| QR dialog | Dialog, file input, whole image, hint | `data-testid="qr-dialog"`, `qr-file-input`, `qr-preview-image`, `qr-whole-image-hint` |
| | Read-back, warning, file error, no-officer line | `data-testid="qr-readback"`, `qr-readback-warning`, `error-qr-file`, `qr-no-officer-line` |
| | Typed confirmation, confirm | `data-testid="qr-confirm-text"`; `data-action="confirm-qr"` |
| Leave prompt | Prompt, Stay, Leave | `data-testid="leave-prompt"`; `data-action="stay"`, `data-action="leave"` |
| Homeowner Dues & Payments | Pay card and its parts | `data-testid="pay-card"`, `pay-qr-image`, `pay-scan-label`, `pay-qr-updated`, `pay-payee`, `pay-account-label`, `pay-instructions`, `pay-not-set-up` |
| | Payment form (REQ-010), sub-heading (REQ-009) | `data-testid="payment-form"`, `dues-subheading` |
| Collections (REQ-008) | Billing card rate line | `data-testid="billing-rate"` (TC-08 to confirm) |
| Bell (REQ-011), Activity log (REQ-006) | Notification item, type filter | `data-testid="notification-item"` with `data-route`; `data-testid="activity-filter-type"` (TC-11 and TC-06 to confirm) |

### Spec files

**New (planned, none written yet).** API specs are in `tests/specs/api/`, UI specs in `tests/specs/ui/`.

| File | Layer | Cases |
|---|---|---|
| `api/dues-settings-save.spec.js` | API | A1, A4, A17, B2s, B7, B9, C1s, C2s, C3s, C4s, C6s, C7, C9, C10s, G11, S3s, S5, S6s |
| `api/dues-settings-stale.spec.js` | API | G1, G6, G8, G10, G12 |
| `api/payment-qr-replace.spec.js` | API | D1, D2, D9, D10, H6, H7, H8, H9, H13, H14, H15, H19 |
| `api/payment-qr-race.spec.js` | API | G9 (+ G5) |
| `api/storage-rules-payment-qr.spec.js` | API | H1, H2, H3, H4, H5, H11, H12, H16, H17, H18 |
| `api/rules-config-payment.spec.js` | API | M1, M7, M8, M9, M10, M12, M13 |
| `api/settings-callable-roles.spec.js` | API | M3, M4, M6, M14 |
| `api/qr-alerts.spec.js` | API | E1, E2, E3, E4, E6, E10, E11, E13 |
| `api/qr-alerts-roster.exclusive.spec.js` | API | E8, E14, E15 (`exclusive`: the officer roster) |
| `api/settings-atomicity.spec.js` | API | E5, J7 (emulator-only fault hook) |
| `api/settings-audit.spec.js` | API | J1, J2, J3, J4, J5, J6 |
| `api/billing-reads-rate.exclusive.spec.js` | API | A3 (`exclusive`: `config/payment`) |
| `api/qr-orphan-job.spec.js` | API | K6 |
| `ui/dues-settings-card.spec.js` | UI | P1, P3, B11, B12, C11, G2, Q4, Q6, Q9 |
| `ui/dues-leave-prompt.spec.js` | UI | P5, P8, P9, P10 |
| `ui/payment-qr-dialog.spec.js` | UI | D15 (Chromium, Firefox, WebKit), D17, D22 (desktop and `mobile`), Q5, Q10, P6 (blocked) |
| `ui/pay-card.spec.js` | UI | A8, C8, C12, F1, F8 |
| `ui/rate-reads.exclusive.spec.js` | UI | A6, M11 (`exclusive`: `config/payment` and `config/settings`) |
| `ui/qr-roster.exclusive.spec.js` | UI | E7 (`exclusive`: the officer roster) |
| `ui/qr-alert-navigation.spec.js` | UI | P7 |
| `ui/dues-phone.spec.js` | UI (`mobile`) | Q1, Q2, Q3 |
| `ui/payment-qr.journey.spec.js` | Journey | F6 |

**Smoke additions** (the plan's smoke items 1–3, rows in COVERAGE-MAP, read-only; "Save settings" and "Use this QR code" are never pressed):

- `SMK-treasurer-dues-settings`: both cards, fields and buttons;
- `SMK-admin-dues-settings-readonly`: read-only, with the note;
- `SMK-owner-pay-card`: the QR with "SCAN TO PAY", or the not-set-up line; never "SAMPLE QR".

**Changed (when the real app exists):**

- `smoke.spec.js`: the three SMK rows.
- `navigation.spec.js`: NAV-06 gains the QR dialog exception (Q5, Q10) and re-runs for empty modals.
- Support:
  - fixtures from this plan's tables (S-TREAS, S-TREAS-2, S-TREAS-HO, S-ADMIN, S-BOARD-1/2, S-GUARD, S-EXTREAS, U-JUAN, U-MARIA), and SET-NONE, SET-RATE, SET-FULL, BILLED-NOV, NO-RUN, FIRST-DEC as seed functions;
  - generated test images (QR-HOA, QR-HOA-2, QR-P2P, QR-NOQR, QR-DAMAGED, QR-LONGNAME, QR-MARKUP, QR-TWO, the FILE-* set, FILE-SIGSPOOF), built by a script, never from a real account's code;
  - Admin SDK helpers that place Storage objects past the rules (H9, H13, H15, H19) and seed `config/settings` (M11);
  - Firefox and WebKit Playwright projects (D15);
  - `.env.example` with names only.

### Automation order (highest consequence first)

1. **Harness:** environment guard, emulator seed, Admin SDK helpers, the image generator, fixtures and signed-in accounts.
2. **Who can change what homeowners pay into:**
   - Storage rules H1–H5, H12, H16–H18;
   - Firestore rules M1, M7, M8, M13;
   - callable roles M3, M4, M6, M14;
   - the closed key list S5.
3. **The QR becomes current only by the rules:** D1, D2, H6–H9, H13–H15, H19, H8, H14, D9, D10.
4. **Exactly once:** G8, G9 (+ G5), G10, G11, G1, G6, G12; then E5 and J7 once the fault hook exists.
5. **The rate and what it applies to:** A1, A4, A17, the server halves (B2s, B7, B9, C1s–C10s, C7, S3s, S6s), C9, A3.
6. **Unit domain (Dev, with the feature):** the money parser and PP table, the validator, the controller, the 25% prompt, next period and toast, sub-heading, Pay card, dates, EMVCo and file checks, dialog, wording, orphan selector, routes, the static scan.
7. **Alerts and audit:** E1–E4, E6, E10, E11, E13, E8, E14, E15, J1–J6.
8. **Journey and homeowner screens:** F6, F1, A8, F8, C8, C12, D17, then smoke.
9. **Treasurer screens and navigation:** P1, P3, B11, B12, G2, A6, M11, E7, P5, P7–P10, Q4–Q6, Q9, Q10, C11, D15, D22, Q1–Q3.
10. **Clean-up job:** K6.
11. **Manual:** E12, F9, S4 on staging; X1 after the API block; X2 and D5 after the spike; P6 after REQ-017.

### Implementation status

2026-12-07: **nothing automated.** Development is on hold (owner, since 2026-11-28) and the real app doesn't exist; `main` holds only the mock-ups. No test, rule, function or app code was written for this triage. Every row is **Planned**, **Blocked** on the item it names, or has an NG part held.

### Findings for QA

These are QE's reading of v1.1, for QA to accept or reject. Apart from finding 1, QE didn't change any case.

1. **E8 had no lane.** It asserts "no officer alerts" with no other officer, which needs the same app-wide roster as E7, E14 and E15. QE added `**Lane:** exclusive — asserts the app-wide officer roster…` to E8, so there are 8 `exclusive` cases, not 7.
2. **D5 is blocked as a whole, but only its relevance waits on the spike.** Your own "Cases that hinge" table says the test payloads exercise the parser either way. Consider "spike part held" for D5: its parser half (QR-HOA → "ZZ GREENFIELD HOA") could run now. QE kept your tag.
3. **The PP table is missing rows that TC-08 and TC-10 rely on.** It should have exactly one owner (TC-07), so please add:
   - **PP-13** `1800,50` (a comma used as a decimal point), from TC-10-D14;
   - **PP-14** `₱ 1,800.00` (a space after the ₱), from TC-10-D8;
   - **PP-11b** `-1800` with the opening-balance option → −180000 (TC-08's allowed minus sign).

   TC-08-J19 then keeps only its screen line, and TC-10-D8, D10, D12, D13 and D14 keep only their form message.
4. **Same-layer duplicates, each run as one test that reports every id:**
   - A9 and A10 run in F7's test (the Pay card view model);
   - G5 runs in G9's test (two treasurers at once are two calls with the same `seenUpdatedAt`);
   - K4 runs in K3's test (a just-made upload is younger than 168 hours);
   - Q8 runs in G7's test (offline is a failed call).
5. **Screen halves are Unit and server halves are API.** The boundary arithmetic (80/81, 500/501, 0, the cap) is proven once at Unit, in the shared validator through the controller. The `…s` cases prove the callable runs that rule and writes nothing. QE didn't put the screen halves at UI; Q4 is the one browser check that an error shows under its field.
6. **A11's "both stored" is J7's.** At Unit, A11 asserts only the toast choice. **S1's billing-card line is TC-08-A5's.**
7. **Activity log sentences in J2, J3, J5 and J6 are TC-06's** (A13–A16, A29, A30). TC-07's API cases assert the stored entry only. C8's activity-log half (markup shown as text) belongs to TC-06 too; QE kept it in C8 until TC-06 has a display case for it.
8. **P10 is automated in Chromium** (Playwright sees `beforeunload`). Firefox and WebKit stay a by-hand spot-check in batch regression, as your staging note asked.
9. **G12 needs no proxy.** A lost response is a retry with the same `seenUpdatedAt` after the first call commits, and the server outcome is the same. Only the screen message waits on NG-7.

### For Sol Arch (and Dev)

- **49 cases wait on SA-001** carrying REQ-007's shape, and stay *provisional* until it does:
  - `config/payment` written only by `saveDuesSettings` and `replacePaymentQr`;
  - `config/payment-qr/{uploadId}` with `uploaderUid` and create-only rules;
  - the server's signature check;
  - the `config/settings` closed key list.

  §4.2 still names `config/payment-qr.png`, written by the admin office.
- **`shared/domain/` has to carry four shared rules**, or about 30 Unit cases move up:
  - `parsePesos` (also used by TC-08 and TC-10);
  - the dues validator, inside `saveDuesSettings` too;
  - `sniffImageType`, inside `replacePaymentQr` too (H10 at Unit, H15 at API);
  - `qrWording`, for the dialog, the functions' alerts and the log line.

  If the validator lives only in the callable, the screen halves become UI. If it lives only in the screen, the server halves have no shared rule to run.
- **"now" passed in (TD-005):**
  - `nextBillingPeriod` (A2, A5, A13, A14; TC-08's first period too);
  - `selectOrphans` in the daily job (K1–K5).

  An injectable `now()` in functions is still open from TC-04. QE avoids needing it here by deriving the expected alert date from the stored `qrUpdatedAt`.
- **An emulator-only fault hook** for E5 and J7: a way to fail the notification write or the second audit write inside the transaction. It must be impossible to enable outside the emulator. Without it, those two atomicity cases become Manual (staging).
- **Name the officer-roster source** behind the dialog's "No other officer will be alerted" line (a callable, or a rules-gated query on `staff`). Then E15 can prove at API that removed officers don't count, and E7 stays the only UI check.
- **Keep the QR decoder behind an adapter** (jsQR / `BarcodeDetector` → decode results), so D6, D7 and D18 test `readBackState` at Unit and only D15 needs three browsers.
- **The billing preview:** A3 and M11 assume REQ-008's preview, or `startBillingRun`'s expected-rate check (TC-08-B10), reads `config/payment` on the server. If the preview is computed only in the browser, A3 becomes a Unit case on TC-08's preview function plus TC-08-B1's screen check.
- **Still open from earlier triages:** the test-folder layout (`tests/rules/` and `tests/e2e/` in SA-001 vs `tests/specs/…` in the triages).

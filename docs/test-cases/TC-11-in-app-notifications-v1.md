# TC-11: In-app notifications (v1.2)

| | |
|---|---|
| Enhancement / fix | Enhancement: new feature (bell in the top bar for every role with a live unread count, panel of the newest 30, mark one read by opening it, "Mark all read"; per-person notifications written only by functions through `notify()`; clean-up on removal and after 12 months) |
| Source | [REQ-011 In-app notifications](../requirements/REQ-011-in-app-notifications.md), **Approved** 2026-11-28 (r4), now **r6** (r5: answers to G-1 to G-7 and the S3 BA's requests; r6: catalogue row for the staff alert of a new announcement, REQ-016 decision 7). **Option A** (bell with a panel; the panel fills the screen on phones). Decisions: each linked person separately (2); deleted on removal, within a minute (3); kept 12 months, newest 30 shown (4); no announcements in the bell for residents (5). Gap log: [GAP-ANSWERS-TC-05-11](GAP-ANSWERS-TC-05-11.md) §TC-11. **v1.2 plans against r7** (approved 2026-12-13): R1-BLOCKED-CASES-PROPOSALS Q5 (C9), Q6 (board void alert unconditional; type handed to the Activity log in memory), Q11 (board notice of every role change, `roleset_{auditEntryId}_{uid}`), Q23 (DEF-001 cases Planned); REQ-046 r3.1 follow-up (signed amount, opening-balance wording, two board correction rows, none for a late bill's correction); Sol Arch MF-4, MF-5 (route `activityLog`, type allow-list). See "Re-alignment (2026-12-13)" |
| Depends on / precedent | [REQ-002](../requirements/REQ-002-roles-and-permissions.md) (roles; a removed role at once; the "Treasurer / My household" switch; board menu Activity log), [REQ-004](../requirements/REQ-004-invite-and-link.md) (`members`, `members.linkedAt`, `removeMember`), [REQ-006](../requirements/REQ-006-activity-log.md) (Activity log type filters, the board's route), and each writer in the catalogue: [REQ-007](../requirements/REQ-007-dues-and-payment-settings.md) (QR replaced or set up, self-alerts), [REQ-008](../requirements/REQ-008-monthly-billing-run.md) (statement ready, billing not run, billing stopped, resumed run), [REQ-010](../requirements/REQ-010-submit-qr-payment.md) (payment submitted, `submittedAt`), [REQ-012](../requirements/REQ-012-approve-or-reject-a-payment.md) r7 (approved, rejected, "made before you joined"), [REQ-013](../requirements/REQ-013-official-receipt-pdf.md) (receipt ready, `rcpt_{orNo}_{uid}`), [REQ-014](../requirements/REQ-014-void-an-approved-payment.md) (payment voided for members, later members and board, `payvoid_{paymentId}_{uid}`; decision 8 approved), [REQ-016](../requirements/REQ-016-post-an-announcement.md) (staff alert of a post, decision 7, `annpost_{announcementId}_{uid}`), [REQ-046](../requirements/REQ-046-adjust-or-cancel-a-bill.md) (**approved**, r3.1: bill corrected; TC-46 owns its notices). Precedent: [REQ-016/017](../requirements/REQ-016-post-an-announcement.md) (the announcement itself stays out of every bell) |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (**Open**: no viewport meta; the full-screen phone panel depends on it, see TC-11-J5, J6, J9). No other defect exists in this area |
| App version | **Anticipated.** No application code exists. Approved UX: screens 11A–11D of [req-005-011-mockup.html](../mockups/req-005-011-mockup.html). The mock-up's `notify()` (`index.html` line 409) sends to `'admin'` or `'guard'` as a group and stores in the browser; not ported (L-002) |
| Source files / functions touched (anticipated) | `functions/src/notify/` (shared `notify()`: deterministic ids `{eventCode}_{sourceId}_{uid}`, route allow-list, current members and role holders, the "linked at submission" choice of text); the `onDocumentDeleted('members/{id}')` clean-up trigger; the daily job (12-month retention, Manila date); the REQ-016 audit trigger on `announcement.posted`; Firestore rules and indexes for `notifications`; the bell and panel component in the top bar (two bounded listeners: limit 10 and limit 31); the event-code → text renderer with its unknown-code fallback and error report; the view switch on pressing an item |
| Architecture | SA-001 **Final** (r3) §3, §4.1 (`notifs` → `notifications`), §4.4 item 8, ADR-002. REQ-011's Sol Arch review adds the bounded listener, deterministic ids, route codes and the removal trigger, which SA-001 has not absorbed: cases naming them are tagged **Provisional — SA-001 follow-up** |
| Environment | **Firebase Emulator Suite (Auth, Firestore, Functions) or `hoa-portal-staging` only. Never production.** Both brands |
| Author / date | QA, 2026-11-28 (v1); QA, 2026-11-29 (v1.1) |
| Status | **v1.2 approved by the owner, 2026-12-13 ("Approve, send gaps"), R1 re-alignment.** Ready for QE triage of the new and rewritten cases (Layer `TBD — QE`); the new BA gaps are sent to the BA and are not decided by this approval, QA 2026-12-13. Earlier: **v1.1 approved** by the owner, 2026-12-07 ("Approve all seven", in the S2 plans session). Ready for QE triage. New BA gaps NG-n are not decided by this approval. Drafted as v1.1 (2026-11-29). Aligns to REQ-011 r6: every gap G-1 to G-7 is answered (see Requirement gaps) and its cases now carry the answered rule; new cases cover the r5 catalogue rows ("made before you joined" approvals and voids, member and board voids, billing stopped, QR set up), who gets "Receipt ready" and rejections, the r5 scenarios (`@r5-new`) and the r6 staff alert of a new announcement. 42 cases added, 18 changed, none retired; new gaps NG-1, NG-3 and NG-4 for the BA (NG-2 folded into NG-1). QA peer review fixes applied ("Pass with fixes", on 11f5c1c). History: v1 approved by the owner 2026-11-28 ("Approve, send gaps"); not yet QE-triaged, so every case is `TBD — QE`. |

**Tags used on cases**

- **Provisional — SA-001 follow-up**: asserts an id format, field, listener shape, trigger or rule from REQ-011's Data changes that SA-001 Final does not yet describe.
- **Writer REQ-NNN**: the case needs that REQ's event to fire; until it is built, QE seeds the notification through `notify()` in the emulator.
- ~~**Blocked — REQ-046 draft**: the bill-corrected event is from a REQ not yet approved.~~ **v1.2:** REQ-046 is approved (2026-12-07; r3.1 2026-12-13); the tag is retired and C9 runs.
- **Planned · fails until DEF-001 is fixed** (v1.2, Q23): a phone-layout case that runs as written and is expected to fail until the app shell has the viewport meta tag (a build condition of the S1 shell). Not blocked on a decision.
- **(v1.1: G-n)**: the case was rewritten to the rule REQ-011 r5 gave for gap G-n; it no longer waits for the BA. (v1's *Gap G-n* hold is retired: every G-n is answered.)
- **(v1.1)** / **(v1.1: r5)** / **(v1.1: r6)**: case or row added or changed in v1.1, and the REQ revision it comes from.
- **NG-n** (v1.1): one named part of the expected result depends on a new gap for the BA (listed at the end); the rest of the case is runnable.
- **Staging note**: special set-up (controllable clock, two sessions, Admin SDK seeding, trigger retry injection, error-monitoring stub).

---

## Roles and what crosses between them

| Role | In this feature |
|---|---|
| **Homeowner** (linked member, linked when the payment was submitted, or its submitter) | Receives household events (statement ready, payment approved / rejected with the reference ending, receipt ready, payment voided with OR no. and reason, bill corrected); reads and marks only their own |
| **Second member of the same lot** | Gets their own copy of each household event; reading one never marks the other's (decision 2) |
| **(v1.1: r5) Member linked after a payment was submitted** | Gets "A payment of {amount} made before you joined was approved / voided. Your balance is updated." only: **no** reference ending, OR no. or reason, **no** "Receipt ready", **no** rejection notice |
| **Removed previous owner** | Loses that lot's notifications within a minute of removal; gets nothing new about it |
| **Treasurer** | Receives "payment submitted", "billing not run", **(v1.1)** "billing stopped", "QR replaced" / **(v1.1)** "QR set up" (other treasurers) and the self-alerts, **(v1.1: r6)** "announcement posted" by someone else |
| **Board** | Receives "QR replaced" / **(v1.1)** "QR set up" and **(v1.1: r5)** "payment voided (board)", all opening the **Activity log** (the board can't open Settings or payment screens) |
| **Admin office** | Has a bell; **(v1.1: r6)** receives "announcement posted" when another staff member posts. No payment events |
| **Poster of an announcement** (admin office or treasurer) | Gets no alert for their own post |
| **Guard** | Has a bell; no events in R1 |
| **No household, no role** | Sees an empty bell |
| **Staff whose role was removed** | Keeps old notifications; gets no new ones; can't open staff pages |
| **(v1.1: r5, G-6) Treasurer who is also a homeowner** | One bell across both views; pressing an item switches to the view it belongs to |

### Test fixtures (invented; QE maps them to `.env`)

Same fixture set as TC-09 to TC-12 ([TC-09 fixtures](TC-09-statement-of-account-v1.md#test-fixtures-invented-qe-maps-them-to-env)). Used here: HH-B (Blk 4 Lot 12, U-JUAN and U-JUAN-2), HH-P (Blk 5 Lot 1, U-CARLO, U-CARLO-2), HH-A (Blk 2 Lot 7, U-ANA removed in the clean-up cases, U-BEN), HH-M (U-MARIA), U-STRANGER (no household, no role); S-TREAS (ZZ Liza Santos), S-TREAS-2 (ZZ Mark Tan), S-TREAS-HO (ZZ Carmela Cruz, member of HH-F), S-TREAS-REMOVED, S-ADMIN, S-BOARD, S-BOARD-2, S-GUARD. **U-BULK**: a homeowner seeded with 45 notifications (createdAt spread over 40 days) and 14 unread. **U-OLD**: a homeowner with notifications 11, 12 and 13 months old. "Today" is built from local Manila today; the dates below show the arithmetic (controllable clock).

**Added in v1.1:**

- **PAY-P1**: HH-P payment of ₱1,800.00, reference ending 9554, submitted by U-CARLO on Dec 2, 2026 10:00 AM Manila. Approved as OR-00093 (or rejected with "ZZ Amount does not match the screenshot"; or, once approved, voided by S-TREAS with "ZZ Duplicate of OR-00090"), depending on the case.
- **U-CARLO-3** ("ZZ Late Joiner P"): linked to HH-P on Dec 3, 2026, **after** PAY-P1 was submitted. U-CARLO-2 was linked before Dec 2.
- **S-ADMIN** is named "ZZ Admin One"; **S-ADMIN-2** ("ZZ Admin Two"): a second admin office account.
- **S-ADMIN-TREAS** ("ZZ Dual Role"): holds both the admin office and treasurer roles.
- **ANN-1**: an announcement titled "ZZ Christmas party sign-ups are open", posted by S-ADMIN. **ANN-100**: a title of exactly 100 characters. **ANN-HTML**: title `ZZ <b>bold</b> <img src=x onerror=alert(1)>`.

### Round-trip register

Functions write notifications; the recipient reads and marks them. One row per field or value. **(v1.1)** marks a row added or changed for r5/r6.

| # | Field / value | Written where, by whom | Read back where, by whom | Cases |
|---|---|---|---|---|
| 1 | `recipientUid` | `notify()`, looked up from current members / role holders at write time | The recipient's bell (listener filters on it); rules allow only them | D1, F1 |
| 2 | `householdId` (or null for staff notices) | `notify()` | The removal trigger (which to delete); **(v1.1: G-6)** the bell, to pick the view an item switches to. **Deliberately not shown** on screen | G1, G4, E8, E9 |
| 3 | Event code + text parameters (amount, period, lot, OR no., reference ending, x of n, name, date, reason, **(v1.1: r6)** announcement title) | `notify()` called by each writer REQ | Recipient: the item text, built on screen from the catalogue | C-block |
| 4 | `link` route code (from the allow-list) **(v1.1)**: per recipient role (`settings` for treasurers, `activityLog` with type Settings or Payments for board; **(v1.2, r7)** also Billing for the board's correction notices and Roles for its role-change notices; the type comes from the allow-list `payments`, `billing`, `roles`, `settings`) | `notify()` | Recipient: pressing the item opens that page; an unknown code opens nothing; **(v1.2)** the Activity log receives the type in memory (TC-06-P8, P11) | E-block, E11, E17; TC-46-H14 |
| 5 | `createdAt` (server) | `notify()` | Recipient: item time "{Mon D, YYYY} · {h:mm AM}" or "Today · {h:mm AM}"; ordering newest first; **(v1.1: G-7)** the daily job deletes where `createdAt` < start of (Manila today − 12 months) | B3, B4, I1, I2, I4–I6 |
| 6 | `readAt` (null → time) | The recipient's client: pressing an item, or "Mark all read" | Recipient: unread highlight and "Unread" marker gone; bell count and label | A3, A4, A5 |
| 7 | Deterministic id `{eventCode}_{sourceId}_{uid}` | `notify()` | Nobody sees it; proves no duplicates on retry or resume | H-block |
| 8 | Deletion on member removal | `onDocumentDeleted('members/{id}')` trigger | The removed person's bell no longer lists them | G1 |
| 9 | Deletion after 12 months | Daily job | The recipient's bell no longer lists them | I1, I2 |
| 10 | **(v1.1: r5, G-1)** "Linked at submission" (`members.linkedAt` not later than `payments.submittedAt`, or the submitter) | `redeemInvite` (REQ-004) writes `linkedAt`; `submitPayment` (REQ-010) writes `submittedAt`; `notify()` compares them | Recipient: the full text (reference ending, OR no., reason) or the "made before you joined" text; whether "Receipt ready" and rejection arrive at all | C4, C5, C10, C15–C18, D11 |
| 11 | **(v1.1: r6)** Announcement title as posted | Staff poster (REQ-016 client write), copied by the audit trigger into the alert's parameters | Each other admin office member and treasurer: "{name} posted an announcement: {title}…" in the bell | C24, C28, C29, J10 |
| 12 | **(v1.1: G-5)** Unknown event code | A newer function writes a code the cached portal doesn't know | Recipient: "There's an update about your account."; developer: the error-monitoring record (code only, no parameters) | C14, C32, E14, E15 |
| 13 | **(v1.1: G-3)** Count above 9 | The limit-10 unread listener | Recipient: "9+" and the label "Notifications, more than 9 unread" | A10, A11, A16 |
| 14 | **(v1.1: G-4)** The 31st notification exists | The limit-31 panel listener | Recipient: the limit note, only when it exists | B1, B2, B12, B13 |

No read-back cell is empty.

### Notification state: enumeration

| Prior state ↓ / action → | Press the item | "Mark all read" | Client sets `readAt` back to null | Client changes text / recipient | Member removed from the lot | 12 months pass | Role removed (staff) |
|---|---|---|---|---|---|---|---|
| **unread** | → read, page opens (A3) | → read (A4) | n/a | **Refused** (F5) | Deleted within a minute (G1) | Deleted (I1) | Kept, unread (D6) |
| **read** | Page opens; `readAt` unchanged (A6) | Unchanged; not rewritten (A7) | **Refused** (F4) | **Refused** (F5) | Deleted (G1) | Deleted (I1) | Kept (D6) |
| **unread, unknown link** | → read, stays on page (E2) | → read | n/a | Refused | Deleted | Deleted | Kept |
| **(v1.1: G-5) unread, unknown event code, unknown route** | → read, stays on page (E14) | → read | n/a | Refused | Deleted | Deleted | Kept |
| **(v1.1: G-5) unread, unknown event code, known route** | → read, opens that route (E15) | → read | n/a | Refused | Deleted | Deleted | Kept |
| **staff notice (`householdId` null)** | → read, opens staff page (E4); **(v1.1: G-6)** switches to the staff view (E9) | → read | Refused | Refused | **Not** deleted by a member removal (G4) | Deleted (I1) | Kept; page shows no-access (E5) |

### (v1.1: r5) Who gets which payment notice: enumeration

Rule (REQ-011 r5, REQ-012 r7, REQ-013, REQ-014): full texts only to members linked when the payment was submitted, or its submitter; members linked later get the "made before you joined" text for approvals and voids, and nothing for receipts and rejections. Recipients are the **current** members at write time.

| Member's standing for PAY-P1 ↓ / event → | Approved | Rejected | Receipt ready | Voided |
|---|---|---|---|---|
| **Submitter** (U-CARLO) | Full text with ref …9554 and OR-00093 (C4) | Full text with reason (C5) | "Receipt OR-00093 is ready to download." (C6) | Full text with OR no. and reason (C10) |
| **Linked before submission** (U-CARLO-2) | Full (C4) | Full (C5) | Yes (C6) | Full (C10) |
| **Linked at the boundary** (linked 1 s before / 1 s after `submittedAt`) | Full / made-before (D11) | Full / none (D11) | Yes / none (D11) | Full / made-before (D11) |
| **Linked after submission** (U-CARLO-3) | "made before you joined was approved" (C15) | **None** (C17) | **None** (C16) | "made before you joined was voided" (C18) |
| **Submitter, linked again after submission** (U-CARLO removed, then re-linked; same `members/{hh}_{uid}` id, new `linkedAt`) | Full (REQ-011 "or submitted it") **or** made-before (REQ-012 `linkedAt` > `submittedAt`): **NG-4** (D12) | Full or none: NG-4 (D12) | Yes or none: NG-4 (D12) | Full or made-before: NG-4 (D12) |
| **Removed before the event** | None (G3) | None (G3) | None (G3) | None (G3) |
| **Board member** | None | None | None | "Payment voided by …" opening Activity log (C19) |
| **Treasurer, admin office, guard** | None | None | None | None (C20) |

### (v1.1) Catalogue mapping

Every row of REQ-011 r6's "Notifications in R1" maps to at least one case.

| Catalogue row | Recipients case | Text / link case | Negative / boundary |
|---|---|---|---|
| Statement ready | C1, D1 | C1, E1 | D8, H1 |
| Billing not run | C2 | C2, E4 | C2 (admin, board none) |
| Payment submitted | C3, D3 | C3, E4 | D4, D6 |
| Payment approved | C4 | C4 | D11, G3 |
| Payment rejected | C5 | C5 | C17, D11 |
| Receipt ready | C6 | C6 | C16, C33, H6 |
| QR code replaced | C7 | C7, E4, E11 (route; v1.2: E10 retired to TC-06-P8) | C7 (poster, admin none) |
| QR code replaced (self-alert) | C8 | C8 | — |
| Bill corrected | TC-46-H1 (v1.2: C9 retired, PB-1) | TC-46-H1, H2, H3 | TC-46-H5 (former members, other households) |
| **(v1.2, r7)** Bill corrected, opening-balance wording | TC-46-H4 | TC-46-H4 | — |
| **(v1.2, r7)** No correction notice for a late bill's correction (REQ-046 decision 13 (a)) | TC-46-M9 | — | TC-46-M9 |
| **(v1.2, r7)** Bill corrected (board, single) | TC-46-H6, H8 | TC-46-H6, H7 (no note); route TC-46-H14 | TC-46-H8 |
| **(v1.2, r7)** Bills corrected (board, bulk) | TC-46-K20 | TC-46-K20, K21; route TC-46-H14 | TC-46-K20 (none per household) |
| **(v1.2, r7)** Staff role changed (board, Q11) | TC-02 (REQ-002 r5 owns the scenario and wording; TC-02-H18, H22) | TC-02-H18, H19, H21; route E11 | TC-02-H21 (removed member not told), H10 (repeat run writes no second notice) |
| (r5) Payment approved, made before you joined | C15 | C15, C30 | D11 |
| (r5) Payment voided | C10 | C10 | D11 |
| (r5) Payment voided, made before you joined | C18 | C18, C31 | D11 |
| (r5) Payment voided (board) | C19 | C19, E11 (route) | C20 |
| (r5) Billing stopped | C21 | C21 | H5 |
| (r5) QR code set up (first upload) and self-alert | C22, C23 | C22, C23, E11 (route) | — |
| (r6) Announcement posted (staff alert) | C24, C27 | C24, E12, E13 | B11, C25, C26, H7 |

---

## Test plan

### 1. Smoke

**Smoke additions for QE:** the standing pass has no bell for the real app.

1. For each role (homeowner, treasurer, admin office, board, guard) the **bell** is in the top bar and opens its panel without a page error.
2. A seeded unread notification makes the bell show "1" and the label "Notifications, 1 unread".

**(v1.1)** Smoke otherwise unchanged: r5/r6 add no screen, tab or role-visible area (new rows land in the same panel; the board's Activity log target is REQ-006's existing screen).

### 2. Acceptance

| REQ-011 scenario | Cases |
|---|---|
| Unread notifications are counted | A1, A2, A4, A8 |
| Opening a notification marks it read and goes to the page | A3, E1 |
| A new notification arrives while the portal is open | A9 |
| Many unread | A10, A11 |
| Notifications are private | F1, F2 |
| Each person in a household has their own | D1, D2 |
| Staff get notifications for their role | D3, D4 |
| Nothing yet | B6 |
| Only the newest 30 show | B1, B2, B12 |
| Notifications fail to load | B8, B9 |
| Nobody can write a notification from the browser | F3, F4, F5, F6 |
| A removed person loses the lot's notifications (decision 3) | G1, G2, G3 |
| A notification is never duplicated by a retry | H1, H2 |
| A notification opens only pages inside the portal | E2, E3 |
| A removed staff member gets no new notifications | D6, D7, E5 |
| Old notifications are cleared (decision 4) | I1, I2 |
| Keyboard and screen reader | J1, J2, J3 |
| On a phone the panel fills the screen | J5, J6 |
| **(v1.1) `@r5-new` Approval and rejection texts (G-1)** | C4, C15, C16, C30 |
| **(v1.1) `@r5-new` A rejection reaches only members linked at submission (G-1)** | C5, C17, D11 |
| **(v1.1) `@r5-new` A void is notified (G-2)** | C10, C18, C19, C20, C31, E11 |
| **(v1.1) `@r5-new` The screen-reader label above 9 (G-3)** | A10, A11, A15, A16 |
| **(v1.1) `@r5-new` The limit note shows only when there are more (G-4)** | B2, B12, B13, L2 |
| **(v1.1) `@r5-new` An event the screen doesn't know (G-5)** | C14, E14, E15, C32 |
| **(v1.1) `@r5-new` One bell for a treasurer who is also a homeowner (G-6)** | D9, E8, E9 |
| **(v1.1) `@r5-new` The 12-month boundary (G-7)** | I2, I4, I5, I6 |
| **(v1.1: r6) REQ-016 "The other staff are told of every post" (decision 7), catalogue row** | C24, C25, C26, C27, E12 |
| **(v1.2) `@r7-new` A board void notice opens the filtered Activity log (decision 9)** | C19, E11 (route); TC-06-P8 (browser end to end), P11 (type applied) |
| **(v1.2) `@r7-new` The board is told of a single correction (REQ-046 decision 7)** | TC-46-H1, H2 (household half); TC-46-H6, H7, H14 (board half: text, no note, destination) |
| **(v1.2) `@r7-new` The board is told once of a bulk correction** | TC-46-K20, K21; route TC-46-H14 |
| **(v1.2) `@r7-new` An opening balance correction uses its own wording** | TC-46-H4 |
| **(v1.2) `@r7-new` A late bill's correction sends no correction notice (decision 13 (a))** | TC-46-M9 |
| **(v1.2) `@r7-new` The board is told of every role change (Q11)** | TC-02-H18, H19, H21, H22, H10 (REQ-002 r5 owns the scenario); route E11 |
| **(v1.2) `@r7-new` A repeated role change sends no second notice (Q11)** | TC-02 (`setRole` no-op re-run, MF-2) |
| **(v1.2) Route code `activityLog` with a type allow-list (MF-5)** | E11, E17; TC-46-H14 (billing) |

Catalogue rows (not Gherkin, but the copy of record for every event) map to block C; see the Catalogue mapping above. No criterion is without a case.

### 3. Regression

- **Every writer REQ** calls `notify()`: REQ-007 (QR replace and first set-up, TC-07), REQ-008 (billing run, resume, stopped reminder, TC-08), REQ-010 (submit, TC-10), REQ-012 (decide, TC-12), REQ-013 (receipt ready, TC-13), **(v1.1)** REQ-014 (void, TC-14), **(v1.1: r6)** REQ-016 (staff alert from the audit trigger, TC-16 decision-7 cases), REQ-046 (corrections). A change to `notify()`'s id, recipient lookup, "linked at submission" comparison or allow-list affects all of them; re-run each TC's notification cases.
- **(v1.1) The "linked at submission" comparison** reads `members.linkedAt` (REQ-004) and `payments.submittedAt` (REQ-010). Any change to how either is written (re-link after removal, `changeOwner`) changes who sees the reference ending, OR no. and reason. Re-run TC-04 K-block and U-block (Change of owner) with C15–C18.
- **Transactions**: notifications are written inside the writer's transaction (REQ-010, REQ-012, REQ-007, REQ-014). A `notify()` failure must fail the writer's whole change (TC-10-B6).
- **Membership (TC-04 block K)**: `removeMember` now has a follow-on trigger; re-run removal and confirm nothing else of the household is touched.
- **Roles (TC-02)**: rules matrix gains `notifications`; stale-token cases for removed staff; **(v1.1)** the "Treasurer / My household" switch is now also driven by the bell (E8, E9).
- **(v1.1) Activity log (TC-06)**: board QR and void alerts open it with a type filter (Settings, Payments); re-run TC-06's filter cases.
- **Top bar**: the bell is added to the shared top bar on every page; re-run `navigation.spec.js` NAV-03 (one `aria-current`), NAV-06 (Escape closes a modal: the bell panel on phones is a dialog), NAV-07/08 (375 px menu button must not collide with the bell), and the role switch for staff who are homeowners (REQ-002).
- **Announcements (REQ-016/017)**: the announcement itself must **not** appear in a resident's bell (decision 5); **(v1.1: r6)** only the staff alert reaches other staff; the important pop-up must not be blocked by an open panel.
- **Open defect DEF-001**. **(v1.2, Q23)** J5, J6, J9, J10 are Planned and fail until the shell has the viewport tag.
- **(v1.2, r7) New `notify()` writers:** `adjustBill` and REQ-046's bulk worker (household and board correction notices, S2) and `setRole` (board role-change notices, S1, in the same transaction as `staff/{uid}`). A `notify()` change now also breaks the correction and role flows: re-run TC-46 H- and K-block notification cases and TC-02's role-change notice cases. The board's bell, until now voids and QR only, gains Billing and Roles notices (E11; TC-46-H14).
- **(v1.2) One route code for the Activity log (`activityLog`, MF-5).** Re-run TC-06-P8, P11 with E11, E17 and TC-46-H14.

**Existing specs and screens QE should re-run:** `smoke.spec.js` SMK-*-nav (top bar), `navigation.spec.js` NAV-03, NAV-05, NAV-06, NAV-07, NAV-08; TC-04 K-block (and U-block for `linkedAt`); TC-02 B-block (rules) and I-block (removed role); **(v1.1)** TC-06 type filters; the notification cases in TC-07 (QR replaced / set up), TC-08 (statement ready, billing not run, billing stopped), TC-10 (payment submitted), TC-12 (approved, rejected, made-before), TC-13 (receipt ready) and TC-14 (voids); TC-16 decision-7 cases.

**Not affected:** invitation codes and email (TC-04 B–I), the statement ledger (TC-09 A–D), receipt numbering.

### Known failure patterns, checked

| Pattern | Applies? | Cases |
|---|---|---|
| Copy promises what the code doesn't do | Yes: "Receipt {OR no.} is being prepared", "is ready to download", "has been notified in the portal" (REQ-012); **(v1.1)** "Your balance is updated." on the made-before texts | C4, C6, C11, C30, C31, C33 |
| A value written for one role, never shown back | Yes: every catalogue event must reach a bell; **(v1.1)** the board's route must reach a page the board can open | Register; C-block; E11; TC-06-P8 |
| Status-gated rule checked for one transition only | Yes: `readAt` only null → time; every state × action; **(v1.1)** every member standing × payment event | Enumerations; F4, A6, A7, D11 |
| Same concept, different word on another screen | Yes: G-1 answered, REQ-012 r7 uses this catalogue's texts | C4, C5 |
| Dates computed in UTC where the user means local | Yes: "Today" label, item dates, 12-month boundary (Manila date) | B3, B4, I2, I4, I5 |
| A derived figure doesn't refresh after a related write | Yes: live unread count, count after read and "Mark all read", **(v1.1)** label across 9/10, limit note when the 31st arrives | A3, A4, A9, A15, B13 |
| Zero and "not set" look the same | Yes: 0 unread (no badge) vs listener failed; empty vs error; **(v1.1)** exactly 30 (no note) vs 31 | A1, B6, B8, B2 |
| A write silently refused by security rules | Yes: assert refusals explicitly | F-block |
| Double-tap / two devices create duplicates | Yes: resumed run, retried trigger, double "Mark all read", two tabs, **(v1.1)** stopped reminder, receipt sweep, repeat audit delivery, dual-role staff | H-block, A12, C27 |
| Stale reference | Yes: notification about a payment already decided; removed member; removed staff; **(v1.1)** deleted announcement | E6, G1, E5, E13 |
| Backdrop click loses work or leaves stale state | Panel holds no input. Backdrop/Escape closes and returns focus | J2 |
| A modal appearing mid-flow blocks the next action | Yes: important announcement pop-up vs open panel | K4 |
| Assumed SDK/network behaviour baked into a case | Yes: offline message, listener reconnect | B10 (assumption marked) |
| Data leaking across households or roles | Yes: other people's notifications; removed owner; contact details in parameters; **(v1.1)** reference ending, OR no. and reason reaching a later-joined owner; free text rendered as markup | F-block, G-block, C12, C15–C18, C28 |

### Scenario list by mandatory type

- **Negative**: reading another's notification; list query without own filter; client create, delete, un-read, text change; off-portal link; removed staff gets nothing; announcements not in residents' bells; load failure; **(v1.1)** later member gets no receipt-ready or rejection; void not to treasurers or admin office; poster gets no alert; board and guard get no announcement alert; unknown event code with an unknown route; free text not rendered as markup. F-block, E2, E3, D6, B11, B8, C16, C17, C20, C25, C26, E14, C28.
- **Boundary**: 0, 1, 9, 10 and 14 unread ("9+", "more than 9"); 10 → 9 and 11 → 10; exactly 30 vs 31 notifications; "Today" around Manila midnight; the 12-month boundary on the same Manila date, the UTC trap, year end and leap day; "Mark all read" over 500 unread; removal "within a minute"; linked one second either side of submission; a 100-character title. A1, A10, A11, A15, A16, B1, B2, B12, B4, I2, I4–I7, A13, G2, D11, J10.
- **Usability**: bell label with count, count is a number not colour, unread marked for screen readers, 44 px items, focus to heading and back, dialog on phone, disclosure on desktop, stable top bar width, loading skeleton, offline message; **(v1.1)** "more than 9" label, readable fallback for unknown events, long titles wrap. J-block, B7, B10, A10, C14, J10.
- **Navigation**: each event's link for each role; unknown link; staff link after role removal; closing the panel; Back after opening a notification; bell on every page; treasurer-who-is-homeowner switch; **(v1.1)** view switch both ways, board to the Activity log with the right filter, announcement alert to Announcements, deleted announcement, unknown event with a known route. E-block, K-block.

---

## A. Count, read and "Mark all read"

#### TC-11-A1: No unread notifications shows no badge and the plain label
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** All of U-JUAN's notifications read.
- **Expected:** No count on the bell; its label is "Notifications".
- **Don't assert:** —

#### TC-11-A2: Two unread show "2" and the label "Notifications, 2 unread"
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Expected:** The bell shows "2"; `aria-label` is "Notifications, 2 unread".
- **Don't assert:** badge colour.

#### TC-11-A3: Pressing an unread notification marks it read and lowers the count by one
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** Writer REQ-008
- **Setup:** Unread "Your December 2026 statement is ready: ₱1,800.00 due Dec 31, 2026." and one other unread.
- **Action:** Press the statement notification.
- **Expected:** Its `readAt` is set; the bell shows "1".
- **Don't assert:** the page it opens (E1).

#### TC-11-A4: "Mark all read" clears the count and keeps every notification listed
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** 2 unread.
- **Action:** Open the bell, press "Mark all read".
- **Expected:** The count is gone; both notifications are still listed, no longer highlighted and without the "Unread" marker.
- **Don't assert:** —

#### TC-11-A5: Read notifications are no longer highlighted or marked "Unread"
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Expected:** After A3 the read item has the normal background and no screen-reader "Unread" text; unread items keep both.
- **Don't assert:** colours.

#### TC-11-A6: Pressing an already read notification opens its page and leaves `readAt` unchanged
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Provisional — SA-001 follow-up
- **Expected:** The page opens; `readAt` keeps its first value (the rule allows only null → time, so no refused write is attempted or, if attempted, it is harmless and shows no error).
- **Don't assert:** whether the client attempts the write.

#### TC-11-A7: "Mark all read" with nothing unread changes nothing and shows no error
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** No error; `readAt` of read notifications unchanged.
- **Don't assert:** whether the button is hidden or disabled when nothing is unread.

#### TC-11-A8: The count is a number, not colour alone
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** The badge shows a digit; in greyscale it is still readable; contrast ≥ 4.5:1 (or ≥ 3:1 as a graphic with the label carrying the count).
- **Don't assert:** —

#### TC-11-A9: A notification arriving while the portal is open updates the count without a reload
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-JUAN); Treasurer runs billing. **Tags:** Writer REQ-008 · Staging note: two sessions
- **Setup:** U-JUAN has the portal open with no unread notifications.
- **Action:** His December 2026 statement becomes ready.
- **Expected:** The bell shows "1" without a reload.
- **Don't assert:** how many seconds it takes.

#### TC-11-A10: Nine unread show "9" with "Notifications, 9 unread"; ten show "9+" with "Notifications, more than 9 unread"
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** (v1.1: G-3)
- **Expected:** 9 unread → badge "9", `aria-label` "Notifications, 9 unread". 10 unread → badge "9+", `aria-label` "Notifications, more than 9 unread" (never "10 unread" or "9 unread").
- **Don't assert:** —

#### TC-11-A11: Fourteen unread show "9+" and the label "Notifications, more than 9 unread"
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-BULK). **Tags:** (v1.1: G-3)
- **Expected:** Badge "9+"; `aria-label` "Notifications, more than 9 unread" (REQ-011 r5 scenario G-3).
- **Don't assert:** —

#### TC-11-A12: "Mark all read" pressed twice, or in two tabs, leaves every notification read once
**Priority** P3 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: two tabs
- **Expected:** No error shown; every notification read; no notification's `readAt` changed after its first value.
- **Don't assert:** —

#### TC-11-A13: "Mark all read" over more than 500 unread marks them all
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: 501 unread seeded · Provisional — SA-001 follow-up
- **Expected:** All 501 are read (batches of up to 500); the count is gone.
- **Don't assert:** batch count.

#### TC-11-A14: The count updates in a second tab after reading in the first
**Priority** P3 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** Staging note: two tabs or devices
- **Action:** Read one notification in tab 1.
- **Expected:** Tab 2's count drops by one without a reload.
- **Don't assert:** timing.

#### TC-11-A15: Reading one of ten unread turns "9+" back into "9" and the label back to "Notifications, 9 unread" (v1.1: G-3)
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** (v1.1: r5)
- **Setup:** Exactly 10 unread; bell shows "9+".
- **Action:** Press one unread item.
- **Expected:** Without a reload the badge shows "9" and the label reads "Notifications, 9 unread".
- **Don't assert:** timing.

#### TC-11-A16: Reading one of eleven unread keeps "9+" and "more than 9 unread" (v1.1: G-3)
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** (v1.1: r5) · Provisional — SA-001 follow-up (limit-10 listener refills)
- **Setup:** Exactly 11 unread.
- **Action:** Press one unread item.
- **Expected:** Badge still "9+", label still "Notifications, more than 9 unread" (10 remain; the listener's limit of 10 refills from the 11th).
- **Don't assert:** listener internals.

## B. Panel list, limit and states

#### TC-11-B1: With 45 notifications, the 30 newest show and the limit note ends the panel
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-BULK). **Tags:** —
- **Expected:** Exactly 30 items, newest first; the panel ends with "Showing your 30 most recent notifications."
- **Don't assert:** —

#### TC-11-B2: With exactly 30, all 30 show and the limit note does not
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** (v1.1: G-4)
- **Setup:** Exactly 30 notifications.
- **Expected:** All 30 listed; "Showing your 30 most recent notifications." is **not** shown (the note appears only when a 31st exists).
- **Don't assert:** —

#### TC-11-B3: A notification from today shows "Today · {time}" in Manila time
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: controllable clock; device time zone UTC
- **Setup:** Created Dec 3, 2026 09:14 Manila.
- **Expected:** On Dec 3 (Manila) it reads "Today · 9:14 AM".
- **Don't assert:** —

#### TC-11-B4: Around Manila midnight the label switches from "Today" to the date
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: controllable clock
- **Setup:** Created Dec 3, 2026 23:50 Manila; view at Dec 4, 00:05 Manila (still Dec 3 in UTC).
- **Expected:** "Dec 3, 2026 · 11:50 PM", not "Today".
- **Don't assert:** —

#### TC-11-B5: Unread items look different from read items, and are marked for screen readers
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Unread items have the highlight and an accessible "Unread" text; read ones neither.
- **Don't assert:** —

#### TC-11-B6: No notifications shows the empty message
**Priority** P1 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** New homeowner (no notifications). **Tags:** —
- **Expected:** "No notifications yet. We'll let you know here when something about your account changes."
- **Don't assert:** —

#### TC-11-B7: While loading, three skeleton rows show
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: slow network
- **Expected:** Three skeleton rows; never the empty message while loading.
- **Don't assert:** —

#### TC-11-B8: A load failure shows the error with "Try again"
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: notifications query forced to fail
- **Expected:** "We couldn't load your notifications. Try again." with a "Try again" button; not the empty message.
- **Don't assert:** —

#### TC-11-B9: The rest of the page still works when notifications fail
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: as B8
- **Expected:** The page behind (for example Dues & Payments) loads and works; the menu works; no blocking error.
- **Don't assert:** —

#### TC-11-B10: Offline shows the offline line
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Assumption: Firestore SDK offline detection; not asserted beyond the copy
- **Expected:** "You're offline. New notifications will show when you reconnect."; after reconnecting, a notification created meanwhile appears.
- **Don't assert:** whether cached items show while offline.

#### TC-11-B11: An announcement never reaches a resident's bell
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowners U-JUAN, U-JUAN-2, U-CARLO, U-CARLO-3; Admin office (S-ADMIN) posts. **Tags:** Writer REQ-016 · (v1.1: r6)
- **Action:** S-ADMIN posts a normal and an important announcement.
- **Expected:** None of the four named homeowners has a notification whose source is either announcement (no `annpost_{announcementId}_{uid}` and no other notification created at the post) (decision 5); each one's bell count is unchanged. The staff alerts to other admin office members and treasurers are C24; board and guard are C26.
- **Don't assert:** anything about homeowners outside the named fixtures (no app-wide count); the banner (TC-16).
- **v1.1 change:** v1 asserted "no notification document is created for anyone"; r6 adds the staff alert, so the negative is narrowed to named resident fixtures (default lane; peer review).

#### TC-11-B12: With 31 notifications, the 30 newest show with the limit note (v1.1: G-4)
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** (v1.1: r5)
- **Setup:** Exactly 31 notifications.
- **Expected:** The 30 newest listed, newest first; the oldest is not; the panel ends with "Showing your 30 most recent notifications."
- **Don't assert:** —

#### TC-11-B13: A 31st notification arriving while the panel is open adds the limit note (v1.1: G-4)
**Priority** P3 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** (v1.1: r5) · Staging note: two sessions or seeded write while the panel is open
- **Setup:** Exactly 30 notifications; panel open, no note.
- **Action:** A new notification is written for the homeowner.
- **Expected:** Without a reload the new one appears at the top, 30 items still show, and the limit note now appears.
- **Don't assert:** timing.

## C. Catalogue: each R1 event

Each case checks one event's recipients, text and link. Text is rendered from the event code and parameters. **(v1.1)** REQ-011's catalogue is the copy of record; REQ-012 r7 uses the same approved and rejected texts.

#### TC-11-C1: "Statement ready" goes to each linked person with period, amount and due date
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-JUAN, U-JUAN-2. **Tags:** Writer REQ-008
- **Expected:** Each has "Your December 2026 statement is ready: ₱1,800.00 due Dec 31, 2026."; it opens Dues & Payments; a household with nobody linked gets none.
- **Don't assert:** —

#### TC-11-C2: "Billing not run" goes to each treasurer and opens Collections
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-TREAS, S-TREAS-2. **Tags:** Writer REQ-008
- **Expected:** "December 2026 isn't billed yet. Open Collections to generate it."; opens Collections; admin office and board get none.
- **Don't assert:** when the reminder fires (TC-08).

#### TC-11-C3: "Payment submitted" goes to each treasurer and opens Approvals
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-TREAS, S-TREAS-2. **Tags:** Writer REQ-010
- **Expected:** "Blk 5 Lot 1 submitted a payment of ₱1,800.00."; opens Approvals; S-ADMIN, S-BOARD and household members get none.
- **Don't assert:** —

#### TC-11-C4: "Payment approved" reaches the submitter and members linked at submission in the catalogue wording
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-CARLO (submitter), U-CARLO-2 (linked before); S-TREAS approves PAY-P1. **Tags:** Writer REQ-012 · (v1.1: G-1)
- **Expected:** Each has exactly one "Payment approved: ₱1,800.00 (ref …9554). Receipt OR-00093 is being prepared.", opening Dues & Payments. U-CARLO-3 (linked later) does not get this text (C15).
- **Don't assert:** —

#### TC-11-C5: "Payment rejected" reaches the submitter and members linked at submission with the reason
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-CARLO, U-CARLO-2; S-TREAS rejects PAY-P1. **Tags:** Writer REQ-012 · (v1.1: G-1)
- **Expected:** Each has exactly one "Payment of ₱1,800.00 (ref …9554) wasn't approved: ZZ Amount does not match the screenshot" (the reason as the treasurer typed it), opening Dues & Payments. U-CARLO-3 gets nothing (C17).
- **Don't assert:** trailing punctuation the treasurer did or didn't type.

#### TC-11-C6: "Receipt ready" goes only to members who may see the payment, and opens Dues & Payments
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-CARLO, U-CARLO-2. **Tags:** Writer REQ-013 · (v1.1: r5)
- **Expected:** Each has "Receipt OR-00093 is ready to download."; sent only once the issued PDF is `ready` (the copy promises it); opens Dues & Payments. U-CARLO-3 gets none (C16).
- **Don't assert:** PDF timing.

#### TC-11-C7: "QR code replaced" goes to every other treasurer and every board member, with a route each can open
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-TREAS-2, S-BOARD, S-BOARD-2; S-TREAS replaces. **Tags:** Writer REQ-007 · (v1.1: r5, TC-07 G-19)
- **Expected:** Each has "The payment QR code was replaced by ZZ Liza Santos on Dec 2, 2026. If you didn't expect this, contact the board."; for S-TREAS-2 it opens Settings; for S-BOARD and S-BOARD-2 it opens the Activity log filtered to Settings (E11, TC-06-P8); S-TREAS does not get this one; S-ADMIN gets none.
- **Don't assert:** —

#### TC-11-C8: The treasurer who replaced the QR gets the self-alert
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-TREAS. **Tags:** Writer REQ-007
- **Expected:** "You replaced the payment QR code on Dec 2, 2026. If this wasn't you, contact the board now."; opens Settings.
- **Don't assert:** —

#### ~~TC-11-C9: "Bill corrected" goes to each linked person~~ — Retired in v1.2 (review PB-1)
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Retired in v1.2 (review PB-1, fix plan):** the same scenario as **TC-46-H1** (text and recipients) and **TC-46-H2** (destination), which keep it; TC-46 owns the writer and the catalogue row. No angle is left here. Kept below for the record.
**Role:** U-CARLO, U-CARLO-2. **Tags:** Writer REQ-046 · ~~Blocked — REQ-046 draft~~ **v1.2: unblocked (Q5; REQ-046 approved, REQ-011 r7 catalogue "{signed amount}")**
- **Expected:** Each has exactly one "Your December 2026 bill was corrected: −₱200.00." (true minus "−"); opens Dues & Payments; no treasurer's note in the text.
- **Don't assert:** the raise form "+₱200.00" (TC-46-H3) or the opening-balance wording (TC-46-H4).

#### TC-11-C10: "Payment voided" reaches the submitter and members linked at submission with OR no. and reason
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-CARLO, U-CARLO-2; S-TREAS voids OR-00093. **Tags:** Writer REQ-014 · (v1.1: G-2)
- **Expected:** Each has exactly one "Payment voided: ₱1,800.00, OR-00093. Reason: ZZ Duplicate of OR-00090.", opening Dues & Payments. U-CARLO-3: C18. Board: C19.
- **Don't assert:** —
- **v1.1 change:** board half moved to C19; priority P2 → P1 (a money reversal, on a par with C4 and C5).

#### TC-11-C11: No notification says "paid", "received" or "sent to your email" unless it happened
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** Every recipient. **Tags:** (v1.1)
- **Expected:** Across every catalogue row (C1–C10, C15, C18, C19, C21–C24) no text says "paid", "received" or "sent to your email" (the statement-ready text says "due", not "paid").
- **Don't assert:** —

#### TC-11-C12: Structured parameters never carry contact details; free text appears only in the allowed fields
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** none (Admin SDK read of every notification created by the C-block). **Tags:** Provisional — SA-001 follow-up · (v1.1) · NG-1
- **Expected:** No structured parameter (amount, period, lot, OR no., reference ending, name, date, x of n) holds an email address, a mobile number or a full reference number. Free text appears only as the rejection reason, the void reason and the announcement title.
- **Don't assert:** whether those three free-text fields are screened for phone numbers, or which list the DPO is told about (both NG-1).

#### TC-11-C13: Text is built on screen from the event code, so a wording fix applies to stored notifications
**Priority** P3 · **Type** Back-compat · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Provisional — SA-001 follow-up
- **Setup:** A notification stored before a catalogue wording change.
- **Expected:** It renders with the new wording.
- **Don't assert:** —

#### TC-11-C14: An event code the screen doesn't know reads "There's an update about your account." with its date and time
**Priority** P3 · **Type** Back-compat · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** (v1.1: G-5) · Staging note: unknown event code seeded
- **Expected:** The item reads "There's an update about your account." with its usual "{Mon D, YYYY} · {h:mm AM}" (or "Today · …"); not blank, no raw event code or parameter shown, no crash; unread marker as usual. Pressing it: E14, E15.
- **Don't assert:** —

#### TC-11-C15: A member linked after the payment was submitted gets the "made before you joined" approval, without reference ending or OR no. (v1.1: r5, G-1)
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-CARLO-3; S-TREAS approves PAY-P1. **Tags:** Writer REQ-012
- **Expected:** U-CARLO-3 has exactly one "A payment of ₱1,800.00 made before you joined was approved. Your balance is updated.", opening Dues & Payments. Neither "9554" nor "OR-00093" appears in its text or its stored parameters.
- **Don't assert:** —

#### TC-11-C16: A member linked after the payment was submitted gets no "Receipt ready" (v1.1: r5)
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** U-CARLO-3. **Tags:** Writer REQ-013
- **Action:** OR-00093's PDF becomes ready.
- **Expected:** No notification for U-CARLO-3 (no `rcpt_OR-00093_{U-CARLO-3}` document); U-CARLO and U-CARLO-2 get theirs.
- **Don't assert:** —

#### TC-11-C17: A member linked after the payment was submitted gets no rejection notice (v1.1: r5, G-1)
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** U-CARLO-3; S-TREAS rejects PAY-P1. **Tags:** Writer REQ-012
- **Expected:** No notification of any kind for U-CARLO-3 about PAY-P1; his bell count is unchanged.
- **Don't assert:** —

#### TC-11-C18: A member linked after the payment was submitted gets the "made before you joined" void, without OR no. or reason (v1.1: r5, G-2)
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-CARLO-3; S-TREAS voids OR-00093. **Tags:** Writer REQ-014
- **Expected:** Exactly one "A payment of ₱1,800.00 made before you joined was voided. Your balance is updated.", opening Dues & Payments; neither "OR-00093" nor the reason appears in the text or stored parameters.
- **Don't assert:** —

#### TC-11-C19: Every board member gets "Payment voided by …", opening the Activity log (v1.1: r5, G-2)
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-BOARD, S-BOARD-2; S-TREAS voids OR-00093. **Tags:** Writer REQ-014 (decision 8, approved) · **v1.2:** REQ-011 r7 decision 6 drops the "only if" (Q6); expected unchanged
- **Expected:** Each board member has exactly one "Payment voided by ZZ Liza Santos: ₱1,800.00, OR-00093, Blk 5 Lot 1.", which opens the Activity log filtered to Payments (E11).
- **Don't assert:** the void reason (not in the board text).

#### TC-11-C20: Treasurers, the admin office and guards get no void notification (v1.1: r5)
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** S-TREAS (voider), S-TREAS-2, S-ADMIN, S-GUARD. **Tags:** Writer REQ-014
- **Expected:** None of them has a notification about the void of OR-00093.
- **Don't assert:** —

#### TC-11-C21: "Billing stopped" goes to each treasurer with x of n and opens Collections (v1.1: r5)
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-TREAS, S-TREAS-2. **Tags:** Writer REQ-008 · Staging note: run stopped at 410 of 623 at 8:30 AM Dec 1, 2026; clock passes 9:00 AM Manila
- **Expected:** Each has "December 2026 billing stopped at 410 of 623. Open Collections to finish it.", opening Collections; S-ADMIN and S-BOARD get none. Once per period: H5.
- **Don't assert:** —

#### TC-11-C22: A first QR upload alerts every other treasurer and board member with the "set up" wording (v1.1: r5)
**Priority** P1 · **Type** Security (fraud control) · **Layer** API · **Writes** Yes
**Role:** S-TREAS-2, S-BOARD, S-BOARD-2; S-TREAS uploads the first QR. **Tags:** Writer REQ-007
- **Expected:** Each has "The payment QR code was set up by ZZ Liza Santos on Dec 2, 2026. If you didn't expect this, contact the board."; opens Settings for S-TREAS-2 and the Activity log filtered to Settings for the board; S-ADMIN gets none.
- **Don't assert:** —

#### TC-11-C23: The treasurer who set up the QR gets the "set up" self-alert (v1.1: r5)
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-TREAS. **Tags:** Writer REQ-007
- **Expected:** "You set up the payment QR code on Dec 2, 2026. If this wasn't you, contact the board now."; opens Settings; not the "replaced" wording.
- **Don't assert:** —

#### TC-11-C24: A posted announcement alerts every other admin office member and treasurer (v1.1: r6)
**Priority** P1 · **Type** Security (fraud control) · **Layer** API · **Writes** Yes
**Role:** S-ADMIN-2, S-TREAS, S-TREAS-2; S-ADMIN ("ZZ Admin One") posts ANN-1. **Tags:** Writer REQ-016 (decision 7) · Provisional — SA-001 follow-up
- **Expected:** Each has exactly one "ZZ Admin One posted an announcement: ZZ Christmas party sign-ups are open. If you didn't expect this, contact the board.", opening Announcements; `householdId` is null.
- **Don't assert:** whether the post was normal or important.

#### TC-11-C25: The poster gets no alert for their own announcement (v1.1: r6)
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** S-ADMIN posts ANN-1; then S-TREAS posts another. **Tags:** Writer REQ-016
- **Expected:** S-ADMIN has no alert for ANN-1; S-TREAS has no alert for her own post but S-ADMIN gets one for it.
- **Don't assert:** —

#### TC-11-C26: Board members and guards get no announcement alert (v1.1: r6)
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** S-BOARD, S-GUARD. **Tags:** Writer REQ-016
- **Expected:** After ANN-1 is posted, neither has a notification; their bell counts are unchanged.
- **Don't assert:** —

#### TC-11-C27: A person holding both the admin office and treasurer roles gets one alert, not two (v1.1: r6)
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** S-ADMIN-TREAS; S-ADMIN posts ANN-1. **Tags:** Writer REQ-016 · Provisional — SA-001 follow-up
- **Expected:** Exactly one notification for S-ADMIN-TREAS, id `annpost_{ANN-1 id}_{uid}`; bell count rises by one.
- **Don't assert:** —

#### TC-11-C28: Free text in a notification shows as plain text, never as markup (v1.1: r6)
**Priority** P1 · **Type** Security · **Layer** UI · **Writes** Yes
**Role:** S-TREAS (alert for ANN-HTML); U-CARLO (rejection reason `ZZ <i>x</i> <img src=x onerror=alert(1)>`). **Tags:** Writer REQ-016, REQ-012
- **Expected:** Both items show the characters literally (including the angle brackets); no bold or italic, no image request, no script runs.
- **Don't assert:** —

#### TC-11-C29: The alert keeps the title as posted; editing the announcement sends no new alert (v1.1: r6)
**Priority** P3 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-TREAS; S-ADMIN edits ANN-1's title after posting. **Tags:** Writer REQ-016
- **Expected:** S-TREAS still has one alert for ANN-1 and it shows the original title (parameters are stored at write time; only `announcement.posted` alerts); no second alert.
- **Don't assert:** —

#### TC-11-C30: "Your balance is updated" is true when the made-before approval arrives (v1.1: r5)
**Priority** P2 · **Type** Integration (copy promise) · **Layer** API · **Writes** Yes
**Role:** U-CARLO-3. **Tags:** Writer REQ-012
- **Action:** After C15's notification appears, press it.
- **Expected:** Dues & Payments shows HH-P's balance already reduced by ₱1,800.00 (the approval and the notification are in one transaction).
- **Don't assert:** the balance figure itself (drifts with fixtures); the history row wording (TC-09).

#### TC-11-C31: "Your balance is updated" is true when the made-before void arrives (v1.1: r5)
**Priority** P2 · **Type** Integration (copy promise) · **Layer** API · **Writes** Yes
**Role:** U-CARLO-3. **Tags:** Writer REQ-014
- **Action:** After C18's notification appears, press it.
- **Expected:** Dues & Payments shows HH-P's balance already increased by ₱1,800.00 from before the void.
- **Don't assert:** the balance figure itself.

#### TC-11-C32: An unknown event code is reported to error monitoring with the code and no parameters (v1.1: G-5)
**Priority** P3 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** Staging note: unknown event code seeded with parameters (amount, a reason); error-monitoring stub
- **Expected:** One error-monitoring record names the unknown event code; it holds none of the notification's parameters (no amount, no reason, no recipient uid beyond what the monitor always sends).
- **Don't assert:** the monitoring product or record format.

#### TC-11-C33: "Receipt ready" is never sent for a failed receipt file or for the void file (v1.1: r5)
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** U-CARLO, U-CARLO-2. **Tags:** Writer REQ-013 · Staging note: PDF generation forced to fail; then OR-00093 voided
- **Expected:** While the issued file is `failed`, no "Receipt ready"; when the void file is made, no second "Receipt ready".
- **Don't assert:** the sweep retry timing.

## D. Recipients

#### TC-11-D1: Each linked person gets their own copy of a household event
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-JUAN, U-JUAN-2. **Tags:** Writer REQ-008
- **Expected:** Two notification documents, one per `recipientUid`.
- **Don't assert:** —

#### TC-11-D2: Reading one person's copy leaves the other's unread
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-JUAN, U-JUAN-2. **Tags:** —
- **Action:** U-JUAN reads his.
- **Expected:** U-JUAN-2's copy is still unread and her count unchanged.
- **Don't assert:** —

#### TC-11-D3: Both treasurers get a payment-submitted notification
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-TREAS, S-TREAS-2. **Tags:** Writer REQ-010
- **Expected:** One each.
- **Don't assert:** —

#### TC-11-D4: The admin office gets no payment-submitted notification
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** S-ADMIN. **Tags:** Writer REQ-010
- **Expected:** No notification for S-ADMIN.
- **Don't assert:** —

#### TC-11-D5: Guards and no-role accounts have an empty bell
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** No
**Role:** S-GUARD; U-STRANGER. **Tags:** —
- **Expected:** Both see a bell with the empty message after every C-block event.
- **Don't assert:** —

#### TC-11-D6: A staff member whose role was removed gets no new staff notifications
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-TREAS-REMOVED. **Tags:** Writer REQ-010
- **Setup:** Role removed (REQ-002).
- **Action:** HH-P submits a payment.
- **Expected:** No notification for S-TREAS-REMOVED; the others get theirs.
- **Don't assert:** —

#### TC-11-D7: Her earlier notifications are kept
**Priority** P2 · **Type** Back-compat · **Layer** API · **Writes** No
**Role:** S-TREAS-REMOVED. **Tags:** —
- **Expected:** The notifications she had before the removal are still listed in her bell (expected behaviour, not a defect, per REQ-011).
- **Don't assert:** —

#### TC-11-D8: A person linked after an event does not receive it
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-BEN, linked to HH-A after the December statement was sent. **Tags:** —
- **Expected:** U-BEN has no December statement notification; he receives the next household event.
- **Don't assert:** —

#### TC-11-D9: A treasurer who is also a homeowner has one bell, the same in both views
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** S-TREAS-HO. **Tags:** (v1.1: G-6)
- **Expected:** Her HH-F statement-ready and staff payment-submitted notifications both appear, newest first, together; switching between "Treasurer" and "My household" shows the same list and the same count (the bell is not filtered by the view).
- **Don't assert:** —

#### TC-11-D10: Recipients are looked up when the event is written, not when it is read
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-TREAS-2 granted the role after a submission. **Tags:** —
- **Expected:** S-TREAS-2 has no notification for the earlier submission; gets one for the next.
- **Don't assert:** —

#### TC-11-D11: The "linked at submission" line falls exactly at the submission time (v1.1: r5, G-1)
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** Three seeded members of HH-P: `linkedAt` 1 second before PAY-P1's `submittedAt`, `linkedAt` **equal** to it, and 1 second after. **Tags:** Writer REQ-012 · Staging note: Admin SDK seeding of `linkedAt`
- **Action:** Approve PAY-P1 (run again with reject, and with void after approval).
- **Expected:** The earlier member **and the equal-timestamp member** get the full approved / rejected / voided texts and "Receipt ready"; the later member gets the "made before you joined" approved / voided texts, no rejection and no "Receipt ready" (rule: later member = `linkedAt` strictly later than `submittedAt`, REQ-012, so equal counts as linked at submission).
- **Don't assert:** —

#### TC-11-D12: A submitter removed and linked again after submitting gets one notice per event, never both variants (v1.1: r5)
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-CARLO (submitter of PAY-P1); S-ADMIN removes him from HH-P on Dec 2, 2026 2:00 PM and he links again on Dec 3 (same `members/{hh}_{uid}` id, new `linkedAt` later than `submittedAt`); S-TREAS decides. **Tags:** Writer REQ-012, REQ-013, REQ-014 · NG-4 · Staging note: four runs (approve; reject; approve then receipt ready; approve then void)
- **Expected (answer-independent):** For each event he has exactly one notification about PAY-P1, never both the full and the "made before you joined" variant; nothing reaches him while he is removed (G3); the four outcomes are consistent with one reading of the rule (full approved + rejection + "Receipt ready" + full void, or made-before approved + no rejection + no "Receipt ready" + made-before void).
- **Expected (NG-4):** which of the two readings applies: REQ-011's catalogue ("didn't submit it", "or submitted it") gives the full texts; REQ-012's `linkedAt` > `submittedAt` gives the made-before texts.
- **Don't assert:** the variant until NG-4 is answered.

#### TC-11-D13: A staff member whose role was removed gets no announcement alert (v1.1: r6)
**Priority** P2 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-TREAS-REMOVED; S-ADMIN posts ANN-1. **Tags:** Writer REQ-016
- **Setup:** Treasurer role removed (REQ-002).
- **Expected:** No `annpost_{ANN-1 id}_{S-TREAS-REMOVED uid}` and no new notification for her; S-TREAS and S-TREAS-2 get theirs (C24).
- **Don't assert:** —

## E. Links

#### TC-11-E1: A household notification opens Dues & Payments
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Action:** Press the statement-ready item.
- **Expected:** Dues & Payments opens; the panel closes; the menu highlights Dues & Payments.
- **Don't assert:** —

#### TC-11-E2: A link not on the allow-list marks the item read and stays on the page
**Priority** P1 · **Type** Security · **Layer** UI · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** Staging note: notification with `link: 'https://zz-evil.example.test'` seeded by the Admin SDK
- **Expected:** The item is marked read; U-JUAN stays on the page he was on; no other site, tab or window opens.
- **Don't assert:** —

#### TC-11-E3: `notify()` refuses to write a link that isn't a known route code
**Priority** P1 · **Type** Security · **Layer** Unit · **Writes** Yes
**Role:** none (function test). **Tags:** Provisional — SA-001 follow-up
- **Action:** Call `notify()` with `link` = a URL, `javascript:…`, and an unknown code.
- **Expected:** Each refused; nothing written.
- **Don't assert:** —

#### TC-11-E4: A staff notification opens the staff page for that role
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** S-TREAS. **Tags:** —
- **Expected:** "Payment submitted" opens Approvals; "QR code replaced" opens Settings; "Billing not run" opens Collections.
- **Don't assert:** —

#### TC-11-E5: A removed staff member opening an old staff notification gets the no-access page
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** S-TREAS-REMOVED. **Tags:** —
- **Expected:** Pressing "Payment submitted" marks it read and shows "You don't have access to this page" (REQ-002), never the Approvals content.
- **Don't assert:** —

#### TC-11-E6: A notification about a payment already decided opens the current state
**Priority** P3 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** S-TREAS-2. **Tags:** —
- **Setup:** S-TREAS approved the payment S-TREAS-2's "submitted" notification is about.
- **Expected:** Approvals opens without that payment pending; no error.
- **Don't assert:** whether the link targets the payment itself.

#### TC-11-E7: Back after opening a notification returns to the previous page
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Expected:** Browser Back returns to the page the bell was opened from, with the panel closed.
- **Don't assert:** —

#### TC-11-E8: In the Treasurer view, a household notification switches to "My household" and opens Dues & Payments
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** S-TREAS-HO in "Treasurer" view. **Tags:** (v1.1: G-6)
- **Action:** Press her HH-F "Your December 2026 statement is ready…" item.
- **Expected:** It is marked read; the view switch shows "My household" selected; her own Dues & Payments opens with the household menu item highlighted; never the staff directory.
- **Don't assert:** —
- **v1.1 change:** priority P3 → P2 (runnable now, defined rule).

#### TC-11-E9: In the household view, a staff notification switches to "Treasurer" and opens Approvals (v1.1: G-6)
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** S-TREAS-HO in "My household" view. **Tags:** (v1.1: r5)
- **Action:** Press "Blk 5 Lot 1 submitted a payment of ₱1,800.00."
- **Expected:** It is marked read; the view switch shows "Treasurer" selected; Approvals opens with Approvals highlighted.
- **Don't assert:** —

#### ~~TC-11-E10: A board member's QR alert opens the Activity log filtered to Settings, never Settings (v1.1: r5)~~ — Retired in v1.2 (review PB-6)
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Retired in v1.2 (review PB-6, fix plan):** the browser end-to-end of a board notice opening the filtered Activity log is **TC-06-P8** (the one UI proof); the QR notices' route and type are asserted in **E11** (route table, rewritten). Kept below for the record.
**Role:** S-BOARD. **Tags:** Writer REQ-007
- **Action:** Press "The payment QR code was replaced by …" (and, separately, the "set up by …" one).
- **Expected:** The Activity log opens with the Settings type filter applied and Activity log highlighted; the no-access page never shows.
- **Don't assert:** which entries the log lists (TC-06).

#### TC-11-E11: Each board notice carries route `activityLog` with its event's type: QR replaced and QR set up → Settings, payment voided → Payments, role changed → Roles
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Role:** Board (route table check). **Tags:** Writer REQ-007, REQ-014, REQ-002 · **v1.2: rewritten** (review PB-4, PB-6, fix plan): TC-11's **one** notification-destinations case; takes E10's and E16's non-billing rows. v1.1 was the void route only (Layer Unit)
- **Action:** Ask the route table (`routeFor(eventCode, 'board')`) for each board event: QR replaced, QR set up, payment voided, staff role changed.
- **Expected:** Each returns link `activityLog` with type `settings`, `settings`, `payments`, `roles` in that order; none returns `activity`, a household route, a payment page or Settings.
- **Don't assert:** the correction notices' `billing` type (TC-46-H14); how the log applies the type (TC-06-P11); the screen end to end (TC-06-P8); event code names.

#### TC-11-E12: An announcement alert opens Announcements in the staff view (v1.1: r6)
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** S-TREAS (staff only); S-TREAS-HO in "My household" view. **Tags:** Writer REQ-016
- **Action:** Press "ZZ Admin One posted an announcement: …".
- **Expected:** It is marked read; staff Announcements opens with Announcements highlighted; for S-TREAS-HO the view switches to "Treasurer" (`householdId` null).
- **Don't assert:** —

#### TC-11-E13: An alert for an announcement deleted since opens Announcements without error (v1.1: r6)
**Priority** P3 · **Type** Navigation (stale reference) · **Layer** API · **Writes** Yes
**Role:** S-TREAS; S-ADMIN deletes ANN-1 after posting. **Tags:** Writer REQ-016
- **Expected:** Announcements opens without ANN-1; no error; the alert stays in the bell, read.
- **Don't assert:** —

#### TC-11-E14: An unknown event with an unknown route is marked read and stays on the page (v1.1: G-5)
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** Staging note: unknown event code and unknown route code seeded
- **Action:** Press the "There's an update about your account." item.
- **Expected:** `readAt` set; count down by one; U-JUAN stays on the page he was on; no error.
- **Don't assert:** —

#### TC-11-E15: An unknown event with a known route opens that route (v1.1: G-5)
**Priority** P3 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** Homeowner (U-JUAN). **Tags:** Staging note: unknown event code with `link: 'dues'` seeded
- **Action:** Press it.
- **Expected:** Marked read; Dues & Payments opens.
- **Don't assert:** —

#### ~~TC-11-E16: Every board notice routes to `activityLog` with the type of its event~~ — Retired in v1.2 (review PB-4)
**Priority** P2 · **Type** Navigation · **Layer** TBD — QE · **Writes** No
**Retired in v1.2 (review PB-4, fix plan):** the two correction rows (`billing`) are **TC-46-H14**'s; the other four rows (QR replaced, QR set up, payment voided, role changed) moved to **E11**, TC-11's one notification-destinations case. TC-02-H19 (role change → Activity log, Roles), retired to E16, is covered by E11 (route `activityLog`, type `roles`), TC-06-P11 (Roles filter applied) and TC-06-P8 (browser end to end). Kept below for the record.
**Role:** Board (route table check). **Tags:** v1.2 new · REQ-011 r7 decision 9, "New writers of `notify()`"; Sol Arch MF-5, ruling (b)
- **Action:** Ask the route table (`routeFor(eventCode, 'board')`) for each board event: QR replaced, QR set up, payment voided, bill corrected (single), bills corrected (bulk), staff role changed.
- **Expected:** Each returns link `activityLog` with type `settings`, `settings`, `payments`, `billing`, `billing`, `roles` in that order; no board event returns `activity`, a household route or a payment, billing or Settings page.
- **Don't assert:** the event code names (NG-5). How the log applies the type is TC-06-P11.

#### TC-11-E17: A stored notice whose link is `activity` (not in the allow-list) opens nothing
**Priority** P3 · **Type** Negative · **Layer** TBD — QE · **Writes** Yes
**Role:** Board (S-BOARD). **Tags:** v1.2 new · Staging note: notice seeded with `link: 'activity'` · MF-5 (the two names must never both work)
- **Action:** Press the seeded item.
- **Expected:** Behaves as an unknown route (E2): marked read, stays on the page, no error; `activity` is not in `ROUTES`.
- **Don't assert:** —

## F. Rules: privacy and writes

All F cases assert the refusal explicitly.

#### TC-11-F1: Another person can't see or read your notification
**Priority** P1 · **Type** Security (cross-household) · **Layer** API · **Writes** No
**Role:** U-MARIA. **Tags:** —
- **Setup:** U-JUAN has "Payment approved: ₱1,800.00 … OR-00093 …".
- **Expected:** U-MARIA's bell doesn't list it; her `get` of its id is refused.
- **Don't assert:** —

#### TC-11-F2: A list query without the own-recipient filter is refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** U-JUAN, S-TREAS. **Tags:** Provisional — SA-001 follow-up
- **Action:** Query all `notifications`; query with `recipientUid == ` another uid.
- **Expected:** Both refused; `recipientUid == own uid` allowed.
- **Don't assert:** —

#### TC-11-F3: Nobody can create a notification from the browser, including for themselves
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-JUAN, S-TREAS, S-ADMIN. **Tags:** —
- **Expected:** Creating a notification for self or another is refused.
- **Don't assert:** —

#### TC-11-F4: `readAt` can only go from empty to the request time, once
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-JUAN on his own notification. **Tags:** Provisional — SA-001 follow-up
- **Action:** Set `readAt` to a past time; to a future time; set it on a read one; set it back to null.
- **Expected:** All refused; setting null → `request.time` on an unread one is allowed.
- **Don't assert:** —

#### TC-11-F5: The recipient can't change any field other than `readAt`
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-JUAN. **Tags:** —
- **Action:** Update `recipientUid`, `link`, event code, parameters or `createdAt`, alone or with `readAt`.
- **Expected:** All refused.
- **Don't assert:** —

#### TC-11-F6: Nobody can delete a notification from the browser
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-JUAN (own), S-TREAS. **Tags:** —
- **Expected:** Refused.
- **Don't assert:** —

#### TC-11-F7: A guard and a board member read only their own
**Priority** P2 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** S-GUARD, S-BOARD. **Tags:** —
- **Expected:** Reads of any other person's notification refused.
- **Don't assert:** —

#### TC-11-F8: A signed-out caller reads nothing
**Priority** P2 · **Type** Security · **Layer** API · **Writes** No
**Role:** Anonymous. **Tags:** —
- **Expected:** Refused.
- **Don't assert:** —

## G. Removal clean-up (decision 3)

#### TC-11-G1: Within a minute of removal, the removed person's notifications about the lot are gone
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-ANA; Admin office removes her. **Tags:** Provisional — SA-001 follow-up
- **Setup:** U-ANA has 6 notifications about HH-A.
- **Action:** S-ADMIN removes her from HH-A (REQ-004).
- **Expected:** Within 60 seconds none of the 6 exists and her bell lists none.
- **Don't assert:** exact seconds.

#### TC-11-G2: Between removal and clean-up she can't read the lot's other data
**Priority** P2 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-ANA. **Tags:** —
- **Expected:** In the window before G1 completes, her own notifications may still list (expected, REQ-011), but HH-A bills, payments and household reads are refused at once.
- **Don't assert:** the window's length.

#### TC-11-G3: New notifications about the lot go only to people linked at that moment
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-ANA (removed), U-BEN (linked). **Tags:** (v1.1)
- **Setup:** PAY-A1: an HH-A payment of ₱1,800.00, reference ending 4417, **submitted after U-BEN was linked** (so he counts as linked at submission).
- **Action:** After U-ANA's removal, S-TREAS approves PAY-A1 as OR-00094.
- **Expected:** U-BEN gets exactly one "Payment approved: ₱1,800.00 (ref …4417). Receipt OR-00094 is being prepared."; U-ANA gets none, even within the minute.
- **Don't assert:** —

#### TC-11-G4: The clean-up deletes only that person's notifications for that lot
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** U-ANA, U-ANA's former spouse still linked; S-TREAS-HO removed from HH-F. **Tags:** —
- **Expected:** Other members' copies are untouched; S-TREAS-HO's staff notifications (`householdId` null) are kept when she is removed from HH-F.
- **Don't assert:** —

#### TC-11-G5: A retried clean-up deletes nothing extra and leaves no error
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** none (trigger). **Tags:** Staging note: trigger forced to fail once, then retried
- **Expected:** After the retry, the same set is deleted; nothing else.
- **Don't assert:** —

#### TC-11-G6: Clean-up of more than one batch
**Priority** P3 · **Type** Boundary · **Layer** API (staging) · **Writes** Yes
**Role:** none. **Tags:** Staging note: 600 notifications for one person and lot seeded
- **Expected:** All 600 deleted (batched).
- **Don't assert:** time taken beyond "within a minute" (record it).

#### TC-11-G7: A person removed and linked again starts with only new notifications
**Priority** P3 · **Type** Security (privacy) · **Layer** API · **Writes** Yes
**Role:** U-ANA re-linked to HH-A. **Tags:** —
- **Expected:** Her old HH-A notifications stay deleted; she receives events after the new link.
- **Don't assert:** —

## H. No duplicates on retry or resume

#### TC-11-H1: A resumed billing run gives each person one statement notification
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** U-JUAN. **Tags:** Writer REQ-008 · Staging note: run stopped part-way and resumed
- **Expected:** Exactly one "Your December 2026 statement is ready" notification for U-JUAN.
- **Don't assert:** —

#### TC-11-H2: Notification ids follow `{eventCode}_{sourceId}_{uid}`
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (Admin SDK read). **Tags:** Provisional — SA-001 follow-up · (v1.1)
- **Expected:** For example `stmt_2026-12_{hh}_{uid}`, `paysub_{paymentId}_{uid}`, and the ids the writer REQs fix: `billstop_{period}_{uid}` (REQ-008), `rcpt_{orNo}_{uid}` (REQ-013), `payvoid_{paymentId}_{uid}` (REQ-014), `annpost_{announcementId}_{uid}` (REQ-016); no random ids.
- **Don't assert:** event code spellings beyond these examples.

#### TC-11-H3: Calling `notify()` twice for the same event leaves one notification, still unread or read
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** none (function test). **Tags:** Provisional — SA-001 follow-up
- **Setup:** The first copy has already been read.
- **Expected:** One document; the second call does not reset `readAt` to null or change `createdAt`.
- **Don't assert:** —

#### TC-11-H4: Two different events about the same source make two notifications
**Priority** P3 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** U-CARLO. **Tags:** —
- **Setup:** A payment is approved, then its receipt becomes ready.
- **Expected:** Two notifications (approved, receipt ready), not merged.
- **Don't assert:** —

#### TC-11-H5: The "billing stopped" reminder is sent once per period (v1.1: r5)
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS. **Tags:** Writer REQ-008 · Staging note: reminder job run twice on Dec 1, 2026 and again on Dec 2 with the run still stopped
- **Expected:** S-TREAS has exactly one "December 2026 billing stopped at …" notification.
- **Don't assert:** whether x of n in that one notification reflects the first or a later run.

#### TC-11-H6: "Receipt ready" is sent once even when the file becomes ready after a sweep retry (v1.1: r5)
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** U-CARLO. **Tags:** Writer REQ-013 · Staging note: first PDF attempt fails, sweep retries
- **Expected:** Exactly one "Receipt OR-00093 is ready to download." once the file is `ready`.
- **Don't assert:** sweep timing.

#### TC-11-H7: A repeated audit-trigger delivery for one post gives each staff member one alert (v1.1: r6)
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-TREAS. **Tags:** Writer REQ-016 · Staging note: trigger delivery repeated for ANN-1
- **Expected:** Exactly one `annpost_{ANN-1 id}_{S-TREAS uid}`; if she had read it, it stays read.
- **Don't assert:** —

## I. Retention (decision 4)

#### TC-11-I1: A notification 13 months old is deleted by the daily job
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** U-OLD. **Tags:** Staging note: controllable clock or seeded `createdAt`
- **Expected:** After the job, the 13-month-old notification is gone; the 11-month-old one stays.
- **Don't assert:** —

#### TC-11-I2: A notification is kept on the same Manila date 12 months on, and deleted on the next day's run
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** U-OLD. **Tags:** (v1.1: G-7) · Staging note: controllable clock
- **Setup:** Notification created Dec 3, 2025 9:00 AM Manila.
- **Action:** Run the daily job on Dec 3, 2026 (Manila); then on Dec 4, 2026.
- **Expected:** Kept after the Dec 3, 2026 run; deleted by the Dec 4, 2026 run (rule: delete where `createdAt` < start of Manila today − 12 months).
- **Don't assert:** the job's time of day.

#### TC-11-I3: The job also deletes read and unread alike, and only notifications
**Priority** P3 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none. **Tags:** —
- **Expected:** Old unread and old read both deleted; no other collection touched.
- **Don't assert:** —

#### TC-11-I4: The boundary uses the Manila date, not UTC (v1.1: G-7)
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** U-OLD. **Tags:** (v1.1: r5) · Staging note: controllable clock; job host in UTC
- **Setup:** Notification created Dec 3, 2025 7:30 AM Manila (Dec 2, 2025 11:30 PM UTC).
- **Action:** Run the job on Dec 3, 2026 (Manila).
- **Expected:** Kept (its Manila date is Dec 3, 2025, the same date 12 months earlier).
- **Don't assert:** —

#### TC-11-I5: One minute before the Manila day 12 months earlier is deleted (v1.1: G-7)
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** U-OLD. **Tags:** (v1.1: r5) · Staging note: controllable clock
- **Setup:** Notification created Dec 2, 2025 11:59 PM Manila.
- **Action:** Run the job on Dec 3, 2026 (Manila).
- **Expected:** Deleted.
- **Don't assert:** —

#### TC-11-I6: The boundary across a year end (v1.1: G-7)
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** U-OLD. **Tags:** (v1.1: r5) · Staging note: controllable clock
- **Setup:** Notifications created Dec 31, 2025 11:00 PM Manila and Jan 1, 2026 00:30 AM Manila.
- **Action:** Run the job on Jan 1, 2027 (Manila).
- **Expected:** The Dec 31, 2025 one is deleted; the Jan 1, 2026 one is kept.
- **Don't assert:** —

#### TC-11-I7: The boundary when the job runs on Feb 29 (v1.1: G-7)
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** U-OLD. **Tags:** (v1.1: r5) · NG-3 · Staging note: controllable clock
- **Setup:** Notifications created Feb 28, 2027 and Mar 1, 2027 (Manila).
- **Action:** Run the job on Feb 29, 2028 (Manila); then on Mar 1, 2028.
- **Expected:** The Mar 1, 2027 one is kept after both runs (same date on Mar 1, 2028). The Feb 28, 2027 one is **gone after the Mar 1, 2028 run** whatever NG-3 decides. Nothing errors.
- **Don't assert:** whether the Feb 28, 2027 one is already deleted by the Feb 29, 2028 run (NG-3).

## J. Accessibility and phone layout (WCAG 2.2 AA)

#### TC-11-J1: Enter on the bell opens the panel and moves focus to its heading
**Priority** P1 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner (keyboard). **Tags:** —
- **Expected:** Panel opens; focus on the "Notifications" heading; the bell has `aria-expanded="true"`.
- **Don't assert:** —

#### TC-11-J2: Escape closes the panel and returns focus to the bell
**Priority** P1 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner (keyboard). **Tags:** —
- **Expected:** Panel closes; focus on the bell; `aria-expanded="false"`.
- **Don't assert:** —

#### TC-11-J3: Each item is a button at least 44 px tall reachable by Tab
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Items are buttons (or links) in the tab order, ≥ 44 px tall, with visible focus.
- **Don't assert:** —

#### TC-11-J4: On a phone the panel is a dialog that traps focus
**Priority** P2 · **Type** Usability · **Layer** UI (mobile) · **Writes** No
**Role:** Homeowner at 375 px. **Tags:** —
- **Expected:** `role="dialog"` with an accessible name; Tab cycles inside it; on desktop it is a disclosure panel (no trap).
- **Don't assert:** —

#### TC-11-J5: At 375 px the panel fills the screen with "Close" at the top
**Priority** P1 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Homeowner. **Tags:** ~~DEF-001 must be fixed first~~ **v1.2: Planned · fails until DEF-001 is fixed** (Q23; was Blocked)
- **Expected:** Full-screen panel; "Close" at the top closes it and returns focus to the bell.
- **Don't assert:** —

#### TC-11-J6: The page behind doesn't scroll while the phone panel is open
**Priority** P2 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Homeowner at 375 px. **Tags:** **v1.2: Planned · fails until DEF-001 is fixed** (Q23; was Blocked)
- **Expected:** Scrolling inside the panel does not scroll the page behind; after closing, the page's scroll position is where it was.
- **Don't assert:** —

#### TC-11-J7: On desktop the panel is the 360 px dropdown
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Homeowner at 1280 px. **Tags:** —
- **Expected:** A dropdown about 360 px wide under the bell.
- **Don't assert:** exact width.

#### TC-11-J8: The badge doesn't change the top bar's width
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** With 0, 1 and "9+" the top bar items don't shift.
- **Don't assert:** —

#### TC-11-J9: The bell and the 375 px menu button don't collide
**Priority** P3 · **Type** Responsive · **Layer** UI (mobile) · **Writes** No
**Role:** Every role at 375 px. **Tags:** **v1.2: Planned · fails until DEF-001 is fixed** (Q23; was Blocked)
- **Expected:** Both are visible, separately tappable, each ≥ 44 × 44 px with ≥ 8 px between (WCAG 2.5.8 at least 24 px).
- **Don't assert:** —

#### TC-11-J10: A 100-character announcement title wraps inside the item at 375 px and is read in full (v1.1: r6)
**Priority** P3 · **Type** Boundary / Responsive · **Layer** UI (mobile) · **Writes** Yes
**Role:** S-TREAS at 375 px; S-ADMIN posts ANN-100. **Tags:** Writer REQ-016 · **v1.2: Planned · fails until DEF-001 is fixed** (Q23; was Blocked)
- **Expected:** The alert's full text is visible (wrapped, no horizontal scroll) or, if visually clipped, the item's accessible name carries the full text; the item stays ≥ 44 px tall and the "Unread" marker and time remain visible.
- **Don't assert:** number of lines.

## K. Navigation and the top bar

#### TC-11-K1: Every role has the bell on every page
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner, treasurer, admin office, board, guard, no-role. **Tags:** —
- **Expected:** The bell is in the top bar on each role's pages, including the not-linked screen and the no-access page.
- **Don't assert:** —

#### TC-11-K2: Opening and closing the panel doesn't change the page or the highlighted menu item
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** After open and Close, same page, same `aria-current` item (NAV-03).
- **Don't assert:** —

#### TC-11-K3: A reload with the panel open reopens the page with the panel closed
**Priority** P3 · **Type** Navigation · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** Page reloads; panel closed; count correct.
- **Don't assert:** —

#### TC-11-K4: An open panel doesn't block the important announcement pop-up
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Setup:** An unacknowledged important announcement (REQ-017) on sign-in.
- **Expected:** The pop-up and the bell panel never stack in a way that hides the pop-up's button; the pop-up can be acknowledged and then the bell used.
- **Don't assert:** which appears on top.

#### TC-11-K5: Signing out clears the bell
**Priority** P2 · **Type** Security (privacy) · **Layer** UI · **Writes** No
**Role:** Homeowner on a shared phone. **Tags:** —
- **Action:** Sign out; sign in as another homeowner; also press Back after sign-out.
- **Expected:** The first person's notifications and count never show for the second, nor from the back-forward cache.
- **Don't assert:** —

## L. Listener shape (read cost)

#### TC-11-L1: The unread count comes from a bounded live listener
**Priority** P3 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-BULK). **Tags:** Provisional — SA-001 follow-up
- **Expected:** One listener `recipientUid == me && readAt == null`, newest first, limit 10, for the session; at most 10 documents read at start with 14 unread.
- **Don't assert:** SDK internals beyond the query shape.

#### TC-11-L2: The list listener asks for 31, runs only while the panel is open
**Priority** P3 · **Type** Data integrity · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-BULK). **Tags:** Provisional — SA-001 follow-up · (v1.1: G-4)
- **Expected:** The list listener is `recipientUid == me`, newest first, **limit 31**; it starts on open and stops on close; with 45 notifications at most 31 documents are read on open, and 30 are shown.
- **Don't assert:** SDK internals beyond the query shape.

## X. Exploratory charters

#### TC-11-X1: 15 minutes looking for duplicate, missing or leaked notifications
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** Two members of one lot, two treasurers, a removed owner. **Tags:** —
- **Charter:** Drive every R1 event in quick succession, resume a billing run, remove and re-link a member, remove a treasurer role mid-way; compare every bell. Time-box 15 min.

#### TC-11-X2: 10 minutes using the bell one-handed on a phone and with a screen reader
**Priority** P3 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** Homeowner, TalkBack or VoiceOver. **Tags:** Staging note: real phone
- **Charter:** Open, read, mark all read, close, follow links; note anything unannounced or hard to reach. Time-box 10 min.

#### TC-11-X3: 15 minutes trying to make a later-joined owner see an earlier payment's details (v1.1: r5)
**Priority** P3 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** U-CARLO, U-CARLO-3, a member removed and re-linked, S-TREAS, S-BOARD. **Tags:** Staging note: Admin SDK reads of the created notifications
- **Charter:** Submit, link a new member, approve, let the receipt become ready, void, reject another; remove and re-link a member between steps; run a Change of owner (REQ-004) mid-way. Check every bell and every stored parameter for a reference ending, OR no. or reason that reached someone linked after submission. Time-box 15 min.

---

## Cases that hinge on open decisions or drafts

| Open item | Who decides | Cases |
|---|---|---|
| Writer REQs not built yet (007, 008, 010, 012, 013, 014, 016) | Build order | Every "Writer REQ-NNN" case: seed through `notify()` until the writer exists |
| ~~REQ-046 draft (bill corrected)~~ **v1.2: closed**, REQ-046 approved | Owner | C9 (retired to TC-46-H1, H2) |
| **(v1.2)** DEF-001 (no viewport meta tag) | Dev, when the hold lifts (S1 shell build condition, Q23) | J5, J6, J9, J10: Planned, fail until fixed |
| **(v1.2)** NG-5, NG-6 | BA | E11 (event code names), D-block for a board member who is also a member of the corrected lot (NG-6) |
| DPO confirmation of 12-month retention and the free text in notifications (rejection reason, void reason, announcement title) | DPO | I1, I2, C5, C10, C24, C12 |
| SA-001 follow-up (deterministic ids, bounded listeners, removal trigger, route allow-list) | Sol Arch | Every Provisional case |
| New gaps NG-1, NG-3, NG-4 (NG-2 folded into NG-1) | BA (NG-1 with the DPO) | C12, C24 (NG-1), I7 (NG-3), D12 (NG-4) |

REQ-011's board-void row says "only if REQ-014 decision 8 is approved"; REQ-014 records decision 8 as **approved** (2026-11-28), so C19, C20 and E11 are planned as live. **(v1.2)** REQ-011 r7 removed the condition (decision 6, Q6).

## v1.1 change log (for QE)

Source moved from REQ-011 **r4** to **r6** (r5: G-1 to G-7 answered, S3 BA catalogue rows; r6: staff alert of a new announcement, REQ-016 decision 7). This plan was **never QE-triaged**, so every case, new, changed or untouched, carries `**Layer** TBD — QE`.

**Retired:** none. No v1 case is contradicted outright; the cases r5/r6 narrowed are revised in place (B11, C10).

**Changed: expected result now follows the answered gap (hold removed)** (11):
- G-1: C4 (exact text; submitter and linked-at-submission only), C5 (exact text; later members get nothing).
- G-2: C10 (members linked at submission; board half moved to C19; P2 → P1).
- G-3: A10 ("Notifications, more than 9 unread" at 10), A11 (label added).
- G-4: B2 (exactly 30: no note; 31 split out to B12), L2 (limit 31).
- G-5: C14 (fallback text; pressing moved to E14, E15).
- G-6: D9 (one bell, same in both views), E8 (view switches to "My household"; P3 → P2).
- G-7: I2 (same Manila date kept, next day deleted).

**Changed for another r5/r6 reason or the peer review** (7):
- B11: narrowed to four named resident fixtures, default lane (r6 staff alert exists; peer review: no app-wide assertion).
- G3 (peer review): PAY-A1 submitted after U-BEN was linked; his exact approval text asserted.
- C6: "Receipt ready" only to members linked at submission or the submitter (r5).
- C7: board's QR alert opens the Activity log filtered to Settings (r5, TC-07 G-19).
- C11: sweep widened to every r5/r6 catalogue row.
- C12: the free-text list is now reason, void reason and title (r5/r6); tagged NG-1.
- H2: ids fixed by writer REQs listed (`billstop_`, `rcpt_`, `payvoid_`, `annpost_`).

18 changed ids in total: A10, A11, B2, B11, C4, C5, C6, C7, C10, C11, C12, C14, D9, E8, G3, H2, I2, L2.

**New (42), Layer `TBD — QE`:**
- A15, A16 (G-3 across 10 → 9 and 11 → 10).
- B12, B13 (G-4: 31 shows the note; the 31st arriving live).
- C15–C33 (r5: made-before approval and void, no receipt-ready or rejection for later members, board void, void not to other staff, billing stopped, QR set up and its self-alert, "Your balance is updated" promises, unknown-code report, no receipt-ready for failed or void files; r6: announcement alert, poster, board and guard, dual role, plain-text rendering, title kept after edit).
- D11 (linked one second before, at the same instant (full texts: REQ-012 "later than"), and one second after submission).
- D12 (submitter removed and linked again after submitting; the variant waits on NG-4) and D13 (removed staff get no announcement alert), both added after the QA peer review.
- E9–E15 (G-6 reverse switch, board routes to the Activity log, announcement alert route and stale alert, G-5 unknown event press).
- H5–H7 (once-only billing stopped, receipt ready after sweep, repeat audit delivery).
- I4–I7 (G-7 UTC trap, minute before, year end, leap day).
- J10 (100-character title).
- X3 (later-joined owner charter).

**Priority changes:** C10 P2 → P1; E8 P3 → P2.

**Peer review fixes** (QA peer review, "Pass with fixes", on commit 11f5c1c): the re-linked submitter added to the payment-notice table, with D12 and NG-4; B11 narrowed to named fixtures; D11 asserts the equal timestamp; I7 asserts the Mar 1, 2028 deletion; G3 states the submission order and text; the regression list names the TC-07, TC-08, TC-10, TC-12 and TC-13 notification cases; D13 added; NG-2 folded into NG-1.

**Fixtures added:** PAY-P1, PAY-A1 (HH-A, ₱1,800.00, ref ending 4417, OR-00094, submitted after U-BEN was linked), U-CARLO-3, S-ADMIN named "ZZ Admin One", S-ADMIN-2, S-ADMIN-TREAS, ANN-1, ANN-100, ANN-HTML. QE maps them to `.env`.

**Tables updated:** round-trip register rows 2–5 changed, rows 10–14 added; state enumeration gains the unknown-event rows and the G-6 view switch; new "Who gets which payment notice" enumeration and "Catalogue mapping"; acceptance gains the nine r5/r6 rows.

**Cross-references (no second test):** TC-12 owns the approve/reject screens; TC-14 the void flow; TC-16 the post form and footer; TC-06 the Activity log's filtered list. Cases here check only the notification each writes.

## Coverage summary

| Block | Scope | Cases | P1 | New in v1.1 | Changed in v1.1 | Retired |
|---|---|---|---|---|---|---|
| A | Count, read, Mark all read | 16 | 5 | 2 | 2 | 0 |
| B | Panel list, limit, states | 13 | 5 | 2 | 2 | 0 |
| C | Catalogue: each R1 event | 33 | 16 | 19 | 8 | 0 |
| D | Recipients | 13 | 7 | 3 | 1 | 0 |
| E | Links | 15 | 3 | 7 | 1 | 0 |
| F | Rules: privacy and writes | 8 | 6 | 0 | 0 | 0 |
| G | Removal clean-up | 7 | 3 | 0 | 1 | 0 |
| H | No duplicates | 7 | 1 | 3 | 1 | 0 |
| I | Retention | 7 | 1 | 4 | 1 | 0 |
| J | Accessibility, phone layout | 10 | 3 | 1 | 0 | 0 |
| K | Navigation, top bar | 5 | 1 | 0 | 0 | 0 |
| L | Listener shape | 2 | 0 | 0 | 1 | 0 |
| X | Exploratory | 3 | 0 | 1 | 0 | 0 |
| **Total** | | **139** | **51** | **42** | **18** | **0** |

v1 had 97 cases (41 P1). v1.1: 97 + 42 new = **139 cases** (139 ids, none retired), **51 P1** (41 from v1, C10 raised, 9 new: C15, C16, C17, C18, C19, C22, C24, C28, D12). Every Gherkin scenario in REQ-011 r6 and every catalogue row maps to at least one case.

**v1.2 (2026-12-13):** 2 new cases (E16, E17), so **141 live, 51 P1**, none retired; Blocked **0** (was 5). Every `@r7-new` scenario and r7 catalogue row maps to a case here or in the plan that owns it (TC-02, TC-06, TC-46); see the acceptance table and "Re-alignment (2026-12-13)". **After the review fixes (below): 138 live, 51 P1, 0 blocked, 3 retired (C9, E10, E16).**

## Re-alignment (2026-12-13)

**Sources:** REQ-011 r7 (approved 2026-12-13); R1-BLOCKED-CASES-PROPOSALS Q5, Q6, Q11, Q23 (owner: "Accept all (Recommended)"); R1-REQ-REVISIONS-SOL-ARCH-REVIEW (MF-4, MF-5, rulings (a), (b)); REQ-046 r3.1 and GAP-ANSWERS-TC-46 (decisions 7, 13 (a); NG-1, NG-7); REQ-002 r5 (role-change notice wording), REQ-006 r6 (in-memory type). No case rests on Q14, Q21 or Q24. Q26 (no "notices" line on the overdue alert) does not land here: TC-11 has no overdue notice; it is TC-15-C10's.

**Counts:** before 139 live · 51 P1 · 5 Blocked (C9, J5, J6, J9, J10) · 0 retired. After **141 live · 51 P1 · 0 Blocked · 0 retired · 2 new**.

| Case | What happened |
|---|---|
| C9 | **Unblocked** (Q5): REQ-046 approved; text "{signed amount}" with the true minus; Layer kept |
| J5, J6, J9, J10 | **Unblocked** (Q23): "Planned · fails until DEF-001 is fixed"; Layer kept |
| C19 | Tag only: the board void alert is unconditional (Q6, r7 decision 6) |
| Register row 4, catalogue mapping, acceptance, regression, hinge | Updated for r7's new rows and the `activityLog` route |
| E16 | **New**: every board notice routes to `activityLog` with its event's type (`settings`, `payments`, `billing`, `roles`) |
| E17 | **New**: a stored link `activity` is not a route (MF-5) |

**Not added here (belongs elsewhere, mapped in the catalogue table):** the board correction notices, the opening-balance wording, the late-bill "no correction notice" rule (TC-46-H4, H6, H7, H8, H14, K20, K21, M9); the role-change notice's recipients, wording and repeat-run rule (TC-02, REQ-002 r5 owns them); the Activity log's handling of the handed-over type (TC-06-P8, P10, P11).

**Working defaults:** none. The DPO items (C5, C10, C12, C24, I1, I2) stay "Pending DPO, not blocking" as before; they are not Q24.

**New gaps for the BA:** NG-5, NG-6 below.

QE: the new cases carry `TBD — QE`; triaged cases keep their Layer. The QE triage section below is v1.1's and is not edited by QA.

### Review fixes (2026-12-13)

Reviews: QA peer review B (PB-n), Sol Arch (SA-n, "Answers to architecture gaps"), applied under the coordinator's fix plan (its keeper table wins).

| Finding | What was done |
|---|---|
| PB-1 (must-fix) | **C9 retired** to TC-46-H1 (text, recipients) and H2 (destination); catalogue and acceptance rows now cite TC-46 |
| PB-4 | **E16 retired**: its two `billing` rows to TC-46-H14, its other four rows to E11 |
| PB-6 | One TC-11 notification-destinations case: **E11 rewritten** to the route table (Layer TBD — QE). **E10 retired** to TC-06-P8 (the one browser end to end) and E11 |
| PB-7 | TC-02-H17 replaced by TC-02-H18, H19, H21, H22 and H10 in the catalogue and acceptance tables |
| PB-16 | Header: REQ-046 is approved, no longer "Draft" |
| SA answer 9 | Added to NG-5 and NG-6 ("Sol Arch answers"); both stay open for the BA |

**Counts after the review fixes:** 138 live · 51 P1 · 0 blocked · 3 retired (C9, E10, E16) · 1 new still live (E17; E16 was new and is retired).

## Requirement gaps for the BA

### G-1 to G-7 (raised in v1): all answered by REQ-011 r5

| # | Gap (v1) | Answered (REQ-011 r5) | Cases updated |
|---|---|---|---|
| G-1 | Approved and rejected texts disagree with REQ-012 | **Answered:** REQ-011's catalogue wins (REQ-012 r7 aligned). Reference ending only to members linked at submission (or the submitter); later members get "made before you joined" for approvals and no rejection | C4, C5; new C15, C17, D11 |
| G-2 | "Payment voided" rows missing | **Answered:** rows added for members linked at submission, later members ("made before you joined") and board (REQ-014 decision 8, approved), board opening the Activity log filtered to Payments | C10; new C18, C19, C20, E11 |
| G-3 | Bell label above 9 | **Answered:** "Notifications, more than 9 unread" (the listener reads at most 10) | A10, A11; new A15, A16 |
| G-4 | Limit note at exactly 30 | **Answered:** only when more than 30 exist; panel listener limit 31 | B2, L2; new B12, B13 |
| G-5 | Unknown event code | **Answered:** "There's an update about your account." with date and time; marked read; stays unless the route is known; reported to error monitoring without parameters | C14; new E14, E15, C32 |
| G-6 | Treasurer who is also a homeowner | **Answered:** one bell, not filtered by view; pressing an item switches to its view (household id set → "My household", else staff view) | D9, E8; new E9, E12 |
| G-7 | 12-month boundary | **Answered:** delete where `createdAt` < start of (Manila today − 12 months): the same Manila date is kept, deleted on the next day's run | I2; new I4, I5, I6, I7 |

### New gaps (v1.1)

| # | Gap | Where it bites |
|---|---|---|
| NG-1 | **Free-text list contradicts itself, and the title may carry contact details (for the DPO).** REQ-011 r6 says the title is "a second free-text parameter besides the rejection reason" (under the catalogue), while the paragraph below still says the rejection reason is "the one free text in the collection", and the DPO open question names only the rejection reason. The r5 void row adds a third free text ("Reason: {reason}" from REQ-014). Which list is correct for the data rules and for the DPO: rejection reason, void reason and announcement title? And since the r6 note accepts the title as staff free text "for the DPO's information": does the DPO want any of the three screened for phone numbers (the decision-7 fraud case is a post giving a new GCash number), or accepted as typed and deleted at 12 months? | C12, C24, DPO row |
| ~~NG-2~~ | Folded into NG-1 after the QA peer review: phone numbers in the title are a DPO question under NG-1. The id is not reused | — |
| NG-3 | **(Low priority) 12-month boundary on Feb 29.** "Start of (Manila today − 12 months)" is undefined when the job runs on Feb 29, 2028 (no Feb 29, 2027). Is the boundary Feb 28, 2027 or Mar 1, 2027? Only the Feb 29 run's result waits on it; the Mar 1, 2028 run deletes a Feb 28, 2027 notification either way | I7 |
| NG-4 | **A submitter removed and linked again after submitting: REQ-011 and REQ-012 disagree.** Re-linking keeps the `members/{hh}_{uid}` id but writes a new `linkedAt` later than `submittedAt`. REQ-011's catalogue ("joined after the payment was submitted (and didn't submit it)"; void row "or submitted it") gives him the full texts, "Receipt ready" and the rejection. REQ-012's Notification row (`linkedAt` later than `submittedAt`) gives the "made before you joined" texts and no receipt or rejection notice. Which wins? | D12, payment-notice table |
| NG-5 | **(v1.2, new) The correction notices have no event code.** REQ-011 r7 names the ids only as `{eventCode}_{adjustmentId}_{uid}` (household, board single) and `{eventCode}_{runId}_{uid}` (board bulk); every other row has a concrete prefix (`stmt_`, `paysub_`, `payvoid_`, `rcpt_`, `roleset_`, `annpost_`). REQ-046 r3.1's follow-up list says "REQ-011 (two event codes)". Name the codes, and keep the household and board codes different **Sol Arch answers (answer 9):** "Proposed: `billfix_{adjustmentId}_{uid}` for the household, `billfixb_{adjustmentId}_{uid}` for a board single correction, `billbulkb_{runId}_{uid}` for a board bulk correction." Open for the BA. | E11; TC-46 H- and K-block ids |
| NG-6 | **(v1.2, new) A board member who is also a linked member of the corrected lot.** If the household and board single-correction notices share one event code, both ids are `{eventCode}_{adjustmentId}_{uid}` and the second write is skipped as a duplicate, so the person gets only one of the two. Should they get both (one opens Dues & Payments, one the Activity log)? Suggested: yes, with distinct codes (NG-5) **Sol Arch answers (answer 9):** "With distinct codes, a board member who is also a member of the lot gets both notices (NG-6: yes), each opening its own route." Open for the BA. | D-block (no case until answered) |

---

## QE triage

*QE-owned. Triaged 2026-12-07 against TC-11 v1.1 (owner-approved 2026-12-07, on `main` at `ea1f683`; REQ-011 r6; SA-001 r3 Final). QA owns everything above this line. QE changed only the **Layer** field of all 139 cases. No Tags line, expected result or priority was changed; the findings below that would need a tag are left for QA to decide. Rows, with each case's status, are in [COVERAGE-MAP.md](COVERAGE-MAP.md) under "TC-11 In-app notifications (REQ-011)". This plan has no "who fills in Layer" paragraph near the top, so the legend is here.*

### Shape

| Layer | Cases | Of the 136 automated | Blocked | NG part held | Provisional | Notes |
|---|---|---|---|---|---|---|
| Unit | 39 | 29% | 0 | 1 | 5 | `shared/domain/`, `functions/src/notify/`, `web/src/features/notifications/` (Dev). 7 run in two time zones |
| API | 71 | 52% | 1 | 2 | 10 | 70 on the emulator, 1 on staging (G6). 2 run in two time zones (I1, I3) |
| UI | 26 | 19% | 4 | 0 | 0 | 5 in the `mobile` project (J4, J5, J6, J9, J10); none `exclusive` |
| Journey | 0 | — | 0 | 0 | 0 | The cross-feature journeys (pay → approve → receipt; post an announcement) belong to TC-10/12/13 and TC-16 |
| Manual | 3 | — | 0 | 0 | 0 | X1–X3 charters (X2 on a real phone with a screen reader) |
| **Total** | **139** | | **5** | **3** | **15** | **134** runnable once the app exists; 6 Pending DPO (not blocking) |

**UI is 19% of the automated cases, above the ~15% target (TD-004).** The reason: 14 of the 26 are the J and K blocks: focus on open and close, the tab order and 44 px items, the phone dialog and its focus trap, scroll lock, the 360 px dropdown, top-bar width, the bell beside the 375 px menu button, a long title wrapping, the bell on every page, `aria-current`, the reload and the pop-up, and sign-out with the back-forward cache. They are REQ-011's acceptance scenarios "Keyboard and screen reader" and "On a phone the panel fills the screen", and only a browser can measure them. Without them UI is 12 of 136 (9%). Those 12 are each a wiring or screen check with its logic below it (see *Where the cases went*).

**The shape is API-heavy (52%)** because the feature is mostly a server contract: security rules, triggers that write and delete notifications, deterministic ids, and the live listeners. The rules REQ-011 states as rules (badge text, label above 9, the 30-item limit and the note, "Today" in Manila, the 12-month boundary, the catalogue text and its fallback, routes and the view switch, the "linked at submission" boundary) are all at Unit.

### Status rules applied

- **Planned (134)**, including the rows below that carry a note.
- **Blocked (5):**
  - C9: REQ-046 is a draft (bill corrected).
  - J5, J6, J9, J10: DEF-001 is open (no viewport meta, so the phone layout never applies). The cases already carry the DEF-001 tag.
- **NG-n part held (3):** automated now without the held part.
  - C12: NG-1 (whether the three free-text fields are screened for phone numbers).
  - D12: NG-4 (which variant a re-linked submitter gets). The answer-independent half runs: one notice per event, never both variants.
  - I7: NG-3 (the Feb 29 run's boundary). The Mar 1, 2028 run and "nothing errors" are asserted.
- **Provisional (15):** the case's own tag, *Provisional — SA-001 follow-up*. A6, A13, A16, C12, C13, C24, C27, E3, F2, F4, G1, H2, H3, L1, L2. SA-001 r3 Final still has no deterministic ids, bounded listeners, removal trigger, route allow-list or announcement audit trigger.
- **Pending DPO, not blocking (6):** C5, C10, C12, C24 (free text in notifications) and I1, I2 (12-month retention), from the plan's "Cases that hinge" DPO row. They run as written and are re-checked if the DPO changes the rule (TC-09's convention). The plan doesn't tag them on the cases; see finding 4.
- **Writer REQ-NNN (not a status):** until each writer is built, the case seeds the notification through `notify()` in the emulator, as the plan's tag says. Writers' rows are not blocked on build order.
- **No `exclusive` case.** No case carries `**Lane:** exclusive`. B11 deliberately asserts only named fixtures (default lane), and no case asserts an app-wide count.

### Where the cases went, and why

- **Unit (39).** Rules that are plain functions:
  - **badge and label:** 0, 2, 9, 10, 14 unread (A1, A2, A10, A11);
  - **item times in Manila:** "Today · 9:14 AM" and the midnight switch (B3, B4), two zones;
  - **the 12-month boundary:** same Manila date kept, the UTC trap, a minute before, year end, Feb 29 (I2, I4–I7), two zones;
  - **the catalogue renderer:** the "no paid / received / sent to your email" sweep over every row (C11), text built from the code so a wording fix reaches stored items (C13), the fallback text (C14), the error report holding the code only (C32);
  - **the "linked at submission" boundary:** 1 s before, equal, 1 s after (D11);
  - **routes and the view switch:** each event's route per role (E4), route codes carrying no source id so a decided payment can't be stale (E6), household view → staff for staff items (E9, E12), the board's void route with its Payments filter (E11);
  - **`notify()` refusing a URL, `javascript:` or an unknown route before anything is written** (E3), behind an injected write port;
  - **the panel model:** the 30 newest and the note only when a 31st exists (B1, B2, B12), unread and read markers (B5, A5), skeleton never the empty message while loading (B7), the error state with "Try again" never the empty message (B8), the offline line (B10; the case's own tag says the SDK's detection isn't asserted beyond the copy);
  - **the bell controller:** pressing a read item writes nothing (A6), "Mark all read" with nothing unread writes nothing (A7), the bell's query has no view filter (D9), pressing marks read and then hands the route to the router (E5; the no-access page is TC-02's router guard), unknown event with an unknown or known route (E14, E15), the panel starts closed (K3), the two query shapes with limits 10 and 31 and the list listener starting on open and stopping on close (L1, L2).
- **API (71).** What the rules, triggers and listeners decide:
  - **privacy and writes:** F1–F8, D2 (reading one copy leaves the other unread), D7 (a removed staff member still reads her old ones);
  - **every catalogue event's recipients, stored parameters and route code:** C1–C10, C15–C27, C29, C33, B11, D1, D3–D6, D8, D10, D13. The exact text is asserted by passing the stored code and parameters to the shared renderer inside the same test; there is no separate UI text check;
  - **"Your balance is updated" is true when the notification exists** (C30, C31): the household's totals are already changed in the same transaction. Asserted on the data, not by reading the screen's balance (the Dues screen is TC-09's);
  - **contact details never in parameters** (C12);
  - **no duplicates:** H1–H7, A12 (two concurrent "Mark all read"), H3 (a second `notify()` must not reset `readAt`);
  - **the live listeners:** A13 (501 unread, batches of 500), A14 (a second client's count drops), A15 and A16 (the limit-10 listener across 10 → 9 and 11 → 10), B13 (the 31st arriving on the limit-31 listener);
  - **removal clean-up:** G1–G5, G7, and G6 on staging;
  - **retention job:** I1, I3, with an injected "now", on a host in UTC and in Asia/Manila;
  - **a deleted announcement's alert is kept** (E13).
- **API (staging) (1).** G6: 600 notifications deleted in batches. The emulator ignores composite indexes, and the clean-up query (`recipientUid`, `householdId`) needs one. The "within a minute" time is recorded on real infrastructure. The suite creates and deletes its own 600 documents on `hoa-portal-staging`.
- **UI (26).** What only the browser shows, plus one screen check per result:
  - **wiring:** pressing an item marks it read and lowers the count (A3); "Mark all read" (A4);
  - **screen checks:** the live count without a reload (A9, REQ-011's acceptance scenario); the empty panel (B6); a failing notifications query leaves the rest of the page working (B9, which also shows the error state);
  - **contrast and a number, not colour** (A8, an axe check);
  - **free text shown as plain text, no script run** (C28). Escaping happens in the DOM template, so only a browser proves it;
  - **navigation:** pressing opens Dues & Payments, the panel closes and the menu highlights it (E1); a hostile stored link opens no other site, tab or window (E2: the template could bind a link as an `href`, which a Unit test of the resolver wouldn't catch); Back (E7); the view switch on screen (E8); the board's Activity log opening filtered (E10);
  - **the top bar and the pop-up:** K1, K2, K4, K5;
  - **accessibility and phone layout:** J1–J10 (J4, J5, J6, J9, J10 in `mobile`).
- **Manual (3).** X1–X3 are time-boxed exploratory charters. X2 needs a real phone with TalkBack or VoiceOver.

**Two time zones (Asia/Manila and UTC):** B3, B4, I2, I4, I5, I6, I7 (Unit: the module runs under `TZ=Asia/Manila` and `TZ=UTC`, with "now" passed in), and I1, I3 (API: the job run with an injected "now", on a host set to each zone). No case depends on today's real date.

### Legend

| Layer | Meaning here | Owner |
|---|---|---|
| **Unit** | Vitest on a plain module (no DOM, no Firebase, no network, no clock read inside): badge text, item times, the retention boundary, the catalogue renderer, the "linked at submission" variant, routes and the view switch, `notify()`'s input check, the panel model, the bell controller behind injected ports | Dev writes, QE reviews |
| **API** | The Auth, Firestore and Functions emulators, called directly: `@firebase/rules-unit-testing` for rules; the web SDK in Node for listeners; Admin SDK seeding and reads of the function-only `notifications` collection; writer functions or `notify()` to create notifications. No browser | QE |
| **API (staging)** | The same kind of test on `hoa-portal-staging`, because it needs a composite index or real infrastructure timing (G6) | QE |
| **UI** | Playwright against the emulator-backed app: what only a browser shows, plus the wiring from a click to a write. *(mobile)* rows run in the `mobile` project at 375 px | QE |
| **Journey** | One end-to-end happy path per critical flow. None in TC-11 | QE |
| **Manual** | Exploratory charters and a real phone with a screen reader | QE |

| Status or tag | Meaning |
|---|---|
| **Planned** | Will be automated as written once the app exists |
| **Blocked: …** | Can't run until the named item is resolved (REQ-046 draft; DEF-001 open) |
| **NG-n part held** | Automated now without the part NG-n decides |
| *provisional* | Rests on a REQ-011 design detail SA-001 Final doesn't carry yet; re-check when SA-001 absorbs it |
| **Pending DPO (not blocking)** | Runs as written; re-check if the DPO changes the free-text or retention rule |
| **two zones** | Runs under Asia/Manila and UTC |
| **one test with …** | Same-layer duplicate, run as one test reporting every id |

**Notifications are never sent outside the app.** Nothing in TC-11 sends email or SMS. Writers not yet built are replaced by `notify()` calls in the emulator.

### Unit scenarios for Dev

Dev writes these with the feature; QE reviews them against this list. Paths are anticipated from SA-001 r3 §9 (`shared/domain/`, `functions/src/`, `web/src/features/`). **Mutation check:** each module must catch at least 85% of deliberate breaks. The breaks listed are the ones QE will try first.

| Module (anticipated) | Cases | Seam it needs | Mutation check: breaks that must fail a test | Two zones |
|---|---|---|---|---|
| `shared/domain/notificationBadge.js` | A1, A2, A10 (+A11) | `badgeFor(unreadCount)` → `{ text, ariaLabel }`; the count comes from the limit-10 listener, so 10 means "more than 9" | `> 9` ↔ `>= 9`; "9+" at 9; label "10 unread"; badge shown at 0; singular/plural swapped | No |
| `shared/domain/notificationTime.js` (on `dates.js`) | B3, B4 | `formatNotificationTime(createdAt, now)`: Manila calendar date, never the host's | compare in UTC or host time; "Today" for yesterday 23:50; 12-hour clock off by one; month name off by one | **Yes** |
| `shared/domain/notificationRetention.js` (on `dates.js`) | I2, I4, I5, I6, I7 | `retentionCutoff(now)` → start of (Manila today − 12 months); `isPastRetention(createdAt, cutoff)` | `<` ↔ `<=`; UTC day instead of Manila day; 11 or 13 months; year not rolled at Jan 1; Feb 29 throws | **Yes** |
| `shared/domain/notificationCatalogue.js` | C11, C13, C14, C32 | `renderNotification({ eventCode, params }, { reportUnknown })` → text; the error reporter is injected. **Imported by the API tests** to assert each writer's exact text | a row's wording drifts; "paid" in the statement text; unknown code renders blank or the raw code; the report carries parameters | No |
| `shared/domain/notificationAudience.js` | D11 | `paymentNoticeVariant({ linkedAt, submittedAt, isSubmitter })` → `full` or `madeBefore`, and which events each variant receives. **Shared by the REQ-012, REQ-013 and REQ-014 writers.** NG-4 decides whether `isSubmitter` beats a later `linkedAt` | `>` ↔ `>=` (equal must be full); `isSubmitter` ignored; `madeBefore` members given "Receipt ready" or a rejection | No |
| `shared/domain/notificationRoutes.js` | E4, E6, E9, E11, E12 | `ROUTES` allow-list; `routeFor(eventCode, recipientRole)`; `resolveTarget({ link, householdId, currentView, roles })` → `{ view, route, filter }` or `null`. **The same allow-list as `notify()`** | a URL accepted; board given `settings` instead of `activityLog`; filter dropped; `householdId` null not switching to the staff view | No |
| `functions/src/notify/notify.js` (input check) | E3 | `notify(port, input)` refuses an unknown route or event before calling the injected write port; builds `{eventCode}_{sourceId}_{uid}` | check removed; check after the write; `javascript:` accepted | No |
| `web/src/features/notifications/panel-model.js` | B1 (+B12), B2, B5 (+A5), B7, B8, B10 | `panelModel({ docs, loading, error, offline })` → items (at most 30, newest first), `showLimitNote` (docs > 30), state, unread marker | note at 30; 31 items shown; empty while loading; empty on error; "Unread" text kept on read items | No |
| `web/src/features/notifications/bell-controller.js` | A6, A7, D9, E5, E14, E15, K3, L1, L2 | Injected data port (listeners, `markRead`, `markAllRead`) and navigator; query-spec builders exposing `where`, `orderBy` and `limit` | write on a read item; `markAllRead` call with nothing unread; query filtered by view; limit 10 or 31 changed; list listener left running after close; navigation for an unknown route | No |

**If the renderer, the routes or the panel model live inside the bell component**, C11, C13, C14, C32, E4, E6, E9, E11, E12 and the panel-model cases move up to UI (about +17 UI, to about 32%). That would be a design finding for Dev and Sol Arch, not a reason to test higher.

### Locator contract (asked of Dev)

TC-01's and TC-02's top-bar, menu and view-switch hooks still apply.

| Screen | Element | Hook |
|---|---|---|
| Top bar (every page) | Bell button | `data-action="open-notifications"`, `data-testid="notif-bell"` (carries `aria-label` and `aria-expanded`) |
| | Badge | `data-testid="notif-badge"` (absent at 0) |
| Panel (11B–11D) | Panel | `data-testid="notif-panel"` with `data-variant="dropdown \| dialog"` |
| | Heading, Close | `data-testid="notif-panel-heading"`; `data-action="close-notifications"` |
| | Item | `data-testid="notif-item"` with `data-notification-id` and `data-unread="true \| false"`; inside it `data-testid="notif-text"`, `notif-time`, `notif-unread` (the screen-reader "Unread") |
| | Mark all read | `data-action="mark-all-read"` |
| | States | `data-testid="notif-limit-note"`, `notif-empty`, `notif-skeleton` (one per row), `notif-error` with `data-action="retry-notifications"`, `notif-offline` |
| View switch (staff who are homeowners) | Switch and selected view | TC-02's hook, with `data-view="staff \| household"` on the selected option |
| Activity log (TC-06) | Applied type filter | TC-06's filter hook, with `data-type` on the applied filter |
| Every page | The 375 px menu button, the important pop-up | Existing hooks (`navigation.spec.js`; TC-17's pop-up) |
| Test-only | Forcing the notifications query to fail (B9) | An emulator-only switch or a rules variant, named by Dev; never in a production build |

### Spec files

**New (planned, none written yet).** API specs in `tests/specs/api/`, the staging spec in `tests/specs/staging/`, UI specs in `tests/specs/ui/`.

| File | Layer | Cases |
|---|---|---|
| `api/notifications-rules.spec.js` | API | F1–F8, D2, D7 |
| `api/notifications-listeners.spec.js` | API | A12, A13, A14, A15, A16, B13 |
| `api/notify-household-events.spec.js` | API | C1 (+D1), C4, C5, C6, C9 (blocked), C10, C15, C16, C17, C18, C30, C31, C33, D8, D12, H4, H6 |
| `api/notify-staff-events.spec.js` | API | C2, C3 (+D3, D4), C7, C8, C19, C20, C21, C22, C23, D5, D6, D10, H5 |
| `api/notify-announcement-alerts.spec.js` | API | B11, C24, C25, C26, C27, C29, D13, E13, H7 |
| `api/notify-integrity.spec.js` | API | C12, H1, H2, H3 (reads the ids and parameters its own writes created) |
| `api/notifications-member-cleanup.spec.js` | API | G1, G2, G3, G4, G5, G7 |
| `api/notifications-retention.spec.js` | API | I1, I3 (run twice: host `TZ=UTC` and `TZ=Asia/Manila`) |
| `staging/notifications-cleanup-batch.staging.spec.js` | API (staging) | G6 |
| `ui/bell-panel.spec.js` | UI | A3, A4, A8, A9, B6, B9, C28 |
| `ui/bell-navigation.spec.js` | UI | E1, E2, E7, E8, E10, K1, K2, K4, K5 |
| `ui/bell-accessibility.spec.js` | UI | J1, J2, J3, J7, J8 |
| `ui/bell-phone.spec.js` | UI (`mobile`) | J4, J5, J6, J9, J10 (the last four blocked on DEF-001) |

Every spec writes only its own `Automation`-prefixed or seeded data on the emulator (or staging, for G6) and asserts on its own fixtures, so each is `parallel-safe`. None asserts an app-wide count.

**Smoke.** Two new rows in `smoke.spec.js`, both read-only: `SMK-bell-roles` (plan item 1) and `SMK-bell-unread` (plan item 2, a persistent fixture homeowner with one unread notification; no item is pressed). On staging, `SMK-bell-unread` also proves the composite index for the limit-10 listener, which the emulator doesn't check.

**Changed (when the real app exists):** `navigation.spec.js` re-runs NAV-03, NAV-05, NAV-06, NAV-07 and NAV-08 with the bell in the top bar (the plan's regression list). Support: Admin SDK helpers that seed notifications through `notify()` with a chosen `createdAt`; an injected "now" for the retention job; trigger-retry injection (G5, H6, H7); an error-monitoring stub (C32); fixtures U-BULK, U-OLD, PAY-P1, PAY-A1, U-CARLO-3, S-ADMIN-2, S-ADMIN-TREAS, ANN-1, ANN-100 and ANN-HTML in `.env.example` (names only).

### Automation order (highest consequence first)

1. **Harness:** environment guard, emulator seed, `notify()` seeding helpers with a chosen `createdAt`, an injected "now", trigger-retry injection, fixtures and signed-in accounts.
2. **Privacy and hostile content:** F1–F8, D2, D7; C28 and E2 (UI).
3. **Later-joined owners and removal:** C15–C18, D12, C30, C31; G1–G5, G7, G3; D6, D8, D10, D13; G6 on staging.
4. **No duplicates:** H1–H7, A12.
5. **Unit domain (Dev, with the feature):** audience variant, routes and `notify()`'s check, catalogue renderer, retention, time, badge, panel model, bell controller.
6. **Catalogue writers, as each writer REQ lands** (seeded through `notify()` until then): C1–C8, C10, C19–C27, C29, C33, B11, D1, D3–D5, C12, E13.
7. **Listeners and retention:** A13–A16, B13, I1, I3.
8. **UI wiring and screen checks:** A3, A4, A9, B6, B9, E1, E8, E10, K1, K5, then E7, K2, K4, A8, J1–J3, J7, J8; smoke rows.
9. **Phone layout, once DEF-001 is fixed:** J4–J6, J9, J10.
10. **Manual:** X1–X3.
11. **C9, once REQ-046 is approved.**

### Implementation status

2026-12-07: **nothing automated.** Development is on hold (no Dev builds until the owner closes the client deal), and the real app doesn't exist (`main` holds only the mock-ups). Every row is **Planned** or **Blocked** on the item it names.

### Findings for QA

These are QE's reading of v1.1, for QA to accept or reject. QE changed no case beyond its Layer.

1. **C24 is listed under NG-1 in "Cases that hinge", but it has no NG part.** It asserts the alert's text and route, nothing NG-1 decides (screening the title for phone numbers). QE plans it as Planned (Pending DPO, *provisional*). Either add an NG-1 *Don't assert*, or drop C24 from the NG-1 row.
2. **The "billing not run" reminder id is missing from H2 and C2.** TC-08 records Sol Arch's id `billrem_{period}_{yyyymm}_{uid}`, keyed by the reminder month (TC-08 NG-4). H2 lists `billstop_` but not `billrem_`. Suggest adding it to H2's examples. Its once-per-reminder-month proof stays with TC-08-H10 and H25.
3. **Same-layer duplicates, each run as one test reporting every id:** A10 and A11 (badge at 10); B1 and B12 (the limit note with more than 30); A5 and B5 (read and unread markers); C1 and D1 (each linked person's statement); C3, D3 and D4 (the payment-submitted recipients, admin office included).
4. **The DPO row isn't tagged on the cases.** C5, C10, C12, C24, I1 and I2 rest on the DPO's confirmation, per "Cases that hinge". QE treats them as Pending DPO, not blocking (TC-09's convention). Suggest tagging them on the cases, as TC-09 does.
5. **J4 has no DEF-001 tag,** but the phone dialog at 375 px depends on the phone layout applying, as J5, J6 and J9 do. QE leaves it Planned. Expect it to fail until DEF-001 is fixed, unless QA tags it.
6. **The Status row and the change log still say every case is `TBD — QE`.** That is QA's history text, so QE didn't edit it. Please refresh it at the next revision.
7. **The C-block's texts are asserted at API, through the shared renderer.** There is no browser check per event. The screen shows the rendered text for one event (E1, A3), and the no-markup rule is C28. If QA wants a screen check per catalogue row, that is 20+ UI cases, and QE advises against it.
8. **Moved below the browser, with the reason:**
   - B10: Unit, proving the offline state → copy. The SDK's detection and the reconnect delivery are the case's own stated assumption, and the same listener path as A14.
   - E5: Unit. The no-access page is TC-02's router guard.
   - E6: Unit. Route codes carry no source id, so they can't go stale. The Approvals list is TC-12's.
   - D5: API, on the data. The empty-panel screen is B6.
   - C30, C31: API. The household totals change in the same transaction as the notification. The Dues screen's figure is TC-09's.
9. **Writer overlaps.** 30-odd C, D and H cases are also cases in TC-07, TC-08, TC-10, TC-12, TC-13, TC-14 and TC-16 (listed in the coverage map's Overlaps). QE recommends that the producing plan owns "this event writes this notification", and TC-11 keeps the list, count, read, routing, rendering, rules, clean-up and retention. The TC-11 row then becomes a cross-reference once the producer's row is triaged.

### For Sol Arch (and Dev)

- **15 cases wait on an SA-001 follow-up** for REQ-011's Sol Arch additions: deterministic ids `{eventCode}_{sourceId}_{uid}`; the limit-10 and limit-31 listeners; the `onDocumentDeleted('members/{id}')` clean-up trigger; the route allow-list; and the REQ-016 audit trigger that writes `annpost_`. G1, C24 and F4 carry the P1s.
- **`shared/domain/` needs six notification modules** (`notificationBadge`, `notificationTime`, `notificationRetention`, `notificationCatalogue`, `notificationAudience`, `notificationRoutes`; see the Unit table). Two of them must be **shared by functions and web**:
  - `notificationRoutes`: one allow-list for `notify()` and the bell's resolver (E3, E4);
  - `notificationAudience`: one "linked at submission" rule for the REQ-012, REQ-013 and REQ-014 writers (D11; NG-4 decides the re-linked submitter).

  If either is copied into each function, D11 and E3 can only be proven per writer, at API.
- **No clock read inside** (TD-005): `notificationTime` and `notificationRetention` take "now"; the daily job and its tests inject it. Both modules run under Asia/Manila and UTC.
- **Composite indexes.** `firestore.indexes.json` needs:
  - (`recipientUid`, `readAt`, `createdAt` desc) for the count;
  - (`recipientUid`, `createdAt` desc) for the list;
  - (`recipientUid`, `householdId`) for the clean-up.

  The emulator ignores them. They are proven on staging by `SMK-bell-unread`, a panel open in smoke, and G6.
- **`notify()` must create if absent, inside the writer's transaction** (H3: a retry never resets `readAt` or `createdAt`). A `notify()` failure fails the writer's whole change (TC-10-B6).
- **Test hooks, emulator only:** a way to force the notifications query to fail (B9); trigger-retry injection (G5, H6, H7); an injectable error reporter (C32).
- **DEF-001** (viewport meta) blocks J5, J6, J9 and J10. J4 likely too.
- **TD-004:** TC-11's UI share is 19% (26 of 136), with the J and K blocks as the written reason. Without them it is 9%.

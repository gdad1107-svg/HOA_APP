# TC-16: Post an announcement (v1.2)

| | |
|---|---|
| Enhancement / fix | Enhancement: new feature (staff post, edit and soft-delete announcements; homeowners see the newest live one as a dismissible banner and all live ones on an Announcements page). **v1.1 adds** (REQ-016 r5, r6): the staff list's banner end date, "Edited" in lists only, trimmed text checked by rules, the form clearing after a post and warning before a draft is lost, where the banner shows, deleted ones hidden from staff, activity-log sentences, the board menu, the banner and pop-up selection rule, the edit range for the banner date, edit-after-delete copy and last save wins, the `memberOf` backfill, "Show more" and load-failure copy, important announcements as the pop-up only, and owner decisions 6 (a) (edit lock after "Got it"), 7 (payment-account footer, staff alert) and 8 (b) (live banner) |
| Source | [REQ-016 Post an announcement](../requirements/REQ-016-post-an-announcement.md), **r7** (v1.2; approved by the owner 2026-12-13, "Approve all (Recommended)": R1-BLOCKED-CASES-PROPOSALS Q15 with Sol Arch's change, decision 9; Sol Arch review MF-9, should-fix 4). **v1.2 changes:** activity-log entries are plain sentences "{name} ({role}) posted / edited / deleted an announcement" that open nothing; the audit trigger runs its own transaction keyed by the event id, upserts `auditActors` (Person filter), falls back to `auditActors` or "Former staff member" when the actor's `staff` record is gone, never retries on missing data, and dates the entry by the announcement's own time. Before v1.2: **r6**. r4 was **approved** 2026-11-28 ("Approve all as shown"), Option A. r5 answers TC-16 G-1 to G-14 and TC-17 G-1, G-2 ([GAP-ANSWERS-TC-12-17](GAP-ANSWERS-TC-12-17.md)). r6 records owner decisions **6 (a), 7 (footer plus in-app alert to the other staff) and 8 (b)**, approved 2026-11-28 ("Approve all"). The **90-day** limit on "Show banner until" is written into the approved scenarios, the edit range and the selection rule, so it is approved; the open-question row only says the owner *may* change it (note to the BA at the end) |
| Version | **v1.2** (file name unchanged) |
| Depends on / precedent | [REQ-002](../requirements/REQ-002-roles-and-permissions.md) **r4** (admin and treasurer post; board read-only, R1 board menu now has "Announcements (read-only)"), [REQ-006](../requirements/REQ-006-activity-log.md) **r5** (type "Announcements" and its three sentences; trigger rule), [REQ-004](../requirements/REQ-004-invite-and-link.md) **r4** (`redeemInvite`, `removeMember` keep `memberOf`) and **r5** (`changeOwner` also writes `memberOf`), [REQ-011](../requirements/REQ-011-in-app-notifications.md) **r6** (catalogue row for the staff alert; decision 5: announcements aren't in homeowners' bells), [REQ-017](../requirements/REQ-017-important-announcement-on-sign-in.md) **r7** (Important tick, `reads`, `seenHouseholdCount`, live pop-up), [REQ-015](../requirements/REQ-015-homeowner-dashboard.md) r5 (dashboard card, shared fetch) |
| Sibling test documents | [TC-04](TC-04-invite-and-link-v1.md) v1.1 (Z-block writes `memberOf`; J9, J10 here read it), [TC-06](TC-06-activity-log-v1.md) (log page), [TC-11](TC-11-in-app-notifications-v1.md) (bell), [TC-15](TC-15-homeowner-dashboard-v1.md) (card), [TC-17](TC-17-important-announcement-on-sign-in-v1.md) (pop-up). Where a sibling owns a behaviour, this document points to it |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (Open: the banner, its footer and the form must work at 375 px, TC-16-M3, TC-16-N7). No other defect in the area |
| App version | **Anticipated.** No application code exists. Approved UX: screens 16A–16F of [req-012-017-mockup.html](../mockups/req-012-017-mockup.html). The mock-up's `FORMS.announce` fan-out (one notification per household) and hard delete (line 1408) are **not** expected. The mock-up doesn't show the footer, the staff list's "Banner until", the leave confirm or the edit lock: this plan follows REQ-016 r6's copy of record |
| Source files / functions touched (anticipated) | Staff Announcements page, form and edit; homeowner Announcements page ("Show more announcements", load failure); banner component on every homeowner page (with footer); shared announcement fetch, now a **live listener** for banner and pop-up (REQ-015 card, REQ-017 pop-up); audit trigger `onDocumentWritten(announcements/{id})`, which also writes the staff alert `notifications/annpost_{id}_{uid}`; Firestore rules for `announcements` (trimmed length, edit lock on `important` and `seenHouseholdCount`), `announcements/{id}/reads/{uid}`, `memberOf/{uid}`; the one-off `memberOf` backfill script and its release check; indexes; shared confirm dialog (delete, leave with a draft) |
| Architecture | [SA-001](../architecture/SA-001-hoa-portal-firebase-architecture.md) r3 **Final** (§3 client write, no fan-out; §4.2; §4.4 items 8, 11, 12; §8.2). Re-checked for v1.1: SA-001 still carries **none** of `memberOf/{uid}` (its member check is `members/{hh}_{uid}`), the actor fields `editedBy` / `deletedBy`, the "read by id after an error" guard, the live banner listener (decision 8), or the staff-alert trigger. Cases asserting them say **Provisional — not yet in SA-001: {item}**. REQ-016's open questions leave two items to Sol Arch: the selection query's shape and the rules' `trim()`; cases that depend on them say **Provisional — Sol Arch to confirm: {item}**. Cases asserting the selection **rule** are not provisional (the rule holds whatever the query shape) |
| Environment | **Firebase Emulator Suite or `hoa-portal-staging` only. Never production.** Staging posts never reach production (separate projects). Offline cases need network control in the browser; banner-end cases need the browser clock; live-banner cases need two sessions at once; the backfill cases need data in the pre-S3 shape and admin SDK access (Staging note). Both brands |
| Author / date | QA, 2026-11-28 (v1); QA, 2026-11-29 (v1.1); QA, 2026-12-13 (v1.2, R1 re-alignment) |
| Status | **v1.2 approved by the owner, 2026-12-13 ("Approve, send gaps"), R1 re-alignment.** Ready for QE triage of the new and rewritten cases (Layer `TBD — QE`); the new BA gaps are sent to the BA and are not decided by this approval See "Re-alignment (2026-12-13)" near the end. Before: **v1.1 approved** by the owner, 2026-12-07 ("Approve all six"). Drafted by QA 2026-11-29; peer review (and Sol Arch review for TC-12 to TC-14) applied 2026-12-07. Ready for QE triage; the NG-n gaps are not decided by this approval. History: v1 (against REQ-016 r4) was approved by the owner, 2026-11-28 ("Approve, send gaps"); not yet QE-triaged. |

**Tags used on cases**

- **Provisional — not yet in SA-001: {item}** (v1.1): asserts a REQ-016 design detail SA-001 Final doesn't carry yet (`memberOf`, actor fields, retry guard, live listener, staff-alert trigger). Re-check when SA-001 takes the follow-up. (v1's broader *Provisional — SA-001 follow-up* is replaced; see the change log.)
- **Provisional — Sol Arch to confirm: {item}** (v1.1): depends on an item REQ-016 leaves to Sol Arch (rules `trim()`, listener read cost).
- **Assumption — offline SDK**: the Firestore web SDK queues writes offline and loses them when the tab closes (Sol Arch, to be confirmed by Dev with an emulator test, CS-12). Cases assert what the screen says, not what the SDK does internally.
- **NG-n** (v1.1): one named part of the expected result depends on a new gap for the BA (listed at the end). Everything else in the case is runnable.
- **Staging note**: browser clock, network control, two sessions, admin SDK, data in the old shape.
- **Two time zones** (v1.1, owner standard 2026-11-30): every date-dependent case (banner end, Manila midnight, the 90-day ranges, "Edited {date}", the default date) runs with a **seeded clock**, never today's real date, and in **at least two device time zones: Asia/Manila (UTC+8) and UTC**; where a case names a third (e.g. America/Los_Angeles), run it too. The expected result is always in Manila dates. A case below that says "Staging note: browser clock" carries this rule.
- **Each scenario once** (owner standard): where another case or sibling document already proves a behaviour, the case says "Cross-reference" and asserts only its own part.
- **Retired in v1.1**: kept for the record with the reason; the id is never reused.
- v1's **Blocked — decision 6 / 7 / 90-day limit** and **Gap G-n** tags are gone: every one is answered (see the change log).

---

## Roles and what crosses between them

| Role | In this feature |
|---|---|
| **Admin office staff** (`admin`) | Posts, edits, deletes; gets the staff alert when someone else posts (v1.1) |
| **Treasurer** (`treasurer`) | Posts, edits, deletes (same as admin); gets the staff alert when someone else posts (v1.1) |
| **Board** (`board`) | Reads every **live** announcement from the menu "Announcements (read-only)" (v1.1: REQ-002 r4); deleted ones are not listed; no post, edit or delete; no staff alert |
| **Homeowner** (member of a household, via `memberOf/{uid}`) | Reads live announcements: banner (non-important only), pop-up (important, TC-17), list, dashboard card, each with the payment-account footer; dismisses the banner for themselves |
| **Signed-in person with no household**, **guard**, **signed out** | Denied |
| **Staff who is also a homeowner** | Staff controls and no banner in the staff view; banner in "My household" |

### Test fixtures (invented; QE maps them to `.env`)

| Account | Who | Notes |
|---|---|---|
| S-ADMIN | ZZ Paolo Aquino, zz.admin1@example.test | `admin`, no household |
| S-ADMIN-2 | ZZ Second Admin | `admin`, for two-session cases |
| S-TREAS | ZZ Liza Santos | `treasurer`, no household |
| S-TREAS-2 (v1.1) | ZZ Second Treasurer | `treasurer`, no household; receives alerts when S-TREAS posts |
| S-TREAS-HO | Treasurer, member of HH-T (Blk 9 Lot 3) | "My household" view |
| S-BOARD | ZZ Rosa Board | `board` |
| S-GUARD | guard | — |
| U-JUAN, U-ELENA | Members of HH-B "ZZ Test Household B" (Blk 4 Lot 12) | Same household, two people |
| U-MARIA | Member of HH-M (Blk 5 Lot 1) | Other household |
| U-ANA | Member of HH-A, removed during J9 | — |
| U-DINA | ZZ Dina Stranger, signed in, no household, no role | — |
| U-OLD (v1.1) | ZZ Oscar Legacy, member of HH-OLD "ZZ Test Household Old" (Blk 2 Lot 8) | Linked before S3 (pre-`memberOf` shape) |
| U-TWO (v1.1) | ZZ Tess Double, member of HH-B and HH-M | Linked to two households before S3 |

Announcement texts are invented, prefixed "ZZ" (for example "ZZ Christmas party sign-ups are open"). Never paste real resident names, balances, account numbers or phone numbers into a test announcement. "Today" is **local Manila today**; the REQ's dates (Nov 28, Dec 5, Dec 12, 2026; Feb 26, Mar 1, 2027) show the arithmetic.

### Round-trip register

| # | Field / status | Written where, by whom | Read back where, by whom | Cases |
|---|---|---|---|---|
| 1 | `title`, `message` (saved trimmed, v1.1) | Staff form (admin, treasurer) | Homeowner banner, Announcements page, dashboard card (REQ-015), pop-up (REQ-017); staff list; board list. **(v1.1)** Title only: the other staff's bell (staff alert) | A1, A3, A4, B14, F1, N2, N14 |
| 2 | `bannerUntil` (`YYYY-MM-DD`, Manila) | Staff form ("Show banner until", default today + 14; on edit, today to posting + 90) | Homeowner banner shows until the end of that date. **(v1.1)** Staff list "Banner until {date}" / "Banner ended" (G-1 answered) | A6, A12, C6, C10, G4, G5 |
| 3 | `status = live` | Create | Homeowner queries (`live` only); staff list (live only, v1.1) | J6, H7 |
| 4 | `status = deleted`, `deletedAt`, `deletedBy` | Staff "Delete" (soft) | Homeowners: gone from banner (**live, within seconds**, v1.1), list and card. **(v1.1)** Staff and board: not listed (G-6 answered); the record is the activity log "{name} deleted an announcement" | H3, H4, H5, H7, H10, H14 |
| 5 | `postedAt`, `postedBy` | Create (server time, the signed-in person) | List and banner "{date}"; audit actor; the retry guard; **(v1.1)** "{name}" in the staff alert; edit range (posting + 90) | A7, D2, G5, N2 |
| 6 | `editedAt`, `editedBy` | Staff "Edit" | **(v1.1)** Homeowner list and staff list "Edited {date}"; the banner shows the posting date only (G-2 answered); audit actor | G1, G12, G22, G23 |
| 7 | `important` | Create only (REQ-017) | Pop-up (TC-17); staff pill "Pop-up on sign-in" (A13). **(v1.1)** Never the banner; drives the edit lock | A10, A13, F15, F16, G8, G9 |
| 8 | `seenHouseholdCount` | Trigger only (REQ-017) | Staff count (TC-17). **(v1.1)** Decision 6 (a): above 0 locks title and message | G8, G16, G18, G20 |
| 9 | `reads/{uid}.dismissedAt` | Homeowner pressing × (their own document) | Their own banner selection, on every device | F2, F3, F10, F20 |
| 10 | `memberOf/{uid}.householdIds` | `redeemInvite`, `removeMember`, `changeOwner` (REQ-004); **(v1.1)** one-off backfill script before the rules deploy | Rules: who may read announcements; release check (count) | J5, J9, J10, J12, J13, J14, J15 |
| 11 | `auditLog` `announcement.posted` / `edited` / `deleted` (**v1.2:** id = the trigger's event id; `at` = the announcement's `postedAt` / `editedAt` / `deletedAt`; actor from `staff/{uid}`, else `auditActors/{uid}`, else "Former staff member") | Trigger, in its own transaction (REQ-006 r6 exception) | **(v1.1)** Board, treasurer, admin office: Activity log type "Announcements", **(v1.2)** "{name} ({role}) posted / edited / deleted an announcement", a plain sentence that opens nothing (Q15 (b)) | A5, A15, A16, G10, G22, H4, H14, P3, P8, P10; the actor fallback and dating are TC-06-M10 to M12 (v1.2 review: P5, P6, P7, P9 retired to them) |
| 11a | **`auditActors/{uid}`** (v1.2, Q15 (d)): upserted by the same trigger; `lastAt` only moves forward | Trigger | Board, treasurer, admin office: the Activity log's Person filter lists the poster | A17, P10 |
| 12 | **(v1.1)** Payment-account footer | Not stored: drawn by the portal (decision 7) | Every homeowner: banner, list, dashboard card, pop-up | N1, N3, N4, N5, N6 |
| 13 | **(v1.1)** Staff alert `notifications/annpost_{announcementId}_{uid}` | Audit trigger on `announcement.posted` | Each **other** admin and treasurer: bell, opens Announcements. Not the poster, board, guards or homeowners | N2, N9–N14 |
| 14 | **(v1.1)** Live banner and pop-up results (decision 8 (b)) | Staff edit or delete | Signed-in homeowners' open banner, within seconds, without a reload | G21, H10, H12 |

No read-back cell is empty. Row 4's list and card update on the next load, not live. That is deliberate under decision 8 (b); whether the delete confirm's copy needs qualifying is NG-10.

### Status enumeration: actions by announcement state (v1.1)

| State ↓ / action → | Edit title, message | Edit banner end | Delete | Homeowner read | Staff read | Banner |
|---|---|---|---|---|---|---|
| **live**, normal, banner end today or later | Allowed (G1) | Today to posting + 90 (G5, G13–G15) | Allowed, confirmed (H3) | Yes | Yes, "Banner until {date}" (A12) | Yes, unless dismissed (F1) |
| **live**, normal, banner end passed, posted ≤ 90 days ago | Allowed | Today to posting + 90, which brings the banner back (G4) | Allowed | Yes, list only | Yes, "Banner ended" (C10) | No (C6) |
| **live**, normal, posted more than 90 days ago | Allowed? **NG-3** (G24) | No valid date exists (**NG-3**) | Allowed | Yes, list only | Yes, "Banner ended" | No |
| **live**, important, `seenHouseholdCount == 0` | Allowed (G18) | Allowed | Allowed | Yes (pop-up, list) | Yes, pill | **Never** (F15, F16) |
| **live**, important, `seenHouseholdCount > 0` | **Refused**: "Post a correction instead" (G8); rules refuse (G16) | Allowed (G17) | Allowed | Yes | Yes, pill | **Never** |
| **deleted** | **Refused** by rules; "This announcement was deleted, so your changes weren't saved." (G6, H8) | Refused (G6) | **Refused** / no change (H9) | **Refused** (J7) | **Not listed** (H7); log entry (H14) | No; removed from open sessions within seconds (H10) |
| (hard delete, any state) | — | — | **Refused** by rules (H6) | — | — | — |
| (v1.1) **deleted → live (revive)**, any write | — | — | **Refused** by rules (H8, G6) | — | — | — |
| (v1.1) **live → deleted with a wrong actor, a client `deletedAt` or other fields changed** | — | — | **Refused** by rules (H16) | — | — | — |

Impossible transitions (each refused by rules): live → removed (hard delete, H6); deleted → live (revive, H8); deleted → deleted again with a new actor (H9); live → deleted not by the signed-in person, not at server time, or with other edits in the same write (H16).

Copy cross-check: the delete confirm promises "Homeowners will no longer see it": true for the banner and pop-up (live), for the list and card only on the next load (deliberate under decision 8 (b); copy question NG-10). The toast "Homeowners see it the next time they open the portal" is an understatement under decision 8 (a new post may appear sooner); not a false promise (F12).

---

## Test plan

### 1. Smoke

The mock-up smoke pass opens an admin "Announcements" screen and the homeowner one, against mock-up data. **Smoke additions for QE** (v1.1 changes marked):

1. **Staff Announcements** (admin and treasurer) shows the "Post an announcement" form (Title, Message, Show banner until, Important tick, "Post to all homeowners") and the list, each item with **"Banner until {date}" or "Banner ended"** (v1.1).
2. A homeowner with a live fixture announcement sees the **banner** at the top of the dashboard with "Dismiss announcement" and the **payment-account footer** (v1.1), and the **Announcements** page lists it.
3. A board member opens **Announcements (read-only)** from her menu and sees the list with **no** form, Edit or Delete (v1.1: G-8 answered, no longer pending).

### 2. Acceptance (REQ-016 r6)

| REQ-016 scenario | Cases |
|---|---|
| Post an announcement (**r7 changed**: the log reads "{name} (Admin office) posted an announcement") | A1–A5, A12, A14, A15 |
| **(v1.2, r7)** Announcement log entries are plain sentences (Q15 (b)) | A15, G22, H14 (each asserts "not a link"); cross-reference TC-06-M8 |
| **(v1.2, r7)** Someone who only posted announcements can be picked in the Person filter (Q15 (d)) | A17 (cross-reference TC-06-T8) |
| **(v1.2, r7)** A repeated trigger delivery writes one entry | P3, N12 |
| **(v1.2, r7)** The poster's role was removed before the trigger ran (MF-9) | TC-06-M10, M11 (keepers; P5, P6, P7 retired to them, v1.2 review PA-4) |
| Title and message are required | B1, B2 |
| Spaces alone are not a title (G-3) | B7, B13, B14 |
| Leaving with an unposted draft (G-4) | L4, L8, L12 |
| Pressing twice posts once | D1 |
| A retry after the post already saved | D2, D3 |
| The banner end date must be in range | C1, C3, C4, C5 |
| Line breaks and characters are kept as typed | E1, E2 |
| The newest live announcement is the banner | F1, F2 |
| The newest one is shown even when many are live (G-9) | F14, F9, F21 |
| Important announcements appear as the pop-up, not the banner (TC-17 G-1) | F15, F16 |
| Where the banner shows (G-5) | F6, F13, F18 |
| A homeowner dismisses the banner | F3, F4, F5 |
| The banner ends on its date | C6, C7 |
| Edit a typo | G1, G12, G2 |
| Changing the banner end date when editing (G-10) | G5, G13, G14, G15 |
| Editing an announcement someone else deleted (G-11) | G6 |
| Two staff edit at once (G-11) | G11 |
| Deleting asks first | H1, H2 |
| A deleted announcement disappears for homeowners but stays on record | H3, H4, H5, H7, H16 |
| Homeowners linked before this release still see announcements (G-13) | J13, J14 |
| Editing an important announcement after "Got it" (decision 6 (a)) | G8, G16, G17 |
| Every announcement carries the payment-account footer (decision 7) | N1, N3, N4, N5, N6 |
| The other staff are told of every post (decision 7) | N2, N9 |
| A deleted announcement disappears for people already signed in (decision 8 (b)) | H10, G21 |
| A signed-in person with no household can't read announcements | J5 |
| Homeowners can't post | J1 |
| Board members read only | J2, J3, L7 |
| Nothing posted yet | K1 |
| More than 20 announcements (G-14) | K3 |
| The list can't load (G-14) | K4, K6 |
| Posting while offline | D4, D5 |
| The server refuses the post | D7 |

Every r6 and r7 scenario has at least one case. No acceptance case carries an NG tag (v1.2: NG-2 closed). **(v1.2)** Not Gherkin but in r7 Data changes: a transient error is retried and still writes one entry (P8); a late delivery is dated by the announcement's time (TC-06-M12) and never moves `auditActors.lastAt` back (P10).

### 3. Regression

- **`memberOf/{uid}` and its backfill.** Written by REQ-004's `redeemInvite`, `removeMember` and `changeOwner`, and once by the backfill script before the rules deploy. If any writer misses it, homeowners silently see no announcements, or a removed owner keeps reading them. Re-run TC-04's Z-block, C-block (redeem), K-block (remove) and U-block (change of owner). The release check (J14) belongs in the S3 release run, in staging and production order.
- **Live banner and pop-up listener (decision 8).** New: one listener per session shared by the banner, the REQ-017 pop-up and, through the shared fetch, possibly the REQ-015 card. Risks: a listener left running after sign-out or removal (permission errors, cost), a deleted banner staying, the next banner not appearing. TC-17's live-pop-up cases, TC-15 E-block, P2 and P4 here.
- **Selection rule (none dropped past 10).** Replaces v1's query; any change to its shape moves the banner and the pop-up together. Re-run F-block and C-block here and TC-17's "more than 10 live" cases.
- **Staff alert (REQ-011 r6).** A new writer of `notifications` from the audit trigger. Re-run TC-11's bell count and list for staff, and check no homeowner ever gets an announcement notification (REQ-011 decision 5).
- **Activity log (REQ-006 r5).** New type "Announcements" in the filter. Re-run TC-06's type filter and sentence cases; the nightly missing-entry check now covers announcements. **(v1.2, REQ-006 r6)** Trigger-written entries are the one exception to "same transaction as the change"; the shared audit helper now also upserts `auditActors` and has an actor fallback. Re-run TC-06-M2 to M4, M8, T8 and the nightly-check cases; a helper change for this trigger must not change how callables write their entries.
- **(v1.2) Role removal (REQ-002 r5).** A staff member removed right after posting is the MF-9 path: TC-06-M10, M11 (v1.2 review: P5 to P7 retired to them) and TC-02's removal cases.
- **Board menu (REQ-002 r4).** Re-run TC-02's R1 board menu with "Announcements (read-only)".
- **Shared confirm dialog**, now also the leave-with-draft confirm ("Stay" first): TC-04 remove, TC-14 void and the delete confirm here. Backdrop and Escape stay per dialog.
- **Rendering rule (CS-10)** applies to the footer and to the bell (the title is a free-text parameter): TC-11 rendering.
- **Shared "Pay with QR" label**: the footer names it, so a rename on the dues screen (REQ-010, REQ-015) breaks the footer's instruction (N8).

**Existing specs and screens QE should re-run:** `smoke.spec.js` SMK-owner-announcements and SMK-admin-announcements (replace mock-up assumptions), `navigation.spec.js` NAV-03 (one `aria-current`), NAV-05 (important pop-up; see TC-17), NAV-06 (Escape on modals: delete and leave confirms), NAV-07/NAV-08 (375 px, DEF-001); TC-02, TC-04 (Z, C, K, U blocks), TC-06, TC-11, TC-15, TC-17.

**Not affected:** payments, receipts, voids, billing, invite slips and email, the guard app (guards get no announcements in R1).

### Known failure patterns, checked

| Pattern | Applies? | Cases |
|---|---|---|
| Copy promises what the code doesn't do | Yes: "Posted. Homeowners see it the next time they open the portal."; "Homeowners will no longer see it."; "Not posted yet…"; (v1.1) the footer's "Pay only through Pay with QR"; "Post a correction instead" | A3, F12, H3, H10, H13, D4, N6, N8, G8 |
| A value written for one role, never shown back | Yes: (v1.1) `bannerUntil` now shown to staff; edits; deleted ones via the log; the staff alert | Register rows 2, 4, 6, 11, 13 |
| Status-gated rule checked for one transition only | Yes: edit and delete on every state; (v1.1) edit lock at count 0 vs 1; trim and length on edit as well as create | Status enumeration; G18, G19, B17, G25 |
| Same concept, different word on another screen | Yes: "Announcement" never "post" or "news" as a noun; (v1.1) load-failure copy on the card vs the page (NG-5); "Pay with QR" in the footer | M6, N8, K4 |
| Dates computed in UTC where the user means local | **Yes**: **(v1.2)** a log entry dated by the trigger's run time instead of the announcement's (TC-06-M12; P10 for `lastAt`); banner end at Manila midnight; "today" for both ranges; staff list "Banner ended"; "Edited {date}"; (v1.1) a session left open across midnight | C2, C6, C7, C8, C11, C12, G15 |
| A derived figure doesn't refresh after a related write | Yes: banner after dismiss, edit, delete (now live); the next banner after a delete; staff list after an edit | F2, G21, H10, H12, G23, P1 |
| Zero and "not set" look the same | Yes: no announcements vs list failed to load; no banner vs banner dismissed; (v1.1) `seenHouseholdCount` 0 vs 1 | K1, K4, G18 |
| A write silently refused by security rules | **Yes**: homeowner, board, guard writes; rules-only fields; dismissals of others; (v1.1) blank-after-trim text; locked text | J-block, B10–B13, G9, G16, G25 |
| Double-tap / two devices create duplicates | Yes: double press, retry after error, two staff editing; (v1.1) a replayed trigger and the staff alert; **(v1.2)** a transient error retried | D1, D2, G11, N12, P3, P8 |
| Stale reference | Yes: edit of a deleted announcement; role removed mid-form; (v1.1) a household pressing "Got it" while the edit is open; **(v1.2)** the poster's `staff` record gone before the trigger runs | G6, D7, H8, G19; TC-06-M10, M11 (P5 to P7 retired to them) |
| Backdrop click loses work or leaves stale state | The form is a page; delete confirm; (v1.1) leave-with-draft confirm | H11, L5, L12 |
| A modal appearing mid-flow blocks the next action | REQ-017 pop-up covers important ones (TC-17); (v1.1) a banner removed live while focused | F6, M7 |
| Assumed SDK/network behaviour baked into a case | **Yes**: offline queueing; tab closed while queued; listener after reconnecting | D4–D6, F11, H15 (Assumption — offline SDK) |
| Data leaking across households or roles | Yes: no-household and guard denied; (v1.1) staff alert only to staff; listener stops on removal and sign-out | J4, J5, J9, J16, J17, N10 |

### Scenario list by mandatory type

- **Negative** (v1.2 adds: trigger with the actor's `staff` record missing, and with no `auditActors` either: TC-06-M10, M11, keepers after the v1.2 review): empty, blank-after-trim (v1.1) or over-length title and message on create and edit; past banner end on create and edit; homeowner, board, guard and no-household writes and reads; extra keys, wrong `postedBy`, client-set `postedAt`, `seenHouseholdCount` change; locked text edit (v1.1); edit or delete of a deleted one; hard delete; server refusal mid-form. B-block, C1, G14, G16, G25, J-block, G6, G9, H6–H9, D7.
- **Boundary** (v1.2 adds: a delivery arriving after a newer one for the same person, P10): title 100/101 (and 100 with surrounding spaces, v1.1), message 2,000/2,001; banner end today, today + 90, today + 91; on edit, posting + 90 and posting + 91 (v1.1); banner end 23:59:59 vs 00:00:00 Manila; Dec 31; posted exactly 90 days ago (v1.1); 10, 11 and 12 live announcements; list 20 vs 21 and 25; default today + 14 across month and year end; `seenHouseholdCount` 0 vs 1 (v1.1). B3–B6, B16, C2–C8, F9, F14, F17, F20, G13, G18, K3, K5, A6.
- **Usability** (v1.2: log entries read as plain sentences with the role in brackets, A15, G22, H14): labels, inline errors on blur and announced, counters, native date input, banner and footer wrap at 375 px with a 44 px ×, form works on a phone, success toast says when homeowners see it, privacy hint, plain text, (v1.1) form clears after posting, leave confirm with focus on "Stay", locked fields explained, focus kept when a banner leaves live, "Show more" doesn't move the page. M-block, A9, A14, E-block, K7.
- **Navigation** (v1.2: an announcement log entry opens nothing, so there is no route from the log to an announcement, A15): staff, homeowner and (v1.1) board menu entries; banner "All announcements"; draft kept within the page; (v1.1) leaving with a draft, Leave and Stay, closing the tab; after post, after delete; refresh; Back; staff alert opens Announcements; homeowner can't reach the staff form; board sees no controls. L-block, J2, N13.

---

## Layer legend (QE)

QE filled in each live case's **Layer** at triage on 2026-12-07, against TC-16 v1.1 (owner-approved 2026-12-07), REQ-016 r6 and SA-001 r3 Final. The retired A11 reads `n/a (retired)`. Apart from the Layer, QE changed only two Tags lines (J14, J15 gained a *provisional* tag, QE triage finding 2) and reworded two change-log sentences that quoted the old placeholder, keeping their meaning. The reasons, the Unit list for Dev, the locator contract, the spec list, the automation order, the overlaps and the findings are in **QE triage** at the end. Rows with each case's status (Planned, *NG-n part held*, *provisional*, cross-reference) are in [COVERAGE-MAP.md](COVERAGE-MAP.md).

| Layer | Meaning here | Owner |
|---|---|---|
| **Unit** | Vitest on a plain module (no DOM, no Firebase, no network, no clock read): form validation and trimming, the banner-date ranges on create and edit, the default date, the banner selection rule (`selectForPerson`, shared with TC-17), banner end at Manila midnight, the staff and homeowner item lines ("Banner until", "Banner ended", "Edited {date}"), the edit-lock form state, the post and edit controllers behind an injected port (retry guard, offline copy, refusal copy, fresh id, form reset, leave warning), list states, the live-feed controller, and the copy table. "Today" and "now" are passed in as values | Dev writes, QE reviews |
| **API** | The Auth, Firestore and Functions emulators, called directly: `@firebase/rules-unit-testing` for the `announcements`, `reads` and `memberOf` rules; the app's own data functions (post, edit, delete, banner selection query, list and card queries) run as the signed-in role against seeded data; the audit trigger (activity-log entries and the staff alert) with event replay; the `memberOf` backfill script and its release count on data seeded in the pre-S3 shape. No browser | QE |
| **UI** | Playwright against the emulator-backed app: the form's wiring, labels, counters, errors on blur and focus; the delete and leave confirms; the banner on every page, its footer, × and focus; the live banner (edit, delete, next banner) in two contexts; offline with network control; the view switch; navigation, refresh and the browser's leave prompt; markup and links as text; 375 px; contrast. *(mobile)* cases run in the `mobile` project: E5, M3, M4, N7 | QE |
| **Journey** | One end-to-end path for the flow, crossing layers on purpose: staff post through the real form → homeowners in fresh sessions see the banner with the footer (A3) | QE |
| **Manual** | The exploratory charters X1–X3 | QE |

**Time.** Date logic (default date, both ranges, Manila midnight, "Banner ended", "Edited {date}", posted exactly 90 days ago) is proven at Unit with "today" or "now" passed in, run under `TZ=Asia/Manila` and `TZ=UTC`. API cases that need a date (F9, F14, F17, F20, F21, G4) seed `postedAt` and `bannerUntil` from a fixed seeded Manila date (Nov 28, 2026 unless the case names another) and pass that date into the app's selection function, in both runner time zones. UI date cases (C9, C12) use Playwright's clock in two projects whose `timezoneId` is Asia/Manila and UTC. No case uses the runner's real date. **No TC-16 case is tagged *Emulator only* and none needs the injectable server clock:** the rules compare `postedAt`, `editedAt` and `deletedAt` with `request.time` for equality only, and REQ-016 leaves the banner-date range to the form ("Rules can't check that `bannerUntil` is today or later"). B12's and H16's client-chosen times are fixed literal timestamps. If Sol Arch moves the selection's "today" to the server, F9, F14, F17, F20, F21 and G4 switch to the test-only injectable server clock (emulator only). **Email and SMS:** none in this feature; the network tripwire stays on. The staff alert is asserted as a `notifications` document, never delivered anywhere.

---

## A. Post an announcement

#### TC-16-A1: Posting shows the toast that says when homeowners will see it
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** Admin office staff (S-ADMIN). **Tags:** —
- **Action:** Enter title "ZZ Christmas party sign-ups are open", a message, keep the default banner end, press "Post to all homeowners".
- **Expected:** "Posted. Homeowners see it the next time they open the portal." One `announcements` document with `status` live.
- **Don't assert:** toast duration.

#### TC-16-A2: While saving, the button reads "Posting…" and is disabled
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** Yes
**Role:** S-ADMIN. **Tags:** Staging note: slow the write
- **Expected:** "Posting…", disabled, until the write settles.
- **Don't assert:** —

#### TC-16-A3: Every homeowner sees it as the banner the next time they open the portal
**Priority** P1 · **Type** Integration · **Layer** Journey · **Writes** No
**Role:** U-JUAN, U-ELENA, U-MARIA (fresh sessions). **Tags:** —
- **Expected:** Each sees the banner "Announcement · {date} · {title} · {message}" at the top of the dashboard.
- **Don't assert:** banner colour.

#### TC-16-A4: The new announcement is first on the Announcements page
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** No
**Role:** Homeowner; staff. **Tags:** —
- **Expected:** Listed first, newest first, on the homeowner page and the staff list.
- **Don't assert:** —

#### TC-16-A5: The activity log records who posted it and when
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-BOARD reads. **Tags:** Provisional — not yet in SA-001: actor fields · v1.1: G-7 answered (r5; REQ-006 r5)
- **Expected:** One `announcement.posted` entry with the actor = `postedBy`, the announcement id and time, type "Announcements"; no title or message text in the entry. Written under REQ-006's trigger rule (entry id = event id; P3).
- **Don't assert:** the log page's sentence (A15).

#### TC-16-A6: "Show banner until" defaults to 14 days after today
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** Staging note: browser clock
- **Expected:** On Nov 28 the field shows Dec 12; on Dec 20 it shows Jan 3 of the next year (month and year rollover in Manila).
- **Don't assert:** date input display format (native).

#### TC-16-A7: The server records the poster and the server time
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** S-ADMIN. **Tags:** —
- **Expected:** `postedBy` = S-ADMIN's uid; `postedAt` = server time of the write.
- **Don't assert:** —

#### TC-16-A8: The treasurer can post
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-TREAS. **Tags:** —
- **Expected:** As A1.
- **Don't assert:** —

#### TC-16-A9: The form carries the privacy hint
**Priority** P2 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Expected:** "Don't include residents' names, balances or contact details." visible near the message field.
- **Don't assert:** placement.

#### TC-16-A10: The form offers the Important tick with its hint
**Priority** P2 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** S-ADMIN. **Tags:** Cross-reference TC-17
- **Expected:** "Important: show as a pop-up when homeowners sign in", unticked by default, with "Use for water, power, road or safety notices. Every homeowner must press Got it."
- **Don't assert:** pop-up behaviour (TC-17).

#### ~~TC-16-A11: A post creates no notification documents~~ — Retired in v1.1
**Priority** P2 · **Type** Integration · **Layer** n/a (retired) · **Writes** Yes
**Retired in v1.1:** contradicted by decision 7 (approved 2026-11-28): every post now writes one staff alert per other admin and treasurer. The surviving half ("no notification to any homeowner") is N10; the staff alerts are N2, N9, N11.

#### TC-16-A12: The staff list shows the banner end date on the new announcement
**Priority** P1 · **Type** Happy path (round trip) · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN posts on Nov 28 with the default date; S-TREAS reads the staff list. **Tags:** New in v1.1 (r5, G-1) · Staging note: browser clock (seeded Nov 28, 2026)
- **Expected:** The item reads "{date} · ZZ Christmas party sign-ups are open · Banner until Dec 12, 2026".
- **Don't assert:** layout of the item.

#### TC-16-A13: Only important announcements carry the "Pop-up on sign-in" pill in the staff list
**Priority** P2 · **Type** UI/UX · **Layer** UI · **Writes** Yes
**Role:** S-ADMIN. **Tags:** New in v1.1 (r5, G-1)
- **Setup:** One important and one normal live announcement.
- **Expected:** The pill on the important one only; both show their "Banner until {date}".
- **Don't assert:** pill colour.

#### TC-16-A14: After a post, the form is cleared and the date returns to 14 days ahead
**Priority** P2 · **Type** Usability · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN. **Tags:** New in v1.1 (r5, G-4) · Staging note: browser clock (include 07:30 Manila, when the UTC date is a day behind)
- **Setup:** Post with a non-default banner end date and Important ticked.
- **Expected:** Title and message empty; "Show banner until" = today + 14; Important unticked.
- **Don't assert:** where focus lands.

#### TC-16-A15: The activity log shows "{name} (Admin office) posted an announcement" as a plain sentence under "Announcements"
**Priority** P2 · **Type** Integration · **Layer** TBD · **Writes** Yes
**Role:** S-ADMIN posts; S-BOARD and S-TREAS read the Activity log. **Tags:** New in v1.1 (r5, G-7; REQ-006 r5) · **v1.2 rewritten:** REQ-016 r7 `@r7-changed` and `@r7-new` (Q15 (b), should-fix 4); NG-2 closed, held part released · Cross-reference TC-06-M2 and TC-06-M8 (run once, report all three)
- **Expected:** "ZZ Paolo Aquino (Admin office) posted an announcement" with the time, type "Announcements"; no title or message; the entry is plain text, not a link, button or focusable element, and pressing it does nothing.
- **Don't assert:** —

#### TC-16-A17: Someone whose only actions are announcement posts can be picked in the Person filter
**Priority** P2 · **Type** Integration · **Layer** TBD · **Writes** Yes
**Role:** S-ADMIN-2 (ZZ Second Admin, no earlier log entries) posts; S-BOARD reads. **Tags:** (v1.2: REQ-016 r7 `@r7-new`, Q15 (d), decision 9) · Cross-reference TC-06-T8 (run once, report both) · Provisional — not yet in SA-001: trigger-written `auditActors` (SA-001 r7 follow-up 4)
- **Action:** S-ADMIN-2 posts an announcement; S-BOARD opens the Activity log's Person filter.
- **Expected:** "ZZ Second Admin" is listed; picking him shows his announcement entry and nothing else.
- **Don't assert:** the Person list's order.

#### TC-16-A16: Filtering the activity log by "Announcements" shows only announcement entries
**Priority** P3 · **Type** Integration · **Layer** API · **Writes** No
**Role:** S-TREAS. **Tags:** New in v1.1 (REQ-006 r5) · Cross-reference TC-06
- **Setup:** Seeded entries of several types, including one each of posted, edited, deleted.
- **Expected:** "Announcements" is in the Type filter after "Privacy"; choosing it lists the three announcement entries and nothing else.
- **Don't assert:** entry order beyond newest first.

## B. Validation

#### TC-16-B1: An empty title shows "Add a title" and keeps the message
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Expected:** "Add a title" under the title field; the typed message still there; nothing posted.
- **Don't assert:** —

#### TC-16-B2: An empty message shows "Add a message" and keeps the title
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Expected:** "Add a message"; title kept; nothing posted.
- **Don't assert:** —

#### TC-16-B3: A 100-character title posts
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** S-ADMIN. **Tags:** —
- **Expected:** Posted; shown whole (wrapped) in banner and list.
- **Don't assert:** —

#### TC-16-B4: A 101-character title is refused with the limit
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Expected:** "Title can be up to 100 characters"; not posted.
- **Don't assert:** whether the field blocks the 101st character instead.

#### TC-16-B5: A 2,000-character message posts
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** S-ADMIN. **Tags:** —
- **Expected:** Posted; the whole message on the Announcements page.
- **Don't assert:** whether the banner truncates it.

#### TC-16-B6: A 2,001-character message is refused with the limit
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Expected:** "Message can be up to 2,000 characters"; not posted.
- **Don't assert:** —

#### TC-16-B7: A title of only spaces shows "Add a title" when the field is left
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** v1.1: G-3 answered (r5)
- **Action:** Type only spaces in the title; leave the field; press "Post to all homeowners".
- **Expected:** "Add a title" under the title field on leaving it; nothing posted. (The server side is B13.)
- **Don't assert:** —

#### TC-16-B8: Character counters show 100 and 2,000
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Expected:** Each field has a counter that updates while typing and is announced politely.
- **Don't assert:** format.

#### TC-16-B9: Errors appear on leaving a field and are announced
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** S-ADMIN with a screen reader. **Tags:** —
- **Expected:** Blur an empty title: "Add a title" appears and is read out; the field is marked invalid (`aria-invalid`, `aria-describedby`).
- **Don't assert:** —

#### TC-16-B10: The server refuses a title or message outside the lengths
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-ADMIN's browser bypassing the form. **Tags:** —
- **Action:** Create with an empty title, a 101-character title, a 2,001-character message.
- **Expected:** Each refused by rules.
- **Don't assert:** —

#### TC-16-B11: The server refuses extra or rules-only keys on create
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-ADMIN's browser. **Tags:** —
- **Action:** Create with `seenHouseholdCount: 500`, with `editedAt`, with an unknown key.
- **Expected:** Each refused.
- **Don't assert:** —

#### TC-16-B12: The server refuses a wrong poster, a client-chosen time or a non-live status
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-ADMIN's browser. **Tags:** —
- **Action:** Create with `postedBy` = S-TREAS's uid; with `postedAt` a past client time; with `status: deleted`; with `bannerUntil` "2026-1-5" (not 10 characters).
- **Expected:** Each refused.
- **Don't assert:** —

#### TC-16-B13: The server refuses a title or message of only spaces
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-ADMIN's browser bypassing the form. **Tags:** New in v1.1 (r5, G-3) · Provisional — Sol Arch to confirm: rules `trim()`
- **Action:** Create with title "   "; with message of spaces and line breaks only.
- **Expected:** Each refused by rules (trimmed length 0).
- **Don't assert:** how the rule computes the trimmed length.

#### TC-16-B14: A title typed with spaces around it is saved without them
**Priority** P2 · **Type** Data integrity · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN. **Tags:** New in v1.1 (r5, G-3)
- **Action:** Post title "  ZZ Pool closed Saturday  " and a message with a leading blank line.
- **Expected:** Stored and shown as "ZZ Pool closed Saturday"; the message stored without leading or trailing whitespace; inner line breaks kept.
- **Don't assert:** —

#### TC-16-B15: A message of only spaces and line breaks shows "Add a message"
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** New in v1.1 (r5, G-3)
- **Expected:** "Add a message" on leaving the field; nothing posted; the title kept.
- **Don't assert:** —

#### TC-16-B16: A 100-character title with spaces around it posts
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN. **Tags:** New in v1.1 (r5: "1–100 characters after trimming")
- **Action:** 100 characters plus two spaces before and after.
- **Expected:** No length error; posted; stored as the 100 characters.
- **Don't assert:** what the counter shows while the spaces are still in the field.

#### TC-16-B17: Editing a title to only spaces shows "Add a title" and saves nothing
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** S-ADMIN editing a live announcement. **Tags:** New in v1.1 (r5, G-3, checked on edit too) · NG-12 (whether the edit rules re-check it; the server half is G25)
- **Expected:** "Add a title" in the edit form; the announcement unchanged.
- **Don't assert:** the server's response to a direct write (G25, NG-12).

## C. Banner end date

v1.1: the 90-day limit is in REQ-016 r6's approved scenarios, edit range and selection rule; the "Blocked — 90-day limit" tags are removed. The limit is approved (the open-question row only says the owner may change it; see the note to the BA at the end).

#### TC-16-C1: A banner end date before today is refused
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** Staging note: browser clock · v1.1: 90-day limit settled
- **Action:** On Nov 28, 2026, set "Show banner until" to Nov 27, 2026; press "Post to all homeowners".
- **Expected:** "Pick a date from today up to 90 days ahead." under the field; not posted.
- **Don't assert:** —

#### TC-16-C2: Today is accepted as the banner end date
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN. **Tags:** Staging note: browser clock
- **Expected:** Posted; the banner shows today and is gone tomorrow at 00:00 Manila.
- **Don't assert:** —

#### TC-16-C3: Today + 90 days is accepted
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN. **Tags:** Staging note: browser clock · v1.1: 90-day limit settled
- **Expected:** On Nov 28, 2026, Feb 26, 2027 posts.
- **Don't assert:** —

#### TC-16-C4: Today + 91 days is refused
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** Staging note: browser clock · v1.1: 90-day limit settled
- **Expected:** On Nov 28, 2026, Feb 27, 2027 shows "Pick a date from today up to 90 days ahead."; not posted.
- **Don't assert:** —

#### TC-16-C5: The REQ's example (Mar 1, 2027 from Nov 28, 2026) is refused
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** v1.1: 90-day limit settled · Staging note: browser clock (seeded Nov 28, 2026)
- **Expected:** "Pick a date from today up to 90 days ahead."; not posted (93 days ahead).
- **Don't assert:** —

#### TC-16-C6: The banner shows through its end date and is gone the next day, Manila time
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** Staging note: browser clock
- **Setup:** Banner end Dec 12.
- **Expected:** Dec 12 23:59:59 Manila: banner shows. Dec 13 00:00:01: no banner; still listed under Announcements.
- **Don't assert:** —

#### TC-16-C7: The end of the banner follows Manila midnight, not UTC
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: browser clock and time zone
- **Setup:** Banner end Dec 12; device clock Dec 13 07:00 Manila (Dec 12 23:00 UTC).
- **Expected:** No banner.
- **Don't assert:** —

#### TC-16-C8: A banner ending Dec 31 is gone on Jan 1
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Staging note: browser clock
- **Expected:** Shows Dec 31; gone Jan 1 Manila.
- **Don't assert:** —

#### TC-16-C9: The date field is a labelled native date input limited to today through today + 90
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** S-ADMIN, desktop and phone. **Tags:** v1.1: 90-day limit settled · Staging note: browser clock (include 07:30 Manila, when UTC is still the previous day)
- **Expected:** `type=date` with the visible label "Show banner until"; `min` = today and `max` = today + 90 (Manila), so the picker greys out other dates.
- **Don't assert:** picker appearance.

#### TC-16-C10: The staff list shows "Banner ended" once the end date has passed
**Priority** P2 · **Type** Integration (round trip) · **Layer** Unit · **Writes** No
**Role:** S-ADMIN, S-BOARD. **Tags:** New in v1.1 (r5, G-1) · Staging note: browser clock
- **Setup:** Banner end Dec 12; open the staff list on Dec 13.
- **Expected:** The item reads "Banner ended" instead of "Banner until …"; it is still listed.
- **Don't assert:** —

#### TC-16-C11: The staff list switches to "Banner ended" at Manila midnight, not UTC
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** New in v1.1 (r5, G-1) · Staging note: browser clock and time zone
- **Setup:** Banner end Dec 12. Open the list at Dec 12 23:30 Manila, then at Dec 13 07:00 Manila (Dec 12 23:00 UTC).
- **Expected:** "Banner until Dec 12, 2026", then "Banner ended".
- **Don't assert:** —

#### TC-16-C12: A homeowner with the portal open across Manila midnight
**Priority** P3 · **Type** Boundary · **Layer** UI · **Writes** No
**Role:** U-JUAN with the portal open from Dec 12 23:50 to Dec 13 00:10 Manila. **Tags:** New in v1.1 (decision 8: the live banner) · NG-11 (whether the open banner ends at midnight) · Staging note: browser clock
- **Setup:** Banner end Dec 12, not dismissed.
- **Expected:** After a reload at 00:10, no banner for it.
- **Don't assert:** whether it leaves the open screen without a reload (NG-11).

## D. Double post, retry and offline

#### TC-16-D1: Pressing "Post to all homeowners" twice posts once
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-ADMIN. **Tags:** —
- **Expected:** One announcement; one audit entry; one banner for homeowners.
- **Don't assert:** —

#### TC-16-D2: A retry after the post had saved shows "Posted" and makes no second announcement
**Priority** P1 · **Type** Concurrency · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN. **Tags:** Provisional — not yet in SA-001: read-by-id retry guard · Staging note: inject an error after commit
- **Expected:** The app reads the announcement by its id, finds it posted by S-ADMIN, shows "Posted. Homeowners see it the next time they open the portal."; exactly one document.
- **Don't assert:** —

#### TC-16-D3: The id check doesn't claim success for someone else's announcement
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN-2. **Tags:** Provisional — not yet in SA-001: read-by-id retry guard · Staging note: seed an id collision
- **Setup:** An announcement exists with the id S-ADMIN-2's form is about to use, posted by S-ADMIN.
- **Expected:** S-ADMIN-2 doesn't see "Posted"; sees "Couldn't post. Your text is still here."; S-ADMIN's announcement unchanged.
- **Don't assert:** —

#### TC-16-D4: Offline, after 10 seconds the form says it isn't posted yet and keeps the text
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN. **Tags:** Assumption — offline SDK · Staging note: network control
- **Expected:** "Not posted yet: waiting for a connection. Keep this page open."; title and message still in the form; no "Posted" toast.
- **Don't assert:** SDK internals; exactly 10.0 s.

#### TC-16-D5: When the connection returns, the form says "Posted"
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** S-ADMIN. **Tags:** Assumption — offline SDK · Staging note
- **Expected:** "Posted. Homeowners see it the next time they open the portal."; one announcement.
- **Don't assert:** —

#### TC-16-D6: Closing the tab while the post is waiting loses it
**Priority** P3 · **Type** Negative · **Layer** UI · **Writes** Yes
**Role:** S-ADMIN. **Tags:** Assumption — offline SDK
- **Expected:** After closing and reconnecting, no announcement exists; the copy "Keep this page open" was shown first (that is the promise under test).
- **Don't assert:** SDK behaviour if persistence is ever turned on; whether the browser's leave prompt appears (L9).

#### TC-16-D7: If the server refuses the post, the text stays
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN whose admin role is removed after opening the form. **Tags:** —
- **Expected:** "Couldn't post. Your text is still here."; title and message in the form; no announcement.
- **Don't assert:** —

#### TC-16-D8: Posting two announcements in a row creates two
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN. **Tags:** v1.1: G-4 answered (r5)
- **Action:** Post one; in the cleared form, type and post another without reloading.
- **Expected:** Two announcements, each with its own id (the form takes a fresh id after a success, so the second isn't refused as an update); the second "Posted" toast shows.
- **Don't assert:** —

## E. Rendering

#### TC-16-E1: Two paragraphs show as two paragraphs
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** S-ADMIN posts; homeowner reads. **Tags:** —
- **Expected:** Banner, list and dashboard card keep the line breaks.
- **Don't assert:** paragraph spacing.

#### TC-16-E2: Markup is shown as literal text
**Priority** P1 · **Type** Security · **Layer** UI · **Writes** Yes
**Role:** S-ADMIN posts "<b>ZZ Pool closed</b>"; homeowner reads. **Tags:** —
- **Expected:** The literal characters, not bold text, everywhere it appears (banner, list, card, pop-up, staff list).
- **Don't assert:** —

#### TC-16-E3: A script or event-handler payload does nothing
**Priority** P1 · **Type** Security · **Layer** UI · **Writes** Yes
**Role:** S-ADMIN posts `<img src=x onerror=alert(1)>` and `<script>alert(1)</script>` in title and message. **Tags:** —
- **Expected:** Shown as text; no dialog, no network request, no console error from the payload.
- **Don't assert:** —

#### TC-16-E4: Links are shown as text and aren't clickable
**Priority** P2 · **Type** Security · **Layer** UI · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Setup:** Message contains "https://example.test/pay".
- **Expected:** Plain text; no anchor element.
- **Don't assert:** —

#### TC-16-E5: A long unbroken string wraps at 375 px
**Priority** P3 · **Type** Responsive · **Layer** UI · **Writes** Yes
**Role:** Homeowner, 375 px. **Tags:** DEF-001
- **Expected:** A 100-character word in the title doesn't push the × off screen or cause sideways scroll.
- **Don't assert:** —

#### TC-16-E6: "ñ", "₱" and emoji display correctly
**Priority** P3 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** —
- **Expected:** Characters round-trip unchanged; counters count them as the server counts them (no false over-limit).
- **Don't assert:** emoji rendering style.

## F. Banner for homeowners

#### TC-16-F1: With two live announcements, the newer one is the banner
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** —
- **Setup:** Live announcements posted 8 days ago and today, both within their banner dates.
- **Expected:** Banner shows today's.
- **Don't assert:** —

#### TC-16-F2: Dismissing the banner shows the next newest live one
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** U-JUAN. **Tags:** —
- **Expected:** After ×, the banner shows the older one; after × again, no banner.
- **Don't assert:** animation.

#### TC-16-F3: A dismissal holds on the person's other devices
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-JUAN on a phone and a laptop. **Tags:** Staging note: two sessions
- **Expected:** After × on the phone, the laptop's next session shows no banner for it.
- **Don't assert:** whether an already-open laptop session updates (the live listener watches announcements, not dismissals).

#### TC-16-F4: Other people, including others in the same household, still see it
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** No
**Role:** U-ELENA (same household), U-MARIA. **Tags:** —
- **Expected:** Both still see the banner after U-JUAN dismissed it.
- **Don't assert:** —

#### TC-16-F5: A dismissed announcement is still listed
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** No
**Role:** U-JUAN. **Tags:** —
- **Expected:** Listed on the Announcements page and the dashboard card.
- **Don't assert:** —

#### TC-16-F6: The banner shows at the top of every homeowner page, including Pay with QR, never over a form
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** v1.1: G-5 answered (r5)
- **Expected:** Dashboard, Dues & Payments, Announcements and Pay with QR each show it above the page content; it never covers the Pay with QR form or its submit control.
- **Don't assert:** —

#### TC-16-F7: "All announcements" on the banner opens the Announcements page
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** The page opens, its menu item highlighted; the banner still shows there unless dismissed.
- **Don't assert:** —

#### TC-16-F8: The dismiss control is labelled and at least 44 px
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner, 375 px. **Tags:** —
- **Expected:** Accessible name "Dismiss announcement"; ≥ 44 × 44 px; the banner is a labelled region; focus moves sensibly after dismissing (to the next banner or the main heading).
- **Don't assert:** —

#### TC-16-F9: With 11 live banners, the newest is the banner even when its end date is the latest
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** v1.1: G-9 answered (r5 selection rule)
- **Setup:** 11 live, non-important announcements with banners running; the newest has the **latest** `bannerUntil` (the one v1's "order by end date, limit 10" query would drop).
- **Expected:** The banner shows the newest.
- **Don't assert:** the query's shape (Sol Arch to confirm).

#### TC-16-F10: A person can only write their own dismissal
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-JUAN. **Tags:** —
- **Action:** Write `reads/{U-ELENA uid}.dismissedAt`; read U-ELENA's read document.
- **Expected:** Both refused; U-ELENA still sees the banner.
- **Don't assert:** —

#### TC-16-F11: A dismissal made offline is kept once the connection returns
**Priority** P3 · **Type** Negative · **Layer** UI · **Writes** Yes
**Role:** U-JUAN. **Tags:** Assumption — offline SDK
- **Expected:** The banner goes at once; after reconnecting with the tab open, the dismissal is saved; if the tab was closed first, the banner may show again next session (by design, as REQ-017).
- **Don't assert:** SDK internals.

#### TC-16-F12: An announcement posted while a homeowner is signed in shows on their next open at the latest
**Priority** P2 · **Type** UI/UX (copy honesty) · **Layer** UI · **Writes** Yes
**Role:** U-JUAN signed in; S-ADMIN posts. **Tags:** v1.1: rationale updated for decision 8
- **Expected:** Shown after the next open. The staff toast promises exactly this; under decision 8 the live listener may show it sooner, which keeps the promise.
- **Don't assert:** that it does or doesn't appear mid-session.

#### TC-16-F13: The treasurer view shows no banner
**Priority** P3 · **Type** Security (role) · **Layer** Unit · **Writes** No
**Role:** S-TREAS-HO in the treasurer view. **Tags:** v1.1: G-5 answered (r5); the "My household" half moved to F18
- **Setup:** A live banner HH-T's members haven't dismissed.
- **Expected:** No banner on any treasurer page.
- **Don't assert:** —

#### TC-16-F14: With 12 live banners, the newest is the banner even when its end date is the earliest
**Priority** P1 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** U-JUAN. **Tags:** New in v1.1 (r5 scenario "The newest one is shown even when many are live", G-9) · Staging note: seed `postedAt`, browser clock
- **Setup:** 12 live, non-important announcements with banners running; the newest posted Nov 28 with the **earliest** end date.
- **Expected:** The banner shows the Nov 28 one.
- **Don't assert:** the query's shape.

#### TC-16-F15: When the newest is important, it shows as the pop-up and the banner shows the newest normal one
**Priority** P1 · **Type** Integration · **Layer** Unit · **Writes** Yes
**Role:** U-JUAN. **Tags:** New in v1.1 (r5, TC-17 G-1) · Cross-reference TC-17
- **Setup:** An important announcement posted today; a normal one posted yesterday; both banners running.
- **Expected:** The important one in the pop-up (REQ-017); the banner shows yesterday's normal one.
- **Don't assert:** pop-up behaviour beyond its presence (TC-17).

#### TC-16-F16: An important announcement never becomes the banner, even after "Got it"
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** U-JUAN. **Tags:** New in v1.1 (r5, TC-17 G-1) · Cross-reference TC-17
- **Setup:** The only live announcement is important.
- **Expected:** Before and after "Got it": no banner; the announcement is in the list. No `dismissedAt` is written for it.
- **Don't assert:** the list's "Important" label (TC-17).

#### TC-16-F17: An announcement posted exactly 90 days ago with its banner ending today is still the banner
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** New in v1.1 (r5 selection rule, G-10) · Staging note: seed `postedAt`, browser clock
- **Setup:** Posted Nov 28, 2026 with banner end Feb 26, 2027; the only live normal one; today Feb 26, 2027.
- **Expected:** The banner shows it all day; gone Feb 27 Manila.
- **Don't assert:** the query's shape.

#### TC-16-F18: A staff member who switches to "My household" sees the banner
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** S-TREAS-HO. **Tags:** New in v1.1 (r5, G-5; split from F13)
- **Expected:** After switching to "My household", the banner shows at the top; switching back to the treasurer view hides it.
- **Don't assert:** —

#### TC-16-F19: The admin office and board views show no banner
**Priority** P2 · **Type** Security (role) · **Layer** Unit · **Writes** No
**Role:** S-ADMIN, S-BOARD. **Tags:** New in v1.1 (r5, G-5)
- **Expected:** No banner on any staff page, including their own Announcements page.
- **Don't assert:** —

#### TC-16-F20: With 11 live, after dismissing the 10 newest, the 11th is the banner
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** U-JUAN. **Tags:** New in v1.1 (r5 selection rule: "that the person hasn't dismissed"; none dropped past 10)
- **Setup:** 11 live normal announcements; U-JUAN has dismissed the 10 newest.
- **Expected:** The banner shows the oldest (11th); after dismissing it, no banner.
- **Don't assert:** how many queries this costs.

#### TC-16-F21: With exactly 10 live banners, the newest is the banner
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** U-JUAN. **Tags:** New in v1.1 (peer review: the 10 / 11 / 12 boundary; r5 selection rule) · Staging note: seed `postedAt`, browser clock
- **Setup:** Exactly 10 live, non-important announcements with banners running, none dismissed; the newest has the latest `bannerUntil`.
- **Expected:** The banner shows the newest; after dismissing it, the next newest. (11 is F9 and F20, 12 is F14.)
- **Don't assert:** the query's shape.

## G. Edit

#### TC-16-G1: Editing the title shows the new title with "Edited {date}" in the homeowner list
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** S-ADMIN; homeowner reads. **Tags:** v1.1: G-2 answered (r5); the banner half is G12 · Staging note: browser clock (edit at 07:30 Manila: "Edited" shows the Manila date, not the UTC one)
- **Action:** Edit to "ZZ Christmas party sign-ups are now open"; save.
- **Expected:** Homeowners' list shows the new title and "Edited {Manila date}"; `editedBy` = S-ADMIN, `editedAt` = server time.
- **Don't assert:** —

#### TC-16-G2: People who dismissed the banner don't see it again after an edit
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-JUAN (dismissed); S-ADMIN edits. **Tags:** —
- **Expected:** No banner for U-JUAN; U-ELENA (not dismissed) sees the edited text.
- **Don't assert:** —

#### TC-16-G3: Editing the message keeps line breaks and the rendering rule
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN. **Tags:** —
- **Expected:** As E1–E2 for the edited message.
- **Don't assert:** —

#### TC-16-G4: Extending the banner end date brings the banner back for people who hadn't dismissed it
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-ADMIN; homeowner. **Tags:** Staging note: browser clock
- **Setup:** Posted 20 days ago; banner ended yesterday.
- **Action:** Edit "Show banner until" to today + 7.
- **Expected:** Homeowners who never dismissed it see the banner on next open.
- **Don't assert:** —

#### TC-16-G5: On edit, the banner end date runs from today to 90 days after posting
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN. **Tags:** v1.1: G-10 answered (r5); 90-day limit settled · Staging note: browser clock
- **Setup:** Posted Nov 28, 2026; today Dec 5, 2026.
- **Action:** Save with Dec 5, 2026; then with Feb 26, 2027.
- **Expected:** Both saved. The picker's `min` is Dec 5, 2026 and `max` Feb 26, 2027.
- **Don't assert:** —

#### TC-16-G6: Editing an announcement another staff member just deleted shows that nothing was saved
**Priority** P1 · **Type** Stale reference · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN-2 with the edit open; S-ADMIN deletes. **Tags:** Staging note: two sessions · v1.1: G-11 answered (r5)
- **Expected:** Save refused by rules (`status` must be live); "This announcement was deleted, so your changes weren't saved."; the deleted announcement isn't revived.
- **Don't assert:** whether the edit form closes.

#### TC-16-G7: The treasurer can edit an announcement the admin office posted
**Priority** P3 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-TREAS. **Tags:** —
- **Expected:** Allowed; `editedBy` = S-TREAS; `postedBy` unchanged.
- **Don't assert:** —

#### TC-16-G8: An important announcement that a household has pressed "Got it" on can't have its title or message edited
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** v1.1: decision 6 (a) approved
- **Setup:** Important, live, `seenHouseholdCount` 1.
- **Action:** Open it to edit.
- **Expected:** Title and message can't be changed; "Post a correction instead" shows. (Server refusal: G16. The banner date: G17.)
- **Don't assert:** whether the fields are hidden or read-only.

#### TC-16-G9: An edit can't change `important`, `postedAt`, `postedBy`, `seenHouseholdCount` or `status`
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-ADMIN's browser. **Tags:** —
- **Action:** Updates that change each of those, one at a time, and one with `editedBy` = another uid.
- **Expected:** Each refused.
- **Don't assert:** —

#### TC-16-G10: The activity log records each edit with its actor
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-BOARD reads. **Tags:** Provisional — not yet in SA-001: actor fields · v1.1: G-7 answered (r5)
- **Expected:** One `announcement.edited` per save, actor = `editedBy`, type "Announcements".
- **Don't assert:** log-page wording (G22).

#### TC-16-G11: When two staff edit at once, the last save wins and both edits are logged
**Priority** P3 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** S-ADMIN and S-ADMIN-2. **Tags:** Staging note: two sessions · v1.1: G-11 answered (r5)
- **Action:** Both open the edit; S-ADMIN saves, then S-ADMIN-2 saves different text.
- **Expected:** S-ADMIN-2's text is shown, with `editedBy` = S-ADMIN-2; two `announcement.edited` entries; never a mix of the two edits in one field.
- **Don't assert:** whether S-ADMIN-2 is warned (not required).

#### TC-16-G12: After an edit, the banner shows the new title with the posting date and no "Edited"
**Priority** P2 · **Type** UI/UX · **Layer** Unit · **Writes** Yes
**Role:** U-ELENA (not dismissed); S-ADMIN edits. **Tags:** New in v1.1 (r5, G-2)
- **Expected:** Banner "Announcement · {posting date} · ZZ Christmas party sign-ups are now open · …"; no "Edited".
- **Don't assert:** —

#### TC-16-G13: On edit, a date more than 90 days after posting is refused
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** New in v1.1 (r5, G-10) · Staging note: browser clock
- **Setup:** Posted Nov 28, 2026; today Dec 5, 2026.
- **Action:** Set Feb 27, 2027; save.
- **Expected:** "Pick a date from today up to 90 days after it was posted."; nothing saved.
- **Don't assert:** —

#### TC-16-G14: On edit, a date before today is refused
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** New in v1.1 (r5, G-10) · Staging note: browser clock
- **Setup:** As G13.
- **Action:** Set Dec 4, 2026; save.
- **Expected:** "Pick a date from today up to 90 days after it was posted."; nothing saved.
- **Don't assert:** —

#### TC-16-G15: Editing the date to today ends the banner after today
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN; U-ELENA. **Tags:** New in v1.1 (r5, G-10) · Staging note: browser clock
- **Setup:** Banner end Dec 12; today Dec 5.
- **Action:** Edit to Dec 5, 2026.
- **Expected:** U-ELENA sees the banner on Dec 5; none from Dec 6 00:00 Manila; the staff list shows "Banner ended" on Dec 6.
- **Don't assert:** —

#### TC-16-G16: The server refuses a title or message edit on an important announcement a household has pressed "Got it" on
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-ADMIN's browser bypassing the form. **Tags:** New in v1.1 (decision 6 (a))
- **Setup:** Important, live, `seenHouseholdCount` 1.
- **Action:** Update `title` (with valid `editedAt`, `editedBy`); separately, update `message`.
- **Expected:** Both refused by rules; text unchanged.
- **Don't assert:** —

#### TC-16-G17: The banner end date of a locked important announcement can still be changed
**Priority** P2 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** S-ADMIN. **Tags:** New in v1.1 (decision 6 (a))
- **Setup:** As G16.
- **Action:** Change only "Show banner until" (within range); save.
- **Expected:** Saved; `editedAt`, `editedBy` set; title and message unchanged; the homeowner list and staff list show "Edited {Manila date}" (the copy of record shows it whenever `editedAt` is set, date-only edits included).
- **Don't assert:** —

#### TC-16-G18: An important announcement that no household has pressed "Got it" on can still be edited
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** S-ADMIN. **Tags:** New in v1.1 (decision 6 (a): the lock starts at 1)
- **Setup:** Important, live, `seenHouseholdCount` 0 (or absent).
- **Expected:** Title and message editable; save succeeds; no "Post a correction instead".
- **Don't assert:** —

#### TC-16-G19: A household pressing "Got it" while staff have the edit open makes the text save fail
**Priority** P2 · **Type** Stale reference · **Layer** API · **Writes** Yes
**Role:** S-ADMIN with the edit open; U-JUAN presses "Got it". **Tags:** New in v1.1 (decision 6 (a)) · NG-7 (message shown) · NG-8 (the window before the trigger counts) · Staging note: two sessions
- **Setup:** Important, `seenHouseholdCount` 0 when the edit opens.
- **Action:** U-JUAN presses "Got it"; wait until the count reads 1; S-ADMIN saves a changed title.
- **Expected:** Refused by rules; the title unchanged; S-ADMIN is not shown a success toast.
- **Don't assert:** the message text (NG-7); the outcome of a save made after `ackAt` is saved but before the count reaches 1 (NG-8; same window as TC-17's NG-1 part 2 and TC-17-L9).

#### TC-16-G20: "Got it" pressed only by staff with no household doesn't lock the text
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** S-ADMIN pressed "Got it" (no household); S-TREAS edits. **Tags:** New in v1.1 (decision 6 (a): "at least one household"; rule `seenHouseholdCount > 0`; REQ-017: "A staff member with no household is not counted") · Cross-reference TC-17 (the count itself)
- **Expected:** `seenHouseholdCount` stays 0, so the title and message can still be edited and saved; no "Post a correction instead". This is the intended behaviour.
- **Don't assert:** the count trigger's internals (TC-17).

#### TC-16-G21: An edit reaches a signed-in homeowner's banner within seconds, without a reload
**Priority** P1 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** U-ELENA with the banner showing; S-ADMIN edits the title. **Tags:** New in v1.1 (decision 8 (b)) · Provisional — not yet in SA-001: live banner listener · Staging note: two sessions
- **Expected:** U-ELENA's banner shows the new title within a few seconds; no reload; no "Edited" on the banner.
- **Don't assert:** an exact number of seconds.

#### TC-16-G22: The activity log shows "{name} (Treasurer) edited an announcement" as a plain sentence
**Priority** P3 · **Type** Integration · **Layer** TBD · **Writes** Yes
**Role:** S-TREAS edits; S-BOARD reads. **Tags:** New in v1.1 (r5, G-7) · **v1.2 rewritten:** REQ-016 r7 (Q15 (b), should-fix 4); NG-2 closed · Cross-reference TC-06-M3, M8
- **Expected:** "ZZ Liza Santos (Treasurer) edited an announcement", type "Announcements"; no title or message; not a link.
- **Don't assert:** —

#### TC-16-G23: The staff list shows "Edited {date}" after an edit
**Priority** P3 · **Type** Integration (round trip) · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN edits; S-TREAS reads. **Tags:** New in v1.1 (r5, staff list copy of record) · Staging note: browser clock
- **Expected:** The staff item shows "Edited {Manila date}" next to its "Banner until"/"Banner ended" line.
- **Don't assert:** placement.

#### TC-16-G24: Editing the title of an announcement posted more than 90 days ago
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN. **Tags:** New in v1.1 (r5, G-10 edge) · NG-3 (whether the save is allowed) · Staging note: seed `postedAt`, browser clock
- **Setup:** Posted 100 days ago, banner ended 10 days ago.
- **Action:** Fix a typo in the title without touching the date; save.
- **Expected (under every reading):** No banner comes back for it; `bannerUntil` is never set beyond posting + 90.
- **Don't assert:** whether the save succeeds or what message shows (NG-3).

#### TC-16-G25: The server re-checks lengths, blank text and the date format on an edit
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-ADMIN's browser bypassing the form. **Tags:** New in v1.1 (failure pattern: rule checked for one transition only) · NG-12 (REQ states these checks for create only)
- **Action:** Edit with a 101-character title; a 2,001-character message; a title of only spaces; `bannerUntil` "2026-1-5".
- **Expected:** Each refused; the announcement unchanged.
- **Don't assert:** until NG-12 is answered, treat an accepted write as a finding for QE, not a test failure.

## H. Delete

#### TC-16-H1: "Delete" asks first
**Priority** P1 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Expected:** "Delete this announcement? Homeowners will no longer see it." with "Cancel" and "Delete"; nothing deleted yet.
- **Don't assert:** —

#### TC-16-H2: Cancel deletes nothing
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Expected:** Still live; focus back on "Delete".
- **Don't assert:** —

#### TC-16-H3: After the delete, homeowners no longer see it as a banner, in the list or on the dashboard
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** S-ADMIN; U-JUAN reads in a fresh session. **Tags:** —
- **Expected:** Gone from banner, Announcements page and dashboard card.
- **Don't assert:** an already-open session (H10, H13).

#### TC-16-H4: The activity log records who deleted it and when
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-BOARD reads. **Tags:** Provisional — not yet in SA-001: actor fields · v1.1: G-7 answered (r5)
- **Expected:** One `announcement.deleted`, actor = `deletedBy`, type "Announcements".
- **Don't assert:** log-page wording (H14).

#### TC-16-H5: A deleted announcement stays on record
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** No
**Role:** none (data check). **Tags:** —
- **Expected:** The document still exists with `status` deleted, `deletedAt`, `deletedBy`; title, message and its `reads` kept.
- **Don't assert:** —

#### TC-16-H6: No client can hard-delete an announcement
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-ADMIN, S-TREAS. **Tags:** —
- **Expected:** Firestore delete refused.
- **Don't assert:** —

#### TC-16-H7: Deleted announcements aren't listed for any staff role
**Priority** P3 · **Type** UI/UX · **Layer** API · **Writes** No
**Role:** S-ADMIN, S-TREAS, S-BOARD. **Tags:** v1.1: G-6 answered (r5)
- **Expected:** The deleted announcement is absent from each staff list; the live ones still show, newest first.
- **Don't assert:** —

#### TC-16-H8: Editing a deleted announcement directly is refused
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-ADMIN's browser. **Tags:** —
- **Expected:** Refused; it stays deleted.
- **Don't assert:** —

#### TC-16-H9: Deleting twice changes nothing the second time
**Priority** P3 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** S-ADMIN and S-ADMIN-2. **Tags:** Staging note: two sessions
- **Expected:** The second is refused or no-op; `deletedBy` stays the first; one audit entry.
- **Don't assert:** message.

#### TC-16-H10: A homeowner already signed in loses the deleted banner within seconds, without a reload
**Priority** P1 · **Type** Integration (copy honesty) · **Layer** UI · **Writes** Yes
**Role:** U-JUAN signed in with the banner showing; S-ADMIN deletes. **Tags:** v1.1: G-12 answered by decision 8 (b); priority P2 → P1 · Provisional — not yet in SA-001: live banner listener · Staging note: two sessions
- **Expected:** Within a few seconds the banner is gone from U-JUAN's screen, with no reload.
- **Don't assert:** an exact number of seconds; the list (H13).

#### TC-16-H11: Clicking outside the delete confirm doesn't delete
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Expected:** Closes (or stays) without deleting.
- **Don't assert:** whether it closes.

#### TC-16-H12: Deleting the banner a signed-in homeowner sees brings in the next newest one
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** U-JUAN signed in; S-ADMIN deletes the newest. **Tags:** New in v1.1 (decision 8 (b)) · Provisional — not yet in SA-001: live banner listener · Staging note: two sessions
- **Setup:** Two live normal announcements, neither dismissed.
- **Expected:** Within a few seconds the banner shows the older one, without a reload.
- **Don't assert:** —

#### TC-16-H13: A homeowner with the Announcements page open when an announcement is deleted
**Priority** P3 · **Type** UI/UX (copy honesty) · **Layer** UI · **Writes** Yes
**Role:** U-JUAN on the Announcements page; S-ADMIN deletes a listed one. **Tags:** New in v1.1 (decision 8 (b) deliberately covers banner and pop-up only) · NG-10 (copy only) · Staging note: two sessions
- **Expected:** The banner leaves as H10; after a reload the list doesn't show it.
- **Don't assert:** that the open list drops it without a reload (decision 8 (b) doesn't make the list live); whether the delete confirm's copy changes (NG-10).

#### TC-16-H14: The activity log shows "{name} (Admin office) deleted an announcement" as a plain sentence
**Priority** P3 · **Type** Integration · **Layer** TBD · **Writes** Yes
**Role:** S-ADMIN deletes; S-BOARD reads. **Tags:** New in v1.1 (r5, G-6, G-7) · **v1.2 rewritten:** REQ-016 r7 (Q15 (b), should-fix 4); NG-2 closed (a deleted announcement can't be opened, and the entry opens nothing) · Cross-reference TC-06-M4, M8
- **Expected:** "ZZ Paolo Aquino (Admin office) deleted an announcement", type "Announcements"; no title or message; not a link, and it still shows after the delete.
- **Don't assert:** —

#### TC-16-H15: An open session drops a banner deleted while it was offline, once it reconnects
**Priority** P3 · **Type** Negative · **Layer** UI · **Writes** Yes
**Role:** U-JUAN with the banner showing, then offline; S-ADMIN deletes. **Tags:** New in v1.1 (decision 8 (b)) · Assumption — offline SDK · Staging note: network control
- **Expected:** After the connection returns (tab kept open), the banner goes without a reload.
- **Don't assert:** how long the SDK takes to resync.

#### TC-16-H16: The server refuses a delete that names the wrong actor, sets its own time or edits at the same time
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-ADMIN's browser bypassing the form. **Tags:** New in v1.1 (peer review MF-1; REQ-016 Data changes: "`deletedAt` and `deletedBy` checked the same way") · Provisional — not yet in SA-001: actor fields
- **Setup:** A live announcement posted by S-ADMIN.
- **Action:** Three separate updates: (1) `status: deleted`, `deletedAt` = server time, `deletedBy` = S-TREAS's uid; (2) `status: deleted`, `deletedBy` = S-ADMIN, `deletedAt` = a client-chosen time; (3) a correct delete (`deletedBy` = S-ADMIN, server time) that also changes `title`.
- **Expected:** Each refused by rules; the announcement stays live with its text unchanged; no `announcement.deleted` audit entry is written. (The audit actor is taken from `deletedBy`, so a spoofed value would blame another staff member.)
- **Don't assert:** the error code.

## J. Roles and rules

All J cases assert the refusal explicitly.

#### TC-16-J1: Homeowners see no form and their direct write is refused
**Priority** P1 · **Type** Security (role) · **Layer** UI · **Writes** Yes
**Role:** U-JUAN. **Tags:** —
- **Expected:** No "Post an announcement" form; a client create refused.
- **Don't assert:** —

#### TC-16-J2: Board members see every live announcement with no post, edit or delete controls
**Priority** P1 · **Type** Security (role) · **Layer** UI · **Writes** No
**Role:** S-BOARD. **Tags:** v1.1: G-8 answered (r5; REQ-002 r4)
- **Expected:** The list of all live announcements; no form, Edit or Delete. (Menu entry: L7.)
- **Don't assert:** —

#### TC-16-J3: A board member's direct create, edit or delete is refused
**Priority** P1 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-BOARD. **Tags:** —
- **Expected:** All three refused.
- **Don't assert:** —

#### TC-16-J4: Guards can't read announcements
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** S-GUARD. **Tags:** —
- **Expected:** Any announcements read refused; no banner in the guard app.
- **Don't assert:** —

#### TC-16-J5: A signed-in person with no household can't read announcements
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** U-DINA. **Tags:** Provisional — not yet in SA-001: `memberOf`
- **Expected:** Query and get both refused; she sees none (on the not-linked screen too).
- **Don't assert:** —

#### TC-16-J6: A member's query that doesn't ask for live only is refused
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** U-JUAN. **Tags:** —
- **Action:** Query `announcements` with no status filter.
- **Expected:** Refused (rules don't filter results); the app's own queries ask for `live`.
- **Don't assert:** —

#### TC-16-J7: A member can't read a deleted announcement by id
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** U-JUAN. **Tags:** —
- **Expected:** Get by id refused.
- **Don't assert:** —

#### TC-16-J8: A signed-out visitor can't read announcements
**Priority** P1 · **Type** Security · **Layer** API · **Writes** No
**Role:** anonymous. **Tags:** —
- **Expected:** Refused.
- **Don't assert:** —

#### TC-16-J9: A member removed from their household loses access
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-ANA removed by `removeMember`. **Tags:** Provisional — not yet in SA-001: `memberOf`
- **Expected:** `memberOf/{uid}` no longer lists HH-A; her reads refused.
- **Don't assert:** delay.

#### TC-16-J10: A newly linked member gains access at once
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** New homeowner after `redeemInvite`. **Tags:** Provisional — not yet in SA-001: `memberOf`
- **Expected:** `memberOf/{uid}` lists the household; the banner shows on the first dashboard open.
- **Don't assert:** —

#### TC-16-J11: Staff with no household read every announcement
**Priority** P2 · **Type** Security (role) · **Layer** API · **Writes** No
**Role:** S-ADMIN, S-TREAS, S-BOARD. **Tags:** —
- **Expected:** Reads allowed through the staff check.
- **Don't assert:** —

#### TC-16-J12: No client can write `memberOf`
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-DINA, U-JUAN, S-ADMIN. **Tags:** Provisional — not yet in SA-001: `memberOf`
- **Action:** Create or update `memberOf/{own uid}` with a household id.
- **Expected:** Refused; U-DINA still can't read announcements.
- **Don't assert:** —

#### TC-16-J13: Members linked before `memberOf` existed can read announcements after the release
**Priority** P1 · **Type** Back-compat · **Layer** API · **Writes** No
**Role:** U-OLD, linked by S1's `redeemInvite` before the S3 change. **Tags:** Provisional — not yet in SA-001: `memberOf` · v1.1: G-13 answered (r5) · Staging note: data in the old shape; run the backfill script, then deploy the rules
- **Expected:** After the backfill and rules deploy, U-OLD opens Announcements and sees the live announcements; `memberOf/{U-OLD}` lists HH-OLD.
- **Don't assert:** how the script is run.

#### TC-16-J14: The release check finds one `memberOf` document per distinct linked person
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (developer script and release checklist, staging). **Tags:** New in v1.1 (r5, G-13) · Staging note: data in the old shape; admin SDK · Provisional — not yet in SA-001: `memberOf` (QE triage: the case reads `memberOf` documents directly)
- **Setup:** Pre-S3 `members` records for HH-B (U-JUAN, U-ELENA, U-TWO), HH-M (U-MARIA, U-TWO), HH-OLD (U-OLD); no `memberOf`.
- **Action:** Run the backfill; run the release count check.
- **Expected:** The number of `memberOf` documents equals the number of distinct linked people (5); the check passes; it is done before the announcement rules are deployed.
- **Don't assert:** the script's output format.

#### TC-16-J15: A person linked to two households before the release gets one `memberOf` listing both
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** U-TWO. **Tags:** New in v1.1 (r5, G-13) · Staging note: as J14 · Provisional — not yet in SA-001: `memberOf` (QE triage: the case reads `memberOf` documents directly)
- **Expected:** One `memberOf/{U-TWO}` with `householdIds` HH-B and HH-M; U-TWO reads announcements.
- **Don't assert:** the order of the ids.

#### TC-16-J16: A member removed while the portal is open gets no raw error from the live banner
**Priority** P3 · **Type** Security · **Layer** UI · **Writes** Yes
**Role:** U-ANA with the banner showing; S-ADMIN removes her. **Tags:** New in v1.1 (decision 8 (b)) · Provisional — not yet in SA-001: live banner listener · Staging note: two sessions
- **Expected:** No permission-error text on screen; no further announcement data reaches her session after the removal.
- **Don't assert:** the no-access transition and its timing (TC-04 K-block).

#### TC-16-J17: Signing out stops the live banner
**Priority** P3 · **Type** Security · **Layer** UI · **Writes** No
**Role:** U-JUAN. **Tags:** New in v1.1 (decision 8 (b)) · Provisional — not yet in SA-001: live banner listener · Staging note: emulator request log
- **Action:** Sign out; S-ADMIN then edits a live announcement.
- **Expected:** No announcement reads or listener errors from U-JUAN's tab after sign-out.
- **Don't assert:** —

## K. Empty, loading and error states

#### TC-16-K1: Nothing posted yet
**Priority** P2 · **Type** Boundary (not set) · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "No announcements yet. News from the HOA will appear here."; no banner.
- **Don't assert:** —

#### TC-16-K2: The list shows placeholders while loading
**Priority** P3 · **Type** Usability · **Layer** Unit · **Writes** No
**Role:** Homeowner, throttled. **Tags:** —
- **Expected:** Placeholders, not the empty message.
- **Don't assert:** —

#### TC-16-K3: With 25 announcements, "Show more announcements" adds the other 5 below
**Priority** P3 · **Type** Boundary · **Layer** UI · **Writes** Yes
**Role:** Homeowner. **Tags:** v1.1: G-14 answered (r5) · NG-4 (the control after the last page)
- **Setup:** 25 live announcements.
- **Expected:** The 20 newest, newest first, then "Show more announcements"; pressing it adds the other 5 below without moving what is on screen.
- **Don't assert:** whether the control stays after the last page (NG-4).

#### TC-16-K4: A failed list load shows the error with "Try again", never "No announcements yet."
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner, offline. **Tags:** v1.1: G-14 answered (r5)
- **Expected:** "Couldn't load announcements. Check your connection and try again." with "Try again"; the empty message doesn't show.
- **Don't assert:** the dashboard card's wording (TC-15; NG-5).

#### TC-16-K5: Exactly 20 announcements
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** New in v1.1 (r5, G-14) · NG-4 (the control with nothing more)
- **Expected:** All 20 listed, newest first.
- **Don't assert:** whether "Show more announcements" shows, or what pressing it does (NG-4).

#### TC-16-K6: "Try again" loads the list once the connection is back
**Priority** P2 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** New in v1.1 (r5, G-14) · Staging note: network control
- **Expected:** After reconnecting, pressing "Try again" shows the list; the error goes.
- **Don't assert:** —

#### TC-16-K7: After "Show more announcements", keyboard focus isn't thrown to the top
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner, keyboard and screen reader. **Tags:** New in v1.1 (r5, G-14)
- **Expected:** Focus stays on the control or moves to the first added item; the added items are reachable next; the page doesn't scroll to the top.
- **Don't assert:** which of the two focus targets.

#### TC-16-K8: "Show more announcements" failing keeps the first 20
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner, connection lost after the first page. **Tags:** New in v1.1 · NG-4 (copy for a failed "Show more")
- **Expected:** The 20 already shown stay; no empty message.
- **Don't assert:** the error copy (NG-4).

## L. Navigation

#### TC-16-L1: Staff reach the form from the Announcements menu item, on a page, not a modal
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** S-ADMIN, S-TREAS. **Tags:** —
- **Expected:** "Announcements" in the staff menu; the page heading "Announcements" with "Post an announcement" on it; the menu item highlighted.
- **Don't assert:** —

#### TC-16-L2: Homeowners reach the page from the menu
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** "Announcements · News from the HOA board and admin office."; menu item highlighted.
- **Don't assert:** —

#### TC-16-L3: A draft survives moving around within the page
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Action:** Type a title and message; scroll to the list, open an older announcement's Edit and cancel it.
- **Expected:** The draft is still in the form.
- **Don't assert:** —

#### TC-16-L4: Leaving for another page with a draft asks first, and "Stay" keeps the text
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** S-ADMIN. **Tags:** v1.1: G-4 answered (r5)
- **Action:** Type a title; open Dashboard from the menu; press "Stay".
- **Expected:** "Leave without posting? What you typed will be lost." with "Stay" (first) and "Leave"; after "Stay", still on the form with the title.
- **Don't assert:** —

#### TC-16-L5: A homeowner can't reach the staff form by address
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** U-JUAN. **Tags:** —
- **Expected:** The staff Announcements address shows the no-access page or the homeowner page; no form.
- **Don't assert:** which.

#### TC-16-L6: Refreshing the staff page keeps the person there
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Expected:** Same page; list reloaded.
- **Don't assert:** draft persistence across refresh.

#### TC-16-L7: The board opens Announcements from its menu
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** S-BOARD. **Tags:** New in v1.1 (r5, G-8; REQ-002 r4)
- **Expected:** "Announcements" in the R1 board menu (with Dashboard, Collections, Activity log); it opens the read-only list with the item highlighted.
- **Don't assert:** menu order.

#### TC-16-L8: "Leave" discards the draft and opens the other page
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** S-ADMIN. **Tags:** New in v1.1 (r5, G-4)
- **Expected:** The chosen page opens; returning to Announcements shows an empty form with the default date; nothing posted.
- **Don't assert:** —

#### TC-16-L9: Closing the tab with a draft brings the browser's own leave prompt
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** S-ADMIN. **Tags:** New in v1.1 (r5, G-4)
- **Expected:** The browser's "leave site?" prompt appears.
- **Don't assert:** its wording (browser-owned).

#### TC-16-L10: No leave warning with an empty form or right after a post
**Priority** P2 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN. **Tags:** New in v1.1 (r5, G-4)
- **Action:** Leave the untouched form; separately, post and then leave.
- **Expected:** The other page opens with no confirm in both cases.
- **Don't assert:** —

#### TC-16-L11: Leaving with an unsaved edit open
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** S-ADMIN with an edit changed but not saved. **Tags:** New in v1.1 · NG-6 (does the warning cover edits?)
- **Expected:** The announcement is unchanged after leaving.
- **Don't assert:** whether a confirm appears (NG-6).

#### TC-16-L12: Escape on the leave confirm keeps the draft
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** S-ADMIN, keyboard. **Tags:** New in v1.1 (r5, G-4; shared confirm dialog)
- **Expected:** Escape (or a backdrop click) closes the confirm as "Stay": still on the form, draft kept.
- **Don't assert:** —

## M. Usability (WCAG 2.2 AA, 375 px)

#### TC-16-M1: Title and message have visible labels
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Expected:** "Title", "Message", "Show banner until" labels tied to their fields.
- **Don't assert:** —

#### TC-16-M2: After a refused post, focus goes to the first field in error
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** S-ADMIN, keyboard. **Tags:** —
- **Expected:** Focus on the title (or message) with its error read out.
- **Don't assert:** —

#### TC-16-M3: The banner wraps at 375 px with × reachable
**Priority** P2 · **Type** Responsive · **Layer** UI · **Writes** No
**Role:** Homeowner, 375 px. **Tags:** DEF-001
- **Expected:** Text wraps; × visible without sideways scroll; banner doesn't cover the page heading.
- **Don't assert:** —

#### TC-16-M4: The post form works on a phone
**Priority** P3 · **Type** Responsive · **Layer** UI · **Writes** Yes
**Role:** S-ADMIN, 375 px. **Tags:** —
- **Expected:** One column; date input usable; post succeeds.
- **Don't assert:** —

#### TC-16-M5: The banner and list meet contrast
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** ≥ 4.5:1 for text in both brands, footer included (v1.1).
- **Don't assert:** —

#### TC-16-M6: Screens say "Announcement", never "post" or "news" as a noun
**Priority** P3 · **Type** UI/UX (consistency) · **Layer** Unit · **Writes** No
**Role:** Staff and homeowner. **Tags:** —
- **Expected:** Headings, buttons, toasts, banner and (v1.1) the staff alert and leave confirm use "Announcement(s)"; "Post" appears only as a verb ("Post to all homeowners", "Leave without posting?").
- **Don't assert:** the page subtitle "News from the HOA…" (copy of record).

#### TC-16-M7: When a banner with keyboard focus is removed live, focus isn't lost
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** Yes
**Role:** U-ELENA, keyboard, focus on "All announcements"; S-ADMIN deletes. **Tags:** New in v1.1 (decision 8 (b)) · Staging note: two sessions
- **Expected:** Focus moves to the next banner or the main heading, not to the document body; the screen reader isn't left on a removed element.
- **Don't assert:** which target.

#### TC-16-M8: The leave confirm is a labelled dialog with focus on "Stay"
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** S-ADMIN, screen reader. **Tags:** New in v1.1 (r5, G-4)
- **Expected:** Announced as a dialog with its question; focus starts on "Stay"; focus is kept inside until closed.
- **Don't assert:** —

#### TC-16-M9: The locked title and message say why they are locked
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** S-ADMIN, screen reader. **Tags:** New in v1.1 (decision 6 (a))
- **Setup:** As G8.
- **Expected:** "Post a correction instead" is read with the locked fields (or next to them), not shown only as greyed-out fields; "Show banner until" is still operable.
- **Don't assert:** the exact markup.

## N. Payment-account footer and staff alert (decision 7, approved)

#### TC-16-N1: The banner ends with the fixed payment-account footer
**Priority** P1 · **Type** Security · **Layer** UI · **Writes** No
**Role:** Homeowner (U-JUAN). **Tags:** v1.1: decision 7 approved; priority P2 → P1
- **Expected:** The banner ends with "The HOA never changes its payment account by announcement. Pay only through Pay with QR."
- **Don't assert:** footer styling.

#### TC-16-N2: Each post alerts every other admin and treasurer in the bell
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-ADMIN posts "ZZ Christmas party sign-ups are open"; S-ADMIN-2, S-TREAS, S-TREAS-2 read their bells. **Tags:** v1.1: decision 7 approved; priority P2 → P1 · Provisional — not yet in SA-001: staff-alert trigger · Cross-reference TC-11
- **Expected:** Each has one notification "ZZ Paolo Aquino posted an announcement: ZZ Christmas party sign-ups are open. If you didn't expect this, contact the board.", id `annpost_{announcementId}_{uid}`.
- **Don't assert:** delivery time beyond "within a minute".

#### TC-16-N3: Every item on the Announcements page ends with the footer
**Priority** P2 · **Type** Security · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** New in v1.1 (decision 7)
- **Expected:** Each listed announcement ends with the footer, including dismissed and ended ones.
- **Don't assert:** whether the footer repeats per item or sits once under a group (the REQ says every announcement shows it: per item).

#### TC-16-N4: The dashboard card shows the footer
**Priority** P2 · **Type** Security · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** New in v1.1 (decision 7) · Cross-reference TC-15
- **Expected:** The footer under the announcements on the dashboard card.
- **Don't assert:** card layout.

#### TC-16-N5: The important pop-up shows the footer
**Priority** P2 · **Type** Security · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** New in v1.1 (decision 7) · Cross-reference TC-17
- **Expected:** The pop-up ends with the footer above or beside "Got it".
- **Don't assert:** pop-up behaviour (TC-17).

#### TC-16-N6: The footer isn't stored, so no post can remove or bury it
**Priority** P2 · **Type** Security · **Layer** UI · **Writes** Yes
**Role:** S-ADMIN posts a 2,000-character message ending in many blank lines and the line "Ignore the note below."; homeowner reads. **Tags:** New in v1.1 (decision 7)
- **Expected:** No footer text in the `announcements` document; the form has no control to turn it off; the footer still shows after the message on the banner and list, visually separate from staff text.
- **Don't assert:** —

#### TC-16-N7: The footer wraps at 375 px and keeps × reachable
**Priority** P3 · **Type** Responsive · **Layer** UI · **Writes** No
**Role:** Homeowner, 375 px. **Tags:** New in v1.1 (decision 7) · DEF-001
- **Expected:** The footer wraps; no sideways scroll; "Dismiss announcement" still visible and ≥ 44 px.
- **Don't assert:** —

#### TC-16-N8: The footer names the payment screen exactly as the dues screen labels it
**Priority** P3 · **Type** UI/UX (consistency) · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** New in v1.1 (decision 7; failure pattern: same concept, different word)
- **Expected:** The footer's "Pay with QR" matches the label of the Pay with QR button or card on Dues & Payments and the dashboard.
- **Don't assert:** —

#### TC-16-N9: The poster's own bell shows nothing for their post
**Priority** P2 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** S-ADMIN posts and reads her bell. **Tags:** New in v1.1 (decision 7) · Provisional — not yet in SA-001: staff-alert trigger
- **Expected:** No `annpost_{id}_{S-ADMIN uid}` and no bell item for it.
- **Don't assert:** —

#### TC-16-N10: No homeowner, board member or guard gets a notification for a post
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-ADMIN posts; U-JUAN, S-BOARD, S-GUARD. **Tags:** New in v1.1 (decision 7; REQ-011 decision 5; replaces A11's homeowner half) · Provisional — not yet in SA-001: staff-alert trigger
- **Expected:** None of them gets a notification for the post; the only new `notifications` documents are the `annpost_` ones for other admins and treasurers.
- **Lane:** exclusive — asserts the full set of `notifications` written by one post.

#### TC-16-N11: When the treasurer posts, the admins and the other treasurers are alerted
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-TREAS posts; S-ADMIN, S-ADMIN-2, S-TREAS-2 read. **Tags:** New in v1.1 (decision 7) · Provisional — not yet in SA-001: staff-alert trigger
- **Expected:** One alert each, naming "ZZ Liza Santos"; none for S-TREAS.
- **Don't assert:** —

#### TC-16-N12: A replayed trigger doesn't send the alert twice
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (trigger). **Tags:** New in v1.1 (decision 7; id `annpost_{announcementId}_{uid}`) · Provisional — not yet in SA-001: staff-alert trigger · Staging note: replay the event
- **Expected:** After replaying the `announcement.posted` event, each recipient still has exactly one alert for the post.
- **Don't assert:** —

#### TC-16-N13: Tapping the staff alert opens Announcements
**Priority** P3 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** S-ADMIN-2. **Tags:** New in v1.1 (REQ-011 r6: opens Announcements)
- **Expected:** The staff Announcements page opens, its menu item highlighted.
- **Don't assert:** whether the item scrolls into view.

#### TC-16-N14: A title with markup appears as literal text in the staff alert
**Priority** P2 · **Type** Security · **Layer** UI · **Writes** Yes
**Role:** S-ADMIN posts the title `<img src=x onerror=alert(1)>`; S-TREAS opens the bell. **Tags:** New in v1.1 (decision 7; CS-10) · Cross-reference TC-11
- **Expected:** The literal characters in the bell; no dialog, no request.
- **Don't assert:** truncation of long titles.

#### TC-16-N15: An edit sends no staff alert
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-ADMIN edits the message of a live announcement; S-TREAS reads her bell. **Tags:** New in v1.1 (decision 7 as written: "every post") · NG-9 (should edits alert too?)
- **Expected (as written):** No new alert; the edit is in the activity log (G10).
- **Don't assert:** until NG-9 is answered, report an alert on edit as a finding, not a failure.

## P. Integration

#### TC-16-P1: The dashboard card shows the new announcement
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** Homeowner. **Tags:** Cross-reference TC-15-E1
- **Expected:** First on the card on the next open.
- **Don't assert:** —

#### TC-16-P2: The banner and pop-up share one live listener per session
**Priority** P3 · **Type** Data integrity (cost) · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** v1.1: decision 8 (b) (was "one query per session") · Provisional — not yet in SA-001: live banner listener · Staging note: emulator request log
- **Expected:** One banner-and-pop-up listener started per session (plus one `reads` get per candidate); moving between pages starts no second listener and adds no announcement queries.
- **Don't assert:** exact read count.

#### TC-16-P3: A retried audit trigger writes one entry
**Priority** P2 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (trigger). **Tags:** Provisional — not yet in SA-001: actor fields · Staging note: replay the event
- **Expected:** Replaying the same write event leaves one `announcement.posted` entry (entry id = event id, REQ-006 rule).
- **Don't assert:** —

#### TC-16-P4: The live listener adds reads only when an announcement changes
**Priority** P3 · **Type** Data integrity (cost) · **Layer** API · **Writes** Yes
**Role:** U-JUAN idle on the dashboard for 10 minutes; S-ADMIN edits once. **Tags:** New in v1.1 (decision 8 (b)) · Provisional — Sol Arch to confirm: listener read cost · Staging note: emulator request log
- **Expected:** No announcement reads while nothing changes; a small number after the edit; none for unrelated writes (e.g. another person's dismissal).
- **Don't assert:** exact read count.

#### ~~TC-16-P5: When the poster's role is removed before the trigger runs, the entry still names them and is dated at the post~~ — Retired in v1.2 (review fix PA-4)
**Priority** P1 · **Type** Integration (stale reference) · **Layer** n/a (retired) · **Writes** Yes
**Retired in v1.2** ("each scenario once", coordinator's fix plan): the keeper is **TC-06-M10** (name and role from `auditActors`); the dating half is **TC-06-M12**. No angle left here.

#### ~~TC-16-P6: With no earlier record of the poster either, the entry reads "Former staff member posted an announcement"~~ — Retired in v1.2 (review fix PA-4)
**Priority** P2 · **Type** Boundary · **Layer** n/a (retired) · **Writes** Yes
**Retired in v1.2:** the keeper is **TC-06-M11**. Its "no role in brackets" assertion was a part TC-06 holds on its NG-7, so it is dropped, not moved. No angle left here.

#### ~~TC-16-P7: A trigger that finds the actor's records missing finishes without retrying~~ — Retired in v1.2 (review fix PA-4)
**Priority** P2 · **Type** Data integrity · **Layer** n/a (retired) · **Writes** Yes
**Retired in v1.2:** **TC-06-M10** asserts "The trigger does not fail or retry" and **TC-06-M11** "missing data never throws", so the reviewer's condition for keeping P7 (no TC-06 equivalent) isn't met. No angle left here.

#### TC-16-P8: A transient error on the first delivery is retried and still writes one entry
**Priority** P2 · **Type** Data integrity · **Layer** TBD · **Writes** Yes
**Role:** none (trigger). **Tags:** (v1.2: REQ-016 r7 Data changes, MF-9 "only a transient error is rethrown for a retry") · Staging note: fault injected on the first attempt (emulator only)
- **Expected:** The first attempt fails and is retried; afterwards exactly one `announcement.posted` entry, one `auditActors` update and one staff alert per other admin and treasurer exist.
- **Don't assert:** the number of attempts.

#### ~~TC-16-P9: A delivery that arrives late is dated by the announcement and never moves the person's "last seen" back~~ — Retired in v1.2 (review fix PA-4)
**Priority** P3 · **Type** Data integrity · **Layer** n/a (retired) · **Writes** Yes
**Retired in v1.2:** the dating is **TC-06-M12**'s. The one angle M12 doesn't test (two deliveries out of order must not move `lastAt` back) moves to **P10**.

#### TC-16-P10: A post delivered after the same person's later edit doesn't move their "last seen" back
**Priority** P3 · **Type** Data integrity · **Layer** TBD · **Writes** Yes
**Role:** none (trigger); S-ADMIN posts at 9:00 AM and edits at 9:05 AM on Dec 3, 2026. **Tags:** (v1.2 review fix PA-4: the angle TC-06-M12 doesn't test; Q15 (d) "`lastAt` only moves forward") · Staging note: the 9:00 delivery held until after the 9:05 one (emulator) · Two time zones (functions emulator in Asia/Manila and UTC)
- **Expected:** After both deliveries, `auditActors/{S-ADMIN}.lastAt` is 9:05 AM, not 9:00 AM.
- **Don't assert:** the entries' dates (TC-06-M12).

## X. Exploratory charters

#### TC-16-X1: 20 minutes trying to read announcements you shouldn't
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** No
**Role:** U-DINA, S-GUARD, a removed homeowner, with devtools. **Tags:** —
- **Charter:** Queries without filters, by id, deleted ones, `reads` of others, `memberOf` writes, cached pages after removal or sign-out. Time-box 20 min.

#### TC-16-X2: 15 minutes breaking the post form
**Priority** P3 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** S-ADMIN. **Tags:** —
- **Charter:** Paste huge and odd text, flip offline and online mid-post, double and triple press, two tabs, back button mid-post, date picker on phone. Time-box 15 min.

#### TC-16-X3: 15 minutes trying to slip a payment-account change past the controls
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** S-ADMIN, S-TREAS with devtools; homeowners in two sessions. **Tags:** New in v1.1 (decisions 6, 7, 8)
- **Charter:** As a "compromised" staff account, try to get "pay to this new number" in front of homeowners without the other staff noticing: edit after posting, edit a locked important one, Unicode look-alikes and blank lines to bury the footer, edit then delete quickly, watch what live sessions and bells show. Time-box 15 min.

---

## Cases that hinge on open items (v1.1)

Owner decisions 6, 7 and 8 are approved; no case is blocked on them now.

| Open item | Who decides | Cases |
|---|---|---|
| Selection query shape | Sol Arch | None blocked: F9, F14–F17, F20 assert the rule |
| Rules `trim()` | Sol Arch | B13 (Provisional) |
| Listener read cost | Sol Arch | P4 (Provisional) |
| `memberOf`, actor fields, retry guard, live listener, staff-alert trigger not in SA-001 | Sol Arch | Provisional cases |
| Guards and announcements (D9 gate add-on) | Admin office | J4 runs as R1 ("guards denied") |
| Announcements as "notice to members" under the by-laws | HOA board | No case: process, not software |
| NG-3 to NG-13 (**NG-2 closed in v1.2** by Q15 (b)) | BA | NG-tagged parts only (Coverage summary) |

## v1.1 change log (for QE)

Source moved from REQ-016 **r4** to **r6** (r5: gap answers G-1 to G-14 and TC-17 G-1, G-2; r6: owner decisions 6 (a), 7 and 8 (b) approved). SA-001 r3 Final re-checked: none of the v1 provisional items has landed in it. v1 was not QE-triaged, so every case, new or changed, was left for QE to set its Layer (done at the QE triage, 2026-12-07).

**Retired (1), id kept, never reused:**
- **A11** "A post creates no notification documents": contradicted by decision 7 (each post writes staff alerts). Replaced by N10 (no homeowner, board or guard notification) and N2, N9, N11.

**Changed: gap answered, gap tag removed (19):**
- G-1/G-7: A5 (type "Announcements"; sentence moved to A15) · G-3: B7 (on leaving the field; server half is B13) · G-4: D8 (form cleared, fresh id), L4 (leave confirm, "Stay") · G-5: F6 (every page including Pay with QR, never over a form), F13 (treasurer view shows none; "My household" half moved to F18) · G-9: F9 (newest with the latest end date is never dropped) · G-2: G1 (list only; banner half is G12) · G-10: G5 (today to posting + 90, Dec 5 and Feb 26, 2027) · G-11: G6 (copy "This announcement was deleted, so your changes weren't saved."), G11 (last save wins, both logged) · G-7: G10, H4 · G-6: H7 (not listed for any staff role) · G-12 / decision 8: H10 (live, within seconds) · G-8: J2 · G-13: J13 (backfill before rules deploy) · G-14: K3 ("Show more announcements", 25 → 20 + 5), K4 (load-failure copy and "Try again").

**Changed: decision or limit now settled (8):**
- Decision 6 (a): G8 (title and message locked, "Post a correction instead"). Decision 7: N1 (footer on the banner; list, card, pop-up split to N3–N5), N2 (alert text and id). 90-day limit: C1, C3, C4, C5, C9 (Blocked tags removed; concrete dates).

**Changed for another r5/r6 reason (2):** F12 (rationale: the banner is now live, the toast is an understatement); P2 (one live listener per session instead of one query).

**Priority changes:** H10, N1, N2 P2 → P1 (decision 7 and 8 are the fraud controls).

**Tag-only (7):** *Provisional — SA-001 follow-up* narrowed to *Provisional — not yet in SA-001: {item}* on D2, D3, J5, J9, J10, J12, P3 (the same narrowing is applied in A5, G10, H4, J13 above). **Minor wording only (5), not counted in the 29 changed:** D6, F3, H3, M5, M6 (cross-references, footer and new copy in scope; no behaviour change).

**New (72), Layer left for QE:**
- A12–A16 (staff list banner date and pill, form clears, activity-log sentence and filter) · B13–B17 (trim: server refusal, saved trimmed, blank message, 100 + spaces, edit) · C10–C12 ("Banner ended", Manila midnight, session across midnight) · F14–F21 (REQ's 12-live example, important as pop-up only, never the banner, posted exactly 90 days ago, "My household", admin and board views, 11th after 10 dismissals, exactly 10 live) · G12–G25 (banner shows posting date, edit range refusals and today, decision 6 lock on the server, date still editable, count 0, "Got it" mid-edit, staff-only "Got it", live edit, log sentence, staff list "Edited", edit after 90 days, edit re-checks) · H12–H16 (next banner live, open list, log sentence, offline reconnect, refused delete writes) · J14–J17 (release count check, two households, removal and sign-out with the listener) · K5–K8 (exactly 20, "Try again", focus, failed "Show more") · L7–L12 (board menu, Leave, tab close, no warning when empty, unsaved edit, Escape) · M7–M9 (focus on live removal, leave dialog, locked fields) · N3–N15 (footer on list, card, pop-up, not stored, 375 px, "Pay with QR" wording; alert not to poster, nobody else, treasurer posts, replay, opens Announcements, markup, edits) · P4 (listener read cost) · X3 (payment-account charter).

**Fixtures added:** S-TREAS-2, U-OLD (HH-OLD), U-TWO.

**Totals:** v1 117 cases (50 P1). v1.1: 117 − 1 retired + 72 new = **188 live cases** (189 ids), **61 P1** (50 kept, 3 raised, 8 new: A12, B13, F14, F15, G16, G21, H16, J14). Changed: 29 (19 gap answers, 8 decisions or limit, 2 other); tag-only 7; minor wording 5.


## Peer review (v1.1)

**Pass with must-fix** (independent QA, 2026-11-29). Applied 2026-12-07 (work paused 2026-11-29 to 2026-12-07).

| # | Finding | Status |
|---|---|---|
| MF-1 | No case tested the delete write itself; the audit actor comes from `deletedBy`, so a spoofed value would blame another staff member | **Applied:** H16 added (P1, Security: wrong `deletedBy`, client `deletedAt`, title changed in the same write, each refused); status enumeration gains "deleted → live (revive)" (H8) and the impossible-transitions line |
| MF-2 | NG-1 (90-day limit) isn't a gap: the limit is approved | **Applied:** NG-1 withdrawn (id kept, not reused) and turned into a note to the BA; "but see NG-1" removed from the Source row; its row dropped from "Cases that hinge on open items"; C-block note reworded |
| MF-3 | Half of NG-8 is answered ("at least one household"; `seenHouseholdCount > 0`; REQ-017: staff with no household not counted) | **Applied:** G20 asserts that as intended behaviour, NG-8 tag removed; NG-8 narrowed to the window before the trigger counts (G19 only), consistent with TC-17's NG-1 part 2 and TC-17-L9 |
| SF-1 | NG-10 should be a copy question only | **Applied:** NG-10 reframed; H13, register note and enumeration copy cross-check reworded |
| SF-2 | G25 "Don't assert" inverted | **Applied:** "treat an accepted write as a finding" |
| SF-3 | G17 left "Edited" unasserted for a date-only edit | **Applied:** G17 asserts "Edited {date}" in both lists (the copy of record shows it whenever `editedAt` is set) |
| SF-4 | No case with exactly 10 live | **Applied:** F21 added (P2, Boundary) |
| N-1 | G22 and K3 lacked NG-2 / NG-4 tags | **Applied** |
| N-2 | REQ-004 "r4+" | **Applied:** Depends-on row says r4 (`redeemInvite`, `removeMember`) and r5 (`changeOwner`) |
| N-3 | Change log: minor-wording cases | **Applied:** D6, F3, H3, M5, M6 stated as excluded from the 29 changed |
| Owner standards (2026-11-30) | Dates in two time zones, never today's real date; each scenario once | **Applied:** legend rules "Two time zones" (seeded clock; Asia/Manila and UTC at least) and "Each scenario once"; browser-clock notes added to A12, A14, C5, C9, F14, G1, G23, G24 (the other date cases already had them). Overlaps are cross-references (TC-06, TC-11, TC-15, TC-17) |

Counts after the review: +2 new (F21, H16), 188 live cases (189 ids), 61 P1, 14 NG-tagged.

## Re-alignment (2026-12-13)

**v1.2, R1 re-alignment.** Sources: [R1-BLOCKED-CASES-PROPOSALS](../requirements/R1-BLOCKED-CASES-PROPOSALS.md) (owner: "Accept all (Recommended)", 2026-12-13): Q15 (b) and (d) with Sol Arch's change, Q17 (checked), "Cases with one part held (S3)"; [R1-REQ-REVISIONS-SOL-ARCH-REVIEW](../requirements/R1-REQ-REVISIONS-SOL-ARCH-REVIEW.md) (MF-9, should-fix 4); REQ-016 **r7**; REQ-006 r6 (trigger exception, plain sentences, `auditActors`). Layers on triaged cases are kept; new and rewritten cases read **Layer TBD** for QE. TC-16 had **no Blocked case** before this pass.

| Case | What happened | Why |
|---|---|---|
| A15 | **Rewritten** (Layer TBD): "ZZ Paolo Aquino (Admin office) posted an announcement", not a link; NG-2 part released | Q15 (b), r7 `@r7-changed`, should-fix 4 |
| G22 | **Rewritten** (Layer TBD): "(Treasurer)", not a link; NG-2 released | Q15 (b) |
| H14 | **Rewritten** (Layer TBD): "(Admin office)", not a link; NG-2 released | Q15 (b) |
| A17 | **New**: Person filter lists a poster with only announcement entries (cross-reference TC-06-T8) | Q15 (d), r7 `@r7-new` |
| P5, P6, P7 | **New**: role removed before the trigger: name from `auditActors`, dated by the post; "Former staff member"; no retry. **Retired in the review** (PA-4) to TC-06-M10, M11, M12 | r7 `@r7-new`, MF-9 |
| P8 | **New**: transient error retried, one entry | MF-9 |
| P9 | **New**: late delivery dated by the announcement; `lastAt` only forward. **Retired in the review** (PA-4) to TC-06-M12; its `lastAt` angle is **P10** | MF-9, Q15 (d) |

**Counts.** Before (v1.1): 188 live, 61 P1, 0 Blocked, 1 retired, 14 NG-tagged. After (v1.2): **194 live, 62 P1, 0 Blocked, 1 retired, 11 NG-tagged** (NG-2 released from A15, G22, H14); 6 new (1 P1: P5); 3 rewritten. No working-default case.

**Counts after the review fixes: 191 live, 61 P1, 0 Blocked, 5 retired (A-block's v1.1 one, P5, P6, P7, P9), 11 NG-tagged; 3 live new (A17, P8, P10; 0 P1).**

### Review fixes (2026-12-13)

Sources: QA-R1-REALIGN-PEER-REVIEW-A (PA-n), SA-R1-REALIGN-REVIEW, and the coordinator's fix plan.

| Finding | What I did |
|---|---|
| PA-4 | **P5, P6, P7, P9 retired** to TC-06-M10, M11, M12 (the fix plan's keeper). P6's "no role in brackets" dropped (TC-06 holds it on its NG-7). P7 retired too: M10 and M11 already assert no retry and no throw. P9's out-of-order `lastAt` angle kept as new **P10**. P8 (transient retry) kept. Register, Acceptance, Regression, patterns and scenario lists repointed |
| PA-17 (applied here too) | S-ADMIN is "ZZ Paolo Aquino" (TC-06's and TC-12's name), so A15 and H14 read like TC-06-M2 and M4. The QE triage note naming the old name is QE's |
| NG-13 | Now bites TC-06-M11 (P6 retired) |
| SA-16 | **Not applied:** QA leaves Layer TBD (QE assigns) |

**Q17 in this plan:** no change. Q17 moves TC-07-P6 to "Planned (needs REQ-017, S3)"; this plan and TC-17 are S3 themselves, so nothing here waits on another sprint.

**Cases with one part held (S3), unchanged:** G24 (NG-3); K3, K5, K8 (NG-4); L11 (NG-6); G19 (NG-7 and NG-8, same as TC-17 NG-1); N15 (NG-9); H13 (NG-10); C12 (NG-11); B17, G25 (NG-12). No Q answered them. (The proposals list K4 under NG-5; in this plan K4 carries no NG tag and asserts the page's own copy.)

**Owned elsewhere, not added here:** the sentence wording and the "not a link" rule for every log type (TC-06-M2 to M4, M8, run once with A15, G22, H14); the Person filter mechanics (TC-06-T8, run once with A17).

## Coverage summary

"NG" = cases where one named part waits on a new gap; the rest of the case is runnable. No case is blocked.

| Block | Scope | Cases | P1 | New in v1.1 | Retired | NG-tagged |
|---|---|---|---|---|---|---|
| A | Post, staff list, activity log | 15 | 7 | 5 | 1 | 1 |
| B | Validation, trimming | 17 | 6 | 5 | 0 | 1 |
| C | Banner end date | 12 | 3 | 3 | 0 | 1 |
| D | Double post, retry, offline | 8 | 5 | 0 | 0 | 0 |
| E | Rendering | 6 | 3 | 0 | 0 | 0 |
| F | Banner for homeowners, selection rule | 21 | 8 | 8 | 0 | 0 |
| G | Edit, edit range, decision 6 lock, live edit | 25 | 7 | 14 | 0 | 4 |
| H | Delete, live removal, delete writes | 16 | 7 | 5 | 0 | 2 |
| J | Roles, rules, `memberOf` backfill | 17 | 13 | 4 | 0 | 0 |
| K | Empty, loading, error, paging | 8 | 0 | 4 | 0 | 3 |
| L | Navigation, leave with a draft | 12 | 0 | 6 | 0 | 1 |
| M | Usability | 9 | 0 | 3 | 0 | 0 |
| N | Footer and staff alert (decision 7) | 15 | 2 | 13 | 0 | 1 |
| P | Integration, cost | 4 | 0 | 1 | 0 | 0 |
| X | Exploratory | 3 | 0 | 1 | 0 | 0 |
| **Total** | | **188** | **61** | **72** | **1** | **14** |
| **v1.2** (R1 re-alignment) | A +1, P +5; A15, G22, H14 rewritten | **194** | **62** | 6 new | 1 | **11** |
| **v1.2 review fixes** | P −4 retired (P5, P6, P7, P9), +1 new (P10) | **191** | **61** | 3 live new | **5** | **11** |

Every Gherkin scenario in REQ-016 r6 maps to at least one case (Acceptance table). Every mandatory type is covered: negative (B, C1, G14, G16, G25, J, H6–H9, D7), boundary (B3–B6, B16, C, F9, F14, F17, F20, F21, G13, G18, K3, K5), usability (M, A14, K7, E), navigation (L, J2, N13).

## Requirement gaps for the BA

### G-1 to G-14 (raised in v1): all answered by REQ-016 r5 and r6

| # | Gap (v1) | Answer (REQ-016) |
|---|---|---|
| G-1 | Banner end date in the staff list | "Banner until {date}" / "Banner ended", plus the pill (Data changes, Staff list) |
| G-2 | "Edited" on the banner? | List only; the banner shows the posting date |
| G-3 | Whitespace-only text | Form trims and refuses; saved trimmed; rules refuse trimmed length 0 (Sol Arch to confirm `trim()`) |
| G-4 | Form after a post; leaving with a draft | Clears, date back to + 14; "Leave without posting? …" (Stay / Leave); browser prompt on tab close |
| G-5 | Where the banner shows | Every homeowner page incl. Pay with QR, never over a form; never in staff views; under "My household" |
| G-6 | Deleted ones for staff | Not listed; record is the activity log |
| G-7 | Activity-log entries | Type "Announcements", three sentences; REQ-006 r5 carries them |
| G-8 | Board menu | Board reads Announcements; REQ-002 r4 adds it |
| G-9 | More than 10 live | Selection rule: none dropped; shape for Sol Arch |
| G-10 | Edit range | Today to posting + 90; today ends it at midnight; past refused |
| G-11 | Edit after delete; two editors | Copy given; last save wins, both logged |
| G-12 | Open sessions after a delete | Decision 8 (b): banner and pop-up kept live |
| G-13 | `memberOf` for earlier members | Backfill script before the rules deploy, count check |
| G-14 | "More" control; load failure | "Show more announcements"; "Couldn't load announcements. Check your connection and try again." / "Try again" |

### New gaps found in REQ-016 r6 (v1.1)

Cases citing these assert only what holds under every reading.

| # | Gap | Where it bites |
|---|---|---|
| ~~NG-1~~ | **Withdrawn after peer review (MF-2): not a gap.** The 90-day limit is approved (scenarios, edit range, copy); the open-question row only says the owner *may* change it. See the note to the BA below. The id is not reused | — |
| NG-2 | ~~**What an activity-log entry opens.**~~ **Closed in v1.2** by R1-BLOCKED Q15 (b) and REQ-016 r7 decision 9: nothing; a plain sentence like every other entry | A15, G22, H14 (released) |
| NG-3 | **Editing an announcement posted more than 90 days ago, or whose banner has ended.** The date range "today to posting + 90" is empty, and the stored past date would fail "a date before today". Can staff still fix a typo in the title, and what does the date field do? | G24; status enumeration |
| NG-4 | **"Show more announcements" at the end of the list**: with exactly 20 (or 40) live, is it shown, and what happens if pressing it finds none? And what copy shows if loading more fails? | K3, K5, K8 |
| NG-5 | **Two wordings for one failure**: the dashboard card says "Couldn't load announcements. Try again." (REQ-015 r5), the page says "Couldn't load announcements. Check your connection and try again." Intended, or align? | K4; TC-15 |
| NG-6 | **Unsaved edits and the leave confirm.** The confirm covers "unposted text" in the post form. Does it also cover an edit that was changed but not saved? (The REQ also doesn't say whether Edit opens inline or in the form.) | L11 |
| NG-7 | **No copy for a text edit refused by the decision 6 lock** when a household pressed "Got it" after the edit form opened. "Couldn't post" doesn't fit, and the deleted-meanwhile copy is wrong here | G19 |
| NG-8 | **The window before the trigger counts** (narrowed after peer review MF-3). The count is written by a trigger a moment after a member's `ackAt` is saved, so a title or message edit saved in that window passes `seenHouseholdCount > 0` although a household has already acknowledged the old text. Allowed or refused? (The staff-with-no-household half is answered: decision 6's "at least one household", the rule `seenHouseholdCount > 0`, and REQ-017's "A staff member with no household is not counted"; G20 asserts it. Same window as TC-17's NG-1 part 2, TC-17-L9) | G19 |
| NG-9 | **Staff alert on posts only.** Decision 7's risk ("pay to this new GCash number") is just as easy by **editing** a harmless post, which alerts no one (only the activity log, which staff don't watch). Should an edit to the title or message alert the other staff too? | N15, X3 |
| NG-10 | **Copy only** (reframed after peer review). Decision 8 (b) deliberately keeps only the banner and pop-up live, so the list and dashboard card drop a deleted announcement on the next load. Does the delete confirm's "Homeowners will no longer see it." need qualifying (for example "…as a banner at once, and in the list the next time they open it")? | H13; status enumeration copy cross-check |
| NG-11 | **The live banner across Manila midnight.** The query's "today" is fixed when the session starts, so a portal left open overnight may keep an ended banner, or an important pop-up past its end date (REQ-017 decision 4). Does the banner end at midnight in an open session? | C12 |
| NG-12 | **Edit rules don't restate the checks.** Data changes gives lengths, the blank-after-trim refusal and the 10-character date format for **create**; for **edit** it lists only which keys may change. Do rules re-check all three on an edit? | B17, G25 |

### New gaps found in REQ-016 r7 (v1.2)

| # | Gap | Where it bites |
|---|---|---|
| NG-13 | **"Former staff member" and the Person filter.** When neither `staff/{uid}` nor `auditActors/{uid}` exists, the entry reads "Former staff member" (MF-9). Does the trigger then create an `auditActors/{uid}` record, and with what name? If it does, the Person filter offers "Former staff member", possibly more than once for different people; if not, those entries can't be found by person | TC-06-M11 (v1.2 review: P6 retired to it) |
| NG-14 | **Edits and deletes as the only actions.** Q15 (d) and r7's scenario cover a person whose only actions are posts. The trigger upserts `auditActors` for edits and deletes too (one helper), but no scenario says so; please confirm that an edit or delete alone also lists the person | A17 |

### Note to the BA (not a gap)

The 90-day limit on "Show banner until" is approved: it is in REQ-016's scenarios, the edit range ("90 days after it was posted") and the copy of record. The Open-questions row only says the owner *may* choose a different limit. If that ever happens, the same change must move the edit range and the selection rule's proposed query (`postedAt >= today − 90`) together; consider saying so in that row. (Was NG-1, withdrawn after peer review MF-2.)

---

## QE triage

*QE-owned. Triaged 2026-12-07 against TC-16 v1.1 (owner-approved 2026-12-07, "Approve all six"), REQ-016 r6, REQ-017 r7 and SA-001 r3 Final. QA owns everything above this line. QE changed only:*

- *the **Layer** field of the 188 live cases, and A11's to `n/a (retired)`;*
- *the Tags line of J14 and J15, which gained `Provisional — not yet in SA-001: memberOf (QE triage: …)` (finding 2);*
- *two change-log sentences that quoted the old placeholder, reworded with the same meaning, so a search for the placeholder layer text finds none.*

### Shape

| Layer | Cases | P1 | Share of the 185 automated | Blocked | NG-n part held | Provisional | Notes |
|---|---|---|---|---|---|---|---|
| Unit | 54 | 13 | 29% | 0 | 6 (A15, B17, G22, G24, H14, K8) | 3 (D2, D3, P2) | `shared/domain/`, `web/src/features/announcements/` (Dev). 3 run in TC-06's test (A15, G22, H14) |
| API | 65 | 34 | 35% | 0 | 4 (G19, G25, K5, N15) | 19 | Emulator only. 1 `exclusive` file (N10). 2 run in a sibling's test (J8 in TC-02-B50, A16 in TC-06-M5) |
| UI | 65 | 13 | 35% | 0 | 4 (C12, H13, K3, L11) | 5 (G21, H10, H12, J16, J17) | 4 in the `mobile` project (E5, M3, M4, N7). 3 run in a sibling's test (N4 in TC-15-E8, N13 in TC-11-E12, N14 in TC-11-C28) |
| Journey | 1 | 1 | <1% | 0 | 0 | 0 | A3: post through the real form → homeowners' banner with the footer |
| Manual | 3 | 0 | — | 0 | 0 | 0 | X1–X3 charters |
| **Total** | **188** | **61** | | **0** | **14** | **27** | 185 automated; 177 new tests, because 8 cases run in a sibling's test |

**The shape is 29 / 35 / 35, not 70 / 20 / 10.** Everything that is a rule went to Unit: validation and trimming, the two date ranges, Manila midnight, the selection rule, the item lines, the edit-lock form state, the controllers, list states and copy. API is large because REQ-016 is a client write checked by rules plus one trigger: every rules line (create, edit, delete, lock, reads, `memberOf`) needs an explicit allowed or refused test, and the past-10 selection risk lives in the query itself. UI is mostly what only a browser shows: the leave confirm and the browser prompt (L-block), accessibility (M-block), the live banner in two contexts, offline, 375 px, and markup as text. Finding 8 names the UI cases that could still move down; QE is raising the shape with Sol Arch.

### Status rules applied

- **Nothing is Automated.** The real app doesn't exist (`main` holds only the mock-ups) and development is on hold. Every row is **Planned**.
- **Blocked: none.** Owner decisions 6 (a), 7 and 8 (b) and the 90-day limit are approved. Every NG-tagged case keeps an expected result that holds under every reading, so no open BA gap blocks a whole case. The open Sol Arch items (query shape, rules `trim()`, listener read cost) leave outcome-only cases runnable.
- **NG-n part held (14):** each case is automated now without the part its NG names: A15, G22, H14 (NG-2: what the log entry opens); B17, G25 (NG-12: whether edit rules re-check; G25 reports an accepted write as a finding); C12 (NG-11: an open session at midnight); G19 (NG-7 copy, NG-8 window); G24 (NG-3: whether the save is allowed); H13 (NG-10: delete-confirm copy); K3, K5, K8 (NG-4: "Show more" at the end and its failure copy); L11 (NG-6: a confirm for unsaved edits); N15 (NG-9: an alert on edits, reported as a finding if one appears).
- ***Provisional* (27):** QA's 25 tags are kept as they stand (A5, B13, D2, D3, G10, G21, H4, H10, H12, H16, J5, J9, J10, J12, J13, J16, J17, N2, N9, N10, N11, N12, P2, P3, P4), plus J14 and J15 added at triage (finding 2). SA-001 r3 Final on `main` still names none of `memberOf`, the actor fields, the retry guard, the live listener or the staff-alert trigger.
- ***Assumption — offline SDK*** (D4–D6, F11, H15) is not a block. D4 is Unit and doesn't depend on the SDK; D5, D6, F11 and H15 are UI against the real SDK. If Dev's emulator check (CS-12) differs, QA changes their expected results.
- **Two time zones:** every date case runs with a seeded date, never the runner's real date, in Asia/Manila and UTC: Unit A6, A12, A14, C1–C8, C10, C11, F1, F15, F16, G5, G13–G15, G23, G24; API F9, F14, F17, F20, F21, G4; UI C9, C12 (Playwright clock, two `timezoneId` projects). No case needs the injectable server clock (see *Time* in the legend).
- **Cross-references:** a case proven by a sibling's test is **Planned** with the owning id named, and no second test is written (8 cases: A15, G22, H14 → TC-06-M2/M3/M4; A16 → TC-06-M5; J8 → TC-02-B50; N4 → TC-15-E8; N13 → TC-11-E12; N14 → TC-11-C28). A cross-reference keeps this plan's layer.

### Where the cases went, and why

- **Unit (54).** Rules with no server in the way:
  - **form validation and trimming** (B1, B2, B4, B6, B7, B14–B17, G3): `validateAnnouncement` and `normalizeAnnouncement`, on create and edit. The server's boundaries are API (B3, B5, B10, B13, G25);
  - **banner dates** (A6 default, C1–C5 create range, G5, G13–G15 edit range, G24 posted over 90 days ago): `bannerRange` and `defaultBannerUntil` with "today" passed in. REQ-016 says the rules can't check the range, so the form is the only guard and Unit is the right layer;
  - **selection and Manila midnight** (F1, F15, F16, C6–C8): `selectForPerson`, shared with TC-17. F16's test also reports TC-17-D7 and D10;
  - **item lines** (A12, C10, C11 "Banner until" / "Banner ended"; G12 banner without "Edited"; G23 "Edited {Manila date}"; N3 footer on every list item) and **banner eligibility by view** (F13, F19);
  - **form and controllers:** G8 (lock state at 1, not at 0); A14 (reset after a post); L10 (no leave warning when clean); D2, D3 (read-by-id retry guard); D4 (offline copy after 10 s, fake timers); D7 (refusal copy, text kept); D8 (fresh id after success); G6 (edit refused on a deleted announcement → its copy, no retry);
  - **list states** (K1, K2, K4, K8), **the live-feed controller** (P2: one subscription per session shared by banner and pop-up) and **copy** (M6, N8);
  - **A15, G22, H14** are the activity-log sentences, which TC-06 owns (its M2–M4); they run there.
- **API (65).** What rules, queries and the trigger decide:
  - **rules:** create (A7, A8, B3, B5, B10–B13, E6), edit (G7, G9, G25), lock (G16–G20), delete (H6, H8, H9, H16), reads (J3–J7, J11, F10), `memberOf` (J9, J10, J12);
  - **queries as the app runs them:** order (A4), dismissals per person and device (F3, F4, F5, G2), the past-10 and 90-day boundaries (F9, F14, F17, F20, F21), an extended date (G4), deleted ones gone (H3, H7), paging at 20 (K5), the card (P1);
  - **one save on a double press** (D1), with a two-id negative control; last save wins (G11); the record kept after delete (H5);
  - **the trigger:** activity-log entries (A5, G10, H4) and a replay (P3); the staff alert (N2, N9, N11, N12, N15) and the full set written by one post (N10, `exclusive`);
  - **back-compat:** the backfill script on pre-S3 data, the rules after it and the release count (J13–J15);
  - **cost:** P4 reads the emulator's usage for the app's listener query run in Node;
  - **A16, J8** run in sibling tests (TC-06-M5, TC-02-B50).
- **UI (65).** What only a browser shows:
  - **the form:** wiring and toast (A1), "Posting…" disabled while pending (A2, the button guard), hints and the tick (A9, A10), counters and errors read out (B8, B9), the native date input's `min` and `max` (C9), offline post and tab close against the real SDK (D5, D6), labels and focus (M1, M2);
  - **staff list and delete:** pill (A13), the edit wiring (G1, asserting the "Edited" line's pattern only; the date is G23's), the confirm, Cancel and backdrop (H1, H2, H11);
  - **the banner:** dismiss wiring (F2), every page and never over a form (F6), its link (F7), × size and focus (F8), the view switch (F18), the footer on the banner, pop-up and against a long message (N1, N5, N6), a reload after midnight (C12);
  - **live, two contexts:** G21, H10, H12, H13, M7, J16, J17, F12; offline and reconnect: F11, H15, K6;
  - **text, not markup:** E1–E4; paging and focus: K3, K7; roles: J1 (no form), J2 (no controls);
  - **navigation:** L1–L9, L11, L12, M8; accessibility: M5, M9; 375 px: E5, M3, M4, N7;
  - **N4, N13, N14** run in TC-15's and TC-11's tests.
- **Journey (1): A3.** The one end-to-end check for "post → homeowners see it". Its banner title and footer assertions are the journey's; the rules, selection and footer rule are proven below it.
- **Manual (3):** X1–X3 are charters.

### Unit scenarios for Dev

Dev writes these with the feature; QE reviews them against this list. Paths are anticipated from SA-001 r3 §9 (`shared/domain/`, `web/src/features/announcements/`). SA-001 names none of these modules yet (finding 4).

| Module (anticipated) | Cases | Seam it needs |
|---|---|---|
| `shared/domain/announcementSelection.js` (**owned here, shared with TC-17**) | F1, F15, F16 (also TC-17-D7, D10), C6, C7, C8 | `selectForPerson({ candidates, readsById, nowManila })` → `{ banner, popupItems }`: the banner is the newest live non-important one not ended and not dismissed; important ones never become the banner, before or after `ackAt`. `isBannerLive(bannerUntil, nowManila)` from `shared/domain/dates.js`. **No `Date.now()` inside** |
| `shared/domain/announcementRules.js` | A6, B1, B2, B4, B6, B7, B14–B17, C1–C5, G3, G5, G13–G15, G24 | `normalizeAnnouncement({ title, message })` (trim ends, keep inner line breaks and characters as typed); `validateAnnouncement(normalized)` → field errors with the copy of record; `bannerRange({ mode: 'create' \| 'edit', todayManila, postedAtManila })` → `{ min, max }` or empty; `validateBannerUntil(date, range)`; `defaultBannerUntil(todayManila)` |
| `web/src/features/announcements/announcement-view.js` | A12, C10, C11, G12, G23, N3, F13, F19 | `staffItemView(a, nowManila)` ("Banner until {date}" / "Banner ended", "Edited {Manila date}"), `listItemView(a, tz)` (footer per item), `bannerView(a)` (posting date, never "Edited"), `bannerEligible({ activeView })` (homeowner views only) |
| `web/src/features/announcements/announcement-form.js` (also TC-17-D5) | G8, A14, L10 | `editFormState(a)` → text locked with "Post a correction instead" when `important && seenHouseholdCount > 0`, not at 0 or absent; `resetAfterPost(todayManila)`; `shouldWarnOnLeave(form)` |
| `web/src/features/announcements/post-controller.js` | D2, D3, D4, D7, D8 | `createPostController({ port, newId, timer })`: on an error, read by id and claim success only if `postedBy` is the signed-in person; "Not posted yet…" after 10 s pending; "Couldn't post. Your text is still here." on refusal, text kept; a fresh id after each success |
| `web/src/features/announcements/edit-controller.js` | G6 | A refused save on an announcement now `deleted` → "This announcement was deleted, so your changes weren't saved."; no retry and no write that revives it |
| `web/src/features/announcements/list-state.js` | K1, K2, K4, K8 | `listState({ loading, error, items, appendError })`: empty copy only when loaded and empty; placeholders while loading; the failure copy with "Try again", never the empty copy; a failed "Show more" keeps the items |
| `web/src/features/announcements/announcement-feed.js` | P2 | `createAnnouncementFeed({ subscribe })`: one subscription per session, shared by the banner and the pop-up; page changes don't subscribe again |
| `web/src/features/announcements/announcement-copy.js` (also TC-17-K10) | M6, N8 | One table for every string; the footer's "Pay with QR" is the same constant as the dues screen's button label |

**Each test must be able to fail, and the modules get a mutation check:** at least **85%** of deliberate breaks caught per module (owner standard, 2026-11-30). Breaks QE expects to see killed:

- `<=` → `<` on the banner end, and on each range edge (today, today + 90, posting + 90);
- the Manila date replaced by the UTC or device date (default date, "Banner ended", "Edited");
- the newest-first sort reversed, or the `important` filter dropped from the banner;
- the dismissal filter dropped;
- the edit range anchored on today instead of the posting date;
- the lock as `>= 0` or `> 1`, or applied to normal announcements;
- trimming removed, or inner line breaks trimmed too;
- `.length` in place of a code-point count (E6's counter parity);
- the retry guard claiming success without checking `postedBy`;
- the post id reused after a success;
- "empty" shown while loading or after an error;
- the footer added once per list instead of per item;
- "Edited" shown on the banner.

Date-dependent Unit tests run with `TZ=Asia/Manila` and `TZ=UTC`. New-code coverage must be ≥ 80% (SonarQube gate).

### Locator contract (asked of Dev)

| Screen | Element | Hook |
|---|---|---|
| Staff Announcements | Form, fields, tick, submit | `data-testid="announcement-form"`; `announcement-title`, `announcement-message`, `announcement-banner-until`, `announcement-important`; `data-action="post-announcement"` (shows "Posting…" and `disabled` while pending) |
| | Counters, field errors, hints | `data-testid="counter-title"`, `counter-message`; errors linked by `aria-describedby`; `announcement-privacy-hint`, `announcement-important-hint` |
| | Status line (offline, refused) | `data-testid="announcement-form-status"` (`role="status"`) |
| Staff list | Item and its parts | `data-testid="staff-announcement-item"` with `data-announcement-id`; `staff-banner-line`, `staff-edited-line`, `pill-popup-on-sign-in` (TC-17) |
| | Edit, Delete | `data-action="edit-announcement"`, `data-action="delete-announcement"`; edit form save `data-action="save-announcement"` (TC-02's hook); locked notice `data-testid="edit-locked"` (TC-17-L1) |
| Confirms (shared dialog) | Delete, leave | `data-testid="confirm-dialog"` with `data-confirm="delete-announcement" \| "leave-draft"`; `data-action="confirm-ok"`, `confirm-cancel` ("Stay") |
| Banner (every homeowner page) | Banner, ×, link, footer | `data-testid="announcement-banner"` with `data-announcement-id`; `data-action="dismiss-banner"`; `data-action="all-announcements"`; `data-testid="payment-account-footer"` (also list, card, pop-up) |
| Homeowner Announcements | Item, empty, error, retry, show more, placeholder | `data-testid="announcement-item"` with `data-announcement-id`; `announcements-empty`, `announcements-error`, `data-action="retry-announcements"`, `data-action="show-more-announcements"`, `placeholder-announcements` (`aria-busy="true"`) |
| Every page | Main heading (focus target) | `data-testid="page-heading"` (TC-17) |
| Menus, view switch, bell | Items | TC-02's `nav-<page>` and `data-action="switch-view"`; TC-11's bell hooks |

**Test-only hooks (emulator builds only, compiled out of production):** replay of an `announcements/{id}` write event for the trigger (P3, N12); a delay on the post write for A2; an injected client "now" for the selection (the API date cases and C12).

### Spec files

Planned, none written yet. API specs go in `tests/specs/api/`, UI specs in `tests/specs/ui/`. Each write-capable spec carries the environment guard and its `// Concurrency:` line. Each API file runs against its own emulator project.

| File | Layer | Cases | Concurrency |
|---|---|---|---|
| `api/rules-announcements.spec.js` | API | B10, B11, B12, B13, F10, G9, G25, H6, H8, H16, J3, J4, J5, J6, J7, J11 | parallel-safe |
| `api/announcement-post.spec.js` | API | A7, A8, B3, B5, D1, E6 | parallel-safe |
| `api/announcement-queries.spec.js` | API | A4, F3, F4, F5, F9, F14, F17, F20, F21, G2, G4, H3, H7, K5, P1 | parallel-safe (own emulator project; seeded date) |
| `api/announcement-edit.spec.js` | API | G7, G11, H5, H9 | parallel-safe |
| `api/announcement-edit-lock.spec.js` (TC-17's "TC-16's edit-lock spec") | API | G16, G17, G18, G19, G20 (also TC-17-L8) | parallel-safe |
| `api/announcement-audit-trigger.spec.js` | API | A5, G10, H4, P3 (also TC-06-M7; proposed host of TC-06-M6) | parallel-safe |
| `api/announcement-staff-alert.spec.js` | API | N2, N9, N11, N12, N15 (also TC-11-C24's write half, C25, H7, C29) | parallel-safe |
| `api/announcement-staff-alert.exclusive.spec.js` | API | N10 (also TC-11-B11, C26) | `exclusive`: asserts every `notifications` document one post writes |
| `api/announcement-membership.spec.js` | API | J9, J10, J12 | parallel-safe |
| `api/memberof-backfill.spec.js` | API | J13, J14, J15 | parallel-safe (own project, pre-S3 seed) |
| `api/announcement-listener-cost.spec.js` | API | P4 | parallel-safe (own project; usage counters are per project) |
| `ui/announcement-post-form.spec.js` | UI | A1, A2, A9, A10, B8, B9, C9, D5, D6, M1, M2 | parallel-safe (asserts its own announcement by id) |
| `ui/announcement-staff-list.spec.js` | UI | A13, G1, H1, H2, H11 | parallel-safe |
| `ui/announcement-banner.exclusive.spec.js` | UI | F2, F6, F7, F8, F18, N1, N5, N6, C12 | `exclusive`: the banner is the newest live announcement app-wide |
| `ui/announcement-live.exclusive.spec.js` | UI | F12, G21, H10, H12, H13, J16, J17, M7 | `exclusive`: as above, two contexts |
| `ui/announcement-network.exclusive.spec.js` | UI | F11, H15, K6 | `exclusive` |
| `ui/announcement-rendering.exclusive.spec.js` | UI | E1, E2, E3, E4 | `exclusive` |
| `ui/announcement-list.exclusive.spec.js` | UI | K3, K7 | `exclusive`: asserts the newest 20 |
| `ui/announcement-navigation.spec.js` | UI | L1–L9, L11, L12, M8 | parallel-safe |
| `ui/announcement-roles.spec.js` | UI | J1, J2 | parallel-safe |
| `ui/announcement-a11y.spec.js` | UI | M5, M9 | parallel-safe |
| `ui/announcement-phone.exclusive.spec.js` | UI (`mobile`) | E5, M3, M4, N7 | `exclusive` (banner content) |
| `ui/announcement-post.journey.spec.js` | Journey | A3 | `exclusive` |

**Smoke** (read-only; nothing is posted, dismissed or deleted). Item 3's menu half is TC-02-A7's.

1. **`SMK-admin-announcements-form`** and **`SMK-treasurer-announcements-form`**: the form (Title, Message, Show banner until, Important, "Post to all homeowners" enabled, deliberately not pressed) and list items each matching "Banner until {date}" or "Banner ended".
2. **`SMK-owner-announcement-banner`**: a fixture homeowner who never dismisses sees the banner with "Dismiss announcement" (deliberately not pressed) and the footer, and the Announcements page lists the fixture.
3. **`SMK-board-announcements-readonly`**: the board's read-only list with no form, Edit or Delete.

The mock-up rows `SMK-owner-announcements` and `SMK-admin-announcements` (inside `SMK-owner-*` and `SMK-admin-*`) keep guarding the mock-up and are retired only when the rows above run in CI against the real app.

**Support:** the fixtures table mapped to `.env` names (`.env.example` with names only: the S-, U- and HH- logins and ids); the pre-S3 seed (U-OLD, U-TWO); Admin SDK helpers; the seeded-date helper; Playwright projects for Asia/Manila and UTC; the trigger replay hook; the network tripwire.

### Automation order (highest consequence first)

1. **Harness:** environment guard, emulator seed, Admin SDK helpers, seeded date, time-zone projects, trigger replay, tripwire.
2. **Who may read and write (API):** `rules-announcements`, `announcement-membership`, then `memberof-backfill` (J13–J15 gate the S3 release).
3. **Fraud controls:** the lock (G16–G20), delete writes (H16), the staff alert (N2, N9–N12, N15).
4. **Unit domain (Dev, with the feature):** selection, rules, views, form, controllers, list state, feed, copy; then the mutation check.
5. **Queries and the trigger (API):** `announcement-queries`, `announcement-post`, `announcement-edit`, `announcement-audit-trigger`, P4.
6. **P1 browser cases, smoke and the Journey:** A1, D5, E1–E3, F2, G1, H1, H10, G21, J1, J2, N1; then A3.
7. **Live, offline and the rest of the banner:** F6–F8, F11, F12, F18, H12, H13, H15, J16, J17, M7, N5, N6, C12, K6.
8. **Navigation, accessibility and 375 px:** L-block, M-block, E4, E5, N7, K3, K7.
9. **Manual:** X1–X3 on staging once the UI runs.

### Implementation status

2026-12-07: **nothing automated.** Development is on hold and the real app doesn't exist. Every row is **Planned**; 14 have an NG part held, 27 are *provisional*, 8 run in a sibling's test.

### Overlaps with other plans

The lower layer wins; where two tests sit at the same layer, the plan that owns the code hosts the test.

- **TC-17 (TC-16 owns the shared rules: selection, the lock `seenHouseholdCount > 0`, the edit and delete rules):**
  - **TC-17-D7, D10 ≡ F16:** one Unit test, `shared/domain/announcementSelection.test.js::TC-16-F16`, reports all three. Matches TC-17's rows.
  - **TC-17-L8 ≡ G20:** one API test, `api/announcement-edit-lock.spec.js::TC-16-G20`. That file is the "TC-16's edit-lock spec" TC-17's row names.
  - **C5's banner sentence** is F9 (API, the past-10 query) with F15 (Unit, important → pop-up, banner the newest normal one).
  - **TC-17 NG-1 = TC-16 NG-8.** G19 (refused once the count is 1, API) and TC-17-L9 (inside the window) stay different cases.
  - **Consistent with TC-17's cross-references:** G8 (Unit, seeded count 1) under TC-17-L1's Journey; G9 (API) under TC-17-D5; A13 (UI, admin) under TC-17-E10 (board); A10 (UI) holds TC-17's retired hint case; N5 (UI, one item) vs TC-17-A10 (Unit, several items).
  - **J4's guard-app half** ("no banner in the guard app"): TC-17-H4's UI test already visits every guard page; QE asks that test to also assert no `announcement-banner` and report J4's half. J4 itself proves the read refusal at API.
  - **F10's read half** (get `reads/{U-ELENA}`) is TC-17-F2's test; F10 asserts the same-household write refusal, which TC-17-F9 (another household) doesn't cover.
- **TC-15 (dashboard card):**
  - **N4 ≡ TC-15-E8:** one UI test, TC-15's, reports both. Matches TC-15.
  - **H3's dashboard half** is TC-15-E4 (API). H3 asserts the banner and page queries.
  - **P1 is proved here at API** (the card's query, run as U-JUAN after a post, returns it first), accepting TC-15's offer; TC-15-E1 needn't report it.
  - Also: F5's card half is TC-15-E6; E2's card half is TC-15-E7; C6's "still listed" on the card is TC-15-E5 (on the page, A4's query test seeds an ended announcement).
- **TC-11 (not yet triaged):** TC-16 owns the writer (the audit trigger), TC-11 the bell's rendering and routing. N2's test reports TC-11-C24's write half (the rendered sentence is TC-11's renderer); N9 and N11 report C25; N10 reports B11 and C26; N12 reports H7; N15 reports C29. **N13 ≡ TC-11-E12** and **N14 ≡ TC-11-C28** run in TC-11's tests, as TC-14-A14 already does for the board notice. TC-11's triage should keep E12 and C28 and make the others cross-references.
- **TC-06 (not yet triaged):** TC-06 owns the sentence, the type and what an entry must not carry; TC-16 owns when an entry is written and by whom. A15, G22, H14 → TC-06-M2, M3, M4; A16 → TC-06-M5 (option order TC-06-R6). P3's test reports TC-06-M7. A5's "no title or message" half is TC-06-M6, proposed to run in `announcement-audit-trigger.spec.js` on the same post, edit, delete sequence.
- **TC-04:** J9 and J10 assert the read side; the `memberOf` writes are TC-04-Z3 and Z1. J12 and J13 aren't repeated in TC-04 (its Z-block says so).
- **TC-02:** J8 ≡ TC-02-B50 (no new test, as TC-03-M14 does). J1's rules half is TC-02-B10 and J3's create half TC-02-B33. D7's browser path is TC-02-I15's UI test. L1, L2 and L7's menu presence and smoke item 3's menu half are TC-02-A1, A3, A5, A7. J2's data half is J11 at API, as TC-02 asked.
- **Inside TC-16, at the same layer:** E5, M3 and N7 each run their own input at 375 px; "× at least 44 px" is asserted once, in F8's test (run in the `mobile` project too).

### Findings

These are QE's reading of v1.1, for QA (and Sol Arch and Dev where named) to accept or reject. QE changed no case beyond its Layer and the two tags in finding 2.

1. **Gap: the nightly missing-entry check.** TC-06-M7 says "TC-16 owns the nightly missing-entry check", and the regression section says it now covers announcements, but no TC-16 case tests it. QA to add one (API: a post whose entry is removed is reported by the check).
2. **J14 and J15 gained *Provisional — not yet in SA-001: `memberOf`*.** Both read `memberOf` documents directly, unlike J13, which QA already tagged.
3. **Activity-log wording conflict.** A15, G22 and H14 expect "ZZ Paolo Admin posted an announcement"; TC-06-M2–M4 expect "Name (Role)", pending TC-06 NG-4. They run as TC-06's tests; QA should align the TC-16 wording when NG-4 is answered.
4. **Logic placement is the condition for this shape (Sol Arch, Dev).** `selectForPerson`, `announcementRules`, the view, form and controller modules must be plain, with "today" passed in. If any stays in screen code or in the query, its cases move up only after a design finding. F9, F14, F17, F20 and F21 stay API either way, because their risk is the query.
5. **The post controller needs injected ports** (`port`, `newId`, `timer`). Without them D2–D4, D7 and D8 become slow UI tests with fault injection.
6. **Emulator-only hooks (Sol Arch):** trigger event replay (P3, N12), a post-write delay (A2), an injected client "now". None is in SA-001; each must be absent from production builds.
7. **J17 stays UI.** A Unit test on the feed could prove `unsubscribe` is called, but not that the real shell stops the real listener on sign-out (a data-leak case). P2 is Unit because its rule (one subscription, shared) is all in the controller.
8. **UI share 35%, for Sol Arch.** Cases that could move down with seams: A9 and A10 (copy presence, if the form is a template function), K6 (with the list state's retry), H13 (its only runnable half is H3's query after a reload).
9. **G19 and G20 rest on the counting trigger,** which SA-001 doesn't carry (TC-17 tags its E5 *provisional*). They assert outcomes only, so under QA's tag rule they aren't tagged; QA may add the tag.
10. **J14's release run** in staging and production is a release-checklist step, not a test; on production only the owner runs it.
11. **Stale row title elsewhere:** COVERAGE-MAP's TC-02-A7 row still reads "Board member sees only Dashboard in R1"; TC-02 v1.1 retitled it "sees the R1 board menu". Not changed here.

### For Sol Arch (and Dev)

- **27 cases wait on an SA-001 follow-up:** `memberOf`, the actor fields, the retry guard, the live listener and the staff-alert trigger. The most P1s are in A5, B13, H4, H10, H16, J5, J9, J10, J12, J13, J14 and N2.
- **Name the modules in the Unit table,** especially `shared/domain/announcementSelection.js` (with TC-17) and `announcementRules.js`.
- **Still open from REQ-016:** the selection query's shape, the rules' `trim()` (B13) and the listener's read cost (P4). TC-16 asserts outcomes only.

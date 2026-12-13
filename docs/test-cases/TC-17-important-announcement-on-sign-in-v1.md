# TC-17: Important announcement shown on sign-in (v1.2)

| | |
|---|---|
| Enhancement / fix | Enhancement: new feature (an announcement ticked Important pops up when a homeowner opens the portal until they press "Got it"; staff see how many households have seen it). **v1.1 adds** (REQ-017 r5 to r7): an important announcement is the pop-up and never the banner; the shared selection rule (none dropped past 10 live); linked and total counts of active households only; the count-failure copy; the aggregate count readable in data; read records limited to household members and staff; the fixed order of blocking screens (privacy notice always first); the pop-up on whichever homeowner page opens first; REQ-016 decisions 6 (a) (text locked after "Got it") and 8 (b) (pop-up results live while the portal is open) |
| Source | [REQ-017 Important announcement shown on sign-in](../requirements/REQ-017-important-announcement-on-sign-in.md), **r7**. r4 was **approved** by the owner on 2026-11-28 ("Approve all as shown"), Option A. r5 answers TC-17 G-1 to G-9 ([GAP-ANSWERS-TC-12-17](GAP-ANSWERS-TC-12-17.md), TC-17 section); r6 states the privacy notice always comes before the pop-up; r7 records REQ-016 decisions 6 (a) and 8 (b), approved 2026-11-28 ("Approve all") |
| Version | **v1.2** (file name unchanged). REQ-017 itself is unchanged at r7 (no commit since v1.1); v1.2 re-aligns only to the sibling revisions below |
| Depends on / precedent | **(v1.2)** [REQ-016](../requirements/REQ-016-post-an-announcement.md) is now **r7** (activity-log entries are plain sentences, the audit trigger's `auditActors` and actor fallback; nothing in the pop-up, the count or the selection rule changed), [REQ-015](../requirements/REQ-015-homeowner-dashboard.md) **r6** (guards can't read `config/features`; does not touch the pop-up). Before v1.2: [REQ-016](../requirements/REQ-016-post-an-announcement.md) **r6** (posting, `important`, banner end date and its 90-day range (G-10), the **shared selection rule** (r5, G-9), `memberOf`, `reads` dismissals, soft delete, decision 6 (a) edit lock, decision 7 footer, decision 8 (b) live results), [REQ-001](../requirements/REQ-001-sign-in.md) (sign-in), [REQ-004](../requirements/REQ-004-invite-and-link.md) (`linkStatus`, `redeemInvite`, `removeMember`; decision 9 (c): a household with anyone linked can't be deactivated), [REQ-005](../requirements/REQ-005-privacy-notice.md) **r5** (privacy notice always before the pop-up, G-14; name page first, G-10; deep link kept, G-13), [REQ-002](../requirements/REQ-002-roles-and-permissions.md) ("My household" switch), [REQ-015](../requirements/REQ-015-homeowner-dashboard.md) (dashboard behind the pop-up) |
| Sibling test documents | [TC-16](TC-16-post-an-announcement-v1.md) (TC-16-F9 selection past 10, TC-16-G8 edit lock, TC-16-H10 delete for people signed in, TC-16-P2 one fetch: TC-16 v1.1 is in progress in parallel; ids cited are v1 ids), [TC-05](TC-05-privacy-notice-v1.md) (TC-05-P10: notice vs pop-up), [TC-04](TC-04-invite-and-link-v1.md) (TC-04-P16 pop-up after redeem; Z-block `memberOf` writes). Where a sibling owns a behaviour, this document cross-references it instead of repeating it |
| Related defects | [DEF-001](../defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md) (Open: the pop-up must fit 375 px with "Got it" visible, TC-17-K4). The mock-up's pop-up is covered by `navigation.spec.js` NAV-05 against mock-up storage; its "seenBy" list is **not** the expected design. No other defect is open in this area |
| App version | **Anticipated.** No application code exists. Approved UX: screens 17A, 17B, 17C, 17E of [req-012-017-mockup.html](../mockups/req-012-017-mockup.html). **17D is Option B (sticky banner), not approved, not planned** |
| Source files / functions touched (anticipated) | Pop-up dialog on every homeowner page (first page of the session and the "My household" switch); REQ-016's selection rule (proposed: two queries, `important == true` / `false`, live listener, decision 8 b); `reads/{uid}.ackAt` write (fire-and-forget); counting trigger `onDocumentWritten(announcements/{id}/reads/{uid})`; `householdReads/{householdId}` (functions only); `seenHouseholdCount`; two `count()` queries on `households` (`linkStatus == 'linked'` and `active == true`; `active == true`) when staff open an announcement; the edit lock on title and message; the blocking-screen order with REQ-005's gate and REQ-004's confirm; Firestore rules for `reads` (membership or staff role to write), `householdReads`, `announcements` |
| Architecture | SA-001 r3 **Final** (§4.2 `reads/{uid}`, §4.4 item 8, §8.2). Re-checked 2026-11-29: SA-001 still carries **none** of `householdReads`, the counting trigger, `memberOf`, the count queries, the `reads` membership check, the selection query shape (REQ-016 open question for Sol Arch) or the live listener's read cost (decision 8 b, Sol Arch to confirm). Cases asserting those mechanisms are tagged **Provisional — SA-001 follow-up**; cases asserting only the visible outcome are not |
| Environment | **Firebase Emulator Suite or `hoa-portal-staging` only. Never production.** Count cases seed households in bulk (340 linked of 623) in the emulator; never in production. End-date cases use a seeded clock and run in Asia/Manila and UTC (legend: Two time zones); "at the same moment" cases need two sessions (Staging note). Both brands |
| Author / date | QA, 2026-11-28 (v1); QA, 2026-11-29 (v1.1); QA, 2026-12-13 (v1.2, R1 re-alignment) |
| Status | **v1.2 approved by the owner, 2026-12-13 ("Approve, send gaps"), R1 re-alignment.** Ready for QE triage of the new and rewritten cases (Layer `TBD — QE`); the new BA gaps are sent to the BA and are not decided by this approval See "Re-alignment (2026-12-13)" near the end. Before: **v1.1 approved** by the owner, 2026-12-07 ("Approve all six"). Drafted by QA 2026-11-29; peer review (and Sol Arch review for TC-12 to TC-14) applied 2026-12-07. Ready for QE triage; the NG-n gaps are not decided by this approval. History: v1 (against REQ-017 r4) was approved by the owner, 2026-11-28 ("Approve, send gaps"); not yet QE-triaged. |

**Tags used on cases**

- **Provisional — SA-001 follow-up**: asserts `householdReads`, the trigger, `memberOf`, the count queries or the `reads` membership check before SA-001 carries them.
- **Assumption — offline SDK**: the write is queued offline and lost if the tab closes (CS-4, CS-12, Dev to confirm).
- **90-day value** (v1.1): uses REQ-016 r5's banner range (up to 90 days after posting, G-10). The value is written into the REQ; the owner may still choose a different limit (REQ-016 open question), which would move only the dates in the case. Replaces v1's *Blocked — 90-day limit* (no v1 case carried it).
- **NG-n** (v1.1): one named part of the expected result waits on a new gap for the BA (listed at the end); the rest of the case is runnable.
- **Cross-reference**: the same behaviour is owned by a sibling document; run once, report both.
- **Each scenario once** (owner standard, 2026-11-30): where another TC-17 case or a sibling document already proves a behaviour, this document either retires its copy (pointing to the owner) or the case says "Cross-reference" and asserts only its own part. "≡ TC-16-Xn (run once, report both)" marks a scenario both REQs state, proven by one run.
- **Two time zones** (owner standard, 2026-11-30): every date-dependent case (banner end and pop-up date range, Manila midnight, the 90-day range, posted dates shown, server time on `ackAt`) runs with a **seeded clock**, never today's real date, and in **at least two runner time zones: Asia/Manila (UTC+8) and UTC**. Expected results are always in Manila dates. Such cases carry **Clock: seeded · Asia/Manila + UTC**.
- **Staging note**: browser clock, two sessions, bulk seeding, admin SDK reads of function-only collections, seeded data in a shape the app can no longer create.
- **Retired in v1.1**: kept for the record with the reason; the id is never reused.
- *Retired tags:* **Gap G-n** (all nine answered by REQ-017 r5) and **Blocked — decision 6** (approved as (a) in REQ-016 r6).

---

## Roles and what crosses between them

| Role | In this feature |
|---|---|
| **Admin office staff**, **treasurer** | Tick Important when posting (REQ-016); see the pill "Pop-up on sign-in" and the seen-by count; edit "Show banner until" any time, but not the title or message once anyone pressed "Got it" (v1.1) |
| **Board** | Sees the seen-by count (read only) |
| **Homeowner** (household member) | Sees the pop-up on the first homeowner page of the session until pressing "Got it", once per person on every device; never sees counts; sees the announcement in the list with the "Important" label (v1.1) |
| **Staff who is also a homeowner** | No pop-up in the staff view; pop-up on switching to "My household" |
| **Staff with no household** | No pop-up; may save a read record (rules allow the staff roles, v1.1) but it is never counted |
| **Guard**, **no-household account** | No pop-up; the server refuses their read records (v1.1, G-6) |
| **Counting trigger** (server) | Turns a person's first "Got it" into at most one count per household |

### Test fixtures (invented; QE maps them to `.env`)

| Fixture | Notes |
|---|---|
| **HH-B** "ZZ Test Household B" (Blk 4 Lot 12) | Members U-JUAN ("ZZ Juan") and U-ELENA ("ZZ Elena") |
| **HH-M** (Blk 5 Lot 1) | Member U-MARIA |
| **HH-A** (Blk 2 Lot 7) | Member U-ANA, unlinked during E4; an unused invite code for U-FIRST (J9) (v1.1). **Order dependency for QE:** E4 unlinks HH-A and J9 then redeems into HH-A; run them in a fixed order on fresh seeds, or give J9 its own household |
| **HH-T** (Blk 9 Lot 3) | Member S-TREAS-HO (treasurer) |
| **HH-BULK-001 … 623** "ZZ Bulk Household nnn" | 623 active households; 340 linked (`linkStatus` linked), 283 not |
| **HH-X1** "ZZ Inactive Linked" (Blk 11 Lot 1) | Linked, `active` false. **Seeded only** (v1.1): REQ-004 decision 9 (c) refuses deactivation while anyone is linked, so the app can't create this shape (Staging note) |
| **HH-X2** "ZZ Inactive Unlinked" (Blk 11 Lot 2) (v1.1) | Not linked, `active` false (reachable through REQ-003 deactivate) |
| **ANN-W** "ZZ Water interruption, Phase 2" | Important, posted Manila today − 2, banner end today + 3 |
| **ANN-R** "ZZ Road repair, Gate 2" | Important, posted Manila today − 1, banner end today + 5 |
| **ANN-N** "ZZ Christmas party" | Not important, live |
| **ANN-E** "ZZ Gate rules change" (v1.1) | Important, live; nobody has pressed "Got it" (`seenHouseholdCount` 0), for the edit-lock cases |
| **ANN-F01 … F11** "ZZ Filler notice nn" (v1.1) | Not important, live, posted today − 3 … today − 13, banner end today + 1; for the past-10 cases |
| **ANN-I01 … I11** "ZZ Important notice nn" (v1.1) | Important, live, unread; for C8 |

| Account | Notes |
|---|---|
| S-ADMIN "ZZ Paolo Aquino" | `admin`, no household |
| S-TREAS, S-TREAS-HO, S-BOARD, S-GUARD | Staff roles |
| U-DINA | Signed in, no household, no role |
| U-NEW | Linked to HH-M during B5 (after ANN-W was posted) |
| U-FIRST "ZZ Bea Bautista" (v1.1) | No account record of the privacy notice; first sign-in with HH-A's invite code (J9) |
| U-LEA "ZZ Lea" (v1.1) | Linked; her person record was never saved, so the name page shows first (J12) |

"Today" is the **Manila date of the seeded clock** (for example Nov 28, 2026, as in the REQ's Nov 26–Dec 2, 2026 arithmetic), never the runner's real date. Fixture dates ("today − 2") are built from that seeded clock, and every date-dependent case runs with the runner in Asia/Manila and in UTC (legend: Two time zones).

### Round-trip register

**(v1.1)** marks a row added or changed for r5–r7.

| # | Field / status | Written where, by whom | Read back where, by whom | Cases |
|---|---|---|---|---|
| 1 | `announcements.important` (v1.1) | Staff, at posting only (REQ-016 form tick) | Homeowner: pop-up, **never the banner** (G-1); the "Important" label in the Announcements list. Staff: pill "Pop-up on sign-in" | A1, A8, D7, D10, E10, D5; TC-16-F15, TC-16-A13, TC-16-G9 |
| 2 | `bannerUntil` (v1.1) | Staff (REQ-016), at posting and on edit, **still editable after "Got it"** (decision 6 a) | Pop-up stops after that date (decision 4); an extension doesn't pop it up again for those who acknowledged | D1–D3, C9, L6; TC-16-G17 |
| 3 | `reads/{uid}.ackAt` (set once, server time) (v1.1) | Homeowner pressing "Got it" (fire-and-forget); **only a household member or admin / treasurer / board** may write it (G-6) | The same person's pop-up query on every device; the counting trigger. Deliberately not readable by staff | B1, F3, F6, F10, F12–F14 |
| 4 | `householdReads/{householdId}` | Counting trigger only | Functions only (future "not yet seen" list, out of scope). Deliberately not shown in R1 | E2, F4 |
| 5 | `seenHouseholdCount` (v1.1) | Counting trigger only | Staff (admin, treasurer, board): "Seen by {n} of …". The edit lock (decision 6 a). Members can read it in the data, never on screen (accepted, G-5) | E1–E9, F1, F11, L1, L8, L9; TC-16-G16, TC-16-G18 |
| 6 | Linked total and all-households total (v1.1) | Not stored: two `count()` queries when staff open the announcement (**linked** = `linkStatus == 'linked'` and `active == true`; **total** = `active == true`, G-3) | Staff count "{linked} linked households ({total} in total)"; on failure "Seen by {n} households. Couldn't load the linked total. Try again." (G-4) | E1, E4, E7, E13, E16–E18 |
| 7 | `memberOf/{uid}` (v1.1) | `redeemInvite`, `removeMember` (REQ-004) | Counting trigger (which household); `reads` write rule (G-6); announcement read rule | E5, B5, F10, F14 |
| 8 | `status = deleted` (REQ-016) (v1.1) | Staff delete | Pop-up selection excludes it; **live** (decision 8 b): an open pop-up loses it within seconds | D4, D9, D12, D13 |
| 9 | `reads/{uid}.dismissedAt` on an important announcement (v1.1) | Never written by the app for an important announcement (G-1); rules still accept it once as a key | Deliberately not read for an important announcement (no banner, no ×) | D7, F7 |
| 10 | Title and message (REQ-016 edit) (v1.1) | Staff, **only while nobody has pressed "Got it"** (decision 6 a) | Homeowner: an open pop-up shows the edit within seconds (decision 8 b). Staff: locked form with "Post a correction instead" | D14, L1; TC-16-G8, TC-16-G16, TC-16-G18, TC-16-G19 |
| 11 | Privacy acknowledgement (REQ-005 `privacyAck`) and invite confirmation (REQ-004) (v1.1) | Homeowner, on the notice and the confirm screen | The app's blocking-screen order: the pop-up waits for both (G-7, r6) | J1, J9–J13 |

No read-back cell is empty.

### Status enumeration 1: does the pop-up show?

| Announcement ↓ / person → | Hasn't pressed Got it | Pressed Got it (this or another device) | Got it queued, tab closed before it saved |
|---|---|---|---|
| **live, important, within banner date** | **Shows** (A1) | No (B1, B3) | Shows again next open (G2) |
| **live, important, among more than 10 live** (v1.1) | **Shows** (C5, C7, C8) | No | Shows again next open |
| **live, important, posted 90 days ago, banner ends today** (v1.1) | **Shows** (C9) | No | — |
| **live, important, after banner date** | No (D1) | No | No |
| ~~**live, important, dismissed as a banner with ×** (G-1)~~ | **Retired in v1.1:** can't happen. An important announcement is never the banner, so it has no × (G-1, D7, D10) | | |
| **live, not important** | No (D6) | n/a | n/a |
| **deleted, important** | No (D4) | No | No |
| **deleted while the pop-up is open** (v1.1) | Leaves the open pop-up within seconds (D9, D12) | n/a | — |
| **important, banner date extended after Got it** (v1.1) | Shows (if unread) | No (L6) | — |
| **important, title or message edited while nobody had pressed Got it, pop-up open** (v1.1) | Shows the edited text within seconds (D14) | n/a (the edit is then refused, L1) | — |
| **important, posted during the person's session** (v1.1) | No later than the next open; mid-session: NG-3 (D8) | — | — |

And by viewer: staff view, staff with no household, guard, no-household account: **never** (H-block, J6). Guards and no-household accounts also can't write a read record (F10, F12).

### Status enumeration 2: may staff edit the title and message? (v1.1, decision 6 a)

The rule: "the title and message are locked once anyone has pressed 'Got it'". Every state the announcement can be in:

| State | Title / message edit | "Show banner until" edit | Cases |
|---|---|---|---|
| Live, important, nobody pressed Got it (`seenHouseholdCount` 0) | **Allowed** | Allowed | TC-16-G18, D14 |
| Live, important, at least one household pressed Got it | **Refused**: form locked with "Post a correction instead"; direct write refused | **Allowed** | L1; TC-16-G8, TC-16-G16, TC-16-G17 |
| Live, important, a member's `ackAt` saved but the trigger hasn't counted yet | NG-1 | Allowed | L9 |
| Live, important, banner ended, at least one household pressed Got it | **Refused** (still locked) | Allowed (within 90 days of posting) | L1; TC-16-G16 |
| Live, important, only a staff member with no household pressed it (not counted, E5) | **Allowed** (count stays 0; intended) | Allowed | L8 ≡ TC-16-G20 |
| Live, important, a household pressed it while the edit form was open | Refused on save (copy: TC-16 NG-7) | Allowed | TC-16-G19 |
| Live, not important | Allowed (REQ-016, TC-16) | Allowed | — |
| Deleted | Refused, "This announcement was deleted, so your changes weren't saved." (TC-16-G6) | Refused | — |

### Status enumeration 3: blocking screens at one sign-in (v1.1, G-7, r6)

Order of record: name page (REQ-005 G-10) → privacy notice (REQ-005, including re-acknowledgement) → invite confirmation (REQ-004) → this pop-up → the page.

| What is pending | Expected sequence | Cases |
|---|---|---|
| Pop-up only | Pop-up → page opened | A1, J2 |
| Privacy re-acknowledgement + pop-up | Notice → pop-up → page | J1 |
| First sign-in with invite + pop-up | Notice → "You're joining Blk 2 Lot 7" → pop-up → dashboard | J9 |
| Privacy pending, person presses "I don't agree" | Signed out; pop-up never shown; no `ackAt` | J11 |
| Name page + notice + pop-up | Name → notice → pop-up → page | J12 |
| Deep link while signed out + notice + pop-up | Sign in → notice → pop-up on the linked page → stays there | J13 |
| Already linked, joins via redeem with pop-up live | Confirm → pop-up → dashboard | J7 |

The pop-up never shows while the privacy notice is pending (J10).

---

## Test plan

### 1. Smoke

The standing `navigation.spec.js` NAV-05 already checks a pop-up against the mock-up's storage. **Smoke changes for QE** (unchanged in v1.1):

1. A homeowner fixture with an unread important fixture announcement sees the pop-up "Important announcement" on opening the portal, presses "Got it", and reaches the dashboard (no page error). NAV-05's mock-up assumptions (one `seenBy` array) are replaced.
2. Staff opening that announcement see the pill "Pop-up on sign-in" and a "Seen by … linked households (… in total)" line.

v1.1 adds no screen, tab or role-visible area: the pop-up on other homeowner pages and the count-failure line are states of the same screens.

### 2. Acceptance

**(v1.1)** rows are new or changed in r5–r7.

| REQ-017 scenario | Cases |
|---|---|
| A must-read pop-up | A1, A4, A5, A6 |
| (v1.1) An important announcement is never the banner (G-1) | D7, D10, A8; TC-16-F15 (banner side) |
| (v1.1) The pop-up shows on whatever page is opened first (G-8) | J2, J5, A9, J14 |
| (v1.1) Blocking screens come in a fixed order (G-7) | J9, J1, J10, J11, J12, J13 |
| (v1.1) More than 10 live announcements (G-2) | C5, C7, C8, C9 |
| Shown once per person, on every device | B1 |
| Each member of a household sees it | B2 |
| Several important announcements at once | C1, C2 |
| No pop-up after the end date | D1, D2 |
| The admin sees who has read it | E1 |
| (v1.1) Deactivated households are left out of both figures (G-3) | E7, E16 |
| (v1.1) The linked total can't load (G-4) | E13, E18 |
| Two people in one household count once | E2 |
| A household that saw it and later unlinked stays counted | E4 |
| A staff member with no household isn't counted | E5 |
| Got it doesn't hold the homeowner up | G1, G2 |
| Pressing Got it twice | E3 |
| A deleted important announcement | D4, (v1.1) D9, D12, D13 |
| Staff are not interrupted | H1, H2 |
| Keyboard and screen reader | K1, K2, K3 |
| Homeowners can't see the count or who read it | F1, F2, (v1.1) F11 |
| (v1.1) People with no household can't create read records (G-6) | F10, F12, F14 |
| Staff see only the count, not who read it | F3, F4, E1 |
| A read record can't be changed once set | F6 |
| (v1.1) REQ-016 decision 6 (a): text locked after "Got it" (Data changes, r7) | L1, L6, L8, L9; owned by TC-16-G8, G16–G20 |
| (v1.1) REQ-016 decision 8 (b): pop-up results live (Data changes, r7) | D9, D12, D13, D14 |

Every REQ-017 r7 scenario maps to at least one case. Parts waiting on NG-1 and NG-3 to NG-5 (NG-2 withdrawn) are named in the cases and do not block closing the story's approved scenarios.

### 3. Regression

- **Shared selection rule (REQ-016 r5)** (v1.1): the banner, the dashboard card and the pop-up now depend on a new rule (proposed: two queries split on `important`, ordered by `postedAt`, window "posted within 90 days", live listener). A change to it can drop an important announcement or show it as the banner. Re-run TC-16 F-block (F1, F2, F9, F15, F16) and C-block, TC-15's announcement card, and here C5, C7–C9, D7, D10.
- **Live results (decision 8 b)** (v1.1): the listener replaces "once per session". Re-run TC-16-H10 and TC-16-P2 (read count), and here D9, D12–D14. Watch for the pop-up re-opening on every listener update after "Got it" (B3, J14).
- **Edit lock (decision 6 a)** (v1.1): a rules check on `seenHouseholdCount` lags the trigger by a second or two; L9 targets that window (whether an edit there is allowed is NG-1). Re-run TC-16-G8, TC-16-G9 and TC-16-G16 to G20.
- **`reads/{uid}` rules are shared** by the banner dismissal (`dismissedAt`) and "Got it" (`ackAt`), and (v1.1) now check `memberOf` or a staff role. Re-run TC-16-F10, F11 with the new membership check; F7, F10, F12–F14 here.
- **Landing after sign-in (REQ-001 / TC-01), privacy notice (REQ-005 / TC-05), invite redemption (REQ-004 / TC-04)**: the order is now fixed (v1.1). Re-run TC-05-P10 and TC-05's first-sign-in, material-change, name-page and deep-link cases, and TC-04-P16, each with an important announcement live.
- **`linkStatus` and `active` (REQ-003, REQ-004)** feed a staff figure, now both filtered on `active` (v1.1). Re-run TC-03's deactivate/reactivate and TC-04's link and remove cases with E-block counts asserted (E4, E7, E16, E17).
- **Payment-account footer (REQ-016 decision 7)** (v1.1) now sits inside the pop-up and lengthens it at 375 px (A10, K4, K5).
- **Modal behaviour**: NAV-06 says Escape closes an open modal; this dialog is the exception. Make sure the shared modal component keeps both behaviours.
- **Role switch (TC-02)**: staff view vs "My household" (H2, D13).
- **(v1.2) The pop-up over other dialogs (Q17).** TC-07-P6 (the pop-up appearing while the QR dialog holds an upload) and TC-08-P8 are now "Planned (needs REQ-017, S3)". They run in the S3 regression pass with this plan, an important announcement live.

**Existing specs and screens QE should re-run:** `navigation.spec.js` NAV-05 (rewrite), NAV-06 (Escape: exception here), NAV-01 (opens on the dashboard), NAV-07/NAV-08 (375 px, DEF-001); `smoke.spec.js` SMK-owner-*; TC-01, TC-03, TC-04, TC-05, TC-15, TC-16 as above.

**Not affected:** payments, receipts, voids, billing, the guard app (beyond H4 and F12, which prove guards stay out). **(v1.2)** Exception: the two settings and billing cases that wait on this pop-up (TC-07-P6, TC-08-P8). The REQ-016 r7 audit-trigger changes (plain-sentence entries, `auditActors`, the actor fallback) don't touch the counting trigger or `householdReads`.

### Known failure patterns, checked

| Pattern | Applies? | Cases |
|---|---|---|
| Copy promises what the code doesn't do | Yes: "Seen by", never "notified"; "Every homeowner must press Got it" (form hint, TC-16-A10); (v1.1) "Couldn't load the linked total" must not show a false total; REQ-016's toast "Homeowners see it the next time they open the portal" vs live results (NG-3) | E11, E13, D8; TC-16-A10 |
| A value written for one role, never shown back | Yes: `ackAt` read back by the person's devices; count by staff; `householdReads` deliberately hidden; (v1.1) `dismissedAt` deliberately not used for important | Register |
| Status-gated rule checked for one transition only | Yes: live/deleted, important/not, before/after end, acknowledged/queued; (v1.1) the edit lock in every state | Enumerations 1 and 2 |
| Same concept, different word on another screen | Yes: "Important announcement", "Got it", "Pop-up on sign-in", (v1.1) "Important" list label | K10, A8 |
| Dates computed in UTC where the user means local | **Yes**: the end date at Manila midnight; (v1.1) the 90-day window edge | D2, D3, C9 |
| A derived figure doesn't refresh after a related write | Yes: count after Got it; linked total after link, unlink, (v1.1) reactivation | E12, E4, E17 |
| Zero and "not set" look the same | Yes: "Seen by 0 of …" vs count failure copy; 0 linked households | E8, E13 |
| A write silently refused by security rules | **Yes**: Got it refused would leave the pop-up forever; client writes to counts; (v1.1) a removed member's "Got it" | F-block, G3, G4, F14 |
| Double-tap / two devices create duplicates | **Yes**: double Got it; two members at once; trigger delivered twice | E2, E3, E6 |
| Stale reference | Yes: deleted while the pop-up is open; unlinked after Got it; (v1.1) edit form open when someone presses Got it | D9, D12, E4, L9; TC-16-G19 |
| Backdrop click loses work or leaves stale state | Yes: backdrop must not close it | A6 |
| A modal appearing mid-flow blocks the next action | **Yes, this is the feature**: (v1.1) fixed order with the privacy notice and invite confirm; a deep link; posted mid-session (NG-3); pop-up vanishing under the user (NG-4) | J1, J2, J7, J9–J13, D8, D12 |
| Assumed SDK/network behaviour baked into a case | **Yes**: queued Got it | G1–G3 (Assumption — offline SDK) |
| Data leaking across households or roles | Yes: who read what; staff must see counts only; (v1.1) the announcement document carries only the aggregate | F-block, F11 |

### Scenario list by mandatory type

- **Negative**: Escape, backdrop and Back don't close it; deleted, not important, past end date; never the banner; staff and guards not shown; homeowner reads of counts and others' reads; staff reads of individual reads and `householdReads`; client writes of counts; changing `ackAt`; extra keys; read records from no-household accounts, guards and removed members refused; pop-up never while the privacy notice is pending; "I don't agree" never reaches it; title and message edits after "Got it" refused (TC-16-G8, G16). A5, A6, J5, D1, D4, D6, D7, D10, H-block, F-block, E5, J10, J11, L1.
- **Boundary**: end date 23:59:59 vs 00:00:00 Manila; 1 vs 2 vs 10 vs 11 live, 11 important; posted 90 days ago with end today; two members at the same instant; trigger twice; 0 seen; count above linked after unlinks; inactive linked and inactive unlinked households; edit at count 0 vs 1 (TC-16-G18, G8), staff-only ack, and between ack and count; message 599 vs 601 characters with the footer, and 2,000; household of 1 vs many members. D2, D3, C-block, E2, E6, E7, E8, E9, E16, L8, L9, K4, K5.
- **Usability**: real modal with labelled heading, focus moves in and stays, message read out, "Got it" first and 44 px, 16 px text, fits 375 px, long message scrolls inside with button fixed, focus to the opened page's main heading on close, "Try again" usable, "Important" label not colour alone. K-block, A7, A9.
- **Navigation**: shown on whichever homeowner page opens first and stays there; after the name page, privacy notice and invite confirm; on a deep link kept through sign-in; refresh and Back while open; where the person lands after "Got it"; no re-check moving between pages; staff switch. J-block, H2, D13.

---

## Layer legend (QE)

QE filled in each live case's **Layer** at triage on 2026-12-07, against TC-17 v1.1 (owner-approved 2026-12-07), REQ-017 r7 and SA-001 r3 Final. Nothing else in a case was changed: no Tags line was added to or edited. Two sentences in the v1.1 change log that quoted the old placeholder were reworded. The reasons, the Unit list for Dev, the locator contract, the spec list, the automation order, the overlaps and the findings are in **QE triage** at the end. Rows with each case's status (Planned, *NG-n part held*, *provisional*) are in [COVERAGE-MAP.md](COVERAGE-MAP.md).

| Layer | Meaning here | Owner |
|---|---|---|
| **Unit** | Vitest on a plain module (no DOM, no Firebase, no network, no clock read). Covers which announcements pop up for a person and in what order, the banner end at Manila midnight, important vs normal, the pop-up title, greeting, item view and footer, the blocking-screen order, the pop-up controller's fire-and-forget "Got it" behind an injected port, the "Seen by" line and its failure copy, the edit form's fields, and one copy table. "Today" and "now" are passed in as values | Dev writes, QE reviews |
| **API** | The Auth, Firestore and Functions emulators, called directly: `@firebase/rules-unit-testing` for the `reads`, `householdReads` and `announcements` rules; the app's own data functions (selection queries, acknowledge, seen-by totals) run against seeded data as the signed-in role; Admin SDK reads of function-only collections; the counting trigger, with event replay and an emulator-only pause. No browser | QE |
| **UI** | Playwright against the emulator-backed app. Covers what only a browser shows: the dialog, focus, keyboard, Escape, backdrop, Back and refresh, the page behind, the pop-up on whichever page opens first, the order of blocking screens on screen, live updates in an open pop-up, offline, layout at 375 px, contrast, and the staff screens' wiring. *(mobile)* cases run in the `mobile` project: A6 (phone half), C4, J4, K4, K5, K6 | QE |
| **Journey** | One end-to-end path for the flow, crossing layers on purpose: a homeowner presses "Got it" in the real pop-up → the trigger counts the household → staff open the announcement and find the text locked (L1) | QE |
| **Manual** | A real screen-reader pass (K3) and the exploratory charters (X1–X3) | QE |

**Time.** Date logic (banner end at Manila midnight, posted date shown) is proven at Unit with `now` passed in, run in **Asia/Manila and UTC**. API cases that need a date (C5, C7–C9, L6) seed `postedAt` and `bannerUntil` from a fixed seeded Manila date and pass that date into the app's selection function. No case uses the runner's real date. The rules' `request.time` can't be moved. F6 and F8 therefore write fixed literal timestamps (never "now minus a day") and assert the refusal; the runner time zones only prove that nothing converts the stored value. **Email and SMS:** none in this feature. The network tripwire stays on.

---

## A. The pop-up

#### TC-17-A1: An unread important announcement pops up before the dashboard
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** Homeowner (U-JUAN), ANN-W only. **Tags:** —
- **Expected:** On opening the portal, a dialog titled "Important announcement" shows ANN-W before the dashboard is usable.
- **Don't assert:** animation.

#### TC-17-A2: The pop-up greets the person by first name
**Priority** P3 · **Type** UI/UX · **Layer** Unit · **Writes** No
**Role:** U-JUAN. **Tags:** Cross-reference TC-15 G-1 (no first name)
- **Expected:** "Hi ZZ Juan, please read before continuing."
- **Don't assert:** —

#### TC-17-A3: Each item shows its date, title and full message
**Priority** P2 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** U-JUAN. **Tags:** Clock: seeded · Asia/Manila + UTC (the date shown is the Manila posting date)
- **Expected:** "{posted date} · ZZ Water interruption, Phase 2 · {message}", message shown as text with line breaks (TC-16-E1/E2 rules).
- **Don't assert:** —

#### TC-17-A4: Only "Got it" closes it
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** Yes
**Role:** U-JUAN. **Tags:** —
- **Expected:** No × or other close control; "Got it" closes it and the dashboard shows.
- **Don't assert:** —

#### TC-17-A5: Escape doesn't close it
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** U-JUAN, keyboard. **Tags:** —
- **Expected:** Still open after Escape; no `ackAt` written.
- **Don't assert:** —

#### TC-17-A6: Clicking or tapping outside doesn't close it
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** U-JUAN, desktop and phone. **Tags:** —
- **Expected:** Still open; the page behind can't be clicked or scrolled into use.
- **Don't assert:** —

#### TC-17-A7: After "Got it", focus goes to the page's main heading
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** Yes
**Role:** U-JUAN, keyboard. **Tags:** —
- **Expected:** Focus on the dashboard's main heading; the next Tab goes to the first control on the page.
- **Don't assert:** —

#### TC-17-A8: The important announcement is listed under Announcements with the "Important" label
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** No
**Role:** U-JUAN. **Tags:** — *(v1.1: G-1 answered)*
- **Expected:** ANN-W is on the Announcements page, labelled "Important" in text, before and after "Got it"; ANN-N carries no such label.
- **Don't assert:** the label's colour or position.

#### TC-17-A9: After "Got it" on a page other than the dashboard, focus goes to that page's main heading (v1.1)
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** Yes
**Role:** U-JUAN, keyboard, opening Dues & Payments by bookmark with ANN-W unread. **Tags:** —
- **Expected:** After "Got it", focus is on the Dues & Payments main heading; the page is not swapped for the dashboard.
- **Don't assert:** —

#### TC-17-A10: Each pop-up shows the payment-account footer (v1.1)
**Priority** P2 · **Type** Integration · **Layer** Unit · **Writes** No
**Role:** U-JUAN with ANN-W and ANN-R unread. **Tags:** Cross-reference TC-16-N5 (footer present in a one-item pop-up; not repeated here) · NG-5 (confirm the reading for 11 items) *(2026-12-07: narrowed to the several-item part)*
- **Expected:** "The HOA never changes its payment account by announcement. Pay only through Pay with QR." ends each announcement in the pop-up (REQ-016 decision 7 scenario: every announcement "as the banner, the pop-up or in the list … ends with" it), so two items show it twice; it can't be removed by staff content.
- **Don't assert:** the footer count with 11 items (C8), until NG-5 confirms.

## B. Once per person, on every device

#### TC-17-B1: After "Got it" on the phone, the laptop doesn't show it
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** U-JUAN on two devices. **Tags:** Staging note: two sessions
- **Expected:** The laptop's next open shows no pop-up for ANN-W.
- **Don't assert:** an already-open laptop session.

#### TC-17-B2: Another member of the same household still sees it
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** No
**Role:** U-ELENA after U-JUAN pressed "Got it". **Tags:** —
- **Expected:** The pop-up shows for U-ELENA.
- **Don't assert:** —

#### TC-17-B3: Reopening on the same device after "Got it" shows no pop-up
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** No
**Role:** U-JUAN. **Tags:** —
- **Expected:** No pop-up on reload, on a new tab, or after signing out and in.
- **Don't assert:** —

#### TC-17-B4: Leaving without pressing "Got it" shows it again next time
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** U-MARIA. **Tags:** —
- **Action:** Open the portal, close the tab with the pop-up open; open again.
- **Expected:** Pop-up shows again; no `ackAt` exists.
- **Don't assert:** —

#### TC-17-B5: A person linked after the announcement was posted sees it
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-NEW, linked to HH-M after ANN-W was posted. **Tags:** —
- **Expected:** Pop-up on their first dashboard open (after the join flow).
- **Don't assert:** —

## C. Several important announcements, and the selection rule

#### TC-17-C1: Two unread important announcements show in one pop-up, newest first
**Priority** P1 · **Type** Happy path · **Layer** Unit · **Writes** No
**Role:** U-JUAN with ANN-W and ANN-R unread. **Tags:** —
- **Expected:** Title "2 important announcements"; ANN-R (newer) above ANN-W.
- **Don't assert:** —

#### TC-17-C2: One "Got it" marks both as seen
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** U-JUAN. **Tags:** —
- **Expected:** Both `reads/{uid}` documents get `ackAt`; next open shows no pop-up; both counts go up by one for HH-B.
- **Don't assert:** —

#### TC-17-C3: With one already acknowledged, only the other shows, under the singular title
**Priority** P2 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** U-JUAN acknowledged ANN-W only. **Tags:** —
- **Expected:** "Important announcement" with ANN-R only.
- **Don't assert:** —

#### TC-17-C4: Three or more unread show in one scrollable pop-up with "Got it" reachable
**Priority** P3 · **Type** Boundary · **Layer** UI · **Writes** Yes
**Role:** Homeowner, 375 px. **Tags:** —
- **Expected:** "{n} important announcements", all listed newest first; "Got it" visible without scrolling the page.
- **Don't assert:** —

#### TC-17-C5: With 11 live announcements and the newest important, the important one pops up
**Priority** P1 · **Type** Boundary · **Layer** API · **Writes** No
**Role:** U-JUAN. **Tags:** Cross-reference TC-16-F9 (banner side) · Clock: seeded · Asia/Manila + UTC *(v1.1: G-2 answered; P2 → P1)*
- **Setup:** ANN-F01 … F10 live (not important); ANN-W posted today, important, with the **latest** banner end date of the 11 (the one v1's query, ordered by `bannerUntil` with limit 10, would drop).
- **Expected:** The pop-up shows ANN-W. The banner shows the newest non-important one, not ANN-W.
- **Don't assert:** the query shape (Sol Arch to confirm).

#### TC-17-C6: If one of two acknowledgements fails to save, that one shows again next time
**Priority** P3 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** U-JUAN. **Tags:** Staging note: fault injection on one write
- **Expected:** The saved one is gone for good; the failed one pops up on the next open; the homeowner was not blocked.
- **Don't assert:** —

#### TC-17-C7: With exactly 10 live announcements, an important one at the far end still pops up (v1.1)
**Priority** P1 · **Type** Boundary · **Layer** API · **Writes** No
**Role:** U-JUAN. **Tags:** Clock: seeded · Asia/Manila + UTC
- **Setup:** ANN-F01 … F09 live and ANN-W important, ANN-W with the latest banner end date and the oldest posting date of the 10.
- **Expected:** The pop-up shows ANN-W.
- **Don't assert:** the query shape.

#### TC-17-C8: Eleven unread important announcements all appear in one pop-up (v1.1)
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** U-JUAN, ANN-I01 … I11 live and unread. **Tags:** Clock: seeded · Asia/Manila + UTC
- **Expected:** Title "11 important announcements"; all 11 listed newest first; one "Got it" writes 11 `ackAt` records; next open shows none.
- **Don't assert:** the paging mechanics.

#### TC-17-C9: An important announcement posted 90 days ago with its banner ending today still pops up (v1.1)
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** No
**Role:** U-JUAN. **Tags:** 90-day value · Clock: seeded · Asia/Manila + UTC · Staging note: seed `postedAt` 90 days before the seeded Manila date, banner end on that date
- **Expected:** Pops up today until 23:59:59 Manila; tomorrow, none (D2's rule).
- **Don't assert:** the query window itself (Sol Arch shape).

## D. When it stops popping up, and how it relates to the banner

#### TC-17-D1: No pop-up after the banner end date
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner who never pressed "Got it". **Tags:** Clock: seeded · Asia/Manila + UTC
- **Setup:** ANN-W banner end Dec 1.
- **Expected:** Dec 2 Manila: no pop-up; ANN-W still listed under Announcements.
- **Don't assert:** —

#### TC-17-D2: On the end date itself, until 23:59:59 Manila, it still pops up
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Clock: seeded · Asia/Manila + UTC
- **Expected:** Dec 1 23:59:59 Manila: pop-up; Dec 2 00:00:01: none.
- **Don't assert:** —

#### TC-17-D3: The end follows Manila midnight, not UTC
**Priority** P1 · **Type** Boundary · **Layer** Unit · **Writes** No
**Role:** Homeowner. **Tags:** Clock: seeded · Asia/Manila + UTC (the device itself at Dec 2 07:00 Manila)
- **Setup:** Device at Dec 2 07:00 Manila (Dec 1 23:00 UTC).
- **Expected:** No pop-up.
- **Don't assert:** —

#### TC-17-D4: A deleted important announcement doesn't pop up
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** Homeowner who hadn't seen it; S-ADMIN deletes. **Tags:** —
- **Expected:** No pop-up on the next open.
- **Don't assert:** —

#### TC-17-D5: The edit form doesn't offer the Important tick for an existing announcement
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** S-ADMIN opening ANN-N and ANN-W to edit. **Tags:** Cross-reference TC-16-G9 (the server refusal of an `important` change is proven there, not repeated) *(2026-12-07: narrowed to the form; P1 → P2; Writes Yes → No; retitled)*
- **Expected:** Neither edit form offers an Important tick or any control that changes it.
- **Don't assert:** the rules refusal (TC-16-G9).

#### TC-17-D6: A non-important announcement never pops up
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** Homeowner with only ANN-N live. **Tags:** —
- **Expected:** Banner only; no dialog.
- **Don't assert:** —

#### TC-17-D7: An unacknowledged important announcement shows as the pop-up, not as the banner
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** U-JUAN with only ANN-W live, unread. **Tags:** ≡ TC-16-F16, before "Got it" (run once, report both) *(v1.1: G-1 answered; P2 → P1; title changed)*
- **Expected:** ANN-W is in the pop-up; no banner shows ANN-W on any homeowner page (with no other live announcement, no banner at all). No × exists for it, so no `dismissedAt` is ever written for ANN-W.
- **Don't assert:** —

#### TC-17-D8: An important announcement posted during a homeowner's session pops up no later than their next open
**Priority** P2 · **Type** UI/UX (copy honesty) · **Layer** UI · **Writes** Yes
**Role:** U-JUAN signed in, mid-way through Pay with QR; S-ADMIN posts ANN-R. **Tags:** NG-3 *(v1.1: decision 8 (b) makes results live; "once per session" dropped)*
- **Expected:** ANN-R pops up no later than U-JUAN's next open. Whether it pops up within the current session, and whether it may interrupt the half-filled Pay with QR form: NG-3.
- **Don't assert:** current-session behaviour, until NG-3.

#### TC-17-D9: Deleted while the pop-up is open, the item leaves the pop-up within seconds
**Priority** P2 · **Type** Stale reference · **Layer** UI · **Writes** Yes
**Role:** U-JUAN with the pop-up open showing ANN-W and ANN-R; S-ADMIN deletes ANN-W. **Tags:** Cross-reference TC-16-H10 *(v1.1: decision 8 (b); P3 → P2)*
- **Expected:** Within a few seconds, without a reload, ANN-W is gone from the open pop-up and the title reads "Important announcement" with ANN-R only. "Got it" then closes it without an error and writes `ackAt` for ANN-R.
- **Don't assert:** whether a late `ackAt` on the deleted ANN-W is kept; the count.

#### TC-17-D10: After "Got it", the important announcement doesn't appear as the banner either (v1.1)
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** U-JUAN with only ANN-W live. **Tags:** ≡ TC-16-F16, after "Got it" (run once, report both)
- **Action:** Press "Got it"; visit the dashboard, Announcements, Dues & Payments and Pay with QR; reload.
- **Expected:** No banner shows ANN-W anywhere; ANN-W is only in the list (A8).
- **Don't assert:** —

#### ~~TC-17-D11: With an important and a normal announcement live, the banner shows the normal one while the pop-up shows the important one~~ — Retired in v1.1
**Priority** P2 · **Type** Integration · **Writes** No
**Retired in v1.1 (post-review alignment, 2026-12-07):** the same scenario as TC-16-F15 (REQ-016's "Important announcements appear as the pop-up, not the banner"), which already asserts both the pop-up and the banner. Each scenario once: run TC-16-F15.

#### TC-17-D12: Deleted while it is the only item in the open pop-up, the pop-up closes and the page is usable (v1.1)
**Priority** P2 · **Type** Stale reference · **Layer** UI · **Writes** Yes
**Role:** U-MARIA with the pop-up open showing ANN-W only; S-ADMIN deletes ANN-W. **Tags:** NG-4 (focus and announcement)
- **Expected:** Within a few seconds the pop-up closes without a reload; no `ackAt` is written for U-MARIA; the page behind is usable (first tap works, J8's rule). Where focus goes and what a screen reader hears: NG-4.
- **Don't assert:** focus position, until NG-4.

#### TC-17-D13: Switching to "My household" after a deletion doesn't pop it up (v1.1)
**Priority** P2 · **Type** Stale reference · **Layer** UI · **Writes** Yes
**Role:** S-TREAS-HO in the treasurer view, ANN-W unread; S-ADMIN deletes ANN-W; then she switches to "My household". **Tags:** —
- **Expected:** No pop-up for ANN-W, in the same session, without a reload.
- **Don't assert:** —

#### TC-17-D14: An edit made while nobody has pressed "Got it" shows in an open pop-up within seconds (v1.1)
**Priority** P3 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** U-MARIA with the pop-up open on ANN-E (`seenHouseholdCount` 0); S-ADMIN edits ANN-E's message. **Tags:** —
- **Expected:** The open pop-up shows the new message within a few seconds without a reload; "Got it" still works.
- **Don't assert:** "Edited {date}" in the pop-up (REQ-016 G-2: list only).

## E. The seen-by count

#### TC-17-E1: Staff see "Seen by {n} of {linked} linked households ({total} in total)"
**Priority** P1 · **Type** Happy path · **Layer** API · **Writes** Yes
**Role:** S-ADMIN. **Tags:** Provisional — SA-001 follow-up · Staging note: bulk seed
- **Setup:** 623 active households, 340 linked; members of 120 households pressed "Got it" on ANN-W.
- **Expected:** "Seen by 120 of 340 linked households (623 in total)".
- **Don't assert:** —

#### TC-17-E2: Two members of one household pressing "Got it" at the same moment count once
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** U-JUAN and U-ELENA. **Tags:** Provisional — SA-001 follow-up · Staging note: two sessions at once
- **Expected:** One `householdReads/HH-B`; `seenHouseholdCount` up by exactly 1.
- **Don't assert:** which member's trigger created it.

#### TC-17-E3: Pressing "Got it" twice counts the household once
**Priority** P1 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** U-JUAN. **Tags:** —
- **Expected:** One `ackAt`; count up by 1.
- **Don't assert:** —

#### TC-17-E4: A household that saw it and then unlinked stays counted
**Priority** P1 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-ADMIN; HH-A unlinked after U-ANA pressed "Got it". **Tags:** Staging note: bulk seed
- **Setup:** E1, with HH-A among the 120; then its only member removed.
- **Expected:** "Seen by 120 of 339 linked households (623 in total)".
- **Don't assert:** —

#### TC-17-E5: A staff member with no household isn't counted
**Priority** P1 · **Type** Negative · **Layer** API · **Writes** Yes
**Role:** S-ADMIN (a `reads` record with `ackAt` saved for him). **Tags:** Provisional — SA-001 follow-up
- **Expected:** `seenHouseholdCount` unchanged; no `householdReads` created.
- **Don't assert:** —

#### TC-17-E6: A trigger delivered twice counts once
**Priority** P1 · **Type** Data integrity · **Layer** API · **Writes** Yes
**Role:** none (trigger). **Tags:** Provisional — SA-001 follow-up · Staging note: replay the event
- **Expected:** Count up by 1; one `householdReads`.
- **Don't assert:** —

#### TC-17-E7: A linked but deactivated household is in neither figure
**Priority** P1 · **Type** Boundary · **Layer** API · **Writes** No
**Role:** S-ADMIN. **Tags:** Staging note: HH-X1 seeded linked and inactive (REQ-004 decision 9 c means the app can't create it) *(v1.1: G-3 answered; P2 → P1)*
- **Setup:** 623 active households, 340 linked, plus HH-X1 (linked, inactive).
- **Expected:** "… of 340 linked households (623 in total)"; HH-X1 is in neither figure.
- **Don't assert:** —

#### TC-17-E8: Before anyone presses "Got it", the count reads "Seen by 0 of …"
**Priority** P2 · **Type** Boundary (zero) · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Expected:** "Seen by 0 of 340 linked households (623 in total)"; not blank, not "—".
- **Don't assert:** —

#### TC-17-E9: The count may exceed the current linked figure after unlinks
**Priority** P3 · **Type** Boundary · **Layer** Unit · **Writes** Yes
**Role:** S-ADMIN. **Tags:** Staging note
- **Setup:** 3 linked households, all pressed "Got it"; then 1 unlinked.
- **Expected:** "Seen by 3 of 2 linked households ({total} in total)", shown as is (accepted, Out of scope); no error.
- **Don't assert:** —

#### TC-17-E10: The board also sees the "Pop-up on sign-in" pill, as text
**Priority** P2 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** S-BOARD. **Tags:** Cross-reference TC-16-A13 (which items carry the pill, admin view; not repeated) *(2026-12-07: narrowed to the board view and text-not-colour; retitled)*
- **Expected:** The board's read-only list shows the pill on ANN-W and ANN-R; the pill is readable text, not colour alone.
- **Don't assert:** the admin view (TC-16-A13).

#### TC-17-E11: Staff copy says "Seen by", never "notified" or "read by everyone"
**Priority** P2 · **Type** UI/UX (copy honesty) · **Layer** Unit · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Expected:** No "notified", "delivered" or "received" wording anywhere on the staff announcement.
- **Don't assert:** —

#### TC-17-E12: The count is current when staff open the announcement again
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** S-ADMIN; U-MARIA presses "Got it" in between. **Tags:** —
- **Expected:** On reopening, the count is one higher.
- **Don't assert:** live update while open (decision 8 b covers homeowner results, not the staff count).

#### TC-17-E13: When the linked total can't load, staff see the count with "Couldn't load the linked total"
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** S-ADMIN; the `households` count queries fail (fault injection), 120 households seen. **Tags:** Staging note: fail the count queries only *(v1.1: G-4 answered; P3 → P2; title changed)*
- **Expected:** "Seen by 120 households. Couldn't load the linked total. Try again." with a "Try again" button; never "of 0 linked households" or "(0 in total)".
- **Don't assert:** —

#### TC-17-E14: The treasurer and board see the count
**Priority** P2 · **Type** Security (role) · **Layer** UI · **Writes** No
**Role:** S-TREAS, S-BOARD. **Tags:** —
- **Expected:** Same count line as the admin office.
- **Don't assert:** —

#### TC-17-E15: The linked total costs about two reads, with no stored counter
**Priority** P3 · **Type** Data integrity (cost) · **Layer** API · **Writes** No
**Role:** S-ADMIN. **Tags:** Provisional — SA-001 follow-up · Staging note: emulator request log
- **Expected:** Two `count()` aggregation queries per open; no kept linked-total document.
- **Don't assert:** exact billing.

#### TC-17-E16: An unlinked deactivated household isn't in the total (v1.1)
**Priority** P2 · **Type** Boundary · **Layer** API · **Writes** No
**Role:** S-ADMIN. **Tags:** —
- **Setup:** E1's households plus HH-X2 (not linked, inactive).
- **Expected:** "(623 in total)", not 624; the linked figure unchanged.
- **Don't assert:** —

#### TC-17-E17: A reactivated household returns to the total the next time staff open the announcement (v1.1)
**Priority** P3 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** S-ADMIN reactivates HH-X2 (REQ-003), then reopens ANN-W. **Tags:** —
- **Expected:** "(624 in total)"; the linked figure unchanged (HH-X2 isn't linked).
- **Don't assert:** —

#### TC-17-E18: "Try again" loads the totals and shows the full line (v1.1)
**Priority** P2 · **Type** Negative (recovery) · **Layer** Unit · **Writes** No
**Role:** S-ADMIN on E13's screen; the fault is then removed. **Tags:** Staging note: fault injection
- **Expected:** After "Try again", "Seen by 120 of 340 linked households (623 in total)"; the failure line is gone. If the queries fail again, the failure line stays (no false zero).
- **Don't assert:** a spinner's look.

## F. Privacy and rules

All F cases assert the refusal explicitly.

#### TC-17-F1: Homeowners see no count
**Priority** P1 · **Type** Security (privacy) · **Layer** UI · **Writes** No
**Role:** U-JUAN. **Tags:** — *(v1.1: G-5 answered)*
- **Expected:** No "Seen by" anywhere on homeowner screens; `seenHouseholdCount` isn't rendered.
- **Don't assert:** that the field is absent from the document the homeowner reads: it is there by design (G-5 accepted; F11 checks what else is there).

#### TC-17-F2: A homeowner can't read other people's read records
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-JUAN. **Tags:** —
- **Action:** Get `reads/{U-ELENA uid}`; query the `reads` collection.
- **Expected:** Both refused.
- **Don't assert:** —

#### TC-17-F3: Staff can't read an individual's read record or list them
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** S-ADMIN, S-TREAS, S-BOARD. **Tags:** —
- **Expected:** Get and list of `reads` refused; the count still shows.
- **Don't assert:** —

#### TC-17-F4: No client can read `householdReads`
**Priority** P1 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** S-ADMIN, U-JUAN. **Tags:** Provisional — SA-001 follow-up
- **Expected:** Refused.
- **Don't assert:** —

#### TC-17-F5: No client can write `householdReads` or `seenHouseholdCount`
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-ADMIN, U-JUAN. **Tags:** Provisional — SA-001 follow-up *(v1.1: tag added; it asserts `householdReads`)*
- **Expected:** Create `householdReads/HH-M`, set `seenHouseholdCount` to 600: both refused; values unchanged.
- **Don't assert:** —

#### TC-17-F6: An acknowledgement can't be changed once set
**Priority** P1 · **Type** Security (data integrity) · **Layer** API · **Writes** Yes
**Role:** U-JUAN. **Tags:** Clock: seeded · Asia/Manila + UTC
- **Action:** Update his `ackAt` to a later time; delete his `reads` document.
- **Expected:** Both refused; the original record stands.
- **Don't assert:** —

#### TC-17-F7: On an important announcement the app writes only `ackAt`; the two keys stay independent in the rules
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-JUAN. **Tags:** — *(v1.1: G-1 answered; title changed)*
- **Expected:** Pressing "Got it" on ANN-W writes `ackAt` and no `dismissedAt`. At data level, with `dismissedAt` already set on a `reads` record, a first `ackAt` is accepted and `dismissedAt` is unchanged; and the other way round.
- **Don't assert:** —

#### TC-17-F8: `ackAt` must be the server time and no other key is accepted
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-JUAN's browser. **Tags:** Clock: seeded · Asia/Manila + UTC
- **Action:** Write `ackAt` as a client timestamp a day earlier; write with an extra `householdId`.
- **Expected:** Both refused.
- **Don't assert:** —

#### TC-17-F9: A person can't create a read record for someone else
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-JUAN. **Tags:** —
- **Expected:** Creating `reads/{U-MARIA uid}` refused; HH-M's count unchanged.
- **Don't assert:** —

#### TC-17-F10: A signed-in person with no household can't create a read record
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-DINA. **Tags:** Provisional — SA-001 follow-up *(v1.1: G-6 answered; P2 → P1; title changed)*
- **Action:** Create her own `reads/{uid}` with `ackAt` on ANN-W.
- **Expected:** Refused; no record exists; no count change.
- **Don't assert:** —

#### TC-17-F11: The announcement a member reads carries only the aggregate count, no list of who saw it (v1.1)
**Priority** P2 · **Type** Security (privacy) · **Layer** API · **Writes** No
**Role:** U-JUAN reading ANN-W's document directly. **Tags:** —
- **Expected:** The document holds `seenHouseholdCount` (accepted, G-5) but no `seenBy` list, no household ids and no user ids of people who pressed "Got it" (the mock-up's `seenBy` array is not carried over).
- **Don't assert:** the count's value.

#### TC-17-F12: A guard can't create a read record (v1.1)
**Priority** P1 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** S-GUARD. **Tags:** Provisional — SA-001 follow-up
- **Action:** Create his own `reads/{uid}` with `ackAt` on ANN-W.
- **Expected:** Refused; no record; no count change.
- **Don't assert:** —

#### TC-17-F13: Staff with no household may create their own read record (v1.1)
**Priority** P2 · **Type** Security (role) · **Layer** API · **Writes** Yes
**Role:** S-ADMIN, S-TREAS, S-BOARD (no household). **Tags:** Provisional — SA-001 follow-up
- **Action:** Each creates their own `reads/{uid}` with `ackAt` (server time) on ANN-W.
- **Expected:** Accepted (the rule allows the admin, treasurer and board roles); E5 then shows it isn't counted.
- **Don't assert:** —

#### TC-17-F14: A person just removed from their household can't create a read record (v1.1)
**Priority** P2 · **Type** Security · **Layer** API · **Writes** Yes
**Role:** U-MARIA after S-ADMIN removes her from HH-M (`memberOf` now empty), no staff role. **Tags:** Provisional — SA-001 follow-up · Cross-reference TC-04 Z-block
- **Expected:** Creating `reads/{uid}` with `ackAt` refused; HH-M's count unchanged. G4 covers what she sees.
- **Don't assert:** —

## G. Network

#### TC-17-G1: On a slow connection the pop-up closes at once
**Priority** P1 · **Type** Usability · **Layer** Unit · **Writes** Yes
**Role:** U-JUAN, throttled. **Tags:** Assumption — offline SDK
- **Expected:** The pop-up closes on the press and the dashboard shows; no spinner blocks the homeowner.
- **Don't assert:** when the write lands.

#### TC-17-G2: A "Got it" still queued when the tab closes shows the pop-up again next time
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** Yes
**Role:** U-JUAN offline. **Tags:** Assumption — offline SDK
- **Action:** Press "Got it" offline; close the tab; reconnect; open.
- **Expected:** The pop-up shows again; the household isn't counted.
- **Don't assert:** SDK internals.

#### TC-17-G3: A queued "Got it" saves once the connection returns with the tab open
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** U-JUAN. **Tags:** Assumption — offline SDK
- **Expected:** `ackAt` saved; count up by 1; no pop-up next time.
- **Don't assert:** —

#### TC-17-G4: A refused "Got it" doesn't trap the homeowner
**Priority** P2 · **Type** Negative · **Layer** Unit · **Writes** Yes
**Role:** U-MARIA with the pop-up open, removed from HH-M mid-session so the rule refuses her write (G-6, F14). **Tags:** — *(v1.1: refusal cause now defined by G-6)*
- **Expected:** The pop-up closes; the error is reported (`reportError`) without a message to the homeowner; no endless pop-up loop in the same session.
- **Don't assert:** what her next page shows after removal (TC-04, TC-01-Q11).

## H. Staff aren't interrupted

#### TC-17-H1: A treasurer in the treasurer view gets no pop-up
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** S-TREAS-HO, treasurer view. **Tags:** —
- **Expected:** No pop-up on opening the portal or moving between staff pages.
- **Don't assert:** —

#### TC-17-H2: Switching to "My household" shows the pop-up if not yet acknowledged
**Priority** P1 · **Type** Happy path · **Layer** UI · **Writes** Yes
**Role:** S-TREAS-HO. **Tags:** —
- **Expected:** Pop-up on switching; after "Got it", HH-T counted once; no pop-up on switching back and forth again.
- **Don't assert:** —

#### TC-17-H3: Staff with no household never see it
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** S-ADMIN, S-BOARD. **Tags:** —
- **Expected:** No pop-up anywhere.
- **Don't assert:** —

#### TC-17-H4: Guards never see it
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** S-GUARD. **Tags:** Cross-reference TC-16-J4 (announcement reads refused; not repeated) *(2026-12-07: narrowed to the pop-up)*
- **Expected:** No pop-up in the guard app at sign-in or on any guard page.
- **Don't assert:** the read refusal (TC-16-J4).

## J. Flow and navigation

#### TC-17-J1: With a privacy re-acknowledgement pending, the privacy notice comes first, then the pop-up
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** Linked homeowner (U-JUAN) who must re-acknowledge a materially changed privacy notice (REQ-005), with ANN-W unread. **Tags:** Cross-reference TC-05-P10 *(v1.1: G-7 answered, r6; title changed)*
- **Expected:** "We've updated our privacy notice" shows first; after "Continue", the pop-up shows on the page he lands on; after "Got it", that page. Both acknowledgements are recorded; neither screen hides the other's button.
- **Don't assert:** —

#### TC-17-J2: Opening the portal from a link to Dues & Payments shows the pop-up there, and he stays there after "Got it"
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** U-JUAN, signed in, opening a notification link to Dues & Payments with ANN-W unread. **Tags:** — *(v1.1: G-8 answered; P2 → P1; title changed)*
- **Expected:** The pop-up shows before Dues & Payments is usable; after "Got it" he is on Dues & Payments (the address unchanged), not the dashboard.
- **Don't assert:** —

#### TC-17-J3: Refreshing with the pop-up open shows it again
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** U-MARIA. **Tags:** —
- **Expected:** Pop-up again; nothing recorded.
- **Don't assert:** —

#### TC-17-J4: Back with the pop-up open doesn't get past it
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** U-MARIA, phone Back button. **Tags:** —
- **Expected:** Either the pop-up stays or the person leaves the portal; never a homeowner page usable behind a dismissed pop-up without "Got it".
- **Don't assert:** which.

#### TC-17-J5: Opening any homeowner page by address doesn't bypass the pop-up
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** U-MARIA, ANN-W unread. **Tags:** — *(v1.1: G-8 answered)*
- **Action:** In a new session, type the address of Announcements; then, in another new session, Pay with QR; then Household (each as the first page).
- **Expected:** Each page, as the first homeowner page of its session, shows the pop-up before it is usable.
- **Don't assert:** —

#### TC-17-J6: A signed-in person with no household never gets the pop-up
**Priority** P1 · **Type** Negative · **Layer** Unit · **Writes** No
**Role:** U-DINA on the not-linked screen. **Tags:** —
- **Expected:** No pop-up; no announcement text visible.
- **Don't assert:** —

#### TC-17-J7: After redeeming an invite, the pop-up shows after the confirmation and before the new member's dashboard
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** U-NEW (privacy notice already acknowledged). **Tags:** Cross-reference TC-04-P16 *(v1.1: G-7 order stated)*
- **Expected:** "You're joining …" confirm → redeem → pop-up → "Got it" → dashboard; no double pop-up; the confirm screen is never covered by the pop-up.
- **Don't assert:** —

#### TC-17-J8: After "Got it", the dashboard's first tap works
**Priority** P2 · **Type** Integration · **Layer** UI · **Writes** Yes
**Role:** U-JUAN. **Tags:** —
- **Expected:** "Pay with QR" responds to the first tap; no invisible overlay remains.
- **Don't assert:** —

#### TC-17-J9: At a first sign-in with an invite code: privacy notice, then "You're joining", then the pop-up, then the dashboard (v1.1)
**Priority** P1 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** U-FIRST, first sign-in, HH-A's unused invite code, ANN-W live. **Tags:** Staging note: order-dependent with E4 (both touch HH-A); reseed or use a separate household
- **Expected:** In this order, one at a time: "Privacy notice" → "You're joining Blk 2 Lot 7" → "Important announcement" → her dashboard. Privacy acknowledgement, membership and `ackAt` are all recorded.
- **Don't assert:** timing between screens.

#### TC-17-J10: The pop-up never shows while the privacy notice is pending (v1.1)
**Priority** P1 · **Type** Negative · **Layer** UI · **Writes** No
**Role:** U-JUAN on the privacy notice (material change), ANN-W unread. **Tags:** Cross-reference TC-05-P10
- **Action:** Stay on the notice; reload; open a deep link to Dues & Payments in a second tab.
- **Expected:** Only the privacy notice shows each time; no pop-up dialog is open, behind or on top; no `ackAt` written.
- **Don't assert:** whether the dialog element exists hidden in the page.

#### TC-17-J11: Pressing "I don't agree" on the privacy notice signs the person out without showing the pop-up (v1.1)
**Priority** P2 · **Type** Negative · **Layer** UI · **Writes** Yes
**Role:** U-JUAN on the privacy notice, ANN-W unread. **Tags:** —
- **Expected:** Signed out with the office contact message (REQ-005); the pop-up never shows; no `ackAt`; next sign-in starts at the notice again.
- **Don't assert:** —

#### TC-17-J12: The name page comes before the notice and the pop-up (v1.1)
**Priority** P3 · **Type** Navigation · **Layer** Unit · **Writes** Yes
**Role:** U-LEA (no person record), privacy notice pending, ANN-W unread. **Tags:** Cross-reference TC-05 (REQ-005 G-10)
- **Expected:** "What's your name?" → privacy notice → pop-up → her dashboard.
- **Don't assert:** —

#### TC-17-J13: A deep link opened while signed out is kept through the notice, and the pop-up shows on that page (v1.1)
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** Yes
**Role:** U-JUAN signed out, privacy notice pending, ANN-W unread, opening a Dues & Payments link. **Tags:** Cross-reference TC-05 (REQ-005 G-13, G-14)
- **Expected:** Sign in → privacy notice → "Continue" → Dues & Payments with the pop-up on it → "Got it" → still Dues & Payments.
- **Don't assert:** —

#### TC-17-J14: After "Got it", moving between homeowner pages shows no pop-up (v1.1)
**Priority** P2 · **Type** Navigation · **Layer** UI · **Writes** No
**Role:** U-JUAN after "Got it" on ANN-W (no other important announcement). **Tags:** —
- **Action:** Dashboard → Announcements → Dues & Payments → Pay with QR → back.
- **Expected:** No pop-up on any page; the correct menu item is highlighted on each.
- **Don't assert:** —

## K. Usability (WCAG 2.2 AA, 375 px)

#### TC-17-K1: The pop-up is a real modal dialog labelled by its heading
**Priority** P2 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner, screen reader. **Tags:** —
- **Expected:** `role="dialog"`, `aria-modal="true"`, `aria-labelledby` pointing at "Important announcement"; the page behind is inert.
- **Don't assert:** implementation (native `<dialog>` or not).

#### TC-17-K2: Focus moves to the heading and Tab stays inside
**Priority** P1 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner, keyboard. **Tags:** —
- **Expected:** Focus on the heading at open; Tab and Shift+Tab cycle inside; "Got it" reachable and activated by Enter and Space.
- **Don't assert:** —

#### TC-17-K3: The message is read out by a screen reader
**Priority** P2 · **Type** Usability · **Layer** Manual · **Writes** No
**Role:** Homeowner with NVDA and VoiceOver. **Tags:** —
- **Expected:** Heading, intro, each item's date, title and message are announced in order.
- **Don't assert:** —

#### TC-17-K4: At 375 px, "Got it" is visible without scrolling for a message under 600 characters, footer included
**Priority** P2 · **Type** Responsive · **Layer** UI · **Writes** No
**Role:** Homeowner, 375 × 667. **Tags:** DEF-001 · NG-5 (whether the 600 counts the footer) *(v1.1: decision 7 footer now in the pop-up)*
- **Expected:** A 599-character message plus the payment-account footer: "Got it" on screen with no scrolling.
- **Don't assert:** —

#### TC-17-K5: A long message scrolls inside the dialog with "Got it" fixed at the bottom
**Priority** P2 · **Type** Responsive · **Layer** UI · **Writes** No
**Role:** Homeowner, 375 px. **Tags:** DEF-001
- **Expected:** A 2,000-character message (and C4's several items) scroll inside; "Got it" stays visible; the page behind doesn't scroll.
- **Don't assert:** —

#### TC-17-K6: Text is at least 16 px on phones and "Got it" at least 44 px
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner, phone. **Tags:** —
- **Expected:** Body text ≥ 16 px; "Got it" ≥ 44 × 44 px and the first action.
- **Don't assert:** —

#### TC-17-K7: Contrast meets 4.5:1 in both brands
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** All dialog text ≥ 4.5:1; the important style isn't colour alone.
- **Don't assert:** —

#### TC-17-K8: Nothing shifts under the pop-up when it closes
**Priority** P3 · **Type** UI/UX · **Layer** UI · **Writes** No
**Role:** Homeowner. **Tags:** —
- **Expected:** The page behind is already laid out; closing reveals it without a jump.
- **Don't assert:** —

#### ~~TC-17-K9: The staff form shows the guidance under the Important tick~~ — Retired in v1.1
**Priority** P3 · **Type** UI/UX · **Writes** No
**Retired in v1.1 (post-review alignment, 2026-12-07):** the same check as TC-16-A10 ("The form offers the Important tick with its hint"), which asserts the identical hint text. Each scenario once: run TC-16-A10.

#### TC-17-K10: The same words everywhere
**Priority** P3 · **Type** UI/UX (consistency) · **Layer** Unit · **Writes** No
**Role:** Homeowner and staff. **Tags:** —
- **Expected:** "Important announcement", "Got it", "Pop-up on sign-in", "Seen by", "Important" exactly; no "OK", "Acknowledge" or "Dismiss" on the pop-up.
- **Don't assert:** —

#### TC-17-K11: "Try again" on the count-failure line is a usable button (v1.1)
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** S-ADMIN, keyboard and screen reader, on E13's screen. **Tags:** —
- **Expected:** A button named "Try again", reachable by Tab, activated by Enter and Space, at least 24 × 24 px (WCAG 2.2 target size); the failure line is announced when it appears.
- **Don't assert:** —

#### TC-17-K12: The "Important" list label is text, not colour alone (v1.1)
**Priority** P3 · **Type** Usability · **Layer** UI · **Writes** No
**Role:** Homeowner, screen reader, both brands. **Tags:** —
- **Expected:** "Important" is read out with the list item; contrast ≥ 4.5:1.
- **Don't assert:** —

## L. Editing after "Got it" (REQ-016 decision 6 (a), approved)

#### TC-17-L1: Staff can't change the title or message once anyone (counted) pressed "Got it"
**Priority** P1 · **Type** Negative · **Layer** Journey · **Writes** Yes
**Role:** U-JUAN presses "Got it" in the pop-up on ANN-E (count 0 before); then S-ADMIN opens ANN-E to edit. **Tags:** Cross-reference TC-16-G8 (the locked form and its copy with a seeded count of 1; not repeated) *(v1.1: decision 6 (a) approved; Blocked tag dropped. 2026-12-07: narrowed to the end-to-end path)*
- **Expected:** Once the count reads 1 after a real "Got it" from the pop-up (no seeding), the edit form is locked as TC-16-G8 describes.
- **Don't assert:** the form's details and copy (TC-16-G8); the server refusal (TC-16-G16); the banner date (TC-16-G17).

#### ~~TC-17-L2: With option (b), staff are warned how many had already pressed "Got it"~~ — Retired in v1.1
**Priority** P2 · **Type** UI/UX · **Writes** Yes
**Retired in v1.1:** REQ-016 decision 6 was approved as **(a)**, not (b) (REQ-017 r7: "G-9 can't arise"). There is no "Edited after {n} households pressed Got it" warning and no edit after "Got it" to re-pop. The lock is proven by L1 and TC-16-G8 / G16; the banner date edit by TC-16-G17 and L6.

#### ~~TC-17-L3: A title or message edit sent directly after "Got it" is refused by the server~~ — Retired in v1.1
**Priority** P1 · **Type** Security · **Writes** Yes
**Retired in v1.1 (post-review alignment, 2026-12-07):** the same scenario as TC-16-G16 (same setup, action and refusal). Each scenario once: run TC-16-G16.

#### ~~TC-17-L4: While nobody has pressed "Got it", the title and message can still be edited~~ — Retired in v1.1
**Priority** P2 · **Type** Boundary (zero) · **Writes** Yes
**Retired in v1.1 (post-review alignment, 2026-12-07):** the edit at count 0 is TC-16-G18; the new text reaching an open pop-up is D14. Each scenario once: run those.

#### ~~TC-17-L5: After "Got it", "Show banner until" can still be changed~~ — Retired in v1.1
**Priority** P2 · **Type** Happy path · **Writes** Yes
**Retired in v1.1 (post-review alignment, 2026-12-07):** the date edit on a locked announcement is TC-16-G17, and the 90-day range on edit is TC-16-G5 (with its clock rule). Each scenario once: run those. L6 keeps the pop-up side.

#### TC-17-L6: Extending the banner date doesn't pop it up again for people who pressed "Got it" (v1.1)
**Priority** P2 · **Type** Integration · **Layer** API · **Writes** Yes
**Role:** U-JUAN (pressed "Got it" on ANN-W); S-ADMIN extends ANN-W's end date. **Tags:** 90-day value · Clock: seeded · Asia/Manila + UTC
- **Expected:** U-JUAN's next open shows no pop-up; U-MARIA (not yet pressed) still sees it until the new end date; the count is unchanged by the edit.
- **Don't assert:** —

#### ~~TC-17-L7: A title edit saved after someone pressed "Got it" while the form was open is refused~~ — Retired in v1.1
**Priority** P2 · **Type** Stale reference · **Writes** Yes
**Retired in v1.1 (post-review alignment, 2026-12-07):** the same scenario as TC-16-G19 (edit open, a household presses "Got it", count reaches 1, save refused, no success toast). Its open copy question is TC-16's NG-7, so TC-17's NG-2 is withdrawn. Each scenario once: run TC-16-G19.

#### TC-17-L8: "Got it" pressed only by staff with no household doesn't lock the text (v1.1)
**Priority** P3 · **Type** Boundary · **Layer** API · **Writes** Yes
**Role:** S-ADMIN (no household) has an `ackAt` saved on ANN-E (count stays 0, E5); S-TREAS then edits ANN-E's message. **Tags:** ≡ TC-16-G20 (run once, report both) *(2026-12-07: NG-1 tag removed; answered by REQ-016 decision 6 "at least one household", the rule `seenHouseholdCount > 0`, and REQ-017 "A staff member with no household is not counted")*
- **Expected:** `seenHouseholdCount` stays 0, so the title and message can still be edited and saved; no "Post a correction instead". This is the intended behaviour.
- **Don't assert:** —

#### TC-17-L9: An edit in the seconds between a homeowner's "Got it" and the count update leaves the stored text and the staff screen in agreement (v1.1)
**Priority** P2 · **Type** Concurrency · **Layer** API · **Writes** Yes
**Role:** U-MARIA presses "Got it" on ANN-E (count 0); S-ADMIN's browser sends a message edit immediately after `ackAt` is saved, before the trigger has counted. **Tags:** NG-1 (allowed or refused; same window as TC-16 NG-8, TC-16-G19) · Staging note: pause or delay the counting trigger in the emulator
- **Expected (under every reading):** What the staff screen reports matches what is stored: if the edit is saved, the stored message is the edit and the screen says so; if refused, the stored message is unchanged and nothing is reported as saved. Whether the edit is allowed in this window (REQ-016's rule checks `seenHouseholdCount > 0`) or refused (REQ-017's "once anyone has pressed"): NG-1.
- **Don't assert:** allowed or refused, until NG-1; how the rule knows (count or `reads` lookup).

## X. Exploratory charters

#### TC-17-X1: 20 minutes trying to get past the pop-up without "Got it"
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** No
**Role:** Homeowner on desktop and phone. **Tags:** —
- **Charter:** Escape, backdrop, Back, swipe, browser zoom, devtools removal of the dialog, deep links, a second tab, rotating the phone, reader mode. Note any path to a usable page. Time-box 20 min.

#### TC-17-X2: 15 minutes trying to skew the seen-by count
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** Homeowners in one household, staff, a no-household account. **Tags:** —
- **Charter:** Simultaneous "Got it" from several members and devices, offline then online, unlink and relink, remove and re-add, staff acknowledging in "My household"; compare the count with `householdReads`. Time-box 15 min.

#### TC-17-X3: 15 minutes on the order of blocking screens (v1.1)
**Priority** P2 · **Type** Exploratory · **Layer** Manual · **Writes** Yes
**Role:** New and returning homeowners, a staff member who is also a homeowner. **Tags:** —
- **Charter:** Combine first sign-in, a materially changed privacy notice, an invite code, the name page, a deep link, a "My household" switch, an announcement deleted or posted mid-flow and two tabs; look for two blocking screens at once, a screen skipped, the pop-up behind the notice, or landing on the wrong page. Time-box 15 min.

---

## Cases that hinge on open decisions or open architecture

| Open item | Who decides | Cases |
|---|---|---|
| ~~REQ-016 decision 6: editing after "Got it"~~ | **Approved (a)**, 2026-11-28 | L-block runnable; L2 retired |
| REQ-016 90-day limit on the banner end date | Written into REQ-016 r5 (G-10); owner may choose a different value | C9, L6 (tag *90-day value*: only their dates move); the range on edit is TC-16-G5 |
| Selection query shape (REQ-016 r5, G-9) | Sol Arch | C5, C7–C9 assert the outcome only |
| Live listener read cost (decision 8 b) | Sol Arch | D9, D12–D14 assert behaviour only |
| Delete `reads` and `householdReads` 12 months after the banner ends | Data Protection Officer | No case in R1 (nothing deletes them) |
| A "not yet seen" list for the office | Admin office | Out of scope; F4 proves `householdReads` stays hidden |
| `householdReads`, trigger, `memberOf`, count queries, `reads` membership check not in SA-001 | Sol Arch | Tagged *Provisional — SA-001 follow-up*: E1, E2, E5, E6, E15, F4, F5, F10, F12, F13, F14 (11) |
| New gaps NG-1, NG-3 to NG-5 (NG-2 withdrawn) | BA | A10, D8, D12, K4, L9 (only the named part waits) |

## Re-alignment (2026-12-13)

**v1.2, R1 re-alignment.** Sources: [R1-BLOCKED-CASES-PROPOSALS](../requirements/R1-BLOCKED-CASES-PROPOSALS.md) (owner: "Accept all (Recommended)", 2026-12-13): Q15, Q17, "Cases with one part held (S3)"; [R1-REQ-REVISIONS-SOL-ARCH-REVIEW](../requirements/R1-REQ-REVISIONS-SOL-ARCH-REVIEW.md); REQ-017 **r7, unchanged**; REQ-016 **r7**; REQ-015 r6.

| Item | What happened | Why |
|---|---|---|
| All cases | **No case changed.** No case was Blocked; Layers kept | REQ-017 unchanged |
| Q15 (log entries plain sentences, `auditActors`) | No effect here: TC-17 asserts no activity-log entry. The posting and editing entries belong to TC-16 (A15, A17, G22, H14, P5 to P9) | REQ-016 r7 |
| Q17 | Regression bullet added: TC-07-P6 and TC-08-P8 run with this plan in S3 | Q17 |
| Q27 / REQ-015 r6 decision 6 (guards and `config/features`) | No effect: the pop-up doesn't read `config/features`; F12 and H4 already keep guards out | REQ-015 r6 |
| Header, Regression | Depends-on now cites REQ-016 r7; "Not affected" names the two pop-up-dependent cases | — |

**Counts.** Before and after: **109 live, 49 P1, 0 Blocked, 7 retired, 0 new.** No working-default case (Q14, Q21, Q24 don't touch the pop-up).

**Cases with one part held (S3), unchanged:** L9 (NG-1, same as TC-16 NG-8); D8 (NG-3); D12 (NG-4); A10, K4 (NG-5). No Q answered them.

### Review fixes (2026-12-13)

The three reviews (QA-R1-REALIGN-PEER-REVIEW-A and B, SA-R1-REALIGN-REVIEW) raise no finding against TC-17. One change for consistency: S-ADMIN's fixture name is now "ZZ Paolo Aquino", the same as TC-06, TC-12 and TC-16 (PA-17's rule). Counts unchanged: 109 live, 49 P1, 0 Blocked, 7 retired, 0 new.

## v1.1 change log

Source moved from REQ-017 **r4** to **r7** (r5: answers to G-1 to G-9; r6: privacy notice always first; r7: REQ-016 decisions 6 (a) and 8 (b)). Also read against REQ-016 r6 (selection rule, 90-day range, decision 7 footer) and REQ-005 r5 (G-10, G-13, G-14). v1 was not QE-triaged, so every case, new or changed, carried a Layer placeholder for QE (filled at the QE triage, 2026-12-07; see Layer legend).

**Retired (7), ids kept, never reused:**
- **L2** "With option (b), staff are warned …": decision 6 was approved as (a); (b)'s warning and G-9's re-pop question no longer arise. Replaced by L1, L6 and TC-16-G16, G17.
- *Post-review alignment, 2026-12-07 (each scenario once):* **D11** ≡ TC-16-F15 · **K9** (v1 case) ≡ TC-16-A10 · **L3** ≡ TC-16-G16 · **L4** ≡ TC-16-G18 (+ D14) · **L5** ≡ TC-16-G17 and G5 · **L7** ≡ TC-16-G19 (its copy question is TC-16 NG-7, so NG-2 is withdrawn).
- Also retired: status-enumeration row "dismissed as a banner with ×" (G-1: never the banner), and the tags *Gap G-n*, *Blocked — decision 6*, *Blocked — 90-day limit*.

**Changed: expected result now follows the answer (gap or blocked tag removed)** (10):
- C5 (G-2: pops up past 10; P2 → P1; **Writes** Yes → No, it only reads) · D7 (G-1: never the banner; P2 → P1; retitled) · E7 (G-3: inactive in neither figure; P2 → P1; retitled) · E13 (G-4: failure copy; P3 → P2; retitled) · F1 (G-5: field readable, accepted) · F10 (G-6: refused; P2 → P1; retitled) · J1 (G-7: notice first; retitled) · J2 (G-8: shows there, stays there; P2 → P1; retitled) · J5 (G-8: any first page) · L1 (decision 6 (a): Blocked dropped; retitled neutrally "once anyone (counted) pressed"; first narrowed to the form with **Writes** Yes → No, then on 2026-12-07 narrowed to the end-to-end path from a real "Got it", so **Writes** is Yes again; form details are TC-16-G8).

**Changed for another r5–r7 reason** (8):
- A8: the "Important" list label is now specified (G-1). F7: only `ackAt` is written for an important announcement (G-1). D8: "query runs once per session" dropped under decision 8 (b); mid-session behaviour is NG-3. D9: the item now leaves the open pop-up within seconds (decision 8 b; P3 → P2). G4: refusal cause now defined (G-6, removed member). J7: order of record stated (G-7). K4: includes the decision 7 footer (NG-5). F5: tag only, *Provisional — SA-001 follow-up* added (it asserts `householdReads`).

**Changed in the post-review alignment, 2026-12-07** (each scenario once; owner standards of 2026-11-30):
- Narrowed to their own part, with a cross-reference for the rest: D5 (form only; rules refusal is TC-16-G9; P1 → P2; Writes Yes → No; retitled), E10 (board view and text-not-colour; which items is TC-16-A13; retitled), H4 (pop-up only; read refusal is TC-16-J4), A10 (several-item footer only; one-item is TC-16-N5), L1 (end-to-end lock, above).
- L8: NG-1 tag removed; asserts the intended behaviour (staff-only "Got it" doesn't lock the text); ≡ TC-16-G20.
- D7, D10: marked ≡ TC-16-F16 (run once, report both); REQ-017 states the same scenario.
- Clock tag *Clock: seeded · Asia/Manila + UTC* added: A3, C5, C7, C8, C9, D1, D2, D3, F6, F8, L6 (D1–D3 replace "Staging note: browser clock"). "Today" in Fixtures now means the seeded clock's Manila date.

**New (33 added; 28 still live after 5 were retired as duplicates), Layer filled at the QE triage:**
- A9 (focus on the opened page's heading), A10 (footer in the pop-up)
- C7 (exactly 10), C8 (11 important), C9 (90-day edge)
- D10 (not the banner after Got it), ~~D11~~ (retired), D12 (last item deleted while open), D13 ("My household" after a delete), D14 (edit at 0 shown live)
- E16 (inactive unlinked not in total), E17 (reactivation returns to total), E18 ("Try again")
- F11 (only the aggregate in the member-readable document), F12 (guard refused), F13 (staff with no household allowed), F14 (removed member refused)
- J9 (first sign-in order), J10 (never while the notice is pending), J11 ("I don't agree"), J12 (name page first), J13 (deep link through the notice), J14 (no re-check between pages)
- K11 ("Try again" button), K12 ("Important" label not colour alone)
- ~~L3, L4, L5~~ (retired), L6 (no re-pop on extension), ~~L7~~ (retired), L8 (staff-only ack: text not locked), L9 (ack-to-count window, NG-1)
- X3 (blocking-screen order charter)

**Fixtures added:** HH-X2, ANN-E, ANN-F01–F11, ANN-I01–I11, U-FIRST ("ZZ Bea Bautista", named so it can't be mixed up with U-ANA), U-LEA; HH-X1 restated as seeded only (REQ-004 decision 9 c). **Order dependency:** E4 unlinks HH-A and J9 redeems into HH-A; run in a fixed order on fresh seeds, or give J9 its own household.

**Provisional tags re-checked** against SA-001 r3 Final: none of the follow-ups has landed, so every v1 tag stays; F5 gains the tag, and F10, F12–F14 carry it for the `reads` membership check.

## Peer review (v1.1)

**Verdict: Pass with must-fix** (independent QA, 2026-11-29). All items applied in this file:

| Item | Finding | Applied |
|---|---|---|
| MF-1 | L9 and enumeration 2 asserted a refusal in the ack-to-count window, but REQ-016 r6's rule is `seenHouseholdCount > 0` ("at least one household") | **Applied:** L9 tagged NG-1 and retitled; its expected result keeps only what holds under either reading (stored text and staff screen agree; nothing reported as saved when it wasn't); enumeration 2 cell now "NG-1"; NG-1 widened to the window and cites REQ-016's rule; L9 added to the open-items and coverage tables |
| SF-1 | NG-5: REQ-016's decision 7 scenario already puts the footer on every announcement | **Applied:** A10 asserts once per announcement, citing that line; NG-5 narrowed to the 375 px / 600-character question and confirming 11 footers for C8 |
| SF-2 | NG-2: name the likely answer | **Applied:** "Post a correction instead" named; NG-2 asks only for the refused-save message and whether the typed text is kept |
| SF-3 | Enumeration 2 missed "banner ended" | **Applied:** row added (title and message stay locked when the count is ≥ 1) |
| Nit 1 | Writes changes not logged | **Applied:** C5 and L1 Yes → No recorded above |
| Nit 2 | L1 title | **Applied:** "once anyone (counted) pressed" |
| Nit 3 | E4 / J9 share HH-A | **Applied:** order-dependency note on HH-A, J9 and in Fixtures |
| Nit 4 | Two "Ana" fixtures | **Applied:** U-FIRST renamed "ZZ Bea Bautista" |

### Post-review alignment (2026-12-07)

After the pause (2026-11-29 to 2026-12-07), on the owner's go:

| Item | Change | Applied |
|---|---|---|
| NG-1 consistent with TC-16 (TC-16 peer review MF-3) | The staff-with-no-household half is answered: REQ-016 decision 6 "at least one household", the rule `seenHouseholdCount > 0`, REQ-017 "A staff member with no household is not counted" | **Applied:** L8 asserts it as intended behaviour (≡ TC-16-G20), NG-1 tag removed; NG-1 narrowed to the window before the trigger counts (L9 only), worded to match TC-16 NG-8; enumeration 2, open-items, coverage table and change log updated |
| Owner standard: dates | Seeded clock, never today's real date; runner time zones Asia/Manila and UTC | **Applied:** legend rule "Two time zones"; "Today" defined from the seeded clock; *Clock* tag on A3, C5, C7, C8, C9, D1, D2, D3, F6, F8, L6 |
| Owner standard: each scenario once | Duplicates of TC-16 (or within TC-17) are cross-referenced, not repeated | **Applied:** legend rule "Each scenario once"; retired D11, K9, L3, L4, L5, L7 (owners in TC-16); narrowed D5, E10, H4, A10, L1; D7, D10, L8 marked "run once, report both". NG-2 withdrawn (same as TC-16 NG-7). No duplicate found inside TC-17 that needed retiring: the near pairs (A7/A9, D9/D12, C2/C8, J1/J10, E5/F13) each prove a different behaviour |
| Counts | — | 109 live cases (116 ids), 49 P1; see Coverage summary |

## Coverage summary

| Block | Scope | Cases (live) | P1 | New in v1.1 | Changed | Retired | NG-tagged |
|---|---|---|---|---|---|---|---|
| A | The pop-up | 10 | 4 | 2 | 1 | 0 | 1 |
| B | Once per person | 5 | 4 | 0 | 0 | 0 | 0 |
| C | Several at once, selection rule | 9 | 4 | 3 | 1 | 0 | 0 |
| D | When it stops, banner relation, live results | 13 | 7 | 4 | 4 | 1 | 2 |
| E | Seen-by count | 18 | 7 | 3 | 3 | 0 | 0 |
| F | Privacy and rules | 14 | 10 | 4 | 4 | 0 | 0 |
| G | Network | 4 | 2 | 0 | 1 | 0 | 0 |
| H | Staff not interrupted | 4 | 4 | 0 | 1 | 0 | 0 |
| J | Flow and navigation | 14 | 5 | 6 | 4 | 0 | 0 |
| K | Usability | 11 | 1 | 2 | 1 | 1 | 1 |
| L | Editing after Got it (decision 6 a) | 4 | 1 | 3 | 1 | 5 | 1 |
| X | Exploratory | 3 | 0 | 1 | 0 | 0 | 0 |
| **Total** | | **109** | **49** | **28** | **21** | **7** | **5** |

v1 had 83 cases (40 P1). v1.1: 83 − 2 retired v1 cases (L2, K9) + 28 live new = **109 live cases** (116 ids; 7 retired), **49 P1** (40 from v1, less D5 lowered to P2, plus 5 raised to P1: C5, D7, E7, F10, J2; plus 5 new: C7, D10, F12, J9, J10). Before the 2026-12-07 alignment the draft had 115 cases and 51 P1; the difference is the six duplicates of TC-16 retired and D5 lowered. Every REQ-017 r7 scenario maps to at least one case here or, where named, in TC-16. Every mandatory type is covered: negative (A4–A6, D-block, F-block, J10, J11), boundary (C5, C7–C9, D2, D3, E7–E9, E16, L8, L9, K4), usability (K-block, A7, A9), navigation (J-block, H2, D13).

## Requirement gaps for the BA

### G-1 to G-9 (raised in v1): all answered by REQ-017 r5 to r7

| # | Gap (v1) | Answer | Cases updated |
|---|---|---|---|
| G-1 | Important vs the banner | Never the banner; only `ackAt` written; listed as "Important" | D7, A8, F7; new D10, K12 (D11 retired: TC-16-F15) |
| G-2 | Dropped past 10 live | REQ-016 r5 selection rule: none dropped | C5; new C7–C9 |
| G-3 | Linked but deactivated; "in total" | Both figures active only | E7; new E16, E17 |
| G-4 | Count failure copy | "Seen by {n} households. Couldn't load the linked total. Try again." | E13; new E18, K11 |
| G-5 | Count readable in data | Accepted (aggregate) | F1; new F11 |
| G-6 | Read records from no-household accounts and guards | Refused; members and staff roles only | F10, G4; new F12–F14 |
| G-7 | Order of blocking screens | Notice → invite confirm → pop-up → page (r6: notice always first) | J1, J7; new J9–J13 |
| G-8 | Which pages show it; landing | First homeowner page of the session and the "My household" switch; stays there | J2, J5; new A9, J14 |
| G-9 | Re-pop after an edit under 6 (b) | Can't arise: decision 6 (a) approved | L2 retired; L1; new L6, L8, L9 (L3–L5, L7 retired: owned by TC-16-G16 to G19) |

### New gaps found in REQ-017 r7 (v1.1)

Cases citing these assert only what holds under every reading.

| # | Gap | Where it bites |
|---|---|---|
| NG-1 | **The window before the trigger counts** (narrowed 2026-12-07, matching TC-16 NG-8). The count is written by a trigger a moment after a member's `ackAt` is saved, so a title or message edit saved in that window passes `seenHouseholdCount > 0` although a household has already acknowledged the old text. Allowed or refused? (The staff-with-no-household half is answered: REQ-016 decision 6's "at least one household", the rule `seenHouseholdCount > 0`, and REQ-017's "A staff member with no household is not counted"; L8 ≡ TC-16-G20 asserts it. Same window as TC-16 NG-8, TC-16-G19) | L9; enumeration 2 |
| ~~NG-2~~ | **Withdrawn 2026-12-07:** the refused-save message when someone presses "Got it" while the edit form is open is TC-16's NG-7 (TC-16-G19). L7 is retired as a duplicate | — |
| NG-3 | **An important announcement posted while a homeowner has the portal open.** Results are now live (decision 8 b), but REQ-017 checks "on the first homeowner page of the session". Does it pop up mid-session (possibly over a half-filled Pay with QR form) or wait for the next open? REQ-016's toast "Homeowners see it the next time they open the portal" must stay true either way | D8; enumeration 1 |
| NG-4 | **The open pop-up loses its last item to a deletion** (decision 8 b). It closes, but where does focus go and what does a screen reader hear (WCAG 2.4.3)? | D12 |
| NG-5 | **The decision 7 footer and the 375 px fit.** REQ-016's decision 7 scenario says every announcement, "as the banner, the pop-up or in the list … ends with" the footer, so this plan reads it as **once per announcement** (A10). Please confirm that reading holds for C8's case (11 footers in one pop-up), and say whether REQ-017's "'Got it' visible without scrolling for a message under 600 characters" at 375 px counts the footer | A10 (C8 reading), K4 |

---

## QE triage

*QE-owned. Triaged 2026-12-07 against TC-17 v1.1 (owner-approved 2026-12-07, "Approve all six"), REQ-017 r7, REQ-016 r6 and SA-001 r3 Final. QA owns everything above this line. QE changed only:*

- *the **Layer** field of the 109 live cases (the 7 retired cases are untouched);*
- *two change-log sentences that quoted the old placeholder text, reworded without changing their meaning.*

*No Tags line was changed. Findings below suggest two tag or wording changes for QA to decide.*

### Shape

| Layer | Cases | P1 | Share of the 105 automated | Blocked | NG-n part held | Provisional | Notes |
|---|---|---|---|---|---|---|---|
| Unit | 26 | 12 | 25% | 0 | 1 (A10) | 0 | `shared/domain/`, `web/src/app/`, `web/src/features/announcements/` (Dev). D7 and D10 run in TC-16-F16's test |
| API | 35 | 22 | 33% | 0 | 1 (L9) | 11 | Emulator only. 6 in one `exclusive` file (app-wide household totals). L8 runs in TC-16-G20's test |
| UI | 43 | 14 | 41% | 0 | 3 (D8, D12, K4) | 0 | 6 in the `mobile` project (A6 phone half, C4, J4, K4, K5, K6). J7 runs in TC-04-P15's test |
| Journey | 1 | 1 | 1% | 0 | 0 | 0 | L1: real "Got it" → trigger → staff edit lock |
| Manual | 4 | 0 | — | 0 | 0 | 0 | K3 real screen readers; X1–X3 charters |
| **Total** | **109** | **49** | | **0** | **5** | **11** | 105 automated; 101 new tests, because 4 cases run in a sibling's test (D7, D10, L8, J7) |

**The shape is UI-heavy (41% of the automated cases, against a target of about 10%).** That follows from what the feature is. Most of REQ-017 is a modal that must appear first on whatever page opens and resist Escape, the backdrop, Back and refresh. It must hold focus, fit 375 px, give way to the privacy notice and invite confirmation, and update live. None of that exists without a browser. Everything that is a rule went down: selection, order, dates, copy, the blocking-screen order, the controller's fire-and-forget, the "Seen by" line, the rules and the trigger. Finding 9 names the UI cases that could still move down if Dev exposes the right seams.

### Status rules applied

- **Nothing is Automated.** The real app doesn't exist. Every row is **Planned**.
- **Blocked: none.** No open owner or BA decision blocks a whole case:
  - decision 6 is approved as (a);
  - the 90-day value is written into REQ-016 r5, and a different value would move only C9's and L6's dates;
  - the open Sol Arch items (query shape, listener read cost) leave the outcome-only cases runnable.
- **NG-n part held (5):** each case is automated now, without the part its NG names:
  - A10 (NG-5): one footer per item with 2 items is asserted; the footer count for 11 items (C8) is not;
  - D8 (NG-3): "no later than the next open" is asserted; mid-session behaviour is not;
  - D12 (NG-4): closes, no `ackAt`, page usable; focus and announcement are not asserted;
  - K4 (NG-5): runs with the footer included, the stricter reading; it is re-pointed if NG-5 says the 600 excludes the footer;
  - L9 (NG-1): the stored text and the reported outcome agree; allowed vs refused is not asserted.
- ***Provisional* (11), all API:** E1, E2, E5, E6, E15, F4, F5, F10, F12, F13, F14. QA's *Provisional — SA-001 follow-up* tags are kept as they stand. SA-001 r3 Final on `main` still names none of these: `householdReads`, the counting trigger, `memberOf`, the two `count()` queries, or the `reads` membership check.
- ***Assumption — offline SDK*** (G1–G3) is not a block. G1 is Unit and doesn't depend on the SDK. G2 and G3 are UI against the real SDK. If Dev's confirmation differs, QA changes their expected results.
- **Two time zones:** every case tagged *Clock: seeded · Asia/Manila + UTC* runs in both runner time zones with a seeded Manila date:
  - Unit: A3, D1, D2, D3;
  - API: C5, C7, C8, C9, F6, F8, L6.
- **Shared tests:** a case proven by a sibling's test is **Planned** with the owning id named, and no second test is written: D7 and D10 in TC-16-F16, L8 in TC-16-G20, J7 in TC-04-P15. Two tests here also report a sibling id: J10 reports TC-05-P10 and J8 reports TC-15-J5's first-tap half (see *Overlaps*).

### Where the cases went, and why

- **Unit (26).** These are rules, not plumbing:
  - **who sees what, and in what order** (C1, C3, D6): `selectForPerson`, with `nowManila` passed in;
  - **the banner end date at Manila midnight**, 23:59:59 vs 00:00:01 and Manila vs UTC (D1–D3);
  - **important is never the banner**, before and after "Got it" (D7, D10), in TC-16-F16's test;
  - **pop-up copy and view:** the greeting (A2), the Manila posted date with title and message (A3), one footer per item (A10), the plural title (C1), and one copy table (K10);
  - **the controller:**
    - nothing is written on show or on leaving (B4);
    - one failed write of two still closes the pop-up and reports the error (C6);
    - "Got it" closes without waiting for the write (G1);
    - a refused write closes, calls `reportError`, and doesn't reopen in the same session (G4);
  - **the eligibility and blocking-screen order** (H1 staff view, H3 staff with no household, J6 no household, J12 name → notice → pop-up): one `nextBlockingScreen` function;
  - **the "Seen by" line** at zero (E8), above the linked figure (E9), its wording (E11), the failure copy with no false zero (E13), and "Try again" (E18), all through an injected count port;
  - **the edit form's fields** (D5): `editableFields` never offers `important`.
- **API (35).** What the queries, rules and trigger decide:
  - **the selection query against seeded data**, because the past-10 risk lives in the query itself, not in a function after it:
    - 11 live with the newest important (C5);
    - exactly 10, with the important one at the far end (C7);
    - 11 important (C8);
    - the 90-day window edge (C9);
    - a deleted announcement excluded (D4);
    - per-person reads: the other member still sees it (B2), and a newly linked member sees it (B5);
    - the extended date doesn't re-pop (L6);
  - **"Got it" writes**, through the app's `acknowledge` function:
    - persistence across devices (B1);
    - both items acknowledged and counted (C2);
    - pressing twice gives one `ackAt` and one count (E3);
    - only `ackAt` is written, independent of `dismissedAt` (F7);
  - **the counting trigger:**
    - two members at once (E2);
    - staff with no household not counted (E5);
    - a replayed event (E6);
    - a staff-only ack doesn't lock (L8), in TC-16-G20's test;
    - the window between ack and count (L9);
  - **the household totals** (`exclusive`):
    - 120 of 340 (623) (E1);
    - an unlink (E4);
    - linked but inactive (E7);
    - two `count()` reads and no stored counter (E15);
    - inactive and unlinked (E16);
    - reactivation (E17);
  - **rules** (F2–F14): every refusal stated explicitly, plus the accepted staff write (F13) and the aggregate-only document (F11).
- **UI (43).** What only a browser shows:
  - **the dialog:** shows first (A1); only "Got it" closes it (A4); Escape (A5); the backdrop on desktop and phone (A6); focus after closing (A7, A9);
  - **pages:** the list label (A8); reopening on the same device (B3); the first tap after closing (J8); moving between pages (J14);
  - **live updates** in an open pop-up or across a view switch (D8, D9, D12, D13, D14);
  - **staff screens:** the board pill (E10); the count re-read on reopen (E12); the treasurer and board line (E14); "Try again" (K11);
  - **homeowner screens show no count** (F1);
  - **offline** (G2, G3);
  - **views and apps:** the "My household" switch (H2); the guard app, which is a separate shell, so the gate function can't prove it (H4);
  - **the entry paths:** re-acknowledgement (J1); a deep link (J2); refresh (J3); phone Back (J4); any page by address (J5); after redeem (J7, in TC-04-P15's test); first sign-in with an invite (J9); never while the notice is pending (J10); "I don't agree" (J11); a deep link through the notice (J13);
  - **accessibility:** dialog semantics and inert background (K1); focus trap (K2); contrast in both brands (K7); no layout shift (K8); the label's accessible name (K12);
  - **375 px:** C4, K4, K5, K6.
- **Journey (1): L1.** The case is written as the end-to-end path: a real "Got it", with no seeded count, locks the form. It is the one Journey for "acknowledge → staff see the effect". E12 stays UI with `ackAt` seeded through an API helper, so it doesn't make a second journey.
- **Manual (4).** **K3** needs NVDA and VoiceOver to read the dialog out in order. Playwright's accessibility tree (K1, K12) proves the roles and names, not what a screen reader actually speaks or in what order. That is a listening judgement, so it stays Manual, run once per release on staging. X1–X3 are charters.

### Unit scenarios for Dev

Dev writes these with the feature; QE reviews them against this list. Paths are anticipated from SA-001 r3 §9 (`shared/domain/`, `web/src/app/`, `web/src/features/announcements/`). SA-001 doesn't name any of these modules yet (finding 3).

| Module (anticipated) | Cases | Seam it needs |
|---|---|---|
| `shared/domain/announcementSelection.js` (**shared with TC-16**, which owns the rule) | D1, D2, D3, D6, D7, D10 (D7 and D10 in TC-16-F16's test) | `selectForPerson({ candidates, readsById, nowManila })` → `{ popupItems, banner }`: unread important within their banner date, newest first; the banner never important. Uses `isBannerLive(bannerUntil, nowManila)` from `dates.js`. **No `Date.now()` inside** |
| `web/src/features/announcements/important-popup.js` | A2, A3, A10, C1, C3 | `buildPopup({ items, firstName, timeZone })` → title ("Important announcement" / "{n} important announcements"), greeting (through TC-15's first-name helper), and per item the Manila date, title, message and footer. C1 and C3 feed `selectForPerson` output into it |
| `web/src/features/announcements/important-popup-controller.js` | B4, C6, G1, G4 | `createPopupController({ ackPort, reportError, onClose })`: closes on "Got it" before any write settles; writes one `ackAt` per item, independently; nothing on show, Escape or unload; a rejection calls `reportError` and never reopens in the session |
| `web/src/app/blocking-screens.js` (shared with REQ-005's gate and REQ-004's confirm) | H1, H3, J6, J12 | `nextBlockingScreen({ hasPersonRecord, privacyPending, inviteConfirmPending, popupItems, activeView, memberOf })` → `name` / `privacy` / `invite-confirm` / `important-popup` / `null`, in the order of record (enumeration 3) |
| `web/src/features/announcements/seen-by.js` | E8, E9, E11, E13, E18 | `seenByLine({ seen, linked, total, totalsFailed })` and `loadSeenBy({ countPort })` with retry: zero is "0", no clamping, never "of 0" on failure |
| `web/src/features/announcements/announcement-form.js` (TC-16's form module) | D5 | `editableFields(announcement)` never includes `important` |
| `web/src/features/announcements/announcement-copy.js` | K10 (and the strings E11 uses) | One table for "Important announcement", "Got it", "Pop-up on sign-in", "Seen by", "Important"; templates import it |

**Each test must be able to fail, and the modules get a mutation check:** at least **85%** of deliberate breaks caught per module (owner standard, 2026-11-30). The breaks QE will expect to see killed:

- `<=` → `<` on the banner end date;
- the Manila date replaced by the UTC date;
- the newest-first sort reversed;
- the `important` split flipped, or the ack filter dropped;
- the plural rule off by one (`n === 1`);
- a zero count rendered as blank;
- seen clamped to the linked figure;
- an `await` added before closing on "Got it";
- a retry loop on a refused write;
- the privacy and pop-up precedence swapped;
- the footer appended once instead of per item.

Date-dependent Unit tests run with `TZ=Asia/Manila` and `TZ=UTC`. New-code coverage must be ≥ 80% (SonarQube gate).

### Locator contract (asked of Dev)

| Screen | Element | Hook |
|---|---|---|
| Pop-up (17A, 17B) | Dialog, heading, greeting | `data-testid="important-popup"` (on the `role="dialog"` element), `important-popup-title`, `important-popup-greeting` |
| | Item and its parts | `data-testid="important-popup-item"` with `data-announcement-id`; `important-popup-item-date`, `-title`, `-message` |
| | Footer | `data-testid="payment-account-footer"` (the same hook as TC-16's banner, list and card) |
| | Got it | `data-action="ack-important"` |
| Every homeowner page | Main heading (focus target, A7, A9) | `data-testid="page-heading"` on the page's `h1` |
| Announcements list | Item, "Important" label | `data-testid="announcement-item"` with `data-announcement-id`; `data-testid="announcement-important-label"` |
| Banner | Banner | `data-testid="announcement-banner"` (TC-16) |
| Staff list and detail (17C, 17E) | Pill, seen-by line, failure line, Try again | `data-testid="pill-popup-on-sign-in"`, `seen-by`, `seen-by-error`; `data-action="retry-seen-by"` |
| Edit form | Locked notice | `data-testid="edit-locked"` (TC-16-G8, used by L1) |
| View switch | "My household" / staff view | `data-action="switch-view"` (TC-02) |
| Privacy notice, invite confirm, name page | Screens | the hooks TC-05, TC-04 and TC-01 already ask for |

**Test-only hooks (emulator builds only, compiled out of production):**

- an injected client "now" for the selection;
- a pause and release for the counting trigger (L9);
- replay of a `reads` write event (E6);
- fault injection on the `households` count queries (E13 at UI wiring, K11) and on one `reads` write.

### Spec files

Planned, none written yet. API specs go in `tests/specs/api/`, UI specs in `tests/specs/ui/`. Each carries the environment guard and its `// Concurrency:` line.

| File | Layer | Cases | Concurrency |
|---|---|---|---|
| `api/announcement-selection.spec.js` | API | B2, B5, C5, C7, C8, C9, D4, L6 | parallel-safe (its own announcements and accounts) |
| `api/announcement-ack.spec.js` | API | B1, C2, E3, F7 | parallel-safe |
| `api/announcement-seen-count.spec.js` | API | E2, E5, E6, L9 | parallel-safe (deltas on its own announcements) |
| `api/announcement-seen-totals.exclusive.spec.js` | API | E1, E4, E7, E15, E16, E17 | `exclusive`: asserts the app-wide household totals (340 / 623) |
| `api/rules-announcement-reads.spec.js` | API | F2, F3, F4, F5, F6, F8, F9, F10, F11, F12, F13, F14 | parallel-safe |
| *TC-16's edit-lock spec* | API | L8 (in TC-16-G20's test) | as TC-16 sets it |
| `ui/important-popup.spec.js` | UI | A1, A4, A5, A6 (desktop and `mobile`), A7, A8, A9, B3, F1, J3, J8 (also reports TC-15-J5's first-tap half), J14 | parallel-safe |
| `ui/important-popup-live.spec.js` | UI | D8, D9, D12, D13, D14 | parallel-safe (Admin SDK writes stand in for the second session) |
| `ui/important-popup-network.spec.js` | UI | G2, G3 | parallel-safe |
| `ui/important-popup-flow.spec.js` | UI | J1, J2, J5, J9, J10 (also reports TC-05-P10), J11, J13 | parallel-safe if J9 gets its own household (finding 10) |
| `ui/important-popup-roles.spec.js` | UI | H2, H4 | parallel-safe |
| `ui/important-popup-a11y.spec.js` | UI | K1, K2, K7, K8, K12 | parallel-safe |
| `ui/important-popup-phone.spec.js` | UI (`mobile`) | C4, J4, K4, K5, K6 | parallel-safe |
| `ui/announcement-seen-by.spec.js` | UI | E10, E12, E14, K11 | parallel-safe (asserts the line's pattern, not the totals) |
| `ui/join-deep-link.spec.js` (TC-04's) | UI | J7, in TC-04-P15's test | as TC-04 sets it |
| `ui/important-ack-lock.journey.spec.js` | Journey | L1 | parallel-safe |

**Smoke.** The plan's smoke item 1 presses "Got it". That writes `ackAt`, and because the pop-up shows once per person, the fixture would be used up after one run (finding 2). QE's smoke is read-only:

1. **`SMK-owner-important-popup`**: a fixture homeowner who is never acknowledged sees "Important announcement" with "Got it" visible and enabled. "Got it" is **deliberately not pressed**; A4 proves the close.
2. **`SMK-admin-seen-by`**: staff open the fixture announcement and see the pill "Pop-up on sign-in" and a line matching "Seen by {n} of {n} linked households ({n} in total)".
3. **`SMK-board-seen-by`**: the same, read-only, for the board.

**Mock-up row NAV-05** (`navigation.spec.js`, Automated against mock-up storage) is a mock-up test. Its "acknowledged once, gone for good" maps to A1, A4, B1 and B3 in the real app. Its `seenBy` array is not the design: F11 asserts that no such list exists. Under the owner's rule, NAV-05 is **retired only when** `SMK-owner-important-popup`, A1, A4 and B3 run in CI against the real app. Until then it keeps guarding the mock-up. NAV-06 (Escape closes a modal) stays. This dialog is its named exception, proven by A5.

**Changed (when the real app exists):**

- `smoke.spec.js`: the three SMK rows above.
- `navigation.spec.js`: NAV-05 replaced as above; NAV-07 and NAV-08 cover the pop-up at 375 px (DEF-001).
- Support:
  - the fixtures in TC-17's table, including the 623-household bulk seed, HH-X1 (seeded only) and ANN-F01–F11 and ANN-I01–I11;
  - the seeded-clock helper;
  - the trigger pause and replay hooks;
  - count-query fault injection;
  - `.env.example` with names only (the U-, S- and HH- logins and ids).

### Automation order (highest consequence first)

1. **Harness:** the environment guard, the emulator seed (fixtures and the bulk households), Admin SDK helpers, the seeded clock, the trigger pause and replay hooks, and the network tripwire.
2. **Privacy and rules:** F2–F6, F8–F14, F11, then F1 at UI.
3. **Count integrity:** E2, E3, E5, E6, C2, B1, F7, L8 (TC-16-G20), L9.
4. **Unit domain (Dev, with the feature):** selection, the pop-up view, the controller, blocking screens, seen-by, copy.
5. **Selection queries:** C5, C7, C8, C9, D4, B2, B5, L6.
6. **Totals (`exclusive`):** E1, E4, E7, E15, E16, E17.
7. **P1 browser cases, then smoke and the Journey:** A1, A4, A5, A6, B3, H2, H4, J1, J2, J9, J10, K2, G2; then L1.
8. **Live updates:** D9, D12, D13, D14, D8.
9. **The other flows and navigation:** J3, J4, J5, J7, J8, J11, J13, J14, A7, A8, A9, G3.
10. **Accessibility and 375 px:** K1, K4–K8, K12, C4.
11. **Staff screens:** E10, E12, E14, K11.
12. **Manual:** K3 on staging; X1–X3.

### Implementation status

2026-12-07: **nothing automated.** Development is on hold, and the real app doesn't exist (`main` holds only the mock-ups). Every row is **Planned**. 5 have an NG part held and 11 are *provisional*.

### Overlaps with other plans

- **TC-16 (owns the shared rules):**
  - **D7 and D10 ≡ TC-16-F16:** one test, TC-16-F16's, reports all three ids. QE proposes Unit (`announcementSelection.test.js`). If TC-16's triage places F16 at another layer, D7 and D10 follow it.
  - **L8 ≡ TC-16-G20:** one API test (TC-16's) reports both. The lock rule `seenHouseholdCount > 0` is TC-16's.
  - **L9 and TC-16-G19:** different cases. G19 proves the refusal after the count reaches 1; L9 proves agreement inside the window. They share one open question: TC-17 NG-1 = TC-16 NG-8.
  - **C5 and TC-16-F9 / F15:** C5's test asserts only the pop-up side. Its banner sentence is TC-16's (finding 8).
  - **Not overlaps:**
    - A10 (several items) vs TC-16-N5 (one item);
    - D9 and D12 (pop-up) vs TC-16-H10 (banner);
    - E10 (board) vs TC-16-A13 (admin);
    - L1 (end-to-end) vs TC-16-G8 and G16 (seeded);
    - D5 (form) vs TC-16-G9 (rules);
    - H4 (pop-up) vs TC-16-J4 (read refusal);
    - TC-16-P2 and P4 (listener cost): no TC-17 case.
- **TC-15 (dashboard card):**
  - TC-15-J5's order half belongs to TC-17 (J1, J9). Its "first tap works after 'Got it'" ≡ J8, so J8's test reports TC-15-J5 for that half.
  - TC-15-E9 (important on the card after "Got it") is the card's, not an overlap.
  - A2 uses TC-15's first-name helper. The helper's rules are TC-15's; A2 proves only the greeting.
- **TC-05 (privacy notice, not yet triaged):**
  - TC-05-P10 ("notice first, no pop-up over it") is the first step of J10, so J10's test reports TC-05-P10.
  - TC-05-P13 (first acknowledgement, then the pop-up on the landing page) and J1 (re-acknowledgement) are different gate states, so both are kept.
  - `nextBlockingScreen` should be one module both plans' Unit tests use.
- **TC-04:**
  - J7 ≈ TC-04-P15 ("doesn't block the join flow"): one UI test, TC-04-P15's, reports both. J7's extra assertions (confirm → pop-up → dashboard, no double pop-up) are added to it.
  - J9 crosses TC-04's redeem, but its assertions (the order and all three records) are TC-17's own.
- **Mock-up NAV-05:** replaced as described under *Smoke*. It is not a second test of any real-app case.

### Findings

These are QE's reading of v1.1, for QA (and Sol Arch and Dev where named) to accept or reject. QE changed no case beyond its Layer.

1. **Stale cross-reference.** The header and J7 cite **TC-04-P16** for "pop-up after redeem". In TC-04 v1.1, P16 is "`/join` with no code opens empty code entry". The matching case is **TC-04-P15** ("An important announcement doesn't block the join flow"). QA to correct the id.
2. **Smoke item 1 writes.** It presses "Got it". Smoke must be read-only, and a once-per-person acknowledgement would use up the fixture after one run. QE's smoke asserts the pop-up and an enabled "Got it" without pressing it (`SMK-owner-important-popup`).
3. **Selection must be a plain function (Sol Arch, Dev).** The query should fetch candidates only. Then `selectForPerson({ candidates, readsById, nowManila })` decides important vs banner, the end date, the ack filter and the order. If that logic stays inside the query or screen code, the cases that move up to API are a design finding, not a reason to accept the move: C1, C3, D1–D3, D6, D7, D10, and TC-16's F-block. The past-10 and 90-day boundaries (C5, C7–C9) stay at API either way, because their risk is the query itself.
4. **The blocking-screen order needs one module (Sol Arch).** `web/src/app/blocking-screens.js` would be shared by REQ-001's name page, REQ-005's gate, REQ-004's confirm and this pop-up. SA-001 names none of them. Without it, H1, H3, J6 and J12 become UI tests.
5. **The pop-up controller needs injected ports (Dev):** `ackPort`, `reportError` and the listener events. Without them, B4, C6, G1 and G4 become slow UI tests with network throttling.
6. **Emulator-only hooks (Sol Arch):**
   - a pause or delay for the counting trigger (L9) and an event replay (E6);
   - count-query fault injection (E13 wiring, K11);
   - an injected client "now".

   None is in SA-001. Each must be absent from production builds.
7. **C4 and K5 nearly overlap.** K5's "(and C4's several items)" repeats C4. QE runs the several-item case only in C4 and the 2,000-character message only in K5. QA may trim K5's parenthesis.
8. **C5's banner sentence** ("The banner shows the newest non-important one") is TC-16-F9 and F15's banner side. C5's test asserts the pop-up side only. QA may trim it to a cross-reference.
9. **UI share 41%, for Sol Arch.** UI cases that can move down once seams exist:
   - J14 (no re-check between pages), to Unit, if "already acknowledged this session" lives in the controller;
   - D14 (an edited message reaches the open pop-up), to Unit through a `reconcilePopup(openItems, snapshot)` function, with D9 kept as the single live-listener UI proof;
   - A8 (the list label), to Unit, if the list item view is a plain function.

   Moving those three would bring UI to 38%. The rest is browser behaviour.
10. **App-wide totals and a shared household:**
    - E1, E4, E7, E15–E17 assert the 340 / 623 totals, so they are one `exclusive` API file.
    - E4 and J9 both touch HH-A (QA's order note). QE recommends a separate household for J9 (for example "ZZ Test Household J", with its own unused invite code) so `important-popup-flow.spec.js` stays parallel-safe. That is a fixture addition for QA's table.
11. **K3 is Manual by choice.** An automated accessibility-tree check (K1, K12) proves the roles and names, not what NVDA or VoiceOver speak or in what order. That needs a person listening, once per release on staging.
12. **B5 depends on `memberOf`,** through the announcement read rule (TC-16-J10). The case asserts only the visible outcome, so under QA's tag rule it isn't *provisional*. Its API test does rest on that SA-001 follow-up. QA may add the tag.
13. **F6 and F8 carry *Clock: seeded*,** but the rules compare against `request.time`, which no test can move. QE writes fixed literal timestamps (never relative to today) and runs both time zones only to show nothing converts the stored value. No change to the cases is needed.

### For Sol Arch (and Dev)

- **11 cases wait on an SA-001 follow-up:** `householdReads`, the counting trigger, `memberOf`, the two `count()` queries and the `reads` membership check. The most P1s are in E2, E5, E6, F4, F5, F10 and F12.
- **Name four modules:**
  - `shared/domain/announcementSelection.js` (with TC-16);
  - `web/src/app/blocking-screens.js` (with TC-05, TC-04 and TC-01);
  - the pop-up controller;
  - `seen-by.js`.

  Each keeps a group of cases at Unit (findings 3–5).
- **The emulator-only hooks in finding 6,** and the rule that they never ship.
- **Still open from REQ-016:** the selection query shape and the live listener's read cost (TC-16-P2, P4). TC-17 asserts outcomes only.

# REQ-002: Roles and permissions enforced on the server

| | |
|---|---|
| Raised by | Owner: "draft req-001 to 004 and have SA review it. I'll approve it tomorrow" (2026-11-28) |
| Epic | [EPIC-001 Access and households](../epics/EPIC-001-access-and-households.md) |
| Backlog story | [02 Roles and permissions enforced on the server](../backlog/BACKLOG.md#02-roles-and-permissions-enforced-on-the-server) |
| Status | **r5: Approved** by the owner, 2026-12-13 ("Approve all (Recommended)", answering "Approve the 14 R1 REQ revisions (REQ-002 to 016) as drafted with Sol Arch's changes?"). It writes in decisions the owner already made on 2026-12-13 ("Accept all (Recommended)", [R1-BLOCKED-CASES-PROPOSALS](R1-BLOCKED-CASES-PROPOSALS.md) Q7 to Q12, with Sol Arch's changes); the owner approves the wording. Sol Arch review of r5: done 2026-12-13 ([R1-REQ-REVISIONS-SOL-ARCH-REVIEW](R1-REQ-REVISIONS-SOL-ARCH-REVIEW.md)), changes applied in r5. r4 and earlier: **Approved** by the owner, 2026-11-28 ("approve it"), with every recommendation accepted. Sol Arch reviewed: supports Option B with changes (applied in r2) |
| Mockup | Screens 2A–2D of the [access and households mockup](https://claude.ai/artifact/KaNMpY53cLTtrk8HARZgUr). Repo copy: [req-001-004-access-mockup.html](../mockups/req-001-004-access-mockup.html) |
| Architecture | SA-001 §8.1 and ADR-004, Draft on branch `docs/sa-001-architecture`. Sol Arch recommends revising both (see its review) |
| Depends on | REQ-001 |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft · r2, 2026-11-28: Sol Arch's corrections applied; removal promise made an owner decision; R1 admin menu depends on D4 · r3, 2026-11-28: owner approval recorded; recommendations accepted · r4, 2026-11-28: R1 menus gain Activity log (REQ-006) and Collections (REQ-008), answering TC-06 G-1 and TC-08 G-1; board gains Announcements (read-only) for the S3 BA (TC-16 G-8) · **r5, 2026-12-13 (draft): R1-BLOCKED-CASES-PROPOSALS Q7 to Q12, with Sol Arch's changes** (owner decisions 4 to 9): "Admin office" is the one name for the role; every board page shows the view-only note; no change may leave the HOA without a treasurer, counted inside the `setRole` transaction and failing closed; a removed role is refused at once and the person is signed out at the next token refresh (forced by the app), then sees their household; each role change sends an in-app notice to every board member (id `roleset_{auditEntryId}_{uid}`) and keeps the owner alert (SA-001 §8.3); a reload keeps the tab's view, a new sign-in starts in the staff view. Also: the admin office reads role-change records (Q1); payment scenarios run in S3 (Q2); the admin office's only writable settings in R1 are the invitation expiry fields (Q3). No REQ-046 r3.1 follow-up applies. New scenarios tagged `@r5-new`, changed ones `@r5-changed`. Sol Arch review 2026-12-13 applied (must-fix 1, 2, 3, 4, 5; rulings (a), (b), (c); should-fix 5; nit on the two-treasurer refusal) |

## Owner decisions

Approved by the owner on 2026-11-28 ("approve it"): every recommendation in the right-hand column is accepted. Questions for the HOA board or the admin office under Open questions stay open.

| # | Decision | Approved |
|---|---|---|
| 1 | How fast a removed staff role stops working. **"At once"**: Firestore rules also check a staff record only the server writes (`staff/{uid}`), costing about one extra read per staff request. **"Within 1 hour"**: rules check only the role in the sign-in token, which stays valid for up to an hour after removal. SA-001 currently says "within the hour or at once", which Sol Arch says is wrong. | **At once.** The cost is small, and an ex-treasurer keeping access to approvals for an hour is not acceptable for money |
| 2 | Option A (Staff and roles page now) or Option B (developer sets roles on the board's written request; read-only staff list) | **B for R1**, A with the gate add-on |
| 3 | D4: may the admin office approve payments? This decides whether admins see Approvals in R1 | Treasurer only in R1; admins don't see payment approvals |

**r5 (draft): decisions 4 to 9** were made by the owner on 2026-12-13 ("Accept all (Recommended)", [R1-BLOCKED-CASES-PROPOSALS](R1-BLOCKED-CASES-PROPOSALS.md)), each as recommended and with Sol Arch's changes. The wording below awaits the owner's approval.

| # | Decision | Decided |
|---|---|---|
| 4 | **(Q7, TC-02 gap 7)** One name for the `admin` role | **"Admin office" everywhere:** the view switch, Settings → Staff, menus and messages. It matches the glossary and "contact the admin office" |
| 5 | **(Q8, gap 2)** Which board pages show the view-only note | **Every board page**, the Dashboard included |
| 6 | **(Q9, gap 3)** Can a change leave the HOA with no treasurer? | **No.** `setRole` refuses any change away from treasurer (another role or none) that would leave no treasurer, with the same copy as a removal. *Sol Arch:* the treasurers are counted inside the `setRole` transaction, and a failure part-way fails closed (refuses access, never grants it) |
| 7 | **(Q10, gap 4)** A person who loses a staff role but also belongs to a household | **One rule for everyone:** their sessions are revoked, they sign in once more and land in their household. *Sol Arch:* revocation ends the session at the next token refresh (up to 1 hour), so the app forces a refresh when a staff request is refused; staff requests are refused at once either way |
| 8 | **(Q11, gap 9)** Who is told of a role change | **Every board member gets an in-app notice** of each grant, change and removal. *Sol Arch:* the owner alert SA-001 §8.3 already requires is kept as well (it is the only alert before any board member has an account). Notice ids `roleset_{auditEntryId}_{uid}` |
| 9 | **(Q12, gap 13)** Which view a person with a staff role and a household sees after a reload | **A reload keeps the tab's current view; a new sign-in starts in the staff view.** *Sol Arch:* if the person no longer holds a staff role, the household view |

## Problem

In the mock-up anyone can press "Admin" and approve payments, change settings or reset the data. The real portal needs each person to see and do only what their role allows, and the server must refuse the rest: a button hidden on screen is not protection.

## Roles

A **staff role** is held by a few people (SA-001: a custom claim set by a Cloud Function, plus a server-written `staff/{uid}` record that rules also check). Being a **homeowner** is not a role: it means being a member of a household (REQ-004). One person can be both, for example a treasurer who lives in the subdivision.

| Role | Who | Menu (from the mock-up's `NAV`, line 546) | Can't |
|---|---|---|---|
| Homeowner | Member of a household | Dashboard, Dues & Payments, Book Amenities, My Vehicles, Requests & Complaints, Guest Passes, Request a Report, Announcements (each only once released) | See other households or any staff page |
| Admin office (`admin`; shown as "Admin office", decision 4) | Office staff | Dashboard, Approvals (bookings and vehicles once released; payments only if D4 allows), Homeowners, Requests & Complaints, Report Requests, Visitor Log, Announcements, Settings (non-financial). **(r5, Q3)** In R1 the only settings the admin office may change are the two invitation expiry fields (REQ-004 decision 6, REQ-007 `config/settings`); booking pause arrives in R3 | Approve or void payments; record expenses; close months (unless D4 says otherwise) |
| Treasurer (`treasurer`) | Elected treasurer | Everything an admin has, plus payment approvals, Accounting, Collections & Notices, Reports, dues and QR settings | Change receipt numbers or edit a closed month (no one can) |
| Board member (`board`) | Elected directors | Dashboard, Accounting, Collections & Notices, Reports, Announcements: **read-only** | Any change |
| Guard (`guard`) | Security agency staff | Scan Pass, Visitors Inside, Today's Log (R4 only) | See households, balances or past ID photos. Whether a guard sees the homeowner's number on a pass is decided in the gate REQ: the mock-up tells guards to call the homeowner |

Only menus for released features appear. **In R1:** Homeowner: Dashboard, Dues & Payments, Announcements. Treasurer: Dashboard, Approvals (payments), Homeowners, Announcements, Settings. Admin office: the same without Approvals unless D4 lets them approve payments. Board: Dashboard (Reports and Accounting arrive in R2). **(r4, from approved REQ-006 and REQ-008; TC-06 G-1, TC-08 G-1)** Board in R1: Dashboard, Collections (the Monthly billing card, read-only), Announcements (read-only, from S3, REQ-016; S3 BA, TC-16 G-8), Activity log. Treasurer and admin office: "Activity log" after Settings; treasurer: Collections after Approvals. Admin office: no Collections in R1 (REQ-008). **(r5, decision 5)** Every page a board member opens shows "View only. Board members can't change records.", the Dashboard included.

## Options

The rules and roles above are the same in every option. The options differ only in **how a person gets a staff role**.

### Option A: A "Staff and roles" page in Settings

- **How it works:** a treasurer opens Settings → Staff and roles, enters a person's email, picks a role, and saves. Removing a role works the same way. Every change is logged.
- **Cost:** moderate: a screen, the `setRole` Cloud Function and rules tests.
- **Honest downside:** another screen that controls access and so needs careful testing; and someone must hold the right to change roles, which the board has not decided (D4).

### Option B: Roles set by the developer on the board's written request; read-only staff list (recommended for R1)

- **How it works:** the board president sends the developer a written request ("Make Carmela Cruz treasurer from Dec 1"). The developer runs the same `setRole` function from a script, citing the request. Settings → Staff shows the current staff and their roles, read-only, to staff.
- **Cost:** cheap: the function and rules are needed anyway; no management screen.
- **Honest downside:** each change waits for the developer. That is fine for roughly 5–10 staff who change at elections, and not fine once the security agency's guards change every month.

### Recommendation

**Option B for R1, then Option A with the gate add-on (R4)**, when guards make role changes frequent. It ships the same protection sooner, and the board can decide D4 (who may grant roles) before anyone gets a screen to do it.

## Story

As the treasurer, I want each person to see and do only what their role allows, so that homeowners, guards and board members can't change records that aren't theirs.

## Acceptance criteria (Option B, removal "at once")

```gherkin
Feature: Roles and permissions

  Scenario Outline: Each role sees only its own menu
    Given a person whose only access is <access>
    When they sign in
    Then the menu shows "<shown>"
    And the menu does not show "<hidden>"

    Examples:
      | access                 | shown           | hidden     |
      | member of Blk 4 Lot 12 | Dues & Payments | Homeowners |
      | the admin role         | Homeowners      | Accounting |
      | the treasurer role     | Approvals       | Scan Pass  |
      | the board role         | Activity log    | Homeowners |

  Scenario: A refused action is refused by the server, not only hidden
    Given a board member is signed in
    When their device sends a request to approve a pending payment
    Then the request is refused
    And the payment still reads "Pending approval"

  Scenario: A homeowner's device cannot read another household
    Given Juan is a member of Blk 4 Lot 12 only
    When his device asks for the bills of Blk 1 Lot 3
    Then the request is refused

  Scenario: A board member sees figures but no controls that change them
    Given a board member opens Accounting
    Then they see the collections and expenses
    And there is no "Save expense", "Delete" or "Approve" control on the page

  Scenario: A treasurer who is also a homeowner switches views
    Given Carmela Cruz has the treasurer role and is a member of Blk 2 Lot 10
    When she signs in
    Then the top bar shows a switch with "Treasurer" and "My household"
    When she chooses "My household"
    Then she sees only Blk 2 Lot 10's homeowner pages

  Scenario: Opening a staff page without the role
    Given Juan is a homeowner with no staff role
    When he opens the address of the Approvals page
    Then he sees "You don't have access to this page"

  Scenario: Granting a role
    Given the board president asked in writing for Carmela Cruz to be treasurer
    When the developer grants Carmela the treasurer role, citing that request
    Then Settings → Staff lists "Carmela Cruz · Treasurer"
    And the activity log records the developer who ran it, the board request it cites, and when
    And the next time Carmela opens the portal she sees the treasurer menu, without signing out

  @r5-changed
  Scenario: Removing a role
    Given Paolo Aquino has the admin role and is signed in on the Homeowners page
    When the developer removes his admin role
    Then any staff read or approval his device sends from then on is refused
    And while his device is online, within a minute the portal shows the sign-in page with "Your access has changed. Sign in again."
    And Settings → Staff no longer lists him

  @r5-changed
  Scenario Outline: No change may leave the HOA without a treasurer (decision 6)
    Given Carmela Cruz is the only treasurer
    When the developer <change>
    Then the change is refused with "Carmela Cruz is the only treasurer. Make someone else treasurer first."
    And Settings → Staff still lists "Carmela Cruz · Treasurer"
    And no role-change record and no notice is written

    Examples:
      | change                                   |
      | removes her treasurer role               |
      | changes her role to Admin office         |
      | changes her role to Board                |
```

The owner chose "at once" (decision 1), so the `staff/{uid}` check is part of this REQ.

### New in r5: R1 blocked cases (decisions 4 to 9)

```gherkin
Feature: Roles and permissions (r5)

  @r5-new
  Scenario: The admin office role has one name (decision 4)
    Given Paolo Aquino has the admin role and is a member of Blk 3 Lot 2
    When he signs in
    Then the view switch shows "Admin office" and "My household"
    And Settings → Staff lists "Paolo Aquino · Admin office"
    And no screen in the portal shows the role as "Admin"

  @r5-new
  Scenario: Every board page says it is view only (decision 5)
    Given a board member is signed in
    When they open the Dashboard, Collections, Announcements or the Activity log
    Then each page shows "View only. Board members can't change records."

  @r5-new
  Scenario: Two treasurers stepped down at the same moment (decision 6)
    Given Carmela Cruz and Ramon Reyes are the only treasurers
    When the developer runs two changes at the same moment, one making Carmela Board and one removing Ramon's role
    Then exactly one change is saved
    And the other is refused with "{name} is the only treasurer. Make someone else treasurer first.", where {name} is the treasurer whose change was refused
    And Settings → Staff still lists exactly one treasurer

  @r5-new
  Scenario: Removing a staff role from someone who also belongs to a household (decision 7)
    Given Carmela Cruz has the treasurer role, is a member of Blk 2 Lot 10, and is signed in on the Approvals page
    And Ramon Reyes is also a treasurer
    When the developer removes Carmela's treasurer role
    Then any staff read or approval her device sends from then on is refused
    And when her device's next staff request is refused, the app refreshes her sign-in, finds it revoked, and shows the sign-in page with "Your access has changed. Sign in again."
    And if her device sends no staff request, she is signed out within the hour, when her sign-in next refreshes
    When she signs in again
    Then she lands on Blk 2 Lot 10's dashboard with the homeowner menu
    And there is no view switch

  @r5-new
  Scenario: Every board member is told of a role change (decision 8)
    Given Ana Lim and Jose Tan are board members with accounts
    When the developer makes Ramon Reyes treasurer, citing board request "BR-2026-014"
    Then Ana and Jose each get one notice "Ramon Reyes was made Treasurer (board request BR-2026-014). If the board didn't ask for this, contact the developer."
    And pressing it opens the Activity log filtered to Roles
    And the project owner gets the operations alert for the role change (SA-001 §8.3)
    And running the same change again writes no second notice

  @r5-new
  Scenario: A board member removed from the board is not told of their own removal (decision 8)
    Given Ana Lim and Jose Tan are board members with accounts
    When the developer removes Ana's board role
    Then Jose gets "Ana Lim no longer has the Board role (board request {ref}). If the board didn't ask for this, contact the developer."
    And Ana gets no notice of it

  @r5-new
  Scenario: The first treasurer, before any board member has an account (decision 8)
    Given no board member has an account
    When the developer makes Carmela Cruz treasurer
    Then no in-app notice is written
    And the project owner still gets the operations alert

  @r5-new
  Scenario: A reload keeps the view; a new sign-in starts in the staff view (decision 9)
    Given Carmela Cruz has the treasurer role and is a member of Blk 2 Lot 10
    And she chose "My household" in this browser tab
    When she reloads the page
    Then she still sees Blk 2 Lot 10's homeowner pages
    When she signs out and signs in again
    Then she sees the treasurer menu
    And a new tab opened after sign-in starts in the treasurer view
```

**Q2 timing (r5):** payments are built in S2 and S3, so the scenario "A refused action is refused by the server, not only hidden" can't run at the S1 gate. At S1 it is proven by a board member's write to a setting and a call to `createHousehold` (TC-02-B34, C12), and household isolation by TC-02-B2 and B4. The payment cases run in S2 and S3 (TC-02 v1.2, QA).

## Data changes

| What | Where | Written by | Read by |
|---|---|---|---|
| Staff role | Firebase Auth custom claim `role` (SA-001, ADR-004) | `setRole` Cloud Function only | Firestore and Storage rules; the app's menu |
| Staff record (owner chose "at once") | `staff/{uid}`: role, granted by, request reference, since | `setRole` only; deleted on removal | Firestore and Storage rules, alongside the claim |
| Mirror of the role, for listing staff | `users/{uid}.staffRole` | `setRole` only | Settings → Staff |
| Role change record: who ran it, whom, old role, new role, board request reference, when | `auditLog` (SA-001 §8.3) | `setRole` only | Board, treasurer, **(r5, Q1)** admin office (REQ-006 decision 2); guards and homeowners refused |
| **(r5, decision 8)** Board notice of a role change | `notifications/roleset_{auditEntryId}_{uid}` (REQ-011 format `{eventCode}_{sourceId}_{uid}`), `householdId: null`, link `activityLog` (the Activity log, type `roles`; Sol Arch ruling (b)). Parameters: staff names, old and new role, board request reference; no contact details. **(Sol Arch review 2026-12-13, MF-4, ruling (a))** `setRole` requires the reference: trimmed, 1 to 30 characters, letters, digits, spaces, "-" and "/" only, length checked before the pattern (S8786); refused otherwise. It is stored as `requestRef` (already in the `role.set` entry, REQ-006 r5) and shown as text, never HTML | Written through REQ-011's `notify()` helper **in the same transaction** as `staff/{uid}` and the audit entry, so a re-run writes nothing twice. Recipients: the board members **after** the change, looked up inside that transaction, so a person removed from the board is not told of their own removal, and a new board member is told of their own grant | Each board member |
| **(r5, decision 8)** Owner alert | Log-based alert to the project owner on every `setRole` run (SA-001 §8.3) | Outside the app; kept, not optional | Project owner |

`setRole` revokes the person's sessions only on removal or downgrade, never on a grant.

**(r5) `setRole` order and the treasurer count (decision 6, Sol Arch).** One transaction reads the target's `staff/{uid}` and the `staff` records where `role == 'treasurer'`. It refuses when the target is a treasurer, the new role is anything other than treasurer (another role or none), and the count is 1; a refusal writes nothing. Two changes at the same moment both read both records, so one retries and is refused (concurrency test). Then, in this order: (1) the transaction writes `staff/{uid}`, the `role.set` audit entry and the board notices; (2) the custom claim is set; (3) on removal or downgrade, tokens are revoked. A failure after step 1 leaves the claim and `staff/{uid}` disagreeing, which `isStaff()` treats as refused, so it fails closed; running the script again repairs it. This holds only because every staff check, in rules and in callables, requires **both** `request.auth.token.role == r` **and** `get(staff/{uid}).data.role == r` for the same role `r`; existence of `staff/{uid}` is never enough. A downgraded treasurer keeps a token that says `treasurer` for up to an hour (L-004); with an existence check they would keep treasurer rights for that hour. Rules tests: a treasurer downgraded to Board with a stale `treasurer` token is refused a treasurer action; a person granted Treasurer whose claim isn't set yet is refused. *(Sol Arch review 2026-12-13, MF-1.)*

**A re-run writes nothing (Sol Arch review, MF-2).** If `staff/{uid}` already holds the requested role (or, for a removal, doesn't exist), the transaction writes nothing: no `staff` write, no audit entry, no notice. Steps 2 and 3 (claim, revocation) still run, so a re-run repairs a failure after step 1. This is what makes the notice id `roleset_{auditEntryId}_{uid}` repeat-safe: a re-run writes no new audit entry, so no new notice ids.

**Who counts as "board members after the change" (Sol Arch review, should-fix 5).** Inside the same transaction, `setRole` queries `staff` where `role == 'board'` (the state before the change), then adds the target if the new role is Board and drops the target if they are leaving the board.

**(r5) Sign-out after removal (decision 7, Sol Arch).** Revoking refresh tokens does not end the current sign-in token. Staff requests are refused at once by the `staff/{uid}` check. When a staff request is refused with permission-denied, the app calls `getIdToken(true)`; after a revocation that fails and the app signs the person out. Without a staff request, the sign-out lands when the token next refreshes, within about an hour. **(Sol Arch review 2026-12-13, MF-3, ruling (c))** The app forces a token refresh (`getIdToken(true)`) when its listener on the person's own `staff/{uid}` sees a change (deleted, or a different role), **and** when a staff request is refused with permission-denied. If the refresh fails because the sessions were revoked, the app signs the person out and shows the sign-in page with the notice "Your access has changed. Sign in again." If it succeeds (a grant, or a change that didn't revoke), the menus are rebuilt from the new claim and `staff/{uid}`, and a page the role no longer allows shows "You don't have access to this page". Every removal and downgrade revokes sessions, so after a removal or downgrade the person lands on the sign-in page. The no-access page stays for addresses opened without the role and for the short gap where claim and `staff/{uid}` disagree. The refresh is event-driven, never polled (S2189). QE confirms on the Auth emulator that a refresh fails after `revokeRefreshTokens`; if the emulator doesn't reproduce it, that step runs on staging. Household access is unaffected: `isMember()` checks `members/{hh}_{uid}` and `memberOf/{uid}`, never the role claim, so after signing in again the household works.

**(r5) View per tab (decision 9).** The chosen view is kept in the tab's session storage, so a reload keeps it and a new tab or sign-in does not. It only chooses between roles the person already holds; storage never grants a role (TC-02-L3). A new sign-in starts in the staff view, or the household view if the person holds no staff role. Where REQ-001 r4 (G-11) returns a person to the page they asked for, that page decides the view: a homeowner page opens in the household view, a staff page in the staff view.

## UX/UI notes

- **Accessibility:** the role switch is a labelled button group with `aria-pressed`, reusing the mock-up's `.seg` control; the no-access page has a heading and a way back ("Go to my dashboard").
- **Consistency:** the switch replaces the mock-up's "Homeowner | Admin | Guard" switch, in the same place; it appears only for people who hold both. **(r5, decision 4)** The `admin` role reads "Admin office" on every screen, as in the glossary. The switch label is 6 characters longer; TC-02-F10 proves it fits at 375 px. **(r5, decision 5)** The board's view-only note sits in the same place on every board page, under the page heading.
- **Mobile-first:** menus already collapse into the mock-up's side drawer at phone width.
- **States:** no-access page (above); a signed-in person with no role and no household sees REQ-001's "not linked" screen; while roles load, the menu shows a skeleton, never a staff menu that then disappears. **(r5, decision 9)** A reload keeps the tab's view; a new sign-in starts in the staff view.
- **Safe actions:** role changes go through one function that refuses any change leaving no treasurer (r5, decision 6). **(r5, decision 8)** Every board member is told of each role change, so a change the board didn't ask for is seen at once.
- **Mock-up follow-up (r5):** screen 2B's switch and any "Admin" label change to "Admin office"; the board's Dashboard gains the view-only note. Not edited in this revision.
- **Roles:** every rule is deny-by-default and tested against every role (SA-001 §8.1), including a token that still carries a removed role. Hidden is not protected.

## Copy of record

| Where | Text |
|---|---|
| Role switch buttons | Treasurer · My household (or **(r5)** Admin office, Board), shown as two buttons |
| Role names **(r5, decision 4)** | Treasurer · Admin office · Board · Guard |
| Board notice of a role change **(r5, decision 8)** | Grant: {person} was made {role} (board request {ref}). · Change: {person} was changed from {old role} to {new role} (board request {ref}). · Removal: {person} no longer has the {old role} role (board request {ref}). · Each ends: If the board didn't ask for this, contact the developer. REQ-011 r7's catalogue row takes this wording |
| No-access page | You don't have access to this page · If you think you should, contact the admin office. · Go to my dashboard |
| Access changed (sign-in page notice) **(r5, MF-3)** | Your access has changed. Sign in again. |
| Settings → Staff heading | Staff and roles |
| Settings → Staff note (Option B) | To add, change or remove a staff role, the board president asks the developer in writing. |
| Last treasurer refusal | {name} is the only treasurer. Make someone else treasurer first. |
| Board read-only note | View only. Board members can't change records. **(r5)** On every board page, the Dashboard included |

## Out of scope

- The "Staff and roles" management screen (Option A) until R4, unless the owner picks it now.
- Guard accounts: one per guard or one per gate post (SA-001 Q8), and whether guards see homeowners' numbers; decided with the gate REQ.
- Tenant access (D3).
- The activity log screen (backlog story 06). This REQ only writes the record.

## Open questions

| Question | Who decides |
|---|---|
| Decisions for the owner, rows 1–3 | Owner (decided 2026-11-28) |
| **(r5)** Decisions 4–9 (R1 blocked cases Q7–Q12): closed, decided by the owner 2026-12-13. Approval of the r5 wording | Owner |
| **(r5)** REQ-011 gains the event code `roleset` for the board notice (decision 8); drafted in REQ-011's own revision, not here | BA (REQ-011 revision) |
| **(r5)** ~~Sol Arch to confirm: the forced token refresh on permission-denied, alongside the existing `staff/{uid}` listener~~ **Closed** by Sol Arch ruling (c), 2026-12-13: after a removal or downgrade the person lands on the sign-in page with "Your access has changed. Sign in again."; the no-access page stays for addresses opened without the role (see "Sign-out after removal") | Sol Arch (closed) |
| Who may ask for a role change: the president only, or any two directors? | HOA board |
| Should board members see the household directory (names and contacts)? Recommended no, to keep personal data to the people who need it. | HOA board |

## Sol Arch review

> **BA note (r2):** the corrections Sol Arch asks for under "Criteria to change" are already applied to the criteria, copy and data above. What needs the owner is listed under "Decisions for the owner" at the top.

*Sol Arch, 2026-11-28, draft.* Reviewed against SA-001 r1 and ADR-004 (Draft, `origin/docs/sa-001-architecture` at `b020b40`). Mock-up `index.html` `NAV` at line 546, read.

**Verdict: Supports with changes.** Option B for R1 is right. "Within 1 hour" is what SA-001's design delivers today, and SA-001 wrongly says "or at once". I recommend one design change: rules also check a staff record that only the server writes. With it, a removed role is refused on the person's very next request. The owner should choose which promise to make.

#### Options

| Option | Feasible? | Cost (BA's read) | Sol Arch |
|---|---|---|---|
| A: "Staff and roles" page | Yes | Moderate | **Agree, moderate.** `setRole` becomes a callable that checks the caller's own authority (D4), refuses to remove the last treasurer, and finds the person by email with the Admin SDK. Needs the in-flight flag and a server-side refusal (CS-5). |
| B: developer runs `setRole` from a script; read-only staff list | Yes | Cheap | **Agree, cheap**, with four conditions. (1) The script calls the same `setRole` module; nobody edits claims by hand. (2) It runs with the developer's own credentials, never a key file in the repo, prints the target project, and asks for typed confirmation on any `-prod` project (L-003). (3) The audit entry records the developer as the actor *and* a reference to the board's written request. Otherwise "who granted it" just shows a service account. (4) It refuses to remove the last treasurer, the same as Option A. Option B is needed anyway: the first treasurer can only be created this way. |

**I support Option B for R1, and Option A when guards arrive (R4).**

**What Firebase does when a role is removed:**
- "Firebase ID tokens are short lived and last for an hour." Revoking refresh tokens signs the user out and makes them sign in again. A token, though, is a "stateless JWT", so a revocation is visible "only by requesting the token's status from the Firebase Authentication backend" ([manage sessions](https://firebase.google.com/docs/auth/admin/manage-sessions)). New claims reach the user only "the next time a new one is issued" ([custom claims](https://firebase.google.com/docs/auth/admin/custom-claims)).
- So with SA-001 as drafted (role in the claim, plus revoke), Firestore and Storage rules keep accepting Paolo's current token as admin until it expires, **up to about 60 minutes**. Our callable functions can re-check, but rules cannot.
- **Recommended fix:** a staff permission requires both the claim **and** a matching server-written `staff/{uid}` document. In plain terms: `hasRole(r)` is true only when `request.auth.token.role == r` and `staff/{uid}.role == r`. `setRole` updates or deletes `staff/{uid}` in the same call, so the next request is refused at once. Cost: one extra document read per staff request, billed even when refused, within the limit of 10 per request ([rules conditions](https://firebase.google.com/docs/firestore/security/rules-conditions)). With about 10 staff that is negligible. Homeowner checks are unaffected. Callables read `staff/{uid}` rather than trusting the token.
- The app listens to its own `staff/{uid}` document. When it changes, the app refreshes the token (`getIdToken(true)`, per the custom-claims page) and re-routes, so an open page changes within seconds while the device is online.
- Firebase's documented alternative compares the token's `auth_time` with a stored revocation time, but its example is for Realtime Database ([manage sessions](https://firebase.google.com/docs/auth/admin/manage-sessions)), and `auth_time` is not listed in the Firestore rules reference I fetched ([Request reference](https://firebase.google.com/docs/reference/rules/rules.firestore.Request)). **Uncertain.** The `staff/{uid}` check doesn't depend on it.

#### Criteria to change (quoted, then corrected)

1. **"Then within 1 hour, and at the latest when he next signs in, his staff pages show "You don't have access to this page""**. "At the latest when he next signs in" adds nothing, because revocation forces a new sign-in anyway. Corrected, **with the recommended fix**:
   ```gherkin
   Then any staff read or approval his device sends from then on is refused
   And while his device is online, the Approvals page changes to "You don't have access to this page" within a minute
   And Settings → Staff no longer lists him
   ```
   **Without the fix**, the honest wording is: `Then within 1 hour any staff read or approval his device sends is refused`.
2. **"Granting a role … And the activity log records who granted it and when"**. Corrected: `And the activity log records the developer who ran it, the board request it cites, and when`. Add `And the next time Carmela opens the portal she sees the treasurer menu, without signing out`. To make that true, `setRole` revokes tokens only on **removal or downgrade**. Revoking on a grant would sign her out for nothing.
3. **Missing scenario.** The UX notes say the function "refuses to remove the last treasurer", but no criterion tests it:
   ```gherkin
   Scenario: The last treasurer can't be removed
     Given Carmela Cruz is the only treasurer
     When the developer removes her treasurer role
     Then the change is refused with "Carmela Cruz is the only treasurer. Make someone else treasurer first."
     And Settings → Staff still lists "Carmela Cruz · Treasurer"
   ```
4. **"Then the top bar shows "Treasurer | My household""**. The copy of record says "Treasurer · My household". Pick one.
5. **"A refused action is refused by the server, not only hidden"**. Can be met as written (`decidePayment` re-checks the role). Add a new rules test: a token that still carries the claim after `staff/{uid}` was deleted is refused.

**Gaps for the BA (no Gherkin change yet):**
- **R1 admin menu.** The R1 staff menu lists "Approvals (payments)", but admins can't approve payments unless D4 says so. In R1 an admin would open a page with nothing they may do. Show Approvals to admins only if D4 allows.
- **Guard and contact numbers.** The table says guards can't see "contact numbers", but the mock-up's pass result tells the guard to "Call the homeowner at {contact}" (`index.html` line 1199), and SA-001 Flow 3 returns pass details. Decide this with the R4 gate REQ.

#### Data

- Claim `role` (one string, so one staff role per person): **confirmed** (SA-001 §8.1, ADR-004).
- **Change:** replace `users/{uid}.staffRole` with a collection `staff/{uid}` holding `{role, displayName, grantedBy, requestRef, grantedAt, updatedAt}`. Only `setRole` writes it. Staff may read it (Settings → Staff); no client writes. Why: `users/{uid}` is written by the person themselves (REQ-001). A role field there leaves one rules mistake between a homeowner and staff access, and the removal check needs a document only the server writes.
- `auditLog`: `{action: 'role.set', actor, targetUid, before, after, requestRef, at}`. Ids only, no names in free text (SA-001 §8.2).
- Rules: `isStaff()` and `hasRole()` as above. The rules test matrix covers every R1 collection against homeowner, admin, treasurer, board, guard, no-role, and **removed role with a stale token**.
- Functions: `setRole` (SA-001 §3). Index: none, since the staff list is a small collection.

#### Risks not covered

- **The script is a production write path.** It runs with Admin SDK rights from a laptop. Mitigate with the four conditions above, and alert the owner on every `setRole` call (rare, so every one is worth seeing).
- **Two role changes at once** (two scripts, or later two treasurers on Option A) could both pass the "not the last treasurer" check. Count treasurers inside a transaction over `staff`.
- **Menu flicker** while the claim and membership load. Covered by the skeleton state in the UX notes.
- **Privacy.** Board access to the directory: keep the default deny in rules unless the board decides otherwise (consistent with REQ-003).
- **Guard turnover** makes Option B unworkable by R4. Also decide one account per guard or per post (SA-001 Q8) before R4.

#### SA-001 follow-ups (recommended revisions; I have not edited SA-001)

- §8.1: "a removed admin loses access within the hour or at once" is not accurate for rules. Revise to describe the `staff/{uid}` double check, and revise ADR-004's decision line with it (ADR-004 is still Draft, so a revision, not a superseding ADR).
- §4.2: replace `USERS.staffRole` with a `STAFF` collection.
- §3 names the function `linkHousehold`, while §8.1 and ADR-004 say `redeemInvite`. Use `redeemInvite` throughout.
- `setRole`: revoke refresh tokens on removal and downgrade only.

#### Size

Option B: **3–4 person-days with Claude Code**. That covers `setRole` plus the script and audit, the rules helpers and the full role-by-collection rules matrix for R1 (most of the effort, and it grows with every later REQ), the stale-token tests, the role router and menus, the no-access page, the role switch, and the read-only Settings → Staff list. Option A later: +2–3.

#### Sources (fetched 2026-11-28)

[Manage sessions / revoke tokens](https://firebase.google.com/docs/auth/admin/manage-sessions) · [Custom claims](https://firebase.google.com/docs/auth/admin/custom-claims) · [Rules conditions (get/exists limits, billing)](https://firebase.google.com/docs/firestore/security/rules-conditions) · [Rules Request reference](https://firebase.google.com/docs/reference/rules/rules.firestore.Request)

#### Size with mock-up reuse (2026-11-28, replaces the size above)

**2.75–3.75 person-days with Claude Code** (was 3–4). Re-sized under the owner's rule to reuse what is already in the repo (L-006), in [REVIEW-sizing-reuse.md](../architecture/REVIEW-sizing-reuse.md), approved by the owner on 2026-11-28 ("APPROVED — FINAL: sizing reuse review, merge it").

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.5 · 0.25 · 0.25–0.5 · 1.5–2 · 0.25–0.5
- **Reuses:** Port: `NAV` 546, `navHTML()` 561, `VIEWS` 968, `render()` 971, `headerHTML()` 548, role switch 554 (now for a treasurer who is also a homeowner), plus the shell and UI kit (§4). Extend: nav badges from real counts 563, the no-access page. New: Settings → Staff list (drawn at 539)

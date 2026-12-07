# REQ-027: Assign, update and resolve a request

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-008 Requests and complaints](../epics/EPIC-008-requests-and-complaints.md) |
| Backlog story | [27 Assign, update and resolve a request](../backlog/BACKLOG.md#27-assign-update-and-resolve-a-request) |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 27A–27F of the R2 collect-and-account mockup. Repo copy: [req-018-027-mockup.html](../mockups/req-018-027-mockup.html). Not yet published as an artifact (main session to publish and put the link here) |
| Architecture | SA-001 §3 (ticket replies are client writes checked by rules), §4.2 (`tickets` + `tickets/{id}/updates`), §11.2 (stale references: `seenUpdatedAt`), Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-026 (ships with it), REQ-011 (notifications), REQ-006 (activity log) |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft |

## Owner decisions

Not yet approved. The right-hand column is the BA's recommendation; the owner decides.

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (manage each request: assign, status, reply, office-only notes), B (status only, no written replies) or C (the office replies by text message outside the portal and only sets the status) | **A** |
| 2 | **Office-only notes** | **Yes, about +0.5 day.** Neighbour complaints need notes like "spoke to Blk 5 Lot 3" that the filer shouldn't read either |
| 3 | **Homeowner comments** on their own request | **Yes**, while Open or In Progress ("It's still flooding"). Each comment shows on the office's list as "New comment" |
| 4 | **Reopening** a resolved request | **The homeowner can press "This isn't fixed" within 14 days** of it being resolved, with a comment. After that they file a new request |
| 5 | "Assign to" | **A team label** (Admin office, Maintenance team, Security, Board of Directors), as in the mock-up. Teams have no portal accounts, so assigning notifies nobody; it tells the homeowner who is handling it |

## Problem

Residents ask the office for updates it has already given, and nobody can see whether a problem was handled (EPIC-008). The mock-up's Manage dialog (`manageTicket`, line 1396; `FORMS.ticketUpdate`, line 1462) has the right parts: status, assign to, and a reply. But it lets a request be resolved with no word to the homeowner, it closes when the admin clicks outside it and loses the reply (BACKLOG finding 5), and two staff updating the same request at once silently overwrite each other's status.

Who has the problem: [Admin office staff](../product/PERSONAS.md#admin-office-staff), every working day; [Homeowners](../product/PERSONAS.md#homeowner) waiting on a fix. EPIC-008's target: 90% of requests get a first reply within 2 working days.

## Options

### Option A: Manage each request with replies and office-only notes (recommended)

- **How it works:** Requests & Complaints lists requests with chips by status and counts, oldest Open first, with a "No reply yet · 3 days" flag. "Manage" opens the request with its photos and timeline, and a form: status, assign to, reply to homeowner, and an "Office only" tick for internal notes. Saving a visible reply or status change posts it to the homeowner's timeline and notifies them. Resolving needs a note saying how.
- **Cost:** cheap (backlog S), plus about 0.5 day for office-only notes.
- **Honest downside:** the office must write replies; a status change alone tells the homeowner little.

### Option B: Status only

- **How it works:** the office changes Open → In Progress → Resolved with no text.
- **Cost:** cheap.
- **Honest downside:** "Resolved" with no explanation is what makes residents phone the office.

### Option C: Replies by text message outside the portal

- **How it works:** the office texts the resident and only updates the status in the portal.
- **Cost:** none.
- **Honest downside:** the conversation is lost from the record and lives on staff phones.

### Recommendation

**Option A.** The written reply on the homeowner's timeline is the feature.

## Story

As an admin office staff member, I want to assign a request, post progress updates and resolve it, so that homeowners can see their problem is being handled.

## Acceptance criteria (Option A)

```gherkin
Feature: Managing requests

  Background:
    Given Paolo Aquino of the admin office is signed in
    And T-103 "Videoke past 10 PM on Blk 5" was filed by Blk 5 Lot 6 and is Open

  Scenario: Assign and update
    When Paolo opens T-103, assigns it to "Security", sets "In Progress", writes "Guard will check on Saturday night" and presses "Save update"
    Then the button reads "Saving…" and is disabled until it finishes
    And the homeowner's timeline shows "Guard will check on Saturday night · Assigned to Security · Status changed to In Progress" with today's date and "Admin office"
    And the homeowner gets the notification "T-103 update: Guard will check on Saturday night"
    And T-103 shows "In Progress" and "Security" in the list

  Scenario: Resolving needs a note
    When Paolo sets T-103 to "Resolved" with no reply
    Then "Say how it was resolved" shows under Reply to homeowner
    And the status does not change

  Scenario: Resolve with a note
    When Paolo sets T-103 to "Resolved" with "Spoke to the household; music ends by 10 PM from now on"
    Then T-103 shows "Resolved" and the homeowner is notified with that text
    And the homeowner sees "This isn't fixed" on T-103 for 14 days

  Scenario: Office-only note (decision 2)
    When Paolo writes "Spoke to the owner of Blk 5 Lot 3 at the gate", ticks "Office only" and saves
    Then the note shows on the office's timeline marked "Office only"
    And the homeowner's timeline does not show it
    And the homeowner gets no notification
    And the homeowner's device's request for that note is refused

  Scenario: Nothing changed
    When Paolo opens T-103 and presses "Save update" without changing anything
    Then he sees "Nothing to save. Change the status, assign it, or write a reply."

  Scenario: The homeowner adds a comment (decision 3)
    Given T-103 is In Progress
    When the homeowner writes "It happened again last night" and presses "Add comment"
    Then the comment shows on both timelines
    And T-103 shows "New comment" in the office's list
    And the Requests & Complaints badge goes up by 1

  Scenario: The homeowner reopens within 14 days (decision 4)
    Given T-103 was resolved on Dec 1, 2026
    When on Dec 10, 2026 the homeowner presses "This isn't fixed" and writes "Still loud after 11 PM on Friday"
    Then T-103 is Open again with that comment on the timeline
    And the office's list shows "Reopened"

  Scenario: Too late to reopen
    Given T-103 was resolved on Dec 1, 2026
    When the homeowner views T-103 on Dec 16, 2026
    Then there is no "This isn't fixed" button
    And it reads "Resolved Dec 1, 2026. Still a problem? File a new request."

  Scenario: Filter by status
    Given 4 requests are Open, 2 In Progress and 9 Resolved
    When Paolo picks "Open"
    Then only the 4 Open requests are listed, oldest first
    And the chips read "All (15)", "Open (4)", "In Progress (2)", "Resolved (9)"

  Scenario: Requests waiting for a first reply
    Given T-101 was filed 3 working days ago and has no visible reply from the office
    Then T-101 shows "No reply yet · 3 days" in the list

  Scenario: Find a request by number
    When Paolo types "T-103" in "Search number or subject"
    Then only T-103 is listed

  Scenario: Two staff update the same request
    Given Paolo and another staff member opened T-103
    When the other saves "Resolved" first and then Paolo saves "In Progress"
    Then Paolo sees "Someone else updated T-103. Reload to see the latest, then make your change again."
    And T-103 stays Resolved
    And Paolo's typed reply is kept in the form

  Scenario: Pressing Save twice saves once
    When Paolo presses "Save update" twice quickly
    Then the timeline has one new entry and the homeowner gets one notification

  Scenario: A typed reply isn't lost
    Given Paolo has typed a reply in the Manage dialog
    When he clicks outside the dialog or presses Escape
    Then he sees "Discard your reply?" with "Keep editing" and "Discard"

  Scenario: Withdrawn requests
    Given the homeowner withdrew T-105 (REQ-026)
    Then T-105 shows "Withdrawn" under "All" and not under "Open"
    And the Manage form is read-only

  Scenario: Nothing in a filter
    When Paolo picks "In Progress" and there are none
    Then the list reads "No requests In Progress."

  Scenario: Readable on a phone
    Given a screen 375 px wide
    Then each request shows as a card with number, subject, lot, status and age
    And the Manage form is one column with "Save update" at the bottom
    And the page does not scroll sideways

  Scenario: Homeowners can't change status or assignment
    Given the homeowner of Blk 5 Lot 6 is signed in
    Then T-103 shows no status or assignment controls
    And their device's request to set T-103 to Resolved is refused

  Scenario: Board members and guards can't see requests
    Given a board member or a guard is signed in
    When they open the Requests & Complaints address directly
    Then they see "You don't have access to this page"
```

## Data changes

| Field | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Status, assignee | `tickets/{id}.status`, `.assignee`, `.updatedAt` | Staff only; Open ↔ In Progress → Resolved; Resolved → Open only by the homeowner's "This isn't fixed" within 14 days, or by staff; refused if `updatedAt` differs from what the staff member loaded | Staff (rules or function) | Lists, timelines |
| Resolved time | `tickets/{id}.resolvedAt` | Set on Resolved; drives the 14-day reopen window | Same | Homeowner view |
| Timeline entry | `tickets/{id}/updates/{id}`: `at`, `by`, `byRole` (`homeowner` / `staff`), `text` (≤ 1,000), `visibility` (`household` / `office`), `kind` (`reply` / `comment` / `status` / `assign` / `reopen` / `withdraw`) | Append-only; homeowners can only add `comment` or `reopen` with `visibility: household`; `office` entries are readable only by staff | Staff, household members | By visibility |
| First reply | `tickets/{id}.lastStaffReplyAt` | Set on a staff entry with `visibility: household` | Same write | REQ-025 "no reply", list flag |
| Unread for office | `tickets/{id}.officeUnread` (bool) | True on a homeowner comment or reopen; false when staff open the request | Writes above | Badge, "New comment" |
| Notification | `notifications` (REQ-011) | One per visible staff entry, to each linked person of the household | Trigger or function | Bell |
| Change record | `auditLog` | Status and assignment changes; ids only, no reply text | Trigger or function | Board, admin |

**BA note for Sol Arch.** Office-only notes must be unreadable by the household **at the database**, not just hidden on screen. If `updates` documents are read by the household with a rule on `visibility`, every household query must filter on it, or rules will refuse the whole query. A separate `tickets/{id}/officeNotes` subcollection may be simpler. Sol Arch to choose.

## UX/UI notes

- **Accessibility:** the Manage dialog takes focus and returns it; status and assignment are labelled selects; "Office only" is a labelled tick box, and office-only timeline entries carry the words "Office only", not just a grey background; chip counts are in the button text.
- **Consistency:** reuses the mock-up's chips, table, `.modal`, `.timeline` and pills. Status words from the glossary: **Open**, **In Progress**, **Resolved**, plus **Withdrawn** (REQ-026; add to the glossary). The same stale-edit message shape as REQ-003.
- **Mobile-first:** cards at 375 px; the office mostly works at a desktop, but the treasurer and staff can reply from a phone.
- **States:** empty filter; loading; saving; saved toast "T-103 updated."; stale; nothing to save; read-only for Withdrawn.
- **Forms:** the Manage dialog does **not** close on a backdrop click or Escape while a reply is typed (BACKLOG finding 5); the reply keeps its text on any error.
- **Safe actions:** "Saving…" disables the button; the server refuses a stale save (`updatedAt` check) and a duplicate (client-made entry id).
- **Stable layout:** the "Say how it was resolved" error area is reserved under the reply box.
- **Roles:** admin office manages all requests; treasurer manages Billing requests (REQ-026 decision 3); homeowners comment and reopen their own; board and guards are refused.
- **Privacy:** replies to a neighbour complaint must not name the household complained about. A hint under the reply box reads "The homeowner will see this. Don't name other households here; use an office-only note."

## Copy of record

| Where | Text |
|---|---|
| Page heading | Requests & Complaints |
| Chips | All ({n}) · Open ({n}) · In Progress ({n}) · Resolved ({n}) |
| Search | Search number or subject |
| List flags | No reply yet · {n} days · New comment · Reopened |
| Manage title | {T-103} · {subject} |
| Fields | Status · Assign to · Reply to homeowner · Office only |
| Assign options | Unassigned · Admin office · Maintenance team · Security · Board of Directors |
| Reply hint | The homeowner will see this. Don't name other households here; use an office-only note. |
| Save | Save update (in flight: Saving…) |
| Saved | {T-103} updated. |
| Resolve without note | Say how it was resolved |
| Nothing changed | Nothing to save. Change the status, assign it, or write a reply. |
| Stale | Someone else updated {T-103}. Reload to see the latest, then make your change again. |
| Discard | Discard your reply? · Keep editing · Discard |
| Timeline, generated parts | Assigned to {team} · Status changed to {status} · Office only |
| Homeowner bell | {T-103} update: {reply} |
| Homeowner comment | Add a comment · Add comment |
| Reopen | This isn't fixed · Tell the office what's still wrong · Reopen request |
| Too late | Resolved {date}. Still a problem? File a new request. |
| Empty filter | No requests {status}. |

## Out of scope

- Email for request updates (in-app notifications only; REQ-019 covers other events).
- Accounts or notifications for the teams in "Assign to" (decision 5).
- Service-level timers and automatic escalation (EPIC-008).
- Requests summary report (story 35, R3).

## Open questions

| Question | Who decides |
|---|---|
| Owner decisions, rows 1–5 | Owner |
| Is 14 days right for "This isn't fixed"? | Admin office |
| Should staff see who in the office replied (each person's name) or just "Admin office" on the homeowner's timeline? This REQ shows "Admin office" to homeowners and the person's name to staff. | Admin office |

## Sol Arch review

*Sol Arch, 2026-11-29. Status: **approved by the owner, 2026-11-29** ("Approve, fix 2 first"), r2 with the two fixes applied: one receivables design shared by REQ-018 and REQ-025, and REQ-025 brought in line with REQ-020's worked-out notice sequence.* Reviewed against SA-001 r6 (Final): §3 (ticket replies as client writes), §4.2 (`tickets` + `tickets/{id}/updates`), §4.4 items 2 and 9, §8.1, §8.2, §11.2 (stale references, `seenUpdatedAt`). Also ADR-001 to ADR-005, CODING-STANDARDS (CS) 1, 3, 4, 5, 8, 10, 12, 14 and 15, LEARNINGS L-002, L-004 and L-006, the approved REQ-002, REQ-003 (stale-edit message), REQ-006, REQ-011 and REQ-012 (order of repeat and stale checks) with their reviews, and the draft REQ-026, reviewed with this one. Baseline: `main` at `280f017`, read in the worktree on branch `docs/sa-review-046-s4`. The app has no code yet. The only code read is the mock-up: `aTix()` `index.html` 827–832, `tixF` 1395, `manageTicket` 1396–1402, `FORMS.ticketUpdate` 1462–1465, `modal()` 982–986, the backdrop click that closes any dialog (1486) and Escape (1499), and the BA's screens 27A–27F (`req-018-027-mockup.html` 455–465).

**Verdict: Supports Option A, with changes.** Every change to a request (staff update, office note, homeowner comment, withdraw, reopen) should go through **one callable, `updateRequest`**, not client writes. A save touches the request, a timeline entry, one notification per linked person and the activity log. Clients can't write the last two (REQ-011, REQ-006), so a client write would need triggers anyway, and rules for every status change would be long and hard to test. My changes:
- office-only notes go in their own subcollection, not a `visibility` field
- the stale check runs after the repeat check (the REQ-012 lesson)
- `lastStaffReplyAt` becomes `awaitingReplySince` plus `firstStaffReplyAt`, so reopened requests count as waiting (REQ-025)
- the homeowner's timeline must not store the staff member's name if homeowners are to see only "Admin office"
- the "Discard your reply?" guard replaces the mock-up's close on backdrop click and Escape

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: manage with replies and office-only notes | Yes | Cheap (S) + 0.5 day | **Agree with A.** Office-only notes are +0.25–0.5 day as a separate subcollection. The whole is not S: see Size. |
| B: status only | Yes | Cheap | Agree with the BA's downside. It saves about 0.5 day of UI; the function, rules and tests stay. |
| C: replies by text message | Yes | None | Agree. It also puts residents' complaints on staff phones, outside any access control or retention rule (RA 10173). |

#### Answers to the BA's points

1. **Office-only notes: a separate subcollection, `tickets/{id}/office/{entryId}`.** The `visibility` field works, but it puts the privacy line inside every query: each household query must filter `visibility == 'household'`, and the rules must match. A missed filter fails closed (the query is refused), so it is safe, but a household screen breaks. And any later collection-group query on `updates` (a report, story 35) could pick up office notes by mistake. With a separate subcollection, the rule is about the path: household members have no read rule on `office` at all. The staff timeline reads both subcollections and merges them by `at`. That is two small reads instead of one, and costs about the same to build.

   The `office` subcollection also holds the staff author of each entry (see "Who replied" below), so the household-visible entry never carries a staff name.

2. **A callable `updateRequest`, with the stale check on `updatedAt`.** The call carries `{ticketId, action, entryId, seenUpdatedAt, status, assignee, text, officeOnly}`. `entryId` is made by the client before the first press. The actions are a lookup table of small handlers (`staffUpdate`, `comment`, `withdraw`, `reopen`, `markSeen`), with the allowed transitions as data in `shared/domain/tickets.js`. One transaction, checks in this order:
   1. **Who:** a household member (`members/{hh}_{uid}`) for `comment`, `withdraw` and `reopen`; admin, or treasurer for Billing (REQ-026 answer 2), for `staffUpdate` and `markSeen`. The `staff/{uid}` document is read in the transaction (L-004).
   2. **Repeat:** `updates/{entryId}` or `office/{entryId}` already exists from the same caller: return success and write nothing. This must come before the stale check, because the first save changed `updatedAt` and a retry would otherwise be refused as a conflict (REQ-012 answer 3).
   3. **Allowed:** the action is allowed from the current status. Withdrawn is read-only. Homeowners can't set a status, except `withdraw` from Open and `reopen` from Resolved within the window. Resolving needs text.
   4. **Stale:** `updatedAt` differs from `seenUpdatedAt`: refuse with "Someone else updated {T-103}…". Comments and withdraw use the same check. A homeowner's comment also changes `updatedAt`, so staff who haven't seen a new comment are asked to reload before replying. I recommend this, because a reply written without the latest comment is often wrong.
   5. **Nothing changed:** same status, same assignee, no text: refuse with "Nothing to save…" (the screen checks first; the server checks too).
   6. **Write:** the entry, the request's fields, the notifications and the activity log.

   **The reopen window** is worked out on the server, in Manila time, from `resolvedAt`, never from the phone's clock.

3. **Notifications: in the same transaction, not a trigger on `updates`.** The function queries `members` where `householdId ==` the request's household (a few people) and writes one notification per person, with the REQ-011 deterministic id `ticket_{entryId}_{uid}`. This is the REQ-012 pattern: the notification exists when the screen says "updated", there is no trigger to retry, and the id stops duplicates. Office notes never create notifications, because the `office` path has no notification step. A request logged for a household with no linked people notifies nobody, which is correct.

4. **Size: about 3–4 days, not S + 0.5.** See Size.

**Who replied (open question to the admin office).** If homeowners see only "Admin office", the household-visible entry must not contain the staff member's uid or name. Household members can read every field of a document they can read, whatever the screen shows. So: `updates/{entryId}` has `byRole: 'staff'` and no name; `office/{entryId}` has `kind: 'author'`, `byUid` and `byName` for staff to see. If the admin office chooses to show names to homeowners, drop the author record and put `byName` on the entry.

#### Data and functions for Dev

| | |
|---|---|
| `tickets/{id}` (fields added to REQ-026's) | `status`, `assignee` (one of the team labels or null), `updatedAt`, `resolvedAt`, `reopenUntil` (Manila date, for the button), `awaitingReplySince` (set when filed and reopened; cleared by a staff reply with text the homeowner sees, by withdraw and by resolve), `firstStaffReplyAt`, `officeAttention` (true on filing, comment and reopen; false on any staff save or `markSeen`), `reopenedCount`. **Replaces** `lastStaffReplyAt` and `officeUnread` |
| `tickets/{id}/updates/{entryId}` | `at`, `byRole` (`homeowner` / `staff`), `byName` (homeowners only), `kind` (`filed` / `reply` / `comment` / `status` / `assign` / `reopen` / `withdraw`), `text` (≤ 1,000), and the generated parts (`statusTo`, `assignedTo`) stored as codes. The screen builds "Assigned to Security · Status changed to In Progress" from them |
| `tickets/{id}/office/{entryId}` | `kind` (`note` / `author`), `at`, `byUid`, `byName`, `text` (notes only) |
| Rules | `tickets`, `updates`: read as REQ-026 answer 2 (and its R-16 change). `office`: admin, and treasurer when the parent's `category == 'Billing'`. **No client writes** anywhere under `tickets/**` |
| Notifications | `ticket_{entryId}_{uid}`, event `ticket.update`, parameters: the request number and a reply snippet of at most 80 characters. Never an office note |
| Activity log | `request.status` and `request.assigned`, with the request number, from and to codes, and the staff actor. **No `householdId` and no text** (REQ-006 shows the lot, and the board reads the log) |
| Staff list | 50 per page. "Open" ordered by `seq` ascending (oldest first); others by `seq` descending. Chip counts are four `count()` queries (1 read each under 1,000 requests). "No reply yet · {n} days" is worked out on screen from `awaitingReplySince` with the Monday-to-Friday helper (REQ-012 G-16) |
| Search | A number ("T-103", "t103", "103") becomes an exact query on `seq`. Words match `searchTokens` (`array-contains`), as in the household search. Firestore has no "contains" text search, so "subject" search means whole words. Parse the number with a capped length and no nested quantifiers (S8786) |
| Badge | `count()` of `officeAttention == true` (treasurer: plus `category == 'Billing'`), when the page loads |
| Indexes | (`status`, `seq`), (`category`, `status`, `seq`), (`searchTokens`, `seq`), (`officeAttention`), (`category`, `officeAttention`) |

#### Required changes (BA to apply)

1. **Data changes, Timeline entry row:** office-only notes move to `tickets/{id}/office/{entryId}`. The `visibility` field goes.
2. **Data changes, First reply and Unread rows:** replace `lastStaffReplyAt` with `awaitingReplySince` and `firstStaffReplyAt`, and `officeUnread` with `officeAttention`, as in the table above. Cleared on a staff save, not on opening. Clearing on opening would be a write every time someone looks, and a second staff member opening it would hide it from the first. Add a "Mark as seen" action for comments that need no reply.
3. **"Pressing Save twice":** add "the client makes the entry id before the first press, and a repeat with the same id saves nothing".
4. **Add a stale scenario for comments:** "Given the homeowner added a comment after Paolo opened T-103, When Paolo saves, Then he sees 'Someone else updated T-103…' and his reply is kept."
5. **"Homeowners can't change status":** add "and can't read office-only notes even by asking for the document directly". This is already in the office-only scenario. Add a rules test that a homeowner's query on `office` is refused.
6. **Reopen boundary:** "within 14 days" needs an exact end. I recommend "until 11:59 PM Manila time on the 14th day after the day it was resolved": resolved Dec 1, the last day is Dec 15. Add a scenario for Dec 15 (allowed) and Dec 16 (not), and say the server decides.
7. **Who replied (open question):** say that if homeowners see "Admin office", the staff name is stored only where staff can read it (answer above).
8. **Board and guard scenario:** add "and their device's request for any request is refused", not only the page message.
9. **Treasurer:** "manages Billing requests" depends on REQ-026's new decision (Billing only, or all, conflicting with approved REQ-002). Keep the two REQs worded the same.
10. **The office's list shows "Reopened" and "New comment":** say they show until a staff member saves or presses "Mark as seen".

#### Risks not covered

- **The mock-up loses typed replies.** Any click on the backdrop (`index.html` 1486) or Escape (1499) closes every dialog. The "Discard your reply?" guard must be in the shared `modal()` in the ui kit (REQ-002), with a "dirty" flag per dialog. It will then help every form, and it is a ui kit change, so run every dialog's tests.
- **Free text that names neighbours.** The reply hint helps; nothing enforces it. Office notes are the safe place. Notification snippets repeat the reply, to the same household only.
- **Privacy of the requests list.** Staff lists show lot and subject. Phones left open in the office are a risk the session timeout (REQ-001) covers.
- **Two staff, one request.** The stale check refuses the second save; the typed text is kept. Tested with two callers in the emulator.
- **Requests stuck In Progress.** No timer in R2 (out of scope). REQ-025's "no reply" count only covers requests waiting for a first reply or after a reopen. An In Progress request with an old reply is not flagged. Recorded for story 35.
- **Observability.** `updateRequest` error rate and stale refusals per day. Many stale refusals mean staff are working the same queue at once.
- **SonarQube.** Handlers in a lookup table, each ≤ 15; the transition table is data, unit-tested for every action from every status (CS-8). The mock-up's `ticketUpdate` (1462–1465) builds the status sentence and the notification text in one function. Keep the text building in a pure function, separate from the write (S3516). The mock-up renders the timeline with `innerHTML` (`manageTicket` 1398); the real app uses `lit-html` (CS-10).

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | In-flight flag, plus the client-made `entryId` checked before the stale check |
| Stale reference | `seenUpdatedAt` against `updatedAt` for every action. The membership and staff role are re-read in the transaction |
| Deletes | None. Entries are append-only; withdrawn requests stay |
| Field written and never read | `awaitingReplySince`: REQ-025 and the list flag. `firstStaffReplyAt`: story 35 and the EPIC target. `officeAttention`: badge and flags. `reopenUntil`: the button. `reopenedCount`: the "Reopened" flag |
| Schema and rules as a pair | No client writes under `tickets/**`. The `office` rule is deployed with the function |
| Shared helper | The ui kit `modal()` (discard guard) and the working-days helper (REQ-012). Run their suites |
| Copy | "{T-103} updated." after the function returns. "The homeowner will see this" is true because the entry is household-visible |
| Existing data | None. The mock-up's `updates[]` array inside the request (509–512) becomes a subcollection |
| Identity | Entry ids are made by the client; the function refuses an id already used by someone else |
| Roles | Admin all; treasurer Billing (per decision); homeowners comment, withdraw and reopen their own; board and guards refused by rules |
| Environments | Nothing environment-specific beyond the team labels, which are the same in every project |
| Secrets and PII | Logs carry ids and action codes; never reply text, notes or names (CS-14). The activity log carries no lot |
| Network | A failed save keeps the text; a retry with the same `entryId` is safe |
| Scale and cost | About 10 writes per save (entry, request, a few notifications, log). A list page reads about 55 |
| Dependencies | None new |
| Observability | As above |

#### SA-001 follow-ups (recommended; SA-001 is not edited here)

1. **§3, operations table:** "add a ticket reply" moves from client write to **Function** (`updateRequest`); add it with `fileRequest` (REQ-026 review).
2. **§4.2:** add `tickets/{id}/office` (staff-only notes and authors) next to `updates`, and the fields above.
3. **§4.4:** add a row: the mock-up closes any dialog on a backdrop click (1486) or Escape (1499); the real ui kit asks before discarding typed text.
4. **§12:** S4's total moves by the size change below.

#### Size with mock-up reuse (2026-11-29)

**3–4 person-days with Claude Code** (was 0.75–1.25 in REVIEW-sizing-reuse.md). Why it went up: the old size had 0.25–0.5 day of back end. `updateRequest` with five actions, the ordered checks, notifications and audit in one transaction, the `office` rules and the transition tests are about 2.25–3 days together. The UI is mostly ported. The withdraw action from REQ-026 is counted here.

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.25 · 0.5–0.75 · 0 · 1.5–2 · 0.75–1
- **Reuses:** Port: `aTix()` 827–832 (status chips with counts 830, the table 831), the `tixF` filter 1395, the `manageTicket` dialog 1396–1402 (request details, photo, `.timeline`, status and "Assign to" selects with the team labels 1399–1400, reply box 1401), the `ticketUpdate` sentence parts 1463 (moved into a pure function), the `details.tk` cards from `oReq()` 698–699. Extend: the "Office only" tick and the merged timeline with labels (27B), the discard guard (27E), the resolve-note, stale and nothing-to-save errors (27C), the "No reply yet", "New comment" and "Reopened" flags, search, phone cards, and on the homeowner's card the comment box, "This isn't fixed" and the too-late text (27D, 27F). New: nothing; every screen has a mock-up base. Back end: `updateRequest`, the transition table, rules for `updates` and `office`, count queries and indexes. At no cost: `modal()` 982 and the ui kit (REQ-002, plus the discard flag, about 0.1 day, counted in the extend line), notifications (REQ-011), the audit helper (REQ-006), the working-days helper (REQ-012).

**Could not verify:** nothing this design depends on. Whether staff names are shown to homeowners is the admin office's choice; both ways are designed above.

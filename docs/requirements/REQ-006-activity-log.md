# REQ-006: Activity log of money and record changes

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-001 Access and households](../epics/EPIC-001-access-and-households.md) |
| Backlog story | [06 Activity log of money and record changes](../backlog/BACKLOG.md#06-activity-log-of-money-and-record-changes) |
| Status | **r6: Approved** by the owner, 2026-12-13 ("Approve all (Recommended)", answering "Approve the 14 R1 REQ revisions (REQ-002 to 016) as drafted with Sol Arch's changes?"). It writes in decisions the owner already made on 2026-12-13 ("Accept all (Recommended)", [R1-BLOCKED-CASES-PROPOSALS](R1-BLOCKED-CASES-PROPOSALS.md) Q1, Q6 (NG-3 part), Q11, Q15, with Sol Arch's changes) and the REQ-006 row of [REQ-046](REQ-046-adjust-or-cancel-a-bill.md) r3.1's follow-ups (approved 2026-12-13). Sol Arch review of r6: done 2026-12-13 ([R1-REQ-REVISIONS-SOL-ARCH-REVIEW](R1-REQ-REVISIONS-SOL-ARCH-REVIEW.md)), changes applied in r6. r5 and earlier: **Approved** by the owner, 2026-11-28 ("Approve all as shown"), with every recommendation accepted. Sol Arch reviewed: supports Option A with changes (applied in r3) |
| Mockup | Screens 6A–6C of the [REQ-005 to REQ-011 mockup](../mockups/req-005-011-mockup.html). Not yet published as an artifact: ready for the main session to publish |
| Architecture | SA-001 §3 ("Audit log: function / trigger only"), §4.4 item 9, §8.2 (no personal data in free text), §8.3; Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-002 (roles). Entries are already written by REQ-002, REQ-003 and REQ-004; this REQ adds the screen and the common format |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft · r2, 2026-11-28: Sol Arch review recorded · r3, 2026-11-28: Sol Arch's changes applied (shared audit helper with allow-list, homeowner actor null, no personal values in before/after, `targetType` and `count`, functions only, Person filter, unknown-code fallback, billing skip / late bill / bill adjusted entries) · r4, 2026-11-28: owner approval recorded; recommendations accepted · **r5, 2026-11-28: answers TC-06 gaps G-1 to G-16** (see [r5 gap answers](#r5-gap-answers-tc-06)): full sentence and type catalogue for every R1 code, one invitation entry per household, payee values kept and instructions as field only, Person filter from an actor list, three more indexes, board lot suggestions from `lots`, date and empty-state copy, filters in memory, no live updates, helper built in S1; plus the S3 BA's request, an "Announcements" type with three sentences (TC-16 G-7). No new owner decision. New scenarios tagged `@r5-new` · 2026-11-28: size re-done with mock-up reuse (REVIEW-sizing-reuse.md, owner approved) · **r6, 2026-12-13 (draft): R1-BLOCKED-CASES-PROPOSALS Q1, Q6 (NG-3), Q11, Q15 and the REQ-046 r3.1 follow-up.** Q1: the read rule is a role list (treasurer, board, admin office); guards are refused, never a bare `isStaff()`; the admin office's view of payment entries is "all" as a working default for the board to confirm. Q15: entries stay plain sentences with no link; REQ-016's trigger writes in its own transaction keyed by the event id, an exception to "same transaction", and updates `auditActors`. Q6: a notification that opens the log hands its Type filter over in memory. Q11: `role.set` gains a "changed" sentence. REQ-046: `billing.bulkAdjusted` target type `bill`; the `billing.lateBill` payload gains `appliedRunIds` and `skippedRunIds`, and its sentence says when corrections were left out. New scenarios tagged `@r6-new`. Sol Arch review 2026-12-13 applied (must-fix 5, 7, 9; ruling (b)) |

## Owner decisions

Approved by the owner on 2026-11-28 ("Approve all as shown"): every recommendation in the right-hand column is accepted. Questions for the HOA board, the treasurer or the DPO under Open questions stay open.

| # | Decision | Approved |
|---|---|---|
| 1 | Option A (one Activity log page with filters), B (a history panel on each record only) or C (a monthly CSV export only) | **A**. Per-record history panels can be added by the payment and household REQs later, reading the same log |
| 2 | Who may read the log | **Treasurer and board (all entries); admin office staff too**. Homeowners and guards never. **(r6, Q1, owner 2026-12-13)** Confirmed: the admin office reads the whole log, household entries included (REQ-003 r7 aligns). Payment entries included as a **working default** ("all"), for the HOA board to confirm (Open questions) |
| 3 | How long entries are kept | **Never deleted by the portal** until the DPO and treasurer set a period (see Open questions) |
| 4 | What the log shows about homeowners | **The lot ("Blk 5 Lot 1"), never the homeowner's name, email or phone**. Staff are shown by name, because who did it is the point |

## Problem

When a homeowner says "I paid in October and you never recorded it", the board needs to see who approved, rejected or changed what, and when. The mock-up's "Recent activity" list is free text written by the browser, has dates but no person or time, and anyone could clear it (SA-001 §4.4 item 9). The real portal already writes structured entries for role changes (REQ-002), household edits and imports (REQ-003) and invitations and removals (REQ-004), but nobody can read them yet.

Who has the problem: the [Board member](../product/PERSONAS.md#board-member) and the [Treasurer](../product/PERSONAS.md#treasurer), when settling a dispute or preparing for an audit.

## Options

### Option A: One Activity log page with filters (recommended)

- **How it works:** a read-only list, newest first, 50 entries per page. Each entry reads as one sentence: who, did what, to which lot or record, with the date and time (Manila). Filters: type (Payments, Billing, Households, Invitations, Roles, Settings, Privacy), lot, person (staff) and date range.
- **Where it lives:** "Activity log" in the staff menu, after Settings. **(r5, G-1)** The board's R1 menu has no Settings, so for the board it comes after Collections: Dashboard, Collections, Activity log (recorded in REQ-002 r4).
- **Cost:** cheap. The entries exist; this is a query, a sentence for each entry type, and rules.
- **Excludes:** homeowners and guards.
- **Honest downside:** one more page; to answer "what happened to this payment" the treasurer filters by lot instead of clicking from the payment.

### Option B: A history panel on each record only

- **How it works:** a payment, a household or a setting shows "History" with the entries about it. No separate page.
- **Cost:** moderate: every screen that owns a record needs its own panel.
- **Honest downside:** no way to see "everything Paolo did on Dec 3" or "every settings change", which is what an audit asks.

### Option C: Monthly CSV export only

- **How it works:** the treasurer downloads the month's entries as a spreadsheet.
- **Cost:** cheap.
- **Honest downside:** disputes are handled by searching a spreadsheet on a laptop; the board on a phone can't.

### Recommendation

**Option A.** It serves the dispute ("filter by Blk 5 Lot 1"), the audit ("filter by Settings") and "everything Paolo did on Dec 3" (filter by person). Option B's panels can come later, reading the same entries, once the payment screens exist (REQ-012).

## Story

As a board member, I want every approval, rejection, void and edit recorded with who did it and when, and a page where I can find them, so that disputes can be settled from the record.

## What is logged in R1

Each REQ that changes money or records writes its own entries from a callable function, through one shared audit helper, in the same server transaction as the change. If the change is saved, its entry is saved; if not, neither is. ~~No entry in R1 is written by a trigger.~~ **(r6, Q15, Sol Arch) One exception:** REQ-016's announcement entries are written by a trigger, which runs after the client's write and can't join its transaction. The trigger runs **its own** transaction, keyed by the event id: see "Entries written by a trigger" below.

| Type | Entry (as shown) | Written by |
|---|---|---|
| Roles | Developer {name} made Carmela Cruz Treasurer (board request {ref}) · …removed the Treasurer role from … | REQ-002 `setRole` |
| Households | {staff} added Blk 8 Lot 2 · {staff} changed the contact mobile of Blk 4 Lot 12 (the entry names the field only, never the old or new number) · {staff} deactivated Blk 7 Lot 1 · {staff} imported 623 households | REQ-003 |
| Invitations | {staff} invited Blk 2 Lot 7 · ~~printed 20 invite slips~~ **(r5, G-3)** {staff} printed an invite slip for Blk 2 Lot 7 (one entry per household, so the lot filter finds it) · removed a person from Blk 2 Lot 7 · A person linked their account to Blk 2 Lot 7 | REQ-004 |
| Settings | {staff} changed monthly dues from ₱1,800.00 to ₱2,000.00 · replaced the payment QR code · changed the payee name **(r5, G-4)** from "Greenfield Homes HOA" to "Greenfield Homes HOA Inc." · **(r5, G-5)** changed the payment instructions (field name only) | REQ-007 (callables `saveDuesSettings`, `replacePaymentQr`) |
| Billing | {staff} generated December 2026 billing: 623 bills, ₱1,121,400.00 · billed Blk 8 Lot 2 for December 2026 (`billing.lateBill`) · chose not to bill Blk 8 Lot 2 for December 2026 (`billing.skip`) · loaded opening balances for 623 households · corrected the December 2026 bill of Blk 5 Lot 1 by −₱200.00 (`bill.adjusted`, REQ-046) | REQ-008, REQ-046 |
| Payments | Blk 5 Lot 1 submitted ₱1,800.00 (ref ending 9554) · {staff} approved ₱1,800.00 from Blk 5 Lot 1 (OR-00093) · rejected … · voided OR-00093 | REQ-010, REQ-012, REQ-014 |
| Privacy | Developer published privacy notice version 2 (material change) | REQ-005 |

A reference number is shown by its last 4 digits only. Rejection and void **reasons** are shown on the payment, not copied into the log, because reasons are free text that may contain personal data (SA-001 §8.2).

### Sentence and type for every R1 code (r5, G-2, G-3, G-7)

This is the copy of record for entry sentences. `{actor}` is "Name (Role)" for staff, "Developer {name}" for the developer, and the lot for a homeowner's own action. Each code belongs to one type, fixed in the audit helper's allow-list. A code not in this table shows the unknown-code sentence.

| Code | Type | Sentence |
|---|---|---|
| `role.set` | Roles | Developer {name} made {person} {role} (board request {ref}) · **(r6, Q11)** Developer {name} changed {person} from {old role} to {new role} (board request {ref}) · Developer {name} removed the {role} role from {person}. Role names as REQ-002 r5: Treasurer, Admin office, Board, Guard |
| `household.created` | Households | {actor} added {lot} |
| `household.updated` | Households | {actor} changed the {field} of {lot} (field label only, for example "owner name", "contact mobile", "contact email", "phase"; never the old or new value of a personal field) |
| `household.relotted` | Households | {actor} changed the lot number of {old lot} to {new lot} (lot labels are not personal data) |
| `household.deactivated` | Households | {actor} deactivated {lot} |
| `household.reactivated` | Households | {actor} reactivated {lot} |
| `import.completed` | Households | {actor} imported {count} households |
| `invite.created` | Invitations | {actor} invited {lot} by email · {actor} printed an invite slip for {lot} (one entry per household) |
| `invite.replaced` | Invitations | {actor} replaced the invitation for {lot} |
| `invite.cancelled` | Invitations | {actor} cancelled the invitation for {lot} |
| `invite.redeemed` | Invitations | A person linked their account to {lot} |
| `member.removed` | Invitations | {actor} removed a person from {lot} |
| `settings.changed` | Settings | {actor} changed monthly dues from {old} to {new} · changed the payee name from "{old}" to "{new}" · changed the account label from "{old}" to "{new}" · changed the payment instructions. One entry per changed field (REQ-007). **(r6, MF-7, REQ-013 r8)** {actor} changed the receipt title from "{old}" to "{new}" · turned the "not a BIR document" line on · turned the "not a BIR document" line off · changed the HOA TIN · changed the HOA address |
| `settings.qrReplaced` | Settings | {actor} replaced the payment QR code · (first upload, `before` null) {actor} set up the payment QR code |
| `billing.run` | Billing | {actor} generated {period} billing: {count} bills, {amount} |
| `billing.lateBill` | Billing | {actor} billed {lot} for {period} · **(r6, REQ-046 SR3-8)** when `skippedRunIds` isn't empty, the sentence adds " · 1 correction left out (would go below ₱0.00)" or " · {n} corrections left out (would go below ₱0.00)" |
| `billing.skip` | Billing | {actor} chose not to bill {lot} for {period} |
| `billing.opening` | Billing | {actor} loaded opening balances for {count} households |
| `billing.startAtZero` | Billing | {actor} started every household at ₱0.00 before {period} |
| `billing.goLive` | Billing | Developer {name} switched billing on for this portal |
| `bill.adjusted` | Billing | {actor} corrected the {period} bill of {lot} by {signed amount} |
| `billing.bulkAdjusted` | Billing | {actor} corrected {count} {period} bills by {signed amount} each. **(r6, REQ-046)** In the helper's allow-list with target type `bill` |
| `payment.submitted` | Payments | {lot} submitted {amount} (ref ending {last 4}) |
| `payment.approved` | Payments | {actor} approved {amount} from {lot} ({OR no.}) |
| `payment.rejected` | Payments | {actor} rejected {amount} from {lot} (ref ending {last 4}) |
| `payment.voided` | Payments | {actor} voided {OR no.} ({amount}, {lot}) |
| `privacy.published` | Privacy | Developer {name} published privacy notice version {label} (material change · minor correction) |
| `announcement.posted` | Announcements | {actor} posted an announcement |
| `announcement.edited` | Announcements | {actor} edited an announcement |
| `announcement.deleted` | Announcements | {actor} deleted an announcement |

**(r5, S3 BA, TC-16 G-7)** The type **Announcements** is added to the Type filter (after Privacy) for REQ-016's codes. Those entries are written by REQ-016's trigger under this REQ's rule for unavoidable triggers (entry id = event id, retry on, nightly missing-entry check); they carry no title or message text. Later REQs add their rows here when they add a code.

**(r6, Q15) Entries are plain sentences.** No entry links to a record, announcements included: a deleted announcement can't be opened, and a link would need an extra read per entry. The reader matches an announcement entry to the Announcements list by its date. Links from entries, if wanted, come later for every type at once.

### Entries written by a trigger (r6, Q15, Sol Arch)

Only REQ-016's announcement codes. The trigger `onDocumentWritten(announcements/{id})`, with retries on, runs its own transaction through the shared audit helper:
- **creates** `auditLog/{eventId}`; a repeat delivery finds it and writes nothing;
- **upserts** `auditActors/{uid}`, with `lastAt` only moving forward, so the person who posted appears in the Person filter;
- for a post, writes REQ-016's `annpost_` notices in the same transaction;
- reads the actor's name and role from `staff/{postedBy | editedBy | deletedBy}` inside that transaction. **(Sol Arch review 2026-12-13, MF-9)** If `staff/{uid}` no longer exists (the role was removed before the trigger ran), the name and role come from `auditActors/{uid}`; if that is missing too, `actorName` is "Former staff member" and `actorRole` null. Missing data never throws: only a transient error (contention, timeout) is rethrown for a retry. The entry's `at`, and `auditActors.lastAt`, are the announcement's `postedAt`, `editedAt` or `deletedAt`, not the time the trigger ran.

The entry is saved shortly after the change, not with it. The nightly missing-entry check stays the backstop.

## Acceptance criteria (Option A)

```gherkin
Feature: Activity log

  Scenario: An approval is recorded with person and time
    Given Carmela Cruz, Treasurer, approves the ₱1,800.00 payment from Blk 5 Lot 1 at 9:14 AM Manila time on Dec 3, 2026
    When a board member opens the Activity log
    Then the newest entry reads "Carmela Cruz (Treasurer) approved ₱1,800.00 from Blk 5 Lot 1 (OR-00093)"
    And it shows "Dec 3, 2026 · 9:14 AM"

  Scenario: A change and its entry are saved together
    Given the approval of a payment fails part-way on the server
    Then the payment is still "Pending approval"
    And no "approved" entry exists for it

  Scenario: No one can edit or delete the log
    Given the treasurer is signed in
    When she opens the Activity log
    Then no entry has an edit or delete control
    And Firestore refuses any create, update or delete of a log entry from any signed-in account, including the treasurer's

  Scenario: Filter by lot to settle a dispute
    Given Blk 5 Lot 1 has 14 entries and the log has 2,300
    When the board member picks Lot "Blk 5 Lot 1"
    Then only the 14 entries about Blk 5 Lot 1 show, newest first
    And the filter reads "Blk 5 Lot 1 · 14 entries"

  Scenario: Filter by type and date
    When the treasurer picks type "Settings" and dates Dec 1 to Dec 31, 2026
    Then only settings changes in December 2026 show

  Scenario: A long log loads in pages
    Given the log has 2,300 entries
    When the treasurer opens the Activity log
    Then the first 50 entries show
    When she presses "Show older entries"
    Then the next 50 show below, and the first 50 stay where they were

  Scenario: Nothing matches the filters
    When the board member filters by a lot with no entries
    Then the list reads "No activity for Blk 9 Lot 3 in this period." with "Clear filters"

  Scenario: The log does not show homeowners' personal data
    Given Blk 5 Lot 1's owner on file is "Carlo Mendoza"
    When the board member reads any entry about Blk 5 Lot 1
    Then it shows "Blk 5 Lot 1" and not "Carlo Mendoza", his email or his mobile
    And a payment's reference shows only its last 4 digits

  Scenario: A homeowner cannot read the log
    Given Maria Santos, a homeowner, is signed in
    When she opens the Activity log's address
    Then she sees "You don't have access to this page"
    And Firestore refuses her read of any log entry

  Scenario: A board member reads but cannot change anything
    Given a board member is signed in
    When they open the Activity log
    Then they see the entries and the filters
    And the page shows "View only. Board members can't change records."

  Scenario: Times show in Manila time
    Given an entry was written at 11:58 PM Manila time on Nov 30, 2026
    When the treasurer opens the log on a laptop set to another time zone
    Then it shows "Nov 30, 2026 · 11:58 PM"

  Scenario: Filter by person for an audit
    Given Paolo Aquino (Admin office) made 6 changes on Dec 3, 2026
    When the board member picks Person "Paolo Aquino" and dates Dec 3 to Dec 3, 2026
    Then only Paolo's 6 entries from Dec 3, 2026 show, newest first

  Scenario: A homeowner's own action names the lot, not the person
    Given Carlo Mendoza submits ₱1,800.00 for Blk 5 Lot 1
    When the treasurer opens the Activity log
    Then the entry reads "Blk 5 Lot 1 submitted ₱1,800.00 (ref ending 9554)"

  Scenario: A contact change does not copy the number into the log
    Given the admin changes the contact mobile of Blk 4 Lot 12
    When the board member reads the entry
    Then it reads "Paolo Aquino (Admin office) changed the contact mobile of Blk 4 Lot 12"
    And neither the old nor the new number appears in the entry

  Scenario: An entry the screen doesn't recognise still shows
    Given an entry was written with a code this version of the screen doesn't know, "fund.closed"
    When the treasurer opens the Activity log
    Then the entry reads "Carmela Cruz (Treasurer) made a change (fund.closed)" with its date and time
    And every other entry still shows

  Scenario: The log fails to load
    Given the log cannot be loaded
    When the treasurer opens the Activity log
    Then she sees "We couldn't load the activity log. Check your connection and try again." with "Try again"
    And the filters she picked are kept
```

### New in r5: answers to TC-06 gaps

```gherkin
Feature: Activity log (r5 answers to TC-06 gaps)

  @r5-new
  Scenario: The board opens the log from its menu (G-1)
    Given a board member is signed in
    Then the menu shows "Dashboard", "Collections" and "Activity log", in that order

  @r5-new
  Scenario Outline: Every R1 code has its own sentence (G-2)
    Given an entry with code "<code>" by Paolo Aquino (Admin office) about Blk 7 Lot 1
    When the treasurer opens the Activity log
    Then it reads "<sentence>"
    And it does not read "made a change"

    Examples:
      | code                  | sentence                                                         |
      | household.reactivated | Paolo Aquino (Admin office) reactivated Blk 7 Lot 1              |
      | invite.replaced       | Paolo Aquino (Admin office) replaced the invitation for Blk 7 Lot 1 |
      | invite.cancelled      | Paolo Aquino (Admin office) cancelled the invitation for Blk 7 Lot 1 |
      | household.updated     | Paolo Aquino (Admin office) changed the owner name of Blk 7 Lot 1 |

  @r5-new
  Scenario: A relotted household (G-2, G-13)
    Given Blk 4 Lot 12 was renumbered to Blk 4 Lot 12-A by Paolo Aquino (Admin office)
    Then the entry reads "Paolo Aquino (Admin office) changed the lot number of Blk 4 Lot 12 to Blk 4 Lot 12-A"
    When the board member picks Lot "Blk 4 Lot 12-A"
    Then the entries written before and after the change both show, each with the lot label it was written with
    And the filter summary reads "Blk 4 Lot 12-A · {n} entries"

  @r5-new
  Scenario: Printing slips writes one entry per household (G-3)
    When Paolo prints invite slips for 20 households
    Then the log has 20 entries, each reading "Paolo Aquino (Admin office) printed an invite slip for {lot}"

  @r5-new
  Scenario: A payee change shows the values; an instructions change shows the field only (G-4, G-5)
    When Carmela changes the payee name from "Greenfield Homes HOA" to "Greenfield Homes HOA Inc." and edits the payment instructions in one save
    Then the log has two entries
    And one reads "Carmela Cruz (Treasurer) changed the payee name from "Greenfield Homes HOA" to "Greenfield Homes HOA Inc.""
    And the other reads "Carmela Cruz (Treasurer) changed the payment instructions", with no instruction text

  @r5-new
  Scenario Outline: Counts and empty results read correctly (G-6)
    When the treasurer filters by <filter> and <result>
    Then the page reads "<text>"

    Examples:
      | filter                         | result           | text                                      |
      | Lot "Blk 5 Lot 1"              | 1 entry matches  | Blk 5 Lot 1 · 1 entry                     |
      | Type "Settings"                | 3 entries match  | 3 entries                                 |
      | Lot "Blk 9 Lot 3" and dates    | nothing matches  | No activity for Blk 9 Lot 3 in this period. |
      | Lot "Blk 9 Lot 3", no dates    | nothing matches  | No activity for Blk 9 Lot 3 yet.          |
      | Type "Roles" and person, no lot | nothing matches | No activity matches these filters.        |

  @r5-new
  Scenario: A former staff member can still be picked for an audit (G-8)
    Given Paolo Aquino's admin office role was removed after he made 6 changes
    When the board member opens the Person filter
    Then "Paolo Aquino" is offered, with "Developer {name}" and every other person who has ever made an entry
    When she picks him
    Then his 6 entries show

  @r5-new
  Scenario: Any combination of filters works (G-9)
    When the treasurer picks a Person, a Type and a Lot together, with or without dates
    Then the matching entries show, newest first
    And no combination is refused

  @r5-new
  Scenario: The board gets lot suggestions without seeing the directory (G-10)
    Given a board member types "Blk 5" in the Lot filter
    Then lots starting "Blk 5" are offered, with no owner names
    When she types "Blk 99 Lot 1", which isn't in the directory, and presses Enter
    Then she sees "Blk 99 Lot 1 isn't in the directory." and the filter isn't applied

  @r5-new
  Scenario: Date range rules (G-11)
    When the treasurer sets From to Dec 10, 2026 and To to Dec 1, 2026
    Then To shows "The From date is after the To date." and the list doesn't change
    When she sets only From to Dec 1, 2026
    Then entries from Dec 1, 2026 to now show
    When she sets only To to Dec 1, 2026
    Then entries up to the end of Dec 1, 2026, Manila time, show
    And neither date can be set after today in Manila

  @r5-new
  Scenario: Filters last for the visit, not a reload (G-14)
    Given the treasurer filtered by Lot "Blk 5 Lot 1"
    When she opens Approvals and comes back to the Activity log
    Then the filter is still applied
    When she reloads the page
    Then the filters are cleared
    And the page address never contains a lot, a household id or a person

  @r5-new
  Scenario: The list does not change by itself (G-16)
    Given the treasurer has the Activity log open
    When another treasurer approves a payment
    Then the open list does not change
    And the new entry shows when she reloads, changes a filter or presses "Try again"
```

### New in r6: R1 blocked cases and REQ-046 r3.1

```gherkin
Feature: Activity log (r6)

  @r6-new
  Scenario: The admin office reads every entry; a guard is refused (Q1)
    Given Paolo Aquino holds the admin office role
    When he opens the Activity log
    Then he sees entries of every type, Households and Payments included
    And a guard's read of any log entry or actor list entry is refused
    And a removed admin whose sign-in token still carries the role is refused

  @r6-new
  Scenario: An announcement entry is a plain sentence (Q15)
    Given Carmela Cruz (Treasurer) posted an announcement and later deleted it
    When the board member opens the Activity log
    Then she sees "Carmela Cruz (Treasurer) posted an announcement" and "Carmela Cruz (Treasurer) deleted an announcement"
    And neither entry is a link

  @r6-new
  Scenario: Someone who has only posted announcements can be picked in the Person filter (Q15)
    Given Lea Ramos (Admin office) has no entries
    When she posts an announcement
    Then "Lea Ramos" is offered in the Person filter
    And picking her shows "Lea Ramos (Admin office) posted an announcement"

  @r6-new
  Scenario: An announcement event delivered twice writes one entry (Q15)
    Given the announcement trigger receives the same event twice
    Then the log has one "posted an announcement" entry for it

  @r6-new
  Scenario: A notification opens the log with its type filter, which a reload clears (Q6, TC-06 NG-3)
    Given a board member has a notice that opens the Activity log filtered to Billing
    When they press it
    Then the Activity log opens with Type "Billing" picked
    And the page address contains no type, lot, household id or person
    When they reload the page
    Then the filters are cleared

  @r6-new
  Scenario: A role change from one role to another (Q11)
    When the developer changes Paolo Aquino from Admin office to Board, citing board request "BR-2026-015"
    Then the entry reads "Developer {name} changed Paolo Aquino from Admin office to Board (board request BR-2026-015)"

  @r6-new
  Scenario: A late bill that left out a correction says so (REQ-046 SR3-8)
    Given December 2026 was bulk-corrected twice, and one run would take Blk 8 Lot 2's late bill below ₱0.00
    When Carmela bills Blk 8 Lot 2 late for December 2026
    Then the entry reads "Carmela Cruz (Treasurer) billed Blk 8 Lot 2 for December 2026 · 1 correction left out (would go below ₱0.00)"
    And the entry holds the ids of the applied and left-out runs, and no note text
```

## Data changes

| What | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Log entry: `action` (code, e.g. `payment.approved`), `type` (filter group), `targetType` (`payment`, `bill`, `household`, `settings`, `invite`, `role`, `privacy`), `targetId`, `actorUid`, `actorName` and `actorRole` (copied at the time for staff and the developer, so a later name change doesn't rewrite history; for a homeowner's action `actorName` is null and `actorRole` is `homeowner`), `householdId` and `lotLabel` (or null), `before`, `after`, `amountCentavos` (or null), `count` (bulk actions such as an import or a billing run, or null), `refLast4` (or null), `requestRef` (or null), `at` (server time) | `auditLog/{id}` (SA-001 §3, §8.3) | No client writes at all. Ids, codes and amounts only; no free text, no homeowner names, contacts or full reference numbers. **`before` / `after` hold only non-personal values**: statuses, amounts, HOA settings values (dues, payee name) and field names. A contact edit is `{field: 'contactMobile'}` with no old or new number | **Functions only, through the shared audit helper `functions/src/audit/audit.js`, in the same transaction as the change.** **(r6, Q15)** Exception: REQ-016's announcement trigger, which runs the helper in its own transaction with entry id = event id. The helper has an allow-list of fields per action code and refuses unknown codes and unlisted fields (unit-tested). No function writes `auditLog` any other way. **(r6, REQ-046 SR3-8)** `billing.lateBill` allows `appliedRunIds` and `skippedRunIds` (bulk run ids only, never a note) | Treasurer, board, admin office (decision 2); guards and homeowners refused |
| Indexes | `firestore.indexes.json` | (`at` desc); (`householdId`, `at` desc); (`type`, `at` desc); (`householdId`, `type`, `at` desc); (`actorUid`, `at` desc). **(r5, G-9)** plus (`actorUid`, `type`, `at` desc); (`actorUid`, `householdId`, `at` desc); (`actorUid`, `householdId`, `type`, `at` desc), so every filter combination is served and none is refused. "{n} entries" uses a `count()` aggregation | — | — |
| **(r5, G-8)** Actor list for the Person filter | `auditActors/{uid}` `{name, role, lastAt}` | Upserted by the audit helper **in the same transaction** as each staff or developer entry (homeowner actions are not listed), **(r6, Q15)** including the announcement trigger's own transaction; `lastAt` only moves forward. Kept when a role is removed, so former staff can still be picked. No client writes | Audit helper | Treasurer, board, admin office; guards and homeowners refused |
| **(r5, G-5)** Free text in `before` / `after` | — | Payee name and account label are short HOA values and are stored (REQ-007). **Payment instructions are stored as the field name only**, because they are up to 500 characters of free text that could name a person or a number. **(r6, MF-7, REQ-013 r8)** Receipt settings: `receiptTitle` and `printNotBirNotice` are stored with their values; `hoaTin` and `hoaAddress` are stored as the **field name only**, like payment instructions. Without these four the helper refuses every receipt save | Audit helper allow-list | — |

The screen builds each sentence from the codes, so wording can change without rewriting entries. An entry whose code the screen doesn't know reads "{actor} made a change ({code})". **Fit to S1:** the functions approved in REQ-002 to REQ-004 (`role.set`, `household.*`, `import.completed`, `invite.*`, `member.removed`) move onto the shared helper; REQ-002's `role.set` gains `actorName` and `requestRef`, and REQ-003's contact edits drop the old and new values. **Rules:** deny every client write; read for `isStaff()` (the claim **and** `staff/{uid}`, L-004) with role treasurer, board or admin office; rules tests include a removed treasurer whose token is still valid. **(r6, Q1, Sol Arch)** The read rule for `auditLog` and `auditActors` is a **role list** (treasurer, board, admin), never a bare `isStaff()`: a guard holds a staff claim too and is refused. There is no filter by entry type, so every office query works without one. Rules tests add a guard and a removed admin whose token is still valid. SA-001 follow-up (Sol Arch): name these readers in §4.2 and §8.2.

**What "nobody can edit" means.** No app user, including the treasurer, can change an entry: rules deny it and no function edits one. People with owner access to the Firebase project (the developer) could still change data through the console or the Admin SDK. That is true of any database. It is made visible, not prevented, by point-in-time recovery and daily backups (SA-001 §7) and by keeping production owner access to as few people as possible (ADR-005). The board should know this rather than be told "nobody can ever change it".

## UX/UI notes

- **Unknown codes:** an entry written by a newer function shows "{actor} made a change ({code})" rather than breaking the list.
- **Accessibility:** a list of entries, each a short sentence with the date and time as text (not only an icon); filters are labelled selects and date inputs; "Show older entries" is a real button, focus stays on the first new entry after loading; contrast 4.5:1.
- **Consistency:** "Activity log" (not "audit trail" on screen). Lot written "Blk 5 Lot 1", money "₱1,800.00", dates "Dec 3, 2026", time "9:14 AM", as everywhere else. Staff shown as "Name (Role)".
- **Mobile-first:** entries are already one sentence each, so the list works at 375 px with no table. Filters collapse into a "Filter" button that opens a panel.
- **States:** loading (skeleton rows); empty log ("No activity yet. Changes to money and records will appear here."); empty filter (above); error (above); partial (older pages load on demand).
- **Live filtering:** the lot filter is a search box, debounced, that offers matching lots; it doesn't reload the page on every key. **(r5, G-10)** Suggestions come from `lots` (lot key and household id only), which the board may read (REQ-003 r5). A typed lot is normalised with REQ-003's rules and looked up; if it isn't there: "{lot} isn't in the directory." The lot filter matches on `householdId`, so a renumbered lot (G-13) shows its entries under both labels when the current label is picked; the old label is no longer in `lots`.
- **(r5, G-11) Dates:** From and To are whole days in Manila time, both inclusive; either may be left empty; neither may be after today (the date picker's maximum, and a typed later date shows "Pick a date up to today."); From after To shows the message under To and the filter isn't applied.
- **(r5, G-14) Filters** are held in the page's memory for the visit, so moving to another page and back keeps them; a reload clears them. They never go in the page address (SA-001 §8.2), so a lot or household id never appears in a URL from this page. **(r6, Q6, TC-06 NG-3)** A notification that opens the log (route `activityLog` with a type, REQ-002, REQ-007, REQ-011, REQ-046; Sol Arch ruling (b)) hands its Type over through the in-app router, in memory. The log opens with that type picked; a reload clears it; nothing goes in the address.
- **(r5, G-16) No live updates:** the list is read when opened, when a filter changes, on "Show older entries" and on "Try again". It does not listen for new entries, so nothing moves under the reader.
- **(r5, G-15) Staff dashboard:** the mock-up's "Recent activity" card is **not** built in R1. It returns with story 25 (R2), reading this log.
- **Safe actions:** none: the page is read-only.
- **Roles:** treasurer, board, admin office (decision 2). The menu item is hidden for others, and rules refuse the read (a hidden menu is not protection). **(r6)** Guards are refused by the rule's role list.
- **(r6, Q15) Entries are not links.** Every entry, announcements included, is a plain sentence.

## Copy of record

| Where | Text |
|---|---|
| Menu item and page heading | Activity log |
| Page sub-heading | Every change to money and records, with who made it and when. Entries can't be edited or deleted. |
| Filters | Type · Lot · Person · From · To · Clear filters |
| Unknown entry | {actor} made a change ({code}) |
| Type options | All · Payments · Billing · Households · Invitations · Roles · Settings · Privacy · **(r5)** Announcements |
| Filter summary | {lot} · {n} entries **(r5, G-6)** (1: "{lot} · 1 entry"; no lot picked: "{n} entries" / "1 entry"; 0: the empty-filter text instead) |
| Empty filter, lot without dates **(r5, G-6)** | No activity for {lot} yet. |
| Empty filter, no lot **(r5, G-6)** | No activity matches these filters. |
| Lot not found **(r5, G-10)** | {lot} isn't in the directory. |
| Dates **(r5, G-11)** | The From date is after the To date. · Pick a date up to today. |
| Entry time | {Mon D, YYYY} · {h:mm AM} |
| Load more | Show older entries (in flight: Loading…) |
| Empty log | No activity yet. Changes to money and records will appear here. |
| Empty filter | No activity for {lot} in this period. |
| Board note | View only. Board members can't change records. |
| Error | We couldn't load the activity log. Check your connection and try again. · Try again |
| Entry sentences | See "What is logged in R1" above and **(r5)** "Sentence and type for every R1 code", which wins where they differ |

## r5 gap answers (TC-06)

Answers to QA's gaps in [TC-06](../test-cases/TC-06-activity-log-v1.md). None needed a new owner decision. Log: [GAP-ANSWERS-TC-05-11](../test-cases/GAP-ANSWERS-TC-05-11.md).

| Gap | Answer | Where |
|---|---|---|
| G-1 Board's menu | Board R1 menu: Dashboard, Collections, Activity log (follows decision 2 and REQ-008's read-only card); REQ-002 r4 | Option A; scenario G-1 |
| G-2 Missing sentences | Every R1 code has a sentence and a type | "Sentence and type for every R1 code"; outline G-2 |
| G-3 "printed 20 invite slips" | One `invite.created` per household with its channel; the bulk example is withdrawn | What is logged; scenario G-3 |
| G-4 Payee values | REQ-007 wins: payee name (HOA data, Sol Arch answer 1) stored and shown with old and new values | What is logged; scenario G-4/G-5 |
| G-5 Instructions in `before`/`after` | Field name only; free text never enters the log | Data changes; scenario G-4/G-5 |
| G-6 Singular and empty copy | "1 entry"; three empty texts by filter | Copy; outline G-6 |
| G-7 Type groups | Fixed per code in the table (member and redemption codes: Invitations; import: Households; opening, start-at-zero, corrections, go-live: Billing) | Sentence table |
| G-8 Person options | `auditActors/{uid}`, kept by the helper, includes former staff and the developer. *Sol Arch to confirm* | Data changes; scenario G-8 |
| G-9 Missing index combinations | Three indexes added; no combination refused | Data changes; scenario G-9 |
| G-10 Board lot suggestions | From `lots` (no names), now readable by the board (REQ-003 r5); a typed lot is looked up and refused if missing | UX; copy; scenario G-10 |
| G-11 Date rules | Manila whole days, inclusive; one end allowed; no date after today; From after To message | UX; copy; scenario G-11 |
| G-12 Old-shape S1 entries | **None will exist:** the shared audit helper is built in S1 with the first function that writes an entry (`setRole`), not with this screen in S2 (Sol Arch's 0.5-day share of REQ-006 moves into S1). Staging data written before that is reset before S2 testing. The screen renders only the r3 shape, plus the unknown-code fallback. *For the release plan* | This table |
| G-13 Relotted household | Filter is by household id, so both labels' entries show under the current label; each entry keeps its own label; summary uses the current label | UX; scenario G-2/G-13 |
| G-14 Filters and the address | In memory for the visit, cleared on reload, never in the address | UX; scenario G-14 |
| G-15 Dashboard "Recent activity" | Not built in R1; returns with story 25 | UX |
| G-16 Live updates | None; read on open, filter change, paging and retry | UX; scenario G-16 |

## Out of scope

- History panels on individual records (Option B), until the payment screens exist.
- CSV or PDF export of the log (could join story 35, standard reports).
- The admin dashboard's "Recent activity" card (story 25, R2). It will read the same log.
- Logging every read (who looked at which household). Only ID-photo views are logged by read, in R4 (SA-001 §8.2).
- Deleting old entries (decision 3).

## Open questions

| Question | Who decides |
|---|---|
| Is Cloud Audit Logs *Data Access* logging (records console and Admin SDK writes) worth its cost? Not priced (Sol Arch: Uncertain) | Owner, later |
| How long must the HOA keep these records? Financial records are often kept for years; the period should come from the treasurer's accountant and the DPO | Treasurer and DPO |
| Should the admin office see payment entries, or only household and invitation entries? (Recommended: all; they're ids and amounts.) **(r6, Q1)** Working default: **all**, built and tested that way; the office already reads amounts on statements (REQ-009). Narrowing it later would need a type filter in the rule and on every office query | HOA board, to confirm |

## Sol Arch review

Questions for Sol Arch (from the BA, r1):

1. Confirm the shared `auditLog` field list above against what REQ-002 to REQ-004 already write, and the four indexes.
2. For client writes checked by rules (for example settings, REQ-007), the entry has to come from a trigger, which runs after the write rather than in the same transaction. Is "written by a trigger, retried until it succeeds" acceptable there, and how is a missing entry detected?
3. Rules: deny all writes; read for `isStaff()` with role treasurer, board or admin.

**BA size estimate (Sol Arch to confirm):** S, about 1.5–2 person-days with Claude Code: the page, sentence builder for each code, filters and indexes, rules tests, and a Playwright journey.

### Sol Arch findings (2026-11-28, draft)

*Sol Arch, 2026-11-28, draft.* Reviewed against SA-001 r3 §3, §4.4 item 9, §8.2 and §8.3, and against the `auditLog` entries already specified in approved REQ-002 (`role.set`), REQ-003 (`household.*`, `import.completed`) and REQ-004 (`invite.*`, `member.removed`). Baselines: `docs/sa-001-architecture` at `e28d9bc`, `docs/req-005-045` (uncommitted).

**Verdict: Supports Option A, with changes.** The page itself is cheap. The real work is one shared `audit()` helper that every function uses, so that the entries REQ-002 to REQ-004 already write and the ones S2 adds share one format, and no personal data gets in by accident.

#### Options

| Option | Feasible? | Cost (BA) | Sol Arch |
|---|---|---|---|
| A: one page with filters | Yes | Cheap | **Agree**, plus about 0.5 day to fit the shared helper to REQ-002 to REQ-004 |
| B: history panel per record | Yes | Moderate | Agree. Later, reading the same entries by `targetId` |
| C: monthly CSV only | Yes | Cheap | Agree with the downside |

#### Answers to the BA's questions

1. **Shared field list: confirmed, with these corrections.**
   - `actorName` / `actorRole` are copied **for staff and the developer only**. For a homeowner action (`payment.submitted`, `invite.redeemed`) they are `null` and `actorRole` is `homeowner`. The sentence then reads "Blk 5 Lot 1 submitted…", as the REQ's own examples already do. REQ-002's `role.set` entry gains `actorName` and `requestRef` (the developer is the actor).
   - **`before` / `after` hold only non-personal values:** statuses, amounts, settings values such as dues or the payee name (HOA data), and *field names*. For a household contact edit (REQ-003), the entry is `{field: 'contactMobile'}` with **no old or new number**. Otherwise the log would copy contacts that are kept apart in `householdContacts` for privacy, and would keep them for ever (decision 3). Add this to the Data changes rule.
   - Add `targetType` (`payment`, `bill`, `household`, `settings`, `invite`, `role`, `privacy`) so Option B's panels can query by target later. Add `count` for bulk actions (an import, a billing run).
   - **One helper, `functions/src/audit/audit.js`**, with an allow-list of fields per action code. It refuses unknown codes and unlisted fields, and is unit-tested (CS-1, CS-8, CS-14). A function cannot write `auditLog` any other way.
   - **Indexes: the four are right.** Each supports a date range on `at` with the equality filters. "{n} entries" uses a `count()` aggregation, which costs one read per batch of up to 1,000 index entries ([aggregation queries](https://firebase.google.com/docs/firestore/query-data/aggregation-queries)). Trivial.
2. **Don't use triggers for audit in S2. Make the audited writes callables.** A trigger runs after the write, so "saved together" stops being true. It also needs retries, an idempotent entry id and a missing-entry check. The only client-write-plus-trigger case in S2 is REQ-007 settings, and its review moves those writes to callables (`saveDuesSettings`, `replacePaymentQr`), so every S2 entry is written in the same transaction as its change. **Rule for later REQs:** if a trigger is ever unavoidable, the entry id is the event id, retry is turned on, and a nightly check compares the record's `updatedAt` with its latest entry. Record this as a CODING-STANDARDS rule (follow-up).
3. **Rules: agree.** Deny every client write. Read is allowed for `isStaff()` (the claim **and** `staff/{uid}`, L-004) with role `treasurer`, `board` or `admin`. Guards and homeowners are denied. Rules tests cover each role, including a removed treasurer whose token is still valid.

#### Required changes (for the BA to apply)

> **BA note (r3):** all five are applied above: 1 in Data changes; 2 in "What is logged in R1" (with `bill.adjusted` from REQ-046, which the owner added to S2); 3 by **adding** the Person filter and its index, with a scenario; 4 as a scenario, a UX note and copy; 5 by adding Privacy to Option A's filter list. The CODING-STANDARDS rule for unavoidable triggers is a Sol Arch follow-up. None conflicts with an approved decision.

1. **Data changes:** apply the field corrections above (homeowner actor is null; `before`/`after` exclude personal values; add `targetType` and `count`). Change "Written by" to "functions only, through the shared audit helper, in the same transaction". Remove "and triggers".
2. **"What is logged in R1":** the Settings row should come from callables (REQ-007 review). The Households row "changed the contact mobile of Blk 4 Lot 12" is correct, but it must not carry the number (state this). Add Billing `billing.skip` and `billing.lateBill` (REQ-008) and, if the correction story is added, `bill.adjusted`.
3. **Filters:** the Option B downside mentions "everything Paolo did on Dec 3", but Option A has no person filter. Either add a "Person (staff)" filter (index `actorUid, at desc`, cheap) or list it under Out of scope. BA to choose; I recommend adding it, because audits ask exactly that.
4. **Unknown codes:** add a scenario or a UX note. An entry whose code the screen doesn't know (written by a newer function) shows "{actor} made a change ({code})" rather than breaking the list.
5. **Type filter copy:** the type list includes "Privacy", but Option A's description omits it. Align the two.

#### Risks not covered

- **Personal data creeping into a permanent log (RA 10173).** Decision 3 keeps entries for ever, so anything personal that gets in stays. The helper's allow-list is the control. Maps to proportionality and retention limitation; the DPO must confirm the retention period.
- **Admin-console edits.** The BA's "What 'nobody can edit' means" is honest and right. Optionally, Cloud Audit Logs *Data Access* logging for Firestore would record console and Admin SDK writes. Whether it is worth its cost at this scale is **Uncertain** (not priced). It is an owner choice, not part of this REQ.
- **Stale actor names:** handled. Names are copied at write time.
- **Scale and cost:** about 2,000–3,000 entries a month (bills, payments, approvals), so about 30K a year. Storage is trivial; each page read is 50 reads.
- **Repeat-trigger safety, deletes, concurrency:** not applicable. The page is read-only and entries are written inside each owner's transaction.
- **Observability:** an error from the audit helper fails the whole transaction, so it surfaces as that function's error rate (SA-001 §8.3).

#### Size

**2–2.5 person-days with Claude Code (BA: 1.5–2).** The extra 0.5 is the shared helper with its allow-list, fitted to the REQ-002 to REQ-004 functions, with unit tests.

#### Size with mock-up reuse (2026-11-28, replaces the size above)

**1.75–2.25 person-days with Claude Code** (was 2–2.5). Re-sized under the owner's rule to reuse what is already in the repo (L-006), in [REVIEW-sizing-reuse.md](../architecture/REVIEW-sizing-reuse.md), approved by the owner on 2026-11-28 ("APPROVED — FINAL: sizing reuse review, merge it").

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.25 · 0 · 0–0.25 · 1.25 · 0.25–0.5
- **Reuses:** Port: the "Recent activity" list in `aDashOps()` 734 and the `.tbl` table. New: filters (drawn 590–592). BE: the log helper and its allow-list

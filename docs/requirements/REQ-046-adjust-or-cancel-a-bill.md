# REQ-046: Adjust or cancel a bill

| | |
|---|---|
| Raised by | Owner decision REQ-008 #5: "YES add the 'Adjust or cancel a bill' story to S2" ("Approve all as shown", 2026-11-28) |
| Epic | [EPIC-002 Billing and statement](../epics/EPIC-002-billing-and-statement.md) |
| Backlog story | New: not in the backlog's numbered list. Raised as a gap in REQ-008 (decision 5) and RELEASE-PLAN ("No story to correct or cancel a wrong bill") |
| Status | **Draft for owner review**. Added to S2 by owner decision (REQ-008 #5, 2026-11-28). Sol Arch full review not yet done. |
| Mockup | Not yet made. Screens needed: 46A correct one bill, 46B bulk correction preview and progress, 46C homeowner statement line, plus the refused states. To be added to the [REQ-005 to REQ-011 mockup](../mockups/req-005-011-mockup.html) before approval |
| Architecture | Sol Arch's view in [REQ-008 review](REQ-008-monthly-billing-run.md#view-on-the-bas-proposed-gap-correct-or-cancel-a-bill-for-s2): adjustment lines, never edits; RELEASE-PLAN conflict C1 (a minus line in the month it is made); SA-001 §4.4 item 1 (totals kept by functions), R-11; Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-008 (bills, billing worker), REQ-009 (statement and ledger, credit), REQ-006 (activity log). Also uses REQ-011 (notifications) |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft, from the owner's decision and Sol Arch's design constraints |

## Owner decisions

**Not yet approved.** The right-hand column is the BA's recommendation. The approach (adjustment lines in the month they're made, never edits, bulk by period included) is already decided by the owner (REQ-008 #5).

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (one bill or a whole period, as adjustment lines), B (one bill at a time only) or C (no screen; the developer runs an audited script on the treasurer's written request) | **A**, as the owner already chose bulk by period |
| 2 | May a correction **raise** a bill (under-billed), or only lower or cancel it? | **Both.** A rate entered too low is as likely as too high. The same limit (₱100,000.00 per correction) applies |
| 3 | Reasons the treasurer picks from (the homeowner sees the reason's wording, never the note) | **Wrong rate · Billed in error · Waived by the board · Other**. A note is required for "Other" and "Waived by the board" (the resolution reference) |
| 4 | Who may correct | **Treasurer only**. Admin office and board see corrections read-only |
| 5 | Undoing a mistaken correction | **A second correction the other way**, with reason "Other" and a note. Nothing is ever deleted |

## Problem

Bills are created by the billing run (REQ-008) with a fixed id per household and period, so a wrong bill can't be re-run, edited or deleted. A wrong rate billed to 623 households, or a lot billed that shouldn't have been, would otherwise stay wrong. The only fix would be a developer editing the database by hand, which bypasses the activity log (REQ-006) and breaks the promise that no one edits records.

Who has the problem: the [Treasurer](../product/PERSONAS.md#treasurer), who must fix the mistake, and every [Homeowner](../product/PERSONAS.md#homeowner) whose balance shows money they don't owe, which is exactly the enquiry the statement is meant to remove.

**How often:** rarely, perhaps a few times a year for single bills, and hopefully never for a whole period. When it happens it is urgent, because it is visible on every affected statement at once.

**What "correct" means here:** the original bill stays as it was. A correction is a separate line, dated in the month it is made, that adds to or takes away from the bill. "Cancel" is a correction of minus the bill's full due amount. A closed month (REQ-024) is never touched, which is the same rule as voids (conflict C1).

## Options

### Option A: Correct one bill or a whole period, as adjustment lines (recommended)

- **How it works:** on a household's statement, staff press "Correct this bill" on a period, enter the amount of the correction (or press "Cancel this bill"), pick a reason and confirm. For a wrong rate across a period, Collections → Monthly billing shows "Correct every {period} bill" with an amount per bill, a preview ("623 bills, −₱200.00 each, −₱124,600.00 in total") and progress, like the billing run.
- **Where it lives:** Statement (staff view of a household, REQ-009) for one bill; the Monthly billing card for a period.
- **Cost:** moderate. Single correction 2.5–3.5 days; bulk +1 day (Sol Arch's sizing, REQ-008 review).
- **Excludes:** homeowners and the admin office (read-only).
- **Honest downside:** the statement shows the original amount and the correction, not one clean figure. It is more honest, but a little more to read.

### Option B: One bill at a time only

- **How it works:** the single-bill part of A.
- **Cost:** 2.5–3.5 days.
- **Honest downside:** a wrong rate across 623 households means 623 separate corrections by a volunteer. The owner has already ruled this out by approving bulk.

### Option C: No screen; the developer runs an audited script on written request

- **Cost:** about 1 day (a script writing the same adjustment lines and log entries).
- **Honest downside:** the treasurer waits for the developer while homeowners see wrong balances, and it depends on one person.

### Recommendation

**Option A.** It is what the owner approved, and the bulk path covers the case that matters most: a wrong rate on every bill of one period. It reuses the billing worker, so its safety (one transaction per household, resumable, never twice) is already designed.

## Stories

**46a.** As a treasurer, I want to correct or cancel one household's bill with a reason, so that its statement shows what it really owes without anyone editing records.

**46b.** As a treasurer, I want to correct every bill of one period by the same amount in one step, so that a wrong rate is fixed for all households at once.

## Acceptance criteria (Option A)

```gherkin
Feature: Correcting a bill

  Background:
    Given Carmela Cruz holds the treasurer role
    And today is Dec 8, 2026 in Manila
    And Blk 5 Lot 1 was billed ₱1,800.00 for December 2026, due Dec 31, 2026

  Scenario: Lower one bill
    When Carmela opens Blk 5 Lot 1's statement and presses "Correct this bill" on December 2026
    And she enters -200, picks "Wrong rate" and presses "Save correction"
    Then she sees "Correct Blk 5 Lot 1's December 2026 bill by −₱200.00? It will be ₱1,600.00." and confirms
    Then the statement shows December 2026 billed ₱1,800.00 with "Corrected: −₱200.00 (Wrong rate)"
    And the balance is ₱200.00 lower
    And the original ₱1,800.00 is unchanged

  Scenario: Cancel one bill
    When Carmela presses "Cancel this bill" on December 2026, picks "Billed in error" and confirms "Cancel Blk 5 Lot 1's December 2026 bill of ₱1,800.00?"
    Then December 2026 shows "Corrected: −₱1,800.00 (Billed in error)" and reads "Paid" with ₱0.00 left
    And the bill still exists and is listed

  Scenario: Raise a bill that was under-billed (decision 2)
    When Carmela corrects December 2026 by 200 with reason "Wrong rate"
    Then December 2026 shows "Corrected: +₱200.00 (Wrong rate)" and ₱2,000.00 is due

  Scenario: A correction on a bill already paid becomes credit
    Given December 2026 is fully paid by an approved ₱1,800.00 payment
    When Carmela corrects it by −₱200.00
    Then the summary reads "₱200.00 credit"
    And the credit pays the next bill, oldest first (REQ-009 decision 2)

  Scenario: A correction can't take a bill below zero
    Given December 2026 was already corrected by −₱1,000.00
    When Carmela enters -1000
    Then she sees "That would take the bill below ₱0.00. The most you can take off is ₱800.00."
    And nothing is saved
    And the function refuses the same if sent directly

  Scenario: Missing or invalid amount and reason
    When Carmela leaves the amount empty, enters 0, or enters "200.555"
    Then she sees "Enter the correction in pesos, not ₱0, with at most 2 decimal places. Use a minus sign to lower the bill."
    When she enters 150000
    Then she sees "A correction can't be more than ₱100,000.00."
    When she picks "Other" or "Waived by the board" and leaves the note empty
    Then she sees "Add a note explaining the correction."
    And everything she typed is kept

  Scenario: Pressing Save twice saves one correction
    When Carmela presses "Save correction" twice quickly
    Then exactly one correction exists
    And the button reads "Saving…" and is disabled until the save finishes

  Scenario: The bill changed while the dialog was open
    Given a second treasurer corrected the same bill after Carmela opened the dialog
    When Carmela presses "Save correction"
    Then she sees "This bill was changed since you opened it. Reload to see the latest, then correct it again."
    And her correction is not saved

  Scenario: Undo a mistaken correction (decision 5)
    Given December 2026 was corrected by −₱200.00 by mistake
    When Carmela corrects it by 200 with reason "Other" and note "Reverses the correction of Dec 8"
    Then the statement shows both corrections and ₱1,800.00 is due
    And neither correction is deleted

  Scenario: The homeowner is told
    When the December 2026 bill of Blk 5 Lot 1 is corrected by −₱200.00
    Then each linked person of Blk 5 Lot 1 gets the notification "Your December 2026 bill was corrected: −₱200.00."
    And their statement shows the reason "Wrong rate" but not the treasurer's note

  Scenario: Corrections are logged and dated in the month they are made
    Given the December 2026 bill is corrected on Jan 4, 2027
    Then the activity log records "Carmela Cruz (Treasurer) corrected the December 2026 bill of Blk 5 Lot 1 by −₱200.00"
    And the correction counts in January 2027's collections totals, not December 2026's
    And a closed December 2026 (REQ-024) is not changed

  Scenario: Correcting an opening balance
    Given Blk 3 Lot 9's "Balance before December 2026" is ₱9,000.00
    When Carmela corrects it by −₱1,800.00 with reason "Billed in error" and a note
    Then the opening line shows "Corrected: −₱1,800.00 (Billed in error)"

  Scenario: Only the treasurer can correct
    Given Paolo Aquino holds the admin office role
    When he opens Blk 5 Lot 1's statement
    Then he sees the corrections but no "Correct this bill" or "Cancel this bill"
    And the correction function refuses a request from his account
    And Firestore refuses any correction or bill written from any browser

  Scenario: A homeowner cannot correct
    Given Carlo is linked to Blk 5 Lot 1
    Then his statement has no correction controls
    And the correction function refuses a request from his account

  Scenario: The correction fails to save
    Given the connection drops while saving
    Then Carmela sees "We couldn't save the correction. Nothing was changed. Try again."
    And the amount, reason and note she entered are kept

Feature: Correcting every bill of a period

  Background:
    Given Carmela Cruz holds the treasurer role
    And December 2026 was billed to 623 households at ₱2,000.00 when the approved rate was ₱1,800.00

  Scenario: Preview, then correct the whole period
    When Carmela presses "Correct every December 2026 bill", enters -200 and picks "Wrong rate"
    Then she sees "Correct 623 December 2026 bills by −₱200.00 each, −₱124,600.00 in total? Each household is told. This can't be undone except by another correction."
    When she presses "Correct bills"
    Then the card reads "Correcting December 2026… 0 of 623" and counts up
    And then "December 2026 corrected: 623 bills, −₱124,600.00. Done Dec 8, 2026 at 10:12 AM by Carmela Cruz."
    And every December 2026 bill shows "Corrected: −₱200.00 (Wrong rate)"

  Scenario: Bills that would go below zero are left out and listed
    Given Blk 5 Lot 1's December 2026 bill was already cancelled
    When the bulk correction of −₱200.00 runs
    Then Blk 5 Lot 1 is not corrected again
    And the result reads "622 bills corrected. 1 left out because it would go below ₱0.00: Blk 5 Lot 1"

  Scenario: An interrupted bulk correction is finished, not repeated
    Given the bulk correction has made no progress for 5 minutes after 300 of 623 bills
    When Carmela presses "Continue correcting"
    Then 323 more bills are corrected
    And each bill has exactly one correction from this run
    And two treasurers pressing "Continue correcting" at once start one worker

  Scenario: Pressing Correct bills twice runs once
    When Carmela presses "Correct bills" twice quickly, or on two devices at once
    Then one bulk correction runs
    And the second press shows "A correction of December 2026 is already running."

  Scenario: The period has changed since the preview opened
    Given a late bill for Blk 8 Lot 2 was added to December 2026 after the preview opened
    When Carmela presses "Correct bills"
    Then she sees "December 2026's bills changed since you opened this preview. Check the new figures."
    And nothing is corrected

  Scenario: Nothing to correct
    Given no period has been billed yet
    Then "Correct every bill" is not shown on the Monthly billing card

  Scenario: The bulk correction is logged once
    When the December 2026 bulk correction finishes
    Then the activity log records "Carmela Cruz (Treasurer) corrected 623 December 2026 bills by −₱200.00 each"
    And each household's log entries show its own correction
```

## Data changes

| What | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Correction line: `billId`, `householdId`, `amountCentavos` (negative lowers; cancel is minus the bill's full due amount), `reasonCode` (`wrongRate`, `billedInError`, `waived`, `other`), `note` (staff-only, required for `waived` and `other`, up to 300 characters), `monthMade` (`YYYY-MM`, Asia/Manila), `runId` (or null), `by`, `at` (server) | `billAdjustments/{id}`. Single: id made by the browser, create-only, so a retry returns the same correction. Bulk: deterministic `adj_{period}_{runNo}_{householdId}` | Never edited or deleted (CS-15). No client writes | `adjustBill`, bulk worker | Treasurer, admin office, board (all fields); household members (all but `note`, through a household-visible summary; Sol Arch to confirm whether the note moves to a staff-only document as REQ-010 does) |
| Bill's corrected total | `bills/{id}.adjustedCentavos` (starts at 0, REQ-008). The original `amountCentavos` never changes. Due = `amount + adjusted`, never below 0 | Changed only in the same transaction as a correction | `adjustBill`, bulk worker | Statement ledger (REQ-009) |
| Household totals | `households/{id}.billedCentavos`, `balanceCentavos` | Same transaction as the correction | Same | Statement, directory |
| Month totals | `monthlyTotals/{monthMade}.adjustedCentavos` | Raised in the same transaction, in the month the correction is **made** (C1). Closed months are never touched | Same | Collections and fund summary (REQ-023, REQ-024) |
| Bulk run record: period, `runNo`, amount per bill, reason, note, bills in scope, `createdCount`, `skipped[]` (lots that would go below 0), `cursor`, `status`, `leaseUntil`, `heartbeatAt`, started by and at, finished at | `billAdjustmentRuns/{period}_{runNo}` | Created by `startBulkAdjustment({period, amountCentavos, reason, note, expectedBillCount})`, treasurer only; refused if another run for the period is `running` or the count changed since the preview. "Stopped" is derived from the heartbeat, as in REQ-008 | `startBulkAdjustment`, `continueBulkAdjustment`, task-queue worker | Billing card |
| Notifications | `notifications` (REQ-011), id `adj_{adjustmentId}_{uid}` | One per linked person per corrected household | Same transaction | Those people |
| Change records | `auditLog` (shared helper, REQ-006) | `bill.adjusted` per correction (amount, reason code, no note); `billing.bulkAdjusted` per run (count, total) | Functions | Treasurer, board, admin office |

**Guards on `adjustBill({adjustmentId, billId, amountCentavos, reason, note, seenUpdatedAt})`** (CS-5), in one transaction: refuse if the bill changed since the screen loaded; refuse if the result would be below ₱0.00; refuse amounts of 0 or more than ₱100,000.00 either way; then write the correction, raise `adjustedCentavos`, update household and month totals, write the notification and the log entry.

## UX/UI notes

- **Accessibility:** the amount field has a visible label and the hint "Use a minus sign to lower the bill", with `inputmode` allowing a minus sign (`text` with a pattern, since some phone number pads have no minus); the result ("It will be ₱1,600.00") is text and announced; reasons are a labelled radio group; errors under each field are announced; the bulk progress is text, announced politely; tap targets 44 × 44 px.
- **Consistency:** "Correction" and "Corrected" on screen, never "adjustment" (add "Correction" to the glossary: a line that changes what a bill asks for, dated when made; the bill itself is never changed). Amounts with a sign, "−₱200.00" and "+₱200.00". The confirm dialog is the app's one confirm dialog; the bulk card reuses the billing run's progress pattern.
- **Mobile-first:** "Correct this bill" sits in each period card's overflow on phones and as a row action on desktop; the dialog is a single column at 375 px.
- **States:** empty (no corrections: nothing extra shows); loading (the dialog's "It will be" line waits for the bill); error (above, typing kept); success (the statement updates; toast "Correction saved."); bulk running, stopped (Continue), completed with any left-out lots; refused states as in the scenarios.
- **Forms:** validate on blur; keep everything typed on any error; the dialog does **not** close on a backdrop click.
- **Safe actions:** every correction is confirmed with its result in words; "Save correction" and "Correct bills" show "Saving…" and are disabled in flight; the server guards are the client-made id (single), the deterministic id and lease (bulk) and `seenUpdatedAt`. Reversible by a correction the other way; nothing is deleted.
- **Stable layout:** the "It will be {amount}" line reserves its space so the buttons don't jump.
- **Roles:** treasurer corrects; admin office and board see corrections read-only; homeowners see the correction and its reason on their statement, never the note. Hidden buttons are not protection: the functions check the role.
- **Privacy:** the note is free text and may name people, so it is staff-only and never copied into the activity log or notifications.

## Copy of record

| Where | Text |
|---|---|
| Period action | Correct this bill · Cancel this bill |
| Dialog heading | Correct {lot}'s {period} bill |
| Fields | Correction (₱) · Reason · Note |
| Amount hint | Use a minus sign to lower the bill. |
| Reasons | Wrong rate · Billed in error · Waived by the board · Other |
| Result line | It will be {amount}. |
| Confirm (correct) | Correct {lot}'s {period} bill by {signed amount}? It will be {amount}. · Save correction (in flight: Saving…) · Go back |
| Confirm (cancel) | Cancel {lot}'s {period} bill of {amount}? · Cancel bill (in flight: Saving…) · Go back |
| Statement line | Corrected: {signed amount} ({reason}) |
| Saved toast | Correction saved. |
| Below zero | That would take the bill below ₱0.00. The most you can take off is {amount}. |
| Amount error | Enter the correction in pesos, not ₱0, with at most 2 decimal places. Use a minus sign to lower the bill. |
| Over limit | A correction can't be more than ₱100,000.00. |
| Note required | Add a note explaining the correction. |
| Stale bill | This bill was changed since you opened it. Reload to see the latest, then correct it again. |
| Save error | We couldn't save the correction. Nothing was changed. Try again. |
| Homeowner notification | Your {period} bill was corrected: {signed amount}. |
| Bulk button | Correct every {period} bill |
| Bulk preview | Correct {n} {period} bills by {signed amount} each, {signed total} in total? Each household is told. This can't be undone except by another correction. · Correct bills (in flight: Saving…) · Cancel |
| Bulk progress | Correcting {period}… {x} of {n} |
| Bulk done | {period} corrected: {n} bills, {signed total}. Done {date} at {time} by {name}. |
| Bulk left out | {n} left out because it would go below ₱0.00: {lots} |
| Bulk stopped | {period} correction stopped at {x} of {n}. Press Continue to finish it. Bills already corrected won't be corrected again. · Continue correcting |
| Bulk already running | A correction of {period} is already running. |
| Bulk stale | {period}'s bills changed since you opened this preview. Check the new figures. |
| Read-only note (admin office, board) | Only the treasurer can correct bills. |

## Out of scope

- Editing or deleting a bill, or re-running a period (never; adjustment lines only).
- Changing a closed month (C1: the correction is dated in the month it is made).
- Late penalties, interest and waivers of them (D2, none in R1).
- Correcting a payment (voids are REQ-014, S3) or "Credit before {first period}" lines.
- One-off charges not tied to a bill (assessments, sticker fees; EPIC-002 open question).
- Bulk corrections of a subset of households (for example one phase): one bill at a time, or a later story if it happens.
- Emailing the correction (story 19, R2).

## Open questions

| Question | Who decides |
|---|---|
| Decisions 1–5 above | Owner |
| Does a waiver need a board resolution reference, and in what format? | HOA board |
| Should corrections show separately in the board financial report (REQ-039) and fund summary (REQ-024), or net against billed? | Treasurer, with the accountant |
| Does the note move to a staff-only document (as REQ-010's `paymentPrivate`), so household members can't read it through rules? | Sol Arch |
| Mockup screens 46A–46C before approval | BA |

## Sol Arch review

*Sol Arch, 2026-11-29. Status: **approved by the owner, 2026-11-29** ("Approve, fix 2 first"), r2 with the two fixes applied: one receivables design shared by REQ-018 and REQ-025, and REQ-025 brought in line with REQ-020's worked-out notice sequence.* Reviewed against SA-001 r6 (Final): §3, §4.2 (`bills`, `monthlyTotals`, household totals), §4.4 items 1, 9 and 12, Flow 4, R-11, R-15. Also ADR-001 to ADR-005, CODING-STANDARDS (CS) 3, 4, 5, 8, 9, 10, 12, 14 and 15, LEARNINGS L-002, L-004, L-006 and L-007, the approved REQ-008, REQ-009, REQ-012 and REQ-014 with their Sol Arch reviews, and the drafts REQ-023 and REQ-024. Baseline: `main` at `280f017`, read in the worktree on branch `docs/sa-review-046-s4`. The app has no code yet. The mock-up `index.html` was read for reuse; it has no bill correction of any kind (grep `adjust|correct|waive|credit` finds only "Advance payment (credit)" at line 1039 and the cancel buttons for bookings and passes).

**Verdict: Supports Option A, with changes.** The design the owner approved (correction lines in the month they're made, never edits, bulk by period) fits Firestore well. Each correction is one server transaction, the same shape as a payment void. My changes:
- the order of the repeat and "changed since you opened it" checks, so a retry after a dropped connection works (the same lesson as REQ-012)
- the treasurer's own household, which the REQ doesn't mention (REQ-012 and REQ-014 both refuse this)
- the note moves to its own staff-only document, because Firestore can't hide one field
- "Cancel this bill" with no ₱100,000.00 limit, so a large opening balance can still be cancelled
- the bulk correction writes the month total once, at the end
- late bills added after a bulk correction, which would otherwise come in at the wrong rate again

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: one bill or a whole period, as correction lines | Yes | Moderate | **Agree.** The bulk part reuses REQ-008's worker, lease and resume pattern, so its safety is already designed and tested there |
| B: one bill at a time only | Yes | 2.5–3.5 days | Agree it is feasible. Ruled out by the owner (REQ-008 decision 5), and 623 hand corrections by a volunteer would be error-prone |
| C: developer script on written request | Yes | About 1 day | Agree with the downside. It also makes the developer a writer of money records in production, which ADR-005 and REQ-014 decision 7 keep to rare, written exceptions |

#### Answers to the BA's points

1. **The note: a separate staff-only document, `billAdjustmentNotes/{adjustmentId}`.** Firestore can't hide one field of a document. Its rules page says "Reads in Rules are performed at the document level" and "It is impossible using security rules alone to prevent users from reading specific fields within a document", and recommends a separate document ([Control access to specific fields](https://firebase.google.com/docs/firestore/security/rules-fields), fetched 2026-11-29). So:
   - `billAdjustments/{id}` holds only what the household may see: `billId`, `householdId`, `period`, `kind`, `amountCentavos`, `reasonCode`, `monthMade`, `runId`, `at`. Read: members of that household, treasurer, admin office.
   - `billAdjustmentNotes/{id}` holds `note`, `by`, `byName` (copied at the time). Read: treasurer and admin office only. Same id as the line.
   - Neither has client writes. This is the same split as REQ-010's `paymentPrivate`.
   - **Board:** REQ-009 keeps the board out of `bills` in R1 ("board not in R1", REQ-009 Data changes). Decision 4 says the board sees corrections read-only. The consistent reading is: the board sees corrections in the activity log (REQ-006) and the bulk runs on the billing card, not on statements. See required change 7.
2. **`monthlyTotals/{monthMade}.adjustedCentavos`: confirmed for single corrections, with three conditions.**
   - `monthMade` is worked out by the function from the server's time in Asia/Manila (`shared/domain/dates.js`, CS-9). The browser never sends it.
   - The transaction reads `monthlyTotals/{monthMade}` and refuses with the save-error copy if `closed` is true. The current month can never be closed normally (REQ-024 decision 5: only after it ends), so this check only matters at midnight on the last day, when `closeMonth` and a correction race. Firestore's server libraries give transactions serializable isolation and lock the documents they read ([Transaction data contention](https://firebase.google.com/docs/firestore/transaction-data-contention), fetched 2026-11-29). So either the close commits first and the correction is refused, or the correction commits first and the close sees it. A closed month can't receive a late write. This is the same check as REQ-014's void (its Data changes, "Monthly totals").
   - **Corrections to an opening balance are not added to `monthlyTotals`.** REQ-008 r5 keeps opening lines out of month totals ("they are not a month's billing"). A correction of pre-portal arrears in January would otherwise make January's billed figure and collection rate (REQ-024) look wrong. The line itself is still listed, and dated in January. Required change 6.
   - **Bulk corrections don't raise the month total once per household.** See answer 3 and "Data and functions for Dev".
   - **Nothing reads `adjustedCentavos` yet.** REQ-023 and REQ-024 are drafts and don't mention it (grep `adjust` in both: 0 hits). SA-001 follow-up 3 and the risk "A field written and never read".
3. **Stale preview: a bill count plus a sum of the corrections so far is enough. No hash is needed.**
   - Bills are never deleted (CS-15, REQ-008). So a period's set of bills can only grow, through late bills (`billHousehold`). If the count is the same, the set is the same.
   - The count alone misses a single correction made between the preview and the start, which can change the "left out" list and the total. So `startBulkAdjustment` also takes `expectedAdjustedSumCentavos`, the `sum()` of `adjustedCentavos` over the period's dues bills. Both figures come from aggregation queries, which cost one read per 1,000 index entries ([Aggregation queries](https://firebase.google.com/docs/firestore/query-data/aggregation-queries), fetched 2026-11-29). A hash of the bill ids would need all 623 bills read at preview and again at start, for no extra protection.
   - **The real guard is per household anyway.** The worker re-checks "not below ₱0.00" inside each household's transaction, and the result lists what was actually left out. The preview is a promise to the treasurer, not the safety.
   - Both queries filter `kind == 'dues'`. Opening-balance bills carry the month before the first billed period as their `period` (REQ-008 Data changes), so a bulk correction of that month would otherwise catch them. Required change 4.
4. **₱100,000.00 per correction, and raising a bill: both confirmed, with one exception.**
   - The limit is a typing-mistake guard, checked in the function (CS-3) and on screen. Raising a bill is the same transaction with a positive amount. Allowing it costs nothing.
   - **Exception: "Cancel this bill" has no limit.** An opening balance can be larger than ₱100,000.00 (for example 60 months at ₱1,800.00 is ₱108,000.00). With the limit, it could never be cancelled. Cancel is a separate request (`cancel: true`), and the function works out minus the bill's current due amount inside the transaction. The browser doesn't send the amount, so a cancel can't go stale either. Required change 3.
   - The limit catches only big mistakes. A raise typed as 18000 instead of 1800 passes it. The confirm line "It will be ₱19,800.00." is the real check. Keep it as written.

#### Data and functions for Dev

**`adjustBill({adjustmentId, billId, amountCentavos | cancel, reasonCode, note, seenAdjustmentCount})`**, a callable function. Bills have no `updatedAt` (REQ-008 Data changes, "Bill" row), and `adjustedCentavos` can return to an earlier value (−200 then +200), so the stale check uses a new counter, `bills.adjustmentCount`. A missing counter counts as 0, so the bills REQ-008 has already created need no back-fill. The checks run **in this order**, inside one transaction. The order is what makes a retry after a dropped connection return the saved correction instead of "changed since you opened it" (REQ-012 review, answer 3):

1. The caller holds the treasurer role (claim **and** `staff/{uid}`, L-004), and `members/{householdId}_{uid}` doesn't exist (owner decision 6, below). Otherwise, refuse.
2. Input: `adjustmentId` is a 20-character auto id and doesn't start with `adj_` (the bulk ids). The amount is a whole number of centavos, not 0, and at most 10,000,000 either way unless `cancel`. `reasonCode` is in the allow-list. The note is 1–300 characters after trimming for `waived` and `other`, and at most 300 otherwise.
3. `billAdjustments/{adjustmentId}` exists: if it was made by the caller for the same bill and amount, return it and write nothing. If not, refuse.
4. The bill exists, and its `kind` is `dues` or `opening`. `openingCredit` is refused (out of scope). `adjustmentCount` doesn't equal `seenAdjustmentCount`: refuse with the stale copy.
5. `monthlyTotals/{monthMade}.closed` is true: refuse with the save-error copy (answer 2).
6. `amount + adjusted + correction` is below 0: refuse with the below-zero copy and the largest amount allowed.
7. Otherwise, write.

| | Documents |
|---|---|
| Reads | `staff/{uid}`, `members/{hh}_{uid}`, `billAdjustments/{id}`, `bills/{billId}`, `households/{hh}`, `monthlyTotals/{monthMade}`, the household's `members` (who to notify) |
| Writes | `billAdjustments/{id}` and `billAdjustmentNotes/{id}` (create only); bill (`adjustedCentavos` and `adjustmentCount` raised); household (`billedCentavos` and `balanceCentavos` changed by the amount; `paidCentavos` untouched); `monthlyTotals/{monthMade}.adjustedCentavos` (dues bills only, merge with increment); one notification per linked person, id `{eventCode}_{adjustmentId}_{uid}` (REQ-011 rule); `auditLog` `bill.adjusted` through the shared helper, with the reason code, never the note (REQ-006) |

That is about 10–12 operations, well inside one transaction. The ledger (REQ-009) needs no change: it already uses `amount + adjusted`, and a reduction on a paid bill becomes credit through the stored `paidCentavos` (REQ-009 decision 2).

**Bulk correction.** It follows REQ-008's billing run, with these differences:

| Piece | Design |
|---|---|
| Who's running | `billAdjustmentPeriods/{period}` `{lastRunNo, runningRunNo}`. `startBulkAdjustment` reads it in its transaction: if `runningRunNo` is set, it refuses with "already running". Otherwise it takes `lastRunNo + 1`. Two presses or two devices give one run |
| Start refuses | another run for the period is running; REQ-008's run for the period isn't `completed`; the count or the sum differs from the preview (answer 3); the amount fails the single-correction checks; the caller isn't a treasurer (L-004) |
| Run record | `billAdjustmentRuns/{period}_{runNo}` as the REQ says, plus `monthMade` fixed at the start and `skipped[]` (at most 623 short entries, a few KB, far below 1 MiB). "Stopped" is worked out from `heartbeatAt`, never stored, as in REQ-008 |
| Worker | Task-queue function. Pages of 100 bills (`period == p`, `kind == 'dues'`, by `householdId`, from `cursor`). One transaction per household: if `adj_{period}_{runNo}_{hh}` exists, skip; if the result would go below 0, add to `skipped[]` and skip; otherwise do steps 6–7 above, **without** the month total. `continueBulkAdjustment` takes the lease in a transaction, as `continueBillingRun` does |
| Month total, once | At the finish, the worker works out `sum(amountCentavos)` over `billAdjustments` where `runId == X`. Then one transaction: `monthlyTotals/{monthMade}.adjustedCentavos` goes up by that sum, the run becomes `completed`, `runningRunNo` is cleared, and `billing.bulkAdjusted` is logged. The "status is running" check makes it happen once. Raising one document 623 times in a few minutes invites contention: Firestore's best-practice page says the maximum update rate of one document "depends highly on the workload" ([Best practices](https://firebase.google.com/docs/firestore/best-practices), fetched 2026-11-29). REQ-008 avoids the same thing by setting `billedCentavos` from a `sum()` at its finish |
| Notifications and log | One notification per linked person per corrected household, plus one `bill.adjusted` entry per household (the REQ's "each household's log entries"), plus one `billing.bulkAdjusted` for the run |

**Rules and indexes.**
- `billAdjustments`: read for members of `resource.data.householdId`, and for `isStaff()` with role `treasurer` or `admin`. `billAdjustmentNotes`: treasurer and admin only. `billAdjustmentRuns` and `billAdjustmentPeriods`: treasurer and board, like `billingRuns`. No client writes to any of them, or to `bills`.
- Indexes: `billAdjustments (householdId, at)` for the statement; `billAdjustments (runId)` for the finish sum; `bills (period, kind, householdId)` for the worker and the preview.
- `shared/domain/corrections.js`, pure and unit-tested: `parseCorrectionInput` (text to centavos without floating point, with the input length capped before a simple pattern such as `^-?\d{1,6}(\.\d{1,2})?$`, no nested quantifiers, S8786), `dueAfter`, `largestReduction`, `bulkPreview`. The screen and the functions both use it.

**Deploy order** (CS-13): rules and indexes; the new codes in REQ-006's audit allow-list and REQ-011's event list; functions; then the screens.

#### Required changes (BA to apply)

1. **Add the treasurer's own household** as owner decision 6, with a scenario: "Given Carmela is linked to Blk 2 Lot 7, When she corrects its December 2026 bill, Then she sees 'You can't correct your own household's bill. Another treasurer must do it.' and nothing is saved." The same rule as REQ-012 decision 3 and REQ-014 decision 4, with the same fallback as REQ-012 decision 7 when only one treasurer exists. A bulk correction still includes the treasurer's own household, because the amount is the same for every bill.
2. **Data changes, guards line:** replace `seenUpdatedAt` with `seenAdjustmentCount` and add `bills.adjustmentCount` (starts at 0 or is missing; raised by every correction). Replace the guard list with the seven ordered steps above. Add: "a repeat of the same request by the same treasurer returns the saved correction and changes nothing." Add a scenario: "Given Carmela's first Save reached the server but her phone lost the reply, When she presses Save correction again, Then she sees 'Correction saved.' and exactly one correction exists."
3. **Cancel:** "Cancel this bill" sends no amount and has no ₱100,000.00 limit. The function takes minus the bill's due amount at that moment. Add a scenario: cancel an opening balance of ₱108,000.00.
4. **Bulk scope:** the bulk correction covers **dues bills only**, never opening balances. Add: which periods it can be used for (I recommend any period whose billing run has completed, picked from a list, latest first), and that it is refused while that period's billing run is still running.
5. **Bulk stale check:** `startBulkAdjustment` takes `expectedBillCount` **and** `expectedAdjustedSumCentavos` (answer 3). The "period has changed" scenario should also cover a single correction made after the preview opened.
6. **Monthly totals row:** add "dues bills only; corrections of opening balances are listed but don't change `monthlyTotals`", and "bulk: raised once, by the run's total, when it finishes". Add `monthMade` to the bulk run record.
7. **Decision 4 and the Roles note:** say where the board sees corrections: the activity log and the billing card's bulk runs, not household statements (REQ-009 keeps the board out of bills in R1).
8. **Data changes, Correction line:** split it into `billAdjustments` (household-visible fields only) and `billAdjustmentNotes` (note, by, by name; treasurer and admin office). This closes the Open question on the note.
9. **"Paid" for a cancelled bill (owner decision 8).** The scenario "Cancel one bill" says the period reads "Paid" with ₱0.00 left. "Paid" tells the homeowner they paid, which they didn't (CS-12). I recommend a status word **"Cancelled"** when a correction brings the due amount to ₱0.00 and nothing was paid against it. That adds one word to REQ-009's approved status list (a REQ-009 revision).
10. **Late bills after a bulk correction (owner decision 9).** REQ-008 bills a late household at the period's original rate (REQ-008 r5, "Late bills"). After a bulk correction for a wrong rate, the late bill would come in at the wrong rate again, and nobody would notice. Two choices:
    - (a) `billHousehold` adds every completed bulk correction of that period to the new bill, in the same transaction, with the run's id `adj_{period}_{runNo}_{hh}`. It is also refused while a bulk correction of the period is running. **This is my recommendation.** It is a change to approved REQ-008, about +0.25 day.
    - (b) The late-bill preview warns "{period} was corrected by {amount} per bill on {date}. Correct this bill too." The treasurer then does it by hand.
11. **Board notification (owner decision 7).** REQ-014 decision 8 notifies every board member of each void, so that one person can't move money alone unseen. A correction lowers what a household owes, so it carries the same risk. I recommend the same: an in-app notification to every board member for each single correction and each bulk run (no note; amount, lot and reason only). About 0 days with REQ-011's helper.
12. **Add a scenario for a role removed while the dialog is open:** "Given Carmela's treasurer role was removed after she opened the dialog, When she presses Save correction, Then it is refused and nothing changes" (L-004).
13. **Copy:** add a refusal for a bulk start while the period's billing run is running: "{period} is still being billed. Correct it after the billing run finishes." Add the self-correction copy from change 1. Add to the note's hint: "Only staff see this note." The homeowner never sees it, so the treasurer should know it is safe to be specific.
14. **Glossary and REQ-006:** add `bill.adjusted` and `billing.bulkAdjusted` to REQ-006's allow-list, with type "Billing", target type `bill`. Add the notification event code to REQ-011's list, with link `dues`.

#### Risks not covered

- **The treasurer lowering their own dues.** Covered by change 1. Without it, this is the easiest way in the whole app for one person to take money: no cash moves, so nothing shows in the bank.
- **A wrong bulk correction.** 623 households are told at once. The preview states the total, and the undo is a second bulk run the other way, with its own `runNo`. It is safe, but it is noisy for homeowners. The preview copy already says "This can't be undone except by another correction". Keep it.
- **Month boundary.** Single corrections are covered by answer 2. A bulk run started on the 31st has `monthMade` fixed at its start, so if it stops and is continued on the 2nd, its lines are still dated in the old month. `closeMonth` (REQ-024) must therefore refuse while a bulk correction dated in that month hasn't finished: "A bill correction dated {month} is still running. Finish it first." SA-001 follow-up 3, for the REQ-024 review.
- **Opening balances and `monthsOwed`.** A correction changes the opening balance's amount but not its stored `monthsOwed` (REQ-008), which R2 aging reads. Uncertain whether R2 needs it re-stated. Raise it in the REQ-018 review.
- **Deactivated households.** Their bills can still be corrected, which is right (a wrong rate applies to them too). They have no linked people (REQ-003 r6 refuses deactivation while anyone is linked), so nobody is notified. That is correct, and it needs no extra code.
- **Privacy.** The note is free text that may name people. It lives only in `billAdjustmentNotes`, never in `auditLog`, notifications or function logs (CS-14). The household-visible line carries no personal data. After a sale, corrections stay with the lot like bills (REQ-009 decision 5).
- **Reconciliation (R-11).** Add to the nightly job: the sum of each bill's lines equals its `adjustedCentavos`; the sum of each month's dues-bill lines equals `monthlyTotals/{m}.adjustedCentavos`. REQ-009's mismatch report already covers the household figure.
- **Observability.** Alert on a bulk run that has been running with a heartbeat older than 10 minutes. Count `adjustBill` refusals by reason, so a stuck stale-check loop shows up.
- **SonarQube.** Write `adjustBill` as small named steps (`assertCanCorrect`, `resolveRepeat`, `assertFresh`, `assertOpenMonth`, `applyCorrection`) to stay at or under 15 cognitive complexity per function (S3776). The bulk worker should share REQ-008's lease and page loop as one helper, not a copy (duplicated lines ≤ 3%). The amount pattern follows S8786. The note is rendered with `lit-html` bindings only. The mock-up builds its dialogs and the staff statement with `innerHTML` (`modal()` line 984, `hoDetail` lines 1383–1386; 5 `innerHTML` lines in `index.html`). Port the markup, not that method (CS-10).

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | In-flight flag on "Save correction", "Cancel bill" and "Correct bills", **plus** the client-made id (single) or the period's running-run check and deterministic ids (bulk) |
| Stale reference | `seenAdjustmentCount` (single); count plus sum (bulk preview); the bill and household re-read in every transaction |
| Deletes | None. Bills, lines, notes and runs are never deleted. A mistaken correction is undone by another correction |
| Field written and never read | `monthlyTotals.adjustedCentavos` has no reader until REQ-023/024 add one (follow-up 3). `adjustmentCount` is read by the stale check. `byName` by the staff statement. `skipped[]` by the bulk result |
| Schema and rules as a pair | Four new collections with no client writes. Rules and indexes deploy before the functions and screens |
| Shared helper | `ledger.js` is unchanged. The worker's lease and page loop become shared with REQ-008: run REQ-008's tests with every change. `billHousehold` changes if decision 9 (a) is chosen |
| Copy | "Correction saved." is true when the function returns. "Each household is told" is true, because notifications are written in the same transaction (in-app only, no email in R1). "Paid" for a cancelled bill is not true: change 9 |
| Existing data | Bills made before this ships have no `adjustmentCount`, which counts as 0. They already have `adjustedCentavos: 0` (REQ-008, TC-08 B8). TC-09 already treats a missing `adjustedCentavos` as 0 |
| Identity | One line per id. The bulk id is fixed per period, run and household |
| Roles | Treasurer only, checked in the function with the `staff` document (L-004). Not your own household (change 1). Rules deny every client write |
| Environments | No difference. Production bills exist only after REQ-008's go-live switch, so a correction can't reach production before then |
| Secrets and PII | The note is staff-only and never logged. Logs hold ids and codes only |
| Network | A retry returns the saved correction (step 3). A dropped bulk run continues from its cursor |
| Scale and cost | A single correction is about 12 operations. A bulk run is about 623 × 8, so about 5,000 writes, a few times a year. Negligible against SA-001 §7 |
| Dependencies | None new |
| Observability | As above |

#### SA-001 follow-ups (recommended; SA-001 is not edited here)

1. **§4.2:** add `billAdjustments`, `billAdjustmentNotes`, `billAdjustmentRuns` and `billAdjustmentPeriods` to the collection list. Add `kind`, `adjustedCentavos` and `adjustmentCount` to BILLS, and `adjustedCentavos` to MONTHLY_TOTALS.
2. **§3, functions table:** add `adjustBill`, `startBulkAdjustment`, `continueBulkAdjustment` and the bulk worker, "Function: money totals and audit in one transaction".
3. **Month close (§4.4 item 12, R-11):** add correction lines to the list of dated money records that go to the month they are made in, and to the nightly reconciliation. Record for the REQ-023 and REQ-024 reviews: `adjustedCentavos` needs a reader (collections and the collection rate), and `closeMonth` refuses while a bulk correction dated in that month is unfinished.
4. **§11.1:** add a risk "Staff lowering their own household's dues", mitigated by the own-household refusal and the board notification (decisions 6 and 7). It belongs next to R-2.
5. **§12:** S2's total moves by the size change below.

#### Size with mock-up reuse (2026-11-29)

**3.75–5 person-days with Claude Code** (was 3.5–4.5, in REVIEW-sizing-reuse.md). Why the size went up: the separate note document, the ordered repeat checks, the month total set once at the end of a bulk run, the own-household check, and decision 9 (a) in `billHousehold` add about 0.25–0.5 day to the back end. The read-only and refused states add about 0.25 day to the extend line at its upper end. If the owner picks decision 9 (b), take 0.25 off the back end and add it to the extend line.

- **Parts** (port UI · extend UI · new UI · back end · tests): 0 · 0.25–0.5 · 0.75–1 · 2–2.5 · 0.75–1
- **Reuses:** Port: nothing. The mock-up has no correction screen, and 46A–46C are not drawn yet. At no cost, from work counted elsewhere: the dialog and confirm pattern (`modal()` 982, `confirmBox()` 989, ui kit, REQ-002); the staff statement (`hoDetail` 1383–1386 and `oDues()` 610–621, ported in REQ-009); the Monthly billing card in `aColl()` 801–802 with its progress and stopped states (REQ-008, mock-up 8B); the reason-chip pattern of the `reject` dialog (1375–1376) as a model for the reason group. Extend: correction lines and controls on REQ-009's period cards and table, the read-only note, the bulk states on REQ-008's card. New: the correction dialog with its live "It will be" line, the cancel confirm, the bulk preview and its result with left-out lots. Back end: `adjustBill`, the bulk start, continue and worker (sharing REQ-008's lease and page loop), `corrections.js`, rules and indexes, and the `billHousehold` change. Tests: rules matrix for the four collections × five roles, concurrency tests (10 parallel calls with one id gives one line; two ids racing below ₱0.00 gives one refusal; two bulk starts give one run; two continues give one worker; a resume corrects each bill once; a negative control, CS-8), and a Playwright journey for single and bulk.

**Could not verify:** whether the Node.js server library can run an aggregation query inside a transaction (the aggregation page doesn't say). The design doesn't depend on it. The bulk stale check runs before the start transaction, and the finish sum runs after every household transaction has finished. The per-document write rate that would cause contention is not published ("depends highly on the workload"). The design avoids the question rather than relying on a number.

#### Cross-review note (Sol Arch, 2026-11-29, after the S4 reviews)

- **`adjustBill` and the bulk correction must also rewrite `households/{id}.openBills`** (approved REQ-015) **and the new `oldestUnpaidDue`** (REQ-018 review), in the same transaction as `adjustedCentavos` and the household totals. They also apply `receivablesDelta` to `totals/receivables` in that transaction (REQ-018 review); that call is sized with the document in REQ-018, not here. A cancelled bill leaves `openBills`. If `oldestUnpaidDue` is not updated, the overdue list (REQ-018), the next notice (REQ-020) and the booking pause (REQ-034) would still treat a cancelled bill as unpaid. This adds about 0.25 day to the back end, so the size above becomes **4–5.25 days**.
- REQ-023 and REQ-024 read `monthlyTotals/{month}.adjustedCentavos` for "billed" in the collection rate, and `closeMonth` refuses while a bulk correction dated in that month is unfinished (REQ-024 review). The treasurer decides whether "billed" includes corrections (REQ-023 review).

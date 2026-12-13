# REQ-008: Monthly billing run and opening balances

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-002 Billing and statement](../epics/EPIC-002-billing-and-statement.md) |
| Backlog story | [08 Monthly billing run](../backlog/BACKLOG.md#08-monthly-billing-run) |
| Status | **r8: Approved** by the owner, 2026-12-13 ("Approve all (Recommended)", answering "Approve the 14 R1 REQ revisions (REQ-002 to 016) as drafted with Sol Arch's changes?"). It writes in the decision the owner already made on 2026-12-13 ("Accept all (Recommended)", [R1-BLOCKED-CASES-PROPOSALS](R1-BLOCKED-CASES-PROPOSALS.md) Q18, with Sol Arch's changes); the owner approves the wording. Sol Arch review of r8: done 2026-12-13 ([R1-REQ-REVISIONS-SOL-ARCH-REVIEW](R1-REQ-REVISIONS-SOL-ARCH-REVIEW.md)), changes applied in r8. The REQ-046 r3.1 follow-ups for REQ-008 are already in r7.1 and are not repeated. r7.1: **Approved** by the owner, 2026-12-13 ("Approve, D13 = (a) (Recommended)"), r7.1 (REQ-046 follow-ups and NG-19). Sol Arch reviewed r7 on 2026-12-13: supports, no must-fix; his should-fixes and nits are applied (see "Sol Arch review of r7"). No owner decision is open in REQ-008 (REQ-046 decision 13 touches late bills; Sol Arch agrees with (a)). r6 was approved by the owner, 2026-11-28 ("Approve all as shown"), with every recommendation accepted; decisions 1–7 are unchanged in r7. Sol Arch reviewed: supports Option A with changes (applied in r3) |
| Mockup | Screens 8A–8D of the [REQ-005 to REQ-011 mockup](../mockups/req-005-011-mockup.html); r7's late bill after a bulk correction is screen [46F](../mockups/req-005-011-mockup.html#s46F) on the REQ-046 tab. Not yet published as an artifact: ready for the main session to publish |
| Architecture | SA-001 Flow 4 (`billingRun`, `billingRuns/{period}`, deterministic `bills/{period}_{householdId}`), §3, §4.4 item 1 (totals kept by functions), R-8 (onboarding and opening balances), R-15 (time zone); Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-003 (households), REQ-007 (dues rate), REQ-006 (activity log), REQ-011 (notifications). Bill corrections: [REQ-046](REQ-046-adjust-or-cancel-a-bill.md) (added to S2 by decision 5) |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft · r2, 2026-11-28: Sol Arch review recorded · r3, 2026-11-28: Sol Arch's changes applied (`households.billedThrough` replaces `skipped[]`, no stored overdue count, start without opening balances, stale-rate refusal, stopped run derived from a heartbeat, one worker on Continue, credit and months owed in opening balances, preview copy now that corrections exist, deactivation during a run, deterministic notification ids, production guard) · r4, 2026-11-28: owner approval recorded; recommendations accepted; decision 5 points to REQ-046 · **r5, 2026-11-28: answers TC-08 gaps G-1 to G-18** (see [r5 gap answers](#r5-gap-answers-tc-08)): board menu, run bills only households active before it started and refuses a stale household count, undecided late additions block the next run, reminder on a stopped run, late-bill amount, notification and month total, opening balances update household totals, CSV file and row rules, first-run and zero-household refusals, go-live script, singular copy, read rules, `billedThrough` back-fill. **New owner decision 7** (due date of a bill generated after its period has ended). New scenarios tagged `@r5-new` · r6, 2026-11-28: owner approved decision 7 as recommended ("Approve all") · 2026-11-28: size re-done with mock-up reuse (REVIEW-sizing-reuse.md, owner approved) · **r7, 2026-12-13: REQ-046 follow-ups and TC-46 NG-19** (see [r7 rules](#r7-rules-req-046-follow-ups-and-tc-46-ng-19)): the run's finish writes `monthlyTotals/{period}` as a field merge, never overwriting corrections already counted (NG-19); late bills apply every completed bulk correction of the period and are refused while one runs (REQ-046 decision 9 (a)), with the lines dated in the month the late bill is made (NG-1) and a run that would take the bill below ₱0.00 left out (NG-2); a late bill into a closed month is refused; the lease and page loop become a helper shared with REQ-046's bulk correction; `adjustmentCount` on the Bill row; the billing worker, `billHousehold` and `commitOpeningBalances` write `oldestUnpaidDue` (REQ-046 decision 12). New scenarios tagged `@r7-new`. No new owner decision · **r7.1, 2026-12-13: Sol Arch's review of r7 applied** (supports, no must-fix): every `monthlyTotals` writer changes only its own fields (SR3-1); late-bill confirm stale check `seenLastRunNo` (SR3-2); one shared peso parser, malformed commas refused in the opening-balance file (SR3-4); runs read by id, one write helper, one `monthlyTotals` write when the months match (SR3-5); REQ-024 carries the other closed checks (SR3-6); note authorship (SR3-7); log payload (SR3-8). Size unchanged · approved by the owner, 2026-12-13 ("Approve, D13 = (a) (Recommended)") · **r8, 2026-12-13 (draft): R1-BLOCKED-CASES-PROPOSALS Q18, with Sol Arch's changes** (decision 8): the treasurer enters "Balances as of" and "First month to bill" on the opening-balances card, and "First month to bill" on the "Start with everyone at ₱0.00" confirm, with defaults; `config/billing.openingAsOf` is new, written once with `firstPeriod` in the transaction that closes the opening load; the server checks both dates; the confirm says which months will never be billed. The REQ-046 r3.1 follow-ups are already in r7.1. New scenarios tagged `@r8-new`, changed ones `@r8-changed`. Sol Arch review 2026-12-13 applied (must-fix 6; should-fix 1) |

## Owner decisions

Approved by the owner on 2026-11-28 ("Approve all as shown"): every recommendation in the right-hand column is accepted. D8 is a manual run in R1; opening balances are loaded; **"Adjust or cancel a bill" is added to S2 as [REQ-046](REQ-046-adjust-or-cancel-a-bill.md)**, built as adjustment lines in the month they're made (matching conflict C1), never edits, including the bulk correction by period; D2 is none in R1. Questions for the treasurer, the HOA board and the admin office under Open questions stay open.

| # | Decision | Approved |
|---|---|---|
| 1 | **D8**: Option A (treasurer runs it, with a preview and a reminder), B (automatic on the 1st) or C (automatic, with the treasurer able to run it early) | **A for R1.** The same server job runs either way, so switching to B later is a setting, not a rebuild (about +0.5 day) |
| 2 | Earliest date a period can be billed | **From the 1st of that period, Manila time.** Stops January being billed in November by mistake |
| 3 | Opening balances (story 08b below): load what each household owed before the portal, or start everyone at ₱0.00 | **Load them**, as one "Balance before {first period}" line per household. Starting at zero shows households in arrears as in good standing |
| 4 | A household added after its period was billed | **The treasurer decides**, from a "Not billed for {period}" list on the billing card. The admin office adds households; it doesn't create bills |
| 5 | Correcting a wrong bill. Without a correction story, a wrong rate billed to 623 households would stay wrong | **Add a story "Adjust or cancel a bill, with a reason"** to S2: [REQ-046](REQ-046-adjust-or-cancel-a-bill.md). Adjustment lines in the month they're made, never edits; bulk by period included. Sol Arch: M, 2.5–3.5 days, bulk +1 day |
| 6 | **D2**: late penalty, interest and grace period | **None in R1** until the board decides. Bills are dues only, due on the last day of the period |
| 7 | **(r5, TC-08 G-4)** A period billed after it has ended (the treasurer was away, so December is generated on Jan 5): its bills are due Dec 31, already past, so every statement shows them "Overdue" the moment they appear. Keep the period's due date, or give late-run bills a later one? | **Approved: keep the period's due date** (owner, "Approve all", 2026-11-28, relayed by the coordinator) (decision 6), and warn in the preview: "These bills are due {due date}, which has passed, so they will show as overdue at once." There are no penalties in R1 (decision 6), so "Overdue" costs the homeowner nothing, and one due date per period keeps aging and R2 notices simple. The alternative (due 15 days after the run) is fairer to homeowners but makes due dates differ within a period and needs a rule for late bills too. |
| 8 | **(r8, Q18, TC-08 C11, J8, J9, J16)** Where does the treasurer set the first period billed and the date opening balances are "as of"? | **Decided by the owner, 2026-12-13** ("Accept all (Recommended)"), with Sol Arch's changes; wording awaits approval. **The treasurer enters both, with defaults:** "Balances as of" defaults to the last day of the previous month (Manila), "First month to bill" to the month after the "as of" month. Both are on the opening-balances card and in its confirm; "Start with everyone at ₱0.00" asks for "First month to bill" only. The treasurer knows the date the old balances were worked out; a wrong date makes a household look overdue for the wrong length of time. *Sol Arch:* store `config/billing.openingAsOf`, written once with `firstPeriod` in the commit transaction, and check the dates on the server. **The real values** are the treasurer's, at go-live; testing uses fixed values and doesn't wait |

## Problem

Every household must be billed once a month at the right rate, so that its statement is current. In the mock-up, "Generate December 2026 billing" is a button that can be pressed twice, creating two bills for the month (backlog review finding 8). It also has no starting point: the real HOA's households already owe money from before the portal, and REQ-003 deferred opening balances to this REQ.

Who has the problem: the [Treasurer](../product/PERSONAS.md#treasurer), a volunteer who runs it monthly, and every [Homeowner](../product/PERSONAS.md#homeowner), whose balance depends on it.

**How often:** once a month, 623+ bills each time. One mistake touches every household, so the run must be impossible to repeat and easy to check before it happens.

## Options

### Option A: Treasurer runs it, with a preview and a reminder (recommended)

- **How it works:** Collections → Monthly billing shows the next period, the rate and the number of active households. "Generate December 2026 billing" opens a preview ("623 bills of ₱1,800.00, total ₱1,121,400.00, due Dec 31, 2026"). After "Generate billing", a server job creates the bills; the card shows progress and then the result. On the 1st, if the period isn't billed yet, every treasurer gets a reminder notification.
- **Where it lives:** Collections → Monthly billing (treasurer). In R1 Collections holds only this card; the delinquent list arrives in R2 (story 18).
- **Cost:** moderate: the job, the preview, progress, and late-addition handling.
- **Honest downside:** statements are only current once the treasurer acts. If they're away on the 1st, homeowners wait.

### Option B: Automatic on the 1st

- **How it works:** a scheduled job bills the period at 00:10 on the 1st, Manila time (SA-001 Flow 4). The treasurer sees the result.
- **Cost:** moderate, about +0.5 day over A.
- **Honest downside:** no check moment. If the general assembly approved a new rate and nobody entered it in time, every household is billed the old rate and has to be corrected afterwards (REQ-046).

### Option C: Automatic, with the treasurer able to run it early

- Both A and B. Most flexible; the most to test and explain.

### Recommendation

**Option A for R1**, because it gives the treasurer one look at the rate and count before 623 bills are created. A correction afterwards (REQ-046) is possible but touches every household's statement, so prevention is still worth the click. Switching to B later is a setting. Choosing A answers **D8** for R1.

## Stories

**08a.** As a treasurer, I want to bill one period's dues to every active household in one step, so that every statement is current at the start of the month.

**08b.** As a treasurer, I want to load each household's balance from before the portal, once, before the first billing run, so that statements start from what households really owe.

## Acceptance criteria (Option A)

```gherkin
Feature: Monthly billing

  Background:
    Given Carmela Cruz holds the treasurer role
    And monthly dues are ₱1,800.00
    And there are 623 active households and 2 deactivated ones

  Scenario: Preview, then bill the next period
    Given the last billed period is November 2026 and today is Dec 1, 2026 in Manila
    When Carmela presses "Generate December 2026 billing"
    Then she sees "Generate December 2026 billing? This creates 623 bills of ₱1,800.00 each, a total of ₱1,121,400.00, due Dec 31, 2026. 2 deactivated households are not billed. Check the figures: a wrong bill can only be corrected afterwards, with a reason, one household or one period at a time."
    When she presses "Generate billing"
    Then the card reads "Billing December 2026… 0 of 623" and counts up
    And then "December 2026 billed: 623 bills, ₱1,121,400.00. Done Dec 1, 2026 at 9:05 AM by Carmela Cruz."
    And each of the 623 households has one bill for December 2026 of ₱1,800.00, due Dec 31, 2026
    And the button now reads "Generate January 2027 billing" and is disabled with "Available from Jan 1, 2027"

  Scenario: A period is never billed twice
    When Carmela presses "Generate billing" twice quickly, or she and a second treasurer press it on two devices at once
    Then exactly 623 bills exist for December 2026
    And the second press shows "December 2026 is already being billed." or "December 2026 is already billed."
    And the button reads "Saving…" and is disabled while the first request is in flight

  Scenario: Too early to bill a period
    Given today is Nov 28, 2026 and November 2026 is billed
    Then "Generate December 2026 billing" is disabled
    And it shows "Available from Dec 1, 2026"
    And the server refuses a December 2026 run requested before Dec 1, 2026, Manila time

  Scenario: The rate changed after the preview opened
    Given Carmela opened the December 2026 preview at ₱1,800.00
    And the dues were then changed to ₱2,000.00 (REQ-007)
    When she presses "Generate billing"
    Then she sees "The monthly dues changed since you opened this preview. Check the new figures."
    And no bill is created
    And the preview reloads showing ₱2,000.00

  Scenario: The run uses the rate at the moment it starts
    Given the December 2026 run has started at ₱1,800.00
    When the dues are changed to ₱2,000.00 during the run
    Then every December 2026 bill is ₱1,800.00
    And January 2027's preview shows ₱2,000.00

  Scenario: An interrupted run is finished, not repeated
    Given the December 2026 run has made no progress for 5 minutes after 410 of 623 bills
    When Carmela opens Collections
    Then she sees "December 2026 billing stopped at 410 of 623. Press Continue to finish it. Bills already created won't be made again."
    When she presses "Continue billing"
    Then 213 more bills are created
    And exactly 623 bills exist for December 2026
    And each household's balance went up by ₱1,800.00 exactly once
    And two treasurers pressing "Continue billing" at once start one worker

  Scenario: Homeowners are told their statement is ready
    When the December 2026 run finishes
    Then each linked person in each billed household gets the notification "Your December 2026 statement is ready: ₱1,800.00 due Dec 31, 2026."
    And households with nobody linked get no notification, and their bill is still created
    And a resumed run gives nobody a second notification

  Scenario: A household deactivated during the run
    Given the December 2026 run is in progress
    When the admin deactivates Blk 7 Lot 1
    Then Blk 7 Lot 1 may or may not have a December 2026 bill, depending on whether the run had already reached it
    And either way it has at most one

  Scenario: Reminder when the period isn't billed
    Given December 2026 is not billed by 9:00 AM on Dec 1, 2026, Manila time
    Then every treasurer gets the notification "December 2026 isn't billed yet. Open Collections to generate it."
    And the reminder is sent once per period

  Scenario: A household added after the period was billed
    Given December 2026 is billed
    When the admin adds Blk 8 Lot 2 on Dec 10, 2026
    Then no bill is created for Blk 8 Lot 2
    And the billing card shows "1 household added since December 2026 was billed: Blk 8 Lot 2" with "Bill for December 2026" and "Don't bill"
    When Carmela presses "Bill for December 2026" and confirms "Bill Blk 8 Lot 2 ₱1,800.00 for December 2026, due Dec 31, 2026?"
    Then Blk 8 Lot 2 has one December 2026 bill
    And pressing it again does not create a second one
    And the activity log records "Carmela Cruz (Treasurer) billed Blk 8 Lot 2 for December 2026"

  Scenario: Choosing not to bill a late addition
    Given Blk 8 Lot 2 is listed as added since December 2026 was billed
    When Carmela presses "Don't bill" and confirms
    Then Blk 8 Lot 2 leaves the list and has no December 2026 bill
    And it is billed with everyone from January 2027
    And the activity log records "Carmela Cruz (Treasurer) chose not to bill Blk 8 Lot 2 for December 2026"

  Scenario: A household reactivated later
    Given Blk 7 Lot 1 was deactivated in October 2026 and is reactivated on Dec 10, 2026, after December 2026 was billed
    Then it is listed under households added since December 2026 was billed
    And only December 2026 is offered, never October or November

  Scenario: A household added before the run is billed with everyone
    Given Blk 8 Lot 2 is added on Nov 20, 2026
    When the December 2026 run finishes
    Then Blk 8 Lot 2 has a December 2026 bill like every other active household

  @r5-changed
  Scenario: No households to bill
    Given there are no active households
    Then "Generate December 2026 billing" is disabled
    And the card reads "Add households in Homeowners before billing."
    And the billing function refuses a run requested directly, with the same words, and creates no run record (G-12)

  Scenario: The rate isn't set
    Given monthly dues have never been saved
    Then "Generate December 2026 billing" is disabled
    And the card reads "Set the monthly dues in Settings before billing."

  Scenario: A production run before go-live is refused
    Given the production portal has not been marked as live by the office
    When anyone starts a billing run in production
    Then it is refused with "Billing isn't switched on for this portal yet. Ask the developer."
    And no bill is created

  Scenario: Only the treasurer can bill
    Given Paolo Aquino holds the admin office role
    When he opens Collections
    Then he does not see "Generate billing"
    And the billing function refuses a request from his account
    And Firestore refuses any bill written from any browser

  Scenario: The run is logged
    When the December 2026 run finishes
    Then the activity log records "Carmela Cruz (Treasurer) generated December 2026 billing: 623 bills, ₱1,121,400.00"

Feature: Opening balances

  Scenario: Load opening balances from a spreadsheet
    Given no period has been billed yet
    When Carmela uploads a spreadsheet with a lot, an amount and an optional "Months owed" on each row and presses "Check file"
    Then she sees "623 rows: 610 ready, 13 with problems" and each problem row with its reason
    And a row with a negative amount reads "Blk 6 Lot 4: credit of ₱1,200.00"
    And nothing is saved yet

  Scenario: Problem rows are explained
    Given the file has a row for "Blk 99 Lot 1", which isn't in the directory, and a row with amount "1,8OO"
    Then they show "Blk 99 Lot 1 isn't in the directory." and "Amount must be a number, like 5400.00"

  @r8-changed
  Scenario: Commit the opening balances
    Given "Balances as of" is Nov 30, 2026 and "First month to bill" is December 2026 (r8)
    When Carmela presses "Load 610 opening balances" and confirms "Load 610 opening balances as of Nov 30, 2026? Billing starts with December 2026. You can't change these dates afterwards."
    Then each household with a positive amount shows one line "Balance before December 2026" with its amount
    And a positive amount counts as overdue from the "as of" date
    And a household with a negative amount shows "Credit before December 2026" with the amount, which pays its first bills
    And "Months owed", where given, is stored for the collection notices in R2
    And households not in the file start at ₱0.00

  @r8-changed
  Scenario: First billing without opening balances
    Given no period has been billed and no opening balances are loaded
    And today is Dec 2, 2026 in Manila
    When Carmela presses "Start with everyone at ₱0.00"
    Then she sees "Start every household at ₱0.00? Billing starts with December 2026. You won't be able to load opening balances afterwards."
    And the confirm has "First month to bill" set to December 2026, which she can change
    When she confirms
    Then "Load opening balances" is no longer shown
    And "Generate December 2026 billing" becomes available

  Scenario: Opening balances are loaded once
    Given opening balances are loaded, or any period has been billed
    Then "Load opening balances" is no longer shown
    And the server refuses a second load

  Scenario: Loading twice by double tap loads once
    When Carmela presses "Load 610 opening balances" twice quickly
    Then each household has exactly one opening balance line
```

### New in r5: answers to TC-08 gaps

```gherkin
Feature: Monthly billing (r5 answers to TC-08 gaps)

  Background:
    Given Carmela Cruz holds the treasurer role
    And monthly dues are ₱1,800.00

  @r5-new
  Scenario: The board reaches the billing card (G-1)
    Given a board member is signed in
    When they open "Collections" from the menu
    Then they see the Monthly billing card with "View only. Board members can't change records." and no buttons

  @r5-new
  Scenario: The household count changed after the preview opened (G-2)
    Given Carmela opened the December 2026 preview showing 623 bills
    And the admin then added Blk 8 Lot 2
    When she presses "Generate billing"
    Then she sees "The number of households changed since you opened this preview. Check the new figures."
    And no bill is created
    And the preview reloads showing 624 bills

  @r5-new
  Scenario: A household added during the run is left for the treasurer (G-2)
    Given the December 2026 run started with 623 households
    When the admin adds Blk 8 Lot 2 while it runs
    Then the run creates exactly 623 bills and its progress never passes "623 of 623"
    And Blk 8 Lot 2 is listed under "1 household added since December 2026 was billed"

  @r5-new
  Scenario: A late addition must be decided before the next period is billed (G-3)
    Given Blk 8 Lot 2 is listed as added since December 2026 was billed and nobody has decided
    When Carmela opens the January 2027 preview on Jan 1, 2027
    Then it reads "Decide on 1 household added since December 2026 was billed before generating January 2027 billing: Blk 8 Lot 2" with "Bill for December 2026" and "Don't bill"
    And "Generate billing" is disabled until it is decided
    And the billing function refuses a January 2027 run while it is undecided

  @r5-new
  Scenario: A period billed after it ended (G-4, decision 7)
    Given December 2026 was not billed and today is Jan 5, 2027
    When Carmela presses "Generate December 2026 billing"
    Then the preview also says "These bills are due Dec 31, 2026, which has passed, so they will show as overdue at once."

  @r5-new
  Scenario: A run that stopped before the reminder time (G-5)
    Given the December 2026 run stopped at 410 of 623 at 8:30 AM on Dec 1, 2026
    When 9:00 AM Manila time passes
    Then every treasurer gets "December 2026 billing stopped at 410 of 623. Open Collections to finish it."
    And it is sent once per period

  @r5-new
  Scenario: A late bill tells the household and uses the period's rate (G-6, G-7, G-18)
    Given December 2026 was billed at ₱1,800.00 and the dues were then changed to ₱2,000.00
    When Carmela bills late addition Blk 8 Lot 2 for December 2026
    Then the confirm reads "Bill Blk 8 Lot 2 ₱1,800.00 for December 2026, due Dec 31, 2026?"
    And each linked person of Blk 8 Lot 2 gets "Your December 2026 statement is ready: ₱1,800.00 due Dec 31, 2026." once
    And December 2026's billed total for the month goes up by ₱1,800.00 once

  @r5-new
  Scenario: Opening balances change the household's totals (G-8)
    Given Blk 3 Lot 9 has an opening balance of ₱9,000.00 and Blk 6 Lot 4 a credit of ₱1,200.00
    When the opening balances are loaded
    Then the directory and the statement both show Blk 3 Lot 9's balance as ₱9,000.00
    And both show Blk 6 Lot 4's balance as ₱0.00 with ₱1,200.00 credit

  @r5-new
  Scenario: The opening balance file is a CSV (G-9)
    When Carmela chooses an .xlsx file
    Then she sees "Save your spreadsheet as CSV (comma separated), then upload that file."
    And the file is matched by the headings Block, Lot, Amount and, optionally, Months owed (and Phase if lots are keyed by phase), in any order, any case

  @r5-new
  Scenario Outline: Opening balance row rules (G-10)
    When a row for Blk 3 Lot 9 has Amount "<amount>" and Months owed "<months>"
    Then the check shows "<result>"

    Examples:
      | amount       | months | result                                                        |
      | 0.00         |        | Blk 3 Lot 9: nothing owed, no line added                      |
      | ₱5,400.00    | 3      | ready, ₱5,400.00, 3 months owed                               |
      |  5400        |        | ready, ₱5,400.00                                              |
      | 1,000,000.01 |        | Amount can't be more than ₱1,000,000.00. Check the amount.    |
      | 5400         | -2     | Months owed must be a whole number, 0 or more.                |
      | -1200        | 2      | Months owed can't be given for a credit.                      |

  @r5-new
  Scenario: A deactivated household's opening balance is loaded (G-10)
    Given Blk 7 Lot 1 is deactivated
    When the file has a row for Blk 7 Lot 1 with ₱3,600.00
    Then the check lists it as ready with "(inactive)"
    And after loading, its statement shows "Balance before December 2026 · ₱3,600.00"

  @r5-new
  Scenario: The first run waits for the opening choice (G-11)
    Given no period has been billed, no opening balances are loaded and "Start with everyone at ₱0.00" was not pressed
    Then "Generate December 2026 billing" is disabled with "Load opening balances, or start everyone at ₱0.00, first."
    And the billing function refuses a first run requested directly

  @r5-new
  Scenario: Billing is switched on by the developer (G-13)
    When the developer runs the go-live script for the production project on the owner's written go-live approval
    Then it prints the project, asks for typed confirmation, and sets billing live
    And the activity log records "Developer {name} switched billing on for this portal"
    And before that, late bills and continuing a run are refused like a new run
    But opening balances and "Start with everyone at ₱0.00" are allowed before go-live, because they prepare it

  @r5-new
  Scenario Outline: Singular and zero counts read correctly (G-14)
    Given <state>
    Then the card reads "<text>"

    Examples:
      | state                         | text                                                                   |
      | 1 deactivated household       | … due Dec 31, 2026. 1 deactivated household is not billed. Check …    |
      | 0 deactivated households      | … due Dec 31, 2026. Check the figures: …                               |
      | 1 late addition               | 1 household added since December 2026 was billed: Blk 8 Lot 2          |
      | 3 late additions              | 3 households added since December 2026 was billed: …                   |

  @r5-new
  Scenario: People linked to a deactivated household get no billing notice (G-15)
    Given Blk 7 Lot 1 is deactivated and Ana is still linked to it
    When December 2026 is billed
    Then Blk 7 Lot 1 has no December 2026 bill
    And Ana gets no "statement is ready" notification

  @r5-new
  Scenario: Homeowners and guards can't read billing records (G-16)
    Given Juan is a homeowner
    Then Firestore refuses his read of any billing run, monthly total or billing configuration
    And the same is true for a guard and for the admin office's billing runs and monthly totals

  @r5-new
  Scenario: Households created before the marker existed are back-filled (G-17)
    Given staging has households without "billed through"
    When the developer runs the back-fill script
    Then every household has "billed through" set to "" unless it already had a value
    And the data check reports 0 households without it

  @r7-new
  Scenario: Finishing a run keeps corrections already counted in its month (TC-46 NG-19)
    Given it is 9:00 AM on Jan 1, 2027 in Manila
    And Carmela corrects Blk 5 Lot 1's December 2026 bill by −₱200.00, so January 2027's corrected total is −₱200.00
    When the January 2027 billing run starts and finishes
    Then January 2027's corrected total is still −₱200.00
    And January 2027's billed total is the sum of its 623 bills

  @r7-new
  Scenario: A late bill picks up a completed bulk correction (REQ-046 decision 9 (a))
    Given December 2026 was billed at ₱2,000.00 and bulk-corrected by −₱200.00 per bill on Dec 8, 2026
    When Carmela opens "Bill for December 2026" for late addition Blk 8 Lot 2 on Dec 15, 2026
    Then the confirm reads "Bill Blk 8 Lot 2 ₱2,000.00 for December 2026, due Dec 31, 2026? December 2026 was corrected by −₱200.00 per bill, so Blk 8 Lot 2 will owe ₱1,800.00."
    When she confirms
    Then Blk 8 Lot 2's December 2026 bill shows ₱2,000.00 with "Corrected: −₱200.00 (Wrong rate)" and ₱1,800.00 due
    And each linked person of Blk 8 Lot 2 gets "Your December 2026 statement is ready: ₱1,800.00 due Dec 31, 2026." once
    And December 2026's billed total goes up by ₱2,000.00 and its corrected total down by ₱200.00

  @r7-new
  Scenario: A late bill can't be added while a bulk correction runs (REQ-046 decision 9 (a))
    Given a bulk correction of December 2026 is running
    Then "Bill for December 2026" for Blk 8 Lot 2 is disabled with "A correction of December 2026 is running. Bill Blk 8 Lot 2 after it finishes."
    And the late-bill function refuses the same if sent directly, and nothing is created
    And "Don't bill" stays available

  @r7-new
  Scenario: The late-bill confirm is out of date (Sol Arch SR3-2)
    Given Carmela opened "Bill Blk 8 Lot 2 ₱2,000.00 for December 2026, due Dec 31, 2026? December 2026 was corrected by −₱200.00 per bill, so Blk 8 Lot 2 will owe ₱1,800.00."
    And Noel Santos then started and finished a second correction of December 2026
    When Carmela presses "Bill for December 2026"
    Then she sees "December 2026 was corrected again since you opened this. Reload to see what Blk 8 Lot 2 will owe."
    And no bill is created

  @r7-new
  Scenario: Malformed commas in the opening balance file (Sol Arch SR3-4)
    When a row for Blk 3 Lot 9 has Amount "1,80"
    Then the check shows "Amount must be a number, like 5400.00"
    And a row with Amount "₱5,400.00" is still ready, ₱5,400.00

  @r7-new
  Scenario: Pressing "Bill for December 2026" twice after a bulk correction (TC-46 SR-13)
    Given December 2026 was bulk-corrected twice
    When Carmela presses "Bill for December 2026" for Blk 8 Lot 2 twice quickly
    Then exactly one bill exists, with exactly one correction from each run
    And the household's totals moved once

  @r7-new
  Scenario: The open-bill summary is kept up to date by billing (REQ-046 decision 12)
    Given Blk 4 Lot 6 owes nothing and its `oldestUnpaidDue` is null
    When December 2026 is billed
    Then Blk 4 Lot 6's `oldestUnpaidDue` reads "2026-12-31", written in the same transaction as its bill
    And the same holds when a household is billed late, or its opening balance is loaded (its "as of" date)
    And no screen in R1 shows it (REQ-018 reads it in R2)
```

### New in r8: first month to bill and "Balances as of" (decision 8, R1-BLOCKED-CASES-PROPOSALS Q18)

```gherkin
Feature: Opening dates (r8)

  Background:
    Given Carmela Cruz holds the treasurer role
    And no period has been billed and the opening load is still open

  @r8-new
  Scenario: The dates start with sensible defaults (TC-08 C11, J16)
    Given today is Dec 2, 2026 in Manila
    When Carmela opens the opening-balances card
    Then "Balances as of" reads Nov 30, 2026
    And "First month to bill" reads December 2026
    And both can be changed before the file is loaded

  @r8-new
  Scenario: The dates are stored with the load (TC-08 J8, J9)
    Given "Balances as of" is Oct 31, 2026 and "First month to bill" is November 2026
    When Carmela loads the opening balances and confirms
    Then the billing card offers "Generate November 2026 billing"
    And Blk 4 Lot 6's opening line "Balance before November 2026" is due Oct 31, 2026, so it shows as overdue
    And the dates on the card read "Balances as of Oct 31, 2026 · First month billed: November 2026"
    And neither date can be changed afterwards

  @r8-new
  Scenario: The confirm says which months will never be billed
    Given "Balances as of" is Oct 31, 2026 and "First month to bill" is December 2026
    When Carmela presses "Load 610 opening balances"
    Then the confirm also says "November 2026 won't be billed by the portal. If households owe for it, include it in the opening balances."
    And with "First month to bill" set to January 2027 it says "November 2026 and December 2026 won't be billed by the portal. If households owe for them, include them in the opening balances."

  @r8-new
  Scenario Outline: Dates the server refuses
    Given today is Dec 2, 2026 in Manila
    When Carmela sets "Balances as of" to <as of> and "First month to bill" to <first>
    Then she sees "<message>" under the field
    And nothing is saved, and a request sent straight to the server is refused with the same message

    Examples:
      | as of        | first         | message                                 |
      | Dec 3, 2026  | January 2027  | Pick a date up to today.                |
      | Nov 30, 2026 | November 2026 | Pick a month after November 2026.       |
      | Nov 30, 2026 | February 2027 | Pick a month up to January 2027.        |
      | Sep 30, 2026 | October 2026  | Pick a month from November 2026.        |

  @r8-new
  Scenario: Start at zero with a later first month
    Given today is Dec 2, 2026 in Manila
    When Carmela presses "Start with everyone at ₱0.00", sets "First month to bill" to January 2027 and confirms
    Then "Generate January 2027 billing" is offered from Jan 1, 2027
    And no "as of" date is stored

  @r8-new
  Scenario: Two devices load the opening balances at the same moment
    Given Carmela and a second treasurer press "Load 610 opening balances" at the same moment, with different dates
    Then exactly one load is saved, with its own dates
    And the other is refused with "Opening balances are already loaded."

  @r8-new
  Scenario: A load that stops part-way continues on retry and never loads a line twice (Sol Arch review MF-6)
    Given Carmela pressed "Load 610 opening balances" and the load stopped after 300 households
    Then "Generate December 2026 billing" is not offered yet
    When the same load is retried
    Then it continues from where it stopped
    And each of the 610 households has exactly one opening line
    And "Generate December 2026 billing" is offered once all 610 are loaded
    And a different opening-balance file can't be loaded instead ("Opening balances are already loaded.")
```

## Data changes

| What | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Bill: household, period `YYYY-MM`, `amountCentavos` (copied from the rate when the run started; never changed), `adjustedCentavos` (0; only REQ-046 changes it), **r7:** `adjustmentCount` (not written on create; a missing count reads as 0, so no back-fill; raised only by REQ-046's corrections, including those `billHousehold` adds to a late bill), due date `YYYY-MM-DD` (last day of the period, Asia/Manila), run id, kind (`dues` / `opening`), optional `monthsOwed` (opening only) | `bills/{period}_{householdId}`; opening balance above zero as `bills/opening_{householdId}`, with `period` the month before the first billed period and `dueDate` the "as of" date | Deterministic id, so a rerun or double tap skips existing bills. Never edited or deleted (CS-15). No client writes | Billing worker, `billHousehold`, `commitOpeningBalances` | Statement (REQ-009); treasurer and admin office |
| Credit before the portal (negative opening amount) | `bills/opening_{householdId}` with `kind: openingCredit` and a positive credit amount. Not a bill: the ledger adds it to the payment pool (REQ-009 decision 2, keep credit) | Same id rules | `commitOpeningBalances` | Same |
| Run record: period, rate snapshot, households to bill, `createdCount`, `cursor`, total, `status` (`running` / `completed`), `leaseUntil`, `heartbeatAt`, started by, started at, finished at | `billingRuns/{period}` | Created by `startBillingRun({period, expectedRateCentavos})`, treasurer only, in a transaction that refuses: a run that exists; a period that isn't the month after the last completed run (or `config/billing.firstPeriod`); today before the 1st (Asia/Manila); `config/payment.monthlyDuesCentavos != expectedRateCentavos`; a `-prod` project without `config/billing.goLive`; **(r8, MF-6)** an opening load whose `committedCount` is below the preview's row count. **"Stopped" is not stored:** the screen shows it when `status == running` and `heartbeatAt` is older than 5 minutes. `continueBillingRun({period})` takes the lease in a transaction, refusing if a live lease is held | `startBillingRun`, `continueBillingRun`, the task-queue worker (only writer while running) | Billing card (treasurer, board read-only) |
| Per-household billing | One transaction per household: read `bills/{period}_{hh}`; if absent, create it, raise `households.billedCentavos` and `balanceCentavos`, set `households.billedThrough = period`, and write that household's notifications. **Totals rise exactly once per bill, even on a resume.** No batched writes without the existence check | — | Task-queue worker, pages of 100 households from `cursor` | — |
| Household totals: `billedCentavos`, `paidCentavos`, `balanceCentavos`, `pendingCentavos` | `households/{id}` (SA-001 §4.4 item 1) | Updated in the same transaction as each bill. **No stored overdue count** (conflict C4: worked out when read) | Functions | Statement, directory |
| **r7:** open-bill summary | `households/{id}.openBills` (REQ-015) and `oldestUnpaidDue` (`YYYY-MM-DD` Manila date string or null, never a timestamp), both from one `summariseOpenBills()` call in `shared/domain/ledger.js` | Rewritten in the same transaction as each bill or opening line. `totals/receivables` is **not** written in R1 (REQ-046 decision 12; REQ-018 adds it) | Billing worker, `billHousehold`, `commitOpeningBalances` | Dashboard (REQ-015); `oldestUnpaidDue` first read by REQ-018 (R2) |
| Billed-through marker | `households/{id}.billedThrough` (`YYYY-MM`, or `""` if never billed) | Written only by the billing functions. "Don't bill" sets it to the period | Billing worker, `billHousehold`, `skipLateBill` | Late additions query |
| Monthly totals: billed | `monthlyTotals/{period}.billedCentavos` | **Set** (not incremented) from a `sum()` over the period's bills when the run finishes, so it is idempotent. **r7 (TC-46 NG-19): written as a field merge that touches `billedCentavos` only, never a whole-document set**, because REQ-046 corrections made from the 1st can already have written `adjustedCentavos` (and REQ-024 `closed`) in the same document before the run finishes. Every writer of this document changes only its own fields (r7 rules, SR3-1) | Billing worker | Reports (R2) |
| Late additions | Query `active == true && billedThrough < latestPeriod` (index `active, billedThrough`) | Only the latest billed period is offered (no back-billing) | — | Billing card |
| First period | `config/billing` `{firstPeriod, openingClosed, goLive}` **(r8)** `+ openingAsOf, openingRunId` | Set by committing opening balances or by "Start with everyone at ₱0.00"; either closes the opening-balance load. **(r8, decision 8, Sol Arch)** `firstPeriod` (`YYYY-MM`) and `openingAsOf` (`YYYY-MM-DD`, Asia/Manila) come from the treasurer's two fields. **(Sol Arch review 2026-12-13, MF-6)** `commitOpeningBalances` first runs a **claim transaction** on `config/billing`: it refuses if `openingClosed` is set ("Opening balances are already loaded."), checks the dates, and writes `openingClosed: true`, `openingAsOf`, `firstPeriod` and `openingRunId` (the `importRuns` id) together. The lines are then written one household per transaction, as G-8 says, with the deterministic ids `bills/opening_{householdId}`. A retry with the same `openingRunId` continues where it stopped; any other run id is refused. The import run records `committedCount`, and `startBillingRun` refuses until it equals the preview's row count. So a double press or a second device is refused ("Opening balances are already loaded."). `startAtZero` writes `firstPeriod` only; `openingAsOf` stays absent. Server checks, not only the form: `openingAsOf` no later than today (Manila); `firstPeriod` later than the month of `openingAsOf`, no later than the month after today (Manila), and **(should-fix 1)** no earlier than the month before today's Manila month, for both `commitOpeningBalances` and `startAtZero`. The date checks are one plain function with today passed in, `checkOpeningDates(asOf, first, todayManila)` in `shared/domain`, unit-tested in at least two time zones (owner standing rule). Neither can be changed after it is written (no client writes; read rules unchanged, G-16). The opening bill's `dueDate` is `openingAsOf` (the existing rule); overdue is still worked out when read (L-009) | `commitOpeningBalances`, `startAtZero` | Billing card |
| Opening balance import: file check results | `importRuns/{id}` (REQ-003 pattern: preview, then commit) | Staff only; deleted after 30 days. Commit refused once any run exists. **(r8, MF-6)** The committing run records `committedCount`; a retry of the run named in `config/billing.openingRunId` continues, any other run is refused | `previewOpeningBalances`, `commitOpeningBalances` | Treasurer |
| Notifications | `notifications` (REQ-011), ids `stmt_{period}_{householdId}_{uid}` and `billrem_{period}_{uid}` | One per linked person per billed household; one reminder per treasurer per period, by construction | Billing worker; a separate reminder `onSchedule` at `0 9 1 * *`, `timeZone: Asia/Manila` | Those people |
| Change records | `auditLog` (shared helper, REQ-006) | `billing.run`, `billing.lateBill`, `billing.skip`, `billing.opening`, `billing.startAtZero` (counts and totals) | Functions | Treasurer, board, admin office |

**Cross-REQ impact on approved S1 work:** REQ-003's `createHousehold` and `commitHouseholdImport` must set `billedThrough: ""` on every household, because Firestore range filters skip documents that lack the field. Add to the S1 test plan (TC-03). **(r5) Done in REQ-003 r5**, together with `activeSince` (below).

**r5 rules (TC-08 gaps):**

- **Which households a run bills (G-2).** `startBillingRun` takes `expectedHouseholdCount` as well as `expectedRateCentavos`, and refuses if the active count changed since the preview ("The number of households changed since you opened this preview. Check the new figures."). It stores `startedAt`. The worker bills only households with `active == true` and `activeSince <= startedAt` (`activeSince` is set on create, import and reactivation, REQ-003 r5). A household added or reactivated during the run is skipped and appears under late additions, so the run creates exactly the stored count, less any deactivated during the run. *Sol Arch to confirm.*
- **Undecided late additions (G-3).** `startBillingRun` refuses while any household is still listed as a late addition for the previous period (`active == true && billedThrough < previousPeriod`, with at least one run done). The preview lists them with both buttons. This keeps decision 4: the treasurer decides; nothing is dropped silently.
- **Zero households and no opening choice (G-11, G-12).** `startBillingRun` refuses when there are no active households, and refuses the first run until `config/billing.firstPeriod` is set (by loading opening balances or "Start with everyone at ₱0.00").
- **Stopped-run reminder (G-5).** At 9:00 AM on the 1st the reminder job also notifies each treasurer when the run exists but is "stopped" (running, heartbeat older than 5 minutes), id `billstop_{period}_{uid}`.
- **Late bills (G-6, G-7, G-18).** `billHousehold` bills at the period's **run snapshot rate**, never the current rate; writes the same "statement is ready" notification (id `stmt_{period}_{hh}_{uid}`, so once); and **increments** `monthlyTotals/{period}.billedCentavos` by the bill's amount in the same transaction (the run's `sum()` set happens once, at finish; late bills only happen after it). *Sol Arch to confirm the increment.*
- **Opening balances and totals (G-8).** `commitOpeningBalances` updates the household in the same transaction as each line: an amount raises `billedCentavos` and `balanceCentavos`; a credit lowers `balanceCentavos` only (so stored balance = billed − paid − credit, as REQ-009's ledger works it out). `billedThrough` is unchanged, and opening lines are **not** in `monthlyTotals` (they are not a month's billing).
- **Go-live switch (G-13).** `config/billing.goLive` is set by a developer script on the owner's written go-live approval, with the project printed and typed confirmation on `-prod` (L-003, as `setRole`), and the audit entry `billing.goLive`. The production guard covers `startBillingRun`, `continueBillingRun`, `billHousehold` and `skipLateBill`. Opening balances and start-at-zero are allowed before go-live, because they are the go-live preparation.
- **Read rules (G-16).** `billingRuns`: treasurer and board. `monthlyTotals`: treasurer and board. `config/billing`: treasurer, board and admin office. Homeowners and guards read none of them. No client writes to any.
- **Back-fill (G-17).** A developer script sets `billedThrough: ""` (only where the field is missing) on every household, in staging now and in any project holding households created before REQ-003 r5. A data check (count of households without the field = 0) is on the S2 release checklist. Production holds no households yet (development hold), so it needs none if REQ-003 r5 ships first.
- **Deactivated households (G-15).** Not billed, so their linked people get no billing notification of any kind (confirms the existing rule).

### r7 rules (REQ-046 follow-ups and TC-46 NG-19)

From [REQ-046](REQ-046-adjust-or-cancel-a-bill.md) r2 (approved 2026-12-07: decisions 9 (a) and 12, Sol Arch change 2) and r3 (TC-46 gaps NG-1, NG-2, NG-19).

- **The finish never wipes corrections (NG-19).** The run's finish writes `monthlyTotals/{period}.billedCentavos` as a field merge (it touches that field only), never a whole-document set. A correction made on Jan 1–2 is dated January (REQ-046, L-008) and writes `monthlyTotals/2027-01.adjustedCentavos` before January's run finishes; a whole-document set would erase it with no error, and the nightly check would only catch it the next night. The value is still set from a `sum()`, so the finish stays idempotent. **Every writer of `monthlyTotals` changes only its own fields** (Sol Arch SR3-1): running totals by field increment (map entries by their dotted path, e.g. `expensesByCategoryCentavos.utilities`, REQ-022); `closeMonth` and `reopenMonth` (REQ-024) by an update or merge of their own fields. No writer replaces the whole document or a whole map. In R1 every writer complies; REQ-022 and REQ-024 carry it as follow-ups. TC-08's D-block regression gains TC-46's G15.
- **Late bills apply completed bulk corrections (decision 9 (a)).** In the same transaction as the late bill, `billHousehold`:
  1. refuses while `billAdjustmentPeriods/{period}.runningRunNo` is set ("A correction of {period} is running. Bill {lot} after it finishes."), because a bill created behind the run's cursor would be missed; **and (SR3-2)** refuses if `lastRunNo` in the same document differs from the `seenLastRunNo` the confirm sent ("{period} was corrected again since you opened this. Reload to see what {lot} will owe."), so the treasurer never confirms one figure and gets another. No extra read;
  2. reads every **completed** bulk run of the period **by id** (`billAdjustmentRuns/{period}_{1..lastRunNo}` and their run notes, not a query, SR3-5) and applies them in `runNo` order, each as a correction line `adj_{period}_{runNo}_{householdId}` with `runId` = the run's id, using the worker's rule: if a run's line would take the bill below ₱0.00, that run is left out for this bill and the next run is tried (NG-2). Completed run records are never changed;
  3. dates each line in the **month the late bill is made** (`monthMade` from the server's time in Asia/Manila, never the run's month) and raises `monthlyTotals/{monthMade}.adjustedCentavos` by the lines, a field increment (NG-1; REQ-046's nightly check then still balances). When the period and `monthMade` are the same month, `monthlyTotals/{period}` is written once with both increments (SR3-5);
  4. writes a staff note document for each line, copied from the run's staff-only note (`billAdjustmentRunNotes`), with `by`/`byName` = the run's starter (the note's author; who made the line is the `bill.adjusted` actor) and `cancel: false` (SR3-7);
  5. raises the bill's `adjustedCentavos` and `adjustmentCount`, and moves the household totals, `openBills` and `oldestUnpaidDue` by the corrected amount. Items 3–5 go through REQ-046's one write helper, `applyCorrectionInTx()`, shared with `adjustBill` and the bulk worker, never a copy (SR3-5);
  6. logs `billing.lateBill` (payload now also lists `appliedRunIds` and `skippedRunIds`, ids only; the REQ-006 follow-up adds " · {n} correction(s) left out (would go below ₱0.00)" to its display line, SR3-8) and one `bill.adjusted` per line (actor = the treasurer who billed late, with the `runId`);
  7. sends the usual "statement is ready" notification with **the amount due after the corrections**, and no "bill was corrected" notification (the household never saw the uncorrected bill). Board: per REQ-046 decision 13 (recommended: none).
  The confirm shows the result before anything is created (copy below), worked out by `lateBillCorrections()` in `shared/domain/corrections.js`, the same helper the function uses. **Sol Arch confirmed (2026-12-13)** that the extra reads fit: `billAdjustmentPeriods` (already read), k run records, k run notes and 1–2 `monthlyTotals`, with k = completed runs, in practice 1–3.
- **A late bill into a closed month is refused.** The late-bill transaction reads `monthlyTotals/{period}` (for the billed increment) and `monthlyTotals/{monthMade}` (for the correction lines) and refuses if either is `closed` (REQ-024), so a closed month never changes (L-008; REQ-024 draft line 280). Nothing closes a month in R1. What the treasurer does with such a household afterwards is an open question for the REQ-024 review. The closed checks on `startBillingRun`, the finish and `closeMonth` are added by REQ-024; the late-bill refusal copy comes with them (like REQ-012's "The month has just closed. Try again.") (SR3-6).
- **Shared lease and page loop.** The billing worker's lease (`leaseUntil`, `heartbeatAt`, continue takes the lease in a transaction) and its page loop (pages of 100 from `cursor`, one transaction per household, re-enqueue) become one helper, used by this worker and by REQ-046's bulk correction worker. Not a copy (duplicated lines ≤ 3%). Every change to the helper runs both features' tests.
- **`adjustmentCount` (Bill row).** Not written when a bill is created; missing reads as 0, so the bills already created need no back-fill. REQ-046's stale check reads it.
- **One peso parser (SR3-4, REQ-046 NG-5).** The opening-balance file's amounts use the shared core `parsePesoToCentavos()` in `shared/domain/money.js`, the same as REQ-007's dues field and REQ-046's corrections. It now **refuses malformed commas** ("1,80"): commas are allowed only in exact groups of three. The file's own rules stay in its wrapper (0.00 allowed, ₱1,000,000.00 limit, minus means credit). TC-08 G-10 gains a "1,80" row ("Amount must be a number, like 5400.00").
- **`oldestUnpaidDue` (REQ-046 decision 12).** The billing worker, `billHousehold` and `commitOpeningBalances` rewrite `openBills` and `oldestUnpaidDue` from one `summariseOpenBills()` call, in the same transaction as each bill or opening line. `billHousehold` is included because a late bill changes the same summary.

**Observability:** alert on a run that is `running` with a heartbeat older than 10 minutes, and on a period not billed by the 5th. Time-zone tests at 23:59 and 00:00 Manila, on a server clock in UTC (R-15).

## UX/UI notes

- **Accessibility:** progress is text ("410 of 623"), announced politely, not only a bar; the disabled button has its reason as visible text next to it; the preview dialog's numbers are text, not an image.
- **Consistency:** "Billing run" in documents; on screen "Generate {period} billing", as in the mock-up. Period written "December 2026", due date "Dec 31, 2026", money "₱1,121,400.00". The preview uses the one confirm dialog.
- **Mobile-first:** the card works at 375 px (the treasurer may run it from a phone): the button is full-width; the late-additions list is one row per lot with its two buttons.
- **States:** before first run ("Load opening balances, then generate your first billing." with "Start with everyone at ₱0.00"); ready; too early (disabled with date); running (progress); stopped (Continue); completed (result line); no households or no rate (disabled with reason); error ("We couldn't start billing. Nothing was created. Try again.").
- **Safe actions:** "Generate billing", "Continue billing", "Bill for {period}", "Don't bill", "Start with everyone at ₱0.00" and "Load opening balances" are disabled while in flight, and the server refuses repeats (deterministic ids plus the run record and its lease). The preview states the count, rate and total before anything is created, and is refused if the rate changed since it opened. A bill is never undone; a wrong one is corrected afterwards with an adjustment line (REQ-046), which the preview says.
- **Stable layout:** the progress line replaces the button in the same space.
- **(r8) Opening dates:** "Balances as of" is a labelled date input and "First month to bill" a labelled month picker, both pre-filled with the defaults, validated on blur, with the error under the field and announced. The "months never billed" line reserves its space in the confirm so the buttons don't jump when it appears. After the load the card shows the two dates as text. **Mock-up follow-up:** the opening-balances and start-at-zero screens (8A–8D) need the two fields, the new confirms and the "months never billed" line; not drawn in this revision.
- **Roles:** treasurer runs; board sees the card read-only with the last result; admin office doesn't see Collections in R1.
- **r7, late bill after a bulk correction:** the confirm states what the household will owe after the correction, in words, before anything is created (mock-up [46F](../mockups/req-005-011-mockup.html#s46F)). While a bulk correction of the period runs, "Bill for {period}" is disabled with its reason as visible text next to it (not only a tooltip), and "Don't bill" stays available. The reason line reserves its space so the row doesn't jump when the run finishes.

## Copy of record

| Where | Text |
|---|---|
| Card heading | Monthly billing |
| Card sub-line | Last billed: {period} · Rate {amount} per household · {n} active households |
| Button | Generate {period} billing |
| Too early | Available from {date} |
| Preview dialog | Generate {period} billing? This creates {n} bills of {amount} each, a total of {total}, due {due date}. {m} deactivated households are not billed. Check the figures: a wrong bill can only be corrected afterwards, with a reason, one household or one period at a time. · Generate billing (in flight: Saving…) · Cancel |
| Stale rate | The monthly dues changed since you opened this preview. Check the new figures. |
| Not live (production) | Billing isn't switched on for this portal yet. Ask the developer. |
| Progress | Billing {period}… {x} of {n} |
| Done | {period} billed: {n} bills, {total}. Done {date} at {time} by {name}. |
| Stopped | {period} billing stopped at {x} of {n}. Press Continue to finish it. Bills already created won't be made again. · Continue billing |
| Already running / done | {period} is already being billed. · {period} is already billed. |
| Start error | We couldn't start billing. Nothing was created. Try again. |
| No households | Add households in Homeowners before billing. |
| No rate | Set the monthly dues in Settings before billing. |
| Late additions | {n} household(s) added since {period} was billed: {lots} · Bill for {period} · Don't bill |
| Late bill confirm | Bill {lot} {amount} for {period}, due {due date}? |
| Don't bill confirm | Don't bill {lot} for {period}? It will be billed with everyone from {next period}. |
| Start at zero | Start with everyone at ₱0.00 · Start every household at ₱0.00? You won't be able to load opening balances afterwards. |
| Statement ready notification | Your {period} statement is ready: {amount} due {due date}. |
| Reminder notification | {period} isn't billed yet. Open Collections to generate it. |
| Opening balances card | Opening balances · Load what each household owed before the portal, once, before the first billing. · Upload spreadsheet · Check file |
| Check result | {n} rows: {r} ready, {p} with problems |
| Row problems | {lot} isn't in the directory. · Amount must be a number, like 5400.00 · {lot} appears twice in the file. · Months owed must be a whole number. |
| Credit row (check result) | {lot}: credit of {amount} |
| Commit button | Load {r} opening balances (in flight: Loading…) |
| Statement line | Balance before {first period} · Credit before {first period} |
| Board note | View only. Board members can't change records. |
| Preview, deactivated count **(r5, G-14)** | 1 deactivated household is not billed. · {m} deactivated households are not billed. · (0: the sentence is left out) |
| Late additions **(r5, G-14)** | 1 household added since {period} was billed: {lot} · {n} households added since {period} was billed: {lots} (replaces "household(s)") |
| Stale household count **(r5, G-2)** | The number of households changed since you opened this preview. Check the new figures. |
| Undecided late additions **(r5, G-3)** | Decide on {n} household(s) added since {period} was billed before generating {next period} billing: {lots} (singular and plural as above) |
| Overdue at once **(r5, G-4, decision 7)** | These bills are due {due date}, which has passed, so they will show as overdue at once. |
| Stopped reminder **(r5, G-5)** | {period} billing stopped at {x} of {n}. Open Collections to finish it. |
| No opening choice **(r5, G-11)** | Load opening balances, or start everyone at ₱0.00, first. |
| Opening balances card **(r5, G-9)** | Opening balances · Load what each household owed before the portal, once, before the first billing. · Upload CSV file · Check file · Save your spreadsheet as CSV (comma separated), then upload that file. Columns: Block, Lot, Amount, Months owed (optional). (Replaces "Upload spreadsheet") |
| Late bill confirm, after a completed bulk correction **(r7)** | Bill {lot} {amount} for {period}, due {due date}? {period} was corrected by {signed total} per bill, so {lot} will owe {due amount}. · (for each run left out) The correction of {signed amount} on {date} is left out because it would take the bill below ₱0.00. ({signed total} is the sum of the runs applied; {date} is the run's finish date) |
| Late bill while a bulk correction runs **(r7)** | A correction of {period} is running. Bill {lot} after it finishes. (next to the disabled "Bill for {period}"; also the server refusal) |
| Late bill confirm out of date **(r7, SR3-2)** | {period} was corrected again since you opened this. Reload to see what {lot} will owe. · Reload |
| Statement ready notification, late bill after a correction **(r7)** | Your {period} statement is ready: {amount} due {due date}. ({amount} is the amount due after the corrections applied) |
| Opening dates fields **(r8)** | Balances as of (date) · First month to bill (month) · hint under "Balances as of": The date your records were worked out to. |
| Load confirm **(r8)** | Load {r} opening balances as of {date}? Billing starts with {first period}. You can't change these dates afterwards. · Load {r} opening balances (in flight: Loading…) · Cancel |
| Start at zero confirm **(r8, replaces the r1 confirm text)** | Start every household at ₱0.00? Billing starts with {first period}. You won't be able to load opening balances afterwards. · with the "First month to bill" field |
| Months never billed **(r8)** | {month} won't be billed by the portal. If households owe for it, include it in the opening balances. · (two or more) {month} and {month} won't be billed… / {month}, {month} and {month} won't be billed by the portal. If households owe for them, include them in the opening balances. · (none: left out) |
| Date errors **(r8)** | Pick a date up to today. · Pick a month after {as-of month}. · Pick a month up to {month after today}. · Pick a month from {month before today}. |
| Already loaded **(r8)** | Opening balances are already loaded. |
| Card, after the load **(r8)** | Balances as of {date} · First month billed: {first period} (start at zero: First month billed: {first period}) |
| Row problems, added **(r5, G-10)** | {lot}: nothing owed, no line added · Amount can't be more than ₱1,000,000.00. Check the amount. · Months owed must be a whole number, 0 or more. · Months owed can't be given for a credit. · (inactive) after a ready row for a deactivated household |

## r5 gap answers (TC-08)

Answers to QA's gaps in [TC-08](../test-cases/TC-08-monthly-billing-run-v1.md). One needed an owner decision (#7). Log: [GAP-ANSWERS-TC-05-11](../test-cases/GAP-ANSWERS-TC-05-11.md).

| Gap | Answer | Where |
|---|---|---|
| G-1 Board reaches Collections | Board R1 menu gains Collections (read-only card); REQ-002 r4 | Scenario G-1 |
| G-2 Household snapshot | Stale count refused at start; worker bills only households active since before `startedAt`; additions during the run become late additions. *Sol Arch to confirm* | r5 rules; scenarios G-2 |
| G-3 Undecided late addition | Next run refused until decided; preview lists it with both buttons | r5 rules; scenario G-3 |
| G-4 Catch-up bills overdue at once | **Owner decision 7, approved** ( keep the period's due date and warn in the preview) | Owner decisions; scenario G-4 |
| G-5 Reminder on a stopped run | Yes, its own text and id | r5 rules; scenario G-5 |
| G-6 Late bill notification | Yes, the same "statement is ready", once | r5 rules; scenario G-6 |
| G-7 Late bill rate | The period's run snapshot | r5 rules; scenario G-6 |
| G-8 Opening balances and totals | Yes, in the same transaction; credit lowers the balance only | r5 rules; scenario G-8 |
| G-9 File format | CSV only (REQ-003 rules: headings, encoding, limits, lot normalisation); columns Block, Lot, Amount, Months owed | Copy; scenario G-9 |
| G-10 Row rules | 0.00 accepted, no line; shared peso parser with a minus for credit; cap ₱1,000,000.00 per row; months owed whole, 0–999, not with a credit; deactivated households loaded and marked | Copy; outline G-10 |
| G-11 Before the opening choice | Button disabled with a reason; server refuses | r5 rules; scenario G-11 |
| G-12 Zero households | Refused by the server too, no run record | Scenario "No households to bill" (changed) |
| G-13 Go-live switch | Developer script on the owner's written approval, audited; guard covers runs, continue, late bills, skip | r5 rules; scenario G-13; REQ-006 sentence |
| G-14 Singular and zero | Copy given for each | Copy; outline G-14 |
| G-15 Deactivated household's people | No billing notification (confirmed) | r5 rules; scenario G-15 |
| G-16 Read rules | Stated for runs, month totals, config | r5 rules; scenario G-16 |
| G-17 Back-fill | Developer script plus a zero-missing data check; QA's "field added for a query" pattern passed to Sol Arch for LEARNINGS | r5 rules; scenario G-17 |
| G-18 Late bill month total | Incremented in the late bill's transaction. *Sol Arch to confirm* | r5 rules; scenario G-6 |

## Out of scope

- Correcting or cancelling a bill: [REQ-046](REQ-046-adjust-or-cancel-a-bill.md) (decision 5, in S2).
- Late penalties, interest and grace periods (D2).
- Emailing statements (story 19, R2).
- Month-by-month history from before the portal; the opening balance is one line.
- Different rates by lot, and one-off charges.
- Billing a deactivated household, or back-billing more than the latest period for a late addition.

## Open questions

| Question | Who decides |
|---|---|
| Does a household added mid-month owe the full month? (Recommended: full month or nothing, the treasurer's choice; no pro-rating) | HOA board |
| ~~What date are opening balances "as of", and which period is billed first (`config/billing.firstPeriod`)?~~ **(r8) Closed as a requirement:** the treasurer enters both (decision 8). The real values are entered at go-live | Treasurer, at go-live |
| **(r8)** ~~Is there an earliest allowed "First month to bill"?~~ **Closed** (Sol Arch review should-fix 1, 2026-12-13): no earlier than the month before today's Manila month, checked on the server for both `commitOpeningBalances` and `startAtZero` | Sol Arch (closed) |
| Will the office fill the optional "Months owed" column? (Stored now; R2 collection notices use it) | Treasurer |
| Who keeps the current records of what each household owes, and in what format? | Admin office and treasurer |
| **r7:** once REQ-024 closes months, a late addition for a period whose month is closed can only be "Don't bill". Acceptable, or should a late bill count in the month it is made? (Not reachable in R1) | REQ-024 review, with the treasurer |
| **r7:** REQ-046 follow-ups still to do in other approved REQs: REQ-006 (`billing.bulkAdjusted`; `billing.lateBill` payload `appliedRunIds`/`skippedRunIds` and display text, SR3-8), REQ-007 (shared parser, malformed commas refused, SR3-4), REQ-009 ("Cancelled", correction lines), REQ-011 (two event codes), REQ-012 and REQ-014 (`oldestUnpaidDue`), REQ-015 (`summariseOpenBills` returns `oldestUnpaidDue`; new writers); R2: REQ-022 (category map by dotted path) and REQ-024 (`closeMonth`/`reopenMonth` change only their own fields; other closed checks), SR3-1, SR3-6 | BA, each as its own revision |

## Sol Arch review

Questions for Sol Arch (from the BA, r1):

1. Confirm the run record and deterministic ids make double-press, two devices and a resumed run safe, and that totals are updated exactly once per bill on a resume.
2. Opening balance as a `bills` document with kind `opening` (so the statement and aging treat it like any bill) versus a separate field.
3. Notification fan-out: about 623–1,200 notification writes per run. Acceptable, given SA-001 §4.4 item 8 avoids fan-out for announcements?
4. The reminder needs a small daily scheduled job on the 1st; is that within the same `onSchedule` function as Option B?

**BA size estimate (Sol Arch to confirm):** M. Billing run about 3 person-days with Claude Code; opening balances +1.5–2 days (reuses REQ-003's import pattern). Bill correction (decision 5), if added: M, sized separately.

### Sol Arch findings (2026-11-28, draft)

*Sol Arch, 2026-11-28, draft.* Reviewed against SA-001 r3 Flow 4, §3, §4.2 (`bills`, `billingRuns`, `monthlyTotals`, household totals), §4.4 item 1, R-8, R-11 and R-15; approved REQ-003 (import pattern, `createHousehold`); RELEASE-PLAN conflicts C1 and C4. Baselines: `docs/sa-001-architecture` at `e28d9bc`, `docs/req-005-045` (uncommitted).

**Verdict: Supports Option A (D8 = manual in R1), with changes.** Deterministic bill ids plus a run record make double presses and two devices safe, as the BA expects. Four design gaps remain:

1. "Stopped" is a status nobody writes when a function crashes.
2. Totals must be raised in the same transaction as each bill, or a resumed run counts some bills twice.
3. "Late additions" needs a field to query on.
4. Negative opening balances don't fit as bills.

Separately, **deterministic ids mean a wrong bill can never be "re-run"**. This is why the correction story is needed, and why it must be built as adjustments (see the view at the end).

#### Options

| Option | Feasible? | Cost (BA) | Sol Arch |
|---|---|---|---|
| A: treasurer runs it with a preview and a reminder | Yes | Moderate | **Agree** for R1, while no correction exists |
| B: automatic on the 1st | Yes | +0.5 day | Agree. The same worker on a schedule; switching later is a setting |
| C: both | Yes | Most | Agree with the downside |

#### Answers to the BA's questions

1. **Double press, two devices, resume: safe, with this design.**
   - **Start:** callable `startBillingRun({period, expectedRateCentavos})`, treasurer only. In one transaction it:
     - refuses if `billingRuns/{period}` exists;
     - refuses if `period` isn't exactly the month after the last completed run (or the first period, below);
     - refuses if today (Asia/Manila, `shared/domain/dates.js`) is before the 1st;
     - refuses if `config/payment.monthlyDuesCentavos != expectedRateCentavos` (the preview went stale);
     - otherwise creates the run with the rate snapshot, `status: running`, `leaseUntil` and `cursor: null`.

     It then enqueues a **task-queue worker**. Scheduled and task-queue functions may run for up to 30 minutes, callables up to 60 ([manage functions](https://firebase.google.com/docs/functions/manage-functions)). 623 households take a few minutes.
   - **Worker:** reads active households in pages of 100, ordered by id from `cursor`. For **each household, one transaction** reads `bills/{period}_{hh}`, then:
     - if the bill exists, it skips the household;
     - otherwise it creates the bill, raises `households.billedCentavos` / `balanceCentavos`, sets `households.billedThrough = period`, and writes that household's notifications (deterministic ids, below).

     **Totals therefore rise exactly once per bill, even on a resume,** because the bill's existence and the increment are one atomic step. After each page, the worker (the only writer to the run) updates `createdCount`, `cursor` and `heartbeatAt`. A batched write without the existence check would double-count on a resume; don't use one.
   - **Finish:** `monthlyTotals/{period}.billedCentavos` is **set** (not incremented) from a `sum()` aggregation over the period's bills, so it is idempotent. Then come `status: completed`, `auditLog`, and the "Done" line.
   - **"Stopped" is derived, not stored.** A crashed worker writes nothing, so the screen shows "stopped" when `status == running` and `heartbeatAt` is older than 5 minutes. `continueBillingRun({period})` takes the lease in a transaction (refusing if another worker holds a live lease) and re-enqueues from `cursor`. It is the same principle as "expired" invites (REQ-004 review).
2. **Opening balance as a bill: yes for amounts above zero; no for credit.**
   - `bills/opening_{householdId}`, `kind: opening`. `period` is the month before the first billed period, so ordering by `period` works (a literal "opening" would sort wrongly). `dueDate` is the "as of" date, so it is overdue at once, as decision 3 says. It also carries an optional `monthsOwed` for R2 aging.
   - **A negative opening amount is not a bill.** A "bill" of −₱1,200.00 breaks the oldest-first allocation and the status words. Store it as `kind: openingCredit`, which the ledger adds to the payment pool, shown as "Credit before {first period}". This depends on REQ-009 decision 2 (SA-001 Q12, keep credit). If the owner refuses credit, refuse negative rows in the import.
   - Commit is a callable in the REQ-003 pattern: preview, then commit, with `importRuns/{id}` and an idempotent `opening_{hh}` id. It is refused once any run exists.
3. **Fan-out: acceptable.** That is about 623–1,250 notification writes a month, against a free allowance of 20K writes a day (SA-001 §7). Announcements avoid fan-out because they would multiply per post, and the reads array risks the 1 MiB limit. A monthly per-person statement doesn't. **Notification ids must be deterministic** (`stmt_{period}_{householdId}_{uid}`), or a resumed page creates duplicates.
4. **Reminder: a separate tiny `onSchedule`** at `0 9 1 * *`, `timeZone: Asia/Manila`. If `billingRuns/{period}` doesn't exist, it notifies each treasurer with id `billrem_{period}_{uid}` (sent once by construction). Option B would be a second schedule at 00:10 calling the same start logic. Keep them as two small functions, not one with branches (S3776).

#### Required changes (for the BA to apply)

> **BA note (r3):** all eight are applied above: 1 and 2 in Data changes, with the S1 cross-REQ impact on REQ-003 called out; 3 as "First billing without opening balances" and the first-period open question; 4 as "The rate changed after the preview opened"; 5 in the interrupted-run scenario; 6 in the opening-balance scenarios and copy ("{lot}: credit of {amount}", reworded from Sol Arch's draft copy for plain English); 7 using the bulk wording, because the owner approved REQ-046 with bulk by period; 8 as the deactivation and reactivation scenarios. Answers 1–4 (start/continue callables, lease, worker, deterministic notifications, reminder schedule) and the production guard are in Data changes. None conflicts with an approved decision.

1. **Data changes: add `households.billedThrough`** (`YYYY-MM`, or `""` for never billed), written only by the billing functions. "Late additions" becomes the query `active == true && billedThrough < latestPeriod` (index `active, billedThrough`). **"Don't bill" sets `billedThrough = period`** with audit `billing.skip`. Drop `billingRuns.skipped[]`. **Cross-REQ impact:** REQ-003's `createHousehold` and `commitHouseholdImport` (approved) must set `billedThrough: ""`, because Firestore range filters skip documents that lack the field. List this for the BA and the S1 test plan (TC-03).
2. **Remove "overdue count" from the household totals this REQ writes.** It goes stale with the calendar, not with writes. This is conflict C4; I support the rule "worked out when read". Totals stored: `billedCentavos`, `paidCentavos`, `balanceCentavos`, `pendingCentavos` (REQ-010).
3. **Add scenario "First billing without opening balances".** The card says "Load opening balances, then generate your first billing", but some HOAs have none to load. Add a choice "Start with everyone at ₱0.00", with a confirm. It sets `config/billing.firstPeriod` and closes the opening-balance load, exactly as committing a load would. Also add "Choose the first period to bill" (open question, treasurer).
4. **Add scenario "The rate changed after the preview opened".** The run is refused with "The monthly dues changed since you opened this preview. Check the new figures." Nothing is created.
5. **Scenario "An interrupted run…":** reword the Given as "Given the December 2026 run has made no progress for 5 minutes after 410 of 623 bills". Add "And two treasurers pressing Continue at once start one worker".
6. **Scenario "Opening balances":** amounts below zero follow answer 2. Add "{lot} owes credit of {amount}" to the preview. Add an optional "Months owed" column (stored; R2 aging needs it, per the BA's own open question).
7. **Copy:** "Bills can't be changed after they're created" is true only until the correction story ships. If the owner adds it, change it to "Check the figures: a wrong bill can only be corrected one household at a time, with a reason." (or to the bulk form, if bulk is built).
8. **A household deactivated during a run** may or may not be billed, depending on whether its page was read before the change. Say so under the scenario. A household reactivated later appears under late additions for the latest period only (no back-billing; already out of scope).

#### Risks not covered

- **A wrong rate across 623 households with no correction.** See the view below. While no correction exists, the preview and the stale-rate refusal are the only guards.
- **Stale references:** the preview's rate (change 4) and the household list (change 8). Both covered.
- **Deletes:** a bill is never deleted (CS-15). It is referenced by allocation, aging, notices (R2) and `monthlyTotals`.
- **Existing data:** opening balances (answer 2). Which office records they come from is the BA's open question. Without it, R1 can't go live with real balances.
- **Identity keys:** `{period}_{householdId}` is unique by construction, and so is `opening_{householdId}`.
- **Time zone (R-15):** "Available from Dec 1" and the due date are computed in Asia/Manila. Tests at 23:59 / 00:00 Manila, and on a server clock in UTC.
- **Multiple environments:** staging runs bill fake households only. The worker refuses to start if the project id ends in `-prod` and `config/billing.goLive` isn't set. That prevents a test run against production before the office has checked the opening balances.
- **Scale and cost:** about 623 transactions (about 3 reads and 3–4 writes each) plus up to 1,250 notifications: about 2K reads and 3.5K writes a month. At 10× households it is still within one 30-minute task.
- **Observability:** SA-001 §8.3's alert ("not completed by 02:00") suits Option B. For Option A, alert on "running with a heartbeat older than 10 minutes" and "period not billed by the 5th".

#### Size

**L, 5–6 person-days with Claude Code (BA: about 4.5–5).** That is: start/continue callables with the lease and the stale-rate check (1); the worker with per-household transactions, deterministic notifications, the resume test and a concurrency test of 10 parallel starts (1.5); late additions and skip (0.5); the reminder job (0.25); opening-balance preview and commit with credit rows and months owed (1.5); card states and Playwright (0.75–1.25).

#### View on the BA's proposed gap: "Correct or cancel a bill" (for S2)

> **BA note (r4):** the owner approved this on 2026-11-28 (decision 5). It is [REQ-046 Adjust or cancel a bill](REQ-046-adjust-or-cancel-a-bill.md), in S2, with the bulk correction by period.

**Recommendation: add it to R1 as a new REQ (next free number), size M, 2.5–3.5 person-days. Ship it before the first production billing run, so in S2 or at the latest S3.** Without it, the only fix for a wrong bill is a developer editing the database by hand. That bypasses the audit log (REQ-006), and the owner has already been told no one can edit records.

**Design constraints I would hold it to:**

- **A bill is never edited or deleted, and never re-created.** Its id `{period}_{householdId}` is deterministic, so a cancelled bill would block re-billing the period anyway. A correction is an **adjustment line**: `billAdjustments/{id}` with `billId`, `householdId`, `amountCentavos` (negative reduces; "cancel" is minus the bill's full amount), a reason code plus a note, `by`, `at`, and **the month in which it is made**. That matches conflict C1's rule for voids (a minus line in the month it is made; closed months untouched), so REQ-023/024 treat corrections and voids alike.
- **Callable `adjustBill({billId, amountCentavos, reason, seenUpdatedAt})`**, treasurer only, with two guards (CS-5). In one transaction it:
  - refuses if the bill changed since the screen loaded;
  - refuses if the adjustment takes the bill below ₱0.00;
  - adds to `bills.adjustedCentavos` (the original `amountCentavos` stays);
  - updates the household totals;
  - writes `auditLog` `bill.adjusted`.

  The ledger uses `amount + adjusted`. If the bill was already paid, the reduction becomes credit automatically, under REQ-009 decision 2.
- **Bulk "correct every {period} bill by {amount}"** is the case that matters most: a wrong rate billed to every household. It reuses the billing worker (its own run record, per-household transactions, a deterministic adjustment id `adj_{period}_{runNo}_{hh}`). It adds about 1 day. I recommend including it; otherwise the treasurer makes 623 single corrections.
- **Homeowner side:** the statement shows "Corrected: −₱200.00 ({reason})", and each linked person gets a notification. Free-text notes are staff-only; homeowners see the reason code's wording.

#### Size with mock-up reuse (2026-11-28, replaces the size above)

**4.5–5.5 person-days with Claude Code** (was 5–6). Re-sized under the owner's rule to reuse what is already in the repo (L-006), in [REVIEW-sizing-reuse.md](../architecture/REVIEW-sizing-reuse.md), approved by the owner on 2026-11-28 ("APPROVED — FINAL: sizing reuse review, merge it").

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.25 · 0.25–0.5 · 0.5 · 3–3.5 · 0.5–0.75
- **Reuses:** Port: "Monthly billing" card in `aColl()` 801–802 and the `genBilling` confirm 1387–1388. Extend: the card states (603). New: opening balances, built on REQ-003's import preview (604). The billing worker, lease and resume are all BE

**r7 size (Sol Arch, 2026-12-13): unchanged, 4.5–5.5 person-days.** The r7 late-bill work (applying completed bulk corrections, dating, skip, closed check, `seenLastRunNo`) is sized in [REQ-046](REQ-046-adjust-or-cancel-a-bill.md) (decision 9 (a), now 4.25–5.5 days in total), so it isn't counted twice. The finish merge, `adjustmentCount` and the parser's comma rule cost about 0.

### Sol Arch review of r7 (draft, 2026-12-13)

*Sol Arch, 2026-12-13, read-only review of REQ-008 r7 with REQ-046 r3 and [GAP-ANSWERS-TC-46](../test-cases/GAP-ANSWERS-TC-46.md) (commit `c0ffca6`).* **Verdict: supports, no must-fix.** The finish merge (NG-19) and the late-bill rules are right. Applied in r7.1:

| Finding | Severity | How it was handled |
|---|---|---|
| SR3-1 "Every other writer increments" is wrong for REQ-024's `closeMonth`/`reopenMonth` and REQ-022's category map | should-fix | Reworded in the r7 rules and the Monthly totals row: each writer changes only its own fields, never the whole document or a whole map. Follow-ups for REQ-022 and REQ-024 listed in REQ-046 |
| SR3-2 The late-bill confirm can go stale | should-fix | `seenLastRunNo` check (item 1), copy row and scenario "The late-bill confirm is out of date" |
| SR3-4 The shared parser changes this file's behaviour | should-fix | r7 rules "One peso parser": malformed commas refused; scenario added; TC-08 G-10 gains a row |
| SR3-5 Extra reads fit; a third writer of the same correction | should-fix | Runs read by id; one `monthlyTotals` write when the months match; items 3–5 use `applyCorrectionInTx()` |
| SR3-6 Other closed checks and the refusal copy | nit | Line added: carried by REQ-024. "Don't bill only" stays an open question for the REQ-024 review |
| SR3-7 Note authorship on late lines | nit | Item 4: `by` names the note's author; `cancel: false` |
| SR3-8 The left-out run isn't in the log line | nit | Item 6: payload arrays; REQ-006 follow-up adds the display text |

**Departures accepted by Sol Arch:** NG-2 (left-out runs on `billing.lateBill`), NG-5 ("₱" and exact thousands commas, one shared parser). **REQ-046 decision 13:** Sol Arch agrees with (a), no board notification for a late bill's correction.

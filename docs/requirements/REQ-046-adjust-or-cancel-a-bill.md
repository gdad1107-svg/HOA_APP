# REQ-046: Adjust or cancel a bill

| | |
|---|---|
| Raised by | Owner decision REQ-008 #5: "YES add the 'Adjust or cancel a bill' story to S2" ("Approve all as shown", 2026-11-28) |
| Epic | [EPIC-002 Billing and statement](../epics/EPIC-002-billing-and-statement.md) |
| Backlog story | New: not in the backlog's numbered list. Raised as a gap in REQ-008 (decision 5) and RELEASE-PLAN ("No story to correct or cancel a wrong bill") |
| Status | **Approved** by the owner, 2026-12-13 ("Approve, D13 = (a) (Recommended)"), r3.1 with decision 13 = (a). TC-46 gaps answered. Sol Arch reviewed r3 on 2026-12-13: supports, no must-fix; his should-fixes and nits are applied (see "Sol Arch review of r3"). r2 was approved by the owner, 2026-12-07 ("Approve all as shown"), with all 12 recommendations accepted; decisions 1–12 are unchanged in r3. Added to S2 by owner decision (REQ-008 #5, 2026-11-28). Sol Arch review approved by the owner, 2026-11-29 ("Approve, fix 2 first") |
| Mockup | In the [REQ-005 to REQ-011 mockup](../mockups/req-005-011-mockup.html), REQ-046 tab. Correct one bill: [46A](../mockups/req-005-011-mockup.html#s46A) where it starts, [46A2](../mockups/req-005-011-mockup.html#s46A2) form, [46A3](../mockups/req-005-011-mockup.html#s46A3) confirm, saving and saved, [46A4](../mockups/req-005-011-mockup.html#s46A4) cancel (₱108,000.00 opening balance), [46A5](../mockups/req-005-011-mockup.html#s46A5) form errors incl. over ₱100,000.00 and below zero, [46A6](../mockups/req-005-011-mockup.html#s46A6) desktop and admin office read-only. Correct every bill: [46B](../mockups/req-005-011-mockup.html#s46B) form and period picker, [46B2](../mockups/req-005-011-mockup.html#s46B2) preview, [46B3](../mockups/req-005-011-mockup.html#s46B3) progress, stopped, done with left-out. Homeowner: [46C](../mockups/req-005-011-mockup.html#s46C) "Corrected: …" line and "Cancelled". Refused: [46D](../mockups/req-005-011-mockup.html#s46D) own household, [46D2](../mockups/req-005-011-mockup.html#s46D2) role removed, bill changed, month closed, [46D3](../mockups/req-005-011-mockup.html#s46D3) period still being billed not offered, already running, preview changed, [46D4](../mockups/req-005-011-mockup.html#s46D4) board view. **r3:** [46D5](../mockups/req-005-011-mockup.html#s46D5) ₱0.00 bill (no cancel), no reason, note counter, Escape, unknown outcome; [46D6](../mockups/req-005-011-mockup.html#s46D6) bulk with nothing to correct, bulk role removed; [46F](../mockups/req-005-011-mockup.html#s46F) late bill after a bulk correction (REQ-008 r7). Alternatives for comparison: [46C2](../mockups/req-005-011-mockup.html#s46C2) decision 8 (b) "Paid", [46E](../mockups/req-005-011-mockup.html#s46E) decision 9 (b) late-bill warning |
| Architecture | Sol Arch's view in [REQ-008 review](REQ-008-monthly-billing-run.md#view-on-the-bas-proposed-gap-correct-or-cancel-a-bill-for-s2): adjustment lines, never edits; RELEASE-PLAN conflict C1 (a minus line in the month it is made); SA-001 §4.4 item 1 (totals kept by functions), R-11; Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-008 (bills, billing worker), REQ-009 (statement and ledger, credit), REQ-006 (activity log). Also uses REQ-011 (notifications) |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft, from the owner's decision and Sol Arch's design constraints · r2, 2026-12-07: Sol Arch's 14 required changes and cross-review note applied (own household refused, ordered repeat and stale checks with `adjustmentCount`, cancel with no limit, bulk for dues bills of completed periods only, count-plus-sum stale check, month total once per bulk run, note in a staff-only document, board sees corrections in the log and billing card and is notified, "Cancelled" status, late bills after a bulk correction, `openBills`/`oldestUnpaidDue`/`totals/receivables` kept in step); 12 scenarios added; size 4–5.25 days; owner decisions rewritten (11 open) · r2.1, 2026-12-07: mock-up screens 46A–46E drawn; gaps found while drawing closed in the copy of record (form button "Continue", cancel dialog, "{status} · {amount} left", bulk count with bills left out, opening-balance wording, the staff note line); "still being billed" copy and scenario replaced by "not offered" (decision 10's picker makes it unreachable); Sol Arch's R1/R2 write order applied (R1 writes `oldestUnpaidDue`, `totals/receivables` left to REQ-018) as new decision 12 (12 open) · r2 approved by the owner, 2026-12-07 ("Approve all as shown") · **r3, 2026-12-13: answers TC-46 v1.1 gaps NG-1 to NG-19** (owner: "Yes, approve and send", 2026-12-13), log in [GAP-ANSWERS-TC-46](../test-cases/GAP-ANSWERS-TC-46.md): the note document is always written and stores the request's shape (`cancel`), so a cancel retry returns the saved line; the bulk note moves to a staff-only `billAdjustmentRunNotes`; late-bill correction lines are dated in the month the late bill is made and raise that month's total; a completed run that would take a late bill below ₱0.00 is left out for that bill; "Cancel this bill" is not offered at ₱0.00 and is refused by the server; any bill at ₱0.00 reads "Cancelled"; the stale check applies to cancel; one amount parser (accepts "+", "−", "₱" and thousands commas); note length in code points with a counter; Escape; "Pick a reason."; an unknown-outcome save message; bulk start refused at 0 bills; progress never reads past its total. NG-19 is answered in REQ-008 r7. New scenarios tagged `@r3-new`; changed ones `@r3-changed`. **New owner decision 13** (board told of late-bill corrections) · **r3.1, 2026-12-13: Sol Arch's review of r3 applied** (supports, no must-fix): every `monthlyTotals` writer changes only its own fields (SR3-1); bulk start repeat key `startRequestId` (SR3-3); one shared peso parser core (SR3-4); one write helper `applyCorrectionInTx()` for the three writers of a correction (SR3-5); late-bill confirm stale check `seenLastRunNo` (SR3-2, in REQ-008 r7); `cancel: false` and note authorship on bulk and late notes (SR3-7); follow-ups for REQ-006, REQ-007, REQ-022, REQ-024; size 4.25–5.5 days · approved by the owner, 2026-12-13 ("Approve, D13 = (a) (Recommended)") |

## Owner decisions

**Approved by the owner**: decisions 1–12 on 2026-12-07 ("Approve all as shown"); decision 13 on 2026-12-13 ("Approve, D13 = (a) (Recommended)"). Every recommendation below is accepted. Each row is a question for the owner, with the options, the BA's recommendation (Sol Arch's where he gave one) and why. Marks: **new** (raised by the Sol Arch review), **changed from Dn** (the r1 recommendation has changed), **confirmed** (r1 recommendation stands, Sol Arch agrees). The approach itself (correction lines in the month they're made, never edits, bulk by period) was decided by the owner in REQ-008 #5. Approved REQs are not edited here; the revisions they would need are listed under "Follow-up revisions to approved REQs" below.

| # | Question | Options | Recommended, and why | Mark · flags |
|---|---|---|---|---|
| 1 | Which option? | A: one bill or a whole period, as correction lines · B: one bill at a time only · C: no screen, a developer script on written request | **A.** The owner already chose bulk by period (REQ-008 #5). Sol Arch: the bulk part reuses REQ-008's worker, lease and resume pattern. C would make the developer a writer of money records in production (ADR-005) | Confirmed |
| 2 | May a correction raise a bill, and what limit applies? | (a) Raise and lower, ₱100,000.00 limit per correction, **no limit on "Cancel this bill"** · (b) the same limit on everything, cancel included · (c) lower or cancel only | **(a).** A rate entered too low is as likely as too high, and raising costs nothing extra. The limit only catches typing mistakes; an opening balance can exceed ₱100,000.00 (60 months × ₱1,800.00 = ₱108,000.00) and must still be cancellable. Cancel sends no amount: the server takes minus the due amount at that moment | Changed from D2 (cancel has no limit) |
| 3 | Which reasons can the treasurer pick? | Wrong rate · Billed in error · Waived by the board · Other, with a note required for "Waived by the board" and "Other" · or a free-text reason only | **The four reasons.** The homeowner sees the reason's wording, never the note, so the reason must be from a fixed list | Confirmed · **Board:** the format of the resolution reference for a waiver |
| 4 | Who corrects, and who sees corrections where? | (a) Treasurer corrects; admin office sees corrections read-only on statements; **board sees them in the activity log, on the billing card's bulk runs and in its notification (decision 7), not on statements** · (b) as (a) but the board also sees household statements | **(a).** Approved REQ-009 keeps the board out of bills in R1. (a) gives the board oversight without opening every household's statement | Changed from D4 · (b) would change **REQ-009** (board read on bills) |
| 5 | How is a mistaken correction undone? | A second correction the other way (reason "Other" plus a note) · an "undo" that deletes the line | **A correction the other way.** Nothing is ever deleted (CS-15); both lines stay visible | Confirmed |
| 6 | May a treasurer correct their **own household's** bill? | (a) No: another treasurer must do it; with only one treasurer it waits for a second, whom the board names before go-live · (b) Yes, but every board member is notified and the log marks it | **(a).** Lowering your own dues is the easiest way in the app for one person to take money, and nothing shows in the bank. Same rule as REQ-012 decision 3 and 7 and REQ-014 decision 4. A bulk correction still includes the treasurer's household, since every bill gets the same amount | New · **Board:** name a second treasurer before go-live (already needed by REQ-012 decision 7) |
| 7 | Is every board member notified of each correction? | (a) Yes, in-app, for each single correction and each bulk run: lot, period, amount and reason, never the note · (b) No, the activity log is enough | **(a).** Same as REQ-014 decision 8 for voids: a correction lowers what a household owes, the same risk as a void. About 0 days with REQ-011's helper | New · changes **REQ-011** (new event code) |
| 8 | What status does a bill read when a correction brings it to ₱0.00 and nothing was paid? | (a) **"Cancelled"** · (b) "Paid", as REQ-009's list stands | **(a).** "Paid" tells the homeowner they paid when they didn't (CS-12) | New · changes **REQ-009** (one word added to its approved status list) |
| 9 | A household billed late for a period that was bulk-corrected: how does its bill get the correction? | (a) `billHousehold` adds every completed bulk correction of that period to the new bill in the same transaction, and refuses while a bulk correction of the period is running · (b) the late-bill preview warns "{period} was corrected by {amount} per bill on {date}. Correct this bill too." and the treasurer does it by hand | **(a).** Otherwise the late bill comes in at the wrong rate again and nobody notices. About +0.25 day | New · (a) changes **REQ-008** (late bills); (b) changes REQ-008's late-bill preview copy |
| 10 | What can a bulk correction cover? | (a) Dues bills only, for any period whose billing run has completed, picked from a list, latest first; refused while that period's billing run is running · (b) also opening balances | **(a).** Opening balances carry the month before the first billed period, so a bulk run would catch them by accident; each is a different amount anyway | New |
| 11 | Do corrections of an **opening balance** count in the month's totals? | (a) No: the line is listed and dated in the month it is made, but `monthlyTotals` doesn't change · (b) Yes, like dues corrections | **(a).** REQ-008 r5 keeps opening balances out of month totals ("they are not a month's billing"). Counting a correction of old arrears would make that month's billed figure and collection rate look wrong | New · **Treasurer with the accountant:** how corrections show in REQ-023, REQ-024 and REQ-039 (Open questions) |
| 12 | REQ-046 is R1, but `oldestUnpaidDue` and `totals/receivables` were defined in REQ-018 (R2, paused). Which does R1 write? | (a) **Split:** R1 writers write `oldestUnpaidDue`; `totals/receivables` is not written in R1, and REQ-018 adds `receivablesDelta` to every writer and fills the document with a one-off recount before its page deploys · (b) R1 writers write both from the start · (c) R1 writes neither; REQ-018 back-fills both | **(a), Sol Arch's split (2026-12-07).** `oldestUnpaidDue` is `openBills[0].dueDate` from the same `summariseOpenBills()` call: no new writer, under 0.1 day, and no back-fill of every household later. `totals/receivables` is a kept total updated on every write, with contention on the billing run, and no R1 screen reads it, so in R1 it would be written and never read. Its fill risk (a write landing during the recount) is handled in REQ-018: writers first, recount in a quiet window agreed with the treasurer, a clean nightly check before the page goes live | New · changes **REQ-008, REQ-012, REQ-014, REQ-015** (`oldestUnpaidDue`); REQ-018 grows by about 0.25 day (fill script, staging dry run, check) |

**New in r3, open for the owner** (from TC-46 gap NG-1; decisions 1–12 above stay as approved):

| # | Question | Options | Recommended, and why | Mark · flags |
|---|---|---|---|---|
| 13 | A household billed late for a period that was bulk-corrected gets the correction on its new bill (decision 9 (a)). Is every board member notified of that late-bill correction? | (a) **No**: the board was already told of the bulk run (decision 7), and the late bill's correction appears in the activity log as "{name} (Treasurer) corrected the {period} bill of {lot} by {signed amount}" · (b) Yes: one notification per board member per late bill, "{lot} was billed late for {period} with the {signed amount} correction applied." | **(a).** Decision 7 is there so that no one can lower what a household owes unseen. Here nobody chooses an amount: the late household gets exactly the per-bill correction the board was already told about, worked out by the server. A second notice per late bill tells the board nothing new and teaches them to skim. The log entry keeps it visible to anyone who checks. Cost is about 0 days either way (REQ-011's helper) | New (r3, NG-1) · (b) adds a REQ-011 event code · **Owner: (a), 2026-12-13** |

**Follow-up revisions to approved REQs** (not edited here; each needs its own revision once the owner decides):

| REQ | Revision needed | From |
|---|---|---|
| REQ-008 | Late bills: `billHousehold` applies completed bulk corrections and refuses while one runs (only if decision 9 (a)); or the late-bill preview warning (9 (b)). The billing worker's lease and page loop become a helper shared with the bulk correction. Bill row: add `adjustmentCount` (missing counts as 0, no back-fill). The billing worker and `commitOpeningBalances` write `oldestUnpaidDue`. **r3 adds:** late-bill lines dated in the month made, with that month's total, runs that would go below ₱0.00 left out (NG-1, NG-2); the run's finish merges into `monthlyTotals`, never overwriting corrections (NG-19). **Drafted as REQ-008 r7** (for owner approval) | Decisions 9, 12; Sol Arch change 2; NG-1, NG-2, NG-19 |
| REQ-009 | Status word "Cancelled" (decision 8); **r3:** for **any** bill whose due is ₱0.00, paid or not, with the paid money shown as credit (NG-4). Period cards show "Corrected: {signed amount} ({reason})" lines, with "Note: {note} · {name}" under them for staff only. A corrected period with something still due reads "{status} · {amount} left". Board on statements only if decision 4 (b) | Decisions 4, 8 |
| REQ-011 | Event codes: the homeowner's "Your {period} bill was corrected" (link `dues`) and the board's correction notification (decision 7), **r3:** link Activity log filtered to Billing, for single and bulk alike (NG-7) | Sol Arch changes 11, 14; NG-7 |
| SA-001 | Follow-up 1 gains a fifth collection, `billAdjustmentRunNotes` (NG-10) | NG-10 |
| REQ-006 | Add `billing.bulkAdjusted` to the allow-list (type Billing, target type `bill`). `bill.adjusted` is already listed. **r3.1 (SR3-8):** the `billing.lateBill` payload gains `appliedRunIds` and `skippedRunIds` (ids only, never the note), and its display line adds " · {n} correction(s) left out (would go below ₱0.00)" when `skippedRunIds` isn't empty, so the board sees it without the raw payload | Sol Arch change 14; NG-2, SR3-8 |
| REQ-007 | **r3.1 (SR3-4):** the shared peso parser becomes one core, `parsePesoToCentavos()` in `shared/domain/money.js`, also used by corrections; malformed commas ("1,80") are now refused in the dues field. TC-07 gains a "1,80" row | NG-5, SR3-4 |
| REQ-022 (R2, paused) | **r3.1 (SR3-1):** `expensesByCategoryCentavos` is written entry by entry by its dotted path (e.g. `expensesByCategoryCentavos.utilities`), never by passing the whole map | SR3-1 |
| REQ-024 (R2, paused) | **r3.1:** `closeMonth` and `reopenMonth` update or merge only their own fields, never set the whole `monthlyTotals` document (SR3-1); its test plan has one case per setter. Admin office reads `billAdjustments`, `billAdjustmentNotes` and `billAdjustmentRunNotes` (decision 4), still no `monthlyTotals` (SR3-9). Carries the closed checks on `startBillingRun`, the billing finish and `closeMonth`, with the late-bill refusal copy (SR3-6) | SR3-1, SR3-6, SR3-9 |
| REQ-012 | `decidePayment` writes `oldestUnpaidDue` (from `summariseOpenBills()`) | Decision 12 |
| REQ-014 | `voidReceipt` writes `oldestUnpaidDue` (from `summariseOpenBills()`) | Decision 12 |
| REQ-015 | `summariseOpenBills` returns `oldestUnpaidDue`. `adjustBill` and the bulk worker join the writers of `openBills` and `oldestUnpaidDue` | Sol Arch cross-review note; decision 12 |

## Problem

Bills are created by the billing run (REQ-008) with a fixed id per household and period, so a wrong bill can't be re-run, edited or deleted. A wrong rate billed to 623 households, or a lot billed that shouldn't have been, would otherwise stay wrong. The only fix would be a developer editing the database by hand, which bypasses the activity log (REQ-006) and breaks the promise that no one edits records.

Who has the problem: the [Treasurer](../product/PERSONAS.md#treasurer), who must fix the mistake, and every [Homeowner](../product/PERSONAS.md#homeowner) whose balance shows money they don't owe, which is exactly the enquiry the statement is meant to remove.

**How often:** rarely, perhaps a few times a year for single bills, and hopefully never for a whole period. When it happens it is urgent, because it is visible on every affected statement at once.

**What "correct" means here:** the original bill stays as it was. A correction is a separate line, dated in the month it is made, that adds to or takes away from the bill. "Cancel" is a correction of minus the bill's full due amount. A closed month (REQ-024) is never touched, which is the same rule as voids (conflict C1).

## Options

### Option A: Correct one bill or a whole period, as adjustment lines (recommended)

- **How it works:** on a household's statement, staff press "Correct this bill" on a period, enter the amount of the correction (or press "Cancel this bill"), pick a reason and confirm. For a wrong rate across a period, Collections → Monthly billing shows "Correct every {period} bill" with an amount per bill, a preview ("623 bills, −₱200.00 each, −₱124,600.00 in total") and progress, like the billing run.
- **Where it lives:** Statement (staff view of a household, REQ-009) for one bill; the Monthly billing card for a period.
- **Cost:** moderate. **4.25–5.5 person-days** (r3, Sol Arch 2026-12-13; was 4–5.25) for single and bulk together (Sol Arch's size with mock-up reuse, including the cross-review addition; see "Size with mock-up reuse" under Sol Arch review). If decision 9 (b) is picked, the total is unchanged (0.25 day moves from back end to screen).
- **Excludes:** homeowners and the admin office (read-only); the board (sees corrections in the activity log and on the billing card, decision 4); the treasurer's own household for single corrections (decision 6).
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

**46b.** As a treasurer, I want to correct every dues bill of one billed period by the same amount in one step, so that a wrong rate is fixed for all households at once, including households billed late for that period.

**46c.** As a board member, I want to be told of every bill correction and see it in the activity log, so that no one can lower what a household owes unseen.

46a ships first and is useful on its own; 46b reuses 46a's checks; 46c is a notification and log entry on top of either.

## Acceptance criteria (Option A)

```gherkin
Feature: Correcting a bill

  Background:
    Given Carmela Cruz holds the treasurer role and is linked to Blk 2 Lot 7
    And today is Dec 8, 2026 in Manila
    And Blk 5 Lot 1 was billed ₱1,800.00 for December 2026, due Dec 31, 2026

  Scenario: Lower one bill
    When Carmela opens Blk 5 Lot 1's statement and presses "Correct this bill" on December 2026
    And she enters -200, picks "Wrong rate", adds the note "Rate was ₱1,600 for this lot" and presses "Continue"
    Then she sees "Correct Blk 5 Lot 1's December 2026 bill by −₱200.00? It will be ₱1,600.00."
    When she presses "Save correction"
    Then the statement shows December 2026 billed ₱1,800.00 with "Corrected: −₱200.00 (Wrong rate)"
    And under it she sees "Note: Rate was ₱1,600 for this lot · Carmela Cruz"
    And December 2026 reads "Unpaid · ₱1,600.00 left"
    And the balance is ₱200.00 lower
    And the original ₱1,800.00 is unchanged

  Scenario: Cancel one bill
    When Carmela presses "Cancel this bill" on December 2026, picks "Billed in error" and confirms "Cancel Blk 5 Lot 1's December 2026 bill of ₱1,800.00?"
    Then December 2026 shows "Corrected: −₱1,800.00 (Billed in error)" and reads "Cancelled" with ₱0.00 left
    And it never reads "Paid"
    And the bill still exists and is listed

  Scenario: A cancelled overdue bill stops counting as overdue
    Given Blk 4 Lot 6 owes only November 2026, ₱1,800.00, due Nov 30, 2026, and nothing was paid against it
    When Carmela cancels Blk 4 Lot 6's November 2026 bill with reason "Billed in error"
    Then Blk 4 Lot 6's statement shows no overdue amount and its balance is ₱0.00
    And Blk 4 Lot 6's dashboard shows no overdue alert (REQ-015)
    And, once REQ-018 ships, Blk 4 Lot 6 no longer appears on the delinquent accounts list

  Scenario: Cancel an opening balance larger than the correction limit (decision 2)
    Given Blk 3 Lot 9's "Balance before December 2026" is ₱108,000.00
    When Carmela presses "Cancel this bill" on it, picks "Billed in error", adds a note and confirms "Cancel Blk 3 Lot 9's Balance before December 2026 of ₱108,000.00?"
    Then the opening line shows "Corrected: −₱108,000.00 (Billed in error)" and reads "Cancelled" with ₱0.00 left
    And she is not shown "A correction can't be more than ₱100,000.00."

  Scenario: Raise a bill that was under-billed (decision 2)
    When Carmela corrects December 2026 by 200 with reason "Wrong rate"
    Then December 2026 shows "Corrected: +₱200.00 (Wrong rate)" and reads "Unpaid · ₱2,000.00 left"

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

  Scenario: Saving again after the reply was lost returns the saved correction
    Given Carmela's first "Save correction" reached the server but her phone lost the reply
    When she presses "Save correction" again
    Then she sees "Correction saved."
    And exactly one correction exists
    And she is not shown "This bill was changed since you opened it."

  Scenario: The bill changed while the dialog was open
    Given a second treasurer corrected the same bill after Carmela opened the dialog
    When Carmela presses "Save correction"
    Then she sees "This bill was changed since you opened it. Reload to see the latest, then correct it again."
    And her correction is not saved

  Scenario: A treasurer can't correct their own household's bill (decision 6)
    Given Blk 2 Lot 7 was billed ₱1,800.00 for December 2026
    When Carmela opens Blk 2 Lot 7's statement and tries to correct its December 2026 bill
    Then she sees "You can't correct your own household's bill. Another treasurer must do it."
    And nothing is saved
    And the correction function refuses the same if sent directly

  Scenario: Another treasurer corrects the treasurer's household
    Given Noel Santos also holds the treasurer role and is not linked to Blk 2 Lot 7
    When Noel corrects Blk 2 Lot 7's December 2026 bill by −₱200.00 with reason "Wrong rate"
    Then the correction is saved

  Scenario: The treasurer role is removed while the dialog is open
    Given Carmela's treasurer role was removed after she opened the dialog
    When she presses "Save correction"
    Then she sees "You no longer have permission to correct bills."
    And nothing changes

  Scenario: A correction never lands in a closed month
    Given the server's Manila time is 11:59 PM on Dec 31, 2026
    And December 2026's month record reads closed (REQ-024)
    When Carmela presses "Save correction"
    Then she sees "We couldn't save the correction. Nothing was changed. Try again."
    And December 2026's totals are unchanged
    And a correction saved at 12:00 AM on Jan 1, 2027 is dated January 2027

  Scenario: Undo a mistaken correction (decision 5)
    Given December 2026 was corrected by −₱200.00 by mistake
    When Carmela corrects it by 200 with reason "Other" and note "Reverses the correction of Dec 8"
    Then the statement shows both corrections and ₱1,800.00 is due
    And neither correction is deleted

  Scenario: The homeowner is told
    When the December 2026 bill of Blk 5 Lot 1 is corrected by −₱200.00
    Then each linked person of Blk 5 Lot 1 gets the notification "Your December 2026 bill was corrected: −₱200.00."
    And their statement shows the reason "Wrong rate" but not the treasurer's note
    And their device's request for the note is refused

  Scenario: Every board member is told (decision 7)
    Given Rosa Villanueva and Ben Ramos are board members
    When Carmela corrects Blk 5 Lot 1's December 2026 bill by −₱200.00 with reason "Wrong rate" and note "Rate was ₱1,600 for this lot"
    Then Rosa and Ben each get the notification "Carmela Cruz corrected Blk 5 Lot 1's December 2026 bill by −₱200.00 (Wrong rate)."
    And the notification does not include the note

  Scenario: Corrections are logged and dated in the month they are made
    Given the December 2026 bill is corrected on Jan 4, 2027
    Then the activity log records "Carmela Cruz (Treasurer) corrected the December 2026 bill of Blk 5 Lot 1 by −₱200.00"
    And the activity log entry does not include the note
    And the correction counts in January 2027's collections totals, not December 2026's
    And a closed December 2026 (REQ-024) is not changed

  Scenario: Correcting an opening balance doesn't change the month's totals (decision 11)
    Given Blk 3 Lot 9's "Balance before December 2026" is ₱9,000.00
    When Carmela corrects it by −₱1,800.00 on Jan 4, 2027 with reason "Billed in error" and a note
    Then the opening line shows "Corrected: −₱1,800.00 (Billed in error)"
    And the line is dated Jan 4, 2027
    And each linked person of Blk 3 Lot 9 gets the notification "Your Balance before December 2026 was corrected: −₱1,800.00."
    And January 2027's billed and corrected totals are unchanged

  Scenario: Only the treasurer can correct
    Given Paolo Aquino holds the admin office role
    When he opens Blk 5 Lot 1's statement
    Then he sees the corrections, the note and "Only the treasurer can correct bills."
    And he sees no "Correct this bill" or "Cancel this bill"
    And the correction function refuses a request from his account
    And Firestore refuses any correction, note or bill written from any browser

  Scenario: The board sees corrections in the activity log, not on statements (decision 4)
    Given Rosa Villanueva is a board member
    When she opens the activity log
    Then she sees "Carmela Cruz (Treasurer) corrected the December 2026 bill of Blk 5 Lot 1 by −₱200.00"
    And she has no correction controls anywhere
    And her device's request for Blk 5 Lot 1's corrections or notes is refused
    And the correction function refuses a request from her account

  Scenario: A homeowner cannot correct
    Given Carlo is linked to Blk 5 Lot 1
    Then his statement has no correction controls
    And the correction function refuses a request from his account

  @r3-changed
  Scenario: The connection drops while saving (NG-15)
    Given the connection drops after Carmela presses "Save correction", so the app can't tell whether it was saved
    Then she sees "We couldn't confirm the correction was saved. Try again: it won't be saved twice."
    And she is not shown "Nothing was changed."
    And the amount, reason and note she entered are kept
    When she presses "Save correction" again and the server had saved the first one
    Then she sees "Correction saved."
    And exactly one correction exists

  @r3-new
  Scenario: Changing the amount after an unconfirmed save (NG-13, NG-15)
    Given Carmela's −₱200.00 correction was saved but her phone saw "We couldn't confirm the correction was saved. Try again: it won't be saved twice."
    When she changes the amount to -300 and saves
    Then she sees "This bill was changed since you opened it. Reload to see the latest, then correct it again."
    And only the −₱200.00 correction exists
    And after "Reload" the statement shows "Corrected: −₱200.00 (Wrong rate)"

  @r3-new
  Scenario: Cancel is not offered on a bill already at ₱0.00 (NG-3)
    Given Blk 5 Lot 1's December 2026 bill was already cancelled
    When Carmela opens the actions for December 2026
    Then she sees "Correct this bill" and no "Cancel this bill"
    And the correction function refuses a cancel of that bill sent directly, and nothing is written
    And no one is notified

  @r3-new
  Scenario: Retrying a cancel after the reply was lost returns the saved cancel (NG-16)
    Given Carmela's "Cancel bill" for December 2026 reached the server but her phone lost the reply
    When she presses "Cancel bill" again
    Then she sees "Correction saved."
    And exactly one correction exists, "Corrected: −₱1,800.00 (Billed in error)"
    And she is not shown "This bill was changed since you opened it."

  @r3-new
  Scenario: A cancel is refused if the bill changed after the dialog opened (NG-12)
    Given Carmela opened "Cancel Blk 5 Lot 1's December 2026 bill of ₱1,800.00?"
    And Noel Santos then corrected the same bill by −₱200.00
    When Carmela presses "Cancel bill"
    Then she sees "This bill was changed since you opened it. Reload to see the latest, then correct it again."
    And her cancel is not saved

  @r3-new
  Scenario: Cancelling a bill that was already paid (NG-4)
    Given December 2026 is fully paid by an approved ₱1,800.00 payment
    When Carmela cancels it with reason "Billed in error"
    Then December 2026 reads "Cancelled" with ₱0.00 left, never "Paid"
    And the summary reads "₱1,800.00 credit"

  @r3-new
  Scenario: Every correction records who made it, even without a note (NG-17)
    When Carmela corrects December 2026 by −₱200.00 with reason "Wrong rate" and no note
    Then the statement shows "Corrected: −₱200.00 (Wrong rate)" with no "Note:" line
    And the staff-only record of the correction names Carmela Cruz as its author

  @r3-new
  Scenario Outline: Amount forms the correction field accepts (NG-5)
    When Carmela types "<typed>" as the correction
    Then <result>

    Examples:
      | typed       | result                                                    |
      | -200        | the result line reads "It will be ₱1,600.00."             |
      |  -200       | the result line reads "It will be ₱1,600.00." (spaces trimmed) |
      | +200        | the result line reads "It will be ₱2,000.00."             |
      | −200        | the result line reads "It will be ₱1,600.00." (U+2212 minus) |
      | -₱200.50    | the result line reads "It will be ₱1,599.50."             |
      | -1,000      | the result line reads "It will be ₱800.00."               |
      | 1,80        | she sees the amount error                                 |
      | .5          | she sees the amount error                                 |
      | 2 00        | she sees the amount error                                 |

  @r3-new
  Scenario: The note has a visible limit (NG-6)
    When Carmela types a 290-character note
    Then the counter under the note reads "290/300"
    When she pastes 40 more characters
    Then the note holds 300 characters, the counter reads "300/300"
    And she sees "Notes can be up to 300 characters. The rest wasn't added."

  @r3-new
  Scenario: No reason picked (NG-11)
    When Carmela enters -200, picks no reason and presses "Continue"
    Then she sees "Pick a reason." under the reasons
    And the confirm doesn't open, and everything she typed is kept

  @r3-new
  Scenario: Escape on the correction form (NG-9)
    Given Carmela has typed -200 in the correction form
    When she presses Escape
    Then she sees "Discard this correction? What you typed won't be saved." with "Keep editing" and "Discard"
    When she presses "Keep editing"
    Then the form is back with -200 kept and focus in the form
    But if she had typed nothing, Escape closes the form at once and focus returns to "More actions for December 2026"

  @r3-new
  Scenario: The board notification opens the activity log (NG-7)
    Given Rosa Villanueva got "Carmela Cruz corrected Blk 5 Lot 1's December 2026 bill by −₱200.00 (Wrong rate)."
    When she opens it
    Then the activity log opens filtered to Billing
    And she is never sent to Blk 5 Lot 1's statement

  @r3-new
  Scenario: A single correction while a bulk correction of the same period runs (NG-14)
    Given a bulk correction of December 2026 by −₱200.00 is running and hasn't reached Blk 4 Lot 6
    When Noel corrects Blk 4 Lot 6's December 2026 bill by −₱1,700.00
    Then his correction is saved
    And when the bulk correction reaches Blk 4 Lot 6 it is left out because it would go below ₱0.00
    And the result lists "Blk 4 Lot 6" under "left out because it would go below ₱0.00"

Feature: Correcting every bill of a period

  Background:
    Given Carmela Cruz holds the treasurer role
    And December 2026 was billed to 623 households at ₱2,000.00 when the approved rate was ₱1,800.00
    And the December 2026 billing run has completed

  Scenario: Choosing the period (decision 10)
    Given the billing runs for October, November and December 2026 have completed
    When Carmela opens "Correct every bill" on the Monthly billing card
    Then the period list reads December 2026, November 2026, October 2026, latest first
    And no opening balance ("Balance before …") is offered

  Scenario: Preview, then correct the whole period
    When Carmela picks December 2026 in "Correct every bill", enters -200 and picks "Wrong rate"
    Then she sees "Correct 623 December 2026 bills by −₱200.00 each, −₱124,600.00 in total? Each household is told. This can't be undone except by another correction."
    When she presses "Correct bills"
    Then the card reads "Correcting December 2026… 0 of 623" and counts up
    And then "December 2026 corrected: 623 bills, −₱124,600.00. Done Dec 8, 2026 at 10:12 AM by Carmela Cruz."
    And every December 2026 dues bill shows "Corrected: −₱200.00 (Wrong rate)"
    And Blk 2 Lot 7, Carmela's own household, is corrected like every other household
    And the month the run started in (December 2026) shows −₱124,600.00 in corrections only once the run reads "December 2026 corrected", never part of it

  Scenario: Opening balances are never part of a bulk correction (decision 10)
    Given Blk 3 Lot 9 has a "Balance before December 2026" bill as well as its December 2026 dues bill
    When the bulk correction of December 2026 by −₱200.00 runs
    Then only Blk 3 Lot 9's December 2026 dues bill is corrected
    And its opening balance is unchanged

  Scenario: A period still being billed is not offered (decision 10)
    Given the January 2027 billing run is still running
    When Carmela opens "Correct every bill" on the Monthly billing card
    Then the period list reads December 2026, November 2026, October 2026 and does not offer January 2027
    And the start function refuses a request for January 2027 sent directly, and nothing is corrected
    And if that refusal reaches the screen, it shows "We couldn't save the correction. Nothing was changed. Try again."

  Scenario: A late bill after a bulk correction gets the correction too (decision 9, option a)
    Given December 2026 was bulk-corrected by −₱200.00 on Dec 8, 2026
    When Blk 8 Lot 2 is billed late for December 2026 on Dec 15, 2026 (REQ-008)
    Then Blk 8 Lot 2's December 2026 bill shows ₱2,000.00 with "Corrected: −₱200.00 (Wrong rate)" and ₱1,800.00 due
    And the bulk correction's result is unchanged

  Scenario: A late bill can't be added while a bulk correction is running (decision 9, option a)
    Given a bulk correction of December 2026 is running
    When the treasurer tries to bill Blk 8 Lot 2 late for December 2026
    Then the late bill is refused until the correction finishes

  Scenario: The board is told of a bulk correction (decision 7)
    When the December 2026 bulk correction finishes
    Then each board member gets one notification "Carmela Cruz corrected 623 December 2026 bills by −₱200.00 each (Wrong rate)."
    And no board member gets one notification per household

  Scenario: Bills that would go below zero are left out and listed
    Given Blk 5 Lot 1's December 2026 bill was already cancelled
    When Carmela previews a correction of December 2026 by −₱200.00
    Then the preview reads "Correct 622 December 2026 bills by −₱200.00 each, −₱124,400.00 in total? …" and "1 left out because it would go below ₱0.00: Blk 5 Lot 1"
    When she presses "Correct bills"
    Then the card counts "Correcting December 2026… 0 of 622" up to 622
    And Blk 5 Lot 1 is not corrected again
    And the result reads "December 2026 corrected: 622 bills, −₱124,400.00. Done Dec 8, 2026 at 10:12 AM by Carmela Cruz." with "1 left out because it would go below ₱0.00: Blk 5 Lot 1"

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

  Scenario: A single correction made after the preview opened
    Given Noel Santos corrected Blk 4 Lot 6's December 2026 bill by −₱1,800.00 after Carmela opened the bulk preview
    And the number of December 2026 bills is unchanged
    When Carmela presses "Correct bills"
    Then she sees "December 2026's bills changed since you opened this preview. Check the new figures."
    And nothing is corrected
    And the new preview reads "Correct 622 December 2026 bills by −₱200.00 each, −₱124,400.00 in total? …" and "1 left out because it would go below ₱0.00: Blk 4 Lot 6"

  Scenario: Nothing to correct
    Given no period's billing run has completed yet
    Then "Correct every bill" is not shown on the Monthly billing card

  Scenario: Only the treasurer can start or continue a bulk correction
    Given Rosa Villanueva is a board member
    When she opens the Monthly billing card
    Then she sees past bulk corrections and their results but no "Correct every bill" or "Continue correcting"
    And the start and continue functions refuse requests from her account, and from any admin office account

  Scenario: The bulk correction is logged once
    When the December 2026 bulk correction finishes
    Then the activity log records "Carmela Cruz (Treasurer) corrected 623 December 2026 bills by −₱200.00 each"
    And each household's log entries show its own correction

  @r3-new
  Scenario: A late bill's correction is dated when the late bill is made (NG-1, decision 13)
    Given December 2026 was bulk-corrected by −₱200.00 per bill on Dec 8, 2026, and the run has completed
    When Carmela bills Blk 8 Lot 2 late for December 2026 on Jan 5, 2027
    Then Blk 8 Lot 2's December 2026 bill shows "Corrected: −₱200.00 (Wrong rate)" dated Jan 5, 2027
    And January 2027's corrected total goes down by ₱200.00, and December 2026's doesn't change
    And each linked person of Blk 8 Lot 2 gets "Your December 2026 statement is ready: ₱1,800.00 due Dec 31, 2026." once
    And no one gets "Your December 2026 bill was corrected"
    And no board member is notified (decision 13 (a))
    And the activity log records "Carmela Cruz (Treasurer) corrected the December 2026 bill of Blk 8 Lot 2 by −₱200.00"

  @r3-new
  Scenario: A late bill leaves out a bulk correction that would take it below ₱0.00 (NG-2)
    Given December 2026 was billed at ₱1,800.00 and bulk-corrected twice, by −₱1,000.00 per bill each time
    When Carmela opens "Bill for December 2026" for late addition Blk 8 Lot 2
    Then the confirm says "December 2026 was corrected by −₱1,000.00 per bill, so Blk 8 Lot 2 will owe ₱800.00."
    And it says "The correction of −₱1,000.00 on Dec 10, 2026 is left out because it would take the bill below ₱0.00."
    When she confirms
    Then the bill shows one correction, −₱1,000.00, and ₱800.00 due
    And neither bulk correction's result changes

  @r3-new
  Scenario: Nothing in the period can be corrected by that amount (NG-8)
    Given every December 2026 bill is ₱1,800.00 or less
    When Carmela previews a correction of December 2026 by −₱2,000.00
    Then she sees "No December 2026 bill can be corrected by −₱2,000.00: each one would go below ₱0.00. Check the amount."
    And "Correct bills" is disabled
    And the start function refuses the same if sent directly, with no run, no notification and no log entry

  @r3-new
  Scenario: The bulk note is staff-only (NG-10)
    Given Carmela started the December 2026 bulk correction with the note "Board approved ₱1,800.00, not ₱2,000.00"
    When Rosa Villanueva, a board member, opens the Monthly billing card
    Then she sees the run's result and reason, not the note
    And her device's request for the run's note is refused
    And the run record her device can read holds no note
    And Paolo Aquino (admin office) sees the note under each corrected household's line, as with one bill

  @r3-new
  Scenario: The treasurer role is removed before starting or continuing (NG-11)
    Given Carmela's treasurer role was removed after she opened the preview
    When she presses "Correct bills", or "Continue correcting" on a stopped run
    Then she sees "You no longer have permission to correct bills."
    And nothing is started or continued

  @r3-new
  Scenario: Progress never reads past its total (NG-18)
    Given the preview counted 623 bills
    And a late bill for Blk 8 Lot 2 was saved in the moment between the start's check of the figures and the run starting
    When the run has corrected 624 bills
    Then the card reads "Correcting December 2026… 624 of 624", never "624 of 623"
    And the result reads "December 2026 corrected: 624 bills, −₱124,800.00. …"

  @r3-new
  Scenario: Retrying "Correct bills" after the reply was lost (NG-15, Sol Arch SR3-3)
    Given Carmela's "Correct bills" started the December 2026 correction but her browser lost the reply
    And she saw "We couldn't confirm the correction started. Try again: it won't start twice."
    When she presses "Correct bills" again, while the run is still going or after it has finished
    Then she sees the run's progress, or "December 2026 corrected: 623 bills, −₱124,600.00. …"
    And exactly one run exists
    And she is not shown "December 2026's bills changed since you opened this preview. Check the new figures."
```

## Data changes

| What | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Correction line (household-visible): `billId`, `householdId`, `period`, `kind` (`dues` / `opening`), `amountCentavos` (negative lowers; a cancel is minus the bill's due amount at that moment, worked out by the server), `reasonCode` (`wrongRate`, `billedInError`, `waived`, `other`), `monthMade` (`YYYY-MM`, worked out by the function from server time in Asia/Manila; the browser never sends it), `runId` (or null), `at` (server) | `billAdjustments/{id}`. Single: 20-character auto id made by the browser, create-only, never starting `adj_`. Bulk: deterministic `adj_{period}_{runNo}_{householdId}` | Never edited or deleted (CS-15). No client writes | `adjustBill`, bulk worker | Members of that household; treasurer; admin office. Not the board in R1 (decision 4) |
| Correction note (staff-only) | `billAdjustmentNotes/{id}` (same id as the line): `note` (1–300 characters after trimming, required for `waived` and `other`; at most 300 otherwise; `""` when none was typed), `by`, `byName` (copied at the time; **r3.1, SR3-7:** they name the **note's author**: for a single correction that is also who made it; for bulk and late lines it is the run's starter, and who made a late line is the actor of its `bill.adjusted` entry), **r3:** `cancel` (`true` for "Cancel this bill", otherwise `false`; NG-16; always `false` on bulk and late notes. Step 3 never compares them, because `adj_` ids are refused at step 2) | Separate document because Firestore rules can't hide one field of a document (same split as REQ-010's `paymentPrivate`). **r3 (NG-17): written with every line, single, bulk and late, even when no note was typed**, because it is the only record of who made the correction and step 3 reads `by` from it. Length is counted in **code points** after the same trim, by one `validateNote()` in `corrections.js` used by the screen and the function (NG-6). Never in `auditLog`, notifications or function logs (CS-14). No client writes | Same; late bills: `billHousehold` (copied from the run note, `by`/`byName` = the run's starter) | Treasurer and admin office only |
| Bill's corrected total and counter | `bills/{id}.adjustedCentavos` (starts at 0, REQ-008) and **new** `bills/{id}.adjustmentCount` (missing counts as 0, so no back-fill). The original `amountCentavos` never changes. Due = `amount + adjusted`, never below 0 | Both raised only in the same transaction as a correction. `adjustmentCount` is the stale check, because `adjustedCentavos` can return to an earlier value (−200 then +200) | `adjustBill`, bulk worker | Statement ledger (REQ-009); the stale check |
| Household totals and open bills | `households/{id}.billedCentavos`, `balanceCentavos` (`paidCentavos` untouched); `openBills` (REQ-015) and `oldestUnpaidDue` (REQ-018), rewritten by `summariseOpenBills()` in `shared/domain/ledger.js` | Same transaction as the correction. `oldestUnpaidDue` is written from R1 onward; it is first read by REQ-018 (decision 12). A cancelled bill leaves `openBills`, so the delinquent list (REQ-018), the next notice (REQ-020) and the booking pause (REQ-034) stop treating it as unpaid | Same | Statement, directory, dashboard, delinquent list |
| Receivables total | `totals/receivables` (built and sized in REQ-018, L-013) | Not written in R1. REQ-018 adds `receivablesDelta` to every writer and fills the document with a one-off recount before its page deploys (decision 12, Sol Arch 2026-12-07) | REQ-018's writers, from R2 | REQ-018 summary line, REQ-025 tile |
| Month totals | `monthlyTotals/{monthMade}.adjustedCentavos` | **Dues bills only**: corrections of opening balances are listed but don't change `monthlyTotals` (decision 11, REQ-008 r5). Single: raised in the correction's transaction, which first reads `monthlyTotals/{monthMade}` and refuses with the save-error copy if `closed` is true. **Bulk: raised once, by the run's total, when the run finishes.** **Late bill (r3, NG-1): raised by each line `billHousehold` writes, in the late bill's transaction, in the month the late bill is made.** In the month the correction is **made** (C1, L-008). Closed months are never touched. **r3.1 (SR3-1): every writer of `monthlyTotals` changes only its own fields:** running totals by field increment (map entries by their dotted path, e.g. `expensesByCategoryCentavos.utilities`, REQ-022); `closeMonth` and `reopenMonth` (REQ-024) by an update or merge of their own fields. **No writer replaces the whole document or a whole map** (NG-19: REQ-008 r7 makes the billing run's finish merge too). In R1 every writer already complies; REQ-022 and REQ-024 carry it as follow-ups | Same | Collections and fund summary (REQ-023, REQ-024) |
| Running bulk run per period | `billAdjustmentPeriods/{period}`: `lastRunNo`, `runningRunNo` | Read in `startBulkAdjustment`'s transaction: refuses if `runningRunNo` is set, otherwise takes `lastRunNo + 1`. Cleared at the finish | `startBulkAdjustment`, bulk worker | Start check |
| Bulk run record: period, `runNo`, `monthMade` (fixed at the start), amount per bill, reason code (**no note**, r3, NG-10), bills in scope (the preview's count of bills to correct, the {n} on screen; bills that would go below 0 are left out of it), `createdCount`, `skipped[]` (lots that would go below 0), `cursor`, `status`, `leaseUntil`, `heartbeatAt`, started by and at, finished at, **r3.1:** `startRequestId` | `billAdjustmentRuns/{period}_{runNo}` | Created by `startBulkAdjustment({startRequestId, period, amountCentavos, reasonCode, note, expectedBillCount, expectedAdjustedSumCentavos})`, treasurer only. **r3.1 (SR3-3), checked first after the role:** if the period's latest run (`billAdjustmentRuns/{period}_{lastRunNo}`, from the `billAdjustmentPeriods` document already read) has the same `startRequestId` and the same starter, the call is a repeat: it returns that run (progress or result) and writes nothing. Refused if another run for the period is running; if the period's billing run (REQ-008) isn't `completed`; if the count of the period's **dues** bills or the sum of their `adjustedCentavos` differs from the preview; if the amount fails the single-correction checks; if the caller isn't a treasurer (L-004); **r3 (NG-8): if the number of bills to correct, worked out at the start after the stale check, is 0** (no run, `runNo`, notification or `billing.bulkAdjusted` is written). "Stopped" is worked out from `heartbeatAt`, never stored, as in REQ-008 | `startBulkAdjustment`, `continueBulkAdjustment` (takes the lease in a transaction), task-queue worker | Billing card (treasurer and board) |
| **r3 (NG-10):** bulk run note (staff-only) | `billAdjustmentRunNotes/{period}_{runNo}`: `note` (`""` if none), `by`, `byName` | Written by `startBulkAdjustment` in the same transaction as the run record. The board can read `billAdjustmentRuns`, and Firestore can't hide one field, so the note never sits in the run record. The worker and `billHousehold` copy it into each line's `billAdjustmentNotes` document. Never edited or deleted. No client writes | `startBulkAdjustment` | Treasurer and admin office only; the worker and `billHousehold` |
| Late bills after a bulk correction (decision 9 (a)) | `bills` (REQ-008's `billHousehold`) | `billHousehold` adds every completed bulk correction of the period to a new late bill, in the same transaction, with id `adj_{period}_{runNo}_{householdId}`, and is refused while a bulk correction of the period is running. A change to approved REQ-008 (**REQ-008 r7**). **r3 (NG-1, NG-2):** each line has `runId` = the run's id, `monthMade` = the Manila month of the `billHousehold` transaction (never the run's), `at` = server time, and a note document copied from the run note. Runs are applied in `runNo` order; a run whose line would take the bill below ₱0.00 is left out for this bill and the next run is tried. Completed run records are never changed. Raises `monthlyTotals/{monthMade}.adjustedCentavos` by the lines, after the same closed check as step 5 (closed: the whole late bill is refused). One `bill.adjusted` per line (actor = the treasurer who billed late, with the `runId`); runs left out are listed on the late bill's `billing.lateBill` entry (`skippedRunIds`). No "bill was corrected" notification; board notification per decision 13. **r3.1:** runs are read by id (`billAdjustmentRuns/{period}_{1..lastRunNo}` and their run notes), not by query; when the period and `monthMade` are the same month, `monthlyTotals/{period}` is written once with both increments (SR3-5). The late-bill confirm sends `seenLastRunNo`; if `lastRunNo` has changed, the late bill is refused with "{period} was corrected again since you opened this. Reload to see what {lot} will owe." (SR3-2, REQ-008 r7) | `billHousehold` (through `applyCorrectionInTx()`) | Statement |
| Notifications | `notifications` (REQ-011), id `{eventCode}_{adjustmentId}_{uid}` | One per linked person per corrected household; one per board member per single correction and one per board member per bulk run (decision 7; bulk id `{eventCode}_{runId}_{uid}`). Lot, period, amount and reason only, never the note. Homeowner's opens Dues & Payments; **r3 (NG-7):** the board's opens the Activity log filtered to Billing, single and bulk alike, never a household statement. Late-bill lines: no "bill was corrected" notification, because the household never saw the uncorrected bill and REQ-008's "statement is ready" states the corrected due (NG-1); board as decision 13 (recommended: none) | Same transaction (bulk: board notifications in the finish transaction) | Those people |
| Change records | `auditLog` (shared helper, REQ-006) | `bill.adjusted` per correction, single or bulk (amount, reason code, never the note); `billing.bulkAdjusted` per run (count, total), written in the finish transaction | Functions | Treasurer, board, admin office |

**Checks in `adjustBill({adjustmentId, billId, amountCentavos | cancel, reasonCode, note, seenAdjustmentCount})`** (CS-5), inside one transaction, **in this order** (the order is what makes a retry after a lost reply return the saved correction instead of "changed since you opened it", REQ-012 review answer 3):

1. The caller holds the treasurer role (claim **and** `staff/{uid}`, L-004), and `members/{householdId}_{uid}` doesn't exist (decision 6). Otherwise, refuse (`permission-denied`).
2. Input: `adjustmentId` is a 20-character auto id not starting with `adj_`; the amount is a whole number of centavos, not 0, and at most 10,000,000 either way, unless `cancel` (no amount sent, no limit, decision 2); **r3:** a request with both `cancel` and an amount, or with neither, is refused; `reasonCode` is present and in the allow-list (NG-11); the note passes `validateNote()`: 1–300 code points after trimming for `waived` and `other`, at most 300 otherwise (NG-6). Otherwise, refuse (`invalid-argument`).
3. `billAdjustments/{adjustmentId}` exists: **r3 (NG-16, NG-17):** read its note document. It is a repeat when the note document exists, `note.by` is the caller, the line's `billId` is the same, and either the request is a cancel and `note.cancel` is `true`, or the request is not a cancel, `note.cancel` is `false` and `amountCentavos` is the same. A repeat returns the saved line and writes nothing. Anything else (including a missing note document) is refused (`already-exists`) and writes nothing. **A repeat of the same request by the same treasurer returns the saved correction and changes nothing, for a cancel too.**
4. The bill exists and its `kind` is `dues` or `opening` (`openingCredit` is refused, out of scope). If `adjustmentCount` doesn't equal `seenAdjustmentCount`, refuse with the stale copy (`failed-precondition`). **r3 (NG-12): this applies to a cancel too**, because the cancel dialog promised "of {amount}" and the homeowner's notification must match what the treasurer confirmed.
5. `monthlyTotals/{monthMade}.closed` is true: refuse with the save-error copy.
6. `amount + adjusted + correction` is below 0: refuse with the below-zero copy and the largest amount allowed. **r3 (NG-3): a cancel when `amount + adjusted` is already 0 is refused here (`nothingToCancel`)**, never as an input error at step 2, so a ₱0.00 line is never written. A retry of a cancel that committed never reaches this step (step 3 returns it).
7. Otherwise write: the line and its note document (always, NG-17); the bill's `adjustedCentavos` and `adjustmentCount`; household totals, `openBills` and `oldestUnpaidDue`; `monthlyTotals` (dues bills only); notifications; `bill.adjusted`.

The function reads the bill before step 1 (step 1 needs its `householdId`), but the steps **decide** in the order above (TC-46 SR-23).

**r3: what the screen shows for each outcome (NG-3, NG-13, NG-15).** A reply from the function is a **definite** outcome; anything else is **unknown**.

| Outcome | Screen | Client-made id |
|---|---|---|
| Success, or step 3 returns a repeat | "Correction saved." | New id for the next correction |
| Refused at steps 1, 2, 4, 5, 6 | The step's copy (role removed, the field error, stale, save error, below zero) | New id for the next attempt |
| Refused at step 3 (`already-exists`) | Stale copy: true, because the bill now carries the first correction. Never the save error, whose "Nothing was changed" would be false | New id after "Reload" |
| Refused `nothingToCancel` (not reachable from the screen, which doesn't offer cancel at ₱0.00) | Stale copy, so the treasurer reloads and sees the bill as it is | New id after "Reload" |
| No reply: connection dropped, timeout, `unavailable`, `deadline-exceeded`, `internal`, `unknown` | "We couldn't confirm the correction was saved. Try again: it won't be saved twice." | **Same id**, everything typed kept, so the retry is a repeat if the first one landed |

The same rule applies to the bulk start: a lost reply shows "We couldn't confirm the correction started. Try again: it won't start twice." **r3.1 (SR3-3):** the browser makes a `startRequestId` when the preview opens and keeps it after an unknown outcome, so a retry is recognised as a repeat (Run record row) and shows the run's progress, or its result if it has already finished, never "changed since you opened this preview". A new `startRequestId` is made only after a success or a definite refusal.

**Bulk worker:** pages of 100 bills (`period == p`, `kind == 'dues'`, by `householdId`, from `cursor`). One transaction per household: if `adj_{period}_{runNo}_{hh}` exists, skip; if the result would go below 0, add to `skipped[]`; otherwise write as step 7, **without** the month total (and, like step 7, no `totals/receivables` in R1, decision 12). **r3 (Sol Arch, TC-46 SR-12):** the household transaction reads the run document and treats "line exists **or** household already in `skipped[]`" as already decided; it raises `createdCount` in the same transaction; `skipped[]` entries are `{householdId, lot}` added with `arrayUnion`, so a repeated page or task never counts a household twice. Each household's note document is copied from `billAdjustmentRunNotes` (NG-10). At the finish: the sum of `amountCentavos` over the run's lines raises `monthlyTotals/{monthMade}.adjustedCentavos` once (field increment), in the same transaction that marks the run `completed`, clears `runningRunNo`, logs `billing.bulkAdjusted` and writes the board notifications; the "status is running" check makes it happen once. The lease and page loop are shared with REQ-008's billing worker, not copied (REQ-008 r7).

**r3.1: one write helper (SR3-5).** A correction has three writers: `adjustBill` (step 7), the bulk worker and `billHousehold` (late bills). All three call one helper, `applyCorrectionInTx()`, which writes the line, its note document, the bill's `adjustedCentavos` and `adjustmentCount`, the household totals, `openBills` and `oldestUnpaidDue`, and returns the month-total increment for the caller to apply (single and late: in the same transaction; bulk: once at the finish). No copy of that write exists elsewhere (duplication ≤ 3%, cognitive complexity ≤ 15 per function, S3776). `lateBillCorrections()` stays pure and decides which runs apply and which are left out.

**Rules and indexes:** `billAdjustments` read by members of `resource.data.householdId`, treasurer and admin office; `billAdjustmentNotes` **and `billAdjustmentRunNotes` (r3)** treasurer and admin office only; `billAdjustmentRuns` and `billAdjustmentPeriods` treasurer and board, like `billingRuns`. No client writes to any of them, or to `bills`. A homeowner's list of `billAdjustments` must filter `householdId` to their own; an unfiltered list is refused. Indexes: `billAdjustments (householdId, at)`, `billAdjustments (runId)`, `bills (period, kind, householdId)`. Pure helpers in `shared/domain/corrections.js`: `parseCorrectionInput`, `validateNote` (r3), `dueAfter`, `largestReduction`, `bulkPreview`, `lateBillCorrections` (r3: which completed runs a late bill takes and which it leaves out, NG-2), used by the screen and the functions. Deploy order (CS-13): rules and indexes; the new codes in REQ-006's and REQ-011's lists; functions; screens.

**r3: amount input (NG-5).** One parser, `parseCorrectionInput`, for the single dialog and the bulk form; the server receives integer centavos only. It caps the length (20 characters) before any pattern, trims surrounding spaces, then accepts: an optional sign ("+", "-" or U+2212 "−", which is read as "-"), an optional "₱", digits with **either** no commas **or** commas exactly every three digits ("1,800", "100,000"), and up to 2 decimal places. It refuses, with the amount error: "1,80", ".5", "2 00", letters, more than 2 decimals, and every form of 0. One anchored pattern per check, no nested quantifiers (S8786). **r3.1 (SR3-4, Sol Arch: "yes, share it"):** the format rules live in one core, `parsePesoToCentavos()` in `shared/domain/money.js` (after U+2212 is mapped to "-", one anchored pattern such as `^[+\-]?₱?(?:\d{1,3}(?:,\d{3})+|\d+)(?:\.\d{1,2})?$`), shared with REQ-007's dues field and REQ-008's opening-balance file. `parseCorrectionInput` is a thin wrapper that adds the correction rules (not 0, ₱100,000.00 limit, "+" and "−" meaning raise and lower). Malformed commas are therefore refused in REQ-007 and REQ-008 too (REQ-008 r7; REQ-007 follow-up).

**Reconciliation (R-11):** the nightly job adds two checks: each bill's lines sum to its `adjustedCentavos`; each month's dues-bill lines sum to `monthlyTotals/{m}.adjustedCentavos`. **r3:** the second check holds for late-bill lines too, because each is dated and counted in the month the late bill is made (NG-1); and every line has a note document (NG-17).

## UX/UI notes

- **Accessibility:** the amount field has a visible label and the hint "Use a minus sign to lower the bill", with `inputmode` allowing a minus sign (`text` with a pattern, since some phone number pads have no minus); the result ("It will be ₱1,600.00") is text and announced; reasons are a labelled radio group; errors under each field are announced; the bulk progress is text, announced politely; tap targets 44 × 44 px.
- **Consistency:** "Correction" and "Corrected" on screen, never "adjustment" (add "Correction" to the glossary: a line that changes what a bill asks for, dated when made; the bill itself is never changed). Amounts with a sign, "−₱200.00" and "+₱200.00". The confirm dialog is the app's one confirm dialog; the bulk card reuses the billing run's progress pattern.
- **Mobile-first:** "Correct this bill" sits in each period card's overflow on phones and as a row action on desktop; the dialog is a single column at 375 px.
- **States:** empty (no corrections: nothing extra shows); loading (the dialog's "It will be" line waits for the bill); error (above, typing kept); success (the statement updates; toast "Correction saved."); bulk running, stopped (Continue), completed with any left-out lots; refused states as in the scenarios.
- **Forms:** validate on blur; keep everything typed on any error; the dialog does **not** close on a backdrop click.
- **Safe actions:** every correction is confirmed with its result in words; "Save correction", "Cancel bill" and "Correct bills" show "Saving…" and are disabled in flight; the server guards are the client-made id (single), the period's running-run check, deterministic ids and lease (bulk), and `seenAdjustmentCount` (single) or the bill count plus correction sum (bulk preview). Reversible by a correction the other way; nothing is deleted.
- **Stable layout:** the "It will be {amount}" line reserves its space so the buttons don't jump.
- **Roles:** treasurer corrects, but never their own household's bill (decision 6: the controls show the refusal copy on that household's statement instead of the dialog). Admin office sees corrections and notes read-only on statements. The board sees corrections in the activity log, on the billing card's bulk runs and in its notifications, **not** on household statements (decision 4; REQ-009 keeps the board out of bills in R1). Homeowners see the correction and its reason on their statement, never the note. Hidden buttons are not protection: the functions check the role against `staff/{uid}` on every call, so a role removed while the dialog is open is refused (L-004).
- **Privacy:** the note is free text and may name people, so it lives in its own staff-only document and is never copied into the activity log, notifications or function logs. The note field's hint says "Only staff see this note." so the treasurer knows it is safe to be specific. Board notifications carry lot, period, amount and reason only.
- **Status word:** a bill brought to ₱0.00 by a correction with nothing paid against it reads "Cancelled", never "Paid" (decision 8; needs a REQ-009 revision). **r3 (NG-4):** the rule the ledger applies is simply "due ₱0.00 → Cancelled", so a cancelled bill that had been paid also reads "Cancelled", and the money shows as credit in the summary ("₱1,800.00 credit", REQ-009 decision 2). REQ-009 stores no per-bill payments, so "was anything paid against this bill" can't be known once its due is ₱0.00; any other word would need that stored, a REQ-009 design change not worth making for a rare case.
- **r3, actions at ₱0.00 (NG-3):** a bill whose due is ₱0.00 offers only "Correct this bill" (to raise it); "Cancel this bill" is not shown, so the menu has one item and nothing to refuse.
- **r3, Escape (NG-9):** Escape acts as the dialog's own back button: on the form, "Go back"; on the confirm, "Go back" to the form with everything kept; on the bulk preview, "Cancel" back to the bulk form with everything kept. On a form where something has been typed, Escape first asks "Discard this correction? What you typed won't be saved." with "Keep editing" (default focus) and "Discard"; an untouched form closes at once. The "Go back" button on the form asks the same, so a key and a button never differ. While "Saving…", Escape does nothing. Focus returns to the control that opened the dialog ("More actions for {period}" on phones). The backdrop still does nothing.
- **r3, note counter (NG-6):** under the note, "{n}/300" counts what the treasurer has typed (code points, so an emoji counts 1, as on the server), announced politely only when the limit is reached. Input stops at 300; a paste that is cut shows "Notes can be up to 300 characters. The rest wasn't added." No error is needed on saving. Same pattern as REQ-014's "{n}/200".
- **r3, missing reason (NG-11):** "Pick a reason." under the radio group, announced, on "Continue" (single and bulk) or "Cancel bill"; focus moves to the first reason.
- **r3, stale "Reload" (NG-11):** the stale alert carries a "Reload" button (44 × 44 px, as drawn in 46D2). It closes the dialog and reloads the statement, so the treasurer sees the other correction before correcting again.
- **r3, unknown outcome (NG-15):** after a dropped connection the dialog stays on the confirm with "We couldn't confirm the correction was saved. Try again: it won't be saved twice." and the same button, so the retry is one press. It never claims "Nothing was changed" when the app can't know that.
- **r3, bulk with nothing to correct (NG-8):** the preview says so in words and "Correct bills" is disabled, with the reason as visible text next to it.
- **r3, bulk progress (NG-18):** "{x} of {n}" uses n = the larger of the preview's count and the bills corrected so far, so it never reads "624 of 623". The done line, board notification and log use the actual count.
- **Test impact:** the mock-up has no correction screen, so no existing QE page object changes. Screens 46A to 46E are drawn in the mock-up (see the Mockup row); r3 adds 46D5, 46D6 and 46F and a counter on every note field.

## Copy of record

| Where | Text |
|---|---|
| Opening balance wording (applies to every row below) | Where a row reads "{period} bill", an opening balance reads "Balance before {month}" with no "bill": "Correct Blk 3 Lot 9's Balance before December 2026", "Cancel Blk 3 Lot 9's Balance before December 2026 of ₱108,000.00?", "Your Balance before December 2026 was corrected: −₱1,800.00." |
| Period action | Correct this bill · Cancel this bill |
| Dialog heading (correct) | Correct {lot}'s {period} bill |
| Fields | Correction (₱) · Reason · Note |
| Amount hint | Use a minus sign to lower the bill. |
| Note hint | Only staff see this note. |
| Reasons | Wrong rate · Billed in error · Waived by the board · Other |
| Result line | It will be {amount}. |
| Form buttons (correct) | Go back · Continue (opens the confirm) |
| Confirm (correct) | Correct {lot}'s {period} bill by {signed amount}? It will be {amount}. · Save correction (in flight: Saving…) · Go back (back to the form, everything typed kept) |
| Cancel dialog (one step: heading, then Reason and Note, then buttons; no amount field) | Cancel {lot}'s {period} bill of {amount}? · Cancel bill (in flight: Saving…) · Go back |
| Statement line | Corrected: {signed amount} ({reason}) |
| Staff note line (treasurer and admin office only, under the statement line; not shown when there is no note) | Note: {note} · {name} |
| Status of a corrected period with something still due | {status} · {amount} left (e.g. "Unpaid · ₱1,600.00 left", "Overdue · ₱600.00 left"; same pattern as REQ-009's partly paid) |
| Status word (₱0.00 due; r3: paid or not, NG-4) | Cancelled |
| Saved toast | Correction saved. |
| Own household | You can't correct your own household's bill. Another treasurer must do it. |
| Role removed | You no longer have permission to correct bills. |
| Below zero | That would take the bill below ₱0.00. The most you can take off is {amount}. |
| Amount error | Enter the correction in pesos, not ₱0, with at most 2 decimal places. Use a minus sign to lower the bill. |
| Over limit | A correction can't be more than ₱100,000.00. |
| Note required | Add a note explaining the correction. |
| Stale bill | This bill was changed since you opened it. Reload to see the latest, then correct it again. |
| Save error (r3: only after a definite refusal, such as a closed month) | We couldn't save the correction. Nothing was changed. Try again. |
| **r3** Unknown outcome (no reply; same id kept, NG-15) | We couldn't confirm the correction was saved. Try again: it won't be saved twice. |
| **r3** Unknown outcome, bulk start (NG-15) | We couldn't confirm the correction started. Try again: it won't start twice. |
| **r3** Id collision and `nothingToCancel` (NG-13, NG-3) | The stale bill copy above, with its "Reload" button |
| **r3** Stale alert button (NG-11) | Reload |
| **r3** No reason picked (NG-11) | Pick a reason. |
| **r3** Note counter and cut paste (NG-6) | {n}/300 · Notes can be up to 300 characters. The rest wasn't added. |
| **r3** Escape or "Go back" with something typed (NG-9) | Discard this correction? What you typed won't be saved. · Keep editing · Discard |
| **r3** Bulk role removed, on start or continue (NG-11) | You no longer have permission to correct bills. |
| **r3** Bulk preview with 0 bills to correct (NG-8) | No {period} bill can be corrected by {signed amount}: each one would go below ₱0.00. Check the amount. · Correct bills (disabled) · Cancel |
| **r3** Bulk progress and stopped (NG-18) | As below, with {n} = the larger of the preview's count and {x} |
| **r3** Late bill confirm, after a completed bulk correction (REQ-008 r7, NG-1, NG-2) | Bill {lot} {amount} for {period}, due {due date}? {period} was corrected by {signed total} per bill, so {lot} will owe {due amount}. · (if a run is left out) The correction of {signed amount} on {date} is left out because it would take the bill below ₱0.00. |
| **r3** Late bill while a bulk correction runs (REQ-008 r7) | A correction of {period} is running. Bill {lot} after it finishes. |
| **r3.1** Late bill confirm out of date (REQ-008 r7, SR3-2) | {period} was corrected again since you opened this. Reload to see what {lot} will owe. |
| Homeowner notification | Your {period} bill was corrected: {signed amount}. |
| Board notification, single | {name} corrected {lot}'s {period} bill by {signed amount} ({reason}). |
| Board notification, bulk | {name} corrected {n} {period} bills by {signed amount} each ({reason}). |
| Bulk entry (Monthly billing card) | Correct every bill |
| Bulk period picker | Period · (list of periods whose billing run has completed, latest first) |
| Bulk button | Correct every {period} bill |
| Bulk preview | Correct {n} {period} bills by {signed amount} each, {signed total} in total? Each household is told. This can't be undone except by another correction. · Correct bills (in flight: Saving…) · Cancel |
| Bulk progress | Correcting {period}… {x} of {n} |
| Bulk done | {period} corrected: {n} bills, {signed total}. Done {date} at {time} by {name}. |
| Bulk left out (under the preview and under the done line) | {n} left out because it would go below ₱0.00: {lots} |
| Bulk counts | In the preview, progress, stopped, done, board notification and activity log, {n} is the number of bills that will be (or were) corrected, not counting those left out; {signed total} is {n} × the amount |
| Bulk stopped | {period} correction stopped at {x} of {n}. Press Continue to finish it. Bills already corrected won't be corrected again. · Continue correcting |
| Bulk already running | A correction of {period} is already running. |
| Bulk stale | {period}'s bills changed since you opened this preview. Check the new figures. |
| Read-only note (admin office on statements; board on the billing card) | Only the treasurer can correct bills. |
| Late-bill warning (only if decision 9 (b) is chosen) | {period} was corrected by {signed amount} per bill on {date}. Correct this bill too. |

## Out of scope

- Editing or deleting a bill, or re-running a period (never; adjustment lines only).
- Changing a closed month (C1: the correction is dated in the month it is made).
- Late penalties, interest and waivers of them (D2, none in R1).
- Correcting a payment (voids are REQ-014, S3) or "Credit before {first period}" lines.
- One-off charges not tied to a bill (assessments, sticker fees; EPIC-002 open question).
- Bulk corrections of a subset of households (for example one phase): one bill at a time, or a later story if it happens.
- Bulk corrections of opening balances (decision 10): one at a time only.
- Correcting a period whose billing run hasn't completed (decision 10).
- The board seeing household statements or notes (decision 4).
- Re-stating an opening balance's `monthsOwed` after a correction (read only by R2 aging; raised for the REQ-018 review by Sol Arch).
- Emailing the correction (story 19, R2).

## Open questions

| Question | Who decides |
|---|---|
| ~~Owner decisions 1–12 above~~ Approved 2026-12-07 | Owner (closed) |
| **r3:** decision 13, is the board notified of a late bill's correction? | Owner |
| ~~**r3:** size (BA's estimate: about +0.25 day, inside 4–5.25)~~ **Resolved by Sol Arch, 2026-12-13: 4.25–5.5 days** (back end +0.25–0.4, extend UI +0.1–0.15, lower end of each taken for overlap). S2 moves from 20.5–25.5 to 20.75–25.75. REQ-008's size is unchanged: the r7 late-bill work is counted here | Sol Arch (closed) |
| **r3:** once REQ-024 closes months, a late bill for a period whose month is closed is refused (REQ-008 r7), so the treasurer can only "Don't bill" it. Is that acceptable, or should a late bill's billed amount count in the month it is made, like corrections? Not reachable in R1 (nothing closes a month before REQ-024) | REQ-024 review (another BA), with the treasurer |
| Does a waiver need a board resolution reference, and in what format? (decision 3) | HOA board |
| Name a second treasurer before go-live, so a treasurer's own household can be corrected (decision 6; also REQ-012 decision 7) | HOA board |
| Should corrections show separately in the board financial report (REQ-039), the collections figures (REQ-023) and the fund summary (REQ-024), or net against billed? Whether "billed" in the collection rate includes corrections | Treasurer, with the accountant (REQ-023 review) |
| `closeMonth` refuses while a bulk correction dated in that month is unfinished: "A bill correction dated {month} is still running. Finish it first." | To be carried in REQ-024 (draft, another BA); not changed here |
| R1 writers write `oldestUnpaidDue`. `totals/receivables` is built and filled by REQ-018 (Sol Arch, 2026-12-07). Owner to confirm (decision 12) | Owner |
| ~~Size: Sol Arch's write-order note said "3–4 days", against 4–5.25 in his approved review~~ **Resolved by Sol Arch, 2026-12-07:** the size is 4–5.25 days; "3–4" was wrong, because `receivablesDelta` was never counted in REQ-046. S2's figure is unchanged | Sol Arch (closed) |
| Add "Correction" to the glossary (a line that changes what a bill asks for, dated when made; the bill itself never changes) and "Cancelled" as a bill status | BA, with the owner's approval |

*Closed in r2:* "Does the note move to a staff-only document?" Yes: `billAdjustmentNotes` (Sol Arch answer 1).

*Closed in r3:* TC-46 gaps NG-1 to NG-19, answered in this text; the log is [GAP-ANSWERS-TC-46](../test-cases/GAP-ANSWERS-TC-46.md). LEARNINGS candidate (Sol Arch, for when this lands): "a server-computed amount can't be the repeat key; store the request's shape" (NG-16).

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

#### Sol Arch review of r3 (draft, 2026-12-13)

*Sol Arch, 2026-12-13, read-only review of r3, REQ-008 r7 and [GAP-ANSWERS-TC-46](../test-cases/GAP-ANSWERS-TC-46.md) (commit `c0ffca6`).* **Verdict: supports, no must-fix.** Every must-fix gap (NG-1, 3, 10, 12, 16, 17, 19) is answered as he proposed; nothing contradicts decisions 1–12 or SA-001. Applied in r3.1:

| Finding | Severity | How it was handled |
|---|---|---|
| SR3-1 "Every writer increments" isn't true for REQ-024's `closeMonth`/`reopenMonth` (set fields) or REQ-022's category map | should-fix | Month totals row reworded: each writer changes only its own fields; no whole document or whole map. Follow-ups added for REQ-022 and REQ-024. Sol Arch adds the rule to CODING-STANDARDS and LEARNINGS when this lands |
| SR3-2 The late-bill confirm can go stale if a run finishes while it is open | should-fix | `seenLastRunNo` check and copy, in REQ-008 r7 (scenario there); Late bills row and copy here |
| SR3-3 A bulk start retry after its run finished would show "Bulk stale" | should-fix | Repeat key `startRequestId` on the run record; outcome note; new scenario "Retrying 'Correct bills' after the reply was lost" |
| SR3-4 Sharing the parser changes REQ-007 and REQ-008 behaviour | should-fix | One core `parsePesoToCentavos()` with thin wrappers; malformed commas refused in REQ-007 (follow-up) and REQ-008 r7 |
| SR3-5 Three writers of the same correction | should-fix | One helper `applyCorrectionInTx()`; runs read by id; one `monthlyTotals` write when the months match |
| SR3-6 Closed checks elsewhere and late-bill refusal copy | nit | Carried to REQ-024 (follow-up table; REQ-008 r7 note) |
| SR3-7 `cancel` and `by` on bulk and late notes | nit | Note row: `cancel: false`; `by` names the note's author |
| SR3-8 The board can't see a left-out run in the log line | nit | REQ-006 follow-up: payload arrays and " · {n} correction(s) left out (would go below ₱0.00)" on the line (BA's choice: show it) |
| SR3-9 REQ-024 says the admin office reads no correction lines | nit | Carried to REQ-024 (follow-up table) |
| SR3-10 Size | nit | 4.25–5.5 days (Open questions) |

**Departures accepted by Sol Arch:** NG-2 (left-out runs logged on `billing.lateBill`, not as `bill.adjusted`), NG-3 (stale copy with "Reload" for `nothingToCancel`), NG-5 ("₱" and exact thousands commas accepted). **Decision 13:** Sol Arch agrees with (a), no board notification for a late bill's correction. It is the one decision open for the owner.

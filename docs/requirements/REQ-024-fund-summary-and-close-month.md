# REQ-024: Fund summary and closing a month

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-006 Accounting and fund](../epics/EPIC-006-accounting-and-fund.md) |
| Backlog story | [24 Fund summary and closing a month](../backlog/BACKLOG.md#24-fund-summary-and-closing-a-month) |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 24A–24E of the R2 collect-and-account mockup. Repo copy: [req-018-027-mockup.html](../mockups/req-018-027-mockup.html). Not yet published as an artifact (main session to publish and put the link here) |
| Architecture | SA-001 §4.2 (`monthlyTotals/{period}`: `duesCentavos`, `feesCentavos`, `expensesCentavos`, `billedCentavos`, `closed`), §4.4 items 1 and 12 (reports read totals; closed months refuse edits), §8.1 (no one edits closed months), §11.1 R-11, Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-022 (expenses), REQ-023 (collections and the receipt-date rule), REQ-008 (billed totals) |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft. r2, 2026-11-28: reconciled with REQ-014 (conflict C1): a receipt from a closed month can be voided, the void counts in the month it is made; close-dialog copy now says this applies to expenses |

## Owner decisions

Not yet approved. The right-hand column is the BA's recommendation; the owner decides.

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (fund summary plus close a month, with a bank balance check), B (summary only, no closing) or C (send the month's figures to the HOA's accountant and keep the fund outside the portal) | **A** |
| 2 | **Opening fund balance**: who enters it, and when it can change | **The treasurer enters it once at setup, with its as-of date and the date the board approved it. It can be changed only until the first month is closed**, and every change is logged |
| 3 | **Who reopens a closed month** (EPIC-006 open question; the backlog copy says "ask the board") | **The treasurer, with a reason; every board member gets a notification.** The alternative, a board member reopening, gives the read-only board role its first write permission (REQ-002) |
| 4 | **Bank balance at close** | **Asked for, optional.** The portal shows the difference from the closing fund balance, and a note is required if it isn't ₱0.00. This is the EPIC-006 success measure |
| 5 | Close in order | **Yes.** A month can be closed only after it ends and only if every earlier month is closed. Reopening a month reopens nothing else, but later months can't be re-closed until it is closed again |

## Problem

The treasurer reports the fund to the board every month. In the mock-up (`fundFor()`, line 433) the opening balance of every month is recomputed from the start of time on each view, so deleting an old expense (`delExpense`, line 1407) silently changes every month after it, including months already reported. The board's frustration is "figures that don't agree with each other" ([Board member](../product/PERSONAS.md#board-member)).

Two things fix it: totals kept per month (SA-001 §4.4 item 1), and a **closed** month that refuses changes. REQ-023's receipt-date rule and its "void in the month of the void" rule mean collections never need to change a closed month; REQ-022's expenses are the only records dated freely, and they are refused for closed months.

## Options

### Option A: Fund summary, plus close a month with a bank check (recommended)

- **How it works:** Accounting → Fund summary for a month: Opening + Dues + Amenity fees (from R3) − Expenses = Closing, the collection rate, and expenses by category. When the month has ended, "Close {month}" asks for the bank balance on the last day, shows any difference, and locks the month. A closed month shows "Closed by {name} on {date}". Reopening needs a reason and notifies the board.
- **Cost:** moderate (backlog M). Summary page, close and reopen functions, the closed check in expense saves and billing, the opening balance setting.
- **Honest downside:** if the opening balance is wrong, every month is wrong; it must be agreed with the board before the first close.

### Option B: Summary only, no closing

- **How it works:** the summary page without close or reopen.
- **Cost:** cheap.
- **Honest downside:** a reported month can still change, which is the problem.

### Option C: The accountant keeps the fund

- **How it works:** the treasurer downloads collections (REQ-023) and expenses each month and sends them to the HOA's accountant, who keeps the fund in their own books.
- **Cost:** none in the portal.
- **Honest downside:** the portal's dashboard (REQ-025) and the board report (story 39) can't show a fund balance; two sets of figures again. A sensible answer only if the HOA already pays an accountant and wants their books to be the record.

### Recommendation

**Option A.** Closing is what makes the board's figures stop changing; the bank check is what makes them right.

## Story

As a treasurer, I want the fund balance for each month and the ability to close a finished month, so that the numbers I report to the board stop changing after I report them.

## Acceptance criteria (Option A)

```gherkin
Feature: Fund summary and closing a month

  Background:
    Given the treasurer is signed in
    And the opening fund balance is ₱185,000.00 as of Oct 1, 2026

  Scenario: Closing balance
    Given October 2026 has ₱30,600.00 dues collected and ₱28,600.00 expenses
    When the treasurer opens the Fund summary for October 2026
    Then it shows Opening ₱185,000.00, Dues ₱30,600.00, Expenses ₱28,600.00 and Closing ₱187,000.00
    And the November 2026 fund summary opens at ₱187,000.00

  Scenario: Amenity fees join the formula once bookings exist (R3)
    Given amenity booking has shipped and October 2026 has ₱850.00 of amenity fees
    Then the October 2026 closing balance is ₱187,850.00
    And deposits are not part of the fund summary

  Scenario: Figures agree with their pages
    When the treasurer opens the Fund summary for October 2026
    Then Dues equals the total in Collections for October 2026 (REQ-023)
    And Expenses equals the total in Expenses for October 2026, without voided expenses (REQ-022)

  Scenario: Where the money went
    Given October 2026 expenses are ₱18,000.00 Security, ₱7,500.00 Repairs & maintenance and ₱3,100.00 Utilities
    Then "Where the money went" lists them in that order with their amounts

  Scenario: Collection rate
    Given ₱56,070.00 was billed for October 2026 and ₱30,600.00 dues were collected in October 2026
    Then the summary reads "Collection rate 55% of ₱56,070.00 billed"
    And a note reads "Includes payments for earlier months."

  Scenario: Close a month with a matching bank balance
    Given it is Nov 5, 2026 and October 2026 is open
    When the treasurer presses "Close October 2026", enters a bank balance of ₱187,000.00 on Oct 31, 2026 and presses "Close October"
    Then the button reads "Closing…" and is disabled until it finishes
    And the summary shows "Closed by Rosa Villanueva on Nov 5, 2026"
    And the activity log records the close

  Scenario: The bank balance doesn't match (decision 4)
    When the treasurer enters a bank balance of ₱186,200.00 for October 2026
    Then they see "Difference: ₱800.00 less in the bank than the portal shows."
    And "Explain the difference" is required before "Close October" works
    When they enter "Bank charges and one cheque not yet cleared" and close
    Then the closed summary shows the difference and the note

  Scenario: Closing without a bank balance
    When the treasurer leaves the bank balance empty and closes October 2026
    Then the month closes
    And the summary shows "Bank balance not entered"

  Scenario: A closed month can't be changed
    Given October 2026 is closed
    When the treasurer records, edits or voids an expense dated Oct 20, 2026
    Then they see "October 2026 is closed. Date this in an open month, or reopen October first."
    And nothing is saved

  Scenario: A billing run can't add to a closed month
    Given October 2026 is closed
    When a billing run for October 2026 is started
    Then it is refused with "October 2026 is closed."

  Scenario: Voiding an old receipt doesn't change a closed month
    Given October 2026 is closed with Dues ₱30,600.00
    When the treasurer voids OR-00090 dated Oct 12, 2026 on Nov 8, 2026
    Then the void is saved without reopening October 2026 (REQ-014 decision 5)
    And October 2026 still shows Dues ₱30,600.00
    And the void is a minus line in November 2026 (REQ-023)
    And November 2026's Dues is ₱1,800.00 lower

  Scenario: A month that hasn't ended can't be closed
    Given today is Nov 28, 2026
    Then there is no "Close November 2026" button
    And the summary reads "You can close November 2026 from Dec 1."

  Scenario: Months close in order (decision 5)
    Given September 2026 is open
    When the treasurer opens the October 2026 summary
    Then "Close October 2026" is disabled with "Close September 2026 first."

  Scenario: Reopen a closed month (decision 3)
    Given October 2026 is closed
    When the treasurer presses "Reopen October 2026", enters "Expense receipt from the electrician arrived late" and confirms
    Then October 2026 shows "Open · reopened by Rosa Villanueva on Nov 12, 2026"
    And each board member's bell shows "October 2026 was reopened by the treasurer: Expense receipt from the electrician arrived late"
    And the activity log records the reopen with the reason

  Scenario: Reopening needs a reason
    When the treasurer confirms "Reopen October 2026" with no reason
    Then "Say why you're reopening October 2026" shows under Reason
    And the month stays closed

  Scenario: Closing twice closes once
    When the treasurer presses "Close October" twice quickly
    Then October 2026 is closed once and the activity log has one close

  Scenario: Set the opening fund balance (decision 2)
    Given no month has been closed
    When the treasurer opens Settings, Fund and enters ₱185,000.00 as of Oct 1, 2026, approved by the board on Sep 25, 2026
    Then the first fund summary is October 2026 and opens at ₱185,000.00

  Scenario: The opening balance is fixed after the first close
    Given October 2026 is closed
    When the treasurer opens Settings, Fund
    Then the opening balance is read-only with "Fixed after the first month was closed."

  Scenario: No opening balance yet
    Given the opening fund balance has not been set
    When the treasurer opens the Fund summary
    Then it reads "Set the opening fund balance before the first fund summary." with "Go to Settings"

  Scenario: Readable on a phone
    Given a screen 375 px wide
    Then the Opening, Dues, Expenses and Closing figures stack in one column
    And the page does not scroll sideways

  Scenario: A board member reads but can't close or reopen
    Given a board member is signed in
    When they open the Fund summary for October 2026
    Then they see the figures, the close status and any bank difference note
    And no "Close" or "Reopen" buttons are shown
    And their device's request to close a month is refused
```

## Data changes

| Field | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Month status | `monthlyTotals/{period}.closed` (SA-001 §4.2), plus `closedBy`, `closedAt` | Set only by `closeMonth`; cleared only by `reopenMonth` | Functions | Every write that is dated in a period |
| Opening and closing | `monthlyTotals/{period}.openingCentavos`, `.closingCentavos` | Opening = previous month's closing, or the setup balance for the first month; closing written at close | `closeMonth`; open months computed on read | Summary, REQ-025 |
| Bank check | `monthlyTotals/{period}.bankBalanceCentavos`, `.bankDifferenceNote` | Optional; note required if difference ≠ 0 | `closeMonth` | Summary |
| Close history | `monthlyTotals/{period}/events/{id}`: `close` / `reopen`, by, at, reason | Append-only | Functions | Summary, audit |
| Opening fund balance | settings `openingFund`: `amountCentavos`, `asOf`, `boardApprovedOn` | Editable only while no month is closed | Treasurer (function) | Summary |
| Change record | `auditLog` | Close, reopen, opening balance changes | Functions | Board, treasurer |

**What a closed month refuses:** expense create, edit and void dated in it (REQ-022); a billing run for it (REQ-008). Receipts never fall into a past month because they take the approval date (REQ-023 decision 2), and receipt voids go to the void's month, which is always the current, open month (REQ-023 decision 3, REQ-014 decision 5), so voiding a receipt from a closed month is allowed and changes nothing in it. Sol Arch to confirm every function that writes a dated money record checks `closed` in its transaction, and that rules refuse client writes into a closed period.

## UX/UI notes

- **Accessibility:** the five fund figures are a definition list with labels, not only a styled row; "Closed" is a word with an icon, not just a lock glyph; the close dialog takes focus and returns it.
- **Consistency:** reuses the mock-up's `.fund` strip and "Where the money went" bars. **Fund balance**, **Close a month**, **Collections**, **Expense** as in the glossary. The same reason-dialog shape as voids.
- **Mobile-first:** the strip stacks at 375 px (the mock-up already does at 760 px).
- **States:** no opening balance; open month (with "You can close … from {date}" if not ended); ready to close; closing; closed (with bank check result); reopened; error ("Couldn't close October 2026. Nothing changed. Try again.").
- **Forms:** bank balance uses the decimal keypad; the difference updates as it's typed; the close and reopen dialogs don't close on a backdrop click.
- **Safe actions:** "Closing…" disables the button; the function refuses a second close. Reopen needs a reason and tells the board.
- **Stable layout:** the difference line under the bank balance field reserves its space.
- **Roles:** treasurer closes and reopens; board reads; admin office, guards and homeowners are refused.

## Copy of record

| Where | Text |
|---|---|
| Heading | Fund summary · {Month YYYY} |
| Strip | Opening · + Dues · + Amenity fees (from R3) · − Expenses · Closing |
| Collection rate | Collection rate {p}% of {billed} billed · Includes payments for earlier months. |
| Categories | Where the money went |
| Close button | Close {Month YYYY} |
| Close dialog | Close {Month YYYY}? No expense dated in {Month} can be recorded, edited or voided after this. A receipt voided later counts in the month of the void. · Bank balance on {last day} (optional) · Close {Month} (in flight: Closing…) |
| Difference | Difference: {amount} less in the bank than the portal shows. · Difference: {amount} more in the bank than the portal shows. · Explain the difference |
| Closed | Closed by {name} on {date} · Bank balance {amount}, matches · Bank balance {amount}, difference {amount}: {note} · Bank balance not entered |
| Not ended | You can close {Month YYYY} from {first day of next month}. |
| Out of order | Close {Month YYYY} first. |
| Closed refusal | {Month YYYY} is closed. Date this in an open month, or reopen {Month} first. |
| Billing refusal | {Month YYYY} is closed. |
| Reopen dialog | Reopen {Month YYYY}? Board members will be told, with your reason. · Reason · Reopen {Month} |
| Reopen, no reason | Say why you're reopening {Month YYYY} |
| Reopened | Open · reopened by {name} on {date} |
| Board bell | {Month YYYY} was reopened by the treasurer: {reason} |
| No opening balance | Set the opening fund balance before the first fund summary. · Go to Settings |
| Opening fixed | Fixed after the first month was closed. |
| Error | Couldn't close {Month YYYY}. Nothing changed. Try again. |

## Out of scope

- A general ledger, double entry, budgets, bank feeds (EPIC-006 out of scope).
- The board financial report (story 39, D6).
- Cash on hand or petty cash as a separate fund.
- Approving a close by a second person.

## Open questions

| Question | Who decides |
|---|---|
| Owner decisions, rows 1–5 | Owner |
| What opening fund balance should the portal start from, and as of which date? | Treasurer, approved by the board |
| Who may reopen a closed month? (decision 3 recommends the treasurer, with the board told) | HOA board |
| Should the fund include more than one bank or e-wallet account, each with its own balance? | Treasurer |

## Sol Arch review

*Sol Arch, 2026-11-29. Status: **approved by the owner, 2026-11-29** ("Approve, fix 2 first"), r2 with the two fixes applied: one receivables design shared by REQ-018 and REQ-025, and REQ-025 brought in line with REQ-020's worked-out notice sequence.* Reviewed against SA-001 r6 (Final): §3, §4.2 (`MONTHLY_TOTALS`), §4.4 items 1 and 12, §8.1, §8.3, §11.2, R-11 and R-15. Also ADR-004 and ADR-005, CODING-STANDARDS (CS) 3, 5, 8, 9, 12, 14 and 15, LEARNINGS L-002, L-004 and L-006, the approved REQ-008, 011, 012, 013 and 014 with their reviews, and the drafts REQ-022, 023, 025, 031, 033, 039 and 046 (whose Sol Arch review is being written on this branch at the same time). Baseline: `main` at `280f017`, read on branch `docs/sa-review-046-s4`. There is no app code yet. The only code read is the mock-up `index.html`.

**Verdict: Supports Option A, with changes.** Closing a month fits Firestore well. Every writer of a dated money record already reads that month's totals document, so the close and the writes can't overlap. Three things the draft doesn't cover yet:
- **Reopening an older month breaks the later ones.** If October is reopened while November is closed, November's stored opening balance goes stale. I recommend that only the most recent closed month can be reopened (a change to decision 5).
- **The bank check will rarely match.** A payment made on Oct 30 but approved on Nov 2 is in the bank on Oct 31, but not in October's fund. From R3, amenity deposits sit in the bank too. The close dialog should show those amounts, so a difference can be explained.
- **Nobody owns the nightly reconciliation job.** REQ-009, 012, 014, 015, 023 and 039 all rely on it (SA-001 R-11), but no REQ builds or sizes it. I recommend this REQ owns it, and that closing a month runs the same recount first.

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: fund summary, close with a bank check | Yes | Moderate (M) | **Agree**, but it is more than M once the reconciliation job and the closed checks in billing are counted (Size below) |
| B: summary only, no closing | Yes | Cheap | Agree it is cheap. Not recommended: the reported figures can still change, which is the problem being solved |
| C: the accountant keeps the fund | Yes | None | Agree. A fair choice only if the HOA already pays an accountant who wants their books to be the record. REQ-025 and REQ-039 then can't show a fund balance |

#### Answers to the BA's points

1. **The closed check: every writer, listed.** Each function below reads `monthlyTotals/{month}` in its own transaction and refuses if `closed` is true.

   | Function (REQ) | Month it writes | Check today | Change needed |
   |---|---|---|---|
   | `decidePayment`, approve (REQ-012) | Approval month | Refuses (REQ-012 line 338) | None |
   | `decidePayment` for `amenityFee` (REQ-031) | Approval month | Same function | None |
   | `voidReceipt` (REQ-014) | Month of the void | Refuses (REQ-014 line 248) | None |
   | `saveExpense`, `updateExpense`, `voidExpense` (REQ-022) | Expense's month; both months on a date move | New | REQ-022 review |
   | `startBillingRun` (REQ-008) | Billed month | Not in REQ-008: a grep for "closed" finds only `openingClosed` (line 387) | Add the check |
   | Billing worker at finish: **sets** `billedCentavos` from a `sum()` (REQ-008 line 385) | Billed month | None | Add the check. Also, `closeMonth` refuses while that month's run is `running` |
   | `billHousehold`, a late bill: increments `billedCentavos` (REQ-008 line 400) | The bill's month, which may already be over | None | Add: refuse if closed. "Don't bill" stays allowed; it writes no total |
   | `adjustBill` and the bulk worker (REQ-046) | Month the correction is made | Added in REQ-046's review (its line 321) | None further |
   | `commitOpeningBalances`, `startAtZero` (REQ-008) | Opening bills | Run before go-live, so before any close. REQ-046's review keeps opening lines out of month totals | None |
   | `setOpeningFund` (this REQ) | `config/fund` | Refused once any month is closed | This REQ |
   | `reinstatePayment` script (REQ-014) | None: it creates a pending payment | — | None. Its later approval goes through `decidePayment` |

   - **Rules:** no client writes at all to `monthlyTotals`, `expenses`, `receipts`, `bills` or `billAdjustments`. Reads: treasurer and board; the admin office reads none of them (REQ-025 line 160). Rules therefore need no "closed" logic, and the rules tests prove every client write is refused.
   - **No trigger may write `monthlyTotals`.** A trigger runs after the record is saved, so it could land in a month closed in between (REQ-022 review, answer 1).
   - **Why the overlap can't happen:** every writer above reads and writes `monthlyTotals/{month}`, and `closeMonth` writes it too. Firestore's server library locks what a transaction reads ([Node.js `Transaction`](https://docs.cloud.google.com/nodejs/docs/reference/firestore/latest/firestore/transaction), fetched 2026-11-29). A write that commits before the close is counted by it; one that comes after sees `closed` and is refused.
2. **Opening and closing: stored on the month when it closes, worked out only for open months.**
   - `closeMonth` writes `openingCentavos` and `closingCentavos`. Months close in order, so the closed months run unbroken from the fund's start.
   - **An open month's opening** = the latest closed month's closing, plus each open month in between (dues + fees − expenses). That is 1 read plus 1 per open month, usually 2–3 reads.
   - **Before the first close,** it is the setup balance plus every month since the as-of date. The chain only grows if nobody closes; 3 years without a close would be 36 reads, which is still trivial. History is never read (SA-001 §4.4 item 1).
   - One pure function, `fundFor(period, totals)` in `shared/domain/fund.js`, is used by this page, REQ-025's dashboard and REQ-039, so they can't disagree. It replaces the mock-up's `fundFor()` (line 433), which adds up every payment and expense since the start on every view (L-002).
   - **The flaw in decision 5 as written:** "Reopening a month reopens nothing else." Say October is reopened while November is closed, and an October expense is added. October's closing changes, but November keeps the opening it stored at its close, so two closed months disagree. **Recommended:** only the most recent closed month can be reopened. To change October while November is closed, reopen November first, then October: two reasons, two board notices. Closing again goes forward in order, and each opening is taken from the month before. Owner and board to decide (change 1).
3. **Board notice on reopen: confirmed, through REQ-011.**
   - One notification per board member, written in `reopenMonth`'s own transaction. The board list comes from `staff` where `role == 'board'`.
   - The id is `reopen_{period}_{n}_{uid}`, where `n` counts the reopens, so a retry never sends a notice twice.
   - Add the row to REQ-011's catalogue (a follow-up to an approved REQ). Email is not included; REQ-019 decides email.
   - "Board members will be told" is true, because the notice is written in the same transaction (CS-12). It is in the portal only, so it must not say "emailed".
4. **Size: M is low. 3.25–4 days** (Size below). Most of the increase is the reconciliation job (0.5–0.75), which no REQ had counted, and the closed checks in billing.

#### What the functions do (for Dev)

**`closeMonth({period, bankBalanceCentavos?, note?})`**, in one transaction:
1. The caller is a treasurer (claim **and** `staff/{uid}`, L-004).
2. Read `monthlyTotals/{P}`. Already closed by this caller with the same input: return the result and write nothing (the "closing twice" scenario). Closed by someone else: "Already closed by {name}."
3. The month has ended (today in Asia/Manila is on or after the 1st of the next month). The month before is closed, or P is the fund's first month. `billingRuns/{P}` is not `running`.
4. **Recount**, using aggregation queries inside the transaction. The Node.js library supports `Transaction.get(AggregateQuery)` and locks every document the query matches (same page as above). The cost is one read per 1,000 index entries ([Aggregation queries](https://firebase.google.com/docs/firestore/query-data/aggregation-queries), fetched 2026-11-29). Recount dues and fees (REQ-023's formula: full amount by `period`, minus voids by `voidPeriod`), expenses, billed and corrections. If any figure differs from the stored totals, refuse with "Couldn't close October 2026. The figures need checking. The developer has been told." and log `totals.mismatch`. Closing is the one moment the figures must be right.
5. Opening = the previous month's closing (or the setup balance). Closing = opening + dues + fees − expenses. Bill corrections (REQ-046) are not cash and never enter this formula.
6. Bank check: `bankBalanceCentavos` is optional. Store `bankDifferenceCentavos`. A note is required if the difference isn't zero.
7. Write `closed`, `closedBy`, `closedByName`, `closedAt`, the opening, the closing and the bank fields; then `events/{n}` with a copy of every figure at this close; then `auditLog`.

**`reopenMonth({period, reason})`:** treasurer only. P must be the most recent closed month (change 1). Reason 5–200 characters. Clears `closed`. The previous close's figures stay in `events`. Writes the board notices and `auditLog`. A repeat is safe.

**`setOpeningFund({amountCentavos, asOf, boardApprovedOn, seenUpdatedAt})`:** treasurer only. `asOf` must be the 1st of a month. Refused once any month is closed. Every change goes in `auditLog`.

**`reconcileTotals`** (scheduled, 02:30 Asia/Manila, `functions/src/jobs/`): runs the same recount for every open month and for the most recent closed month. It also checks that receipt numbers have no gaps: the `count()` of receipts equals `counters/or.next` minus the first number (REQ-012 review). A difference logs `totals.mismatch`, which raises an alert (SA-001 §8.3). **The job never fixes anything itself.** An open month is fixed by a developer script that writes to the activity log. A closed month must be reopened first. **Not included:** the household recount (`pendingCentavos`, `balanceCentavos`) that REQ-014 and REQ-015 expect. That is +0.5 day; the BA to place it here or in its own story.

**Concurrency test (CS-8):** 20 expense saves and one close run in parallel in the emulator. Each save is either counted in the close or refused, never lost. Negative control: the same run with the closed check removed must fail.

#### Required changes (BA to apply)

1. **Decision 5:** "Reopening a month reopens nothing else" becomes "**Only the most recent closed month can be reopened.**" Add a scenario: "Given September and October 2026 are closed, Then 'Reopen September 2026' is disabled with 'Reopen October 2026 first.'" Owner and board decide.
2. **Decision 4, bank check:** show the two usual reasons for a difference, worked out by the function and stored at the close:
   - "Paid in October, approved later: ₱x (n receipts)", from receipts with `paidPeriod == P` and `period > P`
   - "Paid in October, still waiting for approval: ₱y (n)", from pending payments with `datePaid` in October

   Then show the difference left after those. Treasurer to confirm. +0.25 day. Needs REQ-023's `paidPeriod` on receipts.
3. **Amenity deposits (R3).** Deposits sit in the bank account but are not fund money, so from R3 every month will show a difference. Add to Out of scope: "From R3, the bank check adds 'Amenity deposits held' (REQ-031 and REQ-033 keep that figure)." REQ-031 needs a matching line.
4. **Closing and billing.** Refuse a close while that month's billing run is still running. If the month was never billed, ask "October 2026 was not billed. Close anyway?" (treasurer to confirm). Raise the `startBillingRun`, run-finish and `billHousehold` checks (answer 1) as a follow-up to the approved REQ-008.
5. **Collection rate and bill corrections.** Say whether "billed" includes REQ-046 corrections made in the month. **Recommended:** billed plus corrections made in the month, with "after corrections" in the copy. Otherwise REQ-046's `adjustedCentavos` is written and never read. Treasurer to confirm.
6. **The opening balance date.** `asOf` is the 1st of a month, no earlier than the first month expenses are recorded in the portal. R1 months have receipts but no expenses, so a fund summary for them would overstate the fund. Months before `asOf` have no fund summary and can't be closed. Add a scenario.
7. **Data changes:** add `closedByName`, `bankDifferenceCentavos`, the two figures from change 2, and the figure copy kept in `events` at each close. "Where the money went" reads `monthlyTotals/{P}.expensesByCategoryCentavos` (REQ-022 review), in category order by amount, with a comparator (S2871). The collection rate reads `adjustedCentavos` (change 5). Add `config/fund` with `amountCentavos`, `asOf` and `boardApprovedOn`.
8. **Close dialog copy.** If REQ-022 decision 7 (b) is chosen, it becomes: "No expense dated in {Month} can be recorded or edited after this. A receipt or expense voided later counts in the month of the void." The BA's mock-up still has the old wording (`req-018-027-mockup.html` line 476; RELEASE-PLAN follow-up).
9. **Add a scenario: the figures don't agree at close.** "Given October's stored expenses total differs from its expenses, When the treasurer closes October, Then 'Couldn't close October 2026. The figures need checking. The developer has been told.' shows and October stays open."

#### Risks not covered

- **The treasurer can close and reopen alone.** The board is told, and each close's figures are kept in `events`. So "closed at ₱187,000.00, re-closed at ₱185,800.00" stays visible to the board. Who may reopen is still the board's decision (Open questions).
- **A wrong opening balance makes every month wrong** (the BA's own downside). The board-approval date is stored with the balance, and the balance is fixed after the first close.
- **Time zone (R-15).** "The month has ended" is decided by server time in Asia/Manila. Test at 23:59 on the last day and 00:00 on the 1st.
- **More than one bank account** (Open questions). The design holds one bank figure. A list per account changes the dialog and the data, about +0.5 day. Decide before the build.
- **Restoring a backup** to a new database can undo a close, or bring back a month that was reopened. The restore runbook must compare `events` with the activity log.
- **REQ-046's bulk correction** writes the month total once at the end (its review), so it doesn't contend with a close. If that changes, its per-household writes would queue on this document.
- **Cost.** A close is about 10 aggregation reads and a few writes. The nightly job is about 10 aggregations a night. Trivial.
- **SonarQube.** Write `closeMonth` as small steps (`assertCanClose`, `recount`, `computeFund`, `bankCheck`, `writeClose`), each at or under 15 cognitive complexity. `fund.js` is pure and counts towards coverage.

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | "Closing…" flag. A repeat close or reopen by the same person returns the result. Notice ids are fixed |
| Stale reference | The close reads the month, the month before and the billing run in its transaction. `setOpeningFund` uses `seenUpdatedAt` |
| Deletes | None. `events` is append-only |
| Field written and never read | `adjustedCentavos` is read by the collection rate (change 5). `expensesByCategoryCentavos` is read by "Where the money went". `paidPeriod` is read by the bank check |
| Schema and rules as a pair | No client writes to any money collection. The functions and rules deploy before the screen (CS-13) |
| Shared helper | `fund.js` is shared with REQ-025 and REQ-039. `dates.js` is shared with everything. Run all suites |
| Copy | "Board members will be told" is true (in the portal only). "Closed by {name}" comes from `closedByName` |
| Existing data | R1 months before `asOf` are left out (change 6). Missing `monthlyTotals` fields count as zero |
| Identity | Month key `YYYY-MM`. One fund per HOA project (ADR-005) |
| Roles | Treasurer closes and reopens. Board reads. Admin office, guards and homeowners are refused, in rules and in the functions |
| Environments | Separate projects. Staging closes never touch production |
| Secrets and PII | Reasons and notes stay on the month. Logs hold the month and the field name only |
| Network | "Couldn't close {Month}. Nothing changed. Try again." The retry is safe |
| Scale and cost | As above |
| Dependencies | None new |
| Observability | `totals.mismatch` alert, plus an alert if the nightly job hasn't run in 26 hours |

#### SA-001 follow-ups (recommended; SA-001 not edited)

1. §3: add the functions `closeMonth`, `reopenMonth` and `setOpeningFund`, and the scheduled job `reconcileTotals`.
2. §4.2 `MONTHLY_TOTALS`: add `adjustedCentavos`, `expensesByCategoryCentavos`, `openingCentavos`, `closingCentavos`, `closedBy`, `closedByName`, `closedAt`, the bank fields and the `events` subcollection. Add `config/fund`.
3. R-11: name REQ-024 as the owner of the reconciliation job, with REQ-023's formula. Add: "closing a month runs the recount and refuses on a difference", and, if decided, "only the most recent closed month can be reopened".
4. §8.1: the treasurer row "close months" becomes "close and reopen months" (pending the board's decision 3). Admin row: "Edit closed months" becomes "nobody can".
5. §11.2 "Existing data": R1 months before the fund's opening date have dues but no expenses, and get no fund summary.
6. §8.3: add the alerts on `totals.mismatch` and on the reconciliation job not having run in 26 hours.

#### Size with mock-up reuse (2026-11-29)

**3.25–4 person-days with Claude Code** (BA: 2–3; sizing review: 1.75–2.75). **+0.25 if change 2 is accepted; +0.5 if the household recount is placed here.** The increase is the reconciliation job, the recount at close, and the closed checks in billing.

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.25 · 0.25 · 0.5 · 1.75–2.25 · 0.5–0.75
- **Reuses:** Port: the Fund summary tab in `aAcct()` at `index.html:765` (lines 787–793): the collection-rate line 791, the `.fund` strip 792 (its CSS at 237–242 already stacks at 760 px), and "Where the money went" 789 and 793 (`.hbar` CSS 233–235); `monthSelect()` 764. Extend: no opening balance, not yet ended, out of order, closed and reopened states (BA screens 24A and 24E, `req-018-027-mockup.html` 422 and 430). New: the close dialog with the bank difference, the reopen dialog, and Settings → Fund (BA screens 24B–24D, lines 424–428). The mock-up has no opening-balance screen, only the seed value `openingFund:185000` at line 527. Not reused: `fundFor()` 433, `expIn()` 431 and `billedIn()` 432, which add up history on every view (L-002). Back end: `closeMonth`, `reopenMonth`, `setOpeningFund`, `reconcileTotals`, `fund.js`, and the billing checks.

# REQ-018: Delinquent accounts list

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-005 Collections and notices](../epics/EPIC-005-collections-and-notices.md) |
| Backlog story | [18 Delinquent accounts list](../backlog/BACKLOG.md#18-delinquent-accounts-list) |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 18A–18E of the R2 collect-and-account mockup. Repo copy: [req-018-027-mockup.html](../mockups/req-018-027-mockup.html). Not yet published as an artifact (main session to publish and put the link here) |
| Architecture | SA-001 §4.2 (`households` totals: `balanceCentavos`, `overdueCount`, `standing`), §4.4 item 1 (totals kept by functions, `shared/domain/ledger.js`), §7 (50 rows per page, indexed queries), Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-008 (billing run), REQ-009 (statement and allocation), REQ-012 (payment approval), REQ-014 (void) |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft. r2, 2026-11-28: reconciled with REQ-034 (conflict C4): standing is worked out when read, from the stored unpaid due dates and today's Manila date, by one shared rule; no stored standing is relied on |

## Owner decisions

Not yet approved. The right-hand column is the BA's recommendation; the owner decides. Board questions stay under Open questions.

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (Delinquent accounts page in Collections), B (a "Delinquent" filter on the Homeowners page) or C (a weekly spreadsheet export) | **A.** Story 20 needs a place for the next-notice button, and B's columns are the wrong ones for collections |
| 2 | **D2 grace period.** Until the board decides, when does an unpaid bill become overdue? | **The day after the due date (grace 0 days)**, with "Grace period (days)" as a setting so the board's answer is a setting change, not a rebuild. Penalties and interest stay out until D2 is decided |
| 3 | Who sees the list | **Treasurer and admin office** see it in full. **Board members** see it read-only (they decide on endorsement to counsel). Homeowners and guards never see it |
| 4 | Deactivated households (REQ-003) that still owe | **Not listed by default**; shown under a "Deactivated" filter so the debt is not forgotten |
| 5 | How standing stays right as the calendar moves (r2, conflict C4 with REQ-034) | **Worked out when read, never stored as the answer.** Functions keep only the dates (`oldestUnpaidDue`, `unpaidBills`); "Delinquent" or "Good standing" is decided at the moment of reading by one rule in `shared/domain` (`oldestUnpaidDue` earlier than today in Manila minus the grace period). This list, the Homeowners pill, statements (REQ-009), the dashboard (REQ-025), the booking pause (REQ-034) and later certificates all call that rule. No midnight job, so nothing to go stale or to monitor. If Sol Arch keeps a stored `standing` for other reasons, it is a display hint only and no decision reads it |

## Problem

The treasurer has to know who is behind, by how much, and what was last sent to them. The mock-up's Collections page (`aColl()`, line 797) works this out in the browser by re-running every household's ledger on every view (`ledger()`, line 414), which SA-001 §4.4 item 1 rules out at 623+ households. It also shows the *total* balance, which includes the current month that is not yet due, and it doesn't warn that a household already has a payment waiting for approval, so the treasurer may chase someone who has paid (EPIC-005 risk).

The mock-up's board report sample puts collection at 51% of billing (EPIC-005). At that rate, a large share of 623 households may be delinquent in any month, so the list must be quick to work through, not just correct.

Who has the problem: the [Treasurer](../product/PERSONAS.md#treasurer), weekly, and daily in collection weeks.

## Options

### Option A: Delinquent accounts page in Collections (recommended)

- **How it works:** Collections → "Delinquent accounts". One row per delinquent household, furthest behind first: lot, owner, months overdue, overdue amount, total balance, last notice, and a flag when a payment is waiting for approval. Chips filter by "1 month", "2–3 months", "4+ months". A search box finds a lot or owner. A summary line counts households and the overdue total. Story 20 adds the next-notice button to each row.
- **Where it lives:** staff navigation, Collections (the mock-up's "Collections & Notices").
- **Cost:** cheap to moderate. The page is cheap; the work is in keeping each household's overdue figures right as time passes (see Data changes).
- **Excludes:** nothing by device; it becomes cards on a phone.
- **Honest downside:** another page to maintain alongside the Homeowners list.

### Option B: A "Delinquent" filter on the Homeowners page

- **How it works:** the REQ-003 directory gains a standing pill and a "Delinquent only" filter, sorted by months overdue.
- **Cost:** cheap.
- **Honest downside:** the directory shows contacts and link status, not the last notice or a pending payment, and it has nowhere natural for the notice actions in story 20. It would grow into Option A anyway.

### Option C: Weekly spreadsheet export, worked outside the portal

- **How it works:** the treasurer downloads a CSV of balances and works the list in Excel, as many HOAs do today.
- **Cost:** cheap.
- **Honest downside:** names and debts in a spreadsheet that gets emailed and copied (RA 10173 security of personal information), already out of date by the next approval, and no link to notices. The reports in story 35 (R3) will offer a delinquency CSV for the board; it shouldn't be the treasurer's working tool.

### Recommendation

**Option A.** The overdue figures it needs are required by statements (REQ-009), notices (REQ-020), the dashboard (REQ-025) and certificates (R3) anyway, so the page itself is the cheap part. Showing the overdue amount separately from the total balance, and flagging pending payments, are what stop wrong or unfair follow-ups.

## Story

As a treasurer, I want a list of households with overdue bills, the furthest behind first, so that I know who to follow up and how far behind they are.

## Acceptance criteria (Option A)

```gherkin
Feature: Delinquent accounts

  Background:
    Given dues are ₱1,800.00 a month
    And each period's due date is its last day, in Manila time
    And the grace period is 0 days

  Scenario: An unpaid bill becomes overdue the day after its due date
    Given November 2026 is billed with a due date of Nov 30, 2026
    And Blk 3 Lot 2 has not paid November and owes nothing else
    And nothing has been billed, approved or voided for Blk 3 Lot 2 since Nov 30, 2026
    When the treasurer opens Delinquent accounts on Dec 1, 2026 at 12:01 AM Manila time
    Then Blk 3 Lot 2 is listed with months overdue 1 and overdue ₱1,800.00
    And on the Homeowners page Blk 3 Lot 2 shows "Delinquent"

  Scenario: A bill is not overdue on its due date
    Given Blk 3 Lot 2 has not paid November 2026 and owes nothing else
    When the treasurer opens Delinquent accounts on Nov 30, 2026 at 11:00 PM Manila time
    Then Blk 3 Lot 2 is not listed
    And on the Homeowners page Blk 3 Lot 2 shows "Good standing"

  Scenario: A grace period delays overdue (once the board sets one, D2)
    Given the treasurer has set the grace period to 5 days
    And Blk 3 Lot 2 has not paid November 2026
    When the treasurer opens Delinquent accounts on Dec 5, 2026
    Then Blk 3 Lot 2 is not listed
    And on Dec 6, 2026 it is listed

  Scenario: Paying the overdue amount removes the household
    Given Blk 3 Lot 2 is listed with overdue ₱1,800.00
    When the treasurer approves a ₱1,800.00 payment from Blk 3 Lot 2
    Then Blk 3 Lot 2 is no longer listed
    And on the Homeowners page it shows "Good standing"

  Scenario: A partial payment pays the oldest bill first
    Given Blk 6 Lot 9 has not paid September, October or November 2026
    When a ₱2,000.00 payment from Blk 6 Lot 9 is approved on Dec 2, 2026
    Then Blk 6 Lot 9 is listed with months overdue 2 and overdue ₱3,400.00
    And its oldest overdue period reads "October 2026"

  Scenario: Overdue amount and total balance are shown separately
    Given Blk 3 Lot 2 has not paid November 2026
    And December 2026 is billed but not yet due
    When the treasurer opens Delinquent accounts on Dec 3, 2026
    Then Blk 3 Lot 2 shows overdue ₱1,800.00 and total balance ₱3,600.00

  Scenario: A payment waiting for approval is flagged
    Given Blk 3 Lot 2 is delinquent by ₱1,800.00
    And Blk 3 Lot 2 has submitted a ₱1,800.00 payment that is pending approval
    When the treasurer opens Delinquent accounts
    Then Blk 3 Lot 2 is still listed
    And its row reads "Payment pending approval: ₱1,800.00" with a link "Review payment"

  Scenario: Furthest behind first
    Given Blk 3 Lot 2 is 3 months overdue, Blk 1 Lot 3 is 1 month overdue and Blk 8 Lot 4 is 3 months overdue
    When the treasurer opens Delinquent accounts
    Then the order is Blk 3 Lot 2, Blk 8 Lot 4, Blk 1 Lot 3
    And households with the same oldest overdue period are in lot order

  Scenario: A household with an advance payment is never listed
    Given Blk 2 Lot 7 paid ₱5,400.00 in October 2026 and has a credit of ₱1,800.00
    When November 2026 becomes overdue
    Then Blk 2 Lot 7 is not listed

  Scenario: Voiding a payment puts the household back on the list
    Given Blk 5 Lot 1 is in good standing because OR-00093 for ₱1,800.00 paid November 2026
    When the treasurer voids OR-00093 on Dec 4, 2026 (REQ-014)
    Then Blk 5 Lot 1 is listed with months overdue 1 and overdue ₱1,800.00

  Scenario: Filter by how far behind
    Given 30 households are 1 month overdue, 9 are 2 to 3 months and 4 are 4 or more months
    When the treasurer picks "4+ months"
    Then only those 4 households are listed
    And the chips read "All (43)", "1 month (30)", "2–3 months (9)", "4+ months (4)"

  Scenario: Search by lot or name
    When the treasurer types "blk 3" in "Search name or lot"
    Then only delinquent Block 3 households are listed, not Blocks 30 to 39

  Scenario: Summary line
    Given 43 households are delinquent with ₱135,000.00 overdue in total
    Then the page reads "43 delinquent households · ₱135,000.00 overdue"

  Scenario: Deactivated households are kept apart
    Given Blk 7 Lot 1 is deactivated and has 2 overdue months
    When the treasurer opens Delinquent accounts
    Then Blk 7 Lot 1 is not in the default list
    And it is listed under the "Deactivated" filter

  Scenario: Nobody is delinquent
    Given every household is in good standing
    Then the page reads "No delinquent accounts. Every household is in good standing."

  Scenario: Before the first bill is overdue
    Given no billed period has passed its due date
    Then the page reads "No bills are overdue yet. Households appear here the day after a due date passes."

  Scenario: The list can't load
    Given the network drops while the list is loading
    Then the page reads "Couldn't load delinquent accounts. Check your connection and try again." with a "Try again" button

  Scenario: Readable on a phone
    Given a screen 375 px wide
    Then each household shows as a card with lot, owner, months overdue, overdue amount and last notice
    And the page does not scroll sideways

  Scenario: A board member sees the list but can't act on it
    Given a board member is signed in
    When they open Delinquent accounts
    Then they see the list
    And no "Send" buttons or tick boxes are shown

  Scenario: Homeowners and guards are refused
    Given a homeowner is signed in
    When they open the Delinquent accounts address directly
    Then they see "You don't have access to this page"
    And their device's request for other households' balances is refused
```

## Data changes

| Field | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Oldest unpaid due date | `households/{id}.oldestUnpaidDue` (`YYYY-MM-DD` or null) | Due date of the oldest bill not fully paid, after oldest-first allocation (`shared/domain/ledger.js`) | The functions that bill, approve and void (REQ-008, REQ-012, REQ-014) | This list; standing |
| Unpaid bills summary | `households/{id}.unpaidBills`: list of `{period, dueDate, unpaidCentavos}` | Only bills not fully paid; a few entries at most | Same functions | Months overdue and overdue amount, worked out against today |
| Pending payment total | `households/{id}.pendingCentavos` | Sum of this household's pending payments | REQ-010 submit and REQ-012 decide | "Payment pending approval" flag |
| Last notice | `households/{id}.lastNotice`: `{type, date, noticeId}` | Written when a notice is sent (REQ-020) | `sendNotice` | Last-notice column |
| Grace period | settings `graceDays` (Sol Arch to name) | Whole days, 0–60, default 0 (D2) | Treasurer, in Settings | Overdue rule, statements (REQ-009) |
| Standing | Not stored as the answer (decision 5). Worked out on read from `oldestUnpaidDue`, `graceDays` and today in Manila by one `shared/domain` rule. SA-001 §4.2's `standing` and `overdueCount`, if kept, are display hints only | — | This list, Homeowners pill, REQ-009, REQ-025, REQ-034 |

**Why on read (decision 5).** Overdue changes with the calendar, not with a write: a bill becomes overdue at midnight with nothing saved, so a stored `standing` or `overdueCount` goes stale unless a daily job rewrites it. Working it out on read avoids that:

- **The list:** query `active == true and oldestUnpaidDue < (today − graceDays)`, ordered by `oldestUnpaidDue` then `lotKey`. That order *is* "furthest behind first". Months overdue and the overdue amount come from `unpaidBills` against today.
- **A single household** (pill, statement, booking pause): the same rule applied to that household's `oldestUnpaidDue`, in the browser for display and inside the function's transaction wherever a decision depends on it (REQ-034).

The alternative, a daily job at 00:15 Manila rewriting `standing` and `overdueCount`, leaves a 15-minute window, a job to monitor, and a stale answer if the job fails. It is not recommended.

The summary line ("43 delinquent households · ₱135,000.00 overdue") needs a count and a sum over the query: Sol Arch to confirm an aggregation query or a kept total. The list reads 50 households per page.

## UX/UI notes

- **Accessibility:** months overdue is a number in its own column, not only a colour. The "Payment pending approval" flag is text with an icon, not just a tint. Chips are buttons with `aria-pressed` and counts in the label. Table has a caption.
- **Consistency:** reuses the mock-up's table, chips, `.pill` and search box. Terms from the glossary: **Delinquent**, **Good standing**, **Overdue**, **Balance**. The column is "Overdue", not "Past due" or "Arrears".
- **Mobile-first:** cards below 640 px with lot and overdue amount first; the treasurer approves on the phone and may check the list there. Primary action (story 20) sits at the bottom of each card.
- **States:** empty (all paid), empty (nothing overdue yet), loading skeleton of 5 rows, error with retry, filtered-empty ("No households 4+ months overdue").
- **Forms:** search is debounced (200 ms) and re-renders only the list.
- **Safe actions:** none on this page by itself (sending is REQ-020).
- **Stable layout:** the pending-payment flag line reserves its space on every card, so cards don't change height as data loads.
- **Roles:** treasurer and admin office full; board read-only (no tick boxes, no send buttons, enforced by the send function too); homeowners and guards refused by rules. Hidden is not protected: Sol Arch to confirm rules deny other households' totals to homeowners.
- **Privacy (RA 10173):** the list never leaves the staff screens. No "print the delinquent list" button. There are NPC cases about HOAs posting delinquent lists (for example NPC 21-010 to 21-015); the BA has not verified their outcome, so the DPO should advise before anyone shares this list outside the treasurer, office and board.

## Copy of record

| Where | Text |
|---|---|
| Page heading | Delinquent accounts |
| Summary | {n} delinquent households · {amount} overdue |
| Columns | Household · Months overdue · Overdue · Total balance · Last notice |
| Chips | All ({n}) · 1 month ({n}) · 2–3 months ({n}) · 4+ months ({n}) · Deactivated ({n}) |
| Oldest overdue | Oldest overdue: {period} |
| Pending flag | Payment pending approval: {amount} · Review payment |
| Last notice none | None sent |
| Standing pills | Delinquent · Good standing |
| Empty, all paid | No delinquent accounts. Every household is in good standing. |
| Empty, nothing overdue yet | No bills are overdue yet. Households appear here the day after a due date passes. |
| Empty, filter | No households {filter} overdue. |
| Error | Couldn't load delinquent accounts. Check your connection and try again. · Try again |
| No access | You don't have access to this page |

## Out of scope

- Penalties and interest (D2). Overdue is shown without them until the board decides.
- Payment arrangements and instalment plans (EPIC-005 out of scope).
- Sending notices (REQ-020, REQ-021).
- The delinquency and aging report with CSV for the board (story 35, R3).
- Showing delinquency to homeowners (their own standing is on their statement, REQ-009, and dashboard, REQ-015).

## Open questions

| Question | Who decides |
|---|---|
| Owner decisions, rows 1–5 | Owner |
| D2: grace period, penalty and interest | HOA board |
| May the list (or a count) be shown at the general assembly? | HOA board, with the DPO |
| Is a household with only a partly paid overdue month "Delinquent"? This REQ says yes (any unpaid amount after the due date). | HOA board |

## Sol Arch review

*Sol Arch, 2026-11-29. Status: **approved by the owner, 2026-11-29** ("Approve, fix 2 first"), r2 with the two fixes applied: one receivables design shared by REQ-018 and REQ-025, and REQ-025 brought in line with REQ-020's worked-out notice sequence.* Baseline: `main` at `280f017` (worktree branch `docs/sa-review-046-s4`). There is no app code yet (no `web/`, `functions/` or `shared/` folder), so the only code read is the mock-up. Read: SA-001 Final r6 §3, §4.2, §4.3 Flow 2 and Flow 4, §4.4 item 1, §7, §8.1, R-11, R-15; the approved REQ-003 (board refused the household list), REQ-008 r3 (no stored overdue count; opening balances), REQ-009 r3 (all bills plus one paid total), REQ-012, REQ-014 and REQ-015 (the server-kept `openBills` summary and `shared/domain/aging.js`); the drafts REQ-034 and REQ-035, which build on this REQ; RELEASE-PLAN conflict C4; CODING-STANDARDS (CS) 1, 8, 9, 11, 14; LEARNINGS L-002 and L-006. Mock-up read: `aColl()` (`index.html` 797–810), `ledger()` 414–424, `isDelinquent` 425, `lastNotice` 426, the standing pill in `aHo()` 761, `hoDetail` 1383–1386.

Greps behind the claims below (repo-wide, `docs/` and `index.html`):

| Searched for | Hits | Where |
|---|---|---|
| `openBills` | 12 in 4 REQ/architecture files | REQ-012 (3), REQ-014 (3), REQ-015 (6): approved, written by 008/012/014 |
| `unpaidBills` | 5 | REQ-018 (3), REQ-035 (2). Not in any approved REQ |
| `oldestUnpaidDue` | 11 | REQ-018 (7), REQ-034 (3), REQ-035 (1). Not written by any approved REQ yet |
| `overdueCount` | 25 | SA-001 §4.2 line 234; REQ-015 and REQ-018/034 (each saying "not stored"); `index.html` 14 (the mock-up's `ledger()` result) |
| `standing` as a stored field | 2 | SA-001 §4.2 line 235 and Flow 2 line 474 |
| `graceDays` | 4 | REQ-018 (3), REQ-034 (1) |

**Verdict: Supports Option A, with changes.** The C4 divergence is **confirmed**: standing is worked out when read. The page itself is cheap. The changes are about reusing the summary that the approved REQs already write, instead of a second one, and about the board's access, which conflicts with an approved REQ. The summary line reads the kept `totals/receivables` document, which this REQ builds and sizes for REQ-025 as well (answer 2).

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: Delinquent accounts page | Yes | Cheap to moderate | **Agree.** Most of the work is one more derived field in the functions that already recompute `openBills`, plus the kept `totals/receivables` document shared with REQ-025 (answer 2) |
| B: filter on Homeowners | Yes | Cheap | Agree on cost and downside. The directory query (REQ-003 index `active, block, lot`) can't sort by how far behind a household is |
| C: weekly spreadsheet | Yes | Cheap | Agree. It is also the option with the worst privacy exposure (RA 10173 security of personal information, requester and DPO to confirm) |

#### Answers to the BA's points

1. **C4, standing worked out when read: confirmed. SA-001's stored `standing` and `overdueCount` should be removed, not kept as a "display hint".**

   *Why.* Becoming overdue is caused by the calendar, not by a write. At 12:00 AM Manila on Dec 1 nothing in the database changes, yet November's unpaid bills become overdue. A stored answer is therefore wrong from midnight until something rewrites it. Becoming current is different: it always comes with a write (an approval, a bill correction under REQ-046, an opening-balance load). So the only thing that must be stored is the date. The answer is one comparison on read:

   `delinquent = oldestUnpaidDue != null && oldestUnpaidDue < (todayManila − graceDays)`

   With a due date of Nov 30 and grace 5, that is false on Dec 5 and true on Dec 6, which matches the BA's grace scenario.

   | | On read (recommended) | Stored, rewritten by a daily job |
   |---|---|---|
   | Correct at 12:00 AM | Yes | No. Wrong until the job runs (the BA's 15-minute window), and all day if the job fails |
   | Running cost | None extra: the date is on the household document every reader already loads | About 623 reads a day plus the flips. Small (~19K reads a month against 50K free a day), but not zero |
   | Moving parts | One pure function in `shared/domain/aging.js` | A scheduler job, a heartbeat alert, a second writer of the same field, and a rerun runbook |
   | Failure mode | A reader that skips the shared helper | A silent stale answer read by bookings, notices and certificates |
   | Build cost | About 0.25 day (helper plus tests), already inside REQ-015's `aging.js` | About 0.75–1 day (job, alert, idempotent rerun, tests) |

   I also reject keeping `standing` as a hint. A field that is right only some of the time will be read by someone. That is the "field written and never read correctly" risk on the checklist.

   **Impact on REQ-034 (booking pause): none beyond its r2.** `requestBooking` already reads `households/{hh}` and `config/settings` inside its transaction (SA-001 Flow 2). It reads `oldestUnpaidDue` and `graceDays` from those same two documents and calls the same helper with the **server's** Manila date. That adds no reads. A request made at 11:59 PM on the due date is allowed, and one at 12:00 AM is refused, with nothing written in between. If C4 were rejected, REQ-018 and REQ-034 would both need the daily job and the staleness copy. Neither is recommended.

2. **Summary line: from the kept `totals/receivables` document, built in this REQ and also read by REQ-025's dashboard. Rows and chip counts: from one read of the delinquent set, counted in the browser.** (r2, at approval: one design for REQ-018 and REQ-025. The first draft counted the summary line in the browser too.)
   - *Why not aggregation.* Firestore's `count()` and `sum()` can count households with `oldestUnpaidDue` before a date. They can't sum the **overdue** amount, because that depends on today. The current month's bill sits inside `balanceCentavos` until it falls due. `sum(balanceCentavos)` would give "total balance", not "overdue". Aggregations also don't work with live listeners ([Firebase aggregation queries](https://firebase.google.com/docs/firestore/query-data/aggregation-queries), fetched 2026-11-29).
   - *Why not a kept answer.* A kept "overdue total" goes stale at midnight, which is the C4 problem again. `totals/receivables` keeps **amounts by due date**, not the answer (fields in REQ-025 answer 1; writers in the table below). On read, `aging.receivablesSummary(doc, cutoff)` adds up the due dates before the cut-off: households = sum of `householdsByOldestDue`, overdue = sum of `unpaidByDueDate`. Nothing stored says "overdue".
   - *Why the summary uses the document, not the list.* REQ-025's tile must show the same two figures in about 25 reads whatever the number of households, and the board's no-names figures (change 4a) can't come from `households`, which the board may not read. One document and one helper give this summary line, the tile and the board's figures by construction. Counting the list here as well would be a second way to get the same number.
   - *The list.* One query, `households where active == true and oldestUnpaidDue < cutoff, orderBy oldestUnpaidDue`, with a live listener, plus a listener on `totals/receivables` for the summary line. Each household document already carries `openBills`, so each row's months overdue and overdue amount, the chip counts ("1 month", "2–3", "4+": months need each household's bills, which the document doesn't hold), "blk 3" search and the 50-per-page display come from that one result. Pagination is a display choice. It doesn't need extra queries. The summary line equals the sum of the rows because the same transactions write both. A unit test on seed data asserts it, and the nightly check alerts on drift.
   - *Read cost per page open:* one read per delinquent household and one for `totals/receivables`, plus one per change while the page is open. With 300 delinquent households (about half of 623, from the 51% sample) and 15 staff opens a day, that is about 4,500 reads a day against the 50,000 free (SA-001 §7). At 10× (6,000 households) it would be about 45,000. **Revisit the design at about 2,000 delinquent households.**
   - *Exception to SA-001 §7.* This is a deliberate exception to "50 rows per page, never a scan". It is bounded by active households, staff-only and listener-based. Record it in SA-001 (follow-up 3).
3. **Indexes.** One composite index serves both lists: `households (active ASC, oldestUnpaidDue ASC)`. The default list uses `active == true`. The "Deactivated" filter is the same query with `active == false`, run only when that chip is pressed. No `lotKey` in the index: the tie-break is done in the browser by block number, then lot, with an explicit comparator (CS, S2871). `lotKey` sorts as text, so `B100` would come before `B20`. Firestore leaves out documents that lack the filtered field ([ordering and limiting](https://firebase.google.com/docs/firestore/query-data/order-limit-data), fetched 2026-11-29). Households that owe nothing hold `null`, which never matches a date range. No back-fill is needed for households that owe nothing.
4. **Size:** see the end. It is **2.5–3.25 days** (was 1.25–1.5 in REVIEW-sizing-reuse), including the kept `totals/receivables` document shared with REQ-025. The BA's "S plus about 1 day" is close.

#### Data and functions for Dev

| Item | Design |
|---|---|
| Unpaid bills summary | **Use the approved `households/{id}.openBills`** `[{period, dueDate, outstandingCentavos}]` (REQ-015), not a new `unpaidBills`. Same content, already written by 008, 012 and 014 |
| `oldestUnpaidDue` | `YYYY-MM-DD` or `null`. It is `openBills[0].dueDate`, kept beside the array only because Firestore can't filter on an array element. It is produced by the **same** `summariseOpenBills()` call in `shared/domain/ledger.js` that writes `openBills`, so the two can't disagree |
| Writers | Billing worker and `commitOpeningBalances` (REQ-008); `decidePayment` (REQ-012); `voidReceipt` (REQ-014); `adjustBill` (REQ-046, draft: its Data changes list only `billedCentavos` and `balanceCentavos` and must add `openBills` and `oldestUnpaidDue`). Each writer also applies `receivablesDelta` to `totals/receivables` in the same transaction. The nightly reconciliation (R-11) recomputes both and alerts on a difference |
| `totals/receivables` | **Built and sized here** (moved from the REQ-025 review so it is counted once). Fields `positiveBalanceCentavos`, `unpaidByDueDate` and `householdsByOldestDue`, as REQ-025 answer 1 defines them. Written only by `receivablesDelta(householdBefore, householdAfter)` in `aging.js`, applied by the writers above and by `setHouseholdActive` (REQ-003). `commitOpeningBalances` therefore fills it with the opening balances. No client writes. Read by treasurer, admin office and board: this summary line, REQ-025's tile and the board's figures (change 4a). A nightly check recounts it from all households (about 623 reads) and alerts on a difference. Like REQ-024's `reconcileTotals`, it does not fix anything itself |
| Aging helper | `shared/domain/aging.js`: `cutoff(todayManila, graceDays)`, `isDelinquent(hh, cutoff)`, `overdue(hh.openBills, cutoff)` → `{months, centavos, oldestPeriod}`, `receivablesDelta(before, after)`, and `receivablesSummary(doc, cutoff)` → `{households, overdueCentavos, positiveBalanceCentavos}`. Used by REQ-009, 015, 018, 020, 021, 034, 035 and 038 |
| Opening balance line | `bills/opening_{hh}` (REQ-008) has `dueDate` = the "as of" date and an optional `monthsOwed`. `overdue()` counts it as `monthsOwed` months (1 if blank), labelled "Balance before {first period}" |
| Grace period | `config/settings.graceDays`, an integer 0–60, default 0, written by the treasurer (rules: integer and range). A change is audited (`settings.changed`, old and new). It lives on REQ-007's settings page |
| Pending flag | Existing `households.pendingCentavos` (REQ-010/012). "Review payment" opens Approvals filtered to the household, because there may be more than one pending payment |
| Last notice | `households.lastNotice` `{type, date, deadline, noticeId}`, written only by REQ-020's `sendNotice` and `withdrawNotice` |
| "Today" | The list uses the device's Manila date, as REQ-015 change 4 accepted. It re-runs the query when the Manila date changes while open. Every decision (send, book, certificate) re-checks on the server |
| Rules | `households` read stays as REQ-003: members of that household, treasurer, admin office. Homeowners can't list other households, which the "refused" scenario needs. Board: see change 4 |

#### Required changes (BA to apply)

1. **Data changes:** replace the `unpaidBills` row with the approved `openBills` (`outstandingCentavos`). Keep `oldestUnpaidDue`, defined as "the first entry's due date, written with `openBills` by the same helper". **REQ-035** quotes `unpaidBills` twice (lines 196 and 258) and must follow.
2. **Data changes, Standing row:** delete "SA-001 §4.2's `standing` and `overdueCount`, if kept, are display hints only". Write instead: "not stored anywhere".
3. **Replace the summary-line paragraph** with answer 2: the summary line from `totals/receivables` through `aging.receivablesSummary`; rows and chip counts from one listener over the delinquent set, counted in the browser; 50 rows per page shown. Add `totals/receivables` to Data changes, with its writers. Drop the "Sol Arch to confirm an aggregation" line.
4. **Decision 3 (board) conflicts with approved REQ-003**, whose scenario "Only the office and the treasurer can change households" refuses the board the household list. Put two choices to the owner:
   - (a) **The board sees counts and amounts by age band, with no names** (on this page or the dashboard). Names reach the board case by case when the treasurer escalates a Final Demand. **This is my recommendation**, because it gives the board what it needs to decide and is the smaller privacy step (RA 10173 proportionality, DPO to confirm). Those figures come from `totals/receivables` (answer 2), which the board can read without any read rule on `households`.
   - (b) The board sees the full named list read-only. That needs a board read rule on `households` and a REQ-003 revision. The board would then also see `openBills` and `pendingCentavos` for every lot.
5. **Add scenario "Opening balances count as months owed":** "Given Blk 2 Lot 4's opening balance is ₱9,000.00 for 5 months owed, as of Jan 1, 2027, When the treasurer opens the list on Jan 2, Then it shows months overdue 5, overdue ₱9,000.00, oldest overdue 'Balance before January 2027'." Also add the case where "Months owed" is blank: it counts as 1 month.
6. **Add scenario "Changing the grace period takes effect at once":** the list changes with nothing else saved, and the activity log records the old and new values.
7. **Add scenario "The list moves at midnight while open":** the page is open at 11:59 PM on Nov 30, and at 12:00 AM Dec 1 the household appears without a reload.
8. **Scenario "Search by lot or name":** say that "blk 3" means block number 3 exactly. The search runs over the loaded list, with no extra query.
9. **Gap: notices to deactivated households.** REQ-003 r6 refuses deactivation while anyone is linked, so a deactivated household has nobody to email. Decide whether REQ-020's send button appears under the "Deactivated" filter. I recommend yes, with printed letters only.
10. **Mock-up label.** If the menu label changes from "Collections & Notices", QE's page object `tests/pages/admin/admin-portal.js` line 11 and `tests/specs/ui/navigation.spec.js` lines 38 and 42 change with it. Say so under UX notes so QE plans it.

#### Risks not covered

- **Every reader must use the helper.** Bookings (034), notices (020/021), certificates (038), reports (035) and the dashboards each decide "delinquent". One reader writing its own `dueDate < today` would disagree at the grace boundary. Mitigation: one exported function, and a unit-test table at 23:59 and 00:00 Manila, at grace 0 and grace 5 (R-15). Rule for code review: no `dueDate` comparison outside `aging.js`.
- **R1 data before R2 ships.** If R1 goes live writing `openBills` without `oldestUnpaidDue`, every R1 household needs a one-off back-fill before this page deploys. **Cheaper: add `oldestUnpaidDue` to the R1 writers now.** It is one more line in the same helper. See SA-001 follow-up 1. The same goes for `receivablesDelta`: if R1's writers don't apply it, `totals/receivables` needs a one-off fill by a recount script before this page deploys.
- **The kept document drifts or contends.** Every balance writer must call `receivablesDelta`, and the billing run writes the document once per household. The mitigations and the shard fallback are in the REQ-025 review's risks. They belong to this REQ, which builds the document.
- **Privacy.** The list never leaves staff screens: no print, no CSV here. NPC cases about posted delinquent lists are unverified (the BA's note). The DPO should advise before any general-assembly use. That is already an open question; it is the board's and DPO's decision.
- **The treasurer's own household.** A treasurer who is behind on dues can simply not send themselves a notice. The board's counts (change 4a) and the activity log are the only checks. Raise it with the board.
- **Observability.** The nightly reconciliation compares `oldestUnpaidDue` and `openBills` with a recount and alerts on a mismatch (ids only, CS-14).
- **SonarQube.** `aging.js` is pure and fully unit-testable, which helps coverage. Keep the chip and summary maths in it, not in the template (S3516).

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | Not applicable: the page only reads. Sending is REQ-020 |
| Stale reference | Live listener, and a re-query at the Manila date change. Decisions re-check on the server |
| Deletes | None. Households are deactivated, never deleted (REQ-003) |
| Field written and never read | `oldestUnpaidDue` is read by 018, 020, 034 and 035. `standing` and `overdueCount` are removed, so they can't be read wrong. The `totals/receivables` fields are read by this summary line, REQ-025's tile and the board's figures |
| Schema and rules as a pair | No new client writes except `graceDays` (treasurer, integer 0–60). The index deploys before the page. `totals/receivables` is function-written only; its read rule (treasurer, office, board) deploys before the helper |
| Shared helper | `ledger.js` (`summariseOpenBills`) and `aging.js` (including `receivablesDelta`) are shared by 008–015, 018–021, 034, 035, 038. Run every suite |
| Copy | "Delinquent" and "Overdue" follow the helper. "No bills are overdue yet" needs `config/billing.firstPeriod` (REQ-008) plus the grace period |
| Existing data | Back-fill `oldestUnpaidDue`, and fill `totals/receivables`, if R1 ships without them. Opening balances count `monthsOwed` |
| Identity | Household id. Lot order uses numeric block and lot, not the `lotKey` text |
| Roles | Treasurer and office by REQ-003 rules. Board per change 4. Homeowners and guards refused |
| Environments | `graceDays` is per project. Staging uses fake households |
| Secrets and PII | Names and debts on staff screens only. Logs carry ids only |
| Network | Error state with "Try again". The listener resumes |
| Scale and cost | Answer 2: about 4,500 reads a day now. Revisit at about 2,000 delinquent households |
| Dependencies | None new |
| Observability | Reconciliation alert |

#### SA-001 follow-ups (recommended; I have not edited SA-001)

1. §4.2 `HOUSEHOLDS`: remove `overdueCount` and `standing`. Add `openBills`, `oldestUnpaidDue`, `pendingCentavos` and `lastNotice`. Add `graceDays` to `config/settings`. Add the index `households (active, oldestUnpaidDue)`. Add `totals/receivables` (the REQ-025 review's follow-ups 1, 2 and 4).
2. §4.3 Flow 2, line 474: "read `households/{hh}.standing`" becomes "read `oldestUnpaidDue` and `config/settings.graceDays`, and apply `aging.isDelinquent` at the server's Manila date". In §3, "Delinquency check reads server-kept totals" becomes "…reads the server-kept oldest unpaid due date".
3. §7: record the delinquent list as a bounded, listener-based exception to "50 rows per page", with the revisit trigger at about 2,000 delinquent households.
4. §8.1 Board row: what the board reads of collections, per the owner's answer to change 4.
5. Learning recorded as **L-009** in `LEARNINGS.md`: "A fact that changes with the calendar is never stored as the answer. Store the dates, and decide on read with one shared helper." It applies to standing, invite expiry (REQ-004, already so), pass validity and notice deadlines.

#### Size with mock-up reuse

**2.5–3.25 person-days with Claude Code** (was 1.25–1.5 in REVIEW-sizing-reuse.md, the BA's reading; 1.75–2.25 in this review's first draft). The rise is in the back end: `oldestUnpaidDue` threaded through five writers, the board rule, the aging test table, and, from r2, the kept `totals/receivables` document (its helper in six writers, the read rule and the nightly check, 0.75–1 day). That document moved here from REQ-025 so it is counted once; REQ-025 lists it as reused at no cost.

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.25 · 0.25–0.5 · 0 · 1.5–2 · 0.5
- **Reuses:** Port: the "Delinquent accounts" table in `aColl()` at `index.html` 803–806 (columns, "None sent", row button), the Delinquent and Good standing pills in `aHo()` 761 and `hoDetail` 1384, and the chips, `.tbl` and `.empty` from the ui kit (REQ-002, no cost). Extend: phone cards, the three empty states, error, chips with counts, the Deactivated filter, the pending flag, board view, and the grace field on the settings page beside `aSet()` 865–871 (drawn in `req-018-027-mockup.html` 354–362). Back end: `summariseOpenBills` extended, `aging.js` (shared with REQ-015, counted once there; here only the cut-off and grace), five writers, rules and index, reconciliation check, and `totals/receivables` with `receivablesDelta`, `receivablesSummary`, its read rule and its nightly check. New: nothing. The mock-up's `ledger()` 414 and `isDelinquent` 425 aren't reused (L-002).

# REQ-025: Admin operations dashboard

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-007 Admin dashboard and reports](../epics/EPIC-007-admin-dashboard-and-reports.md) |
| Backlog story | [25 Admin operations dashboard](../backlog/BACKLOG.md#25-admin-operations-dashboard) |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 25A–25D of the R2 collect-and-account mockup. Repo copy: [req-018-027-mockup.html](../mockups/req-018-027-mockup.html). Not yet published as an artifact (main session to publish and put the link here) |
| Architecture | SA-001 §4.2 (`monthlyTotals`, household totals), §4.4 item 1 (dashboards read totals, not history), §7 (read-count tests; "biggest cost risk: a dashboard that reads history"), Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-018 (delinquent figures), REQ-023 (collections), REQ-024 (fund summary), REQ-012 (pending payments), REQ-006 (activity log), REQ-026/027 (open requests) |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft |

## Owner decisions

Not yet approved. The right-hand column is the BA's recommendation; the owner decides.

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (figures plus a "Needs attention" list, by role), B ("Needs attention" list only) or C (no dashboard; staff land on their main queue) | **A**, but small: four tiles, one chart, one list. Nothing on it that isn't a link to the page it summarises |
| 2 | What each role sees | **Treasurer:** all tiles. **Board:** money tiles and chart, read-only. **Admin office:** "Needs attention" for their own work (requests; bookings and vehicles from R3) and no money tiles (they don't see payments, REQ-002 decision 3) |
| 3 | "Receivables": every positive balance, or only the overdue part | **Show both on the tile:** "Receivables ₱X" with "₱Y overdue · n delinquent households". The mock-up shows only the total, which includes the month not yet due |
| 4 | Recent activity panel (from the activity log, REQ-006) | **Treasurer and board only**, the last 7 entries, each linking to its record |

## Problem

The treasurer opens four or five pages to answer "where do we stand this month?" ([Treasurer](../product/PERSONAS.md#treasurer)), and board papers are retyped into spreadsheets (EPIC-007). The mock-up's dashboard (`aDashOps()`, line 722) has the right tiles, but each is recomputed in the browser from every bill, payment and expense ever recorded (`ledger()` per household, `fundFor()` from the start of time). At 623+ households that is thousands of reads per page open, which SA-001 §7 calls the biggest cost risk.

**Is it worth building?** Yes, if it stays small. Its value is the "Needs attention" list (what is waiting for me) and figures that agree with the detailed pages. A dashboard with figures that don't match destroys trust in both (EPIC-007 risk).

## Options

### Option A: Four tiles, a chart and "Needs attention", by role (recommended)

- **How it works:** Dashboard is the first staff page after sign-in. Tiles: Collected this month (with % of billed), Receivables (with overdue and delinquent count), Expenses this month (with fund balance), Pending approvals. Below: collections vs expenses for the last 6 months, "Needs attention" (payments waiting, notices ready to send, requests with no reply for 2 working days, a month ready to close), and recent activity. Every figure links to its page.
- **Cost:** cheap (backlog S), as long as every figure is read from a kept total.
- **Honest downside:** another place figures must agree; each tile needs a test against its source page.

### Option B: "Needs attention" list only

- **How it works:** no figures; just the to-do list with counts and links.
- **Cost:** cheap.
- **Honest downside:** the board and treasurer still go to three pages for the month's figures.

### Option C: No dashboard

- **How it works:** the treasurer lands on Approvals, the office on Requests.
- **Cost:** none.
- **Honest downside:** nothing tells the treasurer a month is ready to close or notices are due.

### Recommendation

**Option A**, kept to what is listed here.

## Story

As a treasurer, I want one page with this month's collections, receivables, expenses and pending approvals, so that I can see where things stand without opening every page.

## Acceptance criteria (Option A)

```gherkin
Feature: Admin dashboard

  Scenario: Tiles match the pages they summarise
    Given the treasurer is signed in on Nov 28, 2026
    When they open the Dashboard
    Then "Collected · November 2026" equals the total in Accounting, Collections for November 2026
    And "Expenses · November 2026" equals the total in Accounting, Expenses for November 2026
    And "Fund balance" equals the closing figure in the November 2026 fund summary
    And "Receivables" equals the sum of every active household's positive balance
    And its overdue figure and delinquent count equal the Delinquent accounts summary line

  Scenario: Collection rate on the tile
    Given ₱56,070.00 was billed and ₱30,600.00 collected for November 2026
    Then the "Collected · November 2026" tile reads "₱30,600" with "55% of ₱56,070 billed"

  Scenario: Pending approvals in R2
    Given 3 payments are waiting for approval
    Then the "Pending approvals" tile reads 3 with "3 payments" and "Review"

  Scenario: Pending approvals once R3 ships
    Given 3 payments, 3 bookings and 2 vehicles are waiting
    Then the "Pending approvals" tile reads 8 with "3 payments · 3 bookings · 2 vehicles"

  Scenario: Needs attention
    Given 3 payments are waiting, 12 households are ready for their next notice, 2 requests have had no reply for 2 working days, and it is Dec 2, 2026 with November 2026 open
    Then "Needs attention" lists "3 payments to review", "12 households ready for their next notice", "2 requests with no reply for 2 working days" and "November 2026 is ready to close"
    And each item opens its page

  Scenario: Nothing needs attention
    Given nothing is waiting
    Then "Needs attention" reads "You're up to date."

  Scenario: Collections vs expenses chart
    Given monthly totals exist for June to November 2026
    Then the chart shows collections and expenses for each of those 6 months
    And each bar's value can be read as text, not only from its height

  Scenario: A new portal
    Given nothing has been collected yet
    Then the chart shows "No collections recorded yet" instead of empty bars
    And the money tiles read "₱0"

  Scenario: The page reads totals, not history
    Given 700 households and 12 months of bills, payments and expenses in the test data
    When the treasurer opens the Dashboard
    Then the page reads no more than 30 documents (checked by an automated read-count test)

  Scenario: The dashboard is current when opened
    When the treasurer approves a payment and returns to the Dashboard
    Then "Collected · November 2026" includes it
    And the page shows "As of 10:42 AM" with "Refresh"

  Scenario: Part of the page can't load
    Given the activity log can't be read because of a network error
    Then the tiles and chart still show
    And the activity panel reads "Couldn't load recent activity. Try again."

  Scenario: A board member's dashboard (decision 2)
    Given a board member is signed in
    When they open the Dashboard
    Then they see the money tiles, the chart and recent activity
    And they see no "Review" buttons and no "Needs attention" list

  Scenario: An admin office staff member's dashboard (decision 2)
    Given an admin office staff member is signed in
    When they open the Dashboard
    Then they see "Needs attention" with requests (and, from R3, bookings and vehicles)
    And they see no money tiles
    And their device's request for monthly totals is refused

  Scenario: Readable on a phone
    Given a screen 375 px wide
    Then the tiles stack in one column with "Needs attention" first for the treasurer
    And the page does not scroll sideways
```

## Data changes

None new, if REQ-018, REQ-023 and REQ-024 keep their totals. The page reads:

| Figure | From |
|---|---|
| Collected, billed, expenses, fund balance; chart | `monthlyTotals/{period}` for the current month and the 5 before it (6 reads) |
| Receivables, overdue, delinquent count | A kept total, e.g. `totals/receivables`: `balanceCentavos`, `overdueCentavos`, `delinquentCount` (Sol Arch: a kept document, or an aggregation query; overdue changes with the calendar, see REQ-018) |
| Pending approvals | Count queries on `payments` (status pending); from R3 `bookings` and `vehicles` |
| Notices ready | Count from REQ-018's query (next notice can be sent now) |
| Requests with no reply | Count query on `tickets` (`status == Open`, `lastStaffReplyAt == null`, `createdAt` older than 2 working days), REQ-027 |
| Recent activity | `auditLog`, newest 7 |

## UX/UI notes

- **Accessibility:** each tile is a heading, a value and a link with a full name ("Review 3 payments"), not only "Review". The chart has a table alternative ("Show as table") and bar values as text; colour is not the only way to tell collections from expenses (legend plus pattern or label).
- **Consistency:** reuses the mock-up's `.tiles`, hero tile, chart and `.news` activity list. Tile names use glossary terms: **Collections** ("Collected"), **Balance**, **Overdue**, **Fund balance**.
- **Mobile-first:** one column at 375 px. For the treasurer, "Needs attention" comes first on a phone (that's why they open it there).
- **States:** new portal (zeros and the chart's empty message); loading skeleton per tile; a failure in one panel doesn't blank the page; "As of {time}" with Refresh.
- **Safe actions:** none; read-only.
- **Stable layout:** tiles have fixed heights; the second line ("55% of … billed") reserves its space while loading.
- **Roles:** tiles are chosen by role, and rules refuse the data behind tiles a role shouldn't see (admin office can't read `monthlyTotals`).

## Copy of record

| Where | Text |
|---|---|
| Tiles | Collected · {Month YYYY} · {p}% of {billed} billed |
| | Receivables · {amount} overdue · {n} delinquent households · Collections |
| | Expenses · {Month YYYY} · Fund balance {amount} · Accounting |
| | Pending approvals · {a} payments · {b} bookings · {c} vehicles · Review |
| Chart | Collections vs expenses · Last 6 months · Show as table |
| Chart empty | No collections recorded yet |
| Needs attention | {n} payments to review · {n} households ready for their next notice · {n} requests with no reply for 2 working days · {Month YYYY} is ready to close |
| Nothing waiting | You're up to date. |
| Freshness | As of {time} · Refresh |
| Panel error | Couldn't load recent activity. Try again. |
| Activity heading | Recent activity |

## Out of scope

- Standard reports and CSV downloads (story 35, R3).
- Custom tiles, date ranges or a report builder (EPIC-007).
- Live-updating tiles (the page refreshes on open and on "Refresh").

## Open questions

| Question | Who decides |
|---|---|
| Owner decisions, rows 1–4 | Owner |
| Is "2 working days" right for a first reply? It is the EPIC-008 target. Which days are working days at the office? | Admin office |

## Sol Arch review

*Sol Arch, 2026-11-29. Status: **approved by the owner, 2026-11-29** ("Approve, fix 2 first"), r2 with the two fixes applied: one receivables design shared by REQ-018 and REQ-025, and REQ-025 brought in line with REQ-020's worked-out notice sequence.* Reviewed against SA-001 r6 (Final): §3, §4.2 (`households` totals, `monthlyTotals`), §4.4 item 1, §7 (read-count test, "biggest cost risk"), §8.1, R-11, R-13. Also ADR-001 to ADR-005, CODING-STANDARDS (CS) 1, 4, 8, 9, 10, 11, 12 and 14, LEARNINGS L-002, L-006 and L-007, the approved REQ-002, REQ-006, REQ-008, REQ-011, REQ-012 and REQ-015 with their reviews, and the drafts REQ-018, REQ-020, REQ-023, REQ-024 and REQ-046. Those drafts are being reviewed in parallel and are not settled input. Baseline: `main` at `280f017`, read in the worktree on branch `docs/sa-review-046-s4`. The app has no code yet (no `web/`, `functions/` or `shared/` folder). The only code read is the mock-up: `aDash()` `index.html` 963–967, `aDashOps()` 722–735, `chartSVG()` 713–721, `pendingCounts()` 441, `fundFor()` 433–439, `periods()` 428, the nav badges 562–563, and the BA's screens 25A–25D (`req-018-027-mockup.html` 433–439).

**Verdict: Supports Option A, with changes.** A dashboard that reads about 25 documents, whatever the number of households, is feasible, and the tiles can agree with their pages by construction if each tile calls the same shared function as its page. My changes:
- receivables, overdue and the delinquent count come from **one kept document of amounts by due date**, and "overdue" is worked out from it when read (C4). That document, `totals/receivables`, is built and sized in REQ-018
- the read budget is 30 billed reads **including the reads security rules make**, and the test proves the count does not grow with households
- "requests with no reply" needs a different field from `lastStaffReplyAt`, so reopened requests count again
- the admin office can still read the receivables figures, because REQ-018 decision 3 lets it see the delinquent list
- "Collected" must say whether amenity fees count from R3

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: tiles, chart, "Needs attention", by role | Yes | Cheap (S) | **Agree with A**, at about 1.25–1.5 days. The page is cheap. The receivables document it needs adds a small step to every function that changes a balance (REQ-008, 012, 014, 046, REQ-003's deactivate); it is built and sized in REQ-018, which reads it first. Size below. |
| B: "Needs attention" only | Yes | Cheap | Agree. It needs no kept total at all: every item is a count query. It is the fallback if the owner wants R2 smaller. |
| C: no dashboard | Yes | None | Agree it costs nothing, but the treasurer loses the only place that says a month is ready to close. |

#### Answers to the BA's points

1. **Receivables and the delinquent count: a kept document, holding amounts by due date, not answers.** Overdue is then worked out when the page is read, as C4 requires.

   | Approach | Reads per page open, 623 households | At 10× (6,230) | Can it give the overdue amount? | Build cost |
   |---|---|---|---|---|
   | **Kept document `totals/receivables` (recommended)** | 1 | 1 | **Yes**, from the amounts by due date | About 0.75–1 day: one pure helper called by every balance writer, plus the nightly check. Counted once, in REQ-018's size |
   | Aggregation queries: `sum(balanceCentavos)` where `active == true` and `balanceCentavos > 0`; `count()` where `active == true` and `oldestUnpaidDue < cutoff` | 2 (each matches under 1,000 index entries) | about 14 (7 each) | **No.** The overdue part of each balance depends on today's date and lives in the `openBills` list, which `sum()` can't add up. Getting it means reading every delinquent household: at the mock-up's 51% collection rate, a few hundred reads per page open | Almost none, if the owner drops the overdue amount from the tile and from REQ-018's summary line |
   | A midnight job that stores `standing` and `overdueCount` | 1 | 1 | Yes | Rejected under C4: stale for minutes each night, and wrong all day if the job fails |

   Pricing, from the Firestore pricing page ([firebase.google.com/docs/firestore/pricing](https://firebase.google.com/docs/firestore/pricing), fetched 2026-11-29): aggregation queries are "charged for index entries read", in batches of up to 1,000 entries per read, and "for aggregation queries that read 0 index entries, there is a minimum charge of one document read". The aggregation page ([firebase.google.com/docs/firestore/query-data/aggregation-queries](https://firebase.google.com/docs/firestore/query-data/aggregation-queries), fetched 2026-11-29) adds that aggregations can't use real-time listeners or run offline, and time out after 60 seconds. So aggregation is cheap at 623 households, and would be my choice **if** the overdue amount were not wanted. It is wanted twice: on this tile (decision 3) and on REQ-018's summary line.

   **How the kept document works:**
   - `totals/receivables` holds `positiveBalanceCentavos` (sum of active households' balances above zero, so credits don't reduce it), `unpaidByDueDate` (a map from due date to the amount still unpaid on bills with that due date) and `householdsByOldestDue` (a map from due date to the number of active households whose oldest unpaid bill has that due date). Entries at zero are removed. Monthly billing makes about 12 due dates a year, plus the opening-balance dates, so the document stays a few KB.
   - On read, with `cutoff` = today in Manila minus `graceDays` (REQ-018's rule in `shared/domain/aging.js`): overdue = the sum of `unpaidByDueDate` for dates before the cutoff, and delinquent households = the sum of `householdsByOldestDue` for dates before the cutoff. **Nothing stored says "overdue".** At midnight the answer changes because the cutoff moves, with no write.
   - The same document gives REQ-018's summary line through the same `aging.receivablesSummary(doc, cutoff)`, so the tile and the summary line agree by construction (REQ-018 review, answer 2). REQ-018's chip counts by months overdue come from its list, because months need each household's bills.
   - **Who writes it:** a pure helper, `receivablesDelta(householdBefore, householdAfter)`, in `shared/domain/aging.js`. It compares `openBills`, `balanceCentavos` and `active` before and after. Every function that already rewrites `households/{id}.openBills` inside its own transaction (REQ-015 review: the billing run, approvals and voids) applies the delta to `totals/receivables` in the same transaction. That list must also include `commitOpeningBalances` (REQ-008), the bill corrections (REQ-046) and `setHouseholdActive` (REQ-003), because deactivating a household that still owes removes it from receivables.
   - **Drift check:** a step in the nightly reconciliation job (SA-001 R-11; `reconcileTotals` in the REQ-024 review) recounts the document from all households (about 623 reads a night, about 1% of the free 50,000 a day) and alerts if it differs. Like the rest of that job, it does not fix anything itself. Sized with the document in REQ-018.

2. **Read budget: 30 is about right, if it counts billed reads and not documents shown.** Security rules that call `get()` are billed too ("You are charged for reads that are necessary to evaluate your Cloud Firestore Security Rules", same pricing page). Every staff request pays one for `staff/{uid}` (REQ-002 decision 1).

   | Panel (treasurer) | Documents | Rules reads | Billed |
   |---|---|---|---|
   | `monthlyTotals`, current month and 5 before (tiles, chart, fund balance, "ready to close") | 6 | 1 | 7 |
   | `totals/receivables` | 1 | 1 | 2 |
   | Pending payments, `count()` | 1 | 1 | 2 |
   | Households ready for their next notice, `count()` (**Uncertain**, answer 5) | 1–2 | 1–2 | 2–4 |
   | Requests with no reply, `count()` | 1 | 1 | 2 |
   | `auditLog`, newest 7 | 7 | 1 | 8 |
   | **R2 total** | | | **23–25** |
   | From R3: pending bookings and vehicles, two `count()` | 2 | 2 | +4, so 27–29 |

   `config/settings` and `config/features` are already read by the app shell, so they are not counted here. The board's page is about 17 and the admin office's about 4–8. **The test must seed 70 and 700 households and assert the same count for both.** A flat count is what proves the page reads totals, not history. For scale: the mock-up's way, at 623 households with 12 months of bills and payments, is roughly 15,000 reads per open (estimate). Ten opens a day would be three times the free daily allowance. The kept-total way is about 25.

   **The budget breaks if the fund balance has to walk back through many open months** (REQ-024 question 2). With the 6 documents above, the page can compute the balance only if the last closed month is inside the window. I recommend the REQ-024 review keeps `openingCentavos` on each month, so one month's document is enough.

3. **"Requests with no reply": a field is needed, but not `lastStaffReplyAt == null`.** Once a request has had one reply, `lastStaffReplyAt` is never null again, so a reopened request would never count. I recommend two fields, both written by the request functions (REQ-027 review):
   - `awaitingReplySince` (timestamp or null): set when the request is filed and when it is reopened; cleared by a staff reply the homeowner can see, and by withdraw or resolve.
   - `firstStaffReplyAt`: for the EPIC-008 target ("90% get a first reply within 2 working days") and the story 35 report.

   The count is `awaitingReplySince < cutoff`, where `cutoff` is 2 working days back, worked out on the device by the same Monday-to-Friday helper as REQ-012 (G-16, no holiday list in R2). One range field, one index, one read. For the treasurer, the query adds `category == 'Billing'` if REQ-026 decision 3 keeps the treasurer to Billing requests; without that filter, rules refuse the query.

4. **Size: not S, but no back end of its own.** It is about 1.25–1.5 days. The receivables document, its writers and its nightly check are built and sized once, in REQ-018. The rise over the old 0.5–0.75 is the new "Needs attention" panel and the read-count tests. See the Size section.

5. **Also checked, "households ready for their next notice":** this is REQ-020's next-step rule (delinquent, and either no notice yet counts towards the current sequence or the last notice's deadline has passed; REQ-020 review answer 3 works the sequence out from `lastNotice` and `oldestUnpaidDue`, with no stored start date). It needs a range on `oldestUnpaidDue` and a range on `lastNotice.deadline` together, and "counts towards the sequence" compares `lastNotice.date` with `oldestUnpaidDue + graceDays`, a comparison between two fields that a Firestore query can't make, so the fallback below is the likely answer. Firestore allows range filters on up to 10 fields in one query ([multiple-range-fields](https://firebase.google.com/docs/firestore/query-data/multiple-range-fields), fetched 2026-11-29). That page does not say whether this works for `count()`, or how a missing `lastNotice` is treated. **Uncertain.** If it can't be one or two count queries, the item reads "{n} delinquent households · Review notices" from the receivables document instead. The REQ-020 review decides.

#### What the page reads (for Dev)

| Tile or panel | Reads | Same function as its page |
|---|---|---|
| Collected, billed, rate | `monthlyTotals/{current}` `duesCentavos`, `billedCentavos` | REQ-023's month total |
| Expenses, fund balance | `monthlyTotals` `expensesCentavos`, `openingCentavos` / `closingCentavos` | REQ-024's `fundSummary()` in `shared/domain` |
| Receivables, overdue, delinquent count | `totals/receivables` | REQ-018's summary, through `aging.js` |
| Pending approvals | `count()` on `payments` where `status == 'pending'`; R3 adds `bookings`, `vehicles` | REQ-012 queue |
| Needs attention | the counts above, plus "month ready to close" from `monthlyTotals/{previous}.closed == false` after its last day | Each item links to its page |
| Chart | the same 6 `monthlyTotals` documents | `chartSVG()` drawing only |
| Recent activity | `auditLog` ordered by `at` desc, limit 7 | REQ-006 sentences |

Each panel loads on its own, with its own error state, using one-time reads (not listeners), so "As of {time}" and "Refresh" are honest. Rules: `monthlyTotals` stays treasurer and board only (REQ-008 G-16); `totals/receivables` is treasurer, board and admin office (REQ-018 decision 3); no client writes to either. Indexes: `payments` (`status`); `tickets` (`awaitingReplySince`) and (`category`, `awaitingReplySince`).

#### Required changes (BA to apply)

1. **Data changes, Receivables row:** replace "a kept document, or an aggregation query" with `totals/receivables` as in answer 1, name its writers, and say it is built in REQ-018.
2. **"The page reads totals, not history":** change to "reads no more than 30 billed reads, counting the reads that security rules make, and the same number with 70 and with 700 households".
3. **Requests with no reply:** replace `status == Open, lastStaffReplyAt == null, createdAt older than…` with `awaitingReplySince` older than 2 working days (answer 3). Add a scenario: a request resolved and then reopened, with no reply for 2 working days, is counted.
4. **Admin office scenario:** "their device's request for monthly totals is refused" is right. Add that the office **can** read the receivables figures through the Delinquent accounts page (REQ-018 decision 3), so the dashboard hides that tile by choice, not because the data is protected. If the owner wants the office kept out of the money figures entirely, REQ-018 decision 3 must change too.
5. **"Collected" from R3:** say whether the tile counts amenity fees. The mock-up's tile counts dues only (`duesIn()` 429), while its chart counts dues plus fees (`chartSVG()` 714). I recommend: the tile is dues only, so "% of billed" compares like with like, and the chart shows dues plus fees, as the legend already says. Then "equals the total in Accounting, Collections" must say "the dues total".
6. **Billed after corrections:** REQ-046 writes `monthlyTotals.adjustedCentavos`. Say whether "% of billed" uses billed minus corrections. I recommend yes, so a cancelled bill does not lower the rate.
7. **Rate rounding:** say "whole percent, rounded half up, and never 100% while anything is unpaid". Otherwise ₱56,000 of ₱56,070 shows "100%".
8. **Board scenario:** say whether the board sees the Pending approvals tile (without "Review"). SA-001 §8.1 lets the board read approvals.
9. **Treasurer's "no reply" count:** if REQ-026 decision 3 keeps the treasurer to Billing requests, the item reads "{n} billing requests with no reply…" for the treasurer.

#### Risks not covered

- **Drift between the kept document and the households** (R-11). Every new function that changes a balance must call the helper. Mitigation: one helper, a rules ban on client writes, and the nightly recompute with an alert. REQ-046's Dev table (line 350) did not list `openBills`. The REQ-046 review's cross-review note confirms the omission: `adjustBill` and the bulk correction rewrite `openBills` and `oldestUnpaidDue`, and apply `receivablesDelta`, in the same transaction.
- **Write contention during the billing run.** The worker runs one transaction per household (REQ-008 review), each now also writing `totals/receivables`. Sequential writes from one worker do not conflict with each other, but approvals during the run may wait and retry. Firestore publishes no per-document write rate ("depends highly on the workload", [best practices](https://firebase.google.com/docs/firestore/best-practices), fetched 2026-11-29). If staging shows contention, the fallback is 10 shard documents (10 reads instead of 1). Measure in staging, not the emulator.
- **REQ-018 and REQ-015 use different names for the same thing.** Approved REQ-015 has `openBills: [{period, dueDate, outstandingCentavos}]`. Draft REQ-018 adds `unpaidBills: [{period, dueDate, unpaidCentavos}]` and `oldestUnpaidDue`. Keep one list (`openBills`) and add only `oldestUnpaidDue` as a plain field, because a list field can't be range-queried. The REQ-018 review settles it this way (its required change 1).
- **Privacy.** The activity panel shows the lot for each entry (REQ-006 decision 4). Request status changes in the log would tell the board which lot filed a complaint. The REQ-027 review asks for request entries to carry the request number only, no lot.
- **Copy.** "You're up to date." is true only if every count loaded. If one count fails, show the failure, not "up to date".
- **Observability.** The nightly recompute's mismatch alert is how we would know a tile is wrong. Add it to the §8.3 alert list.
- **SonarQube.** One small function per panel (`loadCollected`, `loadReceivables`, …) in a lookup table, each ≤ 15 complexity. Don't port `periods()` 428: it calls `.sort()` with no comparator (S2871). Chart values go through `lit-html` bindings; the mock-up builds the SVG as a string for `innerHTML` (`render()` 975).

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | Not applicable: the page only reads. "Refresh" is disabled while loading |
| Stale reference | "As of {time}" says how old the figures are; no write depends on them |
| Deletes | None |
| Field written and never read | `awaitingReplySince` is read here and in REQ-027's list; `positiveBalanceCentavos` and both maps are read here and by REQ-018 |
| Schema and rules as a pair | `totals/receivables`: function-written, read rule for treasurer, board and admin office, deployed before the helper (both built in REQ-018) |
| Shared helper | `aging.js` (REQ-009, 015, 018, 034) and the balance writers (REQ-008, 012, 014, 046, 003). Run all their suites |
| Copy | "As of", not "live". "Up to date" only when every count loaded |
| Existing data | `commitOpeningBalances` fills `totals/receivables` through `receivablesDelta`, like every balance writer (REQ-018 review). The nightly check only alerts; it does not fill |
| Identity | Not applicable |
| Roles | Rules refuse `monthlyTotals` to the admin office and every staff-only query to homeowners and guards |
| Environments | One document per project; the seed data for the read-count test lives only in the emulator |
| Secrets and PII | The page shows totals and lots, no names. The activity panel follows REQ-006 decision 4 |
| Network | Each panel fails on its own (scenario "Part of the page can't load") |
| Scale and cost | About 25 reads per open at any number of households |
| Dependencies | None new. The chart is SVG drawn by our own code |
| Observability | Nightly check alert |

#### SA-001 follow-ups (recommended; SA-001 is not edited here)

1. **§4.2:** add `totals/receivables` (`positiveBalanceCentavos`, `unpaidByDueDate`, `householdsByOldestDue`) to the collection list. Mark `households.standing` and `overdueCount` as removed under C4, and add `openBills`, `oldestUnpaidDue`, `pendingCentavos`.
2. **§3, functions table:** "Balance writers apply `receivablesDelta` in the same transaction": the billing worker, `decidePayment`, `voidReceipt`, `commitOpeningBalances`, the bill-correction functions and `setHouseholdActive`.
3. **§7:** replace "count document reads per screen" with "count billed reads per screen, including rules reads, at 70 and 700 households; the count must be the same".
4. **§8.3:** add the receivables recompute mismatch to the alert list.
5. **§12:** S4's total moves by the size change below.

#### Size with mock-up reuse (2026-11-29)

**1.25–1.5 person-days with Claude Code** (was 0.5–0.75 in REVIEW-sizing-reuse.md; 2–2.5 in this review's first draft). The kept `totals/receivables` document, its helper in six writers and its nightly check (0.75–1 day) are now built and sized in REQ-018, and this page reuses them at no cost. Why it is still above the old size: "Needs attention" is not in `index.html`, so it is new UI, and the read-count test at two seed sizes, and one test per tile against its page, add to the tests.

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.25 · 0.25–0.5 · 0.25 · 0 · 0.5
- **Reuses:** Port: `aDash()` 963 (page heading and tabs), the four tiles and `.tiles` / hero tile in `aDashOps()` 722–731, the chart drawing in `chartSVG()` 713–721 (fed from `monthlyTotals`, not `duesIn()` / `expIn()`), the "Recent activity" `.news` list 734 (its sentences come from REQ-006). Extend: role variants (25A, 25C), the phone order (25B), loading, per-panel failure and new-portal states (25D), bar values as text and "Show as table", "As of" with Refresh. New: the "Needs attention" panel. Back end: nothing new beyond the count-query indexes, which ship with the tests. At no cost, from work counted elsewhere: `totals/receivables` with `receivablesDelta`, `receivablesSummary`, its read rule and nightly check (REQ-018), the app shell, tiles and ui kit (REQ-002), the activity log sentences (REQ-006), `fundSummary()` (REQ-024), the working-days helper (REQ-012).

**Could not verify:** whether `count()` works with range filters on two fields (answer 5), and the per-document write rate at which the billing run would cause contention. Neither number is published. The design gives a fallback for each.

# REQ-022: Record an expense

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-006 Accounting and fund](../epics/EPIC-006-accounting-and-fund.md) |
| Backlog story | [22 Record an expense](../backlog/BACKLOG.md#22-record-an-expense) |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 22A–22E of the R2 collect-and-account mockup. Repo copy: [req-018-027-mockup.html](../mockups/req-018-027-mockup.html). Not yet published as an artifact (main session to publish and put the link here) |
| Architecture | SA-001 §3 (expenses: admin-only client write plus a trigger for monthly totals), §4.2 (`monthlyTotals/{period}.expensesCentavos`, Storage `expenses/{expenseId}.jpg`), §4.4 item 12 (soft delete, closed months refuse edits), Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-002 (roles), REQ-006 (activity log). REQ-024 adds the closed-month rule |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft. r2, 2026-11-28: reconciled with SA-001 (conflict C5): callable-function saves kept as the BA recommendation; the divergence from SA-001 §3 (client write plus trigger) and the role divergence are recorded under Sol Arch review to confirm or reject |

## Owner decisions

Not yet approved. The right-hand column is the BA's recommendation; the owner decides.

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (expense form with receipt photo, void with reason), B (monthly expense totals by category only) or C (keep expenses in the HOA's spreadsheet; type the month's total into the fund summary) | **A** |
| 2 | **Receipt photo** required? | **Required, unless "No receipt" is ticked with a reason** (for example "Petty cash, no OR issued"). The mock-up makes it optional; the board and auditors will ask for it |
| 3 | **Correcting a saved expense** | **Edit is allowed while the month is open, and every change is in the activity log with before and after.** Void is for an expense that shouldn't exist at all. Void-and-re-enter for a vendor typo is clumsy |
| 4 | Who records expenses | **Treasurer only.** Board members can read expenses and receipts. Admin office can't see them |
| 5 | Warn about a likely duplicate (same amount, vendor and date) | **Yes, warn and allow "Save anyway".** The backlog's own void example is "Entered twice" |
| 6 | A second person approves expenses (EPIC-006 open question) | **Not in R2.** The activity log plus the board's monthly review covers it for now; a two-step approval is a separate story if the board asks |

## Problem

The fund balance is only as good as the expenses behind it. The mock-up's Accounting, Expenses tab (`aAcct()`, line 765) records date, category, vendor, description, amount and an optional receipt, but **Delete** removes the record for good (`delExpense`, line 1407) and the fund summary silently changes. Money records need a trail ([Board member](../product/PERSONAS.md#board-member): "figures that don't agree with each other").

Who has the problem: the [Treasurer](../product/PERSONAS.md#treasurer), several times a month, often from a phone with a paper receipt in hand.

## Options

### Option A: Expense form with a receipt photo; void with a reason (recommended)

- **How it works:** Accounting → Expenses → "Record an expense". Date, category, vendor, description, amount and a receipt photo taken with the phone camera. Saved expenses list by month with a total. A mistake is edited (open months) or voided with a reason; voided expenses stay visible, crossed out, and are left out of every total.
- **Cost:** moderate (backlog M). Form, upload, list, void, edit with audit, and the monthly total kept in step.
- **Excludes:** nothing by device; built for a phone.
- **Honest downside:** someone has to photograph every receipt.

### Option B: Monthly totals by category only

- **How it works:** at month end the treasurer types one figure per category.
- **Cost:** cheap.
- **Honest downside:** no vendor, no receipt, nothing the board can check; the expense side of the fund becomes a typed number.

### Option C: Keep expenses outside the portal

- **How it works:** the HOA keeps its expense spreadsheet; the portal's fund summary takes one typed monthly expense figure.
- **Cost:** cheap.
- **Honest downside:** two places for the books, and the fund summary (REQ-024) can't show where the money went.

### Recommendation

**Option A.** The receipt photo and the void trail are what make the fund summary believable to the board.

## Story

As a treasurer, I want to record each expense with its date, category, vendor, amount and a photo of the receipt, so that the fund balance shows what was actually spent.

## Acceptance criteria (Option A)

```gherkin
Feature: Expenses

  Background:
    Given the treasurer is signed in
    And the categories are Security, Utilities, Garbage collection, Landscaping, Repairs & maintenance, Admin & payroll, Events, Others

  Scenario: Record an expense
    Given September 2026 is open
    When the treasurer enters Sep 18, 2026, "Repairs & maintenance", vendor "AquaFix Pool Services", description "Pool pump repair", amount 7500, attaches a receipt photo
    Then the save button reads "Save ₱7,500.00 expense"
    When they press it
    Then the button reads "Saving…" and is disabled until the save finishes
    And they see "Expense saved."
    And it appears under Expenses for September 2026
    And the September 2026 expenses total goes up by ₱7,500.00
    And the activity log records who saved it and when

  Scenario: Take the receipt photo on a phone
    Given the treasurer is on a phone
    When they press "Add receipt photo"
    Then they can take a photo with the camera or choose one from the phone
    And a 9 MB photo is resized on the phone before upload and the expense is saved

  Scenario: No receipt (decision 2)
    When the treasurer ticks "No receipt" and enters "Petty cash, vendor issued no OR"
    Then the expense saves without a photo
    And the list shows "No receipt: Petty cash, vendor issued no OR"

  Scenario: A receipt is required unless "No receipt" is ticked
    When the treasurer saves without a photo and without ticking "No receipt"
    Then "Add a photo of the receipt, or tick No receipt and say why" shows under Receipt
    And the other fields keep what was typed

  Scenario: A required field is missing
    When the treasurer saves without a vendor
    Then "Enter who was paid" shows under Vendor
    And the other fields keep what was typed
    And nothing is saved

  Scenario: An amount that isn't valid
    When the treasurer enters 0, -50 or 12.345 as the amount and leaves the field
    Then "Enter an amount above ₱0.00, with up to 2 decimal places" shows under Amount

  Scenario: A date in the future
    When the treasurer enters a date after today
    Then "The date can't be after today" shows under Date

  Scenario: A likely duplicate (decision 5)
    Given an expense of ₱7,500.00 to "AquaFix Pool Services" dated Sep 18, 2026 exists
    When the treasurer saves another with the same amount, vendor and date
    Then they see "An expense of ₱7,500.00 to AquaFix Pool Services on Sep 18, 2026 is already recorded. Save this one too?"
    And nothing is saved until they press "Save anyway"

  Scenario: Pressing Save twice saves once
    When the treasurer presses "Save ₱7,500.00 expense" twice quickly
    Then exactly one expense is saved

  Scenario: Edit an expense in an open month (decision 3)
    Given the AquaFix expense was saved with the amount ₱7,500.00
    When the treasurer edits the amount to ₱7,050.00 and saves
    Then the list shows ₱7,050.00
    And the September 2026 expenses total goes down by ₱450.00
    And the activity log records "Amount ₱7,500.00 → ₱7,050.00", who changed it and when

  Scenario: Void instead of delete
    When the treasurer presses "Void" on the AquaFix expense, enters "Entered twice" and confirms
    Then it shows crossed out as "Void" with the reason "Entered twice"
    And it is left out of the September 2026 total and the fund summary
    And the activity log records who voided it

  Scenario: Voiding needs a reason
    When the treasurer confirms "Void" with no reason
    Then "Say why you're voiding this expense" shows under Reason
    And the expense is not voided

  Scenario: There is no delete
    Then no expense shows a "Delete" button
    And the treasurer's device's request to delete an expense is refused

  Scenario: A closed month can't be changed (with REQ-024)
    Given October 2026 is closed
    When the treasurer saves, edits or voids an expense dated in October 2026
    Then they see "October 2026 is closed. Date this in an open month, or reopen October first."
    And nothing is saved

  Scenario: Upload fails
    Given the network drops while the receipt is uploading
    Then the treasurer sees "The receipt didn't upload. Check your connection and try again."
    And the form keeps everything typed and the chosen photo
    And no expense is saved without its receipt

  Scenario: An empty month
    Given no expenses are recorded for December 2026
    Then the Expenses tab reads "No expenses recorded for December 2026."

  Scenario: Readable on a phone
    Given a screen 375 px wide
    Then each expense shows as a card with date, vendor, category and amount
    And the month total stays visible above the list
    And the page does not scroll sideways

  Scenario: A board member can read but not change
    Given a board member is signed in
    When they open Accounting, Expenses
    Then they see the expenses and can open the receipt photos
    And no "Record an expense", "Edit" or "Void" buttons are shown
    And their device's request to save an expense is refused

  Scenario: Admin office and homeowners can't see expenses (decision 4)
    Given an admin office staff member is signed in
    When they open the Accounting address directly
    Then they see "You don't have access to this page"
```

## Data changes

| Field | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Expense | `expenses/{id}`: `date` (`YYYY-MM-DD`), `period` (`YYYY-MM`), `category`, `vendor` (≤ 80), `description` (≤ 200), `amountCentavos` (> 0), `receiptPath` or `noReceiptReason`, `status` (`recorded` / `voided`), `voidReason`, `createdBy`, `createdAt`, `updatedAt`, `voidedBy`, `voidedAt` | Date not in the future; category from the fixed list; never deleted | Treasurer (see note) | Treasurer, board |
| Category list | settings `expenseCategories` or fixed in code (Sol Arch) | The eight above; renaming later must not change old expenses | Developer or treasurer | Form, fund summary |
| Monthly expense total | `monthlyTotals/{period}.expensesCentavos` (SA-001 §4.2) | Changes in the same transaction as the save, edit or void | Function or trigger | REQ-024, REQ-025 |
| Receipt photo | Storage `expenses/{expenseId}.jpg` | Image, resized on device to about 1000 px (as the mock-up's `readImage`), ≤ 5 MB | Treasurer, by Storage rules | Treasurer, board |
| Change record | `auditLog` | Every save, edit (with before and after of changed fields) and void; ids and amounts, no free text from the description | Function or trigger | Board, treasurer |

**BA note for Sol Arch (BA recommendation, diverges from SA-001).** SA-001 §3 makes expenses a client write with a trigger keeping totals. The BA recommends a callable function instead, for three reasons: the closed-month refusal (REQ-024) has to be checked in the same transaction as the total; a trigger updates the total after the save, so a month could be closed between the expense and its total; and the duplicate warning needs a query before saving. Sol Arch to confirm or reject (Sol Arch review, point 1); the criteria above hold either way.

Should PDF receipts (e-invoices) be accepted as well as photos? The BA thinks yes; Sol Arch to confirm the Storage rule.

## UX/UI notes

- **Accessibility:** every field has a visible label; errors are text under the field and announced; the amount field shows the peso sign outside the input, not as placeholder text. Void shows the word "Void", not only a strike-through.
- **Consistency:** reuses the mock-up's expense form, table and `.modal`; **Void** and **Expense** as in the glossary; the same void dialog shape as payment voids (REQ-014).
- **Mobile-first:** a single-column form at 375 px; amount uses the decimal keypad (`inputmode="decimal"`); the photo button opens the camera (`capture` hint) with a choose-file fallback; Save is at the bottom within thumb reach.
- **States:** empty month; loading skeleton; saving; saved toast "Expense saved."; upload failure keeps the form; closed month message.
- **Forms:** inline validation on blur; date defaults to today; category has no default (a wrong default is how "Others" fills up), so it must be chosen; the dialog does not close on a backdrop click.
- **Safe actions:** "Saving…" disables Save; the server refuses a repeat (Sol Arch to confirm the guard). Void is confirmed, needs a reason, and is recorded. No delete.
- **Stable layout:** the "No receipt" reason field reserves its space under the tick box.
- **Roles:** treasurer writes; board reads; admin office, guards and homeowners are refused by rules.

## Copy of record

| Where | Text |
|---|---|
| Tab and button | Expenses · Record an expense |
| Fields | Date · Category · Vendor · Description · Amount (₱) · Receipt · No receipt · Reason |
| Photo button | Add receipt photo · Change photo |
| Save button | Save {amount} expense (in flight: Saving…) |
| Saved | Expense saved. |
| Errors | Enter who was paid · Choose a category · Describe what was paid for · Enter an amount above ₱0.00, with up to 2 decimal places · The date can't be after today · Add a photo of the receipt, or tick No receipt and say why |
| Duplicate | An expense of {amount} to {vendor} on {date} is already recorded. Save this one too? · Save anyway · Cancel |
| Upload failed | The receipt didn't upload. Check your connection and try again. |
| No receipt in list | No receipt: {reason} |
| Void dialog | Void this expense? It stays on record, crossed out, and is left out of every total. · Reason · Void expense |
| Void, no reason | Say why you're voiding this expense |
| Void in list | Void · {reason} |
| Closed month | {Month YYYY} is closed. Date this in an open month, or reopen {Month} first. |
| Empty | No expenses recorded for {Month YYYY}. |
| Month total | Expenses · {Month YYYY} · {total} |

## Out of scope

- Second-person approval of expenses (decision 6).
- Budgets, payroll, tax and BIR filing, bank feeds (EPIC-006 out of scope).
- Recurring expenses (for example the monthly security agency bill).
- Editing the category list in the portal.

## Open questions

| Question | Who decides |
|---|---|
| Owner decisions, rows 1–6 | Owner |
| Are the eight categories right, and do they match the board report's lines (story 39)? | Treasurer |
| How long must receipt photos be kept? | Treasurer, with the DPO and the HOA's accountant |

## Sol Arch review

*Sol Arch, 2026-11-29. Status: **approved by the owner, 2026-11-29** ("Approve, fix 2 first"), r2 with the two fixes applied: one receivables design shared by REQ-018 and REQ-025, and REQ-025 brought in line with REQ-020's worked-out notice sequence.* Reviewed against SA-001 r6 (Final): §3, §4.2 (`monthlyTotals`, Storage `expenses/{expenseId}.jpg`), §4.4 items 1 and 12, §8.1, R-11. Also ADR-001 to ADR-005, CODING-STANDARDS (CS) 3, 4, 5, 8, 9, 12, 13, 14 and 15, LEARNINGS L-002, L-004 and L-006, the approved REQ-008, 010, 012, 013 and 014 with their reviews, and the drafts REQ-023, 024, 039 and 046. Baseline: `main` at `280f017`, read on branch `docs/sa-review-046-s4`. There is no app code yet. The only code read is the mock-up `index.html` (1,502 lines).

**Verdict: Supports Option A, with changes.** I confirm the BA's C5 recommendation: expenses are saved by server functions, not written by the browser with a trigger. My changes:
- an edit that moves an expense to another month checks and updates both months
- the amount is turned into centavos from the typed text, never through a decimal number
- the category is stored as a fixed key, so renaming a label never changes old expenses
- expenses dated before the fund's opening date are refused
- a new owner decision 7: what happens to a wrong expense found after its month is closed

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: form with receipt photo, void with a reason | Yes | Moderate (M) | **Agree.** A little above M once the month move, the duplicate check and the save-versus-close race are tested (Size below) |
| B: monthly totals by category only | Yes | Cheap | Agree it is cheap. Not recommended: REQ-024's "Where the money went" and REQ-039's category lines would rest on typed figures nobody can check |
| C: expenses kept outside the portal | Yes | Cheap | Agree. The fund summary would hold one typed figure, and closing a month would protect nothing on the expense side |

#### Answers to the BA's points

1. **Divergence from SA-001 (C5): confirmed. Expenses are saved through functions.** The BA's three reasons hold. Two more:
   - **A trigger runs after the save.** If the treasurer closes October in between, the trigger has two bad choices. It can change a closed month, or it can drop the total, and then the books drift (R-11). In a function, the save, the closed check and the total are one transaction.
   - **The lock is on the month's totals document.** Every save reads and writes `monthlyTotals/{period}`, and `closeMonth` (REQ-024) writes the same document. Firestore's server library locks the documents a transaction reads ("hold a pessimistic lock on the returned documents", [Node.js `Transaction`](https://docs.cloud.google.com/nodejs/docs/reference/firestore/latest/firestore/transaction), fetched 2026-11-29). So a save and a close on the same month can't both succeed on stale data. If the save commits first, the close counts it. If the close commits first, the save is refused.
   - **Rules get simpler.** No client writes at all to `expenses` or `monthlyTotals`. "Rules refuse a write into a closed month" becomes "rules refuse every client write". That is simpler and stronger, and the rules tests prove it.
   - **Roles: treasurer only, confirmed** (decision 4). SA-001 §3 says "admin-only" and its §4.2 Storage row says "admin, treasurer". Both are out of date: SA-001 §8.1 and REQ-002 (line 36: the admin office must not "record expenses") give this to the treasurer. See SA-001 follow-ups 1 and 4.
   - In the data table, "Function or trigger" becomes the function names everywhere. **No trigger ever writes `monthlyTotals`.**
2. **Double save: yes, the browser makes the document id, plus the in-flight flag** (CS-5). REQ-010 does the same for payments, and the id is needed before upload anyway, because the receipt's file path contains it.
   - `saveExpense` is create-only. If `expenses/{id}` already exists and the same person created it with the same amount and date, the function returns success and writes nothing. Otherwise it refuses.
   - A second phone makes its own id. What catches that is the **duplicate warning** (decision 5). Inside the transaction, the function queries that day's expenses (`date == D`, a handful of documents, no extra index) and compares amount and vendor (trimmed, lower case).
   - The warning is not a guarantee. Two devices pressing Save in the same second could both pass. That is acceptable for a warning; the board's monthly review is the backstop.
3. **PDF receipts: yes.**
   - **Storage rule** for `expenses/{expenseId}/{fileId}`: create only, no overwrite and no delete, by a treasurer; size under 5 MB; content type `image/jpeg` or `application/pdf`. Storage rules can check size and type and can read `staff/{uid}` with `firestore.get()`. They allow at most two Firestore reads per check, and those reads are billed as Firestore reads ([Storage rules conditions](https://firebase.google.com/docs/storage/security/rules-conditions), fetched 2026-11-29). Read access: treasurer and board only.
   - **Photos** are resized on the phone as the mock-up does (`readImage()`, line 411, ported with unit tests). **PDFs** upload unchanged.
   - **Before saving,** `saveExpense` checks that the file exists under this expense's id and has an allowed type. That stops an expense pointing at someone else's file.
   - **The path changes** from SA-001's `expenses/{expenseId}.jpg` to `expenses/{expenseId}/{fileId}.{jpg|pdf}`, so replacing a photo keeps the old file for the audit trail (SA-001 follow-up 4).
4. **Size: M is low. About 2.75–3.5 days** (Size below), up from 1.75–2.5 in the sizing review.

#### What the functions read and write (for Dev)

| Function | Reads (in the transaction) | Writes | Refuses |
|---|---|---|---|
| `saveExpense({expenseId, date, categoryKey, vendor, description, amountCentavos, receiptPath` or `noReceiptReason, confirmDuplicate})` | `staff/{uid}`, `expenses/{id}`, `monthlyTotals/{period}`, `config/fund` (opening date, REQ-024), that day's expenses (query) | `expenses/{id}` with `status: recorded`; `monthlyTotals/{period}`: `expensesCentavos` and `expensesByCategoryCentavos.{key}` up by the amount; `auditLog` | Caller isn't a treasurer (claim **and** `staff` document, L-004). Date after today, or before the fund's opening date (Asia/Manila). Amount isn't a positive whole number of centavos. Month closed. Likely duplicate without `confirmDuplicate`. File missing or of the wrong type |
| `updateExpense({expenseId, seenUpdatedAt, changes})` | As above, plus the old and the new month's `monthlyTotals` | The expense; **both** months' totals if the date moves to another month; `auditLog` | Changed since the screen loaded. Already voided. Old **or** new month closed |
| `voidExpense({expenseId, reason, seenUpdatedAt})` | The expense, `monthlyTotals/{period}` | `status: voided`, `voidReason`, `voidedBy`, `voidedByName`, `voidedAt`; totals down by the amount; `auditLog` | Reason shorter than 5 characters. Month closed (unless decision 7 (b)). A repeat by the same person returns success and writes nothing |

- **Money (CS-9).** `shared/domain/money.js` turns the typed text into centavos (`"7,050.00"` → `705000`) by splitting at the decimal point, never with `Math.round(Number(x) * 100)`. The server checks `Number.isSafeInteger` and `> 0`. The mock-up's `amount:+d.get('amount')` (line 1466) holds floating-point pesos and is not reused (L-002).
- **Category.** Stored as a key from a fixed list in `shared/domain/expenseCategories.js` (`security`, `utilities`, `garbage`, `landscaping`, `repairs`, `adminPayroll`, `events`, `others`), with the labels kept beside the keys in code. Renaming a label changes no saved expense, and REQ-039's report lines map from the same keys. A list in code, not in settings, fits "Editing the category list in the portal" being out of scope.
- **Totals by category** live on `monthlyTotals/{period}.expensesByCategoryCentavos`, updated in the same transaction. REQ-024's "Where the money went" and REQ-039's 12-month report then read totals, not every expense (SA-001 §4.4 item 1).
- **Index:** `expenses` (`period`, `date` desc) for the month list. Nothing else.
- **Activity log:** amounts, dates and category keys before and after. For vendor and description, only the word "changed", with no text (the data table's rule, CS-14).

#### Required changes (BA to apply)

1. **Data changes:** "Function or trigger" becomes `saveExpense` / `updateExpense` / `voidExpense` in every row. The expense row adds `categoryKey`, `updatedAt` and `voidedByName`. The category row says "fixed keys in code". Add `monthlyTotals/{period}.expensesByCategoryCentavos`.
2. **Add a scenario: an edit that moves an expense to another month.** "Given the AquaFix expense is dated Sep 30, 2026, When the treasurer changes the date to Oct 1, 2026, Then September's total goes down by ₱7,500.00 and October's goes up by ₱7,500.00." Plus: "refused if either month is closed".
3. **Add a scenario: an expense before the fund's start.** "Given the opening fund balance is as of Oct 1, 2026, When the treasurer enters Sep 28, 2026, Then 'Expenses before Oct 1, 2026 are part of the opening balance.' shows under Date." Without this, an old expense would change a month the opening balance already covers.
4. **Add a scenario: an edit overtaken on another device.** "Given the treasurer edited the AquaFix expense on her laptop, When she saves an edit from her phone, which still shows the old amount, Then she sees 'This expense changed since you opened it. Open it again to see the latest.' and nothing is saved."
5. **Add a scenario: the month closes while the form is open.** "Given the treasurer is entering an October expense, When another treasurer closes October before Save is pressed, Then the closed-month message shows and nothing is saved." This is the race the function design closes; QA tests it in the emulator.
6. **Add a scenario: a PDF receipt**, and the refusal copy "The receipt must be a photo or a PDF under 5 MB."
7. **New owner decision 7: a wrong expense found after its month is closed.** The drafts handle late corrections in two different ways. A receipt void (REQ-014) and a bill correction (REQ-046) land as a minus line in the current month. A wrong expense, though, needs its month reopened (REQ-024 decision 3), which reopens figures the board has already seen.
   - (a) Keep the draft: refuse, and reopen the month first.
   - (b) **Recommended:** voiding an expense from a closed month is allowed, and counts as a minus line in the month of the void (`voidPeriod`), exactly like a receipt void (C1). The closed month never changes. Editing a closed month's expense stays refused: void it and record it again. +0.25 day.

   Treasurer and the HOA's accountant to confirm, with the same accountant question as REQ-023.
8. **Copy check (CS-12):** "Expense saved." is true when the function returns, because the total is in the same transaction. Keep it. The upload-failure copy is also right: nothing is sent to the function until the file is stored.

#### Risks not covered

- **Leftover files.** A photo uploaded and then abandoned (the phone is closed before Save) stays in Storage with no expense. Extend REQ-010's orphan clean-up job to the `expenses/` path: delete files with no expense after 24 hours.
- **How long receipts are kept** is still open (treasurer, DPO, accountant). Receipts can show a private person's name (for example petty cash paid to a helper), so they are personal data. This maps to RA 10173's retention principle; requester to confirm.
- **One person, no second check** (decision 6). One treasurer records, edits and voids. The activity log and REQ-024's board view are the controls. The board should know that is the control; it is their call.
- **Totals drift (R-11).** The nightly job, which my REQ-024 review proposes REQ-024 owns, recounts `expensesCentavos` and the category totals from the expenses.
- **SonarQube.** Write `saveExpense` as small named steps (`assertTreasurer`, `parseInput`, `assertOpenPeriod`, `findDuplicate`, `applyTotals`), each at or under 15 cognitive complexity. The money parser and the category list are pure and count towards coverage.

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | In-flight flag, plus a browser-made id (create-only). Edits and voids use `seenUpdatedAt`. A repeat void by the same person returns success |
| Stale reference | `seenUpdatedAt`. The month's `closed` is read in the same transaction |
| Deletes | None. Rules refuse deletes on `expenses` and on the Storage files |
| Field written and never read | `expensesByCategoryCentavos` is read by REQ-024 and REQ-039. `noReceiptReason` is read by the list. `voidedByName` is read by the conflict copy |
| Schema and rules as a pair | No client writes to `expenses` or `monthlyTotals`. The Storage rule deploys with the functions, before the screen (CS-13) |
| Shared helper | `money.js` is shared by every money form (REQ-007, 010, 046). Run all their suites |
| Copy | "Expense saved." only after the function returns |
| Existing data | R1 has no expenses. Months before the fund's opening date refuse expenses (change 3) |
| Identity | Browser-made id. Vendor is free text, never a key |
| Roles | Treasurer writes. Board reads. Admin office, guards and homeowners are refused, in rules and in the functions |
| Environments | Separate projects (ADR-005). Test data uses invented vendors |
| Secrets and PII | Vendor and description never appear in logs or in activity-log text |
| Network | Upload first, then save. A lost reply is retried with the same id |
| Scale and cost | About 50 expenses a month. Trivial |
| Dependencies | None new |
| Observability | Function error-rate alert, and the reconciliation mismatch alert (REQ-024) |

#### SA-001 follow-ups (recommended; SA-001 not edited)

1. §3, row "Expenses, settings, amenity prices": expenses move to the functions `saveExpense`, `updateExpense` and `voidExpense`, treasurer only. Remove "A trigger keeps monthly totals", and add: no trigger writes `monthlyTotals`.
2. §4.2: add an `EXPENSES` entity with the fields above, and `expensesByCategoryCentavos` on `MONTHLY_TOTALS`.
3. §4.4 item 12: "Expense deletes adjust `monthlyTotals`" becomes "Expenses are never deleted; a void adjusts `monthlyTotals` in the same transaction".
4. §4.2 Storage: the path becomes `expenses/{expenseId}/{fileId}.{jpg|pdf}`, written by the treasurer, read by the treasurer and board. Remove admin from both columns.

#### Size with mock-up reuse (2026-11-29)

**2.75–3.5 person-days with Claude Code** (BA: 2–3; sizing review: 1.75–2.5). **+0.25 if decision 7 (b) is chosen.** The increase is all back end and tests: the month move, the duplicate query, the file check and the save-versus-close race.

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.25 · 0.5–0.75 · 0 · 1.25–1.5 · 0.75–1
- **Reuses:** Port: the Expenses tab in `aAcct()` at `index.html:765` (table 779, form 781–786), `EXP_CATS` 375, the receipt viewer in `proof` 1368, `readImage()` 411 (resize, ported with unit tests), the month picker `monthSelect()` 764 and the `acctM` handler 1478. Extend: void with a reason in place of `delExpense` 1407 (dialog shape from `confirmBox()` 989), no receipt, likely duplicate, edit, closed month, upload failure, PDF, and the BA's screens 22A–22E (`req-018-027-mockup.html` 404–413). Phone cards use the shared S1 pattern and are not counted again. Not reused: the `FORMS.expense` handler 1466 (floating-point amount, no checks; L-002). New UI: none. Back end: the three functions, the Storage rule, the category keys and the money parser.

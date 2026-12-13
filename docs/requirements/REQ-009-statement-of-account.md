# REQ-009: Statement of account

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-002 Billing and statement](../epics/EPIC-002-billing-and-statement.md) |
| Backlog story | [09 Statement of account](../backlog/BACKLOG.md#09-statement-of-account) |
| Status | **r7: Approved** by the owner, 2026-12-13 ("Approve all (Recommended)", answering "Approve the 14 R1 REQ revisions (REQ-002 to 016) as drafted with Sol Arch's changes?"): it carries decisions the owner already made (REQ-046 r2 and r3.1; R1-BLOCKED-CASES-PROPOSALS Q19 and Q20, accepted 2026-12-13). Sol Arch review: done 2026-12-13 ([R1-REQ-REVISIONS-SOL-ARCH-REVIEW](R1-REQ-REVISIONS-SOL-ARCH-REVIEW.md)): supports the `voidedCount` read and the staff note read (one `get` per correction line, staff only); no change needed. r6 and earlier: **Approved** by the owner, 2026-11-28 ("Approve all as shown"), with every recommendation accepted. Sol Arch reviewed: supports Option A with changes (applied in r3) |
| Mockup | Screens 9A–9D of the [REQ-005 to REQ-011 mockup](../mockups/req-005-011-mockup.html). Not yet published as an artifact: ready for the main session to publish. **r7:** the new states are already drawn in the same file's REQ-046 tab: [46C](../mockups/req-005-011-mockup.html#s46C) ("Corrected: …" line and "Cancelled"), [46A6](../mockups/req-005-011-mockup.html#s46A6) (admin office read-only with note line), [46D](../mockups/req-005-011-mockup.html#s46D) (own household). No new screen |
| Architecture | SA-001 §4.4 item 1 (oldest-bill-first allocation in `shared/domain/ledger.js`, totals kept by functions), §4.2 (`bills`, `payments`, `households` totals), R-11 (drift), R-16 (sale privacy); Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-008 (bills and opening balances). Payments appear once REQ-010 and REQ-012 ship. Corrections appear once REQ-046 ships |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft · r2, 2026-11-28: Sol Arch review recorded · r3, 2026-11-28: Sol Arch's changes applied (all bills plus one stored paid total, no per-bill paid amounts; ledger rules for dues-only payments, adjustments, opening credit and Manila overdue; midnight scenario; mismatch report carries both figures; embedded ₱ font, lazy PDF; "Made before you joined" rows; live balance) · r4, 2026-11-28: owner approval recorded; recommendations accepted · **r5, 2026-11-28: answers TC-09 gaps G-1 to G-16** (see [r5 gap answers](#r5-gap-answers-tc-09)) and the S3 BA's requests (void note only once a lot has a void; "Rejected: / Void: {reason}" rows): reason on the payment summary, "before you joined" exception for one's own payments, payments list paging and empty copy, page refreshes on any totals change and at midnight, singular and earlier-balance summary, credit wording kept, one line per correction, dues-only list, date paid on rows, opening line counted as a line, PDF without payments, treasurer's correction control, staff see full details, routes. Pre-join data in the SDK sent to the owner as REQ-010 decision 7. New scenarios tagged `@r5-new` · r6, 2026-11-28: gap table notes REQ-010 decision 7 approved (DPO to confirm) · 2026-11-28: size re-done with mock-up reuse (REVIEW-sizing-reuse.md, owner approved) · **r7, 2026-12-13 (draft): R1-BLOCKED-CASES-PROPOSALS Q5, Q19, Q20 and the REQ-046 r3.1 follow-up.** "Cancelled" for any bill whose due is ₱0.00, paid or not, with paid money shown as credit (REQ-046 decision 8, NG-4); "{status} · {amount} left" on a corrected period; staff-only "Note: {note} · {name}" line under each correction (decision 4); the treasurer's own household shows the refusal copy, not the correction dialog (decision 6); the receipts note reads `households.voidedCount` (Q19); the midnight timer also moves "As of" (Q20). New scenarios tagged `@r7-new`, changed ones `@r7-changed`. Owner decisions 6 to 10 added. Sol Arch review 2026-12-13 applied (no must-fix; nit: cost note on the PDF correction-lines question) |

## Owner decisions

Approved by the owner on 2026-11-28 ("Approve all as shown"): every recommendation in the right-hand column is accepted. Decision 2 keeps overpayments as credit (answers SA-001 Q12); decision 5 follows REQ-010 decision 3, approved as option (b). Questions for the treasurer under Open questions stay open.

| # | Decision | Approved |
|---|---|---|
| 1 | Option A (cards on phone, table on desktop, PDF made in the browser), B (same screen, PDF made on the server and stored) or C (screen only, no PDF in R1) | **A** |
| 2 | SA-001 Q12: a payment larger than what is billed. Keep the extra as credit, or refuse it | **Keep it as credit**, applied to the next bills automatically (as the mock-up does) |
| 3 | How many periods the statement shows | **The last 12, with "Show earlier periods"**. The balance always covers everything |
| 4 | **D2**: penalties and interest on the statement | **None in R1** (see REQ-008 decision 6) |
| 5 | What a new owner sees after a sale | **Decided with REQ-010 decision 3** (REQ-004 decision 5): option (b). Bills and balance stay with the lot; payments from before the viewer joined show date, amount and status only, labelled "Made before you joined" |

**Added in r7 (draft).** These rows carry decisions the owner has already made elsewhere. r7 only writes them into this REQ.

| # | Decision | Approved |
|---|---|---|
| 6 | Status of a bill whose due is ₱0.00 after a correction | **"Cancelled", paid or not.** Any money paid against it shows as credit in the summary. From REQ-046 decision 8 (owner, 2026-12-07) and NG-4 (REQ-046 r3, owner, 2026-12-13). Never "Paid" |
| 7 | Who sees corrections, and the note, on statements | **Homeowners:** each correction line with its reason, never the note. **Treasurer and admin office:** the line and, under it, the staff-only note line. **Board:** not on statements (REQ-046 decision 4 (a), owner, 2026-12-07) |
| 8 | The treasurer's own household | **The treasurer can't correct it.** On that household's statement, the correction controls show the refusal copy instead of the dialog (REQ-046 decision 6, owner, 2026-12-07) |
| 9 | How the statement knows a lot has a void (R1-BLOCKED Q19) | **`households/{id}.voidedCount`**, kept by `voidReceipt` (REQ-014). The receipts note shows when it is above 0. Accepted by the owner, 2026-12-13 ("Accept all (Recommended)") |
| 10 | Does "As of" move at midnight on an open statement? (R1-BLOCKED Q20) | **Yes.** The same midnight timer that recomputes statuses moves "As of". Accepted by the owner, 2026-12-13 |
| 11 | Does the statement PDF show correction lines? (TC-09 NG-2) | **Yes.** Each corrected period shows "Corrected: {signed amount} ({reason})" under it, as on the screen. **Never the staff note**, whoever downloads the PDF. The lines come from the same ledger data as the screen. Approved by the owner, 2026-12-13 ("Yes, show them (Recommended)", answering "REQ-009: should the statement PDF show correction lines (never the staff note)?") |

## Problem

A homeowner wants to know what they owe and since when, without calling the office. The treasurer and office want to answer "what does Blk 4 Lot 12 owe?" from the same page the homeowner sees. The mock-up's statement is a wide table that scrolls sideways on a phone (backlog review finding 2), and its balance is recomputed in the browser from every bill and payment (SA-001 §4.4 item 1).

Who has the problem: every [Homeowner](../product/PERSONAS.md#homeowner), mostly on a phone, once or twice a month; the [Treasurer](../product/PERSONAS.md#treasurer) and [Admin office staff](../product/PERSONAS.md#admin-office-staff) answering balance enquiries.

**Success (EPIC-002):** balance enquiries to the office down by half within 3 months. The baseline is still to be measured before launch.

## Options

### Option A: Balance first, periods as cards on phones and a table on desktop, PDF made in the browser (recommended)

- **How it works:** Dues & Payments opens with a summary ("Balance ₱5,400.00 · 2 periods overdue"), then the periods, newest first: on a phone each period is a card (period, due date, billed, paid, status); from 760 px wide it is a table. A payment awaiting approval shows as a note, not in the balance. "Download PDF" builds the statement in the browser from the same data.
- **Where it lives:** the homeowner's Dues & Payments page; for staff, "Statement" on a household in the directory.
- **Cost:** moderate: the ledger rule is shared and tested; the PDF uses a bundled library.
- **Honest downside:** the PDF is a printout of the screen, not an official document; it carries "This statement is not an official receipt."

### Option B: Same screen, PDF made on the server and stored

- **Cost:** moderate to high: a function, a stored file per request, and a way to show "preparing".
- **Benefit:** the same file can be emailed in R2 (story 19).
- **Honest downside:** a wait for every download, and stored copies of personal financial data to retain and delete.

### Option C: Screen only, no PDF in R1

- **Cost:** cheapest. **Honest downside:** homeowners who need a statement for a bank, a sale or a dispute must ask the office, which is the enquiry we're trying to remove.

### Recommendation

**Option A.** The screen and PDF come from one ledger module, so they can't disagree. If emailed statements in R2 need a server copy, the same layout can move to a function then.

## Story

As a homeowner, I want to see each period billed, what I paid, and my balance, on my phone, so that I know exactly what I owe and since when.

## How the statement is worked out

- **Payments apply to the oldest unpaid bill first**, including the opening balance line (REQ-008), across all approved payments for the lot. The ledger needs only the lot's bills in date order and **one stored number, the total of approved dues payments** (`households.paidCentavos`); each bill's paid amount is a running sum worked out in `ledger.js`.
- **Only dues payments count** (`kind == dues`). Amenity fees (REQ-031) never reduce dues.
- **A bill's due amount is `amount + adjusted`**: the original amount plus any correction lines (REQ-046). The original amount is never changed.
- **Credit before the portal** (`openingCredit`, REQ-008) joins the payment pool, like an approved payment.
- **Status of each period:** **Paid** (fully covered) · **Partly paid** (some paid, not yet due) · **Unpaid** (nothing paid, not yet due) · **Overdue** (not fully paid after its due date, glossary). "Overdue" starts the day after the due date, Asia/Manila time, and is worked out when the statement is read, never stored (RELEASE-PLAN conflict C4). An overdue period that is partly paid reads "Overdue · ₱600.00 left".
- **r7: Cancelled.** A bill whose due amount (`amount + adjusted`) is ₱0.00 reads **"Cancelled"**, whether or not anything was paid against it (decision 6). The ledger stores no per-bill payments, so it can't tell; any money paid shows as credit in the summary. Cancelled comes before every other status in the rule.
- **r7: a corrected period with something still due** reads "{status} · {amount} left", for example "Unpaid · ₱1,600.00 left" (decision 7, REQ-046 copy).
- **Balance** = everything billed (with corrections) − approved dues payments − credit before the portal. Below zero it reads "₱1,200.00 credit" (decision 2).
- **Pending, rejected and void payments** never change the balance. Pending ones show as "₱3,600.00 awaiting approval".
- The rule lives in one shared module used by the screen, the PDF and the functions that keep the household's totals. The screen's balance must equal the household's stored balance; if they ever differ, the screen shows the stored one and the mismatch is reported (SA-001 R-11).
- **The balance stays live:** the page listens to the household's totals only, so an approval made while the page is open updates the summary without a reload.

## Acceptance criteria (Option A)

```gherkin
Feature: Statement of account

  Background:
    Given today is Dec 5, 2026 in Manila

  Scenario: Payments apply to the oldest period first
    Given Roberto's lot, Blk 3 Lot 9, was billed ₱1,800.00 for each period from June to November 2026
    And ₱5,400.00 of his payments are approved
    When he opens Dues & Payments
    Then June, July and August 2026 read "Paid"
    And September, October and November 2026 read "Overdue"
    And the summary reads "Balance ₱5,400.00 · 3 periods overdue"

  Scenario: A partly paid period
    Given Blk 3 Lot 9 was billed ₱1,800.00 for December 2026, due Dec 31, 2026
    And approved payments cover everything before December and ₱1,200.00 of December
    Then December 2026 reads "Partly paid" with "₱600.00 left"

  Scenario: A payment waiting for approval does not lower the balance
    Given Grace's lot has a balance of ₱3,600.00
    And she has ₱3,600.00 awaiting approval
    Then the balance still reads ₱3,600.00
    And the statement shows "₱3,600.00 awaiting approval. Your balance updates once the treasurer has checked it."

  Scenario: Rejected and void payments are not counted
    Given a ₱1,800.00 payment for the lot was rejected and another was voided
    Then neither changes the balance
    And both appear under Payments with their status

  Scenario: Paying more than is billed leaves credit (decision 2)
    Given Blk 6 Lot 4 was billed ₱1,800.00 in total and ₱3,000.00 is approved
    Then the summary reads "₱1,200.00 credit"
    And when January 2027 is billed at ₱1,800.00, January reads "Partly paid" with "₱600.00 left"

  Scenario: The opening balance is the first line
    Given Blk 3 Lot 9 has an opening balance of ₱9,000.00 and periods from December 2026
    Then the oldest line reads "Balance before December 2026 · ₱9,000.00 · Overdue"
    And payments pay it off before December 2026

  Scenario: A period becomes overdue at midnight, Manila time
    Given December 2026 is due Dec 31, 2026 and unpaid
    When the homeowner opens the statement at 11:59 PM on Dec 31, 2026, Manila time
    Then December 2026 reads "Unpaid"
    When they open it at 12:00 AM on Jan 1, 2027, Manila time
    Then December 2026 reads "Overdue"

  @r7-changed
  Scenario: A corrected bill shows its correction
    Given Blk 5 Lot 1 was billed ₱1,800.00 for December 2026, due Dec 31, 2026, and nothing was paid against it
    And the treasurer corrected it by −₱200.00 with reason "Wrong rate" (REQ-046)
    Then December 2026 shows billed ₱1,800.00 and "Corrected: −₱200.00 (Wrong rate)"
    And December 2026 reads "Unpaid · ₱1,600.00 left"
    And the balance counts ₱1,600.00 for December 2026

  Scenario: An amenity fee does not pay dues
    Given Blk 3 Lot 9 owes ₱1,800.00 for November 2026
    And an amenity booking fee of ₱500.00 from the lot is approved
    Then November 2026 still reads "Overdue" with ₱1,800.00 left

  Scenario: Credit from before the portal pays the first bills
    Given Blk 6 Lot 4 had credit of ₱1,200.00 before December 2026
    When December 2026 is billed at ₱1,800.00
    Then the oldest line reads "Credit before December 2026 · ₱1,200.00"
    And December 2026 reads "Partly paid" with "₱600.00 left"

  Scenario: A new owner sees earlier payments without their details
    Given Ana Reyes linked to Blk 2 Lot 7 on Jan 10, 2027
    And a ₱1,800.00 payment for the lot was approved on Dec 3, 2026
    When Ana opens Dues & Payments
    Then that payment shows "Dec 3, 2026 · ₱1,800.00 · Approved · Made before you joined"
    And no reference number, screenshot or payer name is shown for it

  Scenario: The balance updates while the page is open
    Given Grace has Dues & Payments open with ₱3,600.00 awaiting approval
    When the treasurer approves it
    Then her summary changes to "Balance ₱0.00 · Nothing overdue" without a reload

  Scenario: Nothing billed yet
    Given no period has been billed for Blk 8 Lot 2
    When a linked homeowner opens Dues & Payments
    Then the statement reads "No bills yet. Your first statement appears when the HOA bills the next period."
    And the balance reads "₱0.00"

  Scenario: Readable on a phone
    Given a screen 375 px wide
    Then each period shows as a card with period, due date, billed, paid and status
    And the page does not scroll sideways
    And the summary with the balance is the first thing on the page

  Scenario: Older periods load on request
    Given Blk 3 Lot 9 has 20 periods billed
    Then the 12 newest show
    And "Show earlier periods (8)" shows the rest below without moving what is on screen
    And the balance covers all 20 periods either way

  Scenario: Download the statement
    When the homeowner presses "Download PDF"
    Then a PDF named "Statement-Blk-3-Lot-9-2026-12-05.pdf" downloads
    And it lists every period, with the same amounts, statuses and balance as the screen
    And it shows "As of Dec 5, 2026" and "This statement is not an official receipt."
    And amounts print as "₱1,800.00", not "1,800.00" or a box in place of "₱"
    And it shows no email, mobile number or reference numbers

  Scenario: The PDF can't be made
    Given the PDF fails to build on the phone
    Then the homeowner sees "We couldn't make the PDF. Try again, or take a screenshot of this page."
    And the statement on screen is unchanged

  @r7-changed
  Scenario: Staff open a household's statement
    Given Paolo Aquino holds the admin office role
    When he opens Blk 3 Lot 9 in the directory and presses "Statement"
    Then he sees the same statement the homeowner sees, headed "Blk 3 Lot 9"
    And he sees "Only the treasurer can correct bills." and no way to change a bill or payment
    But a treasurer opening the same statement sees "Correct this bill" on each period, and still no way to change a payment (r5, G-13)

  @r5-changed
  Scenario: A homeowner cannot see another lot's statement
    Given Maria Santos is linked only to Blk 1 Lot 3
    When she opens the staff statement route for Blk 3 Lot 9 ("#/homeowners/{household id}/statement")
    Then she sees "You don't have access to this page"
    And Firestore refuses her read of Blk 3 Lot 9's bills and payments

  Scenario: The statement fails to load
    Given the statement cannot be loaded
    Then the homeowner sees "We couldn't load your statement. Check your connection and try again." with "Try again"
    And no balance is shown rather than a wrong one

  Scenario: The stored balance and the worked-out balance disagree
    Given the household's stored balance is ₱5,400.00 and the periods add up to ₱3,600.00
    Then the summary shows ₱5,400.00
    And the mismatch is reported to the developer's error monitoring with the household id and both figures as numbers, and nothing else
```

### New in r5: answers to TC-09 gaps

```gherkin
Feature: Statement of account (r5 answers to TC-09 gaps)

  Background:
    Given today is Dec 5, 2026 in Manila

  @r5-new
  Scenario: Every member sees a rejection's reason (G-1)
    Given Carlo submitted a payment for Blk 5 Lot 1 that the treasurer rejected with "Amount does not match the screenshot"
    When his spouse, also linked since before the payment, opens Dues & Payments
    Then the payment row reads "Dec 3, 2026 · ₱1,800.00 · ref …9554 · Rejected: Amount does not match the screenshot"

  @r5-new
  Scenario: One's own payments are never "before you joined" (G-2)
    Given Ana submitted a payment for Blk 2 Lot 7 on Dec 3, 2026 and was later removed and linked again on Jan 10, 2027
    When Ana opens Dues & Payments
    Then her Dec 3 payment shows its reference ending and status in full, not "Made before you joined"

  @r5-new
  Scenario: The payments list in pages, and empty (G-3)
    Given Blk 3 Lot 9 has 14 dues payments
    Then the 10 newest show under "Payments" with "Show older payments" below
    When the homeowner presses it
    Then the other 4 show below and the button goes away
    Given a lot with no payments
    Then "Payments" reads "No payments yet. Payments you submit appear here."

  @r5-new
  Scenario: The page catches up when the household's totals change (G-4, G-5)
    Given Grace has Dues & Payments open with a payment "Pending approval"
    When the treasurer approves it, or a period is billed, a payment is voided or a bill is corrected
    Then the summary, the period cards and the first page of payments all update without a reload
    And the row reads "Approved · OR-00093" at the same time the summary changes
    And no mismatch is reported while the page is catching up

  @r5-new @r7-changed
  Scenario: A page left open across midnight (G-5, Q20)
    Given the homeowner opened the statement at 11:58 PM on Dec 31, 2026 with December 2026 "Unpaid" and "As of Dec 31, 2026"
    When it passes 12:00 AM on Jan 1, 2027, Manila time, without a reload
    Then December 2026 reads "Overdue" and the summary count goes up by 1
    And the page reads "As of Jan 1, 2027"
    And a PDF downloaded after midnight shows "As of Jan 1, 2027"

  @r5-new
  Scenario Outline: The summary's overdue wording (G-6)
    Given <state>
    Then the summary reads "<summary>"

    Examples:
      | state                                                       | summary                                                       |
      | one period overdue                                          | Balance ₱1,800.00 · 1 period overdue                          |
      | two periods and the opening balance overdue                 | Balance ₱12,600.00 · 2 periods overdue and an earlier balance |
      | only the opening balance overdue                            | Balance ₱9,000.00 · Earlier balance overdue                   |
      | nothing overdue                                             | Balance ₱1,800.00 · Nothing overdue                           |

  @r5-new
  Scenario: Credit reads the same as before (G-7)
    Given Blk 6 Lot 4 has ₱1,200.00 credit
    Then the statement summary reads "₱1,200.00 credit"
    And the dashboard tile (REQ-015) and receipt (REQ-013) use their own approved wording

  @r5-new
  Scenario: Two corrections on one bill are both listed (G-8)
    Given December 2026 was corrected by −₱200.00 ("Wrong rate") and then by +₱200.00 ("Other")
    Then the December 2026 card lists "Corrected: −₱200.00 (Wrong rate)" and then "Corrected: +₱200.00 (Other)"
    And its due amount is ₱1,800.00
    And neither line shows the treasurer's note

  @r5-new
  Scenario: Only dues payments are listed (G-9)
    Given an amenity fee payment exists for the lot (R3)
    Then the dues Payments list does not show it

  @r5-new
  Scenario: A payment row shows the date paid (G-10)
    Given Carlo paid on Nov 30, 2026 and submitted on Dec 3, 2026
    Then his row reads "Nov 30, 2026 · ₱1,800.00 · ref …9554 · Pending approval"

  @r5-new
  Scenario: The opening line counts as one line (G-11)
    Given Blk 3 Lot 9 has an opening balance and 20 billed periods
    Then the 12 newest periods show
    And "Show earlier periods (9)" reveals the other 8 periods and the opening line

  @r5-new
  Scenario: The PDF lists periods, not payments (G-12)
    When the homeowner downloads the PDF
    Then it lists every period with billed, paid, status and the balance
    And it lists no payments, no reference numbers and no person's name, only the lot and the HOA name

  @r7-new
  Scenario: The PDF shows correction lines, never the note (decision 11)
    Given the December 2026 bill of Blk 3 Lot 9 was corrected by -₱200.00 with reason "Rate entered wrong" and a staff note
    When the homeowner downloads the PDF
    Then the December 2026 period shows "Corrected: -₱200.00 (Rate entered wrong)" under it
    And the PDF never shows the staff note, whoever downloads it

  @r5-new
  Scenario: Staff see a sold lot's earlier payments in full (G-14)
    Given Blk 2 Lot 7 was sold and Ana's payments were made before Ben joined
    When the treasurer opens Blk 2 Lot 7's statement
    Then Ana's payments show their reference ending, status and reason, with no "Made before you joined" label

  @r5-new @r7-changed
  Scenario: The receipts note appears only once a lot has a void (S3 BA, TC-14 G-5, Q19)
    Given Blk 2 Lot 7 has never had a voided payment, so its void count is 0
    Then the statement does not show "Receipts show how a payment was applied on the day it was issued."
    When a payment of Blk 2 Lot 7 is voided
    Then the note shows above the Payments list, and a row reads "{date} · ₱1,800.00 · Void: Duplicate of OR-00090"
    And a "Made before you joined" row reads "Void · Made before you joined", with no reason or receipt number
```

### New in r7: REQ-046 decisions and R1-BLOCKED Q5, Q19, Q20

```gherkin
Feature: Statement of account (r7, REQ-046 decisions and R1 blocked cases)

  Background:
    Given today is Dec 5, 2026 in Manila
    And Carmela Cruz holds the treasurer role and is linked to Blk 2 Lot 7

  @r7-new
  Scenario: A cancelled bill reads "Cancelled", never "Paid" (decision 6)
    Given Blk 5 Lot 1's December 2026 bill of ₱1,800.00 was cancelled with reason "Billed in error" and nothing was paid against it
    When a member of Blk 5 Lot 1 opens Dues & Payments
    Then December 2026 shows "Corrected: −₱1,800.00 (Billed in error)" and reads "Cancelled"
    And it never reads "Paid"
    And the December 2026 card is still listed

  @r7-new
  Scenario: A cancelled bill that had been paid also reads "Cancelled" (decision 6, REQ-046 NG-4)
    Given Blk 5 Lot 1's December 2026 bill was fully paid by an approved ₱1,800.00 payment and then cancelled
    When a member opens Dues & Payments
    Then December 2026 reads "Cancelled"
    And the summary reads "₱1,800.00 credit"

  @r7-new
  Scenario: A cancelled opening balance (decision 6)
    Given Blk 3 Lot 9's "Balance before December 2026" of ₱9,000.00 was cancelled with reason "Billed in error"
    Then the opening line shows "Corrected: −₱9,000.00 (Billed in error)" and reads "Cancelled"
    And the summary does not count an earlier balance as overdue

  @r7-new
  Scenario: A corrected overdue period still shows what is left (decision 7)
    Given November 2026 was billed ₱1,800.00, due Nov 30, 2026, and corrected by −₱200.00 with reason "Wrong rate"
    And approved payments cover ₱1,000.00 of it
    Then November 2026 reads "Overdue · ₱600.00 left"

  @r7-new
  Scenario: Staff see the note under each correction; homeowners never do (decision 7)
    Given Blk 5 Lot 1's December 2026 bill was corrected by −₱200.00 with reason "Wrong rate" and the note "Rate was ₱1,600 for this lot" by Carmela Cruz
    When Paolo Aquino of the admin office opens Blk 5 Lot 1's statement
    Then under "Corrected: −₱200.00 (Wrong rate)" he sees "Note: Rate was ₱1,600 for this lot · Carmela Cruz"
    When a member of Blk 5 Lot 1 opens Dues & Payments
    Then they see "Corrected: −₱200.00 (Wrong rate)" with no "Note:" line
    And Firestore refuses their device's read of the note

  @r7-new
  Scenario: No note line when no note was typed (decision 7, REQ-046 NG-17)
    Given a correction of −₱200.00 with reason "Wrong rate" was saved with no note
    When the treasurer opens the statement
    Then the correction line shows with no "Note:" line under it

  @r7-new
  Scenario: The treasurer can't correct their own household's bill (decision 8)
    When Carmela opens Blk 2 Lot 7's statement and presses "Correct this bill" on December 2026
    Then she sees "You can't correct your own household's bill. Another treasurer must do it."
    And no correction dialog opens

  @r7-new
  Scenario: The board doesn't see household statements (decision 7)
    Given Rosa Villanueva is a board member
    Then she has no "Statement" button in the directory
    And Firestore refuses her device's read of Blk 5 Lot 1's bills, corrections and notes

  @r7-new
  Scenario: A void far down the payments list still shows the receipts note (Q19)
    Given Blk 3 Lot 9 has 14 dues payments and the only voided one is the oldest
    When a member opens Dues & Payments and only the 10 newest payments are loaded
    Then "Receipts show how a payment was applied on the day it was issued." shows above Payments

  @r7-new
  Scenario: The receipts note appears live when a payment is voided (Q19)
    Given a member has Dues & Payments open for Blk 2 Lot 7, which has no voided payment
    When the treasurer voids one of its payments
    Then the receipts note appears without a reload

  @r7-new
  Scenario: A lot whose void count is missing reads as no voids (Q19)
    Given Blk 8 Lot 2's household record has no void count
    Then the statement does not show the receipts note
```

## Data changes

No new collections. This REQ reads what REQ-008 and the payment REQs write.

| What | Where | Read by | Rule |
|---|---|---|---|
| All bills for the lot, oldest first | `bills` where `householdId == X`, ordered by period | Members of X; treasurer and admin office (`isStaff()`); board not in R1 | Index (`householdId`, `period` asc). Member queries must filter on their own `householdId`. No client writes |
| Payments for the lot, 10 at a time, for display | `payments` where `householdId == X`, newest first | Same | Indexes (`householdId`, `submittedAt` desc) and (`householdId`, `status`) for the pending note. What a member sees of each payment follows REQ-010 decision 3 (b): the household-visible summary only |
| Stored totals: `billedCentavos`, `paidCentavos`, `balanceCentavos`, `pendingCentavos`; **r7:** `voidedCount` (integer, missing means 0, Q19) | `households/{id}` | Same; the page keeps a live listener on this document | Written only by functions. **No stored overdue count** (C4: worked out when read). `voidedCount` is raised by `voidReceipt` in the void transaction (REQ-014); no back-fill, since there are no voids before launch |
| **r7:** Correction notes (staff only) | `billAdjustmentNotes/{id}` (REQ-046), same id as the correction line | Treasurer and admin office; never homeowners or the board | No client writes (REQ-046) |
| Ledger rule | `shared/domain/ledger.js` | Screen, PDF, functions | Unit-tested with the sample accounts in the scenarios above |

**Read cost (Sol Arch's answer):** the statement reads **all** the lot's bills (about 12 a year, so about 60 for a five-year-old lot) plus the totals, and never reads payment history to work out the balance. "Show earlier periods" is a display choice only, with no extra query. Per-bill paid amounts are **not** stored: a void or correction would have to rewrite many bills. Revisit if a lot passes about 60 bills.

**r5 data rules (TC-09 gaps):**

- **Payments list (G-9, G-3):** the query adds `kind == 'dues'` (index `householdId, kind, submittedAt desc`), 10 at a time, "Show older payments" loads the next 10. Amenity fees (R3) are listed wherever REQ-031 decides.
- **Rejection and void reasons (G-1):** read from the payment summary `payments/{id}.reason` (REQ-010 r8, matching REQ-012 and REQ-014), so every member sees them; hidden on screen on "Made before you joined" rows.
- **"Made before you joined" (G-2):** a payment whose `submittedAt` is before the viewer's `members.linkedAt`, **unless the viewer submitted it** (`submittedBy == viewer`), as REQ-013 decision 5 says. Staff never see the label (G-14): they see every payment in full, within their role (reference ending and reason; full reference in `paymentPrivate` for treasurer and admin office; screenshot for treasurer-role holders only).
- **Refresh (G-4, G-5):** the live listener on `households/{id}` stays the only listener. When its snapshot changes, the page re-reads the bills, the corrections and the first page of payments, then renders. The mismatch check compares the bills with the totals snapshot that started that refresh, and is reported only if a second refresh, started by no newer snapshot, gives the same difference (so a change landing mid-read is never reported). Statuses are recomputed at 12:00 AM Manila by a timer, with no reads. *Sol Arch to confirm.*
- **Corrections (G-8):** the statement reads the household's corrections (`billAdjustments` where `householdId == X`, the household-visible fields only, REQ-046) and lists each one under its period, in the order made, as "Corrected: {signed amount} ({reason})". The ledger still uses the bill's `adjustedCentavos`; a sum of lines that differs from it is reported like a balance mismatch.
- **r7, staff note line (decision 7):** on the staff statement only, for each correction line the page reads its note document by the same id (`billAdjustmentNotes/{id}`, REQ-046), readable by treasurer and admin office only. The line "Note: {note} · {name}" uses `note` and `byName`; it is not shown when `note` is `""`. The homeowner page never asks for notes. A note that fails to load leaves the correction line in place without a note line. *Sol Arch to confirm the read pattern (one `get` per correction line on the staff statement).*
- **r7, receipts note (Q19):** shows when `households/{id}.voidedCount` is above 0. Missing means 0. The field comes with the household listener the page already has, so no extra read and the note appears live (REQ-014 writes it). It replaces "the lot has at least one `voided` payment", which the first page of 10 payments couldn't see.
- **r7, "As of" (Q20):** the midnight timer that recomputes statuses also moves the "As of" line to the new Manila date. No reads.
- **Routes (G-15):** homeowner `#/dues` (the household chosen in the view switch, held in memory); staff `#/homeowners/{householdId}/statement`, an opaque id, never the lot label or a name (SA-001 §8.2). A homeowner opening the staff route, even for their own lot, gets REQ-002's "You don't have access to this page".

**PDF library:** jsPDF and jspdf-autotable from npm, pinned to the current release after `npm audit` (not the mock-up's 2.5.1), loaded with a dynamic `import()` only when "Download PDF" is pressed, with an embedded subset of an open-licence font (for example Noto Sans) so "₱" and "ñ" print.

## UX/UI notes

- **Accessibility:** the status is always a word ("Overdue"), with colour as a second signal; amounts are right-aligned with tabular figures; the summary is an `h2`-led region so a screen reader reaches the balance first; the card list is a list (`ul`), the desktop view a real table with headers.
- **Consistency:** "Statement of account" as the card heading; "Balance", "Overdue", "credit", "awaiting approval" from the glossary; periods "November 2026"; due date "Nov 30, 2026"; "Partly paid" replaces the mock-up's "Partial" (to add to the glossary).
- **Mobile-first:** cards at 375 px; "Download PDF" is a full-width secondary button below the summary; no horizontal scroll (fixes backlog review finding 2).
- **States:** empty (above); loading (skeleton summary and three skeleton cards; never "₱0.00" while loading, which would look like good news); error (above, no balance shown); partial (older periods on demand).
- **Safe actions:** none: read-only.
- **Roles:** household members, treasurer, admin office. Board: not in R1 (REQ-002 open question on board access to household data; REQ-046 decision 4 (a) keeps corrections off the board's screens except the activity log). **r7:** the treasurer sees "Correct this bill" on every household except their own, where pressing it shows the own-household copy in the same place (decision 8); the admin office sees "Only the treasurer can correct bills." Hidden controls are not protection: REQ-046's function refuses both.
- **r7, status word:** "Cancelled" is a word, like every status, with colour as a second signal. A cancelled card keeps its place in the list, so nothing jumps.
- **Privacy:** the PDF has the lot and the HOA name but no contact details or reference numbers, since it may be printed and handed to a bank or buyer. After a sale, payments made before the viewer joined show date, amount and status only, labelled "Made before you joined" (REQ-010 decision 3 (b)).
- **PDF:** uses an embedded font so "₱" and "ñ" print correctly; the library loads only when "Download PDF" is pressed, keeping it out of the first page load. QA tests 24+ periods on a real low-end Android phone.
- **Live balance:** the summary updates when the stored totals change, so "my balance didn't change" after an approval isn't a reason to call the office.

## Copy of record

| Where | Text |
|---|---|
| Page heading (homeowner) | Dues & Payments |
| Page sub-heading | {lot} · Monthly dues {amount}, due on the last day of each month |
| Card heading | Statement of account |
| As-of line | As of {date} |
| Summary | Balance {amount} · {n} periods overdue · (no overdue: "Nothing overdue") · (credit: "{amount} credit") |
| Period card fields | Period · Due date · Billed · Paid · Status |
| Statuses | Paid · Partly paid · Unpaid · Overdue · ({amount} left) |
| Opening line | Balance before {first period} · Credit before {first period} |
| Correction note | Corrected: {amount} ({reason}) |
| Payment before joining | Made before you joined |
| Awaiting approval | {amount} awaiting approval. Your balance updates once the treasurer has checked it. |
| Show more | Show earlier periods ({n}) |
| Button | Download PDF (in flight: Preparing…) |
| PDF footer | As of {date}. This statement is not an official receipt. |
| PDF error | We couldn't make the PDF. Try again, or take a screenshot of this page. |
| Empty | No bills yet. Your first statement appears when the HOA bills the next period. |
| Load error | We couldn't load your statement. Check your connection and try again. · Try again |
| Staff button | Statement |
| Page sub-heading, rate changing **(r5, TC-07 G-3)** | {lot} · Monthly dues {latest billed rate} · {new rate} from {next period}, due on the last day of each month. (The rate shown is the latest bill's amount; with no bills, the saved rate) |
| Summary, singular and earlier balance **(r5, G-6)** | 1 period overdue · {n} periods overdue · {n} period(s) overdue and an earlier balance · Earlier balance overdue. "Periods" counts months only; the opening line is the "earlier balance" |
| Payments heading **(r5, G-3)** | Payments |
| Payments more **(r5, G-3)** | Show older payments (in flight: Loading…) |
| Payments empty **(r5, G-3)** | No payments yet. Payments you submit appear here. |
| Payment row **(r5, G-10; S3 BA)** | {date paid} · {amount} · ref …{last 4} · Pending approval / Approved · {OR no.} / Rejected: {reason} / Void: {reason} · (before joining:) {date paid} · {amount} · {status} · Made before you joined |
| Receipts note **(r5, S3 BA, TC-14 G-5)** | Receipts show how a payment was applied on the day it was issued. Shown above Payments only once the lot has at least one voided payment |
| Correction line **(r5, G-8)** | Corrected: {signed amount} ({reason}), one line per correction, in the order made |
| Show more **(r5, G-11)** | Show earlier periods ({n}): n counts the hidden periods plus the opening line if hidden |
| Statuses **(r7, decision 6)** | Paid · Partly paid · Unpaid · Overdue · Cancelled (any bill whose due is ₱0.00) |
| Corrected period with something due **(r7, decision 7)** | {status} · {amount} left (e.g. "Unpaid · ₱1,600.00 left", "Overdue · ₱600.00 left") |
| Staff note line **(r7, decision 7)** | Note: {note} · {name} (treasurer and admin office only, under the correction line; not shown when there is no note) |
| Own household **(r7, decision 8)** | You can't correct your own household's bill. Another treasurer must do it. |
| Admin office note **(r7)** | Only the treasurer can correct bills. |
| As-of line **(r7, Q20)** | As of {date}: moves to the new date at 12:00 AM Manila on an open page |

## r5 gap answers (TC-09)

Answers to QA's gaps in [TC-09](../test-cases/TC-09-statement-of-account-v1.md). One went to the owner (G-16, as REQ-010 decision 7). Log: [GAP-ANSWERS-TC-05-11](../test-cases/GAP-ANSWERS-TC-05-11.md).

| Gap | Answer | Where |
|---|---|---|
| G-1 Where the rejection reason lives | On `payments/{id}` (household-visible), as approved REQ-012 and REQ-014 decision 2 already say and as every member's bell already shows; dropped from `paymentPrivate` in REQ-010 r8 | r5 data rules; scenario G-1 |
| G-2 "Before you joined" exception | Not applied to payments the viewer submitted (REQ-013 decision 5); same wording in REQ-010 r8 | r5 data rules; scenario G-2 |
| G-3 Paging and empty copy | "Show older payments"; "No payments yet…" | Copy; scenario G-3 |
| G-4 Row stays "pending" | Totals change triggers a re-read of the first page of payments | r5 data rules; scenario G-4/G-5 |
| G-5 Bills read once; midnight | Same refresh for bills and corrections; mismatch reported only if it survives a second refresh; midnight timer | r5 data rules; scenarios G-4/G-5, midnight |
| G-6 "1 periods"; opening line | Singular; months only, opening line called "an earlier balance" | Copy; outline G-6 |
| G-7 Credit wording | REQ-009's approved "₱1,200.00 credit" stays on the statement; the dashboard tile and receipt keep their own approved copy (agreed with the S3 BA, TC-12 G-5) | Scenario G-7 |
| G-8 Correction lines | REQ-046's copy with the reason; one line per correction from `billAdjustments`; approved scenario corrected to include the reason | r5 data rules; copy; scenario "A corrected bill…" (changed), G-8 |
| G-9 Amenity fees | Dues list queries `kind == dues` only | r5 data rules; scenario G-9 |
| G-10 Row date | Date paid (what matches the homeowner's e-wallet); list still ordered by submission | Copy; scenario G-10 |
| G-11 Opening line in "last 12" | Counts as one line | Copy; scenario G-11 |
| G-12 PDF and payments | The PDF lists periods and balance only (the approved scenario's scope), no payments, no names. **r7, decision 11:** it also shows correction lines, never the note | Scenario G-12 |
| G-13 Correction control on the staff statement | Treasurer sees "Correct this bill" (REQ-046); nobody can change a payment from it | Scenario "Staff open a household's statement" (changed) |
| G-14 Staff and a sold lot | Full details within their role; no label | r5 data rules; scenario G-14 |
| G-15 Routes | `#/dues` and `#/homeowners/{householdId}/statement`; homeowners refused on the staff route | r5 data rules; scenario (changed) |
| G-16 Pre-join data in the SDK | **Owner decision 7 in REQ-010, approved: accept** (DPO to confirm) | REQ-010 |

## Out of scope

- The homeowner dashboard's balance tile and overdue warning (story 15).
- Penalties and interest (D2).
- Emailing the statement (story 19, R2).
- Statements for a date range or a past "as of" date.
- Cash or cheque payments recorded at the office (EPIC-003 open question).

## Open questions

| Question | Who decides |
|---|---|
| Mismatch alerts feed a nightly reconciliation later (R-11); not in this REQ | Sol Arch, later |
| Does a buyer or bank need the statement on HOA letterhead with a signature? If so, that is a certificate (story 38), not this PDF | Treasurer |
| Add "Partly paid" to the glossary in place of "Partial" | BA, with the owner's approval |
| **r7:** Add "Cancelled" as a bill status to the glossary (with REQ-046's "Correction") | BA, with the owner's approval |
| ~~**r7:** Does the PDF list correction lines (TC-09 NG-2)?~~ **Closed: yes, decision 11** (owner, 2026-12-13, "Yes, show them (Recommended)"). BA's suggestion was: yes, "Corrected: {signed amount} ({reason})" under the period, never the note. Not in r7. *Sol Arch (review 2026-12-13, nit): the PDF already gets the ledger data, so adding the lines costs about nothing either way; still the owner's call* | Owner |
| **r7:** Name a second treasurer before go-live, so a treasurer's own household can be corrected (decision 8; also REQ-012 decision 7) | HOA board |

*Closed in r7:* how the statement knows a lot has a void (Q19, decision 9); whether "As of" moves at midnight (Q20, decision 10); the REQ-046 status word and correction lines (Q5, decisions 6 to 8).

## Sol Arch review

Questions for Sol Arch (from the BA, r1):

1. Per-bill paid amounts kept by functions versus allocating in the browser on each open (Data changes, read cost).
2. PDF library bundled from npm (CODING-STANDARDS rule 7); confirm it works on low-end Android phones for 24+ periods.
3. Rules for staff reads of `bills` and `payments` across households (treasurer and admin office), and the index.

**BA size estimate (Sol Arch to confirm):** M, about 2.5–3 person-days with Claude Code: ledger module and tests, responsive statement, PDF, staff view, rules tests.

### Sol Arch findings (2026-11-28, draft)

*Sol Arch, 2026-11-28, draft.* Reviewed against SA-001 r3 §4.4 item 1 (`shared/domain/ledger.js`), §4.2, §9 (official PDFs are made on the server; others in the browser), R-11 and R-16; RELEASE-PLAN conflict C4. The mock-up's PDF libraries were read at `index.html` lines 367–368 (jsPDF 2.5.1 and jspdf-autotable 3.8.2 from a CDN). Baselines: `docs/sa-001-architecture` at `e28d9bc`, `docs/req-005-045` (uncommitted).

**Verdict: Supports Option A, with changes.** A browser PDF fits SA-001 §9, because this statement is explicitly not an official document. The read-cost question has a simpler answer than per-bill paid amounts, and the PDF has one trap: the standard PDF fonts can't print "₱".

#### Options

| Option | Feasible? | Cost (BA) | Sol Arch |
|---|---|---|---|
| A: cards and table, PDF in the browser | Yes | Moderate | **Agree** |
| B: server PDF, stored | Yes | Moderate to high | Agree. Revisit only if R2's emailed statement needs a stored copy |
| C: screen only | Yes | Cheapest | Agree with the downside |

#### Answers to the BA's questions

1. **Neither per-bill paid amounts nor a full payment scan. Read all the household's bills plus one stored total.** Oldest-first allocation needs only:
   - the bills in date order (amount plus any adjustment), and
   - **one number, the total of approved dues payments** (`households.paidCentavos`, kept by `decidePayment` and the void function).

   The paid amount on each bill falls out of a prefix sum in `ledger.js`. Bills grow by 12 a year, so a five-year-old lot is about 60 reads per open, with no reads of payment history at all. **Per-bill paid amounts, which I reject,** would make every void (REQ-014) or correction rewrite the paid amount on many bills: write amplification and a new drift source (R-11). Revisit if a lot passes about 60 bills, by storing a running "billed before" figure on each bill. The payment list is a separate, paginated query (10 at a time) for display only.
2. **The PDF library: jsPDF + jspdf-autotable from npm, pinned to the current release, not the mock-up's 2.5.1.** jsPDF has published advisories since 2.5.1: a ReDoS fixed in 3.0.1, and more fixed in the 4.x line ([GitLab advisory database, jsPDF CVE-2025-29907](https://advisories.gitlab.com/pkg/npm/jspdf/CVE-2025-29907/); [jsPDF releases](https://github.com/parallax/jsPDF/releases)). Pin the version at build time after `npm audit` (CS-7). **Load it with a dynamic `import()` only when "Download PDF" is pressed**, so it stays out of the first-load bundle (CS-11 budget). **Font trap:** jsPDF's built-in standard fonts use WinAnsi encoding, which has no "₱" (U+20B1). Embed a subset of an open-licence font (for example Noto Sans, SIL OFL) and load it lazily with the library. Otherwise every amount prints with a broken glyph. **Low-end Android with 24+ periods: Uncertain but likely fine** (2–3 pages of table). QA must test it on a real low-end device; add to the test plan.
3. **Rules:**
   - `bills` and `payments`: read for `isMember(resource.data.householdId)`, or for `isStaff()` with role `treasurer` or `admin`. Board: no in R1, as the REQ says. No client writes.
   - Member queries must filter `householdId ==` their own lot. That is how rules can evaluate a list query.
   - Indexes: `bills (householdId, period asc)`, and `payments (householdId, submittedAt desc)` for the list. `payments (householdId, status)` for the pending note.
   - What a member may see of `payments` follows the REQ-010 review: the summary document is household-visible; details are not.

#### Required changes (for the BA to apply)

> **BA note (r3):** all six are applied above: 1 in Data changes; 2 in "How the statement is worked out", with scenarios for corrections (REQ-046, now in S2), amenity fees and opening credit; 3 as the midnight scenario; 4 by reporting both figures; 5 in UX/UI notes and the download scenario; 6 as the "Made before you joined" scenario and copy, following the approved REQ-010 decision 3 (b). Sol Arch's recommended live listener on `households/{id}` is adopted. None conflicts with an approved decision.

1. **Data changes:** replace the "Read cost" paragraph with answer 1. Bills are read all at once (bounded), totals come from `households/{id}`, and payments are paginated separately. "Show earlier periods" becomes a display choice only, with no extra query.
2. **Ledger rules to add to "How the statement is worked out":**
   - Only `kind == dues` payments count (amenity fees, REQ-031, never reduce dues).
   - A bill's due amount is `amount + adjusted` (if the correction story is added).
   - `openingCredit` joins the payment pool (REQ-008 review).
   - "Overdue" means the day after the due date, Asia/Manila (C4: worked out when read).
3. **Add a scenario at midnight:** "Given December 2026 is due Dec 31, 2026 and unpaid. When the homeowner opens the statement at 11:59 PM on Dec 31 Manila time, it reads 'Unpaid'. At 12:00 AM on Jan 1 it reads 'Overdue'." (R-15.)
4. **Scenario "The stored balance and the worked-out balance disagree":** keep it. Note that the two can differ only if the bills don't sum to `billedCentavos`, so the report should carry both figures (as numbers, with the household id only), to make the nightly reconciliation (R-11) easy later.
5. **PDF:** add to UX/UI notes "the PDF uses an embedded font so ₱ and ñ print correctly", and a scenario that the PDF shows "₱1,800.00", not "1,800.00" or a box.
6. **Payments list after a sale:** align with REQ-010 decision 3 (b). The statement's payment rows for payments before the viewer joined show date, amount and status only, labelled "Made before you joined".

#### Risks not covered

- **Sale privacy (R-16, P1):** governed by REQ-010 decision 3. The statement itself (bills, balance) staying with the lot is fine. Bills carry no personal data.
- **The PDF leaves the portal.** It may be given to a bank or buyer. It carries the lot and the HOA name only (already in the REQ). The file name contains the lot, not a person's name. Good.
- **Stale data on screen:** the statement is a snapshot. If the treasurer approves a payment while it is open, the homeowner sees the change on the next open (no live listener needed). Say so, or add a live listener on `households/{id}` only (1 read per change). I recommend the listener: it is cheap, and "my balance didn't change" is exactly the enquiry we want to avoid.
- **Repeat-trigger safety, concurrency:** not applicable; the screen is read-only.
- **Scale and cost:** about 15–60 reads per open (bills plus totals plus 10 payments). At 300 sessions a day this stays inside SA-001 §7's estimate.
- **Observability:** the mismatch report (scenario) plus PDF build errors to error monitoring, with no personal data.

#### Size

**M, 3 person-days with Claude Code (BA: 2.5–3).** The extra is the embedded font and the lazy-loaded PDF module.

#### Size with mock-up reuse (2026-11-28, replaces the size above)

**2–2.5 person-days with Claude Code** (was 3). Re-sized under the owner's rule to reuse what is already in the repo (L-006), in [REVIEW-sizing-reuse.md](../architecture/REVIEW-sizing-reuse.md), approved by the owner on 2026-11-28 ("APPROVED — FINAL: sizing reuse review, merge it").

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.5 · 0.25–0.5 · 0 · 0.75–1 · 0.5
- **Reuses:** Port: the statement table in `oDues()` 616–621, `dlButtons()` 994, `statementPDF()` 1014 layout with `pdfStart()` 1004, `statementCSV()` 1070. Extend: empty, loading, credit, part-paid and staff view (608–611). BE: the aging helper, embedded font, lazy PDF module

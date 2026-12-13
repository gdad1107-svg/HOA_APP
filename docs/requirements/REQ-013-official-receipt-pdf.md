# REQ-013: Official receipt PDF

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-003 Payments and receipts](../epics/EPIC-003-payments-and-receipts.md) |
| Backlog story | [13 Official receipt PDF](../backlog/BACKLOG.md#13-official-receipt-pdf) |
| Status | **r8: Approved** by the owner, 2026-12-13 ("Approve all (Recommended)", answering "Approve the 14 R1 REQ revisions (REQ-002 to 016) as drafted with Sol Arch's changes?"): it records R1-BLOCKED-CASES-PROPOSALS Q25, accepted by the owner on 2026-12-13 ("Accept all (Recommended)") in Sol Arch's version: receipt settings move to a new treasurer-only `config/receipt`. Sol Arch review: done 2026-12-13 ([R1-REQ-REVISIONS-SOL-ARCH-REVIEW](R1-REQ-REVISIONS-SOL-ARCH-REVIEW.md)), changes applied in r8. r7 and earlier: **Approved** by the owner, 2026-11-28 ("Approve all as shown"), with every recommendation accepted (REQ-013 #3 as Sol Arch proposed). Sol Arch reviewed: supports Option A with changes (applied in r3). **Go-live of receipts is gated on D5** (decision 2), not the build |
| Mockup | Screens 13A–13E of the payments and announcements mockup (not yet published as an artifact). Repo copy: [req-012-017-mockup.html](../mockups/req-012-017-mockup.html) |
| Architecture | SA-001 §3 (receipt PDF function), §4.2 (`receipts`, Storage `receipts/{orNo}/issued.pdf` and `void.pdf`), §4.3 Flow 1 points 2 and 4, §8.2, R-1, R-16, Q4, Q12; CODING-STANDARDS rules 9, 12, 14. Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-012 (receipt record and snapshot), REQ-009 (statement, credit display), REQ-007 (HOA name, payee) |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft · r2, 2026-11-28: Sol Arch review recorded · r3, 2026-11-28: Sol Arch's changes applied (series in `counters/or` set by a developer script, optional `rangeEnd`, issued and void files kept separately, status read from the payment, sale rule by submission time, D5 "not a BIR receipt" branch, optional TIN and address); change 3 not applied, see note · r4, 2026-11-28: owner approval recorded; recommendations accepted, decision 3 as Sol Arch proposed · r5, 2026-11-28: decision 6 changed by the owner ("Sol Arch: at submission"): "Received from" is the owner on file when the payment is submitted; Sol Arch's change 3 applied, sale-while-pending scenario added · r6, 2026-11-28: answers TC-13 gaps G-1 to G-11 (and TC-14 G-6, G-7): "Receipt ready" notification; "not a BIR document" line as a setting; amount-in-words rules; where and how the 95% warning shows (`rangeStart` added); HOA name, payee and approver in the snapshot; "Made before you joined" rows hide the receipt number; a person removed from the lot loses receipt access, including receipts they submitted (approved TC-04-L5); void-file states and no fallback to the unstamped file; receipt-title validation; numbers beyond `width`; stale owner name after a sale as open decision 8 · r7, 2026-11-28: decision 8 approved as (a) (owner: "Approve all"); scenario for the name shown on the review screen added · 2026-11-28: size re-done with mock-up reuse (REVIEW-sizing-reuse.md, owner approved) · **r8, 2026-12-13 (draft): R1-BLOCKED-CASES-PROPOSALS Q25 (TC-13 NG-2).** The title, the "not a BIR document" setting, TIN and address move from `config/settings` to a new `config/receipt`, written only by the treasurer-only callable `saveReceiptSettings`, which trims the title and checks 1 to 60 characters on the server, with a stale-save check and an audit entry in the same transaction; approval refuses a blank title (REQ-012 r9). Owner decision 9 added; "SA to name fields" answered. New scenarios tagged `@r8-new`. No REQ-046 follow-up for this REQ. Sol Arch review 2026-12-13 applied (must-fix 7, 8; ruling (e); should-fix 2) |

## Owner decisions

Approved by the owner on 2026-11-28 ("Approve all as shown"): every recommendation in the right-hand column is accepted, **decision 3 in Sol Arch's version** rather than the BA's draft. D5 (decision 2) is the board's accountant's to answer and stays open under Open questions; it blocks go-live of receipts, not the build. Decision 8 was added afterwards from the test plan and approved as recommended, (a), on 2026-11-28 ("Approve all").

| # | Decision | Approved |
|---|---|---|
| 1 | Option A (the server makes the PDF once, at approval, and keeps it), B (the browser makes the PDF from the stored receipt each time it is downloaded) or C (BIR-registered electronic invoicing) | **A** (Sol Arch: 2.5–3.5 days, about one day more than B) |
| 2 | **D5 (board decision): must the receipt follow BIR rules?** Since RR 7-2024 (effective April 27, 2024), the BIR's primary document for services is an **invoice**, and a manual "official receipt" is treated as a supplementary document ([PwC](https://www.pwc.com/ph/en/tax/tax-publications/taxwise-or-otherwise/2024/compliance-change-on-invoicing-under-eopt.html), [KPMG](https://kpmg.com/ph/en/insights/2024/04/special-intax-april-2024-issue-1-volume-3.html)). One commentary says HOA association dues are tax-exempt under conditions but still need BIR-registered receipts ([Respicio](https://www.respicio.ph/commentaries/rules-on-issuing-official-receipts-for-homeowners-association-monthly-dues)); **that is unverified** against the primary rules | **The board asks the HOA's accountant in writing**: (a) may the portal issue this document at all, (b) what title it carries, (c) whether numbers must come from a BIR-registered range. **The build goes ahead; go-live of receipts waits for the written answer.** The **title** is a setting, and the series (prefix, next number, optional range end) is set by the developer script of decision 3, so the answer doesn't change code. If the portal's document can't be the BIR document, the title becomes something like "Acknowledgement Receipt" with the line "This is not a BIR official receipt or invoice."; the HOA keeps issuing its paper BIR receipts, and the two number series must not overlap. If the answer is "BIR-registered e-invoicing", that is Option C, a separate project. *The accountant's answer is still open.* |
| 3 | Receipt prefix and first number | **Set once by a developer script, not editable in Settings** (Sol Arch's version). The series `{prefix, next, width, rangeEnd}` lives in `counters/or` and is set on the treasurer's written instruction, the same way as `setRole` (REQ-002). If the HOA has a paper booklet, the series **starts after its last number** so the two don't overlap. Only the document **title** stays in Settings |
| 4 | **SA-001 Q12: an overpayment.** Carry it as a credit, or refuse it | **Carry as credit**, as the mock-up does: "Advance payment (credit)" on the receipt, "₱200.00 credit" on the statement. Refunds of credit are out of scope (EPIC-003) |
| 5 | **Privacy after a sale** (REQ-004 decision 5, SA-001 R-16). The previous owner's receipts carry their name | **REQ-010 decision 3 option (b):** payments **submitted** before a member's link date (server time, `submittedAt` against `members.linkedAt`) show date, amount and status only, with **no receipt PDF**, unless that member submitted the payment; screenshots are visible only to the uploader and treasurer-role holders (REQ-012 decision 6). The new owner still sees the lot's full **balance**. Data Protection Officer to confirm. *Consequence (Sol Arch): a spouse or co-owner linked after the owner also loses the earlier receipts.* |
| 6 | Whose name is printed as "Received from" | **The owner on file for the lot at the moment the payment is submitted** (REQ-003), as Sol Arch proposed. Owner: "Sol Arch: at submission" (2026-11-28). `submitPayment` copies `households.displayName` into the payment (`paymentPrivate.receivedFromName`, REQ-010); approval copies it into the receipt, so a sale while the payment is pending, or a later name change, never alters it. Not the name of the person who submitted (it may be a family member) |
| 7 | Signature block | **"Approved by {treasurer's name}, Treasurer"** with "This receipt was issued electronically by the {HOA name} portal." No image of a signature |
| 8 | *Added 2026-11-28 from the test plan (TC-13 G-7).* After a sale, if the office hasn't yet changed the owner on file when the new owner submits a payment, decision 6 prints the **previous** owner's name on the new owner's receipt, and an issued receipt is never edited | **(a)**, approved 2026-11-28 ("Approve all"): a process rule, no build: the office changes the owner on file **before** it invites the new owner (REQ-004), so the new owner can't submit while the old name stands; the treasurer's review screen shows "Received from on the receipt: {name}", so a wrong name can be caught before approval, and the treasurer then rejects with "Other: owner name on file needs updating" and the homeowner resubmits. Not chosen: (b) the treasurer can correct the "Received from" name on the review screen before approving, recorded in the activity log (+0.5 day, and a person can then put any name on an official receipt) |
| 9 | *Added in r8 from R1-BLOCKED Q25 (TC-13 NG-2).* Who enforces the receipt title's 1 to 60 characters, and where the receipt settings live | **The server**, accepted by the owner on 2026-12-13 ("Accept all (Recommended)") with Sol Arch's change. The receipt settings move to a new `config/receipt`, written only by the callable `saveReceiptSettings` (treasurer only), which refuses a blank or too-long title. They can't stay in `config/settings`: that document is the admin office's closed key list (REQ-007 G-15), so either the treasurer's save would be refused or the office could change the official receipt's title. Not `config/payment` either: everyone reads it, and sharing its stale-save check would make the dues card and the receipt card refuse each other's saves. As a backstop, approval refuses while the title is blank (REQ-012 r9) |

## Problem

The homeowner needs proof the HOA received their money: for their records, for a sale, for a certificate of good standing. In the mock-up the receipt PDF is drawn in the browser from live data (`receiptPDF`, `index.html` line 1049), so "Applied to" and the balance line change every time it is downloaded. A receipt that changes after it is issued is not proof of anything.

The open risk is legal, not technical: whether the portal's document satisfies the BIR (SA-001 R-1). The rules changed in 2024 and the HOA's accountant has not been asked.

## Options

### Option A: Server makes the PDF once and keeps it (recommended)

- **How it works:** when REQ-012 issues the receipt, a Cloud Function draws the PDF from the receipt record and stores it. Every download serves that same file. The homeowner downloads it from Dues & Payments; the treasurer from the payment's detail.
- **Cost:** moderate (story size M). A PDF library in Cloud Functions, a trigger, a short-lived download link.
- **Excludes:** nothing. Works on any phone that can open a PDF.
- **Honest downside:** a few seconds' wait after approval before the file exists ("Preparing…"); one more server component to monitor.

### Option B: Browser makes the PDF from the stored receipt

- **How it works:** as the mock-up, but drawn from the frozen receipt record, not live data.
- **Cost:** cheap. The mock-up's code already exists.
- **Honest downside:** identical content but not an identical file (it depends on the app version); story 19's email in R2 needs a server-made PDF anyway, so this work is partly redone.

### Option C: BIR-registered electronic invoicing

- **How it works:** the portal issues BIR-compliant electronic invoices through a registered system.
- **Cost:** project. Registration, accreditation and likely an outside provider. Only if decision 2's answer requires it.
- **Honest downside:** months of lead time outside the developer's control.

### Recommendation

**Option A**, because the receipt is the HOA's official record and story 19 needs it on the server in R2. Option B is acceptable for R1 if Sol Arch prices A much higher. Whatever the board's accountant says, the document's title is a setting and the number series is set by a developer script (decision 3), so the answer changes configuration, not code.

## Story

As a homeowner, I want an official receipt for every approved payment, so that I have proof of payment for my records.

## Acceptance criteria (Option A)

```gherkin
Feature: Official receipt

  Background:
    Given the receipt title setting is "Official Receipt"
    And the developer script set the receipt series prefix to "OR-"
    And Carlo Reyes of Blk 2 Lot 7 paid ₱1,800.00 on Nov 27, 2026 with reference "4012883219554"
    And the owner on file for Blk 2 Lot 7 was "Ana Reyes" when Carlo submitted the payment

  Scenario: Download a receipt
    Given the treasurer Liza Santos approved Carlo's payment on Nov 28, 2026 as OR-00093
    When Carlo presses "Receipt PDF" next to the payment in Dues & Payments
    Then a file named "OR-00093.pdf" opens or downloads
    And it shows "Official Receipt", "OR-00093", date of payment "Nov 27, 2026" and date issued "Nov 28, 2026"
    And it shows "Received from: Ana Reyes · Blk 2 Lot 7"
    And it shows "₱1,800.00" and "One Thousand Eight Hundred Pesos Only"
    And it shows "Applied to: Association dues · October 2026  ₱1,800.00"
    And it shows "QR Ph transfer", the reference number and the payee
    And it shows "Approved by Liza Santos, Treasurer"

  Scenario: The lot is sold while the payment is pending
    Given Ana Reyes was the owner on file when Carlo submitted his payment on Nov 27, 2026
    And the office changed the owner on file for Blk 2 Lot 7 to "Ben Cruz" on Nov 28, before approval
    When the treasurer approves the payment as OR-00093
    Then OR-00093 shows "Received from: Ana Reyes · Blk 2 Lot 7"

  Scenario: The treasurer sees the name the receipt will carry (decision 8 (a))
    When the treasurer opens Carlo's pending payment
    Then the review shows "Received from on the receipt: Ana Reyes"
    And if that name is out of date, the treasurer rejects with "Other" and a reason such as "Owner name on file needs updating", and Carlo submits again once the office has updated it

  Scenario: Centavos are written out
    Given a payment of ₱1,850.50 is approved
    Then its receipt reads "One Thousand Eight Hundred Fifty Pesos and 50/100 Only"

  Scenario Outline: Amount in words (G-3)
    Given a payment of <amount> is approved
    Then its receipt reads "<words>"

    Examples:
      | amount      | words                                          |
      | ₱1.00       | One Peso Only                                  |
      | ₱1.25       | One Peso and 25/100 Only                       |
      | ₱0.50       | Zero Pesos and 50/100 Only                     |
      | ₱99.00      | Ninety-Nine Pesos Only                         |
      | ₱1,021.00   | One Thousand Twenty-One Pesos Only             |
      | ₱100,000.00 | One Hundred Thousand Pesos Only                |

  Scenario: Members are told when the receipt file is ready (G-1)
    When the file for OR-00093 is ready
    Then the bell of every member linked to Blk 2 Lot 7 who may download it shows "Receipt OR-00093 is ready to download."
    And it opens Dues & Payments
    And a member linked after the payment was submitted gets no such notification

  Scenario: No "ready" notice while the file has failed (G-1)
    Given the file for OR-00093 failed to generate
    Then no "Receipt ready" notification is sent
    When the hourly retry later makes the file
    Then the "Receipt ready" notification is sent once

  Scenario: One payment covers several months, oldest first
    Given Roberto owes October and November 2026 at ₱1,800.00 each
    When his ₱3,600.00 payment is approved
    Then his receipt shows "Association dues · October 2026  ₱1,800.00" and "Association dues · November 2026  ₱1,800.00"

  Scenario: An overpayment becomes a credit
    Given Juan owes ₱1,800.00 and pays ₱2,000.00
    When his payment is approved
    Then his receipt shows "Advance payment (credit)  ₱200.00"
    And his statement balance reads "₱200.00 credit"

  Scenario: The same receipt every time
    Given OR-00093 was downloaded on Nov 28
    And since then the dues rate changed and the owner on file was renamed
    When the treasurer downloads OR-00093 on Dec 15
    Then the receipt number, name, amounts, lines applied and date issued are the same as on Nov 28

  Scenario: A late first render uses the values at approval (G-5)
    Given OR-00093 was approved on Nov 28 while the HOA name setting read "Villa Verde HOA" and the payee read "Villa Verde HOA · GCash"
    And its first render failed
    And the HOA name, the payee and Liza's display name were changed before the hourly retry
    When the retry makes the file
    Then it shows "Villa Verde HOA", "Villa Verde HOA · GCash" and "Approved by Liza Santos, Treasurer"

  Scenario: The "not a BIR document" line is a setting (G-2)
    Given the treasurer turned on "Print 'This is not a BIR official receipt or invoice.'" in Settings
    When OR-00094 is issued
    Then OR-00094 shows "This is not a BIR official receipt or invoice."
    And OR-00093, issued before, is unchanged

  Scenario: The PDF is still being prepared
    Given OR-00093 was issued a moment ago
    When Carlo opens Dues & Payments
    Then the payment shows "Approved · OR-00093" and a disabled "Preparing receipt…" in place of "Receipt PDF"
    And "Receipt PDF" becomes available without reloading the page once the file is ready

  Scenario: The PDF can't be prepared
    Given the receipt file for OR-00093 failed to generate
    When Carlo opens Dues & Payments
    Then he sees "Your receipt OR-00093 is issued, but the file isn't ready yet. Try again later, or contact the admin office."
    And the receipt record and number are unaffected

  Scenario: No receipt for a payment that isn't approved
    Given a payment is "Pending approval" or "Rejected"
    Then it has no "Receipt PDF" button

  Scenario: Another household's receipt
    Given Maria is a member of Blk 5 Lot 1
    When she asks for OR-00093 directly, by link or by number
    Then she is refused and sees "You don't have access to this receipt."

  Scenario: A new owner after a sale (decision 5)
    Given Ana Reyes was removed from Blk 2 Lot 7 and Ben Cruz was linked on Dec 10, 2026
    When Ben opens Dues & Payments
    Then he sees the lot's current balance
    And payments submitted before Dec 10, 2026 show date, amount and status only, labelled "Made before you joined", with no receipt number and no "Receipt PDF" (G-6)
    And if he asks for one of those receipts directly, he sees "You don't have access to this receipt."

  Scenario: A person removed from the lot loses its receipts, including ones they submitted (G-8, TC-04-L5)
    Given Ana Reyes submitted the payment approved as OR-00093 and was then removed from Blk 2 Lot 7
    When she asks for OR-00093, by the button she had open or by number
    Then she sees "You don't have access to this receipt."
    And a download address she copied before the removal stops working within 15 minutes

  Scenario: The sale rule uses when the payment was submitted, not the date paid typed in
    Given Ben was linked to Blk 2 Lot 7 on Dec 10, 2026
    And a payment was submitted on Dec 8, 2026 with a date paid of Dec 12, 2026
    When Ben opens Dues & Payments
    Then that payment shows date, amount and status only, with no "Receipt PDF"

  Scenario: Receipt numbers run out in a registered range
    Given the developer script set the last number in the registered range to OR-05000
    And OR-05000 has been issued
    When the treasurer approves the next payment
    Then it is refused with "Receipt numbers have run out. Ask the developer to add the next registered range."
    And the payment stays pending

  Scenario: The treasurer is warned before the range runs out
    Given the registered range ends at OR-05000 and starts at OR-00001
    When OR-04750 is issued
    Then the treasurer sees "95% of receipt numbers in this range are used. Ask the developer to add the next registered range."

  Scenario: Where the 95% warning shows, and for how long (G-4)
    Given 95% or more of the registered range is used
    Then the approval toast adds the warning line on that approval and on every later one
    And Approvals shows the warning as a banner above the list for every treasurer
    And the banner goes away only when the developer script sets a new range

  Scenario: A range that continues a paper booklet (G-4)
    Given the developer script set the range from OR-01001 to OR-03000
    When OR-02900 is issued
    Then the warning shows, because 1,900 of 2,000 numbers (95%) are used
    And it did not show when OR-02899 was issued

  Scenario: Numbers longer than the set width (G-11)
    Given the series has width 5 and no range end, and the last number issued is OR-99999
    When the next payment is approved
    Then it is issued as OR-100000, with no number skipped or repeated

  Scenario: The receipt number series can't be changed in Settings
    When the treasurer opens Settings
    Then they can change the receipt title
    And they see no field for the receipt prefix or first number

  Scenario: The receipt title is required (G-10)
    When the treasurer clears the receipt title and leaves the field
    Then "Add a receipt title" shows under it and the setting is not saved
    When they type 61 characters
    Then "Receipt title can be up to 60 characters" shows under it

  @r8-new
  Scenario: The server refuses a blank or too-long title (decision 9, TC-13 NG-2)
    When a request to save the receipt settings with the title "   " is sent directly, bypassing the form
    Then the save function refuses it and the saved title is unchanged
    When a request with a title of 61 characters is sent directly
    Then it is refused and the saved title is unchanged
    When a request with " Acknowledgement Receipt " is sent
    Then the title is saved as "Acknowledgement Receipt"

  @r8-new
  Scenario: Only the treasurer can change the receipt settings (decision 9)
    Given Paolo Aquino holds the admin office role
    Then he has no way to change the receipt settings in Settings
    And the save function refuses a request from his account, and from a board member's
    And Firestore refuses any write to the receipt settings from any browser, the treasurer's included

  @r8-new
  Scenario: Saving the receipt settings is logged (decision 9)
    When the treasurer Liza Santos changes the receipt title from "Official Receipt" to "Acknowledgement Receipt" and presses "Save settings"
    Then she sees "Saved. New receipts will use these settings."
    And the activity log records that Liza Santos changed the receipt title, under the type "Settings"

  @r8-new
  Scenario: Each receipt setting has its own log sentence (Sol Arch review MF-7, REQ-006 r6)
    Given the receipt title is "Official Receipt", the "not a BIR document" line is off, and no TIN or address is set
    When the treasurer Liza Santos changes the title to "Acknowledgement Receipt", turns the "not a BIR document" line on, enters a TIN and an address, and presses "Save settings"
    Then the save succeeds
    And the activity log shows four entries under the type "Settings":
      | sentence                                                                                     |
      | Liza Santos changed the receipt title from "Official Receipt" to "Acknowledgement Receipt"   |
      | Liza Santos turned the "not a BIR document" line on                                          |
      | Liza Santos changed the HOA TIN                                                              |
      | Liza Santos changed the HOA address                                                          |
    And no entry shows the TIN or the address itself

  @r8-new
  Scenario: The save function refuses unknown or malformed fields (Sol Arch review MF-8)
    When a request to save the receipt settings is sent directly with a key other than title, printNotBirNotice, hoaTin or hoaAddress
    Then it is refused and nothing is saved
    When a request sends printNotBirNotice as the text "yes"
    Then it is refused and nothing is saved
    When a request sends a TIN of 21 characters, or a TIN with letters
    Then it is refused and nothing is saved
    When a request sends an address of 201 characters
    Then it is refused and nothing is saved
    When a request sends an empty TIN
    Then the saved TIN is cleared and the PDF header prints no TIN

  @r8-new
  Scenario: Two first saves at the same moment (Sol Arch review MF-8)
    Given no receipt settings have ever been saved
    And Liza and Mark, both treasurers, opened Settings
    When both press "Save settings" on the receipt card at the same moment
    Then exactly one save succeeds
    And the other sees "Someone else changed these settings since you opened them. Reload to see the latest, then make your change again."

  @r8-new
  Scenario: Someone else saved the receipt settings first (decision 9)
    Given Liza and Mark, both treasurers, opened Settings
    And Mark saved a new receipt title
    When Liza presses "Save settings" on the receipt card
    Then she sees "Someone else changed these settings since you opened them. Reload to see the latest, then make your change again."
    And her change is not saved

  @r8-new
  Scenario: Saving the receipt card doesn't block the dues card (decision 9)
    Given the treasurer has both the dues card and the receipt card open
    When she saves the receipt title and then saves the monthly dues
    Then both saves succeed

  @r8-new
  Scenario: Pressing Save twice saves once (decision 9)
    When the treasurer presses "Save settings" on the receipt card twice quickly
    Then the button reads "Saving…" and is disabled until the save finishes
    And the activity log records one change

  Scenario: The treasurer downloads any receipt
    When the treasurer opens a payment approved as OR-00093
    Then they can press "Receipt PDF" and get the same file

  Scenario: After a void, homeowners get only the stamped file (G-9, REQ-014)
    Given OR-00093 was voided a moment ago and its stamped file is still being made
    When Carlo opens Dues & Payments
    Then the payment shows "Void" with a disabled "Preparing receipt…"
    And if his browser asks for the receipt, it is refused rather than given the unstamped file
    When the stamped file is ready
    Then "Receipt PDF" gives the file stamped "VOID" without a reload

  Scenario: The stamped file can't be made (G-9)
    Given the stamped file for OR-00093 failed to generate
    When Carlo opens Dues & Payments
    Then he sees "OR-00093 is void, but the void copy of the receipt isn't ready yet. Try again later, or contact the admin office."
    And no unstamped file is offered to him

  Scenario: The treasurer picks which file of a void receipt (G-7 of TC-14)
    Given OR-00093 is void and both files are ready
    When the treasurer opens the payment
    Then they see "Receipt PDF (void copy)" and "Original as issued"

  Scenario: TIN and address print only when set
    Given the HOA's TIN and address settings are empty
    Then OR-00093 shows no TIN or address line
    When the treasurer sets the TIN and address and a new receipt OR-00094 is issued
    Then OR-00094 shows them, and OR-00093 is unchanged

  Scenario: The download link doesn't last
    Given Carlo copied the download address of OR-00093.pdf
    When it is opened more than 15 minutes later
    Then it no longer works, and pressing "Receipt PDF" again gives a fresh one

  Scenario: Download on a weak connection
    Given Carlo's connection drops while downloading
    Then he sees "Couldn't download the receipt. Check your connection and try again."
```

## Data changes

| What | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Receipt record and snapshot | `receipts/{orNo}` (REQ-012) | Read-only here. The snapshot includes **everything the PDF prints that could change later** (G-5): the title, the "not a BIR document" setting, TIN and address, the HOA name, the payee (account name and the account shown in Pay with QR, REQ-007) and the approving treasurer's display name, all as in force at approval, so a later settings change, or a first render that fails and is retried hours later, never alters an issued receipt. **Readable by staff and functions only**: homeowners never read `receipts` directly, so a previous owner's name can't be read from the database after a sale | `decidePayment` | Receipt PDF function, staff |
| Receipt files | Storage `receipts/{orNo}/issued.pdf`, and on a void `receipts/{orNo}/void.pdf` (REQ-014) | The issued file is made once and **never overwritten**; a void adds a second file. A render gives the same output every time (PDF dates set to `issuedAt`, no "now"), so a retry rebuilds the same file. After a void, homeowners get the void version; the treasurer can still get the original. No client read or write in Storage rules | Receipt PDF trigger (`onDocumentCreated(receipts/{orNo})`, retry on), hourly sweep job | `getReceiptUrl` only |
| File status: `pdfPath`, `pdfStatus` (`preparing` / `ready` / `failed`) | `receipts/{orNo}` | Upload first, then set `ready`. On the final failure, `failed` and the structured log `receipt.pdf_failed` (`orNo` only), which raises an alert. The sweep job re-renders anything `preparing` over 15 minutes or `failed` (up to 5 tries) | Receipt PDF trigger, sweep job | Staff |
| Status for homeowners: `receiptPdfStatus` | `payments/{id}` (copied) | Mirrors the status of **the file homeowners get**: `pdfStatus` of `issued.pdf` until a void, then the void file's status (`voidPdfStatus`, starting at `preparing`, G-9). "Preparing receipt…" turns into "Receipt PDF" through the payment listener the homeowner already has | Receipt PDF trigger, `voidReceipt` (sets `preparing`) | Homeowner and treasurer screens |
| Void file status: `voidPdfPath`, `voidPdfStatus` | `receipts/{orNo}` | Same `preparing` / `ready` / `failed` handling, alert and sweep job as `pdfStatus` (G-9) | Receipt PDF trigger, sweep job | Staff |
| "Receipt ready" notification | `notifications` (REQ-011), id `rcpt_{orNo}_{uid}` | Sent **once**, when the issued file first becomes `ready` (including after a sweep retry), to each linked member who may download it under decision 5. Never for a `failed` file, never for the void file (G-1) | Receipt PDF trigger, sweep job | Homeowner bell |
| Receipt series: `prefix`, `next`, `width`, `rangeStart`, optional `rangeEnd` | `counters/or` (decision 3) | **Set once by a developer script** on the treasurer's written instruction, after any paper booklet's last number. Not editable in Settings. `decidePayment` refuses past `rangeEnd`. **95% warning (G-4):** shown when `(next − rangeStart) ≥ 0.95 × (rangeEnd − rangeStart + 1)`, only when `rangeEnd` is set. `decidePayment` returns a "nearly used" flag with each approval (for the toast line) and sets a staff-readable flag for the Approvals banner, which the developer script clears when it sets a new range (Sol Arch to name the field; `counters/or` itself stays functions-only). **`width` is a minimum** (G-11): numbers are zero-padded to it and grow past it unchanged; anything that orders receipts sorts by the number, not the document id | Developer script; `decidePayment` takes numbers | `decidePayment` |
| Receipt settings: `title` (1–60 characters, trimmed); `printNotBirNotice` (true/false, default false, G-2); optional `hoaTin`, `hoaAddress`; **(r8)** `updatedAt` | ~~`config/settings` (SA to name fields)~~ **(r8, decision 9)** `config/receipt` (new; fields named by Sol Arch, R1-BLOCKED Q25) | Title required; the "not a BIR document" line printed only when the setting is on; TIN and address printed only when set. All copied into the snapshot at approval. **(r8)** No client writes. Written only by the callable `saveReceiptSettings({changes, seenUpdatedAt})`: treasurer only (claim **and** `staff/{uid}`, L-004); trims the title and checks 1–60 characters, **length before any pattern**; **(Sol Arch review 2026-12-13, MF-8)** `changes` may hold only `title`, `printNotBirNotice`, `hoaTin`, `hoaAddress`; any other key is refused. `printNotBirNotice` must be a boolean. `hoaTin` and `hoaAddress` are trimmed and optional, with `""` clearing them; `hoaTin` is at most 20 characters of digits and dashes, and `hoaAddress` at most 200 characters, plain text. Lengths are checked before any pattern. On the first save the document doesn't exist: `seenUpdatedAt` must be null, and a save from a second device that also sent null is refused as stale; refuses if `updatedAt` changed since the screen loaded; writes one `settings.changed` audit entry per changed field in the same transaction (SA-001 §8.3, as REQ-007's callables), using REQ-006 r6's allow-list (`receiptTitle` and `printNotBirNotice` with values; `hoaTin` and `hoaAddress` as field name only; MF-7); a save with no changed field writes nothing. Its own `updatedAt`, so it never clashes with `config/payment`'s stale check. Read: a role list (treasurer, admin office, board; claim **and** `staff/{uid}` role) and functions; guards and homeowners refused. *Read list confirmed by Sol Arch, 2026-12-13 (MF-8).* Staging and the emulator test fixtures seed a `config/receipt` with a title, or every approval test fails (ruling (e)) | ~~Treasurer, in Settings~~ `saveReceiptSettings` (the treasurer, in Settings) | `decidePayment` (into the snapshot; refuses approval when the title is blank, REQ-012 r9); Settings receipt card |
| Download link | `getReceiptUrl(orNo)` callable | Returns a **V4 signed URL valid for 15 minutes** (not `getDownloadURL()`, which makes a permanent link). Allowed only if the caller holds the treasurer role, **or** is a **current** member of the payment's household (`members/{hh}_{uid}` exists now) **and** either submitted the payment or has `linkedAt` on or before its server `submittedAt` (decision 5). Being the submitter alone is **not** enough: a person removed from the lot loses every receipt, including ones they submitted (r6, G-8; approved TC-04-L5). Homeowners get the void file after a void and are **refused** while it is `preparing` or `failed`, never given `issued.pdf` (G-9); the treasurer may ask for either (`variant: 'void' | 'issued'`) | Function | — |
| Visibility after a sale | `getReceiptUrl`; the shared payment row in REQ-010 and REQ-015 | Decision 5: no receipt download for a payment **submitted** before the member's `members.linkedAt`, unless they submitted it. Such rows read "Made before you joined" (REQ-009, REQ-010) and show **no receipt number**, reason or reference (G-6) | Function | — |

No personal data in the file name, the Storage path or the download address (SA-001 §8.2); signed URLs are never logged. A download is not logged in R1.

## UX/UI notes

- **Accessibility:** the PDF has real text (not an image), a title and a reading order of number → date → received from → amount → lines; minimum 9 pt type; contrast meets 4.5:1. The "Receipt PDF" button names the receipt for screen readers: "Download receipt OR-00093".
- **Consistency:** the document title comes from settings (decision 2); everywhere on screen it is "official receipt" or "receipt OR-00093", never "e-receipt" (glossary). The layout follows the mock-up's receipt and statement PDFs (same header, colours, footer).
- **Mobile-first:** the button is at least 44 px; on a phone the PDF opens in the phone's viewer; the page fits A4 and US Letter printers without clipping (both are common in the Philippines).
- **States:** preparing (disabled button, text "Preparing receipt…", keeps its width), ready, failed (plain message, number still shown), not available (no button for pending or rejected payments), void (REQ-014).
- **Safe actions:** downloading changes nothing; repeated presses are harmless.
- **Roles:** the household's members (subject to decision 5), treasurer, board (read-only, if the board role sees payments in R2). Admin office staff: not in R1 (REQ-002 decision 3 keeps payments with the treasurer). Enforced by `getReceiptUrl`, not just by hiding the button. The receipt series is not a screen at all (decision 3). **(r8, decision 9)** Only the treasurer changes the receipt settings, enforced by `saveReceiptSettings` and by rules that refuse every client write to `config/receipt`, not just by hiding the card.
- **(r8) Receipt settings card:** its own card in Settings with its own "Save settings" button, separate from the dues card, so saving one never refuses the other. Validates the title on blur and keeps what was typed after any error. "Save settings" shows "Saving…" and is disabled until the save finishes; the server's stale check is the second guard. No new screen: the receipt fields stay where the mock-up draws them; only the save behaviour changes.
- **Accessibility caveat (Sol Arch, uncertain):** `pdf-lib` may not write tagged PDF, so the drawing order is the reading order. Dev checks before the library choice is final.
- **Copy honesty:** the receipt says "issued electronically after the treasurer matched the reference number with the collection account"; it does not say the portal verified the payment.

## Copy of record

| Where | Text |
|---|---|
| Button | Receipt PDF · (preparing) Preparing receipt… |
| PDF title | {receipt title setting}, ~~default "Official Receipt"~~ **(r8)** no default: the PDF never falls back to a built-in title. The treasurer saves the title (D5's answer) before go-live; until then approval is refused (REQ-012 r9) |
| PDF fields | {title} No. · Date of payment · Date issued · Received from · Amount received · The sum of {amount in words} · Applied to · Amount · Total · Payment method: QR Ph transfer · Reference no. · Paid to |
| Lines | Association dues · {Period} · Advance payment (credit) |
| PDF balance line | Account balance after this payment, as of {date issued}: {₱x due / ₱x credit / Fully paid} |
| PDF signature | Approved by {name}, Treasurer |
| PDF note | This receipt was issued electronically by the {HOA name} portal after the treasurer matched the reference number with the collection account. Keep it for your records. |
| PDF footer | {HOA name} · {OR no.} · {lot} |
| PDF header (only when set) | TIN {hoaTin} · {hoaAddress} |
| PDF line if D5 says it isn't the BIR document (printed when the setting is on) | This is not a BIR official receipt or invoice. |
| Settings | Receipt title · Print "This is not a BIR official receipt or invoice." on new receipts · (validation) Add a receipt title · Receipt title can be up to 60 characters |
| Settings, receipt card **(r8, decision 9)** | Save settings (in flight: Saving…) · (saved) Saved. New receipts will use these settings. · (stale) Someone else changed these settings since you opened them. Reload to see the latest, then make your change again. · (save failed) Couldn't save. Nothing was changed. Check your connection and try again. |
| Approval refused, blank title **(r8, REQ-012 r9)** | Couldn't approve. Add a receipt title in Settings before approving. |
| Approvals page notice, no title saved **(r8, ruling (e); REQ-012 r9 owns it)** | Add a receipt title in Settings before approving payments. |
| Amount in words | {Pesos in words} Peso(s) Only · {Pesos in words} Peso(s) and {cc}/100 Only · Zero Pesos and {cc}/100 Only. Title case, compounds 21–99 hyphenated ("Ninety-Nine"), no "and" between hundreds and tens, "Peso" when the whole-peso part is exactly one |
| Notification (REQ-011 catalogue) | Receipt {OR no.} is ready to download. |
| Void receipt (homeowner) | (preparing) Preparing receipt… · (failed) {OR no.} is void, but the void copy of the receipt isn't ready yet. Try again later, or contact the admin office. |
| Void receipt (treasurer) | Receipt PDF (void copy) · Original as issued |
| Errors | Your receipt {OR no.} is issued, but the file isn't ready yet. Try again later, or contact the admin office. · You don't have access to this receipt. · Couldn't download the receipt. Check your connection and try again. |
| Series | Receipt numbers have run out. Ask the developer to add the next registered range. · 95% of receipt numbers in this range are used. Ask the developer to add the next registered range. (toast line on each approval and banner on Approvals while it applies) |

## Out of scope

- Emailing the receipt: story 19 (R2).
- BIR-registered e-invoicing (Option C), unless decision 2 requires it.
- Printed paper receipts from the office, and receipts for cash payments.
- Refunding a credit.
- A public "verify this receipt" page or QR code on the receipt.
- Receipts for amenity fees (R3, EPIC-010).

## Open questions

| Question | Who decides |
|---|---|
| **D5 (decision 2): may the portal issue this document, what title, and must numbers come from a BIR-registered range?** Blocks go-live of receipts, not the build | HOA board, with its accountant, in writing |
| Who is the HOA's Data Protection Officer, to confirm decision 5? | HOA board |
| The series' prefix and first number for the developer script: the last number of any paper booklet | Treasurer, in writing |
| Does the HOA have a TIN and a BIR registration as a non-stock association, and does it currently issue BIR-registered paper receipts? | Treasurer / accountant |
| Should the receipt show the HOA's TIN and address? | Accountant (follows decision 2) |
| How long must receipts be kept? (Records law, SA-001 §8.2) | Accountant, with the Data Protection Officer |
| **(r8)** Before go-live, the treasurer saves the receipt title from D5's answer; until then approval is refused (REQ-012 r9) and the Approvals page shows "Add a receipt title in Settings before approving payments." Add to the go-live checklist (Sol Arch ruling (e), 2026-12-13: no built-in default title; staging and test fixtures seed one) | Treasurer |
| **(r8) SA-001 follow-up:** add `config/receipt` and its fields to §4.2 (SA-001 r7 draft) | Sol Arch |

*Closed in r8:* who enforces the title's 1 to 60 characters (R1-BLOCKED Q25, decision 9); where the receipt settings live (was "SA to name fields": `config/receipt`).

## Sol Arch review

*Sol Arch, 2026-11-28, draft.* Reviewed against SA-001 r3 (`docs/sa-001-architecture` at `e28d9bc`): §3, §4.2 Storage paths, Flow 1 points 2 and 4, §7, §8.2, §8.3, R-1, R-16. Also CS-4, 7, 12 and 14, and the REQ-012 review. Mock-up read: `receiptPDF` (`index.html` line 1049), the CDN-loaded `jspdf` 2.5.1 (line 367), and lines 1001 and 1080, which swap "₱" for "PHP ". Greenfield: no application code yet.

**Verdict: Supports Option A, with changes.** Option A costs about one day more than B. It gives a file that never changes, and story 19 (R2) needs it on the server anyway. The changes:
- Receipt numbering moves out of editable settings.
- The "VOID" version becomes a second file instead of overwriting the original.
- Homeowners never read `receipts` directly.
- The sale rule uses the server's submission time.

**D5 does not block the build. It blocks go-live of receipts.**

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: server makes the PDF once | Yes | M | **Agree, 2.5–3.5 days.** |
| B: browser makes it from the stored record | Yes | Cheap | Agree, 1.5–2 days. Its file depends on the app version, and story 19 redoes it on the server. |
| C: BIR-registered e-invoicing | Unknown | Project | **Agree: a project**, with an outside provider and lead time. Only if the accountant's answer to D5 requires it. |

#### Answers to the BA's points

1. **Cost and library.** Use `pdf-lib` (MIT licence, plain JavaScript, runs in both Node and the browser) with `@pdf-lib/fontkit`, pinned to exact versions and bundled from npm (CS-7).
   - **Fonts:** the 14 standard PDF fonts use WinAnsi encoding, which has no ₱ (U+20B1). That is why the mock-up prints "PHP ". **Embed a subset of an open-licence font** (for example Noto Sans, SIL Open Font Licence) bundled with the function. Dev confirms the chosen font file has U+20B1, with a unit test that renders "₱1,800.00" and reads the text back.
   - **One PDF stack:** use the same library and a shared layout module (`shared/pdf/`) for REQ-009's statement, so there is one PDF stack, not two. I recommend an ADR (follow-up).
   - **Running cost:** one function run per receipt (about 700 a month). Files are probably 30–60 KB with a font subset (an estimate, to measure), so under about 50 MB of Storage a month. Negligible. The Storage free allowance depends on the bucket's region (SA-001 §7).
2. **`pdfStatus` and retry.**
   - **Trigger:** `onDocumentCreated(receipts/{orNo})`, with retry turned on.
   - **Same file every time:** the render must give the same output on every run. Set the PDF's creation and modification dates to `issuedAt`, and use no "now" anywhere. A retry then rebuilds the same file.
   - **Order:** upload, then set `pdfPath` and `pdfStatus: ready`.
   - **Failure:** on the final failure, set `failed` and write the structured log `receipt.pdf_failed` (with `orNo` only). An alert policy fires on it (§8.3).
   - **Sweep job:** an hourly job re-renders receipts stuck in `preparing` for over 15 minutes, or in `failed` (up to 5 tries). A lost trigger event then never leaves a receipt without a file.
   - **Screen updates:** copy `receiptPdfStatus` onto `payments/{id}`. Homeowners already listen to their payments, so "Preparing receipt…" turns into "Receipt PDF" with no extra listener and no read of `receipts`.
3. **Decision 5 in the download function: feasible.** `getReceiptUrl(orNo)` reads the receipt, then the payment, then `members/{hh}_{uid}`. It refuses unless the caller holds the treasurer role, or is a member whose `linkedAt` is on or before the payment's **`submittedAt`** (server time), or is the person who submitted it. Don't use the "date paid" the homeowner typed: it can be set to any date.

   **Consequence to accept:** a spouse or co-owner linked *after* the owner also loses the earlier receipts. An alternative for the owner and DPO is `households/{id}.ownerSince`, set by the office when it records a sale, so members see records from the last sale onward. That is kinder to families, but it needs a "Record a sale" action in REQ-003 or REQ-004 (+0.5–1 day). The same rule must drive REQ-010's payment list and REQ-015's recent payments.
4. **Download link: a callable with a 15-minute signed URL.** Storage rules deny all client reads of `receipts/`, and `getReceiptUrl` returns a V4 signed URL that lasts 15 minutes. **Don't use `getDownloadURL()`.** It makes a token URL that keeps working until the token is revoked: a permanent link that anyone holding it can use, which breaks both the 15-minute scenario and decision 5. Signing needs the functions' service account to be allowed to sign blobs (IAM `signBlob`). Dev to confirm in staging. A rules-based `getBlob()` read is the alternative, but it puts the sale logic into Storage rules, where it is harder to test and doesn't count towards coverage.
5. **Size: M confirmed, 2.5–3.5 days.**

   | Part | Days |
   |---|---|
   | Layout, font and amount in words | 1 |
   | Trigger, status, sweep job and alert | 0.5–1 |
   | `getReceiptUrl` and tests | 0.5–1 |
   | Screen states | 0.5 |

#### Required changes (BA to apply)

1. **Decision 3: the prefix and first number are not editable settings.** Store `{prefix, next, width, rangeEnd}` in `counters/or`, set **once** by a developer script on the treasurer's written instruction, the same way as `setRole` (REQ-002). Nothing then has to enforce "locked once the first receipt exists". Only the **title** stays in Settings. Data changes, "Receipt settings" row, changes accordingly.
2. **Add an optional `rangeEnd`.** If the BIR assigns a registered number range, `decidePayment` refuses to go past it, and the treasurer is warned when 95% of the range is used. Add the scenario: "Given the last number in the registered range is OR-05000 and OR-05000 is issued, When the next payment is approved, Then it is refused with 'Receipt numbers have run out. Ask the developer to add the next registered range.'"
3. **Decision 6:** print the name copied at **submission**, not at approval (REQ-012 review, change 4).
4. **"Receipt file" row:** keep the issued file. Store `receipts/{orNo}/issued.pdf`, and on a void add `receipts/{orNo}/void.pdf`, instead of remaking one file. Overwriting destroys the document that was actually issued. After a void, downloads serve the void version, and the treasurer can still get the original.
5. **"File status" row:** homeowners read the status from the payment (`receiptPdfStatus`), not from `receipts/{orNo}`. `receipts` becomes readable by staff and functions only, so the previous owner's name on a receipt can't be read straight from the database after a sale.
6. **Decision 5 wording:** "payments dated before the member's link date" becomes "payments **submitted** before the member's link date". Add the family consequence (point 3) to the decision, so the owner and DPO choose knowingly.
7. **Decision 2, add a branch:** if the accountant says the portal's document can't be the BIR document, the title becomes something like "Acknowledgement Receipt", with the line "This is not a BIR official receipt or invoice." The HOA then keeps issuing its paper BIR receipts, and the two number series must not overlap.
8. **Add optional `hoaTin` and `hoaAddress` settings**, printed only when set. That is cheap now, and it saves a code change after the accountant answers.

**BA, r3 and r5: how the changes were applied.** All eight changes are applied in the decisions, scenarios, Data changes, UX notes and copy; change 1 is decision 3 as the owner approved it, and change 3 is decision 6 as the owner decided it ("Sol Arch: at submission"). On change 6, Sol Arch's kinder alternative (`households.ownerSince`, members see records from the last sale onward, +0.5–1 day for a "Record a sale" action) is not what the owner approved (REQ-010 option (b) everywhere); it is recorded here only for the DPO conversation.

**BA, r6:** answer 3's "or is the person who submitted it" now also requires a **current** membership, so a person removed from the lot loses access to receipts they submitted (approved TC-04-L5; TC-13 G-8). Sol Arch to note the extra `members` read in `getReceiptUrl` (already read for `linkedAt`, so no new cost).

#### Risks not covered

- **R-1 / D5 is the top risk, and it is legal.** A configurable title does not cover every requirement the BIR might set. Requirements commonly mentioned for system-generated receipts include a registered serial range and registering the system itself with the BIR. **That is unverified here**, and it is exactly what to ask the accountant. **Go-live of receipts is gated on the written answer**, not the build.
- **Storage has no point-in-time recovery.** Firestore PITR and backups (§7) don't cover Storage. Because the render gives the same output every time from the stored snapshot, the files can be rebuilt. Keep a "rebuild receipt files" script and test it once in the restore drill.
- **PII.** The PDF holds the owner's name, the lot and the full reference number. The file name is the OR number only. Signed URLs are never logged (CS-14). A signed URL works for anyone who has it for 15 minutes, which is acceptable at this sensitivity.
- **Accessibility: Uncertain.** As far as I know, `pdf-lib` doesn't write tagged PDF, so screen readers follow the drawing order. Draw in the reading order the BA specified. If tagged PDF is required, that means a different library. Dev to check before the library choice is final.
- **Font licence.** Record the OFL licence in the PR (CS-7).
- **Retention.** "How long must receipts be kept" stays open (accountant and DPO). Nothing deletes receipts in R1.

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | Renders give the same file every time. Downloads change nothing |
| Stale reference | Renders from the snapshot only |
| Deletes | None |
| Field written and never read | `receiptPdfStatus` is read by REQ-010 and REQ-015 screens |
| Schema and rules as a pair | Storage `receipts/` gets no client read or write, deployed before the screen |
| Shared helper | `shared/pdf` is shared with REQ-009. `money.toWords` gets unit tests up to the ₱100,000.00 limit |
| Copy | "Preparing receipt…" until the file is `ready` |
| Existing data | No receipts before go-live. A paper series continues via `counters/or` |
| Identity | OR number |
| Roles | Members per decision 5, and the treasurer. Enforced in `getReceiptUrl` |
| Environments | Separate buckets |
| Secrets and PII | As above |
| Network | The download error is covered |
| Scale and cost | As above |
| Dependencies | `pdf-lib`, `@pdf-lib/fontkit` and a font, all pinned and licence noted |
| Observability | Failed-render alert, sweep job |

#### Size with mock-up reuse (2026-11-28, replaces the size above)

**2–3 person-days with Claude Code** (was 2.5–3.5). Re-sized under the owner's rule to reuse what is already in the repo (L-006), in [REVIEW-sizing-reuse.md](../architecture/REVIEW-sizing-reuse.md), approved by the owner on 2026-11-28 ("APPROVED — FINAL: sizing reuse review, merge it").

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.25 · 0.25 · 0 · 1–1.75 · 0.5–0.75
- **Reuses:** Port: `receiptPDF()` 1049 layout and `inWords()` 1042 to the function, `orBtn()` 1033, payment history 633. Extend: receipt errors, several months, new owner (578–581). `allocation()` 1034 is rebuilt (L-002)

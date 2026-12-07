# REQ-020: Send the next notice in the escalation

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-005 Collections and notices](../epics/EPIC-005-collections-and-notices.md) |
| Backlog story | [20 Send the next notice in the escalation](../backlog/BACKLOG.md#20-send-the-next-notice-in-the-escalation) |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 20A–20G of the R2 collect-and-account mockup. Repo copy: [req-018-027-mockup.html](../mockups/req-018-027-mockup.html). Not yet published as an artifact (main session to publish and put the link here) |
| Architecture | SA-001 §3 (notices and letters are a function), §4.3 Flow 4 (`sendNotices`: recompute aging in a transaction, `notices/{id}`, PDF to `notices/{noticeId}.pdf`, mail doc), §4.2 Storage paths, §11.2 (repeat-trigger safety), ADR-002, Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-018 (delinquent list and overdue figures), REQ-019 (email), REQ-011 (notifications), REQ-009 (homeowner's statement shows notices), REQ-013 (server PDF tooling, reused) |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft. r2, 2026-11-28: reconciled with SA-001 (conflict C5): treasurer-only sending kept as the BA recommendation; the divergence from SA-001 §8.1 is recorded under Sol Arch review for Sol Arch to confirm or reject |

## Owner decisions

Not yet approved. The right-hand column is the BA's recommendation; the owner decides. Wording and signatory are for the board (Open questions).

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (preview, then a server-made letter sent in the portal and by email, printed where nobody is linked), B (record only, as in the mock-up) or C (automatic notices on a schedule) | **A.** C can follow for Reminders only, once the board has seen a few months of A (SA-001 Q9) |
| 2 | **Restart the sequence** when a household returns to good standing | **Yes.** The mock-up continues from the last notice ever sent, so a household that fell behind once in 2026 would get a Final Demand as its *first* letter in 2027. That is unfair and hard to defend |
| 3 | **Wait for the deadline** before the next step | **Yes.** The next notice can be sent only after the previous notice's deadline has passed. A 2nd Notice two days after a 1st Notice with a 15-day deadline contradicts the first letter |
| 4 | **What the letter states** as owed | **The overdue amount and each overdue period**, not the total balance. The mock-up's letter states the total, which includes the current month that isn't due yet. A demand for money not yet due is unfair and may not hold up |
| 5 | A payment is **waiting for approval** | **Warn in the preview; the treasurer may "Send anyway".** Better: decide the payment first. The warning links to it |
| 6 | **Withdraw a notice** sent in error (for example, the household had paid at the office) | **Yes, with a reason.** The letter stays on record marked "Withdrawn", the homeowner is told, and the sequence ignores it. About +0.5 day |
| 7 | Who may send notices | **Treasurer only in R2** (the glossary; REQ-021 bulk notices says the same). A demand letter states what a household owes and may be cited to counsel, so it should come from the officer who checks the money; the admin office reads the history and can hand-deliver printed letters. **Diverges from SA-001 §8.1**, which lets the admin office send notices: recorded under Sol Arch review (point 4) to confirm or reject. If the owner prefers the admin office to send too, the change is the role check and the "Roles" scenarios |
| 8 | The 1st Notice line "Members with overdue dues cannot book the pool…" | **Leave it out until the booking pause exists and is switched on** (story 34, R3). A letter mustn't threaten a sanction the HOA isn't applying |

## Problem

Collection follow-up today is slow and inconsistent (EPIC-005), at a collection rate the mock-up's sample puts near 51%. The mock-up models the right sequence (`NOTICE_TYPES`, line 374: Reminder → 1st Notice → 2nd Notice → Final Demand) but in the browser: `sendNotice()` (line 1412) only adds a record, the letter is rebuilt from today's data each time it is viewed (`letterHTML()`, line 811), and nothing stops a second press. A letter that may be cited to counsel under R.A. 9904 (Magna Carta for Homeowners and Homeowners' Associations) and the by-laws has to be fixed when sent, numbered, and provably sent.

Who has the problem: the [Treasurer](../product/PERSONAS.md#treasurer), monthly; and every delinquent [Homeowner](../product/PERSONAS.md#homeowner), who deserves a clear, correct, fairly worded letter.

**Fair collection (BA note).** Philippine fair debt collection rules issued by the SEC and BSP are written for lenders and financial institutions. The BA has not verified whether any applies to an HOA, and assumes not. This REQ still follows their spirit: no threats beyond what the by-laws allow, no disclosure of the debt to anyone but the household, a clear deadline, and a way to say "I already paid".

## Options

### Option A: Preview, then a numbered letter made by the server (recommended)

- **How it works:** on each delinquent row (REQ-018) the button names the next step ("Send 1st Notice"). It opens a preview of the exact letter: overdue amount, each overdue period, deadline, notice number. On "Send", the server re-checks the household, stores the letter as a PDF that never changes, notifies and emails each linked person (REQ-019), and records it in Notice history. Households with nobody linked get "Print the letter" instead.
- **Where it lives:** Collections → Delinquent accounts (button) and Notice history; the homeowner sees it under Dues & Payments → Notices received.
- **Cost:** moderate to project (backlog M; the BA expects 3–4 days). Server PDF tooling is reused from receipts (REQ-013); the escalation rules, re-check, withdraw and four templates are the work.
- **Excludes:** nothing by device; the preview is readable on a phone.
- **Honest downside:** the four letter texts must be approved by the board or counsel before launch, which can take weeks.

### Option B: Record only, letters printed outside the portal

- **How it works:** as in the mock-up: the portal records "1st Notice sent" and the office prints its own Word letter.
- **Cost:** cheap.
- **Honest downside:** the record and the letter can disagree, nothing reaches homeowners electronically, and there is no fixed copy if the notice is disputed.

### Option C: Automatic notices on a schedule

- **How it works:** a scheduled job sends each household its next notice on set days after the due date.
- **Cost:** moderate (Option A plus a job and safeguards).
- **Honest downside:** a Final Demand with legal weight would go out without a person looking at it. Reasonable for Reminders only, later.

### Recommendation

**Option A**, with decisions 2–6. Each one closes a gap where the mock-up would send an unfair or wrong letter.

## Story

As a treasurer, I want to send the next letter in the sequence (Reminder, 1st Notice, 2nd Notice, Final Demand), so that follow-up is consistent and on record.

## Acceptance criteria (Option A)

```gherkin
Feature: Collection notices

  Background:
    Given the treasurer is signed in
    And dues are ₱1,800.00 a month
    And the deadline is 15 days after the notice date for a Reminder, 1st Notice and 2nd Notice, and 10 days for a Final Demand

  Scenario: The first step is a Reminder
    Given Blk 3 Lot 2 is delinquent and has never received a notice
    Then its button reads "Send Reminder"

  Scenario: The next step follows the last notice
    Given Blk 3 Lot 2 received a 2nd Notice on Nov 1, 2026 with the deadline Nov 16, 2026
    When the treasurer opens Delinquent accounts on Nov 28, 2026
    Then its button reads "Send Final Demand"

  Scenario: The next step waits for the deadline (decision 3)
    Given Blk 3 Lot 2 received a 1st Notice on Dec 1, 2026 with the deadline Dec 16, 2026
    When the treasurer opens Delinquent accounts on Dec 10, 2026
    Then its button is disabled and reads "2nd Notice after Dec 16"

  Scenario: Preview before sending
    Given Blk 3 Lot 2 has not paid October or November 2026 and today is Dec 3, 2026
    When the treasurer presses "Send 1st Notice" for Blk 3 Lot 2
    Then a preview shows the letter titled "1st Notice of Unpaid Dues"
    And it lists October 2026 and November 2026 at ₱1,800.00 each
    And it states the overdue amount ₱3,600.00 and the deadline "on or before Dec 18, 2026"
    And it does not include December 2026, which is not yet due

  Scenario: Sending records a fixed letter
    Given the treasurer is previewing a 1st Notice for Blk 3 Lot 2
    When they press "Send 1st Notice"
    Then the button reads "Sending…" and is disabled until the send finishes
    And they see "1st Notice N-0042 sent to Blk 3 Lot 2. Email queued to 2 people."
    And Notice history lists N-0042 for Blk 3 Lot 2 with overdue ₱3,600.00
    And Blk 3 Lot 2's last notice reads "1st Notice · Dec 3, 2026"

  Scenario: The homeowner sees the notice
    Given N-0042 was sent to Blk 3 Lot 2
    When Ana Cruz of Blk 3 Lot 2 signs in
    Then her bell shows "You received a 1st Notice for an overdue amount of ₱3,600.00. Please pay by Dec 18, 2026."
    And Dues & Payments, Notices received lists it with "View letter"
    And an email was queued to her (REQ-019)

  Scenario: The letter never changes after sending
    Given N-0042 stated ₱3,600.00 on Dec 3, 2026
    And Blk 3 Lot 2 paid ₱1,800.00 on Dec 5, 2026
    When anyone opens N-0042
    Then it still states ₱3,600.00 and the date Dec 3, 2026

  Scenario: Pressing Send twice sends one notice
    When the treasurer presses "Send 1st Notice" twice quickly
    Then exactly one notice is recorded for Blk 3 Lot 2
    And one email per linked person is queued

  Scenario: The household paid after the preview opened
    Given the treasurer opened the preview for Blk 3 Lot 2
    And another session approves a payment that brings Blk 3 Lot 2 to good standing
    When the treasurer presses "Send 1st Notice"
    Then they see "Blk 3 Lot 2 is no longer delinquent. No notice was sent."
    And no notice is recorded

  Scenario: The overdue amount changed after the preview opened
    Given the treasurer opened the preview showing ₱3,600.00
    And a ₱1,800.00 payment from Blk 3 Lot 2 is approved in another session
    When the treasurer presses "Send 1st Notice"
    Then they see "The overdue amount changed to ₱1,800.00. Check the updated letter, then send."
    And the preview shows the updated letter
    And no notice is recorded until they press Send again

  Scenario: A payment is waiting for approval (decision 5)
    Given Blk 3 Lot 2 has a ₱1,800.00 payment pending approval
    When the treasurer opens the preview
    Then they see "Blk 3 Lot 2 has a payment of ₱1,800.00 waiting for approval. Review it before sending." with "Review payment"
    And the send button reads "Send anyway"

  Scenario: The sequence restarts after good standing (decision 2)
    Given Blk 8 Lot 4 received a Final Demand in March 2026, then paid everything in April 2026
    And Blk 8 Lot 4 became delinquent again on Dec 1, 2026
    Then its button reads "Send Reminder"

  Scenario: Final Demand is the last step
    Given Blk 3 Lot 2 received a Final Demand whose deadline has passed
    Then its button reads "Resend Final Demand"
    And sending it records a new Final Demand with today's date, the current overdue amount and a new deadline

  Scenario: Final Demand asks for one more confirmation
    When the treasurer presses "Send Final Demand" in the preview
    Then they see "Send a Final Demand to Blk 3 Lot 2? This letter says the board may refer the account to legal counsel."
    And nothing is sent until they press "Send Final Demand" again

  Scenario: Nobody in the household uses the portal
    Given Blk 9 Lot 3 is delinquent and has no linked people
    When the treasurer sends a Reminder to Blk 9 Lot 3
    Then they see "Reminder N-0043 recorded. Nobody in Blk 9 Lot 3 uses the portal. Print the letter and deliver it." with "Download PDF"
    And Notice history shows N-0043 with "Delivery: print"

  Scenario: Withdraw a notice sent in error (decision 6)
    Given N-0042 was sent to Blk 3 Lot 2
    When the treasurer presses "Withdraw" on N-0042, enters "Paid in cash at the office on Dec 2" and confirms
    Then N-0042 shows "Withdrawn" with the reason in Notice history
    And Ana Cruz's bell shows "Notice N-0042 was withdrawn. Please disregard it."
    And Blk 3 Lot 2's next step is worked out as if N-0042 had not been sent

  Scenario: Withdrawing needs a reason
    When the treasurer presses "Withdraw" on N-0042 and confirms with no reason
    Then "Say why you're withdrawing this notice" shows under Reason
    And N-0042 is not withdrawn

  Scenario: Sending fails
    Given the network drops while sending
    Then the treasurer sees "Couldn't send. Nothing was recorded. Try again."
    And the preview stays open

  Scenario: Notice history
    Given 3 notices were sent in December 2026
    When the treasurer opens Notice history
    Then they are listed newest first with date, notice no., household, notice type, overdue stated, delivery and email status

  Scenario: Only the treasurer sends (decision 7)
    Given an admin office staff member is signed in
    When they open Delinquent accounts
    Then no "Send" buttons are shown
    And their device's request to send a notice is refused

  Scenario: A homeowner sees only their own notices
    Given Ana Cruz of Blk 3 Lot 2 is signed in
    When she opens the letter address for a notice to another household
    Then she sees "This letter isn't available."
    And her device's request for that letter is refused

  Scenario: Readable on a phone
    Given a screen 375 px wide
    When the treasurer opens a preview
    Then the letter fits the width without sideways scrolling
    And "Send" stays visible at the bottom of the dialog
```

## Data changes

| Field | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Notice | `notices/{id}`: `noticeNo` (N-0042), `householdId`, `type`, `date`, `deadline`, `overdueCentavos`, `periods` (list of `{period, dueDate, unpaidCentavos}`), `delivery` (`portal` / `print`), `pdfPath`, `sentBy`, `status` (`sent` / `withdrawn`), `withdrawnReason`, `withdrawnBy`, `withdrawnAt`, `email` (REQ-019) | Created once; only the three withdraw fields can change afterwards | `sendNotice` and `withdrawNotice` functions | Notice history, homeowner's Notices received, REQ-018 |
| Notice number | `counters/notice` | Sequential, in the same transaction as the notice | `sendNotice` | Letter, history |
| Letter PDF | Storage `notices/{noticeId}.pdf` (SA-001 §4.2) | Written once by the function; never regenerated | `sendNotice` | Owning household, treasurer, admin, board |
| Last notice and sequence position | `households/{id}.lastNotice`: `{type, date, deadline, noticeId}`; `households/{id}.sequenceStart` | `sequenceStart` is set when the household returns to good standing; only notices after it count (decision 2); withdrawn notices don't count | Functions | REQ-018, next-step rule |
| Send request id | client-made `requestId` on the call | A second call with the same id returns the first result | Web app | `sendNotice` |
| Deadlines and templates | Template text and days per type in function code (not editable in R2) | Board-approved text; days 15 / 15 / 15 / 10 | Developer | `sendNotice` |

The next-step rule lives once in `shared/domain` (SA-001 §3) and is used by the list (to label buttons) and the function (to decide). The function re-reads the household's unpaid bills and pending payments inside its transaction and refuses or re-previews if they differ from what the preview showed (the call carries the overdue amount seen).

## UX/UI notes

- **Accessibility:** the preview dialog takes focus and returns it to the row's button when closed. The letter is real text, not an image, so a screen reader can read it. The Final Demand is marked by its title and the word "Final", not only red.
- **Consistency:** reuses the mock-up's `.letter` layout and `.modal`. Notice types exactly as the glossary: **Reminder**, **1st Notice**, **2nd Notice**, **Final Demand**. "Overdue", not "outstanding" (the mock-up's letters say "outstanding"; the copy below fixes it).
- **Mobile-first:** the letter reflows at 375 px; the send button is in the dialog footer, within thumb reach.
- **States:** next step available; waiting for deadline (disabled with the date); pending payment warning; sending; sent (with email count or print instruction); stale (re-preview); withdrawn; error. Notice history empty: "No notices sent yet."
- **Forms:** the withdraw reason dialog does not close on a backdrop click and keeps what was typed.
- **Safe actions:** "Sending…" disables the button; the server guard is the request id plus the in-transaction check. Final Demand has a second confirmation. Withdraw needs a reason and is recorded in the activity log (REQ-006). Nothing is deleted.
- **Stable layout:** the pending-payment warning area is reserved in the preview header so the letter doesn't jump.
- **Roles:** treasurer sends and withdraws; admin office and board read history; homeowners read only their own letters; rules and the function both enforce it.
- **Privacy (RA 10173):** the letter goes only to the household. No CC to the board. The PDF is private in Storage and opened through the portal after sign-in.
- **Tone:** each letter starts by inviting the homeowner to pay or to tell the office they already have, and the 2nd Notice offers a conversation about a payment arrangement before the deadline. Final Demand states the consequence once, plainly.

## Copy of record

| Where | Text |
|---|---|
| Row button | Send Reminder · Send 1st Notice · Send 2nd Notice · Send Final Demand · Resend Final Demand · (disabled) {next type} after {deadline} |
| Preview title | {notice type} · {lot} |
| Letter titles | Payment Reminder · 1st Notice of Unpaid Dues · 2nd Notice of Unpaid Dues · Final Demand Letter |
| Letter reference line | Notice no. {N-0042} · {date} |
| Reminder body | This is a friendly reminder that your association dues account has an overdue amount of {amount} for the periods listed below. Please settle it on or before {deadline} using the HOA QR code in the resident portal. If you have already paid, please submit your payment in the portal or tell the admin office, and disregard this reminder. |
| 1st Notice body | Our records show that your association dues account has an overdue amount of {amount} for the periods listed below. We request full settlement on or before {deadline}. If you have already paid, please submit your payment in the portal or tell the admin office. |
| 2nd Notice body | Despite our previous notice dated {date of previous notice}, your account still has an overdue amount of {amount}. Please settle the full amount on or before {deadline}. If you can't pay in full, please visit the admin office before the deadline to discuss a payment arrangement. |
| Final Demand body | This is our final demand for payment of your overdue association dues of {amount}. Previous notices have not been settled. Please pay the full amount on or before {deadline}. Otherwise, the Board of Directors may pursue the remedies allowed under the Association By-Laws and Republic Act No. 9904, including referral of your account to legal counsel. If you have already paid, please contact the admin office right away. |
| Letter table | Period · Due date · Unpaid |
| Signature | Respectfully, {signatory} · For the Board of Directors, {HOA name} (signatory: board decision) |
| Pending warning | {lot} has a payment of {amount} waiting for approval. Review it before sending. · Review payment · Send anyway |
| Final Demand confirm | Send a Final Demand to {lot}? This letter says the board may refer the account to legal counsel. |
| In flight | Sending… |
| Sent, portal | {notice type} {N-0042} sent to {lot}. Email queued to {n} people. |
| Sent, print | {notice type} {N-0042} recorded. Nobody in {lot} uses the portal. Print the letter and deliver it. · Download PDF |
| No longer delinquent | {lot} is no longer delinquent. No notice was sent. |
| Stale amount | The overdue amount changed to {amount}. Check the updated letter, then send. |
| Error | Couldn't send. Nothing was recorded. Try again. |
| Homeowner bell | You received a {notice type} for an overdue amount of {amount}. Please pay by {deadline}. |
| Withdraw dialog | Withdraw notice {N-0042}? The letter stays on record as withdrawn and the household is told to disregard it. · Reason · Withdraw notice |
| Withdraw, no reason | Say why you're withdrawing this notice |
| Homeowner bell, withdrawn | Notice {N-0042} was withdrawn. Please disregard it. |
| History columns | Date · Notice no. · Household · Notice · Overdue stated · Delivery · Email |
| History empty | No notices sent yet. |
| Letter not available | This letter isn't available. |

## Out of scope

- Penalties and interest in letters (D2).
- Payment arrangements and instalment plans (EPIC-005).
- Referral to counsel, and any record of it.
- Proof of delivery for printed letters (signed acknowledgement). See Open questions.
- Editing letter templates in the portal (templates are fixed in R2).
- Automatic sending (Option C).
- Sending to several households at once (REQ-021).

## Open questions

| Question | Who decides |
|---|---|
| Owner decisions, rows 1–8 | Owner |
| The four letter texts, the R.A. 9904 citation and the by-law remedies | HOA board, with counsel |
| Who signs the letters (the mock-up says "HOA Treasurer, For the Board of Directors") | HOA board |
| Are 15 days and 10 days the right deadlines? | HOA board |
| Letters in Filipino as well as English? | HOA board |
| Should the office record hand delivery of printed letters (date, received by)? Useful if a Final Demand is disputed. | HOA board |
| D2: penalty and interest | HOA board |

## Sol Arch review

*Sol Arch, 2026-11-29. Status: **approved by the owner, 2026-11-29** ("Approve, fix 2 first"), r2 with the two fixes applied: one receivables design shared by REQ-018 and REQ-025, and REQ-025 brought in line with REQ-020's worked-out notice sequence.* Baseline: `main` at `280f017` (worktree branch `docs/sa-review-046-s4`). There is no app code yet. Read:
- SA-001 Final r6: §3, §4.2 (Storage `notices/{noticeId}.pdf`), Flow 4, §8.1, §9 (official PDFs on the server), §11.2, R-12, Q9
- ADR-002
- the approved REQ-002 (roles table), REQ-003 r6 (deactivation refused while anyone is linked), REQ-011 (deterministic notification ids), REQ-012 (check order, `seenUpdatedAt`), REQ-013 and its review (`pdf-lib` with `@pdf-lib/fontkit` and a Noto Sans subset, write-once file, retry trigger plus hourly sweep, `getReceiptUrl` with a 15-minute signed URL, the sale rule on `linkedAt`), REQ-014, REQ-015
- my REQ-018 and REQ-019 reviews (same branch)
- RELEASE-PLAN conflict C5
- CS-4, 5, 8, 10, 12, 14, 15; L-002, L-006

Mock-up read: `NOTICE_TYPES` (`index.html` 374), `nextNoticeType` 427, `letterHTML()` 811–826, `previewNotice` 1389–1390, `sendNotice` 1412–1414, `viewNotice` 1394, `dlLetter` 1344, `letterPDF()` 1074–1075, Notices received in `oDues()` 635. `grep sequenceStart` finds 2 hits, both in this REQ. No approved REQ writes it.

**Verdict: Supports Option A, with changes.** The transaction is straightforward. The main change is to **drop `sequenceStart`**. The sequence position can be worked out from data the functions already keep, which takes three writers out of approved REQs and gets voids right. Treasurer-only sending (C5) is **confirmed**. **Several points need the board and counsel before go-live** (listed under Risks).

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: preview, then a server-made, numbered letter | Yes | Moderate to project (3–4 days) | **Agree**, at 3.75–4.5 days (see Size) |
| B: record only | Yes | Cheap | Agree with the downside. It also leaves the mock-up's flaw that the letter is rebuilt from today's data each time it is viewed (`viewNotice` 1394 calls `letterHTML` with live data) |
| C: automatic on a schedule | Yes | Moderate | Agree: later, Reminders only (SA-001 Q9). It reuses this REQ's core unchanged |

#### Answers to the BA's points

1. **`sendNotice` transaction shape, and what happens when the PDF fails.**

   The call carries `{requestId, householdId, type, seenOverdueCentavos, seenPeriods, sendAnyway}`. The checks run in this order (the REQ-012 lesson: put the repeat check before the conflict checks):
   1. The caller holds the treasurer role (claim and `staff/{uid}`, L-004). Otherwise refuse.
   2. **Repeat:** `notices/{requestId}` exists. If it is for the same household, return it with nothing written. If it is for a different household, refuse.
   3. Read `households/{hh}` (`openBills`, `oldestUnpaidDue`, `pendingCentavos`, `lastNotice`, `displayName`, `lotLabel`), `config/settings` (`graceDays`, HOA name and address, signatory), `counters/notice`, and `members where householdId == hh`.
   4. If the household isn't delinquent (`aging.isDelinquent`), return "no longer delinquent".
   5. `notices.nextStep(...)` must equal `type`, and its wait date must have passed. Otherwise return the new step.
   6. If the overdue amount or the period list differs from what was seen, return "changed", with the fresh preview data.
   7. If `pendingCentavos > 0` and `sendAnyway` is not set, return the warning.
   8. Write:
      - `notices/{requestId}` with the full **snapshot**: number, type, date, deadline, periods and amounts, addressee `displayName` and `lotLabel`, HOA name and address, signatory, template version, `delivery`, `pdfStatus: preparing`, `status: sent`
      - `counters/notice`
      - `households.lastNotice`
      - one notification per member, id `notice_{noticeId}_{uid}`
      - mail documents per REQ-019
      - `auditLog` `notice.sent`, with ids only

   That is about 10–15 operations.

   **The PDF is made outside the transaction**, exactly as REQ-013 does for receipts:
   - `onDocumentCreated(notices/{id})` with retry on (24-hour retry window, [Firebase retries](https://firebase.google.com/docs/functions/retries), fetched 2026-11-29)
   - an hourly sweep for anything `preparing` over 15 minutes, or `failed` (up to 5 tries)
   - the file is rendered **only from the snapshot**, with PDF dates set to the notice date, so a retry gives the same file
   - it is written once to `notices/{id}.pdf` and never overwritten
   - then `pdfPath` and `pdfStatus: ready` are set

   **What history shows if the PDF step fails:** the notice **is** sent and numbered. The bell and email went out in the same transaction, and the letter can be read on screen, rendered from the snapshot. Notice history shows "Letter PDF: preparing". After the final failure it shows "Letter PDF: not ready, we're retrying", and an alert fires (`notice.pdf_failed`, notice id only). For print delivery, "Download PDF" stays disabled until the file is ready.
2. **Server PDF library: reuse REQ-013's.** That is `pdf-lib` with `@pdf-lib/fontkit` and an embedded Noto Sans subset (SIL Open Font Licence), pinned exactly (CS-7). The standard PDF fonts have no "₱" (REQ-013 review). "ñ" (U+00F1) is in the font's Latin range, so Filipino names print. Add a unit test that renders "Peña, Ñino, ₱3,600.00" and reads the text back.

   **Uncertain:** any name with characters outside the font, such as Chinese characters or emoji, would print a blank box. Either validate `displayName` against the font's coverage in REQ-003, or embed a fallback font. Dev to check which.
3. **`sequenceStart`: not needed. Work the sequence position out instead.**

   *The rule:* a notice counts towards the sequence only if it is not withdrawn **and** its date is after the oldest still-unpaid bill fell overdue, that is after `oldestUnpaidDue + graceDays`. Notices are in date order, so this needs only `households.lastNotice`, the latest non-withdrawn notice:
   - If `lastNotice` is missing, or dated on or before that point: the next step is **Reminder**.
   - Otherwise: the step after `lastNotice.type`, available the day after its deadline. After a Final Demand, the next step is "Resend Final Demand".

   *What it gets right with no extra writers:*

   | Case | Result |
   |---|---|
   | Household paid everything, then fell behind again (decision 2) | A new, later `oldestUnpaidDue`, so old notices don't count. Restarts at Reminder |
   | A payment that cleared them is **voided** (REQ-014) | `oldestUnpaidDue` goes back to the old date, so the old notices count again and the sequence resumes. With `sequenceStart` set by the approval, a voided fake payment would have reset a household to Reminder |
   | Bill cancelled under REQ-046 | Follows `oldestUnpaidDue` |

   *The one behaviour difference (owner to confirm):* a household that pays its oldest month while a later month is already overdue restarts at Reminder, because the debt the earlier letters were about has been paid. I think that is the fairer and more defensible reading: a "2nd Notice … despite our previous notice" should be about the same unpaid periods. **Counsel should confirm.**

   *Cost:* nothing is added to the approved REQ-012 and REQ-014 or to the draft REQ-046. `sequenceStart` would have needed all three.
4. **C5, treasurer-only sending and withdrawing: confirmed.** The reasons:
   - The letter asserts a debt and may be cited to counsel. It should come from the officer who checks the money, as REQ-012 does for approvals.
   - It is the least access that meets the need.
   - REQ-021 says the same.
   - The approved REQ-002 already gives the board Collections & Notices read-only and doesn't name notices among the admin office's powers. SA-001 §8.1 is the one that lists "notices" for the admin office.

   The admin office keeps read access to history and can download letters for hand delivery. `sendNotice` and `withdrawNotice` check `staff/{uid}.role == treasurer`, as in answer 1.

   *The cost:* one treasurer is a bottleneck when away. The mitigation is the same as REQ-012 decision 7: name a second treasurer. The change to SA-001 §8.1 is follow-up 1.
5. **Size:** **3.75–4.5 days** (was 2.5–3.25 in REVIEW-sizing-reuse; BA 3–4). See the end.

#### Data and functions for Dev

| Item | Design |
|---|---|
| `notices/{noticeId}` | The id is the client's `requestId` (random, opaque, also the homeowner's route `#/notices/{id}`). Fields as the REQ, plus the snapshot in answer 1, `templateVersion`, `pdfStatus`, `email` (REQ-019 summary). Only `status`, `withdrawn*`, `pdfPath`, `pdfStatus` and `email` change after creation, and only by functions |
| `counters/notice` | `{next}`, in the send transaction. Gap-free. Human-paced, so one document is enough (SA-001 Flow 1, point 1) |
| `households.lastNotice` | The latest **non-withdrawn** notice `{type, date, deadline, noticeId}`. Written by `sendNotice`. Recomputed by `withdrawNotice` from the household's notices (a query inside its transaction, a few dozen documents at most) |
| `shared/domain/notices.js` | `nextStep(lastNotice, oldestUnpaidDue, graceDays, todayManila)` → `{type, availableFrom, isResend}`, and `deadline(date, type)` (15 / 15 / 15 / 10 days, Manila). Pure; used by the list labels (018), the batch (021) and the functions |
| `withdrawNotice({noticeId, reason, seenStatus})` | Treasurer only. Refuses if the notice is already withdrawn (two guards), and refuses unless it is the household's `lastNotice` (change 6). Sets the withdraw fields. Recomputes `lastNotice`. Notifies members (`noticewd_{noticeId}_{uid}`). Audit `notice.withdrawn`. The PDF is unchanged; the screen overlays "Withdrawn" |
| Letter file | `notices/{noticeId}.pdf`, functions only. **Storage rules deny all client reads.** `getNoticeUrl(noticeId)` returns a 15-minute V4 signed URL, as `getReceiptUrl` does (REQ-013), for treasurer, admin office, board (if REQ-018 change 4 allows) and current members whose `linkedAt` is on or before the notice date (change 4) |
| Indexes | `notices (householdId, date desc)` for the homeowner and household views; `notices (date desc)` for history, 50 per page |
| Rules | `notices`: read by staff, and by a member of `householdId` subject to the sale rule (enforced by reading `members/{hh}_{uid}.linkedAt` in rules). No client writes. `counters`: no client access |

#### Required changes (BA to apply)

1. **Data changes:** delete `sequenceStart` and its row's "set when the household returns to good standing". Replace it with answer 3's rule, and add decision 2's partial-payment case as a scenario: "Given Blk 6 Lot 9 got a Reminder on Nov 15 for October, and paid October on Dec 10 while November is overdue, Then its button reads 'Send Reminder'." Owner and counsel to confirm.
2. **Delivery:** `print` when **no linked person has a verified email** (REQ-019 change 5), not only when nobody is linked. Copy: "Nobody in {lot} gets portal email."
3. **Print copy while the PDF is preparing:** "{type} {N-0042} recorded. Print the letter once it's ready. · Download PDF (preparing…)". Add a scenario where the PDF fails and history shows "Letter PDF: not ready, we're retrying".
4. **Sale privacy (same rule as REQ-013 decision 5):** a homeowner sees only notices dated on or after their own `linkedAt`. Without this, a buyer would see the seller's demand letters, which carry the seller's name and debt (R-16, RA 10173, DPO to confirm). Add a scenario.
5. **The call carries the periods as well as the amount** (`seenPeriods`). Two different period lists can have the same total, for example after a REQ-046 correction. The stale scenario should cover "periods changed, same total".
6. **Withdraw only the latest notice.** Withdrawing a 1st Notice while a later 2nd Notice stands would leave the 2nd Notice saying "Despite our previous notice dated …" about a withdrawn letter. Add a scenario: an earlier notice shows no "Withdraw" button, with the hint "Withdraw the later notice first."
7. **Letter snapshot:** add to Data changes that the addressee, lot, HOA name and address, signatory and template version are copied at sending. A later owner-name change (REQ-004 change of owner) must not alter a sent letter. The mock-up's `viewNotice` (1394) rebuilds the letter from live data, and that is exactly what must not be ported (L-002).
8. **Deactivated households (REQ-018 change 9):** say whether a notice can be sent, and if so, print only.
9. **The bell text:** "for an overdue amount of ₱3,600.00" carries an amount, which is fine for the bell. Check REQ-011's allow-list of parameters: amounts are allowed, contact details are not.
10. **Roles scenario:** add "a board member opening Notice history sees it read-only, and their request to send is refused", matching REQ-002's read-only board.

#### Risks not covered

**For the board and counsel to decide before the first real letter (legal weight).** The portal can enforce whatever they decide. It can't decide these:

| # | Question | Why it matters to the design |
|---|---|---|
| 1 | The four letter texts, the R.A. 9904 citation and the by-law remedies (already an open question) | Templates are versioned code. Each approved text gets a version id stored on every notice |
| 2 | **Do the by-laws accept a portal or email notice as valid notice**, or do they require personal delivery or registered mail? | If personal delivery is required, every Final Demand needs `delivery: print`, plus the hand-delivery record (date, received by) that is now only an open question |
| 3 | **Deadline counting:** from the notice date (this REQ) or from receipt (the mock-up's Final Demand says "within 10 days from receipt", `index.html` 818); and weekends and holidays | A printed letter handed over 4 days later gives the homeowner 11 days, not 15. `deadline()` is one function, so either rule is cheap. Choosing late is not cheap |
| 4 | **Opening balances in a demand letter.** The "Balance before {first period}" amount comes from the office's old records, not from bills the portal made | Counsel may want it stated as "per association records as of {date}". It is a template change |
| 5 | **Repeated Final Demands** ("Resend Final Demand" with a new deadline) | A second Final Demand may weaken the first. Counsel may prefer "no further notices; refer to the board" |
| 6 | **Signatory, and an unsigned PDF.** The letter has no wet signature | Whether an electronic letter without a signature is acceptable is counsel's call. I make no claim under R.A. 8792 |
| 7 | **Retention** of notices and withdrawn notices | No delete path is designed (CS-15). The DPO sets retention |
| 8 | **Language** (English, or Filipino as well) | One template version per language |

Other risks:

- **Self-interest.** A treasurer can leave their own household unnoticed. The board's counts (REQ-018 change 4a) and the activity log are the only check. Raise it with the board.
- **Concurrency.** A send and an approval for the same household both write `households/{hh}`, so Firestore serialises them. The send then sees the new figures and returns "changed" or "no longer delinquent". Two treasurers sending to the same household: the second gets a different `nextStep` (the wait date hasn't passed) and is refused with "already sent". Test this with 10 parallel calls with different `requestId`s on one household, which must give exactly one notice, plus a negative control (CS-8).
- **Copy (CS-12).** "Sent to {lot}" is true, because the bell is written in the same transaction. Email is "queued". Never "delivered".
- **Observability.** Alerts: `notice.pdf_failed`, any notice `preparing` over an hour, and `sendNotice` error rate.
- **SonarQube.** Write the check order as small named steps (`assertTreasurer`, `resolveRepeat`, `assertStep`, `assertUnchanged`, `writeNotice`), and the templates as a lookup table by type (cognitive complexity ≤ 15). Sending templates through `lit-html` for the on-screen letter avoids `innerHTML`. The mock-up's `letterPDF` sets `box.innerHTML` (1075), which must not be ported.

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | "Sending…" flag, plus `notices/{requestId}` and the in-transaction step check |
| Stale reference | `seenOverdueCentavos` and `seenPeriods`. The household is re-read in the transaction |
| Deletes | None. Withdraw is a status (CS-15) |
| Field written and never read | `lastNotice` is read by 018, 020 and 021. `templateVersion` is read by the viewer and PDF. `sequenceStart` is removed |
| Schema and rules as a pair | `notices` and `counters`: no client writes. Storage `notices/`: no client reads. Deployed before the screen |
| Shared helper | `notices.js` and `aging.js` are shared with 018, 021 and 034. Run every suite |
| Copy | As above. "Withdrawn", not "deleted" |
| Existing data | None before R2. Paper notices sent before the portal aren't in the sequence, so the first portal letter is a Reminder. **The board should know this** |
| Identity | Notice id = `requestId`; notice number gap-free |
| Roles | Treasurer sends and withdraws; office and board read; members read their own, subject to the sale rule |
| Environments | Separate counters per project. Staging mail goes to the allow-list only |
| Secrets and PII | Signed URLs last 15 minutes. Logs carry notice ids only |
| Network | "Couldn't send. Nothing was recorded." is true: it is all or nothing |
| Scale and cost | About 15 operations per notice plus one PDF render. A few hundred a month is negligible |
| Dependencies | `pdf-lib`, `@pdf-lib/fontkit` and the font, already added by REQ-013 |
| Observability | As above |

#### SA-001 follow-ups (recommended; I have not edited SA-001)

1. §8.1: move "notices" from the Admin row to the Treasurer row ("send and withdraw notices"). Admin: "read notice history and download letters for delivery".
2. Flow 4: replace "`sendNotices` … recompute aging … mail doc with link or attachment" with: `sendNotice` (one household, one transaction) and the REQ-021 batch worker; the PDF by trigger after commit; **link only, no attachment** (REQ-019 decision 5); `nextStep` worked out from `lastNotice` and `oldestUnpaidDue`.
3. §4.2 Storage: `notices/{noticeId}.pdf` is read only through `getNoticeUrl` (signed URL), not by rules. Readers: treasurer, admin office, board, and members from their `linkedAt`.
4. §3 function list: add `sendNotice`, `withdrawNotice`, `getNoticeUrl`, the notice PDF trigger and its sweep.
5. §11.3 Q9: record "manual in R2; automatic Reminders only, later".

#### Size with mock-up reuse

**3.75–4.5 person-days with Claude Code** (was 2.5–3.25 in REVIEW-sizing-reuse.md, the BA's reading; BA's own 3–4). The rise is the write-once PDF with sweep, the signed-URL function with the sale rule, withdraw with `lastNotice` recompute, and the concurrency tests. The back end is always full size (L-002).

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.5 · 0.5 · 0 · 2–2.25 · 0.75–1.25
- **Reuses:** Port: the four letters' layout and `.letter` CSS from `letterHTML()` at `index.html` 811–826 (with the BA's corrected wording), the preview dialog from `previewNotice` 1389–1390, the notice history table in `aColl()` 808–809, "Notices received" in `oDues()` 635, the letter viewer `viewNotice` 1394, and the `letterPDF()` 1074 layout moved to the server with REQ-013's PDF base. Extend: waiting-for-deadline button, pending warning, stale re-preview, Final Demand second confirm, withdraw dialog, print delivery, history columns (`req-018-027-mockup.html` 376–392). Back end: `sendNoticeCore`, the per-household transaction behind `sendNotice` (shared with REQ-021, counted here), `notices.js`, PDF trigger and sweep, `getNoticeUrl`, `withdrawNotice`, rules. Not reused: `sendNotice` 1412, `nextNoticeType` 427, and the live-data letter rebuild (L-002).

# REQ-021: Send notices to several households at once

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-005 Collections and notices](../epics/EPIC-005-collections-and-notices.md) |
| Backlog story | [21 Send notices to several households at once](../backlog/BACKLOG.md#21-send-notices-to-several-households-at-once) |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 21A–21D of the R2 collect-and-account mockup. Repo copy: [req-018-027-mockup.html](../mockups/req-018-027-mockup.html). Not yet published as an artifact (main session to publish and put the link here) |
| Architecture | SA-001 §4.3 Flow 4 (`sendNotices`: per account, transaction, next type), §11.2 (repeat-trigger safety), Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-020 (every rule for a single notice applies to each household in the batch), REQ-018 |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft |

## Owner decisions

Not yet approved. The right-hand column is the BA's recommendation; the owner decides.

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (tick households, send each its next notice), B (one button: "Send all notices that are due") or C (automatic Reminders on a schedule) | **A**, with a "Select all ready" shortcut that gives most of B's speed |
| 2 | **Final Demands in a batch** | **No.** Each Final Demand is previewed and sent on its own (REQ-020). The batch skips them and says so |
| 3 | Households with a **payment waiting for approval** | **Skipped by default**, with a tick box "Include households with a payment waiting for approval" |
| 4 | Batch size | **Up to 50 households** (one page of the list). Sol Arch to confirm; larger means a background job with progress |
| 5 | Ship timing | **After the treasurer has sent single notices for one month** (EPIC-005 release slicing), so the letters are proven before they go out 50 at a time |

## Problem

At the collection rate in the mock-up's sample (about 51%), a large share of 623 households may be overdue each month. One preview and send per household (REQ-020) is about a minute each, so a hundred households is an afternoon. The treasurer is a volunteer with another job ([Treasurer](../product/PERSONAS.md#treasurer)).

The mock-up's bulk send (`bulkNotice`, line 1393) loops `sendNotice` in the browser with no re-check, no progress and no record of what was skipped.

**Is it worth building?** Yes, but small. All the rules are in REQ-020; this REQ only selects many households and reports the result. If REQ-020 slips, this waits; it is not a substitute.

## Options

### Option A: Tick households, send each its next notice (recommended)

- **How it works:** tick boxes on Delinquent accounts (REQ-018). "Select all ready" ticks every household on the page whose next notice can be sent now (deadline passed, not a Final Demand, no pending payment). "Send next notice to selected" opens a summary: how many of each notice type, and which households will be skipped and why. One sample letter per type can be opened. On confirm, the server sends each one separately and reports the result.
- **Cost:** cheap (backlog S), given REQ-020.
- **Honest downside:** the treasurer reads one sample per type, not every letter.

### Option B: "Send all notices that are due"

- **How it works:** one button for every eligible household across all pages.
- **Cost:** cheap to moderate (a background job for hundreds).
- **Honest downside:** no chance to leave out a household the office knows has a payment arrangement or a dispute.

### Option C: Automatic Reminders on a schedule

- **How it works:** a scheduled job sends a Reminder to every household on, say, the 5th day overdue. 1st Notice onwards stays manual.
- **Cost:** moderate.
- **Honest downside:** needs a board decision (SA-001 Q9) and trust in the letters. A good next step after a few months of A, not a first one.

### Recommendation

**Option A.** It keeps a person choosing who gets a letter, which matters for disputes and arrangements, and "Select all ready" gets close to one-button speed.

## Story

As a treasurer, I want to send each selected household its next notice in one action, so that the monthly follow-up takes minutes instead of an afternoon.

## Acceptance criteria (Option A)

```gherkin
Feature: Bulk notices

  Background:
    Given the treasurer is signed in on Delinquent accounts
    And every rule in REQ-020 applies to each household in a batch

  Scenario: Send to the selected households
    Given 12 delinquent households are ticked: 7 are due a Reminder, 4 a 1st Notice and 1 a 2nd Notice
    When the treasurer presses "Send next notice to selected"
    Then they see "Send 12 notices?" with "7 Reminders · 4 1st Notices · 1 2nd Notice"
    And each type has "View sample letter"
    When they press "Send 12 notices"
    Then the button reads "Sending… 0 of 12" and counts up
    And each household gets its own next notice with its own amount, periods, deadline and notice number
    And they see "12 notices sent. Email queued to 19 people. 2 households need printed letters." with "Download 2 letters"

  Scenario: Select all ready
    Given the page lists 50 delinquent households
    And 6 of them are waiting for a deadline, 3 are due a Final Demand and 2 have a payment waiting for approval
    When the treasurer presses "Select all ready"
    Then 39 households are ticked
    And the bar reads "39 selected"

  Scenario: Final Demands are not sent in a batch (decision 2)
    Given 10 ticked households, 2 of them due a Final Demand
    When the treasurer presses "Send next notice to selected"
    Then the summary reads "Send 8 notices?"
    And it lists "2 skipped: Final Demands are sent one at a time" with their lots

  Scenario: Households with a pending payment are skipped by default (decision 3)
    Given 10 ticked households, 1 of them with a payment waiting for approval
    When the treasurer opens the summary
    Then it lists "1 skipped: payment waiting for approval"
    When they tick "Include households with a payment waiting for approval"
    Then the summary reads "Send 10 notices?"

  Scenario: A household that can't take a notice yet can't be ticked
    Given Blk 3 Lot 2's next notice waits for a deadline of Dec 16, 2026
    Then its tick box is disabled with "2nd Notice after Dec 16"

  Scenario: A household paid while the batch was sending
    Given 12 ticked households and the treasurer confirmed the batch
    And a payment bringing Blk 6 Lot 9 to good standing is approved during the batch
    Then they see "11 notices sent. 1 skipped: Blk 6 Lot 9 is no longer delinquent."

  Scenario: Pressing Send twice sends one batch
    When the treasurer presses "Send 12 notices" twice quickly
    Then each household gets exactly one notice

  Scenario: Leaving the page mid-batch
    Given a batch of 40 is sending
    When the treasurer closes the browser tab after 15
    Then the server finishes all 40
    And Notice history shows all 40 when the treasurer comes back

  Scenario: Some sends fail
    Given a batch of 12 in which 2 households fail to send because of a server error
    Then they see "10 notices sent. 2 couldn't be sent: Blk 1 Lot 3, Blk 4 Lot 8. Nothing was recorded for them." with "Try these 2 again"

  Scenario: Nothing selected
    When the treasurer presses "Send next notice to selected" with nothing ticked
    Then they see "Select at least one account first."

  Scenario: More than one page
    Given 120 households are delinquent
    When the treasurer presses "Select all ready" on page 1
    Then only households on page 1 are ticked
    And the bar reads "39 selected on this page. Send these, then go to the next page."

  Scenario: Only the treasurer sees bulk sending
    Given an admin office staff member or a board member is signed in
    Then Delinquent accounts shows no tick boxes and no "Send next notice to selected"
    And their device's request to send a batch is refused
```

## Data changes

| Field | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Batch | `noticeBatches/{batchId}`: `createdBy`, `createdAt`, `householdIds`, `includePending`, `status` (`running` / `done`), `results` (`sent`, `skipped` with reason, `failed`) | `batchId` made by the web app when the summary opens; a second call with the same id returns the first batch | `sendNoticeBatch` function | Progress and result screen |
| Notice | `notices/{id}` as REQ-020, plus `batchId` | Each household in its own transaction | `sendNoticeBatch` (calls the same core as `sendNotice`) | As REQ-020 |

The batch function uses the same core as REQ-020's `sendNotice` so the rules can't drift. Final Demands are refused by the batch function itself, not only hidden in the summary.

## UX/UI notes

- **Accessibility:** tick boxes have labels ("Select Blk 3 Lot 2"); "Select all ready" is a button, not a header tick box with hidden meaning; progress is announced with `aria-live="polite"`.
- **Consistency:** reuses REQ-018's list and the mock-up's confirm dialog. Same notice type names as REQ-020.
- **Mobile-first:** tick boxes on cards at 375 px; the selection bar sticks to the bottom of the screen with the count and the send button.
- **States:** nothing ticked; n selected; summary with skips; sending with count; done with sent / skipped / failed; partial failure with retry.
- **Safe actions:** "Sending… n of m", disabled; batch id guards the server. Skips are listed before sending, not discovered afterwards.
- **Stable layout:** the selection bar is always present (reads "Select households to send notices" when empty) so the list doesn't jump when the first box is ticked.
- **Roles:** treasurer only, enforced by the function.

## Copy of record

| Where | Text |
|---|---|
| Buttons | Select all ready · Send next notice to selected · Clear selection |
| Selection bar | Select households to send notices · {n} selected · {n} selected on this page. Send these, then go to the next page. |
| Nothing selected | Select at least one account first. |
| Summary title | Send {n} notices? |
| Summary counts | {a} Reminders · {b} 1st Notices · {c} 2nd Notices |
| Sample | View sample letter |
| Skips | {n} skipped: Final Demands are sent one at a time · {n} skipped: payment waiting for approval · {n} skipped: {lot} is no longer delinquent |
| Include pending | Include households with a payment waiting for approval |
| Confirm button | Send {n} notices (in flight: Sending… {k} of {n}) |
| Done | {n} notices sent. Email queued to {m} people. {p} households need printed letters. · Download {p} letters |
| Partial failure | {n} notices sent. {f} couldn't be sent: {lots}. Nothing was recorded for them. · Try these {f} again |
| Disabled tick box | {next type} after {deadline} |

## Out of scope

- Final Demands in a batch (decision 2).
- Batches over 50 or across pages (decision 4).
- Automatic Reminders (Option C, SA-001 Q9).
- One combined PDF of all printed letters, if Sol Arch prefers one file per letter.

## Open questions

| Question | Who decides |
|---|---|
| Owner decisions, rows 1–5 | Owner |
| Automatic Reminders later (SA-001 Q9) | HOA board |

## Sol Arch review

*Sol Arch, 2026-11-29. Status: **approved by the owner, 2026-11-29** ("Approve, fix 2 first"), r2 with the two fixes applied: one receivables design shared by REQ-018 and REQ-025, and REQ-025 brought in line with REQ-020's worked-out notice sequence.* Baseline: `main` at `280f017` (worktree branch `docs/sa-review-046-s4`). There is no app code yet. Read: SA-001 Final r6 Flow 4, §11.2; the approved REQ-008 review (resumable worker with a lease and heartbeat, deterministic ids); REQ-013 (PDF trigger and sweep, signed URLs); my REQ-018, REQ-019 and REQ-020 reviews (same branch), which this REQ depends on; CS-4, 5, 8; L-002, L-006, L-007. Mock-up read: `bulkNotice` (`index.html` 1392–1393), which loops `sendNotice` in the browser inside a `confirmBox` with no re-check and no record of skips; the `selAll` tick box (805) and its handler (1481); the per-row tick boxes `.selHo` (806).

**Verdict: Supports Option A, with changes.** The batch should run as a **server-side worker that the page watches**, not as one long callable. That is what makes "close the tab and it still finishes" true. Each household still goes through REQ-020's single core, so the rules can't drift.

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: tick, then send each its next notice | Yes | Cheap (S) | **Agree**, at 1.25–2 days (see Size). The worker is the extra |
| B: "Send all notices that are due" | Yes | Cheap to moderate | Agree with the BA's downside. Technically it is A with a server-side selection, so it could follow cheaply if wanted |
| C: automatic Reminders | Yes | Moderate | Agree: later (SA-001 Q9). It would reuse this worker on a schedule |

#### Answers to the BA's points

1. **A queued background job with a progress document, not 50 sends inside one callable.**
   - A callable could do 50 transactions in time. At roughly 0.2–0.5 s each, that is 10–25 s, well inside the limits (2nd-gen HTTP functions up to 60 minutes, event-driven up to 540 s; [Functions quotas](https://firebase.google.com/docs/functions/quotas), fetched 2026-11-29). That is an estimate, to be measured.
   - But a callable is tied to the request. If the tab closes or the phone sleeps, "the server finishes all 40" isn't guaranteed, and the page can't show "Sending… k of n".
   - **Design:**
     1. `startNoticeBatch({batchId, householdIds, includePending})` checks the treasurer role and caps the batch at 50. It creates `noticeBatches/{batchId}` with one item per household (`pending`) and returns. A second call with the same `batchId` returns the existing batch (server guard). "Sending…" disables the button (client guard).
     2. `onDocumentCreated(noticeBatches/{batchId})`, retry on, runs the items **one after another**. Each goes through REQ-020's `sendNoticeCore` with `requestId = {batchId}_{householdId}`, `allowFinalDemand: false`, the batch's `includePending`, and the step the summary showed. Because the id is deterministic, a retried worker re-runs an item and gets the existing notice back. Nothing is sent twice.
     3. After each item, the worker writes the item's result (`sent` with the notice number, `skipped` with a reason, `failed`), the counters and a `heartbeatAt` to the batch document. The page listens to that one document. That gives "Sending… k of n", and it is the record of what was skipped.
     4. An hourly sweep restarts any batch `running` with a heartbeat older than 10 minutes, the same lease pattern as REQ-008's billing worker.
   - PDFs and emails follow each notice through REQ-020's trigger and REQ-019's lanes. 50 notices is about 65 emails in the `account` lane.
2. **"Download n letters": one merged PDF, made on demand.** `getBatchPrintPdf(batchId)` (treasurer and admin office) takes the batch's `print` notices whose `pdfStatus` is `ready`. It joins them with `pdf-lib` (`copyPages`, already a dependency), each letter starting on a new page in lot order, and returns a 15-minute signed URL. The file is temporary, under `tmp/batches/{batchId}.pdf`, with a Storage lifecycle rule deleting it after 1 day. It is never a stored record: the individual notices are the record. If some letters are still being made, it reads "{k} of {p} letters are still being prepared. Try again in a minute."
   - *Not a ZIP:* that adds a dependency (CS-7), and phones handle ZIP files badly.
   - *Not one link each:* the office would print 20 files one by one.
3. **Size:** 1.25–2 days (was 0.5–0.75 in REVIEW-sizing-reuse; BA S). See the end.

#### Data and functions for Dev

| Item | Design |
|---|---|
| `noticeBatches/{batchId}` | `createdBy`, `createdAt`, `includePending`, `status` (`running` / `done`), `heartbeatAt`, `items` (a map by household id: `{expectedType, result, reason, noticeId, noticeNo}`), `counts` `{sent, skipped, failed, emailQueued, print}`. 50 items fit well under 1 MiB |
| `startNoticeBatch` | Treasurer only. At most 50 ids, no duplicates. `batchId` made by the client when the summary opens. **Refuses Final Demands and (unless `includePending`) pending-payment households itself**, recording them as `skipped` with a reason, not only hiding them in the summary |
| Worker | One trigger with retry on, sequential, and a heartbeat. Each item is `sendNoticeCore` (REQ-020) in its own transaction. A household that paid mid-batch becomes `skipped: no longer delinquent`. A household already sent this step by another session or batch becomes `skipped: already sent` |
| Amount changed mid-batch | REQ-020 re-previews a single send when the amount changes. In a batch the treasurer saw only one sample per type, so the core sends with the **current** amount when the step is still the expected one, and records `amountChanged: true` on the item. See change 3 for the alternative |
| Sweep | Part of the hourly job that already sweeps notice PDFs (REQ-020) |
| Rules | `noticeBatches`: read by the treasurer (and admin office, for print). No client writes |
| Shared logic | "Select all ready" uses `notices.nextStep` and `aging.js` in the browser. The server re-decides every item |

#### Required changes (BA to apply)

1. **Data changes, Batch row:** write it as the worker design above: `startNoticeBatch` plus a trigger worker, the progress document and the sweep. Rename the function in the REQ from `sendNoticeBatch` to `startNoticeBatch`, so nobody builds a long callable.
2. **Out of scope, last bullet:** settled as one merged PDF made on demand (answer 2). Add the "still being prepared" state and copy.
3. **Owner decision to add: an amount that changes during a batch.** (a) Send with the current amount and flag the row "Amount changed since the summary" in the result (the letter is made from current figures, so it is correct). (b) Skip it with "Overdue amount changed. Send it on its own." **I recommend (a).** The letter states only true figures, and (b) would make a busy month's batch skip many rows for small partial payments. Add a scenario for whichever is chosen.
4. **Add scenario "Two batches overlap":** "Given Blk 6 Lot 9 is in a batch running on the treasurer's laptop, When a second batch with Blk 6 Lot 9 is started on her phone, Then Blk 6 Lot 9 gets one notice and the second batch lists it as 'skipped: already sent'."
5. **"Pressing Send twice sends one batch":** add "and one batch is recorded", which the `batchId` guarantees.
6. **"Some sends fail":** say that "Try these 2 again" starts a **new** batch with just those households. Nothing was recorded for them, so this is safe.
7. **Done message:** the print count means households that get printed letters because nobody linked has a verified email (REQ-019 change 5, REQ-020 change 2). "Download {p} letters" stays disabled until at least one letter is ready.
8. **Decision 5 (ship after a month of single notices):** a release and feature-flag question. Ship it behind `config/features.bulkNotices` (REQ-015's features document), so it can be switched on in production without a rebuild.

#### Risks not covered

- **Legal (see REQ-020 Risks).** A batch makes 50 letters from one sample per type. The board-approved texts, and the deadline counting rule in particular, must be settled before batches go out. A wrong template in a batch means 50 letters to withdraw one by one. *Consider a "withdraw batch" later. It isn't needed for R2 if the single-notice month (decision 5) is kept.*
- **Mail volume.** 50 notices is about 65 emails. On a free tier with a 100-a-day cap (REQ-019 answer 3), a batch plus the day's payment emails can use the whole day's allowance. The `account` lane keeps them ahead of bill emails, but not ahead of each other.
- **Contention.** The worker is sequential, so `counters/notice` sees one writer from the batch, plus any single sends, which Firestore retries. Fine at human pace.
- **Observability.** Alert on a batch `running` with a heartbeat older than 10 minutes after the sweep has tried, and on a batch with more than 20% `failed`.
- **SonarQube.** Run the worker loop over items with a per-item handler. No polling loop waits for PDFs: the merged-PDF call checks once and says "try again" (S2189).

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | `batchId` on the batch, `{batchId}_{householdId}` per notice, and the in-flight flag |
| Stale reference | Every item re-read in its own transaction. Skips recorded with reasons |
| Deletes | The temporary merged PDF only, by lifecycle rule. Nothing points at it |
| Field written and never read | `items` and `counts` are read by the progress and result screen. `amountChanged` is read by the result screen |
| Schema and rules as a pair | `noticeBatches`: no client writes. Deployed with the functions |
| Shared helper | `sendNoticeCore`, `notices.js` and `aging.js`. Run REQ-020's suite |
| Copy | "{n} notices sent" counts `sent` items only. "Email queued", not sent |
| Existing data | None |
| Identity | Batch id from the client. The server checks the caller owns it |
| Roles | Treasurer starts batches. Office reads batches for printing. Board none |
| Environments | `config/features.bulkNotices` per project |
| Secrets and PII | The merged PDF holds many households' debts: signed URL of 15 minutes, deleted within a day, never emailed |
| Network | Closing the tab doesn't stop the worker. The page re-attaches to the batch document on return |
| Scale and cost | 50 × about 15 operations is about 750 writes per batch. Negligible |
| Dependencies | None new (`pdf-lib` from REQ-013) |
| Observability | As above |

#### SA-001 follow-ups (recommended; I have not edited SA-001)

1. Flow 4: the bulk path is `startNoticeBatch` plus a trigger worker with a progress document, through the same per-household core as a single send.
2. §3 function list: add `startNoticeBatch`, the batch worker and `getBatchPrintPdf`.
3. §4.2: add `noticeBatches` and the temporary Storage path `tmp/batches/` with its 1-day lifecycle rule.

#### Size with mock-up reuse

**1.25–2 person-days with Claude Code** (was 0.5–0.75 in REVIEW-sizing-reuse.md, the BA's reading). The rise is the worker with progress, lease and sweep (needed for "close the tab and it still finishes") and the merged print PDF. REQ-020's core is counted there, not here.

- **Parts** (port UI · extend UI · new UI · back end · tests): 0 · 0.25–0.5 · 0 · 0.75–1 · 0.25–0.5
- **Reuses:** Extend: the tick boxes and the `selAll` box in `aColl()` at `index.html` 805–806 (with `selAll` handler 1481), and the `bulkNotice` confirm at 1392–1393 (its `confirmBox` with the per-household list becomes the summary with counts, skips and samples), plus "Select all ready", disabled tick boxes, the sticky bar, progress and result with retry (`req-018-027-mockup.html` 395–401). Sample letters reuse REQ-020's preview. Back end: `startNoticeBatch`, worker, sweep, `getBatchPrintPdf`. Not reused: `bulkNotice`'s browser loop over `sendNotice` (L-002).

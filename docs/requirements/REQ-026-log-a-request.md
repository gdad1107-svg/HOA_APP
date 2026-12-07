# REQ-026: Log a request or complaint

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-008 Requests and complaints](../epics/EPIC-008-requests-and-complaints.md) |
| Backlog story | [26 Log a request or complaint](../backlog/BACKLOG.md#26-log-a-request-or-complaint) |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 26A–26F of the R2 collect-and-account mockup. Repo copy: [req-018-027-mockup.html](../mockups/req-018-027-mockup.html). Not yet published as an artifact (main session to publish and put the link here) |
| Architecture | SA-001 §3 (filing a request is a client write checked by rules; `T-nnn` numbers by function or trigger), §4.2 (`tickets` + `tickets/{id}/updates`, Storage `tickets/{ticketId}/{file}`), §4.4 item 6 (images in Storage), §7 (resize on device), Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-001 (sign-in), REQ-004 (household link), REQ-011 (notifications). Ships with REQ-027 |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft |

## Owner decisions

Not yet approved. The right-hand column is the BA's recommendation; the owner decides.

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (homeowners file in the portal; the office can also log one for a household that called or walked in), B (a dedicated HOA email inbox) or C (portal form for homeowners only) | **A.** Logging on behalf is about +0.5 day and is what gets every request into one list, including from residents who never use the portal |
| 2 | **Anonymous complaints** (EPIC-008 open question) | **Not in R2.** The office needs to follow up. Instead: the filer's name and lot are never shown to any other household, and the portal never contacts the household complained about |
| 3 | **Billing** requests | **Also shown to the treasurer**, since the admin office can't see payments (REQ-002 decision 3) |
| 4 | Photos per request | **Up to 3**, optional. The mock-up allows 1; a drainage or road problem usually needs a close-up and a wide shot |
| 5 | Withdraw a request | **Yes, while it is Open** (not yet picked up), with an optional reason |
| 6 | Emergency notice on the form | **Yes:** "For emergencies, call the guardhouse at {number}." The portal is not watched round the clock. Needs the number from the admin office |

## Problem

Maintenance problems, security concerns and neighbour complaints arrive by text, chat and in person, with no single list, and residents ask for updates the office has already given ([Admin office staff](../product/PERSONAS.md#admin-office-staff)). Homeowners don't know whether anyone saw their report ([Homeowner](../product/PERSONAS.md#homeowner)).

The mock-up's form (`FORMS.ticket`, line 1454) takes a category, subject, details and one photo stored as base64 inside the data, which SA-001 §4.4 item 6 rules out. It numbers requests from a counter in the browser, so two homeowners filing at once could get the same number.

## Options

### Option A: Portal form for homeowners, plus office logging on behalf (recommended)

- **How it works:** Requests → "New request". Category, subject, details (where, what, since when), up to 3 photos. On submit the homeowner sees the number (T-105), status "Open" and a timeline. The admin office's Requests page gets a badge. The office can also press "Log a request for a household" when someone phones or walks in; the household then sees it in the portal like any other.
- **Where it lives:** homeowner navigation, Requests (the mock-up's "Requests"); staff navigation, Requests & Complaints.
- **Cost:** cheap (backlog S), plus about 0.5 day for logging on behalf.
- **Excludes:** nothing by device; built for a phone.
- **Honest downside:** residents used to texting the office need a nudge to use it; the office will keep getting texts for a while, and logging them on behalf is what keeps the list complete.

### Option B: A dedicated HOA email inbox

- **How it works:** "Email requests@…". The office works from the inbox.
- **Cost:** none in the portal.
- **Honest downside:** no status the homeowner can see, no count for the board, and a shared inbox full of residents' photos and complaints about neighbours.

### Option C: Portal form for homeowners only

- **How it works:** Option A without logging on behalf.
- **Cost:** cheap.
- **Honest downside:** phoned-in and walk-in requests stay on paper, so the list never shows the whole picture.

### Recommendation

**Option A.** It gives homeowners a visible number and status, and the office one list.

## Story

As a homeowner, I want to report a maintenance, security or neighbour problem with a photo, so that the admin office has it in writing and I can follow its progress.

## Acceptance criteria (Option A)

```gherkin
Feature: Logging a request

  Background:
    Given the categories are Maintenance, Security, Noise / Neighbor, Garbage, Billing, Others

  Scenario: Submit a request
    Given Bea Santos of Blk 6 Lot 9 is signed in
    When she submits "Clogged drainage on Acacia St." under Maintenance with the details "Water pools in front of Blk 6 Lot 9 to Lot 12 since Monday" and one photo
    Then the button reads "Submitting…" and is disabled until it finishes
    And she sees "Request T-105 submitted. The admin office will reply here."
    And it appears under My requests as T-105 "Open"
    And its timeline reads "Request submitted." with today's date
    And the admin office's Requests & Complaints badge goes up by 1

  Scenario: Details are required
    When Bea submits without details
    Then "Describe what happened, where, and since when" shows under Details
    And the subject and photo she added are kept

  Scenario: A subject is required
    When Bea submits without a subject
    Then "Give your request a short title" shows under Subject

  Scenario: A large photo
    When Bea attaches a 9 MB photo
    Then it is resized on her phone before upload
    And the request is saved with the photo

  Scenario: Up to 3 photos (decision 4)
    Given Bea has attached 3 photos
    Then "Add photo" is disabled with "Up to 3 photos"

  Scenario: A file that isn't a photo
    When Bea attaches a PDF
    Then she sees "Attach a photo (JPG or PNG)."
    And nothing is uploaded

  Scenario: The upload fails
    Given the network drops while the photo uploads
    Then Bea sees "Your request wasn't sent. Check your connection and try again."
    And the category, subject, details and photos are kept
    And no request is saved

  Scenario: Pressing Submit twice files once
    When Bea presses "Submit request" twice quickly
    Then exactly one request is filed

  Scenario: Two households file at the same moment
    When Bea and another homeowner submit requests at the same moment
    Then each gets a different number

  Scenario: The emergency line (decision 6)
    When Bea opens "New request"
    Then she sees "For emergencies, call the guardhouse at {number}. Requests are read during office hours."
    And when she picks Security the same message is shown above the Subject field

  Scenario: Neighbour complaints stay private (decision 2)
    Given Bea filed T-106 under Noise / Neighbor about Blk 6 Lot 11
    When anyone signed in for Blk 6 Lot 11 uses the portal
    Then they see nothing about T-106
    And their device's request for T-106 is refused

  Scenario: Everyone in the household sees its requests
    Given Bea and Marco Santos are both linked to Blk 6 Lot 9
    When Marco opens Requests
    Then he sees T-105 with its timeline

  Scenario: Withdraw an open request (decision 5)
    Given T-105 is Open and nobody has replied
    When Bea presses "Withdraw", enters "Fixed by the city crew" and confirms
    Then T-105 shows "Withdrawn" and its timeline reads "Withdrawn by Bea Santos: Fixed by the city crew"
    And it leaves the admin office's Open list

  Scenario: A request already in progress can't be withdrawn
    Given T-105 is In Progress
    Then there is no "Withdraw" button
    And Bea can add a comment instead (REQ-027)

  Scenario: The office logs a request on behalf of a household (decision 1)
    Given an admin office staff member is signed in
    When they press "Log a request for a household", choose Blk 2 Lot 7, and submit "Streetlight out on Narra St." under Maintenance with "Reported by phone"
    Then T-107 is listed with "Logged by the admin office · Reported by phone"
    And the people linked to Blk 2 Lot 7 see T-107 under My requests

  Scenario: Billing requests reach the treasurer (decision 3)
    Given Bea files T-108 under Billing
    When the treasurer opens Requests & Complaints
    Then T-108 is listed for them

  Scenario: No requests yet
    Given Bea's household has filed nothing
    Then My requests reads "No requests yet. Report a problem and follow its progress here." with "New request"

  Scenario: Too many requests in a day
    Given Blk 6 Lot 9 has filed 10 requests today
    When Bea submits another
    Then she sees "Your household has sent 10 requests today. Please call the admin office if this can't wait."

  Scenario: Readable on a phone
    Given a screen 375 px wide
    Then the form is one column with "Submit request" at the bottom
    And My requests shows each request as a card with number, subject, status and last update
    And the page does not scroll sideways

  Scenario: A person not linked to a household can't file
    Given a signed-in person with no household link (REQ-004)
    When they open the New request address directly
    Then they see the "ask the admin office for your invite code" screen
    And their device's request to create a request is refused
```

## Data changes

| Field | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Request | `tickets/{id}`: `number` (T-105), `householdId`, `category`, `subject` (≤ 80), `details` (≤ 2,000), `photoPaths` (≤ 3), `status` (`Open` / `In Progress` / `Resolved` / `Withdrawn`), `assignee`, `filedBy` (uid), `loggedByStaff` (uid or null), `channel` (`portal` / `phone` / `walk-in`), `createdAt`, `updatedAt`, `lastStaffReplyAt` | Created only in status `Open`; homeowners can't set status past `Open` except `Withdrawn` while `Open`; fields from a closed list (SA-001 §8.1) | Household member (rules) or staff on behalf | That household, admin office; Billing also treasurer |
| Request number | `counters/ticket` | Sequential, unique | Function (callable or trigger, Sol Arch) | Everyone who sees the request |
| Timeline entry | `tickets/{id}/updates/{id}`: `at`, `by` (uid), `byRole`, `text`, `visibility` (REQ-027) | Append-only | Filer, household members, staff | As above |
| Photos | Storage `tickets/{ticketId}/{file}` | Images only, resized on device to about 1000 px, ≤ 5 MB each, up to 3 | Filer or staff | Filer's household, admin office (and treasurer for Billing) |
| Daily limit | per household per day, 10 (Sol Arch to choose where) | Refuse the 11th | Function or rules | — |
| Emergency number | settings `guardhouseNumber` | Shown on the form | Admin office, in Settings | Form |

**BA note for Sol Arch.** The homeowner should see "T-105" straight after submitting. A trigger assigns the number after the write, so the screen would briefly show no number. A callable `fileRequest` that takes the number and creates the request in one transaction avoids that, and also carries the daily limit and the double-submit guard. Sol Arch to choose.

## UX/UI notes

- **Accessibility:** labelled fields; the category is a set of large radio buttons (not a small select) on phones; photo thumbnails have alt text "Photo 1 of 2" and a labelled remove button; errors announced.
- **Consistency:** reuses the mock-up's form, `details.tk` request cards, `.timeline` and pills (**Open** warn, **In Progress** info, **Resolved** ok; **Withdrawn** muted). Term **Request** from the glossary; "complaint" only in the page title "Requests & Complaints".
- **Mobile-first:** one column at 375 px; "Add photo" opens the camera with a choose-file fallback; Submit at the bottom within thumb reach.
- **States:** empty list; loading skeleton; submitting; submitted (with number); upload failure keeps the form; daily limit reached.
- **Forms:** inline validation on blur; the details field shows a hint "Where, what, and since when"; nothing typed is lost on an error; the form is a page, not a modal, so a stray tap can't close it.
- **Safe actions:** "Submitting…" disables the button; server guard (decision in the note above). Withdraw is confirmed and recorded on the timeline.
- **Stable layout:** the Security emergency message area is reserved so the form doesn't jump when the category changes.
- **Roles:** household members see their household's requests; admin office sees all; treasurer sees Billing; board and guards see none in R2. Rules enforce it.
- **Privacy (RA 10173):** neighbour complaints name or describe other households. Only the filer's household and the office (and treasurer for Billing) can read a request. Photos may show neighbours' property or people; the form says "Photos are seen only by your household and the admin office."

## Copy of record

| Where | Text |
|---|---|
| Page and button | My requests · New request |
| Form heading | Report a problem |
| Emergency | For emergencies, call the guardhouse at {number}. Requests are read during office hours. |
| Fields | Category · Subject · Details · Photos (optional) |
| Details hint | Where, what, and since when |
| Photo hint | Up to 3 photos. Photos are seen only by your household and the admin office. |
| Submit | Submit request (in flight: Submitting…) |
| Submitted | Request {T-105} submitted. The admin office will reply here. |
| Errors | Give your request a short title · Describe what happened, where, and since when · Choose a category · Attach a photo (JPG or PNG). · Up to 3 photos |
| Upload failed | Your request wasn't sent. Check your connection and try again. |
| Daily limit | Your household has sent 10 requests today. Please call the admin office if this can't wait. |
| First timeline entry | Request submitted. |
| Withdraw | Withdraw {T-105}? The admin office will see that you withdrew it. · Reason (optional) · Withdraw request |
| Withdrawn timeline | Withdrawn by {name}: {reason} |
| On behalf | Log a request for a household · Household · How it was reported: Phone · Walk-in |
| On behalf label | Logged by the admin office · Reported by {phone / walk-in} |
| Empty | No requests yet. Report a problem and follow its progress here. |
| Status pills | Open · In Progress · Resolved · Withdrawn |

## Out of scope

- Anonymous complaints (decision 2).
- Video attachments.
- Automatic routing to outside contractors and service-level timers (EPIC-008).
- Guard or board access to requests.
- Assigning, updating and resolving (REQ-027).

## Open questions

| Question | Who decides |
|---|---|
| Owner decisions, rows 1–6 | Owner |
| Are the six categories right? | Admin office (EPIC-008) |
| The guardhouse number and office hours to show | Admin office |
| Anonymous complaints later? | HOA board |
| How long are resolved requests and their photos kept? | Admin office, with the DPO |

## Sol Arch review

*Sol Arch, 2026-11-29. Status: **approved by the owner, 2026-11-29** ("Approve, fix 2 first"), r2 with the two fixes applied: one receivables design shared by REQ-018 and REQ-025, and REQ-025 brought in line with REQ-020's worked-out notice sequence.* Reviewed against SA-001 r6 (Final): §3 (filing a request is a client write; `T-nnn` by function or trigger), §4.2 (`tickets` + `updates`, `counters/ticket`, Storage `tickets/{ticketId}/{file}`), §4.4 item 6, §7 (resize on device), §8.1, §8.2, R-16. Also ADR-001 to ADR-005, CODING-STANDARDS (CS) 3, 4, 5, 8, 10, 12, 14 and 15, LEARNINGS L-002, L-004 and L-006, the approved REQ-002, REQ-004, REQ-006, REQ-010 (decision 3), REQ-011 and REQ-015 with their reviews, and the draft REQ-027, reviewed with this one. Baseline: `main` at `280f017`, read in the worktree on branch `docs/sa-review-046-s4`. The app has no code yet. The only code read is the mock-up: `oReq()` `index.html` 693–709, `FORMS.ticket` 1454–1456, `TIX_CATS` 376, `readImage()` 411, `S.seq.ticket` 528, the sample tickets 509–512, the homeowner tile 587 and 596, the nav badge 562–563, and the BA's screens 26A–26F (`req-018-027-mockup.html` 442–452).

**Verdict: Supports Option A, with changes.** Filing should be a callable function, not a client write, so the number shows at once and the daily limit and double-press guard live in one transaction. My changes:
- `fileRequest` replaces SA-001 §3's "client write checked by rules" for filing
- photos are uploaded first to a path that carries the household, so Storage rules can check who uploads them
- the treasurer and Billing requests conflict with approved REQ-002 ("everything an admin has"), so the owner must choose
- a new owner after a sale would see the previous owner's complaints about neighbours (R-16), so the owner must choose
- the homeowner dashboard's "Open requests" tile (REQ-015) is in scope here and isn't listed

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: portal form plus office logging for a household | Yes | Cheap (S) + 0.5 day | **Agree with A.** Logging for a household is the same function with a staff branch, so +0.25–0.5 day is right. The whole is not S: see Size. |
| B: a shared HOA email inbox | Yes | None in the portal | Agree with the BA's downside, and add one: neighbours' photos and complaints in a shared mailbox, with no access control, retention or log, is harder to defend under RA 10173 than the portal. |
| C: portal form, homeowners only | Yes | Cheap | Agree. It saves only the staff branch, about 0.25–0.5 day. |

#### Answers to the BA's points

1. **A callable `fileRequest`, not a client write plus trigger.** The trigger saves nothing: it still needs a transaction for the number, and the screen would show the request with no number until the trigger ran. One callable gives:
   - the number in the reply, so "Request T-105 submitted" is true when shown (CS-12)
   - the daily limit in the same transaction (answer 3)
   - the second guard (CS-5): the client makes the request's id before the first upload (`doc(collection(db, 'tickets')).id`) and sends it. If `tickets/{id}` already exists and was filed by the caller, the function returns its number and writes nothing. A double press, or a retry after a dropped connection, files once.

   **The flow:**
   1. The browser resizes each photo (the mock-up's `readImage()` 411 approach: 1,000 px, JPEG 0.72) and uploads it to `tickets/{householdId}/{ticketId}/{n}.jpg`. Re-drawing on a canvas also removes the photo's hidden location data. Upload the canvas result, never the original file.
   2. The browser calls `fileRequest({ticketId, householdId, category, subject, details, photoCount, channel})`.
   3. The function checks that the files exist and are images (Admin SDK, before the transaction; Storage isn't transactional), then runs one transaction, in this order:
      1. The caller is a member of the household (`members/{hh}_{uid}`, L-004), or holds the admin role for "Log a request for a household". The household is active.
      2. `tickets/{ticketId}` exists and was filed by the caller: return its number. It exists and wasn't: refuse.
      3. The household has filed fewer than 10 today (answer 3). Staff logging doesn't count.
      4. Read `counters/ticket`, take the next number, and write it back.
      5. Create `tickets/{ticketId}` and the first timeline entry, `tickets/{ticketId}/updates/{ticketId}_filed`, and the activity log entry.
      6. For logging on behalf, write one notification per linked person (REQ-011 id `ticket_logged_{ticketId}_{uid}`): "The admin office logged {T-107} for your household."
   4. If the upload or the call fails, the form keeps everything ("The upload fails" scenario). Files from a call that never succeeded are deleted by the daily job after 24 hours (answer below).

   **Numbers:** `number` is the text "T-105" and `seq` the integer 105. Lists sort by `seq`, never by the text, because "T-1000" sorts before "T-999" as text. The counter is one document per project, which is fine at human pace (SA-001 Flow 1). Numbers need not be gap-free, unlike receipts, but the transaction makes them unique.

2. **The treasurer reading Billing requests only: feasible, but it conflicts with approved REQ-002.** REQ-002's role table gives the treasurer "everything an admin has", which includes all Requests & Complaints. This REQ's decision 3, and REQ-027, give the treasurer Billing requests only. Both are buildable:
   - **(a) Billing only (recommended):** less personal data seen by an elected resident, which fits proportionality under RA 10173 (requester and DPO to confirm). Rules for `tickets/{id}`: read if `isMember(resource.data.householdId)`, or `hasRole('admin')`, or `hasRole('treasurer') && resource.data.category == 'Billing'`. The treasurer's list and count queries must include `category == 'Billing'`, or rules refuse the whole query. That is safe (it fails closed) but must be tested. The `updates` and photo rules read the parent request once per request to check its category. REQ-002 then needs a note: "except Requests & Complaints: Billing only".
   - **(b) All requests:** simpler rules (`isStaff()` for admin or treasurer), and REQ-002 stays as it is.

   Either way, if staff change a request's category, the treasurer gains or loses it. REQ-027 doesn't let staff change the category, and I recommend it stays that way in R2.

3. **The daily limit lives in the `fileRequest` transaction**, in a document per household per day: `requestDaily/{householdId}_{YYYY-MM-DD}` (Manila date), `{count}`. One read and one write, exact under parallel calls, and no index needed. Old documents are deleted by the daily job, or by a Firestore TTL (time-to-live) policy on an `expireAt` field. How soon TTL deletes after expiry is **Uncertain** (not checked); the daily job is the safe default. The limit (10) goes in `config/settings`, not in code.

4. **Size: about 3.25–4 days, not S + 0.5.** See Size. Most of it is the function, two sets of rules and their tests, which the old size didn't count.

#### Data and functions for Dev

| | |
|---|---|
| `tickets/{ticketId}` (random id) | `number`, `seq`, `householdId`, `lotLabel` (copied, for staff lists), `category` (from `TIX_CATS`), `subject` (≤ 80), `details` (≤ 2,000), `photoPaths` (0–3), `status` (`Open`), `assignee` (null), `filedBy` (uid, or the staff uid when logged for a household), `filedByName` (copied, for the household's timeline), `loggedByStaff` (bool), `channel` (`portal` / `phone` / `walk-in`), `createdAt`, `updatedAt`, `awaitingReplySince` (= `createdAt`), `firstStaffReplyAt` (null), `officeAttention` (true), `filerLinked` (true), `searchTokens` (lower-case words of the subject). Fields REQ-027 adds are in its review |
| `tickets/{id}/updates/{entryId}` | The first entry, `kind: filed`, "Request submitted." (REQ-027 owns the rest) |
| `counters/ticket` | `{next}`. Function only |
| `requestDaily/{hh}_{date}` | `{count, expireAt}`. Function only |
| Storage `tickets/{householdId}/{ticketId}/{n}.jpg` | **Write:** the caller is a member of `householdId` (`firestore.exists()` on the `members` document) or holds the admin role; `n` is 0, 1 or 2; content type `image/jpeg` or `image/png`; ≤ 1 MB (resized photos are about 150 KB, SA-001 §7); and only while `tickets/{ticketId}` does not yet exist. After filing, nobody can add or replace a photo. **Read:** members of that household, admin, and the treasurer for Billing (decision in answer 2). Each `firestore.get()` or `firestore.exists()` in Storage rules is billed as a Firestore read |
| Rules, `tickets/**` | Read as in answer 2, plus the R-16 rule below. **No client writes at all**: filing, withdraw, comments and replies all go through functions (REQ-027 review) |
| Indexes | (`householdId`, `filerLinked`, `seq` desc) for My requests; (`status`, `seq`) and (`category`, `status`, `seq`) for staff lists; (`awaitingReplySince`) and (`category`, `awaitingReplySince`) for REQ-025 |
| Daily job | Delete `requestDaily` older than 2 days, and photo files older than 24 hours whose request doesn't exist |
| Activity log | `request.filed` with the request number only, no lot (see Risks) |
| Settings | `guardhouseNumber`, office hours text and `dailyRequestLimit` in `config/settings`, admin-writable (REQ-002: non-financial settings) |

**Withdraw (decision 5)** is the `withdraw` action of REQ-027's `updateRequest`, not a client write. It refuses if the status is no longer `Open` ("The office has started on {T-105}. Add a comment instead."), so a withdraw and a staff update at the same moment can't both land.

#### Required changes (BA to apply)

1. **Data changes, Request number row:** "Function (callable or trigger, Sol Arch)" becomes **callable `fileRequest`**, with the client-made request id as the double-press guard. Add `seq`.
2. **Data changes, Photos row:** path `tickets/{householdId}/{ticketId}/{n}.jpg`; ≤ 1 MB after resizing (5 MB is the upload size before resizing); no photos added after filing.
3. **Decision 3 conflicts with approved REQ-002.** Add an owner decision with the two choices in answer 2, and say which document changes.
4. **Add a privacy-after-sale decision (SA-001 R-16).** Requests stay with the household, so after a sale the new owner would see the previous owner's requests, including complaints that describe neighbours. Choices:
   - (a) the household sees all its requests, forever
   - (b) **recommended:** requests filed by a person who is no longer linked are hidden from the household and stay visible to staff. A trigger on the `members` delete (the one REQ-011 already has) sets `filerLinked: false` on that person's requests. Requests logged by the office are hidden when the household's last member is removed. Household queries filter on `filerLinked == true`, which keeps "Everyone in the household sees its requests" true for co-owners.
   - (c) members see only requests filed after their own link date. This breaks the Marco scenario when Marco is linked later.

   Same shape as approved REQ-010 decision 3. The DPO to confirm.
5. **Add the homeowner dashboard tile to scope.** REQ-015 shows an "Open requests" tile once `config/features.requests` is on (REQ-015 line 209; mock-up tile 596). It needs a `count()` of the household's `Open` and `In Progress` requests. Add a scenario, or move it to REQ-027.
6. **"The admin office's badge goes up by 1":** say it is a count of requests with `officeAttention == true`, read when the page loads or refreshes, not pushed live. REQ-011 counts unread notifications with a bounded listener; the same pattern (limit 10, "9+") works here if the owner wants it live.
7. **A person not linked:** add "a member removed while the form is open is refused on submit, and the form is kept" (L-004).
8. **Gap:** may staff log a request for a deactivated household? I recommend no ("This household is deactivated").
9. **Gap, Withdraw:** decision 5 says "while it is Open", but the scenario says "Open and nobody has replied". Say which. I recommend: while `Open`, even after a reply.
10. **Copy:** the photo hint "seen only by your household and the admin office" must add "and the treasurer, for billing requests" under answer 2 (a). Under decision (b) of change 4, "your household" is the people linked now.

#### Risks not covered

- **Complaints about a staff member's own household.** An office staff member who lives in the subdivision can read a complaint about their own lot. Rules can't tell a complaint "about" a lot from its free text. Process, not code: the admin office and board decide who handles those. Recorded here so it isn't assumed solved.
- **Photos of people and neighbours' property** (RA 10173). Controls: Storage rules as above; the app shows photos with the SDK's `getBlob()`, which checks rules each time. **Never `getDownloadURL()`**: that link works for anyone who has it, until it is revoked. Retention of resolved requests and photos is still open (Open questions: admin office with the DPO).
- **The activity log would reveal who complained.** REQ-006 shows the lot on each entry, and the board reads the log. Request entries carry the request number and action only, with no `householdId`, so the board never sees "Blk 6 Lot 9 filed a Noise / Neighbor request".
- **Orphan photos** from failed calls hold personal data until the daily job deletes them (24 hours). Add the job to the "job not run in 26 hours" alert (SA-001 §8.3).
- **Function cold start.** The first call after idle may take a few seconds (not measured). "Submitting…" covers it. Don't pay for a warm instance unless the pilot shows complaints.
- **Spam inside the limit.** 10 a day per household, plus App Check (SA-001 §8.3), is enough for R2.
- **SonarQube.** `fileRequest` as small steps (`assertCanFile`, `resolveRepeat`, `takeDailySlot`, `takeNumber`, `buildTicket`), each ≤ 15. Validation (lengths, category from `TIX_CATS`) is a pure module in `shared/domain/tickets.js`, shared with the form. No regex on the free text. The mock-up renders subject and details through `esc()` into `innerHTML` (`oReq()` 698–699). The real app uses `lit-html` bindings (CS-10).

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | In-flight flag, plus the client-made request id checked in the transaction |
| Stale reference | Membership and the household's active flag are re-read in the transaction |
| Deletes | Requests are never deleted; Withdrawn is a status. Photo files are deleted only when orphaned |
| Field written and never read | `channel` and `loggedByStaff`: the "Logged by the admin office" label. `lotLabel`: staff lists. `searchTokens`: REQ-027 search. `filedByName`: the household's timeline. `firstStaffReplyAt`: story 35 report and the EPIC-008 target |
| Schema and rules as a pair | Rules deny all client writes to `tickets/**`, `counters`, `requestDaily`. Storage rules before the screen |
| Shared helper | The upload-with-resize helper from REQ-010. Run REQ-010's upload tests |
| Copy | "submitted" is shown only after `fileRequest` returns the number |
| Existing data | None. The mock-up's sample requests are not imported. Paper requests from before go-live stay on paper (say so in Out of scope) |
| Identity | Random document id; the unique number comes from the counter |
| Roles | Members of the household; admin; treasurer per answer 2. Board and guards refused by rules (REQ-027 scenario) |
| Environments | Counter, guardhouse number and limit per project. Gentri Heights' number differs from the generic one |
| Secrets and PII | Logs carry the request id only, never subject, details or photo paths (CS-14) |
| Network | Upload first, then the call; the form is kept on any failure |
| Scale and cost | A few reads and writes per request. Photos about 150 KB each |
| Dependencies | None new |
| Observability | `fileRequest` error rate; orphan-photo job; requests waiting for a reply (REQ-025) |

#### SA-001 follow-ups (recommended; SA-001 is not edited here)

1. **§3, operations table:** move "File request or complaint" and "add a ticket reply" from "Client write, checked by rules" to **Function** (`fileRequest`, `updateRequest`). Reason: a number in the reply, the daily limit, notifications and audit in one transaction.
2. **§4.2, Storage paths:** `tickets/{ticketId}/{file}` becomes `tickets/{householdId}/{ticketId}/{n}.jpg`, written by a member or admin before filing only, read by the household, admin, and the treasurer for Billing.
3. **§4.2, collections:** add `requestDaily`, and list the ticket fields above.
4. **R-16:** add requests to the records a new owner could see, with the `filerLinked` mitigation (change 4).
5. **§12:** S4's total moves by the size change below.

#### Size with mock-up reuse (2026-11-29)

**3.25–4 person-days with Claude Code** (was 0.75–1.25 in REVIEW-sizing-reuse.md). Why it went up: the old size had 0.25–0.5 day of back end. `fileRequest` with its ordered checks, two sets of rules (Firestore and Storage, with the neighbour, treasurer and sale cases), the orphan-photo job and the concurrency tests are about 2.25–2.75 days together. The UI is mostly ported.

- **Parts** (port UI · extend UI · new UI · back end · tests): 0.25 · 0.5 · 0.25–0.5 · 1.5–2 · 0.75
- **Reuses:** Port: `oReq()` 693–709 (My requests cards with `details.tk` 698 and `.timeline` 699, and the form 702–708), `TIX_CATS` 376, the `details.tk` CSS 211–214, the "Open requests" tile in `oDash()` 596, the resize approach of `readImage()` 411 (moved into the shared upload helper). Extend: up to 3 photos with thumbnails and remove, field errors, the emergency line and Security message, submitting and failure states, the daily-limit message, the empty state, the withdraw dialog (`confirmBox()` 989), phone layout (26A–26C, 26E). New: "Log a request for a household" with a household picker (drawn in 26D; the picker reuses REQ-003's household search), and the guardhouse number and limit in Settings. Back end: `fileRequest`, rules, Storage rules, indexes, daily job. At no cost: the upload-with-resize helper (REQ-010), notifications (REQ-011), the audit helper (REQ-006), the shell and ui kit (REQ-002). The `withdraw` action is counted in REQ-027.

**Could not verify:** how soon a Firestore TTL policy deletes expired documents, and the cold-start time of a callable in `asia-southeast1`. The design doesn't depend on either.

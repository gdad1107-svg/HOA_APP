# REQ-019: Email for key events

| | |
|---|---|
| Raised by | Owner: "BA - can you continue writing the rest of the requirements" (2026-11-28) |
| Epic | [EPIC-004 Announcements and notifications](../epics/EPIC-004-announcements-and-notifications.md) |
| Backlog story | [19 Email for key events](../backlog/BACKLOG.md#19-email-for-key-events) *(not in mock-up)* |
| Status | **Draft for owner review**. Sol Arch review not yet done. |
| Mockup | Screens 19A–19E of the R2 collect-and-account mockup. Repo copy: [req-018-027-mockup.html](../mockups/req-018-027-mockup.html). Not yet published as an artifact (main session to publish and put the link here) |
| Architecture | ADR-002 r3 (own mail function, `mail` queue, queued / sent / failed, provider bounce events), SA-001 §5 (email provider, SPF/DKIM/DMARC), §8.2 (no personal data in email subjects), §11.1 R-5 and R-12, Draft on branch `docs/sa-001-architecture` |
| Depends on | REQ-004 step 2 (mail function and bounce events), REQ-011 (in-app notifications), REQ-012 (payment decisions), REQ-013 (receipt PDF) |
| Author / date | Business Analyst, 2026-11-28 |
| Revision | r1, 2026-11-28: first draft |

## Owner decisions

Not yet approved. The right-hand column is the BA's recommendation; the owner decides.

| # | Decision | Recommended |
|---|---|---|
| 1 | Option A (an email per event), B (a weekly digest) or C (no email; in-app plus printed letters) | **A** |
| 2 | Who gets the email: each **linked person** (their sign-in email) or the **contact email on file** (REQ-003) | **Each linked person.** After a sale the contact email may still be the previous owner's, and only linked people can open the portal to act on it. Households with nobody linked get printed letters (REQ-020) |
| 3 | Add a monthly **"Your {period} bill"** email after each billing run? About 623 emails a month | **Yes, as the one category a homeowner can turn off.** It is the email most likely to raise collections. About +0.5 day. Sol Arch to check the count against the chosen provider's free tier |
| 4 | Announcement emails (the backlog's draft scenario mentions them) | **Not in R2.** EPIC-004 scopes email to payment decisions, notices and records. 623 emails per announcement is the fastest way into spam folders. Revisit after R2 |
| 5 | Notice emails: the letter as a **PDF attachment**, or a **"View the letter" link** that needs sign-in | **Link.** The body states the notice type, deadline and amount so the homeowner can act; the letter stays in the portal. An attachment puts a second copy of the debt and name in every mailbox it is forwarded to |
| 6 | Which events can a homeowner turn off | **Only the bill email (row 3).** Payment decisions and notices are about the household's own account and always send |

## Problem

Homeowners open the portal once or twice a month ([Homeowner](../product/PERSONAS.md#homeowner)). A rejected payment ("the reference number doesn't match") or a 1st Notice with a 15-day deadline sits unseen in the bell until they next sign in, and the deadline may pass. ADR-002 already chose the mail function and provider pattern, and REQ-004 step 2 builds it for invitations, so this REQ adds events to an existing pipe rather than building one.

What the app can and can't promise (ADR-002, SA-001 R-12): it knows an email was **queued**, then **sent** (handed to the provider) or **failed** (refused at hand-off), and later whether it **bounced** (provider event, REQ-004 decision 3). It never knows an email was read or arrived in an inbox rather than spam. No screen says "delivered".

## Options

### Option A: One email per event, alongside the in-app notification (recommended)

- **How it works:** when a payment is approved, a payment is rejected, a notice is sent, or (R3) a record request is ready, each linked person in the household gets an email as well as the bell notification. The email says what happened and has one button into the portal. Staff see each email's status where the event lives (payment, notice). A bounced address shows on the household so the office can fix it.
- **Cost:** moderate (backlog M). Templates, event hooks, a "Notifications" settings card for the homeowner, and per-person bounce display. Less if REQ-004 step 2 is already built (about 2–3 days); about 1.5 days more if it isn't.
- **Excludes:** households with no linked person (no email address the portal trusts).
- **Honest downside:** some emails land in spam until the HOA's sending domain is set up (SA-001 §5, Q7).

### Option B: Weekly digest

- **How it works:** one email a week: "This week: your payment was approved; you received a 1st Notice."
- **Cost:** moderate (same templates plus a scheduled job).
- **Honest downside:** a notice with a 10-day deadline may be 6 days old when the homeowner hears of it. That is not fair collection.

### Option C: No email; in-app notifications plus printed letters

- **How it works:** as today, letters are printed and delivered by hand; the portal only shows the bell.
- **Cost:** cheap.
- **Honest downside:** office time printing and delivering hundreds of letters, and homeowners still miss rejected payments.

### Recommendation

**Option A.** The mail function is already being built; the extra cost is templates and hooks. Email is what makes REQ-020's notices reach people in time.

## Story

As a homeowner, I want an email when a payment is approved or rejected, a notice is sent to my household, or a record I asked for is ready, so that I hear about it even if I don't open the portal.

## Acceptance criteria (Option A)

```gherkin
Feature: Email for key events

  Background:
    Given Blk 5 Lot 1 has two linked people, Carlo Mendoza (carlo@example.com) and Lia Mendoza (lia@example.com)
    And both addresses are verified sign-in emails

  Scenario: Payment approved
    When the treasurer approves Blk 5 Lot 1's ₱1,800.00 payment and receipt OR-00093 is issued
    Then an email to carlo@example.com and one to lia@example.com are queued with the subject "Payment received: OR-00093"
    And each email has the button "View your receipt"
    And on the payment the treasurer sees "Email: queued", then "Email: sent to 2 people" once the provider accepts both

  Scenario: Payment rejected
    When the treasurer rejects Blk 5 Lot 1's payment with the reason "The reference number doesn't match our account"
    Then an email with the subject "Your payment needs attention" is queued to each linked person
    And its body includes the reason and the button "Submit again"

  Scenario: Notice sent
    When the treasurer sends a 1st Notice to Blk 5 Lot 1 (REQ-020)
    Then an email with the subject "Greenfield Homes HOA: a notice about your dues account" is queued to each linked person
    And the body states the notice type, the overdue amount and the deadline
    And the body has the button "View the letter", which opens it after sign-in
    And the email has no attachment

  Scenario: Subjects carry no names or amounts
    When any email in this REQ is queued
    Then its subject contains no person's name, lot or peso amount

  Scenario: The in-app notification is always created
    Given the email provider is down
    When the treasurer approves Blk 5 Lot 1's payment
    Then Carlo and Lia each see the notification in the bell (REQ-011)
    And the email shows "Email: queued" until the provider accepts it

  Scenario: The provider refuses an email
    Given the provider refuses the email to lia@example.com at hand-off, after the retries
    Then the payment shows "Email: sent to 1 of 2 people · 1 failed"
    And Blk 5 Lot 1's household page shows "Email failed" next to Lia Mendoza

  Scenario: A bounced email is flagged
    Given the provider reports that the email to carlo@example.com bounced
    Then Blk 5 Lot 1's household page shows "Email bounced" next to Carlo Mendoza
    And the Homeowners list shows "Email bounced" on Blk 5 Lot 1
    And the "Email problems" filter on the Homeowners page lists Blk 5 Lot 1

  Scenario: Each event emails once
    Given the payment approval is retried by the server after a timeout
    Then Carlo gets one "Payment received: OR-00093" email, not two

  Scenario: Households with nobody linked
    Given Blk 9 Lot 3 has no linked people
    When the treasurer approves a payment from Blk 9 Lot 3 entered at the office
    Then no email is queued
    And the payment shows "No email: nobody in this household uses the portal"

  Scenario: Homeowners can turn off bill emails but not account emails (decisions 3 and 6)
    Given Carlo opens Profile, Notifications
    Then "Bill emails" has an on/off switch, on by default
    And "Payment and notice emails" reads "Always on. These are about your account."
    When Carlo turns off "Bill emails"
    Then he gets no "Your December 2026 bill" email
    And he still gets emails for payment decisions and notices

  Scenario: Monthly bill email (decision 3)
    Given the December 2026 billing run completes (REQ-008)
    Then each linked person with "Bill emails" on gets "Your December 2026 bill is ready"
    And the body states the amount due and the due date "Dec 31, 2026"

  Scenario: Record ready (R3)
    Given a record request becomes Ready (REQ-037)
    Then an email "Your requested record is ready" is queued to the person who asked
    And it carries no attachment

  Scenario: Staging never emails real people
    Given the app is running in the staging project
    When any email in this REQ is queued to an address not on the staging allow-list
    Then it is not handed to the provider
    And it shows "Email: blocked (staging)"

  Scenario: Wording never claims delivery
    When a staff member looks at any email status
    Then it reads one of "queued", "sent", "failed", "bounced" or "blocked (staging)"
    And never "delivered" or "read"

  Scenario: Only staff see email status
    Given a homeowner is signed in
    Then they see no email status on their payments or notices
    And their device's request for the mail queue is refused
```

## Data changes

| Field | Where | Rule | Written by | Read by |
|---|---|---|---|---|
| Mail document per recipient per event | `mail/{eventId}_{uid}` (ADR-002 queue) | Deterministic id, so a retried event emails once. Status `queued → sent / failed / bounced / blocked`. No personal data beyond the address | Event functions (`decidePayment`, `sendNotice`, `billingRun`, record functions) | Mail function |
| Email summary on the event | `payments/{id}.email`, `notices/{id}.email`: `{queued, sent, failed, bounced}` counts | Updated by the mail function | Mail function | Staff screens |
| Person's email problem | `members/{householdId}_{uid}.emailStatus`: `ok / failed / bounced`, with time | Set on failure or bounce; cleared when the person changes their email or a later email is sent | Mail function, bounce webhook | Household page, Homeowners filter |
| Household email-problem flag | `households/{id}.emailProblem` (bool) | True if any member's status is not `ok` | Mail function | Homeowners list and filter |
| Bill-email preference | `users/{uid}.prefs.billEmails` (bool, default true) | Only this preference exists in R2 | The person, by rules (own document, this field only) | `billingRun` |

The mail function, provider secret, pacing and bounce webhook come from ADR-002 and REQ-004 step 2. Templates live with the functions, not in Firestore, so a homeowner can't change their wording. Email links go to portal pages that need sign-in; they carry no tokens.

## UX/UI notes

- **Accessibility:** emails are plain HTML with a text alternative, at least 16 px body text, a button at least 44 px tall, and the link written out under the button for mail apps that block buttons.
- **Consistency:** subjects and bodies use glossary terms: **Payment**, **Official receipt**, **Notice**, **Balance**, **Due date**. The email status words match ADR-002 and REQ-004 ("queued", "sent", "failed", "bounced").
- **Mobile-first:** single column, under 600 px wide; most homeowners read on Android phones.
- **States (staff):** queued, sent to n people, sent to n of m with failures, no email (nobody linked), blocked (staging). Each status is text, not only a colour.
- **States (homeowner):** the Notifications card shows the switch's saved state, "Saving…" while it saves, and "Couldn't save. Try again." on failure, restoring the previous position.
- **Forms:** one switch, saved on change.
- **Safe actions:** none destructive.
- **Roles:** only staff see email statuses. Homeowners see only their own preferences.
- **Privacy (RA 10173):** no names, lots or amounts in subjects (they show in lock-screen previews and shared inboxes); no attachments; body contains only the recipient household's own information. The privacy notice (REQ-005) must say the portal emails account updates.
- **Tone:** neutral and plain. "Your payment needs attention", not "Payment REJECTED".

## Copy of record

| Where | Text |
|---|---|
| Payment approved, subject | Payment received: {OR no.} |
| Payment approved, body | We received your payment of {amount} on {date}. Your official receipt is {OR no.}. · Button: View your receipt |
| Payment rejected, subject | Your payment needs attention |
| Payment rejected, body | We couldn't approve the payment you submitted on {date} for {amount}. Reason: {reason}. Please check it and submit it again, or contact the admin office. · Button: Submit again |
| Notice, subject | {HOA name}: a notice about your dues account |
| Notice, body | A {notice type} was issued for your household on {date}. Overdue amount: {amount}. Please pay on or before {deadline}. If you have already paid, submit your payment in the portal so we can match it. · Button: View the letter |
| Bill, subject | Your {period} bill is ready |
| Bill, body | Your {period} dues of {amount} are due on {due date}. Balance including earlier months: {balance}. · Button: Pay now |
| Record ready, subject | Your requested record is ready |
| Footer, every email | You're getting this because you're linked to {lot} in the {HOA name} portal. |
| Footer, bill email only | Turn off bill emails in Profile, Notifications. |
| Staff status | Email: queued · Email: sent to {n} people · Email: sent to {n} of {m} people · {k} failed · No email: nobody in this household uses the portal · Email: blocked (staging) |
| Person status | Email failed · Email bounced |
| Homeowner settings | Bill emails · Payment and notice emails: Always on. These are about your account. |

## Out of scope

- Announcement emails (decision 4).
- SMS and phone push notifications (EPIC-004 out of scope).
- Email for requests and complaints updates (REQ-027 uses in-app notifications only).
- Read receipts or proof of delivery. Not possible with email.
- Choosing the provider and sending domain (SA-001 Q7, owner and board).

## Open questions

| Question | Who decides |
|---|---|
| Owner decisions, rows 1–6 | Owner |
| Which address and domain do emails come from? | HOA board (EPIC-004) |
| English only, or English and Filipino templates? | HOA board |
| Should the office be able to correct a bounced address for a person? Today only the person can change their sign-in email. | Owner |

## Sol Arch review

*Sol Arch, 2026-11-29. Status: **approved by the owner, 2026-11-29** ("Approve, fix 2 first"), r2 with the two fixes applied: one receivables design shared by REQ-018 and REQ-025, and REQ-025 brought in line with REQ-020's worked-out notice sequence.* Baseline: `main` at `280f017` (worktree branch `docs/sa-review-046-s4`). There is no app code yet. Read: ADR-002 (Final, r3: own mail function, `mail` queue, queued / sent / failed, bounce events in invite step 2); ADR-005 (staging allow-list); SA-001 §4.2, Flow 4, §5, §7, §8.2, §8.3, R-5, R-12; the approved REQ-001 (verification is not required for access; `users/{uid}` is written by the person), REQ-004 and its review (mail design, `skipped`, pacing, `members` name and email copied at link time and never updated), REQ-008 (deterministic notification ids), REQ-011 (`notify()` helper, `{eventCode}_{sourceId}_{uid}` ids), REQ-012 and REQ-013 (receipt PDF status); CS-4, 5, 6, 10, 12, 14; L-001, L-005. Mock-up: `grep -i "email\|profile\|mailto" index.html` finds **0 hits**, so nothing in `index.html` shows an email, an email status or a profile screen. The BA's screens are in `req-018-027-mockup.html` 365–373.

**Verdict: Supports Option A, with changes.** The pipe already exists (REQ-004 step 2), so this REQ is templates, hooks and status display. Three things need fixing:
- the recipient address must come from Firebase Authentication, not from a document the person or a copy wrote
- account emails must not queue behind 800 bill emails on billing day
- the bill email (decision 3) doesn't fit any free tier's daily cap

#### Options

| Option | Feasible? | BA's cost | Sol Arch |
|---|---|---|---|
| A: one email per event | Yes | Moderate (M) | **Agree**, at 2.75–3.75 days with REQ-004 step 2 built (see Size) |
| B: weekly digest | Yes | Moderate | Agree with the BA's downside: a deadline can be half gone before the homeowner hears of it. It also adds a scheduled job |
| C: no email | Yes | Cheap | Agree. ADR-002 already rejected it for demand letters |

#### Answers to the BA's points

1. **Recipients: `members` for who, Firebase Authentication for the address. Skip unverified addresses: confirmed.**
   - The event function queries `members where householdId == X` (Admin SDK, inside its transaction, as REQ-012 does for notifications). That gives the uids.
   - Then it calls `getAuth().getUsers([{uid}, …])`, at most 100 identifiers per call ([Manage users](https://firebase.google.com/docs/auth/admin/manage-users), fetched 2026-11-29). It uses `email` and `emailVerified` from each record. The Auth call isn't transactional, so it runs just before the transaction. A person removed in between only gets an email the transaction then doesn't queue, because the queue write checks the `members` set it read.
   - **Don't use `users/{uid}.email`.** The person writes that document themselves (REQ-001), so it could hold any address. **Don't use `members.email`** either: it is a copy made at link time and never updated (REQ-004 r5, C-5), so it goes stale when someone changes their sign-in email.
   - **Skip unverified addresses.** REQ-001 lets people use the portal without verifying. An unverified password account may carry a mistyped address that belongs to a stranger, and a notice email states a debt. Skipped people still get the bell notification. They show as "not verified" in the staff count.
   - The page I fetched shows two different return shapes for `getUsers` (a same-size list, and `users` plus `notFound`). **Dev to confirm on the emulator.**
2. **One mail document per recipient per event: confirmed.** The id is `mail/{eventCode}_{sourceId}_{uid}`, the same pattern as REQ-011's notification ids (`payok_{paymentId}_{uid}`, `payrej_…`, `notice_{noticeId}_{uid}`, `bill_{period}_{householdId}_{uid}`, `record_{rrId}_{uid}`). Reasons:
   - A retried event recreates the same id, so it emails once. `create()` fails on an existing id, which is the server guard (CS-5).
   - The bounce webhook maps the provider's message id, stored on the document at hand-off, back to exactly one person.
   - Each status changes on its own, which a recipient list in one document can't do without contention.

   The event's summary (`payments/{id}.email`, `notices/{id}.email`) is updated by the mail function **in the same transaction as each status change**, and only when the status really moves. So a retried hand-off doesn't count twice.
3. **Monthly volume vs free tiers: the bill email doesn't fit a free tier's daily cap.**

   | Mail | Per month (estimate: 623 households, about 1.3 verified linked people each, 700 approvals) |
   |---|---|
   | Bill emails (decision 3) | about 800, **all on billing day** |
   | Payment approved or rejected | about 900, spread over the month |
   | Notices (REQ-020/021) | about 100–400, in collection weeks |
   | Invitations (REQ-004) | mostly at onboarding |
   | **Total** | **about 2,000–2,500** |

   | Provider (fetched 2026-11-29) | Free tier | Fits? |
   |---|---|---|
   | Resend ([pricing](https://resend.com/pricing)) | 3,000 a month, **100 a day**, 1 webhook. Pro: $20 a month for 50,000, no daily cap | Monthly yes. Billing day takes 8+ days to drain |
   | Brevo ([help: Free plan limits](https://help.brevo.com/hc/en-us/articles/208580669), read through a search summary, page not fetched directly) | **300 a day**, transactional included; free-plan emails carry a "Sent with Brevo" badge | Billing day takes about 3 days. A badge on a demand letter looks unofficial |
   | Amazon SES ([pricing](https://aws.amazon.com/ses/pricing/)) | No email quota stated; $0.10 per 1,000 emails | About $0.25 a month at this volume. More setup (production access, domain) |

   **Recommendation (owner's choice, SA-001 Q7):**
   - Either budget a paid tier or SES, or keep the bill email but let it drain over several days on a free tier, behind account email (change 2).
   - Resend Pro alone would take the running cost past the $0–15 a month in SA-001 §7. SES keeps it under $1.
4. **Size: 2.75–3.75 days with REQ-004 step 2 built** (was 2–3). Without step 2, add its 1.5 days, which REQ-004 counts and this REQ doesn't count again.

#### Data and functions for Dev

| Item | Design |
|---|---|
| Recipient resolver | `functions/src/mail/recipients.js`: `resolveRecipients(tx, householdId)` returns `{uid, email}` for verified people, plus counts `{linked, unverified}`. One module, used by every event |
| Queue | `mail/{eventCode}_{sourceId}_{uid}`: `to`, `template`, `params` (ids and figures only, **no names in the subject**), `lane` (`account` / `bulk`), `status` (`queued` → `sent` / `failed` / `bounced` / `blocked` / `skipped`), `providerMessageId`, `sourceRef` (the event's path) |
| Lanes | The mail function always drains `account` (payment decisions, notices, records, invitations) before `bulk` (bill emails), within the provider's pacing. A notice queued on billing day goes out first |
| Event hooks | `decidePayment` (approved, rejected), `sendNotice` and the batch worker (REQ-020/021), the billing worker (bill emails, only for `prefs.billEmails != false`), REQ-037's ready step (R3). Each writes its mail documents **in the same transaction** as the event, so there is never an event without its queue entry, or the reverse |
| Event summary | `{queued, sent, failed, bounced, blocked, unverified, linked}` on the event document, moved only by the mail function and the webhook, in a transaction with the status change |
| Person's email problem | **Staff-only document** `memberMail/{householdId}_{uid}` `{address, status: failed / bounced, at}`, not a field on `members` (members can read their own `members` document, and the REQ says only staff see email status). It shows only while `address` equals the person's current Auth email, so it clears on its own when they change their address |
| Household flag | `households.emailProblem` (bool), recomputed from the household's `memberMail` documents by the same writer. It feeds the "Email problems" filter in the directory |
| Bill-email preference | `users/{uid}.prefs.billEmails` (bool). Rules: the owner of the document may write only this key, and only a boolean |
| Templates | In function code, versioned. HTML and plain text. **Every value escaped** (CS-10 applies to email HTML: the reject reason is free text typed by the treasurer). The link written out under the button. Links are portal routes that need sign-in, with no tokens |
| Staging | The allow-list check (ADR-005) sets `blocked` before hand-off |
| Bounce webhook | From REQ-004 step 2: an HTTPS function that verifies the provider's signature (secret in Secret Manager), maps `providerMessageId` to the mail document, then sets `bounced` and the `memberMail` document |

#### Required changes (BA to apply)

1. **Data changes, Mail document row:** the address comes from Firebase Authentication (verified only), not from `users` or `members`. Add a scenario: "Given Lia's sign-in email isn't verified, When Carlo and Lia's payment is approved, Then only Carlo is emailed, Lia sees the bell notification, and the payment reads 'Email: sent to 1 of 2 people · 1 not verified'." Add "not verified" to the staff status copy.
2. **Add a scenario for the lanes:** "Given 800 bill emails are queued on Jan 1, When the treasurer sends a 1st Notice at 9:00 AM, Then its email is handed to the provider before the remaining bill emails."
3. **Decision 3 (bill email):** add to the honest downside that on a free tier the bill emails drain over several days, and that a paid tier or SES costs about $0.25–20 a month (answer 3). It depends on SA-001 Q7. Make the copy say "is ready", not "was sent today".
4. **Person's email problem:** move it from `members.emailStatus` to the staff-only `memberMail/{householdId}_{uid}`, cleared when the address changes. Delete "cleared when … a later email is sent": a later "sent" says nothing about a bounce that arrives afterwards.
5. **Notices with no verified recipient:** a household whose linked people have no verified email gets **printed delivery** as well. Today REQ-020 prints only when nobody is linked. Say so here and in REQ-020.
6. **Notice email body (decision 5):** the body states the overdue amount, so a forwarded email still carries the debt, just without the letter. That is acceptable, but the DPO should see it. Add "DPO to confirm" next to the privacy note.
7. **"Each event emails once":** add "and the payment's count reads 'sent to 2 people', not 4", so the summary counting is tested too.
8. **Open question "Should the office correct a bounced address?":** the office can't change a person's sign-in email in Firebase Authentication without an Admin SDK function, and doing so changes how that person signs in. I recommend **no**. The office calls the person, who changes it under REQ-001. Keep it as an owner question.

#### Risks not covered

- **Spam placement (R-5).** Without SPF, DKIM and DMARC on the HOA's domain (SA-001 §5, Q7), demand-letter emails may land in spam. The copy never claims delivery, which is correct. The fallback for a Final Demand is print.
- **Shared mailboxes.** A family email shared by two linked people gets two copies. That is harmless, but could be deduplicated per event by address. Decide in build, at no cost.
- **Webhook abuse.** A public endpoint. Verify the signature, return 200 quickly, and rate-limit. Never trust the address in the body without the message-id match.
- **Cost at 10×.** About 25,000 emails a month is still within Resend Pro, and about $2.50 on SES.
- **Observability.** Alerts: any `failed` (SA-001 §8.3), a bounce rate above 5% in a day, and `account`-lane mail queued for more than 30 minutes.
- **SonarQube.** Use a template lookup table keyed by event code, not a switch (cognitive complexity). Escaping goes through one helper.

**Risk checklist** (each item answered):

| Item | Answer |
|---|---|
| Repeat trigger | Deterministic mail ids, plus summary counts moved inside the status transaction |
| Stale reference | Recipients are read in the event's transaction. An address that changed between queueing and hand-off: the mail function re-reads Auth at hand-off and sends to the current verified address, or `skipped` if none |
| Deletes | None. The mail function clears template parameters after hand-off where they carry a secret (invitations only, L-005) |
| Field written and never read | The `memberMail` documents are read by the household page and the directory filter. `prefs.billEmails` is read by the billing worker |
| Schema and rules as a pair | `mail` and `memberMail`: no client access. `users.prefs.billEmails`: owner-only boolean. Deployed before the screen |
| Shared helper | `resolveRecipients` and the mail function are shared with REQ-004. Run its suite |
| Copy | queued / sent / failed / bounced / blocked / not verified. Never "delivered" (CS-12) |
| Existing data | People linked before this ships: nothing to back-fill. The preference defaults to on when missing |
| Identity | Recipients by uid. The address only from Auth |
| Roles | Statuses for staff only. Homeowners write only their own preference |
| Environments | Staging allow-list, which shows "blocked (staging)" |
| Secrets and PII | Provider key and webhook secret in Secret Manager. No names or amounts in subjects. Logs carry mail ids only |
| Network | Retry with back-off; the status stays "queued" |
| Scale and cost | Answer 3 |
| Dependencies | The provider's SDK or SMTP library, pinned (CS-7). No new one if REQ-004 already chose it |
| Observability | As above |

#### SA-001 follow-ups (recommended; I have not edited SA-001 or ADR-002)

1. ADR-002: add per-recipient deterministic mail ids, the `account` and `bulk` lanes, recipients from verified Auth email, and the `blocked` and `skipped` statuses. That needs a new revision, not a rewrite.
2. §7 cost: the email line. A free tier's daily cap doesn't cover billing day. Estimate $0.25 (SES) to $20 (Resend Pro) a month if the bill email is adopted.
3. Flow 4: the billing run's "mail doc 'Your statement is ready'" becomes one per verified linked person, in the `bulk` lane, with opt-out.
4. §4.2: add `memberMail`, `households.emailProblem` and `users.prefs`.

#### Size with mock-up reuse

**2.75–3.75 person-days with Claude Code** (was 2–3), with REQ-004 step 2 built. The rise is the recipient resolver, the lanes, the summary counting and the bill email (decision 3, +0.5).

- **Parts** (port UI · extend UI · new UI · back end · tests): 0 · 0.25 · 0.75–1 · 1.25–1.75 · 0.75–1
- **Reuses:** Port: nothing. `index.html` has no email, status or profile screen (0 grep hits). Extend: an email status line on the payment review in `aAppr()` at `index.html` 737, an "Email bounced" note per person in `hoDetail` 1383, and an "Email problems" chip in `aHo()` 758 (`req-018-027-mockup.html` 371). New: six email templates (HTML and text) and the Profile → Notifications card (365–373). Back end: resolver, hooks, lanes, summary counts, `memberMail`. The mail function, provider, pacing and bounce webhook are counted in REQ-004 step 2 and not counted again here.

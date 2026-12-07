# Architecture learnings — HOA portal

Owner: Sol Arch. Read before every review; cite by `L-NNN`.

### L-001 — "Use Firebase for email" needs an outside provider, and the Extensions platform is ending (2026-11-27)
- **What happened:** SA-001 review of the owner's stack ("If emails are needed, let's use Firebase as well"). Firebase sends only its own Auth emails; the "Trigger Email from Firestore" extension needs the customer's own SMTP provider, and the extension page and Firebase Extensions FAQ (fetched 2026-11-27) state the Extensions service shuts down on 31 March 2027.
- **Why it happened:** "Firebase" is read as one product; email delivery is a separate service in every Firebase design.
- **The rule now:** Email goes through our own Cloud Function and a named provider, keys in Secret Manager; no new Firebase Extensions. Lives in ADR-002 and CODING-STANDARDS CS-6.
- **Applies to:** any notification, statement, receipt or letter feature.

### L-002 — A mock-up's code is a prototype, not a specification (2026-11-27)
- **What happened:** Reading `index.html` for SA-001 found approval handlers that never check the current status (`approvePay` line 1369 — a second click issues a second OR number), a booking conflict check that exists only on screen (`slotPanel` line 667 vs `FORMS.book` line 1446), and guest-pass lookup by sequential id without its secret token (`lookupPass` line 1142).
- **Why it happened:** single-device, single-user prototypes never meet concurrency or an attacker, so the shortcuts are invisible in a demo.
- **The rule now:** Port the mock-up's screens and copy, never its data handling. Every write it contains is re-designed against the risk checklist (SA-001 §4.4); two guards per CS-5; concurrency tests per CS-8.
- **Applies to:** every feature built from the mock-up.

### L-003 — Name projects by role, never infer a role from a name (2026-11-27)
- **What happened:** The owner's other Firebase app runs a live client on a project named `…testenv` and its test site on the `default` alias — names that invite a wrong deploy.
- **Why it happened:** project ids are permanent and were chosen before their roles settled.
- **The rule now:** HOA projects are named `hoa-portal-staging` and `hoa-<client>-prod`; aliases match; deploy workflows print the target project and require approval for any `-prod`. Lives in ADR-005 and CS-6.
- **Applies to:** project creation, `.firebaserc`, CI/CD.

### L-004 — Revoking tokens doesn't stop Firestore rules accepting the current ID token (2026-11-28)
- **What happened:** SA-001 r1 §8.1 and ADR-004 said that `setRole` revokes refresh tokens, so a removed admin loses access "within the hour or at once". The REQ-002 review found that revoking stops new tokens, but rules keep accepting the ID token already issued until it expires, up to an hour later.
- **Why it happened:** "revoke" reads as "sign out now". Firebase checks revocation only where code asks for it (`verifyIdToken(token, true)`), and rules cannot ask.
- **The rule now:** Anything that must lose access at once is checked in rules against a server-written document (`staff/{uid}`, `members/...`), never against a claim alone. Rules tests include a removed role with a stale token. This lives in SA-001 §8.1 and ADR-004.
- **Applies to:** staff roles, and any future permission based on a claim.

### L-005 — A hashed invite code exists in plain text only when it is created (2026-11-28)
- **What happened:** In the REQ-004 review, invite codes are stored as a keyed hash used as the document id, so the system can never show or reprint an existing code.
- **Why it happened:** hashing makes a leaked database useless for joining a household. The cost is that the plain code exists only in the call that creates it, the email hand-off and the printed slip.
- **The rule now:** Printing always makes new codes, and the old unused code stops working; the screen says so. The code is removed from the `mail` document after hand-off. Email links carry it after `#`, which keeps it out of server logs. The printed PDF says "Delete this file after printing". This lives in SA-001 §4.2 and §8.1.
- **Applies to:** invites, and any future one-time code or token.

### L-006 — Size requirements against what the repo already has, starting with the mock-up's screens (2026-11-28)
- **What happened:** The owner asked that build estimates reuse what is already on the repo, "the index html given that UI are mostly built already there". The REQ-001 to REQ-004 sizes listed UI items, such as the role router and menus and the household list with search, as work without saying which already exist in `index.html` (for example `NAV` at line 546 and `aHo()` at line 758).
- **Why it happened:** L-002 ("port the screens, never the data handling") was applied to design but not to sizing, so porting a screen and building it new were sized alike.
- **The rule now:** Every Size section splits the work into port UI, extend UI, new UI, back end and tests, and names the mock-up function and line it reuses. Shared pieces (shell, ui kit, router, data layer, mail function) are counted once. The back end is always full size, because the mock-up's handlers are not reusable. This lives in the Sol Arch agent ("Sizing: reuse what is already in the repo").
- **Applies to:** every requirement review, change-impact analysis, roadmap and release-plan check.

### L-007 — With one SonarQube scan per release batch, findings pile up until the Demo deploy (2026-11-28)
- **What happened:** The owner moved the SonarQube scan from before every merge to once per release batch, before the Demo deploy ("let's run the scanner only before going to Demo"). Merges are no longer stopped by the gate.
- **Why it matters:** issues from many stories now surface together, late, on `main`, and a failing gate blocks the whole batch's Demo deploy. A cognitive-complexity or duplication finding in a shared helper may touch several stories at once, and each fix needs its own retest.
- **The rule now:** Dev follows the CODING-STANDARDS rules and the adopted Sonar rule table while writing code, and keeps unit coverage at ≥ 80% on every merge (Vitest), so the batch scan finds little. Leave time in the batch plan for fixing scan findings before Demo. Re-run the scan after the fixes and before the deploy. A finding is never waived to make a Demo date; that needs an ADR and the owner's approval (CODING-STANDARDS). Lives in CODING-STANDARDS ("SonarQube quality gate") and SA-001 §10.
- **Applies to:** every release batch, and Dev's and QE's Demo readiness checks.

### L-010 — A new kind of record touches every function that reads that collection, not just create and approve (2026-11-29)
- **What happened:** Conflict C2 (RELEASE-PLAN) settled that REQ-031 adds `kind: amenityFee` to payments by extending `submitPayment` (REQ-010) and `decidePayment` (REQ-012). The REQ-031 review grepped the whole payment lifecycle and found three more places nobody had listed. `voidReceipt` (REQ-014) has no `kind` branch (0 hits). `households.pendingCentavos`, read by the statement, dashboard and delinquent list, would have counted amenity fees as dues pending. The statement's Payments list had no rule for non-dues payments (TC-09 G-9).
- **Why it happened:** the extension was scoped by the two functions named in the conflict ("submit and approve"), not by a grep of every reader and writer of `payments`.
- **The rule now:** when a REQ adds a new `kind`, status or type to an existing collection, the review lists every function, total, query and screen that reads or writes that collection, found by grep: create, decide, void or reverse, refund, totals, pending counts, reports, statements and test plans. For each one it says "branch", "excluded by filter" or "not affected, because…". Lives in the REQ-031 review, Answer 4, and the risk checklist item "a shared helper changed for one caller".
- **Applies to:** payment kinds, booking and fee states, request types, any collection shared by several features.

### L-011 — Money that reaches the bank needs a home in the totals, even if it isn't income (2026-11-29)
- **What happened:** The glossary says amenity deposits are never income, so REQ-023 and REQ-024 keep them out of collections and the fund summary. Nothing records them anywhere else (`depositsCentavos`: 0 hits), and refunds happen outside the portal. REQ-024's month-close compares the bank balance with Opening + Dues + Fees − Expenses, so every month with a deposit held would show an unexplained difference. Fees refunded after a cancellation would also stay in collections.
- **Why it happened:** each REQ decided correctly what is *not* income, but no REQ owned what the money *is* while the HOA holds it.
- **The rule now:** every amount the portal records as received lands in exactly one total: income (dues, fees), a liability held (deposits), or an adjustment (refunds, voids, as minus lines in the month they happen, L-008). Any check against the bank adds the liabilities held. A money flow that leaves the portal (a refund at the office) is either recorded or listed as a known difference in the close. Lives in the REQ-031 review (risk 1, new `monthlyTotals.depositsCentavos`) and the REQ-033 review (change 8).
- **Applies to:** deposits, refunds, advance payments and credits, any future bond or key deposit, REQ-024's bank check.

### L-012 — Scheduled jobs select work by state ("everything overdue"), never by time window ("what fell due in the last hour") (2026-11-29)
- **What happened:** REQ-032 needs an hourly check that cancels unpaid bookings, rejects unreviewed requests and sends pay-by reminders. Cloud Scheduler can skip a run, retry one, or overlap two. A job that looked only at "the last hour" would silently miss work after a failed run, and a retry would act twice.
- **Why it happened:** a schedule makes it natural to think in intervals, but the scheduler guarantees neither exactly-once nor on-time runs.
- **The rule now:** a job queries the current state (`payByAt <= now and feeStatus in [due, rejected]`; `remindAt <= now`, cleared when sent). It re-checks each record in its own transaction before writing, and uses deterministic ids for notifications and log entries, so a missed run is caught up by the next and a repeated run writes nothing. Every job writes a heartbeat (`jobRuns/{job}.lastRunAt`) with an alert when it is late. Lives in the REQ-032 review (answer 1). To add to CODING-STANDARDS beside CS-5 when the standards are next revised.
- **Applies to:** booking checks, monthly billing, reminders and notices, ID-photo deletion, orphan-screenshot clean-up, any `onSchedule` function.

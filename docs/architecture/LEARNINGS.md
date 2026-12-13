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

### L-008 — Closed months never change: late events are lines in the month they happen (2026-11-29)
- **What happened:** The S4 reviews (REQ-022 to REQ-024) and REQ-046 met the same question four times: a void, a bill correction, a wrong expense or a late approval for a month already closed.
- **Why it happened:** a month total that is rewritten after closing no longer matches the report the board signed, and nightly reconciliation cannot tell a fix from drift.
- **The rule now:** A month's total counts receipts at their full amount. Voids, corrections and expense fixes are minus or plus lines dated in the month they are made, never in the original month. `closeMonth` refuses while anything dated in that month is unfinished, and only the most recent closed month may be reopened (owner and board to confirm). This lives in the REQ-014, REQ-022, REQ-024 and REQ-046 reviews.
- **Applies to:** every write that moves money totals.

### L-009 — Never store an answer that changes with the calendar (2026-11-29)
- **What happened:** SA-001 stored `households.standing` and `overdueCount`. The REQ-018 review found that a stored "overdue" answer is wrong from midnight on the due date until something rewrites it, and a daily job only narrows that gap and adds a job to watch.
- **Why it happened:** "overdue" depends on today's date as well as the data, and nothing writes when the date changes.
- **The rule now:** Store the facts (`openBills`, `oldestUnpaidDue`) and work out date-dependent answers when they are read, in `Asia/Manila` (C4). This applies to standing, notice sequence position and pass validity. SA-001 §4.2 is to drop `standing` and `overdueCount` (follow-up from the REQ-018 review). A kept total holds amounts by due date, never "overdue" (`totals/receivables`, REQ-018 review).
- **Applies to:** overdue status, booking pause, notices, guest pass validity, and any "days since" figure.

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

### L-013 — Reviews written in parallel must settle a shared design once (2026-11-29)
- **What happened:** In the S4 batch (branch `docs/sa-review-046-s4`, commit `f9ff26b`), the REQ-018 review counted the delinquent summary in the browser while the REQ-025 review added a kept `totals/receivables` for the same figures and sized it, and the REQ-025 review still cited the stored sequence-start field after the REQ-020 review dropped it. The owner approved on condition both were fixed first ("Approve, fix 2 first").
- **Why it happened:** each review was drafted against the others' drafts, and no cross-check ran before hand-over.
- **The rule now:** before handing over a batch of reviews, grep every field, function and collection name each review introduces or drops across the whole batch. A shared piece gets one owner REQ that builds and sizes it; the others list it as reused at no cost (sizing rule 4). Applied here: `totals/receivables` is built and sized in REQ-018.
- **Applies to:** any batch of requirement reviews, change-impact analyses or size checks done together.

### L-021 — `firebase deploy --only functions` uploads only `functions/`, so shared code must be bundled in (2026-12-13)
- **What happened:** Sol Arch's r0 review of `docs/build/S1-SETUP-PLAN.md` found that callables were to import `shared/domain` from outside `functions/`. That works on the emulator, which runs from the whole repo, but fails after deploy, because only `functions/` is uploaded and Cloud Build installs from `functions/` alone (plan §7.1 risk 2: every callable fails in staging while the emulator passes).
- **Why it happened:** the emulator and the deployed runtime see different file trees, and nothing in local testing showed the difference.
- **The rule now:** functions are bundled with esbuild at `predeploy` into `functions/lib/index.js` (gitignored); `functions/package.json` `main` points at it, so the emulator, the API suite and the deploy all run the same bundle, and `check-bundle.mjs` fails on any unresolved `../shared` import. `functions/` keeps its own `package.json` and `package-lock.json` with exact versions (CS-7) and is not an npm workspace member; root workspaces cover `web/` and `shared/` only. Lives in `docs/build/S1-SETUP-PLAN.md` §1.4, §1.3 and §6.0 (APPROVED — FINAL r4, 2026-12-13).
- **Applies to:** every Cloud Function, the repo layout, `firebase.json` predeploy, any code shared between web and functions.

### L-022 — Coverage, mutation and SonarQube must exclude the same wiring list, or all three fail on correctly tested code (2026-12-13)
- **What happened:** Sol Arch's r0 review of `docs/build/S1-SETUP-PLAN.md` found that wiring code (handlers, data adapters, page shells, `main.js`) is tested at the API and UI layers, as the test pyramid asks, but the Vitest coverage, Stryker mutation and SonarQube coverage scopes counted it as unit-testable. Each gate would then report it as uncovered or as surviving mutants, and fail, even though it is tested at the right layer.
- **Why it happened:** three tools each have their own include/exclude setting, and "test each scenario once, at the lowest layer" moves wiring out of unit scope without anything telling the tools.
- **The rule now:** one glob list of wiring files, copied identically into `vitest.config.js` `coverage.exclude`, the `stryker.config.mjs` `mutate` negations and `sonar.coverage.exclusions`, and checked by `check-test-folders.mjs` to be identical in all three. Every callable splits into `handler.js` (wiring) and `logic/*.js` (plain functions); a wiring file over about 40 lines, or with a branch on business data, is a design finding. Changing the list changes the gates' scope, so it is an owner decision (D19). Lives in `docs/build/S1-SETUP-PLAN.md` §3.8, §3.2, §3.3 and §4.6 (APPROVED — FINAL r4, 2026-12-13).
- **Applies to:** test tooling configuration, the SonarQube project settings, every new callable and screen.

### L-023 — A deterministic id is idempotent only if its source id survives a re-run; accepting a decision is not approving the document (2026-12-13)
- **What happened:** Sol Arch's review of `docs/build/S1-SETUP-PLAN.md` r2 found that board notices from `setRole` were keyed `roleset_{auditEntryId}_{uid}`, while the same section said a failed run is fixed because "a re-run repairs it". A repair re-run would create a new audit entry, so a new `auditEntryId` and a second set of notices: the deterministic id did not deduplicate anything. Separately, r2's Status called the plan "owner-approved" when the owner had accepted only decisions D1–D23, not the document. r3 fixed both: a re-run that finds `staff/{uid}` already holding the requested role writes nothing inside the transaction and goes straight to the claim and revocation; the plan stayed Draft until "APPROVED — FINAL" (r4, 2026-12-13).
- **Why it happened:** "deterministic id" was treated as enough on its own, without asking where the source id comes from on a retry. And an approval of the decisions read as an approval of the plan that records them.
- **The rule now:** every deterministic id names a source that is the same on a retry, or the retry path writes nothing (a no-op check inside the transaction). Accepting a decision is not approving the document that records it; Status stays Draft until the exact approval phrase. Lives in `docs/build/S1-SETUP-PLAN.md` (Q9 and Q11 under `setRole`, APPROVED — FINAL r4, 2026-12-13). To add to CODING-STANDARDS beside L-012 and CS-5 at the next revision.
- **Applies to:** `setRole`, every `notify()` caller, scheduled jobs, repair scripts, and the Status line of every reviewed document.

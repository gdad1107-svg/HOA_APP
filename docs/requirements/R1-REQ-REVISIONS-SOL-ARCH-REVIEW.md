Draft by Sol Arch, 2026-12-13. Not approved: it stays a draft until the owner writes "APPROVED — FINAL".

# Sol Arch review: R1 REQ revisions for the blocked cases (Q1 to Q27) and REQ-046 r3.1 follow-ups

| | |
|---|---|
| Raised by | Main session, 2026-12-13: review the BA's 14 draft REQ revisions in commit `5e2362e` |
| Baseline | Branch `claude/ba-r1-blocked-4ec418` at `5e2362e`; diff read with `git diff 7f20800 5e2362e -- docs/requirements/`. No application code exists yet (development hold), so every rule below is a design statement for Dev and the rules tests |
| Inputs read | The 14 diffs; [R1-BLOCKED-CASES-PROPOSALS](R1-BLOCKED-CASES-PROPOSALS.md) (owner decision and "Sol Arch check"); REQ-046 r3.1 "Follow-up revisions to approved REQs"; the BA's change summaries (set A, set B); SA-001 §8.1 rules approach (line 633); ADR-004; LEARNINGS L-004, L-009, L-010, L-013 |
| Status | **Draft** |
| Author / date | Sol Arch, 2026-12-13 |
| Revision | r1, 2026-12-13: first draft |

**How to read this.** One row per REQ, then 10 must-fix items (each names the file, the place and the change), should-fix items and nits, rulings on the five conflicts the BAs raised, the risk checklist, and the SA-001 r7 follow-ups. I edited no REQ, TC, SA-001 or LEARNINGS file.

## Verdicts

| REQ | Revision | Verdict | One-line reason |
|---|---|---|---|
| REQ-002 Roles and permissions | r5 | Supports with changes | Faithful to Q9 to Q12, but "fails closed" only holds if every role check compares the role, a re-run of `setRole` must be a no-op, and the old removal scenario contradicts the forced refresh (MF-1 to MF-5) |
| REQ-003 Household directory | r7 | Supports | Admin office read, Undo removed, lot key working default and the different-phase preview check are all as agreed; no new read |
| REQ-004 Invite and link | r7 (skim) | Supports | Q4 status recorded, Q22 note and go-live check match my check; no behaviour change |
| REQ-006 Activity log | r6 | Supports with changes | Role-list read rule and trigger exception are right; the audit allow-list lacks the receipt fields (MF-7), the trigger needs an actor fallback (MF-9), and the route name must be one (MF-5) |
| REQ-007 Dues and payment settings | r6 | Supports | Parser core, closed `config/settings` key list and `config/receipt` split are faithful; one nit on the length cap |
| REQ-008 Monthly billing run | r8 | Supports with changes | `openingAsOf` and server date checks are right, but "the same transaction that sets `openingClosed`" is undefined for a commit that writes 610 households in their own transactions (MF-6) |
| REQ-009 Statement of account | r7 | Supports | `voidedCount` rides the existing household listener; the note read (one `get` per correction line, staff only) is acceptable; bulk and late notes are copied per line by REQ-046, so the same read works |
| REQ-010 Submit a QR payment | r10 | Supports with changes | `refKey()`, go-live deadline, membership-only reads and the screenshot rule are right; its amount parser text still says the old `parsePesos()` and accepts inner spaces (MF-10) |
| REQ-011 In-app notifications | r7 | Supports with changes | `roleset` row and board correction rows are right; route code must be `activityLog` (MF-5) and the open question on the board request reference is closed by ruling (a) (MF-4) |
| REQ-012 Approve or reject a payment | r9 | Supports | Check 4a sits after the idempotent-return step, takes no receipt number, and reads `config/receipt` already in the transaction; `oldestUnpaidDue` from `summariseOpenBills()` |
| REQ-013 Official receipt PDF | r8 | Supports with changes | `config/receipt` and treasurer-only `saveReceiptSettings` are as agreed; the callable needs a closed key list and checks on all four fields (MF-8), and its audit entries need REQ-006's allow-list (MF-7) |
| REQ-014 Void an approved payment | r10 | Supports | `voidedCount` raised once in the `voidReceipt` transaction, untouched by reinstatement; `oldestUnpaidDue` in step |
| REQ-015 Homeowner dashboard | r6 | Supports | `config/features` read rule names its roles; `summariseOpenBills()` writers listed in full; one nit on empty `memberOf` |
| REQ-016 Post an announcement | r7 | Supports with changes | Own transaction keyed by event id is right; the trigger must not retry forever when the actor's `staff` record is gone (MF-9) |

## Must-fix

Each item: file, exact place, exact change.

**MF-1. Role checks compare the role, not the existence of `staff/{uid}` (REQ-002 r5).**
- *Where:* `REQ-002-roles-and-permissions.md`, Data changes, the paragraph "**(r5) `setRole` order and the treasurer count**", after the sentence ending "which `isStaff()` treats as refused, so it fails closed;".
- *Change:* add: "This holds only because every staff check, in rules and in callables, requires **both** `request.auth.token.role == r` **and** `get(staff/{uid}).data.role == r` for the same role `r`; existence of `staff/{uid}` is never enough. A downgraded treasurer keeps a token that says `treasurer` for up to an hour (L-004); with an existence check they would keep treasurer rights for that hour. Rules tests: a treasurer downgraded to Board with a stale `treasurer` token is refused a treasurer action; a person granted Treasurer whose claim isn't set yet is refused."
- *Why:* the r5 text says the claim/document disagreement "fails closed". That is true only with a role comparison. SA-001 line 633 names `hasRole(r)` but doesn't define it, so it has to be written down.

**MF-2. A repeated `setRole` run must be a no-op, or the "no second notice" scenario fails (REQ-002 r5).**
- *Where:* same paragraph, and scenario "Every board member is told of a role change (decision 8)", the line "And running the same change again writes no second notice".
- *Change:* add to the paragraph: "If `staff/{uid}` already holds the requested role (or, for a removal, doesn't exist), the transaction writes nothing: no `staff` write, no audit entry, no notice. Steps 2 and 3 (claim, revocation) still run, so a re-run repairs a failure after step 1." Keep the scenario line.
- *Why:* the notice id is `roleset_{auditEntryId}_{uid}`. A re-run that writes a new audit entry gets a new `auditEntryId` and so a second set of notices. The id only stops duplicates if a re-run writes no new entry.

**MF-3. Removal ends on the sign-in page, not on "You don't have access" (REQ-002 r5; ruling (c)).**
- *Where:* (i) scenario "Removing a role", line 135: "And while his device is online, the Homeowners page changes to "You don't have access to this page" within a minute". (ii) Data changes paragraph "**(r5) Sign-out after removal**". (iii) Open questions row "Sol Arch to confirm: the forced token refresh…". (iv) Copy of record.
- *Change:* (i) replace line 135 with "And while his device is online, within a minute the portal shows the sign-in page with "Your access has changed. Sign in again."". (ii) add: "The app forces a token refresh (`getIdToken(true)`) when its listener on the person's own `staff/{uid}` sees a change (deleted, or a different role), **and** when a staff request is refused with permission-denied. If the refresh fails because the sessions were revoked, the app signs the person out and shows the sign-in page with the notice. If it succeeds (a grant, or a change that didn't revoke), the menus are rebuilt from the new claim and `staff/{uid}`, and a page the role no longer allows shows "You don't have access to this page"." (iii) mark the row closed by this ruling. (iv) add the row "Access changed (sign-in page notice) · Your access has changed. Sign in again."
- *Why:* every removal and downgrade revokes sessions, so after a forced refresh the person is signed out. The no-access page stays for addresses opened without the role (scenario at line 119) and for the short gap where claim and `staff/{uid}` disagree. *Uncertain:* whether the Auth emulator reproduces a failed refresh after `revokeRefreshTokens`. QE should confirm it on the emulator; if not, that step runs on staging.

**MF-4. The board request reference stays in the notice, but `setRole` validates it (REQ-002 r5, REQ-011 r7; ruling (a)).**
- *Where:* REQ-002 Data changes, row "**(r5, decision 8)** Board notice of a role change", Parameters. REQ-011 Open questions row "**(r7)** May the role-change notice carry the board request reference?" and the italic "*Open for Sol Arch…*" sentence under "**(r7) Board notices.**"
- *Change:* REQ-002: add "`setRole` requires the reference: trimmed, 1 to 30 characters, letters, digits, spaces, "-" and "/" only, length checked before the pattern (S8786); refused otherwise. It is stored as `requestRef` (already in the `role.set` entry, REQ-006 r5) and shown as text, never HTML." REQ-011: close the open question as "Yes (Sol Arch ruling, 2026-12-13); validated by `setRole`" and delete the italic open-for-Sol-Arch sentence.

**MF-5. One route code for the Activity log: `activityLog` (REQ-002 r5, REQ-006 r6, REQ-011 r7; ruling (b)).**
- *Where:* REQ-002 Data changes, Board notice row: "link `activity` (the Activity log, Roles type)". REQ-011 Data changes, paragraph "**(r7) New writers of `notify()`:**": "Board notices use `link: 'activity'`". REQ-006 UX notes, "(r6, Q6, TC-06 NG-3)": "(route `activity` or `activityLog` with a type…".
- *Change:* `activity` becomes `activityLog` in all three; REQ-006 reads "route `activityLog` with a type". REQ-011's paragraph adds "the type parameter's allow-list (`payments`, `billing`, `roles`, `settings`) maps one-to-one to REQ-006's Type filter values".

**MF-6. Define the opening-load transaction that claims `openingClosed` (REQ-008 r8).**
- *Where:* `REQ-008-monthly-billing-run.md`, Data changes, row "First period", the sentence "`commitOpeningBalances` writes both **in the same transaction that sets `openingClosed`**…".
- *Change:* replace with: "`commitOpeningBalances` first runs a **claim transaction** on `config/billing`: it refuses if `openingClosed` is set ("Opening balances are already loaded."), checks the dates, and writes `openingClosed: true`, `openingAsOf`, `firstPeriod` and `openingRunId` (the `importRuns` id) together. The lines are then written one household per transaction, as G-8 says, with the deterministic ids `bills/opening_{householdId}`. A retry with the same `openingRunId` continues where it stopped; any other run id is refused. The import run records `committedCount`, and `startBillingRun` refuses until it equals the preview's row count." Add one scenario: "A load that stops part-way continues on retry and never loads a line twice".
- *Why:* G-8 writes each opening line in its own household transaction, so no single transaction holds both the guard and 610 lines. Without the claim step, either two devices both start loading (guard set at the end) or a crash leaves the load closed and half done with no way to finish (guard set at the start, no resume).

**MF-7. The audit helper must allow the receipt fields, or every receipt save is refused (REQ-006 r6, REQ-013 r8).**
- *Where:* REQ-006, catalogue row `settings.changed`, and the Data changes row "Free text in `before` / `after`".
- *Change:* add to `settings.changed`: "changed the receipt title from "{old}" to "{new}" · turned the "not a BIR document" line on / off · changed the HOA TIN · changed the HOA address". In the allow-list: `receiptTitle` and `printNotBirNotice` with values; `hoaTin` and `hoaAddress` as **field name only**, like payment instructions. Add one scenario in REQ-013 asserting the sentence.
- *Why:* the helper refuses unlisted fields (REQ-006, "refuses unknown codes and unlisted fields"). REQ-013 r8 writes `settings.changed` entries for fields REQ-006 doesn't list, so `saveReceiptSettings` would throw on every save.

**MF-8. `saveReceiptSettings` takes a closed key list and checks every field (REQ-013 r8).**
- *Where:* `REQ-013-official-receipt-pdf.md`, Data changes, row "Receipt settings", after "trims the title and checks 1–60 characters, **length before any pattern**;".
- *Change:* add: "`changes` may hold only `title`, `printNotBirNotice`, `hoaTin`, `hoaAddress`; any other key is refused. `printNotBirNotice` must be a boolean. `hoaTin` and `hoaAddress` are trimmed and optional, with `""` clearing them; `hoaTin` is at most 20 characters of digits and dashes, and `hoaAddress` at most 200 characters, plain text. Lengths are checked before any pattern. On the first save the document doesn't exist: `seenUpdatedAt` must be null, and a save from a second device that also sent null is refused as stale." Close the italic "*Sol Arch to confirm the read list*": confirmed, a role list (treasurer, admin office, board; claim **and** `staff/{uid}` role) plus functions; guards and homeowners refused.
- *Why:* the callable is the only writer of a document printed on every receipt. An open `changes` map would let a treasurer's stolen session put any key there.

**MF-9. The announcement trigger must not retry forever, and must date the entry by the change (REQ-006 r6, REQ-016 r7).**
- *Where:* REQ-006 "Entries written by a trigger (r6, Q15, Sol Arch)", the bullet "reads the actor's name and role from `staff/{postedBy | editedBy | deletedBy}`". REQ-016 Data changes, row "Activity log", the sentence "The actor's name and role come from `staff/{postedBy|editedBy|deletedBy}`, read in that transaction."
- *Change:* add in both: "If `staff/{uid}` no longer exists (the role was removed before the trigger ran), the name and role come from `auditActors/{uid}`; if that is missing too, `actorName` is "Former staff member" and `actorRole` null. Missing data never throws: only a transient error (contention, timeout) is rethrown for a retry. The entry's `at`, and `auditActors.lastAt`, are the announcement's `postedAt`, `editedAt` or `deletedAt`, not the time the trigger ran."
- *Why:* with retries on, a permanent error retries until the event expires, costing invocations and leaving no entry. Dating by trigger time would put a retried entry out of order in the log.

**MF-10. REQ-010's amount field uses the same parser core as REQ-007 (REQ-010 r10).**
- *Where:* `REQ-010-submit-qr-payment.md` line 400, "- **G-7 Amount:** REQ-007's shared `parsePesos()` (commas as thousands separators, "₱" and spaces removed), the same on the server."
- *Change:* "**G-7 Amount (r10):** `parsePesoToCentavos()` (REQ-007 r6, REQ-046 SR3-4) through an amount wrapper: no sign, more than ₱0, at most ₱100,000.00 (decision 5). "1,80", "1 800" and "-1800" are refused, as in REQ-007." Add the three rows to the amount outline if one exists. Add "amount field moved to the shared core" to the r10 Revision cell.
- *Why:* REQ-007 r6 says "REQ-010's amount field moves to the same core in its own revision", and r10 is that revision. As written, the payment amount accepts "1 800" while the dues field refuses it. Two money parsers is what SR3-4 removed.

## Should-fix

1. **REQ-008 r8, Open questions, "Is there an earliest allowed First month to bill?"** Adopt the BA's suggestion as a server check: `firstPeriod` no earlier than the month before today's Manila month, for both `commitOpeningBalances` and `startAtZero`. Add a fourth row to the "Dates the server refuses" outline (for example `Sep 30, 2026` / `October 2026` with today Dec 2, 2026 → "Pick a month from November 2026."). Write the date checks as one plain function with today passed in (`checkOpeningDates(asOf, first, todayManila)` in `shared/domain`), tested in two time zones (owner standing rule).
2. **REQ-012 r9 / REQ-013 r8 (ruling e).** On the Approvals page, when `config/receipt` has no title, the treasurer sees "Add a receipt title in Settings before approving payments." above the list (one read, treasurer only), so they learn it before pressing Approve. The staging seed and the emulator test fixtures write a `config/receipt` with a title, or every approval test fails.
3. **REQ-010 r10, Screenshot row (line 385).** The treasurer branch of the Storage read rule checks the claim **and** `staff/{uid}` role (`request.auth.token.role == 'treasurer'`), as ADR-004 and my Q24 note say; it now checks the document only.
4. **REQ-016 r7 scenarios.** Write the actor as REQ-006 does: "Paolo Aquino (Admin office) posted an announcement", not "Paolo Aquino posted an announcement". REQ-006 r6's own scenarios already use "(Admin office)".
5. **REQ-002 r5, setRole paragraph.** Say how "board members after the change" is worked out: the transaction queries `staff` where `role == 'board'` (the state before the change), then adds the target if the new role is Board and drops them if they are leaving the board.
6. **REQ-015 r6, `config/features` row.** "Members of a household" means `memberOf/{uid}.householdIds` is non-empty. `removeMember` can leave an empty document, which must not count as a member.
7. **REQ-003 r7.** The same different-phase check is run again at commit, not only in the preview, so a lot added between preview and commit is still caught. The text says "never written", so this only needs to be stated.
8. **REQ-012 r9 and REQ-014 r10.** REQ-010 r10 says `refKey()` is used by `decidePayment` and `reinstatePayment`, but neither REQ names it (grep: `refKey` appears only in REQ-010). Add one line to each: the reservation is found and deleted (reject) or re-created (reinstatement) through `refKey()`, never by building the key inline.

## Nits

- REQ-007 r6: give the length cap that `parsePesoToCentavos()` applies before the pattern (for example 20 characters), so TC-07 can test the boundary.
- REQ-002 r5 scenario "Two treasurers stepped down at the same moment": the refusal names whichever treasurer's change lost; say "{name} is the treasurer whose change was refused" so QA asserts a value.
- REQ-012 r9: the italic BA note in the Sol Arch review "Reads" row is the right way to mark it; leave my review text as it is.
- REQ-015 r6: the mock-up at `req-012-017-mockup.html` line 558 still shows the notices line; it's already listed as a follow-up.
- REQ-009 r7: the open question on correction lines in the PDF (TC-09 NG-2) is the owner's call. From the architecture side, the PDF already gets the ledger data, so adding the lines costs about nothing either way.

## Rulings on the conflicts

**(a) Role-change notice wording: keep "(board request {ref})".** My Q11 note said "staff names and role only". My aim was "no contact details", not "no reference". The reference is not personal data. It is already stored in the `role.set` entry (`requestRef`), which the board, treasurer and admin office read in the log, so the notice exposes nothing new. It is also what lets a board member check the change against the board's own request. Condition: `setRole` validates it (MF-4). REQ-011's open question closes.

**(b) Route code: `activityLog`.** The approved REQ-007 r5 (G-19), TC-07 (4 places) and TC-11 (lines 66, 1356, `ROUTES` allow-list) already use `activityLog`. Only REQ-002 r5 and REQ-011 r7 use `activity`, and they copied it from my Q11 note. The fewest documents change this way, and the name matches the menu item. Route codes are stored in each notification, so the name must be settled before build. Change in MF-5.

**(c) Forced refresh vs "You don't have access to this page": the sign-in page wins for removal and downgrade.** The owner chose sign-out on removal (Q10). After a revocation the forced refresh fails, so the person is signed out. The no-access page stays for addresses opened without the role, and for a refresh that succeeds but finds a role that no longer allows the page. Line 135 changes, and the sign-in page gets a one-line notice so the person knows why (MF-3).

**(d) A genuine second payer whose reference collides.** Leaving it as a "known limit, handled outside the portal" leaves that household's balance wrong and, from R2, overdue and sent notices. My recommendation: a developer script that creates a **pending** payment only, under key `{refKey}~2`, with an audit entry naming the developer and the treasurer's written request. The treasurer then approves it through `decidePayment` with every normal check, so the developer never approves money (ADR-005). It costs about 0.25 day with its test. The other option is to accept the limit if the treasurer's go-live answer shows numbers never repeat across providers. Either way, the owner decides. If the treasurer finds that numbers do repeat, the `{provider}_{ref}` key removes the case before go-live.

**(e) No default receipt title, so approvals are refused until the treasurer saves one: supported.** A built-in "Official Receipt" would print a legally loaded word the accountant hasn't chosen (D5). Refusing approval is the safe failure: nothing is approved and no receipt number is used. Homeowners can still submit. Conditions: the go-live checklist item (already in REQ-012 and REQ-013), the seeded title in staging and test fixtures, and the Approvals-page notice (should-fix 2).

## Checks of my earlier changes (task item 1)

| Earlier change | Where now | Faithful? |
|---|---|---|
| `setRole` counts treasurers in its transaction, fails closed | REQ-002 r5 decision 6 and setRole paragraph | Yes, with MF-1 (role comparison) and MF-2 (no-op re-run) |
| `auditLog` / `auditActors` read names its roles | REQ-006 r6 Data changes; REQ-003 r7; REQ-002 r5 | Yes |
| Trigger has its own transaction keyed by event id | REQ-006 r6, REQ-016 r7 | Yes, with MF-9 (actor fallback, event time) |
| `config/billing.openingAsOf` set once, server-checked | REQ-008 r8 | Yes in intent; MF-6 defines the claim transaction |
| `voidedCount` in the `voidReceipt` transaction | REQ-014 r10, REQ-009 r7 | Yes |
| `config/receipt` written by `saveReceiptSettings` only | REQ-013 r8, REQ-012 r9, REQ-007 r6 | Yes, with MF-7 and MF-8 |
| `proofs/` rules | REQ-010 r10, REQ-012 r9 | Yes; should-fix 3 adds the claim |
| `config/features` read rule | REQ-015 r6 | Yes; should-fix 6 |
| Different-phase preview check | REQ-003 r7 | Yes |
| `refKey()`, decided before go-live | REQ-010 r10 | Yes |
| Owner alert kept beside board notices | REQ-002 r5, REQ-011 r7 | Yes |

Cross-REQ name check (L-013), by grep across `docs/requirements/`: `summariseOpenBills`, `applyCorrectionInTx`, `oldestUnpaidDue`, `voidedCount`, `config/receipt`, `saveReceiptSettings`, `roleset_` are spelt the same everywhere they appear (no `summarizeOpenBills` or `voidCount` variants). `refKey` appears only in REQ-010 (should-fix 8). Two mismatches remain: the route (`activity` × 3 vs `activityLog` × 7 in REQ and TC files; MF-5) and the parser (`parsePesos()` still at REQ-010:400; MF-10).

## Risk checklist

| Risk | Answer |
|---|---|
| Repeat-trigger safety | `setRole` re-run (MF-2); opening load (MF-6); `saveReceiptSettings` has an in-flight button plus `seenUpdatedAt`; `voidReceipt` counts once; trigger keyed by event id |
| Stale references | `saveReceiptSettings` stale check; approval reads `config/receipt` in its transaction; opening load retry is tied to its run id (MF-6) |
| Deletes don't cascade | A removed staff member's `staff/{uid}` is deleted; the trigger must not depend on it (MF-9). `auditActors` is kept |
| Field written, never read | `oldestUnpaidDue` is written in R1 and read first in R2 (accepted, REQ-046 decision 12). `openingAsOf` is read by the billing card. `voidedCount` is read by REQ-009 |
| Schema/rules and code paired | New rules: `config/receipt`, `config/features` role list, `auditLog`/`auditActors` role list. Deploy rules before the callables that write `config/receipt` |
| Shared helper changed for one caller | `parsePesoToCentavos()` has four callers (MF-10); the audit helper allow-list (MF-7); `notify()` gains `setRole` |
| Copy promising an outcome | "Saved. New receipts will use these settings." is true: the snapshot is taken at approval |
| Existing data | No production data yet. `voidedCount` and `adjustmentCount` read missing as 0 |
| Identity keys | Reference key collision (ruling d); lot key without phase (REQ-003 working default plus preview check) |
| Roles and leakage | Guards refused on the log and `config/features`; role comparison (MF-1); receipt settings write is treasurer-only on the server |
| Multiple environments | `config/receipt` title and `config/billing` dates are per project; staging seeds its own; the production title is the treasurer's at go-live |
| Secrets and PII | Board request reference is non-personal (ruling a); TIN and address logged as field names only (MF-7) |
| Offline, retries, partial failure | Opening load resume (MF-6); trigger non-retryable errors (MF-9); `setRole` partial failure fails closed only with MF-1 |
| Scale and cost | `setRole` is rare. Screenshot opens cost 1 to 2 cross-service reads each. The staff note costs one `get` per correction line on staff statements only. `config/features` is read once per session. Nothing grows faster than before |
| Vendor lock-in | None new |
| Observability | Owner alert on every `setRole`; the nightly missing-entry check covers trigger entries; a refused approval (blank title) should be logged as a warning so a missed go-live step shows |
| SonarQube | New regexes (board request reference, TIN, peso core) must be anchored with no nested quantifiers and capped first (S8786). No polling: the forced refresh is event-driven (S2189) |

## SA-001 r7 follow-ups this batch creates

1. §3 (line 159) and §8.1: "refuses any change that leaves no treasurer"; the `setRole` order (transaction, then claim, then revoke); a re-run with the same role writes nothing.
2. §8.1 and ADR-004: define `hasRole(r)` as claim **and** `staff/{uid}.role` both equal to `r` (MF-1); the client's forced token refresh on a `staff/{uid}` change or permission-denied.
3. §4.2 and §8.2: readers of `auditLog` and `auditActors` (treasurer, board, admin office; guards and homeowners refused).
4. §8.3: board role-change notices written in the `setRole` transaction, beside the owner alert; the trigger-written audit exception (own transaction, event id, actor fallback, event time).
5. §4.1: notification route `activityLog` with a type parameter; event codes `roleset` and the board correction codes.
6. §4.2: lot key stays provisional; committing real data waits, not the build.
7. §4.2: `config/billing` with `firstPeriod`, `openingAsOf`, `openingClosed`, `openingRunId`, `goLive`.
8. §4.2: `households.voidedCount` and `households.oldestUnpaidDue`.
9. §4.2: `config/receipt` with its fields and readers; `saveReceiptSettings` in the functions list; `config/settings` holds the invitation expiry keys only in R1.
10. Storage `proofs/` row and §8.2 "Payment screenshots": the uploader while still a member, and the treasurer.
11. §4.2: `config/features` readers and `memberOf/{uid}`.
12. Flow 1: `paymentRefs` key built by `refKey()`; decision due before go-live; the colliding-payer path once the owner rules on (d).
13. Go-live checklist: receipt title saved; inactive-lot-with-members check; opening dates entered; Q21 answer recorded.
14. Follow-up 1 gains `billAdjustmentRunNotes` (carried from REQ-046 r3, NG-10).

## Proposed learning (not written: LEARNINGS edits are held for this task)

- **L-014 (proposed): "Fails closed" needs a comparison, and "idempotent" needs a stable key.** Two r5 claims were true only under conditions that weren't written down: a claim/document disagreement fails closed only if checks compare the role, and a notice id built from a new audit entry id is not repeat-safe. The rule: when a design says "fails closed" or "writes nothing twice", the REQ names the comparison or the stable key that makes it so. It goes into CODING-STANDARDS beside the two-guard rule.

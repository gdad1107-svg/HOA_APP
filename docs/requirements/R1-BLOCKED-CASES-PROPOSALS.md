# R1 blocked test cases: proposed answers (Sprints 1 to 3)

| | |
|---|---|
| Status | **Decided by the owner, 2026-12-13: all 23 recommendations accepted, with Sol Arch's changes** ("Accept all (Recommended)"). Q14, Q21 and Q24 remain working defaults until the admin office, the treasurer and the DPO confirm. No REQ, TC or coverage-map row has been changed yet; see **Owner decision** below |
| Date | 2026-12-13 |
| Source commit | `main` at `b2eb557` |
| Author | Business Analyst |
| Owner's words | "ok go for 1 2 and 3" |
| Scope | R1 only (REQ-001 to REQ-017 and REQ-046). Cases that wait on R2 work are listed, with no proposal. REQ-046's own test-plan gaps (TC-46 NG-1 to NG-19) are left to the REQ-046 r3 session; overlaps are noted |
| Sol Arch | Reviews after this draft. Questions that touch the data model, security rules, money or the ledger are marked **Sol Arch check: needed** |

## Summary

82 cases are marked Blocked on `main`: 40 in Sprint 1, 37 in Sprint 2 and 5 in Sprint 3. They come down to 27 root causes plus one R2 group.

| Q | Name | Cases | Kind |
|---|---|---|---|
| Q1 | Can the admin office read household change records? | 1 | conflict |
| Q2 | TC-02 says payments have no REQ; they do now | 23 | answered-stale |
| Q3 | Which settings the admin office may write | 1 | answered-stale |
| Q4 | `redeemInvite` without a person record | 1 | answered-stale |
| Q5 | REQ-046 decisions not yet carried into REQ-009 | 14 | answered-stale |
| Q6 | Board void alerts: REQ-014 approved them, REQ-011 still says "if" | 1 | answered-stale |
| Q7 | One word for the admin office role | 1 | silent |
| Q8 | Does the board's Dashboard show the view-only note? | 1 | silent |
| Q9 | Can the only treasurer be downgraded? | 1 | silent |
| Q10 | Removing a staff role signs a dual-role person out of their household too | 1 | silent |
| Q11 | Alert on every role change | 1 | silent |
| Q12 | Which view a dual-role person sees after a reload | 1 | silent |
| Q13 | What "Undo" on the deactivate toast does | 1 | silent |
| Q14 | Does the lot key include the phase? | 4 | external |
| Q15 | Announcement entries in the activity log | 2 | conflict |
| Q16 | Do real QR Ph codes carry a payee name (tag 59)? | 2 | spike |
| Q17 | Announcement pop-up not built until S3 | 1 | sequencing |
| Q18 | First billing period and opening balance "as of" date | 4 | external + silent |
| Q19 | How the statement knows a lot has a void | 4 | silent |
| Q20 | Does "As of" change at midnight on an open statement? | 1 | silent |
| Q21 | Do e-wallet reference numbers repeat across providers? | 1 | external |
| Q22 | Members of an inactive lot (legacy data only) | 1 | conflict |
| Q23 | DEF-001: no viewport meta tag | 6 | defect |
| Q24 | DPO confirmation of screenshot access | 2 | external |
| Q25 | Who enforces the receipt title's 1 to 60 characters? | 1 | silent |
| Q26 | Does the overdue alert mention notices before notices exist? | 1 | owner question |
| Q27 | May a guard read `config/features`? | 1 | silent |
| R2+ | Board Accounting scenarios | 3 | waits on R2+ |
| | **Total** | **82** | |

By kind: answered-stale 40, silent 14, external or owner question 12, conflict 4, defect 6, spike 2, sequencing 1, waits on R2+ 3. Q18 is counted under external.

**Why 82, not the 38 the first brief expected.** The brief counted TC-03-M17 and Sprint 2's 37. The plans also mark TC-01-F20, 33 TC-02 cases and 5 more TC-03 cases as Blocked. The owner's later scope update added Sprint 3's 5. **About half (40) need no new decision.** The answer is already in an approved REQ, and only the test plan or the REQ text needs to catch up.

**Inconsistencies found while checking:**
- TC-07-P6 is "Blocked" on REQ-017 (S3). TC-08-P8 has the same dependency and is "Planned (needs REQ-017, S3)". Proposed: both Planned (Q17).
- DEF-001: TC-09 and TC-11 mark phone cases "Blocked". TC-03, TC-07 and TC-12 mark the same kind of case "Planned · fails until DEF-001 is fixed". Proposed: all Planned (Q23).
- TC-12-B17 is "Blocked: DPO". TC-10-K3 is the same test ("run once, report both") and is "Planned". TC-09 and TC-11 mark DPO items "Pending DPO, not blocking" (Q24).
- TC-06-P10 is Blocked on REQ-014 decision 8. TC-11-C19, TC-11-E11 and TC-14-A12 test the same board void alert and are Planned (Q6).
- The coverage map says TC-01-F20 waits because "the r4 follow-up is not in REQ-004 r5". It is in REQ-004 r6, and TC-04-Y2 already plans against r6 (Q4).
- The RELEASE-PLAN S2 row still says "REQ-046 is a draft". It was approved on 2026-12-07.
- The scope update pointed at TC-17 line 1518 for the board void question. That gap is **TC-14** NG-9 (line 1518), and it names TC-14-A12 and TC-11-C10, not TC-17-A12.

## Inventory

| Case | Blocked on | REQs | Q |
|---|---|---|---|
| TC-01-F20 | `redeemInvite` refuses without `users/{uid}` (said to be missing from REQ-004) | REQ-001, REQ-004 | Q4 |
| TC-02-A11 | Gap 7: "Admin" or "Admin office" | REQ-002 | Q7 |
| TC-02-B19 | Gap 12: the admin office's non-financial settings | REQ-002, REQ-007 | Q3 |
| TC-02-B21 | Gap 10: payments had no REQ | REQ-002, REQ-010, REQ-012 | Q2 |
| TC-02-B26 | Gap 10 | REQ-002, REQ-012 | Q2 |
| TC-02-B28 | Gap 10 | REQ-002, REQ-012, REQ-013 | Q2 |
| TC-02-B36 | Gap 10 | REQ-002, REQ-012 | Q2 |
| TC-02-B38 | Gap 10 | REQ-002, REQ-008, REQ-009, REQ-010 | Q2 |
| TC-02-B41 | Gap 10 | REQ-002, REQ-010 | Q2 |
| TC-02-B49 | Gap 10 | REQ-002, REQ-010 | Q2 |
| TC-02-C1 to C10 (10 cases) | Gap 10 | REQ-002, REQ-012, REQ-014 | Q2 |
| TC-02-C14 | Gap 10 | REQ-002, REQ-012, REQ-013 | Q2 |
| TC-02-D1, D2, D3, D4 (4 cases) | Gap 10 | REQ-002, REQ-008, REQ-009 | Q2 |
| TC-02-I10 | Gap 10 (payments half; the settings half runs) | REQ-002, REQ-012 | Q2 |
| TC-02-E1 | Gap 2: the board's Dashboard note | REQ-002 | Q8 |
| TC-02-E3, E4, E5 (3 cases) | Gap 2: Accounting is R2 | REQ-002, REQ-022 to 024 | R2+ |
| TC-02-F11 | Gap 13: view after a reload | REQ-002 | Q12 |
| TC-02-H17 | Gap 9: alert on every `setRole` run | REQ-002 | Q11 |
| TC-02-I9 | Gap 4: revocation signs out the household view | REQ-002 | Q10 |
| TC-02-J3 | Gap 3: downgrading the only treasurer | REQ-002 | Q9 |
| TC-03-C27, C28, C29, Q2 (4 cases) | Decision 2: phase in the lot key (admin office) | REQ-003 | Q14 |
| TC-03-H23 | NG8 (with NG16): what Undo does | REQ-003, REQ-006, REQ-008 | Q13 |
| TC-03-M17 | REQ-003 against REQ-006 decision 2 | REQ-003, REQ-006, REQ-002 | Q1 |
| TC-06-M8 | NG-4 (b): is an announcement entry a link? | REQ-006, REQ-016 | Q15 |
| TC-06-T8 | NG-4 (d): do trigger entries update `auditActors`? | REQ-006, REQ-016 | Q15 |
| TC-06-P10 | REQ-014 decision 8; S3 writer; NG-3 part held | REQ-006, REQ-011, REQ-014 | Q6 |
| TC-07-D5 | QR Ph tag 59 spike | REQ-007 | Q16 |
| TC-07-X2 | QR Ph spike (sample codes) | REQ-007 | Q16 |
| TC-07-P6 | REQ-017 pop-up (S3) | REQ-007, REQ-017 | Q17 |
| TC-08-R3 | REQ-046 had no test plan | REQ-008, REQ-046 | Q5 |
| TC-08-C11 | Treasurer: first period | REQ-008 | Q18 |
| TC-08-J16 | Treasurer: first period | REQ-008 | Q18 |
| TC-08-J8 | Treasurer: first period and "as of" date | REQ-008 | Q18 |
| TC-08-J9 | Treasurer: "as of" date | REQ-008 | Q18 |
| TC-09-C5 to C10 (6 cases) | REQ-046 r2 alignment | REQ-009, REQ-046 | Q5 |
| TC-09-F10, H14, I4, I10, J12, J13 (6 cases) | REQ-046 r2 alignment | REQ-009, REQ-046 | Q5 |
| TC-09-D13 | NG-3: "As of" at midnight | REQ-009 | Q20 |
| TC-09-R1, R3, R4, R5 (4 cases) | NG-7: lot-wide void detection | REQ-009, REQ-014 | Q19 |
| TC-09-M1, M11 (2 cases) | DEF-001 | REQ-009 | Q23 |
| TC-10-C13 | Provider question | REQ-010 | Q21 |
| TC-10-K19 | NG-5: members of an inactive lot | REQ-010, REQ-004 | Q22 |
| TC-11-C9 | REQ-046 "draft" | REQ-011, REQ-046 | Q5 |
| TC-11-J5, J6, J9, J10 (4 cases) | DEF-001 | REQ-011 | Q23 |
| TC-12-B8 | DPO: REQ-012 decision 6 | REQ-012, REQ-010 | Q24 |
| TC-12-B17 | DPO: REQ-012 decision 6 | REQ-012, REQ-010 | Q24 |
| TC-13-H18 | NG-2: who enforces the title rule | REQ-013 | Q25 |
| TC-15-C10 | Owner question: notices before R2 | REQ-015 | Q26 |
| TC-15-G5 | NG-4: guard read of `config/features` | REQ-015, REQ-017 | Q27 |

Rows that group several cases list each id. Every id counts once: 82 in total.

---

## Q1. Can the admin office read household change records?

**Cases:** TC-03-M17 (1). Related: TC-06-D3 (its "payment entries" part is held), TC-02-A3.

**Why blocked.**
- REQ-003 r6, Data changes, "Change record" row: read by "Board, treasurer". UX notes, Roles: "admin office staff don't".
- REQ-006 decision 2 (approved 2026-11-28): "Treasurer and board (all entries); admin office staff too".
- REQ-002 r4 puts "Activity log" in the admin office's R1 menu.
- TC-06-D3 expects "allowed" and TC-03-M17 expects "refused". One of them must fail.
- Held with it: REQ-006 Open questions asks the HOA board whether the admin office sees **payment** entries (recommended: all).

**Options.**
- **A. REQ-006 stands: the admin office reads the whole log.** The office can answer "who changed my contact number?" and can check its own imports and invitations. The log holds lot labels and staff names, never homeowner contact details (REQ-006 decision 4). Nobody can edit the log, so reading it doesn't let anyone hide anything. Payment entries show amounts and the last 4 reference digits. The office already reads those on statements (REQ-009 r5, staff reads). M17's admin half retires, and TC-06-D3 owns the "allowed" check.
- **B. Admin office reads everything except household entries.** This keeps REQ-003's idea that the office shouldn't review itself. But the rules would need a filter on entry type, every office query would have to exclude Households, and the office would lose the records of its own day-to-day work. REQ-006 decision 2 would be reopened.
- **C. No log for the admin office.** This drops a menu item the owner approved, and the office goes back to asking the treasurer.

**Recommendation: A.** It gives the people who handle households the record of household changes, it exposes nothing new, and it keeps one simple read rule. For the board's payment-entries question, use "all" as the working default (REQ-006's recommendation) and let the board confirm.

**If picked:** REQ-003 r7 changes the readers in the Change record row to "Board, treasurer, admin office (REQ-006 decision 2)" and removes "admin office staff don't". TC-03 retires M17's admin half. The guard half stays with TC-02-B52 and the homeowner half with TC-02-B6. TC-06-D3 runs in full.

**Sol Arch check: needed.** Confirm the `auditLog` read rule is `isStaff()` for treasurer, board and admin, with no restriction by type. Confirm SA-001 says the same.

## Q2. TC-02 says payments have no REQ; they do now

**Cases (23):** TC-02-B21, B26, B28, B36, B38, B41, B49, C1 to C10, C14, D1 to D4, I10.

**Answered already.** TC-02 gap 10 dates from before REQ-008 to REQ-014 existed. TC-02 v1.1's change log says "Noticed, not changed: … REQ-010 and REQ-012 now exist". The answers are in these approved REQs:
- **Payment statuses** `pending` / `approved` / `rejected` / `voided`, with "Pending approval" on screen: REQ-010 r8 copy of record, REQ-012 Data changes, REQ-014.
- **Server checks** that only the treasurer may decide (claim and `staff/{uid}`): `decidePayment` (REQ-012 Data changes) and `voidReceipt` (REQ-014).
- **Collections and files:** `receipts/{orNo}` and `counters/or` (REQ-012, REQ-013), `bills` (REQ-008), and the screenshot path `proofs/{householdId}/{paymentId}.jpg` (REQ-010).
- **Who reads bills and payments:** REQ-009 r5 Data changes. This also answers gap 11.

**Proposal.** QA re-aligns these cases in TC-02 v1.2 to the approved REQs' names. No new decision is needed. One timing point: payments are built in S3 (REQ-010 in S2; REQ-012 to 014 in S3). REQ-002's two payment scenarios can't close at the S1 gate, so adopt QE's TC-02 finding 1. For S1, prove "refused by the server" with B34 and C12 (board writing a setting or calling `createHousehold`), and household isolation with B2 and B4. The payment cases then run in S2 and S3.

**If picked:** TC-02 v1.2 (QA), then a QE re-triage. No REQ changes.

**Sol Arch check: not needed** for the decision. QE's TC-02 finding 6 (rules read limit on the heaviest payment rule) should go to Sol Arch with the re-alignment.

## Q3. Which settings the admin office may write

**Cases:** TC-02-B19 (1).

**Answered already.**
- REQ-004 decision 6 (approved): admin office and treasurer edit invitation expiry on an "Invitations" card.
- REQ-007 r5 Data changes: `config/settings` holds the cards the admin office edits ("invitation expiry, booking pause"). Dues and QR live in `config/payment`, which only functions write.
- Booking pause is R3 (REQ-034). So in R1 the office's only writable settings are the two invitation expiry fields.

**Proposal.** B19 asserts that an admin office write of the invitation expiry fields is allowed. TC-07-M7 already plans the same positive check (Sol Arch's TC-07 must-fix 5), so B19 can become a cross-reference to it.

**If picked:** TC-02 v1.2. **Sol Arch check: not needed.**

## Q4. `redeemInvite` without a person record

**Cases:** TC-01-F20 (1).

**Answered already.** REQ-004 r6, "New in r6: follow-up from REQ-001 r4": `redeemInvite` reads `users/{uid}` in its transaction, refuses with `failed-precondition` and writes nothing. TC-04-Y2 is already Planned against it, and the coverage map says F20 and Y2 are "one test that reports both ids".

**One loose end.** REQ-004's Status cell names "r5 approved". r6 was "added at the owner's request", but its approval isn't recorded in the Status cell. Proposed: the owner confirms r6 is approved, and the BA records it.

**If picked:** REQ-004 Status line; F20 unblocked in TC-01 and the coverage map. **Sol Arch check: not needed** (Sol Arch asked for this rule).

## Q5. REQ-046 decisions not yet carried into REQ-009

**Cases (14):** TC-09-C5, C6, C7, C8, C9, C10, F10, H14, I4, I10, J12, J13; TC-11-C9; TC-08-R3.

**Answered already.** REQ-046 r2 was approved on 2026-12-07 ("Approve all as shown"), with decision 4 (who sees corrections), decision 6 (a treasurer can't correct their own household's bill) and decision 8 (status "Cancelled", not "Paid"). REQ-046's "Changes to other REQs" table lists the REQ-009 follow-up, but REQ-009 is still r6 and doesn't contain it:
- "Cancelled"
- "Corrected: {amount} ({reason})" lines
- the staff-only note line
- "{status} · {amount} left"

**Per case:**
- **TC-09 (12 cases):** REQ-009 r7 (BA) carries the decisions in. QA then re-aligns the cases. For example, C7 changes from "Paid" to "Cancelled", and I4 shows the refusal copy on the treasurer's own household.
- **TC-11-C9:** REQ-011's catalogue already has "Your {period} bill was corrected: {amount}" (line 78), which matches REQ-046's copy. Only the tag "REQ-046 draft" is stale.
- **TC-08-R3:** REQ-046 is approved and in S2 with REQ-008 (RELEASE-PLAN S2 row). The manual check of the preview's promise can be planned now. It doesn't need TC-46.

**Proposal.** The BA drafts REQ-009 r7 for the owner's approval. This is wording only: the owner has already made the decisions. Then TC-09, TC-11 and TC-08 are re-aligned.

**Overlap with REQ-046 r3:** TC-46 NG-4 asks which status word a cancelled bill gets when something was already paid. REQ-009 r7 should wait for that answer, or take it from REQ-046 r3. TC-09-H14 also holds TC-09 NG-2 (corrections on the PDF), which this draft doesn't cover.

**Sol Arch check: not needed.** These are approved decisions that Sol Arch already reviewed in REQ-046 r2.

## Q6. Board void alerts: REQ-014 approved them, REQ-011 still says "if"

**Cases:** TC-06-P10 (1). Related, not blocked: TC-14-A12, TC-11-C10, TC-11-C19, TC-11-E11.

**Answered already.**
- REQ-014 decision 8 is approved ("Yes", 2026-11-28; REQ-014 r9 made the board notice unconditional).
- REQ-011 r6 still says "only if REQ-014 decision 8 is approved" in its catalogue (line 82) and in scenario G-2 (line 225). TC-14 NG-9 (line 1518) reports this.
- TC-11-C19, E11 and TC-14-A12 already treat the alert as approved and are Planned. Only TC-06-P10 is left behind.

**Proposal.** REQ-011 r7 removes the condition in two places. TC-06-P10 becomes "Planned (S3 writer)", with its NG-3 part still held.

**The held part (TC-06 NG-3: how an alert sets the Type filter).** Recommended: Sol Arch's answer. The in-app router hands the type over in memory, a reload clears it, and nothing goes in the address. This matches REQ-006's approved rule that filters never go in the address. TC-46 NG-7 (where the board's correction notice opens) should use the same answer.

**Sol Arch check: not needed** (Sol Arch recommended NG-3's answer).

## Q7. One word for the admin office role

**Cases:** TC-02-A11 (1). **Why blocked:** TC-02 gap 7. REQ-002's copy of record uses "Admin" on the switch. Mock-up 2D and the glossary use "Admin office staff".

**Options.**
- **A. "Admin office" everywhere** (switch, Settings → Staff, menus, messages). This matches the glossary and the no-access copy ("contact the admin office"). The switch button gets 6 characters longer.
- **B. "Admin" everywhere.** Shorter, but it clashes with "the admin office" used in homeowner copy ("Pay at the admin office").

**Recommendation: A.** One word in the glossary and on screen. Homeowners already know "the admin office". TC-02-F10 (switch fits at 375 px) proves it fits.

**If picked:** REQ-002 copy of record (switch); TC-02-A11 asserts "Admin office". **Sol Arch check: not needed.**

## Q8. Does the board's Dashboard show the view-only note?

**Cases:** TC-02-E1 (1). **Why blocked:** gap 2. REQ-002 r4 doesn't say which board pages carry "View only. Board members can't change records." TC-08-A10 and TC-06-R4 already put it on Collections and the Activity log.

**Options.**
- **A. Every board page shows the note,** the Dashboard included. One rule: a board member never has to wonder whether a page is editable.
- **B. Only pages with figures or records** (Collections, Activity log). The Dashboard has no controls, so the note adds clutter.

**Recommendation: A.** It's consistent, cheap, and a board member who lands on the Dashboard first learns the rule there.

**If picked:** REQ-002 r5 adds one line to the board's row. E1 asserts the note. **Sol Arch check: not needed.**

## Q9. Can the only treasurer be downgraded?

**Cases:** TC-02-J3 (1). **Why blocked:** gap 3. REQ-002 refuses to **remove** the last treasurer, but says nothing about changing them to admin or board.

**Options.**
- **A. Refuse any change that leaves no treasurer** (removal or role change), with the same copy: "{name} is the only treasurer. Make someone else treasurer first."
- **B. Allow downgrades.** The HOA would then have no one who can approve payments until the developer grants the role again.

**Recommendation: A.** A downgrade has the same effect on money as a removal. It is also the same transaction count that Sol Arch already asked for.

**If picked:** REQ-002 r5 extends the last-treasurer scenario. J3 asserts both refusals.

**Sol Arch check: needed.** `setRole` counts treasurers inside the transaction for every change away from treasurer, not only removal.

## Q10. Removing a staff role signs a dual-role person out of their household too

**Cases:** TC-02-I9 (1). **Why blocked:** gap 4. `setRole` revokes tokens on removal or downgrade, which signs out the whole account.

**Options.**
- **A. Keep revocation for everyone.** The person signs in once more and lands in their household view. This happens rarely (at elections), and one rule for all is simpler to test.
- **B. Skip revocation when the person also belongs to a household,** and rely on the `staff/{uid}` check, which already refuses staff requests at once. No surprise sign-out, but two code paths for a security event.

**Recommendation: A.** A single extra sign-in at an election is a small cost. The uniform rule is safer.

**If picked:** REQ-002 r5 adds "and is signed out once; after signing in they see their household" to the removal scenario. I9's sign-out half asserts it.

**Sol Arch check: needed.** Confirm revocation and the `staff/{uid}` check together leave household reads working after sign-in.

## Q11. Alert on every role change

**Cases:** TC-02-H17 (1). **Why blocked:** gap 9. SA-001 §8.3 says to alert the owner on every `setRole` run. REQ-002 has no acceptance criterion for it.

**Options.**
- **A. In-app notice to every board member** for each grant, change or removal: who, which role, the board request it cites. This uses REQ-011's helper, at about 0 days. The board asked for the change, so the board learns at once if a change happened that it didn't ask for.
- **B. An operations alert to the project owner** (a log-based email from Google Cloud), outside the app. Cheap, but the HOA never sees it.
- **C. No alert.** The Roles entries in the activity log are enough.

**Recommendation: A.** It is the same pattern the owner approved for voids (REQ-014 decision 8) and corrections (REQ-046 decision 7). B can be added as well, at almost no cost.

**If picked:** REQ-002 r5 adds a scenario. REQ-011 r7 adds an event code. H17 asserts one notice per board member per run.

**Sol Arch check: needed.** `setRole` writes notifications, and the notification ids must be deterministic.

## Q12. Which view a dual-role person sees after a reload

**Cases:** TC-02-F11 (1). **Why blocked:** gap 13.

**Options.**
- **A. Always the staff view** after a reload or sign-in.
- **B. A reload keeps the current view for this tab; a new sign-in starts in the staff view.** The view is remembered for the tab only, and it only chooses between roles the person already holds. TC-02-L3 still proves that storage grants no role.
- **C. Remember the view across sign-ins.**

**Recommendation: B.** A treasurer checking her own statement isn't thrown back to staff pages by a reload. A shared office computer never opens in someone's household view.

**If picked:** REQ-002 r5 adds one UX line. F11 asserts B. **Sol Arch check: not needed** (screen state only, not a permission).

## Q13. What "Undo" on the deactivate toast does

**Cases:** TC-03-H23 (1). **Why blocked:**
- TC-03 NG8: does Undo reactivate at once, or show the Reactivate confirm? Which change records does it write?
- TC-03 NG16: does Undo reset `activeSince`? After Undo, an invitation stays cancelled (REQ-003 r6, "for good").

**Options.**
- **A. Undo reactivates at once, with no confirm.** It restores the earlier `activeSince`, and both change records stay (deactivated, then reactivated). The toast after Undo says the invitation must be sent again. Cost: a server-checked 10-second window, or a stored earlier value. The invitation part means Undo doesn't fully undo.
- **B. Remove Undo from the toast.** Deactivate already asks first, and a mistake is fixed with "Reactivate", which also asks first. Every rule is already defined (reactivation sets `activeSince`). Downside: one more step after a mistake. Deactivation is now rare, because it needs no one linked.

**Recommendation: B.** An "Undo" that can't bring back the invitation would mislead the office. The confirm already guards the action, and B removes two open questions and a server check.

**If picked:** REQ-003 r7 changes the toast to "{lot} deactivated." with no Undo. TC-03-H23 retires, K33's wording changes, and H31's NG16 part closes.

**Sol Arch check: needed only for A** (`activeSince` and the undo window).

## Q14. Does the lot key include the phase?

**Cases (4):** TC-03-C27, C28, C29, Q2. **Kind:** external. The admin office has not said whether block numbers repeat across phases (REQ-003 decision 2). REQ-003 says "building the import waits for it".

**Working default.**
- **A. Key without the phase** (`B04-L12`, phase optional). The four cases are written for this. The import preview already refuses two rows with the same Block and Lot as "appears more than once in the file". So if blocks do repeat, the first preview of the real list shows it **before anything is saved**. The rule changes from "the build waits" to "**committing real data waits**" for the answer.
- **B. Key with the phase** (`P1-B04-L12`, phase required). Safe if blocks repeat. But the office must fill in Phase for every one of 623+ rows, and the treasurer hasn't yet said how many phases there are.

**Recommendation: A** as the working default. Development isn't held, and the real list itself shows the answer. **Who confirms:** the admin office, before the first real import is committed. A non-app shortcut: ask the office for the lot list the import needs anyway, and check it for repeated Block and Lot.

**If picked:** REQ-003 r7 changes decision 2's timing. The four cases get layers.

**Sol Arch check: needed.** This is the key format of `lots/{lotKey}`. Confirm that changing it before real data is committed costs nothing.

## Q15. Announcement entries in the activity log

**Cases (2):** TC-06-M8 (NG-4 b), TC-06-T8 (NG-4 d). Same question as TC-16 NG-2 (part held in TC-16-A15, G22, H14).

**Why blocked.**
- (b) REQ-016 r5 says each entry "opens the announcement for staff". REQ-006 entries are plain sentences, and a deleted announcement can't be opened.
- (d) REQ-016's entries are written by a trigger. Does the trigger update `auditActors`, so that the poster appears in the Person filter?

**Options for (b).**
- **A. Plain sentence, like every other entry.** No extra read, and deleted announcements are no problem. The reader matches the entry to the Announcements list by its date.
- **B. A link for "posted" and "edited" while the announcement exists; "deleted" stays plain.** Easier for the board to see what was posted, but each entry needs an extra read or a stored state.

**Options for (d).**
- **A. Yes:** the trigger uses the shared audit helper, which upserts `auditActors` in the same transaction.
- **B. No:** someone whose only entries are announcements can't be picked in the Person filter.

**Recommendation: (b) A and (d) A.** The log stays one consistent list. Links from entries can come later for every type at once. The Person filter should find everyone who did something.

**If picked:** REQ-016 r7 removes "each opening the announcement" and adds "updates `auditActors`". TC-06-M8 and T8 run. TC-16-A15, G22 and H14 lose their held part.

**Sol Arch check: needed.** The trigger, the helper's transaction and `auditActors` writes.

## Q16. Do real QR Ph codes carry a payee name (tag 59)?

**Cases (2):** TC-07-D5, TC-07-X2. **Kind:** spike. REQ-007 Open questions asks for a 15-minute decode of the HOA's real QR, or GCash, Maya and bank samples. Sol Arch marked it Uncertain.

**Working default.** REQ-007 already defines both outcomes: show "This QR code says it pays: {name}" when tag 59 is present, and the "couldn't read a name" line when it isn't. It never blocks. So:
- **D5 runs now** at Unit with a made-up payload that includes tag 59. The spike only tells us which line the HOA's real code will show.
- **X2 waits** for sample codes made for testing, never a live account.

**Who confirms:** the developer, with the treasurer's QR, before build. Development is on hold, so the spike waits with it.

**If picked:** TC-07 removes D5's tag. X2 stays Blocked on the spike. **Sol Arch check: not needed** (no data change).

## Q17. Announcement pop-up not built until S3

**Cases:** TC-07-P6 (1). **Kind:** sequencing, not a requirement gap. P6 needs REQ-017's pop-up, which is S3. TC-08-P8 has the same dependency and is "Planned (needs REQ-017, S3)".

**Proposal.** Mark P6 "Planned (needs REQ-017, S3)" to match P8. It runs once S3's pop-up exists. **Sol Arch check: not needed.**

## Q18. First billing period and opening balance "as of" date

**Cases (4):** TC-08-C11, J16, J8, J9. **Kind:** external values, plus a silent gap.
- REQ-008 Open questions asks the treasurer which period is billed first and what date opening balances are "as of".
- REQ-008 stores `config/billing.firstPeriod` and uses the "as of" date as the opening bill's due date. But no screen says **where** the treasurer enters either value. Sol Arch's change 3 asked for "Choose the first period to bill" and it wasn't written.

**Options.**
- **A. The treasurer enters both** on the opening-balances card, and the first period also on the "Start with everyone at ₱0.00" confirm. "Balances as of" defaults to the last day of the previous month, and "First month to bill" defaults to the month after it. Both are shown in the confirm and saved in `config/billing`.
- **B. Fixed rules, no fields.** The first period is the month after the load is committed, and "as of" is the last day of the month of the commit. Cheaper, but the "as of" date may not match the date on the HOA's own spreadsheet, so balances would be labelled with the wrong date.

**Recommendation: A.** The treasurer knows the date the old balances were worked out. A wrong "as of" date makes a household look overdue for the wrong length of time. The tests use fixed values either way, so they run once the mechanism is written.

**Who confirms the real values:** the treasurer, at go-live. Testing doesn't wait for that.

**If picked:** REQ-008 r7 adds the two fields, a scenario and the copy. The four cases assert the defaults and the stored values.

**Sol Arch check: needed.** This adds a stored "as of" date to `config/billing`, which sets the opening bill's due date, overdue status and R2 aging.

## Q19. How the statement knows a lot has a void

**Cases (4):** TC-09-R1, R3, R4, R5. **Why blocked:** TC-09 NG-7. The receipts note shows "once the lot has at least one voided payment" (REQ-009 r5). The page reads only the first 10 payments, so it can't see a void further down.

**Options.**
- **A. `voidedCount` on `households/{id}`,** kept by `voidReceipt` in the same transaction. The page's existing listener delivers it, so there are no extra reads, and R5 (a live update) comes free. Missing means 0, and there are no voids before launch, so no back-fill is needed.
- **B. A `limit(1)` query** for voided payments. One extra read per open, a new index, and a second listener for live updates.
- **C. Always show the note.** Free, but 99% of homeowners would read an explanation that doesn't apply to them.

**Recommendation: A.** It is the cheapest, it is accurate, and it is what Sol Arch recommended.

**If picked:** REQ-009 r7 and REQ-014 add the field. The four cases run.

**Sol Arch check: needed.** This adds a field to the household record and a write to the money path in `voidReceipt`.

## Q20. Does "As of" change at midnight on an open statement?

**Cases:** TC-09-D13 (1). **Why blocked:** TC-09 NG-3. REQ-009 r5 recalculates statuses at Manila midnight but doesn't say whether the "As of" line moves too.

**Options.**
- **A. Yes, the same timer moves "As of".** The screen never says "As of Dec 31" while showing January's overdue status.
- **B. No, it moves only on reload.**

**Recommendation: A.** The page shouldn't contradict itself. Sol Arch recommends it, and the PDF already takes the new date.

**If picked:** REQ-009 r7 adds one line to the midnight scenario. **Sol Arch check: not needed** (on screen only; Sol Arch proposed it). TC-16 NG-11 (the live banner across midnight) is a similar question for S3.

## Q21. Do e-wallet reference numbers repeat across providers?

**Cases:** TC-10-C13 (1). **Kind:** external. REQ-010 says the treasurer must answer "before build", from the collection account's statements. If references repeat, the key becomes `{provider}_{ref}` and the form gains a provider field.

**Options.**
- **A. Single key** (as written now). Homeowners type the reference only. If two providers ever issue the same number, the second payer is refused with the duplicate message and contacts the office. That causes annoyance, but no money is lost.
- **B. `{provider}_{ref}` from the start.** Safe if repeats happen. But each of 623+ households picks a provider every month, and a wrong pick weakens the duplicate guard.

**Recommendation: A** as the working default, with C13 written for the single key ("Expected (single-key design)" already exists). Not verified: I have found no published source on whether Philippine providers' reference numbers overlap. **Who confirms:** the treasurer, from a few months of statements, before build. If the answer is "yes", switch to B before any real data exists.

**Sol Arch check: needed.** The `paymentRefs` key format. Changing it later means a migration.

## Q22. Members of an inactive lot (legacy data only)

**Cases:** TC-10-K19 (1). **Why blocked:** TC-10 NG-5. REQ-010 has a scenario for a lot deactivated while a member has the form open. Under REQ-004 decision 9 (c), deactivation is refused while anyone is linked, so the app can't create that state. Only seeded or legacy data can.

**Options.**
- **A. Keep the rule as written.** Members keep reading their own payments (it's their money history). Submitting stays refused, and no notice is shown. Keep REQ-010's scenario as a server guard for legacy data.
- **B. Refuse all reads once the lot is inactive.** An extra rules read on every payment read, and people lose access to their own records.

**Recommendation: A.** No cost, no data hidden from its owners, and the state should never happen through the app.

**If picked:** REQ-010 r10 notes "server guard for legacy data only". K19 asserts reads allowed.

**Sol Arch check: needed** (light). Confirm that no rule checks `active` on reads, and that a data check can list any linked inactive lot before launch.

## Q23. DEF-001: no viewport meta tag

**Cases (6):** TC-09-M1, M11; TC-11-J5, J6, J9, J10. **Kind:** defect. DEF-001 is in the mock-up `index.html`. The fix is app code, which waits for the development hold (TECH-DEBT-REGISTER TD-007).

**Proposal.** Make "the app shell has the viewport meta tag" a build condition of the real app's shell (S1), so that ported screens never inherit the defect. Mark these six "Planned · fails until DEF-001 is fixed", as TC-03, TC-07 and TC-12 already do. They are not blocked on a decision.

**Who:** Dev, when the hold lifts. **Sol Arch check: not needed.**

## Q24. DPO confirmation of screenshot access

**Cases (2):** TC-12-B8, TC-12-B17. **Kind:** external.
- REQ-012 decision 6 and REQ-010 decision 3 (b) are approved by the owner: "the person who uploaded it, and treasurer-role holders" only.
- REQ-010 lists "confirm decision 3 option (b)" for the DPO.
- B8 also notes that SA-001's Storage row still lists admin for `proofs/…`.

**Working default.** Build and test the approved, stricter rule now. Mark B8 and B17 "Pending DPO, not blocking", as TC-09 and TC-11 do and as TC-10-K3 (the same test as B17) already is. If the DPO widens access, a rule is loosened later. That is safer than starting wide and having to narrow.

**Who confirms:** the DPO. **Sol Arch check: needed.** Correct SA-001's Storage row for `proofs/` to remove admin.

## Q25. Who enforces the receipt title's 1 to 60 characters?

**Cases:** TC-13-H18 (1). **Why blocked:** TC-13 NG-2. REQ-013 says "Title required, 1–60 characters, trimmed", in `config/settings`, "Treasurer, in Settings". It doesn't say whether the server refuses a blank title written directly. A blank title would be copied onto an official receipt.

**Options.**
- **A. The server enforces it.** The title is saved through a treasurer-only callable that checks it, like `saveDuesSettings`. As a backstop, `decidePayment` refuses to approve while the title is blank.
- **B. The form only.** A direct write could leave every new receipt without a title.

**Recommendation: A.** A receipt is the HOA's official record. Also, `config/settings` is the document the admin office writes (Q3), so a rule that relied on the form alone could let the office change the receipt title.

**If picked:** REQ-013 r8 updates the Data row and adds a refusal scenario. H18 asserts refusal at the server.

**Sol Arch check: needed.** Where the receipt settings live (`config/settings` or `config/payment`), the callable, and the `decidePayment` check.

## Q26. Does the overdue alert mention notices before notices exist?

**Cases:** TC-15-C10 (1). **Kind:** owner question, still open in REQ-015 r5. The copy of record says "Please settle your balance to avoid further notices." Collection notices arrive in R2 (story 20).

**Options.**
- **A. Leave the line out until R2.** R1's copy only promises what R1 does.
- **B. Keep it.** It nudges payment, but it warns of something the HOA can't yet send.

**Recommendation: A** (REQ-015's own recommendation). The warning stays honest, and R2 adds the line with the notices. **Who confirms:** owner.

**If picked:** REQ-015 r6 moves the line to R2. C10 asserts no second line in R1. **Sol Arch check: not needed.**

## Q27. May a guard read `config/features`?

**Cases:** TC-15-G5 (1). **Why blocked:** TC-15 NG-4. REQ-015 lets "members of a household and staff" read `config/features`. REQ-017 G-6 limits other staff reads to admin, treasurer and board.

**Options.**
- **A. Refuse guards.** Deny by default. Guards have no homeowner tiles in R1. A guard who also belongs to a household reads it as a member.
- **B. Allow all staff, guards included.** Harmless data, and the R4 gate app might use flags.

**Recommendation: A.** Nobody needs it in R1. The R4 gate REQ can widen it if it ever does.

**If picked:** REQ-015 r6 Data row says "admin, treasurer, board". G5 asserts refusal. **Sol Arch check: needed** (rules).

---

## Waits on R2+

- TC-02-E3: a board member opening Accounting sees collections and expenses (REQ-022 to 024).
- TC-02-E4: Accounting has no "Save expense", "Delete" or "Approve" control for the board.
- TC-02-E5: a board member's direct request to save an expense is refused.

## Cases with one part held (S3)

Listed only: each case runs now without the part named. Where a gap is the same question as a Q above, it says so.

| TC and gap | Question in one line | Cases |
|---|---|---|
| TC-12 NG-1 | Re-linked submitter: "made before you joined" or not? | H7 |
| TC-12 NG-2 | Is "Needs another treasurer" age-based only? | C27 |
| TC-12 NG-3 | "Balance now" wording when the lot is in credit | B18 |
| TC-12 NG-4 | Reject toast when no one is linked | H1 |
| TC-12 NG-5 | Reject dialog after a changed-since-opened reload | F16 |
| TC-12 NG-6 | Copy when a treasurer reverses her own decision | F18 |
| TC-12 NG-7 | Rejection reason readable through the SDK by later members (DPO, with REQ-010 decision 7) | D22 |
| TC-13 NG-3 | Receipt line wording for an opening balance | B20 |
| TC-13 NG-4 | How the 95% warning joins REQ-012's toast and Approvals page | H5, H20 |
| TC-13 NG-5 | Banner copy once receipt numbers have run out | H24 |
| TC-14 NG-1 | Reinstatement and the reference reservation | K4, N9 |
| TC-14 NG-2 | Reinstated payment's pending total and submitter | N5, N11 |
| TC-14 NG-3 | Reinstatement script run twice; its log entry | N7, N8 |
| TC-14 NG-4 | What the household sees of a reinstated payment | N12 |
| TC-14 NG-5 | Treasurer's file buttons while the void copy prepares or fails | E17 |
| TC-14 NG-7 | Note for a submitter who is still a member | J10 |
| TC-14 NG-8 | Retry toast: stored balance or current balance | H9, H14 |
| TC-14 NG-10 | Entry path to the review route from the staff statement | D5 |
| TC-15 NG-1 | Is the announcements card live; does it share the banner's query? | E4, L6 |
| TC-15 NG-2 | Overdue opening balance on the alert; "months" or "periods" | C14, C16, K6 |
| TC-15 NG-3 | What replaces "Pay with QR" when no QR is set up | B19 |
| TC-15 NG-5 | "Important" label on the dashboard card | E9 |
| TC-15 NG-7 | Two wordings for one load failure (same as TC-16 NG-5) | F4 |
| TC-16 NG-2 | What an activity-log entry opens: **same as Q15 (b)** | A15, G22, H14 |
| TC-16 NG-3 | Editing an announcement more than 90 days old | G24 |
| TC-16 NG-4 | "Show more" at the end of the list; failure copy | K3, K5, K8 |
| TC-16 NG-6 | Leave confirm for unsaved edits | L11 |
| TC-16 NG-7 | Copy for an edit refused by the "Got it" lock | G19 |
| TC-16 NG-8 | Edit in the moment before the trigger counts (same as TC-17 NG-1) | G19 |
| TC-16 NG-9 | Should edits alert other staff, like posts? | N15 |
| TC-16 NG-10 | Delete confirm wording | H13 |
| TC-16 NG-11 | Live banner across Manila midnight (similar pattern to Q20) | C12 |
| TC-16 NG-12 | Do edit rules re-check lengths and dates? | B17, G25 |
| TC-17 NG-1 | Edit in the moment before the trigger counts (same as TC-16 NG-8) | L9 |
| TC-17 NG-3 | Important announcement posted mid-session | D8 |
| TC-17 NG-4 | Focus after the pop-up loses its last item | D12 |
| TC-17 NG-5 | Footer once per announcement, and the 600-character fit | A10, K4 |

Count: TC-12 7, TC-13 4, TC-14 12, TC-15 8, TC-16 14, TC-17 5 = **50 cases**. TC-16-G19 holds two gaps and is counted once.

**Overlap with REQ-046 r3 (TC-46 NG-1 to NG-19, left to that session):**
- TC-46 NG-4 (status after cancelling a paid bill) feeds Q5's REQ-009 r7.
- TC-46 NG-7 (where the board's correction notice opens) should follow Q6's NG-3 answer.
- No other TC-46 gap matches a Q here.

## Owner decision (2026-12-13)

The question put to the owner was: "accept all 23 recommendations with Sol Arch's changes, including Q25 (the receipt title moves to its own treasurer-only settings record)?"

The owner answered: **"Accept all (Recommended)"**.

What this means:
- **Accepted:** all 23 decisions below (Q1 to Q27), each as recommended, and with Sol Arch's changes where the italic note gives one. For Q25, the receipt title moves to `config/receipt`, which only the treasurer writes, through `saveReceiptSettings`.
- **Working defaults until someone else confirms:**
  - Q14, the lot key without the phase: the admin office confirms before real data is imported.
  - Q21, the single reference key: the treasurer confirms before go-live.
  - Q24, the stricter screenshot rule: the DPO confirms. Until then the cases stay "pending, not blocking".
- **Next:** the BA revises each affected REQ once. Each revision covers these answers and REQ-046 r3.1's follow-ups. The BA starts when REQ-046 r3.1 is on `main`. Sol Arch reviews where architecture is touched, and the owner approves. QA re-aligns the test plans only after that approval. REQ-022 and REQ-024 (R2, paused) are left out.

## Questions for the owner

Where Sol Arch's draft check differs from the BA, the note in italics says how. Details are in the last section. All are accepted: see **Owner decision** above.

1. **Q1:** the admin office reads the whole activity log, as REQ-006 decision 2 says; REQ-003 aligns. Recommended: yes.
2. **Q2 to Q6:** no new decisions. Approve the BA aligning REQ-009 (r7), REQ-011 (r7) and REQ-004's status line, and QA re-aligning TC-01, 02, 06, 08, 09 and 11. Recommended: yes.
3. **Q7:** "Admin office" is the one word for the role everywhere. Recommended: yes.
4. **Q8:** every board page, the Dashboard included, shows the view-only note. Recommended: yes.
5. **Q9:** refuse any role change that leaves no treasurer. Recommended: yes. *Sol Arch: supports with changes. Count treasurers inside the `setRole` transaction, and on failure refuse access, never grant it.*
6. **Q10:** keep sign-out on removal for everyone, including staff who are also homeowners. Recommended: yes. *Sol Arch: sign-out takes effect at the next token refresh, up to 1 hour later, so the wording can't say "at once" unless the app forces a refresh.*
7. **Q11:** every board member gets an in-app notice of each role change. Recommended: yes. *Sol Arch: also keep the owner alert, which SA-001 §8.3 already requires. It is not optional.*
8. **Q12:** a reload keeps the current view for that tab; a new sign-in starts in the staff view. Recommended: yes.
9. **Q13:** remove "Undo" from the deactivate toast; use "Reactivate". Recommended: yes.
10. **Q14:** working default is a lot key without the phase; the admin office confirms before real data is imported. Recommended: yes. *Sol Arch: the import preview needs a check for the same lot in two phases.*
11. **Q15:** announcement log entries are plain sentences, and their writer updates the Person list. Recommended: yes. *Sol Arch: a trigger writes in its own transaction, keyed by event id, so REQ-006's "same transaction" wording needs an exception.*
12. **Q16:** run TC-07-D5 now with a test code; the 15-minute spike waits for Dev. Recommended: yes.
13. **Q17:** TC-07-P6 becomes Planned for S3, like TC-08-P8. Recommended: yes.
14. **Q18:** the treasurer enters "Balances as of" and "First month to bill", with defaults. Recommended: yes. *Sol Arch: store `config/billing.openingAsOf`, set once with the opening-balance load, and check the dates on the server.*
15. **Q19:** a `voidedCount` on each household tells the statement there was a void. Recommended: yes.
16. **Q20:** the midnight timer also moves "As of". Recommended: yes.
17. **Q21:** working default is a single reference key; the treasurer confirms before build. Recommended: yes. *Sol Arch: the answer is needed before go-live, because old references can't be migrated later.*
18. **Q22:** members of a legacy inactive lot keep reading their own payments. Recommended: yes.
19. **Q23:** DEF-001 cases become "Planned, fails until fixed"; the viewport tag is a shell build condition. Recommended: yes.
20. **Q24:** build the approved, stricter screenshot rule now; DPO pending, not blocking. Recommended: yes.
21. **Q25:** the server enforces the receipt title, and approval refuses a blank title. Recommended: yes. *Sol Arch disagrees on where the title is stored. It can't stay in `config/settings`, which only the admin office writes. Move it to a new `config/receipt`, written by a treasurer-only `saveReceiptSettings`.*
22. **Q26:** no "notices" line on the overdue alert until R2. Recommended: yes.
23. **Q27:** guards can't read `config/features`. Recommended: yes.

## Sol Arch check (draft)

Draft by Sol Arch, 2026-12-13. Not approved: it stays a draft until the owner writes "APPROVED — FINAL".

Read against `main` at `b2eb557`: SA-001 (Final, r6) §3, §4.2, §8.1 to §8.3; the Data changes and Sol Arch review sections of REQ-002, 003, 006, 007, 008, 009, 010, 011, 013, 014, 015 and 016; LEARNINGS L-004, L-009, L-010 and L-012. No code exists yet, so every rule named below is a design statement for Dev and the rules tests, not something already built. SA-001 is Final, so each "SA-001 follow-up" below goes into one SA-001 r7 draft for the owner's approval.

| Q | Verdict | One-line reason |
|---|---|---|
| Q1 | Supports | REQ-006 already sets the read rule; one rule with no type filter is cheaper and safer than B |
| Q2 (extra) | Supports | No decision; the rules read-limit check (QE finding 6) rides with the TC-02 re-alignment |
| Q3 (extra) | Supports | Matches REQ-007's closed key list on `config/settings`; see Q25, which must stay out of it |
| Q9 | Supports with changes | Count inside the `setRole` transaction for any change away from treasurer; state the claim-write order |
| Q10 | Supports with changes | Household reads survive; but the sign-out lands at the next token refresh (up to 1 hour), so the copy must not say "at once" |
| Q11 | Supports with changes | Do A **and** keep B: SA-001 §8.3 already requires the owner alert; ids `roleset_{auditEntryId}_{uid}` |
| Q13 | Supports B | A needs a new stored field, a server time window and still can't restore the invitation |
| Q14 | Supports with changes | Free before commit; but a phase-by-phase import would hide repeats as "already in the directory", so add one preview check |
| Q15 | Supports with changes | (b) A and (d) A, but a trigger can't join the client's write transaction: the helper runs its own, keyed by event id |
| Q18 | Supports with changes | Store `config/billing.openingAsOf`, set once with `firstPeriod` in the commit transaction, with server-side date checks |
| Q19 | Supports | `households.voidedCount` in the `voidReceipt` transaction; no extra reads; reinstatement leaves it unchanged |
| Q21 | Supports with changes | Single key is fine as a default, but the decision must land before real data, and the refused second payer has no R1 path |
| Q22 | Supports | Read rules check membership, not `active`; add the data check to the go-live checklist |
| Q24 | Supports with changes | Two SA-001 rows are wrong, not one: Storage `proofs/` **and** §8.2 "Own household + staff" |
| Q25 | Supports with changes | Server enforcement yes, but the title can't live in `config/settings`: move receipt settings to a functions-only `config/receipt` |
| Q27 | Supports | Rule: member via `memberOf/{uid}`, or staff role admin, treasurer or board (claim and `staff/{uid}`) |

### Q1. Admin office reads the activity log

**Supports.** REQ-006 Data changes already set it: no client writes; read for `isStaff()` (claim **and** `staff/{uid}`, L-004) with role treasurer, board or admin. Same rule for `auditActors`; `lots` is already readable by the office (REQ-003 r5).
- The rule must be a role list, not a bare `isStaff()`: a guard holds a staff claim too and must be refused. The rules tests cover a guard and a removed admin whose token is still valid.
- Option B would need `resource.data.type != 'households'` in the rule and the same filter on every office query (rules are not filters), plus composite indexes with `type` first. A is cheaper and has nothing to get wrong.
- Payment entries hold `amountCentavos` and `refLast4` only (REQ-006), no personal data, so "all" for the board's question adds no exposure.
- **SA-001 follow-up:** SA-001 never names the `auditLog` readers (§4.2 lists the collection only; §8.2 row has no reader). Add "treasurer, board, admin office; guard and homeowner refused" for `auditLog` and `auditActors`.

### Q2 (extra). Payment cases in TC-02

**Supports.** No architecture decision. One check to do with the re-alignment: the heaviest payment rule (member check, `staff/{uid}`, `memberOf/{uid}`, payment lookups) must stay within the rules engine's per-request limit on `get()`/`exists()` calls. I'll confirm the limit on the Firebase rules page when QE's finding 6 arrives; not quoted here unfetched.

### Q3 (extra). Office settings writes

**Supports.** REQ-007 r5 G-15 makes `config/settings` a closed key list (invitation expiry, later booking pause), so an office write of anything else is refused by rules. This is the reason Q25's receipt fields cannot go there.

### Q9. Only treasurer downgraded

**Supports with changes.** In `setRole`, one transaction reads `staff` where `role == 'treasurer'` and the target's `staff/{uid}`, and refuses when the target is a treasurer, the new role is anything other than treasurer (including none), and the count is 1. Two concurrent downgrades of the last two treasurers both read both documents, so one transaction retries and is refused (CS-8 concurrency test).
- State the order: the transaction (`staff/{uid}` plus the `role.set` audit entry) first, then the custom claim, then token revocation. A failure after the transaction leaves claim and document disagreeing, which `isStaff()` treats as "refused", so it fails closed; re-running the script repairs it.
- **SA-001 follow-up:** §3 (line 159) and §8.1 say "refuses to remove the last treasurer". Change to "refuses any change that leaves no treasurer".

### Q10. Sign-out of a dual-role person

**Supports with changes.** Household access survives: `isMember()` checks `members/{hh}_{uid}` and `memberOf/{uid}`, never the role claim, so after signing in again the household view works. But the BA's scenario wording needs care:
- Revoking refresh tokens does **not** end the current ID token (L-004). The person is refused on staff screens at once (`staff/{uid}`), and is signed out only when the browser next refreshes its token, up to about an hour later. Write the scenario as "staff pages are refused at once; they are signed out within the hour, or at once if the app forces a token refresh".
- Recommended (cheap): when a staff request is refused with permission-denied, the app calls `getIdToken(true)`; after revocation that fails and the app signs out. Then "signed out once" happens at once and is testable on the emulator.
- After sign-in, the new token has no role claim, so Q12's "a new sign-in starts in the staff view" must fall back to the household view when no role is held.

### Q11. Alert on every role change

**Supports with changes.** Do A **and** B, not A with B optional: SA-001 §8.3 already requires "Every `setRole` call alerts the owner" (a log-based alert), and B is the only alert while there is no board member yet (the first treasurer is created before any board).
- `setRole` writes the notices through REQ-011's `notify()` helper **in the same transaction** as `staff/{uid}` and the audit entry. Id `roleset_{auditEntryId}_{uid}` (REQ-011 format `{eventCode}_{sourceId}_{uid}`), so a re-run writes nothing twice. `householdId: null`, `link: 'activity'`, parameters are staff names and role only, no contact details.
- Recipients: board members as they are **after** the change, looked up inside the transaction. Say in REQ-002 whether a person removed from the board gets the notice of their own removal (recommended: no).
- H17 asserts one notice per board member per run, and zero duplicates after a repeated run.

### Q13. Undo on the deactivate toast

**Supports B (remove Undo).** Option A would need a stored `previousActiveSince` and `deactivatedAt` on `households/{id}`, a server-checked 10-second window in `setHouseholdActive`, and a rule for a billing run that started inside the window (REQ-008 bills only households active before the run). It still can't bring back the cancelled invitations. B uses only existing rules: reactivation sets `activeSince`.

### Q14. Lot key and the phase

**Supports with changes.** Cost check: `households/{id}` is not keyed by the lot key, and bills, payments and log entries carry `householdId` and `lotLabel`, not `lotKey` (grep: `lotKey` appears in R1 only in REQ-003; REQ-018 and REQ-031 use it later). So changing the format before real data is free (delete the seeded test data). After real data it is a bounded script over `lots/{lotKey}` and `households.lotKey` (about 1,250 writes), not a rewrite of every record as REQ-003 decision 2 says. Still settle it before commit.
- The "appears more than once in the file" check only catches repeats within one file. If the office imports Phase 1 and later Phase 2, a repeated Block and Lot reads "Already in the directory, skipped", which looks normal. Add a preview reason when the existing lot has a **different** Phase: "Blk 4 Lot 12 is already in the directory under Phase 1." No new read: the commit already reads `lots/{lotKey}` and the household.
- **SA-001 follow-up:** §4.2 lot key stays provisional until the office answers; note "commit of real data waits", not "build waits".

### Q15. Announcement entries in the log

**Supports with changes.** (b) A and (d) A, as REQ-016 already routes the trigger through REQ-006's helper. One correction: REQ-006 says the helper writes "in the same transaction as the change", but a trigger runs after the client's write and can't join it.
- The trigger `onDocumentWritten(announcements/{id})`, with retries on, runs **its own** transaction: `create` `auditLog/{eventId}` (a repeat delivery finds it and writes nothing), upsert `auditActors/{uid}` (`lastAt` only moves forward), and for a post the `annpost_` notices. The actor name and role come from `staff/{postedBy|editedBy|deletedBy}`, read in that transaction.
- REQ-006's nightly missing-entry check stays the backstop. (b) A adds no reads. REQ-006 needs the "Announcements" type in its filter list (REQ-016 already asks).

### Q18. First period and "as of" date

**Supports with changes.** The opening bill's `dueDate` is already the "as of" date (REQ-008 Data changes), so the new item is a stored fact, which L-009 allows: overdue is still worked out at read time.
- Add `config/billing.openingAsOf` (`YYYY-MM-DD`, Asia/Manila). `commitOpeningBalances` writes it and `firstPeriod` in **the same transaction** that sets `openingClosed`, so a double press or a second device is refused (two-guard rule). `startAtZero` writes `firstPeriod` only.
- Server checks, not only the form: `openingAsOf` no later than today (Manila); `firstPeriod` later than the month of `openingAsOf` and no later than the month after today. Both can't be changed after commit (no client writes; REQ-008 G-16 read rules unchanged).
- Copy point for the BA: if `firstPeriod` is more than a month after `openingAsOf`, the months in between are never billed. Show that in the confirm.
- **SA-001 follow-up:** add `config/billing` and its fields to §4.2.

### Q19. Lot-wide void flag

**Supports.** `households/{id}.voidedCount` (integer, missing means 0), incremented in the `voidReceipt` transaction that already recalculates `paidCentavos`, `balanceCentavos` and `openBills` (REQ-014), so no new contention and no extra reads. Not client-writable (household rules already refuse client writes to totals).
- L-010 check: no other function in REQ-010 to REQ-014 sets a payment to voided; `reinstatePayment` creates a new pending payment and leaves the void in place, so the count correctly stays. Option B would add an index and a second listener per open.
- **SA-001 follow-up:** add the field to `households` in §4.2.

### Q21. Reference number key

**Supports with changes.** `paymentRefs/{normalisedRef}` (REQ-010) is fine as the working default. Two changes:
- Build the key in one shared function (for example `refKey()` in `shared/domain`) used by `submitPayment`, `decidePayment` and `reinstatePayment`, so a switch is one change. A switch **after** real data can't be migrated cleanly: old reservations have no provider, so the answer must come before go-live, not just "before build".
- Gap for the BA: under the single key, a genuine second payer with a colliding number is refused and "contacts the office", but R1 has no way for the office or treasurer to record that payment. Either accept it as a known limit or name the developer-script exception, as `reinstatePayment` does.

### Q22. Members of an inactive lot

**Supports.** Payment read rules check membership only; `active` is checked in `submitPayment`'s transaction (REQ-010 server validation), so A costs nothing. The data check: an Admin SDK script reads `households` where `active == false` (single-field index) and lists any with `memberCount > 0`. Put it on the go-live checklist beside REQ-008's go-live script; it should return none, because `setHouseholdActive` refuses deactivation while anyone is linked.

### Q24. Screenshot access

**Supports with changes.** Building the stricter rule now is right. REQ-010 r8 has the rule: read when `metadata.uploaderUid == request.auth.uid` and `firestore.exists(members/{householdId}_{uid})`, or `firestore.get(staff/{uid}).role == 'treasurer'` with the treasurer claim. Each cross-service lookup is a billed Firestore read on every screenshot open.
- **SA-001 follow-up, two rows, not one:** the Storage row for `proofs/` reads "that household, admin, treasurer" (wrong on both "household" and "admin"); change it to "the uploader while still a member, and the treasurer". §8.2's "Payment screenshots: Own household + staff" also needs the same change.

### Q25. Receipt title enforcement

**Supports with changes.** Server enforcement is right, but the location in REQ-013 can't stand: REQ-013 puts the title in `config/settings`, which REQ-007 G-15 limits to a closed list of admin-office keys. Either the treasurer's save is refused, or adding the key lets the office change the official receipt's title.
- Move title, `printNotBirNotice`, `hoaTin` and `hoaAddress` to a new `config/receipt`, functions-only write, read by staff and functions. Not `config/payment`: every signed-in person reads that, and sharing its `updatedAt` concurrency check would make the dues card and the receipt card refuse each other's saves.
- New callable `saveReceiptSettings`, treasurer only (`staff/{uid}`, L-004): trims, checks 1 to 60 characters (length before any pattern), takes `seenUpdatedAt`, and writes the `settings.*` audit entry in the same transaction (SA-001 §8.3).
- Backstop: `decidePayment` already reads the receipt settings for the snapshot; it refuses approval when the trimmed title is empty, with copy for the BA, for example "Add a receipt title in Settings before approving."
- **SA-001 follow-up:** add `config/receipt` to §4.2. REQ-013's "SA to name fields" is answered by this.

### Q27. Guard read of `config/features`

**Supports.** Rule: read if `memberOf/{uid}` lists at least one household, or the caller is staff with role admin, treasurer or board (claim **and** `staff/{uid}`). Guards fall through to deny by default; a guard who is also a member reads it as a member. Rules tests: guard refused, guard-member allowed, unlinked account refused (REQ-015 G-9).
- **SA-001 follow-up:** `config/features` and `memberOf/{uid}` are both still missing from §4.2 (REQ-016 already lists `memberOf` as a new SA-001 item).

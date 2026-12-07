# Coverage map

One row per scenario, one layer per row (plus at most one `Journey` row per critical flow).
A row with no test file is a **gap**; two rows proving the same thing at different layers is an
**overlap**. Layers: **Unit** (Vitest, Dev), **API** (emulator: rules and functions, QE),
**UI** (Playwright, QE), **Journey**, **Manual**.

The app is still the browser-only mock-up: it has no plain modules to unit-test and no backend,
so only the UI layer exists today. Everything below is UI by necessity, not by choice; each row
marked *(moves down)* belongs at a lower layer once the real app splits logic out of the page.

## Shape

| Layer | Tests | Notes |
|---|---|---|
| Unit | 0 | No modules yet (mock-up is one HTML file) |
| API | 0 | No backend yet |
| UI | 34 scenarios × 2 brands, plus 2 phone cases | `tests/specs/ui/` |

## Scenarios

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| SMK-owner-nav | Homeowner nav lists the 8 screens in order | navigation | UI | smoke.spec.js::SMK-owner-nav | Automated |
| SMK-owner-* (8) | Each homeowner screen loads with a heading, no page error | happy | UI | smoke.spec.js::SMK-owner-&lt;view&gt; | Automated |
| SMK-admin-nav | Admin nav lists the 11 screens in order | navigation | UI | smoke.spec.js::SMK-admin-nav | Automated |
| SMK-admin-* (11) | Each admin screen loads with a heading, no page error | happy | UI | smoke.spec.js::SMK-admin-&lt;view&gt; | Automated |
| SMK-guard-nav | Guard nav lists the 3 screens in order | navigation | UI | smoke.spec.js::SMK-guard-nav | Automated |
| SMK-guard-* (3) | Each guard screen loads with a heading, no page error | happy | UI | smoke.spec.js::SMK-guard-&lt;view&gt; | Automated |
| NAV-01 | Opens as Homeowner on the dashboard | navigation | UI | navigation.spec.js::NAV-01 | Automated |
| NAV-02 | Role switch lands on that role's dashboard, relabels nav | navigation | UI | navigation.spec.js::NAV-02 | Automated |
| NAV-03 | Exactly one nav item carries aria-current | usability | UI | navigation.spec.js::NAV-03 | Automated |
| NAV-04 | Role and screen survive a reload | navigation | UI | navigation.spec.js::NAV-04 | Automated |
| NAV-05 | Important announcement pop-up on load; acknowledged once, gone for good | happy | UI | navigation.spec.js::NAV-05 | Automated |
| NAV-06 | Escape closes an open modal | usability | UI | navigation.spec.js::NAV-06 | Automated |
| NAV-07 | 375 px: nav behind the menu button; Escape closes it | usability | UI | navigation.spec.js::NAV-07 | **Failing: DEF-001** |
| NAV-08 | 375 px: choosing a screen from the menu navigates and closes it | navigation | UI | navigation.spec.js::NAV-08 | Automated (re-check after DEF-001) |
| VEH-J1 | Register vehicle → admin approves → homeowner sees sticker | happy | Journey | vehicle-registration.spec.js::VEH-J1 | Automated |
| VEH-02 | Rejected registration shows the admin's reason to the homeowner | happy | UI | vehicle-registration.spec.js::VEH-02 | Automated |
| VEH-03 | Pending registration withdrawn leaves the admin queue | happy | UI | vehicle-registration.spec.js::VEH-03 | Automated |
| VEH-04 | Register form refuses empty required fields | negative | UI *(moves down: validation → Unit)* | vehicle-registration.spec.js::VEH-04 | Automated |

## Gaps (no test yet)

Dues and payments (pay by QR → approve → official receipt Journey), amenity booking and its
conflict check, requests and complaints, guest pass → guard check-in Journey, report requests,
collections and notices, accounting, settings and Reset demo data.

## TC-01 Sign in (REQ-001): planned for the real app

Triaged by QE 2026-11-28 from [TC-01 v1.1](TC-01-sign-in-v1.md) (owner-approved), and re-triaged the same day for **v1.2** (aligned to REQ-001 r4, owner-approved): 71 new rows, F12 and Q6 moved from Unit to UI, 15 rows unblocked, scenario titles refreshed to v1.2's wording. Re-triaged **2026-12-07** for **v1.3** (aligned to REQ-001 r5, owner-approved "Approve all three"): 20 new rows (Unit 1, API 12, UI 7), J22 unblocked, F11 and F21 re-checked and kept at API, titles of F11, F21, F24 and J17 refreshed, plus one extra Unit row (`TC-01-ROUTE`) for the v1.3 route-order decision table, which has no case id and isn't counted in the 272. Development is on hold until the owner closes the client deal; triage wrote no test code. Unlike the rows above, these target the **real app** (Firebase Auth + Firestore on the Emulator Suite), which doesn't exist yet, so nothing is automated and every row is **Planned** or **Blocked** on the gap it names. Reasons, locator contract and automation order are in TC-01's **QE triage** section. Unit files are Dev's, under `web/src/` (paths anticipated from SA-001); API specs live in `tests/specs/api/`, staging specs in `tests/specs/staging/`, UI specs in `tests/specs/ui/`. *(staging)* rows run on `hoa-portal-staging`; *(console)* rows are console reads, and on production only the owner does them.

| Layer | Cases | Share of automated | Blocked |
|---|---|---|---|
| Unit | 48 (plus the `TC-01-ROUTE` table row, not counted) | 20% | 0 |
| API | 67 (4 on staging) | 27% | 1 (F20) |
| UI | 130 | 53% | 0 |
| Manual | 27 (15 staging, 6 console) | — | 0 |
| **Total** | **272** | | **1** |

**Gaps:** none. Every case has a layer and a named test or manual run. **Overlaps:** none; where a case's message is the same copy another layer proves (C1's message is C6's mapping), the UI row asserts only what the browser adds. J26 is one API row: its rules test fixes how the page counts 80 characters, and G15's unit test reuses that string (not a second row). **v1.3:** F11 and F21 carry a G-24 part not asserted (which page shows the failure, its wording, the retry control). TC-01 owns the `users` rule's variants and the page order, so several TC-05 cases duplicate TC-01 rows: C1 (J28), C14 (J31), C16 (J11), M5 (J33), M7 (J23), M8 (J22 + J20), C12 (Q16), Q14 (Q20), the `name`/`email` half of C15 (J17, J14), the delete half of C11 (J18), and the give-up logic of Q8 (Q19). The TC-05 triage should make those cross-references; the list is in TC-01's v1.3 re-triage note. J29 and TC-05-C9 are left to the TC-05 triage to settle. **Shape:** UI is well above the 10% target; raised with Sol Arch in TC-01's QE triage, with the cases that could move down.

**Effect on the rows above:** when the real app's sign-in gate lands, SMK-\* start from signed-in fixtures, NAV-02 retires, NAV-01 and NAV-04 are re-baselined (NAV-04's meaning moves to TC-01-L2), and VEH-J1 signs both people in. Those rows are left as they are until then.

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-01-A1 | A linked homeowner signing in with Google lands on her dashboard, greeted by her first name | happy | UI | sign-in.spec.js::TC-01-A1 | Planned |
| TC-01-A2 | After Google sign-in, the header shows the linked lot | happy | UI | sign-in.spec.js::TC-01-A2 | Planned |
| TC-01-A3 | The greeting uses the first word of the stored name | boundary | Unit | greeting.test.js::TC-01-A3 | Planned |
| TC-01-A4 | Google sign-in uses the popup flow, not a redirect | security | Manual *(staging)* | Manual: staging Google session::TC-01-A4 | Planned |
| TC-01-A5 | A one-word name is greeted in full | boundary | Unit | greeting.test.js::TC-01-A5 | Planned |
| TC-01-A6 | A homeowner with no stored name is greeted without a name | boundary | Unit | greeting.test.js::TC-01-A6 | Planned |
| TC-01-A7 | A name starting with an abbreviation greets with it (accepted limitation) | boundary | Unit | greeting.test.js::TC-01-A7 | Planned |
| TC-01-B1 | A linked homeowner signing in with email and password lands on his dashboard | happy | UI | sign-in.spec.js::TC-01-B1 | Planned |
| TC-01-C1 | A wrong password shows the shared message above the form | negative | UI | sign-in.spec.js::TC-01-C1 | Planned |
| TC-01-C2 | After a wrong password the email stays in the field | usability | UI | sign-in.spec.js::TC-01-C2 | Planned |
| TC-01-C3 | An email with no account shows the same message as a wrong password | security | UI | sign-in.spec.js::TC-01-C3 | Planned |
| TC-01-C4 | After an unknown email, the email stays in the field | usability | UI | sign-in.spec.js::TC-01-C4 | Planned |
| TC-01-C5 | The server refuses a wrong password and an unknown email identically | security | API | auth-credentials.spec.js::TC-01-C5 | Planned |
| TC-01-C6 | The page shows the shared message for every credential error code | security | Unit | auth-messages.test.js::TC-01-C6 | Planned |
| TC-01-C7 | An empty email is refused before any request | negative | Unit | auth-controller.test.js::TC-01-C7 | Planned |
| TC-01-C8 | An empty password is refused before any request | negative | Unit | auth-controller.test.js::TC-01-C8 | Planned |
| TC-01-C9 | A malformed email is flagged when the person leaves the field | negative | Unit | auth-controller.test.js::TC-01-C9 | Planned |
| TC-01-C10 | An email typed with capitals still signs in | boundary | API | auth-credentials.spec.js::TC-01-C10 | Planned |
| TC-01-C11 | An email typed with spaces around it still signs in | boundary | Unit | validate.test.js::TC-01-C11 | Planned |
| TC-01-C12 | A Google-only account using the email form gets the shared message | negative | API | auth-credentials.spec.js::TC-01-C12 | Planned |
| TC-01-C13 | No page decides what to show by asking Firebase which sign-in methods an email has | security | Unit | source-checks.test.js::TC-01-C13 | Planned |
| TC-01-C14 | The wrong-password alert's second line points to Google, in the same alert | usability | UI | sign-in.spec.js::TC-01-C14 | Planned |
| TC-01-C15 | A password ending in a space signs in only with the space | boundary | Unit | auth-controller.test.js::TC-01-C15 | Planned |
| TC-01-C16 | An email with a space inside it is refused as malformed | negative | Unit | validate.test.js::TC-01-C16 | Planned |
| TC-01-D1 | "Too many attempts" shows its message | negative | Unit | auth-messages.test.js::TC-01-D1 | Planned |
| TC-01-D2 | After "Too many attempts" the email stays in the field | usability | UI | sign-in.spec.js::TC-01-D2 | Planned |
| TC-01-D3 | "Forgot password?" opens the reset page from the error state | navigation | UI | sign-in.spec.js::TC-01-D3 | Planned |
| TC-01-D4 | Signing in while offline shows the offline message | negative | UI | sign-in.spec.js::TC-01-D4 | Planned |
| TC-01-D5 | "Continue with Google" while offline shows the offline message | negative | UI | sign-in.spec.js::TC-01-D5 | Planned |
| TC-01-D6 | After the offline message, the button is ready again and typing is kept | usability | UI | sign-in.spec.js::TC-01-D6 | Planned |
| TC-01-D7 | Creating an account while offline shows the create-account offline message | negative | UI | create-account.spec.js::TC-01-D7 | Planned |
| TC-01-D8 | Asking for a reset link while offline shows the reset offline message | negative | UI | password-reset.spec.js::TC-01-D8 | Planned |
| TC-01-D9 | Closing the Google window returns to a usable sign-in page within 10 seconds, with no message | negative | UI | sign-in.spec.js::TC-01-D9 | Planned |
| TC-01-D10 | A blocked Google window tells the person how to continue | negative | UI | sign-in.spec.js::TC-01-D10 | Planned |
| TC-01-D11 | A turned-off account is refused at sign-in and sees no household data | negative | API | auth-credentials.spec.js::TC-01-D11 | Planned |
| TC-01-D12 | A homeowner turned off while signed in is signed out on the next open or reload | stale reference | UI | sign-in.spec.js::TC-01-D12 | Planned |
| TC-01-D13 | Google sign-in on a turned-off account is refused with no household data | negative | API | google-account.spec.js::TC-01-D13 | Planned |
| TC-01-D14 | With the portal left open, a turned-off account is signed out within an hour | security | Manual *(staging)* | Manual: staging go-live checks::TC-01-D14 | Planned |
| TC-01-D15 | While the Google window is open, its button reads "Opening Google…" and is disabled | usability | UI | sign-in.spec.js::TC-01-D15 | Planned |
| TC-01-D16 | While the Google window is open, the email form's button is disabled too | concurrency | UI | sign-in.spec.js::TC-01-D16 | Planned |
| TC-01-D17 | Any other Google sign-in failure shows the generic Google message | negative | Unit | auth-messages.test.js::TC-01-D17 | Planned |
| TC-01-D18 | "Continue with Google" while offline on the create-account page shows the create-account offline message | negative | UI | create-account.spec.js::TC-01-D18 | Planned |
| TC-01-D19 | In an app's built-in browser, a notice sits above the Google button | usability | UI | in-app-browser.spec.js::TC-01-D19 | Planned |
| TC-01-D20 | In an app's built-in browser, the Google button stays and email sign-in works | usability | UI | in-app-browser.spec.js::TC-01-D20 | Planned |
| TC-01-D21 | "Copy link" copies the full page address, including an invite code | integration | UI | in-app-browser.spec.js::TC-01-D21 | Planned |
| TC-01-D22 | "Link copied" shows only once the copy has worked | usability | Unit | in-app-browser.test.js::TC-01-D22 | Planned |
| TC-01-D23 | When copying is blocked, the address shows selected with "Press and hold to copy" | usability | UI | in-app-browser.spec.js::TC-01-D23 | Planned |
| TC-01-D24 | In a normal browser, no in-app notice shows | negative | Unit | in-app-browser.test.js::TC-01-D24 | Planned |
| TC-01-E1 | Asking for a reset for an existing email shows the reset message | happy | UI | password-reset.spec.js::TC-01-E1 | Planned |
| TC-01-E2 | Asking for a reset for an existing email creates exactly one reset link | happy | UI | password-reset.spec.js::TC-01-E2 | Planned |
| TC-01-E3 | Asking for a reset for an unknown email shows the same message | security | UI | password-reset.spec.js::TC-01-E3 | Planned |
| TC-01-E4 | Asking for a reset for an unknown email sends nothing | security | API | auth-reset.spec.js::TC-01-E4 | Planned |
| TC-01-E5 | Following the reset link sets a new password that signs in | happy | API | auth-reset.spec.js::TC-01-E5 | Planned |
| TC-01-E6 | After a reset the old password no longer signs in | security | API | auth-reset.spec.js::TC-01-E6 | Planned |
| TC-01-E7 | A password reset ends the account's other signed-in sessions | security | API | auth-reset.spec.js::TC-01-E7 | Planned |
| TC-01-E8 | The reset page refuses a new password under 8 characters | boundary | API *(staging)* | auth-policy.staging.spec.js::TC-01-E8 | Planned |
| TC-01-E9 | "Back to sign in" on the reset page returns to the sign-in page | navigation | UI | password-reset.spec.js::TC-01-E9 | Planned |
| TC-01-E10 | A Google-only account asking for a reset sees the usual message and gets a reset link | negative | API | auth-reset.spec.js::TC-01-E10 | Planned |
| TC-01-E11 | After a reset adds a password to a Google-only account, the password signs in to the same account | security | Manual *(staging)* | Manual: staging Google session::TC-01-E11 | Planned |
| TC-01-E12 | After that reset, Google sign-in still works | security | Manual *(staging)* | Manual: staging Google session::TC-01-E12 | Planned |
| TC-01-E13 | A reset asked with spaces around the email names the email without them | boundary | Unit | auth-controller.test.js::TC-01-E13 | Planned |
| TC-01-E14 | Sending a reset with an empty email is refused under the field | negative | Unit | validate.test.js::TC-01-E14 | Planned |
| TC-01-E15 | Sending a reset with a malformed email is refused under the field | negative | Unit | validate.test.js::TC-01-E15 | Planned |
| TC-01-E16 | While the reset link is being sent, the button reads "Sending…" and is disabled | usability | UI | password-reset.spec.js::TC-01-E16 | Planned |
| TC-01-F1 | Creating an account sends a verification email | happy | UI | create-account.spec.js::TC-01-F1 | Planned |
| TC-01-F2 | A new account lands on "Enter your invite code" | happy | UI | create-account.spec.js::TC-01-F2 | Planned |
| TC-01-F3 | A new account sees no household data on its landing screen | security | UI | create-account.spec.js::TC-01-F3 | Planned |
| TC-01-F4 | An unverified account sees the verification banner under the top bar | usability | UI | create-account.spec.js::TC-01-F4 | Planned |
| TC-01-F5 | "Send again" creates a new verification email | happy | UI | create-account.spec.js::TC-01-F5 | Planned |
| TC-01-F6 | The banner is gone once the email is verified | happy | UI | create-account.spec.js::TC-01-F6 | Planned |
| TC-01-F7 | Creating an account creates no membership for the new account | data integrity | API | account-creation.spec.js::TC-01-F7 | Planned |
| TC-01-F8 | The new person record holds the trimmed typed name, the account email and the creation time, nothing else | data integrity | API | account-creation.spec.js::TC-01-F8 | Planned |
| TC-01-F9 | Signing up with capitals in the email stores the account's email, and the write succeeds | data integrity | API | account-creation.spec.js::TC-01-F9 | Planned |
| TC-01-F10 | Signing up with spaces around the email stores the account's email without them | boundary | API | account-creation.spec.js::TC-01-F10 | Planned |
| TC-01-F11 | If the person record didn't save, the person is stopped before the privacy notice, with no household data and nothing acknowledged | data integrity | API | account-creation.spec.js::TC-01-F11 | Planned (G-24 part not asserted: which page shows the failure, and its wording) |
| TC-01-F12 | A Google account with no profile name is asked "What's your name?" | boundary | UI | name-page.spec.js::TC-01-F12 | Planned |
| TC-01-F13 | "Continue with Google" on the create-account page lands a new person on invite-code entry | happy | UI | create-account.spec.js::TC-01-F13 | Planned |
| TC-01-F14 | A new Google account arrives verified and shows no verification banner | usability | Manual *(staging)* | Manual: staging Google session::TC-01-F14 | Planned |
| TC-01-F15 | The verification banner never shows on signed-out pages | usability | Unit | shell-state.test.js::TC-01-F15 | Planned |
| TC-01-F16 | The verification banner can't be dismissed | usability | UI | verify-banner.spec.js::TC-01-F16 | Planned |
| TC-01-F17 | "Send again" reads "Sending…", then the banner reads "Sent. Check your inbox." in place | usability | UI | verify-banner.spec.js::TC-01-F17 | Planned |
| TC-01-F18 | When Firebase refuses another verification email, the banner says to wait | negative | Unit | auth-messages.test.js::TC-01-F18 | Planned |
| TC-01-F19 | The banner shows on every signed-in page for an unverified account | usability | UI | verify-banner.spec.js::TC-01-F19 | Planned |
| TC-01-F20 | A missing person record stops the invite code being used up | data integrity | API | account-creation.spec.js::TC-01-F20 | Blocked on REQ-004 (the r4 follow-up is not in REQ-004 r5) |
| TC-01-F21 | Trying again once online creates the record, then shows the privacy notice | data integrity | API | account-creation.spec.js::TC-01-F21 | Planned (G-24 part not asserted: the control that tries again) |
| TC-01-F22 | If the portal was closed before the record saved, the next open asks "What's your name?" first | data integrity | Unit | landing.test.js::TC-01-F22 | Planned |
| TC-01-F23 | A Google sign-up whose record is missing is not asked for a name | data integrity | API | google-account.spec.js::TC-01-F23 | Planned |
| TC-01-F24 | Entering a name on "What's your name?" saves it, then the privacy notice and "Enter your invite code" follow | happy | UI | name-page.spec.js::TC-01-F24 | Planned |
| TC-01-F25 | While saving the name, "Continue" reads "Saving…" and is disabled | usability | UI | name-page.spec.js::TC-01-F25 | Planned |
| TC-01-F26 | If the name doesn't save within 15 seconds, the save message shows and "Continue" works again | negative | Unit | auth-controller.test.js::TC-01-F26 | Planned |
| TC-01-F27 | The name page applies the same name checks as create-account | negative | Unit | validate.test.js::TC-01-F27 | Planned |
| TC-01-F28 | Signing up with Google takes the name from the Google profile | happy | API | google-account.spec.js::TC-01-F28 | Planned |
| TC-01-F29 | A later Google profile name change doesn't overwrite the stored name | data integrity | API | google-account.spec.js::TC-01-F29 | Planned |
| TC-01-F30 | A Google profile name longer than 80 characters is cut to 80, then trimmed | boundary | Unit | person-name.test.js::TC-01-F30 | Planned |
| TC-01-F31 | A Google profile name of only spaces counts as no name | boundary | Unit | person-name.test.js::TC-01-F31 | Planned |
| TC-01-F32 | A name typed with spaces around it is stored without them | boundary | Unit | person-name.test.js::TC-01-F32 | Planned |
| TC-01-F33 | While creating the account, the button reads "Creating account…" and is disabled | usability | UI | create-account.spec.js::TC-01-F33 | Planned |
| TC-01-F34 | The verification banner shows on the signed-in privacy notice page *(v1.3)* | usability | UI | verify-banner.spec.js::TC-01-F34 | Planned |
| TC-01-F35 | The signed-out privacy notice view has no verification banner *(v1.3)* | usability | UI | verify-banner.spec.js::TC-01-F35 | Planned |
| TC-01-F36 | A linked homeowner whose name was lost is asked for it, then lands on the page asked for *(v1.3)* | navigation | UI | privacy-gate-order.spec.js::TC-01-F36 | Planned |
| TC-01-F37 | If the first save reached the server before "Try again", trying again shows no error *(v1.3)* | data integrity | API | record-retry.spec.js::TC-01-F37 | Planned |
| TC-01-G1 | Signing up with an email that already has an account shows the message | negative | UI | create-account.spec.js::TC-01-G1 | Planned |
| TC-01-G2 | After the duplicate-email message, name and email are kept | usability | UI | create-account.spec.js::TC-01-G2 | Planned |
| TC-01-G3 | The duplicate sign-up creates no second account | data integrity | API | auth-credentials.spec.js::TC-01-G3 | Planned |
| TC-01-G4 | "Sign in" in the duplicate-email message opens sign-in with the email filled in | navigation | UI | create-account.spec.js::TC-01-G4 | Planned |
| TC-01-G5 | "Reset your password" in the duplicate-email message opens reset with the email filled in | navigation | UI | create-account.spec.js::TC-01-G5 | Planned |
| TC-01-G6 | A 7-character password shows "Use at least 8 characters" | boundary | Unit | validate.test.js::TC-01-G6 | Planned |
| TC-01-G7 | After a short password, name and email are kept | usability | UI | create-account.spec.js::TC-01-G7 | Planned |
| TC-01-G8 | A short password in the page creates no account | negative | Unit | auth-controller.test.js::TC-01-G8 | Planned |
| TC-01-G9 | Firebase refuses a 7-character password when the page check is skipped | security | API *(staging)* | auth-policy.staging.spec.js::TC-01-G9 | Planned |
| TC-01-G10 | An 8-character password is accepted | boundary | Unit | validate.test.js::TC-01-G10 | Planned |
| TC-01-G11 | A long passphrase with spaces and non-ASCII characters signs up and signs in | boundary | API | auth-credentials.spec.js::TC-01-G11 | Planned |
| TC-01-G12 | Creating an account with no name shows "Enter your name" | negative | Unit | validate.test.js::TC-01-G12 | Planned |
| TC-01-G13 | Signing up with an existing email in capitals shows the duplicate message | boundary | API | auth-credentials.spec.js::TC-01-G13 | Planned |
| TC-01-G14 | Signing up with an existing email plus spaces around it shows the duplicate message | boundary | API | auth-credentials.spec.js::TC-01-G14 | Planned |
| TC-01-G15 | A name of 80 characters is accepted; 81 shows "Use 80 characters or fewer" | boundary | Unit | validate.test.js::TC-01-G15 | Planned |
| TC-01-G16 | A name containing markup shows as plain text in the greeting | security | UI | create-account.spec.js::TC-01-G16 | Planned |
| TC-01-G17 | An 80-character name doesn't break the greeting or header at 375 px | responsive | UI | auth-phone.spec.js::TC-01-G17 | Planned |
| TC-01-G18 | A malformed email on the create-account page is flagged when the person leaves the field | negative | Unit | validate.test.js::TC-01-G18 | Planned |
| TC-01-G19 | A name of only spaces shows "Enter your name" | boundary | Unit | validate.test.js::TC-01-G19 | Planned |
| TC-01-G20 | Creating an account with no password shows "Use at least 8 characters" | negative | Unit | validate.test.js::TC-01-G20 | Planned |
| TC-01-G21 | A one-character name is accepted | boundary | Unit | validate.test.js::TC-01-G21 | Planned |
| TC-01-H1 | Google sign-in on an unverified Gmail password account signs in with Google | security | Manual *(staging)* | Manual: staging Google session::TC-01-H1 | Planned |
| TC-01-H2 | After the Google takeover, the old password no longer signs in | security | Manual *(staging)* | Manual: staging Google session::TC-01-H2 | Planned |
| TC-01-H3 | After the Google takeover, the account keeps its household | security | Manual *(staging)* | Manual: staging Google session::TC-01-H3 | Planned |
| TC-01-H4 | After the Google takeover, the uid is the same | data integrity | Manual *(staging)* | Manual: staging Google session::TC-01-H4 | Planned |
| TC-01-H5 | A verified Gmail password account signing in with Google lands on its own household as one account | security | Manual *(staging)* | Manual: staging Google session::TC-01-H5 | Planned |
| TC-01-H6 | Google sign-in on a non-Gmail address that has a password account doesn't sign in or create a second account | security | Manual *(staging)* | Manual: staging Google session::TC-01-H6 | Planned |
| TC-01-H7 | That refusal says the email has a password and fills it in on the sign-in form | usability | Unit | auth-messages.test.js::TC-01-H7 | Planned |
| TC-01-H8 | If Firebase refuses without saying why, the generic Google message shows and still no second account | negative | Unit | auth-messages.test.js::TC-01-H8 | Planned |
| TC-01-I1 | A signed-in person with no household and no role lands on "Enter your invite code" with the not-linked line | happy | UI | not-linked.spec.js::TC-01-I1 | Planned |
| TC-01-I2 | The not-linked person sees only the code field, "Continue" and "Sign out" | navigation | UI | not-linked.spec.js::TC-01-I2 | Planned |
| TC-01-I3 | "Enter your invite code" stays after a reload | navigation | UI | not-linked.spec.js::TC-01-I3 | Planned |
| TC-01-I4 | The invite-code page shows "Signed in as {email}" under the form | usability | UI | not-linked.spec.js::TC-01-I4 | Planned |
| TC-01-I5 | A not-linked person opening a household page address lands on "Enter your invite code" and sees no household data | security | UI | not-linked.spec.js::TC-01-I5 | Planned |
| TC-01-I6 | The next day, a not-linked person still lands on "Enter your invite code" | navigation | UI | not-linked.spec.js::TC-01-I6 | Planned |
| TC-01-J1 | A homeowner opening another household's page sees "You don't have access to this page" | security | UI | auth-routing.spec.js::TC-01-J1 | Planned |
| TC-01-J2 | While on another household's page, no Household B document is read | security | API | rules-access.spec.js::TC-01-J2 | Planned |
| TC-01-J3 | "Go to my dashboard" on the no-access page returns to her own household | navigation | UI | auth-routing.spec.js::TC-01-J3 | Planned |
| TC-01-J4 | A not-linked account may query its own memberships and gets none | security | API | rules-access.spec.js::TC-01-J4 | Planned |
| TC-01-J5 | A not-linked account may read its own staff record and finds none | security | API | rules-access.spec.js::TC-01-J5 | Planned |
| TC-01-J6 | A not-linked account cannot read other people's membership documents | security | API | rules-access.spec.js::TC-01-J6 | Planned |
| TC-01-J7 | A not-linked account cannot read any household or its records | security | API | rules-access.spec.js::TC-01-J7 | Planned |
| TC-01-J8 | A not-linked account cannot read other people's staff records | security | API | rules-access.spec.js::TC-01-J8 | Planned |
| TC-01-J9 | A not-linked account cannot read announcements | security | API | rules-access.spec.js::TC-01-J9 | Planned |
| TC-01-J10 | Signed-out requests are refused | security | API | rules-access.spec.js::TC-01-J10 | Planned |
| TC-01-J11 | A person can create their own person record with the allowed fields | security | API | rules-users.spec.js::TC-01-J11 | Planned |
| TC-01-J12 | Creating one's own person record with an extra field is refused | security | API | rules-users.spec.js::TC-01-J12 | Planned |
| TC-01-J13 | Adding a role field to one's own existing person record is refused | security | API | rules-users.spec.js::TC-01-J13 | Planned |
| TC-01-J14 | Setting a different email than the account's is refused | security | API | rules-users.spec.js::TC-01-J14 | Planned |
| TC-01-J15 | A `createdAt` that isn't the server time is refused | security | API | rules-users.spec.js::TC-01-J15 | Planned |
| TC-01-J16 | A person can read their own person record | security | API | rules-users.spec.js::TC-01-J16 | Planned |
| TC-01-J17 | A person cannot change their own name | security | API | rules-users.spec.js::TC-01-J17 | Planned |
| TC-01-J18 | A person cannot delete their own person record | security | API | rules-users.spec.js::TC-01-J18 | Planned |
| TC-01-J19 | Nobody signed in as a homeowner can list the people collection | security | API | rules-users.spec.js::TC-01-J19 | Planned |
| TC-01-J20 | A homeowner cannot read another household's person's record | security | API | rules-users.spec.js::TC-01-J20 | Planned |
| TC-01-J21 | A homeowner cannot write another person's record | security | API | rules-users.spec.js::TC-01-J21 | Planned |
| TC-01-J22 | A member of the same household reading your person record *(v1.3: unblocked; with J20, also proves TC-05-M8)* | security | API | rules-users.spec.js::TC-01-J22 | Planned |
| TC-01-J23 | A guard or board account cannot read any person record | security | API | rules-users.spec.js::TC-01-J23 | Planned |
| TC-01-J24 | The rules refuse a name with spaces around it | security | API | rules-users.spec.js::TC-01-J24 | Planned |
| TC-01-J25 | The rules accept a name of 1 to 80 characters and refuse empty or 81 | boundary | API | rules-users.spec.js::TC-01-J25 | Planned |
| TC-01-J26 | The page and the rules count "ñ" and an emoji the same way at the 80 limit | boundary | API | rules-users.spec.js::TC-01-J26 | Planned |
| TC-01-J27 | A guard-only account cannot read household data or anyone else's staff record | security | API | rules-access.spec.js::TC-01-J27 | Planned |
| TC-01-J28 | A person's first acknowledgement is allowed on a record that has none, and nothing else changes *(v1.3; also proves TC-05-C1)* | security | API | rules-users.spec.js::TC-01-J28 | Planned |
| TC-01-J29 | A person can move their acknowledgement to a newer notice version *(v1.3)* | security | API | rules-users.spec.js::TC-01-J29 | Planned |
| TC-01-J30 | An update that adds a household or phone field alongside `privacyAck` is refused *(v1.3)* | security | API | rules-users.spec.js::TC-01-J30 | Planned |
| TC-01-J31 | Creating a person record that already carries `privacyAck` is refused *(v1.3; also proves TC-05-C14)* | security | API | rules-users.spec.js::TC-01-J31 | Planned |
| TC-01-J32 | Staff cannot write `privacyAck` on someone else's record *(v1.3)* | security | API | rules-users.spec.js::TC-01-J32 | Planned |
| TC-01-J33 | The treasurer can read one person record *(v1.3; also proves TC-05-M5)* | security | API | rules-users.spec.js::TC-01-J33 | Planned |
| TC-01-J34 | The treasurer can read person records but not change them *(v1.3)* | security | API | rules-users.spec.js::TC-01-J34 | Planned |
| TC-01-J35 | The treasurer can query person records; the board can't *(v1.3)* | security | API | rules-users.spec.js::TC-01-J35 | Planned |
| TC-01-K1 | "Sign out" lands on the sign-in page | happy | UI | sign-out.spec.js::TC-01-K1 | Planned |
| TC-01-K2 | Pressing Back after signing out shows the sign-in page | navigation | UI | sign-out.spec.js::TC-01-K2 | Planned |
| TC-01-K3 | On a phone browser, Back after signing out never shows household data, even briefly | security | UI | sign-out.spec.js::TC-01-K3 | Planned |
| TC-01-K4 | After signing out, no household data is left in browser storage | security | UI | sign-out.spec.js::TC-01-K4 | Planned |
| TC-01-K5 | Firestore uses its memory-only cache | security | UI | sign-out.spec.js::TC-01-K5 | Planned |
| TC-01-K6 | A second homeowner signing in on the same tab, without a reload, never sees the first one's data | security | UI | sign-out.spec.js::TC-01-K6 | Planned |
| TC-01-K7 | The same, with a reload between the two people | security | UI | sign-out.spec.js::TC-01-K7 | Planned |
| TC-01-K8 | Signing out in one tab signs out the other open tab | concurrency | UI | sign-out.spec.js::TC-01-K8 | Planned |
| TC-01-L1 | A homeowner who did not sign out lands on her dashboard the next day | happy | UI | sign-out.spec.js::TC-01-L1 | Planned |
| TC-01-L2 | Reloading any screen keeps the session and the screen | navigation | UI | auth-routing.spec.js::TC-01-L2 | Planned |
| TC-01-M1 | A signed-out person opening any portal address sees the sign-in page and no data | navigation | UI | auth-routing.spec.js::TC-01-M1 | Planned |
| TC-01-M2 | The sign-in heading shows the HOA's name while signed out | usability | UI | auth-routing.spec.js::TC-01-M2 | Planned |
| TC-01-M3 | After signing in from a deep link, the person lands on the page they asked for | navigation | UI | auth-routing.spec.js::TC-01-M3 | Planned |
| TC-01-M4 | Sign-in and create-account link to each other | navigation | UI | auth-routing.spec.js::TC-01-M4 | Planned |
| TC-01-M5 | Sign-in and the reset page link to each other | navigation | UI | auth-routing.spec.js::TC-01-M5 | Planned |
| TC-01-M6 | The browser's Back button moves back through sign-in, create-account and reset | navigation | UI | auth-routing.spec.js::TC-01-M6 | Planned |
| TC-01-M7 | A signed-in homeowner opening the sign-in address goes to the dashboard | navigation | UI | auth-routing.spec.js::TC-01-M7 | Planned |
| TC-01-M8 | A signed-in not-linked person opening the sign-in address goes to the not-linked screen | navigation | UI | not-linked.spec.js::TC-01-M8 | Planned |
| TC-01-M9 | Reloading the sign-in, create-account and reset pages keeps the person there | navigation | UI | auth-routing.spec.js::TC-01-M9 | Planned |
| TC-01-M10 | "Sign out" can be reached at 375 px | navigation | UI | sign-out.spec.js::TC-01-M10 | Planned |
| TC-01-M11 | While the role loads, no staff menu appears and then disappears | usability | UI | auth-routing.spec.js::TC-01-M11 | Planned |
| TC-01-M12 | Signing in from a link to another household's page shows "You don't have access to this page" | security | UI | auth-routing.spec.js::TC-01-M12 | Planned |
| TC-01-M13 | A return address added to the sign-in address is ignored | security | UI | auth-routing.spec.js::TC-01-M13 | Planned |
| TC-01-M14 | The portal never puts a return address in the page address | security | UI | auth-routing.spec.js::TC-01-M14 | Planned |
| TC-01-M15 | A not-linked person who signs in from a dashboard link lands on "Enter your invite code" | navigation | UI | not-linked.spec.js::TC-01-M15 | Planned |
| TC-01-M16 | The typed email goes from sign-in to the reset page, where it can be edited | navigation | UI | auth-routing.spec.js::TC-01-M16 | Planned |
| TC-01-M17 | "Back to sign in" carries the email now on the reset page | navigation | UI | auth-routing.spec.js::TC-01-M17 | Planned |
| TC-01-M18 | The password is never carried between pages | security | UI | auth-routing.spec.js::TC-01-M18 | Planned |
| TC-01-M19 | A carried email never appears in the address bar or saved storage | security | UI | auth-routing.spec.js::TC-01-M19 | Planned |
| TC-01-M20 | The asked-for page survives "Continue with Google" | navigation | UI | auth-routing.spec.js::TC-01-M20 | Planned |
| TC-01-N1 | Every field has a visible label | usability | UI | auth-a11y.spec.js::TC-01-N1 | Planned |
| TC-01-N2 | "Show password" reveals the password and reads "Hide password" while it shows | usability | UI | auth-a11y.spec.js::TC-01-N2 | Planned |
| TC-01-N3 | The password toggle is labelled in text and announces its state | usability | UI | auth-a11y.spec.js::TC-01-N3 | Planned |
| TC-01-N4 | Errors are announced | usability | UI | auth-a11y.spec.js::TC-01-N4 | Planned |
| TC-01-N5 | Field errors sit under their field, which is marked invalid and linked to the message | usability | UI | auth-a11y.spec.js::TC-01-N5 | Planned |
| TC-01-N6 | Errors about the whole form sit above it, inside the card, and focus stays put | usability | UI | auth-a11y.spec.js::TC-01-N6 | Planned |
| TC-01-N7 | The password stays typed after a wrong-password error | usability | UI | auth-a11y.spec.js::TC-01-N7 | Planned |
| TC-01-N8 | Every tap target is at least 44 × 44 px | usability | UI | auth-a11y.spec.js::TC-01-N8 | Planned |
| TC-01-N9 | The Google button meets 4.5:1 contrast and says "Continue with Google" in text | usability | UI | auth-a11y.spec.js::TC-01-N9 | Planned |
| TC-01-N10 | Fields carry the autocomplete values password managers need | usability | UI | auth-a11y.spec.js::TC-01-N10 | Planned |
| TC-01-N11 | The email field opens the email keyboard on phones | usability | UI | auth-a11y.spec.js::TC-01-N11 | Planned |
| TC-01-N12 | While signing in, the button reads "Signing in…" and is disabled | usability | UI | auth-a11y.spec.js::TC-01-N12 | Planned |
| TC-01-N13 | Sign-in and account creation work with the keyboard alone | usability | UI | auth-a11y.spec.js::TC-01-N13 | Planned |
| TC-01-N14 | Pasting into the email and password fields is allowed (WCAG 2.2 SC 3.3.8) | usability | UI | auth-a11y.spec.js::TC-01-N14 | Planned |
| TC-01-N15 | The same words are used everywhere | usability | Unit | source-checks.test.js::TC-01-N15 | Planned |
| TC-01-N16 | The sign-in pages use the mock-up's green top bar and card | usability | Manual | Manual: look-and-feel / real phone::TC-01-N16 | Planned |
| TC-01-N17 | The sign-in page reflows at 320 px and at 200 % zoom | usability | UI | auth-a11y.spec.js::TC-01-N17 | Planned |
| TC-01-N18 | After an error or a page change, focus moves to the error or the new heading | usability | UI | auth-a11y.spec.js::TC-01-N18 | Planned |
| TC-01-N19 | Every static string in the copy of record appears as written | usability | UI | auth-a11y.spec.js::TC-01-N19 | Planned |
| TC-01-N20 | After a failed submit, focus goes to the first field with an error | usability | UI | auth-a11y.spec.js::TC-01-N20 | Planned |
| TC-01-N21 | Tabbing past an empty field shows no error until submit | usability | Unit | validate.test.js::TC-01-N21 | Planned |
| TC-01-O1 | On a real phone profile, the sign-in page uses the phone layout | usability | UI | auth-phone.spec.js::TC-01-O1 | Planned |
| TC-01-O2 | No horizontal scroll at 375 px | usability | UI | auth-phone.spec.js::TC-01-O2 | Planned |
| TC-01-O3 | With the keyboard open, the primary button can be reached | usability | Manual | Manual: look-and-feel / real phone::TC-01-O3 | Planned |
| TC-01-O4 | The sign-in page works in landscape on a phone | usability | UI | auth-phone.spec.js::TC-01-O4 | Planned |
| TC-01-O5 | On a desktop the sign-in page shows a single centred card | usability | UI | auth-phone.spec.js::TC-01-O5 | Planned |
| TC-01-P1 | Double-tapping "Sign in" sends exactly one request | concurrency | Unit | auth-controller.test.js::TC-01-P1 | Planned |
| TC-01-P2 | Double-tapping "Create account" creates exactly one account and one person record | concurrency | UI | create-account.spec.js::TC-01-P2 | Planned |
| TC-01-P3 | The same email signed up in two tabs at once creates one account | concurrency | API | auth-credentials.spec.js::TC-01-P3 | Planned |
| TC-01-P4 | Double-tapping "Continue with Google" opens one popup | concurrency | UI | sign-in.spec.js::TC-01-P4 | Planned |
| TC-01-P5 | Double-tapping "Send reset link" sends one request | concurrency | Unit | auth-controller.test.js::TC-01-P5 | Planned |
| TC-01-P6 | Double-tapping "Send again" sends one verification request | concurrency | Unit | auth-controller.test.js::TC-01-P6 | Planned |
| TC-01-P7 | Double-tapping "Continue" on "What's your name?" saves once | concurrency | Unit | auth-controller.test.js::TC-01-P7 | Planned |
| TC-01-Q1 | The important-announcement pop-up does not appear on the sign-in page | integration | UI | auth-integration.spec.js::TC-01-Q1 | Planned |
| TC-01-Q2 | After sign-in the pop-up shows once on the dashboard and doesn't block "Sign out" | integration | UI | auth-integration.spec.js::TC-01-Q2 | Planned |
| TC-01-Q3 | A not-linked person never sees the announcement pop-up | integration | UI | not-linked.spec.js::TC-01-Q3 | Planned |
| TC-01-Q4 | Each staff sub-role lands on the staff view, not the not-linked screen | integration | Unit | landing.test.js::TC-01-Q4 | Planned |
| TC-01-Q5 | A treasurer who is also a homeowner gets the view switch | integration | Unit | landing.test.js::TC-01-Q5 | Planned |
| TC-01-Q6 | A guard-only account in R1 lands on the guard holding page | integration | UI | auth-routing.spec.js::TC-01-Q6 | Planned |
| TC-01-Q7 | An invite link's code survives Google sign-in | integration | UI | auth-integration.spec.js::TC-01-Q7 | Planned |
| TC-01-Q8 | An invite link's code survives creating an account by email | integration | UI | auth-integration.spec.js::TC-01-Q8 | Planned |
| TC-01-Q9 | The name typed at sign-up is the one the admin office sees | integration | UI | auth-integration.spec.js::TC-01-Q9 | Planned |
| TC-01-Q10 | A name containing markup shows as plain text to the admin office | security | UI | auth-integration.spec.js::TC-01-Q10 | Planned |
| TC-01-Q11 | A homeowner whose membership is removed while signed in loses the household on the next read *(provisional: ADR-004 `exists(members/...)`)* | stale reference | UI | auth-integration.spec.js::TC-01-Q11 | Planned |
| TC-01-Q13 | A guard who is also linked to a household lands on that household's dashboard with no gate menu | integration | Unit | landing.test.js::TC-01-Q13 | Planned |
| TC-01-Q14 | A new email account sees the privacy notice after "Create account" and before "Enter your invite code" *(v1.3)* | integration | UI | privacy-gate-order.spec.js::TC-01-Q14 | Planned |
| TC-01-Q15 | A Google account with no name is asked "What's your name?" before the privacy notice *(v1.3)* | integration | UI | privacy-gate-order.spec.js::TC-01-Q15 | Planned |
| TC-01-Q16 | A missing person record is recreated before the privacy notice, and the acknowledgement lands on it *(v1.3; also proves TC-05-C12)* | data integrity | API | google-account.spec.js::TC-01-Q16 | Planned |
| TC-01-Q17 | After a deep link, a person who hasn't acknowledged sees the notice, then the page asked for *(v1.3)* | navigation | UI | privacy-gate-order.spec.js::TC-01-Q17 | Planned |
| TC-01-Q18 | An invite link's code survives the privacy notice *(v1.3)* | integration | UI | privacy-gate-order.spec.js::TC-01-Q18 | Planned |
| TC-01-Q19 | The privacy notice's "Continue" gives up after 15 seconds, like REQ-001's other saves *(v1.3; the give-up logic; TC-05-Q8 keeps the screen half)* | negative | Unit | privacy-gate.test.js::TC-01-Q19 | Planned |
| TC-01-Q20 | Back online after the give-up, a second "Continue" counts as success even if the server refuses it *(v1.3; also proves TC-05-Q14)* | data integrity | API | record-retry.spec.js::TC-01-Q20 | Planned |
| TC-01-Q21 | Two tabs opening with a missing person record end with one record and no error *(v1.3; the create half; the second acknowledgement is TC-05-C13)* | concurrency | API | record-retry.spec.js::TC-01-Q21 | Planned |
| TC-01-ROUTE | Route order after sign-in: every row of the v1.3 decision table (status enumeration; QA scenario without a case id, not counted in the 272) | navigation | Unit | landing.test.js::TC-01-route-order | Planned |
| TC-01-R1 | Email enumeration protection is on | security | Manual *(console)* | Manual: console checklist (owner read-only on production)::TC-01-R1 | Planned |
| TC-01-R2 | The password policy is Require, with force upgrade on sign-in, minimum 8 | security | Manual *(console)* | Manual: console checklist (owner read-only on production)::TC-01-R2 | Planned |
| TC-01-R3 | Authorised domains list only that project's own domains | security | Manual *(console)* | Manual: console checklist (owner read-only on production)::TC-01-R3 | Planned |
| TC-01-R4 | The Google provider is enabled | security | Manual *(console)* | Manual: console checklist (owner read-only on production)::TC-01-R4 | Planned |
| TC-01-R5 | "One account per email address" is set | security | Manual *(console)* | Manual: console checklist (owner read-only on production)::TC-01-R5 | Planned |
| TC-01-R6 | With App Check enforced, sign-in and the first dashboard read still work | security | Manual *(staging)* | Manual: staging go-live checks::TC-01-R6 | Planned |
| TC-01-R7 | With App Check enforced, a request with no App Check token is refused | security | API *(staging)* | app-check.staging.spec.js::TC-01-R7 | Planned |
| TC-01-R8 | Reset and verification emails arrive in a test inbox on staging | integration | Manual *(staging)* | Manual: staging go-live checks::TC-01-R8 | Planned |
| TC-01-R9 | The emulator seed turns email enumeration protection on | security | API | auth-emulator-seed.spec.js::TC-01-R9 | Planned |
| TC-01-R10 | The guard role is turned off on production until the gate release | security | Manual *(console)* | Manual: console checklist (owner read-only on production)::TC-01-R10 | Planned |
| TC-01-S1 | A role left in browser storage by the mock-up does not choose the role in the real app | back-compat | UI | auth-routing.spec.js::TC-01-S1 | Planned |
| TC-01-S2 | A password set before the 8-character policy is refused with the reset message | back-compat | Manual *(staging)* | Manual: staging go-live checks::TC-01-S2 | Planned |
| TC-01-S3 | "Reset your password" in that message opens the reset page with the email filled in | navigation | Manual *(staging)* | Manual: staging go-live checks::TC-01-S3 | Planned |
| TC-01-S4 | On the same project, a wrong password of 8 or more characters still gets the shared message | negative | API *(staging)* | auth-policy.staging.spec.js::TC-01-S4 | Planned |
| TC-01-T1 | 20 minutes: signing in from links opened inside phone apps | exploratory | Manual | Manual: exploratory charter::TC-01-T1 | Planned |
| TC-01-T2 | 15 minutes: one shared family phone, two homeowners | exploratory | Manual | Manual: exploratory charter::TC-01-T2 | Planned |
| TC-01-T3 | 15 minutes: slow and flaky network | exploratory | Manual | Manual: exploratory charter::TC-01-T3 | Planned |
| TC-01-T4 | 15 minutes: staying signed in on an iPhone over weeks | exploratory | Manual | Manual: exploratory charter::TC-01-T4 | Planned |

## TC-02 Roles and permissions (REQ-002): planned for the real app

Triaged by QE 2026-11-28 from [TC-02 v1](TC-02-roles-and-permissions-v1.md) (owner-approved). Like TC-01's rows, these target the **real app** (Firebase Auth, Firestore, Storage and Functions on the Emulator Suite), which doesn't exist yet, so nothing is automated and every row is **Planned** or **Blocked** on the BA gap it names (gaps are numbered as in TC-02's *Requirement gaps for the BA*). Re-triaged **2026-12-07** for **v1.1** (aligned to REQ-002 r4, owner-approved "Approve all three"): A12 and G13 new at Unit, B52 split from B39 at API, 11 changed rows kept their layer and had their titles refreshed, and D5 and C13 became cross-references to TC-04-K2 and M2 (QA's decision, recorded in TC-04's triage). Reasons, the Unit list for Dev, the locator contract and the automation order are in TC-02's **QE triage** section. Unit files are Dev's, under `web/src/app/` and `scripts/set-role/` (paths anticipated from SA-001); API specs live in `tests/specs/api/`, UI specs in `tests/specs/ui/`. No row runs on staging. *(forced refresh)* rows force the token refresh on the emulator. Firestore and Storage rules are proven only by these API rows; SonarQube can't read them.

| Layer | Cases | Share of automated | Blocked |
|---|---|---|---|
| Unit | 21 | 12% | 1 |
| API | 92 | 54% | 28 |
| UI | 56 (2 forced refresh) | 33% | 4 |
| Manual | 4 | — | 0 |
| Covered by another plan | 2 (API: D5 → TC-04-K2, C13 → TC-04-M2) | — | — |
| **Total** | **175** | | **33** |

**Gaps:** none. Every case has a layer and a named test or manual run. **Overlaps:** none by layer. A2, A4, A6 and A8 (Unit, menu model) are contained in A1, A3, A5 and A7 (UI, rendered menu), as raised with QA in TC-02's findings. D5 and C13 now report TC-04-K2 and M2 (no second test). **v1.1 ownership (TC-02's regression section):** TC-02 owns every role's R1 menu (A1–A12, F3), the board's addresses (G13), and the `auditLog` B rows (B6, B17, B29, B32, B51, B52). The matching rows in TC-06 (P1–P3, C4, D1, D2, D4, D5, D7), TC-08 (K2's menu half) and TC-16 (L1, L2 menu halves, smoke item 3) are cross-references when those plans are triaged. B52 has no twin inside TC-02. **Shape:** API-heavy, as a rules requirement should be; UI is above the 10% target, mostly menus, the switch and the no-access page.

**Effect on the rows above:** NAV-02 and NAV-04 retire in the real app (replaced by TC-02-F\* and TC-02-L3); `SMK-admin-nav` and `SMK-guard-nav` stay for the mock-up only. Those rows are left as they are until then.

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-02-A1 | Homeowner sees exactly the R1 homeowner menu | happy | UI | role-menus.spec.js::TC-02-A1 `@smoke` | Planned |
| TC-02-A2 | Homeowner's menu does not show Homeowners | security | Unit | menu.test.js::TC-02-A2 | Planned |
| TC-02-A3 | Admin office staff see the R1 admin menu, without Approvals or Collections | happy | UI | role-menus.spec.js::TC-02-A3 `@smoke` | Planned |
| TC-02-A4 | Admin's menu does not show Accounting | security | Unit | menu.test.js::TC-02-A4 | Planned |
| TC-02-A5 | Treasurer sees the R1 treasurer menu | happy | UI | role-menus.spec.js::TC-02-A5 `@smoke` | Planned |
| TC-02-A6 | Treasurer's menu does not show Scan Pass | security | Unit | menu.test.js::TC-02-A6 | Planned |
| TC-02-A7 | Board member sees the R1 board menu | happy | UI | role-menus.spec.js::TC-02-A7 `@smoke` | Planned |
| TC-02-A8 | Board member's menu shows Activity log and not Homeowners | security | Unit | menu.test.js::TC-02-A8 | Planned |
| TC-02-A9 | A guard-role account sees no household, money or staff pages in R1 | security | Unit | menu.test.js::TC-02-A9 | Planned |
| TC-02-A10 | Menus for unreleased features appear for no role | negative | Unit | menu.test.js::TC-02-A10 | Planned |
| TC-02-A11 | Role names use the same word on every screen | usability | Unit | source-checks.test.js::TC-02-A11 | Blocked on BA gap 7 |
| TC-02-A12 | No menu lists an item whose screen isn't in the build *(v1.1)* | boundary | Unit | menu.test.js::TC-02-A12 | Planned |
| TC-02-B1 | ZZ Homeowner A1: Read Household A, allowed | security | API | rules-roles.spec.js::TC-02-B1 | Planned |
| TC-02-B2 | ZZ Homeowner A1: Read Household B, refused | security | API | rules-roles.spec.js::TC-02-B2 | Planned |
| TC-02-B3 | ZZ Homeowner A1: List all households (no filter), refused | security | API | rules-roles.spec.js::TC-02-B3 | Planned |
| TC-02-B4 | ZZ Homeowner A1: Read `members` of Household B, refused | security | API | rules-roles.spec.js::TC-02-B4 | Planned |
| TC-02-B5 | ZZ Homeowner A1: Read or list `staff`, refused | security | API | rules-roles.spec.js::TC-02-B5 | Planned |
| TC-02-B6 | ZZ Homeowner A1: Read `auditLog`, refused | security | API | rules-roles.spec.js::TC-02-B6 | Planned |
| TC-02-B7 | ZZ Homeowner A1: Create `staff/{own uid}` with `role: treasurer`, refused | security | API | rules-roles.spec.js::TC-02-B7 | Planned |
| TC-02-B8 | ZZ Homeowner A1: Update `users/{own uid}` adding `role` or `staffRole`, refused | security | API | rules-roles.spec.js::TC-02-B8 | Planned |
| TC-02-B9 | ZZ Homeowner A1: Read announcements, allowed | happy | API | rules-roles.spec.js::TC-02-B9 | Planned |
| TC-02-B10 | ZZ Homeowner A1: Create an announcement, refused | security | API | rules-roles.spec.js::TC-02-B10 | Planned |
| TC-02-B11 | ZZ Homeowner A1: Write settings (any field), refused | security | API | rules-roles.spec.js::TC-02-B11 | Planned |
| TC-02-B12 | ZZ Homeowner A1: Write `householdContacts` of Household A, refused | security | API | rules-roles.spec.js::TC-02-B12 | Planned |
| TC-02-B13 | ZZ Admin S1: List households, allowed | happy | API | rules-roles.spec.js::TC-02-B13 | Planned |
| TC-02-B14 | ZZ Admin S1: Read `householdContacts`, allowed | happy | API | rules-roles.spec.js::TC-02-B14 | Planned |
| TC-02-B15 | ZZ Admin S1: List `staff` (for Settings → Staff), allowed | happy | API | rules-roles.spec.js::TC-02-B15 | Planned |
| TC-02-B16 | ZZ Admin S1: Write `staff/{any uid}`, refused | security | API | rules-roles.spec.js::TC-02-B16 | Planned |
| TC-02-B17 | ZZ Admin S1: Create an `auditLog` entry, refused | security | API | rules-roles.spec.js::TC-02-B17 | Planned |
| TC-02-B18 | ZZ Admin S1: Write a financial setting (dues amount, payment QR details), refused | security | API | rules-roles.spec.js::TC-02-B18 | Planned |
| TC-02-B19 | ZZ Admin S1: Write a non-financial setting, allowed | happy | API | rules-roles.spec.js::TC-02-B19 | Blocked on BA gap 12 |
| TC-02-B20 | ZZ Admin S1: Create an announcement, allowed | happy | API | rules-roles.spec.js::TC-02-B20 | Planned |
| TC-02-B21 | ZZ Admin S1: Update a payment's `status` directly, refused | security | API | rules-roles.spec.js::TC-02-B21 | Blocked on BA gap 10 (payments, bills) |
| TC-02-B22 | ZZ Admin S1: Upload a payment QR image to Storage, refused | security | API | storage-roles.spec.js::TC-02-B22 | Planned |
| TC-02-B23 | ZZ Treasurer T2: List households, allowed | happy | API | rules-roles.spec.js::TC-02-B23 | Planned |
| TC-02-B24 | ZZ Treasurer T2: Write a financial setting, allowed | happy | API | rules-roles.spec.js::TC-02-B24 | Planned |
| TC-02-B25 | ZZ Treasurer T2: Upload a payment QR image to Storage, allowed | happy | API | storage-roles.spec.js::TC-02-B25 | Planned |
| TC-02-B26 | ZZ Treasurer T2: Update a payment's `status` directly, bypassing `decidePayment`, refused | security | API | rules-roles.spec.js::TC-02-B26 | Blocked on BA gap 10 (payments, bills) |
| TC-02-B27 | ZZ Treasurer T2: Write `staff/{own uid}` (e.g. change own role), refused | security | API | rules-roles.spec.js::TC-02-B27 | Planned |
| TC-02-B28 | ZZ Treasurer T2: Write a receipt's number, refused | security | API | rules-roles.spec.js::TC-02-B28 | Blocked on BA gap 10 (payments, bills) |
| TC-02-B29 | ZZ Treasurer T2: Read `auditLog`, allowed | happy | API | rules-roles.spec.js::TC-02-B29 | Planned |
| TC-02-B30 | ZZ Board D1: List households, refused | security | API | rules-roles.spec.js::TC-02-B30 | Planned |
| TC-02-B31 | ZZ Board D1: Read `householdContacts`, refused | security | API | rules-roles.spec.js::TC-02-B31 | Planned |
| TC-02-B32 | ZZ Board D1: Read `auditLog`, allowed | happy | API | rules-roles.spec.js::TC-02-B32 | Planned |
| TC-02-B33 | ZZ Board D1: Create an announcement, refused | security | API | rules-roles.spec.js::TC-02-B33 | Planned |
| TC-02-B34 | ZZ Board D1: Write any setting, refused | security | API | rules-roles.spec.js::TC-02-B34 | Planned |
| TC-02-B35 | ZZ Board D1: Upload to any Storage path, refused | security | API | storage-roles.spec.js::TC-02-B35 | Planned |
| TC-02-B36 | ZZ Board D1: Update a payment's `status` directly, refused | security | API | rules-roles.spec.js::TC-02-B36 | Blocked on BA gap 10 (payments, bills) |
| TC-02-B37 | ZZ Guard G1: Read or list households, refused | security | API | rules-roles.spec.js::TC-02-B37 | Planned |
| TC-02-B38 | ZZ Guard G1: Read bills or payments of any household, refused | security | API | rules-roles.spec.js::TC-02-B38 | Blocked on BA gap 10 (payments, bills) |
| TC-02-B39 | ZZ Guard G1: Read `staff`, refused *(v1.1: the `auditLog` half is B52)* | security | API | rules-roles.spec.js::TC-02-B39 | Planned |
| TC-02-B40 | ZZ Guard G1: Create an announcement or write settings, refused | security | API | rules-roles.spec.js::TC-02-B40 | Planned |
| TC-02-B41 | ZZ Guard G1: Read a payment proof in Storage, refused | security | API | storage-roles.spec.js::TC-02-B41 | Blocked on BA gap 10 (payments, bills) |
| TC-02-B42 | ZZ No Role N1: Read any household, bill or payment, refused | security | API | rules-roles.spec.js::TC-02-B42 | Planned |
| TC-02-B43 | ZZ No Role N1: Read `staff`, refused | security | API | rules-roles.spec.js::TC-02-B43 | Planned |
| TC-02-B44 | Stale token: ZZ Admin S1 after removal, token still carries `role: admin`, `staff/{uid}` deleted: List households, refused | security | API | rules-stale-role.spec.js::TC-02-B44 | Planned |
| TC-02-B45 | Stale token: ZZ Treasurer T2 after removal (with T1 still treasurer), claim still `treasurer`: Write a financial setting, refused | security | API | rules-stale-role.spec.js::TC-02-B45 | Planned |
| TC-02-B46 | Claim missing, `staff/{uid}` says `treasurer` (a document without a claim): Write a financial setting, refused | security | API | rules-stale-role.spec.js::TC-02-B46 | Planned |
| TC-02-B47 | Claim `admin`, `staff/{uid}` says `treasurer` (upgrade before token refresh): Write a financial setting, refused | security | API | rules-stale-role.spec.js::TC-02-B47 | Planned |
| TC-02-B48 | Claim `treasurer`, `staff/{uid}` says `admin` (downgrade before token refresh): Write a financial setting, refused | security | API | rules-stale-role.spec.js::TC-02-B48 | Planned |
| TC-02-B49 | ZZ Homeowner A1: Read a payment proof file of Household B in Storage, refused | security | API | storage-roles.spec.js::TC-02-B49 | Blocked on BA gap 10 (payments, bills) |
| TC-02-B50 | Signed out (no auth): Read any R1 collection, including announcements, refused | security | API | rules-roles.spec.js::TC-02-B50 | Planned |
| TC-02-B51 | Claim hand-set to `treasurer` with no `staff` document (the "nobody edits claims by hand" condition): Read `auditLog`, refused | security | API | rules-stale-role.spec.js::TC-02-B51 | Planned |
| TC-02-B52 | ZZ Guard G1: Read `auditLog`, refused *(v1.1, split from B39; also proves TC-06-D4)* | security | API | rules-roles.spec.js::TC-02-B52 | Planned |
| TC-02-C1 | A board member's request to approve a pending payment is refused, and the payment still reads "Pending approval" | security | API | callables-roles.spec.js::TC-02-C1 | Blocked on BA gap 10 (payments, bills) |
| TC-02-C2 | Board's decide request on an approved payment is refused and changes nothing | security | API | callables-roles.spec.js::TC-02-C2 | Blocked on BA gap 10 (payments, bills) |
| TC-02-C3 | Board's decide request on a rejected payment is refused and changes nothing | security | API | callables-roles.spec.js::TC-02-C3 | Blocked on BA gap 10 (payments, bills) |
| TC-02-C4 | Board's void request on a receipt is refused | security | API | callables-roles.spec.js::TC-02-C4 | Blocked on BA gap 10 (payments, bills) |
| TC-02-C5 | Board's decide request on a voided payment is refused | security | API | callables-roles.spec.js::TC-02-C5 | Blocked on BA gap 10 (payments, bills) |
| TC-02-C6 | A homeowner cannot approve their own household's payment | security | API | callables-roles.spec.js::TC-02-C6 | Blocked on BA gap 10 (payments, bills) |
| TC-02-C7 | Admin office staff cannot approve a payment in R1 | security | API | callables-roles.spec.js::TC-02-C7 | Blocked on BA gap 10 (payments, bills) |
| TC-02-C8 | A guard cannot approve a payment | security | API | callables-roles.spec.js::TC-02-C8 | Blocked on BA gap 10 (payments, bills) |
| TC-02-C9 | A removed treasurer's stale token cannot approve a payment | security | API | callables-roles.spec.js::TC-02-C9 | Blocked on BA gap 10 (payments, bills) |
| TC-02-C10 | A treasurer can approve a pending payment (control) | happy | API | callables-roles.spec.js::TC-02-C10 | Blocked on BA gap 10 (payments, bills) |
| TC-02-C11 | No client can run `setRole`, whatever its role | security | API | callables-roles.spec.js::TC-02-C11 | Planned |
| TC-02-C12 | A board member cannot call a household-changing function | security | API | callables-roles.spec.js::TC-02-C12 | Planned |
| TC-02-C13 | Homeowner, board and guard cannot create invitations | security | API | rules-invites.spec.js::TC-04-M2 | Covered by TC-04-M2: no new test · Planned |
| TC-02-C14 | A refused decision consumes no receipt number | data integrity | API | receipt-counter.exclusive.spec.js::TC-02-C14 | Blocked on BA gap 10 (payments, bills) |
| TC-02-D1 | A homeowner's device cannot read another household's bills | security | API | rules-household-isolation.spec.js::TC-02-D1 | Blocked on BA gap 10 (payments, bills) |
| TC-02-D2 | A query mixing own and another household's id is refused | security | API | rules-household-isolation.spec.js::TC-02-D2 | Blocked on BA gap 10 (payments, bills) |
| TC-02-D3 | A query for bills with no household filter is refused | security | API | rules-household-isolation.spec.js::TC-02-D3 | Blocked on BA gap 10 (payments, bills) |
| TC-02-D4 | A homeowner can read their own household's bills (control) | happy | API | rules-household-isolation.spec.js::TC-02-D4 | Blocked on BA gap 10 (payments, bills) |
| TC-02-D5 | A homeowner removed from a household is refused on their next read | security | API | members-remove.spec.js::TC-04-K2 | Covered by TC-04-K2: no new test · Planned |
| TC-02-D6 | A homeowner's notifications never show staff notifications | security | API | rules-household-isolation.spec.js::TC-02-D6 | Planned |
| TC-02-E1 | The board's R1 dashboard shows the view-only note | usability | UI | board-view.spec.js::TC-02-E1 | Blocked on BA gap 2 |
| TC-02-E2 | The board's R1 dashboard has no control that changes a record | security | UI | board-view.spec.js::TC-02-E2 | Planned |
| TC-02-E3 | (R2) A board member opening Accounting sees collections and expenses | happy | UI | board-view.spec.js::TC-02-E3 | Blocked: Accounting is R2; BA gap 2 |
| TC-02-E4 | (R2) Accounting has no "Save expense", "Delete" or "Approve" control for the board | security | UI | board-view.spec.js::TC-02-E4 | Blocked on BA gap 2 |
| TC-02-E5 | (R2) A board member's direct request to save an expense is refused | security | API | rules-roles.spec.js::TC-02-E5 | Blocked on BA gap 2 |
| TC-02-E6 | A board member opening the Settings address sees the no-access page | navigation | Unit | route-access.test.js::TC-02-E6 | Planned |
| TC-02-F1 | The top bar shows a "Treasurer" / "My household" switch | happy | UI | dual-role.spec.js::TC-02-F1 `@smoke` | Planned |
| TC-02-F2 | Choosing "My household" shows only Blk 2 Lot 10's homeowner pages | security | UI | dual-role.spec.js::TC-02-F2 | Planned |
| TC-02-F3 | The household view's menu has no staff items | navigation | Unit | menu.test.js::TC-02-F3 | Planned |
| TC-02-F4 | Switching back to "Treasurer" restores the staff menu | navigation | UI | dual-role.spec.js::TC-02-F4 | Planned |
| TC-02-F5 | The switch reports its state with `aria-pressed` | usability | UI | dual-role.spec.js::TC-02-F5 | Planned |
| TC-02-F6 | People with only one kind of access see no switch | negative | Unit | view-switch.test.js::TC-02-F6 | Planned |
| TC-02-F7 | An admin who is also a homeowner sees "Admin" / "My household" | happy | UI | dual-role.spec.js::TC-02-F7 | Planned |
| TC-02-F8 | A board member who is also a homeowner sees "Board" / "My household" | happy | UI | dual-role.spec.js::TC-02-F8 | Planned |
| TC-02-F9 | The household view has no picker for other households | security | UI | dual-role.spec.js::TC-02-F9 | Planned |
| TC-02-F10 | The switch fits the top bar at 375 px | usability | UI | roles-phone.spec.js::TC-02-F10 | Planned |
| TC-02-F11 | After a reload, the dual-role person lands in a defined view, never mixing the two | navigation | UI | dual-role.spec.js::TC-02-F11 | Blocked on BA gap 13 |
| TC-02-F12 | Switching to "My household" doesn't let an announcement pop-up block the switch | integration | UI | dual-role.spec.js::TC-02-F12 | Planned |
| TC-02-G1 | A homeowner opening the Approvals address sees "You don't have access to this page" | navigation | UI | no-access.spec.js::TC-02-G1 `@smoke` | Planned |
| TC-02-G2 | No Approvals data is loaded behind the no-access page | security | UI | no-access.spec.js::TC-02-G2 | Planned |
| TC-02-G3 | "Go to my dashboard" opens the homeowner dashboard | navigation | UI | no-access.spec.js::TC-02-G3 | Planned |
| TC-02-G4 | Back from the no-access page returns to the previous page, not into the staff page | navigation | UI | no-access.spec.js::TC-02-G4 | Planned |
| TC-02-G5 | Refreshing the no-access page keeps it | navigation | UI | no-access.spec.js::TC-02-G5 | Planned |
| TC-02-G6 | Admin office staff opening the Approvals address see the no-access page | navigation | Unit | route-access.test.js::TC-02-G6 | Planned |
| TC-02-G7 | A board member opening the Homeowners address sees the no-access page | navigation | Unit | route-access.test.js::TC-02-G7 | Planned |
| TC-02-G8 | A guard opening the Settings or Homeowners address sees the no-access page | navigation | Unit | route-access.test.js::TC-02-G8 | Planned |
| TC-02-G9 | A treasurer's deep link to Approvals opens Approvals after signing in | navigation | UI | no-access.spec.js::TC-02-G9 | Planned |
| TC-02-G10 | A signed-out visitor opening a staff address sees the sign-in page, not the no-access page | navigation | UI | no-access.spec.js::TC-02-G10 | Planned |
| TC-02-G11 | No staff menu item is highlighted on the no-access page | navigation | UI | no-access.spec.js::TC-02-G11 | Planned |
| TC-02-G12 | The no-access page has a real heading and the copy of record | usability | UI | no-access.spec.js::TC-02-G12 | Planned |
| TC-02-G13 | A board member's new R1 addresses open, and Approvals still doesn't *(v1.1)* | navigation | Unit | route-access.test.js::TC-02-G13 | Planned |
| TC-02-H1 | After a grant, Settings → Staff lists "ZZ Treasurer T1 · Treasurer" | happy | UI | staff-settings.spec.js::TC-02-H1 | Planned |
| TC-02-H2 | The grant writes one `staff` record with who granted it and the request it cites *(provisional)* | data integrity | API | set-role-script.spec.js::TC-02-H2 | Planned |
| TC-02-H3 | The grant writes an activity log entry in the audit helper's shape | data integrity | API | set-role-script.spec.js::TC-02-H3 | Planned |
| TC-02-H4 | The newly granted treasurer sees the treasurer menu next time, without signing out | happy | UI | role-change-live.spec.js::TC-02-H4 | Planned |
| TC-02-H5 | A grant while the person has the portal open updates their menu without a reload | integration | UI | role-change-live.spec.js::TC-02-H5 | Planned |
| TC-02-H6 | The script refuses a grant with no board request reference | negative | Unit | set-role.test.js::TC-02-H6 | Planned |
| TC-02-H7 | The script prints the target project before writing | usability | Unit | set-role.test.js::TC-02-H7 | Planned |
| TC-02-H8 | Against a `-prod` project id, the script asks for typed confirmation and aborts on anything else | negative | API | set-role-script.spec.js::TC-02-H8 | Planned |
| TC-02-H9 | No service-account key file is in the repository | security | Unit | source-checks.test.js::TC-02-H9 | Planned |
| TC-02-H10 | Running the same grant twice leaves one `staff` record and the same role | data integrity | API | set-role-script.spec.js::TC-02-H10 | Planned |
| TC-02-H11 | Granting a role to an email with no account is refused clearly | negative | API | set-role-script.spec.js::TC-02-H11 | Planned |
| TC-02-H12 | Granting an unknown role is refused | negative | Unit | set-role.test.js::TC-02-H12 | Planned |
| TC-02-H13 | The first treasurer can be created when there is none | boundary | API | set-role-script.spec.js::TC-02-H13 | Planned |
| TC-02-H14 | A person holds one staff role at a time | boundary | API | set-role-script.spec.js::TC-02-H14 | Planned |
| TC-02-H15 | Settings → Staff is read-only and shows the Option B note | usability | UI | staff-settings.spec.js::TC-02-H15 `@smoke` | Planned |
| TC-02-H16 | Settings → Staff carries the heading "Staff and roles" | usability | UI | staff-settings.spec.js::TC-02-H16 | Planned |
| TC-02-H17 | Every `setRole` run alerts the owner *(provisional: SA-001 §8.3, not in REQ-002)* | integration | API | set-role-script.spec.js::TC-02-H17 | Blocked on BA gap 9 |
| TC-02-I1 | After removal, the next staff read from the removed person's device is refused | security | API | role-removal.spec.js::TC-02-I1 | Planned |
| TC-02-I2 | After removal, the next staff write from the removed person's device is refused | security | API | role-removal.spec.js::TC-02-I2 | Planned |
| TC-02-I3 | While online, the open Homeowners page changes to the no-access page within a minute | integration | UI | role-change-live.spec.js::TC-02-I3 | Planned |
| TC-02-I4 | Settings → Staff no longer lists the removed person | integration | UI | staff-settings.spec.js::TC-02-I4 | Planned |
| TC-02-I5 | Removal deletes the `staff` record and logs before and after *(provisional)* | data integrity | API | set-role-script.spec.js::TC-02-I5 | Planned |
| TC-02-I6 | Removal signs the person's device out when its token next refreshes | security | UI *(forced refresh)* | role-change-live.spec.js::TC-02-I6 | Planned |
| TC-02-I7 | A device that was offline at removal is refused on reconnect, and staff data on screen is cleared | security | UI | role-change-live.spec.js::TC-02-I7 | Planned |
| TC-02-I8 | Removal is refused on every device the person is signed in on | concurrency | UI | role-change-live.spec.js::TC-02-I8 | Planned |
| TC-02-I9 | A removed staff member who is also a homeowner keeps household access | security | API | role-removal.spec.js::TC-02-I9 | Blocked on BA gap 4 (partial: the sign-out half) |
| TC-02-I10 | A downgraded treasurer's treasurer actions are refused at once | security | API | role-removal.spec.js::TC-02-I10 | Blocked on BA gap 10 (partial: the settings half runs) |
| TC-02-I11 | After the token refreshes, the downgraded person has the admin menu and admin access | integration | UI | role-change-live.spec.js::TC-02-I11 | Planned |
| TC-02-I12 | A downgrade revokes the person's tokens | security | UI *(forced refresh)* | role-change-live.spec.js::TC-02-I12 | Planned |
| TC-02-I13 | An upgrade (admin → treasurer) does not sign the person out, and treasurer access works after the app refreshes the token | status enumeration | UI | role-change-live.spec.js::TC-02-I13 | Planned |
| TC-02-I14 | A lateral change (admin → board) refuses admin writes at once | status enumeration | API | role-removal.spec.js::TC-02-I14 | Planned |
| TC-02-I15 | A staff action submitted just after removal is refused with a message, not silently | stale reference | UI | role-change-live.spec.js::TC-02-I15 | Planned |
| TC-02-I16 | Re-granting a removed role restores access | happy | API | set-role-script.spec.js::TC-02-I16 | Planned |
| TC-02-J1 | Removing the only treasurer is refused with the copy of record | negative | API | last-treasurer.spec.js::TC-02-J1 | Planned |
| TC-02-J2 | After the refusal, nothing about the treasurer changed | data integrity | API | last-treasurer.spec.js::TC-02-J2 | Planned |
| TC-02-J3 | Downgrading the only treasurer is refused too | negative | API | last-treasurer.spec.js::TC-02-J3 | Blocked on BA gap 3 |
| TC-02-J4 | With two treasurers, removing one is allowed | boundary | API | last-treasurer.spec.js::TC-02-J4 | Planned |
| TC-02-J5 | Two removals at the same moment leave at least one treasurer | concurrency | API | last-treasurer.spec.js::TC-02-J5 | Planned |
| TC-02-J6 | A refused removal records no completed role change | data integrity | API | last-treasurer.spec.js::TC-02-J6 | Planned |
| TC-02-K1 | While roles load, a homeowner sees a skeleton menu, never a staff menu that then disappears | usability | UI | roles-a11y.spec.js::TC-02-K1 | Planned |
| TC-02-K2 | While roles load, a staff member never sees the homeowner or not-linked screen first | usability | UI | roles-a11y.spec.js::TC-02-K2 | Planned |
| TC-02-K3 | The no-access page works at 375 px | usability | UI | roles-phone.spec.js::TC-02-K3 | Planned |
| TC-02-K4 | The role switch works by keyboard | usability | UI | roles-a11y.spec.js::TC-02-K4 | Planned |
| TC-02-K5 | A screen reader announces the switch's group name and pressed state | usability | Manual | Manual: real screen reader (VoiceOver, TalkBack)::TC-02-K5 | Planned |
| TC-02-K6 | Arriving on the no-access page moves focus to its content | usability | UI | no-access.spec.js::TC-02-K6 | Planned |
| TC-02-K7 | At phone width each role's menu is inside the side drawer | usability | UI | roles-phone.spec.js::TC-02-K7 | Planned |
| TC-02-K8 | The switch and the no-access page meet AA contrast | usability | UI | roles-a11y.spec.js::TC-02-K8 | Planned |
| TC-02-K9 | Settings → Staff is readable on a phone | usability | UI | roles-phone.spec.js::TC-02-K9 | Planned |
| TC-02-K10 | A refused staff action tells the person what to do | usability | Unit | access-messages.test.js::TC-02-K10 | Planned |
| TC-02-K11 | The no-access page reflows at 320 px and 200 % zoom | usability | UI | no-access.spec.js::TC-02-K11 | Planned |
| TC-02-L1 | Nobody sees the open "Homeowner \| Admin \| Guard" switch | back-compat | UI | role-menus.spec.js::TC-02-L1 | Planned |
| TC-02-L2 | A homeowner has no "Viewing as" picker | back-compat | UI | role-menus.spec.js::TC-02-L2 | Planned |
| TC-02-L3 | Editing browser storage grants no role | security | UI | role-menus.spec.js::TC-02-L3 | Planned |
| TC-02-L4 | "Reset demo data" exists for no role | back-compat | Unit | source-checks.test.js::TC-02-L4 | Planned |
| TC-02-L5 | The top bar shows the signed-in person's name, not "HOA Treasurer" | back-compat | UI | role-menus.spec.js::TC-02-L5 | Planned |
| TC-02-L6 | Both brand builds show the same role menus | regression | UI | role-menus.spec.js::TC-02-L6 | Planned |
| TC-02-L7 | An existing homeowner who is later made staff keeps their household access | back-compat | UI | role-change-live.spec.js::TC-02-L7 | Planned |
| TC-02-M1 | 30 minutes trying to read or write past the rules as each role | exploratory | Manual | Manual: exploratory charter::TC-02-M1 | Planned |
| TC-02-M2 | 20 minutes changing roles rapidly across two devices | exploratory | Manual | Manual: exploratory charter::TC-02-M2 | Planned |
| TC-02-M3 | 15 minutes as a dual-role person mixing the two views | exploratory | Manual | Manual: exploratory charter::TC-02-M3 | Planned |

## TC-04 Invite and link (REQ-004): planned for the real app

Triaged by QE from [TC-04](TC-04-invite-and-link-v1.md): v1 on 2026-11-28, and the **v1.1** delta (REQ-004 r6, 145 new cases, marked *(v1.1)* below) the same day. Like TC-01's rows, these target the **real app** (Firebase Auth, Firestore and Functions on the Emulator Suite), which doesn't exist yet, so nothing is automated. Each row is:

- **Planned**;
- **Deferred: Step 2**, waiting for the email provider, which the owner hasn't picked yet (ADR-002);
- or **Blocked** on an open decision (decision 5, the board's people limit, or the provider's bounce events).

**NG-n part held** marks a row where one named part waits on a new BA gap; the rest of the row is automated now. *provisional* marks a row that rests on a REQ-004 r5/r6 design detail SA-001 Final doesn't carry yet (`changeOwner`, `memberOf`, slots and so on). Email is asserted at the `mail` queue, never as delivered mail.

Reasons, the Unit list for Dev, the locator contract and the automation order are in TC-04's **QE triage** section. Unit files are Dev's, under `shared/domain/`, `web/src/features/invites/`, `web/src/app/` and `functions/src/mail/` (paths anticipated from SA-001 §9). API specs live in `tests/specs/api/`, the staging spec in `tests/specs/staging/`, and UI specs in `tests/specs/ui/`.

| Layer | Cases | New in v1.1 | Share of automated | Blocked | Deferred: Step 2 |
|---|---|---|---|---|---|
| Unit | 85 | 45 | 23% | 0 | 15 |
| API | 178 (1 on staging) | 59 | 47% | 9 | 34 |
| UI | 111 (4 `mobile`, 3 `exclusive`) | 41 | 30% | 1 | 20 |
| Journey | 1 | 0 | <1% | 0 | 0 |
| Manual | 7 (1 staging) | 0 | — | 0 | 1 |
| **Total** | **382** | **145** | | **10** | **70** |

302 rows are runnable once the app exists; 18 of them have a Step 2 half that waits. 33 rows have an NG part held. 28 rows are *provisional*. E15 and J4 were retired in v1.1, and their rows are removed.

**Gaps:** none. Every case has a layer and a named test or manual run.

**Overlaps:**

- **With TC-02, both at API:** TC-04-K2 with TC-02-D5, and TC-04-M2 with TC-02-C13. QA accepted that TC-04 keeps both tests, so the TC-02 rows become cross-references.
- **With TC-01:** TC-04-Y2 with TC-01-F20. It's one test that reports both ids.
- **Inside TC-04, at the same layer:**
  - V6 and V7 re-prove E14's rule (Unit);
  - Y15 and Z5 run in C28's test (API);
  - S5 and S11 share one sequence (API).

  Each pair runs as one test reporting every id (TC-04 finding 2).

**Smoke additions** (new rows, not TC-04 cases), reconciled with TC-03. TC-03's smoke already loads the directory for admin and treasurer. Item 1 is TC-04-P1 tagged `@smoke` in its own spec (its row is under **Cases**), so it has no row here.

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| SMK-join-link | `/join#{fixture code}` opens the confirm screen (Yes never pressed) | happy | UI | smoke.spec.js::SMK-join-link | Deferred: Step 2, unless Step 1 ships `/join` (NG-14) |
| SMK-admin-household-detail | Household detail (4E) opens for admin office staff with People, Invitations and "Change of owner" | happy | UI | smoke.spec.js::SMK-admin-household-detail | Planned |
| SMK-treasurer-household-detail | Household detail (4E) opens for the treasurer with People, Invitations and "Change of owner" | happy | UI | smoke.spec.js::SMK-treasurer-household-detail | Planned |
| SMK-admin-homeowners-portal | On the directory TC-03's smoke loads: a link-status pill on every row, plus "Invite selected" and "Print invite slips" | happy | UI | smoke.spec.js::SMK-admin-homeowners-portal | Planned ("Invite selected" half: Step 2) |
| SMK-admin-invite-settings | Settings → Invitations opens for admin office staff with both fields and "Save" (Save not pressed) | happy | UI | smoke.spec.js::SMK-admin-invite-settings | Planned |
| SMK-treasurer-invite-settings | Settings → Invitations opens for the treasurer with both fields and "Save" (Save not pressed) | happy | UI | smoke.spec.js::SMK-treasurer-invite-settings | Planned |
| SMK-step1-directory | In a step-1 build the directory shows "Print slip" and "Print invite slips" and no email control | happy | UI | smoke.spec.js::SMK-step1-directory | Planned |

**Cases**

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-04-A1 | A second Invite for a household whose owner slot has an unused invitation makes no new code | negative | API | invites-create.spec.js::TC-04-A1 | Deferred: Step 2 (email provider) · *provisional* |
| TC-04-A2 | A household with an active invitation offers "Resend invitation", not "Invite" | usability | Unit | shared/domain/linkStatus.test.js::TC-04-A2 | Deferred: Step 2 (email provider) |
| TC-04-A3 | A household whose only invitation expired is invited again, and its old code reads "replaced" | negative | API | invites-create.spec.js::TC-04-A3 | Planned (Step 2 half deferred) |
| TC-04-A4 | Resend is refused for a used invitation, and the member stays linked | negative | API | invites-create.spec.js::TC-04-A4 | Deferred: Step 2 (email provider) |
| TC-04-A5 | Withdrawing an active invitation makes its code "no longer valid" | happy | API | invites-cancel.spec.js::TC-04-A5 | Planned |
| TC-04-A6 | Cancelling a used invitation is refused and the member stays linked | negative | API | invites-cancel.spec.js::TC-04-A6 | Planned |
| TC-04-A7 | Withdrawing an invitation that is already cancelled, or replaced, changes nothing | negative | API | invites-cancel.spec.js::TC-04-A7 | Planned · NG-9 part held |
| TC-04-A8 | When a used invitation's expiry date passes, the member stays linked | boundary | API | invites-redeem.spec.js::TC-04-A8 | Planned |
| TC-04-A9 | Stored invitation status only ever holds active, used, replaced or cancelled | data integrity | API | invites-integrity.spec.js::TC-04-A9 | Planned |
| TC-04-A10 | Every cancellation stores the reason that caused it *(v1.1)* | data integrity | API | invites-cancel.spec.js::TC-04-A10 | Planned · *provisional* |
| TC-04-A11 | Every invitation records its slot: the owner slot, or one person slot per "Invite another person" *(v1.1)* | data integrity | API | invites-create.spec.js::TC-04-A11 | Planned (Step 2 half deferred) · *provisional* |
| TC-04-A12 | Resend, Print slip and Withdraw on an Invitations line act on that line's slot only *(v1.1)* | integration | API | invites-create.spec.js::TC-04-A12 | Planned (Step 2 half deferred) |
| TC-04-B1 | Generated codes are 8 characters from the 32-character alphabet, shown as XXXX-XXXX | data integrity | Unit | shared/domain/inviteCode.test.js::TC-04-B1 | Planned |
| TC-04-B2 | 1,000 generated codes are all different | data integrity | Unit | shared/domain/inviteCode.test.js::TC-04-B2 | Planned |
| TC-04-B3 | No invitation document holds the plain code | security | API | invites-secrecy.spec.js::TC-04-B3 | Planned |
| TC-04-B4 | The invitation id is a keyed hash, not a plain hash of the code | security | API | invites-secrecy.spec.js::TC-04-B4 | Planned |
| TC-04-B5 | The email's code and body are removed from the mail document once it is sent | security | API | mail-queue.spec.js::TC-04-B5 | Deferred: Step 2 (email provider) |
| TC-04-B6 | The email's code and body are removed from the mail document when hand-off fails | security | API | mail-queue.spec.js::TC-04-B6 | Deferred: Step 2 (email provider) |
| TC-04-B7 | Invitation audit entries hold no codes, contacts or homeowner names | security | API | invites-audit-logs.spec.js::TC-04-B7 | Planned · NG-11 part held |
| TC-04-B8 | Function logs contain no code and no email address | security | API | invites-audit-logs.spec.js::TC-04-B8 | Planned |
| TC-04-B9 | The email link carries the code after `#`, never in the path or query | security | UI | join-deep-link.spec.js::TC-04-B9 | Deferred: Step 2 (email provider) |
| TC-04-B10 | Printing stores no slip PDF on the server | security | UI | print-slips.spec.js::TC-04-B10 | Planned |
| TC-04-B11 | Staff cannot see an existing code again after it is made | security | API | invites-secrecy.spec.js::TC-04-B11 | Planned |
| TC-04-C1 | A printed code typed in lower case with a space opens the confirm screen | happy | UI | join-code-entry.spec.js::TC-04-C1 | Planned |
| TC-04-C2 | The code is accepted in its printed form with the hyphen | boundary | Unit | shared/domain/inviteCode.test.js::TC-04-C2 | Planned |
| TC-04-C3 | The code is accepted with no separator | boundary | Unit | shared/domain/inviteCode.test.js::TC-04-C3 | Planned |
| TC-04-C4 | Leading, trailing and mixed spaces and hyphens are ignored | boundary | Unit | shared/domain/inviteCode.test.js::TC-04-C4 | Planned |
| TC-04-C5 | "Yes, link my account" lands the person on the lot's dashboard | happy | UI | join-code-entry.spec.js::TC-04-C5 | Planned |
| TC-04-C6 | Redeeming marks the invitation used and creates one membership with the invite's details | integration | API | invites-redeem.spec.js::TC-04-C6 | Planned |
| TC-04-C7 | After a redeem, staff see "Linked · 1 person" and the person's own account name | integration | Journey | invite-link.journey.spec.js::TC-04-C7 | Planned · NG-2 part held |
| TC-04-C8 | Checking a code returns only the lot and the owner name on file | security | API | invites-secrecy.spec.js::TC-04-C8 | Planned |
| TC-04-C9 | The confirm screen shows the lot and the owner on file, nothing else | usability | UI | join-code-entry.spec.js::TC-04-C9 | Planned |
| TC-04-C10 | "No, this isn't my lot" returns to an empty "Enter your invite code" with the contact-office line | negative | UI | join-code-entry.spec.js::TC-04-C10 | Planned |
| TC-04-C11 | After "No, this isn't my lot" the code is still unused and works for the right person | integration | UI | join-code-entry.spec.js::TC-04-C11 | Planned |
| TC-04-C12 | A code that doesn't exist shows the "doesn't match" message | negative | UI | join-code-entry.spec.js::TC-04-C12 | Planned |
| TC-04-C13 | An empty code shows "Enter the code from your invitation." and the server is not asked | negative | Unit | web/src/features/invites/join-controller.test.js::TC-04-C13 | Planned |
| TC-04-C14 | A code of the wrong length, or with a 0, gets the format message and is not sent | negative | Unit | shared/domain/inviteCode.test.js::TC-04-C14 | Planned |
| TC-04-C15 | The confirm screen shows the owner name on file at the time of the check | integration | API | invites-redeem.spec.js::TC-04-C15 | Planned |
| TC-04-C16 | A code with the letter O, the letter I or the digit 1 gets the format message *(v1.1)* | boundary | Unit | web/src/features/invites/join-controller.test.js::TC-04-C16 | Planned |
| TC-04-C17 | The server refuses an empty or malformed code without looking it up or counting it *(v1.1)* | security | API | invites-redeem.spec.js::TC-04-C17 | Planned |
| TC-04-C18 | After a format message, what was typed stays in the field *(v1.1)* | usability | UI | join-code-entry.spec.js::TC-04-C18 | Planned |
| TC-04-C19 | A locked account linked to another lot is told it is locked *(v1.1)* | negative | Unit | shared/domain/inviteCheckOrder.test.js::TC-04-C19 | Planned |
| TC-04-C20 | A person linked elsewhere entering a used code is told she's already linked *(v1.1)* | negative | Unit | shared/domain/inviteCheckOrder.test.js::TC-04-C20 | Planned |
| TC-04-C21 | An expired code for a deactivated household reads "no longer valid" *(v1.1)* | negative | Unit | shared/domain/inviteCheckOrder.test.js::TC-04-C21 | Planned |
| TC-04-C22 | An expired code that was withdrawn reads "no longer valid" *(v1.1)* | negative | Unit | shared/domain/inviteCheckOrder.test.js::TC-04-C22 | Planned |
| TC-04-C23 | An expired code that was replaced reads "replaced" *(v1.1)* | negative | Unit | shared/domain/inviteCheckOrder.test.js::TC-04-C23 | Planned |
| TC-04-C24 | "Continue" while offline shows the offline line and keeps the code *(v1.1)* | negative | UI | join-code-entry.spec.js::TC-04-C24 | Planned |
| TC-04-C25 | "Continue" when the server errors shows "We couldn't check the code…" *(v1.1)* | negative | Unit | web/src/features/invites/join-controller.test.js::TC-04-C25 | Planned |
| TC-04-C26 | "Yes, link my account" while offline shows the offline line and links nothing *(v1.1)* | negative | UI | join-code-entry.spec.js::TC-04-C26 | Planned |
| TC-04-C27 | "Yes, link my account" when the server errors shows "We couldn't link your account…" *(v1.1)* | negative | Unit | web/src/features/invites/join-controller.test.js::TC-04-C27 | Planned |
| TC-04-C28 | Pressing "Yes, link my account" again after a lost reply lands on the dashboard with one membership *(v1.1)* | concurrency | API | invites-redeem.spec.js::TC-04-C28 | Planned |
| TC-04-D1 | The 5th wrong code in 15 minutes is still checked and shows "doesn't match" | boundary | Unit | shared/domain/inviteAttempts.test.js::TC-04-D1 | Planned |
| TC-04-D2 | The 6th attempt in the window shows "Too many wrong codes. Try again in 15 minutes." | boundary | Unit | shared/domain/inviteAttempts.test.js::TC-04-D2 | Planned |
| TC-04-D3 | A right code entered while locked is not checked and reveals nothing | security | API | invites-attempts.spec.js::TC-04-D3 | Planned |
| TC-04-D4 | 14:59 after the first refused code the account is still locked | boundary | Unit | shared/domain/inviteAttempts.test.js::TC-04-D4 | Planned |
| TC-04-D5 | 15 minutes after the first refused code the account can try again | boundary | Unit | shared/domain/inviteAttempts.test.js::TC-04-D5 | Planned |
| TC-04-D6 | Codes entered while locked don't extend the lock | boundary | Unit | shared/domain/inviteAttempts.test.js::TC-04-D6 | Planned |
| TC-04-D7 | Expired codes don't count towards the limit | negative | Unit | shared/domain/inviteAttempts.test.js::TC-04-D7 | Planned |
| TC-04-D8 | Already-used codes don't count towards the limit | negative | Unit | shared/domain/inviteAttempts.test.js::TC-04-D8 | Planned |
| TC-04-D9 | Refusals other than "doesn't match" never count towards the limit | negative | Unit | shared/domain/inviteAttempts.test.js::TC-04-D9 | Planned |
| TC-04-D10 | Non-counting refusals in between don't reset or skip the count | boundary | Unit | shared/domain/inviteAttempts.test.js::TC-04-D10 | Planned |
| TC-04-D11 | Another account is not locked when one account is | security | API | invites-attempts.spec.js::TC-04-D11 | Planned |
| TC-04-D12 | The lock follows the account across sign-out and a second device | security | API | invites-attempts.spec.js::TC-04-D12 | Planned |
| TC-04-D13 | Wrong codes sent straight to redeemInvite count and lock the same way | security | API | invites-attempts.spec.js::TC-04-D13 | Planned |
| TC-04-D14 | Wrong codes spread over more than 15 minutes don't lock | boundary | Unit | shared/domain/inviteAttempts.test.js::TC-04-D14 | Planned |
| TC-04-D15 | A successful link clears earlier wrong codes, so a later code is answered on its merits | boundary | Unit | shared/domain/inviteAttempts.test.js::TC-04-D15 | Planned |
| TC-04-D16 | A spike of wrong codes across the project raises the alert | security | Manual *(staging)* | Manual: staging go-live checks::TC-04-D16 | Planned · *provisional* |
| TC-04-D17 | Pressing "No, this isn't my lot" doesn't count as a wrong code | negative | UI | join-code-entry.spec.js::TC-04-D17 | Planned |
| TC-04-D18 | A successful redeem sets the account's wrong-code record back to 0 in the same transaction *(v1.1)* | data integrity | API | invites-redeem.spec.js::TC-04-D18 | Planned |
| TC-04-E1 | An emailed invitation made Nov 28 shows "Invited · expires Dec 5, 2026" | happy | UI | invite-directory.spec.js::TC-04-E1 | Deferred: Step 2 (email provider) |
| TC-04-E2 | A slip printed Nov 28 expires at the end of Dec 28, 2026 | happy | UI | invite-directory.spec.js::TC-04-E2 | Planned |
| TC-04-E3 | A code is still accepted at 23:59:59 Manila on its expiry date | boundary | Unit | shared/domain/inviteExpiry.test.js::TC-04-E3 | Planned |
| TC-04-E4 | At 00:00:00 Manila the next day the code is refused as expired | boundary | Unit | shared/domain/inviteExpiry.test.js::TC-04-E4 | Planned |
| TC-04-E5 | An invitation made just after Manila midnight takes its date from Manila, not UTC | boundary | Unit | shared/domain/inviteExpiry.test.js::TC-04-E5 | Planned (Step 2 half deferred) |
| TC-04-E6 | The pill turns "Invite expired" at Manila midnight with no one doing anything | integration | Unit | shared/domain/linkStatus.test.js::TC-04-E6 | Planned |
| TC-04-E7 | An invitation spanning the year end shows the new year | boundary | Unit | shared/domain/inviteExpiry.test.js::TC-04-E7 | Planned (Step 2 half deferred) |
| TC-04-E8 | An invitation ending on a leap day shows Feb 29 | boundary | Unit | shared/domain/inviteExpiry.test.js::TC-04-E8 | Planned |
| TC-04-E9 | A device clock set back does not make an expired code work | security | UI | join-code-entry.spec.js::TC-04-E9 | Planned |
| TC-04-E10 | The same expiry date, with the year, appears everywhere it is shown | integration | UI | invite-directory.spec.js::TC-04-E10 | Planned (Step 2 half deferred) · NG-13 part held |
| TC-04-E11 | A changed expiry setting applies to invitations made after the change | integration | API | invites-create.spec.js::TC-04-E11 | Deferred: Step 2 (email provider) · *provisional* |
| TC-04-E12 | Invitations made before a settings change keep their original expiry | back-compat | API | invites-create.spec.js::TC-04-E12 | Deferred: Step 2 (email provider) |
| TC-04-E13 | With no expiry setting stored, the defaults 7 and 30 days apply | boundary | Unit | shared/domain/inviteExpiry.test.js::TC-04-E13 | Planned · *provisional* |
| TC-04-E14 | An expiry setting outside 1 to 90 whole days is refused | boundary | Unit | shared/domain/inviteExpiry.test.js::TC-04-E14 | Planned |
| TC-04-E16 | A confirm screen left open past midnight on the expiry day refuses the link | stale reference | API | invites-redeem.spec.js::TC-04-E16 | Planned |
| TC-04-F1 | A code someone else used is refused as already used | negative | API | invites-redeem.spec.js::TC-04-F1 | Planned |
| TC-04-F2 | That refusal creates no membership and leaves the first member linked | data integrity | API | invites-redeem.spec.js::TC-04-F2 | Planned |
| TC-04-F3 | The person who used a code enters it again and lands on the dashboard | happy | UI | join-code-entry.spec.js::TC-04-F3 | Planned |
| TC-04-F4 | Re-entering one's own code creates no second membership and no extra audit entry | data integrity | API | invites-redeem.spec.js::TC-04-F4 | Planned |
| TC-04-F5 | "Yes, link my account" is disabled while the link is in flight | concurrency | Unit | web/src/features/invites/join-controller.test.js::TC-04-F5 | Planned |
| TC-04-F6 | Two rapid redeem calls from the same account make one membership | concurrency | API | invites-redeem-race.spec.js::TC-04-F6 | Planned |
| TC-04-F7 | The same account redeeming on two devices at once ends up linked once | concurrency | API | invites-redeem-race.spec.js::TC-04-F7 | Planned |
| TC-04-F8 | Two people submitting the same unused code at once: exactly one is linked | concurrency | API | invites-redeem-race.spec.js::TC-04-F8 | Planned |
| TC-04-F9 | Ten parallel redeems of one code create exactly one membership | concurrency | API | invites-redeem-race.spec.js::TC-04-F9 | Planned |
| TC-04-F10 | Negative control: ten parallel redeems of ten different codes all succeed | concurrency | API | invites-redeem-race.spec.js::TC-04-F10 | Planned |
| TC-04-F11 | The person who used a code re-enters it after its expiry date and lands on the dashboard | boundary | API | invites-redeem.spec.js::TC-04-F11 | Planned |
| TC-04-G1 | "Invite" queues one email to the contact address with the subject of record | happy | API | invites-create.spec.js::TC-04-G1 | Deferred: Step 2 (email provider) |
| TC-04-G2 | The email subject carries no lot or person's name | security | Unit | functions/src/mail/invite-email.test.js::TC-04-G2 | Deferred: Step 2 (email provider) |
| TC-04-G3 | The email body follows the copy of record | usability | Unit | functions/src/mail/invite-email.test.js::TC-04-G3 | Deferred: Step 2 (email provider) |
| TC-04-G4 | Resend queues a new email to the same address | happy | UI | invite-directory.spec.js::TC-04-G4 | Deferred: Step 2 (email provider) |
| TC-04-G5 | Resend leaves exactly one active invitation, marking the old one replaced | data integrity | API | invites-create.spec.js::TC-04-G5 | Deferred: Step 2 (email provider) |
| TC-04-G6 | The old code after a resend shows the "replaced" message | negative | API | invites-redeem.spec.js::TC-04-G6 | Deferred: Step 2 (email provider) |
| TC-04-G7 | Resending an expired invitation gives a working new code and the old one reads "replaced" | happy | API | invites-create.spec.js::TC-04-G7 | Deferred: Step 2 (email provider) |
| TC-04-G8 | No screen says an invitation was sent or delivered while it is only queued | usability | UI | invite-directory.spec.js::TC-04-G8 | Deferred: Step 2 (email provider) |
| TC-04-G9 | An email the provider refuses at hand-off shows "Email failed" with "Resend invitation" and "Print slip" | negative | API | mail-queue.spec.js::TC-04-G9 | Deferred: Step 2 (email provider) |
| TC-04-G10 | Resend from "Email failed" queues a new email and shows Invited | happy | API | invites-create.spec.js::TC-04-G10 | Deferred: Step 2 (email provider) |
| TC-04-G11 | "Print slip" from "Email failed" makes a print code and the email code stops working | integration | API | invites-create.spec.js::TC-04-G11 | Deferred: Step 2 (email provider) |
| TC-04-G12 | A bounce reported later shows "Email failed" with Resend and Print slip | negative | API | mail-queue.spec.js::TC-04-G12 | Blocked on the email provider (bounce events); Step 2 |
| TC-04-G13 | A bounce for a replaced invitation doesn't mark a household with a newer invitation as failed | stale reference | API | mail-queue.spec.js::TC-04-G13 | Blocked on the email provider (bounce events); Step 2 |
| TC-04-G14 | A late or repeated bounce never unlinks a member or duplicates state | data integrity | API | mail-queue.spec.js::TC-04-G14 | Blocked on the email provider (bounce events); Step 2 |
| TC-04-G15 | A recipient outside the staging allow-list is never handed to the provider | security | API *(staging)* | mail-allow-list.staging.spec.js::TC-04-G15 | Deferred: Step 2 (email provider) |
| TC-04-G16 | A household with no email offers "Print slip", and an email invite for it is refused | negative | API | invites-create.spec.js::TC-04-G16 | Deferred: Step 2 (email provider) |
| TC-04-G17 | Resending while the earlier email is still queued hands over only the new email | concurrency | API | mail-queue.spec.js::TC-04-G17 | Deferred: Step 2 (email provider) · *provisional* |
| TC-04-G18 | After the contact email is corrected, Resend goes to the new address and replaces the old invitation | integration | API | mail-queue.spec.js::TC-04-G18 | Deferred: Step 2 (email provider) |
| TC-04-G19 | Before the email provider is chosen, the email controls are not shown at all | usability | UI | invite-directory.spec.js::TC-04-G19 | Planned |
| TC-04-G20 | "Invite" makes the household's owner invitation with the relation "Owner" *(v1.1)* | integration | API | invites-create.spec.js::TC-04-G20 | Deferred: Step 2 (email provider) |
| TC-04-G21 | The email footer reads the copy of record *(v1.1)* | usability | Unit | functions/src/mail/invite-email.test.js::TC-04-G21 | Deferred: Step 2 (email provider) |
| TC-04-G22 | The household detail's invitation line reads "Queued", then "Sent", then "Email failed" if refused *(v1.1)* | usability | UI | invite-directory.spec.js::TC-04-G22 | Deferred: Step 2 (email provider) |
| TC-04-G23 | With email off, `createInvites` refuses an email invitation *(v1.1)* | security | API | invites-create.spec.js::TC-04-G23 | Planned · *provisional* |
| TC-04-G24 | In step 1, every household that isn't linked offers "Print slip", and "Print invite slips" works on a selection *(v1.1)* | happy | UI | invite-directory.spec.js::TC-04-G24 | Planned |
| TC-04-G25 | An email that was skipped is never shown or counted as "Email failed" *(v1.1)* | usability | API | mail-queue.spec.js::TC-04-G25 | Deferred: Step 2 (email provider) · *provisional* |
| TC-04-H1 | Selecting 400 households, 20 without email, shows the bulk confirm of record | happy | UI | bulk-invite.spec.js::TC-04-H1 | Deferred: Step 2 (email provider) · NG-13 part held |
| TC-04-H2 | After confirming, the button reads "Queuing…" and is disabled until all are queued | concurrency | Unit | web/src/features/invites/staff-actions.test.js::TC-04-H2 | Deferred: Step 2 (email provider) |
| TC-04-H3 | When done, "380 invitations queued. Any that fail are marked Email failed in the list." | happy | UI | bulk-invite.spec.js::TC-04-H3 | Deferred: Step 2 (email provider) |
| TC-04-H4 | Exactly 380 emails are queued and the 20 without email are untouched | data integrity | API | invites-create.spec.js::TC-04-H4 | Deferred: Step 2 (email provider) |
| TC-04-H5 | Pressing "Invite selected" again skips households with an unused invitation | negative | API | invites-create.spec.js::TC-04-H5 | Deferred: Step 2 (email provider) |
| TC-04-H6 | For a mix of 50, the confirm and done messages say 35, and 35 are queued | usability | UI | bulk-invite.spec.js::TC-04-H6 | Deferred: Step 2 (email provider) |
| TC-04-H7 | Linked households in a bulk selection are skipped and get no invitation | negative | API | invites-create.spec.js::TC-04-H7 | Deferred: Step 2 (email provider) |
| TC-04-H8 | The bulk confirm with no zero-count lines, and the singular, reads correctly | boundary | Unit | web/src/features/invites/bulk-summary.test.js::TC-04-H8 | Deferred: Step 2 (email provider) |
| TC-04-H9 | Cancelling the bulk confirm queues nothing | navigation | UI | bulk-invite.spec.js::TC-04-H9 | Deferred: Step 2 (email provider) |
| TC-04-H10 | After a bulk run, failed emails show "Email failed" and the rest "Invited" | usability | UI | bulk-invite.spec.js::TC-04-H10 | Deferred: Step 2 (email provider) |
| TC-04-H11 | A bulk run interrupted and retried makes no duplicates | concurrency | API | invites-create.spec.js::TC-04-H11 | Deferred: Step 2 (email provider) |
| TC-04-H12 | "Print 20 slips" in the bulk confirm leads to printing for the households without email | navigation | UI | bulk-invite.spec.js::TC-04-H12 | Planned (Step 2 half deferred) |
| TC-04-H13 | When no selected household has an email, the confirm offers only printing *(v1.1)* | boundary | Unit | web/src/features/invites/bulk-summary.test.js::TC-04-H13 | Deferred: Step 2 (email provider) |
| TC-04-H14 | When every selected household is skipped, the confirm offers only "Close" *(v1.1)* | boundary | Unit | web/src/features/invites/bulk-summary.test.js::TC-04-H14 | Deferred: Step 2 (email provider) |
| TC-04-H15 | Inviting one household says "1 invitation queued. If it fails, it is marked Email failed in the list." *(v1.1)* | boundary | Unit | web/src/features/invites/bulk-summary.test.js::TC-04-H15 | Deferred: Step 2 (email provider) |
| TC-04-H16 | An interrupted bulk run shows the "Some invitations may not have been queued…" line *(v1.1)* | negative | UI | bulk-invite.spec.js::TC-04-H16 | Deferred: Step 2 (email provider) |
| TC-04-H17 | Linked households in a selection are counted in the skipped line *(v1.1)* | usability | Unit | web/src/features/invites/bulk-summary.test.js::TC-04-H17 | Deferred: Step 2 (email provider) |
| TC-04-I1 | "Print invite slips" for 20 households shows the print confirm of record | happy | UI | print-slips.spec.js::TC-04-I1 | Planned |
| TC-04-I2 | Confirming downloads one PDF with one slip per household | happy | UI | print-slips.spec.js::TC-04-I2 | Planned |
| TC-04-I3 | Each slip shows the copy of record: HOA, lot, code, expiry, how to join | usability | Unit | web/src/features/invites/slip-pdf.test.js::TC-04-I3 | Planned |
| TC-04-I4 | Slips show no balance, email or phone number | security | UI | print-slips.spec.js::TC-04-I4 | Planned |
| TC-04-I5 | The PDF shows "Delete this file after printing." | usability | Unit | web/src/features/invites/slip-pdf.test.js::TC-04-I5 | Planned |
| TC-04-I6 | Every printed code links to the lot printed beside it | data integrity | UI | print-slips.spec.js::TC-04-I6 | Planned |
| TC-04-I7 | Printing again makes the earlier unused print code show "replaced" | negative | API | invites-create.spec.js::TC-04-I7 | Planned |
| TC-04-I8 | Printing a slip for a household with an unused emailed owner invitation stops the email code | integration | API | invites-create.spec.js::TC-04-I8 | Deferred: Step 2 (email provider) |
| TC-04-I9 | Printing the owner's slip leaves a second person's invitation working | integration | API | invites-create.spec.js::TC-04-I9 | Planned |
| TC-04-I10 | A linked household is skipped by "Print invite slips" and its member is untouched | integration | API | invites-create.spec.js::TC-04-I10 | Planned |
| TC-04-I11 | Cancelling the print confirm keeps the earlier codes working | negative | UI | print-slips.spec.js::TC-04-I11 | Planned |
| TC-04-I12 | Pressing the print confirm twice quickly makes one printed invitation per household and one PDF | concurrency | Unit | web/src/features/invites/staff-actions.test.js::TC-04-I12 | Planned |
| TC-04-I13 | A printed slip is legible and cut-able | usability | Manual | Manual: printed-slip check (A4 and Letter)::TC-04-I13 | Planned |
| TC-04-I14 | "Print slip" on a single no-email row asks "Print 1 slip?" and downloads a one-slip PDF | happy | UI | print-slips.spec.js::TC-04-I14 | Planned |
| TC-04-I15 | The print confirm says how many earlier invitations stop working and how many are skipped *(v1.1)* | usability | Unit | web/src/features/invites/bulk-summary.test.js::TC-04-I15 | Planned · NG-6 part held |
| TC-04-I16 | A print that fails shows "The slips weren't made. Check your connection and try again." *(v1.1)* | negative | Unit | web/src/features/invites/staff-actions.test.js::TC-04-I16 | Planned · NG-7 part held |
| TC-04-J1 | "Invite another person" with Family and an email gives the second person their own code | happy | API | invites-create.spec.js::TC-04-J1 | Deferred: Step 2 (email provider) |
| TC-04-J2 | After the second person redeems, the directory shows "Linked · 2 people" | integration | API | invites-integrity.spec.js::TC-04-J2 | Deferred: Step 2 (email provider) |
| TC-04-J3 | The relation the admin picked is what the household detail shows | integration | UI | invite-directory.spec.js::TC-04-J3 | Deferred: Step 2 (email provider) · NG-2, NG-10 part held |
| TC-04-J5 | A click outside "Invite another person" keeps what was typed | usability | UI | household-detail.spec.js::TC-04-J5 | Deferred: Step 2 (email provider) · NG-15 part held |
| TC-04-J6 | "Invite another person" offers only "Co-owner" and "Family", with neither picked | usability | Unit | shared/domain/relations.test.js::TC-04-J6 | Planned |
| TC-04-J7 | A person linked to another lot sees the already-linked message | negative | API | invites-redeem.spec.js::TC-04-J7 | Planned |
| TC-04-J8 | That refusal leaves the code unused and Juan's single membership unchanged | data integrity | API | invites-redeem.spec.js::TC-04-J8 | Planned |
| TC-04-J9 | The already-linked refusal holds when redeemInvite is called directly | security | API | invites-redeem.spec.js::TC-04-J9 | Planned |
| TC-04-J10 | A treasurer who is also a homeowner can't redeem a code for a second lot | security | API | invites-redeem.spec.js::TC-04-J10 | Planned |
| TC-04-J11 | A staff member with no household can link to their own lot and gets the view switch | integration | API | invites-redeem.spec.js::TC-04-J11 | Planned |
| TC-04-J12 | A member entering another unused code for her own household lands on her dashboard with a notice | negative | API | invites-redeem.spec.js::TC-04-J12 | Planned |
| TC-04-J13 | A code for a household deactivated after printing shows "no longer valid" | negative | API | invites-redeem.spec.js::TC-04-J13 | Planned |
| TC-04-J14 | Deactivating a household with no one linked cancels its unused invitations with reason "deactivated" | integration | API | invites-integrity.spec.js::TC-04-J14 | Planned · *provisional* |
| TC-04-J15 | A confirm screen open when the household is deactivated refuses the link | stale reference | API | invites-redeem.spec.js::TC-04-J15 | Planned |
| TC-04-J16 | Reactivating a household doesn't revive its old code, and it shows "Not invited" | negative | API | invites-redeem.spec.js::TC-04-J16 | Planned |
| TC-04-J17 | A deactivated household can't be invited, resent or printed | negative | API | invites-create.spec.js::TC-04-J17 | Planned |
| TC-04-J18 | Inviting beyond the people-per-household limit | boundary | API | invites-integrity.spec.js::TC-04-J18 | Blocked on the board (people-per-household limit) |
| TC-04-J19 | Deactivating a household with one person linked is refused with the copy of record *(v1.1)* | negative | UI | household-detail.spec.js::TC-04-J19 | Planned · NG-1 part held |
| TC-04-J20 | With two people linked, the refusal says "2 people" *(v1.1)* | boundary | Unit | web/src/features/invites/invite-messages.test.js::TC-04-J20 | Planned · NG-1 part held |
| TC-04-J21 | A refused deactivation changes nothing *(v1.1)* | data integrity | API | households-deactivate.spec.js::TC-04-J21 | Planned |
| TC-04-J22 | Once the last person is removed, "Deactivate" works *(v1.1)* | happy | API | households-deactivate.spec.js::TC-04-J22 | Planned |
| TC-04-J23 | A deactivation confirmed after someone linked is refused by the server *(v1.1)* | stale reference | API | households-deactivate.spec.js::TC-04-J23 | Planned |
| TC-04-J24 | A redeem and a deactivation at the same moment end in one consistent state *(v1.1)* | concurrency | API | households-deactivate.spec.js::TC-04-J24 | Planned |
| TC-04-J25 | A person linked to an inactive household from older data can be removed from the Inactive list *(v1.1)* | back-compat | API | households-deactivate.spec.js::TC-04-J25 | Planned |
| TC-04-J26 | "Invite another person" by slip prints a one-slip PDF for the household *(v1.1)* | happy | UI | household-detail.spec.js::TC-04-J26 | Planned |
| TC-04-J27 | The second person's slip shows on the Invitations list as "Printed slip · Co-owner" *(v1.1)* | integration | UI | household-detail.spec.js::TC-04-J27 | Planned |
| TC-04-J28 | Printing a second person's slip leaves the first person's access and the owner invitation unchanged *(v1.1)* | integration | API | invites-create.spec.js::TC-04-J28 | Planned |
| TC-04-J29 | "Send invitation" or "Print slip" without a relation shows "Choose how this person is related to the household" *(v1.1)* | negative | Unit | web/src/features/invites/staff-forms.test.js::TC-04-J29 | Planned (Step 2 half deferred) |
| TC-04-J30 | In step 1, "Invite another person" has no email field and no "Send invitation" *(v1.1)* | usability | UI | household-detail.spec.js::TC-04-J30 | Planned |
| TC-04-J31 | The print confirm for a second person says only that person's earlier invitation stops working *(v1.1)* | usability | UI | household-detail.spec.js::TC-04-J31 | Planned |
| TC-04-J32 | Two uses of "Invite another person" for the same person leave two working codes *(v1.1)* | negative | API | invites-create.spec.js::TC-04-J32 | Deferred: Step 2 (email provider) · NG-10 part held |
| TC-04-K1 | "Remove" asks the confirm of record | happy | UI | household-detail.spec.js::TC-04-K1 | Planned · NG-2 part held |
| TC-04-K2 | After removal, the removed person's next household read is refused | security | API | members-remove.spec.js::TC-04-K2 | Planned |
| TC-04-K3 | The removed person lands on "Enter your invite code" on her next load | navigation | UI | join-access.spec.js::TC-04-K3 | Planned |
| TC-04-K4 | Removal makes every unused invitation for the lot "no longer valid" | negative | API | members-remove.spec.js::TC-04-K4 | Planned |
| TC-04-K5 | The lot's bills, payments and totals stay with the lot | data integrity | API | members-remove.spec.js::TC-04-K5 | Planned |
| TC-04-K6 | The activity log records who removed her and when | integration | API | invites-audit-logs.spec.js::TC-04-K6 | Planned |
| TC-04-K7 | Removing people counts down, and after the last one the household shows "Not invited" | integration | API | members-remove.spec.js::TC-04-K7 | Planned |
| TC-04-K8 | Removing someone already removed says so and changes nothing | concurrency | API | members-remove.spec.js::TC-04-K8 | Planned · NG-2 part held |
| TC-04-K9 | "Remove" is disabled while in flight | concurrency | Unit | web/src/features/invites/staff-actions.test.js::TC-04-K9 | Planned |
| TC-04-K10 | Cancelling the remove confirm keeps the person linked | navigation | UI | household-detail.spec.js::TC-04-K10 | Planned |
| TC-04-K11 | A removed person re-entering her own used code is told her access was removed | security | API | members-remove.spec.js::TC-04-K11 | Planned |
| TC-04-K12 | The new owner can be invited and linked after the old owner is removed | happy | API | members-remove.spec.js::TC-04-K12 | Planned |
| TC-04-K13 | The new owner cannot see the previous owner's contact details | security | API | members-remove.spec.js::TC-04-K13 | Planned |
| TC-04-K14 | After a change of owner, the new owner's confirm screen shows her name and never the seller's | security | API | invites-redeem.spec.js::TC-04-K14 | Planned |
| TC-04-K15 | "Remove" on one person leaves the others linked | integration | API | members-remove.spec.js::TC-04-K15 | Planned |
| TC-04-K16 | Editing the owner name alone doesn't unlink anyone | regression | API | members-remove.spec.js::TC-04-K16 | Planned |
| TC-04-K17 | Treasurer can remove a person | security | API | members-remove.spec.js::TC-04-K17 | Planned |
| TC-04-K18 | A removed person's open screen changes to "Enter your invite code" within a minute *(v1.1)* | navigation | UI | join-access.spec.js::TC-04-K18 | Planned |
| TC-04-K19 | The open screen treats a refused read of the membership as a removal *(v1.1)* | integration | Unit | web/src/app/membership-listener.test.js::TC-04-K19 | Planned · *provisional* |
| TC-04-K20 | With no one linked, "People with portal access" says what to do next *(v1.1)* | usability | UI | household-detail.spec.js::TC-04-K20 | Planned · NG-12 part held |
| TC-04-K21 | Removed people are not listed on the household detail *(v1.1)* | security | UI | household-detail.spec.js::TC-04-K21 | Planned |
| TC-04-K22 | "People with portal access" shows each person's own account name and email *(v1.1)* | security | UI | household-detail.spec.js::TC-04-K22 | Planned · NG-2 part held |
| TC-04-K23 | The membership keeps the name and email the account had at link time *(v1.1)* | data integrity | API | invites-integrity.spec.js::TC-04-K23 | Planned · NG-2 part held · *provisional* |
| TC-04-K24 | The Invitations list shows current and used invitations, not replaced or withdrawn ones *(v1.1)* | usability | UI | household-detail.spec.js::TC-04-K24 | Planned (Step 2 half deferred) |
| TC-04-L1 | [Option 1] The new owner sees no receipts or bills dated before they linked | security | API | privacy-after-sale.spec.js::TC-04-L1 | Blocked on decision 5 and the payments REQ |
| TC-04-L2 | [Option 1] A record on the link date itself | boundary | API | privacy-after-sale.spec.js::TC-04-L2 | Blocked on decision 5 |
| TC-04-L3 | [Option 2] The new owner can't open the previous owner's payment screenshots | security | API | privacy-after-sale.spec.js::TC-04-L3 | Blocked on decision 5 and the payments REQ |
| TC-04-L4 | [Option 2] What the new owner sees of earlier receipts | security | UI | privacy-after-sale.spec.js::TC-04-L4 | Blocked on decision 5 |
| TC-04-L5 | [Either] The removed owner can't open any of the lot's records, including her own uploads | security | API | privacy-after-sale.spec.js::TC-04-L5 | Blocked on the payments REQ |
| TC-04-L6 | [Either] Staff still see the lot's full history after a sale | integration | API | privacy-after-sale.spec.js::TC-04-L6 | Blocked on decision 5 |
| TC-04-M1 | Treasurer can invite, resend and print | security | API | rules-invites.spec.js::TC-04-M1 | Planned (Step 2 half deferred) |
| TC-04-M2 | createInvites is refused for board, guard, homeowner, no-role and signed-out callers | security | API | rules-invites.spec.js::TC-04-M2 | Planned |
| TC-04-M3 | removeMember is refused for the same callers | security | API | rules-invites.spec.js::TC-04-M3 | Planned |
| TC-04-M4 | cancelInvite is refused for the same callers | security | API | rules-invites.spec.js::TC-04-M4 | Planned |
| TC-04-M5 | checkInvite and redeemInvite are refused when signed out | security | API | rules-invites.spec.js::TC-04-M5 | Planned |
| TC-04-M6 | A person can only redeem for themselves | security | API | rules-invites.spec.js::TC-04-M6 | Planned |
| TC-04-M7 | Non-staff cannot read invitations, even for their own household | security | API | rules-invites.spec.js::TC-04-M7 | Planned |
| TC-04-M8 | Staff can read a household's invitations by household | security | API | rules-invites.spec.js::TC-04-M8 | Planned |
| TC-04-M9 | No client can write an invitation, staff included | security | API | rules-invites.spec.js::TC-04-M9 | Planned |
| TC-04-M10 | No client can read or reset its wrong-code counter | security | API | rules-invites.spec.js::TC-04-M10 | Planned |
| TC-04-M11 | No client can read or write the mail queue, staff included | security | API | rules-invites.spec.js::TC-04-M11 | Planned |
| TC-04-M12 | No client can create a membership | security | API | rules-invites.spec.js::TC-04-M12 | Planned |
| TC-04-M13 | A member can't read another household's memberships | security | API | rules-invites.spec.js::TC-04-M13 | Planned |
| TC-04-M14 | A newly linked member reads only their own household | security | API | rules-invites.spec.js::TC-04-M14 | Planned |
| TC-04-M15 | Clients can't change link status or member count | security | API | rules-invites.spec.js::TC-04-M15 | Planned |
| TC-04-M16 | A guard sees no households, invitations or people | security | API | rules-invites.spec.js::TC-04-M16 | Planned |
| TC-04-M17 | A staff member whose role was just removed can't invite or remove | security | API | rules-invites.spec.js::TC-04-M17 | Planned |
| TC-04-M18 | The treasurer can withdraw, change the owner and change the expiry settings *(v1.1)* | security | API | rules-invites.spec.js::TC-04-M18 | Planned |
| TC-04-N1 | Two staff pressing Resend at once leave exactly one active code and one email | concurrency | API | invites-staff-race.spec.js::TC-04-N1 | Deferred: Step 2 (email provider) · NG-5 part held |
| TC-04-N2 | Two staff running "Invite selected" on the same households make one invitation each | concurrency | API | invites-staff-race.spec.js::TC-04-N2 | Deferred: Step 2 (email provider) |
| TC-04-N3 | Two staff printing the same household leave one working printed code, the second one | concurrency | API | invites-staff-race.spec.js::TC-04-N3 | Planned |
| TC-04-N4 | Redeem and Resend at the same moment end in one consistent state | concurrency | API | invites-staff-race.spec.js::TC-04-N4 | Deferred: Step 2 (email provider) |
| TC-04-N5 | Redeem and Remove in the same household at once keep the count right | concurrency | API | invites-staff-race.spec.js::TC-04-N5 | Planned |
| TC-04-N6 | A confirm screen open while staff resend refuses the old code | stale reference | API | invites-redeem.spec.js::TC-04-N6 | Deferred: Step 2 (email provider) |
| TC-04-N7 | An open household detail shows the link after a reload | integration | UI | invite-directory.spec.js::TC-04-N7 | Planned |
| TC-04-N8 | Resend from a stale screen on a household that just linked creates no active invitation | stale reference | API | invites-staff-race.spec.js::TC-04-N8 | Deferred: Step 2 (email provider) · NG-5 part held |
| TC-04-N9 | The second printer is told whose slips stopped working *(v1.1)* | usability | UI | household-detail.spec.js::TC-04-N9 | Planned |
| TC-04-N10 | No notice when the earlier print is more than an hour old *(v1.1)* | boundary | API | invites-create.spec.js::TC-04-N10 | Planned |
| TC-04-N11 | No notice when the same staff member prints twice *(v1.1)* | negative | API | invites-create.spec.js::TC-04-N11 | Planned |
| TC-04-N12 | "Invite" pressed twice quickly reads "Queuing…" and makes one invitation and one email *(v1.1)* | concurrency | Unit | web/src/features/invites/staff-actions.test.js::TC-04-N12 | Deferred: Step 2 (email provider) |
| TC-04-N13 | "Resend invitation" pressed twice quickly makes one new invitation and one email *(v1.1)* | concurrency | Unit | web/src/features/invites/staff-actions.test.js::TC-04-N13 | Deferred: Step 2 (email provider) |
| TC-04-N14 | "Send invitation" in "Invite another person" pressed twice makes one invitation and one email *(v1.1)* | concurrency | Unit | web/src/features/invites/staff-actions.test.js::TC-04-N14 | Deferred: Step 2 (email provider) |
| TC-04-N15 | A Resend from a screen that is out of date makes no second email *(v1.1)* | stale reference | API | invites-staff-race.spec.js::TC-04-N15 | Deferred: Step 2 (email provider) · NG-5 part held |
| TC-04-P1 | A signed-in account with no household lands on "Enter your invite code" | navigation | UI | join-code-entry.spec.js::TC-04-P1 | Planned |
| TC-04-P2 | The email link survives email-and-password sign-in without typing the code | navigation | UI | join-deep-link.spec.js::TC-04-P2 | Deferred: Step 2 (email provider) |
| TC-04-P3 | The email link survives creating a new account | navigation | UI | join-deep-link.spec.js::TC-04-P3 | Deferred: Step 2 (email provider) |
| TC-04-P4 | The email link survives "Continue with Google" | navigation | UI | join-deep-link.spec.js::TC-04-P4 | Deferred: Step 2 (email provider) |
| TC-04-P5 | Refreshing the sign-in page mid-flow keeps the code | navigation | UI | join-deep-link.spec.js::TC-04-P5 | Deferred: Step 2 (email provider) |
| TC-04-P6 | Refreshing the confirm screen keeps the lot and the link still works | navigation | UI | join-deep-link.spec.js::TC-04-P6 | Planned (Step 2 half deferred) |
| TC-04-P7 | After linking, the code is cleared from session storage and the address bar | security | UI | join-deep-link.spec.js::TC-04-P7 | Planned (Step 2 half deferred) |
| TC-04-P8 | After "No, this isn't my lot", the code is cleared and a reload doesn't bring back the confirm | security | UI | join-deep-link.spec.js::TC-04-P8 | Planned (Step 2 half deferred) |
| TC-04-P9 | Signing out with a pending code leaves no code on the device | security | UI | join-deep-link.spec.js::TC-04-P9 | Deferred: Step 2 (email provider) |
| TC-04-P10 | Back after linking doesn't create a second link | navigation | UI | join-deep-link.spec.js::TC-04-P10 | Planned |
| TC-04-P11 | A homeowner can't open the Homeowners directory or a household detail by URL | navigation | UI | join-access.spec.js::TC-04-P11 | Planned |
| TC-04-P12 | A no-household account opening a household URL sees no data | navigation | UI | join-access.spec.js::TC-04-P12 | Planned |
| TC-04-P13 | Staff move from the directory to household detail and back with the Homeowners menu highlighted | navigation | UI | invite-directory.spec.js::TC-04-P13 | Planned |
| TC-04-P14 | After Remove, staff stay on the household detail with the list updated | navigation | UI | household-detail.spec.js::TC-04-P14 | Planned |
| TC-04-P15 | An important announcement doesn't block the join flow | navigation | UI | join-deep-link.spec.js::TC-04-P15 | Planned |
| TC-04-P16 | `/join` with no code opens empty code entry | navigation | UI | join-deep-link.spec.js::TC-04-P16 | Deferred: Step 2 (email provider) |
| TC-04-P17 | The lot name opens the household detail on every row, and no row has "Manage" *(v1.1)* | navigation | UI | invite-directory.spec.js::TC-04-P17 | Planned |
| TC-04-Q1 | The code field has a visible label and the hint is tied to it | usability | UI | join-code-entry.spec.js::TC-04-Q1 | Planned |
| TC-04-Q2 | The code field uses the large monospaced code style | usability | UI | join-code-entry.spec.js::TC-04-Q2 | Planned |
| TC-04-Q3 | A code can be pasted into the field | usability | UI | join-code-entry.spec.js::TC-04-Q3 | Planned |
| TC-04-Q4 | Errors are announced and tied to the field, with focus kept there | usability | UI | join-code-entry.spec.js::TC-04-Q4 | Planned |
| TC-04-Q5 | While a code is being checked the button reads "Checking…" and is disabled | usability | UI | join-code-entry.spec.js::TC-04-Q5 | Planned |
| TC-04-Q6 | The join screens are single cards at 375 px with the phone layout | usability | UI *(mobile)* | join-phone.spec.js::TC-04-Q6 | Planned |
| TC-04-Q7 | Tap targets on the join screens and the email button are large enough | usability | UI *(mobile)* | join-phone.spec.js::TC-04-Q7 | Planned (Step 2 half deferred) |
| TC-04-Q8 | The on-screen keyboard doesn't hide the focused field or the error | usability | Manual | Manual: real phone keyboard::TC-04-Q8 | Planned |
| TC-04-Q9 | Link-status pills carry text and enough contrast | usability | UI | invite-directory.spec.js::TC-04-Q9 | Planned |
| TC-04-Q10 | The Remove dialog traps focus, Escape cancels, and focus returns | usability | UI | household-detail.spec.js::TC-04-Q10 | Planned |
| TC-04-Q11 | "Queuing…" and the bulk result are announced | usability | UI | bulk-invite.spec.js::TC-04-Q11 | Deferred: Step 2 (email provider) |
| TC-04-Q12 | The whole join flow works with a keyboard only | usability | UI | join-code-entry.spec.js::TC-04-Q12 | Planned |
| TC-04-Q13 | Phone directory cards show the pill and the invite action | usability | UI *(mobile)* | join-phone.spec.js::TC-04-Q13 | Planned |
| TC-04-Q14 | Format and connection messages show under the code field and are announced *(v1.1)* | usability | UI | join-code-entry.spec.js::TC-04-Q14 | Planned |
| TC-04-Q15 | Focus moves into each new staff dialog and back to the button that opened it *(v1.1)* | usability | UI | household-detail.spec.js::TC-04-Q15 | Planned |
| TC-04-Q16 | The staff forms are single-column cards that fit 375 px *(v1.1)* | usability | UI *(mobile)* | join-phone.spec.js::TC-04-Q16 | Planned |
| TC-04-R1 | Every join error matches the copy of record exactly | usability | Unit | web/src/features/invites/invite-messages.test.js::TC-04-R1 | Planned |
| TC-04-R2 | Directory and detail buttons use only the labels of record | usability | UI | invite-directory.spec.js::TC-04-R2 | Planned |
| TC-04-R3 | The same pill words, with the year, appear on the table, phone cards, filter chips and household detail | usability | UI | invite-directory.spec.js::TC-04-R3 | Planned |
| TC-04-R4 | "Linked · 1 person" and "Linked · 2 people" use the right number word | boundary | Unit | shared/domain/linkStatus.test.js::TC-04-R4 | Planned |
| TC-04-R5 | Code entry, confirm and wrong-lot texts match the copy of record | usability | UI | join-code-entry.spec.js::TC-04-R5 | Planned |
| TC-04-R6 | The HOA name follows the brand in email, slip and screens | usability | UI | invite-directory.spec.js::TC-04-R6 | Planned (Step 2 half deferred) |
| TC-04-R7 | The r5 and r6 homeowner messages match the copy of record *(v1.1)* | usability | Unit | web/src/features/invites/invite-messages.test.js::TC-04-R7 | Planned |
| TC-04-S1 | A household created before invitations existed shows "Not invited" | back-compat | UI | invite-directory.spec.js::TC-04-S1 | Planned |
| TC-04-S2 | Inviting a legacy household works and fills in its link fields | back-compat | API | invites-redeem.spec.js::TC-04-S2 | Planned |
| TC-04-S3 | A freshly imported household shows "Not invited" and can be invited | integration | API | invites-redeem.spec.js::TC-04-S3 | Planned |
| TC-04-S4 | Member count always equals the number of memberships | data integrity | API | invites-integrity.spec.js::TC-04-S4 | Planned |
| TC-04-S5 | Link status always follows the r5 status order | data integrity | API | invites-integrity.spec.js::TC-04-S5 | Planned |
| TC-04-S6 | There is never more than one active invitation per slot | data integrity | API | invites-integrity.spec.js::TC-04-S6 | Planned · *provisional* |
| TC-04-S7 | Every used invitation has exactly one matching membership, and every membership one invitation | data integrity | API | invites-integrity.spec.js::TC-04-S7 | Planned |
| TC-04-S8 | Every lifecycle action writes exactly one audit entry of the right kind | data integrity | API | invites-audit-logs.spec.js::TC-04-S8 | Planned |
| TC-04-S9 | Zero members and "never linked" both read "Not invited", never "Linked · 0 people" | boundary | Unit | shared/domain/linkStatus.test.js::TC-04-S9 | Planned |
| TC-04-S10 | Directory header counts are five groups of active households that add up | data integrity | UI | invite-directory-counts.exclusive.spec.js::TC-04-S10 | Planned |
| TC-04-S11 | Link status and the latest expiry equal a fresh recount after every writer *(v1.1)* | data integrity | API | invites-integrity.spec.js::TC-04-S11 | Planned (Step 2 half deferred) · *provisional* |
| TC-04-S12 | Withdrawal, change of owner and an expiry change each write exactly one audit entry *(v1.1)* | data integrity | API | invites-integrity.spec.js::TC-04-S12 | Planned · NG-11 part held |
| TC-04-S13 | `usedBy` is never cleared, after a removal or a change of owner *(v1.1)* | data integrity | API | invites-integrity.spec.js::TC-04-S13 | Planned |
| TC-04-T1 | "Withdraw invitation" asks the confirm of record *(v1.1)* | happy | UI | household-detail.spec.js::TC-04-T1 | Planned |
| TC-04-T2 | Confirming shows "Invitation withdrawn." and the line leaves the list *(v1.1)* | happy | UI | household-detail.spec.js::TC-04-T2 | Planned |
| TC-04-T3 | After a withdrawal the household's status is worked out again *(v1.1)* | integration | API | invites-cancel.spec.js::TC-04-T3 | Planned |
| TC-04-T4 | A withdrawal is recorded with who did it and when *(v1.1)* | integration | API | invites-cancel.spec.js::TC-04-T4 | Planned · NG-11 part held |
| TC-04-T5 | "Keep invitation", a backdrop click or Escape leaves the code working *(v1.1)* | navigation | UI | household-detail.spec.js::TC-04-T5 | Planned |
| TC-04-T6 | "Withdraw" pressed twice quickly reads "Withdrawing…" and withdraws once *(v1.1)* | concurrency | Unit | web/src/features/invites/staff-actions.test.js::TC-04-T6 | Planned |
| TC-04-T7 | A used invitation's line reads "Used {date}" and has no "Withdraw invitation" *(v1.1)* | usability | UI | household-detail.spec.js::TC-04-T7 | Planned |
| TC-04-T8 | A withdrawal and a redeem at the same moment end in one consistent state *(v1.1)* | concurrency | API | invites-cancel.spec.js::TC-04-T8 | Planned · NG-5 part held |
| TC-04-U1 | "Change of owner" opens the form of record, naming everyone who will lose access *(v1.1)* | happy | UI | change-owner-form.spec.js::TC-04-U1 | Planned · NG-2 part held |
| TC-04-U2 | "Change owner" removes everyone linked at once *(v1.1)* | security | API | change-owner.spec.js::TC-04-U2 | Planned · *provisional* |
| TC-04-U3 | "Change owner" stops every unused invitation, owner and person slots alike *(v1.1)* | negative | API | change-owner.spec.js::TC-04-U3 | Planned |
| TC-04-U4 | The owner on file and contact email become the new owner's, and a blank mobile stays blank *(v1.1)* | data integrity | API | change-owner.spec.js::TC-04-U4 | Planned |
| TC-04-U5 | The seller's name and contacts are kept nowhere in the portal *(v1.1)* | security | API | change-owner.spec.js::TC-04-U5 | Planned · *provisional* |
| TC-04-U6 | The directory search finds the lot by the new owner's name, not the seller's *(v1.1)* | integration | API | change-owner.spec.js::TC-04-U6 | Planned |
| TC-04-U7 | After a change of owner the household shows "Not invited" *(v1.1)* | integration | API | change-owner.spec.js::TC-04-U7 | Planned |
| TC-04-U8 | The done message names the new owner and says to invite her *(v1.1)* | usability | Unit | web/src/features/invites/invite-messages.test.js::TC-04-U8 | Planned |
| TC-04-U9 | A change of owner is recorded with ids only *(v1.1)* | security | API | change-owner.spec.js::TC-04-U9 | Planned · NG-11 part held |
| TC-04-U10 | "Change owner" pressed twice quickly reads "Saving…" and changes once *(v1.1)* | concurrency | Unit | web/src/features/invites/staff-actions.test.js::TC-04-U10 | Planned |
| TC-04-U11 | An empty name shows "Enter the new owner's name" and keeps what was typed *(v1.1)* | negative | Unit | web/src/features/invites/staff-forms.test.js::TC-04-U11 | Planned |
| TC-04-U12 | A wrong-format email or mobile gets the household form's messages *(v1.1)* | negative | Unit | web/src/features/invites/staff-forms.test.js::TC-04-U12 | Planned |
| TC-04-U13 | The new owner's name accepts REQ-003's maximum and refuses one more *(v1.1)* | boundary | Unit | web/src/features/invites/staff-forms.test.js::TC-04-U13 | Planned |
| TC-04-U14 | A click outside the form doesn't close it *(v1.1)* | usability | UI | change-owner-form.spec.js::TC-04-U14 | Planned · NG-15 part held |
| TC-04-U15 | "Cancel" closes the form and changes nothing *(v1.1)* | navigation | UI | change-owner-form.spec.js::TC-04-U15 | Planned |
| TC-04-U16 | Someone linking while the form is open stops the change, and the form lists them *(v1.1)* | stale reference | UI | change-owner-form.spec.js::TC-04-U16 | Planned |
| TC-04-U17 | Someone being removed while the form is open also stops the change *(v1.1)* | stale reference | API | change-owner.spec.js::TC-04-U17 | Planned |
| TC-04-U18 | The seller re-entering her old code is told her access was removed *(v1.1)* | security | API | change-owner.spec.js::TC-04-U18 | Planned |
| TC-04-U19 | The seller's open screen changes to "Enter your invite code" within a minute *(v1.1)* | navigation | UI | join-access.spec.js::TC-04-U19 | Planned |
| TC-04-U20 | Change of owner is refused for board, guard, homeowner, no-role and signed-out callers *(v1.1)* | security | API | rules-invites.spec.js::TC-04-U20 | Planned · *provisional* |
| TC-04-U21 | The lot's bills and payments stay with the lot after a change of owner *(v1.1)* | data integrity | API | change-owner.spec.js::TC-04-U21 | Planned |
| TC-04-U22 | After saving, the admin stays on the household detail with the new state shown *(v1.1)* | navigation | UI | change-owner-form.spec.js::TC-04-U22 | Planned |
| TC-04-U23 | Change of owner on a lot where no one is linked *(v1.1)* | boundary | API | change-owner.spec.js::TC-04-U23 | Planned · NG-8 part held |
| TC-04-U24 | With only a name given, both the contact email and mobile end up blank *(v1.1)* | boundary | API | change-owner.spec.js::TC-04-U24 | Planned |
| TC-04-V1 | Admin office staff change the emailed expiry and see it saved *(v1.1)* | happy | UI | invite-settings-card.spec.js::TC-04-V1 | Planned |
| TC-04-V2 | The card says changes apply only to new invitations *(v1.1)* | usability | UI | invite-settings-card.spec.js::TC-04-V2 | Planned |
| TC-04-V3 | 0 days is refused *(v1.1)* | boundary | UI | invite-settings-card.spec.js::TC-04-V3 | Planned |
| TC-04-V4 | 1 day is accepted, and a slip printed Nov 28 then expires at the end of Nov 29 *(v1.1)* | boundary | API | invite-settings.spec.js::TC-04-V4 | Planned |
| TC-04-V5 | 90 days is accepted *(v1.1)* | boundary | Unit | shared/domain/inviteExpiry.test.js::TC-04-V5 | Planned |
| TC-04-V6 | 91 days is refused *(v1.1)* | boundary | Unit | shared/domain/inviteExpiry.test.js::TC-04-V6 | Planned |
| TC-04-V7 | A negative, a fraction or an empty field is refused *(v1.1)* | negative | Unit | shared/domain/inviteExpiry.test.js::TC-04-V7 | Planned |
| TC-04-V8 | The server refuses an out-of-range value sent directly *(v1.1)* | security | API | rules-invites.spec.js::TC-04-V8 | Planned · *provisional* |
| TC-04-V9 | Board, guard and homeowner don't see the Invitations settings *(v1.1)* | security | UI | invite-settings-card.spec.js::TC-04-V9 | Planned |
| TC-04-V10 | A direct write of the expiry settings from board, guard or homeowner is refused *(v1.1)* | security | API | rules-invites.spec.js::TC-04-V10 | Planned |
| TC-04-V11 | Each change is recorded with who, the old and new values, and when *(v1.1)* | integration | API | invite-settings.spec.js::TC-04-V11 | Planned · NG-11 part held |
| TC-04-V12 | Changing one field leaves the other as it was *(v1.1)* | data integrity | API | invite-settings.spec.js::TC-04-V12 | Planned |
| TC-04-V13 | "Save" pressed twice quickly saves once *(v1.1)* | concurrency | Unit | web/src/features/invites/staff-actions.test.js::TC-04-V13 | Planned |
| TC-04-V14 | Settings → Invitations is reached from the Settings menu for admin and treasurer *(v1.1)* | navigation | UI | invite-settings-card.spec.js::TC-04-V14 | Planned |
| TC-04-W1 | A linked household with a failed email to another person shows "Linked · 1 person" *(v1.1)* | integration | Unit | shared/domain/linkStatus.test.js::TC-04-W1 | Deferred: Step 2 (email provider) |
| TC-04-W2 | Two people linked with an unused co-owner invitation shows "Linked · 2 people" *(v1.1)* | integration | Unit | shared/domain/linkStatus.test.js::TC-04-W2 | Planned |
| TC-04-W3 | No one linked, an unused owner invitation and a co-owner's failed email shows "Email failed" *(v1.1)* | integration | Unit | shared/domain/linkStatus.test.js::TC-04-W3 | Deferred: Step 2 (email provider) |
| TC-04-W4 | No one linked, an unused owner invitation and an expired co-owner invitation shows "Invited" *(v1.1)* | integration | Unit | shared/domain/linkStatus.test.js::TC-04-W4 | Planned |
| TC-04-W5 | Only expired invitations shows "Invite expired" *(v1.1)* | integration | Unit | shared/domain/linkStatus.test.js::TC-04-W5 | Planned |
| TC-04-W6 | With several unused invitations, the pill shows the latest expiry *(v1.1)* | boundary | Unit | shared/domain/linkStatus.test.js::TC-04-W6 | Planned (Step 2 half deferred) · *provisional* |
| TC-04-W7 | Inactive households are counted only in the "Inactive" chip *(v1.1)* | data integrity | UI | invite-directory-counts.exclusive.spec.js::TC-04-W7 | Planned |
| TC-04-W8 | An invitation passing its expiry moves its household to the "Invite expired" count with nothing written *(v1.1)* | integration | UI | invite-directory-counts.exclusive.spec.js::TC-04-W8 | Planned |
| TC-04-W9 | A co-owner's failed email on a linked household leaves the stored status "linked" *(v1.1)* | data integrity | API | mail-queue.spec.js::TC-04-W9 | Deferred: Step 2 (email provider) |
| TC-04-Y1 | Pressing "Yes, link my account" with no person record shows "We couldn't save your details…" *(v1.1)* | negative | UI | join-code-entry.spec.js::TC-04-Y1 | Planned |
| TC-04-Y2 | That refusal writes nothing: no membership, no `memberOf`, no status change *(v1.1)* | data integrity | API | invites-redeem.spec.js::TC-04-Y2 | Planned · *provisional* |
| TC-04-Y3 | After that refusal the code is not used up *(v1.1)* | data integrity | API | invites-redeem.spec.js::TC-04-Y3 | Planned |
| TC-04-Y4 | That refusal doesn't change the wrong-code count *(v1.1)* | negative | API | invites-redeem.spec.js::TC-04-Y4 | Planned |
| TC-04-Y5 | Once the person record exists, pressing Yes again links her *(v1.1)* | happy | API | invites-redeem.spec.js::TC-04-Y5 | Planned |
| TC-04-Y6 | Checking a code works without a person record *(v1.1)* | integration | API | invites-redeem.spec.js::TC-04-Y6 | Planned |
| TC-04-Y7 | An account with no person record can't use the linking call to test codes past the limit *(v1.1)* | security | API | invites-redeem.spec.js::TC-04-Y7 | Planned · NG-3 part held |
| TC-04-Y8 | "Continue" answered at 14 seconds shows the confirm screen *(v1.1)* | boundary | Unit | web/src/features/invites/join-controller.test.js::TC-04-Y8 | Planned |
| TC-04-Y9 | "Continue" with no answer gives up by 15 seconds *(v1.1)* | boundary | Unit | web/src/features/invites/join-controller.test.js::TC-04-Y9 | Planned · *provisional* |
| TC-04-Y10 | An answer that arrives at 16 seconds, after the page gave up, doesn't change the screen by itself *(v1.1)* | boundary | Unit | web/src/features/invites/join-controller.test.js::TC-04-Y10 | Planned · NG-4 part held |
| TC-04-Y11 | After a "Continue" timeout the code is untouched and pressing again checks it afresh *(v1.1)* | integration | Unit | web/src/features/invites/join-controller.test.js::TC-04-Y11 | Planned · NG-4 part held |
| TC-04-Y12 | "Yes, link my account" answered at 14 seconds lands on the dashboard *(v1.1)* | boundary | Unit | web/src/features/invites/join-controller.test.js::TC-04-Y12 | Planned |
| TC-04-Y13 | "Yes, link my account" with no answer gives up by 15 seconds *(v1.1)* | boundary | Unit | web/src/features/invites/join-controller.test.js::TC-04-Y13 | Planned · *provisional* |
| TC-04-Y14 | When the stalled link never reached the server, the code is still unused *(v1.1)* | data integrity | UI | join-timeouts.spec.js::TC-04-Y14 | Planned |
| TC-04-Y15 | When the link went through after the page gave up, pressing Yes again lands on the dashboard once *(v1.1)* | concurrency | API | invites-redeem.spec.js::TC-04-Y15 | Planned · NG-4 part held |
| TC-04-Y16 | When the link went through after the page gave up, reopening the portal lands on the dashboard *(v1.1)* | navigation | UI | join-timeouts.spec.js::TC-04-Y16 | Planned · NG-4 part held |
| TC-04-Y17 | The in-flight words are "Checking…" on "Continue" and "Linking…" on "Yes, link my account" *(v1.1)* | usability | Unit | web/src/features/invites/join-controller.test.js::TC-04-Y17 | Planned |
| TC-04-Z1 | A redeem adds the household to `memberOf` in the same transaction as the membership *(v1.1)* | integration | API | member-of.spec.js::TC-04-Z1 | Planned · *provisional* |
| TC-04-Z2 | A refused redeem writes no `memberOf` *(v1.1)* | data integrity | API | member-of.spec.js::TC-04-Z2 | Planned · *provisional* |
| TC-04-Z3 | Removal takes the household out of `memberOf`, and deletes the document when empty *(v1.1)* | integration | API | member-of.spec.js::TC-04-Z3 | Planned · *provisional* |
| TC-04-Z4 | Change of owner removes the household from every removed person's `memberOf` *(v1.1)* | integration | API | change-owner.spec.js::TC-04-Z4 | Planned · *provisional* |
| TC-04-Z5 | A retried redeem doesn't list the household twice *(v1.1)* | concurrency | API | member-of.spec.js::TC-04-Z5 | Planned · *provisional* |
| TC-04-Z6 | `memberOf` always agrees with `members` *(v1.1)* | data integrity | API | invites-integrity.spec.js::TC-04-Z6 | Planned · *provisional* |
| TC-04-X1 | 20 minutes breaking the join flow on a phone | exploratory | Manual | Manual: exploratory charter::TC-04-X1 | Deferred: Step 2 (email provider) |
| TC-04-X2 | 20 minutes trying to link to a lot you don't own | exploratory | Manual | Manual: exploratory charter::TC-04-X2 | Planned |
| TC-04-X3 | 15 minutes looking for directory status drift | exploratory | Manual | Manual: exploratory charter::TC-04-X3 | Planned (Step 2 half deferred) |
| TC-04-X4 | 15 minutes reading and typing codes from a printed slip | exploratory | Manual | Manual: exploratory charter::TC-04-X4 | Planned |

## TC-03 Household directory (REQ-003): planned for the real app

Triaged by QE 2026-11-28 from [TC-03 v1 r3](TC-03-household-directory-v1.md) (owner-approved, on `main`), against REQ-003 r4 and SA-001 r3 (Final). Re-triaged **2026-12-07** for **v1.1** (aligned to REQ-003 r5 and r6, owner-approved "Approve all three"): 24 new rows (Unit 2, API 18 with 1 on staging, UI 3, 1 covered by TC-04-J22), H19 retired and its row removed, 5 changed rows kept their layer (H14 now scoped against TC-04-J21), and M17's guard pointer moved to TC-02-B52, with its admin-office half blocked on a REQ-003 / REQ-006 conflict. Like the TC-01, TC-02 and TC-04 rows, these target the **real app** (Firebase Auth, Firestore, Functions and Storage on the Emulator Suite), which doesn't exist yet. Nothing is automated. Each row is:

- **Planned**;
- **Planned (… part not asserted)**: the case cites an open BA gap (NG*n*) only under *Don't assert*, so it runs now without that part;
- **Deferred: Step 2**, waiting for REQ-004's email provider;
- **Blocked** on decision 2 (the lot key, waiting on the admin office) or NG8, with no layer guessed;
- or **Covered by** a TC-02 or TC-04 row that already proves the same thing. That row's test is reported for both ids, and no second test is written.

Reasons, the Unit list for Dev, the locator contract, the spec list, the automation order and the findings are in TC-03's **QE triage** section. Unit files are Dev's, under `shared/domain/` and `web/src/features/households/` (paths anticipated from SA-001 r3 §9). API specs live in `tests/specs/api/`, the staging spec in `tests/specs/staging/`, UI specs in `tests/specs/ui/`.

| Layer | Cases | Share of new automated | Blocked | Deferred: Step 2 |
|---|---|---|---|---|
| Unit | 105 | 31% | 0 | 0 |
| API | 145 (2 on staging) | 42% | 1 (M17) | 2 |
| UI | 92 (8 `mobile`, 3 `exclusive`) | 27% | 0 | 0 |
| Journey | 1 | <1% | 0 | 0 |
| Manual | 5 | — | 0 | 0 |
| Blocked, no layer yet | 5 | — | 5 | 0 |
| Covered by another plan | 20 (2 Unit, 14 API, 4 UI) | — | — | — |
| **Total** | **373** | | **6** | **2** |

22 Planned rows run with an open part not asserted; 5 UI rows fail until DEF-001 is fixed.

**Gaps:** none. Every case has a layer, a named test or manual run, a cross-reference, or a stated block.

**Overlaps:** none by layer. 20 TC-03 cases are cross-references to TC-02 and TC-04 rows (listed in TC-03's QE triage), and 12 more are scoped to the part those rows don't cover (the scope is in the Scenario column). v1.1 adds H28 → TC-04-J22 and scopes H14 (J21), H27 (J23, J24), K49 (J19) and K50 (J20); H26 stays whole (J21 is one person through the button). TC-04's section wasn't edited; its owner can swap any of these, but must not add a second test. One possible overlap is left for TC-04's owner: TC-04-S3's "shows Not invited" half is also TC-03-A4 (TC-03 finding, "For QE TC-04").

**Effect on the rows above:** the mock-up's `SMK-admin-homeowners` (in `SMK-admin-* (11)`) retires with `aHo()` and is replaced by the smoke rows below. It's left as it is until then.

**Smoke additions** (new rows, not TC-03 cases). TC-04's `SMK-admin-homeowners-portal` shares the directory page load with `SMK-admin-directory`.

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| SMK-admin-directory | Real directory loads for admin office staff: heading with a count, Import households, Add household, search, chips | happy | UI | smoke.spec.js::SMK-admin-directory | Planned |
| SMK-treasurer-directory | The same directory loads for the treasurer | happy | UI | smoke.spec.js::SMK-treasurer-directory | Planned |
| SMK-admin-import-step1 | Import households step 1: Download template and the labelled file input (no preview: a preview writes a run) | happy | UI | smoke.spec.js::SMK-admin-import-step1 | Planned |
| SMK-admin-add-household | The Add household dialog opens and closes with Cancel | happy | UI | smoke.spec.js::SMK-admin-add-household | Planned |
| SMK-admin-household-dialog | A fixture household's dialog opens from its lot label button with Deactivate, Cancel and Save (never pressed) | happy | UI | smoke.spec.js::SMK-admin-household-dialog | Planned |
| SMK-admin-inactive-filter | The Inactive chip lists the inactive fixture; its dialog shows the Inactive pill and Reactivate | happy | UI | smoke.spec.js::SMK-admin-inactive-filter | Planned |

**Cases**

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-03-A1 | The preview of a clean 623-row file classifies every row as ready and none as rejected | happy path | API | api/households-import-preview.spec.js::TC-03-A1 | Planned |
| TC-03-A2 | The preview alone saves no household | data integrity | API | api/households-import-preview.spec.js::TC-03-A2 | Planned |
| TC-03-A3 | Committing the clean file stores exactly 623 households | happy path | API | api/households-import-commit.spec.js::TC-03-A3 | Planned |
| TC-03-A4 | Every imported household is stored with link status "Not invited" and no members | happy path | API | api/households-import-commit.spec.js::TC-03-A4 | Planned |
| TC-03-A5 | The preview rejects exactly rows 14, 31, 32 and 57, counting the header as row 1 | negative | Unit | shared/domain/householdPreview.test.js::TC-03-A5 | Planned |
| TC-03-A6 | The preview counts only the rows that will be added | negative | Unit | shared/domain/householdPreview.test.js::TC-03-A6 | Planned |
| TC-03-A7 | Neither copy of an in-file duplicate lot is stored | data integrity | API | api/households-import-commit.spec.js::TC-03-A7 | Planned |
| TC-03-A8 | After a partial import the run record holds 619 imported and the 4 rejected rows | happy path | API | api/households-import-commit.spec.js::TC-03-A8 | Planned |
| TC-03-A9 | The preview classifies a lot already in the directory as skipped, counted as already, not as won't be imported | negative | API | api/households-import-preview.spec.js::TC-03-A9 | Planned |
| TC-03-A10 | The import leaves exactly one Blk 4 Lot 12 | data integrity | API | api/households-import-commit.spec.js::TC-03-A10 | Planned |
| TC-03-A11 | The existing household's name and contacts are unchanged by the import | data integrity | API | api/households-import-commit.spec.js::TC-03-A11 | Planned |
| TC-03-A12 | The template file's header is the six columns in order | happy path | Unit | shared/domain/householdCsv.test.js::TC-03-A12 | Planned |
| TC-03-A13 | A treasurer's import preview and commit calls are allowed | security / role | API | api/households-callables-roles.spec.js::TC-03-A13 | Planned |
| TC-03-A14 | A treasurer's commit stores the file's households | data integrity | API | api/households-import-commit.spec.js::TC-03-A14 | Planned |
| TC-03-A15 | Ready, won't be imported and already in the directory add up to the file's data rows | data integrity | Unit | shared/domain/householdPreview.test.js::TC-03-A15 | Planned |
| TC-03-A16 | Every household the import creates gets an empty billed-through marker *(v1.1)* | data integrity | API | api/households-import-commit.spec.js::TC-03-A16 | Planned |
| TC-03-A17 | Every household the import creates gets an "active since" time *(v1.1)* | data integrity | API | api/households-import-commit.spec.js::TC-03-A17 | Planned |
| TC-03-B1 | A 0-byte file is refused with a file message before any preview | negative | Unit | shared/domain/householdCsv.test.js::TC-03-B1 | Planned |
| TC-03-B2 | A header-only file is refused with a file message, not previewed with zero rows | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B2 | Planned |
| TC-03-B3 | A file with one valid row stores one household | boundary | API | api/households-import-commit.spec.js::TC-03-B3 | Planned |
| TC-03-B4 | A file where every row has a problem is previewed with zero ready rows | boundary | Unit | shared/domain/householdPreview.test.js::TC-03-B4 | Planned |
| TC-03-B5 | A file that is not valid UTF-8 is refused at file level | negative | Unit | shared/domain/householdCsv.test.js::TC-03-B5 | Planned |
| TC-03-B6 | A UTF-8 file with a BOM is read correctly, first column included | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B6 | Planned |
| TC-03-B7 | A UTF-8 file without a BOM is read correctly | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B7 | Planned |
| TC-03-B8 | "ñ" in an owner name is stored unchanged | data integrity | Unit | shared/domain/householdCsv.test.js::TC-03-B8 | Planned |
| TC-03-B9 | CRLF, LF, CR-only and mixed line endings give the same rows and row numbers | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B9 | Planned |
| TC-03-B10 | A last row with no final newline is read; trailing blank lines are not rows | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B10 | Planned |
| TC-03-B11 | A quoted field containing a comma stays in one column | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B11 | Planned |
| TC-03-B12 | A file with no Lot column is refused at file level naming Lot | negative | Unit | shared/domain/householdCsv.test.js::TC-03-B12 | Planned |
| TC-03-B13 | An extra unknown column causes no row to be rejected | negative | Unit | shared/domain/householdCsv.test.js::TC-03-B13 | Planned |
| TC-03-B14 | Reordered columns are matched by heading, never shifted | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B14 | Planned |
| TC-03-B15 | A semicolon-separated file is refused as the wrong separator | negative | Unit | shared/domain/householdCsv.test.js::TC-03-B15 | Planned |
| TC-03-B16 | An .xlsx file is refused before any preview | negative | Unit | shared/domain/householdCsv.test.js::TC-03-B16 | Planned |
| TC-03-B17 | A file of exactly 2,000 data rows is previewed as normal | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B17 | Planned |
| TC-03-B18 | A file of 1,048,577 bytes is refused for size | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B18 | Planned (NG1 part not asserted) |
| TC-03-B19 | Each file message reads the copy of record | ui/ux | UI | ui/households-import.spec.js::TC-03-B19 | Planned |
| TC-03-B20 | The not-UTF-8 file message reads the copy of record | ui/ux | UI | ui/households-import.spec.js::TC-03-B20 | Planned |
| TC-03-B21 | With zero ready rows the Import button is replaced by a sentence saying why | ui/ux | UI | ui/households-import.spec.js::TC-03-B21 | Planned (NG11 part not asserted) |
| TC-03-B22 | An owner name with "ñ" is shown unchanged in the preview and directory | ui/ux | UI | ui/households-directory.spec.js::TC-03-B22 | Planned |
| TC-03-B23 | An extra column's values are stored in no record | data integrity | API | api/households-import-commit.spec.js::TC-03-B23 | Planned |
| TC-03-B24 | The page stays usable while an over-size file is refused | usability | UI | ui/households-import.spec.js::TC-03-B24 | Planned |
| TC-03-B25 | A file of 2,001 data rows is refused at file level | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B25 | Planned |
| TC-03-B26 | The server refuses a preview call carrying more than 2,000 rows | security / role | API | api/households-import-preview.spec.js::TC-03-B26 | Planned |
| TC-03-B27 | A file of 1,000,000 bytes is not refused for size | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B27 | Planned (NG1 part not asserted) |
| TC-03-B28 | A file over both the size and the row limit gets the size refusal | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B28 | Planned |
| TC-03-B29 | A quoted cell containing a line break stays one row | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B29 | Planned |
| TC-03-B30 | Blank rows anywhere in the file are neither listed nor counted | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B30 | Planned |
| TC-03-B31 | Row numbers count the header and blank rows, matching the spreadsheet | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B31 | Planned |
| TC-03-B32 | A header followed only by blank rows is refused like a header-only file | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B32 | Planned |
| TC-03-B33 | Several missing required columns are reported together, in template order | negative | Unit | shared/domain/householdCsv.test.js::TC-03-B33 | Planned |
| TC-03-B34 | A renamed required column counts as missing | negative | Unit | shared/domain/householdCsv.test.js::TC-03-B34 | Planned |
| TC-03-B35 | A missing optional column leaves that value blank for every row | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B35 | Planned |
| TC-03-B36 | Headings are matched trimmed and case-insensitive | boundary | Unit | shared/domain/householdCsv.test.js::TC-03-B36 | Planned |
| TC-03-B37 | A tab-separated file is refused as the wrong separator | negative | Unit | shared/domain/householdCsv.test.js::TC-03-B37 | Planned |
| TC-03-B38 | A heading that appears twice is refused at file level | negative | Unit | shared/domain/householdCsv.test.js::TC-03-B38 | Planned |
| TC-03-B39 | A file message is announced, shown as text with an icon, and leaves focus on the file input | usability | UI | ui/households-import.spec.js::TC-03-B39 | Planned |
| TC-03-B40 | A file-level refusal sends no rows to the server | data integrity | UI | ui/households-import.spec.js::TC-03-B40 | Planned |
| TC-03-C1 | A row with no block is rejected for a missing block | negative | Unit | shared/domain/householdFields.test.js::TC-03-C1 | Planned |
| TC-03-C2 | A row with no owner name is rejected for a missing owner name | negative | Unit | shared/domain/householdFields.test.js::TC-03-C2 | Planned |
| TC-03-C3 | An owner name of spaces only is treated as missing | negative | Unit | shared/domain/householdFields.test.js::TC-03-C3 | Planned |
| TC-03-C4 | An owner name of exactly 80 characters is accepted and stored in full | boundary | Unit | shared/domain/householdFields.test.js::TC-03-C4 | Planned |
| TC-03-C5 | An owner name of 81 characters is rejected as longer than 80 | boundary | Unit | shared/domain/householdFields.test.js::TC-03-C5 | Planned |
| TC-03-C6 | Each of the six accepted mobile shapes passes validation | boundary | Unit | shared/domain/householdFields.test.js::TC-03-C6 | Planned |
| TC-03-C7 | A mobile one digit short is rejected as invalid, quoting the value | boundary | Unit | shared/domain/householdFields.test.js::TC-03-C7 | Planned |
| TC-03-C8 | A mobile one digit long is rejected as invalid | boundary | Unit | shared/domain/householdFields.test.js::TC-03-C8 | Planned |
| TC-03-C9 | A mobile in scientific notation is rejected, not guessed | negative | Unit | shared/domain/householdFields.test.js::TC-03-C9 | Planned |
| TC-03-C10 | A 5,000-digit mobile is rejected promptly | negative | Unit | shared/domain/householdFields.test.js::TC-03-C10 | Planned |
| TC-03-C11 | Three malformed emails are each rejected as invalid, quoting the value | negative | Unit | shared/domain/householdFields.test.js::TC-03-C11 | Planned |
| TC-03-C12 | A row with no email and no mobile is stored with both contacts empty | boundary | API | api/households-import-commit.spec.js::TC-03-C12 | Planned |
| TC-03-C13 | Two households may share one contact email | boundary | API | api/households-import-commit.spec.js::TC-03-C13 | Planned |
| TC-03-C14 | Lot "12-A" is stored as a lot distinct from Lot 12 | boundary | Unit | shared/domain/lotKey.test.js::TC-03-C14 | Planned |
| TC-03-C15 | Block "04" and block "4" resolve to the same lot | data integrity | Unit | shared/domain/householdPreview.test.js::TC-03-C15 | Planned |
| TC-03-C16 | Lot values "012", " 12 " and "12-a" resolve to the existing lots | data integrity | Unit | shared/domain/householdPreview.test.js::TC-03-C16 | Planned |
| TC-03-C17 | Invalid block values are rejected with the block reason | negative | Unit | shared/domain/householdFields.test.js::TC-03-C17 | Planned |
| TC-03-C18 | Accepted phase forms are stored as "Phase N" | boundary | Unit | shared/domain/householdFields.test.js::TC-03-C18 | Planned |
| TC-03-C19 | Three copies of one lot in a file are all rejected as duplicates | boundary | Unit | shared/domain/householdPreview.test.js::TC-03-C19 | Planned |
| TC-03-C20 | Every row of a lot duplicated in the file and already in the directory is classified already | negative | Unit | shared/domain/householdPreview.test.js::TC-03-C20 | Planned |
| TC-03-C21 | A row with several problems lists all of them, in column order, joined by "; " | negative | Unit | shared/domain/householdPreview.test.js::TC-03-C21 | Planned |
| TC-03-C22 | Markup in an owner name is shown as text and never runs | security / role | UI | ui/households-directory.spec.js::TC-03-C22 | Planned |
| TC-03-C23 | An 80-character owner name is shown in full in the list and household dialog | ui/ux | UI | ui/households-directory.spec.js::TC-03-C23 | Planned |
| TC-03-C24 | Stored mobiles are shown in the "0900 000 0000" display format | ui/ux | Unit | shared/domain/householdFields.test.js::TC-03-C24 | Planned |
| TC-03-C25 | A household with no email shows no email in the list and an empty Email field | ui/ux | UI | ui/households-directory.spec.js::TC-03-C25 | Planned |
| TC-03-C26 | A suffixed lot's label reads "Blk 4 Lot 12-A" | ui/ux | Unit | shared/domain/lotKey.test.js::TC-03-C26 | Planned |
| TC-03-C27 | A household with no phase shows "Not set" in the household dialog | ui/ux | Blocked | — | Blocked on decision 2 (admin office) |
| TC-03-C28 | A blank phase is handled by decision 2's rule | boundary | Blocked | — | Blocked on decision 2 (admin office) |
| TC-03-C29 | The same Block and Lot in two different phases is handled by decision 2's rule | boundary | Blocked | — | Blocked on decision 2 (admin office) |
| TC-03-C30 | A leading apostrophe before an ordinary character is kept | boundary | Unit | shared/domain/householdFields.test.js::TC-03-C30 | Planned |
| TC-03-C31 | A value that starts with "=" after the apostrophe is removed is stored as plain text | security / role | Unit | shared/domain/householdFields.test.js::TC-03-C31 | Planned |
| TC-03-C32 | An 80-character name with spaces around it is accepted after trimming | boundary | Unit | shared/domain/householdFields.test.js::TC-03-C32 | Planned |
| TC-03-C33 | The in-file duplicate reason comes after the row's field problems | negative | Unit | shared/domain/householdPreview.test.js::TC-03-C33 | Planned |
| TC-03-C34 | An already-in-directory row with other problems shows only the already reason | negative | Unit | shared/domain/householdPreview.test.js::TC-03-C34 | Planned |
| TC-03-C35 | Block prefixes "Blk" and "Block" in any case resolve to the plain block number | data integrity | Unit | shared/domain/householdPreview.test.js::TC-03-C35 | Planned |
| TC-03-C36 | Lot forms "12A", "12 a" and "Lot 12-A" resolve to Lot 12-A | data integrity | Unit | shared/domain/householdPreview.test.js::TC-03-C36 | Planned |
| TC-03-C37 | Blocks 1 and 999 are accepted | boundary | Unit | shared/domain/householdFields.test.js::TC-03-C37 | Planned |
| TC-03-C38 | Invalid lot values are rejected with the lot reason | negative | Unit | shared/domain/householdFields.test.js::TC-03-C38 | Planned |
| TC-03-C39 | Lots 1, 9999 and a two-letter suffix are accepted and stored normalised | boundary | Unit | shared/domain/householdFields.test.js::TC-03-C39 | Planned |
| TC-03-C40 | A lot value over 10 characters is refused before matching | boundary | Unit | shared/domain/householdPreview.test.js::TC-03-C40 | Planned |
| TC-03-C41 | Block "04" with Lot "12a" is the existing Blk 4 Lot 12-A | data integrity | Unit | shared/domain/householdPreview.test.js::TC-03-C41 | Planned |
| TC-03-C42 | The stored label is built from the normalised values | data integrity | Unit | shared/domain/lotKey.test.js::TC-03-C42 | Planned |
| TC-03-C43 | Out-of-range phase values are rejected with the phase reason | negative | Unit | shared/domain/householdFields.test.js::TC-03-C43 | Planned |
| TC-03-C44 | Phase 1 and Phase 4 are accepted | boundary | Unit | shared/domain/householdFields.test.js::TC-03-C44 | Planned |
| TC-03-D1 | While committing, the page shows a progress count, then the finished banner *(the one import Journey: choose file, preview, Import, banner, listed)* | happy path | Journey | ui/households-import.journey.spec.js::TC-03-D1 | Planned |
| TC-03-D2 | Pressing Import twice quickly imports each row once | concurrency | Unit | web/src/features/households/import-controller.test.js::TC-03-D2 | Planned |
| TC-03-D3 | A second commit call for a running import is refused by the server | concurrency | API | api/households-race.spec.js::TC-03-D3 | Planned |
| TC-03-D4 | While importing, the button reads "Importing…" and is disabled | usability | UI | ui/households-import.spec.js::TC-03-D4 | Planned (NG12 part not asserted) |
| TC-03-D5 | Two admins importing the same file at once store 623 households | concurrency | API | api/households-race.spec.js::TC-03-D5 | Planned |
| TC-03-D6 | Two racing imports' "Imported" counts add up to exactly 623 | concurrency | API | api/households-race.spec.js::TC-03-D6 | Planned |
| TC-03-D7 | Re-uploading the file after an interrupted import previews only the unwritten rows as ready | data integrity | API | api/households-import-preview.spec.js::TC-03-D7 | Planned |
| TC-03-D8 | A lot added by the form between preview and commit is counted as already at commit | stale reference | API | api/households-import-commit.spec.js::TC-03-D8 | Planned |
| TC-03-D9 | Form save and import commit on the same new lot at once store one household | concurrency | API | api/households-race.spec.js::TC-03-D9 | Planned |
| TC-03-D10 | Committing another staff member's previewed run is refused | security / role | API | api/households-import-runs.spec.js::TC-03-D10 | Planned |
| TC-03-D11 | Committing an unknown import id is refused | negative | API | api/households-import-runs.spec.js::TC-03-D11 | Planned |
| TC-03-D12 | Committing a completed run again is refused | negative | API | api/households-import-runs.spec.js::TC-03-D12 | Planned |
| TC-03-D13 | Uploading the same file again classifies every row as already in the directory | data integrity | API | api/households-import-preview.spec.js::TC-03-D13 | Planned |
| TC-03-D14 | A fixed rejected-rows file previews only the fixed rows as ready | integration | Unit | shared/domain/householdPreview.test.js::TC-03-D14 | Planned |
| TC-03-D15 | A re-import with changed names updates no existing household | data integrity | API | api/households-import-commit.spec.js::TC-03-D15 | Planned |
| TC-03-D16 | An inactive household's lot is classified as already in the directory (inactive) | data integrity | API | api/households-import-preview.spec.js::TC-03-D16 | Planned |
| TC-03-D17 | A household added by the form survives a later import of its lot unchanged | data integrity | API | api/households-import-commit.spec.js::TC-03-D17 | Planned |
| TC-03-D18 | The losing write of a form-versus-import race is refused as a duplicate | concurrency | API | api/households-race.spec.js::TC-03-D18 | Planned |
| TC-03-D19 | Committing the fixed file adds exactly the three fixed rows | integration | API | api/households-import-commit.spec.js::TC-03-D19 | Planned |
| TC-03-D20 | A re-import with changed names classifies every row as already in the directory | data integrity | Unit | shared/domain/householdPreview.test.js::TC-03-D20 | Planned |
| TC-03-D21 | An import never creates or reactivates a household on an inactive lot | data integrity | API | api/households-import-commit.spec.js::TC-03-D21 | Planned |
| TC-03-D22 | Each racing import reports every row it did not write as already in the directory | concurrency | API | api/households-race.spec.js::TC-03-D22 | Planned |
| TC-03-D23 | Committing the re-upload after an interruption leaves exactly 623 households | data integrity | API | api/households-import-runs.spec.js::TC-03-D23 | Planned |
| TC-03-D24 | Rows written before an interruption stay written | data integrity | API | api/households-import-runs.spec.js::TC-03-D24 | Planned |
| TC-03-D25 | A running import with no progress for 15 minutes is marked interrupted | boundary | API | api/households-import-runs.spec.js::TC-03-D25 | Planned (NG9 part not asserted) |
| TC-03-D26 | A running import with progress in the last 15 minutes is not marked interrupted | boundary | API | api/households-import-runs.spec.js::TC-03-D26 | Planned (NG9 part not asserted) |
| TC-03-D27 | Committing an interrupted run is refused | negative | API | api/households-import-runs.spec.js::TC-03-D27 | Planned |
| TC-03-D28 | Committing a cancelled run is refused | negative | API | api/households-import-runs.spec.js::TC-03-D28 | Planned |
| TC-03-D29 | A previewed run 59 minutes old can still be committed | boundary | API | api/households-import-runs.spec.js::TC-03-D29 | Planned (NG9 part not asserted) |
| TC-03-D30 | A previewed run 61 minutes old can't be committed | boundary | API | api/households-import-runs.spec.js::TC-03-D30 | Planned (NG9, NG13 part not asserted) |
| TC-03-D31 | Cancel on the preview marks the run cancelled and deletes its rejected rows at once | data integrity | API | api/households-import-runs.spec.js::TC-03-D31 | Planned |
| TC-03-D32 | "Choose a different file" cancels the run the same way | data integrity | UI | ui/households-import.spec.js::TC-03-D32 | Planned |
| TC-03-D33 | The run's progress count rises while it commits | data integrity | API | api/households-import-runs.spec.js::TC-03-D33 | Planned |
| TC-03-D34 | A re-import that skips an existing household leaves its billing fields alone *(v1.1)* | data integrity | API | api/households-import-commit.spec.js::TC-03-D34 | Planned |
| TC-03-E1 | The download holds exactly the rejected rows with their reasons | happy path | Unit | shared/domain/rejectedRowsCsv.test.js::TC-03-E1 | Planned |
| TC-03-E2 | Already-in-directory rows are not in the download | negative | Unit | shared/domain/rejectedRowsCsv.test.js::TC-03-E2 | Planned |
| TC-03-E3 | Cells starting with "=", "+", "-" or "@" are escaped in the download file | security / role | Unit | shared/domain/rejectedRowsCsv.test.js::TC-03-E3 | Planned |
| TC-03-E4 | A "+639…" mobile in the download is accepted again after a fix | usability | Unit | shared/domain/rejectedRowsCsv.test.js::TC-03-E4 | Planned |
| TC-03-E5 | The download is UTF-8 and keeps "ñ" | data integrity | Unit | shared/domain/rejectedRowsCsv.test.js::TC-03-E5 | Planned |
| TC-03-E6 | Board, Guard and Homeowner can't read an import run's rejected rows | security / role | API | api/rules-households.spec.js::TC-03-E6 | Planned |
| TC-03-E7 | Escaped cells don't evaluate as formulas when the download is opened in a spreadsheet app | security / role | Manual | Manual: open the download in Excel and Google Sheets::TC-03-E7 | Planned |
| TC-03-E8 | The download's Reason column joins a row's reasons with "; " as the preview does | data integrity | Unit | shared/domain/rejectedRowsCsv.test.js::TC-03-E8 | Planned |
| TC-03-E9 | Another staff member can't read an import run they didn't start | security / role | API | api/rules-households.spec.js::TC-03-E9 | Planned |
| TC-03-E10 | The staff member who ran an import can read it | security / role | API | api/rules-households.spec.js::TC-03-E10 | Planned |
| TC-03-E11 | Step 1 shows each staff member only their own last import | security / role | API | api/households-import-runs.spec.js::TC-03-E11 | Planned |
| TC-03-E12 | A value stored as "=…" is escaped again on the next download | security / role | Unit | shared/domain/rejectedRowsCsv.test.js::TC-03-E12 | Planned |
| TC-03-F1 | Adding Block 8 Lot 2 stores one household with link status "Not invited" | happy path | API | api/households-create.spec.js::TC-03-F1 | Planned |
| TC-03-F2 | Mobile and phase from the Add form are stored | integration | API | api/households-create.spec.js::TC-03-F2 | Planned |
| TC-03-F3 | The form's lot check reports an existing lot as taken before Save | negative | API | api/households-create.spec.js::TC-03-F3 | Planned |
| TC-03-F4 | A forced save of a duplicate lot is refused by the server | data integrity | API | api/households-create.spec.js::TC-03-F4 | Planned |
| TC-03-F5 | Double-tapping Save creates one household | concurrency | Unit | web/src/features/households/household-dialog-controller.test.js::TC-03-F5 | Planned |
| TC-03-F6 | Two admins saving a new Blk 9 Lot 1 at once store exactly one household | concurrency | API | api/households-race.spec.js::TC-03-F6 | Planned |
| TC-03-F7 | Leaving an empty required field shows a text message under it | usability | UI | ui/household-dialog.spec.js::TC-03-F7 | Planned |
| TC-03-F8 | The form's email check rejects an invalid email by the import's rule | negative | API | api/households-create.spec.js::TC-03-F8 | Planned |
| TC-03-F9 | Adding the lot of an inactive household is refused with the inactive result | negative | API | api/households-create.spec.js::TC-03-F9 | Planned |
| TC-03-F10 | After Save the Add dialog closes and the new household is listed | ui/ux | UI | ui/households-directory.spec.js::TC-03-F10 | Planned |
| TC-03-F11 | The edit form shows back the mobile and phase entered on Add | ui/ux | UI | ui/household-dialog.spec.js::TC-03-F11 | Planned |
| TC-03-F12 | Save is disabled while an add is in flight | usability | Unit | web/src/features/households/household-dialog-controller.test.js::TC-03-F12 | Planned |
| TC-03-F13 | The losing add of two simultaneous saves is refused as a duplicate | concurrency | API | api/households-race.spec.js::TC-03-F13 | Planned |
| TC-03-F14 | A household with no block, lot or owner name is refused by validation | negative | API | api/households-create.spec.js::TC-03-F14 | Planned |
| TC-03-F15 | An invalid email on the form shows the import's reason under Email | ui/ux | UI | ui/household-dialog.spec.js::TC-03-F15 | Planned |
| TC-03-F16 | The form applies the import's normalisation when checking for a duplicate | data integrity | API | api/households-create.spec.js::TC-03-F16 | Planned |
| TC-03-F17 | The form stores normalised block, lot and label | data integrity | API | api/households-create.spec.js::TC-03-F17 | Planned |
| TC-03-F18 | An 81-character owner name is refused by the server on add | boundary | API | api/households-create.spec.js::TC-03-F18 | Planned (NG15 part not asserted) |
| TC-03-F19 | The form rejects invalid block and lot values by the import's rule | negative | API | api/households-create.spec.js::TC-03-F19 | Planned |
| TC-03-F20 | Adding a household sets an empty billed-through marker *(v1.1)* | data integrity | API | api/households-create.spec.js::TC-03-F20 | Planned |
| TC-03-F21 | Adding a household sets "active since" to the time it was added *(v1.1)* | data integrity | API | api/households-create.spec.js::TC-03-F21 | Planned |
| TC-03-F22 | A client-sent "active since" is never stored *(v1.1)* | security / data integrity | API | api/households-create.spec.js::TC-03-F22 | Planned |
| TC-03-G1 | A mobile edit stores the new number on the contact record | happy path | API | api/households-update.spec.js::TC-03-G1 | Planned |
| TC-03-G2 | The edit writes one activity record with who and when | data integrity | API | api/households-update.spec.js::TC-03-G2 | Planned |
| TC-03-G3 | The edit's audit record holds ids only | data integrity | API | api/households-update.spec.js::TC-03-G3 | Planned |
| TC-03-G4 | Renaming the owner makes the new name searchable and the old one not | integration | API | api/households-queries.spec.js::TC-03-G4 | Planned |
| TC-03-G5 | Clearing the email removes it from the contact record | boundary | API | api/households-update.spec.js::TC-03-G5 | Planned |
| TC-03-G6 | The second of two edits loaded at the same time is refused as stale | concurrency | API | api/households-update.spec.js::TC-03-G6 | Planned |
| TC-03-G7 | The first editor's change is kept after a stale save | data integrity | API | api/households-update.spec.js::TC-03-G7 | Planned |
| TC-03-G8 | The same admin editing in two tabs is refused as stale on the second save | stale reference | API | api/households-update.spec.js::TC-03-G8 | Planned |
| TC-03-G9 | Saving an edit on a household deactivated meanwhile is refused | stale reference | API | api/households-update.spec.js::TC-03-G9 | Planned |
| TC-03-G10 | Double-tapping Save on an edit writes one change | concurrency | Unit | web/src/features/households/household-dialog-controller.test.js::TC-03-G10 | Planned |
| TC-03-G11 | A confirmed lot change stores the household under the new lot with the same id | happy path | API | api/households-update.spec.js::TC-03-G11 | Planned |
| TC-03-G12 | An edit request without the loaded time is refused | security / role | API | api/households-update.spec.js::TC-03-G12 | Planned |
| TC-03-G13 | The list shows the edited mobile without a reload | ui/ux | UI | ui/households-directory.spec.js::TC-03-G13 | Planned |
| TC-03-G14 | A double-tapped edit shows its author no stale-edit message | usability | Unit | web/src/features/households/household-dialog-controller.test.js::TC-03-G14 | Planned |
| TC-03-G15 | A lot change keeps the household's members and link status | data integrity | API | api/households-update.spec.js::TC-03-G15 | Planned |
| TC-03-G16 | A lot change keeps an unused invitation working for the same household | integration | API | api/households-invites.spec.js::TC-03-G16 | Planned (NG7 part not asserted) |
| TC-03-G17 | A lot change writes one `household.relotted` record and keeps the household's earlier history | data integrity | API | api/households-update.spec.js::TC-03-G17 | Planned |
| TC-03-G18 | After a lot change the old lot can be added again | happy path | API | api/households-create.spec.js::TC-03-G18 | Planned |
| TC-03-G19 | A lot change leaves exactly one lot entry for the household, at the new lot | data integrity | API | api/households-update.spec.js::TC-03-G19 | Planned |
| TC-03-G20 | A lot change to a lot already in the directory is refused and moves nothing | negative | API | api/households-update.spec.js::TC-03-G20 | Planned |
| TC-03-G21 | Cancel on the "Change lot" confirm leaves the lot unchanged | negative | UI | ui/household-dialog.spec.js::TC-03-G21 | Planned |
| TC-03-G22 | A lot change saved after someone else's edit is refused as stale and moves nothing | stale reference | API | api/households-update.spec.js::TC-03-G22 | Planned |
| TC-03-G23 | An edit loaded before someone else's lot change is refused as stale | stale reference | API | api/households-update.spec.js::TC-03-G23 | Planned |
| TC-03-G24 | Two households moved to the same free lot at once: exactly one moves | concurrency | API | api/households-race.spec.js::TC-03-G24 | Planned |
| TC-03-G25 | Changing the block moves the lot the same way | happy path | API | api/households-update.spec.js::TC-03-G25 | Planned |
| TC-03-G26 | A lot change to an inactive household's lot is refused | negative | API | api/households-update.spec.js::TC-03-G26 | Planned (NG6 part not asserted) |
| TC-03-G27 | A lot change that normalises to the current lot moves nothing | boundary | API | api/households-update.spec.js::TC-03-G27 | Planned (NG6 part not asserted) |
| TC-03-G28 | An inactive household's edit is saved and it stays inactive | happy path | API | api/households-update.spec.js::TC-03-G28 | Planned |
| TC-03-G29 | After a lot change the list shows the new label without a reload | ui/ux | UI | ui/households-directory.spec.js::TC-03-G29 | Planned |
| TC-03-G30 | Edits and lot changes leave the billing fields alone *(v1.1)* | data integrity | API | api/households-update.spec.js::TC-03-G30 | Planned |
| TC-03-G31 | A refused Deactivate doesn't make another admin's open edit stale *(v1.1)* | stale reference | API | api/households-update.spec.js::TC-03-G31 | Planned |
| TC-03-H1 | The Deactivate confirm reads the copy of record | ui/ux | UI | ui/household-dialog.spec.js::TC-03-H1 | Planned |
| TC-03-H2 | Confirming Deactivate stores the household as inactive | happy path | API | api/households-active.spec.js::TC-03-H2 | Planned |
| TC-03-H3 | A deactivated household's records are kept | data integrity | API | api/households-active.spec.js::TC-03-H3 | Planned |
| TC-03-H4 | Deactivating stops the household's unused invitation | integration | API | api/invites-redeem.spec.js::TC-04-J13 | Covered by TC-04-J13: no new test · Planned |
| TC-03-H5 | Deactivate writes one `household.deactivated` record | data integrity | API | api/households-active.spec.js::TC-03-H5 | Planned |
| TC-03-H6 | After Reactivate the default list includes the household and the Inactive filter doesn't | happy path | API | api/households-active.spec.js::TC-03-H6 | Planned |
| TC-03-H7 | Reactivate keeps the name and contacts | data integrity | API | api/households-active.spec.js::TC-03-H7 | Planned |
| TC-03-H8 | Reactivate doesn't bring a cancelled invitation back | integration | API | api/invites-redeem.spec.js::TC-04-J16 | Covered by TC-04-J16: no new test · Blocked on TC-04 G-5 (see TC-03 QE findings) |
| TC-03-H9 | Double-tapping Deactivate's confirm writes one change | concurrency | Unit | web/src/features/households/household-dialog-controller.test.js::TC-03-H9 | Planned |
| TC-03-H10 | Deactivate on an inactive household or Reactivate on an active one is refused with no record | negative | API | api/households-active.spec.js::TC-03-H10 | Planned |
| TC-03-H11 | Deactivating a "Not invited" household changes only its active state | boundary | API | api/households-active.spec.js::TC-03-H11 | Planned |
| TC-03-H12 | Deactivating an "Invite expired" household keeps the code refused | boundary | API | api/households-active.spec.js::TC-03-H12 | Planned |
| TC-03-H13 | An inactive household's row offers only Reactivate | ui/ux | UI | ui/households-directory.spec.js::TC-03-H13 | Planned |
| TC-03-H14 | Deactivating a household with one person linked is refused, and nothing changes *(scope: `updatedAt`, link status and member count unchanged; the refusal, membership, invitation and no audit record are TC-04-J21)* | negative | API | api/households-active.spec.js::TC-03-H14 | Planned |
| TC-03-H15 | Cancel on the Deactivate confirm leaves the household active | negative | UI | ui/household-dialog.spec.js::TC-03-H15 | Planned |
| TC-03-H16 | The default list excludes an inactive household and the Inactive filter includes it | integration | API | api/households-queries.spec.js::TC-03-H16 | Planned |
| TC-03-H17 | After a deactivation the Inactive chip rises by one and All falls by one, without a reload | ui/ux | UI | ui/households-directory.spec.js::TC-03-H17 | Planned |
| TC-03-H18 | Reactivate writes one `household.reactivated` record | data integrity | API | api/households-active.spec.js::TC-03-H18 | Planned |
| TC-03-H20 | A reactivated household with no members gets link status "Not invited" | integration | API | api/households-active.spec.js::TC-03-H20 | Planned |
| TC-03-H21 | An invitation for an inactive household is refused by the server | security / role | API | api/invites-create.spec.js::TC-04-J17 | Covered by TC-04-J17: no new test · Planned · *provisional* |
| TC-03-H22 | An inactive household can't be selected for "Invite selected" | negative | UI | ui/households-directory.spec.js::TC-03-H22 | Planned |
| TC-03-H23 | Undo on the deactivate toast within 10 seconds makes the household active again | happy path | Blocked | — | Blocked on NG8 |
| TC-03-H24 | Cancel on the Reactivate confirm leaves the household inactive | negative | UI | ui/household-dialog.spec.js::TC-03-H24 | Planned |
| TC-03-H25 | Deactivate and Reactivate each update the household's last-changed time | data integrity | API | api/households-active.spec.js::TC-03-H25 | Planned |
| TC-03-H26 | A direct call to deactivate a household with two people linked is refused with no change and no record *(v1.1)* | security / negative | API | api/households-active.spec.js::TC-03-H26 | Planned |
| TC-03-H27 | A code redeemed while the Deactivate confirm is open still blocks the deactivation *(v1.1; scope: the screen path and message; the server refusal is TC-04-J23, the transaction TC-04-J24)* | stale reference | UI | ui/household-dialog.spec.js::TC-03-H27 | Planned |
| TC-03-H28 | Once the last person is removed, Deactivate works *(v1.1)* | happy path | API | api/households-deactivate.spec.js::TC-04-J22 | Covered by TC-04-J22: no new test · Planned |
| TC-03-H29 | After Change of owner leaves no one linked, Deactivate works and stops the new owner's unused invitation *(v1.1)* | integration | API | api/households-active.spec.js::TC-03-H29 | Planned |
| TC-03-H30 | Deactivate stays visible and enabled while people are linked *(v1.1)* | ui/ux | UI | ui/household-dialog.spec.js::TC-03-H30 | Planned |
| TC-03-H31 | Reactivate sets "active since" to the time of reactivation *(v1.1)* | data integrity | API | api/households-active.spec.js::TC-03-H31 | Planned (NG16 part not asserted) |
| TC-03-H32 | The refusal reads the household's members, not its link-status counter *(v1.1)* | data integrity / stale reference | API | api/households-active.spec.js::TC-03-H32 | Planned |
| TC-03-H33 | A dialog opened while someone was linked doesn't refuse from stale data once they've been removed *(v1.1)* | stale reference | Unit | web/src/features/households/household-dialog-controller.test.js::TC-03-H33 | Planned |
| TC-03-H34 | Deactivate and Reactivate leave the billed-through marker alone *(v1.1)* | data integrity | API | api/households-active.spec.js::TC-03-H34 | Planned |
| TC-03-J1 | A search for "blk 4" returns every Block 4 household | happy path | API | api/households-queries.spec.js::TC-03-J1 | Planned |
| TC-03-J2 | A search for "blk 4" returns no household from Blocks 40 to 49 or Blk 14 | boundary | Unit | shared/domain/householdSearch.test.js::TC-03-J2 | Planned |
| TC-03-J3 | Typing re-renders only the list, keeping focus and text | usability | UI | ui/households-directory.spec.js::TC-03-J3 | Planned |
| TC-03-J4 | A search for "santos" returns every owner with the word Santos in the name | happy path | Unit | shared/domain/householdSearch.test.js::TC-03-J4 | Planned |
| TC-03-J5 | A search for "santos" also returns "Santoson", a word starting with it | boundary | Unit | shared/domain/householdSearch.test.js::TC-03-J5 | Planned |
| TC-03-J6 | Search ignores letter case | boundary | Unit | shared/domain/householdSearch.test.js::TC-03-J6 | Planned |
| TC-03-J7 | "peña", "pena" and "PENA" all return "ZZ Test Peña" | boundary | Unit | shared/domain/householdSearch.test.js::TC-03-J7 | Planned |
| TC-03-J8 | A search with no match reads the copy of record, distinct from the empty directory | ui/ux | UI | ui/households-directory.spec.js::TC-03-J8 | Planned |
| TC-03-J9 | The empty directory shows the empty state and its three actions | ui/ux | UI | ui/households-directory.spec.js::TC-03-J9 | Planned |
| TC-03-J10 | The first page holds 50 households and the 51st is on the next page | boundary | API | api/households-queries.spec.js::TC-03-J10 | Planned |
| TC-03-J11 | Opening the directory reads about one page, not every household | data integrity | API | api/households-queries.spec.js::TC-03-J11 | Planned |
| TC-03-J12 | Search results over 50 page the same way | boundary | API | api/households-queries.spec.js::TC-03-J12 | Planned |
| TC-03-J13 | An inactive household is excluded from search under All and found under Inactive | integration | API | api/households-queries.spec.js::TC-03-J13 | Planned |
| TC-03-J14 | Each filter chip's count matches the rows it lists | integration | UI | ui/invite-directory-counts.exclusive.spec.js::TC-04-S10 | Covered by TC-04-S10: no new test · Blocked on TC-04 G-3 |
| TC-03-J15 | With exactly 50 households no next-page control is offered | ui/ux | UI | ui/households-directory.spec.js::TC-03-J15 | Planned |
| TC-03-J16 | A search for "tos" returns no Santos (no match inside a word) | boundary | Unit | shared/domain/householdSearch.test.js::TC-03-J16 | Planned |
| TC-03-J17 | A search for "san" returns every name with a word starting "San" | boundary | Unit | shared/domain/householdSearch.test.js::TC-03-J17 | Planned |
| TC-03-J18 | A search for "peña" also returns a name typed without the ñ | boundary | Unit | shared/domain/householdSearch.test.js::TC-03-J18 | Planned |
| TC-03-J19 | The lot forms "block 4", "b4" and "4" return the same Block 4 set as "blk 4" | boundary | Unit | shared/domain/householdSearch.test.js::TC-03-J19 | Planned |
| TC-03-J20 | The lot forms "blk 4 lot 12", "b4 l12" and "4-12" return Blk 4 Lot 12 and no other Block 4 lot | boundary | Unit | shared/domain/householdSearch.test.js::TC-03-J20 | Planned (NG5 part not asserted) |
| TC-03-J21 | A two-word name search returns the owner whose words start with both | boundary | Unit | shared/domain/householdSearch.test.js::TC-03-J21 | Planned (NG4 part not asserted) |
| TC-03-J22 | The All chip and the heading count active households only; Inactive counts its own | integration | API | api/households-queries.spec.js::TC-03-J22 | Planned |
| TC-03-J23 | "Clear search" restores the unfiltered list within the chosen chip | usability | UI | ui/households-directory.spec.js::TC-03-J23 | Planned |
| TC-03-K1 | On a 375 px phone each household shows as a card with lot, owner, link status and balance | responsive | UI *(mobile)* | ui/households-phone.spec.js::TC-03-K1 | Planned · fails until DEF-001 is fixed |
| TC-03-K2 | The phone directory doesn't scroll sideways | responsive | UI *(mobile)* | ui/households-phone.spec.js::TC-03-K2 | Planned · fails until DEF-001 is fixed |
| TC-03-K3 | Balance shows "—" before the first billing run, not ₱0 | boundary | Unit | shared/domain/money.test.js::TC-03-K3 | Planned |
| TC-03-K4 | 640 px shows cards; 641 px shows the table | responsive | UI *(mobile)* | ui/households-phone.spec.js::TC-03-K4 | Planned · fails until DEF-001 is fixed |
| TC-03-K5 | On a phone the import page says "Import works best on a computer" | responsive | UI *(mobile)* | ui/households-phone.spec.js::TC-03-K5 | Planned |
| TC-03-K6 | The Add dialog is usable at 375 px | responsive | Manual | Manual: real phone keyboard::TC-03-K6 | Planned |
| TC-03-K7 | Loading shows a skeleton, never a flash of the empty state | ui/ux | UI | ui/households-directory.spec.js::TC-03-K7 | Planned |
| TC-03-K8 | A network error on Import keeps the preview | ui/ux | UI | ui/households-import.spec.js::TC-03-K8 | Planned |
| TC-03-K9 | A click outside the Add dialog keeps it open with the typed name | usability | UI | ui/household-dialog.spec.js::TC-03-K9 | Planned |
| TC-03-K10 | A click outside the Edit dialog keeps unsaved changes | usability | UI | ui/household-dialog.spec.js::TC-03-K10 | Planned |
| TC-03-K11 | Escape on a half-filled dialog asks "Discard your changes to this household?" with "Keep editing" focused | usability | UI | ui/household-dialog.spec.js::TC-03-K11 | Planned (NG14 part not asserted) |
| TC-03-K12 | An important-announcement pop-up doesn't break the preview or Add dialog | usability | UI | ui/household-dialog.spec.js::TC-03-K12 | Planned |
| TC-03-K13 | Link status pills carry words and meet AA contrast | ui/ux | UI | ui/invite-directory.spec.js::TC-04-Q9 | Covered by TC-04-Q9: no new test · Planned |
| TC-03-K14 | The preview table has a caption, row numbers and text reasons | ui/ux | UI | ui/households-import.spec.js::TC-03-K14 | Planned |
| TC-03-K15 | The whole import works by keyboard with a visible file-input label | usability | UI | ui/households-import.spec.js::TC-03-K15 | Planned |
| TC-03-K16 | Form errors are announced and Save moves focus to the first error | usability | UI | ui/household-dialog.spec.js::TC-03-K16 | Planned |
| TC-03-K17 | Buttons and chips are at least 24 × 24 px on a phone | usability | UI *(mobile)* | ui/households-phone.spec.js::TC-03-K17 | Planned |
| TC-03-K18 | The same concept uses the same word on every screen size *(scope: button labels; pill words are TC-04-R3)* | ui/ux | UI | ui/households-directory.spec.js::TC-03-K18 | Planned |
| TC-03-K19 | The page heading reads "Homeowners · {n} households" with the stored count | ui/ux | UI | ui/households-counts.exclusive.spec.js::TC-03-K19 | Planned |
| TC-03-K20 | The preview heading and Import button read the copy of record with the preview's counts | ui/ux | UI | ui/households-import.spec.js::TC-03-K20 | Planned |
| TC-03-K21 | Each preview row reason reads the copy of record | ui/ux | Unit | shared/domain/householdMessages.test.js::TC-03-K21 | Planned |
| TC-03-K22 | The finished banner reads the copy of record with the run's counts | ui/ux | UI | ui/households-import.spec.js::TC-03-K22 | Planned (NG2 part not asserted) |
| TC-03-K23 | The duplicate-lot message reads "{lot} is already in the directory." under Lot and Save is disabled | ui/ux | UI | ui/household-dialog.spec.js::TC-03-K23 | Planned |
| TC-03-K24 | The stale-edit message reads the copy of record and the dialog keeps the typing | ui/ux | UI | ui/household-dialog.spec.js::TC-03-K24 | Planned |
| TC-03-K25 | The import hint and the directory buttons read the copy of record | ui/ux | UI | ui/households-directory.spec.js::TC-03-K25 | Planned |
| TC-03-K26 | An import run from a phone stores the file's households | responsive | UI *(mobile)* | ui/households-phone.spec.js::TC-03-K26 | Planned |
| TC-03-K27 | Ignored columns are named above the tiles, except our own Row and Reason | ui/ux | UI | ui/households-import.spec.js::TC-03-K27 | Planned |
| TC-03-K28 | Adding an inactive household's lot shows the inactive duplicate message under Lot | ui/ux | UI | ui/household-dialog.spec.js::TC-03-K28 | Planned |
| TC-03-K29 | The lot change confirm reads the copy of record | ui/ux | UI | ui/household-dialog.spec.js::TC-03-K29 | Planned |
| TC-03-K30 | The Reactivate confirm reads the copy of record | ui/ux | UI | ui/household-dialog.spec.js::TC-03-K30 | Planned (NG2 part not asserted) |
| TC-03-K31 | A stale Deactivate or Reactivate says the household is already in that state and refreshes the list | ui/ux | UI | ui/household-dialog.spec.js::TC-03-K31 | Planned |
| TC-03-K32 | A stale invite on an inactive household reads the copy of record | ui/ux | UI | ui/households-directory.spec.js::TC-03-K32 | Planned |
| TC-03-K33 | The deactivate and reactivate toasts read the copy of record | ui/ux | UI | ui/households-directory.spec.js::TC-03-K33 | Planned |
| TC-03-K34 | The household dialog shows the lot as its title and the r4 buttons, active and inactive | ui/ux | UI | ui/household-dialog.spec.js::TC-03-K34 | Planned |
| TC-03-K35 | Escape on a dialog with no changes closes it | navigation | UI | ui/household-dialog.spec.js::TC-03-K35 | Planned |
| TC-03-K36 | The × button on a dialog with unsaved changes asks the same as Escape | usability | UI | ui/household-dialog.spec.js::TC-03-K36 | Planned |
| TC-03-K37 | Cancel on a dialog with unsaved changes closes it without asking | usability | UI | ui/household-dialog.spec.js::TC-03-K37 | Planned |
| TC-03-K38 | Discard on the discard confirm closes the dialog and saves nothing | usability | UI | ui/household-dialog.spec.js::TC-03-K38 | Planned |
| TC-03-K39 | "Keep editing" returns to the dialog with the typing intact | usability | UI | ui/household-dialog.spec.js::TC-03-K39 | Planned |
| TC-03-K40 | At 320 px the two directory buttons fit side by side or stack full width with Add household first | responsive | UI *(mobile)* | ui/households-phone.spec.js::TC-03-K40 | Planned · fails until DEF-001 is fixed |
| TC-03-K41 | Counts follow the count rule: singular for 1, zero parts dropped, a comma from 1,000 | ui/ux | Unit | shared/domain/householdMessages.test.js::TC-03-K41 | Planned (NG2 part not asserted) |
| TC-03-K42 | Already-in-directory rows are listed in row order with muted reasons that are words, not colour alone | ui/ux | UI | ui/households-import.spec.js::TC-03-K42 | Planned |
| TC-03-K43 | During a commit the page shows "Importing… {x} of {n}" and asks to keep the page open | ui/ux | UI | ui/households-import.spec.js::TC-03-K43 | Planned (NG12 part not asserted) |
| TC-03-K44 | A failed commit call shows how many households were imported and how to finish | ui/ux | UI | ui/households-import.spec.js::TC-03-K44 | Planned |
| TC-03-K45 | If the run can't be read after a failure, the page says the import may not have finished | ui/ux | UI | ui/households-import.spec.js::TC-03-K45 | Planned |
| TC-03-K46 | After an interrupted import, step 1 shows the stopped message the next time | ui/ux | UI | ui/households-import.spec.js::TC-03-K46 | Planned |
| TC-03-K47 | Step 1 shows "Your last import" with a download link within 30 days | ui/ux | UI | ui/households-import.spec.js::TC-03-K47 | Planned (NG10 part not asserted) |
| TC-03-K48 | After 30 days "Your last import" drops the download | ui/ux | UI | ui/households-import.spec.js::TC-03-K48 | Planned (NG10 part not asserted) |
| TC-03-K49 | With one person linked, Deactivate shows the "Deactivate refused" dialog instead of the confirm *(v1.1; scope: no confirm, one OK button, focus back on Deactivate; the message and "not deactivated" are TC-04-J19)* | ui/ux | UI | ui/household-dialog.spec.js::TC-03-K49 | Planned |
| TC-03-K50 | The "Deactivate refused" text says "people" for two or more and "person" for one *(v1.1; scope: n = 1 and n = 10; n = 2 is TC-04-J20)* | boundary | Unit | shared/domain/householdMessages.test.js::TC-03-K50 | Planned |
| TC-03-L1 | Admin reaches Homeowners from the menu with that item highlighted | navigation | UI | ui/households-access.spec.js::TC-03-L1 | Planned |
| TC-03-L2 | Treasurer reaches Homeowners from the menu | navigation | UI | ui/households-access.spec.js::TC-03-L2 | Planned |
| TC-03-L3 | "Choose a different file" returns to step 1 | navigation | UI | ui/households-import.spec.js::TC-03-L3 | Planned |
| TC-03-L4 | Cancel on the preview returns to Homeowners | navigation | UI | ui/households-import.spec.js::TC-03-L4 | Planned |
| TC-03-L5 | After the import finishes, the admin is on Homeowners with the banner | navigation | UI | ui/households-import.spec.js::TC-03-L5 | Planned |
| TC-03-L6 | Browser Back after a finished import doesn't import again | navigation | UI | ui/households-import.spec.js::TC-03-L6 | Planned |
| TC-03-L7 | Reloading on the preview returns to step 1 with an empty file input and no message | navigation | UI | ui/households-import.spec.js::TC-03-L7 | Planned |
| TC-03-L8 | After Save in Add, the list keeps its search and filter | navigation | UI | ui/households-directory.spec.js::TC-03-L8 | Planned |
| TC-03-L9 | A board member opening the Homeowners address gets the no-access page, with no rows shown first *(scope: no rows rendered before the no-access page; the route rule is TC-02-G7)* | navigation | UI | ui/households-access.spec.js::TC-03-L9 | Planned |
| TC-03-L10 | A guard opening the Homeowners or Import address gets the no-access page *(scope: Import address; the Homeowners address is TC-02-G8)* | navigation | Unit | route-access.test.js::TC-03-L10 | Planned |
| TC-03-L11 | A homeowner opening the Homeowners or Import address gets the no-access page *(scope: Import address; the Homeowners address is TC-04-P11)* | navigation | Unit | route-access.test.js::TC-03-L11 | Planned |
| TC-03-L12 | A user with no role or household gets the "not linked" screen, never the directory | navigation | Unit | route-access.test.js::TC-03-L12 | Planned |
| TC-03-L13 | In "My household" view the treasurer-homeowner has no Homeowners item | navigation | Unit | menu.test.js::TC-02-F3 | Covered by TC-02-F3: no new test · Planned |
| TC-03-L14 | Homeowners is absent from the Board, Guard and Homeowner menus | navigation | Unit | menu.test.js::TC-02-A2, TC-02-A8, TC-02-A9 | Covered by TC-02-A2, A8, A9: no new test · Planned |
| TC-03-L15 | Reloading on the preview stores no household and leaves the run previewed | data integrity | API | api/households-import-runs.spec.js::TC-03-L15 | Planned |
| TC-03-L16 | The lot label button opens the household dialog, by mouse and by keyboard | navigation | UI | ui/households-directory.spec.js::TC-03-L16 | Planned |
| TC-03-L17 | Clicking elsewhere on a row opens the same household dialog | navigation | UI | ui/households-directory.spec.js::TC-03-L17 | Planned |
| TC-03-L18 | On a phone the card's "Open" opens the household dialog | navigation | UI *(mobile)* | ui/households-phone.spec.js::TC-03-L18 | Planned · fails until DEF-001 is fixed |
| TC-03-L19 | After a confirmed Deactivate the dialog closes and the list refreshes in place | navigation | UI | ui/households-directory.spec.js::TC-03-L19 | Planned |
| TC-03-M1 | A board member's request for the household list is refused | security / role | API | rules-roles.spec.js::TC-02-B30 | Covered by TC-02-B30: no new test · Planned |
| TC-03-M2 | A board member's request for a household's contacts is refused | security / role | API | rules-roles.spec.js::TC-02-B31 | Covered by TC-02-B31: no new test · Planned |
| TC-03-M3 | A guard's request for the household list is refused | security / role | API | rules-roles.spec.js::TC-02-B37 | Covered by TC-02-B37: no new test · Planned |
| TC-03-M4 | A guard's request for any household's contacts is refused | security / role | API | api/rules-households.spec.js::TC-03-M4 | Planned |
| TC-03-M5 | A homeowner's request for their own household's contacts is refused | security / role | API | api/members-remove.spec.js::TC-04-K13 | Covered by TC-04-K13: no new test · Planned |
| TC-03-M6 | A homeowner's request for another household is refused | security / role | API | rules-roles.spec.js::TC-02-B2 | Covered by TC-02-B2: no new test · Planned |
| TC-03-M7 | A homeowner's query for the household list is refused | security / role | API | rules-roles.spec.js::TC-02-B3 | Covered by TC-02-B3: no new test · Planned |
| TC-03-M8 | Create, update and set-active calls are refused for Board, Guard, Homeowner and No-role *(scope: Guard, Homeowner, No-role; Board is TC-02-C12)* | security / role | API | api/households-callables-roles.spec.js::TC-03-M8 | Planned |
| TC-03-M9 | Import preview and commit calls are refused for Board, Guard, Homeowner and No-role | security / role | API | api/households-callables-roles.spec.js::TC-03-M9 | Planned |
| TC-03-M10 | A direct client write to a household is refused, even for an admin | security / role | API | api/rules-households.spec.js::TC-03-M10 | Planned |
| TC-03-M11 | Direct client writes to lots, contacts and import runs are refused for every role | security / role | API | api/rules-households.spec.js::TC-03-M11 | Planned |
| TC-03-M12 | A removed admin holding a valid token is refused the list and contacts *(scope: contacts half; the list half is TC-02-B44)* | security / role | API | api/rules-households.spec.js::TC-03-M12 | Planned |
| TC-03-M13 | Admin and treasurer may read the list and contacts *(scope: treasurer contacts half; admin list and contacts and treasurer list are TC-02-B13, B14, B23)* | security / role | API | api/rules-households.spec.js::TC-03-M13 | Planned |
| TC-03-M14 | A signed-out request for any household collection is refused | security / role | API | rules-roles.spec.js::TC-02-B50 | Covered by TC-02-B50: no new test · Planned |
| TC-03-M15 | Board, Guard and Homeowner reads of import runs are refused | security / role | API | api/rules-households.spec.js::TC-03-M15 | Planned |
| TC-03-M16 | Household audit records are readable by treasurer and board | security / role | API | rules-roles.spec.js::TC-02-B29, TC-02-B32 | Covered by TC-02-B29, B32: no new test · Planned |
| TC-03-M17 | Admin office staff and guards can't read household audit records *(scope: admin office half; the guard half is TC-02-B52, the homeowner half TC-02-B6)* | security / role | API | api/rules-households.spec.js::TC-03-M17 | Blocked on REQ-003 vs REQ-006 (decision 2 gives the admin office the log; TC-06-D3 expects allowed): see TC-03 v1.1 re-triage, finding 1 |
| TC-03-M18 | A board member can read the lot list *(v1.1)* | security / role | API | api/rules-households.spec.js::TC-03-M18 | Planned |
| TC-03-M19 | The treasurer and the admin office can read the lot list *(v1.1)* | security / role | API | api/rules-households.spec.js::TC-03-M19 | Planned |
| TC-03-M20 | Guards, homeowners and accounts with no role can't read the lot list *(v1.1)* | security / role | API | api/rules-households.spec.js::TC-03-M20 | Planned |
| TC-03-M21 | Board, Guard and No-role writes to the lot list are refused *(v1.1)* | security / role | API | api/rules-households.spec.js::TC-03-M21 | Planned |
| TC-03-N1 | No household document holds an email or mobile | data integrity | API | api/households-privacy.spec.js::TC-03-N1 | Planned |
| TC-03-N2 | A homeowner's own household record carries no contacts | data integrity | API | api/households-privacy.spec.js::TC-03-N2 | Planned |
| TC-03-N3 | Every mobile is stored in one format | data integrity | Unit | shared/domain/householdFields.test.js::TC-03-N3 | Planned |
| TC-03-N4 | Each imported household has one lot entry and one contact record | data integrity | API | api/households-integrity.spec.js::TC-03-N4 | Planned |
| TC-03-N5 | Adding a household writes one `household.created` record | data integrity | API | api/households-create.spec.js::TC-03-N5 | Planned |
| TC-03-N6 | An import writes one completion record carrying its three counts | data integrity | API | api/households-import-commit.spec.js::TC-03-N6 | Planned |
| TC-03-N7 | Household audit records hold no names, emails or mobiles | data integrity | API | api/households-privacy.spec.js::TC-03-N7 | Planned |
| TC-03-N8 | Function logs after an import hold no row data | data integrity | API | api/households-privacy.spec.js::TC-03-N8 | Planned |
| TC-03-N9 | The uploaded file itself is not stored | data integrity | API | api/households-privacy.spec.js::TC-03-N9 | Planned |
| TC-03-N10 | Rejected rows are deleted from an import run after 30 days | data integrity | API | api/households-import-runs.spec.js::TC-03-N10 | Planned |
| TC-03-N11 | Personal data never appears in the address bar | data integrity | UI | ui/households-directory.spec.js::TC-03-N11 | Planned |
| TC-03-N12 | A homeowner's read of their own household is allowed | security / role | API | rules-roles.spec.js::TC-02-B1 | Covered by TC-02-B1: no new test · Planned |
| TC-03-N13 | Every household has the billing fields before S2 testing *(v1.1; read-only; staging after the back-fill, and the emulator seed)* | data integrity | API (staging) | staging/households-billing-fields.staging.spec.js::TC-03-N13 | Planned |
| TC-03-P1 | An invitation for an imported household goes to its contact email | integration | API | api/households-invites.spec.js::TC-03-P1 | Deferred: Step 2 (email provider) |
| TC-03-P2 | An edited contact email is used by the next invitation | integration | API | api/households-invites.spec.js::TC-03-P2 | Deferred: Step 2 (email provider) |
| TC-03-P3 | The join screen shows the current owner name after an edit | integration | API | api/invites-redeem.spec.js::TC-04-C15 | Covered by TC-04-C15: no new test · Planned |
| TC-03-P4 | Editing a household doesn't reset its link status or member count | integration | API | api/households-update.spec.js::TC-03-P4 | Planned |
| TC-03-P5 | A household with no email counts in REQ-004's "have no email" figure | integration | UI | ui/bulk-invite.spec.js::TC-04-H1 | Covered by TC-04-H1: no new test · Deferred: Step 2 (email provider) |
| TC-03-P6 | The heading count updates after add, import, deactivate and reactivate without a reload | integration | UI | ui/households-counts.exclusive.spec.js::TC-03-P6 | Planned |
| TC-03-P7 | The admin dashboard's household count matches the directory after an import | integration | UI | ui/households-counts.exclusive.spec.js::TC-03-P7 | Planned |
| TC-03-Q1 | The real directory holds none of the mock-up's 20 sample households | back-compat | API (staging) | staging/households-empty.staging.spec.js::TC-03-Q1 | Planned |
| TC-03-Q2 | An edit to a household with no phase saves and leaves the phase not set | back-compat | Blocked | — | Blocked on decision 2 (admin office) |
| TC-03-Q3 | A household doc without link status or member count renders as "Not invited" | back-compat | UI | ui/invite-directory.spec.js::TC-04-S1 | Covered by TC-04-S1: no new test · Planned |
| TC-03-Q4 | A household doc without link status is counted under "Not invited" | back-compat | API | api/households-queries.spec.js::TC-03-Q4 | Planned |
| TC-03-X1 | Charter: break the import with messy spreadsheets (45 min) | exploratory | Manual | Manual: exploratory charter::TC-03-X1 | Planned |
| TC-03-X2 | Charter: two staff, one directory (30 min) | exploratory | Manual | Manual: exploratory charter::TC-03-X2 | Planned |
| TC-03-X3 | Charter: phone directory one-handed (20 min) | exploratory | Manual | Manual: exploratory charter::TC-03-X3 | Planned |

## Sprint 2 (TC-05 to TC-11): triage summary and cross-plan ownership

QE triaged the seven S2 plans on 2026-12-07, from their **v1.1** versions, which the owner approved that day ("Approve all seven"). Each plan has its own section below and its own **QE triage** section, which holds the reasons, legend, Unit list for Dev, locator contract, spec files and automation order. Like TC-01 to TC-04, these rows target the **real app**, which doesn't exist yet. Development is on hold, so nothing is automated. Each row is Planned, Blocked on the item it names, *NG part held*, or *provisional* (waiting on an SA-001 follow-up). These rules were applied (owner's standards, TD-004, TD-005):

- each scenario is tested once, at the lowest layer that can prove it;
- logic sits in plain functions, with "now" passed in;
- every Unit module carries a mutation-check note (at least 85% of breaks caught);
- date cases run in Asia/Manila and UTC.

| Plan | Live | Unit | API | UI | Journey | Manual | UI share | Blocked |
|---|---|---|---|---|---|---|---|---|
| TC-05 Privacy notice | 175 | 105 | 39 | 26 | 1 | 4 | 14.9% | 0 |
| TC-06 Activity log | 211 | 102 | 75 | 31 | 1 | 2 | 14.7% | 3 |
| TC-07 Dues and payment settings | 206 | 90 | 79 | 31 | 1 | 5 | 15.0% | 3 |
| TC-08 Monthly billing run | 265 | 74 | 148 | 37 | 1 | 5 | 14.0% | 5 |
| TC-09 Statement of account | 179 | 127 | 21 | 28 | 0 | 3 | 15.6% | 19 |
| TC-10 Submit a QR payment | 182 | 58 | 87 | 30 | 0 | 7 | 16.5% | 2 |
| TC-11 In-app notifications | 139 | 39 | 71 | 26 | 0 | 3 | 18.7% | 5 |
| **S2 total** | **1,357** | **595 (44.8%)** | **520 (39.2%)** | **209 (15.7%)** | **4** | **29** | | **37** |

Shares are of the 1,328 automated cases. **UI is 15.7%, against TD-004's line of about 15%.** Three plans are over the line, each with a written reason in its own QE triage section:

- **TC-09 (+1 case):** browser-only accessibility and navigation checks.
- **TC-10 (+3):** accessibility wiring, browser storage and network.
- **TC-11 (+5):** REQ-011's keyboard, screen reader and phone-panel scenarios. Without them, TC-11's UI share is 9%.

The UI shares hold only if Dev builds the plain modules each section names (for example `pay-form-controller.js`, `statement-refresh.js`, the activity-log `sentence.js`). If that logic lands in screen code, UI rises to about 26 to 32% in TC-06, TC-10 and TC-11.

**Gaps:** none. All 1,357 live cases have one layer and one row. A script checked each row's layer against the case's Layer field in its plan, and all seven plans match.

**Cross-plan ownership inside S2.** The rule all seven triages followed:

- the feature that **writes** owns "this event writes this entry, notification or total";
- TC-06 owns how an audit entry reads and is filtered;
- TC-11 owns how a notification is listed, counted and opened;
- TC-09 owns how a balance is shown.

The rows stay on both sides until QA accepts each pair. The non-owner's row then becomes a cross-reference, and one test reports both ids (the TC-04 / TC-02 precedent).

| Shared scenario | Owner | Cross-reference rows | Agreed by both triages? |
|---|---|---|---|
| `parsePesos()` table (`shared/domain/money.js`) | TC-07 (`TC-07-PP`) | TC-08-J19; TC-10-D3, D8, D10, D14 | Yes. QA must add PP-13 `1800,50`, PP-14 `₱ 1,800.00` and PP-11b (minus on an opening balance) |
| A payment can't be negative | TC-10-D13 | — | **No.** TC-07 lists D13 and D12 under PP; TC-10 keeps D13 as its own payment rule. QA to decide |
| Unread count, live bell | TC-11-A9 | TC-08-H17, TC-10-B13 | Yes |
| Billing writes its notifications (incl. reminder id `billrem_{period}_{yyyymm}_{uid}`) | TC-08 (H1, H4, H9, H12, H18, H19) | TC-11-C1, D1, C2, C21, H5, H1 | Yes |
| Submitting a payment writes its notification | TC-10 (B5, J12) | TC-11-C3, D3, D4, D6 | Yes |
| Dues and QR settings changes write staff alerts | TC-07 (E1, E3, E6, E14) | TC-11-C7, C8, C22, C23 | Yes. TC-07-E10 and E15 against TC-11-D6 still need checking: TC-11 pairs D6 with TC-10-J12 |
| Ledger, statement and balance shown to the homeowner | TC-09 (K1, S3, ledger.js cases) | TC-08-C15, J9, N3, N4, N5, N6 | Yes |
| Due date and the billing card's link | TC-08 (P5, due-date rule) | TC-09-L4, D5 | Yes |
| Pending total stored / "awaiting approval" note | TC-10 owns the stored total (B3), TC-09 owns the note (B2, B3; TC-10-A13) | — | Yes |
| Audit entry written by a feature | The writing plan: TC-07-J6 (TC-06-H8), TC-10-B9 (TC-06-H2, H4), TC-08 I6, I10, J25, L10, M1, M3, TC-05-H1, H7 (TC-06-B9, B10) | TC-06 rows named | Yes |
| How an audit entry reads | TC-06 (A14, A16, A23, A30 …) | TC-05-H8; the sentence halves of TC-07-J2, J3, J5 | Yes |
| Next-due wording shared with the statement | TC-09-K6, K7, K8 | TC-07-A7, A15, A20 | Proposed by TC-07 only |
| Payment records the QR in use | TC-10-A8 (what a payment records) | TC-07-F1 (the QR setting) | **No.** TC-07 proposes it owns this; TC-10 keeps A8. QA to decide |
| Dues save audit fields | TC-07-J7 | TC-06-S5 | **No.** TC-06 says TC-07 owns; TC-07 says they assert different fields and both stay |
| Billing card line after a dues change | TC-08-A5 | TC-07-S1 (that half) | Proposed by TC-07 only |

**Conflicts that block automation of the halves named:**
- **TC-06-D3 against TC-03-M17.** TC-06-D3 says the admin office can list the whole log (REQ-006 decision 2). TC-03-M17 says the admin office is refused household audit entries. One of them must fail. QA and the BA must settle this before either is automated.
- **TC-01-J17 against REQ-005 r5.** J17 says a person can't update their own person record. That becomes false once the privacy acknowledgement update ships (TC-05-C1, C9). J17 needs narrowing to TC-05-C15's rule.
- **REQ-046 r2 was approved on 2026-12-07,** after these plans were written:
  - 12 TC-09 cases stay Blocked until QA re-aligns them. For example, C7 should show "Cancelled", not "Paid".
  - The "REQ-046 draft" tags on TC-06-A24 and A33 and on TC-11-C9 are stale.

**Overlaps with TC-01 to TC-04, and with TC-12 to TC-17** (those plans are triaged by other sessions) are listed in each section's Overlaps. They are candidates for QA, not settled.

## TC-05 Privacy notice (REQ-005): planned for the real app

Triaged by QE on 2026-12-07 from [TC-05 v1.1](TC-05-privacy-notice-v1.md) (owner-approved 2026-12-07), against REQ-005 r5, REQ-001 r5 and SA-001 r3 (Final). Like the TC-01 to TC-04 rows, these target the **real app** (Firebase Auth and Firestore on the Emulator Suite, plus the developer publish script run against an emulator project). It doesn't exist yet, so nothing is automated. Every row is **Planned**; none is blocked.

- **NG-n part held** marks a row where one named part waits on a new BA gap (NG-1 to NG-4). The rest of the row is automated now.
- *provisional* marks a row that rests on a name from Sol Arch's REQ-005 review that SA-001 Final doesn't carry yet (`config/privacy`, `privacyNotices`, `privacyAck`).
- `exclusive` rows assert app-wide state and run alone or in their own emulator project.
- **two zones** rows run under Asia/Manila and UTC.

The emulator's server clock can't be moved, so earlier acknowledgements are seeded with the Admin SDK, and Manila-midnight boundaries are proven at Unit with "now" passed in.

Reasons, the Unit list for Dev, the locator contract and the automation order are in TC-05's **QE triage** section. Unit files are Dev's, under `shared/domain/`, `scripts/publish-privacy/`, `web/src/features/privacy/` and `web/src/app/` (paths anticipated from SA-001 r3 §9). API specs live in `tests/specs/api/` and UI specs in `tests/specs/ui/`. No row runs on staging except S9 (manual).

| Layer | Cases | Share of automated | Blocked | NG part held | *provisional* |
|---|---|---|---|---|---|
| Unit | 105 (10 `exclusive`) | 61% | 0 | 4 | 6 |
| API | 39 (4 `exclusive`) | 23% | 0 | 0 | 22 |
| UI | 26 (6 `mobile`) | 15% | 0 | 0 | 0 |
| Journey | 1 | <1% | 0 | 0 | 0 |
| Manual | 4 (1 staging, 1 `exclusive`) | — | 0 | 0 | 0 |
| **Total** | **175** | | **0** | **4** | **28** |

All 175 rows are runnable once the app exists. P10 and P13 also wait for REQ-017 to ship (S3). UI is 26 of 175 live rows (14.9%), within the owner's 15% line. F7 was retired in v1.1 and has no row.

**Gaps:** none. Every live case has a layer and a named test or manual run.

**Overlaps:** none inside TC-05 across layers. **Same-layer duplicates, each one test reporting every id:**

- A10 + A11 (Unit);
- C2 + G5, C8 + E11, G3 + T9, M8 + M12 (API);
- C13 + G6, P3 + P5, S7 + S8, A5 + F5 (Unit);
- E5 runs in E1/E2's test (Unit);
- D6 + P8, P7 + T8 (UI).

**Cross-plan candidates**, named for both owners and not resolved here:

- **With TC-01, both API:**
  - TC-05-C16 ≡ TC-01-J11;
  - C10 ≡ J21;
  - C11 (delete half) ≡ J18;
  - M7 ≡ J23;
  - C5/C15 overlap J13 and TC-02-B8;
  - M8 overlaps J20.
  - **TC-01-J17 conflicts with C1/C9/C15** (TC-05 finding 7).
- **With TC-01, Unit or UI:**
  - Q17 ≡ TC-01-F15 (`shell-state.js`);
  - P11 ≈ F22 (`landing.js`);
  - P1 ≈ M3;
  - P6 ≈ K3;
  - Q13 ≈ F4/F19;
  - Q8/Q15/Q16 share the 15-second helper with F26 and TC-04-Y8–Y13.
- **With TC-02:**
  - D5 joins `menu.test.js`;
  - P12 ≈ E6/G6–G8 (`route-access.test.js`).
- **With TC-04:** M10 overlaps M7–M15 (household isolation).
- **With TC-06 (being triaged):**
  - H8 ≡ A23 (TC-06 owns the sentence);
  - H1 ≈ B9;
  - H3 ≈ B10;
  - H7 ≈ B5;
  - H9 ≈ B7.
- **With TC-07 (being triaged):** M2 against TC-07's `config/settings` and `config/payment` read rules.
- **Shared modules:** F1–F3 and F6 sit in `shared/domain/dates.js` with TC-03's, TC-04-E3–E5's and TC-06-B8's date cases.
- **With TC-17:** P10/P13 share the order rule with TC-17's pop-up cases.

**Smoke additions** (new rows, not TC-05 cases; read-only). Harness items, not rows: every other smoke account is seeded with a current `privacyAck`, and version 1 is published in the smoke environment.

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| SMK-privacy-gate | An account with no acknowledgement reaches the gate: heading, tick box, disabled "Continue", "I don't agree" ("Continue" never pressed) | happy | UI | smoke.spec.js::SMK-privacy-gate | Planned |
| SMK-privacy-menu | Account menu → "Privacy notice" opens the current version | happy | UI | smoke.spec.js::SMK-privacy-menu | Planned |
| SMK-privacy-public | The sign-in page "Privacy notice" link opens the notice signed out | happy | UI | smoke.spec.js::SMK-privacy-public | Planned |

**Cases**

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-05-A1 | An account with no acknowledgement sees the notice before any other signed-in page | happy | UI | privacy-gate.spec.js::TC-05-A1 | Planned · notice text not asserted (DPO) |
| TC-05-A2 | "Continue" is disabled until the box is ticked | negative | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-A2 | Planned |
| TC-05-A3 | The sub-heading shows the version label and the effective date | happy | Unit | web/src/features/privacy/privacy-messages.test.js::TC-05-A3 | Planned · two zones |
| TC-05-A4 | The tick box carries the copy of record | usability | Unit | web/src/features/privacy/privacy-messages.test.js::TC-05-A4 | Planned |
| TC-05-A5 | Ticking and pressing Continue stores an acknowledgement of the current version | happy | Unit | shared/domain/privacyAck.test.js::TC-05-A5 | Planned · *provisional* · one test with F5 |
| TC-05-A6 | The stored date is Manila's date of the acknowledgement | integration | Journey | privacy-ack.journey.spec.js::TC-05-A6 | Planned · two zones |
| TC-05-A7 | After acknowledging, the next sign-in skips the notice | happy | Unit | shared/domain/privacyGate.test.js::TC-05-A7 | Planned |
| TC-05-A8 | "Continue" lands a linked homeowner on the dashboard and a not-linked account on "Enter your invite code" | navigation | Unit | web/src/app/landing.test.js::TC-05-A8 | Planned |
| TC-05-A9 | "I don't agree" signs the person out and shows the office contact | happy | UI | privacy-gate.spec.js::TC-05-A9 | Planned |
| TC-05-A10 | "I don't agree" records no acknowledgement | negative | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-A10 | Planned · *provisional* · one test with A11 |
| TC-05-A11 | "I don't agree" leaves the account and the household's records unchanged | data integrity | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-A11 | Planned · one test with A10 |
| TC-05-A12 | The treasurer sees the notice before the staff dashboard | happy | Unit | web/src/app/landing.test.js::TC-05-A12 | Planned |
| TC-05-A13 | Admin office and board accounts see the notice before their first page | happy | Unit | web/src/app/landing.test.js::TC-05-A13 | Planned |
| TC-05-A14 | A guard sees the notice before the guard page | happy | Unit | web/src/app/landing.test.js::TC-05-A14 | Planned |
| TC-05-A15 | A treasurer who is also a homeowner acknowledges once, for both views | happy | Unit | web/src/app/landing.test.js::TC-05-A15 | Planned |
| TC-05-A16 | Signing in again after "I don't agree" shows the notice again | negative | Unit | shared/domain/privacyGate.test.js::TC-05-A16 | Planned |
| TC-05-A17 | Each HOA's "I don't agree" message names its own office contact | integration | Unit | web/src/features/privacy/privacy-messages.test.js::TC-05-A17 | Planned |
| TC-05-A18 | The office contact comes from the current version, not an older one | boundary | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-A18 | Planned |
| TC-05-B1 | After a material change, a person who acknowledged the previous version sees "We've updated our privacy notice" | happy | Unit | shared/domain/privacyGate.test.js::TC-05-B1 | Planned |
| TC-05-B2 | The material-change gate shows "What changed" above the full text | usability | UI | privacy-gate.spec.js::TC-05-B2 | Planned · notice text not asserted (DPO) |
| TC-05-B3 | After a minor correction, an up-to-date person is not asked again | happy | Unit | shared/domain/privacyGate.test.js::TC-05-B3 | Planned |
| TC-05-B4 | Acknowledging the material change clears the gate | happy | Unit | shared/domain/privacyAck.test.js::TC-05-B4 | Planned · *provisional* |
| TC-05-B5 | Versions compare as numbers: seq 10 is newer than seq 9 | boundary | Unit | shared/domain/privacyGate.test.js::TC-05-B5 | Planned · *provisional* |
| TC-05-B6 | A person who never acknowledged sees the corrected version after a minor correction | boundary | Unit | shared/domain/privacyGate.test.js::TC-05-B6 | Planned |
| TC-05-B7 | A person behind only by a minor correction can still be asked to acknowledge after the next material change | boundary | Unit | shared/domain/privacyGate.test.js::TC-05-B7 | Planned |
| TC-05-B8 | A person who skipped several versions sees only the newest, once | boundary | Unit | shared/domain/privacyGate.test.js::TC-05-B8 | Planned · two zones |
| TC-05-B9 | A first-time reader sees the heading "Privacy notice" even when a later material version is current | boundary | Unit | shared/domain/privacyGate.test.js::TC-05-B9 | Planned |
| TC-05-B10 | Staff see the directory row change after a person acknowledges a material change | integration | Unit | shared/domain/privacyStatus.test.js::TC-05-B10 | Planned |
| TC-05-B11 | A material change published during an open session doesn't interrupt navigation in that session | concurrency | Unit | web/src/app/landing.test.js::TC-05-B11 | Planned |
| TC-05-B12 | After skipping material, minor and material versions, "What changed" lists each material version's bullets, newest first | boundary | Unit | shared/domain/privacyGate.test.js::TC-05-B12 | Planned · two zones |
| TC-05-B13 | A minor version's bullets are never shown in "What changed" | negative | Unit | shared/domain/privacyGate.test.js::TC-05-B13 | Planned |
| TC-05-B14 | A first-time reader sees no "What changed" | negative | Unit | shared/domain/privacyGate.test.js::TC-05-B14 | Planned |
| TC-05-B15 | A person who acknowledged a material version sees only the material versions after it | boundary | Unit | shared/domain/privacyGate.test.js::TC-05-B15 | Planned · two zones |
| TC-05-B16 | After a mid-session material change, the next reload shows the gate before any page | concurrency | UI | privacy-midsession.spec.js::TC-05-B16 | Planned |
| TC-05-B17 | A half-filled form is not lost when a material change is published mid-session | stale reference | UI | privacy-midsession.spec.js::TC-05-B17 | Planned |
| TC-05-C1 | An acknowledgement naming the current version with server time is accepted | security | API | rules-privacy-ack.spec.js::TC-05-C1 | Planned · *provisional* |
| TC-05-C2 | An acknowledgement naming an older version is refused | negative | API | rules-privacy-ack.spec.js::TC-05-C2 | Planned · *provisional* · one test with G5 |
| TC-05-C3 | An acknowledgement naming a version not yet published is refused | negative | API | rules-privacy-ack.spec.js::TC-05-C3 | Planned · *provisional* |
| TC-05-C4 | An acknowledgement carrying the phone's clock instead of server time is refused | negative | API | rules-privacy-ack.spec.js::TC-05-C4 | Planned · *provisional* |
| TC-05-C5 | An acknowledgement that also changes another field is refused | security | API | rules-privacy-ack.spec.js::TC-05-C5 | Planned · *provisional* |
| TC-05-C6 | An acknowledgement with a made-up label is refused | security | API | rules-privacy-ack.spec.js::TC-05-C6 | Planned · *provisional* · label check awaits Sol Arch (G-2) |
| TC-05-C7 | A malformed acknowledgement, or one with an extra key, is refused | negative | API | rules-privacy-ack.spec.js::TC-05-C7 | Planned · *provisional* |
| TC-05-C8 | A second acknowledgement of the version already stored is refused, so the first date stands | boundary | API | rules-privacy-ack.spec.js::TC-05-C8 | Planned · *provisional* · one test with E11 |
| TC-05-C9 | A person behind by a minor correction can acknowledge the current version | happy | API | rules-privacy-ack.spec.js::TC-05-C9 | Planned · *provisional* |
| TC-05-C10 | A person cannot write an acknowledgement on another person's record | security | API | rules-privacy-ack.spec.js::TC-05-C10 | Planned |
| TC-05-C11 | A person cannot delete their acknowledgement | negative | API | rules-privacy-ack.spec.js::TC-05-C11 | Planned · *provisional* |
| TC-05-C12 | An account with no person record ends up with one record holding its name and its acknowledgement | back-compat | API | rules-privacy-ack.spec.js::TC-05-C12 | Planned |
| TC-05-C13 | A re-acknowledgement refused by the rule is treated by the app as success | integration | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-C13 | Planned · one test with G6 |
| TC-05-C14 | A new person record that already carries `privacyAck` is refused | security | API | rules-privacy-ack.spec.js::TC-05-C14 | Planned · *provisional* |
| TC-05-C15 | An update that changes anything but `privacyAck` is refused | security | API | rules-privacy-ack.spec.js::TC-05-C15 | Planned |
| TC-05-C16 | Creating a person record with name, email and created date only is still allowed | security | API | rules-privacy-ack.spec.js::TC-05-C16 | Planned |
| TC-05-C17 | An acknowledgement carrying an older version's real label is refused | boundary | API | rules-privacy-ack.spec.js::TC-05-C17 | Planned · *provisional* · label check awaits Sol Arch (G-2) |
| TC-05-D1 | The account menu opens the current notice | happy | UI | privacy-notice-view.spec.js::TC-05-D1 | Planned · notice text not asserted (DPO) |
| TC-05-D2 | The account menu view names the version read and the date | happy | Unit | shared/domain/privacyStatus.test.js::TC-05-D2 | Planned · two zones |
| TC-05-D3 | The account menu view for someone who never acknowledged says so | boundary | Unit | shared/domain/privacyStatus.test.js::TC-05-D3 | Planned |
| TC-05-D4 | After a minor correction the account menu shows the new version and names the version actually read | happy | Unit | shared/domain/privacyStatus.test.js::TC-05-D4 | Planned · two zones |
| TC-05-D5 | Staff and the guard can open the notice from their account menu | navigation | Unit | web/src/app/menu.test.js::TC-05-D5 | Planned |
| TC-05-D6 | The sign-in page link opens the notice without signing in | happy | UI | privacy-notice-view.spec.js::TC-05-D6 | Planned · one test with P8 |
| TC-05-D7 | The signed-out view shows the current version after a new one is published | integration | Unit | shared/domain/privacyGate.test.js::TC-05-D7 | Planned |
| TC-05-D8 | A person behind a minor correction sees "I've read version 1.1" on the account menu view | happy | Unit | shared/domain/privacyStatus.test.js::TC-05-D8 | Planned |
| TC-05-D9 | The signed-out view shows no read line and no button | negative | Unit | shared/domain/privacyStatus.test.js::TC-05-D9 | Planned |
| TC-05-D10 | "I've read version {label}" is not shown unless the person is behind a minor correction | negative | Unit | shared/domain/privacyStatus.test.js::TC-05-D10 | Planned |
| TC-05-D11 | The account menu view never shows "What changed" | negative | Unit | shared/domain/privacyStatus.test.js::TC-05-D11 | Planned |
| TC-05-D13 | The signed-out view never shows "What changed" | negative | Unit | shared/domain/privacyStatus.test.js::TC-05-D13 | Planned · inference (withdrawn if the BA overrules) |
| TC-05-D12 | The account menu view for a person behind a material change, reached mid-session | boundary | Unit | shared/domain/privacyStatus.test.js::TC-05-D12 | Planned · NG-1 part held |
| TC-05-E1 | The admin office sees "Privacy notice v1 read Dec 1, 2026" on the person's row | happy | Unit | shared/domain/privacyStatus.test.js::TC-05-E1 | Planned · two zones |
| TC-05-E2 | A person who has not acknowledged shows "Privacy notice not read yet" | happy | Unit | shared/domain/privacyStatus.test.js::TC-05-E2 | Planned |
| TC-05-E3 | The row for a person behind only by a minor correction still names the version read | boundary | Unit | shared/domain/privacyStatus.test.js::TC-05-E3 | Planned · two zones |
| TC-05-E4 | The row for a person behind a material change names both the version read and the one not read | boundary | Unit | shared/domain/privacyStatus.test.js::TC-05-E4 | Planned · two zones |
| TC-05-E5 | The row changes after the person acknowledges | integration | Unit | shared/domain/privacyStatus.test.js::TC-05-E5 | Planned · one test with E1 and E2 |
| TC-05-E6 | Two people on one lot each show their own status | data integrity | Unit | shared/domain/privacyStatus.test.js::TC-05-E6 | Planned |
| TC-05-E7 | The status line on a 375 px phone | responsive | UI (mobile) | privacy-phone.spec.js::TC-05-E7 | Planned |
| TC-05-E8 | The treasurer sees the same row states as the admin office | integration | Unit | shared/domain/privacyStatus.test.js::TC-05-E8 | Planned |
| TC-05-E9 | A person who never read any version shows "not read yet" when a material version is current | boundary | Unit | shared/domain/privacyStatus.test.js::TC-05-E9 | Planned |
| TC-05-E10 | After "I've read version 1.1" the row names version 1.1 | integration | Unit | shared/domain/privacyStatus.test.js::TC-05-E10 | Planned · two zones |
| TC-05-E11 | After a refused re-acknowledgement the directory still shows the first date | integration | API | rules-privacy-ack.spec.js::TC-05-E11 | Planned · one test with C8 |
| TC-05-F1 | An acknowledgement at 11:59 PM Manila is dated that day | boundary | Unit | shared/domain/dates.test.js::TC-05-F1 | Planned · two zones |
| TC-05-F2 | An acknowledgement at 12:00 AM Manila is dated the new day, though UTC is still the day before | boundary | Unit | shared/domain/dates.test.js::TC-05-F2 | Planned · two zones |
| TC-05-F3 | Staff on a laptop in another time zone see the Manila date | boundary | Unit | shared/domain/dates.test.js::TC-05-F3 | Planned · two zones + America/Los_Angeles |
| TC-05-F4 | The account menu read line uses the Manila date | boundary | Unit | shared/domain/privacyStatus.test.js::TC-05-F4 | Planned · two zones |
| TC-05-F5 | A phone with a wrong clock still records the server's date | negative | Unit | shared/domain/privacyAck.test.js::TC-05-F5 | Planned · two zones · one test with A5 |
| TC-05-F6 | The effective date is shown as the same calendar date in every time zone | boundary | Unit | shared/domain/dates.test.js::TC-05-F6 | Planned · two zones |
| TC-05-G1 | "Continue" reads "Saving…" and is disabled while the save is in flight | usability | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-G1 | Planned |
| TC-05-G2 | Pressing "Continue" twice quickly records one acknowledgement | concurrency | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-G2 | Planned |
| TC-05-G3 | Acknowledging on two devices at once leaves one acknowledgement | concurrency | API | privacy-ack-race.spec.js::TC-05-G3 | Planned · one test with T9 |
| TC-05-G4 | A save refused because the version changed reloads the new version and says why | concurrency | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-G4 | Planned |
| TC-05-G5 | No acknowledgement of the old version is stored when the version changed mid-page | data integrity | API | rules-privacy-ack.spec.js::TC-05-G5 | Planned · *provisional* · one test with C2 |
| TC-05-G6 | Acknowledging on one device while the gate is open on another | stale reference | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-G6 | Planned · one test with C13 |
| TC-05-H1 | Publishing a material version writes the version, both pointers and the audit entry together | happy | API | privacy-publish.exclusive.spec.js::TC-05-H1 | Planned · *provisional* · `exclusive` |
| TC-05-H2 | Publishing a minor correction raises only the current pointer | happy | API | privacy-publish.exclusive.spec.js::TC-05-H2 | Planned · *provisional* · `exclusive` |
| TC-05-H3 | A publish that fails part-way writes nothing | data integrity | API | privacy-publish.exclusive.spec.js::TC-05-H3 | Planned · *provisional* |
| TC-05-H4 | Old versions are never edited by a later publish | data integrity | Unit | scripts/publish-privacy/publish-plan.test.js::TC-05-H4 | Planned |
| TC-05-H5 | The script reads the text file named for the target project | security | Unit | scripts/publish-privacy/publish-plan.test.js::TC-05-H5 | Planned |
| TC-05-H6 | Publishing to a "-prod" project asks for typed confirmation and stops on a wrong answer | negative | Unit | scripts/publish-privacy/publish-plan.test.js::TC-05-H6 | Planned |
| TC-05-H7 | The audit entry carries the developer and the DPO request reference, ids only | data integrity | Unit | scripts/publish-privacy/publish-plan.test.js::TC-05-H7 | Planned · *provisional* |
| TC-05-H8 | The activity log shows the publish under Privacy | integration | Unit | web/src/features/activity/audit-sentence.test.js::TC-05-H8 | Planned |
| TC-05-H9 | Each acknowledgement is not written to the activity log | data integrity | API | privacy-publish.exclusive.spec.js::TC-05-H9 | Planned · `exclusive` |
| TC-05-H10 | A seq that already exists is refused | negative | API | privacy-publish.exclusive.spec.js::TC-05-H10 | Planned · *provisional* · `exclusive` |
| TC-05-H11 | A seq other than currentSeq + 1 is refused | negative | Unit | scripts/publish-privacy/publish-plan.test.js::TC-05-H11 | Planned · `exclusive` |
| TC-05-H12 | The first version must be seq 1 and material | boundary | Unit | scripts/publish-privacy/publish-plan.test.js::TC-05-H12 | Planned · NG-4 part held · `exclusive` |
| TC-05-H13 | A label already used by an earlier version is refused | negative | Unit | scripts/publish-privacy/publish-plan.test.js::TC-05-H13 | Planned · `exclusive` |
| TC-05-H14 | An effective date after today in Manila is refused | boundary | Unit | scripts/publish-privacy/publish-plan.test.js::TC-05-H14 | Planned · `exclusive` · two zones |
| TC-05-H15 | An effective date of today in Manila is accepted just after Manila midnight, while UTC is still the day before | boundary | Unit | scripts/publish-privacy/publish-plan.test.js::TC-05-H15 | Planned · `exclusive` · two zones |
| TC-05-H16 | A version with no sections is refused | negative | Unit | scripts/publish-privacy/publish-plan.test.js::TC-05-H16 | Planned · `exclusive` |
| TC-05-H17 | A material version with 0, 1 or 6 "What changed" bullets is refused | boundary | Unit | scripts/publish-privacy/publish-plan.test.js::TC-05-H17 | Planned · `exclusive` |
| TC-05-H18 | A material version with 2 or 5 bullets is accepted | boundary | Unit | scripts/publish-privacy/publish-plan.test.js::TC-05-H18 | Planned · `exclusive` |
| TC-05-H19 | A version with an empty office contact is refused | negative | Unit | scripts/publish-privacy/publish-plan.test.js::TC-05-H19 | Planned · `exclusive` |
| TC-05-H20 | Labels are not compared as numbers: "1.10" after "1.9" is accepted | boundary | Unit | scripts/publish-privacy/publish-plan.test.js::TC-05-H20 | Planned · `exclusive` |
| TC-05-M1 | A signed-out visitor can read the version pointer and the published notices | security | API | rules-privacy-read.spec.js::TC-05-M1 | Planned · *provisional* |
| TC-05-M2 | A signed-out visitor cannot read any other config document | security | API | rules-privacy-read.spec.js::TC-05-M2 | Planned |
| TC-05-M3 | A signed-out visitor cannot read users, households or the activity log | security | API | rules-privacy-read.spec.js::TC-05-M3 | Planned |
| TC-05-M4 | No account can write a notice or the version pointer from the browser | security | API | rules-privacy-read.spec.js::TC-05-M4 | Planned · *provisional* |
| TC-05-M5 | The treasurer can read a household member's person record | security | API | rules-privacy-read.spec.js::TC-05-M5 | Planned · *provisional* |
| TC-05-M6 | The admin office can still read person records | security | API | rules-privacy-read.spec.js::TC-05-M6 | Planned |
| TC-05-M7 | Board and guard cannot read person records | security | API | rules-privacy-read.spec.js::TC-05-M7 | Planned |
| TC-05-M8 | A homeowner cannot read another person's record, even in the same household | security | API | rules-privacy-read.spec.js::TC-05-M8 | Planned · one test with M12 |
| TC-05-M9 | Notice text that looks like HTML is shown as text, never run | security | UI | privacy-gate.spec.js::TC-05-M9 | Planned |
| TC-05-M10 | Skipping the gate in a modified browser reveals nothing beyond the person's own household | security | API | rules-privacy-read.spec.js::TC-05-M10 | Planned |
| TC-05-M11 | A removed treasurer with a still-valid token cannot read person records | security | API | rules-privacy-read.spec.js::TC-05-M11 | Planned |
| TC-05-M12 | A homeowner never sees another person's acknowledgement status | security | API | rules-privacy-read.spec.js::TC-05-M12 | Planned · one test with M8 |
| TC-05-P1 | A deep link opened before acknowledging leads through the gate to the page asked for | navigation | Unit | web/src/app/landing.test.js::TC-05-P1 | Planned |
| TC-05-P2 | Reloading on the gate keeps the gate | navigation | UI | privacy-gate.spec.js::TC-05-P2 | Planned |
| TC-05-P3 | Typing another signed-in address while on the gate returns to the gate | navigation | Unit | web/src/app/landing.test.js::TC-05-P3 | Planned · one test with P5 |
| TC-05-P4 | Back after "Continue" doesn't return to the gate | navigation | Unit | web/src/app/landing.test.js::TC-05-P4 | Planned |
| TC-05-P5 | Back from the gate doesn't reach a signed-in page | navigation | Unit | web/src/app/landing.test.js::TC-05-P5 | Planned · one test with P3 |
| TC-05-P6 | Back after "I don't agree" shows no signed-in data | navigation | UI | privacy-gate.spec.js::TC-05-P6 | Planned |
| TC-05-P7 | The account menu notice view has a way back | navigation | UI | privacy-notice-view.spec.js::TC-05-P7 | Planned · one test with T8 |
| TC-05-P8 | The signed-out view returns to sign-in | navigation | UI | privacy-notice-view.spec.js::TC-05-P8 | Planned · one test with D6 |
| TC-05-P9 | When the notice fails to load, no other page opens | negative | Unit | web/src/app/landing.test.js::TC-05-P9 | Planned |
| TC-05-P10 | An important announcement pop-up doesn't cover or precede the notice | navigation | UI | privacy-gate.spec.js::TC-05-P10 | Planned (runs once REQ-017 ships, S3) |
| TC-05-P11 | "What's your name?" comes before the notice, and the asked-for page after it | navigation | Unit | web/src/app/landing.test.js::TC-05-P11 | Planned |
| TC-05-P12 | A deep link to a page the role may not open is still checked by REQ-002 after the notice | security | Unit | web/src/app/landing.test.js::TC-05-P12 | Planned |
| TC-05-P13 | The important announcement shows after "Continue", on the page the person lands on | navigation | Unit | web/src/app/landing.test.js::TC-05-P13 | Planned (runs once REQ-017 ships, S3) |
| TC-05-Q1 | At 375 px the tick box and "Continue" stay in a sticky footer within reach | responsive | UI (mobile) | privacy-phone.spec.js::TC-05-Q1 | Planned |
| TC-05-Q2 | The notice text is at least 16 px with real headings | usability | UI (mobile) | privacy-phone.spec.js::TC-05-Q2 | Planned |
| TC-05-Q3 | The box can be ticked without scrolling to the end | usability | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-Q3 | Planned |
| TC-05-Q4 | The tick box has a 44 × 44 px tap area and a visible label | usability | UI (mobile) | privacy-phone.spec.js::TC-05-Q4 | Planned |
| TC-05-Q5 | The load error says what to do and offers "Try again" | negative | UI | privacy-gate.spec.js::TC-05-Q5 | Planned |
| TC-05-Q6 | "Try again" loads the notice once the read works | happy | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-Q6 | Planned |
| TC-05-Q7 | Offline on the gate shows the offline line | usability | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-Q7 | Planned |
| TC-05-Q8 | "Continue" with no connection gives up within 15 seconds and says what to do | negative | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-Q8 | Planned · NG-3 part held |
| TC-05-Q14 | A waiting save that lands later lets the next press carry on | integration | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-Q14 | Planned |
| TC-05-Q15 | A save answered at 14 seconds lands normally | boundary | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-Q15 | Planned |
| TC-05-Q16 | After the give-up message the box stays ticked and "Continue" can be pressed again | usability | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-Q16 | Planned |
| TC-05-Q9 | Focus starts on the page heading | usability | UI | privacy-gate.spec.js::TC-05-Q9 | Planned |
| TC-05-Q10 | The loading state shows skeleton lines, not an empty page or a flash of the dashboard | usability | UI | privacy-gate.spec.js::TC-05-Q10 | Planned |
| TC-05-Q11 | Contrast is at least 4.5:1 on text, hint and buttons | usability | UI | privacy-gate.spec.js::TC-05-Q11 | Planned |
| TC-05-Q12 | The error and stale-version messages are announced | usability | UI | privacy-gate.spec.js::TC-05-Q12 | Planned |
| TC-05-Q13 | The verification banner shows under the top bar on the signed-in notice page, without covering the footer | usability | UI (mobile) | privacy-phone.spec.js::TC-05-Q13 | Planned |
| TC-05-Q17 | The notice opened from the sign-in page while signed out has no verification banner | negative | Unit | web/src/app/shell-state.test.js::TC-05-Q17 | Planned |
| TC-05-R1 | "Privacy notice" is the only name used | usability | Unit | source-checks.test.js::TC-05-R1 | Planned · notice text not asserted (DPO) |
| TC-05-R2 | The version is written the same way everywhere | usability | Unit | shared/domain/privacyStatus.test.js::TC-05-R2 | Planned |
| TC-05-R3 | "I don't agree" is a plain secondary button, not a destructive one | usability | Manual | Manual: look-and-feel::TC-05-R3 | Planned |
| TC-05-S1 | An account created in S1 before the notice shipped is asked at its next sign-in | back-compat | API | rules-privacy-ack.spec.js::TC-05-S1 | Planned |
| TC-05-S2 | Before any version is published, every role goes straight on with no notice page | boundary | Unit | web/src/app/landing.test.js::TC-05-S2 | Planned |
| TC-05-S3 | Before any version is published, directory rows carry no privacy line | boundary | Unit | shared/domain/privacyStatus.test.js::TC-05-S3 | Planned |
| TC-05-S4 | An acknowledgement newer than the current pointer doesn't break the gate | back-compat | Unit | shared/domain/privacyGate.test.js::TC-05-S4 | Planned |
| TC-05-S5 | Every person record holds at most one acknowledgement with three keys | data integrity | API | privacy-integrity.spec.js::TC-05-S5 | Planned · *provisional* |
| TC-05-S6 | A load failure is reported to error monitoring | integration | Unit | web/src/features/privacy/gate-controller.test.js::TC-05-S6 | Planned |
| TC-05-S7 | Before any version is published, the account menu says the notice hasn't been published | boundary | Unit | shared/domain/privacyStatus.test.js::TC-05-S7 | Planned · one test with S8 |
| TC-05-S8 | Before any version is published, the sign-in page link says the same | boundary | Unit | shared/domain/privacyStatus.test.js::TC-05-S8 | Planned · one test with S7 |
| TC-05-S9 | "Privacy notice not published" is recorded in error monitoring once per day per project | integration | Manual (staging) | Manual (staging): error monitoring::TC-05-S9 | Planned · `exclusive` · two zones |
| TC-05-S10 | A failed read of the version pointer still blocks with the load error, unlike "nothing published" | negative | Unit | web/src/app/landing.test.js::TC-05-S10 | Planned |
| TC-05-S11 | With nothing published, an acknowledgement write is refused | security | API | rules-privacy-ack.spec.js::TC-05-S11 | Planned · *provisional* |
| TC-05-T1 | The button reads "Saving…" and is disabled while the save is in flight | usability | Unit | web/src/features/privacy/read-button-controller.test.js::TC-05-T1 | Planned |
| TC-05-T2 | Pressing the button stores an acknowledgement of version 1.1 | happy | Unit | shared/domain/privacyAck.test.js::TC-05-T2 | Planned · *provisional* |
| TC-05-T3 | After the save, the footer names version 1.1 and today, and the button is gone | happy | UI | privacy-notice-view.spec.js::TC-05-T3 | Planned · two zones |
| TC-05-T4 | Pressing the button twice quickly shows no error and settles on the read footer | concurrency | Unit | web/src/features/privacy/read-button-controller.test.js::TC-05-T4 | Planned |
| TC-05-T5 | After a reload the account menu view still shows version 1.1 as read | integration | Unit | shared/domain/privacyStatus.test.js::TC-05-T5 | Planned · two zones |
| TC-05-T6 | The button is reachable by keyboard, has a visible label and a 44 × 44 px target | usability | UI (mobile) | privacy-phone.spec.js::TC-05-T6 | Planned |
| TC-05-T7 | Pressing the button after a newer version was published while the view was open | stale reference | Unit | web/src/features/privacy/read-button-controller.test.js::TC-05-T7 | Planned · NG-2 part held |
| TC-05-T8 | After the save he stays on the notice view, and Back returns to where he came from | navigation | UI | privacy-notice-view.spec.js::TC-05-T8 | Planned · one test with P7 |
| TC-05-T9 | Two sessions pressing "I've read version 1.1" at once both settle with no error | concurrency | API | privacy-ack-race.spec.js::TC-05-T9 | Planned · one test with G3 |
| TC-05-X1 | 15 minutes trying to get past the gate without acknowledging | exploratory | Manual | Manual: exploratory charter::TC-05-X1 | Planned |
| TC-05-X2 | 10 minutes reading the notice the way a homeowner would | exploratory | Manual | Manual: exploratory charter::TC-05-X2 | Planned |

## TC-06 Activity log (REQ-006): planned for the real app

QE triaged this from [TC-06](TC-06-activity-log-v1.md) v1.1 on 2026-12-07. That plan was approved by the owner on 2026-12-07 against REQ-006 r5. It is the first triage of TC-06: v1 was never triaged. Like TC-01's to TC-04's rows, these target the **real app**, which doesn't exist yet: Firebase Auth, Firestore and Functions on the Emulator Suite, plus `hoa-portal-staging` for composite indexes. Development is on hold, so nothing is automated. Each row is:

- **Planned**;
- **Planned (S3)**: it runs once its S3 writer ships, and its S2 half is named;
- or **Blocked** on an open item: NG-4 (b), NG-4 (d), or REQ-014 decision 8.

**NG-n part held** marks a row where one named part waits; the rest of the row is automated now. *provisional* marks a row that rests on a detail SA-001 Final doesn't carry yet: Sol Arch's REQ-006 review (fields, helper path, indexes) or the `auditActors` design (G-8). `exclusive` rows assert a log-wide figure and run alone on a reset LOG-2300; at Unit the lane holds by construction. **two zones** rows run in Asia/Manila and UTC.

Reasons, the Unit list for Dev, the locator contract and the automation order are in TC-06's **QE triage** section. Unit files are Dev's, under `shared/domain/`, `functions/src/audit/`, `web/src/features/activity-log/`, `web/src/app/` and `tests/unit/`, with paths anticipated from SA-001 §9. API specs live in `tests/specs/api/`, staging specs in `tests/specs/staging/`, and UI specs in `tests/specs/ui/`.

| Layer | Cases | Share of automated | Blocked | Part held | Notes |
|---|---|---|---|---|---|
| Unit | 102 | 49% | 1 | 5 | 11 modules; 8 tagged `exclusive` |
| API | 75 (5 on staging) | 36% | 1 | 1 | 8 `exclusive`; R3 is the C-block, no new test |
| UI | 31 (5 `mobile`, 2 `exclusive`) | 15% (14.7% of live) | 1 | 2 | Within the 15% target (TD-004) |
| Journey | 1 | <1% | 0 | 0 | A20: submit → log shows the lot's sentence |
| Manual | 2 (1 staging) | — | 0 | 0 | X1, X2 charters |
| **Total** | **211** | | **3** | **8** | |

205 rows are runnable once the app exists, 4 of them only from S3 (H5, M6, M7, P7). 28 rows are *provisional* and 18 are `exclusive`. The retired J3 and M1 have no row.

**Gaps:** none. Every live case has one layer and a named test or manual run.

**Overlaps inside TC-06:** none across layers. Same-layer groups run as one test that reports every id (TC-06 finding 5):

- G7's table holds the rows E14, V1, G4, G5 and G6 (Unit);
- E6 and M5 are one type-mapping test (Unit);
- T6 is T1's before-state (API);
- J10 and U4 share one relot (API);
- R3 is the C-block.

**Cross-plan overlap candidates** (for QA to settle; no other file was edited). The rule QE proposes:

- the **writing feature's plan owns "this write produces this entry"**: its count, its fields, what it must not store, and its atomicity;
- **TC-06 owns how the log shows, filters, pages and protects entries**: sentences, types, the summary, rules on `auditLog`, `auditActors` and `lots`, and navigation.

Where both plans hold the same proof, the owner's test reports both ids and the other row becomes a cross-reference.

- **Writer owns; TC-06's row becomes a cross-reference:**
  - TC-06-A9, A35 with TC-04-S8 (one `invite.created` per household): TC-04;
  - TC-06-B1, S8 with TC-07-J4 and TC-07-E5 (a refused or failed save writes no entry): TC-07;
  - TC-06-S2 with TC-07-J1, TC-07-G3, TC-08-M1, TC-08-M4 (one entry per change; no per-bill entries): TC-07 and TC-08;
  - TC-06-S5 with TC-07-J7 (two fields in one save → two entries; TC-07 uses dues + account label, TC-06 payee + instructions): TC-07, if it takes the payee + instructions pair;
  - TC-06-S6 with TC-07's no-change save (REQ-007 G-5): TC-07;
  - TC-06-S9 with TC-07-G3 (two saves, one entry each): TC-07;
  - TC-06-B10 and B9 (publish half) with TC-05-H1 and TC-05-H7: TC-05;
  - TC-06-B9 (go-live half) with TC-08-L10: TC-08;
  - TC-06-B9 (`setRole` half) with TC-02-H3: TC-02;
  - TC-06-B11, B12 with TC-08-F12, TC-08-M1, TC-08-M2 (no entry until the run completes; one entry on resume): TC-08;
  - TC-06-B13 with TC-03-N6 (one import completion record): TC-03;
  - TC-06-B14 with TC-08-J25 (opening entry once): TC-08;
  - TC-06-H2, H4 with TC-10-B9 (submission stores the lot, no name, last four digits): TC-10;
  - TC-06-H3, H6 with TC-03-G3 and TC-03-N7 (household entries hold ids and field names only): TC-03;
  - TC-06-H5 with TC-12-D11 and TC-14-A18 (no reject or void reason): TC-12 and TC-14 (S3);
  - TC-06-H7 with TC-04-B7 (no removed person's name): TC-04;
  - TC-06-H8 with TC-07-J6 (instructions: field name only); TC-06-H9 with TC-07-J2 (payee values): TC-07;
  - TC-06-M6 with TC-16-A5, TC-16-G10, TC-16-H4 (announcement entries, ids only); TC-06-M7 with TC-16-P3 (a retried trigger writes one entry): TC-16 (S3).
- **TC-06 owns; the other plan's sentence or filter check becomes a cross-reference:**
  - TC-06-A20 (Journey) and the A34 sweep with TC-10-B9's sentence half. TC-10 should keep only the entry's fields;
  - TC-06-A13, A14, A16, A29, A30 with TC-07-J5's "read 'set up the payment QR code'";
  - TC-06-A17, A18, A31, A32, A37 with TC-08-M1, I6, I10, M3, L10 (the sentences);
  - TC-06-A21, A22, A36 with TC-12-C10, TC-12-D11, TC-14-A8 (the sentences);
  - TC-06-A23 with TC-05-H8 (the publish under Privacy);
  - TC-06-M2–M5 with TC-16-A15, G22, H14, A16 (announcement sentences and the Announcements filter).
- **Navigation into the log, one UI test reporting both ids:**
  - TC-06-P8 ≡ TC-07-P7 (the board's QR alert opens the log filtered to Settings): TC-06, with TC-11's alert-target cases as cross-references;
  - TC-06-P10 ≡ TC-14-A14 (void alert → Payments): TC-06.
- **Rules already in TC-02 or TC-03, at API:**
  - TC-06-D1 ≡ TC-02-B29, D2 ≡ TC-02-B32, D4 ⊂ TC-02-B39, D5 ⊃ TC-02-B6, D7 ≡ TC-02-B51, and C4's admin-create attempt ≡ TC-02-B17. TC-02 owns these rows already triaged; TC-06 keeps the `auditLog` rows TC-02 lacks: admin office read (D3), D6, D8, D9, C1–C3, C5–C7, D12–D14;
  - TC-06-D10, D11 with TC-03's `lots` rules matrix: TC-03 owns the matrix, and TC-06 keeps the board-read widening only;
  - TC-06-J10, U4, U5 with TC-03-G17 (relot keeps history, old `lots` key removed): TC-03 owns `lots`' content. TC-06 owns the suggestion and look-up behaviour;
  - TC-06-U3 with TC-03-C39 and TC-03-C42 (normalisation, Unit): TC-03 owns the normaliser, and TC-06 proves the log uses it.
- **Not an overlap but a conflict:** TC-06-D3 (admin office lists the log, REQ-006 decision 2) contradicts **TC-03-M17** (admin office refused household audit entries). QA has to settle it before either is automated (TC-06 finding 2).
- **J8** (staging S1 entries carry the helper shape) sweeps the environment, while TC-02-H3, TC-03-G3 and TC-04-S8 each check their own write. They complement each other, and both are kept.

**Smoke additions** (new rows, not TC-06 cases):

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| SMK-treasurer-activity-log | "Activity log" after Settings in the treasurer's menu opens with heading, sub-heading and a first page or the empty-log line | happy | UI | smoke.spec.js::SMK-treasurer-activity-log | Planned |
| SMK-admin-activity-log | The same for admin office staff | happy | UI | smoke.spec.js::SMK-admin-activity-log | Planned |
| SMK-board-activity-log | The board menu shows Dashboard, Collections, Activity log (Announcements before Activity log from S3); the log shows "View only. Board members can't change records." | happy | UI | smoke.spec.js::SMK-board-activity-log | Planned |
| SMK-owner-nav / SMK-guard-nav (extended) | No "Activity log" in the homeowner or guard menu | security | UI | smoke.spec.js::SMK-owner-nav, SMK-guard-nav | Planned |
| SMK-admin-nav (extended) | No "Recent activity" card on the staff dashboard | regression | UI | smoke.spec.js::SMK-admin-nav | Planned |

**Cases**

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-06-A1 | A role grant reads "Developer {name} made {staff} Treasurer (board request {ref})" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A1 | Planned · *provisional* |
| TC-06-A2 | A role removal reads "…removed the Treasurer role from {staff}" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A2 | Planned |
| TC-06-A3 | Adding a household reads "{staff} added Blk 8 Lot 3" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A3 | Planned |
| TC-06-A4 | Importing households reads "{staff} imported {n} households" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A4 | Planned |
| TC-06-A5 | Deactivating reads "{staff} deactivated Blk 7 Lot 1" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A5 | Planned |
| TC-06-A6 | A contact mobile edit reads "{staff} changed the contact mobile of Blk 4 Lot 12" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A6 | Planned |
| TC-06-A7 | Reactivating reads "{staff} reactivated Blk 7 Lot 1" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A7 | Planned |
| TC-06-A8 | An emailed invitation reads "{staff} invited Blk 2 Lot 7 by email" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A8 | Planned |
| TC-06-A9 | Printing slips for 20 households writes 20 entries, each "{staff} printed an invite slip for {lot}" | integration | API | api/audit-entries-writers.spec.js::TC-06-A9 | Planned |
| TC-06-A10 | Resending reads "{staff} replaced the invitation for Blk 2 Lot 7" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A10 | Planned |
| TC-06-A11 | Removing a person reads "{staff} removed a person from Blk 2 Lot 7" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A11 | Planned |
| TC-06-A12 | A person linking reads "A person linked their account to Blk 2 Lot 7" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A12 | Planned |
| TC-06-A13 | A dues change reads "{staff} changed monthly dues from ₱1,800.00 to ₱2,000.00" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A13 | Planned |
| TC-06-A14 | A payee name change reads "{staff} changed the payee name from "{old}" to "{new}"" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A14 | Planned |
| TC-06-A15 | An account label change reads "{staff} changed the account label from "{old}" to "{new}"" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A15 | Planned |
| TC-06-A16 | Replacing the QR code reads "{staff} replaced the payment QR code" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A16 | Planned |
| TC-06-A17 | A billing run reads "{staff} generated December 2026 billing: {N} bills, {total}" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A17 | Planned |
| TC-06-A18 | A late bill reads "{staff} billed Blk 6 Lot 4 for December 2026" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A18 | Planned |
| TC-06-A19 | Loading opening balances reads "{staff} loaded opening balances for {M} households" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A19 | Planned |
| TC-06-A20 | A homeowner's submission names the lot: "Blk 5 Lot 1 submitted ₱1,800.00 (ref ending 9554)" | integration | Journey | ui/activity-log.journey.spec.js::TC-06-A20 | Planned |
| TC-06-A21 | An approval reads "Carmela Cruz (Treasurer) approved ₱1,800.00 from Blk 5 Lot 1 (OR-00093)" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A21 | Planned |
| TC-06-A22 | A rejection reads "{staff} rejected ₱1,800.00 from Blk 5 Lot 1 (ref ending 9554)", without its reason | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A22 | Planned |
| TC-06-A23 | A privacy notice publish names the version and its kind | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A23 | Planned |
| TC-06-A24 | A single bill correction reads "{staff} corrected the December 2026 bill of Blk 5 Lot 1 by −₱200.00" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A24 | Planned |
| TC-06-A25 | An owner-name edit reads "{staff} changed the owner name of Blk 4 Lot 12" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A25 | Planned |
| TC-06-A26 | A relot reads "{staff} changed the lot number of Blk 4 Lot 12 to Blk 4 Lot 12-A" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A26 | Planned |
| TC-06-A27 | Contact email and phase edits name the field label only | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A27 | Planned |
| TC-06-A28 | Cancelling an invitation reads "{staff} cancelled the invitation for Blk 2 Lot 7" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A28 | Planned |
| TC-06-A29 | A payment instructions change reads "{staff} changed the payment instructions", with no instruction text | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A29 | Planned |
| TC-06-A30 | A first QR upload reads "{staff} set up the payment QR code" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A30 | Planned |
| TC-06-A31 | Starting at zero reads "{staff} started every household at ₱0.00 before December 2026" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A31 | Planned |
| TC-06-A32 | Switching billing on reads "Developer {name} switched billing on for this portal" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A32 | Planned |
| TC-06-A33 | A bulk bill correction reads "{staff} corrected 12 December 2026 bills by −₱200.00 each" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A33 | Planned |
| TC-06-A34 | No R1 code falls back to "made a change" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A34 | Planned |
| TC-06-A35 | Printing a slip for one household writes exactly one entry | boundary | API | api/audit-entries-writers.spec.js::TC-06-A35 | Planned |
| TC-06-A36 | A void reads "{staff} voided OR-00093 (₱1,800.00, Blk 5 Lot 1)" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A36 | Planned |
| TC-06-A37 | A skipped late bill reads "{staff} chose not to bill Blk 6 Lot 5 for December 2026" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-A37 | Planned |
| TC-06-B1 | A change that fails part-way leaves no entry | data integrity | API | api/audit-atomicity.spec.js::TC-06-B1 | Planned · *provisional* |
| TC-06-B2 | An entry the helper refuses stops the change it belongs to | data integrity | API | api/audit-atomicity.spec.js::TC-06-B2 | Planned · *provisional* |
| TC-06-B3 | The helper refuses an unknown action code | negative | Unit | functions/src/audit/audit-entry.test.js::TC-06-B3 | Planned · *provisional* |
| TC-06-B4 | The helper refuses a field not on its code's allow-list | security | Unit | functions/src/audit/audit-entry.test.js::TC-06-B4 | Planned · *provisional* |
| TC-06-B5 | The helper accepts every code each S1 and S2 function writes, with its listed fields | happy path | Unit | shared/domain/auditCatalogue.test.js::TC-06-B5 | Planned · *provisional* |
| TC-06-B6 | No code in the repo writes `auditLog` or `auditActors` except through the helper | security | Unit | tests/unit/source-checks.test.js::TC-06-B6 | Planned · *provisional* |
| TC-06-B7 | No S1 or S2 entry is written by a trigger; from S3 only the announcement trigger writes one | data integrity | Unit | tests/unit/source-checks.test.js::TC-06-B7 | Planned |
| TC-06-B8 | An entry's time is the server's time | data integrity | Unit | functions/src/audit/audit-entry.test.js::TC-06-B8 | Planned |
| TC-06-B9 | A developer script writes its entry and the `auditActors` upsert in the same batch as its change | data integrity | API | api/audit-scripts.spec.js::TC-06-B9 | Planned |
| TC-06-B10 | When the helper refuses a privacy publish, the notice pointer doesn't move | data integrity | API | api/audit-scripts.spec.js::TC-06-B10 | Planned |
| TC-06-B11 | A billing run that fails part-way leaves no `billing.run` entry | data integrity | API | api/audit-atomicity.spec.js::TC-06-B11 | Planned |
| TC-06-B12 | Resuming the run writes exactly one `billing.run` entry, in the step that completes it | data integrity | API | api/audit-atomicity.spec.js::TC-06-B12 | Planned |
| TC-06-B13 | An import writes `import.completed` once, only when the import completes | data integrity | API | api/audit-atomicity.spec.js::TC-06-B13 | Planned |
| TC-06-B14 | Opening balances write `billing.opening` once, only when the load completes | data integrity | API | api/audit-atomicity.spec.js::TC-06-B14 | Planned |
| TC-06-C1 | The treasurer cannot create an entry from the browser | security | API | api/rules-audit-log.spec.js::TC-06-C1 | Planned |
| TC-06-C2 | The treasurer cannot update an entry | security | API | api/rules-audit-log.spec.js::TC-06-C2 | Planned |
| TC-06-C3 | The treasurer cannot delete an entry | security | API | api/rules-audit-log.spec.js::TC-06-C3 | Planned |
| TC-06-C4 | Board, admin office, guard and homeowner cannot create, update or delete an entry | security | API | api/rules-audit-log.spec.js::TC-06-C4 | Planned |
| TC-06-C5 | A signed-out visitor cannot write or read the log | security | API | api/rules-audit-log.spec.js::TC-06-C5 | Planned |
| TC-06-C6 | A batch that hides an entry write among allowed writes is refused | security | API | api/rules-audit-log.spec.js::TC-06-C6 | Planned |
| TC-06-C7 | No signed-in account can create, update or delete an `auditActors` document | security | API | api/rules-audit-log.spec.js::TC-06-C7 | Planned · *provisional* |
| TC-06-D1 | The treasurer can list the log | security | API | api/rules-audit-log.spec.js::TC-06-D1 | Planned |
| TC-06-D2 | The board can list the log | security | API | api/rules-audit-log.spec.js::TC-06-D2 | Planned |
| TC-06-D3 | The admin office can list the log | security | API | api/rules-audit-log.spec.js::TC-06-D3 | Planned · board question part held (admin office sees payment entries) · conflicts with TC-03-M17 (finding 2) |
| TC-06-D4 | The guard cannot read the log | security | API | api/rules-audit-log.spec.js::TC-06-D4 | Planned |
| TC-06-D5 | A homeowner cannot read any entry, including one about her own lot | security | API | api/rules-audit-log.spec.js::TC-06-D5 | Planned |
| TC-06-D6 | A removed treasurer whose token is still valid cannot read the log | security | API | api/rules-audit-log.spec.js::TC-06-D6 | Planned |
| TC-06-D7 | A hand-set claim without a staff document cannot read the log | security | API | api/rules-audit-log.spec.js::TC-06-D7 | Planned |
| TC-06-D8 | A staff document whose role differs from the claim is refused | security | API | api/rules-audit-log.spec.js::TC-06-D8 | Planned |
| TC-06-D9 | A no-role, no-household account cannot read the log | security | API | api/rules-audit-log.spec.js::TC-06-D9 | Planned |
| TC-06-D10 | The board can read `lots` | security | API | api/rules-audit-log.spec.js::TC-06-D10 | Planned |
| TC-06-D11 | The guard and a homeowner cannot read `lots` | security | API | api/rules-audit-log.spec.js::TC-06-D11 | Planned |
| TC-06-D12 | Treasurer, board and admin office can read `auditActors` | security | API | api/rules-audit-log.spec.js::TC-06-D12 | Planned · *provisional* |
| TC-06-D13 | Homeowner, guard, removed treasurer and claim-only accounts cannot read `auditActors` | security | API | api/rules-audit-log.spec.js::TC-06-D13 | Planned · *provisional* |
| TC-06-D14 | A staff document whose role differs from the claim cannot read `auditActors` | security | API | api/rules-audit-log.spec.js::TC-06-D14 | Planned |
| TC-06-E1 | Filtering by lot shows only that lot's entries, newest first | happy path | API (`exclusive`) | api/audit-log-queries.exclusive.spec.js::TC-06-E1 | Planned |
| TC-06-E2 | The lot filter summary reads "Blk 5 Lot 1 · 14 entries" | ui/ux | UI (`exclusive`) | ui/activity-log-counts.exclusive.spec.js::TC-06-E2 | Planned |
| TC-06-E3 | The entry count includes a new entry after reapplying the filter | integration | Unit (`exclusive`) | web/src/features/activity-log/log-controller.test.js::TC-06-E3 | Planned |
| TC-06-E4 | A lot with one entry reads "Blk 8 Lot 2 · 1 entry" | boundary | Unit | web/src/features/activity-log/view-state.test.js::TC-06-E4 | Planned |
| TC-06-E5 | Type "Settings" with Dec 1–Dec 31, 2026 shows only December's settings changes | happy path | API | api/audit-log-queries.spec.js::TC-06-E5 | Planned |
| TC-06-E6 | Each type option returns only its own entries | happy path | Unit | shared/domain/auditCatalogue.test.js::TC-06-E6 | Planned |
| TC-06-E7 | Lot and type together | happy path | API | api/audit-log-queries.spec.js::TC-06-E7 | Planned |
| TC-06-E8 | Person "Paolo Aquino" with Dec 3–Dec 3 shows his 6 entries, newest first | happy path | API (`exclusive`) | api/audit-log-queries.exclusive.spec.js::TC-06-E8 | Planned |
| TC-06-E9 | The Person list offers people who have made an entry, never homeowners | security | Unit | web/src/features/activity-log/person-options.test.js::TC-06-E9 | Planned · *provisional* |
| TC-06-E10 | Person with Type, and Person with Lot, return the matching entries | happy path | API (staging) (`exclusive`) | staging/audit-indexes.staging.spec.js::TC-06-E10 | Planned |
| TC-06-E11 | The lot search offers matching lots as the person types, without reloading on each key | usability | Unit | web/src/features/activity-log/lot-search.test.js::TC-06-E11 | Planned |
| TC-06-E12 | "From" after "To" shows "The From date is after the To date." under To and leaves the list unchanged | negative | Unit (`exclusive`) | web/src/features/activity-log/log-controller.test.js::TC-06-E12 | Planned |
| TC-06-E13 | "Clear filters" returns to the full newest-first log | happy path | Unit | web/src/features/activity-log/log-controller.test.js::TC-06-E13 | Planned |
| TC-06-E14 | Only "From" set shows entries from that Manila day to now | boundary | Unit | shared/domain/dates.test.js::TC-06-E14 | Planned · two zones |
| TC-06-E15 | With no lot, the summary reads "3 entries" | ui/ux | Unit (`exclusive`) | web/src/features/activity-log/view-state.test.js::TC-06-E15 | Planned |
| TC-06-E16 | With no lot and one match, the summary reads "1 entry" | boundary | Unit (`exclusive`) | web/src/features/activity-log/view-state.test.js::TC-06-E16 | Planned |
| TC-06-E17 | Person, Type and Lot together with dates return the matching entries | happy path | API (staging) (`exclusive`) | staging/audit-indexes.staging.spec.js::TC-06-E17 | Planned |
| TC-06-E18 | Person, Type and Lot together without dates return the matching entries | happy path | API (staging) (`exclusive`) | staging/audit-indexes.staging.spec.js::TC-06-E18 | Planned |
| TC-06-E19 | `firestore.indexes.json` holds the 7 composite indexes and no exemption turns off (`at` desc) | integration | Unit | web/src/features/activity-log/query-builder.test.js::TC-06-E19 | Planned · *provisional* |
| TC-06-E20 | Every query the filter builder can produce has a matching index entry | integration | Unit | web/src/features/activity-log/query-builder.test.js::TC-06-E20 | Planned · *provisional* |
| TC-06-E21 | All 8 Person/Type/Lot combinations run on staging, with and without dates and with `count()` | integration | API (staging) | staging/audit-indexes.staging.spec.js::TC-06-E21 | Planned · *provisional* |
| TC-06-F1 | The first page shows 50 entries | happy path | Unit | web/src/features/activity-log/log-controller.test.js::TC-06-F1 | Planned |
| TC-06-F2 | "Show older entries" adds the next 50 below and keeps the first 50 in place | happy path | UI | ui/activity-log.spec.js::TC-06-F2 | Planned |
| TC-06-F3 | Paging to the end shows every entry exactly once | data integrity | API (`exclusive`) | api/audit-log-queries.exclusive.spec.js::TC-06-F3 | Planned |
| TC-06-F4 | Exactly 50, 51 and 0 entries | boundary | Unit | web/src/features/activity-log/log-controller.test.js::TC-06-F4 | Planned · 50-entry button part held (Dev to confirm) |
| TC-06-F5 | A new entry written while reading doesn't duplicate or drop older entries | concurrency | API | api/audit-log-queries.spec.js::TC-06-F5 | Planned |
| TC-06-F6 | "Show older entries" reads "Loading…" and is disabled while in flight | ui/ux | Unit | web/src/features/activity-log/log-controller.test.js::TC-06-F6 | Planned |
| TC-06-F7 | Paging keeps the filters | happy path | Unit | web/src/features/activity-log/query-builder.test.js::TC-06-F7 | Planned |
| TC-06-G1 | An entry written at 9:14 AM Manila shows "Dec 3, 2026 · 9:14 AM" | boundary | Unit | shared/domain/dates.test.js::TC-06-G1 | Planned · two zones |
| TC-06-G2 | An entry at 11:58 PM Manila on Nov 30 shows that date on a laptop in another zone | boundary | Unit | shared/domain/dates.test.js::TC-06-G2 | Planned · two zones |
| TC-06-G3 | 12:00 AM and 12:xx PM show correctly | boundary | Unit | shared/domain/dates.test.js::TC-06-G3 | Planned · two zones |
| TC-06-G4 | A December range includes Dec 1 00:00:00 and Dec 31 23:59:59 Manila, and nothing either side | boundary | Unit | shared/domain/dates.test.js::TC-06-G4 | Planned · two zones |
| TC-06-G5 | A single-day range includes the whole Manila day | boundary | Unit | shared/domain/dates.test.js::TC-06-G5 | Planned · two zones |
| TC-06-G6 | A range across year end | boundary | Unit | shared/domain/dates.test.js::TC-06-G6 | Planned · two zones |
| TC-06-G7 | The Manila day-range rule turns From, To and today into the right instants | boundary | Unit | shared/domain/dates.test.js::TC-06-G7 | Planned · two zones |
| TC-06-H1 | An entry about Blk 5 Lot 1 shows the lot and never the owner's name, email or mobile | security | UI | ui/activity-log.spec.js::TC-06-H1 | Planned |
| TC-06-H2 | The homeowner's own action stores no name | security | API | api/audit-privacy.spec.js::TC-06-H2 | Planned · *provisional* |
| TC-06-H3 | A contact edit stores the field name and neither number | security | API | api/audit-privacy.spec.js::TC-06-H3 | Planned · *provisional* |
| TC-06-H4 | A payment entry stores and shows only the last 4 digits of the reference | security | API | api/audit-privacy.spec.js::TC-06-H4 | Planned · *provisional* |
| TC-06-H5 | A rejection or void reason is not copied into the log | security | API | api/audit-privacy.spec.js::TC-06-H5 | Planned (S3): Live REQ-012 / REQ-014 writers; S2 half is B4 |
| TC-06-H6 | An owner-name edit doesn't copy the old or new name | security | API | api/audit-privacy.spec.js::TC-06-H6 | Planned |
| TC-06-H7 | A removed person's name is not in the removal entry | security | API | api/audit-privacy.spec.js::TC-06-H7 | Planned |
| TC-06-H8 | A payment instructions change stores the field name and none of the text | security | API | api/audit-privacy.spec.js::TC-06-H8 | Planned |
| TC-06-H9 | A payee or account label change stores the old and new values | data integrity | API | api/audit-privacy.spec.js::TC-06-H9 | Planned |
| TC-06-J1 | An entry with an unknown code reads "{actor} made a change ({code})" | back-compat | Unit | web/src/features/activity-log/sentence.test.js::TC-06-J1 | Planned |
| TC-06-J2 | An unknown code doesn't stop the other entries showing | back-compat | UI | ui/activity-log.spec.js::TC-06-J2 | Planned |
| TC-06-J4 | A staff member's later rename doesn't rewrite old entries | stale reference | API | api/audit-stale-refs.spec.js::TC-06-J4 | Planned |
| TC-06-J5 | A staff member's later role change doesn't rewrite old entries | stale reference | API | api/audit-stale-refs.spec.js::TC-06-J5 | Planned |
| TC-06-J6 | Picking a relotted household's new label shows the entries from before and after, each with its own label | stale reference | API | api/audit-log-queries.spec.js::TC-06-J6 | Planned |
| TC-06-J7 | An amount of ₱0.00 shows as ₱0.00, and a null amount shows no amount | boundary | Unit | web/src/features/activity-log/sentence.test.js::TC-06-J7 | Planned |
| TC-06-J8 | Entries written by S1 functions already carry the helper's shape | back-compat | API (staging) (`exclusive`) | staging/audit-shape.staging.spec.js::TC-06-J8 | Planned · *provisional* |
| TC-06-J9 | The summary after a relot uses the current label | stale reference | Unit | web/src/features/activity-log/view-state.test.js::TC-06-J9 | Planned |
| TC-06-J10 | A relot does not create a second household in the lot filter | stale reference | API | api/audit-stale-refs.spec.js::TC-06-J10 | Planned |
| TC-06-K1 | An empty log reads "No activity yet. Changes to money and records will appear here." | ui/ux | Unit | web/src/features/activity-log/view-state.test.js::TC-06-K1 | Planned |
| TC-06-K2 | Loading shows skeleton rows | ui/ux | Unit | web/src/features/activity-log/view-state.test.js::TC-06-K2 | Planned |
| TC-06-K3 | A lot with no entries in a date range reads "No activity for Blk 9 Lot 3 in this period." with "Clear filters" | negative | Unit | web/src/features/activity-log/view-state.test.js::TC-06-K3 | Planned |
| TC-06-K4 | A load failure shows the error with "Try again" | negative | UI | ui/activity-log.spec.js::TC-06-K4 | Planned |
| TC-06-K5 | The filters picked are kept after a load failure and "Try again" | usability | Unit | web/src/features/activity-log/log-controller.test.js::TC-06-K5 | Planned |
| TC-06-K6 | Empty results without a lot read "No activity matches these filters." | boundary | Unit (`exclusive`) | web/src/features/activity-log/view-state.test.js::TC-06-K6 | Planned |
| TC-06-K7 | A lot with no entries and no dates reads "No activity for Blk 9 Lot 3 yet." | negative | Unit | web/src/features/activity-log/view-state.test.js::TC-06-K7 | Planned |
| TC-06-K8 | An empty filter is not shown as the empty log, and the empty log is not shown as an empty filter | boundary | Unit | web/src/features/activity-log/view-state.test.js::TC-06-K8 | Planned |
| TC-06-P1 | "Activity log" sits after Settings in the treasurer's and admin office's menu | navigation | UI | ui/activity-log-nav.spec.js::TC-06-P1 | Planned |
| TC-06-P2 | The board's menu shows Dashboard, Collections and Activity log, in that order | navigation | UI | ui/activity-log-nav.spec.js::TC-06-P2 | Planned |
| TC-06-P3 | Homeowner and guard menus don't show "Activity log" | navigation | Unit | web/src/app/menu.test.js::TC-06-P3 | Planned |
| TC-06-P4 | A homeowner opening the log's address sees the no-access page | navigation | UI | ui/activity-log-nav.spec.js::TC-06-P4 | Planned |
| TC-06-P5 | A guard opening the log's address sees the no-access page | navigation | UI | ui/activity-log-nav.spec.js::TC-06-P5 | Planned |
| TC-06-P6 | Reloading the log clears the filters | navigation | UI | ui/activity-log-nav.spec.js::TC-06-P6 | Planned |
| TC-06-P7 | An important announcement pop-up doesn't block the log | navigation | UI | ui/activity-log-nav.spec.js::TC-06-P7 | Planned (S3): REQ-017 pop-up |
| TC-06-P8 | The board's QR alert opens the Activity log filtered to Settings | navigation | UI | ui/activity-log-nav.spec.js::TC-06-P8 | Planned · NG-3 part held (in-memory hand-over) |
| TC-06-P10 | The board's void alert opens the Activity log filtered to Payments | navigation | UI | ui/activity-log-nav.spec.js::TC-06-P10 | Blocked: REQ-014 decision 8 (board void alerts) · S3 writer · NG-3 part held |
| TC-06-P9 | The admin office and treasurer reach the log by address; the board's log has no route into Settings | navigation | Unit | web/src/app/menu.test.js::TC-06-P9 | Planned |
| TC-06-Q1 | At 375 px each entry is one readable sentence with no table or horizontal scroll | responsive | UI (mobile) | ui/activity-log-phone.spec.js::TC-06-Q1 | Planned |
| TC-06-Q2 | On a phone the filters collapse behind a "Filter" button that opens a panel | responsive | UI (mobile) | ui/activity-log-phone.spec.js::TC-06-Q2 | Planned |
| TC-06-Q3 | Every filter has a visible label | usability | UI | ui/activity-log.spec.js::TC-06-Q3 | Planned |
| TC-06-Q4 | Closing the phone filter panel by backdrop or Escape | usability | UI (mobile) | ui/activity-log-phone.spec.js::TC-06-Q4 | Planned |
| TC-06-Q5 | After "Show older entries", focus is on the first new entry | usability | UI | ui/activity-log.spec.js::TC-06-Q5 | Planned |
| TC-06-Q6 | Keyboard alone can filter, page and clear | usability | UI | ui/activity-log.spec.js::TC-06-Q6 | Planned |
| TC-06-Q7 | The error and empty states are announced | usability | UI | ui/activity-log.spec.js::TC-06-Q7 | Planned |
| TC-06-Q8 | Contrast is at least 4.5:1 | ui/ux | UI | ui/activity-log.spec.js::TC-06-Q8 | Planned |
| TC-06-Q9 | No entry has an edit or delete control, for any role | ui/ux | UI | ui/activity-log.spec.js::TC-06-Q9 | Planned |
| TC-06-Q10 | The From-after-To message is tied to the To field and announced | usability | UI | ui/activity-log.spec.js::TC-06-Q10 | Planned |
| TC-06-Q11 | "{lot} isn't in the directory." is tied to the Lot box and keeps the typed text | usability | UI | ui/activity-log.spec.js::TC-06-Q11 | Planned |
| TC-06-Q12 | Lot suggestions work as an accessible list with keyboard and 24 px targets | usability | UI (mobile) | ui/activity-log-phone.spec.js::TC-06-Q12 | Planned |
| TC-06-Q13 | A typed date after today shows "Pick a date up to today." and is announced | usability | UI | ui/activity-log.spec.js::TC-06-Q13 | Planned · two zones |
| TC-06-Q14 | A long Person list stays usable on a phone | usability | UI (mobile) | ui/activity-log-phone.spec.js::TC-06-Q14 | Planned |
| TC-06-R1 | "Activity log" everywhere, never "audit trail" | ui/ux | Unit | web/src/app/menu.test.js::TC-06-R1 | Planned |
| TC-06-R2 | Lot, money, date and staff formats match the rest of the app | ui/ux | Unit | web/src/features/activity-log/sentence.test.js::TC-06-R2 | Planned |
| TC-06-R3 | The sub-heading's "can't be edited or deleted" is true for every app role | ui/ux | API | api/rules-audit-log.spec.js::TC-06-R3 | Covered by C1–C6: no new test · Planned |
| TC-06-R4 | The board sees "View only. Board members can't change records." | ui/ux | Unit | web/src/features/activity-log/view-state.test.js::TC-06-R4 | Planned |
| TC-06-R5 | The staff dashboard has no "Recent activity" card in R1 | ui/ux | Unit | web/src/app/menu.test.js::TC-06-R5 | Planned |
| TC-06-R6 | The Type options read "All · Payments · Billing · Households · Invitations · Roles · Settings · Privacy · Announcements", in that order | ui/ux | Unit | shared/domain/auditCatalogue.test.js::TC-06-R6 | Planned |
| TC-06-S1 | No entry written in the S1 and S2 runs holds a fixture homeowner's name, email or phone | data integrity | API (`exclusive`) | api/audit-sweep.exclusive.spec.js::TC-06-S1 | Planned |
| TC-06-S2 | Each change writes exactly one entry | data integrity | API | api/audit-entries-writers.spec.js::TC-06-S2 | Planned |
| TC-06-S3 | Every entry carries `type`, `targetType`, `actorRole` and `at` | data integrity | Unit | functions/src/audit/audit-entry.test.js::TC-06-S3 | Planned · NG-5 part held (announcement `targetType`) · *provisional* |
| TC-06-S4 | A page read costs about 50 document reads | integration | Unit | web/src/features/activity-log/query-builder.test.js::TC-06-S4 | Planned |
| TC-06-S5 | One save of the payee name and the instructions writes exactly two entries | data integrity | API | api/audit-entries-writers.spec.js::TC-06-S5 | Planned |
| TC-06-S6 | A save with nothing changed writes no entry | data integrity | API | api/audit-entries-writers.spec.js::TC-06-S6 | Planned |
| TC-06-S7 | A staff entry and its `auditActors` upsert succeed or fail together | data integrity | API | api/audit-atomicity.spec.js::TC-06-S7 | Planned · *provisional* |
| TC-06-S8 | When the second of two settings entries is refused, nothing from the save lands | data integrity | API | api/audit-atomicity.spec.js::TC-06-S8 | Planned |
| TC-06-S9 | Two saves at once still write exactly one entry per change | concurrency | API | api/audit-entries-writers.spec.js::TC-06-S9 | Planned |
| TC-06-M2 | A posted announcement reads "{staff} posted an announcement" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-M2 | Planned · NG-4 part held (role in brackets) |
| TC-06-M3 | An edited announcement reads "{staff} edited an announcement" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-M3 | Planned · NG-4 part held (role in brackets) |
| TC-06-M4 | A deleted announcement reads "{staff} deleted an announcement" | integration | Unit | web/src/features/activity-log/sentence.test.js::TC-06-M4 | Planned · NG-4 part held (role in brackets; who deleted) |
| TC-06-M5 | Type "Announcements" shows only announcement entries | happy path | Unit (`exclusive`) | shared/domain/auditCatalogue.test.js::TC-06-M5 | Planned |
| TC-06-M6 | An announcement entry carries no title or message text | security | API | api/audit-announcements.spec.js::TC-06-M6 | Planned (S3): Live REQ-016 trigger; S2 half is B4 |
| TC-06-M7 | A repeated trigger delivery writes no second entry | data integrity | API | api/audit-announcements.spec.js::TC-06-M7 | Planned (S3): REQ-016 trigger replay |
| TC-06-M8 | An announcement entry is a sentence, not a link | ui/ux | Unit | web/src/features/activity-log/view-state.test.js::TC-06-M8 | Blocked: NG-4 (b), whether an announcement entry is a link |
| TC-06-M9 | Type "Announcements" before any announcement exists reads "No activity matches these filters." | boundary | Unit (`exclusive`) | web/src/features/activity-log/view-state.test.js::TC-06-M9 | Planned |
| TC-06-T1 | A staff member's first entry adds them to the Person list | integration | API | api/audit-actors.spec.js::TC-06-T1 | Planned · *provisional* |
| TC-06-T2 | A homeowner action adds nobody to the Person list | security | API | api/audit-actors.spec.js::TC-06-T2 | Planned · *provisional* |
| TC-06-T3 | A former staff member can still be picked, and shows their 6 entries | stale reference | API | api/audit-actors.spec.js::TC-06-T3 | Planned · *provisional* |
| TC-06-T4 | The developer is offered as "Developer {name}" | integration | API | api/audit-actors.spec.js::TC-06-T4 | Planned · *provisional* (`auditActors`; developer `actorUid`, Uncertain — design) |
| TC-06-T5 | After a rename, the Person list shows the new name and the filter still returns the old-name entries | stale reference | API | api/audit-actors.spec.js::TC-06-T5 | Planned · *provisional* |
| TC-06-T6 | A staff member who never made an entry is not offered | boundary | API | api/audit-actors.spec.js::TC-06-T6 | Planned · *provisional* |
| TC-06-T7 | On an empty log the Person filter has no people and doesn't break the page | boundary | Unit | web/src/features/activity-log/person-options.test.js::TC-06-T7 | Planned |
| TC-06-T8 | A staff member whose only entries are announcements is offered (S3) | integration | API | api/audit-actors.spec.js::TC-06-T8 | Blocked: NG-4 (d), whether trigger entries update `auditActors` · *provisional* |
| TC-06-U1 | The board typing "Blk 5" is offered lots starting "Blk 5", with no owner names | security | API | api/lot-lookup-board.spec.js::TC-06-U1 | Planned |
| TC-06-U2 | Typing a lot that isn't in the directory shows "Blk 99 Lot 1 isn't in the directory." and applies nothing | negative | Unit | web/src/features/activity-log/lot-search.test.js::TC-06-U2 | Planned |
| TC-06-U3 | A typed lot is normalised before it is looked up | boundary | Unit (`exclusive`) | web/src/features/activity-log/lot-search.test.js::TC-06-U3 | Planned |
| TC-06-U4 | A relotted lot's old label, typed, is not in the directory | negative | API | api/audit-stale-refs.spec.js::TC-06-U4 | Planned |
| TC-06-U5 | A deactivated household's lot is still offered and still filters | boundary | API | api/audit-stale-refs.spec.js::TC-06-U5 | Planned |
| TC-06-U6 | The board's lot look-ups read only `lots` | security | API | api/lot-lookup-board.spec.js::TC-06-U6 | Planned |
| TC-06-V1 | Only "To" set shows entries up to the end of that Manila day | boundary | Unit | shared/domain/dates.test.js::TC-06-V1 | Planned · two zones |
| TC-06-V2 | Neither date picker offers a day after today in Manila | boundary | Unit | shared/domain/dates.test.js::TC-06-V2 | Planned · two zones |
| TC-06-V3 | A typed date after today is refused with "Pick a date up to today." and the list doesn't change | negative | Unit | web/src/features/activity-log/log-controller.test.js::TC-06-V3 | Planned · two zones |
| TC-06-V4 | Just after Manila midnight, today is the Manila date, not the UTC one | boundary | Unit | shared/domain/dates.test.js::TC-06-V4 | Planned · two zones |
| TC-06-V5 | Clearing one date of a valid range keeps the other end | usability | Unit | web/src/features/activity-log/log-controller.test.js::TC-06-V5 | Planned |
| TC-06-W1 | Filters are kept after visiting another page and coming back | navigation | UI (`exclusive`) | ui/activity-log-counts.exclusive.spec.js::TC-06-W1 | Planned |
| TC-06-W2 | Every filter type is kept across the visit, not only the lot | navigation | Unit | web/src/features/activity-log/log-controller.test.js::TC-06-W2 | Planned |
| TC-06-W3 | The page address never contains a lot, a household id or a person | security | UI | ui/activity-log-nav.spec.js::TC-06-W3 | Planned · NG-3 part held (Type in the address) |
| TC-06-W4 | Browser Back leaves the page instead of stepping through filter changes | navigation | UI | ui/activity-log-nav.spec.js::TC-06-W4 | Planned |
| TC-06-W5 | Sign-out resets all page state, so nothing is carried to the next staff member | security | UI | ui/activity-log-nav.spec.js::TC-06-W5 | Planned · asserts the recommended NG-6 answer |
| TC-06-W6 | The open list doesn't change when another treasurer acts | concurrency | Unit | web/src/features/activity-log/log-controller.test.js::TC-06-W6 | Planned |
| TC-06-W7 | The new entry shows after a reload | integration | Unit | web/src/features/activity-log/log-controller.test.js::TC-06-W7 | Planned |
| TC-06-W8 | The new entry shows after changing a filter | integration | Unit | web/src/features/activity-log/log-controller.test.js::TC-06-W8 | Planned |
| TC-06-W9 | The new entry shows after "Try again" | integration | Unit | web/src/features/activity-log/log-controller.test.js::TC-06-W9 | Planned |
| TC-06-W10 | The page holds no live listener on the log | integration | Unit | tests/unit/source-checks.test.js::TC-06-W10 | Planned |
| TC-06-X1 | 20 minutes settling a dispute from the log on a phone | exploratory | Manual | Manual: exploratory charter::TC-06-X1 | Planned |
| TC-06-X2 | 15 minutes looking for personal data in entries | exploratory | Manual (staging) | Manual: exploratory charter::TC-06-X2 | Planned |

## TC-07 Dues and payment settings (REQ-007): planned for the real app

Triaged by QE from [TC-07](TC-07-dues-and-payment-settings-v1.md) v1.1 (owner-approved 2026-12-07, REQ-007 r5) on 2026-12-07. Like TC-01's and TC-04's rows, these target the **real app** (Firebase Auth, Firestore, Functions and Storage on the Emulator Suite), which doesn't exist yet. Development is on hold, so nothing is automated. Each row is:

- **Planned**;
- or **Blocked** on an open item: the QR Ph tag-59 spike (D5, X2) or REQ-017's announcement pop-up (P6).

**NG-n part held** marks a row where one named part waits on a new BA gap (NG-1, NG-2, NG-3, NG-6, NG-7); the rest of the row is automated now. *provisional* marks a row that rests on Sol Arch's REQ-007 shape (`config/payment` written by callables, `config/payment-qr/{uploadId}`, the signature check, the `config/settings` closed key list), which SA-001 Final doesn't carry yet. `exclusive` marks a row that asserts an app-wide figure in `config/payment` or the officer roster. QR alerts are asserted as `notifications` documents, and every QR image is a generated test payload.

Reasons, the Unit list for Dev, the locator contract and the automation order are in TC-07's **QE triage** section. Unit files are Dev's, under `shared/domain/`, `web/src/features/settings/`, `web/src/features/dues/`, `web/src/app/` and `functions/src/jobs/` (paths anticipated from SA-001 §9). API specs live in `tests/specs/api/` and UI specs in `tests/specs/ui/`.

| Layer | Cases | Share of automated | Blocked | NG part held | Provisional |
|---|---|---|---|---|---|
| Unit | 90 (1 `exclusive`) | 44.8% | 1 | 4 | 4 |
| API | 79 (4 `exclusive`) | 39.3% | 0 | 2 | 45 |
| UI | 31 (3 `mobile`, 3 `exclusive`) | 15.4% | 1 | 1 | 0 |
| Journey | 1 | 0.5% | 0 | 0 | 0 |
| Manual | 5 (3 staging) | — | 1 | 0 | 0 |
| **Total** | **206** | | **3** | **7** | **49** |

203 rows are runnable once the app exists, 7 of them with an NG part held. UI is 31 of 206 live rows (15.0%), at the TD-004 line. B26, M2 and M5 were retired in v1.1 and have no rows.

**Gaps:** none. Every case has a layer and a named test or manual run.

**Overlaps:**

- **Inside TC-07, at the same layer:**
  - A9 and A10 run in F7's test (Unit);
  - G5 runs in G9's test (API);
  - K4 runs in K3's test (Unit);
  - Q8 runs in G7's test (Unit).

  Each runs as one test reporting every id (TC-07 finding 4).
- **The shared `parsePesos()` table, owned by TC-07:** PP-1 to PP-12 are one table test in `shared/domain/money.test.js`. TC-08-J19 (opening balances) and TC-10-D8, D10, D12, D13 and D14 (payment amount) should reference these rows and keep only their own screen message, so the parser is tested once. Rows they need that the table lacks (PP-13 `1800,50`, PP-14 `₱ 1,800.00`, PP-11b the opening-balance minus sign) are TC-07 finding 3.
- **With TC-09 (homeowner sub-heading), both at Unit:** TC-07-A7 with TC-09-K7, TC-07-A15 with TC-09-K6, and TC-07-A20 with TC-09-K8 test the same `duesSubheading` function. Proposed owner: **TC-09**, because the sub-heading is REQ-009's screen. Each pair runs as one test reporting both ids. TC-07-A16 (saved rate equal to the latest bill) stays TC-07's.
- **With TC-06 (activity log):**
  - TC-07-J6 with TC-06-H8 (instructions stored by field name only, both API). Proposed owner: **TC-07**, the writer; TC-06-H8 becomes a cross-reference;
  - TC-07-J7 with TC-06-S5 (one entry per changed field). The fields differ, so keep both;
  - the log sentences in TC-07-J2, J3 and J5 are TC-06-A14, A16 and A30's. TC-07 asserts only the stored entry;
  - TC-07-C8's activity-log half (markup shown as text) belongs with TC-06's display cases, if TC-06 has one.
- **With TC-04 (invitation expiry on `config/settings`, already triaged):**
  - TC-07-M13 with TC-04-V10 (board, guard and homeowner refused the expiry key; both API). Proposed owner: **TC-04**; TC-07-M13 runs in TC-04-V10's test, reporting both ids;
  - TC-07-M12 with TC-04-M18 (the treasurer may change expiry; both API). Proposed owner: **TC-04** for the treasurer half; TC-07-M12 keeps the admin-office positive control for M7's closed key list;
  - TC-07-M7 (dues and QR keys refused in `config/settings`) has no TC-04 counterpart and stays TC-07's.
- **With TC-10 (payment form), both UI:** TC-07-F1 with TC-10-A8 (no QR set up: the form is hidden and the office message shows). Proposed owner: **TC-07** (REQ-007's acceptance scenario). TC-10-A8 runs in F1's test, reporting both ids.
- **With TC-08 (billing):**
  - TC-07-S1's billing-card line is TC-08-A5's;
  - TC-07-A3 (preview uses the new rate, API) sits beside TC-08-B1 (preview states the rate, screen). Different layers, different contracts: no overlap;
  - TC-07-A6 (billing card refreshes after a save) sits beside TC-08-A2 (ready card shows the rate). Same layer, but A6 is about the refresh, so keep both.
- **With TC-11 (notifications), both API:**
  - TC-07-E1 and E6 with TC-11-C7 ("QR code replaced" recipients and route). Proposed owner: **TC-07** for the stored alert, its text and route code. TC-11-C7 keeps only what pressing it does;
  - TC-07-E10 and E15 with TC-11-D6 (a removed staff member gets nothing). TC-07 keeps E15 (the roster rule); E10 runs in TC-11-D6's test if TC-11 places it at API.
- **With TC-02 (rules matrix):** no existing `config/payment` or Storage `config/payment-qr/` rows. TC-07's M1, M8, M9, M10 and H-block are the new rows TC-07's regression lens asks for; TC-02 should cross-reference them, not repeat them.

**Smoke additions** (new rows, not TC-07 cases; the plan's smoke items 1–3). Read-only: "Save settings" and "Use this QR code" are never pressed.

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| SMK-treasurer-dues-settings | Settings shows the "Dues and payment" and "Payment QR code" cards for the treasurer, with fields and buttons and no page error | happy | UI | smoke.spec.js::SMK-treasurer-dues-settings | Planned |
| SMK-admin-dues-settings-readonly | The same cards render read-only for the admin office with "Only the treasurer can change dues and payment settings." | happy | UI | smoke.spec.js::SMK-admin-dues-settings-readonly | Planned |
| SMK-owner-pay-card | The homeowner's Dues & Payments shows the QR with "SCAN TO PAY" or "Online payment isn't set up yet…", never "SAMPLE QR" | happy | UI | smoke.spec.js::SMK-owner-pay-card | Planned |

**Shared table (owned here)**

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-07-PP | `parsePesos()` rows PP-1 to PP-12: commas in groups of three, one leading ₱, surrounding spaces, at most 2 decimals, exponent and letters refused, the minus-sign option | boundary | Unit | shared/domain/money.test.js::TC-07-PP-1 to PP-12 | Planned (PP-12: NG-3 part held) |

**Cases**

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-07-A1 | Saving 2000 stores ₱2,000.00 as 200000 centavos | happy | API | dues-settings-save.spec.js::TC-07-A1 | Planned · *provisional* |
| TC-07-A2 | The rate-change toast names the next period and the new amount | usability | Unit | web/src/features/settings/dues-messages.test.js::TC-07-A2 | Planned |
| TC-07-A3 | The toast's promise holds: the next billing preview uses the new rate | integration | API | billing-reads-rate.exclusive.spec.js::TC-07-A3 | Planned · `exclusive` |
| TC-07-A4 | Bills already created keep their amount after a rate change | data integrity | API | dues-settings-save.spec.js::TC-07-A4 | Planned |
| TC-07-A5 | The toast names the period correctly on the 1st, before that period is billed | boundary | Unit | web/src/features/settings/dues-messages.test.js::TC-07-A5 | Planned |
| TC-07-A6 | The billing card's rate line updates after a save | integration | UI | rate-reads.exclusive.spec.js::TC-07-A6 | Planned · `exclusive` |
| TC-07-A7 | After a rate change, the homeowner sub-heading shows the billed rate and "₱2,000.00 from December 2026" | integration | Unit | web/src/features/dues/subheading.test.js::TC-07-A7 | Planned |
| TC-07-A8 | A payee name change is shown on the homeowner's Pay card | integration | UI | pay-card.spec.js::TC-07-A8 | Planned |
| TC-07-A9 | An account label change is shown on the Pay card | integration | Unit | web/src/features/dues/pay-card.test.js::TC-07-A9 | Planned (runs in F7's test) |
| TC-07-A10 | An instructions change is shown on the Pay card | integration | Unit | web/src/features/dues/pay-card.test.js::TC-07-A10 | Planned (runs in F7's test) |
| TC-07-A11 | Saving a rate and the payee together shows the rate toast and saves both | happy | Unit | web/src/features/settings/dues-messages.test.js::TC-07-A11 | Planned |
| TC-07-A12 | Saving with nothing changed shows "No changes to save." and sends nothing | boundary | Unit | web/src/features/settings/dues-controller.test.js::TC-07-A12 | Planned |
| TC-07-A13 | Before any run and with no first period, the toast says "The first billing run will bill ₱1,800.00 per household." | boundary | Unit | web/src/features/settings/dues-messages.test.js::TC-07-A13 | Planned |
| TC-07-A14 | Before any run with the first period set to December 2026, the toast names December 2026 | boundary | Unit | web/src/features/settings/dues-messages.test.js::TC-07-A14 | Planned |
| TC-07-A15 | Once the new rate is billed, the sub-heading shows one rate | integration | Unit | web/src/features/dues/subheading.test.js::TC-07-A15 | Planned |
| TC-07-A16 | A saved rate equal to the latest bill shows no "from" part | boundary | Unit | web/src/features/dues/subheading.test.js::TC-07-A16 | Planned |
| TC-07-A17 | `saveDuesSettings` called with no changed field writes nothing and reports no change | boundary | API | dues-settings-save.spec.js::TC-07-A17 | Planned · *provisional* |
| TC-07-A18 | A field changed and changed back counts as no change | boundary | Unit | web/src/features/settings/dues-controller.test.js::TC-07-A18 | Planned |
| TC-07-A19 | Spaces added around the payee name count as no change | boundary | Unit | web/src/features/settings/dues-controller.test.js::TC-07-A19 | Planned |
| TC-07-A20 | With no bills yet, the sub-heading shows the saved rate alone | boundary | Unit | web/src/features/dues/subheading.test.js::TC-07-A20 | Planned · NG-2 part held (the SET-NONE wording) |
| TC-07-B1 | An empty rate shows "Enter the monthly dues in pesos, more than ₱0" | negative | Unit | web/src/features/settings/dues-controller.test.js::TC-07-B1 | Planned |
| TC-07-B2 | A rate of 0 is refused like an empty one | boundary | Unit | web/src/features/settings/dues-controller.test.js::TC-07-B2 | Planned |
| TC-07-B2s | `saveDuesSettings` refuses `monthlyDuesCentavos: 0` | security | API | dues-settings-save.spec.js::TC-07-B2s | Planned · *provisional* |
| TC-07-B3 | An invalid rate keeps the other fields as typed | usability | Unit | web/src/features/settings/dues-controller.test.js::TC-07-B3 | Planned |
| TC-07-B4 | The smallest rate, ₱0.01, is accepted | boundary | Unit | shared/domain/duesSettings.test.js::TC-07-B4 | Planned |
| TC-07-B5 | 1850.50 is kept exactly and shown "1,850.50" | boundary | Unit | shared/domain/money.test.js::TC-07-B5 | Planned · *provisional* |
| TC-07-B6 | 1850.555 shows "Use at most 2 decimal places" | negative | Unit | web/src/features/settings/dues-form.test.js::TC-07-B6 | Planned |
| TC-07-B7 | A non-integer centavo value sent straight to the callable is refused | security | API | dues-settings-save.spec.js::TC-07-B7 | Planned · *provisional* |
| TC-07-B8 | ₱100,000.00 is accepted; ₱100,000.01 is refused with the cap message | boundary | Unit | web/src/features/settings/dues-form.test.js::TC-07-B8 | Planned |
| TC-07-B9 | 150000 is refused by the server even if the screen check is bypassed | security | API | dues-settings-save.spec.js::TC-07-B9 | Planned · *provisional* |
| TC-07-B10 | A change of more than 25% asks "Is that right?" before saving | happy | Unit | web/src/features/settings/large-change.test.js::TC-07-B10 | Planned |
| TC-07-B11 | "Yes, save ₱18,000.00" saves; "Go back" saves nothing and keeps the typed value | happy | UI | dues-settings-card.spec.js::TC-07-B11 | Planned |
| TC-07-B12 | Escape closes the large-change dialog and saves nothing | negative | UI | dues-settings-card.spec.js::TC-07-B12 | Planned · NG-6 part held (backdrop click) |
| TC-07-B13 | An increase of exactly 25% saves without asking; just over 25% asks | boundary | Unit | web/src/features/settings/large-change.test.js::TC-07-B13 | Planned |
| TC-07-B14 | The first-ever rate save always asks "You're setting monthly dues to ₱1,800.00 per household. Is that right?" | boundary | Unit | web/src/features/settings/large-change.test.js::TC-07-B14 | Planned |
| TC-07-B15 | Letters and exponents are refused with the dues error | negative | Unit | web/src/features/settings/dues-form.test.js::TC-07-B15 | Planned |
| TC-07-B16 | A negative rate is refused | negative | Unit | web/src/features/settings/dues-form.test.js::TC-07-B16 | Planned |
| TC-07-B17 | A decrease of exactly 25% saves without asking; just over 25% asks | boundary | Unit | web/src/features/settings/large-change.test.js::TC-07-B17 | Planned |
| TC-07-B18 | A dropped zero (1,800 → 180) asks before saving | negative | Unit | web/src/features/settings/large-change.test.js::TC-07-B18 | Planned |
| TC-07-B19 | "Go back" on the first-ever confirm saves nothing and keeps the typing | negative | Unit | web/src/features/settings/dues-controller.test.js::TC-07-B19 | Planned |
| TC-07-B20 | "1,800.00" with a thousands comma is read as ₱1,800.00 | boundary | Unit | web/src/features/settings/dues-form.test.js::TC-07-B20 | Planned |
| TC-07-B21 | Spaces around the amount are removed | boundary | Unit | web/src/features/settings/dues-form.test.js::TC-07-B21 | Planned · NG-3 part held (inner spaces, PP-12) |
| TC-07-B22 | A typed "₱" is accepted: "₱1,800" is read as ₱1,800.00 | boundary | Unit | web/src/features/settings/dues-form.test.js::TC-07-B22 | Planned |
| TC-07-B23 | Commas not in groups of three ("1,80,0") are refused | negative | Unit | web/src/features/settings/dues-form.test.js::TC-07-B23 | Planned |
| TC-07-B24 | Two "₱" signs are refused | negative | Unit | web/src/features/settings/dues-form.test.js::TC-07-B24 | Planned |
| TC-07-B25 | "1,800,000.00" is read as one million eight hundred thousand and refused by the cap | boundary | Unit | web/src/features/settings/dues-form.test.js::TC-07-B25 | Planned |
| TC-07-C1 | On screen, an empty payee name shows "Enter the payee name homeowners will see in their e-wallet or bank app." | negative | Unit | web/src/features/settings/dues-controller.test.js::TC-07-C1 | Planned |
| TC-07-C1s | `saveDuesSettings` refuses an empty `payeeName` | security | API | dues-settings-save.spec.js::TC-07-C1s | Planned · *provisional* |
| TC-07-C2 | On screen, a payee name of only spaces is refused like an empty one | negative | Unit | web/src/features/settings/dues-controller.test.js::TC-07-C2 | Planned |
| TC-07-C2s | `saveDuesSettings` refuses a `payeeName` of only spaces | security | API | dues-settings-save.spec.js::TC-07-C2s | Planned · *provisional* |
| TC-07-C3 | On screen, payee names of 1 and 80 characters are accepted; 81 shows "Use at most 80 characters (you have 81)." | boundary | Unit | web/src/features/settings/dues-controller.test.js::TC-07-C3 | Planned |
| TC-07-C3s | `saveDuesSettings` accepts an 80-character payee and refuses 81 | boundary | API | dues-settings-save.spec.js::TC-07-C3s | Planned · *provisional* |
| TC-07-C4 | On screen, instructions of 500 characters are accepted; 501 shows "Use at most 500 characters (you have 501)." | boundary | Unit | web/src/features/settings/dues-controller.test.js::TC-07-C4 | Planned |
| TC-07-C4s | `saveDuesSettings` accepts 500-character instructions and refuses 501 | boundary | API | dues-settings-save.spec.js::TC-07-C4s | Planned · *provisional* |
| TC-07-C5 | Empty instructions are accepted | boundary | Unit | shared/domain/duesSettings.test.js::TC-07-C5 | Planned |
| TC-07-C6 | On screen, an account label may be empty or 60 characters; 61 shows "Use at most 60 characters (you have 61)." | boundary | Unit | web/src/features/settings/dues-controller.test.js::TC-07-C6 | Planned |
| TC-07-C6s | `saveDuesSettings` accepts an empty or 60-character `accountLabel` and refuses 61 | boundary | API | dues-settings-save.spec.js::TC-07-C6s | Planned · *provisional* |
| TC-07-C7 | A 100,000-character payee sent straight to the callable is refused quickly | security | API | dues-settings-save.spec.js::TC-07-C7 | Planned · *provisional* |
| TC-07-C8 | Markup in the payee name or instructions is shown as text on the Pay card | security | UI | pay-card.spec.js::TC-07-C8 | Planned |
| TC-07-C9 | "ñ" and other accented characters are stored and shown unchanged | boundary | API | dues-settings-save.spec.js::TC-07-C9 | Planned |
| TC-07-C10 | Spaces typed around payee, label and instructions are not saved | data integrity | Unit | shared/domain/duesSettings.test.js::TC-07-C10 | Planned |
| TC-07-C10s | `saveDuesSettings` stores payee, label and instructions trimmed | data integrity | API | dues-settings-save.spec.js::TC-07-C10s | Planned · *provisional* |
| TC-07-C11 | "Payment instructions" shows a "{n} of 500" counter that follows the typing | usability | UI | dues-settings-card.spec.js::TC-07-C11 | Planned |
| TC-07-C12 | Line breaks in the instructions are kept on the Pay card, shown as plain text | integration | UI | pay-card.spec.js::TC-07-C12 | Planned |
| TC-07-D1 | The first QR upload with "REPLACE" typed becomes the current QR | happy | API | payment-qr-replace.spec.js::TC-07-D1 | Planned · *provisional* |
| TC-07-D2 | Replacing makes the new image current | happy | API | payment-qr-replace.spec.js::TC-07-D2 | Planned · *provisional* |
| TC-07-D3 | "Use this QR code" stays disabled until REPLACE is typed, in any case and with spaces around it | negative | Unit | web/src/features/settings/qr-dialog.test.js::TC-07-D3 | Planned |
| TC-07-D4 | The replacement dialog carries the copy of record | usability | Unit | web/src/features/settings/qr-dialog.test.js::TC-07-D4 | Planned |
| TC-07-D5 | A code with a merchant name shows "This QR code says it pays: {name}" next to the entered payee | happy | Unit | shared/domain/emvQr.test.js::TC-07-D5 | Blocked: QR Ph tag-59 spike |
| TC-07-D6 | A code without a merchant name can still be saved, with a warning | happy | Unit | web/src/features/settings/qr-readback.test.js::TC-07-D6 | Planned |
| TC-07-D7 | An image with no QR code is refused and the current QR is unchanged | negative | Unit | web/src/features/settings/qr-readback.test.js::TC-07-D7 | Planned |
| TC-07-D8 | A damaged QR (CRC fails) is refused like no QR | negative | Unit | shared/domain/emvQr.test.js::TC-07-D8 | Planned |
| TC-07-D9 | After a replacement the previous image is still in Storage | data integrity | API | payment-qr-replace.spec.js::TC-07-D9 | Planned |
| TC-07-D10 | A mistaken replacement is put back by uploading the old image again | happy | API | payment-qr-replace.spec.js::TC-07-D10 | Planned |
| TC-07-D11 | Cancelling the dialog after choosing an image leaves the current QR unchanged | negative | Unit | web/src/features/settings/qr-dialog.test.js::TC-07-D11 | Planned |
| TC-07-D12 | A 9 MB file or a PDF shows "Upload a PNG or JPG image under 2 MB." | negative | Unit | web/src/features/settings/qr-file.test.js::TC-07-D12 | Planned |
| TC-07-D13 | HEIC, WebP, GIF and SVG are refused with the same message | negative | Unit | web/src/features/settings/qr-file.test.js::TC-07-D13 | Planned |
| TC-07-D14 | On screen, a 2,097,152-byte image is accepted; 2,097,153 bytes shows "Upload a PNG or JPG image under 2 MB." | boundary | Unit | web/src/features/settings/qr-file.test.js::TC-07-D14 | Planned |
| TC-07-D15 | The QR is read in browsers with and without `BarcodeDetector` | integration | UI | payment-qr-dialog.spec.js::TC-07-D15 | Planned |
| TC-07-D16 | A cut-off merchant name is shown as read, not padded or guessed | boundary | Unit | shared/domain/emvQr.test.js::TC-07-D16 | Planned |
| TC-07-D17 | A merchant name containing markup is shown as text | security | UI | payment-qr-dialog.spec.js::TC-07-D17 | Planned |
| TC-07-D18 | An image with two QR codes shows the read-back of the first code found and is not refused | boundary | Unit | web/src/features/settings/qr-readback.test.js::TC-07-D18 | Planned |
| TC-07-D19 | The QR button reads "Upload QR code" the first time and "Replace QR code" after | usability | Unit | web/src/features/settings/dues-card.test.js::TC-07-D19 | Planned |
| TC-07-D20 | There is no control to go back to a sample QR or remove the QR | negative | Unit | web/src/no-sample-qr.test.js::TC-07-D20 | Planned |
| TC-07-D21 | The first-upload dialog reads "Use this QR code for payments?" and still needs REPLACE | usability | Unit | web/src/features/settings/qr-dialog.test.js::TC-07-D21 | Planned |
| TC-07-D22 | Every chosen image is shown whole, at full width, with "Check that the image shows only the HOA's QR code." | usability | UI | payment-qr-dialog.spec.js::TC-07-D22 | Planned |
| TC-07-D23 | A misspelt or split confirmation keeps "Use this QR code" disabled | negative | Unit | web/src/features/settings/qr-dialog.test.js::TC-07-D23 | Planned |
| TC-07-E1 | Every other treasurer and every board member gets the replacement alert | integration | API | qr-alerts.spec.js::TC-07-E1 | Planned |
| TC-07-E2 | The person who replaced it gets the self-alert | integration | API | qr-alerts.spec.js::TC-07-E2 | Planned |
| TC-07-E3 | The admin office does not get an alert | security | API | qr-alerts.spec.js::TC-07-E3 | Planned |
| TC-07-E4 | Homeowners and guards do not get an alert | security | API | qr-alerts.spec.js::TC-07-E4 | Planned |
| TC-07-E5 | The QR, the log entry and the alerts are saved together or not at all | data integrity | API | settings-atomicity.spec.js::TC-07-E5 | Planned (needs the emulator-only fault hook) · *provisional* |
| TC-07-E6 | The first-ever upload alerts every other treasurer and board member with "set up" wording | integration | API | qr-alerts.spec.js::TC-07-E6 | Planned |
| TC-07-E7 | With no other officer, the dialog says "No other officer will be alerted. Ask the board to set up accounts." | boundary | UI | qr-roster.exclusive.spec.js::TC-07-E7 | Planned · `exclusive` |
| TC-07-E8 | With no other officer, the replacer still gets the self-alert | happy | API | qr-alerts-roster.exclusive.spec.js::TC-07-E8 | Planned · `exclusive` |
| TC-07-E9 | With another officer present, the no-officer line is not shown | negative | Unit | web/src/features/settings/qr-dialog.test.js::TC-07-E9 | Planned |
| TC-07-E10 | A removed board member or treasurer gets no alert | security | API | qr-alerts.spec.js::TC-07-E10 | Planned |
| TC-07-E11 | A treasurer who is also a homeowner gets the officer alert once | boundary | API | qr-alerts.spec.js::TC-07-E11 | Planned |
| TC-07-E12 | Every QR replacement, and the first upload, raises the owner's alert | integration | Manual (staging) | Manual: alert policy check on staging::TC-07-E12 | Planned |
| TC-07-E13 | The first uploader gets "You set up the payment QR code on Dec 2, 2026. If this wasn't you, contact the board now." | integration | API | qr-alerts.spec.js::TC-07-E13 | Planned |
| TC-07-E14 | A lone treasurer's first upload shows the no-officer line and still self-alerts | boundary | API | qr-alerts-roster.exclusive.spec.js::TC-07-E14 | Planned · `exclusive` |
| TC-07-E15 | Officers whose staff record was removed count as "no other officer" | boundary | API | qr-alerts-roster.exclusive.spec.js::TC-07-E15 | Planned · `exclusive` |
| TC-07-F1 | Before any QR, Dues & Payments says "Online payment isn't set up yet. Pay at the admin office for now." and hides the payment form | happy | UI | pay-card.spec.js::TC-07-F1 | Planned |
| TC-07-F2 | With a QR set, the homeowner sees it labelled "SCAN TO PAY" | happy | Unit | web/src/features/dues/pay-card.test.js::TC-07-F2 | Planned |
| TC-07-F3 | Under the QR: "QR code updated Dec 2, 2026" | happy | Unit | web/src/features/dues/pay-card.test.js::TC-07-F3 | Planned |
| TC-07-F4 | The QR image's alt text is "Payment QR code for {payee name}" | usability | Unit | web/src/features/dues/pay-card.test.js::TC-07-F4 | Planned |
| TC-07-F5 | "SAMPLE QR" appears nowhere in the portal | negative | Unit | web/src/no-sample-qr.test.js::TC-07-F5 | Planned · `exclusive` |
| TC-07-F6 | After a replacement, the homeowner sees the new QR and date on the next open | integration | Journey | payment-qr.journey.spec.js::TC-07-F6 | Planned |
| TC-07-F7 | The Pay card shows payee, account label and instructions as saved | integration | Unit | web/src/features/dues/pay-card.test.js::TC-07-F7 | Planned |
| TC-07-F8 | A Dues & Payments page open during a replacement shows the new QR only after a reload | concurrency | UI | pay-card.spec.js::TC-07-F8 | Planned |
| TC-07-F9 | Staging shows the "TEST, DO NOT PAY" sample | integration | Manual (staging) | Manual: staging sample QR check::TC-07-F9 | Planned |
| TC-07-G1 | A save after someone else's save is refused with the stale-edit message | concurrency | API | dues-settings-stale.spec.js::TC-07-G1 | Planned |
| TC-07-G2 | After a stale refusal, the typing is kept and nothing typed is saved | concurrency | UI | dues-settings-card.spec.js::TC-07-G2 | Planned |
| TC-07-G3 | Pressing "Save settings" twice saves and logs once | concurrency | Unit | web/src/features/settings/dues-controller.test.js::TC-07-G3 | Planned |
| TC-07-G4 | Pressing "Use this QR code" twice replaces once and alerts once | concurrency | Unit | web/src/features/settings/qr-dialog.test.js::TC-07-G4 | Planned |
| TC-07-G5 | Two treasurers replacing the QR at once leave one winner | concurrency | API | payment-qr-race.spec.js::TC-07-G5 | Planned (runs in G9's test) |
| TC-07-G6 | A dues save after a QR replacement in another session is refused as stale | concurrency | API | dues-settings-stale.spec.js::TC-07-G6 | Planned |
| TC-07-G7 | A save that fails to reach the server shows the save error and keeps the typing | negative | Unit | web/src/features/settings/dues-controller.test.js::TC-07-G7 | Planned |
| TC-07-G8 | Two `saveDuesSettings` calls at once with the same `seenUpdatedAt` save once | concurrency | API | dues-settings-stale.spec.js::TC-07-G8 | Planned · *provisional* |
| TC-07-G9 | Two `replacePaymentQr` calls at once with the same `seenUpdatedAt` replace once | concurrency | API | payment-qr-race.spec.js::TC-07-G9 | Planned · *provisional* |
| TC-07-G10 | Once `config/payment` exists, a call with `seenUpdatedAt` absent, null or in the future is refused | security | API | dues-settings-stale.spec.js::TC-07-G10 | Planned · *provisional* |
| TC-07-G11 | Before `config/payment` exists, the first save with `seenUpdatedAt: null` is accepted | boundary | API | dues-settings-save.spec.js::TC-07-G11 | Planned · *provisional* |
| TC-07-G12 | A save whose response is lost, then retried, is stored once | concurrency | API | dues-settings-stale.spec.js::TC-07-G12 | Planned · NG-7 part held (the screen message) |
| TC-07-H1 | The treasurer can create an object under `config/payment-qr/` with her own `uploaderUid` | security | API | storage-rules-payment-qr.spec.js::TC-07-H1 | Planned · *provisional* |
| TC-07-H2 | The treasurer cannot overwrite or delete an existing QR object | security | API | storage-rules-payment-qr.spec.js::TC-07-H2 | Planned · *provisional* |
| TC-07-H3 | The admin office cannot upload to the QR path | security | API | storage-rules-payment-qr.spec.js::TC-07-H3 | Planned |
| TC-07-H4 | Homeowner, board and guard cannot upload to the QR path | security | API | storage-rules-payment-qr.spec.js::TC-07-H4 | Planned |
| TC-07-H5 | An upload whose `uploaderUid` names someone else is refused | security | API | storage-rules-payment-qr.spec.js::TC-07-H5 | Planned · *provisional* |
| TC-07-H6 | `replacePaymentQr` refuses another treasurer's upload id | security | API | payment-qr-replace.spec.js::TC-07-H6 | Planned · *provisional* |
| TC-07-H7 | `replacePaymentQr` refuses an upload id with no object | negative | API | payment-qr-replace.spec.js::TC-07-H7 | Planned · *provisional* |
| TC-07-H8 | `replacePaymentQr` with an older upload of one's own puts it back, with alerts and a log entry | boundary | API | payment-qr-replace.spec.js::TC-07-H8 | Planned · *provisional* |
| TC-07-H9 | `replacePaymentQr` refuses an object over the size limit or of the wrong type, even if Storage accepted it | security | API | payment-qr-replace.spec.js::TC-07-H9 | Planned · *provisional* |
| TC-07-H10 | A PDF named and typed as PNG, chosen in the dialog, never becomes current | security | Unit | web/src/features/settings/qr-file.test.js::TC-07-H10 | Planned · NG-1 part held (which message, at which step) |
| TC-07-H11 | Any signed-in user can read the current QR; a signed-out visitor can't | security | API | storage-rules-payment-qr.spec.js::TC-07-H11 | Planned |
| TC-07-H12 | The Storage rule accepts 2,097,152 bytes and refuses 2,097,153 | boundary | API | storage-rules-payment-qr.spec.js::TC-07-H12 | Planned · *provisional* |
| TC-07-H13 | `replacePaymentQr` accepts a 2,097,152-byte object and refuses 2,097,153 | boundary | API | payment-qr-replace.spec.js::TC-07-H13 | Planned · *provisional* |
| TC-07-H14 | `replacePaymentQr` with the current upload id is refused with "This is already the payment QR code." | negative | API | payment-qr-replace.spec.js::TC-07-H14 | Planned · *provisional* |
| TC-07-H15 | `replacePaymentQr` refuses an object whose first bytes are not a PNG or JPEG signature | security | API | payment-qr-replace.spec.js::TC-07-H15 | Planned · *provisional* |
| TC-07-H16 | Rewriting an existing QR object's metadata is refused | security | API | storage-rules-payment-qr.spec.js::TC-07-H16 | Planned · *provisional* |
| TC-07-H17 | A direct upload with content type `application/pdf` is refused by the Storage rule | security | API | storage-rules-payment-qr.spec.js::TC-07-H17 | Planned · *provisional* |
| TC-07-H18 | An upload to the QR path while signed out is refused | security | API | storage-rules-payment-qr.spec.js::TC-07-H18 | Planned |
| TC-07-H19 | An image whose declared type and first bytes disagree never becomes current silently | negative | API | payment-qr-replace.spec.js::TC-07-H19 | Planned · NG-1 part held (accept or refuse a type mismatch) · *provisional* |
| TC-07-M1 | Firestore refuses every client write to `config/payment`, including the treasurer's | security | API | rules-config-payment.spec.js::TC-07-M1 | Planned · *provisional* |
| TC-07-M3 | The admin office's callable requests are refused | security | API | settings-callable-roles.spec.js::TC-07-M3 | Planned |
| TC-07-M4 | Board, homeowner and guard callable requests are refused | security | API | settings-callable-roles.spec.js::TC-07-M4 | Planned |
| TC-07-M6 | A removed treasurer with a valid token, and a claim without a staff document, are refused | security | API | settings-callable-roles.spec.js::TC-07-M6 | Planned |
| TC-07-M7 | An admin write of dues or QR keys to `config/settings` is refused by the closed key list | security | API | rules-config-payment.spec.js::TC-07-M7 | Planned · *provisional* |
| TC-07-M8 | A signed-out visitor cannot read `config/payment` | security | API | rules-config-payment.spec.js::TC-07-M8 | Planned |
| TC-07-M9 | Every signed-in account, linked or not yet linked, can read `config/payment` | security | API | rules-config-payment.spec.js::TC-07-M9 | Planned |
| TC-07-M10 | A guard can read `config/payment` | security | API | rules-config-payment.spec.js::TC-07-M10 | Planned |
| TC-07-M11 | Dues or QR values found in `config/settings` are never used by billing or the Pay card | integration | UI | rate-reads.exclusive.spec.js::TC-07-M11 | Planned · `exclusive` |
| TC-07-M12 | The admin office can still change the allowed invitation-expiry key in `config/settings` | security | API | rules-config-payment.spec.js::TC-07-M12 | Planned · *provisional* |
| TC-07-M13 | Board, homeowner and guard writes of the invitation-expiry key are refused | security | API | rules-config-payment.spec.js::TC-07-M13 | Planned · *provisional* |
| TC-07-M14 | A signed-out call to either callable is refused | security | API | settings-callable-roles.spec.js::TC-07-M14 | Planned |
| TC-07-J1 | A dues change writes `settings.changed` with field, before and after | data integrity | API | settings-audit.spec.js::TC-07-J1 | Planned · *provisional* |
| TC-07-J2 | A payee change is logged with the old and new value | data integrity | API | settings-audit.spec.js::TC-07-J2 | Planned |
| TC-07-J3 | A QR replacement writes `settings.qrReplaced` | data integrity | API | settings-audit.spec.js::TC-07-J3 | Planned · *provisional* |
| TC-07-J4 | A refused save writes no entry | data integrity | API | settings-audit.spec.js::TC-07-J4 | Planned |
| TC-07-J5 | The first upload is logged as `settings.qrReplaced` with `before: null`, read "set up the payment QR code" | data integrity | API | settings-audit.spec.js::TC-07-J5 | Planned · *provisional* |
| TC-07-J6 | An instructions change is logged with the field name only, no text | data integrity | API | settings-audit.spec.js::TC-07-J6 | Planned |
| TC-07-J7 | Dues and account label changed in one save write two entries, saved together with the change | data integrity | API | settings-atomicity.spec.js::TC-07-J7 | Planned (needs the emulator-only fault hook) · *provisional* |
| TC-07-K1 | An orphaned upload older than 7 days is deleted | happy | Unit | functions/src/jobs/qr-orphans.test.js::TC-07-K1 | Planned · *provisional* |
| TC-07-K2 | The current image and every image named in an audit entry are kept | data integrity | Unit | functions/src/jobs/qr-orphans.test.js::TC-07-K2 | Planned · *provisional* |
| TC-07-K3 | Orphans of 6 days and of exactly 168 hours are kept | boundary | Unit | functions/src/jobs/qr-orphans.test.js::TC-07-K3 | Planned |
| TC-07-K4 | An upload in an open dialog isn't deleted from under the treasurer | concurrency | Unit | functions/src/jobs/qr-orphans.test.js::TC-07-K4 | Planned (runs in K3's test) |
| TC-07-K5 | An orphan of 168 hours and 1 minute is deleted on that run | boundary | Unit | functions/src/jobs/qr-orphans.test.js::TC-07-K5 | Planned · *provisional* |
| TC-07-K6 | The clean-up job touches nothing outside `config/payment-qr/` | data integrity | API | qr-orphan-job.spec.js::TC-07-K6 | Planned · *provisional* |
| TC-07-P1 | The treasurer reaches Settings → Dues and payment from the menu | navigation | UI | dues-settings-card.spec.js::TC-07-P1 | Planned |
| TC-07-P2 | The board has no Dues and payment card | navigation | Unit | web/src/app/routes.test.js::TC-07-P2 | Planned |
| TC-07-P3 | The admin office sees the card read-only with the note | usability | UI | dues-settings-card.spec.js::TC-07-P3 | Planned |
| TC-07-P4 | Homeowner and guard opening the Settings address see the no-access page | navigation | Unit | web/src/app/routes.test.js::TC-07-P4 | Planned |
| TC-07-P5 | Leaving the card with unsaved typing asks "Leave without saving?" | navigation | UI | dues-leave-prompt.spec.js::TC-07-P5 | Planned |
| TC-07-P6 | An announcement pop-up appearing while the QR dialog is open doesn't lose the upload | navigation | UI | payment-qr-dialog.spec.js::TC-07-P6 | Blocked: REQ-017 announcement pop-up (S3) |
| TC-07-P7 | A board member's QR alert opens the Activity log filtered to Settings | navigation | UI | qr-alert-navigation.spec.js::TC-07-P7 | Planned |
| TC-07-P8 | "Stay" keeps the treasurer on the card with her typing | navigation | UI | dues-leave-prompt.spec.js::TC-07-P8 | Planned |
| TC-07-P9 | "Leave" discards the typing, saves nothing and opens the chosen page | navigation | UI | dues-leave-prompt.spec.js::TC-07-P9 | Planned |
| TC-07-P10 | Closing or reloading the tab with unsaved typing shows the browser's leave warning | navigation | UI | dues-leave-prompt.spec.js::TC-07-P10 | Planned |
| TC-07-P11 | No leave prompt when nothing was typed or after a successful save | negative | Unit | web/src/features/settings/dues-controller.test.js::TC-07-P11 | Planned |
| TC-07-P12 | A treasurer's QR alert opens Settings → Dues and payment | navigation | Unit | web/src/app/routes.test.js::TC-07-P12 | Planned |
| TC-07-Q1 | The card is one column at 375 px and every control is usable | usability | UI (mobile) | dues-phone.spec.js::TC-07-Q1 | Planned (fails until DEF-001 is fixed in the ported app) |
| TC-07-Q2 | The homeowner Pay card at 375 px | usability | UI (mobile) | dues-phone.spec.js::TC-07-Q2 | Planned (fails until DEF-001 is fixed in the ported app) |
| TC-07-Q3 | "Monthly dues" opens the decimal keypad, with "₱" outside the field | usability | UI (mobile) | dues-phone.spec.js::TC-07-Q3 | Planned |
| TC-07-Q4 | Errors sit under their field, are announced, and validate on blur | usability | UI | dues-settings-card.spec.js::TC-07-Q4 | Planned |
| TC-07-Q5 | With an image chosen, neither the backdrop nor Escape closes the QR dialog | usability | UI | payment-qr-dialog.spec.js::TC-07-Q5 | Planned |
| TC-07-Q6 | Focus moves into the dialogs and returns to the button afterwards | usability | UI | dues-settings-card.spec.js::TC-07-Q6 | Planned |
| TC-07-Q7 | Loading shows a skeleton card | usability | Unit | web/src/features/settings/dues-card.test.js::TC-07-Q7 | Planned |
| TC-07-Q8 | Saving while offline doesn't leave "Saving…" forever | negative | Unit | web/src/features/settings/dues-controller.test.js::TC-07-Q8 | Planned (runs in G7's test) |
| TC-07-Q9 | Labels and hints are visible and contrast meets 4.5:1 | usability | UI | dues-settings-card.spec.js::TC-07-Q9 | Planned |
| TC-07-Q10 | Escape on the QR dialog with nothing chosen or typed closes it and returns focus to the button | navigation | UI | payment-qr-dialog.spec.js::TC-07-Q10 | Planned |
| TC-07-Q11 | One typed letter with no image is enough to stop Escape closing the QR dialog | boundary | Unit | web/src/features/settings/qr-dialog.test.js::TC-07-Q11 | Planned |
| TC-07-R1 | Field labels match the copy of record, not the mock-up | usability | Unit | web/src/features/settings/dues-card.test.js::TC-07-R1 | Planned |
| TC-07-R2 | Dates read "Dec 2, 2026" in the alert, the self-alert and "QR code updated" | usability | Unit | shared/domain/dates.test.js::TC-07-R2 | Planned |
| TC-07-R3 | A first upload says "set up" everywhere; a later replacement says "replaced" everywhere | usability | Unit | shared/domain/qrWording.test.js::TC-07-R3 | Planned |
| TC-07-S1 | Before the first save, the card shows its "no rate" and "no QR" states | back-compat | Unit | web/src/features/settings/dues-card.test.js::TC-07-S1 | Planned |
| TC-07-S2 | Before the first save, the homeowner sees the "not set up" state, not an error | back-compat | Unit | web/src/features/dues/pay-card.test.js::TC-07-S2 | Planned · NG-2 part held (the sub-heading with no rate and no bills) |
| TC-07-S3 | The first save with dues but no payee shows the payee message and saves nothing | negative | Unit | web/src/features/settings/dues-controller.test.js::TC-07-S3 | Planned |
| TC-07-S3s | The first `saveDuesSettings` call with dues but no payee is refused | security | API | dues-settings-save.spec.js::TC-07-S3s | Planned · *provisional* |
| TC-07-S4 | No production QR is ever in staging data, and staging's QR is never in production | integration | Manual (staging) | Manual: go-live checklist on staging::TC-07-S4 | Planned |
| TC-07-S5 | A `saveDuesSettings` call carrying a key outside its closed list is refused | security | API | dues-settings-save.spec.js::TC-07-S5 | Planned · *provisional* |
| TC-07-S6 | The first save with a payee but no dues shows the dues error and saves nothing | negative | Unit | web/src/features/settings/dues-controller.test.js::TC-07-S6 | Planned |
| TC-07-S6s | The first `saveDuesSettings` call with a payee but no dues is refused | security | API | dues-settings-save.spec.js::TC-07-S6s | Planned · *provisional* |
| TC-07-T1 | A replacement at 11:30 PM Manila is dated that day everywhere | boundary | Unit | shared/domain/dates.test.js::TC-07-T1 | Planned |
| TC-07-T2 | A replacement at 12:30 AM Manila is dated the new day, though UTC is the day before | boundary | Unit | shared/domain/dates.test.js::TC-07-T2 | Planned |
| TC-07-T3 | A homeowner on a phone in another time zone sees the Manila date | boundary | Unit | shared/domain/dates.test.js::TC-07-T3 | Planned |
| TC-07-X1 | 20 minutes trying to swap the QR without anyone noticing | exploratory | Manual | Manual: exploratory charter::TC-07-X1 | Planned |
| TC-07-X2 | 15 minutes with real-looking QR images from phones | exploratory | Manual | Manual: exploratory charter::TC-07-X2 | Blocked: QR Ph tag-59 spike (sample test codes) |

## TC-08 Monthly billing run (REQ-008): planned for the real app

QE triaged these rows from [TC-08](TC-08-monthly-billing-run-v1.md) v1.1 on 2026-12-07 (owner-approved the same day; REQ-008 r6). Like the TC-01 to TC-04 rows, they target the **real app**: Firebase Auth, Firestore, and Functions with task queues and the scheduler, on the Emulator Suite. That app doesn't exist yet, and development is on hold, so nothing is automated. Each row is one of these:

- **Planned**;
- **Blocked** on an open decision: the treasurer's first period or "as of" date, or REQ-046, which has no plan;
- Planned with an **NG-n part held**: the part a new BA gap names isn't asserted yet, and the rest is automated.

*provisional* marks a row that rests on Sol Arch's REQ-008 review, which SA-001 doesn't carry yet (r4 owed). Date rows run in two zones: Asia/Manila and UTC on the server, and Asia/Manila and America/Los_Angeles in the browser. "Now" is always passed in.

The reasons, the Unit list for Dev (with mutation-check notes), the locator contract and the automation order are in TC-08's **QE triage** section.

Where the files live:
- Unit files are Dev's, under `shared/domain/` and `web/src/features/collections/`. Five rows sit in TC-09's and TC-03's modules. Paths are anticipated from SA-001 §9.
- API specs live in `tests/specs/api/`.
- Staging specs live in `tests/specs/staging/`.
- UI specs live in `tests/specs/ui/`.

| Layer | Cases | Share of automated | Blocked | NG-n part held | Provisional |
|---|---|---|---|---|---|
| Unit | 74 | 28% | 1 | 4 | 3 |
| API | 148 (1 on staging, 3 `exclusive`) | 57% | 3 | 6 | 41 |
| UI | 37 (4 `mobile`, 1 on staging) | 14% | 0 | 1 | 0 |
| Journey | 1 | <1% | 0 | 0 | 0 |
| Manual | 5 (1 staging) | — | 1 | 0 | 0 |
| **Total** | **265** | | **5** | **11** | **44** |

260 rows are automated, and 255 of them are runnable once the app exists. UI is 14.0% of the live cases, under the 15% target (TD-004). H3, I14 and L4 are retired, and they have no rows.

**Gaps:** none. Every live case has one layer and a named test or manual run.

**Overlaps:**

- **Inside TC-08, at the same layer.** Each group runs as one test that reports every id:
  - F7 + F11 (one lease function, Unit);
  - A6 + D1 + P7 + Q8 (one progress flow, UI);
  - H23 + I5 + I22's repeat presses (API);
  - E4 + E5, D12 + D13, F2–F5 + M2 (API).

  No scenario is proven at two layers.
- **With TC-06 (activity log):** TC-08-I6, I10, J25, L10, M1 and M3 against TC-06-A17–A19.
  - TC-08 should own each `billing.*` entry being written exactly once, with its type and fields, at API.
  - TC-06 should own the sentence each entry renders as.
- **With TC-11 (in-app notifications):** TC-08-H1, H4, H17, P5 and P11.
  - TC-08 should own each notification being written: recipients, text, `stmt_` / `billrem_` / `billstop_` ids, and once only.
  - TC-11 should own the bell, the unread count (propose moving H17 there) and opening the linked page.
- **With TC-09 (statement of account):** TC-08-C15, J9, N3, N5 and N6, plus the statement halves of J32, J40 and the N2 Journey.
  - TC-09 should own the bill status and ledger rules, and these TC-08 rows become cross-references.
  - TC-08 owns the bill data the statement reads (C5, B7, J8, J10).
- **With TC-07 and TC-10 (shared `parsePesos()` in `shared/domain/money.js`):** TC-08-J19.
  - TC-07 should own the parser's unit table, as proposed.
  - TC-08-J19 is one row in it, reporting both ids.
  - B11's integer totalling stays TC-08's.
- **With TC-03 (household directory):**
  - TC-08-N1 against TC-03-K3: TC-03 owns the "—" rule, and N1 adds the value after the first run;
  - TC-08-S1 (`billedThrough: ""` on create and import): TC-08 owns it until TC-03's regression adds it;
  - J32's directory half.
- **With TC-02 (roles):** TC-08-K2, P2, P9 and P10 (Collections in each role's menu and route guard). They overlap TC-02's board and admin menu cases. TC-08 keeps the Collections-specific checks, and TC-02 should cross-reference them.
- **With REQ-046 (adjust or cancel a bill; no plan yet):** TC-08-B8, S3 and R3 are its plug-in points.
  - The REQ-046 plan should own adjustments, and S3 then excludes `adjustedCentavos`.
  - R3 stays Blocked until that plan exists.

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-08-A1 | Before the opening choice, generate is disabled with "Load opening balances, or start everyone at ₱0.00, first." | usability | Unit | web/src/features/collections/billing-card.test.js::TC-08-A1 | Planned |
| TC-08-A2 | The ready card shows last period, rate and active households | usability | UI | billing-card.spec.js::TC-08-A2 | Planned |
| TC-08-A3 | The active-household count excludes deactivated households | boundary | API | billing-start.spec.js::TC-08-A3 | Planned |
| TC-08-A4 | With no active households, generate is disabled with "Add households in Homeowners before billing." | negative | Unit | web/src/features/collections/billing-card.test.js::TC-08-A4 | Planned |
| TC-08-A5 | With no rate saved, generate is disabled with "Set the monthly dues in Settings before billing." | negative | Unit | web/src/features/collections/billing-card.test.js::TC-08-A5 | Planned |
| TC-08-A6 | While running, the progress line replaces the button | usability | UI | billing-card.spec.js::TC-08-A6 | Planned |
| TC-08-A7 | After the run the card shows the done line and the next period disabled with its date | usability | Unit | web/src/features/collections/billing-card.test.js::TC-08-A7 | Planned |
| TC-08-A8 | A start that fails says "We couldn't start billing. Nothing was created. Try again." | negative | Unit | web/src/features/collections/billing-controller.test.js::TC-08-A8 | Planned |
| TC-08-A9 | Before any opening decision, the "Start with everyone at ₱0.00" choice is shown only once nothing is billed | usability | Unit | web/src/features/collections/billing-card.test.js::TC-08-A9 | Planned |
| TC-08-A10 | The board sees the card read-only with the last result | security | Unit | web/src/features/collections/billing-card.test.js::TC-08-A10 | Planned |
| TC-08-A11 | The server refuses a first run before the opening choice is made | negative | API | billing-start.spec.js::TC-08-A11 | Planned · *provisional* |
| TC-08-A12 | The server refuses a run with no active households, with "Add households in Homeowners before billing.", and writes no run record | negative | API | billing-start.spec.js::TC-08-A12 | Planned |
| TC-08-A13 | The server refuses a run when no monthly dues are saved | negative | API | billing-start.spec.js::TC-08-A13 | Planned |
| TC-08-B1 | The preview states count, rate, total, due date and deactivated households | happy | UI | billing-card.spec.js::TC-08-B1 | Planned |
| TC-08-B2 | No deactivated household gets a bill | data integrity | API | billing-run.spec.js::TC-08-B2 | Planned |
| TC-08-B3 | With 0 deactivated households the deactivated sentence is left out of the preview | boundary | Unit | web/src/features/collections/billing-preview.test.js::TC-08-B3 | Planned |
| TC-08-B4 | The due date is the last day of the period in Manila | boundary | Unit | shared/domain/dates.test.js::TC-08-B4 | Planned · *provisional* |
| TC-08-B5 | Cancel (or dismissing the preview) creates nothing | negative | UI | billing-card.spec.js::TC-08-B5 | Planned |
| TC-08-B6 | "Generate billing" creates the run with the rate snapshot | happy | API | billing-start.spec.js::TC-08-B6 | Planned · *provisional* |
| TC-08-B7 | Each active household has exactly one December 2026 bill of ₱1,800.00 due Dec 31, 2026 | data integrity | API | billing-run.spec.js::TC-08-B7 | Planned · *provisional* |
| TC-08-B8 | New bills carry `adjustedCentavos` 0 | data integrity | API | billing-run.spec.js::TC-08-B8 | Planned · *provisional* |
| TC-08-B9 | If the dues changed since the preview opened, "Generate billing" is refused and nothing is created | stale reference | Unit | web/src/features/collections/billing-controller.test.js::TC-08-B9 | Planned |
| TC-08-B10 | `startBillingRun` with a stale expected rate is refused by the server | security | API | billing-start.spec.js::TC-08-B10 | Planned · *provisional* |
| TC-08-B11 | A centavo rate is totalled exactly | boundary | Unit | shared/domain/money.test.js::TC-08-B11 | Planned |
| TC-08-B12 | A household added after the preview opened refuses "Generate billing" with "The number of households changed since you opened this preview. Check the new figures." | stale reference | UI | billing-card.spec.js::TC-08-B12 | Planned |
| TC-08-B13 | A household deactivated after the preview opened also refuses the start | stale reference | API | billing-start.spec.js::TC-08-B13 | Planned |
| TC-08-B14 | `startBillingRun` with a stale `expectedHouseholdCount` is refused by the server | security | API | billing-start.spec.js::TC-08-B14 | Planned · *provisional* |
| TC-08-B15 | The run record stores `startedAt` and the household count it was started with | data integrity | API | billing-start.spec.js::TC-08-B15 | Planned · *provisional* |
| TC-08-B16 | With 1 deactivated household the preview says "1 deactivated household is not billed." | boundary | Unit | web/src/features/collections/billing-preview.test.js::TC-08-B16 | Planned |
| TC-08-B17 | One household added and one deactivated between preview and start leaves the count unchanged and the run bills the current active set | boundary | API | billing-start.spec.js::TC-08-B17 | Planned |
| TC-08-C1 | Before the 1st, generate is disabled with "Available from Dec 1, 2026" | negative | Unit | web/src/features/collections/billing-card.test.js::TC-08-C1 | Planned |
| TC-08-C2 | The server refuses a December run requested before Dec 1 Manila | security | API | billing-start.spec.js::TC-08-C2 | Planned · *provisional* |
| TC-08-C3 | 23:59:59 on Nov 30 Manila is refused; 00:00:00 Dec 1 Manila is allowed, with the server clock in UTC | boundary | Unit | shared/domain/billingStart.test.js::TC-08-C3 | Planned |
| TC-08-C4 | Only the month after the last completed run can be started | negative | Unit | shared/domain/billingStart.test.js::TC-08-C4 | Planned · *provisional* |
| TC-08-C5 | A missed month is billed first and keeps its own, past due date | boundary | API | billing-start.spec.js::TC-08-C5 | Planned |
| TC-08-C6 | December rolls over to January 2027, due Jan 31, 2027 | boundary | Unit | shared/domain/dates.test.js::TC-08-C6 | Planned |
| TC-08-C7 | February is due on the 28th, and on the 29th in a leap year | boundary | Unit | shared/domain/dates.test.js::TC-08-C7 | Planned |
| TC-08-C8 | A 30-day month is due on the 30th | boundary | Unit | shared/domain/dates.test.js::TC-08-C8 | Planned |
| TC-08-C9 | The next period can't start while the current run is running or stopped | negative | API | billing-start.spec.js::TC-08-C9 | Planned |
| TC-08-C10 | After a completed run the next period opens on its 1st | boundary | Unit | web/src/features/collections/billing-card.test.js::TC-08-C10 | Planned |
| TC-08-C11 | The first period is the one set by the opening-balance step | happy | API | billing-start.spec.js::TC-08-C11 | Blocked: treasurer (first period) · *provisional* |
| TC-08-C12 | The done time shows in Manila on a laptop in another zone | boundary | Unit | shared/domain/dates.test.js::TC-08-C12 | Planned |
| TC-08-C13 | A period billed after it ended warns "These bills are due Dec 31, 2026, which has passed, so they will show as overdue at once." | usability | Unit | web/src/features/collections/billing-preview.test.js::TC-08-C13 | Planned |
| TC-08-C14 | The overdue-at-once warning appears only once the due date has passed in Manila | boundary | Unit | web/src/features/collections/billing-preview.test.js::TC-08-C14 | Planned |
| TC-08-C15 | Bills from a catch-up run show "Overdue" on the statement at once | integration | Unit | shared/domain/ledger.test.js::TC-08-C15 | Planned |
| TC-08-C16 | The statement notification from a catch-up run states the period's past due date | integration | API | billing-notifications.spec.js::TC-08-C16 | Planned |
| TC-08-C17 | After a catch-up run completes, the next period can be generated at once | boundary | Unit | web/src/features/collections/billing-card.test.js::TC-08-C17 | Planned |
| TC-08-C18 | A catch-up bill carries no penalty or extra charge | data integrity | API | billing-run.spec.js::TC-08-C18 | Planned |
| TC-08-C19 | While December is running or stopped on Jan 1, the card shows December's progress or stopped line, not a January button | usability | Unit | web/src/features/collections/billing-card.test.js::TC-08-C19 | Planned |
| TC-08-D1 | Progress counts up from "0 of 623" | happy | UI | billing-card.spec.js::TC-08-D1 | Planned |
| TC-08-D2 | The done line names the period, count, total, date, time and treasurer | happy | Unit | shared/domain/billingCopy.test.js::TC-08-D2 | Planned |
| TC-08-D3 | Each billed household's billed total and balance rise by exactly ₱1,800.00 | data integrity | API | billing-run.spec.js::TC-08-D3 | Planned · *provisional* |
| TC-08-D4 | Each billed household's `billedThrough` becomes "2026-12" | data integrity | API | billing-run.spec.js::TC-08-D4 | Planned · *provisional* |
| TC-08-D5 | `monthlyTotals/2026-12.billedCentavos` equals the sum of the period's bills | data integrity | API | billing-run.spec.js::TC-08-D5 | Planned · *provisional* |
| TC-08-D6 | Page edges: 1, 100, 101 and 623 households | boundary | API | billing-run.spec.js::TC-08-D6 | Planned |
| TC-08-D7 | The run record ends `completed` with created count and total | data integrity | API | billing-run.spec.js::TC-08-D7 | Planned · *provisional* |
| TC-08-D8 | Bill ids are `{period}_{householdId}` | data integrity | API | billing-run.spec.js::TC-08-D8 | Planned · *provisional* |
| TC-08-D9 | The worker updates the heartbeat after each page | data integrity | API | billing-run.spec.js::TC-08-D9 | Planned · *provisional* |
| TC-08-D10 | Leaving the page during a run doesn't stop it | integration | UI | billing-card.spec.js::TC-08-D10 | Planned |
| TC-08-D11 | A household added during the run is not billed by it and is listed under late additions | stale reference | API | billing-run.spec.js::TC-08-D11 | Planned · *provisional* |
| TC-08-D12 | A household deactivated during the run has at most one bill | stale reference | API | billing-run.spec.js::TC-08-D12 | Planned |
| TC-08-D13 | A run that bills fewer than planned still completes and says what it did | boundary | API | billing-run.spec.js::TC-08-D13 | Planned |
| TC-08-D14 | 700 households finish within one task's time | integration | API (staging) | billing-load.staging.spec.js::TC-08-D14 | Planned |
| TC-08-D15 | A household reactivated during the run is skipped even if active when its page is read, and is listed under late additions | stale reference | API | billing-run.spec.js::TC-08-D15 | Planned · *provisional* |
| TC-08-D16 | A household whose `activeSince` equals the run's `startedAt` is billed | boundary | Unit | shared/domain/billingEligibility.test.js::TC-08-D16 | Planned |
| TC-08-D17 | A household deactivated after its page was read but before its own transaction gets no bill | stale reference | API | billing-run.spec.js::TC-08-D17 | Planned · *provisional* |
| TC-08-E1 | Pressing "Generate billing" twice quickly makes 623 bills | concurrency | Unit | web/src/features/collections/billing-controller.test.js::TC-08-E1 | Planned |
| TC-08-E2 | Two treasurers pressing at once start one run; the second sees "December 2026 is already being billed." | concurrency | UI | billing-two-treasurers.spec.js::TC-08-E2 | Planned |
| TC-08-E3 | Starting a completed period is refused with "December 2026 is already billed." | negative | Unit | web/src/features/collections/billing-controller.test.js::TC-08-E3 | Planned |
| TC-08-E4 | Ten parallel starts create one run and 623 bills | concurrency | API | billing-idempotency.spec.js::TC-08-E4 | Planned · *provisional* |
| TC-08-E5 | A notification is not duplicated by parallel starts | concurrency | API | billing-idempotency.spec.js::TC-08-E5 | Planned · *provisional* |
| TC-08-E6 | Two treasurers pressing "Continue billing" at once start one worker | concurrency | API | billing-idempotency.spec.js::TC-08-E6 | Planned |
| TC-08-E7 | "Continue" while a live worker holds the lease is refused | negative | API | billing-idempotency.spec.js::TC-08-E7 | Planned · *provisional* |
| TC-08-E8 | "Continue" on a completed or non-existent run is refused | negative | API | billing-idempotency.spec.js::TC-08-E8 | Planned |
| TC-08-E9 | A stale tab showing "Continue billing" after someone else continued | stale reference | Unit | web/src/features/collections/billing-controller.test.js::TC-08-E9 | Planned |
| TC-08-E10 | "Generate" on a stopped run is refused as already being billed | negative | API | billing-start.spec.js::TC-08-E10 | Planned |
| TC-08-E11 | The server refuses starting a completed period and creates nothing | negative | API | billing-start.spec.js::TC-08-E11 | Planned |
| TC-08-F1 | With no progress for 5 minutes after 410 of 623, the card shows the stopped line with "Continue billing" | happy | UI | billing-card.spec.js::TC-08-F1 | Planned |
| TC-08-F2 | "Continue billing" creates the remaining 213 bills | happy | API | billing-resume.spec.js::TC-08-F2 | Planned |
| TC-08-F3 | After resuming, exactly 623 bills exist | data integrity | API | billing-resume.spec.js::TC-08-F3 | Planned |
| TC-08-F4 | After resuming, each balance went up by ₱1,800.00 exactly once | data integrity | API | billing-resume.spec.js::TC-08-F4 | Planned · *provisional* |
| TC-08-F5 | A resumed run gives nobody a second notification | data integrity | API | billing-resume.spec.js::TC-08-F5 | Planned · *provisional* |
| TC-08-F6 | A worker killed in the middle of one household leaves that household all-or-nothing | data integrity | API | billing-resume.spec.js::TC-08-F6 | Planned |
| TC-08-F7 | The heartbeat threshold: 4 minutes 59 seconds is still running; 5 minutes 1 second is stopped | boundary | Unit | shared/domain/billingLease.test.js::TC-08-F7 | Planned |
| TC-08-F8 | A stale heartbeat older than 10 minutes raises the owner's alert | integration | Manual (staging) | Manual: alerting policy on staging::TC-08-F8 | Planned |
| TC-08-F9 | A paused worker that wakes after Continue started a second worker stops at its next page | concurrency | API | billing-resume.spec.js::TC-08-F9 | Planned · *provisional* |
| TC-08-F10 | After a worker crash, the task queue's automatic retry resumes from the cursor and raises totals once | data integrity | API | billing-resume.spec.js::TC-08-F10 | Planned |
| TC-08-F11 | `continueBillingRun` is refused at 4 minutes 59 seconds without a heartbeat and accepted at 5 minutes 1 second | boundary | Unit | shared/domain/billingLease.test.js::TC-08-F11 | Planned · *provisional* |
| TC-08-F12 | A worker stopped after writing the month total but before `completed` writes one `billing.run` entry on retry | data integrity | API | billing-resume.spec.js::TC-08-F12 | Planned |
| TC-08-G1 | A rate change during the run doesn't change any of its bills | stale reference | API | billing-run.spec.js::TC-08-G1 | Planned |
| TC-08-G2 | The next period's preview uses the new rate | integration | Unit | web/src/features/collections/billing-preview.test.js::TC-08-G2 | Planned |
| TC-08-G3 | A resumed run uses the snapshot, not the current rate | stale reference | API | billing-resume.spec.js::TC-08-G3 | Planned |
| TC-08-H1 | Each linked person gets "Your December 2026 statement is ready: ₱1,800.00 due Dec 31, 2026." | integration | API | billing-notifications.spec.js::TC-08-H1 | Planned |
| TC-08-H2 | A household with nobody linked gets a bill and no notification | boundary | API | billing-notifications.spec.js::TC-08-H2 | Planned |
| TC-08-H4 | Two people in one household each get their own notification | happy | API | billing-notifications.spec.js::TC-08-H4 | Planned |
| TC-08-H5 | Nobody gets a notification about another household | security | API | billing-notifications.spec.js::TC-08-H5 | Planned |
| TC-08-H6 | People still linked to a deactivated household get no bill and no billing notification | negative | API | billing-notifications.spec.js::TC-08-H6 | Planned |
| TC-08-H7 | A treasurer who is a homeowner gets her household's statement notification | boundary | API | billing-notifications.spec.js::TC-08-H7 | Planned |
| TC-08-H8 | A person removed from a household before the run gets no notification | security | API | billing-notifications.spec.js::TC-08-H8 | Planned |
| TC-08-H9 | At 9:00 AM Manila on Dec 1, every treasurer gets "December 2026 isn't billed yet. Open Collections to generate it." | happy | API | billing-reminder.spec.js::TC-08-H9 | Planned |
| TC-08-H10 | The reminder is sent once per period | concurrency | API | billing-reminder.spec.js::TC-08-H10 | Planned · NG-4 part held · *provisional* |
| TC-08-H11 | No reminder when the run already exists | negative | Unit | shared/domain/billingReminder.test.js::TC-08-H11 | Planned |
| TC-08-H12 | The admin office, board and homeowners get no reminder | security | API | billing-reminder.spec.js::TC-08-H12 | Planned |
| TC-08-H13 | The reminder runs at 9:00 Manila, not 9:00 UTC | boundary | Unit | shared/domain/billingReminder.test.js::TC-08-H13 | Planned |
| TC-08-H14 | A removed treasurer gets no reminder | security | API | billing-reminder.spec.js::TC-08-H14 | Planned |
| TC-08-H15 | A late bill sends each linked person of the household "Your December 2026 statement is ready: ₱1,800.00 due Dec 31, 2026." | integration | API | billing-notifications.spec.js::TC-08-H15 | Planned |
| TC-08-H16 | The statement notification amount is the household's bill, not the household's balance | data integrity | API | billing-notifications.spec.js::TC-08-H16 | Planned |
| TC-08-H17 | The unread count rises by one per new notification | integration | API (`exclusive`) | billing-notifications-unread.exclusive.spec.js::TC-08-H17 | Planned |
| TC-08-H18 | A run stopped before 9:00 on the 1st sends every treasurer "December 2026 billing stopped at 410 of 623. Open Collections to finish it." | happy | API | billing-reminder.spec.js::TC-08-H18 | Planned |
| TC-08-H19 | The stopped-run reminder is sent once per period | concurrency | API | billing-reminder.spec.js::TC-08-H19 | Planned · *provisional* |
| TC-08-H20 | A run still progressing at 9:00 gets no reminder of either kind | negative | Unit | shared/domain/billingReminder.test.js::TC-08-H20 | Planned |
| TC-08-H21 | At 9:00 a heartbeat 4 minutes 59 seconds old sends no stopped reminder; 5 minutes 1 second old sends one | boundary | Unit | shared/domain/billingReminder.test.js::TC-08-H21 | Planned |
| TC-08-H22 | A stopped run gets the stopped reminder, not "isn't billed yet" | negative | Unit | shared/domain/billingReminder.test.js::TC-08-H22 | Planned |
| TC-08-H23 | Pressing "Bill for December 2026" twice sends the household's people one notification each | concurrency | API | billing-notifications.spec.js::TC-08-H23 | Planned |
| TC-08-H24 | A late bill for a household with nobody linked creates the bill and no notification | boundary | API | billing-notifications.spec.js::TC-08-H24 | Planned |
| TC-08-H25 | On Jan 1 with December never billed, each treasurer gets one reminder naming December 2026 | boundary | Unit | shared/domain/billingReminder.test.js::TC-08-H25 | Planned · NG-4 part held |
| TC-08-H26 | In a "-prod" project before go-live, no billing reminder is written | negative | API | billing-reminder.spec.js::TC-08-H26 | Planned · NG-3 part held |
| TC-08-I1 | A household added after the period was billed gets no bill automatically | negative | API | billing-late-additions.spec.js::TC-08-I1 | Planned |
| TC-08-I2 | The card lists it: "1 household added since December 2026 was billed: Blk 8 Lot 2" | usability | UI (staging) | billing-late-additions.staging.spec.js::TC-08-I2 | Planned |
| TC-08-I3 | "Bill for December 2026" asks "Bill Blk 8 Lot 2 ₱1,800.00 for December 2026, due Dec 31, 2026?" | usability | Unit | shared/domain/billingCopy.test.js::TC-08-I3 | Planned |
| TC-08-I4 | Confirming creates one December bill and updates the household | happy | API | billing-late-additions.spec.js::TC-08-I4 | Planned · *provisional* |
| TC-08-I5 | Pressing it again does not create a second bill | concurrency | API | billing-late-additions.spec.js::TC-08-I5 | Planned |
| TC-08-I6 | The late bill is logged | integration | API | billing-audit.spec.js::TC-08-I6 | Planned |
| TC-08-I7 | "Don't bill" asks "Don't bill Blk 8 Lot 2 for December 2026? It will be billed with everyone from January 2027." | usability | Unit | shared/domain/billingCopy.test.js::TC-08-I7 | Planned |
| TC-08-I8 | Confirming "Don't bill" removes it from the list with no bill | happy | API | billing-late-additions.spec.js::TC-08-I8 | Planned · *provisional* |
| TC-08-I9 | A skipped household is billed with everyone the next month | integration | API | billing-late-additions.spec.js::TC-08-I9 | Planned |
| TC-08-I10 | The skip is logged | integration | API | billing-audit.spec.js::TC-08-I10 | Planned |
| TC-08-I11 | A household reactivated after the period was billed is listed for that period only | boundary | API | billing-late-additions.spec.js::TC-08-I11 | Planned |
| TC-08-I12 | A household added before the run is billed with everyone | happy | API | billing-run.spec.js::TC-08-I12 | Planned |
| TC-08-I13 | Several late additions are listed together | boundary | Unit | shared/domain/billingCopy.test.js::TC-08-I13 | Planned |
| TC-08-I15 | A late bill after the rate changed uses the period's run snapshot, ₱1,800.00 | boundary | API | billing-late-additions.spec.js::TC-08-I15 | Planned |
| TC-08-I16 | A household deactivated and reactivated after it was already billed is not listed again | boundary | API | billing-late-additions.spec.js::TC-08-I16 | Planned |
| TC-08-I17 | The late-additions list appears only after a period is billed | boundary | Unit | web/src/features/collections/billing-card.test.js::TC-08-I17 | Planned |
| TC-08-I18 | `billHousehold` refuses any period but the latest billed one | security | API | billing-late-additions.spec.js::TC-08-I18 | Planned · *provisional* |
| TC-08-I19 | `billHousehold` refuses a household that already has the bill, or is inactive | negative | API | billing-late-additions.spec.js::TC-08-I19 | Planned |
| TC-08-I20 | `skipLateBill` refuses an already-billed household | negative | API | billing-late-additions.spec.js::TC-08-I20 | Planned |
| TC-08-I21 | Two treasurers choose "Bill" and "Don't bill" at once | concurrency | API | billing-late-additions.spec.js::TC-08-I21 | Planned |
| TC-08-I22 | A late bill raises December's month total by ₱1,800.00 exactly once | data integrity | API | billing-late-additions.spec.js::TC-08-I22 | Planned · *provisional* |
| TC-08-I23 | On Jan 1 the January preview lists an undecided late addition: "Decide on 1 household added since December 2026 was billed before generating January 2027 billing: Blk 8 Lot 2" | usability | Unit | web/src/features/collections/billing-preview.test.js::TC-08-I23 | Planned |
| TC-08-I24 | "Generate billing" stays disabled while a late addition is undecided | negative | Unit | web/src/features/collections/billing-preview.test.js::TC-08-I24 | Planned |
| TC-08-I25 | The server refuses a January run while a December late addition is undecided | security | API | billing-start.spec.js::TC-08-I25 | Planned · *provisional* |
| TC-08-I26 | Pressing "Bill for December 2026" in the January preview bills December and then lets January start | happy | UI | billing-late-additions.spec.js::TC-08-I26 | Planned |
| TC-08-I27 | Pressing "Don't bill" in the January preview skips December and then lets January start | happy | API | billing-late-additions.spec.js::TC-08-I27 | Planned |
| TC-08-I28 | Three undecided late additions read "Decide on 3 households added since December 2026 was billed before generating January 2027 billing: …" | boundary | Unit | web/src/features/collections/billing-preview.test.js::TC-08-I28 | Planned |
| TC-08-I29 | A household added on Jan 2, before January is billed, is a December late addition that must be decided first | boundary | API | billing-late-additions.spec.js::TC-08-I29 | Planned |
| TC-08-I30 | The first run ever is not blocked by households that have never been billed | boundary | API | billing-start.spec.js::TC-08-I30 | Planned |
| TC-08-I31 | `billHousehold` and `skipLateBill` for a period are refused while that period's run is running or stopped | negative | API | billing-late-additions.spec.js::TC-08-I31 | Planned · NG-7 part held · *provisional* |
| TC-08-J1 | Checking the file reports "623 rows: 610 ready, 13 with problems" with each problem row | happy | UI | billing-opening.spec.js::TC-08-J1 | Planned |
| TC-08-J2 | Checking saves nothing to households or bills | negative | API | billing-opening.spec.js::TC-08-J2 | Planned |
| TC-08-J3 | A negative row reads "Blk 6 Lot 4: credit of ₱1,200.00" | boundary | Unit | shared/domain/openingBalances.test.js::TC-08-J3 | Planned |
| TC-08-J4 | A lot not in the directory reads "Blk 99 Lot 1 isn't in the directory." | negative | Unit | shared/domain/openingBalances.test.js::TC-08-J4 | Planned |
| TC-08-J5 | A bad amount reads "Amount must be a number, like 5400.00" | negative | Unit | shared/domain/openingBalances.test.js::TC-08-J5 | Planned |
| TC-08-J6 | A lot listed twice reads "{lot} appears twice in the file." | negative | Unit | shared/domain/openingBalances.test.js::TC-08-J6 | Planned |
| TC-08-J7 | A negative or non-whole months owed is a problem row | negative | Unit | shared/domain/openingBalances.test.js::TC-08-J7 | Planned · NG-2 part held |
| TC-08-J8 | Loading creates one "Balance before December 2026" line per positive amount | happy | API | billing-opening.spec.js::TC-08-J8 | Blocked: treasurer (first period, "as of" date) · *provisional* |
| TC-08-J9 | An opening balance counts as overdue from the "as of" date | integration | Unit | shared/domain/ledger.test.js::TC-08-J9 | Blocked: treasurer ("as of" date) |
| TC-08-J10 | A negative amount is stored as credit, not as a bill | data integrity | API | billing-opening.spec.js::TC-08-J10 | Planned · *provisional* |
| TC-08-J11 | Months owed, where given, is stored | data integrity | API | billing-opening.spec.js::TC-08-J11 | Planned |
| TC-08-J12 | Households not in the file start at ₱0.00 | boundary | API | billing-opening.spec.js::TC-08-J12 | Planned |
| TC-08-J13 | After loading, "Load opening balances" is gone and the server refuses a second load | negative | API | billing-opening.spec.js::TC-08-J13 | Planned |
| TC-08-J14 | Pressing "Load 610 opening balances" twice loads once | concurrency | API | billing-opening.spec.js::TC-08-J14 | Planned |
| TC-08-J15 | "Start with everyone at ₱0.00" asks "Start every household at ₱0.00? You won't be able to load opening balances afterwards." | happy | Unit | shared/domain/billingCopy.test.js::TC-08-J15 | Planned |
| TC-08-J16 | Confirming start-at-zero hides the load and makes the first billing available | happy | API | billing-opening.spec.js::TC-08-J16 | Blocked: treasurer (first period) · *provisional* |
| TC-08-J17 | Opening balances can't be loaded once any period is billed | negative | API | billing-opening.spec.js::TC-08-J17 | Planned |
| TC-08-J18 | An amount of 0.00 reads "Blk 3 Lot 9: nothing owed, no line added" and stores nothing | boundary | API | billing-opening.spec.js::TC-08-J18 | Planned · NG-6 part held |
| TC-08-J19 | The shared peso parser accepts a peso sign, thousands commas and spaces, and refuses three decimals | negative | Unit | shared/domain/money.test.js::TC-08-J19 | Planned |
| TC-08-J20 | A row for a deactivated household is ready and marked "(inactive)" | boundary | Unit | shared/domain/openingBalances.test.js::TC-08-J20 | Planned |
| TC-08-J21 | Loading raises an owing household's billed total and balance by the opening amount, in the same transaction | data integrity | API | billing-opening.spec.js::TC-08-J21 | Planned |
| TC-08-J22 | An amount of ₱1,000,000.00 is accepted; ₱1,000,000.01 reads "Amount can't be more than ₱1,000,000.00. Check the amount." | boundary | Unit | shared/domain/openingBalances.test.js::TC-08-J22 | Planned |
| TC-08-J23 | The check result is kept for 30 days then deleted | data integrity | API | billing-opening.spec.js::TC-08-J23 | Planned |
| TC-08-J24 | Only the treasurer can check, load or start at zero | security | API | billing-roles.spec.js::TC-08-J24 | Planned |
| TC-08-J25 | The opening entry is logged once with its count | integration | API | billing-audit.spec.js::TC-08-J25 | Planned |
| TC-08-J26 | The commit button reads "Load {r} opening balances" from the check result | usability | Unit | shared/domain/billingCopy.test.js::TC-08-J26 | Planned |
| TC-08-J27 | "Start with everyone at ₱0.00" twice, or after a load, changes nothing more | concurrency | API | billing-opening.spec.js::TC-08-J27 | Planned |
| TC-08-J28 | Loading and starting at zero at the same time from two sessions | concurrency | API | billing-opening.spec.js::TC-08-J28 | Planned |
| TC-08-J29 | An opening credit lowers the household's balance only | data integrity | API | billing-opening.spec.js::TC-08-J29 | Planned |
| TC-08-J30 | Opening lines are not added to any month's total | data integrity | API | billing-opening.spec.js::TC-08-J30 | Planned |
| TC-08-J31 | Loading opening balances leaves `billedThrough` unchanged | data integrity | API | billing-opening.spec.js::TC-08-J31 | Planned |
| TC-08-J32 | After loading, the directory and the statement agree: Blk 3 Lot 9 ₱9,000.00; Blk 6 Lot 4 ₱0.00 with ₱1,200.00 credit | integration | UI | billing-opening.spec.js::TC-08-J32 | Planned · NG-1 part held |
| TC-08-J33 | Choosing an .xlsx file shows "Save your spreadsheet as CSV (comma separated), then upload that file." and checks nothing | negative | Unit | shared/domain/openingBalances.test.js::TC-08-J33 | Planned |
| TC-08-J34 | Headings are matched in any order and any case | boundary | Unit | shared/domain/openingBalances.test.js::TC-08-J34 | Planned |
| TC-08-J35 | A Phase column is used when lots are keyed by phase | boundary | Unit | shared/domain/openingBalances.test.js::TC-08-J35 | Planned |
| TC-08-J36 | Months owed on a credit row reads "Months owed can't be given for a credit." | negative | Unit | shared/domain/openingBalances.test.js::TC-08-J36 | Planned |
| TC-08-J37 | Months owed 0 is stored as 0; a blank months owed stores none | boundary | API | billing-opening.spec.js::TC-08-J37 | Planned |
| TC-08-J38 | Months owed 999 is accepted; 1000 is a problem row | boundary | Unit | shared/domain/openingBalances.test.js::TC-08-J38 | Planned · NG-2 part held |
| TC-08-J39 | The opening balances card tells the treasurer to save as CSV and names the columns | usability | Unit | shared/domain/billingCopy.test.js::TC-08-J39 | Planned |
| TC-08-J40 | A deactivated household's loaded opening balance shows on its statement | integration | API | billing-opening.spec.js::TC-08-J40 | Planned |
| TC-08-J41 | An opening load interrupted after some households is finished by retrying the same check result, once per household | data integrity | API | billing-opening.spec.js::TC-08-J41 | Planned · *provisional* |
| TC-08-K1 | The treasurer's start, continue, late-bill and skip calls are allowed | security | API | billing-roles.spec.js::TC-08-K1 | Planned |
| TC-08-K2 | The admin office doesn't see Collections or "Generate billing" | navigation | UI | billing-access.spec.js::TC-08-K2 | Planned |
| TC-08-K3 | The billing functions refuse the admin office | security | API | billing-roles.spec.js::TC-08-K3 | Planned |
| TC-08-K4 | Firestore refuses any bill written from any browser | security | API | rules-billing.spec.js::TC-08-K4 | Planned |
| TC-08-K5 | No client can write runs, totals, `billedThrough` or billing config | security | API | rules-billing.spec.js::TC-08-K5 | Planned · *provisional* |
| TC-08-K6 | The board's calls are refused | security | API | billing-roles.spec.js::TC-08-K6 | Planned |
| TC-08-K7 | Homeowner and guard calls are refused | security | API | billing-roles.spec.js::TC-08-K7 | Planned |
| TC-08-K8 | A removed treasurer with a valid token, and a claim without a staff document, are refused | security | API | billing-roles.spec.js::TC-08-K8 | Planned |
| TC-08-K9 | A homeowner reads her own household's bills and not another's | security | API | rules-billing.spec.js::TC-08-K9 | Planned |
| TC-08-K10 | Homeowners and guards can't read run records, monthly totals or billing configuration | security | API | rules-billing.spec.js::TC-08-K10 | Planned |
| TC-08-K11 | The board can read the run record for the card | security | API | rules-billing.spec.js::TC-08-K11 | Planned |
| TC-08-K12 | The admin office reads `config/billing` but not run records or monthly totals | security | API | rules-billing.spec.js::TC-08-K12 | Planned |
| TC-08-K13 | The board and the treasurer read monthly totals and billing configuration | security | API | rules-billing.spec.js::TC-08-K13 | Planned |
| TC-08-L1 | In a "-prod" project without go-live, a run is refused with "Billing isn't switched on for this portal yet. Ask the developer." | negative | API | billing-go-live.spec.js::TC-08-L1 | Planned · *provisional* |
| TC-08-L2 | With `config/billing.goLive` set, the same project bills | happy | API | billing-go-live.spec.js::TC-08-L2 | Planned |
| TC-08-L3 | Staging and emulator projects bill without go-live | boundary | Unit | shared/domain/billingStart.test.js::TC-08-L3 | Planned |
| TC-08-L5 | In a "-prod" project without go-live, `billHousehold` is refused with the not-live message | negative | API | billing-go-live.spec.js::TC-08-L5 | Planned |
| TC-08-L6 | In a "-prod" project without go-live, `skipLateBill` is refused | negative | API | billing-go-live.spec.js::TC-08-L6 | Planned |
| TC-08-L7 | In a "-prod" project without go-live, "Continue billing" is refused | negative | API | billing-go-live.spec.js::TC-08-L7 | Planned |
| TC-08-L8 | In a "-prod" project without go-live, opening balances and "Start with everyone at ₱0.00" are allowed | boundary | API | billing-go-live.spec.js::TC-08-L8 | Planned |
| TC-08-L9 | The go-live script prints the project and sets go-live only after typed confirmation | negative | API | billing-go-live.spec.js::TC-08-L9 | Planned |
| TC-08-L10 | Switching billing on is logged "Developer {name} switched billing on for this portal" | integration | API | billing-go-live.spec.js::TC-08-L10 | Planned |
| TC-08-M1 | The run is logged once with count and total | integration | API | billing-audit.spec.js::TC-08-M1 | Planned |
| TC-08-M2 | A resumed run writes no second run entry | data integrity | API | billing-resume.spec.js::TC-08-M2 | Planned |
| TC-08-M3 | Start at zero is logged | integration | API | billing-audit.spec.js::TC-08-M3 | Planned |
| TC-08-M4 | No per-bill entries are written | data integrity | API (`exclusive`) | billing-audit-count.exclusive.spec.js::TC-08-M4 | Planned |
| TC-08-N1 | The directory balance changes from "—" after the first run | integration | Unit | web/src/features/households/household-balance.test.js::TC-08-N1 | Planned · NG-1 part held |
| TC-08-N2 | The homeowner's statement shows the December line | integration | Journey | billing-run.journey.spec.js::TC-08-N2 | Planned |
| TC-08-N3 | Before any run, the statement reads "No bills yet…" | boundary | Unit | web/src/features/dues/statement-view.test.js::TC-08-N3 | Planned |
| TC-08-N4 | Stored household totals equal the sum of the household's bills | data integrity | API | billing-integrity.spec.js::TC-08-N4 | Planned |
| TC-08-N5 | An opening balance and the first bill add up on the statement | integration | Unit | shared/domain/ledger.test.js::TC-08-N5 | Planned |
| TC-08-N6 | Opening credit pays the first bill | integration | Unit | shared/domain/ledger.test.js::TC-08-N6 | Planned |
| TC-08-P1 | Collections opens on the Monthly billing card for the treasurer | navigation | UI | billing-card.spec.js::TC-08-P1 | Planned |
| TC-08-P2 | Homeowner and guard opening the Collections address see the no-access page | navigation | UI | billing-access.spec.js::TC-08-P2 | Planned |
| TC-08-P3 | Reloading during a run shows the server's progress | navigation | UI | billing-card.spec.js::TC-08-P3 | Planned |
| TC-08-P4 | A second treasurer opening Collections mid-run sees the progress, not a button | navigation | Unit | web/src/features/collections/billing-card.test.js::TC-08-P4 | Planned |
| TC-08-P5 | The reminder opens Collections; the statement notification opens Dues & Payments | navigation | API | billing-reminder.spec.js::TC-08-P5 | Planned |
| TC-08-P6 | Cancel in each confirm returns focus to the button that opened it | navigation | UI | billing-card.spec.js::TC-08-P6 | Planned |
| TC-08-P7 | After "Generate billing" the treasurer stays on the card | navigation | UI | billing-card.spec.js::TC-08-P7 | Planned |
| TC-08-P8 | An announcement pop-up during a run doesn't stop the run or the progress | navigation | UI | billing-card.spec.js::TC-08-P8 | Planned (needs REQ-017, S3) |
| TC-08-P9 | The board opens Collections from its own menu, and Collections is highlighted | navigation | UI | billing-access.spec.js::TC-08-P9 | Planned |
| TC-08-P10 | A board member reloading Collections stays on the read-only card | navigation | UI | billing-access.spec.js::TC-08-P10 | Planned |
| TC-08-P11 | The stopped-run reminder opens Collections on the stopped card with "Continue billing" | navigation | API | billing-reminder.spec.js::TC-08-P11 | Planned |
| TC-08-P12 | A backdrop click or Escape on the late-bill confirm creates no bill and leaves the row as it was | negative | UI | billing-late-additions.spec.js::TC-08-P12 | Planned |
| TC-08-P13 | A backdrop click or Escape on the "Don't bill" confirm skips nothing | negative | UI | billing-late-additions.spec.js::TC-08-P13 | Planned |
| TC-08-P14 | A backdrop click or Escape on the start-at-zero confirm closes nothing | negative | UI | billing-opening.spec.js::TC-08-P14 | Planned |
| TC-08-Q1 | The card works at 375 px with a full-width button | usability | UI (mobile) | billing-phone.spec.js::TC-08-Q1 | Planned |
| TC-08-Q2 | Progress is text and is announced politely | usability | UI | billing-card.spec.js::TC-08-Q2 | Planned |
| TC-08-Q3 | Every disabled button shows its reason as visible text beside it | usability | UI | billing-card.spec.js::TC-08-Q3 | Planned |
| TC-08-Q4 | Late-addition rows at 375 px: one row per lot with two tappable buttons | usability | UI (mobile) | billing-phone.spec.js::TC-08-Q4 | Planned |
| TC-08-Q5 | Problem rows are readable on a phone | usability | UI (mobile) | billing-phone.spec.js::TC-08-Q5 | Planned |
| TC-08-Q6 | Every action button shows its in-flight label and is disabled | usability | Unit | web/src/features/collections/billing-controller.test.js::TC-08-Q6 | Planned |
| TC-08-Q7 | The preview figures are text | usability | UI | billing-card.spec.js::TC-08-Q7 | Planned |
| TC-08-Q8 | The layout stays stable when the progress line replaces the button | usability | UI | billing-card.spec.js::TC-08-Q8 | Planned |
| TC-08-Q9 | Contrast is at least 4.5:1 | usability | UI | billing-card.spec.js::TC-08-Q9 | Planned |
| TC-08-Q10 | Pressing "Generate billing" while offline | negative | UI | billing-card.spec.js::TC-08-Q10 | Planned |
| TC-08-Q11 | The overdue-at-once warning is text inside the dialog and is read with it | usability | UI | billing-card.spec.js::TC-08-Q11 | Planned |
| TC-08-Q12 | The undecided late additions in the preview work at 375 px | usability | UI (mobile) | billing-phone.spec.js::TC-08-Q12 | Planned |
| TC-08-Q13 | The "Decide on…" line is the visible, associated reason for the disabled "Generate billing" | usability | UI | billing-late-additions.spec.js::TC-08-Q13 | Planned |
| TC-08-R1 | Period, date and money formats match the rest of the app | usability | Unit | shared/domain/billingCopy.test.js::TC-08-R1 | Planned |
| TC-08-R2 | The mock-up's wording is gone | usability | Unit | shared/domain/billingCopy.test.js::TC-08-R2 | Planned |
| TC-08-R3 | The preview promises corrections that REQ-046 provides | usability | Manual | Manual: release-gate check::TC-08-R3 | Blocked: REQ-046 (no plan yet) |
| TC-08-R4 | "Upload CSV file" is the only upload wording; "Upload spreadsheet" is gone | usability | Unit | shared/domain/billingCopy.test.js::TC-08-R4 | Planned |
| TC-08-R5 | "household(s)" never appears; every count uses the singular or plural form | usability | Unit | shared/domain/billingCopy.test.js::TC-08-R5 | Planned |
| TC-08-S1 | Households created by `createHousehold` and by import have `billedThrough` "" | back-compat | API | billing-backfill.spec.js::TC-08-S1 | Planned · *provisional* |
| TC-08-S2 | After the back-fill script, the data check reports 0 households without `billedThrough` | back-compat | API | billing-backfill.spec.js::TC-08-S2 | Planned |
| TC-08-S3 | Bills are never changed or deleted after creation | data integrity | API | billing-integrity.spec.js::TC-08-S3 | Planned |
| TC-08-S4 | Each household has at most one bill per period | data integrity | API (`exclusive`) | billing-integrity.exclusive.spec.js::TC-08-S4 | Planned |
| TC-08-S5 | No inactive household gets a bill for a period it was inactive for the whole run | data integrity | API | billing-integrity.spec.js::TC-08-S5 | Planned |
| TC-08-S6 | Run total, monthly total and the sum of bills agree | data integrity | API | billing-integrity.spec.js::TC-08-S6 | Planned · *provisional* |
| TC-08-S7 | `startBillingRun` is refused while any active household lacks `activeSince` or `billedThrough` | back-compat | API | billing-start.spec.js::TC-08-S7 | Planned · NG-5 part held · *provisional* |
| TC-08-S10 | The back-fill sets a missing `activeSince` to the household's `createdAt`, or else to the script's run time | data integrity | API | billing-backfill.spec.js::TC-08-S10 | Planned · NG-5 part held |
| TC-08-S8 | The back-fill sets `billedThrough` "" only where the field is missing | data integrity | API | billing-backfill.spec.js::TC-08-S8 | Planned |
| TC-08-S9 | Running the back-fill twice changes nothing the second time | data integrity | API | billing-backfill.spec.js::TC-08-S9 | Planned |
| TC-08-X1 | 30 minutes trying to bill a household twice | exploratory | Manual | Manual: exploratory charter::TC-08-X1 | Planned |
| TC-08-X2 | 20 minutes with a messy opening-balance spreadsheet | exploratory | Manual | Manual: exploratory charter::TC-08-X2 | Planned |
| TC-08-X3 | 15 minutes running billing from a phone | exploratory | Manual | Manual: exploratory charter (phone)::TC-08-X3 | Planned |

## TC-09 Statement of account (REQ-009): planned for the real app

Triaged by QE from [TC-09](TC-09-statement-of-account-v1.md) v1.1 (owner-approved 2026-12-07, REQ-009 r6) on 2026-12-07. Like TC-01 to TC-04's rows, these target the **real app** (Firestore and Functions on the Emulator Suite, plus staging for the composite index), which doesn't exist yet, and development is on hold, so nothing is automated. Each row is:

- **Planned**;
- or **Blocked** on the item it names: REQ-046 r2 alignment (REQ-046 was approved after this plan and changes C7, C8, I4 and J12; TC-09 finding 1), NG-3, NG-7 (lot-wide void detection: `voidedCount` or a `limit(1)` query, owner to decide), or DEF-001.

**NG-n part held** marks a row where one named part waits on a new BA gap; the rest of the row is automated now. *provisional* marks a row that rests on a REQ-009 data change SA-001 r3 Final doesn't carry yet (one stored paid total, `paymentPrivate`, the `kind` index, `billAdjustments`, the read budget). *Sol Arch to confirm* marks a row on r5's refresh and midnight-timer rule. **Pending DPO (not blocking)** follows the plan: those rows run as written. **two zones** rows run under Asia/Manila and UTC.

Reasons, the Unit list for Dev (with the mutation-check note), the locator contract and the automation order are in TC-09's **QE triage** section. Unit files are Dev's, under `shared/domain/` and `web/src/features/dues/` (paths anticipated from SA-001 §9). API specs live in `tests/specs/api/`, the staging spec in `tests/specs/staging/`, and UI specs in `tests/specs/ui/`.

| Layer | Cases | Share of automated | Blocked | NG-n part held |
|---|---|---|---|---|
| Unit | 127 (1 `exclusive`: F7) | 72% | 12 | 6 |
| API | 21 (1 on staging) | 12% | 5 | 2 |
| UI | 28 (2 `mobile`) | 16% | 2 | 2 |
| Journey | 0 | 0% | 0 | 0 |
| Manual | 3 (1 staging) | — | 0 | 0 |
| **Total** | **179** | | **19** | **10** |

160 rows are runnable once the app exists. 19 rows are *provisional*, 14 are *Sol Arch to confirm*, and 6 are Pending DPO. UI is 15.6% of live rows, one case over the 15% line (TD-004). The reason, in TC-09's Shape section: 19 of the 28 are WCAG, responsive or navigation checks only a browser can show, and the other 9 are one wiring check per behaviour. H11 was retired in v1.1 and has no row.

**Gaps:** none. Every live case has one layer and a named test or manual run.

**Overlaps:**

- **Inside TC-09, at the same layer:** K2's summary clause with B7 (Unit); H3 with H6 (Unit); I3 with I9 (Unit). Each pair runs as one test reporting both ids (TC-09 finding 3).
- **Cross-plan candidates.** These were not edited in the other plans; each names the plan QE recommends should own the test, and the other id becomes a cross-reference reported by the same test.
  - **TC-15 (dashboard, triaged in parallel):**
    - TC-09-S1 ≡ TC-15-B10 and TC-15-C14 (dashboard equals statement in amount and overdue count). One Unit table over the shared `aging.js` and summary functions. **TC-15 owns**, because it depends on both screens.
    - TC-09-N2 ≈ TC-15-B5 (awaiting wording). One shared `awaitingLine()` at Unit. **TC-09 owns.**
    - TC-09-D3 ≈ TC-15-C5 (overdue by Manila date, not UTC). The same `dates.js` / `aging.js` boundary at Unit. **TC-09 owns.**
    - TC-09-F4 and TC-15-B11 (stored balance on a mismatch), and TC-09-E6 and TC-15-B12 (a new owner sees the full balance), apply the same rule on two screens. They are not duplicates while each screen has its own model. If Dev shares one summary function, run each pair as one test, owned by TC-09.
  - **TC-12 (approve or reject, not yet triaged):**
    - TC-09-F1 ≡ TC-12-C11 (an open statement updates live after approval). One UI two-context test. **TC-09 owns.**
    - TC-09-E3 ≈ TC-12-D7 and D8 (the rejection reason on the household's history, for both members). **TC-09 owns** the row at Unit. TC-12 owns the stored `reason` at API.
    - TC-09-N4 ≈ TC-12-D10 (the bell's reason text). **TC-12 owns** the API test; N4 reports in it.
    - TC-09-B5 ≈ TC-12-C21 (the "credit" wording after an over-payment). **TC-09 owns** the wording at Unit. TC-12 asserts the stored balance only.
  - **TC-14 (void, triaged in parallel):**
    - TC-09-R1 ≡ TC-14-F17 and TC-09-R3 ≡ TC-14-F18 (no note without a void; a rejection doesn't bring it up). Both rest on NG-7's flag. **TC-14 owns**, at API.
    - TC-09-R2 ≈ TC-14-F4 (the note appears after a void). **TC-09 owns** the UI check.
    - TC-09-B4 ≈ TC-14-P3 (the statement doesn't count a voided payment). **TC-09 owns** the ledger rule at Unit. TC-14 asserts `paidCentavos` at API.
    - TC-09-S3 ≈ TC-14-F9 (stored and worked-out balances agree after a void): see TC-08-N4.
  - **TC-08 (billing, triaged in parallel):**
    - TC-09-S3 ≡ TC-08-N4 (stored totals equal the sum of bills). One API integrity test. **TC-09 owns**, because it covers all four totals; TC-08-N4 and TC-14-F9 report in it.
    - TC-09-K1 ≡ TC-08-N3 ("No bills yet…" and ₱0.00). **TC-09 owns**, at Unit.
    - TC-09-L4 ≈ TC-08-P5 (the statement notification opens Dues & Payments). One UI test. **TC-08 owns**, because the notification is its own.
    - TC-09-D5 ≈ TC-08's end-of-February due-date rule. One `dates.js` Unit test. **TC-08 owns** the due-date computation; D5 adds the Mar 1 overdue check in the same test.
    - TC-09-C1 to C4 ≈ TC-08-N5, N6 and J32 (opening balance and credit on the statement). TC-08 owns the stored opening records (API). TC-09 owns how the statement renders them (Unit). They are related, not duplicates.
  - **TC-10 (submit, triaged in parallel):** TC-09-B2 and B3 ≈ TC-10-B3 (balance unchanged and the awaiting note after submitting). TC-10 owns the `pendingCentavos` write (API). TC-09 owns the note (Unit).
  - **TC-02 (already in this map), both at API:** TC-09-J2 ≡ TC-02-D1, TC-09-J4 ≡ TC-02-D3, TC-09-J7 ≡ TC-02-B38, and TC-09-J5 ≈ TC-02-B21 and B26. The TC-02 rows are blocked on BA gap 10. As with TC-04, **TC-09 keeps the tests** and the TC-02 rows become cross-references, if QA agrees.
  - **TC-04 (already in this map):**
    - TC-04-L4 (what a new owner sees of earlier receipts, blocked on decision 5) is re-expressed by TC-09-E5, E9, E16 and E17. TC-04-L6 (staff see the full history) is re-expressed by TC-09-I5 and I7. TC-04-L5 (the removed owner) overlaps TC-09-J8. **TC-09 owns** those claims; the TC-04 L rows can become cross-references.
    - TC-09-K10 relates to TC-04-K18 and K19 (the removal listener). They are different listeners, not duplicates.

**Smoke additions** (new rows, not TC-09 cases):

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| SMK-owner-statement | A linked homeowner opens Dues & Payments and sees the statement card with a balance summary (no page error, no ₱0.00 placeholder while loading) | happy | UI | smoke.spec.js::SMK-owner-statement | Planned |
| SMK-admin-statement | Admin office staff open a household from the directory, press "Statement", and the statement headed with the lot opens | happy | UI | smoke.spec.js::SMK-admin-statement | Planned |
| SMK-treasurer-statement | The treasurer does the same | happy | UI | smoke.spec.js::SMK-treasurer-statement | Planned |
| SMK-owner-statement-pdf | "Download PDF" produces a file for a fixture household with at least one bill | happy | UI | smoke.spec.js::SMK-owner-statement-pdf | Planned |

**Cases**

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-09-A1 | Approved payments pay the oldest periods first | happy | Unit | shared/domain/ledger.test.js::TC-09-A1 | Planned · two zones |
| TC-09-A2 | A period not yet due with some paid reads "Partly paid" with what is left | happy | Unit | shared/domain/ledger.test.js::TC-09-A2 | Planned · two zones |
| TC-09-A3 | A period not yet due with nothing paid reads "Unpaid" | happy | Unit | shared/domain/ledger.test.js::TC-09-A3 | Planned · two zones |
| TC-09-A4 | An overdue period that is partly paid reads "Overdue · ₱600.00 left" | happy | Unit | shared/domain/ledger.test.js::TC-09-A4 | Planned · two zones |
| TC-09-A5 | A fully paid period stays "Paid" after its due date | happy | Unit | shared/domain/ledger.test.js::TC-09-A5 | Planned |
| TC-09-A6 | No later period ever shows paid while an earlier one is not | data integrity | Unit | shared/domain/ledger.test.js::TC-09-A6 | Planned |
| TC-09-A7 | Credit left after paying everything is applied to a bill created later | integration | Unit | shared/domain/ledger.test.js::TC-09-A7 | Planned |
| TC-09-A8 | One centavo left keeps a period from reading "Paid" | boundary | Unit | shared/domain/ledger.test.js::TC-09-A8 | Planned |
| TC-09-A9 | Amounts with centavos add up exactly across many periods | data integrity | Unit | shared/domain/ledger.test.js::TC-09-A9 | Planned |
| TC-09-A10 | One overdue month reads "1 period overdue" (singular) | boundary | Unit | shared/domain/aging.test.js::TC-09-A10 | Planned · two zones |
| TC-09-A11 | Two overdue months and an overdue opening balance read "2 periods overdue and an earlier balance" | boundary | Unit | shared/domain/aging.test.js::TC-09-A11 | Planned · two zones |
| TC-09-A12 | Only the opening balance overdue reads "Earlier balance overdue" | boundary | Unit | shared/domain/aging.test.js::TC-09-A12 | Planned · two zones |
| TC-09-A13 | One overdue month and an overdue opening balance use the singular | boundary | Unit | shared/domain/aging.test.js::TC-09-A13 | Planned |
| TC-09-A14 | An opening credit line is never counted as overdue | negative | Unit | shared/domain/aging.test.js::TC-09-A14 | Planned · two zones |
| TC-09-B1 | The balance equals everything billed minus approved dues payments minus opening credit | data integrity | Unit | shared/domain/ledger.test.js::TC-09-B1 | Planned |
| TC-09-B2 | A pending payment does not lower the balance | happy | Unit | shared/domain/ledger.test.js::TC-09-B2 | Planned |
| TC-09-B3 | A pending amount shows the "awaiting approval" note | happy | Unit | web/src/features/dues/statement-summary.test.js::TC-09-B3 | Planned |
| TC-09-B4 | Rejected and void payments don't change the balance | negative | Unit | shared/domain/ledger.test.js::TC-09-B4 | Planned |
| TC-09-B5 | Paying more than billed shows credit, not a negative balance | happy | Unit | web/src/features/dues/statement-summary.test.js::TC-09-B5 | Planned |
| TC-09-B6 | An approved amenity fee payment does not reduce dues | negative | Unit | shared/domain/ledger.test.js::TC-09-B6 | Planned |
| TC-09-B7 | Exactly paid up reads "Balance ₱0.00 · Nothing overdue", not credit | boundary | Unit | web/src/features/dues/statement-summary.test.js::TC-09-B7 | Planned |
| TC-09-B8 | One centavo of credit reads "₱0.01 credit" | boundary | Unit | web/src/features/dues/statement-summary.test.js::TC-09-B8 | Planned |
| TC-09-B9 | A payment the treasurer rejected after it was pending removes the awaiting note | integration | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-B9 | Planned |
| TC-09-C1 | The opening balance is the oldest line and reads overdue | happy | Unit | web/src/features/dues/statement-lines.test.js::TC-09-C1 | Planned |
| TC-09-C2 | Payments pay off the opening balance before the first billed period | happy | Unit | shared/domain/ledger.test.js::TC-09-C2 | Planned |
| TC-09-C3 | Credit from before the portal is the oldest line | happy | Unit | web/src/features/dues/statement-lines.test.js::TC-09-C3 | Planned |
| TC-09-C4 | Opening credit pays the first bill like a payment | integration | Unit | shared/domain/ledger.test.js::TC-09-C4 | Planned |
| TC-09-C5 | A corrected bill shows the original amount and the correction | happy | Unit | web/src/features/dues/statement-lines.test.js::TC-09-C5 | Blocked: REQ-046 r2 alignment (QE finding 1) |
| TC-09-C6 | The balance counts the corrected amount | integration | Unit | shared/domain/ledger.test.js::TC-09-C6 | Blocked: REQ-046 r2 alignment (QE finding 1) |
| TC-09-C7 | A cancelled bill reads "Paid" with ₱0.00 left and is still listed | boundary | Unit | shared/domain/ledger.test.js::TC-09-C7 | Blocked: REQ-046 r2 alignment (QE finding 1) |
| TC-09-C8 | The treasurer's correction note is never shown to the homeowner | security | Unit | web/src/features/dues/statement-lines.test.js::TC-09-C8 | Blocked: REQ-046 r2 alignment (QE finding 1) |
| TC-09-C9 | Two corrections on one bill are listed one line each, in the order made | boundary | Unit | web/src/features/dues/statement-lines.test.js::TC-09-C9 | Blocked: REQ-046 r2 alignment (QE finding 1) |
| TC-09-C10 | Correction lines that don't add up to the bill's adjusted total are reported like a mismatch | data integrity | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-C10 | Blocked: REQ-046 r2 alignment (QE finding 1) · *provisional* |
| TC-09-D1 | At 11:59 PM Manila on the due date the period reads "Unpaid" | boundary | Unit | shared/domain/aging.test.js::TC-09-D1 | Planned · two zones |
| TC-09-D2 | At 12:00 AM Manila the next day the period reads "Overdue" | boundary | Unit | shared/domain/aging.test.js::TC-09-D2 | Planned · two zones |
| TC-09-D3 | Between midnight and 8 AM Manila (still the previous day in UTC) the period is overdue | boundary | Unit | shared/domain/aging.test.js::TC-09-D3 | Planned · two zones |
| TC-09-D4 | A device set to another time zone sees the same status | boundary | Unit | shared/domain/aging.test.js::TC-09-D4 | Planned · two zones |
| TC-09-D5 | February's due date is the last day of February, including a leap year | boundary | Unit | shared/domain/dates.test.js::TC-09-D5 | Planned · two zones |
| TC-09-D6 | "As of" shows the Manila date the statement was read | boundary | Unit | shared/domain/dates.test.js::TC-09-D6 | Planned · two zones |
| TC-09-D7 | A page left open across the due-date midnight flips to "Overdue" without a reload | boundary | UI | statement-midnight.spec.js::TC-09-D7 | Planned · *Sol Arch to confirm* · two zones |
| TC-09-D8 | The period label and due date use the glossary formats | usability | Unit | shared/domain/dates.test.js::TC-09-D8 | Planned |
| TC-09-D9 | The midnight recompute makes no Firestore reads | data integrity | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-D9 | Planned · *Sol Arch to confirm* · *provisional* · two zones |
| TC-09-D10 | The midnight recompute leaves a fully paid period "Paid" | negative | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-D10 | Planned · two zones |
| TC-09-D11 | The midnight timer re-arms: a page open across two midnights flips both times | boundary | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-D11 | Planned · *Sol Arch to confirm* · two zones |
| TC-09-D12 | A phone that slept, or a background tab, past midnight recomputes on resume | boundary | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-D12 | Planned · *Sol Arch to confirm* · two zones |
| TC-09-D13 | The midnight timer moves the on-screen "As of" date | boundary | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-D13 | Blocked: NG-3 · two zones |
| TC-09-E1 | A pending payment row shows the date paid, amount, last four of the reference and status | happy | Unit | web/src/features/dues/payment-row.test.js::TC-09-E1 | Planned |
| TC-09-E2 | A void payment is listed as "Void: {reason}" | happy | Unit | web/src/features/dues/payment-row.test.js::TC-09-E2 | Planned · NG-5 part held |
| TC-09-E3 | A rejected payment is listed with its reason | happy | Unit | web/src/features/dues/payment-row.test.js::TC-09-E3 | Planned |
| TC-09-E4 | An approved payment row shows its receipt number | happy | Unit | web/src/features/dues/payment-row.test.js::TC-09-E4 | Planned |
| TC-09-E5 | A payment submitted before the viewer joined shows date, amount and status only | security | Unit | web/src/features/dues/payment-row.test.js::TC-09-E5 | Planned · Pending DPO (not blocking) |
| TC-09-E6 | Payments from before the sale still count in the new owner's balance | integration | Unit | web/src/features/dues/statement-summary.test.js::TC-09-E6 | Planned |
| TC-09-E7 | A payment submitted at the exact moment of linking is not "before you joined" | boundary | Unit | web/src/features/dues/payment-row.test.js::TC-09-E7 | Planned |
| TC-09-E8 | The rule uses when the payment was submitted, not the date paid typed in | boundary | Unit | web/src/features/dues/payment-row.test.js::TC-09-E8 | Planned |
| TC-09-E9 | A member linked after the owner also sees the owner's earlier payments as "before you joined" | security | Unit | web/src/features/dues/payment-row.test.js::TC-09-E9 | Planned · Pending DPO (not blocking) |
| TC-09-E10 | A member who submitted a payment before re-joining still sees its details | security | Unit | web/src/features/dues/payment-row.test.js::TC-09-E10 | Planned |
| TC-09-E11 | The payments list shows the 10 newest, then "Show older payments" shows the rest | boundary | Unit | web/src/features/dues/payments-pager.test.js::TC-09-E11 | Planned |
| TC-09-E12 | No payments yet shows the empty copy | usability | Unit | web/src/features/dues/payments-pager.test.js::TC-09-E12 | Planned |
| TC-09-E13 | A re-linked member's exception covers only her own payments | negative | Unit | web/src/features/dues/payment-row.test.js::TC-09-E13 | Planned · Pending DPO (not blocking) |
| TC-09-E14 | Payment paging boundaries: exactly 10, 11 and 25 | boundary | Unit | web/src/features/dues/payments-pager.test.js::TC-09-E14 | Planned |
| TC-09-E15 | "Show older payments" reads "Loading…" in flight and a double press adds each payment once | concurrency | Unit | web/src/features/dues/payments-pager.test.js::TC-09-E15 | Planned |
| TC-09-E16 | A pre-join void row reads "Void · Made before you joined" with no reason or receipt number | security | Unit | web/src/features/dues/payment-row.test.js::TC-09-E16 | Planned · NG-5 part held · Pending DPO (not blocking) |
| TC-09-E17 | A pre-join rejected row hides the rejection reason | security | Unit | web/src/features/dues/payment-row.test.js::TC-09-E17 | Planned · Pending DPO (not blocking) |
| TC-09-E18 | The list is ordered by submission while each row shows the date paid | boundary | API | statement-queries.spec.js::TC-09-E18 | Planned |
| TC-09-E19 | An amenity fee payment is not listed under the dues Payments | negative | API (staging) | staging/statement-indexes.staging.spec.js::TC-09-E19 | Planned · *provisional* |
| TC-09-E20 | A failed "Show older payments" load is caught, keeps the rows shown and lets the homeowner retry | negative | Unit | web/src/features/dues/payments-pager.test.js::TC-09-E20 | Planned · NG-4 part held |
| TC-09-F1 | An approval made while the page is open updates the summary without a reload | integration | UI | statement-live.spec.js::TC-09-F1 | Planned |
| TC-09-F2 | A void made while the page is open raises the balance without a reload | integration | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-F2 | Planned · NG-5 part held |
| TC-09-F3 | The period cards agree with the live summary after an approval | integration | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-F3 | Planned · *Sol Arch to confirm* |
| TC-09-F4 | When stored and worked-out balances differ, the stored balance is shown | data integrity | Unit | web/src/features/dues/statement-summary.test.js::TC-09-F4 | Planned · *provisional* |
| TC-09-F5 | The mismatch report carries the household id and both figures, and nothing else | security | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-F5 | Planned · *provisional* |
| TC-09-F6 | A bill created while the page is open does not raise a false mismatch | integration | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-F6 | Planned · *Sol Arch to confirm* |
| TC-09-F7 | Agreeing figures send no report | negative | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-F7 | Planned · `exclusive` |
| TC-09-F8 | The payment row reads "Approved · OR-…" at the same time the summary changes | integration | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-F8 | Planned |
| TC-09-F9 | A period billed while the page is open appears without a reload | integration | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-F9 | Planned · *Sol Arch to confirm* |
| TC-09-F10 | A correction made while the page is open shows its line without a reload | integration | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-F10 | Blocked: REQ-046 r2 alignment (QE finding 1) · *Sol Arch to confirm* |
| TC-09-F11 | A totals change landing while the page is re-reading does not send a mismatch report | concurrency | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-F11 | Planned · *Sol Arch to confirm* |
| TC-09-F12 | The household totals listener is the only live listener on the page | data integrity | Unit | web/src/features/dues/statement-reader.test.js::TC-09-F12 | Planned · *provisional* |
| TC-09-F13 | The first open reads every bill, every correction, 10 payments and the totals once each | data integrity | Unit | web/src/features/dues/statement-reader.test.js::TC-09-F13 | Planned · *provisional* |
| TC-09-F14 | One totals change triggers exactly one refresh | data integrity | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-F14 | Planned · *Sol Arch to confirm* |
| TC-09-F15 | A change to a household field outside the totals causes no full re-read and no mismatch report | negative | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-F15 | Planned · *Sol Arch to confirm* |
| TC-09-F16 | A refresh with the payments list expanded leaves no duplicate, skipped or stale row | concurrency | Unit | web/src/features/dues/payments-pager.test.js::TC-09-F16 | Planned · NG-6 part held · *Sol Arch to confirm* |
| TC-09-F17 | A refresh with earlier periods expanded leaves no duplicate, skipped or stale period | concurrency | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-F17 | Planned · NG-6 part held · *Sol Arch to confirm* |
| TC-09-G1 | Exactly 12 periods show without "Show earlier periods" | boundary | Unit | web/src/features/dues/statement-lines.test.js::TC-09-G1 | Planned |
| TC-09-G2 | 13 periods show 12 and "Show earlier periods (1)" | boundary | Unit | web/src/features/dues/statement-lines.test.js::TC-09-G2 | Planned |
| TC-09-G3 | 20 periods show 12, and the rest appear below without moving the screen | happy | UI | statement-usability.spec.js::TC-09-G3 | Planned |
| TC-09-G4 | The balance covers all periods whether or not the earlier ones are shown | data integrity | Unit | web/src/features/dues/statement-lines.test.js::TC-09-G4 | Planned |
| TC-09-G5 | "Show earlier periods" makes no new request for bills | data integrity | Unit | web/src/features/dues/statement-reader.test.js::TC-09-G5 | Planned · *provisional* |
| TC-09-G6 | 12 periods and an opening line show the 12 periods and "Show earlier periods (1)" | boundary | Unit | web/src/features/dues/statement-lines.test.js::TC-09-G6 | Planned |
| TC-09-G7 | An opening line and 20 periods show 12 and "Show earlier periods (9)" | happy | Unit | web/src/features/dues/statement-lines.test.js::TC-09-G7 | Planned |
| TC-09-G8 | 11 periods and an opening line (12 lines) show everything with no control | boundary | Unit | web/src/features/dues/statement-lines.test.js::TC-09-G8 | Planned |
| TC-09-G9 | An opening credit line counts as one line too | boundary | Unit | web/src/features/dues/statement-lines.test.js::TC-09-G9 | Planned |
| TC-09-H1 | "Download PDF" downloads a file named with the lot and the Manila date | happy | UI | statement-pdf.spec.js::TC-09-H1 | Planned · two zones |
| TC-09-H2 | The PDF lists every period with the same amounts, statuses and balance as the screen | integration | Unit | web/src/features/dues/statement-pdf.test.js::TC-09-H2 | Planned |
| TC-09-H3 | The PDF shows "As of" and the not-a-receipt line | happy | Unit | web/src/features/dues/statement-pdf.test.js::TC-09-H3 | Planned |
| TC-09-H4 | Amounts print with the peso sign, and "ñ" prints | usability | Unit | web/src/features/dues/statement-pdf.test.js::TC-09-H4 | Planned |
| TC-09-H5 | The PDF carries the lot and HOA name only, no contact details or references | security | Unit | web/src/features/dues/statement-pdf.test.js::TC-09-H5 | Planned |
| TC-09-H6 | The file name and "As of" use the Manila date just after midnight | boundary | Unit | web/src/features/dues/statement-pdf.test.js::TC-09-H6 | Planned · two zones |
| TC-09-H7 | Pressing "Download PDF" twice makes one file, with "Preparing…" in flight | concurrency | Unit | web/src/features/dues/pdf-download.test.js::TC-09-H7 | Planned |
| TC-09-H8 | A PDF that fails to build shows the fallback message and leaves the screen unchanged | negative | Unit | web/src/features/dues/pdf-download.test.js::TC-09-H8 | Planned |
| TC-09-H9 | A 24-period PDF builds on a real low-end Android phone | usability | Manual (staging) | Manual (staging): real low-end Android phone::TC-09-H9 | Planned |
| TC-09-H10 | The PDF library is not part of the first page load | data integrity | UI | statement-pdf.spec.js::TC-09-H10 | Planned |
| TC-09-H12 | The PDF prints in both brands | usability | Unit | web/src/features/dues/statement-pdf.test.js::TC-09-H12 | Planned |
| TC-09-H13 | The PDF lists periods and the balance, and no payments | security | Unit | web/src/features/dues/statement-pdf.test.js::TC-09-H13 | Planned |
| TC-09-H14 | A corrected period on the PDF agrees with the screen | integration | Unit | web/src/features/dues/statement-pdf.test.js::TC-09-H14 | Blocked: REQ-046 r2 alignment (QE finding 1) · NG-2 part held |
| TC-09-H15 | A PDF downloaded after midnight from a page opened before it carries the new date | boundary | Unit | web/src/features/dues/pdf-download.test.js::TC-09-H15 | Planned · two zones |
| TC-09-H16 | Building the PDF makes no Firestore read and no request beyond the app's own library and font | data integrity | Unit | web/src/features/dues/statement-pdf.test.js::TC-09-H16 | Planned |
| TC-09-I1 | Admin office staff open a household's statement from the directory | happy | UI | statement-navigation.spec.js::TC-09-I1 | Planned |
| TC-09-I2 | The treasurer opens a household's statement from the directory | happy | API | rules-statement.spec.js::TC-09-I2 | Planned |
| TC-09-I3 | The admin office's statement has no way to change a bill or payment | security | Unit | web/src/features/dues/statement-access.test.js::TC-09-I3 | Planned |
| TC-09-I4 | The treasurer sees "Correct this bill" on each period once REQ-046 ships | security | Unit | web/src/features/dues/statement-access.test.js::TC-09-I4 | Blocked: REQ-046 r2 alignment (QE finding 1) |
| TC-09-I5 | The treasurer sees a sold lot's earlier payments in full, with no label | security | Unit | web/src/features/dues/payment-row.test.js::TC-09-I5 | Planned |
| TC-09-I6 | Statement works for a deactivated household | back-compat | API | rules-statement.spec.js::TC-09-I6 | Planned |
| TC-09-I7 | Admin office staff see a sold lot's earlier payments in full, with no label | security | Unit | web/src/features/dues/payment-row.test.js::TC-09-I7 | Planned |
| TC-09-I8 | The staff statement route carries an opaque household id, never the lot or a name | security | Unit | web/src/features/dues/statement-access.test.js::TC-09-I8 | Planned |
| TC-09-I9 | The treasurer's statement offers no way to change a payment | security | Unit | web/src/features/dues/payment-row.test.js::TC-09-I9 | Planned |
| TC-09-I10 | Admin office staff do not get "Correct this bill" | security | Unit | web/src/features/dues/statement-access.test.js::TC-09-I10 | Blocked: REQ-046 r2 alignment (QE finding 1) |
| TC-09-J1 | A homeowner opening another lot's statement address sees the no-access page | security | UI | statement-access.spec.js::TC-09-J1 | Planned |
| TC-09-J2 | Firestore refuses a homeowner's read of another lot's bills | security | API | rules-statement.spec.js::TC-09-J2 | Planned · *provisional* |
| TC-09-J3 | Firestore refuses a homeowner's read of another lot's payments and totals | security | API | rules-statement.spec.js::TC-09-J3 | Planned · *provisional* |
| TC-09-J4 | A query for bills without a household filter is refused for members | security | API | rules-statement.spec.js::TC-09-J4 | Planned · *provisional* |
| TC-09-J5 | No client can write bills, payments or household totals, staff included | security | API | rules-statement.spec.js::TC-09-J5 | Planned · *provisional* |
| TC-09-J6 | The board has no statement in R1 | security | API | rules-statement.spec.js::TC-09-J6 | Planned |
| TC-09-J7 | A guard has no statement and no financial reads | security | API | rules-statement.spec.js::TC-09-J7 | Planned |
| TC-09-J8 | A removed owner can no longer read the lot's statement | security | API | rules-statement.spec.js::TC-09-J8 | Planned |
| TC-09-J9 | A signed-out or no-household account reads nothing | security | API | rules-statement.spec.js::TC-09-J9 | Planned |
| TC-09-J10 | A staff role removed with a stale token can no longer read statements | security | API | rules-statement.spec.js::TC-09-J10 | Planned · *provisional* |
| TC-09-J11 | A new owner reading a pre-join payment directly gets the summary only, never the private part | security | API | rules-statement.spec.js::TC-09-J11 | Planned · Pending DPO (not blocking) · *provisional* |
| TC-09-J12 | A member cannot read the treasurer's note on a correction | security | API | rules-statement.spec.js::TC-09-J12 | Blocked: REQ-046 r2 alignment (QE finding 1) · *provisional* |
| TC-09-J13 | Firestore refuses a homeowner's read of another lot's corrections | security | API | rules-statement.spec.js::TC-09-J13 | Blocked: REQ-046 r2 alignment (QE finding 1) · *provisional* |
| TC-09-J14 | A member's statement never reads `paymentPrivate`, so no full reference reaches the client | security | Unit | web/src/features/dues/statement-reader.test.js::TC-09-J14 | Planned · *provisional* |
| TC-09-K1 | Nothing billed yet shows the empty message and ₱0.00 | usability | Unit | web/src/features/dues/statement-summary.test.js::TC-09-K1 | Planned |
| TC-09-K2 | Paid up with bills shows periods, not the "No bills yet" message | boundary | Unit | web/src/features/dues/statement-summary.test.js::TC-09-K2 | Planned |
| TC-09-K3 | A load failure shows the error with "Try again" and no balance | negative | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-K3 | Planned |
| TC-09-K4 | "Try again" after the connection returns loads the statement | negative | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-K4 | Planned |
| TC-09-K5 | While loading, skeletons show and "₱0.00" never does | usability | UI | statement-usability.spec.js::TC-09-K5 | Planned |
| TC-09-K6 | The sub-heading shows the lot and the latest billed rate when the rate is not changing | integration | Unit | web/src/features/dues/subheading.test.js::TC-09-K6 | Planned |
| TC-09-K7 | With a new rate saved, the sub-heading shows the latest billed rate and the new rate from the next period | integration | Unit | web/src/features/dues/subheading.test.js::TC-09-K7 | Planned |
| TC-09-K8 | With no bills yet, the sub-heading shows the saved rate | boundary | Unit | web/src/features/dues/subheading.test.js::TC-09-K8 | Planned |
| TC-09-K9 | A failing totals listener shows the load error, no figures and no retry loop | negative | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-K9 | Planned |
| TC-09-K10 | A member removed while the page is open stops seeing the lot's figures | security | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-K10 | Planned |
| TC-09-L1 | A homeowner reaches the statement from the menu and the item is highlighted | navigation | UI | statement-navigation.spec.js::TC-09-L1 | Planned |
| TC-09-L2 | Reloading Dues & Payments reopens it | navigation | UI | statement-navigation.spec.js::TC-09-L2 | Planned |
| TC-09-L3 | Staff go directory → household → Statement → Back to the household | navigation | UI | statement-navigation.spec.js::TC-09-L3 | Planned |
| TC-09-L4 | The "statement is ready" notification lands on Dues & Payments | navigation | UI | statement-navigation.spec.js::TC-09-L4 | Planned |
| TC-09-L5 | A treasurer who is also a homeowner sees their own statement under "My household" | navigation | UI | statement-navigation.spec.js::TC-09-L5 | Planned |
| TC-09-L6 | A homeowner opening the staff statement route for their own lot sees the no-access page | navigation | Unit | web/src/features/dues/statement-access.test.js::TC-09-L6 | Planned |
| TC-09-L7 | An important announcement pop-up does not hide the statement for good | navigation | UI | statement-navigation.spec.js::TC-09-L7 | Planned |
| TC-09-L8 | A staff deep link to a household's statement survives a reload | navigation | UI | statement-navigation.spec.js::TC-09-L8 | Planned |
| TC-09-L9 | A homeowner's `#/dues` deep link opens their own statement | navigation | Unit | web/src/features/dues/statement-access.test.js::TC-09-L9 | Planned |
| TC-09-M1 | At 375 px each period is a card and the page does not scroll sideways | usability | UI (mobile) | statement-phone.spec.js::TC-09-M1 | Blocked: DEF-001 (Open) |
| TC-09-M2 | The summary with the balance is the first thing on the page | usability | UI | statement-usability.spec.js::TC-09-M2 | Planned |
| TC-09-M3 | "Download PDF" is a full-width secondary button below the summary on phones | usability | UI | statement-usability.spec.js::TC-09-M3 | Planned |
| TC-09-M4 | At 759 px periods are cards; at 760 px they are a table with headers | boundary | UI | statement-usability.spec.js::TC-09-M4 | Planned |
| TC-09-M5 | Status is a word, with colour only as a second signal | usability | UI | statement-usability.spec.js::TC-09-M5 | Planned |
| TC-09-M6 | Amounts are right-aligned with tabular figures | usability | UI | statement-usability.spec.js::TC-09-M6 | Planned |
| TC-09-M7 | At 200% zoom (320 CSS px) the statement reflows without loss | usability | UI | statement-usability.spec.js::TC-09-M7 | Planned |
| TC-09-M8 | Keyboard users reach "Show earlier periods" and "Download PDF", with focus kept | usability | UI | statement-usability.spec.js::TC-09-M8 | Planned |
| TC-09-M9 | The load error and PDF error are announced | usability | UI | statement-usability.spec.js::TC-09-M9 | Planned |
| TC-09-M10 | Keyboard users can use "Show older payments" and focus is kept | usability | UI | statement-usability.spec.js::TC-09-M10 | Planned |
| TC-09-M11 | Long reasons, correction lines and pre-join rows wrap at 375 px without sideways scroll | usability | UI (mobile) | statement-phone.spec.js::TC-09-M11 | Blocked: DEF-001 (Open) · REQ-046 part held (correction half) |
| TC-09-M12 | Correction lines and the receipts note are read in the right order by a screen reader | usability | UI | statement-usability.spec.js::TC-09-M12 | Planned · REQ-046 part held (correction half) |
| TC-09-N1 | "Partly paid" is used everywhere; "Partial" never appears | usability | Unit | web/src/features/dues/statement-lines.test.js::TC-09-N1 | Planned |
| TC-09-N2 | The awaiting note uses the same words as the dashboard and the submit screen | usability | Unit | web/src/features/dues/statement-summary.test.js::TC-09-N2 | Planned |
| TC-09-N3 | The statement never says a pending payment is "paid" or "received" | usability | Unit | web/src/features/dues/statement-summary.test.js::TC-09-N3 | Planned |
| TC-09-N4 | A rejection or void reason reads the same on the statement as in the member's notification | usability | API | payment-reason.spec.js::TC-09-N4 | Planned · NG-5 part held |
| TC-09-N5 | "Void" is the same word on the statement, the receipts note and the void screens | usability | Unit | web/src/features/dues/payment-row.test.js::TC-09-N5 | Planned |
| TC-09-R1 | A lot that has never had a void shows no receipts note | negative | API | void-flag.spec.js::TC-09-R1 | Blocked: NG-7 (`voidedCount` or a limit(1) query, owner to decide) |
| TC-09-R2 | After a void, the note shows above Payments and the row reads "Void: {reason}" | happy | UI | statement-receipts-note.spec.js::TC-09-R2 | Planned · NG-5 part held |
| TC-09-R3 | A rejected payment alone does not bring up the receipts note | negative | API | void-flag.spec.js::TC-09-R3 | Blocked: NG-7 (`voidedCount` or a limit(1) query, owner to decide) |
| TC-09-R4 | A void that is not on the first page of payments still shows the note | boundary | API | void-flag.spec.js::TC-09-R4 | Blocked: NG-7 (`voidedCount` or a limit(1) query, owner to decide) |
| TC-09-R5 | A void made while the page is open brings up the note without a reload | integration | Unit | web/src/features/dues/statement-refresh.test.js::TC-09-R5 | Blocked: NG-7 (`voidedCount` or a limit(1) query, owner to decide) · *Sol Arch to confirm* |
| TC-09-R6 | Staff see the receipts note on a household that has a void | happy | Unit | web/src/features/dues/statement-access.test.js::TC-09-R6 | Planned |
| TC-09-S1 | The dashboard balance equals the statement balance for every fixture household | integration | Unit | shared/domain/aging.test.js::TC-09-S1 | Planned |
| TC-09-S2 | Bills created before this feature (opening balance import, first run) render | back-compat | Unit | shared/domain/ledger.test.js::TC-09-S2 | Planned |
| TC-09-S3 | Stored totals reconcile with the bills and approved payments | data integrity | API | statement-integrity.spec.js::TC-09-S3 | Planned · NG-1 part held · *provisional* |
| TC-09-S4 | No screen reads a stored overdue count | data integrity | Unit | web/src/features/dues/statement-summary.test.js::TC-09-S4 | Planned · *provisional* |
| TC-09-X1 | 20 minutes trying to make the screen, the PDF and the dashboard disagree | exploratory | Manual | Manual: exploratory charter::TC-09-X1 | Planned |
| TC-09-X2 | 15 minutes looking for another lot's or the previous owner's data | exploratory | Manual | Manual: exploratory charter::TC-09-X2 | Planned |

## TC-10 Submit a QR payment (REQ-010): planned for the real app

Triaged by QE from [TC-10](TC-10-submit-qr-payment-v1.md) v1.1 (owner-approved 2026-12-07; REQ-010 r9) on 2026-12-07. Like TC-04's rows, these target the **real app** (Firebase Auth, Firestore, Functions and Storage on the Emulator Suite; one row on `hoa-portal-staging`), which doesn't exist yet, and development is on hold, so nothing is automated. Each row is:

- **Planned**;
- or **Blocked** on an open item (the provider question, NG-5).

**NG-n part held** marks a row where one named part waits on a new BA gap (NG-1, NG-3, NG-4, NG-5); the rest of the row is automated now. **Pending DPO** rows run now as approved (decisions 3 and 7). *provisional* marks a row that rests on a REQ-010 design detail SA-001 Final doesn't carry yet. Notifications and audit entries are asserted as documents written, never as anything delivered. Date rows marked *two zones* run in Asia/Manila and in UTC with "now" passed in.

Reasons, the Unit list for Dev (with mutation-check notes), the locator contract and the automation order are in TC-10's **QE triage** section. Unit files are Dev's, under `shared/domain/`, `web/src/features/dues/` and `functions/src/jobs/` (paths anticipated from SA-001 §9; the reference, amount and pre-fill modules are QE's proposed names). API specs live in `tests/specs/api/`, the staging spec in `tests/specs/staging/`, and UI specs in `tests/specs/ui/`.

| Layer | Cases | Share of automated | Blocked | NG part held |
|---|---|---|---|---|
| Unit | 58 | 33% | 0 | 1 |
| API | 87 (1 on staging) | 50% | 2 | 6 |
| UI | 30 (1 `mobile`) | 17% | 0 | 0 |
| Journey | 0 | — | 0 | 0 |
| Manual | 7 (5 staging, real phones) | — | 0 | 0 |
| **Total** | **182** | | **2** | **7** |

173 rows are runnable once the app exists; 7 of them have an NG part held. 46 rows are *provisional*; 3 are pending the DPO. No row is `exclusive`. UI is 16.5% of the 182 rows, about three over the 15% target: each remaining UI row is accessibility wiring, browser storage or network behaviour, layout, on-screen privacy, or the one screen check per result (reasons in TC-10's QE triage, *Shape*). A12, K8 and M3 were retired in v1.1, and they have no rows.

**Gaps:** none. Every active case has a layer and a named test or manual run.

**Overlaps:**

- **Inside TC-10, at the same layer** (each runs as one test reporting every id): D5 with D12 (Unit), E3 with E7 (Unit), G3 with G11 (Unit), K11 with K20 (UI); I5 and I7 share one set-up (API).
- **With TC-07, `parsePesos()` (`shared/domain/money.js`), both Unit:** TC-10-D3 with TC-07 PP-10, D10 with PP-5, D13 with PP-11 (the payment's no-minus rule is TC-10's), D8 with PP-2 to PP-4. **TC-07 owns the parser table**; TC-10 keeps only the form's use of it and the payment range. TC-10-D14 ("1800,50") has no PP row: proposed as PP-13, owned by TC-07.
- **With TC-08:** PP-11's minus is allowed only in TC-08's opening balance; TC-10-D13 owns the payment refusal. No shared test.
- **With TC-07, QR settings:** TC-10-A8, B11, I3, I4, I5, I7 read `config/payment.qrUploadId`. **TC-07 owns** the QR upload, replace and the Storage rule for `config/payment-qr.png`; TC-10 owns what a payment records and the refusal when the configuration is missing.
- **With TC-06, activity log:** TC-10-B9 (and J14's log line) write `payment.submitted`. **TC-10 owns the entry's content at API; TC-06 owns how the log shows it** (the lot, not the person).
- **With TC-11, notifications:** TC-10-B5, J11, J12, J14 assert the `paysub_{paymentId}_{uid}` documents; TC-11 owns `notify()`'s generic recipients (D) and deterministic ids (H). **TC-10 owns the submission notification's recipients at API.** TC-10-B13 (live bell) overlaps TC-11's live-listener UI check: **proposed owner TC-11**, one test reporting both ids if TC-11's triage agrees; until then TC-10 keeps B13.
- **With TC-12, approve or reject:** TC-10-C4 (rejection frees the reference) and C11 (approval keeps it) with TC-12 block E; H15, H16 rely on `decidePayment`; K15's `reason` is written by TC-12. **TC-12 owns the decision writes and every treasurer screen** (B7's "applied to dues", B10's Approvals list, I3's "replaced on" line, K12's review screenshot); TC-10 owns the reservation and read-rule outcomes. **Journey:** the pay by QR → approve → receipt Journey is proposed for **TC-12**; TC-10 has no Journey row.
- **With TC-13, receipt:** TC-10-B8 and I6 store `receivedFromName` at submission; **TC-13 owns** the receipt's "Received from" line.
- **With TC-14, void:** TC-10-C5, C15 and H17 rely on a void keeping the reservation; **TC-14 owns** the void write, TC-10 the refusal of a reused reference.
- **With TC-09, statement:** TC-10-B3 and A13 assert `pendingCentavos`; **TC-09 owns** the awaiting note and "Made before you joined" rows (TC-09-E5, E6; K13's screen half).
- **With TC-04:** TC-10-I2, I10, I11, K9, K10 run per removal path; **TC-04 owns** removal and Change of owner (TC-04-L5, U-block); TC-10 owns the payment and screenshot reads after it.

**Cases**

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-10-A1 | Amount is pre-filled with what is owed and Date paid with Manila today | happy | UI | pay-qr-form.spec.js::TC-10-A1 | Planned (Asia/Manila and UTC) |
| TC-10-A2 | Amount pre-fill subtracts what is already awaiting approval | boundary | Unit | shared/domain/paymentPrefill.test.js::TC-10-A2 | Planned |
| TC-10-A3 | Nothing owed pre-fills the monthly dues and says so | boundary | Unit | shared/domain/paymentPrefill.test.js::TC-10-A3 | Planned |
| TC-10-A4 | When everything owed is awaiting approval, Amount is empty and says so | boundary | Unit | shared/domain/paymentPrefill.test.js::TC-10-A4 | Planned |
| TC-10-A5 | Date paid defaults to the Manila date just after midnight | boundary | Unit | shared/domain/dates.test.js::TC-10-A5 | Planned (two zones) |
| TC-10-A6 | Paying more than owed shows the credit hint and still submits | happy | Unit | shared/domain/paymentPrefill.test.js::TC-10-A6 | Planned |
| TC-10-A7 | The over-payment hint reserves its line so the button doesn't move | usability | UI | pay-qr-form.spec.js::TC-10-A7 | Planned |
| TC-10-A8 | With no QR set up, the form is hidden and the office message shows | negative | UI | pay-qr-form.spec.js::TC-10-A8 | Planned `@smoke` |
| TC-10-A9 | The QR, payee line and steps show first, in order | usability | UI | pay-qr-form.spec.js::TC-10-A9 | Planned `@smoke` |
| TC-10-A10 | The QR image can be saved with a long press | usability | Manual (staging) | Manual: real phone on staging::TC-10-A10 | Planned |
| TC-10-A11 | More awaiting approval than is owed | boundary | Unit | shared/domain/paymentPrefill.test.js::TC-10-A11 | Planned · NG-3 part held (which line and amount) |
| TC-10-A13 | A homeowner in the "already awaiting" state can still type an amount and submit | happy | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-A13 | Planned |
| TC-10-A14 | A ₱0.00 balance with a pay-ahead payment awaiting still pre-fills the monthly dues | boundary | Unit | shared/domain/paymentPrefill.test.js::TC-10-A14 | Planned |
| TC-10-A15 | The "already awaiting" line is tied to Amount and read by a screen reader | usability | UI | pay-qr-a11y.spec.js::TC-10-A15 | Planned |
| TC-10-B1 | A complete form submits and shows the "submitted for checking" toast | happy | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-B1 | Planned |
| TC-10-B2 | The new payment shows in the list as pending with the last four digits | happy | UI | pay-qr-submit.spec.js::TC-10-B2 | Planned `@smoke` |
| TC-10-B3 | The balance is unchanged and the awaiting note appears | integration | API | submit-payment.spec.js::TC-10-B3 | Planned |
| TC-10-B4 | The payment summary holds the approved fields, with a server time and uid only | data integrity | API | submit-payment.spec.js::TC-10-B4 | Planned · *provisional* |
| TC-10-B5 | Each current treasurer gets the submission notification | integration | API | submit-payment.spec.js::TC-10-B5 | Planned |
| TC-10-B6 | Payment, reservation and notifications are saved together or not at all | data integrity | API | submit-payment-atomic.spec.js::TC-10-B6 | Planned · *provisional* |
| TC-10-B7 | The payment is a dues payment | data integrity | API | submit-payment.spec.js::TC-10-B7 | Planned |
| TC-10-B8 | The owner on file at submission is saved as the receipt name | data integrity | API | submit-payment.spec.js::TC-10-B8 | Planned · *provisional* |
| TC-10-B9 | The submission is logged by lot and last four digits | integration | API | submit-payment.spec.js::TC-10-B9 | Planned |
| TC-10-B10 | The new payment is listed the next time a treasurer opens Approvals | integration | API (staging) | approvals-query.staging.spec.js::TC-10-B10 | Planned |
| TC-10-B11 | The payment records the QR code the form showed | data integrity | API | submit-payment.spec.js::TC-10-B11 | Planned · *provisional* |
| TC-10-B12 | A second payment with a different reference on the same day is accepted | happy | API | submit-payment.spec.js::TC-10-B12 | Planned |
| TC-10-B13 | Each treasurer's bell shows the new submission without a reload | integration | UI | pay-qr-submit.spec.js::TC-10-B13 | Planned (overlap TC-11) |
| TC-10-B14 | The payment details hold the full reference, proof path, QR id and receipt name, and no reason | data integrity | API | submit-payment.spec.js::TC-10-B14 | Planned · *provisional* |
| TC-10-B15 | A scripted call with a made-up `qrUploadId` doesn't store it | negative | API | submit-payment.spec.js::TC-10-B15 | Planned · *provisional* |
| TC-10-C1 | A reference already approved for the same lot is refused with its date | negative | API | payment-refs.spec.js::TC-10-C1 | Planned |
| TC-10-C2 | A reference pending for the same lot is refused with "waiting for the treasurer" | negative | API | payment-refs.spec.js::TC-10-C2 | Planned |
| TC-10-C3 | A reference used by another lot is refused without date, lot or status | security | API | payment-refs.spec.js::TC-10-C3 | Planned |
| TC-10-C4 | A rejected payment's reference can be used again | happy | API | payment-refs.spec.js::TC-10-C4 | Planned |
| TC-10-C5 | A voided payment's reference stays used, with the dated "approved" message for the same lot | negative | API | payment-refs.spec.js::TC-10-C5 | Planned |
| TC-10-C6 | Two members submitting the same reference at once create exactly one payment | concurrency | API | payment-refs-race.spec.js::TC-10-C6 | Planned |
| TC-10-C7 | Ten parallel submits of one reference create one payment | concurrency | API | payment-refs-race.spec.js::TC-10-C7 | Planned |
| TC-10-C8 | Negative control: ten parallel submits of ten different references all succeed | concurrency | API | payment-refs-race.spec.js::TC-10-C8 | Planned |
| TC-10-C9 | Spaces, dashes and letter case don't make a new reference | negative | API | payment-refs.spec.js::TC-10-C9 | Planned |
| TC-10-C10 | A refused duplicate keeps amount, date and screenshot | usability | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-C10 | Planned |
| TC-10-C11 | An approval leaves the reservation in place | data integrity | API | payment-refs.spec.js::TC-10-C11 | Planned · *provisional* |
| TC-10-C12 | A reservation whose payment is missing is refused with the undated message and left unchanged | negative | API | payment-refs.spec.js::TC-10-C12 | Planned |
| TC-10-C13 | Reference collisions across providers | negative | API | payment-refs.spec.js::TC-10-C13 | Blocked: provider question (do references repeat across e-wallets) |
| TC-10-C14 | A reservation without a payment is reported with the payment id and reference ending only | security | API | payment-logs.spec.js::TC-10-C14 | Planned |
| TC-10-C15 | A voided payment's reference from another lot gets the undated message | security | API | payment-refs.spec.js::TC-10-C15 | Planned |
| TC-10-D1 | Amount 0 is refused with the amount message | negative | Unit | shared/domain/paymentAmount.test.js::TC-10-D1 | Planned |
| TC-10-D2 | An empty amount is refused with the same message | negative | Unit | shared/domain/paymentAmount.test.js::TC-10-D2 | Planned |
| TC-10-D3 | Three decimal places are refused; two are accepted | boundary | Unit | shared/domain/paymentAmount.test.js::TC-10-D3 | Planned (also TC-07 PP-10) |
| TC-10-D4 | ₱0.01 is the smallest accepted amount | boundary | API | submit-payment.spec.js::TC-10-D4 | Planned |
| TC-10-D5 | ₱100,000.00 is accepted; ₱100,000.01 is refused with the limit message | boundary | Unit | shared/domain/paymentAmount.test.js::TC-10-D5 | Planned |
| TC-10-D6 | The limit comes from `config/payment.maxPaymentCentavos` | integration | API | submit-payment.spec.js::TC-10-D6 | Planned · *provisional* |
| TC-10-D7 | The submit function refuses the same bad amounts sent directly | security | API | submit-payment.spec.js::TC-10-D7 | Planned · *provisional* |
| TC-10-D8 | Commas, a peso sign and spaces in the amount are read as pesos | boundary | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-D8 | Planned |
| TC-10-D9 | Every amount error keeps the reference, date and screenshot | usability | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-D9 | Planned |
| TC-10-D10 | Misplaced commas are refused with the amount message | negative | Unit | shared/domain/paymentAmount.test.js::TC-10-D10 | Planned (also TC-07 PP-5) |
| TC-10-D11 | The screen's parsed centavos and the server's rule agree | integration | API | submit-payment.spec.js::TC-10-D11 | Planned · *provisional* |
| TC-10-D13 | A negative amount is refused on screen | negative | Unit | shared/domain/paymentAmount.test.js::TC-10-D13 | Planned (also TC-07 PP-11) |
| TC-10-D14 | "1800,50" (a comma used as a decimal point) is refused, not read as another amount | negative | Unit | shared/domain/paymentAmount.test.js::TC-10-D14 | Planned (propose TC-07 PP-13) |
| TC-10-D12 | "₱100,000" typed with a sign and comma is accepted at the cap; "₱100,000.01" is refused | boundary | Unit | shared/domain/paymentAmount.test.js::TC-10-D12 | Planned (in D5's test) |
| TC-10-E1 | Today is accepted | boundary | Unit | shared/domain/dates.test.js::TC-10-E1 | Planned (two zones) |
| TC-10-E2 | Tomorrow is refused as a future date | boundary | Unit | shared/domain/dates.test.js::TC-10-E2 | Planned (two zones) |
| TC-10-E3 | Exactly 90 days back is accepted; 91 days back is refused | boundary | Unit | shared/domain/dates.test.js::TC-10-E3 | Planned (two zones; one test with E7) |
| TC-10-E4 | Just after Manila midnight, the new Manila day is "today" for the server too | boundary | Unit | shared/domain/dates.test.js::TC-10-E4 | Planned (two zones) |
| TC-10-E5 | The submit function refuses future and too-old dates sent directly | security | API | submit-payment.spec.js::TC-10-E5 | Planned · *provisional* |
| TC-10-E6 | A form opened before midnight and submitted after keeps a valid date | boundary | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-E6 | Planned (two zones) |
| TC-10-E7 | The submit function accepts exactly 90 days back, in Manila dates | boundary | Unit | shared/domain/dates.test.js::TC-10-E7 | Planned · *provisional* (two zones; in E3's test) |
| TC-10-E8 | The 90-day limit counts across the year end | boundary | Unit | shared/domain/dates.test.js::TC-10-E8 | Planned (two zones) |
| TC-10-F1 | Five characters are refused; six are accepted | boundary | Unit | shared/domain/paymentRef.test.js::TC-10-F1 | Planned |
| TC-10-F2 | Forty characters are accepted; forty-one are refused | boundary | Unit | shared/domain/paymentRef.test.js::TC-10-F2 | Planned |
| TC-10-F3 | Characters other than letters, numbers, spaces and dashes are refused | negative | Unit | shared/domain/paymentRef.test.js::TC-10-F3 | Planned |
| TC-10-F4 | A reference of 40 characters typed with spaces (44 typed) is accepted, on screen and by the server | boundary | Unit | shared/domain/paymentRef.test.js::TC-10-F4 | Planned |
| TC-10-F5 | A reference of only spaces and dashes is refused | negative | Unit | shared/domain/paymentRef.test.js::TC-10-F5 | Planned |
| TC-10-F6 | The submit function refuses bad references sent directly, length checked first | security | API | submit-payment.spec.js::TC-10-F6 | Planned · *provisional* |
| TC-10-F7 | Letters are accepted in a reference and the field allows them | usability | Unit | web/src/features/dues/pay-fields.test.js::TC-10-F7 | Planned |
| TC-10-F8 | The reference field takes at most 60 typed characters | boundary | UI | pay-qr-form.spec.js::TC-10-F8 | Planned |
| TC-10-F9 | "40-12 88" (6 characters once spaces and dashes go) is accepted | boundary | Unit | shared/domain/paymentRef.test.js::TC-10-F9 | Planned |
| TC-10-F10 | "40 12 8" and "12-3-45" (5 characters once spaces and dashes go) are refused | boundary | Unit | shared/domain/paymentRef.test.js::TC-10-F10 | Planned |
| TC-10-F11 | 60 typed characters that normalise to 41 are refused | boundary | Unit | shared/domain/paymentRef.test.js::TC-10-F11 | Planned |
| TC-10-F12 | A reference over 60 typed characters can't be entered on screen, and the server answers a huge one promptly | security | API | submit-payment.spec.js::TC-10-F12 | Planned · NG-1 part held (outcome of the 61-typed call) · *provisional* |
| TC-10-G1 | Submitting without a screenshot shows the message and keeps the typing | negative | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-G1 | Planned |
| TC-10-G2 | A PDF is refused before upload | negative | Unit | web/src/features/dues/proof-file.test.js::TC-10-G2 | Planned |
| TC-10-G3 | An image over 15 MB is refused before upload | boundary | Unit | web/src/features/dues/proof-file.test.js::TC-10-G3 | Planned |
| TC-10-G4 | An image of exactly 15,728,640 bytes is accepted and compressed | boundary | Unit | web/src/features/dues/proof-file.test.js::TC-10-G4 | Planned |
| TC-10-G5 | An image the browser can't decode is refused with the screenshot advice | negative | UI | pay-qr-submit.spec.js::TC-10-G5 | Planned |
| TC-10-G6 | An iPhone screenshot or photo attaches and uploads as JPEG | usability | Manual (staging) | Manual: real phone on staging::TC-10-G6 | Planned |
| TC-10-G7 | An Android screenshot attaches and uploads | usability | Manual (staging) | Manual: real phone on staging::TC-10-G7 | Planned |
| TC-10-G8 | The upload is a JPEG of at most 1,000 px and 5 MB, with the uploader's uid | data integrity | UI | pay-qr-submit.spec.js::TC-10-G8 | Planned · *provisional* |
| TC-10-G9 | Cancelling the file picker keeps the chosen screenshot | usability | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-G9 | Planned |
| TC-10-G10 | Upload progress shows on the button | usability | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-G10 | Planned |
| TC-10-G11 | An image of 15,728,641 bytes is refused before upload | boundary | Unit | web/src/features/dues/proof-file.test.js::TC-10-G11 | Planned (in G3's test) |
| TC-10-H1 | Pressing "Submit for approval" twice creates one payment | concurrency | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-H1 | Planned |
| TC-10-H2 | The button reads "Saving…" and is disabled until the save finishes | usability | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-H2 | Planned |
| TC-10-H3 | Going offline during upload shows the offline message, keeps details and saves nothing | negative | UI | pay-qr-offline.spec.js::TC-10-H3 | Planned |
| TC-10-H4 | A saved payment whose reply was lost returns success on retry, not "already submitted" | concurrency | API | submit-payment-retry.spec.js::TC-10-H4 | Planned |
| TC-10-H5 | Submitting again once back online creates exactly one payment | concurrency | UI | pay-qr-offline.spec.js::TC-10-H5 | Planned |
| TC-10-H6 | Switching to the e-wallet app and back keeps amount, reference and date, even if the tab was unloaded | usability | UI | pay-qr-draft.spec.js::TC-10-H6 | Planned |
| TC-10-H7 | A retry with the same payment id by a different person is refused | security | API | submit-payment-retry.spec.js::TC-10-H7 | Planned · *provisional* |
| TC-10-H8 | A retry with the same id but changed details does not change the saved payment | data integrity | API | submit-payment-retry.spec.js::TC-10-H8 | Planned · *provisional* |
| TC-10-H9 | A server error says nothing was saved and keeps the typing | negative | UI | pay-qr-submit.spec.js::TC-10-H9 | Planned |
| TC-10-H10 | After a reload with a draft, "Proof of payment" asks for the screenshot again | usability | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-H10 | Planned |
| TC-10-H11 | After a successful submit, a reload shows a fresh form (draft cleared) | negative | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-H11 | Planned |
| TC-10-H12 | Closing the tab discards the draft | negative | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-H12 | Planned |
| TC-10-H13 | A draft in one tab doesn't appear in another tab | negative | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-H13 | Planned |
| TC-10-H14 | Signing out leaves no draft for the next person on a shared phone | security | UI | pay-qr-draft.spec.js::TC-10-H14 | Planned |
| TC-10-H15 | A same-id retry after the payment was approved returns the existing payment | concurrency | API | submit-payment-retry.spec.js::TC-10-H15 | Planned · NG-4 part held (screen copy) · *provisional* |
| TC-10-H16 | A same-id retry after the payment was rejected returns that payment and creates no new one | concurrency | API | submit-payment-retry.spec.js::TC-10-H16 | Planned · NG-4 part held (screen copy) · *provisional* |
| TC-10-H17 | A same-id retry after the payment was voided returns that payment and creates no new one | concurrency | API | submit-payment-retry.spec.js::TC-10-H17 | Planned · NG-4 part held (screen copy) · *provisional* |
| TC-10-H18 | A same-id retry by a submitter removed since the save returns that payment and creates no new one | concurrency | API | submit-payment-retry.spec.js::TC-10-H18 | Planned · NG-4 part held (screen copy) · *provisional* |
| TC-10-I1 | A lot deactivated after the form opened is refused | negative | API | submit-payment-stale.spec.js::TC-10-I1 | Planned · NG-5 part held (whether the scenario stays; seeded shape) |
| TC-10-I2 | A member removed after the form opened sees "You're no longer linked to this lot…" | negative | API | submit-payment-stale.spec.js::TC-10-I2 | Planned (per removal path) |
| TC-10-I3 | A form opened before the QR was replaced records the QR it showed | integration | API | submit-payment-stale.spec.js::TC-10-I3 | Planned · *provisional* |
| TC-10-I4 | A form opened after the replacement shows no "replaced" line to the treasurer | negative | API | submit-payment-stale.spec.js::TC-10-I4 | Planned |
| TC-10-I5 | A QR configuration missing at submit is refused with its own message | negative | API | submit-payment-stale.spec.js::TC-10-I5 | Planned |
| TC-10-I6 | The owner on file is copied at submission even if it changes before approval | data integrity | API | submit-payment.spec.js::TC-10-I6 | Planned |
| TC-10-I7 | The submit function refuses when `config/payment.qrUploadId` is missing | negative | API | submit-payment-stale.spec.js::TC-10-I7 | Planned · *provisional* (shares I5's set-up) |
| TC-10-I8 | Refusals for "no longer linked" and "QR missing" keep what was typed | usability | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-I8 | Planned |
| TC-10-I9 | A removed member's uploaded screenshot doesn't stay behind | data integrity | API | submit-payment-stale.spec.js::TC-10-I9 | Planned |
| TC-10-I10 | `submitPayment` refuses a member removed after the form opened and saves nothing | security | API | submit-payment-stale.spec.js::TC-10-I10 | Planned (per removal path) |
| TC-10-I11 | Storage refuses a new upload by a member removed after the form opened | security | API | submit-payment-stale.spec.js::TC-10-I11 | Planned · *provisional* (per removal path) |
| TC-10-J1 | A homeowner of another lot can't submit for this lot | security | API | submit-payment-roles.spec.js::TC-10-J1 | Planned |
| TC-10-J2 | Storage refuses an upload to another lot's proof folder | security | API | storage-proofs.spec.js::TC-10-J2 | Planned · *provisional* |
| TC-10-J3 | A treasurer who isn't a member can't submit for the lot | security | API | submit-payment-roles.spec.js::TC-10-J3 | Planned |
| TC-10-J4 | Admin office, board and guard can't submit | security | API | submit-payment-roles.spec.js::TC-10-J4 | Planned |
| TC-10-J5 | Signed-out and no-household callers can't submit or upload | security | API | submit-payment-roles.spec.js::TC-10-J5 | Planned |
| TC-10-J6 | No client can read or write reference reservations | security | API | rules-payments.spec.js::TC-10-J6 | Planned · *provisional* |
| TC-10-J7 | No client can create or change a payment or its details | security | API | rules-payments.spec.js::TC-10-J7 | Planned · *provisional* |
| TC-10-J8 | Storage refuses overwriting or deleting a screenshot, even by its uploader | security | API | storage-proofs.spec.js::TC-10-J8 | Planned · *provisional* |
| TC-10-J9 | The submit function refuses any kind other than dues in R1 | negative | API | submit-payment.spec.js::TC-10-J9 | Planned |
| TC-10-J10 | Storage refuses an upload with someone else's uid, a non-JPEG type or over 5 MB | security | API | storage-proofs.spec.js::TC-10-J10 | Planned · *provisional* |
| TC-10-J11 | A treasurer who is also a homeowner isn't notified of her own payment; the other treasurers are | security | API | submit-payment.spec.js::TC-10-J11 | Planned |
| TC-10-J12 | A removed treasurer gets no submission notification | security | API | submit-payment.spec.js::TC-10-J12 | Planned |
| TC-10-J13 | Storage accepts a 5,242,880-byte JPEG and refuses 5,242,881 bytes | boundary | API | storage-proofs.spec.js::TC-10-J13 | Planned · *provisional* |
| TC-10-J14 | The only treasurer submitting for her own lot is accepted, notifies nobody, and waits | boundary | API | submit-payment.spec.js::TC-10-J14 | Planned |
| TC-10-J15 | `submitPayment` builds and checks the screenshot path itself | security | API | submit-payment.spec.js::TC-10-J15 | Planned · *provisional* |
| TC-10-K1 | Storage allows the uploader to read his own screenshot while he is linked | security | API | storage-proofs.spec.js::TC-10-K1 | Planned · *provisional* |
| TC-10-K2 | Any treasurer-role holder can open the screenshot | security | API | storage-proofs.spec.js::TC-10-K2 | Planned · *provisional* |
| TC-10-K3 | Storage refuses another household member's read of the screenshot | security | API | storage-proofs.spec.js::TC-10-K3 | Planned · *provisional* |
| TC-10-K4 | Admin office, board and guard can't open the screenshot | security | API | storage-proofs.spec.js::TC-10-K4 | Planned · *provisional* |
| TC-10-K5 | Payment details are readable by the submitter (while a member) and staff only | security | API | rules-payments.spec.js::TC-10-K5 | Planned · *provisional* |
| TC-10-K6 | Other members never see the full reference number | security | API | rules-payments.spec.js::TC-10-K6 | Planned |
| TC-10-K7 | A new owner can't open the previous owner's screenshot | security | API | storage-proofs.spec.js::TC-10-K7 | Planned · Pending DPO — decision 3 |
| TC-10-K9 | Storage refuses a removed person's read of her own screenshot | security | API | storage-proofs.spec.js::TC-10-K9 | Planned · *provisional* (per removal path) |
| TC-10-K10 | Firestore refuses a removed submitter's read of her payment details | security | API | rules-payments.spec.js::TC-10-K10 | Planned · *provisional* (per removal path) |
| TC-10-K11 | The submitter's own rows show "ref …{last 4}" with no details link or screenshot | security | UI | pay-qr-privacy.spec.js::TC-10-K11 | Planned |
| TC-10-K12 | The treasurer can still read a screenshot and details whose uploader was since removed | security | API | storage-proofs.spec.js::TC-10-K12 | Planned · *provisional* |
| TC-10-K13 | A new owner can read a pre-join payment's summary fields through the SDK, as accepted | security | API | rules-payments.spec.js::TC-10-K13 | Planned · Pending DPO — decision 7 · *provisional* |
| TC-10-K14 | A later member can't turn `submittedBy` into a person | security | API | rules-payments.spec.js::TC-10-K14 | Planned · Pending DPO — decision 7 |
| TC-10-K15 | A rejection reason is on the payment summary and every current member can read it | integration | API | rules-payments.spec.js::TC-10-K15 | Planned · *provisional* |
| TC-10-K16 | A removed uploader who is linked again to the same lot can read her screenshot again | boundary | API | storage-proofs.spec.js::TC-10-K16 | Planned · *provisional* |
| TC-10-K17 | A treasurer token that no longer matches `staff/{uid}` is refused screenshot and details reads | security | API | storage-proofs.spec.js::TC-10-K17 | Planned · *provisional* |
| TC-10-K18 | The board can't read the payment summary | security | API | rules-payments.spec.js::TC-10-K18 | Planned · *provisional* |
| TC-10-K19 | A member of an inactive lot keeps her own reads | boundary | API | rules-payments.spec.js::TC-10-K19 | Blocked: NG-5 (what a legacy inactive lot's members may read) |
| TC-10-K20 | The spouse's screen shows date, amount, "ref …{last 4}" and status, with no screenshot control | security | UI | pay-qr-privacy.spec.js::TC-10-K20 | Planned (in K11's test) |
| TC-10-M1 | A homeowner reaches Pay with QR from Dues & Payments | navigation | UI | pay-qr-form.spec.js::TC-10-M1 | Planned |
| TC-10-M2 | After a successful submit the homeowner stays on Dues & Payments with a fresh form | navigation | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-M2 | Planned |
| TC-10-M4 | Staff views never show Pay with QR | navigation | Unit | web/src/features/dues/pay-form-state.test.js::TC-10-M4 | Planned |
| TC-10-M5 | The treasurer-who-is-homeowner sees the form only in "My household" | navigation | UI | pay-qr-form.spec.js::TC-10-M5 | Planned |
| TC-10-M6 | An important announcement pop-up doesn't lose the typing | navigation | UI | pay-qr-form.spec.js::TC-10-M6 | Planned |
| TC-10-M7 | Leaving Dues & Payments and coming back shows a fresh form | navigation | Unit | web/src/features/dues/pay-form-controller.test.js::TC-10-M7 | Planned |
| TC-10-M8 | No homeowner route opens a single payment's details | navigation | UI | pay-qr-privacy.spec.js::TC-10-M8 | Planned |
| TC-10-N1 | At 375 px the form is one column with the button full-width at the bottom | usability | UI (mobile) | pay-qr-phone.spec.js::TC-10-N1 | Planned |
| TC-10-N2 | Every field has a visible label; placeholders are examples only | usability | UI | pay-qr-a11y.spec.js::TC-10-N2 | Planned |
| TC-10-N3 | Amount uses the decimal keypad | usability | Unit | web/src/features/dues/pay-fields.test.js::TC-10-N3 | Planned |
| TC-10-N4 | The attach control is a large labelled button showing the file name and a thumbnail | usability | UI | pay-qr-a11y.spec.js::TC-10-N4 | Planned |
| TC-10-N5 | Errors appear under their field, are announced and validate on blur | usability | UI | pay-qr-a11y.spec.js::TC-10-N5 | Planned |
| TC-10-N6 | Keyboard users can complete the form | usability | UI | pay-qr-a11y.spec.js::TC-10-N6 | Planned |
| TC-10-N7 | The success toast is announced | usability | UI | pay-qr-a11y.spec.js::TC-10-N7 | Planned |
| TC-10-N8 | A homeowner pays and submits on one phone in under two minutes | usability | Manual (staging) | Manual: real phone on staging::TC-10-N8 | Planned |
| TC-10-N9 | The restored-typing line is announced and focus lands on the attach button | usability | UI | pay-qr-a11y.spec.js::TC-10-N9 | Planned |
| TC-10-N10 | The "no longer linked" and "QR missing" messages are announced and say what to do | usability | UI | pay-qr-a11y.spec.js::TC-10-N10 | Planned |
| TC-10-P1 | Nothing says "paid" or "received" for a submitted payment | usability | Unit | web/src/features/dues/pay-copy.test.js::TC-10-P1 | Planned |
| TC-10-P2 | Glossary terms are used throughout | usability | Unit | web/src/features/dues/pay-copy.test.js::TC-10-P2 | Planned |
| TC-10-P3 | The r8 lines use the same words as the rest of the page | usability | Unit | web/src/features/dues/pay-copy.test.js::TC-10-P3 | Planned |
| TC-10-S1 | Function logs carry the payment id and last four digits only | security | API | payment-logs.spec.js::TC-10-S1 | Planned |
| TC-10-S2 | A refused submit deletes its uploaded screenshot (best effort) | data integrity | API | proof-cleanup.spec.js::TC-10-S2 | Planned · *provisional* |
| TC-10-S3 | The daily job deletes a screenshot older than 24 hours with no payment | data integrity | Unit | functions/src/jobs/orphan-proofs.test.js::TC-10-S3 | Planned |
| TC-10-S4 | The daily job never deletes a screenshot that has a payment | data integrity | API | proof-cleanup.spec.js::TC-10-S4 | Planned |
| TC-10-S5 | The pending total equals the sum of pending payments | data integrity | API | payments-integrity.spec.js::TC-10-S5 | Planned |
| TC-10-S6 | Each fixture reference's reservation points at a payment with the same household and reference | data integrity | API | payments-integrity.spec.js::TC-10-S6 | Planned · *provisional* |
| TC-10-S7 | The `sessionStorage` draft holds amount, reference and date only | security | UI | pay-qr-draft.spec.js::TC-10-S7 | Planned |
| TC-10-X1 | 20 minutes trying to get two payments for one transfer | exploratory | Manual | Manual: exploratory charter::TC-10-X1 | Planned |
| TC-10-X2 | 15 minutes trying to learn about another lot's payments | exploratory | Manual | Manual: exploratory charter::TC-10-X2 | Planned |
| TC-10-X3 | 15 minutes trying to lose or leak a draft | exploratory | Manual (staging) | Manual: real phone on staging::TC-10-X3 | Planned |

## TC-11 In-app notifications (REQ-011): planned for the real app

Triaged by QE from [TC-11](TC-11-in-app-notifications-v1.md) v1.1 (owner-approved 2026-12-07, REQ-011 r6) on 2026-12-07. *(v1.1)* marks a row new or changed in v1.1. Like TC-04's rows, these target the **real app** (Firebase Auth, Firestore and Functions on the Emulator Suite), which doesn't exist yet, and development is on hold, so nothing is automated. Each row is:

- **Planned**;
- or **Blocked** on the item it names: REQ-046 still a draft (C9), or DEF-001 still open (the four phone-layout rows that need the viewport meta).

**NG-n part held** marks a row where one named part waits on a new BA gap (NG-1, NG-3, NG-4); the rest of the row is automated now. *provisional* marks a row that rests on a REQ-011 Sol Arch detail SA-001 Final doesn't carry yet (deterministic ids, the bounded listeners, the removal trigger, the route allow-list, the announcement audit trigger). **Pending DPO (not blocking)** marks a row whose free text or retention rule the DPO has still to confirm; it runs as written (TC-09's convention). **two zones** marks a date-dependent row that runs in both Asia/Manila and UTC. Rows whose writer REQ isn't built yet seed the notification through `notify()` in the emulator; nothing is ever sent outside the app.

Reasons, the Unit list for Dev, the locator contract and the automation order are in TC-11's **QE triage** section. Unit files are Dev's, under `shared/domain/`, `functions/src/notify/` and `web/src/features/notifications/` (paths anticipated from SA-001 §9). API specs live in `tests/specs/api/`, the staging spec in `tests/specs/staging/`, and UI specs in `tests/specs/ui/`.

| Layer | Cases | Share of automated | Blocked | NG part held | Provisional |
|---|---|---|---|---|---|
| Unit | 39 | 29% | 0 | 1 (I7) | 5 |
| API | 71 (1 on staging) | 52% | 1 (C9) | 2 (C12, D12) | 10 |
| UI | 26 (5 `mobile`) | 19% | 4 (J5, J6, J9, J10) | 0 | 0 |
| Journey | 0 | — | 0 | 0 | 0 |
| Manual | 3 | — | 0 | 0 | 0 |
| **Total** | **139** | | **5** | **3** | **15** |

134 rows are runnable once the app exists. No case is retired and none is `exclusive`. UI is 19% of the 136 automated rows, above the 15% target: 14 of the 26 are the J and K blocks (keyboard, focus, screen reader, phone layout and the shared top bar), which only a browser can measure; without them UI is 9% (reason in TC-11's QE triage, Shape).

**Gaps:** none. Every case has a layer and a named test or manual run.

**Overlaps:**

- **Inside TC-11, at the same layer** (each runs as one test reporting every id): A10 and A11 (Unit); B1 and B12 (Unit); A5 and B5 (Unit); C1 and D1 (API); C3, D3 and D4 (API).
- **With the plans that produce the notifications.** The producing plan owns "this event writes this notification" (recipients, text parameters, id, once only); TC-11 owns how notifications are listed, counted, marked read, routed, rendered, protected, cleaned up and kept. Every pair below is at API on the TC-11 side, unless noted. Until the producing plan is triaged, the TC-11 row stays Planned and the test, once written, reports both ids:
  - **TC-08 (billing) owns:** C1 + D1 with TC-08-H1 and H4; C2 with TC-08-H9 and H12 (reminder id `billrem_{period}_{yyyymm}_{uid}`, TC-08 NG-4); C21 with TC-08-H18; H5 with TC-08-H19; H1 with TC-08-F5 and E5. **TC-11 owns** A9 (UI, live count) over TC-08-H17 (the unread count rises by one).
  - **TC-10 (submit) owns:** C3 + D3 + D4 with TC-10-B5; D6 with TC-10-J12. **TC-11 owns** A9 (UI) over TC-10-B13 (the treasurer's bell updates without a reload).
  - **TC-12 (approve or reject) owns:** C4 with TC-12-C9; C5 with TC-12-D10; C15 with TC-12-H4; C17 with TC-12-D21. TC-12-H7 (one approval, mixed recipients) is the writer's API proof; **TC-11 owns** D11, the boundary of the shared "linked at submission" rule (Unit). **TC-11 owns** E4 (Unit, route mapping) over TC-12-I5's routing half; TC-12-I5 keeps the Approvals screen.
  - **TC-13 (receipt) owns:** C6 with TC-13-K1; C16 with TC-13-K9 and TC-12-H6; C33 with TC-13-K6 and K12 and TC-14-E15; H6 with TC-13-K7 and K8. **TC-11 owns** E1 (UI) over TC-13-J17 (both press an item and land on Dues & Payments; E4 proves each event's route at Unit).
  - **TC-14 (void) owns:** C10 with TC-14-A6; C18 with TC-14-A13; C19 with TC-14-A12; C20 with TC-14-A15; G3's void half with TC-14-A19 and H15. **TC-11 owns** E11 (Unit) over TC-14-A14's routing half; and F3 and F5 (API rules) over TC-14-J12's notification half.
  - **TC-16 (announcements) owns:** C24 with TC-16-N2; C25 with TC-16-N9 and N11; C26 and B11 with TC-16-N10; C29 with TC-16-N15; H7 with TC-16-N12. **TC-11 owns** E12 (Unit) over TC-16-N13's routing half, and C28 (UI, plain-text rendering in the bell) over TC-16-N14.
  - **TC-07 (QR settings) owns:** C7 with TC-07-E1 and E3; C8 with TC-07-E2; C22 and C23 with TC-07-E6 and E14. **TC-11 owns** E10 (UI, the board's Activity log route).
  - **Not notification writers, cross-references only:** F-block with TC-02's rules matrix (the `notifications` rows), E5 with TC-02's no-access page, G-block with TC-04 block K (`removeMember`), E10 and E11 with TC-06's type-filter cases, K4 with TC-17's pop-up (TC-11 owns K4).

**Smoke additions** (new rows, not TC-11 cases). Read-only: no item is pressed and "Mark all read" is never used.

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| SMK-bell-roles | For homeowner, treasurer, admin office, board and guard, the bell is in the top bar and opens its panel without a page error | happy | UI | smoke.spec.js::SMK-bell-roles | Planned |
| SMK-bell-unread | A persistent fixture homeowner with one unread notification sees "1" and the label "Notifications, 1 unread" (on staging this also proves the limit-10 listener's composite index) | happy | UI | smoke.spec.js::SMK-bell-unread | Planned |

**Cases**

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-11-A1 | No unread notifications shows no badge and the plain label | boundary | Unit | shared/domain/notificationBadge.test.js::TC-11-A1 | Planned |
| TC-11-A2 | Two unread show "2" and the label "Notifications, 2 unread" | happy | Unit | shared/domain/notificationBadge.test.js::TC-11-A2 | Planned |
| TC-11-A3 | Pressing an unread notification marks it read and lowers the count by one | happy | UI | bell-panel.spec.js::TC-11-A3 | Planned |
| TC-11-A4 | "Mark all read" clears the count and keeps every notification listed | happy | UI | bell-panel.spec.js::TC-11-A4 | Planned |
| TC-11-A5 | Read notifications are no longer highlighted or marked "Unread" | usability | Unit | web/src/features/notifications/panel-model.test.js::TC-11-A5 | Planned · one test with B5 |
| TC-11-A6 | Pressing an already read notification opens its page and leaves `readAt` unchanged | negative | Unit | web/src/features/notifications/bell-controller.test.js::TC-11-A6 | Planned · *provisional* |
| TC-11-A7 | "Mark all read" with nothing unread changes nothing and shows no error | boundary | Unit | web/src/features/notifications/bell-controller.test.js::TC-11-A7 | Planned |
| TC-11-A8 | The count is a number, not colour alone | usability | UI | bell-panel.spec.js::TC-11-A8 | Planned |
| TC-11-A9 | A notification arriving while the portal is open updates the count without a reload | integration | UI | bell-panel.spec.js::TC-11-A9 | Planned |
| TC-11-A10 | Nine unread show "9" with "Notifications, 9 unread"; ten show "9+" with "Notifications, more than 9 unread" *(v1.1)* | boundary | Unit | shared/domain/notificationBadge.test.js::TC-11-A10 | Planned |
| TC-11-A11 | Fourteen unread show "9+" and the label "Notifications, more than 9 unread" *(v1.1)* | happy | Unit | shared/domain/notificationBadge.test.js::TC-11-A11 | Planned · one test with A10 |
| TC-11-A12 | "Mark all read" pressed twice, or in two tabs, leaves every notification read once | concurrency | API | notifications-listeners.spec.js::TC-11-A12 | Planned |
| TC-11-A13 | "Mark all read" over more than 500 unread marks them all | boundary | API | notifications-listeners.spec.js::TC-11-A13 | Planned · *provisional* |
| TC-11-A14 | The count updates in a second tab after reading in the first | integration | API | notifications-listeners.spec.js::TC-11-A14 | Planned |
| TC-11-A15 | Reading one of ten unread turns "9+" back into "9" and the label back to "Notifications, 9 unread" *(v1.1)* | boundary | API | notifications-listeners.spec.js::TC-11-A15 | Planned |
| TC-11-A16 | Reading one of eleven unread keeps "9+" and "more than 9 unread" *(v1.1)* | boundary | API | notifications-listeners.spec.js::TC-11-A16 | Planned · *provisional* |
| TC-11-B1 | With 45 notifications, the 30 newest show and the limit note ends the panel | boundary | Unit | web/src/features/notifications/panel-model.test.js::TC-11-B1 | Planned |
| TC-11-B2 | With exactly 30, all 30 show and the limit note does not *(v1.1)* | boundary | Unit | web/src/features/notifications/panel-model.test.js::TC-11-B2 | Planned |
| TC-11-B3 | A notification from today shows "Today · {time}" in Manila time | boundary | Unit | shared/domain/notificationTime.test.js::TC-11-B3 | Planned · two zones |
| TC-11-B4 | Around Manila midnight the label switches from "Today" to the date | boundary | Unit | shared/domain/notificationTime.test.js::TC-11-B4 | Planned · two zones |
| TC-11-B5 | Unread items look different from read items, and are marked for screen readers | usability | Unit | web/src/features/notifications/panel-model.test.js::TC-11-B5 | Planned |
| TC-11-B6 | No notifications shows the empty message | usability | UI | bell-panel.spec.js::TC-11-B6 | Planned |
| TC-11-B7 | While loading, three skeleton rows show | usability | Unit | web/src/features/notifications/panel-model.test.js::TC-11-B7 | Planned |
| TC-11-B8 | A load failure shows the error with "Try again" | negative | Unit | web/src/features/notifications/panel-model.test.js::TC-11-B8 | Planned |
| TC-11-B9 | The rest of the page still works when notifications fail | negative | UI | bell-panel.spec.js::TC-11-B9 | Planned |
| TC-11-B10 | Offline shows the offline line | negative | Unit | web/src/features/notifications/panel-model.test.js::TC-11-B10 | Planned |
| TC-11-B11 | An announcement never reaches a resident's bell *(v1.1)* | negative | API | notify-announcement-alerts.spec.js::TC-11-B11 | Planned |
| TC-11-B12 | With 31 notifications, the 30 newest show with the limit note *(v1.1)* | boundary | Unit | web/src/features/notifications/panel-model.test.js::TC-11-B12 | Planned · one test with B1 |
| TC-11-B13 | A 31st notification arriving while the panel is open adds the limit note *(v1.1)* | integration | API | notifications-listeners.spec.js::TC-11-B13 | Planned |
| TC-11-C1 | "Statement ready" goes to each linked person with period, amount and due date | integration | API | notify-household-events.spec.js::TC-11-C1 | Planned |
| TC-11-C2 | "Billing not run" goes to each treasurer and opens Collections | integration | API | notify-staff-events.spec.js::TC-11-C2 | Planned |
| TC-11-C3 | "Payment submitted" goes to each treasurer and opens Approvals | integration | API | notify-staff-events.spec.js::TC-11-C3 | Planned |
| TC-11-C4 | "Payment approved" reaches the submitter and members linked at submission in the catalogue wording *(v1.1)* | integration | API | notify-household-events.spec.js::TC-11-C4 | Planned |
| TC-11-C5 | "Payment rejected" reaches the submitter and members linked at submission with the reason *(v1.1)* | integration | API | notify-household-events.spec.js::TC-11-C5 | Planned · Pending DPO (not blocking) |
| TC-11-C6 | "Receipt ready" goes only to members who may see the payment, and opens Dues & Payments *(v1.1)* | integration | API | notify-household-events.spec.js::TC-11-C6 | Planned |
| TC-11-C7 | "QR code replaced" goes to every other treasurer and every board member, with a route each can open *(v1.1)* | integration | API | notify-staff-events.spec.js::TC-11-C7 | Planned |
| TC-11-C8 | The treasurer who replaced the QR gets the self-alert | integration | API | notify-staff-events.spec.js::TC-11-C8 | Planned |
| TC-11-C9 | "Bill corrected" goes to each linked person | integration | API | notify-household-events.spec.js::TC-11-C9 | Blocked: REQ-046 draft (bill corrected) |
| TC-11-C10 | "Payment voided" reaches the submitter and members linked at submission with OR no. and reason *(v1.1)* | integration | API | notify-household-events.spec.js::TC-11-C10 | Planned · Pending DPO (not blocking) |
| TC-11-C11 | No notification says "paid", "received" or "sent to your email" unless it happened *(v1.1)* | usability | Unit | shared/domain/notificationCatalogue.test.js::TC-11-C11 | Planned |
| TC-11-C12 | Structured parameters never carry contact details; free text appears only in the allowed fields *(v1.1)* | security | API | notify-integrity.spec.js::TC-11-C12 | Planned · NG-1 part held · *provisional* · Pending DPO (not blocking) |
| TC-11-C13 | Text is built on screen from the event code, so a wording fix applies to stored notifications | back-compat | Unit | shared/domain/notificationCatalogue.test.js::TC-11-C13 | Planned · *provisional* |
| TC-11-C14 | An event code the screen doesn't know reads "There's an update about your account." with its date and time *(v1.1)* | back-compat | Unit | shared/domain/notificationCatalogue.test.js::TC-11-C14 | Planned |
| TC-11-C15 | A member linked after the payment was submitted gets the "made before you joined" approval, without reference ending or OR no. *(v1.1)* | security | API | notify-household-events.spec.js::TC-11-C15 | Planned |
| TC-11-C16 | A member linked after the payment was submitted gets no "Receipt ready" *(v1.1)* | negative | API | notify-household-events.spec.js::TC-11-C16 | Planned |
| TC-11-C17 | A member linked after the payment was submitted gets no rejection notice *(v1.1)* | negative | API | notify-household-events.spec.js::TC-11-C17 | Planned |
| TC-11-C18 | A member linked after the payment was submitted gets the "made before you joined" void, without OR no. or reason *(v1.1)* | security | API | notify-household-events.spec.js::TC-11-C18 | Planned |
| TC-11-C19 | Every board member gets "Payment voided by …", opening the Activity log *(v1.1)* | integration | API | notify-staff-events.spec.js::TC-11-C19 | Planned |
| TC-11-C20 | Treasurers, the admin office and guards get no void notification *(v1.1)* | negative | API | notify-staff-events.spec.js::TC-11-C20 | Planned |
| TC-11-C21 | "Billing stopped" goes to each treasurer with x of n and opens Collections *(v1.1)* | integration | API | notify-staff-events.spec.js::TC-11-C21 | Planned |
| TC-11-C22 | A first QR upload alerts every other treasurer and board member with the "set up" wording *(v1.1)* | security | API | notify-staff-events.spec.js::TC-11-C22 | Planned |
| TC-11-C23 | The treasurer who set up the QR gets the "set up" self-alert *(v1.1)* | integration | API | notify-staff-events.spec.js::TC-11-C23 | Planned |
| TC-11-C24 | A posted announcement alerts every other admin office member and treasurer *(v1.1)* | security | API | notify-announcement-alerts.spec.js::TC-11-C24 | Planned · *provisional* · Pending DPO (not blocking) |
| TC-11-C25 | The poster gets no alert for their own announcement *(v1.1)* | negative | API | notify-announcement-alerts.spec.js::TC-11-C25 | Planned |
| TC-11-C26 | Board members and guards get no announcement alert *(v1.1)* | negative | API | notify-announcement-alerts.spec.js::TC-11-C26 | Planned |
| TC-11-C27 | A person holding both the admin office and treasurer roles gets one alert, not two *(v1.1)* | data integrity | API | notify-announcement-alerts.spec.js::TC-11-C27 | Planned · *provisional* |
| TC-11-C28 | Free text in a notification shows as plain text, never as markup *(v1.1)* | security | UI | bell-panel.spec.js::TC-11-C28 | Planned |
| TC-11-C29 | The alert keeps the title as posted; editing the announcement sends no new alert *(v1.1)* | integration | API | notify-announcement-alerts.spec.js::TC-11-C29 | Planned |
| TC-11-C30 | "Your balance is updated" is true when the made-before approval arrives *(v1.1)* | integration | API | notify-household-events.spec.js::TC-11-C30 | Planned |
| TC-11-C31 | "Your balance is updated" is true when the made-before void arrives *(v1.1)* | integration | API | notify-household-events.spec.js::TC-11-C31 | Planned |
| TC-11-C32 | An unknown event code is reported to error monitoring with the code and no parameters *(v1.1)* | integration | Unit | shared/domain/notificationCatalogue.test.js::TC-11-C32 | Planned |
| TC-11-C33 | "Receipt ready" is never sent for a failed receipt file or for the void file *(v1.1)* | negative | API | notify-household-events.spec.js::TC-11-C33 | Planned |
| TC-11-D1 | Each linked person gets their own copy of a household event | integration | API | notify-household-events.spec.js::TC-11-D1 | Planned · one test with C1 |
| TC-11-D2 | Reading one person's copy leaves the other's unread | integration | API | notifications-rules.spec.js::TC-11-D2 | Planned |
| TC-11-D3 | Both treasurers get a payment-submitted notification | integration | API | notify-staff-events.spec.js::TC-11-D3 | Planned · one test with C3 |
| TC-11-D4 | The admin office gets no payment-submitted notification | negative | API | notify-staff-events.spec.js::TC-11-D4 | Planned · one test with C3 |
| TC-11-D5 | Guards and no-role accounts have an empty bell | negative | API | notify-staff-events.spec.js::TC-11-D5 | Planned |
| TC-11-D6 | A staff member whose role was removed gets no new staff notifications | security | API | notify-staff-events.spec.js::TC-11-D6 | Planned |
| TC-11-D7 | Her earlier notifications are kept | back-compat | API | notifications-rules.spec.js::TC-11-D7 | Planned |
| TC-11-D8 | A person linked after an event does not receive it | security | API | notify-household-events.spec.js::TC-11-D8 | Planned |
| TC-11-D9 | A treasurer who is also a homeowner has one bell, the same in both views *(v1.1)* | integration | Unit | web/src/features/notifications/bell-controller.test.js::TC-11-D9 | Planned |
| TC-11-D10 | Recipients are looked up when the event is written, not when it is read | integration | API | notify-staff-events.spec.js::TC-11-D10 | Planned |
| TC-11-D11 | The "linked at submission" line falls exactly at the submission time *(v1.1)* | boundary | Unit | shared/domain/notificationAudience.test.js::TC-11-D11 | Planned |
| TC-11-D12 | A submitter removed and linked again after submitting gets one notice per event, never both variants *(v1.1)* | security | API | notify-household-events.spec.js::TC-11-D12 | Planned · NG-4 part held |
| TC-11-D13 | A staff member whose role was removed gets no announcement alert *(v1.1)* | security | API | notify-announcement-alerts.spec.js::TC-11-D13 | Planned |
| TC-11-E1 | A household notification opens Dues & Payments | navigation | UI | bell-navigation.spec.js::TC-11-E1 | Planned |
| TC-11-E2 | A link not on the allow-list marks the item read and stays on the page | security | UI | bell-navigation.spec.js::TC-11-E2 | Planned |
| TC-11-E3 | `notify()` refuses to write a link that isn't a known route code | security | Unit | functions/src/notify/notify.test.js::TC-11-E3 | Planned · *provisional* |
| TC-11-E4 | A staff notification opens the staff page for that role | navigation | Unit | shared/domain/notificationRoutes.test.js::TC-11-E4 | Planned |
| TC-11-E5 | A removed staff member opening an old staff notification gets the no-access page | navigation | Unit | web/src/features/notifications/bell-controller.test.js::TC-11-E5 | Planned |
| TC-11-E6 | A notification about a payment already decided opens the current state | navigation | Unit | shared/domain/notificationRoutes.test.js::TC-11-E6 | Planned |
| TC-11-E7 | Back after opening a notification returns to the previous page | navigation | UI | bell-navigation.spec.js::TC-11-E7 | Planned |
| TC-11-E8 | In the Treasurer view, a household notification switches to "My household" and opens Dues & Payments *(v1.1)* | navigation | UI | bell-navigation.spec.js::TC-11-E8 | Planned |
| TC-11-E9 | In the household view, a staff notification switches to "Treasurer" and opens Approvals *(v1.1)* | navigation | Unit | shared/domain/notificationRoutes.test.js::TC-11-E9 | Planned |
| TC-11-E10 | A board member's QR alert opens the Activity log filtered to Settings, never Settings *(v1.1)* | navigation | UI | bell-navigation.spec.js::TC-11-E10 | Planned |
| TC-11-E11 | A board member's void alert opens the Activity log filtered to Payments *(v1.1)* | navigation | Unit | shared/domain/notificationRoutes.test.js::TC-11-E11 | Planned |
| TC-11-E12 | An announcement alert opens Announcements in the staff view *(v1.1)* | navigation | Unit | shared/domain/notificationRoutes.test.js::TC-11-E12 | Planned |
| TC-11-E13 | An alert for an announcement deleted since opens Announcements without error *(v1.1)* | stale reference | API | notify-announcement-alerts.spec.js::TC-11-E13 | Planned |
| TC-11-E14 | An unknown event with an unknown route is marked read and stays on the page *(v1.1)* | negative | Unit | web/src/features/notifications/bell-controller.test.js::TC-11-E14 | Planned |
| TC-11-E15 | An unknown event with a known route opens that route *(v1.1)* | navigation | Unit | web/src/features/notifications/bell-controller.test.js::TC-11-E15 | Planned |
| TC-11-F1 | Another person can't see or read your notification | security | API | notifications-rules.spec.js::TC-11-F1 | Planned |
| TC-11-F2 | A list query without the own-recipient filter is refused | security | API | notifications-rules.spec.js::TC-11-F2 | Planned · *provisional* |
| TC-11-F3 | Nobody can create a notification from the browser, including for themselves | security | API | notifications-rules.spec.js::TC-11-F3 | Planned |
| TC-11-F4 | `readAt` can only go from empty to the request time, once | security | API | notifications-rules.spec.js::TC-11-F4 | Planned · *provisional* |
| TC-11-F5 | The recipient can't change any field other than `readAt` | security | API | notifications-rules.spec.js::TC-11-F5 | Planned |
| TC-11-F6 | Nobody can delete a notification from the browser | security | API | notifications-rules.spec.js::TC-11-F6 | Planned |
| TC-11-F7 | A guard and a board member read only their own | security | API | notifications-rules.spec.js::TC-11-F7 | Planned |
| TC-11-F8 | A signed-out caller reads nothing | security | API | notifications-rules.spec.js::TC-11-F8 | Planned |
| TC-11-G1 | Within a minute of removal, the removed person's notifications about the lot are gone | security | API | notifications-member-cleanup.spec.js::TC-11-G1 | Planned · *provisional* |
| TC-11-G2 | Between removal and clean-up she can't read the lot's other data | security | API | notifications-member-cleanup.spec.js::TC-11-G2 | Planned |
| TC-11-G3 | New notifications about the lot go only to people linked at that moment *(v1.1)* | security | API | notifications-member-cleanup.spec.js::TC-11-G3 | Planned |
| TC-11-G4 | The clean-up deletes only that person's notifications for that lot | data integrity | API | notifications-member-cleanup.spec.js::TC-11-G4 | Planned |
| TC-11-G5 | A retried clean-up deletes nothing extra and leaves no error | concurrency | API | notifications-member-cleanup.spec.js::TC-11-G5 | Planned |
| TC-11-G6 | Clean-up of more than one batch | boundary | API (staging) | staging/notifications-cleanup-batch.staging.spec.js::TC-11-G6 | Planned |
| TC-11-G7 | A person removed and linked again starts with only new notifications | security | API | notifications-member-cleanup.spec.js::TC-11-G7 | Planned |
| TC-11-H1 | A resumed billing run gives each person one statement notification | concurrency | API | notify-integrity.spec.js::TC-11-H1 | Planned |
| TC-11-H2 | Notification ids follow `{eventCode}_{sourceId}_{uid}` *(v1.1)* | data integrity | API | notify-integrity.spec.js::TC-11-H2 | Planned · *provisional* |
| TC-11-H3 | Calling `notify()` twice for the same event leaves one notification, still unread or read | concurrency | API | notify-integrity.spec.js::TC-11-H3 | Planned · *provisional* |
| TC-11-H4 | Two different events about the same source make two notifications | negative | API | notify-household-events.spec.js::TC-11-H4 | Planned |
| TC-11-H5 | The "billing stopped" reminder is sent once per period *(v1.1)* | concurrency | API | notify-staff-events.spec.js::TC-11-H5 | Planned |
| TC-11-H6 | "Receipt ready" is sent once even when the file becomes ready after a sweep retry *(v1.1)* | concurrency | API | notify-household-events.spec.js::TC-11-H6 | Planned |
| TC-11-H7 | A repeated audit-trigger delivery for one post gives each staff member one alert *(v1.1)* | concurrency | API | notify-announcement-alerts.spec.js::TC-11-H7 | Planned |
| TC-11-I1 | A notification 13 months old is deleted by the daily job | happy | API | notifications-retention.spec.js::TC-11-I1 | Planned · Pending DPO (not blocking) · two zones |
| TC-11-I2 | A notification is kept on the same Manila date 12 months on, and deleted on the next day's run *(v1.1)* | boundary | Unit | shared/domain/notificationRetention.test.js::TC-11-I2 | Planned · Pending DPO (not blocking) · two zones |
| TC-11-I3 | The job also deletes read and unread alike, and only notifications | data integrity | API | notifications-retention.spec.js::TC-11-I3 | Planned · two zones |
| TC-11-I4 | The boundary uses the Manila date, not UTC *(v1.1)* | boundary | Unit | shared/domain/notificationRetention.test.js::TC-11-I4 | Planned · two zones |
| TC-11-I5 | One minute before the Manila day 12 months earlier is deleted *(v1.1)* | boundary | Unit | shared/domain/notificationRetention.test.js::TC-11-I5 | Planned · two zones |
| TC-11-I6 | The boundary across a year end *(v1.1)* | boundary | Unit | shared/domain/notificationRetention.test.js::TC-11-I6 | Planned · two zones |
| TC-11-I7 | The boundary when the job runs on Feb 29 *(v1.1)* | boundary | Unit | shared/domain/notificationRetention.test.js::TC-11-I7 | Planned · NG-3 part held · two zones |
| TC-11-J1 | Enter on the bell opens the panel and moves focus to its heading | usability | UI | bell-accessibility.spec.js::TC-11-J1 | Planned |
| TC-11-J2 | Escape closes the panel and returns focus to the bell | usability | UI | bell-accessibility.spec.js::TC-11-J2 | Planned |
| TC-11-J3 | Each item is a button at least 44 px tall reachable by Tab | usability | UI | bell-accessibility.spec.js::TC-11-J3 | Planned |
| TC-11-J4 | On a phone the panel is a dialog that traps focus | usability | UI (mobile) | bell-phone.spec.js::TC-11-J4 | Planned |
| TC-11-J5 | At 375 px the panel fills the screen with "Close" at the top | usability | UI (mobile) | bell-phone.spec.js::TC-11-J5 | Blocked: DEF-001 open (no viewport meta) |
| TC-11-J6 | The page behind doesn't scroll while the phone panel is open | usability | UI (mobile) | bell-phone.spec.js::TC-11-J6 | Blocked: DEF-001 open (no viewport meta) |
| TC-11-J7 | On desktop the panel is the 360 px dropdown | usability | UI | bell-accessibility.spec.js::TC-11-J7 | Planned |
| TC-11-J8 | The badge doesn't change the top bar's width | usability | UI | bell-accessibility.spec.js::TC-11-J8 | Planned |
| TC-11-J9 | The bell and the 375 px menu button don't collide | usability | UI (mobile) | bell-phone.spec.js::TC-11-J9 | Blocked: DEF-001 open (no viewport meta) |
| TC-11-J10 | A 100-character announcement title wraps inside the item at 375 px and is read in full *(v1.1)* | boundary | UI (mobile) | bell-phone.spec.js::TC-11-J10 | Blocked: DEF-001 open (no viewport meta) |
| TC-11-K1 | Every role has the bell on every page | navigation | UI | bell-navigation.spec.js::TC-11-K1 | Planned |
| TC-11-K2 | Opening and closing the panel doesn't change the page or the highlighted menu item | navigation | UI | bell-navigation.spec.js::TC-11-K2 | Planned |
| TC-11-K3 | A reload with the panel open reopens the page with the panel closed | navigation | Unit | web/src/features/notifications/bell-controller.test.js::TC-11-K3 | Planned |
| TC-11-K4 | An open panel doesn't block the important announcement pop-up | navigation | UI | bell-navigation.spec.js::TC-11-K4 | Planned |
| TC-11-K5 | Signing out clears the bell | security | UI | bell-navigation.spec.js::TC-11-K5 | Planned |
| TC-11-L1 | The unread count comes from a bounded live listener | data integrity | Unit | web/src/features/notifications/bell-controller.test.js::TC-11-L1 | Planned · *provisional* |
| TC-11-L2 | The list listener asks for 31, runs only while the panel is open *(v1.1)* | data integrity | Unit | web/src/features/notifications/bell-controller.test.js::TC-11-L2 | Planned · *provisional* |
| TC-11-X1 | 15 minutes looking for duplicate, missing or leaked notifications | exploratory | Manual | Manual: exploratory charter::TC-11-X1 | Planned |
| TC-11-X2 | 10 minutes using the bell one-handed on a phone and with a screen reader | exploratory | Manual | Manual: exploratory charter::TC-11-X2 | Planned |
| TC-11-X3 | 15 minutes trying to make a later-joined owner see an earlier payment's details *(v1.1)* | exploratory | Manual | Manual: exploratory charter::TC-11-X3 | Planned |

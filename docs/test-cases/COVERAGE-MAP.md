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

Triaged by QE 2026-11-28 from [TC-01 v1.1](TC-01-sign-in-v1.md) (owner-approved), and re-triaged the same day for **v1.2** (aligned to REQ-001 r4, owner-approved): 71 new rows, F12 and Q6 moved from Unit to UI, 15 rows unblocked, scenario titles refreshed to v1.2's wording. Development is on hold until the owner closes the client deal; triage wrote no test code. Unlike the rows above, these target the **real app** (Firebase Auth + Firestore on the Emulator Suite), which doesn't exist yet, so nothing is automated and every row is **Planned** or **Blocked** on the gap it names. Reasons, locator contract and automation order are in TC-01's **QE triage** section. Unit files are Dev's, under `web/src/` (paths anticipated from SA-001); API specs live in `tests/specs/api/`, staging specs in `tests/specs/staging/`, UI specs in `tests/specs/ui/`. *(staging)* rows run on `hoa-portal-staging`; *(console)* rows are console reads, and on production only the owner does them.

| Layer | Cases | Share of automated | Blocked |
|---|---|---|---|
| Unit | 47 | 21% | 0 |
| API | 55 (4 on staging) | 24% | 2 (F20, J22) |
| UI | 123 | 55% | 0 |
| Manual | 27 (15 staging, 6 console) | — | 0 |
| **Total** | **252** | | **2** |

**Gaps:** none. Every case has a layer and a named test or manual run. **Overlaps:** none; where a case's message is the same copy another layer proves (C1's message is C6's mapping), the UI row asserts only what the browser adds. J26 is one API row: its rules test fixes how the page counts 80 characters, and G15's unit test reuses that string (not a second row). **Shape:** UI is well above the 10% target; raised with Sol Arch in TC-01's QE triage, with the cases that could move down.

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
| TC-01-F11 | If the person record didn't save, "Continue" offline shows the save message within 15 seconds and keeps the code | data integrity | API | account-creation.spec.js::TC-01-F11 | Planned |
| TC-01-F12 | A Google account with no profile name is asked "What's your name?" | boundary | UI | name-page.spec.js::TC-01-F12 | Planned |
| TC-01-F13 | "Continue with Google" on the create-account page lands a new person on invite-code entry | happy | UI | create-account.spec.js::TC-01-F13 | Planned |
| TC-01-F14 | A new Google account arrives verified and shows no verification banner | usability | Manual *(staging)* | Manual: staging Google session::TC-01-F14 | Planned |
| TC-01-F15 | The verification banner never shows on signed-out pages | usability | Unit | shell-state.test.js::TC-01-F15 | Planned |
| TC-01-F16 | The verification banner can't be dismissed | usability | UI | verify-banner.spec.js::TC-01-F16 | Planned |
| TC-01-F17 | "Send again" reads "Sending…", then the banner reads "Sent. Check your inbox." in place | usability | UI | verify-banner.spec.js::TC-01-F17 | Planned |
| TC-01-F18 | When Firebase refuses another verification email, the banner says to wait | negative | Unit | auth-messages.test.js::TC-01-F18 | Planned |
| TC-01-F19 | The banner shows on every signed-in page for an unverified account | usability | UI | verify-banner.spec.js::TC-01-F19 | Planned |
| TC-01-F20 | A missing person record stops the invite code being used up | data integrity | API | account-creation.spec.js::TC-01-F20 | Blocked on REQ-004 (the r4 follow-up is not in REQ-004 r5) |
| TC-01-F21 | Pressing "Continue" again once online creates the record, then checks the code | data integrity | API | account-creation.spec.js::TC-01-F21 | Planned |
| TC-01-F22 | If the portal was closed before the record saved, the next open asks "What's your name?" first | data integrity | Unit | landing.test.js::TC-01-F22 | Planned |
| TC-01-F23 | A Google sign-up whose record is missing is not asked for a name | data integrity | API | google-account.spec.js::TC-01-F23 | Planned |
| TC-01-F24 | Entering a name on "What's your name?" saves it and opens "Enter your invite code" | happy | UI | name-page.spec.js::TC-01-F24 | Planned |
| TC-01-F25 | While saving the name, "Continue" reads "Saving…" and is disabled | usability | UI | name-page.spec.js::TC-01-F25 | Planned |
| TC-01-F26 | If the name doesn't save within 15 seconds, the save message shows and "Continue" works again | negative | Unit | auth-controller.test.js::TC-01-F26 | Planned |
| TC-01-F27 | The name page applies the same name checks as create-account | negative | Unit | validate.test.js::TC-01-F27 | Planned |
| TC-01-F28 | Signing up with Google takes the name from the Google profile | happy | API | google-account.spec.js::TC-01-F28 | Planned |
| TC-01-F29 | A later Google profile name change doesn't overwrite the stored name | data integrity | API | google-account.spec.js::TC-01-F29 | Planned |
| TC-01-F30 | A Google profile name longer than 80 characters is cut to 80, then trimmed | boundary | Unit | person-name.test.js::TC-01-F30 | Planned |
| TC-01-F31 | A Google profile name of only spaces counts as no name | boundary | Unit | person-name.test.js::TC-01-F31 | Planned |
| TC-01-F32 | A name typed with spaces around it is stored without them | boundary | Unit | person-name.test.js::TC-01-F32 | Planned |
| TC-01-F33 | While creating the account, the button reads "Creating account…" and is disabled | usability | UI | create-account.spec.js::TC-01-F33 | Planned |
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
| TC-01-J17 | A person cannot update their own person record in R1 | security | API | rules-users.spec.js::TC-01-J17 | Planned |
| TC-01-J18 | A person cannot delete their own person record | security | API | rules-users.spec.js::TC-01-J18 | Planned |
| TC-01-J19 | Nobody signed in as a homeowner can list the people collection | security | API | rules-users.spec.js::TC-01-J19 | Planned |
| TC-01-J20 | A homeowner cannot read another household's person's record | security | API | rules-users.spec.js::TC-01-J20 | Planned |
| TC-01-J21 | A homeowner cannot write another person's record | security | API | rules-users.spec.js::TC-01-J21 | Planned |
| TC-01-J22 | A member of the same household reading your person record | security | API | rules-users.spec.js::TC-01-J22 | Blocked on Sol Arch (SA-001 §8.2) |
| TC-01-J23 | A guard or board account cannot read any person record | security | API | rules-users.spec.js::TC-01-J23 | Planned |
| TC-01-J24 | The rules refuse a name with spaces around it | security | API | rules-users.spec.js::TC-01-J24 | Planned |
| TC-01-J25 | The rules accept a name of 1 to 80 characters and refuse empty or 81 | boundary | API | rules-users.spec.js::TC-01-J25 | Planned |
| TC-01-J26 | The page and the rules count "ñ" and an emoji the same way at the 80 limit | boundary | API | rules-users.spec.js::TC-01-J26 | Planned |
| TC-01-J27 | A guard-only account cannot read household data or anyone else's staff record | security | API | rules-access.spec.js::TC-01-J27 | Planned |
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

Triaged by QE 2026-11-28 from [TC-02 v1](TC-02-roles-and-permissions-v1.md) (owner-approved). Like TC-01's rows, these target the **real app** (Firebase Auth, Firestore, Storage and Functions on the Emulator Suite), which doesn't exist yet, so nothing is automated and every row is **Planned** or **Blocked** on the BA gap it names (gaps are numbered as in TC-02's *Requirement gaps for the BA*). Reasons, the Unit list for Dev, the locator contract and the automation order are in TC-02's **QE triage** section. Unit files are Dev's, under `web/src/app/` and `scripts/set-role/` (paths anticipated from SA-001); API specs live in `tests/specs/api/`, UI specs in `tests/specs/ui/`. No row runs on staging. *(forced refresh)* rows force the token refresh on the emulator. Firestore and Storage rules are proven only by these API rows; SonarQube can't read them.

| Layer | Cases | Share of automated | Blocked |
|---|---|---|---|
| Unit | 19 | 11% | 1 |
| API | 93 | 55% | 28 |
| UI | 56 (2 forced refresh) | 33% | 4 |
| Manual | 4 | — | 0 |
| **Total** | **172** | | **33** |

**Gaps:** none. Every case has a layer and a named test or manual run. **Overlaps:** none by layer. A2, A4, A6 and A8 (Unit, menu model) are contained in A1, A3, A5 and A7 (UI, rendered menu), and D5 may duplicate a TC-04 rules case; both are raised with QA in TC-02's findings. **Shape:** API-heavy, as a rules requirement should be; UI is above the 10% target, mostly menus, the switch and the no-access page.

**Effect on the rows above:** NAV-02 and NAV-04 retire in the real app (replaced by TC-02-F\* and TC-02-L3); `SMK-admin-nav` and `SMK-guard-nav` stay for the mock-up only. Those rows are left as they are until then.

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-02-A1 | Homeowner sees exactly the R1 homeowner menu | happy | UI | role-menus.spec.js::TC-02-A1 `@smoke` | Planned |
| TC-02-A2 | Homeowner's menu does not show Homeowners | security | Unit | menu.test.js::TC-02-A2 | Planned |
| TC-02-A3 | Admin office staff see the R1 admin menu, without Approvals | happy | UI | role-menus.spec.js::TC-02-A3 `@smoke` | Planned |
| TC-02-A4 | Admin's menu does not show Accounting | security | Unit | menu.test.js::TC-02-A4 | Planned |
| TC-02-A5 | Treasurer sees the R1 treasurer menu | happy | UI | role-menus.spec.js::TC-02-A5 `@smoke` | Planned |
| TC-02-A6 | Treasurer's menu does not show Scan Pass | security | Unit | menu.test.js::TC-02-A6 | Planned |
| TC-02-A7 | Board member sees only Dashboard in R1 | happy | UI | role-menus.spec.js::TC-02-A7 `@smoke` | Planned |
| TC-02-A8 | Board member's menu does not show Homeowners | security | Unit | menu.test.js::TC-02-A8 | Planned |
| TC-02-A9 | A guard-role account sees no household, money or staff pages in R1 | security | Unit | menu.test.js::TC-02-A9 | Planned |
| TC-02-A10 | Menus for unreleased features appear for no role | negative | Unit | menu.test.js::TC-02-A10 | Planned |
| TC-02-A11 | Role names use the same word on every screen | usability | Unit | source-checks.test.js::TC-02-A11 | Blocked on BA gap 7 |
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
| TC-02-B39 | ZZ Guard G1: Read `staff` or `auditLog`, refused | security | API | rules-roles.spec.js::TC-02-B39 | Planned |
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
| TC-02-C13 | Homeowner, board and guard cannot create invitations | security | API | callables-roles.spec.js::TC-02-C13 | Planned |
| TC-02-C14 | A refused decision consumes no receipt number | data integrity | API | receipt-counter.exclusive.spec.js::TC-02-C14 | Blocked on BA gap 10 (payments, bills) |
| TC-02-D1 | A homeowner's device cannot read another household's bills | security | API | rules-household-isolation.spec.js::TC-02-D1 | Blocked on BA gap 10 (payments, bills) |
| TC-02-D2 | A query mixing own and another household's id is refused | security | API | rules-household-isolation.spec.js::TC-02-D2 | Blocked on BA gap 10 (payments, bills) |
| TC-02-D3 | A query for bills with no household filter is refused | security | API | rules-household-isolation.spec.js::TC-02-D3 | Blocked on BA gap 10 (payments, bills) |
| TC-02-D4 | A homeowner can read their own household's bills (control) | happy | API | rules-household-isolation.spec.js::TC-02-D4 | Blocked on BA gap 10 (payments, bills) |
| TC-02-D5 | A homeowner removed from a household is refused on their next read | security | API | rules-household-isolation.spec.js::TC-02-D5 | Planned |
| TC-02-D6 | A homeowner's notifications never show staff notifications | security | API | rules-household-isolation.spec.js::TC-02-D6 | Planned |
| TC-02-E1 | The board's R1 dashboard shows the view-only note | usability | UI | board-view.spec.js::TC-02-E1 | Blocked on BA gap 2 |
| TC-02-E2 | The board's R1 dashboard has no control that changes a record | security | UI | board-view.spec.js::TC-02-E2 | Planned |
| TC-02-E3 | (R2) A board member opening Accounting sees collections and expenses | happy | UI | board-view.spec.js::TC-02-E3 | Blocked on BA gap 2 |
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
| TC-02-H1 | After a grant, Settings → Staff lists "ZZ Treasurer T1 · Treasurer" | happy | UI | staff-settings.spec.js::TC-02-H1 | Planned |
| TC-02-H2 | The grant writes one `staff` record with who granted it and the request it cites *(provisional)* | data integrity | API | set-role-script.spec.js::TC-02-H2 | Planned |
| TC-02-H3 | The grant writes an activity log entry with ids only | data integrity | API | set-role-script.spec.js::TC-02-H3 | Planned |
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

Triaged by QE 2026-11-28 from [TC-03 v1 r3](TC-03-household-directory-v1.md) (owner-approved, on `main`), against REQ-003 r4 and SA-001 r3 (Final). Like the TC-01, TC-02 and TC-04 rows, these target the **real app** (Firebase Auth, Firestore, Functions and Storage on the Emulator Suite), which doesn't exist yet. Nothing is automated. Each row is:

- **Planned**;
- **Planned (… part not asserted)**: the case cites an open BA gap (NG*n*) only under *Don't assert*, so it runs now without that part;
- **Deferred: Step 2**, waiting for REQ-004's email provider;
- **Blocked** on decision 2 (the lot key, waiting on the admin office) or NG8, with no layer guessed;
- or **Covered by** a TC-02 or TC-04 row that already proves the same thing. That row's test is reported for both ids, and no second test is written.

Reasons, the Unit list for Dev, the locator contract, the spec list, the automation order and the findings are in TC-03's **QE triage** section. Unit files are Dev's, under `shared/domain/` and `web/src/features/households/` (paths anticipated from SA-001 r3 §9). API specs live in `tests/specs/api/`, the staging spec in `tests/specs/staging/`, UI specs in `tests/specs/ui/`.

| Layer | Cases | Share of new automated | Blocked | Deferred: Step 2 |
|---|---|---|---|---|
| Unit | 103 | 32% | 0 | 0 |
| API | 128 (1 on staging) | 40% | 0 | 2 |
| UI | 89 (8 `mobile`, 3 `exclusive`) | 28% | 0 | 0 |
| Journey | 1 | <1% | 0 | 0 |
| Manual | 5 | — | 0 | 0 |
| Blocked, no layer yet | 5 | — | 5 | 0 |
| Covered by another plan | 19 (2 Unit, 13 API, 4 UI) | — | — | — |
| **Total** | **350** | | **5** | **2** |

21 Planned rows run without an open part; 5 UI rows fail until DEF-001 is fixed.

**Gaps:** none. Every case has a layer, a named test or manual run, a cross-reference, or a stated block.

**Overlaps:** none by layer. 19 TC-03 cases are cross-references to TC-02 and TC-04 rows (listed in TC-03's QE triage), and 8 more are scoped to the part those rows don't cover (the scope is in the Scenario column). One possible overlap is left for TC-04's owner: TC-04-S3's "shows Not invited" half is also TC-03-A4 (TC-03 finding, "For QE TC-04").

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
| TC-03-H1 | The Deactivate confirm reads the copy of record | ui/ux | UI | ui/household-dialog.spec.js::TC-03-H1 | Planned |
| TC-03-H2 | Confirming Deactivate stores the household as inactive | happy path | API | api/households-active.spec.js::TC-03-H2 | Planned |
| TC-03-H3 | A deactivated household's records are kept | data integrity | API | api/households-active.spec.js::TC-03-H3 | Planned |
| TC-03-H4 | Deactivating stops the household's unused invitation | integration | API | api/invites-redeem.spec.js::TC-04-J13 | Covered by TC-04-J13: no new test · Planned |
| TC-03-H5 | Deactivate writes one `household.deactivated` record | data integrity | API | api/households-active.spec.js::TC-03-H5 | Planned |
| TC-03-H6 | After Reactivate the default list includes the household and the Inactive filter doesn't | happy path | API | api/households-active.spec.js::TC-03-H6 | Planned |
| TC-03-H7 | Reactivate keeps the name, contacts and members | data integrity | API | api/households-active.spec.js::TC-03-H7 | Planned |
| TC-03-H8 | Reactivate doesn't bring a cancelled invitation back | integration | API | api/invites-redeem.spec.js::TC-04-J16 | Covered by TC-04-J16: no new test · Blocked on TC-04 G-5 (see TC-03 QE findings) |
| TC-03-H9 | Double-tapping Deactivate's confirm writes one change | concurrency | Unit | web/src/features/households/household-dialog-controller.test.js::TC-03-H9 | Planned |
| TC-03-H10 | Deactivate on an inactive household or Reactivate on an active one is refused with no record | negative | API | api/households-active.spec.js::TC-03-H10 | Planned |
| TC-03-H11 | Deactivating a "Not invited" household changes only its active state | boundary | API | api/households-active.spec.js::TC-03-H11 | Planned |
| TC-03-H12 | Deactivating an "Invite expired" household keeps the code refused | boundary | API | api/households-active.spec.js::TC-03-H12 | Planned |
| TC-03-H13 | An inactive household's row offers only Reactivate | ui/ux | UI | ui/households-directory.spec.js::TC-03-H13 | Planned |
| TC-03-H14 | Deactivating a "Linked" household leaves its member records in place | boundary | API | api/households-active.spec.js::TC-03-H14 | Planned |
| TC-03-H15 | Cancel on the Deactivate confirm leaves the household active | negative | UI | ui/household-dialog.spec.js::TC-03-H15 | Planned |
| TC-03-H16 | The default list excludes an inactive household and the Inactive filter includes it | integration | API | api/households-queries.spec.js::TC-03-H16 | Planned |
| TC-03-H17 | After a deactivation the Inactive chip rises by one and All falls by one, without a reload | ui/ux | UI | ui/households-directory.spec.js::TC-03-H17 | Planned |
| TC-03-H18 | Reactivate writes one `household.reactivated` record | data integrity | API | api/households-active.spec.js::TC-03-H18 | Planned |
| TC-03-H19 | A reactivated household that still has members gets link status "Linked" | integration | API | api/households-active.spec.js::TC-03-H19 | Planned |
| TC-03-H20 | A reactivated household with no members gets link status "Not invited" | integration | API | api/households-active.spec.js::TC-03-H20 | Planned |
| TC-03-H21 | An invitation for an inactive household is refused by the server | security / role | API | api/invites-create.spec.js::TC-04-J17 | Covered by TC-04-J17: no new test · Planned · *provisional* |
| TC-03-H22 | An inactive household can't be selected for "Invite selected" | negative | UI | ui/households-directory.spec.js::TC-03-H22 | Planned |
| TC-03-H23 | Undo on the deactivate toast within 10 seconds makes the household active again | happy path | Blocked | — | Blocked on NG8 |
| TC-03-H24 | Cancel on the Reactivate confirm leaves the household inactive | negative | UI | ui/household-dialog.spec.js::TC-03-H24 | Planned |
| TC-03-H25 | Deactivate and Reactivate each update the household's last-changed time | data integrity | API | api/households-active.spec.js::TC-03-H25 | Planned |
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
| TC-03-K30 | The Reactivate confirm reads the copy of record, with and without linked members | ui/ux | UI | ui/household-dialog.spec.js::TC-03-K30 | Planned (NG2 part not asserted) |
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
| TC-03-M17 | Admin office staff and guards can't read household audit records *(scope: admin office half; the guard half is TC-02-B39)* | security / role | API | api/rules-households.spec.js::TC-03-M17 | Planned |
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

## TC-12 Approve or reject a payment (REQ-012): planned for the real app

**S3 cross-plan reconciliation (TC-12 to TC-17, 2026-12-07).** The six triages ran in parallel and were reconciled when assembled. Pay dues → approve → receipt has one Journey test (TC-12-C4 with TC-13-B19). TC-12-F22 is proven by TC-13-H4 (Unit). TC-14-E11 is proven by TC-13-D13. TC-15-L3 is proven by TC-14-F8. TC-15-L9 and L11 leave the approval step to TC-12 (C23, C24) and the void step to TC-14 (F12, F13). A cross-reference row keeps its own plan's layer, and its status names the test that proves it. Each plan's **QE triage** section ends with the same reconciliation. TC-16 (triaged afresh on 2026-12-07) keeps every claim TC-15 and TC-17 make about it: TC-17-D7 and D10 run in TC-16-F16's Unit test (`shared/domain/announcementSelection.test.js`); TC-17-L8 runs in TC-16-G20's test, and "TC-16's edit-lock spec" is `api/announcement-edit-lock.spec.js`; TC-17-C5's banner sentence is TC-16-F9 (API) with F15 (Unit); TC-17 NG-1 = TC-16 NG-8. TC-16-N4 runs in TC-15-E8's UI test and TC-16-H3's dashboard half is TC-15-E4's; TC-16-P1 is proved by TC-16 at API with the card query, so TC-15-E1 doesn't report it. TC-16 also asks TC-17-H4's UI test to assert no banner in the guard app (TC-16-J4's guard-app half), and uses TC-17-F2's test for TC-16-F10's read half.


Triaged by QE from [TC-12](TC-12-approve-or-reject-a-payment-v1.md) v1.1 on 2026-12-07 (owner-approved the same day; REQ-012 r8; SA-001 r6 Final). This is the plan's first triage: v1 was never triaged. Like the rows above, these target the **real app** (`decidePayment`, Firestore and Storage rules on the Emulator Suite), which doesn't exist yet, so nothing is automated. Each row is:

- **Planned**;
- **Planned (needs Dev clock / fault hook)** for the five *Emulator only* cases;
- **Planned (needs DEF-001 fixed)** for K1;
- or **Blocked** on the DPO's confirmation of decision 6 (B8, B17).

**NG-n part held** marks a row where one named part waits on a new BA gap; the rest of the row is automated now. *provisional* marks a row that rests on a REQ-012 detail SA-001 doesn't carry yet (check order, `decidedByName`, `paymentRefs` deleted on reject, the receipt snapshot, `pendingCentavos`, `openBills` and so on). **Cross-reference** marks a row whose test belongs to another plan and reports the TC-12 id too. Money and numbers are asserted at data level; no notification leaves the emulator.

Reasons, the Unit list for Dev, the locator contract and the automation order are in TC-12's **QE triage** section. Unit files are Dev's, under `shared/domain/` and `web/src/features/approvals/` (paths anticipated from SA-001 §9). API specs live in `tests/specs/api/`, UI specs in `tests/specs/ui/`. Each API file runs against its own emulator project, so `counters/or` is file-local.

| Layer | Cases | P1 | Share of automated | Blocked | NG-n part held | *provisional* |
|---|---|---|---|---|---|---|
| Unit | 40 | 16 | 24% | 0 | 2 | 5 |
| API | 72 (5 *Emulator only*; 5 cross-references) | 52 | 44% | 2 | 4 | 26 |
| UI | 51 (2 `mobile`, 4 `exclusive`; 6 cross-references) | 19 | 31% | 0 | 1 | 4 |
| Journey | 1 | 1 | <1% | 0 | 0 | 0 |
| Manual | 3 | 0 | — | 0 | 0 | 0 |
| **Total** | **167** | **88** | | **2** | **7** | **35** |

165 rows are runnable once the app exists. F10 was retired in v1.1, and it has no row.

**Gaps:** none. Every live case has one layer and a named test or manual run. Eleven rows are run by another plan's test, listed below. Those plans (TC-02, TC-09, TC-10, TC-13, TC-14, TC-15) must keep the named case when they're triaged.

**Shape:** Unit is low against the 70/20/10 aim, because the feature is one money transaction whose promises are mostly "nothing else was written". This is raised with Sol Arch. If `decisionCheck` returns the whole enumeration outcome, the outcome selection of F1, F3, F4, F9, F17, F18 and F21 can move to Unit.

**Overlaps:**

- **TC-12 keeps the test, and it also reports:**
  - TC-13-C9 (B15), TC-13-C10 (B16), TC-13-H4 (F22);
  - TC-13-H3's server half (F11), and TC-13-H2's numbering half (F7, *proposed*);
  - TC-11-C4 (C9), TC-11-C5 (D10), TC-11-C15 (H4), TC-11-C17 (D21), and TC-11-C3's routing half (I5);
  - TC-10-K15 (D20), TC-10-C4 (E1), and TC-10-J8 with TC-13-F12's create and counter halves (N2);
  - TC-14-P6 (I8);
  - TC-15-L11's approval half (C23), and TC-15-L9's approval steps (C24);
  - TC-13-B10 (C17, one Unit table).
- **Another plan keeps the test:**
  - B17 → TC-10-K3;
  - C11 → TC-09-F1;
  - C21 → TC-09-B5;
  - C22 → TC-15-B3;
  - D8 → TC-09-E3;
  - D22 → TC-09-E17;
  - E5 → TC-14-K2 (with TC-10-C5);
  - E6 → TC-10-C6;
  - F12 → TC-14-H5;
  - G15 → TC-02-I3;
  - H6 → TC-13-K9 (also TC-11-C16).
- **Inside TC-12, at the same layer:** C14, C15 and C16 share one ledger fixture (Unit); E7 runs in E1's test; F21 shares F17's setup. Each runs as one test reporting every id.
- **Split by contract, not duplicated:** the conflict copy of F1, F3, F4, F9, F13, F17, F21 and G6 is asserted in `decision-messages.test.js`, and their API tests assert the error code. G9's menu and route rows run in G7's UI test.

**Smoke additions** (new rows, not TC-12 cases). Item 3 of the plan (no payment approvals for admin) is one more assertion in the existing `SMK-admin-nav`, so it has no row here.

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| SMK-treasurer-approvals | A treasurer sees Approvals with a numeric badge; the list opens with "Payments to approve · Check each reference number…" and the pending list or the empty message | happy | UI | smoke.spec.js::SMK-treasurer-approvals | Planned |
| SMK-treasurer-payment-review | A seeded pending payment opens with the screenshot area, details, Approve and Reject (neither pressed) | happy | UI | smoke.spec.js::SMK-treasurer-payment-review | Planned |

**Cases**

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-12-A1 | The menu badge shows the number of pending payments, the same as the list | happy | API | api/approvals-queue.exclusive.spec.js::TC-12-A1 | Planned |
| TC-12-A2 | Pending payments are listed oldest first | happy | API | api/approvals-queue.exclusive.spec.js::TC-12-A2 | Planned |
| TC-12-A3 | Each card shows the lot, amount, reference number as typed and date submitted | usability | Unit | web/src/features/approvals/approval-view.test.js::TC-12-A3 | Planned |
| TC-12-A4 | No pending payments shows the empty message | usability | UI | ui/approvals-queue.exclusive.spec.js::TC-12-A4 | Planned |
| TC-12-A5 | On a slow connection, placeholder rows show, never a blank page | usability | UI | approvals-queue.spec.js::TC-12-A5 | Planned |
| TC-12-A6 | The badge and list go down after the treasurer's own decision, without a reload | integration | UI | ui/approvals-queue.exclusive.spec.js::TC-12-A6 | Planned |
| TC-12-A7 | A list load failure says so and offers "Try again", never "All payments are reviewed" | negative | UI | approvals-queue.spec.js::TC-12-A7 | Planned |
| TC-12-A8 | Approving the last pending payment shows the empty message | boundary | UI | ui/approvals-queue.exclusive.spec.js::TC-12-A8 | Planned |
| TC-12-A9 | Another treasurer's badge catches up on their next page change | integration | UI | ui/approvals-queue.exclusive.spec.js::TC-12-A9 | Planned |
| TC-12-A10 | A treasurer's badge counts her own household's payment, which she can't decide | boundary | API | api/approvals-queue.exclusive.spec.js::TC-12-A10 | Planned |
| TC-12-A11 | "Try again" after a load failure loads the list | negative | UI | approvals-queue.spec.js::TC-12-A11 | Planned |
| TC-12-B1 | The review shows lot, submitter, amount, reference, date paid and "Balance now" | happy | Unit | web/src/features/approvals/approval-view.test.js::TC-12-B1 | Planned |
| TC-12-B2 | The screenshot is shown with its alt text and opens full size by keyboard | usability | UI | payment-review.spec.js::TC-12-B2 | Planned |
| TC-12-B3 | The submitter's name shows, not the owner on file, when a family member submitted | integration | Unit | web/src/features/approvals/approval-view.test.js::TC-12-B3 | Planned |
| TC-12-B4 | A payment made with a replaced QR shows "Paid using the QR code replaced on {date}" | integration | Unit | web/src/features/approvals/approval-view.test.js::TC-12-B4 | Planned |
| TC-12-B5 | A payment made with the current QR shows no "replaced" line | negative | Unit | web/src/features/approvals/approval-view.test.js::TC-12-B5 | Planned |
| TC-12-B6 | A screenshot that won't load says so in its area | negative | UI | payment-review.spec.js::TC-12-B6 | Planned |
| TC-12-B7 | Approve and Reject still work when the screenshot won't load | negative | UI | payment-review.spec.js::TC-12-B7 | Planned |
| TC-12-B8 | The admin office can't open a payment screenshot | security | API | storage-proofs.spec.js::TC-12-B8 | Blocked: DPO (decision 6) |
| TC-12-B9 | Board and guard can't open a payment screenshot | security | API | storage-proofs.spec.js::TC-12-B9 | Planned |
| TC-12-B10 | Every treasurer can open the screenshot, including a second treasurer | security | API | storage-proofs.spec.js::TC-12-B10 | Planned |
| TC-12-B11 | With other money pending from the lot, the review shows "Balance now" and "Also awaiting approval from this lot" | integration | UI | payment-review.spec.js::TC-12-B11 | Planned |
| TC-12-B12 | "Also awaiting approval" leaves out the payment being reviewed | boundary | Unit | web/src/features/approvals/approval-view.test.js::TC-12-B12 | Planned |
| TC-12-B13 | The review shows the reference number as the homeowner typed it | usability | Unit | web/src/features/approvals/approval-view.test.js::TC-12-B13 | Planned |
| TC-12-B14 | "Copy" copies the reference without spaces or dashes | happy | UI | payment-review.spec.js::TC-12-B14 | Planned |
| TC-12-B15 | The review shows "Received from on the receipt" from the name copied at submission | integration | UI | payment-review.spec.js::TC-12-B15 | Planned · also reports TC-13-C9 · *provisional* |
| TC-12-B16 | After a sale while pending, the review shows the earlier owner's name, so it can be caught | integration | UI | payment-review.spec.js::TC-12-B16 | Planned · also reports TC-13-C10 |
| TC-12-B17 | A household member who didn't upload the screenshot can't open it | security | API | → TC-10-K3's test::TC-10-K3 | Blocked: DPO (decision 6) · cross-reference TC-10-K3 |
| TC-12-B18 | "Balance now" for a lot in credit doesn't read as money owed | boundary | Unit | web/src/features/approvals/approval-view.test.js::TC-12-B18 | Planned · NG-3 part held |
| TC-12-C1 | "Approve" reads "Approving…" and is disabled until the save finishes | usability | Unit | web/src/features/approvals/review-controller.test.js::TC-12-C1 | Planned |
| TC-12-C2 | Approving shows the toast naming the receipt number and lot | happy | Unit | web/src/features/approvals/decision-messages.test.js::TC-12-C2 | Planned |
| TC-12-C3 | After approving, the oldest payment the treasurer can decide opens | navigation | UI | payment-review.spec.js::TC-12-C3 | Planned |
| TC-12-C4 | The household's payment history shows "Approved" with the receipt number | integration | Journey | pay-approve-receipt.journey.spec.js::TC-12-C4 | Planned · one Journey test with TC-13-B19 (pay → approve → receipt; reconciled) |
| TC-12-C5 | The household's balance reads ₱0.00 after approval | integration | API | decide-payment-approve.spec.js::TC-12-C5 | Planned |
| TC-12-C6 | One receipt record is created with the approved fields | data integrity | API | decide-payment-approve.spec.js::TC-12-C6 | Planned · *provisional* |
| TC-12-C7 | The receipt's received-from is the name copied at submission | data integrity | API | decide-payment-approve.spec.js::TC-12-C7 | Planned · *provisional* |
| TC-12-C8 | The payment records who decided, their name and when | data integrity | API | decide-payment-approve.spec.js::TC-12-C8 | Planned · *provisional* |
| TC-12-C9 | Every member linked at submission gets "Payment approved: … Receipt … is being prepared." | integration | API | decide-payment-approve.spec.js::TC-12-C9 | Planned · also reports TC-11-C4 |
| TC-12-C10 | The activity log records who approved, the receipt number and when, with ids only | integration | API | decide-payment-approve.spec.js::TC-12-C10 | Planned |
| TC-12-C11 | An open statement updates live after the approval | integration | UI | → TC-09-F1's test::TC-09-F1 | Planned · cross-reference TC-09-F1 |
| TC-12-C12 | The awaiting amount goes down by the approved amount | integration | API | decide-payment-approve.spec.js::TC-12-C12 | Planned · *provisional* |
| TC-12-C13 | The month's dues collected rise in the approval month, Manila | integration | API | decide-payment-clock.spec.js::TC-12-C13 | Planned (needs Dev clock / fault hook) · *Emulator only* |
| TC-12-C14 | A partial payment pays the oldest bill | happy | Unit | shared/domain/ledger.test.js::TC-12-C14 | Planned |
| TC-12-C15 | After a partial payment the balance reads ₱2,600.00 | integration | Unit | shared/domain/ledger.test.js::TC-12-C15 | Planned · also reports runs in C14's test |
| TC-12-C16 | After a partial payment October shows ₱800.00 still owing, derived from the paid total | integration | Unit | shared/domain/ledger.test.js::TC-12-C16 | Planned · also reports runs in C14's test |
| TC-12-C17 | A payment larger than owed gives a credit line on the receipt and a negative stored balance | boundary | Unit | shared/domain/ledger.test.js::TC-12-C17 | Planned · also reports TC-13-B10 |
| TC-12-C18 | A payment covering several months lists each month oldest first | happy | Unit | shared/domain/ledger.test.js::TC-12-C18 | Planned |
| TC-12-C19 | An approval applies to the opening balance before billed periods | integration | Unit | shared/domain/ledger.test.js::TC-12-C19 | Planned |
| TC-12-C20 | An approval doesn't touch another household's figures | data integrity | API | decide-payment-approve.spec.js::TC-12-C20 | Planned |
| TC-12-C21 | After an over-payment, the statement summary reads "₱1,800.00 credit" | usability | UI | → TC-09-B5's test::TC-09-B5 | Planned · cross-reference TC-09-B5 |
| TC-12-C22 | After an over-payment, the dashboard balance tile reads "₱0.00" with "₱1,800.00 credit" | usability | UI | → TC-15-B3's test::TC-15-B3 | Planned · cross-reference TC-15-B3 |
| TC-12-C23 | An approval writes no bill document | data integrity | API | decide-payment-approve.spec.js::TC-12-C23 | Planned · also reports TC-15-L11 approval half |
| TC-12-C24 | An approval recalculates the household's `openBills` summary in the same transaction | integration | API | decide-payment-approve.spec.js::TC-12-C24 | Planned · also reports TC-15-L9 approval steps · *provisional* |
| TC-12-C25 | "Approve and next" skips the treasurer's own household's payment | navigation | Unit | web/src/features/approvals/next-payment.test.js::TC-12-C25 | Planned |
| TC-12-C26 | "Approve and next" skips a payment the treasurer submitted | navigation | Unit | web/src/features/approvals/next-payment.test.js::TC-12-C26 | Planned |
| TC-12-C27 | When only undecidable payments are left, the list opens | boundary | Unit | web/src/features/approvals/next-payment.test.js::TC-12-C27 | Planned · NG-2 part held |
| TC-12-C28 | A second partial payment's receipt lists only what that payment covered | data integrity | Unit | shared/domain/ledger.test.js::TC-12-C28 | Planned |
| TC-12-D1 | "Reject payment" stays disabled until a reason is picked | negative | UI | reject-dialog.spec.js::TC-12-D1 | Planned |
| TC-12-D2 | The preset reasons include "Submitted by mistake" | usability | Unit | web/src/features/approvals/reject-form.test.js::TC-12-D2 | Planned |
| TC-12-D3 | "Other" with an empty box keeps "Reject payment" disabled | negative | Unit | web/src/features/approvals/reject-form.test.js::TC-12-D3 | Planned |
| TC-12-D4 | Typing an "Other" reason enables "Reject payment" | happy | Unit | web/src/features/approvals/reject-form.test.js::TC-12-D4 | Planned |
| TC-12-D5 | "Other" accepts 200 characters and stops at 200, with a counter | boundary | Unit | web/src/features/approvals/reject-form.test.js::TC-12-D5 | Planned |
| TC-12-D6 | The "Other" box shows the privacy hint | usability | UI | reject-dialog.spec.js::TC-12-D6 | Planned |
| TC-12-D7 | The household's history shows "Rejected: {reason}" | happy | UI | reject-dialog.spec.js::TC-12-D7 | Planned |
| TC-12-D8 | The other member sees the same rejection reason in her history | integration | UI | → TC-09-E3's test::TC-09-E3 | Planned · cross-reference TC-09-E3 |
| TC-12-D9 | Rejection leaves the balance unchanged and lowers the awaiting amount | integration | API | decide-payment-reject.spec.js::TC-12-D9 | Planned · *provisional* |
| TC-12-D10 | Every member linked at submission gets "Payment of … wasn't approved: {reason}" | integration | API | decide-payment-reject.spec.js::TC-12-D10 | Planned · also reports TC-11-C5 |
| TC-12-D11 | Rejection uses no receipt number, and the log holds no reason | data integrity | API | decide-payment-reject.spec.js::TC-12-D11 | Planned |
| TC-12-D12 | The reject toast says the lot was notified in the portal | usability | Unit | web/src/features/approvals/decision-messages.test.js::TC-12-D12 | Planned |
| TC-12-D13 | With a reason typed, clicking outside or Escape keeps the dialog and the text | usability | UI | reject-dialog.spec.js::TC-12-D13 | Planned |
| TC-12-D14 | Before anything is picked, Escape closes the dialog | usability | UI | reject-dialog.spec.js::TC-12-D14 | Planned |
| TC-12-D15 | A typed reason survives switching to the collection-account app | usability | UI | reject-dialog.spec.js::TC-12-D15 | Planned |
| TC-12-D16 | "Cancel" clears the kept reason | usability | Unit | web/src/features/approvals/reason-draft.test.js::TC-12-D16 | Planned |
| TC-12-D17 | "Rejecting…" shows in flight and both buttons are disabled | usability | Unit | web/src/features/approvals/review-controller.test.js::TC-12-D17 | Planned |
| TC-12-D18 | The function refuses a reject with no reason sent directly | security | API | decide-payment-reject.spec.js::TC-12-D18 | Planned |
| TC-12-D19 | Rejecting with "Submitted by mistake" shows that reason in the history | happy | API | decide-payment-reject.spec.js::TC-12-D19 | Planned |
| TC-12-D20 | The rejection reason is stored on the payment summary, not in `paymentPrivate` | data integrity | API | decide-payment-reject.spec.js::TC-12-D20 | Planned · also reports TC-10-K15 |
| TC-12-D21 | A member linked after the payment was submitted gets no rejection notice | security | API | decide-payment-reject.spec.js::TC-12-D21 | Planned · also reports TC-11-C17 |
| TC-12-D22 | The reason is not shown on screen on a "Made before you joined" row | usability | UI | → TC-09-E17's test::TC-09-E17 | Planned · cross-reference TC-09-E17 · NG-7 part held |
| TC-12-D23 | Rejecting in a closed month works as usual and writes no monthly total | boundary | API | decide-payment-clock.spec.js::TC-12-D23 | Planned (needs Dev clock / fault hook) · *Emulator only* |
| TC-12-E1 | A rejected payment's reference can be submitted again | integration | API | decide-payment-reject.spec.js::TC-12-E1 | Planned · also reports TC-10-C4 |
| TC-12-E2 | Rejecting deletes the reservation in the same transaction | data integrity | API | decide-payment-reject.spec.js::TC-12-E2 | Planned · *provisional* |
| TC-12-E3 | A reservation already pointing at a newer payment is not deleted | data integrity | API | decide-payment-reject.spec.js::TC-12-E3 | Planned · *provisional* |
| TC-12-E4 | Approving keeps the reservation | data integrity | API | decide-payment-approve.spec.js::TC-12-E4 | Planned |
| TC-12-E5 | Voiding an approved payment keeps the reservation | integration | API | → TC-14-K2's test::TC-14-K2 | Planned · cross-reference TC-14-K2 |
| TC-12-E6 | Two members resubmitting a freed reference at once create one payment | concurrency | API | → TC-10-C6's test::TC-10-C6 | Planned · cross-reference TC-10-C6 |
| TC-12-E7 | The reference of a payment rejected as "Submitted by mistake" can be submitted again | integration | API | decide-payment-reject.spec.js::TC-12-E7 | Planned · also reports runs in E1's test |
| TC-12-F1 | The same treasurer rejecting on a stale screen after approving is told so | concurrency | API | decide-payment-repeat.spec.js::TC-12-F1 | Planned · *provisional* |
| TC-12-F2 | Pressing Approve twice issues one receipt number | concurrency | API | decide-payment-repeat.spec.js::TC-12-F2 | Planned |
| TC-12-F3 | Two treasurers approving at once issue one receipt, and the second is told who | concurrency | API | decide-payment-repeat.spec.js::TC-12-F3 | Planned · *provisional* |
| TC-12-F4 | Approving a payment someone rejected while it was open is refused | concurrency | API | decide-payment-repeat.spec.js::TC-12-F4 | Planned · *provisional* |
| TC-12-F5 | A retry after a dropped reply returns the same receipt and writes nothing | concurrency | API | decide-payment-repeat.spec.js::TC-12-F5 | Planned · *provisional* |
| TC-12-F6 | Ten parallel approvals of one payment issue one receipt | concurrency | API | decide-payment-race.spec.js::TC-12-F6 | Planned |
| TC-12-F7 | 200 approvals by two treasurers, some at once, run OR-00093 to OR-00292 with no gaps | data integrity | API | receipt-series.spec.js::TC-12-F7 | Planned · also reports TC-13-H2 numbering half, proposed |
| TC-12-F8 | Approving a payment changed since the screen loaded is refused and the review reloads | concurrency | UI | payment-review.spec.js::TC-12-F8 | Planned · *provisional* |
| TC-12-F9 | Approving a payment that was voided while open says who voided it | negative | API | decide-payment-repeat.spec.js::TC-12-F9 | Planned · *provisional* |
| TC-12-F11 | An approval when the receipt range has run out is refused and writes nothing | boundary | API | receipt-series.spec.js::TC-12-F11 | Planned · also reports TC-13-H3 server half · *provisional* |
| TC-12-F12 | An approval and a void on the same household at once both apply, in order | concurrency | API | → TC-14-H5's test::TC-14-H5 | Planned · cross-reference TC-14-H5 |
| TC-12-F13 | An approval while its month is closed is refused with "The month has just closed" | negative | API | decide-payment-clock.spec.js::TC-12-F13 | Planned (needs Dev clock / fault hook) · *Emulator only* |
| TC-12-F14 | Pressing "Approve" again after the closed-month refusal approves it in the new month | boundary | API | decide-payment-clock.spec.js::TC-12-F14 | Planned (needs Dev clock / fault hook) · *Emulator only* |
| TC-12-F15 | An approval at 23:59:59 counts in November, at 00:00:00 Manila in December | boundary | Unit | shared/domain/dates.test.js::TC-12-F15 | Planned |
| TC-12-F16 | Rejecting a payment changed since the screen loaded is refused the same way | concurrency | API | decide-payment-repeat.spec.js::TC-12-F16 | Planned · NG-5 part held · *provisional* |
| TC-12-F17 | The treasurer who approved a payment, after someone else voided it, gets the voided conflict | concurrency | API | decide-payment-repeat.spec.js::TC-12-F17 | Planned · *provisional* |
| TC-12-F18 | A treasurer who rejected a payment can't approve it from a stale screen | concurrency | API | decide-payment-repeat.spec.js::TC-12-F18 | Planned · NG-6 part held · *provisional* |
| TC-12-F19 | The role check runs before the repeat check: a former treasurer's retry gets no success toast | security | Unit | shared/domain/paymentDecision.test.js::TC-12-F19 | Planned · *provisional* |
| TC-12-F20 | Approve and reject arriving at the same moment give exactly one outcome | concurrency | API | decide-payment-race.spec.js::TC-12-F20 | Planned |
| TC-12-F21 | The treasurer who approved a payment, after someone else voided it, can't reject it either | concurrency | API | decide-payment-repeat.spec.js::TC-12-F21 | Planned · also reports shares F17's setup · *provisional* |
| TC-12-F22 | The last number in the receipt range is issued | boundary | API | shared/domain/receiptSeries.test.js::TC-13-H4 | Cross-reference: proven by TC-13-H4 (Unit; lower layer wins, reconciled) · *provisional* |
| TC-12-G1 | The treasurer's own household's payment shows the note instead of the buttons | security | UI | payment-review.spec.js::TC-12-G1 | Planned |
| TC-12-G2 | The server refuses a self-approval sent anyway | security | API | decide-payment-roles.spec.js::TC-12-G2 | Planned |
| TC-12-G3 | The server refuses a decision by the payment's submitter even after leaving the lot | security | API | decide-payment-roles.spec.js::TC-12-G3 | Planned · *provisional* |
| TC-12-G4 | A treasurer's own-household payment is marked "Needs another treasurer" from the third working day | boundary | UI | payment-review.spec.js::TC-12-G4 | Planned · *provisional* |
| TC-12-G5 | Another treasurer can decide the first treasurer's household payment | happy | API | decide-payment-roles.spec.js::TC-12-G5 | Planned |
| TC-12-G6 | A role removed while the payment is open is refused with "You no longer have the treasurer role" | security | API | decide-payment-roles.spec.js::TC-12-G6 | Planned |
| TC-12-G7 | The admin office has no payment approvals in the menu | security | UI | approvals-access.spec.js::TC-12-G7 | Planned |
| TC-12-G8 | The server refuses an approval from the admin office | security | API | decide-payment-roles.spec.js::TC-12-G8 | Planned |
| TC-12-G9 | Board, guard, homeowners and signed-out callers are refused | security | API | decide-payment-roles.spec.js::TC-12-G9 | Planned · also reports menu and route rows in G7's UI test |
| TC-12-G10 | With only one treasurer, her own household's payment stays pending and can't be self-approved | negative | API | decide-payment-roles.spec.js::TC-12-G10 | Planned |
| TC-12-G11 | A treasurer opening a payment they submitted sees "You submitted this payment" instead of the buttons | security | Unit | web/src/features/approvals/approval-view.test.js::TC-12-G11 | Planned · *provisional* |
| TC-12-G12 | The marker appears at 12:00 AM Manila on the third working day, not at UTC midnight | boundary | Unit | shared/domain/workingDays.test.js::TC-12-G12 | Planned |
| TC-12-G13 | A payment submitted on a Saturday is marked from the Wednesday after | boundary | Unit | shared/domain/workingDays.test.js::TC-12-G13 | Planned |
| TC-12-G14 | Public holidays count as working days in R1, across the year end | boundary | Unit | shared/domain/workingDays.test.js::TC-12-G14 | Planned |
| TC-12-G15 | After a role removal the Approvals page turns into the no-access page within a minute | navigation | UI | role-change-live.spec.js::TC-02-I3 | Planned · cross-reference TC-02-I3 |
| TC-12-G16 | An old payment from a household with no treasurer in it is not marked | negative | Unit | shared/domain/workingDays.test.js::TC-12-G16 | Planned |
| TC-12-G17 | A removed treasurer with a still-valid ID token can't read the screenshot or `paymentPrivate` | security | API | rules-payment-decision.spec.js::TC-12-G17 | Planned · *provisional* |
| TC-12-G18 | The household's own treasurer or the submitter is refused on an approved, rejected or voided payment | security | Unit | shared/domain/paymentDecision.test.js::TC-12-G18 | Planned · *provisional* |
| TC-12-G19 | Admin, board, guard, homeowner and a removed treasurer are refused on an approved, rejected or voided payment | security | Unit | shared/domain/paymentDecision.test.js::TC-12-G19 | Planned · *provisional* |
| TC-12-H1 | A payment from a deactivated household (nobody linked) is approved as usual and notifies nobody | happy | API | decide-payment-approve.spec.js::TC-12-H1 | Planned · NG-4 part held |
| TC-12-H2 | A payment whose kind isn't dues is refused for approve and for reject | negative | API | decide-payment-roles.spec.js::TC-12-H2 | Planned · *provisional* |
| TC-12-H3 | A lot sold while the payment was pending names the earlier owner on the receipt | integration | API | decide-payment-approve.spec.js::TC-12-H3 | Planned · *provisional* |
| TC-12-H4 | A member linked after the payment was submitted gets the "made before you joined" approval notice | security | API | decide-payment-approve.spec.js::TC-12-H4 | Planned · also reports TC-11-C15 |
| TC-12-H5 | A non-dues payment is neither listed nor counted in the badge | negative | API | api/approvals-queue.exclusive.spec.js::TC-12-H5 | Planned |
| TC-12-H6 | A member linked after the payment gets no "Receipt ready" for its receipt | security | API | → TC-13-K9's test::TC-13-K9 | Planned · cross-reference TC-13-K9 |
| TC-12-H7 | In one approval, members linked at submission get the full text and a later member the variant | integration | API | decide-payment-approve.spec.js::TC-12-H7 | Planned · NG-1 part held |
| TC-12-I1 | Approvals is reached from the menu and highlighted | navigation | UI | approvals-queue.spec.js::TC-12-I1 | Planned |
| TC-12-I2 | The review route carries the payment id and a reload reopens it | navigation | UI | payment-review.spec.js::TC-12-I2 | Planned |
| TC-12-I3 | Opening an approved payment's review shows it read-only with its outcome | navigation | UI | payment-review.spec.js::TC-12-I3 | Planned |
| TC-12-I4 | Back from the review returns to the list | navigation | UI | approvals-queue.spec.js::TC-12-I4 | Planned |
| TC-12-I5 | The "payment submitted" notification lands on Approvals | navigation | UI | approvals-queue.spec.js::TC-12-I5 | Planned · also reports TC-11-C3 routing half |
| TC-12-I6 | A treasurer who is also a homeowner sees Approvals only in the Treasurer view | navigation | UI | approvals-access.spec.js::TC-12-I6 | Planned |
| TC-12-I7 | Opening a rejected payment's review shows who rejected it, when and why | navigation | Unit | web/src/features/approvals/approval-view.test.js::TC-12-I7 | Planned |
| TC-12-I8 | Opening a voided payment's review shows the void line | navigation | UI | payment-review.spec.js::TC-12-I8 | Planned · also reports TC-14-P6 · *provisional* |
| TC-12-I9 | An unknown payment id shows "This payment can't be found." | negative | UI | payment-review.spec.js::TC-12-I9 | Planned |
| TC-12-I10 | A non-dues payment's review address shows "This payment can't be found." | negative | Unit | web/src/features/approvals/approval-view.test.js::TC-12-I10 | Planned · *provisional* |
| TC-12-I11 | "Back to payments to approve" returns to the list | navigation | UI | payment-review.spec.js::TC-12-I11 | Planned |
| TC-12-I12 | Only an approved payment's read-only review offers "Void" | navigation | Unit | web/src/features/approvals/approval-view.test.js::TC-12-I12 | Planned |
| TC-12-K1 | At 375 px the queue is cards with one "Review" button each, no sideways scroll | usability | UI | payment-review-phone.spec.js::TC-12-K1 | Planned (needs DEF-001 fixed) |
| TC-12-K2 | On a phone the screenshot is above the details and the buttons are at the bottom | usability | UI | payment-review-phone.spec.js::TC-12-K2 | Planned |
| TC-12-K3 | Approve and Reject are real buttons at least 44 px tall | usability | UI | payment-review.spec.js::TC-12-K3 | Planned |
| TC-12-K4 | The reject dialog takes focus and returns it to the payment when closed | usability | UI | reject-dialog.spec.js::TC-12-K4 | Planned |
| TC-12-K5 | "Approving…" and the decision toast are announced | usability | UI | payment-review.spec.js::TC-12-K5 | Planned |
| TC-12-K6 | The screenshot area keeps its height while loading | usability | UI | payment-review.spec.js::TC-12-K6 | Planned |
| TC-12-K7 | An important announcement pop-up mid-review doesn't lose a typed reason | usability | UI | reject-dialog.spec.js::TC-12-K7 | Planned |
| TC-12-K8 | Approving 30 payments in a row is practical on a phone | usability | Manual | Manual: real phone | Planned |
| TC-12-K9 | "Copy" is a real button with an accessible name, reachable by keyboard | usability | UI | payment-review.spec.js::TC-12-K9 | Planned |
| TC-12-L1 | A failed save says nothing was approved and leaves the payment pending | negative | UI | payment-review.spec.js::TC-12-L1 | Planned |
| TC-12-L2 | A failed reject says nothing was rejected and keeps the dialog and the reason | negative | UI | reject-dialog.spec.js::TC-12-L2 | Planned |
| TC-12-M1 | Decision words are "Approved", "Rejected" and "issued", never "paid" or "sent" | usability | Unit | web/src/features/approvals/decision-messages.test.js::TC-12-M1 | Planned |
| TC-12-M2 | The treasurer's names in conflict messages match the decider | usability | API | decide-payment-repeat.spec.js::TC-12-M2 | Planned · *provisional* |
| TC-12-M3 | "Rejected: {reason}" reads the same on the history, the dashboard row and the read-only review | usability | UI | decision-readback.spec.js::TC-12-M3 | Planned |
| TC-12-N1 | Receipts run from the first number to `next − 1` with none missing | data integrity | API | receipt-series.spec.js::TC-12-N1 | Planned |
| TC-12-N2 | No client can write the decision's documents, treasurer included | security | API | rules-payment-decision.spec.js::TC-12-N2 | Planned · also reports TC-10-J8; TC-13-F12 part · *provisional* |
| TC-12-N3 | Household totals reconcile after the approve and reject cases | data integrity | API | decide-payment-integrity.spec.js::TC-12-N3 | Planned · *provisional* |
| TC-12-N4 | The decision transaction writes all or nothing | data integrity | API | decide-payment-clock.spec.js::TC-12-N4 | Planned (needs Dev clock / fault hook) · *Emulator only* |
| TC-12-N5 | Function logs hold ids and receipt numbers only | security | API | decide-payment-integrity.spec.js::TC-12-N5 | Planned |
| TC-12-X1 | 20 minutes trying to get two receipts for one payment | exploratory | Manual | Manual: exploratory charter | Planned |
| TC-12-X2 | 15 minutes as a treasurer who is also a homeowner | exploratory | Manual | Manual: exploratory charter | Planned |

## TC-13 Official receipt PDF (REQ-013): planned for the real app

Triaged by QE from [TC-13](TC-13-official-receipt-pdf-v1.md) v1.1 (owner-approved 2026-12-07, REQ-013 r7, SA-001 r3 Final) on 2026-12-07. v1 was never triaged, so every live case is triaged here; *(v1.1)* marks the 66 cases new in v1.1. Like TC-04's rows, these target the **real app** (Firebase Auth, Firestore, Functions and Storage on the Emulator Suite; `hoa-portal-staging` for the three signed-URL expiry cases). That app doesn't exist yet, so nothing is automated. Each row is:

- **Planned**;
- or **Blocked** on an open BA gap (H18, NG-2).

**NG-n part held** marks a row where one named part waits on a new BA gap; the rest of the row is automated now. *provisional* marks a row that rests on a REQ-013 design detail SA-001 r3 doesn't carry yet, or where SA-001 r3 still says otherwise: `getReceiptUrl` and `variant`, `issued.pdf` / `void.pdf`, the file statuses, the sweep job, `rangeStart` / `rangeEnd`, `staffStatus/receiptSeries`, `printNotBirNotice`, the snapshot fields, `rcpt_{orNo}_{uid}`. Every date case runs on an injected instant, never today's date. The Two time zones cases run under `TZ=Asia/Manila` and `TZ=UTC`, all at Unit. Only E1–E3 wait real time, on staging.

Reasons, the Unit list for Dev with its mutation-check expectation (at least 85% of deliberate breaks caught per module), the locator contract and the automation order are in TC-13's **QE triage** section. Unit files are Dev's, under `shared/domain/`, `shared/pdf/`, `functions/src/payments/`, `functions/src/receipts/` and `web/src/features/` (paths anticipated from SA-001 §9 and REQ-013's Sol Arch notes). API specs live in `tests/specs/api/`, the staging spec in `tests/specs/staging/`, and UI specs in `tests/specs/ui/`. **The receipt PDF's content and layout are proven at Unit,** on the `shared/pdf/` template rendered in Node; real viewers and printers are Manual (J8, X2).

| Layer | Cases | New in v1.1 | Share of automated | P1 | Blocked | NG part held | *provisional* |
|---|---|---|---|---|---|---|---|
| Unit | 69 | 22 | 39% | 22 | 0 | 3 | 15 |
| API | 75 (3 on staging, 1 `exclusive` lane) | 27 | 42% | 46 | 1 | 0 | 40 |
| UI | 34 (3 `mobile`) | 15 | 19% | 9 | 0 | 1 | 8 |
| Journey | 1 | 1 | <1% | 1 | 0 | 0 | 0 |
| Manual | 4 | 1 | — | 0 | 0 | 0 | 0 |
| **Total** | **183** | **66** | | **78** | **1** | **4** | **63** |

178 automated rows are runnable once the app exists (183 minus H18 and the 4 Manual rows). 4 rows have an NG part held (B20, H5, H20, H24). 63 rows are *provisional*. D14 and E11 were retired in v1.1 and have no row. The shape is heavier at API than the 70/20/10 aim, because the feature is functions, rules and a transactional counter. QE has raised this with Sol Arch in TC-13's triage. No case can move down without one of the plain-function design changes listed there.

**Gaps:** none. Every live case has a layer and a named test or manual run. Two coverage questions have gone to QA: what a later-linked member's client can read on a pre-link payment (TC-13 finding 2), and the exactly-15-minutes sweep age in D6 (finding 3).

**Overlaps:**

- **With TC-12:**
  - TC-13-H2 reports from TC-12-F7's gap-free race test.
  - TC-13-H3 and TC-12-F11 are one test in `receipt-series.spec.js`.
  - TC-13-H4 proves the last-number rule at Unit, so TC-12-F22 is a cross-reference.
  - TC-13-C6 and TC-12-H3 are one API test.
  - TC-13-C9 / C10 and TC-12-B15 / B16 are one UI test each.
  - TC-13-B8 / B10 / B20 and TC-12-C18 / C17 / C19 are one Unit test each in `ledger.test.js`.
  - TC-13-K9 reports TC-12-H6 (and TC-11-C16).
- **With TC-11:**
  - K1 ≡ TC-11-C6 (writer and recipients; the navigation is J17);
  - K6 and K12 ≡ TC-11-C33;
  - K7 ≡ TC-11-H6.

  TC-13 owns the "Receipt ready" writer.
- **With TC-14:**
  - D10 ≡ TC-14-E6 (Unit row model);
  - D11, D13, D19 ≡ TC-14-E7 (one parametrised API test);
  - D12 ≡ E12;
  - D15 ≡ E3 / E4;
  - D17 ≡ E14;
  - D18 ≡ E10;
  - K12 ≡ E15.

  TC-14 keeps the stamp's content.
- **With TC-09 and TC-15:**
  - K3 is one Unit test with TC-09's ₱ case;
  - G10, B11 and K4 should be cross-referenced by TC-09's and TC-15's "Made before you joined", credit and recent-payment rows.
- **Journey:** TC-13-B19 is the single Journey for **pay dues → approve → receipt**. TC-10's and TC-12's triages shouldn't add a second one for this flow.
- **Inside TC-13:**
  - C3's retried-trigger half runs in C4's test;
  - C7's first half runs in C1's test.

Each shared test reports every id. The parent session reconciles spec file names with the TC-11, TC-12 and TC-14 triages, which ran at the same time.

**Smoke additions** (new rows, not TC-13 cases). All three are read-only: nothing is saved or approved, and `getReceiptUrl` writes nothing.

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| SMK-owner-receipt-download | A homeowner's Dues & Payments shows an enabled "Receipt PDF" on a seeded approved payment, and pressing it returns a PDF with no page error | happy | UI | smoke.spec.js::SMK-owner-receipt-download | Planned · *provisional* |
| SMK-treasurer-receipt-detail | An approved payment's detail shows "Receipt PDF" for the treasurer | happy | UI | smoke.spec.js::SMK-treasurer-receipt-detail | Planned |
| SMK-treasurer-receipt-settings | Settings shows the receipt title and the "not a BIR" switch for the treasurer, and no prefix or first-number field (Save not pressed) | happy | UI | smoke.spec.js::SMK-treasurer-receipt-settings | Planned · *provisional* |

**Cases**

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-13-A1 | Pressing "Receipt PDF" on an approved payment opens a file named after the receipt number | happy | UI | receipt-download.spec.js::TC-13-A1 | Planned · *provisional* |
| TC-13-A2 | The receipt shows the title, number, date of payment and date issued | happy | Unit | shared/pdf/receipt.test.js::TC-13-A2 | Planned |
| TC-13-A3 | "Received from" is the owner on file at submission, with the lot, not the submitter | happy | Unit | shared/pdf/receipt.test.js::TC-13-A3 | Planned |
| TC-13-A4 | The amount appears in figures with the ₱ sign and in words | happy | Unit | shared/pdf/receipt.test.js::TC-13-A4 | Planned |
| TC-13-A5 | "Applied to" lists the period and amount the payment covered | happy | Unit | shared/pdf/receipt.test.js::TC-13-A5 | Planned |
| TC-13-A6 | The receipt shows the payment method, the full reference number and the payee | happy | Unit | shared/pdf/receipt.test.js::TC-13-A6 | Planned |
| TC-13-A7 | The signature block names the approving treasurer, with no signature image | happy | Unit | shared/pdf/receipt.test.js::TC-13-A7 | Planned |
| TC-13-A8 | The note says the receipt was issued after the treasurer matched the reference, not that the portal verified it | usability | Unit | shared/pdf/receipt.test.js::TC-13-A8 | Planned |
| TC-13-A9 | The balance line shows the amount still due as of the date issued | happy | Unit | shared/pdf/receipt.test.js::TC-13-A9 | Planned |
| TC-13-A10 | The balance line reads "Fully paid" when the payment clears the account | boundary | Unit | shared/pdf/receipt.test.js::TC-13-A10 | Planned |
| TC-13-A11 | The balance line reads "₱x credit" after an overpayment | boundary | Unit | shared/pdf/receipt.test.js::TC-13-A11 | Planned |
| TC-13-A12 | The footer carries the HOA name, the receipt number and the lot | happy | Unit | shared/pdf/receipt.test.js::TC-13-A12 | Planned |
| TC-13-A13 | The peso sign prints as "₱" and reads back as U+20B1, never "PHP" | data integrity | Unit | shared/pdf/receipt.test.js::TC-13-A13 | Planned |
| TC-13-A14 | A name with "ñ" prints correctly | data integrity | Unit | shared/pdf/receipt.test.js::TC-13-A14 | Planned |
| TC-13-A15 | With TIN and address unset, the receipt has no TIN or address line | boundary | Unit | shared/pdf/receipt.test.js::TC-13-A15 | Planned |
| TC-13-A16 | TIN and address set later print on new receipts only | integration | API | receipt-snapshot.spec.js::TC-13-A16 | Planned |
| TC-13-A17 | The receipt title comes from the title setting in force at issue | integration | API | receipt-snapshot.spec.js::TC-13-A17 | Planned |
| TC-13-A18 | Changing the title doesn't change receipts already issued | data integrity | API | receipt-snapshot.spec.js::TC-13-A18 | Planned |
| TC-13-A19 | With "Print 'This is not a BIR official receipt or invoice.'" turned on, new receipts carry the line and earlier ones don't | happy | API | receipt-snapshot.spec.js::TC-13-A19 | Planned · *provisional* |
| TC-13-A20 | With the switch never set, receipts carry no "not a BIR" line *(v1.1)* | boundary | Unit | functions/src/payments/receiptSnapshot.test.js::TC-13-A20 | Planned · *provisional* |
| TC-13-A21 | Turning the switch off again stops the line on later receipts only *(v1.1)* | integration | API | receipt-snapshot.spec.js::TC-13-A21 | Planned |
| TC-13-A22 | An approval just after midnight Manila time is dated with the Manila date, not the UTC date *(v1.1)* | boundary | Unit | shared/pdf/receipt.test.js::TC-13-A22 | Planned |
| TC-13-B1 | Whole pesos are written "… Pesos Only" | boundary | Unit | shared/domain/money.test.js::TC-13-B1 | Planned |
| TC-13-B2 | Centavos are written as "and nn/100" | boundary | Unit | shared/domain/money.test.js::TC-13-B2 | Planned |
| TC-13-B3 | Single-digit centavos keep two digits | boundary | Unit | shared/domain/money.test.js::TC-13-B3 | Planned |
| TC-13-B4 | The largest accepted payment, ₱100,000.00, is written correctly | boundary | Unit | shared/domain/money.test.js::TC-13-B4 | Planned |
| TC-13-B5 | Teens, tens and hundreds are written without gaps or doubled words | boundary | Unit | shared/domain/money.test.js::TC-13-B5 | Planned |
| TC-13-B6 | One peso is singular, and an amount under one peso starts "Zero Pesos" | boundary | Unit | shared/domain/money.test.js::TC-13-B6 | Planned |
| TC-13-B7 | The amount in words never disagrees with the figure | data integrity | Unit | shared/domain/money.test.js::TC-13-B7 | Planned |
| TC-13-B8 | A payment covering several months lists each month, oldest first | happy | Unit | shared/domain/ledger.test.js::TC-13-B8 | Planned |
| TC-13-B9 | A partial payment is applied to the oldest bill only | boundary | Unit | shared/domain/ledger.test.js::TC-13-B9 | Planned |
| TC-13-B10 | An overpayment adds an "Advance payment (credit)" line | happy | Unit | shared/domain/ledger.test.js::TC-13-B10 | Planned |
| TC-13-B11 | After the overpayment, the statement reads "₱200.00 credit" | integration | UI | receipt-cross-screen.spec.js::TC-13-B11 | Planned |
| TC-13-B12 | A payment made entirely in advance, with nothing owed, is all credit | boundary | Unit | shared/domain/ledger.test.js::TC-13-B12 | Planned |
| TC-13-B13 | Lines applied always add up to the receipt total | data integrity | API | receipt-integrity.spec.js::TC-13-B13 | Planned |
| TC-13-B14 | "Peso" is singular only when the whole-peso part is exactly one *(v1.1)* | boundary | Unit | shared/domain/money.test.js::TC-13-B14 | Planned |
| TC-13-B15 | The smallest and largest amounts under one peso *(v1.1)* | boundary | Unit | shared/domain/money.test.js::TC-13-B15 | Planned |
| TC-13-B16 | Compounds from 21 to 99 are hyphenated; round tens and teens are not *(v1.1)* | boundary | Unit | shared/domain/money.test.js::TC-13-B16 | Planned |
| TC-13-B17 | "and" appears only before the centavos, never between hundreds and tens *(v1.1)* | boundary | Unit | shared/domain/money.test.js::TC-13-B17 | Planned |
| TC-13-B18 | Every word is in title case, including both halves of a compound *(v1.1)* | usability | Unit | shared/domain/money.test.js::TC-13-B18 | Planned |
| TC-13-B19 | An approved receipt prints the amount in words from the rule, next to the matching figure *(v1.1)* | happy | Journey | pay-approve-receipt.journey.spec.js::TC-13-B19 | Planned · one Journey test, also reports TC-12-C4 (reconciled) |
| TC-13-B20 | A payment that falls on an opening balance prints a line for it *(v1.1)* | integration | Unit | shared/domain/ledger.test.js::TC-13-B20 | Planned · NG-3 part held |
| TC-13-C1 | A receipt downloaded after the dues rate changed and the owner was renamed shows the same content | data integrity | API | receipt-snapshot.spec.js::TC-13-C1 | Planned |
| TC-13-C2 | Two downloads of the same receipt return the same file | data integrity | API | receipt-files.spec.js::TC-13-C2 | Planned · *provisional* |
| TC-13-C3 | A re-render of the same receipt produces the same file | data integrity | Unit | shared/pdf/receipt.test.js::TC-13-C3 | Planned · *provisional* |
| TC-13-C4 | The issued file is never overwritten | data integrity | API | receipt-files.spec.js::TC-13-C4 | Planned · *provisional* |
| TC-13-C5 | A late first render prints the values in force at approval, not the values at render time | stale reference | API | receipt-snapshot.spec.js::TC-13-C5 | Planned · *provisional* |
| TC-13-C6 | A sale while the payment is pending doesn't change "Received from" | stale reference | API | receipt-snapshot.spec.js::TC-13-C6 | Planned |
| TC-13-C7 | A rename after approval doesn't change an issued receipt | data integrity | API | receipt-snapshot.spec.js::TC-13-C7 | Planned |
| TC-13-C8 | The receipt record's snapshot holds every printed value that could change later *(v1.1)* | data integrity | API | receipt-snapshot.spec.js::TC-13-C8 | Planned · *provisional* |
| TC-13-C9 | The treasurer's review of a pending payment shows "Received from on the receipt: {name}" *(v1.1)* | happy | UI | receipt-review-name.spec.js::TC-13-C9 | Planned |
| TC-13-C10 | After a sale while pending, the review shows the name copied at submission, not the new owner on file *(v1.1)* | stale reference | UI | receipt-review-name.spec.js::TC-13-C10 | Planned |
| TC-13-C11 | A stale name is caught by rejecting with "Other", and the resubmitted payment's receipt carries the updated name *(v1.1)* | integration | API | receipt-snapshot.spec.js::TC-13-C11 | Planned |
| TC-13-C12 | The review-screen name and the printed name are the same text, special characters included *(v1.1)* | usability | UI | receipt-review-name.spec.js::TC-13-C12 | Planned |
| TC-13-C13 | The treasurer can't change the "Received from" name (decision 8 option (b) is not built) *(v1.1)* | negative | API | rules-receipts.spec.js::TC-13-C13 | Planned |
| TC-13-C14 | A crash after uploading the file but before marking it ready is finished without rewriting the file, and "Receipt ready" goes out once *(v1.1)* | data integrity | API | receipt-files.spec.js::TC-13-C14 | Planned · *provisional* |
| TC-13-C15 | The receipt's snapshot doesn't change after a void or any sweep run *(v1.1)* | data integrity | API | receipt-snapshot.spec.js::TC-13-C15 | Planned · *provisional* |
| TC-13-D1 | While the file is being made, the row shows "Approved · OR-nnnnn" and a disabled "Preparing receipt…" | happy | Unit | web/src/features/dues/payment-row.test.js::TC-13-D1 | Planned · *provisional* |
| TC-13-D2 | "Preparing receipt…" turns into "Receipt PDF" without reloading | integration | UI | receipt-download.spec.js::TC-13-D2 | Planned · *provisional* |
| TC-13-D3 | A failed file shows the issued number and a plain message | negative | API | receipt-files.spec.js::TC-13-D3 | Planned · *provisional* |
| TC-13-D4 | The sweep job re-renders a failed receipt and the button becomes available | integration | API | receipt-files.spec.js::TC-13-D4 | Planned · *provisional* |
| TC-13-D5 | After five failed sweep tries the receipt stays failed and one alert log carries the number only | boundary | API | receipt-files.spec.js::TC-13-D5 | Planned · *provisional* |
| TC-13-D6 | A receipt stuck in "preparing" for over 15 minutes is picked up by the sweep job | boundary | Unit | functions/src/receipts/sweepSelect.test.js::TC-13-D6 | Planned · *provisional* |
| TC-13-D7 | A pending payment has no "Receipt PDF" button | negative | Unit | web/src/features/dues/payment-row.test.js::TC-13-D7 | Planned |
| TC-13-D8 | A rejected payment has no "Receipt PDF" button | negative | Unit | web/src/features/dues/payment-row.test.js::TC-13-D8 | Planned |
| TC-13-D9 | The treasurer's payment detail shows the same file states | integration | Unit | web/src/features/approvals/payment-detail-receipt.test.js::TC-13-D9 | Planned · *provisional* |
| TC-13-D10 | While the void file is being made, the homeowner row shows "Void" and a disabled "Preparing receipt…" *(v1.1)* | happy | Unit | web/src/features/dues/payment-row.test.js::TC-13-D10 | Planned · *provisional* |
| TC-13-D11 | While the void file is being made, a direct request is refused rather than served the unstamped file *(v1.1)* | security | API | receipt-void-files.spec.js::TC-13-D11 | Planned · *provisional* |
| TC-13-D12 | When the void file is ready, "Receipt PDF" returns without a reload and gives the file stamped "VOID" *(v1.1)* | integration | UI | receipt-download.spec.js::TC-13-D12 | Planned · *provisional* |
| TC-13-D13 | A failed void file shows the void failure message and offers no unstamped file *(v1.1)* | negative | API | receipt-void-files.spec.js::TC-13-D13 | Planned · also reports TC-14-E11 (reconciled) · *provisional* |
| TC-13-D15 | The treasurer sees "Receipt PDF (void copy)" and "Original as issued", each giving its own file *(v1.1)* | happy | UI | receipt-treasurer.spec.js::TC-13-D15 | Planned · *provisional* |
| TC-13-D16 | The sweep job retries a failed or stuck void file as it does an issued file *(v1.1)* | integration | API | receipt-files.spec.js::TC-13-D16 | Planned · *provisional* |
| TC-13-D17 | A void before the issued file was ever ready never exposes the unstamped file to homeowners *(v1.1)* | stale reference | API | receipt-void-files.spec.js::TC-13-D17 | Planned · *provisional* |
| TC-13-D18 | A homeowner's "Made before you joined" void row shows no receipt control at all *(v1.1)* | security | Unit | web/src/features/dues/payment-row.test.js::TC-13-D18 | Planned |
| TC-13-D19 | Once the void file is ready, a homeowner asking for the issued variant never gets the unstamped file *(v1.1)* | security | API | receipt-void-files.spec.js::TC-13-D19 | Planned · *provisional* |
| TC-13-E1 | A copied download address stops working after 15 minutes | security | API (staging) | receipt-link-expiry.staging.spec.js::TC-13-E1 | Planned (staging, real time) · *provisional* |
| TC-13-E2 | The address works within 15 minutes | boundary | API (staging) | receipt-link-expiry.staging.spec.js::TC-13-E2 | Planned (staging, real time) · *provisional* |
| TC-13-E3 | Pressing "Receipt PDF" again after expiry gives a fresh working link | happy | API (staging) | receipt-link-expiry.staging.spec.js::TC-13-E3 | Planned (staging, real time) · *provisional* |
| TC-13-E4 | The link is a time-limited signed address, not a permanent token link | security | API | receipt-url-access.spec.js::TC-13-E4 | Planned · *provisional* |
| TC-13-E5 | Repeated presses change nothing | concurrency | API | receipt-url-access.spec.js::TC-13-E5 | Planned |
| TC-13-E6 | A dropped connection during download shows how to recover | negative | UI | receipt-download.spec.js::TC-13-E6 | Planned |
| TC-13-E7 | No client can read `receipts/` in Storage directly | security | API | rules-receipts.spec.js::TC-13-E7 | Planned · *provisional* |
| TC-13-E8 | No client can write or delete in `receipts/` in Storage | security | API | rules-receipts.spec.js::TC-13-E8 | Planned · *provisional* |
| TC-13-E9 | File name, Storage path and link carry no personal data | security | API | receipt-url-access.spec.js::TC-13-E9 | Planned · *provisional* |
| TC-13-E10 | Signed links never appear in logs | security | API | receipt-logs.spec.js::TC-13-E10 | Planned |
| TC-13-F1 | A member of another household is refused a receipt by number | security | API | receipt-url-access.spec.js::TC-13-F1 | Planned |
| TC-13-F2 | Guessing neighbouring receipt numbers is refused for each one | security | API | receipt-url-access.spec.js::TC-13-F2 | Planned |
| TC-13-F3 | Opening another household's receipt by link is refused | security | UI | receipt-download.spec.js::TC-13-F3 | Planned |
| TC-13-F4 | The treasurer can download any household's receipt from the payment detail | happy | API | receipt-url-access.spec.js::TC-13-F4 | Planned |
| TC-13-F5 | A treasurer who is also a homeowner can download receipts in the treasurer view | security | UI | receipt-treasurer.spec.js::TC-13-F5 | Planned |
| TC-13-F6 | Admin office staff see no receipt button and are refused by the server | security | API | receipt-url-access.spec.js::TC-13-F6 | Planned |
| TC-13-F7 | Board members are refused receipts in R1 | security | API | receipt-url-access.spec.js::TC-13-F7 | Planned |
| TC-13-F8 | Guards are refused receipts | security | API | receipt-url-access.spec.js::TC-13-F8 | Planned |
| TC-13-F9 | A signed-in person with no household is refused | security | API | receipt-url-access.spec.js::TC-13-F9 | Planned |
| TC-13-F10 | A signed-out caller is refused | security | API | receipt-url-access.spec.js::TC-13-F10 | Planned |
| TC-13-F11 | Homeowners can't read `receipts/{orNo}` in Firestore, even their own | security | API | rules-receipts.spec.js::TC-13-F11 | Planned · *provisional* |
| TC-13-F12 | No client can write a receipt or the counter | security | API | rules-receipts.spec.js::TC-13-F12 | Planned · *provisional* |
| TC-13-F13 | A treasurer whose role was removed is refused, even with a still-valid token | security | API | receipt-url-access.spec.js::TC-13-F13 | Planned |
| TC-13-F14 | A household member who didn't submit, linked before submission, can download | happy | API | receipt-url-access.spec.js::TC-13-F14 | Planned |
| TC-13-G1 | A new owner sees the lot's full current balance | integration | API | receipt-url-access.spec.js::TC-13-G1 | Planned |
| TC-13-G2 | Payments submitted before the new owner's link date show date, amount and status only, with no receipt number | security | Unit | web/src/features/dues/payment-row.test.js::TC-13-G2 | Planned |
| TC-13-G3 | A new owner asking for a pre-link receipt directly is refused | security | API | receipt-url-access.spec.js::TC-13-G3 | Planned |
| TC-13-G4 | The rule uses submission time, not the typed date paid | boundary | Unit | shared/domain/receiptAccess.test.js::TC-13-G4 | Planned |
| TC-13-G5 | A payment submitted at exactly the link time is visible | boundary | Unit | shared/domain/receiptAccess.test.js::TC-13-G5 | Planned |
| TC-13-G6 | A payment submitted one second before the link time is not | boundary | Unit | shared/domain/receiptAccess.test.js::TC-13-G6 | Planned |
| TC-13-G7 | Payments submitted after the new owner linked have receipts | happy | API | receipt-url-access.spec.js::TC-13-G7 | Planned |
| TC-13-G8 | A family member linked after the owner loses the earlier receipts (accepted consequence) | security | API | receipt-url-access.spec.js::TC-13-G8 | Planned |
| TC-13-G9 | A removed submitter is refused their own receipt, and gets it back once re-linked | security | API | receipt-url-access.spec.js::TC-13-G9 | Planned |
| TC-13-G10 | The pre-link row uses the label "Made before you joined", as on the statement | usability | UI | receipt-cross-screen.spec.js::TC-13-G10 | Planned |
| TC-13-G11 | The removed previous owner can't download any of the lot's receipts | security | API | receipt-url-access.spec.js::TC-13-G11 | Planned |
| TC-13-G12 | Staff still download every receipt of the lot after a sale | integration | API | receipt-url-access.spec.js::TC-13-G12 | Planned |
| TC-13-G13 | A removed person pressing the "Receipt PDF" button still open on their screen is refused *(v1.1)* | security | UI | receipt-download.spec.js::TC-13-G13 | Planned |
| TC-13-G14 | A rejected payment made before the viewer joined shows no rejection reason *(v1.1)* | security | Unit | web/src/features/dues/payment-row.test.js::TC-13-G14 | Planned |
| TC-13-G15 | A "Made before you joined" row shows no reference number, not even the last four digits *(v1.1)* | security | Unit | web/src/features/dues/payment-row.test.js::TC-13-G15 | Planned |
| TC-13-G16 | The submitter's own pre-link payment is not labelled "Made before you joined" *(v1.1)* | boundary | Unit | web/src/features/dues/payment-row.test.js::TC-13-G16 | Planned |
| TC-13-H1 | The receipt number is the prefix plus the next number, padded to the set width | happy | Unit | shared/domain/receiptSeries.test.js::TC-13-H1 | Planned |
| TC-13-H2 | Approvals take consecutive numbers with none skipped or repeated | data integrity | API | receipt-series.spec.js::TC-13-H2 | Planned |
| TC-13-H3 | Past the end of a registered range the approval is refused and the payment stays pending | negative | API | receipt-series.spec.js::TC-13-H3 | Planned · *provisional* |
| TC-13-H4 | The last number in the range can be issued | boundary | Unit | shared/domain/receiptSeries.test.js::TC-13-H4 | Planned · also reports TC-12-F22 (reconciled) · *provisional* |
| TC-13-H5 | The approval that reaches 95% of the range adds the warning line to its toast | boundary | Unit | shared/domain/receiptSeries.test.js::TC-13-H5 | Planned · NG-4 part held · *provisional* |
| TC-13-H6 | The approval just below 95% carries no warning line | boundary | Unit | shared/domain/receiptSeries.test.js::TC-13-H6 | Planned · *provisional* |
| TC-13-H7 | With no range end set there is no warning and no refusal | boundary | Unit | shared/domain/receiptSeries.test.js::TC-13-H7 | Planned · *provisional* |
| TC-13-H8 | Settings has no field for the receipt prefix or first number | negative | UI | receipt-settings.spec.js::TC-13-H8 | Planned |
| TC-13-H9 | A treasurer's browser can't change the series | security | API | rules-receipts.spec.js::TC-13-H9 | Planned |
| TC-13-H10 | The treasurer can change the receipt title, and an empty title isn't saved | negative | UI | receipt-settings.spec.js::TC-13-H10 | Planned |
| TC-13-H11 | Admin office staff can't change the receipt title, TIN or address | security | API | rules-receipts.spec.js::TC-13-H11 | Planned |
| TC-13-H12 | A series set to start after a paper booklet issues that number first | back-compat | Unit | shared/domain/receiptSeries.test.js::TC-13-H12 | Planned |
| TC-13-H13 | After OR-99999 the next receipt is OR-100000, with nothing skipped or repeated | boundary | Unit | shared/domain/receiptSeries.test.js::TC-13-H13 | Planned · *provisional* |
| TC-13-H14 | A title of spaces only is treated as empty *(v1.1)* | negative | Unit | shared/domain/receiptTitle.test.js::TC-13-H14 | Planned |
| TC-13-H15 | A title of exactly 60 characters saves and prints in full *(v1.1)* | boundary | Unit | shared/domain/receiptTitle.test.js::TC-13-H15 | Planned |
| TC-13-H16 | A title of 61 characters shows the limit message and isn't saved *(v1.1)* | boundary | Unit | shared/domain/receiptTitle.test.js::TC-13-H16 | Planned |
| TC-13-H17 | Spaces around the title are trimmed, and the 60 limit counts the trimmed title *(v1.1)* | boundary | Unit | shared/domain/receiptTitle.test.js::TC-13-H17 | Planned |
| TC-13-H18 | A direct write of an empty or 61-character title is refused *(v1.1)* | security | API | rules-receipts.spec.js::TC-13-H18 | Blocked (NG-2) |
| TC-13-H19 | Every later approval at or above 95% repeats the warning line *(v1.1)* | boundary | UI | receipt-series-warning.spec.js::TC-13-H19 | Planned · *provisional* |
| TC-13-H20 | Once 95% is reached, Approvals shows the warning banner above the list for every treasurer *(v1.1)* | integration | UI | receipt-series-warning.spec.js::TC-13-H20 | Planned · NG-4 part held · *provisional* |
| TC-13-H21 | The banner goes away only when the developer script sets a new range *(v1.1)* | integration | UI | receipt-series-warning.spec.js::TC-13-H21 | Planned · *provisional* |
| TC-13-H22 | A range that continues a paper booklet warns at 95% of its own size *(v1.1)* | boundary | Unit | shared/domain/receiptSeries.test.js::TC-13-H22 | Planned · *provisional* |
| TC-13-H23 | When 95% of the range isn't a whole number, the threshold is not rounded down *(v1.1)* | boundary | Unit | shared/domain/receiptSeries.test.js::TC-13-H23 | Planned · *provisional* |
| TC-13-H24 | The last number in the range carries the warning line *(v1.1)* | boundary | Unit | shared/domain/receiptSeries.test.js::TC-13-H24 | Planned · NG-5 part held · *provisional* |
| TC-13-H25 | Nobody but treasurers sees the warning, and homeowners can't read its flag *(v1.1)* | security | API | rules-receipts.spec.js::TC-13-H25 | Planned · *provisional* |
| TC-13-H33 | A one-character title saves and prints *(v1.1)* | boundary | Unit | shared/domain/receiptTitle.test.js::TC-13-H33 | Planned |
| TC-13-H34 | The "nearly used" status changes only when its value changes, and the range script resets it *(v1.1)* | data integrity | API | receipt-series.spec.js::TC-13-H34 | Planned · *provisional* |
| TC-13-H26 | Two treasurers approving at once with one number left: one gets the last number, the other is refused and nothing else changes *(v1.1)* | concurrency | API | receipt-series.spec.js::TC-13-H26 | Planned · *provisional* |
| TC-13-H27 | Two approvals at once across the 95% threshold get consecutive numbers, and only the one that reaches 95% warns *(v1.1)* | concurrency | API | receipt-series.spec.js::TC-13-H27 | Planned · *provisional* |
| TC-13-H28 | After the developer adds the next range, a payment refused at run-out can be approved and takes the new range's first number *(v1.1)* | integration | API | receipt-series.spec.js::TC-13-H28 | Planned · *provisional* |
| TC-13-H29 | Two approvals at once at OR-99999 give OR-99999 and OR-100000 *(v1.1)* | concurrency | API | receipt-series.spec.js::TC-13-H29 | Planned · *provisional* |
| TC-13-H30 | OR-100000 is shown whole everywhere it appears *(v1.1)* | boundary | UI | receipt-series-warning.spec.js::TC-13-H30 | Planned · *provisional* |
| TC-13-H31 | Anything that lists receipts in order sorts by number, not by text *(v1.1)* | data integrity | Unit | shared/domain/receiptSeries.test.js::TC-13-H31 | Planned · *provisional* |
| TC-13-H32 | Only the treasurer can change the "not a BIR" switch *(v1.1)* | security | API | rules-receipts.spec.js::TC-13-H32 | Planned · *provisional* |
| TC-13-J1 | From Dues & Payments a homeowner opens the receipt and returns to the same place | navigation | UI | receipt-download.spec.js::TC-13-J1 | Planned |
| TC-13-J2 | From Approvals the treasurer opens an approved payment's receipt and returns | navigation | UI | receipt-treasurer.spec.js::TC-13-J2 | Planned |
| TC-13-J3 | The receipt button names the receipt for screen readers | usability | UI | receipt-download.spec.js::TC-13-J3 | Planned |
| TC-13-J4 | The button is at least 44 px and "Preparing receipt…" keeps its width | usability | UI (mobile) | receipt-phone.spec.js::TC-13-J4 | Planned |
| TC-13-J5 | The PDF has real, selectable text in the reading order number → date → received from → amount → lines | usability | Unit | shared/pdf/receipt.test.js::TC-13-J5 | Planned |
| TC-13-J6 | Type is at least 9 pt and text contrast at least 4.5:1 | usability | Unit | shared/pdf/receipt.test.js::TC-13-J6 | Planned |
| TC-13-J7 | The receipt prints on A4 and US Letter without clipping | usability | Unit | shared/pdf/receipt.test.js::TC-13-J7 | Planned |
| TC-13-J8 | On a phone the PDF opens in the phone's viewer | usability | Manual | Manual: real Android and iPhone::TC-13-J8 | Planned |
| TC-13-J9 | The payment row with its receipt control fits 375 px | usability | UI (mobile) | receipt-phone.spec.js::TC-13-J9 | Planned |
| TC-13-J10 | Screens say "official receipt" or "receipt OR-nnnnn", never "e-receipt" | usability | Unit | web/src/features/receipt-copy.test.js::TC-13-J10 | Planned |
| TC-13-J11 | Refreshing while "Preparing receipt…" shows the current state | navigation | UI | receipt-download.spec.js::TC-13-J11 | Planned |
| TC-13-J12 | An admin or board member can't reach a receipt by typing a payment address | navigation | UI | receipt-treasurer.spec.js::TC-13-J12 | Planned |
| TC-13-J13 | The failed-file message tells the homeowner what to do, in plain words | usability | UI | receipt-download.spec.js::TC-13-J13 | Planned |
| TC-13-J14 | The important-announcement pop-up doesn't block downloading a receipt afterwards | integration | UI | receipt-download.spec.js::TC-13-J14 | Planned |
| TC-13-J15 | The "not a BIR" switch has a visible label and works by keyboard *(v1.1)* | usability | UI | receipt-settings.spec.js::TC-13-J15 | Planned |
| TC-13-J16 | Title validation messages sit under the field and are announced *(v1.1)* | usability | UI | receipt-settings.spec.js::TC-13-J16 | Planned |
| TC-13-J17 | Tapping "Receipt ready" opens Dues & Payments with that menu item highlighted *(v1.1)* | navigation | UI | receipt-cross-screen.spec.js::TC-13-J17 | Planned |
| TC-13-J18 | The 95% banner fits a phone and doesn't hide the list's controls *(v1.1)* | usability | UI (mobile) | receipt-phone.spec.js::TC-13-J18 | Planned |
| TC-13-J19 | The void failure message is text, announced, and keeps the receipt number visible *(v1.1)* | usability | UI | receipt-download.spec.js::TC-13-J19 | Planned |
| TC-13-K1 | Each member who may download the receipt is told when its file is ready | integration | API | receipt-ready-notify.spec.js::TC-13-K1 | Planned |
| TC-13-K2 | The payment's mirrored status always matches the receipt's file status | data integrity | API | receipt-integrity.spec.js::TC-13-K2 | Planned · *provisional* |
| TC-13-K3 | The statement PDF still prints "₱" after the shared PDF module lands | integration | Unit | shared/pdf/statement.test.js::TC-13-K3 | Planned |
| TC-13-K4 | The dashboard's recent payments show the same receipt states as Dues & Payments | integration | UI | receipt-cross-screen.spec.js::TC-13-K4 | Planned |
| TC-13-K5 | No "Receipt ready" while the file is still being prepared *(v1.1)* | negative | API | receipt-ready-notify.spec.js::TC-13-K5 | Planned |
| TC-13-K6 | A failed file sends no "Receipt ready" *(v1.1)* | negative | API | receipt-ready-notify.spec.js::TC-13-K6 | Planned · *provisional* |
| TC-13-K7 | When the hourly retry makes a failed file, "Receipt ready" is sent once *(v1.1)* | integration | API | receipt-ready-notify.spec.js::TC-13-K7 | Planned · *provisional* |
| TC-13-K8 | A retried trigger, a replayed event and the sweep together still make one notification per member *(v1.1)* | concurrency | API | receipt-ready-notify.exclusive.spec.js::TC-13-K8 | Planned · *provisional* |
| TC-13-K9 | A member linked after the payment was submitted gets no "Receipt ready" *(v1.1)* | security | API | receipt-ready-notify.spec.js::TC-13-K9 | Planned · *provisional* |
| TC-13-K10 | A member removed before the file is ready gets no "Receipt ready" *(v1.1)* | security | API | receipt-ready-notify.spec.js::TC-13-K10 | Planned · *provisional* |
| TC-13-K11 | "Receipt ready" never goes to another household or to staff without a household *(v1.1)* | security | API | receipt-ready-notify.spec.js::TC-13-K11 | Planned · *provisional* |
| TC-13-K12 | The void file becoming ready sends no "Receipt ready" *(v1.1)* | negative | API | receipt-ready-notify.spec.js::TC-13-K12 | Planned · *provisional* |
| TC-13-X1 | 20 minutes trying to get a receipt you shouldn't have | exploratory | Manual | Manual: exploratory charter::TC-13-X1 | Planned |
| TC-13-X2 | 15 minutes with the receipt on real phones and printers | exploratory | Manual | Manual: exploratory charter::TC-13-X2 | Planned |
| TC-13-X3 | 20 minutes trying to make the receipt counter skip, repeat or pass its range end *(v1.1)* | exploratory | Manual | Manual: exploratory charter::TC-13-X3 | Planned |

## TC-14 Void an approved payment (REQ-014): planned for the real app

QE triaged these rows on 2026-12-07 from [TC-14](TC-14-void-an-approved-payment-v1.md) v1.1 (owner-approved 2026-12-07, REQ-014 r9). It was the first triage: v1 was approved but never triaged. Like TC-01's to TC-04's rows, these target the **real app** (Firebase Auth, Firestore, Functions and Storage on the Emulator Suite), which doesn't exist yet. Development is on hold, so nothing is automated. Each row is **Planned**, with these markers where they apply:

- **NG-n part held**: one named part waits on a new BA gap, and the rest of the row is automated now;
- ***provisional***: the row rests on a REQ-014 r7–r9 design detail SA-001 r3 Final doesn't carry yet (`voidPeriod`, `voidedByName`, the closed flag, `void.pdf` / void-file status, `openBills`, `reinstatePayment`, the board notice);
- **TZ-2**: the row runs on a fixed instant in both Asia/Manila and UTC, using the test-only server clock where it needs one.

Notifications are asserted as stored documents, never as delivered messages. The `reinstatePayment` developer script is tested at API: its entry function is called against the emulator under the environment guard.

Reasons, the Unit list for Dev (with the 85% mutation-check expectation), the locator contract and the automation order are in TC-14's **QE triage** section. Unit files are Dev's, under `shared/domain/`, `web/src/features/payments/`, `web/src/features/dues/`, `web/src/ui/` and `functions/src/receipts/` (paths anticipated from SA-001 §9). API specs live in `tests/specs/api/`, UI specs in `tests/specs/ui/`. A row whose test file starts with **(shared)** is run by the named sibling plan's test, which reports the TC-14 id too. The file name follows that plan's triage.

| Layer | Cases | P1 | Share of automated | Hosted by a sibling | Blocked | NG part held | Provisional |
|---|---|---|---|---|---|---|---|
| Unit | 33 | 8 | 21% | 2 | 0 | 0 | 3 |
| API | 81 (1 `exclusive`) | 47 | 51% | 3 | 0 | 10 | 28 |
| UI | 44 (1 `mobile`) | 8 | 28% | 9 | 0 | 2 | 8 |
| Journey | 1 | 1 | <1% | 0 | 0 | 0 | 0 |
| Manual | 3 | 0 | — | 0 | 0 | 0 | 0 |
| **Total** | **162** | **64** | | **14** | **0** | **12** | **39** |

All 162 rows are runnable once the app exists: 159 automated and 3 manual charters. None is blocked. E1 waits on D5 for go-live sign-off only. 12 rows have an NG part held, 39 are *provisional*, and 15 carry TZ-2. No case was retired in v1.1.

**Shape against the 70 / 20 / 10 target:** API 51% and UI 28%. A void is one callable with function-only writes, so most P1s are server statements. Nine of the UI rows are sibling-hosted. TC-14 raised this with Sol Arch (QE triage, *Shape*).

**Gaps:** none. Every case has a layer and a named test or manual run.

**Overlaps** (each scenario proven once; one test reports every id):

- **TC-14 hosts:**
  - A6, A13, A12, A15 report TC-11-C10, C18, C19, C20;
  - A18 reports TC-06-H5 (void half);
  - F8 (with P1) reports TC-15-L3;
  - F12 reports TC-15-L11 (void half);
  - F13 reports TC-15-L9 (void step);
  - H5 reports TC-12-F12;
  - K2 reports TC-12-E5;
  - K1 and K3 report the reservation half of TC-10-C5 and C15;
  - E10 reports TC-13-D18 and TC-15-D17;
  - P2 reports the row text of TC-15-D5 and TC-09-E2.
- **A sibling hosts:**
  - TC-13: D15 (E3, E4), D10 (E6), D11 with D19 (E7), D13 (E11), D12 (E12), D17 (E14), K12 (E15);
  - TC-09: R2 with R6 (F4), R1 (F17), R3 (F18), F2 (H4);
  - TC-11: E11 (A14, also TC-06-P10);
  - TC-12: I8 (P6).
- **Inside TC-14, at the same layer:**
  - P1 runs in F8's UI test;
  - P3 runs in F11's API test;
  - F9's sweep reuses F13's helper on other households (both kept).
- **Partial overlaps for the sibling triages to trim:**
  - TC-13-D10's `receiptPdfStatus` read (E13 proves it);
  - TC-13-E8 with J13 (one rules test);
  - TC-15-L10's re-allocation rule (F2 at Unit);
  - TC-12-I12 (renders J5 / J11's `voidActionFor`).

  If a sibling's triage put a shared scenario at a different layer, the lower layer wins.

**Smoke additions** (new rows, not TC-14 cases; all read-only, "Void payment" never pressed):

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| SMK-treasurer-void-dialog | The review route of an approved fixture payment shows "Void"; the dialog opens with the reason box, "0/200" and a disabled "Void payment"; Cancel closes it | happy | UI | smoke.spec.js::SMK-treasurer-void-dialog | Planned |
| SMK-owner-void-row | Dues & Payments shows a seeded voided fixture payment as "Void: {reason}" | happy | UI | smoke.spec.js::SMK-owner-void-row | Planned |
| SMK-board-void-notice | A seeded "Payment voided by …" board notice opens the Activity log filtered to Payments | navigation | UI | smoke.spec.js::SMK-board-void-notice | Planned · *provisional* (board notice) |
| SMK-treasurer-void-files | A seeded voided payment shows "Receipt PDF (void copy)" and "Original as issued" (presence and enabled state only) | happy | UI | smoke.spec.js::SMK-treasurer-void-files | Planned · *provisional* (`void.pdf`) |

**Cases**

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-14-A1 | Voiding an approved payment marks it "Void" in the treasurer's payment detail | happy | UI | void-dialog.spec.js::TC-14-A1 | Planned |
| TC-14-A2 | The household's payment history shows "Void: {reason}" | integration | Journey | void-payment.journey.spec.js::TC-14-A2 | Planned |
| TC-14-A3 | The household's balance goes back up by the voided amount | integration | API | void-receipt.spec.js::TC-14-A3 | Planned |
| TC-14-A4 | The success toast states the new balance from the save | usability | UI | void-dialog.spec.js::TC-14-A4 | Planned |
| TC-14-A5 | While saving, the button reads "Voiding…" and is disabled | usability | Unit | web/src/features/payments/void-controller.test.js::TC-14-A5 | Planned |
| TC-14-A6 | Every person linked when the payment was submitted gets "Payment voided" | integration | API | void-notifications.spec.js::TC-14-A6 | Planned · shared: also reports TC-11-C10 |
| TC-14-A7 | People not linked to the household at the void get no notification | security | API | void-notifications.spec.js::TC-14-A7 | Planned |
| TC-14-A8 | The activity log records who voided which receipt and when, pointing to the payment | integration | API | void-audit-log.spec.js::TC-14-A8 | Planned |
| TC-14-A9 | The receipt record is marked voided while its number and snapshot stay the same | data integrity | API | void-receipt.spec.js::TC-14-A9 | Planned · *provisional* |
| TC-14-A10 | The voider's name is stored with the void | data integrity | API | void-receipt.spec.js::TC-14-A10 | Planned · *provisional* |
| TC-14-A11 | A void doesn't change the household's "awaiting approval" amount | integration | API | void-receipt.spec.js::TC-14-A11 | Planned |
| TC-14-A12 | Every board member is told of every void, naming the treasurer who voided | integration | API | void-notifications.spec.js::TC-14-A12 | Planned · *provisional* · shared: also reports TC-11-C19 |
| TC-14-A13 | A member linked after the payment was submitted gets the "made before you joined" notice, without receipt number or reason *(v1.1)* | security | API | void-notifications.spec.js::TC-14-A13 | Planned · shared: also reports TC-11-C18 |
| TC-14-A14 | Tapping the board notice opens the Activity log filtered to Payments *(v1.1)* | navigation | UI | (shared) TC-11 spec::TC-11-E11, reports TC-14-A14 | Planned · *provisional* · shared: TC-11 hosts (also TC-06-P10) |
| TC-14-A15 | Only board members get the board notice *(v1.1)* | security | API | void-notifications.spec.js::TC-14-A15 | Planned · *provisional* · shared: also reports TC-11-C20 |
| TC-14-A16 | A former board member gets no board notice *(v1.1)* | concurrency | API | void-notifications.spec.js::TC-14-A16 | Planned · *provisional* |
| TC-14-A17 | A refused void sends no notification of any kind *(v1.1)* | negative | API | void-notifications.spec.js::TC-14-A17 | Planned |
| TC-14-A18 | The void reason never appears in the activity log *(v1.1)* | security | API | void-audit-log.spec.js::TC-14-A18 | Planned · shared: also reports TC-06-H5 (void half) |
| TC-14-A19 | A removed submitter gets no member notice when their payment is voided | security | API | void-notifications.spec.js::TC-14-A19 | Planned |
| TC-14-B1 | The next approval after a void takes the next number, not the voided one | data integrity | API | void-numbering.spec.js::TC-14-B1 | Planned |
| TC-14-B2 | A void doesn't touch the receipt counter | data integrity | API | void-numbering.spec.js::TC-14-B2 | Planned |
| TC-14-B3 | Voided receipts stay in the gap-free run | data integrity | API | void-numbering.spec.js::TC-14-B3 | Planned |
| TC-14-C1 | The dialog states the amount, the balance effect, and that the number is kept | usability | Unit | web/src/features/payments/void-messages.test.js::TC-14-C1 | Planned |
| TC-14-C2 | "Void payment" stays disabled while the reason is blank | negative | UI | void-dialog.spec.js::TC-14-C2 | Planned |
| TC-14-C3 | The reason box carries the privacy hint | usability | UI | void-dialog.spec.js::TC-14-C3 | Planned |
| TC-14-C4 | A reason of exactly 4 characters keeps "Void payment" disabled | boundary | Unit | shared/domain/voidReason.test.js::TC-14-C4 | Planned |
| TC-14-C5 | A reason of exactly 5 characters is accepted | boundary | Unit | shared/domain/voidReason.test.js::TC-14-C5 | Planned |
| TC-14-C6 | A reason of exactly 200 characters is accepted and shown whole | boundary | Unit | functions/src/receipts/void-stamp.test.js::TC-14-C6 | Planned |
| TC-14-C7 | Typing a 201st character is not accepted and the counter stays at "200/200" | boundary | UI | void-dialog.spec.js::TC-14-C7 | Planned |
| TC-14-C8 | A reason of only spaces counts as blank | negative | Unit | shared/domain/voidReason.test.js::TC-14-C8 | Planned |
| TC-14-C9 | Clicking outside the dialog doesn't close it | usability | UI | void-dialog.spec.js::TC-14-C9 | Planned |
| TC-14-C10 | Escape doesn't close the dialog once a reason is typed | usability | UI | void-dialog.spec.js::TC-14-C10 | Planned |
| TC-14-C11 | Cancel closes the dialog, saves nothing and returns focus to "Void" | navigation | UI | void-dialog.spec.js::TC-14-C11 | Planned |
| TC-14-C12 | The server refuses a reason under 5 or over 200 characters sent directly | security | API | void-receipt.spec.js::TC-14-C12 | Planned |
| TC-14-C13 | A reason containing markup is shown as plain text everywhere | security | UI | void-effects.spec.js::TC-14-C13 | Planned |
| TC-14-C14 | "Write at least 5 characters." shows on leaving the box with fewer than 5 characters, not while typing *(v1.1)* | usability | Unit | web/src/features/payments/void-reason-field.test.js::TC-14-C14 | Planned |
| TC-14-C15 | The message clears and "Void payment" enables once the reason reaches 5 characters *(v1.1)* | usability | Unit | web/src/features/payments/void-reason-field.test.js::TC-14-C15 | Planned |
| TC-14-C16 | The counter reads "{n}/200" and follows the typing *(v1.1)* | usability | Unit | web/src/features/payments/void-reason-field.test.js::TC-14-C16 | Planned |
| TC-14-C17 | Pasting more than 200 characters leaves at most 200 in the box *(v1.1)* | boundary | UI | void-dialog.spec.js::TC-14-C17 | Planned |
| TC-14-C18 | Leading and trailing spaces don't count toward the 5, and the saved reason is trimmed *(v1.1)* | boundary | Unit | shared/domain/voidReason.test.js::TC-14-C18 | Planned |
| TC-14-C19 | Leaving the box empty shows "Write at least 5 characters." *(v1.1)* | usability | Unit | web/src/features/payments/void-reason-field.test.js::TC-14-C19 | Planned |
| TC-14-C20 | Screen and server count non-Latin characters the same way *(v1.1)* | boundary | Unit | shared/domain/voidReason.test.js::TC-14-C20 | Planned |
| TC-14-D1 | A pending payment has no "Void", and the server refuses to void it | negative | API | void-receipt.spec.js::TC-14-D1 | Planned |
| TC-14-D2 | A rejected payment has no "Void", and the server refuses to void it | negative | API | void-receipt.spec.js::TC-14-D2 | Planned |
| TC-14-D3 | A voided payment has no "Void", and another treasurer's direct void gets the conflict | negative | API | void-receipt.spec.js::TC-14-D3 | Planned · TZ-2 |
| TC-14-D4 | An approved payment from another household shows "Void" at the bottom of the detail | happy | UI | void-dialog.spec.js::TC-14-D4 | Planned |
| TC-14-D5 | A payment from a deactivated household is voided as usual | negative | API | void-deactivated.spec.js::TC-14-D5 | Planned · NG-10 part held |
| TC-14-D6 | A void on a deactivated household notifies no homeowner and still notifies the board *(v1.1)* | integration | API | void-deactivated.spec.js::TC-14-D6 | Planned · *provisional* |
| TC-14-D7 | After a void on a deactivated household, the billing run still skips it | integration | API | void-deactivated.spec.js::TC-14-D7 | Planned · TZ-2 |
| TC-14-E1 | After a void, the household downloads a receipt stamped "VOID" with the date and reason | happy | Unit | functions/src/receipts/void-stamp.test.js::TC-14-E1 | Planned · *provisional* · go-live sign-off waits on D5 |
| TC-14-E2 | Everything else on the voided receipt is unchanged | data integrity | Unit | functions/src/receipts/void-stamp.test.js::TC-14-E2 | Planned |
| TC-14-E3 | "Original as issued" gives the treasurer the unstamped file | happy | UI | (shared) TC-13 spec::TC-13-D15, reports TC-14-E3 | Planned · *provisional* · shared: TC-13 hosts |
| TC-14-E4 | "Receipt PDF (void copy)" gives the treasurer the stamped file | happy | UI | (shared) TC-13 spec::TC-13-D15, reports TC-14-E4 | Planned · *provisional* · shared: TC-13 hosts |
| TC-14-E5 | The issued file is not overwritten by the void | data integrity | API | void-receipt-files.spec.js::TC-14-E5 | Planned · *provisional* |
| TC-14-E6 | While the void copy is being made, the household sees "Void" and a disabled "Preparing receipt…" | negative | UI | (shared) TC-13 spec::TC-13-D10, reports TC-14-E6 | Planned · *provisional* · shared: TC-13 hosts |
| TC-14-E7 | A homeowner can never get the unstamped file after a void | security | API | (shared) TC-13 spec::TC-13-D11, reports TC-14-E7 | Planned · *provisional* · shared: TC-13 hosts (D11, D19) |
| TC-14-E8 | The stamp's date is the Manila date of the void | boundary | Unit | functions/src/receipts/void-stamp.test.js::TC-14-E8 | Planned · TZ-2 |
| TC-14-E9 | Voiding a receipt whose issued file failed still produces a void file | negative | API | void-receipt-files.spec.js::TC-14-E9 | Planned · *provisional* |
| TC-14-E10 | A member linked after the payment sees it as "Void · Made before you joined", with no reason and no receipt number | security | Unit | web/src/features/dues/payment-row.test.js::TC-14-E10 | Planned · shared: also reports TC-13-D18, TC-15-D17 |
| TC-14-E11 | When the void copy fails, the household is told and offered no file *(v1.1)* | negative | UI | (shared) TC-13 spec::TC-13-D13, reports TC-14-E11 | Planned · *provisional* · shared: TC-13 hosts |
| TC-14-E12 | When the void copy becomes ready, "Receipt PDF" appears without a reload *(v1.1)* | integration | UI | (shared) TC-13 spec::TC-13-D12, reports TC-14-E12 | Planned · *provisional* · shared: TC-13 hosts |
| TC-14-E13 | The void transaction resets the payment's receipt status to "preparing" *(v1.1)* | data integrity | API | void-receipt-files.spec.js::TC-14-E13 | Planned · *provisional* |
| TC-14-E14 | An issued-file render finishing after the void doesn't make the homeowner's status read ready *(v1.1)* | concurrency | API | (shared) TC-13 spec::TC-13-D17, reports TC-14-E14 | Planned · *provisional* · shared: TC-13 hosts |
| TC-14-E15 | No "Receipt ready" notification is sent for the void copy *(v1.1)* | integration | API | (shared) TC-13 spec::TC-13-K12, reports TC-14-E15 | Planned · *provisional* · shared: TC-13 hosts |
| TC-14-E16 | A member linked after the payment can't get the voided receipt in any form *(v1.1)* | security | API | void-receipt-files.spec.js::TC-14-E16 | Planned · *provisional* |
| TC-14-E17 | The treasurer's file buttons while the void copy is preparing or failed *(v1.1)* | negative | UI | void-effects.spec.js::TC-14-E17 | Planned · NG-5 part held · *provisional* |
| TC-14-F1 | Voiding an earlier receipt when a later one exists raises the balance by the voided amount | integration | Unit | shared/domain/ledger.test.js::TC-14-F1 | Planned |
| TC-14-F2 | After the void, the remaining payment covers the oldest bill | data integrity | Unit | shared/domain/ledger.test.js::TC-14-F2 | Planned |
| TC-14-F3 | The later receipt's file is unchanged | data integrity | API | void-receipt-files.spec.js::TC-14-F3 | Planned |
| TC-14-F4 | Once the lot has a void, the statement notes that receipts show how a payment was applied on the day it was issued | usability | UI | (shared) TC-09 spec::TC-09-R2, reports TC-14-F4 | Planned · shared: TC-09 hosts (R2, R6) |
| TC-14-F5 | Voiding an overpayment whose credit was already used | boundary | Unit | shared/domain/ledger.test.js::TC-14-F5 | Planned |
| TC-14-F6 | A void that leaves the household still in credit shows the credit, in the toast and on the screens | boundary | Unit | web/src/features/payments/void-messages.test.js::TC-14-F6 | Planned |
| TC-14-F7 | Voiding a partial payment restores the full bill | boundary | Unit | shared/domain/ledger.test.js::TC-14-F7 | Planned |
| TC-14-F8 | The overdue warning reflects the void at once | integration | UI | void-effects.spec.js::TC-14-F8 | Planned · *provisional* · TZ-2 · shared: also reports TC-15-L3 |
| TC-14-F9 | After any void, the statement's worked-out balance equals the stored balance | data integrity | API | void-ledger.spec.js::TC-14-F9 | Planned · *provisional* |
| TC-14-F10 | A void changes no other household | security | API | void-isolation.exclusive.spec.js::TC-14-F10 | Planned · exclusive |
| TC-14-F11 | A void lowers the household's paid total by exactly the payment's amount *(v1.1)* | data integrity | API | void-ledger.spec.js::TC-14-F11 | Planned |
| TC-14-F12 | A void writes no bill document *(v1.1)* | data integrity | API | void-ledger.spec.js::TC-14-F12 | Planned · shared: also reports TC-15-L11 (void half) |
| TC-14-F13 | `openBills` after a void equals a fresh recalculation from all bills and the new paid total *(v1.1)* | data integrity | API | void-ledger.spec.js::TC-14-F13 | Planned · *provisional* · shared: also reports TC-15-L9 (void step) |
| TC-14-F14 | A void on a lot with an opening credit and a corrected bill still gives the ledger's balance *(v1.1)* | integration | Unit | shared/domain/ledger.test.js::TC-14-F14 | Planned |
| TC-14-F15 | A void that leaves exactly ₱0.00 uses the "balance is back to" toast, not the credit one *(v1.1)* | boundary | Unit | web/src/features/payments/void-messages.test.js::TC-14-F15 | Planned |
| TC-14-F16 | Voiding the only payment of a lot with no bills leaves ₱0.00, not a credit and not a due amount *(v1.1)* | boundary | Unit | shared/domain/ledger.test.js::TC-14-F16 | Planned |
| TC-14-F17 | The statement note is not shown on a lot that has never had a void *(v1.1)* | negative | Unit | web/src/features/dues/receipts-note.test.js::TC-14-F17 | Planned · shared: TC-09 hosts (R1) |
| TC-14-F18 | A rejected payment alone doesn't bring up the statement note *(v1.1)* | negative | Unit | web/src/features/dues/receipts-note.test.js::TC-14-F18 | Planned · shared: TC-09 hosts (R3) |
| TC-14-F19 | When the lot is in credit, the dialog still says "goes back up by {amount}" *(v1.1)* | usability | Unit | web/src/features/payments/void-messages.test.js::TC-14-F19 | Planned |
| TC-14-G1 | A void made in a later month reduces that month's total, not the receipt's month | integration | API | void-month.spec.js::TC-14-G1 | Planned · *provisional* · TZ-2 |
| TC-14-G2 | A void at 23:59:59 Manila on the last day counts in that month; at 00:00:00 in the next | boundary | Unit | shared/domain/dates.test.js::TC-14-G2 | Planned · *provisional* · TZ-2 |
| TC-14-G3 | A void in the same month as the receipt nets that month to zero | boundary | API | void-month.spec.js::TC-14-G3 | Planned · TZ-2 |
| TC-14-G4 | A receipt from a closed month can be voided without reopening it | integration | API | void-month.spec.js::TC-14-G4 | Planned · *provisional* · TZ-2 |
| TC-14-G5 | A void whose month is already closed is refused, and the retry counts in the new month | concurrency | API | void-month.spec.js::TC-14-G5 | Planned · *provisional* · TZ-2 |
| TC-14-G6 | A void just after midnight on Jan 1 counts in January of the new year | boundary | Unit | shared/domain/dates.test.js::TC-14-G6 | Planned · *provisional* · TZ-2 |
| TC-14-G7 | After the closed-period refusal the dialog stays open with the typed reason *(v1.1)* | usability | UI | void-dialog.spec.js::TC-14-G7 | Planned · TZ-2 |
| TC-14-H1 | Pressing "Void payment" twice voids once | concurrency | API | void-concurrency.spec.js::TC-14-H1 | Planned |
| TC-14-H2 | When two treasurers void the same receipt, the second is told who did it | concurrency | API | void-concurrency.spec.js::TC-14-H2 | Planned |
| TC-14-H3 | The same treasurer retrying after a dropped connection sees the success toast, and nothing is written twice | concurrency | API | void-concurrency.spec.js::TC-14-H3 | Planned |
| TC-14-H4 | A homeowner with Dues & Payments open sees the void without reloading | integration | UI | (shared) TC-09 spec::TC-09-F2, reports TC-14-H4 | Planned · shared: TC-09 hosts |
| TC-14-H5 | A void and an approval for the same household at the same moment both land correctly | concurrency | API | void-concurrency.spec.js::TC-14-H5 | Planned · *provisional* · shared: also reports TC-12-F12 |
| TC-14-H6 | A treasurer whose role was removed while the receipt was open is refused | concurrency | API | void-roles-rules.spec.js::TC-14-H6 | Planned |
| TC-14-H7 | A stale screen still showing "Void" gets the conflict message | concurrency | UI | void-stale-screens.spec.js::TC-14-H7 | Planned |
| TC-14-H8 | The same treasurer voiding again from a second, stale tab sees the success toast, not the conflict *(v1.1)* | concurrency | UI | void-stale-screens.spec.js::TC-14-H8 | Planned |
| TC-14-H9 | A retry after midnight and a month close returns success and writes nothing *(v1.1)* | boundary | API | void-month.spec.js::TC-14-H9 | Planned · NG-8 part held · *provisional* · TZ-2 |
| TC-14-H10 | A retry creates no second member notification, board notice or audit entry *(v1.1)* | concurrency | API | void-concurrency.spec.js::TC-14-H10 | Planned · *provisional* |
| TC-14-H11 | A void and a billing run on the same household at once leave the balance and `openBills` right *(v1.1)* | concurrency | API | void-concurrency.spec.js::TC-14-H11 | Planned · *provisional* |
| TC-14-H12 | Two treasurers voiding two different receipts of one household at once both land *(v1.1)* | concurrency | API | void-concurrency.spec.js::TC-14-H12 | Planned · *provisional* |
| TC-14-H13 | A void while a homeowner submits a payment leaves "awaiting approval" raised by the new payment only *(v1.1)* | concurrency | API | void-concurrency.spec.js::TC-14-H13 | Planned |
| TC-14-H14 | A retry after the balance changed again: what the toast states *(v1.1)* | usability | API | void-concurrency.spec.js::TC-14-H14 | Planned · NG-8 part held |
| TC-14-H15 | A member removed at the same moment as the void ends up with no void notification *(v1.1)* | concurrency | API | void-notifications.spec.js::TC-14-H15 | Planned |
| TC-14-J1 | Admin office staff see no "Void" and the server refuses them | security | API | void-roles-rules.spec.js::TC-14-J1 | Planned |
| TC-14-J2 | Board members see no "Void" and the server refuses them | security | API | void-roles-rules.spec.js::TC-14-J2 | Planned |
| TC-14-J3 | Guards and homeowners are refused | security | API | void-roles-rules.spec.js::TC-14-J3 | Planned |
| TC-14-J4 | A signed-out or no-household caller is refused | security | API | void-roles-rules.spec.js::TC-14-J4 | Planned |
| TC-14-J5 | The treasurer's own household's payment shows the note instead of "Void" | security | Unit | shared/domain/voidRules.test.js::TC-14-J5 | Planned |
| TC-14-J6 | The server refuses a void of the caller's own household's payment | security | API | void-roles-rules.spec.js::TC-14-J6 | Planned |
| TC-14-J7 | The server refuses a void by the payment's submitter | security | API | void-roles-rules.spec.js::TC-14-J7 | Planned |
| TC-14-J8 | No client can set a payment to voided | security | API | void-roles-rules.spec.js::TC-14-J8 | Planned |
| TC-14-J9 | No client can change receipts, bills, household totals or monthly totals | security | API | void-roles-rules.spec.js::TC-14-J9 | Planned |
| TC-14-J10 | A treasurer who submitted the payment and is still a member: refused, with one note *(v1.1)* | security | API | void-roles-rules.spec.js::TC-14-J10 | Planned · NG-7 part held |
| TC-14-J11 | The submitter sees "You submitted this payment. Another treasurer must void it." instead of "Void" *(v1.1)* | security | Unit | shared/domain/voidRules.test.js::TC-14-J11 | Planned |
| TC-14-J12 | No client can write void notifications, void audit entries or a `reinstatedFrom` link *(v1.1)* | security | API | void-roles-rules.spec.js::TC-14-J12 | Planned |
| TC-14-J13 | No client can write, replace or delete either receipt file | security | API | void-roles-rules.spec.js::TC-14-J13 | Planned · *provisional* |
| TC-14-K1 | Resubmitting a voided payment's reference is refused with the original date | negative | API | void-reference.spec.js::TC-14-K1 | Planned · TZ-2 · shared: also reports TC-10-C5 (reservation half) |
| TC-14-K2 | A void leaves the reference reservation in place | data integrity | API | void-reference.spec.js::TC-14-K2 | Planned · shared: also reports TC-12-E5 |
| TC-14-K3 | Another household submitting the voided reference is refused without the date | security | API | void-reference.spec.js::TC-14-K3 | Planned · shared: also reports TC-10-C15 (reservation half) |
| TC-14-K4 | After a reinstatement, a homeowner still can't submit the reference again *(v1.1)* | negative | API | void-reference.spec.js::TC-14-K4 | Planned · NG-1 part held |
| TC-14-L1 | A lost connection shows how to recover, and keeps the reason | negative | UI | void-dialog.spec.js::TC-14-L1 | Planned |
| TC-14-L2 | After a failed void nothing changed | negative | API | void-receipt.spec.js::TC-14-L2 | Planned |
| TC-14-L3 | Retrying after the connection returns voids once | concurrency | UI | void-dialog.spec.js::TC-14-L3 | Planned |
| TC-14-M1 | Focus moves into the dialog and returns to the payment after closing | usability | UI | void-dialog.spec.js::TC-14-M1 | Planned |
| TC-14-M2 | The reason box has a visible label and a "{n}/200" counter | usability | UI | void-dialog.spec.js::TC-14-M2 | Planned |
| TC-14-M3 | The dialog fits 375 px with both buttons reachable | usability | UI | void-dialog-phone.spec.js::TC-14-M3 | Planned · mobile project |
| TC-14-M4 | "Void" is shown with text and a strike-through amount, not colour alone | usability | UI | void-effects.spec.js::TC-14-M4 | Planned |
| TC-14-M5 | Buttons in the dialog and "Void" are at least 44 px | usability | UI | void-dialog.spec.js::TC-14-M5 | Planned |
| TC-14-M6 | After a void the treasurer stays on the review route showing "Void", with "Back to payments to approve" | navigation | UI | void-navigation.spec.js::TC-14-M6 | Planned |
| TC-14-M7 | Refreshing after a void shows "Void", not "Void" offered again | navigation | UI | void-navigation.spec.js::TC-14-M7 | Planned |
| TC-14-M8 | A non-treasurer can't open the void dialog by address | navigation | UI | void-navigation.spec.js::TC-14-M8 | Planned |
| TC-14-M9 | The "own household" note keeps the layout stable | usability | UI | void-navigation.spec.js::TC-14-M9 | Planned |
| TC-14-M10 | Every screen uses "Void", never "delete" or "reverse" | usability | Unit | web/src/features/payments/void-messages.test.js::TC-14-M10 | Planned |
| TC-14-M11 | No announcement pop-up interrupts the treasurer view mid-void | integration | UI | void-navigation.spec.js::TC-14-M11 | Planned |
| TC-14-M12 | "Write at least 5 characters." is tied to the box and announced *(v1.1)* | usability | UI | void-dialog.spec.js::TC-14-M12 | Planned |
| TC-14-M13 | The treasurer's two file buttons are told apart by text and are large enough *(v1.1)* | usability | UI | void-effects.spec.js::TC-14-M13 | Planned |
| TC-14-N1 | The reinstatement script creates a new pending payment linked to the voided one | happy | API | reinstate-payment.spec.js::TC-14-N1 | Planned · *provisional* |
| TC-14-N2 | The reinstated payment gets a new receipt number when approved | data integrity | API | void-numbering.spec.js::TC-14-N2 | Planned |
| TC-14-N3 | No screen offers to undo a void | negative | UI | reinstate-screens.spec.js::TC-14-N3 | Planned |
| TC-14-N4 | The treasurer sees "Reinstated from {OR no.}" on the reinstated payment *(v1.1)* | integration | UI | reinstate-screens.spec.js::TC-14-N4 | Planned |
| TC-14-N5 | Reinstating leaves the voided receipt, its month totals and the balance untouched *(v1.1)* | data integrity | API | reinstate-payment.spec.js::TC-14-N5 | Planned · NG-2 part held · *provisional* |
| TC-14-N6 | Approving the reinstated payment lowers the balance and counts in the approval month *(v1.1)* | integration | API | reinstate-payment.spec.js::TC-14-N6 | Planned · *provisional* · TZ-2 |
| TC-14-N7 | Running the script twice for the same void creates one pending payment *(v1.1)* | concurrency | API | reinstate-payment.spec.js::TC-14-N7 | Planned · NG-3 part held |
| TC-14-N8 | The script refuses a payment that isn't voided *(v1.1)* | negative | API | reinstate-payment.spec.js::TC-14-N8 | Planned · NG-3 part held |
| TC-14-N9 | Rejecting a reinstated payment: what happens to the reference reservation *(v1.1)* | integration | API | reinstate-payment.spec.js::TC-14-N9 | Planned · NG-1 part held |
| TC-14-N10 | A reinstated payment, once approved, can be voided like any other *(v1.1)* | happy | API | void-receipt.spec.js::TC-14-N10 | Planned |
| TC-14-N11 | A reinstated payment's effect on "awaiting approval" *(v1.1)* | integration | API | reinstate-payment.spec.js::TC-14-N11 | Planned · NG-2 part held |
| TC-14-N12 | What the household sees of a reinstated payment *(v1.1)* | integration | UI | reinstate-screens.spec.js::TC-14-N12 | Planned · NG-4 part held |
| TC-14-N13 | A treasurer who is a member of the household can't approve the reinstated payment *(v1.1)* | security | API | reinstate-payment.spec.js::TC-14-N13 | Planned |
| TC-14-P1 | The dashboard balance tile shows the new balance after a void | integration | UI | void-effects.spec.js::TC-14-P1 | Planned · same test as F8 |
| TC-14-P2 | The dashboard's recent payments show the voided payment as "Void: {reason}" | integration | Unit | web/src/features/dues/payment-row.test.js::TC-14-P2 | Planned · shared: also reports TC-15-D5 and TC-09-E2 (row text) |
| TC-14-P3 | The statement doesn't count the voided payment | integration | API | void-ledger.spec.js::TC-14-P3 | Planned · same test as F11 |
| TC-14-P4 | The member's void notification opens Dues & Payments | navigation | UI | void-effects.spec.js::TC-14-P4 | Planned |
| TC-14-P5 | Nightly reconciliation finds no drift after voids | data integrity | API | void-ledger.spec.js::TC-14-P5 | Planned · *provisional* |
| TC-14-P6 | The review route (the treasurer payment detail) of a voided payment shows the void line *(v1.1)* | integration | UI | (shared) TC-12 spec::TC-12-I8, reports TC-14-P6 | Planned · shared: TC-12 hosts |
| TC-14-X1 | 20 minutes trying to make the books disagree | exploratory | Manual | Manual: exploratory charter::TC-14-X1 | Planned |
| TC-14-X2 | 15 minutes on the void dialog with keyboard, screen reader and phone | exploratory | Manual | Manual: exploratory charter::TC-14-X2 | Planned |
| TC-14-X3 | 15 minutes on voids around midnight, closed months and a reinstatement *(v1.1)* | exploratory | Manual | Manual: exploratory charter (emulator clock)::TC-14-X3 | Planned · TZ-2 |

## TC-15 Homeowner dashboard (REQ-015): planned for the real app

Triaged by QE from [TC-15](TC-15-homeowner-dashboard-v1.md) v1.1 (owner-approved 2026-12-07; REQ-015 r5, REQ-016 r6, REQ-017 r7, SA-001 r3 Final) on 2026-12-07. Like TC-01's and TC-04's rows, these target the **real app** (Firebase Auth, Firestore and Functions on the Emulator Suite), which doesn't exist yet, so nothing is automated. Each row is:

- **Planned**;
- or **Blocked** on an open decision (the owner's question on notices, C10; BA gap NG-4, G5).

**NG-n part held** marks a row where one named part waits on a new BA gap (NG-1, NG-2, NG-3, NG-5, NG-7); the rest of the row is automated now. *provisional* marks a row that asserts a field or rule SA-001 r3 Final doesn't carry yet (`openBills`, `pendingCentavos`, `config/features`, `memberOf`). Every date case runs on a fixed test clock, never today's real date, in two time zones (Asia/Manila and America/Los_Angeles; C5 adds Pacific/Kiritimati): Unit through an injected instant, UI through Playwright's clock, API through the test-only injectable server clock.

Reasons, the Unit list for Dev (with the 85% mutation-check expectation), the locator contract and the automation order are in TC-15's **QE triage** section. Unit files are Dev's, under `shared/domain/`, `web/src/features/dashboard/` and `web/src/features/dues/` (the shared payment row); paths are anticipated from SA-001 §9, and the dashboard folder and `shared/domain/names.js` are proposed. API specs live in `tests/specs/api/`, UI specs in `tests/specs/ui/`.

| Layer | Cases | P1 | Share of automated | Blocked | NG-n part held | Provisional |
|---|---|---|---|---|---|---|
| Unit | 43 | 18 | 36% | 1 | 3 | 2 |
| API | 18 | 8 | 15% | 1 | 2 | 11 |
| UI | 59 (6 `mobile`, 9 `exclusive`, 3 in TC-02/TC-04 tests) | 17 | 49% | 0 | 3 | 2 |
| Journey | 0 | 0 | — | 0 | 0 | 0 |
| Manual | 2 | 0 | — | 0 | 0 | 0 |
| **Total** | **122** | **43** | | **2** | **8** | **15** |

118 automated rows are runnable once the app exists, plus 2 charters. C7 was retired in v1.1, and its row is omitted. **UI is 49% of the automated rows**, well above the 10% aim; most are browser-only (layout, accessibility, navigation, per-card errors, live refresh, privacy in the DOM). TC-15 finding 9 lists the cases that could move down, for Sol Arch.

**Gaps:** none. Every live case has a layer and a named test or manual run. C10 and G5 have a layer and a test name but are blocked.

**Overlaps:**

- **With TC-09:** TC-15-B10 and C14 with TC-09-S1, as one Unit test reporting all three. TC-09-N2's dashboard half is K6's. The `aging.js` / `dates.js` midnight boundaries are tested once, under TC-09-D1–D3; TC-15-C4, C5 and C20 assert only the dashboard's outputs at those instants. TC-09-E13 can report from D21's test.
- **With TC-12:** TC-15-L2 with TC-12-D9 (one API test reports both). TC-12-C24 is reported by L9's approval step. TC-12-C22 becomes a cross-reference to TC-15-B3 / C8. TC-12-D22 becomes a cross-reference to TC-15-D16 (dashboard) and TC-09-E17 (statement).
- **With TC-13:** TC-13-K4 is reported by TC-15-D13's and D14's tests. TC-13-K4 also cites "TC-15-C-block" where the D-block is meant (TC-15 finding 7).
- **With TC-14:** TC-14-P1 and P2 become cross-references to TC-15-L3 and D5 / D13. TC-14-F8 should be triaged as the API half of L3 (stored `openBills` after a void), or be reported by L3's test.
- **With TC-16:** TC-15-E8 with TC-16-N4 (one UI test reports both). TC-16-H3's dashboard half becomes a cross-reference to E4. TC-16-P1 can be reported by E1's test, or proved by TC-16 at API.
- **With TC-17:** TC-15-J5 with TC-17-J8 (one UI test reports both); TC-17-J1 owns the order of blocking screens. TC-17-A2 is a wiring check on the first-name rule tested in TC-15-A1, A2, A7, and its expected "Hi ZZ Juan" conflicts with r5's first-word rule (TC-15 finding 8).
- **With TC-01, TC-02, TC-04 (already triaged):** TC-15-A5 ≡ TC-02-A1, J2 ≡ TC-04-C5 and H8 ≡ TC-04-K18. These are covered by the existing tests, with no new test. TC-15-J1 adds only the single `aria-current` to TC-01-A1 / B1's landing.
- **Inside TC-15, at the same layer:** A3, D9 and K1's "no sideways scroll at 375 px" is asserted once, in K1's test. L2, L4, L5, L7, L8, L10 and L11 share L9's writer sequence, with one test per id.

These pairs are QE's proposal; the sibling triages running now (TC-12, TC-13, TC-14, TC-16, TC-17) may host some of the shared tests instead.

**Smoke additions** (rows to change, not TC-15 cases). Both are read-only; "Pay with QR" is never pressed.

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| SMK-owner-dashboard | (rewrite) A homeowner lands on the dashboard and sees "Welcome back", the balance tile with a figure and "Pay with QR", "Recent payments" and "Announcements", with no page error | happy | UI | smoke.spec.js::SMK-owner-dashboard | Planned |
| SMK-owner-dashboard-no-tiles | The dashboard shows no "Next booking", "Open requests" or "Vehicles" tile (drops the mock-up's tile assumptions) | negative | UI | smoke.spec.js::SMK-owner-dashboard-no-tiles | Planned |

**Cases**

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-15-A1 | The greeting shows the first word of the account name and the lot | happy | Unit | web/src/features/dashboard/dashboard-heading.test.js::TC-15-A1 | Planned |
| TC-15-A2 | An account with no name gets "Welcome back" with no name | negative | Unit | shared/domain/names.test.js::TC-15-A2 | Planned |
| TC-15-A3 | At 375 px the dashboard is one column in the order warning, balance, recent payments, announcements | usability | UI *(mobile)* | ui/dashboard-phone.spec.js::TC-15-A3 | Planned |
| TC-15-A4 | "Pay with QR" is visible without scrolling on a phone | usability | UI *(mobile)* | ui/dashboard-phone.spec.js::TC-15-A4 | Planned |
| TC-15-A5 | The dashboard is the first item in the homeowner menu | navigation | UI | ui/role-menus.spec.js::TC-02-A1 | Planned · covered by TC-02-A1: no new test |
| TC-15-A6 | A live banner sits above the dashboard content and covers none of it *(v1.1)* | usability | UI *(mobile)* *(exclusive)* | ui/dashboard-announcements.exclusive.spec.js::TC-15-A6 | Planned |
| TC-15-A7 | A name with extra spaces still greets by its first word *(v1.1)* | boundary | Unit | shared/domain/names.test.js::TC-15-A7 | Planned |
| TC-15-B1 | An amount due shows the figure, the due date and "Pay with QR" | happy | UI | ui/dashboard-balance.spec.js::TC-15-B1 | Planned |
| TC-15-B2 | A fully paid account reads "₱0.00" and "You are fully paid", still offers "Pay with QR", and shows no warning | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-B2 | Planned |
| TC-15-B3 | A credit reads "₱0.00" and "₱200.00 credit", with "Pay with QR" | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-B3 | Planned |
| TC-15-B4 | A household with no bills reads "No dues billed yet", not "You are fully paid", with "Pay with QR" | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-B4 | Planned |
| TC-15-B5 | A pending payment shows "awaiting approval" without changing the balance | happy | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-B5 | Planned |
| TC-15-B6 | Pending larger than the balance is shown as submitted | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-B6 | Planned |
| TC-15-B7 | A fully paid household with a pending payment shows both "You are fully paid" and the amount awaiting approval | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-B7 | Planned |
| TC-15-B8 | A credit and a pending payment show together | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-B8 | Planned |
| TC-15-B9 | With an overdue bill and a bill not yet due, the tile shows the not-yet-due date | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-B9 | Planned |
| TC-15-B10 | The dashboard balance equals the statement balance for every fixture household | integration | Unit | web/src/features/dashboard/statement-agreement.test.js::TC-15-B10 | Planned · one test, also reports TC-15-C14 and TC-09-S1 |
| TC-15-B11 | When bills and the stored balance disagree, the dashboard shows the stored balance, as the statement does | data integrity | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-B11 | Planned |
| TC-15-B12 | A new owner after a sale sees the lot's full balance | integration | API | api/dashboard-rules.spec.js::TC-15-B12 | Planned |
| TC-15-B13 | "Pay with QR" opens the payment screen | navigation | UI | ui/dashboard-balance.spec.js::TC-15-B13 | Planned |
| TC-15-B14 | The balance is labelled text, not only a large number | usability | UI | ui/dashboard-balance.spec.js::TC-15-B14 | Planned |
| TC-15-B15 | An imported opening credit with no bills reads "₱1,200.00 credit", not "No dues billed yet" | back-compat | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-B15 | Planned |
| TC-15-B16 | With two open bills not yet due, the tile shows the earlier date *(v1.1)* | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-B16 | Planned |
| TC-15-B17 | Nothing billed yet with a payment waiting shows both lines *(v1.1)* | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-B17 | Planned |
| TC-15-B18 | A payment waiting doesn't lower the overdue warning *(v1.1)* | usability | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-B18 | Planned |
| TC-15-B19 | When the QR isn't set up, the tile offers no "Pay with QR" *(v1.1)* | negative | UI *(exclusive)* | ui/dashboard-config.exclusive.spec.js::TC-15-B19 | Planned · NG-3 part held |
| TC-15-B20 | An imported opening balance owed, with no bills yet, reads "Was due {date}", never "No dues billed yet" *(v1.1)* | back-compat | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-B20 | Planned · *provisional* |
| TC-15-C1 | Two overdue months show "2 months overdue · ₱3,600.00" with "Pay now" above the tiles | happy | UI | ui/dashboard-balance.spec.js::TC-15-C1 | Planned |
| TC-15-C2 | One overdue month uses the singular | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-C2 | Planned |
| TC-15-C3 | A bill falls due overnight with no save or billing run | boundary | UI | ui/dashboard-balance.spec.js::TC-15-C3 | Planned |
| TC-15-C4 | On the due date itself, until 23:59:59 Manila, there is no warning and the tile reads "Due {date}" | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-C4 | Planned |
| TC-15-C5 | Overdue follows Manila's date, not UTC's or any other zone's | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-C5 | Planned |
| TC-15-C6 | A partly paid overdue month counts as one month with its outstanding amount | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-C6 | Planned |
| TC-15-C8 | Paying more than everything owed removes the warning and leaves a credit, never an outstanding bill | integration | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-C8 | Planned |
| TC-15-C9 | The warning disappears when the overdue bills are paid, without reloading | integration | UI | ui/dashboard-live.spec.js::TC-15-C9 | Planned |
| TC-15-C10 | The warning's second line follows the owner's answer on notices | usability | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-C10 | Blocked: owner question (notices before R2) |
| TC-15-C11 | "Pay now" opens the payment screen | navigation | UI | ui/dashboard-balance.spec.js::TC-15-C11 | Planned |
| TC-15-C12 | The warning is a labelled alert with words, not colour alone | usability | UI | ui/dashboard-balance.spec.js::TC-15-C12 | Planned |
| TC-15-C13 | The warning doesn't push the page down after it has rendered | usability | UI | ui/dashboard-layout.spec.js::TC-15-C13 | Planned |
| TC-15-C14 | The dashboard and the statement agree on overdue months and amount | integration | Unit | web/src/features/dashboard/statement-agreement.test.js::TC-15-C14 | Planned · NG-2 part held · in B10's test |
| TC-15-C15 | No penalty or interest is added to the overdue amount in R1 | negative | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-C15 | Planned |
| TC-15-C16 | An imported opening balance produces the right overdue warning before any billing run | back-compat | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-C16 | Planned · NG-2 part held · *provisional* |
| TC-15-C17 | A December bill becomes overdue on Jan 1 Manila | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-C17 | Planned |
| TC-15-C18 | Two overdue months plus a current bill: the alert counts the two, the tile shows the full balance and the current due date *(v1.1)* | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-C18 | Planned |
| TC-15-C19 | When every open bill is overdue, the tile reads "Was due {earliest unpaid due date}" *(v1.1)* | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-C19 | Planned |
| TC-15-C20 | At Manila midnight after the only bill's due date, the tile's "Due" becomes "Was due" *(v1.1)* | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-C20 | Planned |
| TC-15-C21 | A partly paid month that is the earliest unpaid one sets the "Was due" date *(v1.1)* | boundary | Unit | web/src/features/dashboard/dashboard-summary.test.js::TC-15-C21 | Planned |
| TC-15-D1 | With 5 payments, the 3 newest show, newest first | happy | UI | ui/dashboard-recent-payments.spec.js::TC-15-D1 | Planned |
| TC-15-D2 | An approved payment's card reads "Approved · {OR no.}" with "Receipt PDF" | happy | Unit | web/src/features/dues/payment-row.test.js::TC-15-D2 | Planned |
| TC-15-D3 | A pending payment's card reads "Pending approval" with no receipt | happy | Unit | web/src/features/dues/payment-row.test.js::TC-15-D3 | Planned |
| TC-15-D4 | A rejected payment's card reads "Rejected: {reason}" with no receipt | negative | Unit | web/src/features/dues/payment-row.test.js::TC-15-D4 | Planned |
| TC-15-D5 | A voided payment's card reads "Void: {reason}" and its receipt is the void copy | negative | Unit | web/src/features/dues/payment-row.test.js::TC-15-D5 | Planned |
| TC-15-D6 | A payment whose receipt is still being made shows "Preparing receipt…" | integration | UI | ui/dashboard-recent-payments.spec.js::TC-15-D6 | Planned |
| TC-15-D7 | "See all payments" opens Dues & Payments | navigation | UI | ui/dashboard-recent-payments.spec.js::TC-15-D7 | Planned |
| TC-15-D8 | No payments reads "No payments yet." | boundary | Unit | web/src/features/dashboard/card-state.test.js::TC-15-D8 | Planned |
| TC-15-D9 | Payments are cards on a phone, with no sideways scroll | usability | UI *(mobile)* | ui/dashboard-phone.spec.js::TC-15-D9 | Planned |
| TC-15-D10 | A new owner's pre-link approved payment reads "Approved · Made before you joined", with no OR number or receipt | security | Unit | web/src/features/dues/payment-row.test.js::TC-15-D10 | Planned |
| TC-15-D11 | With 1 or 2 payments, only those show | boundary | UI | ui/dashboard-recent-payments.spec.js::TC-15-D11 | Planned |
| TC-15-D12 | A new submission appears at the top | integration | UI | ui/dashboard-recent-payments.spec.js::TC-15-D12 | Planned |
| TC-15-D13 | Status words and reasons match Dues & Payments exactly | usability | UI | ui/dashboard-recent-payments.spec.js::TC-15-D13 | Planned · also reports TC-13-K4 (with D14) |
| TC-15-D14 | A receipt that failed to generate shows the same failure state as on Dues & Payments *(v1.1)* | integration | Unit | web/src/features/dues/payment-row.test.js::TC-15-D14 | Planned |
| TC-15-D15 | A pre-link pending payment reads "Pending approval · Made before you joined" *(v1.1)* | security | Unit | web/src/features/dues/payment-row.test.js::TC-15-D15 | Planned |
| TC-15-D16 | A pre-link rejected payment shows no rejection reason *(v1.1)* | security | UI | ui/dashboard-recent-payments.spec.js::TC-15-D16 | Planned |
| TC-15-D17 | A pre-link voided payment shows no void reason and no receipt *(v1.1)* | security | UI | ui/dashboard-recent-payments.spec.js::TC-15-D17 | Planned |
| TC-15-D18 | A reason is shown as text, not HTML *(v1.1)* | security | UI | ui/dashboard-recent-payments.spec.js::TC-15-D18 | Planned |
| TC-15-D19 | A 200-character void reason wraps on a phone *(v1.1)* | usability | UI *(mobile)* | ui/dashboard-phone.spec.js::TC-15-D19 | Planned |
| TC-15-D20 | A new owner's direct read of a pre-link payment returns only the accepted fields *(v1.1)* | security | API | api/dashboard-rules.spec.js::TC-15-D20 | Planned |
| TC-15-D21 | A member's own payment is never "Made before you joined", even after being removed and linked again *(v1.1)* | security | Unit | web/src/features/dues/payment-row.test.js::TC-15-D21 | Planned |
| TC-15-E1 | The 3 newest live announcements show, newest first | happy | UI *(exclusive)* | ui/dashboard-announcements.exclusive.spec.js::TC-15-E1 | Planned |
| TC-15-E2 | No announcements reads "No announcements yet." | boundary | Unit | web/src/features/dashboard/card-state.test.js::TC-15-E2 | Planned |
| TC-15-E3 | "See all" opens the Announcements page | navigation | UI | ui/dashboard-layout.spec.js::TC-15-E3 | Planned |
| TC-15-E4 | A deleted announcement isn't on the card | negative | API | api/dashboard-announcement-query.spec.js::TC-15-E4 | Planned · NG-1 part held |
| TC-15-E5 | An announcement whose banner ended still shows on the card | boundary | API | api/dashboard-announcement-query.spec.js::TC-15-E5 | Planned |
| TC-15-E6 | Dismissing the banner doesn't remove the announcement from the card | integration | UI *(exclusive)* | ui/dashboard-announcements.exclusive.spec.js::TC-15-E6 | Planned |
| TC-15-E7 | Announcement text on the card is shown as text, not HTML | security | UI *(exclusive)* | ui/dashboard-announcements.exclusive.spec.js::TC-15-E7 | Planned |
| TC-15-E8 | Every announcement on the card carries the payment-account footer *(v1.1)* | security | UI *(exclusive)* | ui/dashboard-announcements.exclusive.spec.js::TC-15-E8 | Planned · one test, also reports TC-16-N4 |
| TC-15-E9 | An important announcement appears on the card after "Got it" *(v1.1)* | integration | API | api/dashboard-announcement-query.spec.js::TC-15-E9 | Planned · NG-5 part held |
| TC-15-F1 | While loading, placeholders show where the balance and payments will be | usability | UI | ui/dashboard-loading-errors.spec.js::TC-15-F1 | Planned |
| TC-15-F2 | When the balance can't load, the tile says so and shows no figure | negative | UI | ui/dashboard-loading-errors.spec.js::TC-15-F2 | Planned |
| TC-15-F3 | "Try again" loads the balance once the connection is back | happy | UI | ui/dashboard-loading-errors.spec.js::TC-15-F3 | Planned |
| TC-15-F4 | If announcements fail, the card says so and the balance and payments still show | negative | UI | ui/dashboard-loading-errors.spec.js::TC-15-F4 | Planned · NG-7 part held |
| TC-15-F5 | If payments fail, the card says so and doesn't claim "No payments yet." | negative | UI | ui/dashboard-loading-errors.spec.js::TC-15-F5 | Planned |
| TC-15-F6 | Tiles keep their size while loading | usability | UI | ui/dashboard-loading-errors.spec.js::TC-15-F6 | Planned |
| TC-15-F7 | The payments card's "Try again" reloads the payments only *(v1.1)* | happy | UI | ui/dashboard-loading-errors.spec.js::TC-15-F7 | Planned |
| TC-15-F8 | The announcements card's "Try again" reloads the announcements only *(v1.1)* | happy | UI | ui/dashboard-loading-errors.spec.js::TC-15-F8 | Planned |
| TC-15-G1 | With bookings, requests and vehicles unreleased, their tiles don't appear | negative | UI *(exclusive)* | ui/dashboard-config.exclusive.spec.js::TC-15-G1 | Planned · *provisional* |
| TC-15-G2 | No client can change `config/features` | security | API | api/config-features-rules.spec.js::TC-15-G2 | Planned · *provisional* |
| TC-15-G3 | Members and staff can read `config/features`; a person with no household is refused | security | API | api/config-features-rules.spec.js::TC-15-G3 | Planned · *provisional* |
| TC-15-G4 | The not-linked screen doesn't ask for `config/features` and shows no feature tiles *(v1.1)* | negative | UI | ui/dashboard-access.spec.js::TC-15-G4 | Planned · *provisional* |
| TC-15-G5 | A guard's read of `config/features` *(v1.1)* | security | API | api/config-features-rules.spec.js::TC-15-G5 | Blocked: NG-4 (guard read of `config/features`) · *provisional* |
| TC-15-H1 | A homeowner sees only their own household's figures | security | UI | ui/dashboard-access.spec.js::TC-15-H1 | Planned |
| TC-15-H2 | A homeowner's direct read of another household's document and payments is refused | security | API | api/dashboard-rules.spec.js::TC-15-H2 | Planned |
| TC-15-H3 | A treasurer who is also a homeowner sees the dashboard under "My household" | security | UI | ui/dashboard-access.spec.js::TC-15-H3 | Planned |
| TC-15-H4 | A staff member with no household has no homeowner dashboard | security | UI | ui/dashboard-access.spec.js::TC-15-H4 | Planned |
| TC-15-H5 | A guard can't open the homeowner dashboard | security | UI | ui/dashboard-access.spec.js::TC-15-H5 | Planned |
| TC-15-H6 | A signed-in person with no household lands on the not-linked screen | security | UI | ui/dashboard-access.spec.js::TC-15-H6 | Planned |
| TC-15-H7 | The household document holds nothing about a previous owner except the owner name on file | security | API | api/dashboard-rules.spec.js::TC-15-H7 | Planned |
| TC-15-H8 | A removed member loses the dashboard | security | UI | ui/join-access.spec.js::TC-04-K18 | Planned · covered by TC-04-K18: no new test |
| TC-15-J1 | After sign-in a homeowner lands on the dashboard | navigation | UI | ui/dashboard-layout.spec.js::TC-15-J1 | Planned |
| TC-15-J2 | After redeeming an invite the new member lands on the dashboard | navigation | UI | ui/join-code-entry.spec.js::TC-04-C5 | Planned · covered by TC-04-C5: no new test |
| TC-15-J3 | Refreshing the dashboard keeps the person on it | navigation | UI | ui/dashboard-layout.spec.js::TC-15-J3 | Planned |
| TC-15-J4 | Back from Announcements returns to the dashboard with the menu highlight on "Dashboard" | navigation | UI | ui/dashboard-layout.spec.js::TC-15-J4 | Planned |
| TC-15-J5 | The important-announcement pop-up opens before the dashboard, after any privacy notice, and the dashboard works after "Got it" | integration | UI *(exclusive)* | ui/dashboard-announcements.exclusive.spec.js::TC-15-J5 | Planned · one test, also reports TC-17-J8 |
| TC-15-K1 | The dashboard has no sideways scroll at 375 px and 320 px | usability | UI *(mobile)* | ui/dashboard-phone.spec.js::TC-15-K1 | Planned |
| TC-15-K2 | Text on the balance tile meets 4.5:1 contrast | usability | UI | ui/dashboard-layout.spec.js::TC-15-K2 | Planned |
| TC-15-K3 | Every button on the dashboard is at least 44 px | usability | UI | ui/dashboard-layout.spec.js::TC-15-K3 | Planned |
| TC-15-K4 | A screen reader reads the dashboard in a sensible order with headings | usability | UI | ui/dashboard-layout.spec.js::TC-15-K4 | Planned |
| TC-15-K5 | At 200% zoom nothing is cut off | usability | UI | ui/dashboard-layout.spec.js::TC-15-K5 | Planned |
| TC-15-K6 | Glossary words are used exactly | usability | Unit | web/src/features/dashboard/dashboard-copy.test.js::TC-15-K6 | Planned · NG-2 part held |
| TC-15-L1 | An approval while the dashboard is open updates the tile, pending amount and recent payments | integration | UI | ui/dashboard-live.spec.js::TC-15-L1 | Planned |
| TC-15-L2 | A rejection removes the pending amount and leaves the balance | integration | API | api/dashboard-figures.spec.js::TC-15-L2 | Planned · *provisional* · one test, also reports TC-12-D9 |
| TC-15-L3 | A void raises the balance and may bring back the overdue warning | integration | UI | void-effects.spec.js::TC-14-F8 | Cross-reference: proven by TC-14-F8's test, with TC-14-P1 (the void's plan owns it; reconciled) |
| TC-15-L4 | A bill correction updates the balance | integration | API | api/dashboard-figures.spec.js::TC-15-L4 | Planned · *provisional* |
| TC-15-L5 | A new billing run adds the new month and due date | integration | API | api/dashboard-figures.spec.js::TC-15-L5 | Planned · *provisional* |
| TC-15-L6 | Opening the dashboard costs a bounded number of reads | data integrity | UI *(exclusive)* | ui/dashboard-reads.exclusive.spec.js::TC-15-L6 | Planned · NG-1 part held |
| TC-15-L7 | A partial approval is applied to the oldest overdue month first *(v1.1)* | integration | API | api/dashboard-figures.spec.js::TC-15-L7 | Planned · *provisional* |
| TC-15-L8 | An approval that clears the oldest month drops it from the count *(v1.1)* | integration | API | api/dashboard-figures.spec.js::TC-15-L8 | Planned · *provisional* |
| TC-15-L9 | After every writer, `openBills` equals a full recalculation from the bills and the paid total *(v1.1)* | data integrity | API | api/dashboard-figures.spec.js::TC-15-L9 | Planned · *provisional* · approval step proven by TC-12-C24, void step by TC-14-F13; L9 runs the other writers (reconciled) |
| TC-15-L10 | Voiding an older payment re-allocates from the total, not by undoing its own lines *(v1.1)* | integration | API | api/dashboard-figures.spec.js::TC-15-L10 | Planned · *provisional* |
| TC-15-L11 | Approvals and voids write no per-bill paid amount and don't change bill documents *(v1.1)* | data integrity | API | decide-payment-approve.spec.js::TC-12-C23 + void-ledger.spec.js::TC-14-F12 | Cross-reference: approval half TC-12-C23, void half TC-14-F12 (each writer's plan owns its step; reconciled) · *provisional* |
| TC-15-X1 | 20 minutes trying to make the dashboard and statement disagree | exploratory | Manual | Manual: exploratory charter::TC-15-X1 | Planned |
| TC-15-X2 | 15 minutes on a cheap Android phone on 3G | exploratory | Manual | Manual: exploratory charter::TC-15-X2 | Planned |

## TC-16 Post an announcement (REQ-016): planned for the real app

QE triaged [TC-16](TC-16-post-an-announcement-v1.md) v1.1 afresh on 2026-12-07, at the owner's request ("Redo TC-16"). The plan was owner-approved 2026-12-07 ("Approve all six") and is checked against REQ-016 r6 and REQ-017 r7. Like the TC-12 to TC-15 and TC-17 rows, these target the **real app** (Firestore rules, the audit and staff-alert triggers, and Functions on the Emulator Suite), which doesn't exist yet, so nothing is automated. Each row is:

- **Planned**;
- **NG-n part held**: automated now, without the part an open BA gap names;
- or *provisional*: it rests on a detail SA-001 doesn't carry yet (`memberOf`, the actor fields, the retry guard, the live listener, the staff-alert trigger).

Nothing is blocked. The reasons, the Unit list for Dev, the locator contract, the spec list and the automation order are in TC-16's **QE triage** section. Unit files are Dev's, under `shared/domain/` and `web/src/features/announcements/`. API specs go in `tests/specs/api/`, UI specs in `tests/specs/ui/`. Date cases run with a seeded date in Asia/Manila and UTC.

| Layer | Cases | P1 | Share of automated | Blocked | NG-n part held | Provisional |
|---|---|---|---|---|---|---|
| Unit | 54 | 13 | 29% | 0 | 6 | 3 |
| API | 65 (1 `exclusive`) | 34 | 35% | 0 | 4 | 19 |
| UI | 65 (4 `mobile`, 30 `exclusive`) | 13 | 35% | 0 | 4 | 5 |
| Journey | 1 (A3) | 1 | <1% | 0 | 0 | 0 |
| Manual | 3 (X1–X3) | 0 | — | 0 | 0 | 0 |
| **Total** | **188** | **61** | | **0** | **14** | **27** |

A11 is retired and has no row. 185 rows are automated; 8 of them run in a sibling plan's test, so TC-16 adds 177 tests.

**Gaps:** none. Every live case has a layer and a named test or manual run. QA is asked to add one missing case: the nightly missing-entry check that TC-06-M7 says TC-16 owns (TC-16 finding 1).

**Overlaps** (each scenario runs once and reports every id):

- **With TC-17:** TC-17-D7 and D10 run in F16's Unit test; TC-17-L8 runs in G20's API test (`api/announcement-edit-lock.spec.js`, the "TC-16 edit-lock spec" that TC-17 names). TC-17-C5's banner sentence is F9 with F15. TC-17 NG-1 is the same question as TC-16 NG-8.
- **With TC-15:** N4 runs in TC-15-E8's test. H3's dashboard half is TC-15-E4's. P1 is proved here at API, as TC-15 offered, so TC-15-E1 doesn't report it.
- **With TC-11:** TC-16 owns the writer and TC-11 the bell. N2, N9, N10, N11, N12 and N15 also report TC-11-C24 (write half), C25, B11, C26, H7 and C29. N13 runs in TC-11-E12's test and N14 in TC-11-C28's.
- **With TC-06:** A15, G22 and H14 run in TC-06-M2, M3 and M4's tests, and A16 in TC-06-M5's. P3 also reports TC-06-M7.
- **With TC-04:** J9 and J10 assert only the read side; the `memberOf` writes are TC-04-Z3 and Z1.
- **With TC-02:** J8 runs in TC-02-B50's test.
- **Inside TC-16, at the same layer:** "× at least 44 px" is asserted once, in F8's test.

**Smoke additions** (read-only: nothing is posted, dismissed or deleted). The mock-up rows inside `SMK-owner-*` and `SMK-admin-*` stay until these run in CI against the real app.

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| SMK-admin-announcements-form | The admin office's Announcements page shows the form ("Post to all homeowners" not pressed) and each item's "Banner until" or "Banner ended" line | happy | UI | smoke.spec.js::SMK-admin-announcements-form | Planned |
| SMK-treasurer-announcements-form | The same for the treasurer | happy | UI | smoke.spec.js::SMK-treasurer-announcements-form | Planned |
| SMK-owner-announcement-banner | A fixture homeowner sees the banner with "Dismiss announcement" (not pressed) and the footer; the Announcements page lists the fixture | happy | UI | smoke.spec.js::SMK-owner-announcement-banner | Planned |
| SMK-board-announcements-readonly | The board's list shows no form, Edit or Delete (menu half: TC-02-A7) | happy | UI | smoke.spec.js::SMK-board-announcements-readonly | Planned |

**Cases**

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-16-A1 | Posting shows the toast that says when homeowners will see it | happy path | UI | ui/announcement-post-form.spec.js::TC-16-A1 | Planned |
| TC-16-A2 | While saving, the button reads "Posting…" and is disabled | usability | UI | ui/announcement-post-form.spec.js::TC-16-A2 | Planned |
| TC-16-A3 | Every homeowner sees it as the banner the next time they open the portal | integration | Journey | ui/announcement-post.journey.spec.js::TC-16-A3 | Planned |
| TC-16-A4 | The new announcement is first on the Announcements page | happy path | API | api/announcement-queries.spec.js::TC-16-A4 | Planned |
| TC-16-A5 | The activity log records who posted it and when | integration | API | api/announcement-audit-trigger.spec.js::TC-16-A5 | Planned · *provisional* |
| TC-16-A6 | "Show banner until" defaults to 14 days after today | boundary | Unit | shared/domain/announcementRules.test.js::TC-16-A6 | Planned |
| TC-16-A7 | The server records the poster and the server time | data integrity | API | api/announcement-post.spec.js::TC-16-A7 | Planned |
| TC-16-A8 | The treasurer can post | security (role) | API | api/announcement-post.spec.js::TC-16-A8 | Planned |
| TC-16-A9 | The form carries the privacy hint | ui/ux | UI | ui/announcement-post-form.spec.js::TC-16-A9 | Planned |
| TC-16-A10 | The form offers the Important tick with its hint | happy path | UI | ui/announcement-post-form.spec.js::TC-16-A10 | Planned |
| TC-16-A12 | The staff list shows the banner end date on the new announcement *(v1.1)* | happy path (round trip) | Unit | web/src/features/announcements/announcement-view.test.js::TC-16-A12 | Planned |
| TC-16-A13 | Only important announcements carry the "Pop-up on sign-in" pill in the staff list *(v1.1)* | ui/ux | UI | ui/announcement-staff-list.spec.js::TC-16-A13 | Planned |
| TC-16-A14 | After a post, the form is cleared and the date returns to 14 days ahead *(v1.1)* | usability | Unit | web/src/features/announcements/announcement-form.test.js::TC-16-A14 | Planned |
| TC-16-A15 | The activity log shows "{name} posted an announcement" under the type "Announcements" *(v1.1)* | integration | Unit | (shared) web/src/features/activity-log/sentence.test.js::TC-06-M2, reports TC-16-A15 | Planned · cross-reference: runs in TC-06-M2's test · NG-2 part held |
| TC-16-A16 | Filtering the activity log by "Announcements" shows only announcement entries *(v1.1)* | integration | API | (shared) shared/domain/auditCatalogue.test.js::TC-06-M5, reports TC-16-A16 | Planned · cross-reference: runs in TC-06-M5's test |
| TC-16-B1 | An empty title shows "Add a title" and keeps the message | negative | Unit | shared/domain/announcementRules.test.js::TC-16-B1 | Planned |
| TC-16-B2 | An empty message shows "Add a message" and keeps the title | negative | Unit | shared/domain/announcementRules.test.js::TC-16-B2 | Planned |
| TC-16-B3 | A 100-character title posts | boundary | API | api/announcement-post.spec.js::TC-16-B3 | Planned |
| TC-16-B4 | A 101-character title is refused with the limit | boundary | Unit | shared/domain/announcementRules.test.js::TC-16-B4 | Planned |
| TC-16-B5 | A 2,000-character message posts | boundary | API | api/announcement-post.spec.js::TC-16-B5 | Planned |
| TC-16-B6 | A 2,001-character message is refused with the limit | boundary | Unit | shared/domain/announcementRules.test.js::TC-16-B6 | Planned |
| TC-16-B7 | A title of only spaces shows "Add a title" when the field is left | negative | Unit | shared/domain/announcementRules.test.js::TC-16-B7 | Planned |
| TC-16-B8 | Character counters show 100 and 2,000 | usability | UI | ui/announcement-post-form.spec.js::TC-16-B8 | Planned |
| TC-16-B9 | Errors appear on leaving a field and are announced | usability | UI | ui/announcement-post-form.spec.js::TC-16-B9 | Planned |
| TC-16-B10 | The server refuses a title or message outside the lengths | security | API | api/rules-announcements.spec.js::TC-16-B10 | Planned |
| TC-16-B11 | The server refuses extra or rules-only keys on create | security | API | api/rules-announcements.spec.js::TC-16-B11 | Planned |
| TC-16-B12 | The server refuses a wrong poster, a client-chosen time or a non-live status | security | API | api/rules-announcements.spec.js::TC-16-B12 | Planned |
| TC-16-B13 | The server refuses a title or message of only spaces *(v1.1)* | security | API | api/rules-announcements.spec.js::TC-16-B13 | Planned · *provisional* |
| TC-16-B14 | A title typed with spaces around it is saved without them *(v1.1)* | data integrity | Unit | shared/domain/announcementRules.test.js::TC-16-B14 | Planned |
| TC-16-B15 | A message of only spaces and line breaks shows "Add a message" *(v1.1)* | negative | Unit | shared/domain/announcementRules.test.js::TC-16-B15 | Planned |
| TC-16-B16 | A 100-character title with spaces around it posts *(v1.1)* | boundary | Unit | shared/domain/announcementRules.test.js::TC-16-B16 | Planned |
| TC-16-B17 | Editing a title to only spaces shows "Add a title" and saves nothing *(v1.1)* | negative | Unit | shared/domain/announcementRules.test.js::TC-16-B17 | Planned · NG-12 part held |
| TC-16-C1 | A banner end date before today is refused | negative | Unit | shared/domain/announcementRules.test.js::TC-16-C1 | Planned |
| TC-16-C2 | Today is accepted as the banner end date | boundary | Unit | shared/domain/announcementRules.test.js::TC-16-C2 | Planned |
| TC-16-C3 | Today + 90 days is accepted | boundary | Unit | shared/domain/announcementRules.test.js::TC-16-C3 | Planned |
| TC-16-C4 | Today + 91 days is refused | boundary | Unit | shared/domain/announcementRules.test.js::TC-16-C4 | Planned |
| TC-16-C5 | The REQ's example (Mar 1, 2027 from Nov 28, 2026) is refused | boundary | Unit | shared/domain/announcementRules.test.js::TC-16-C5 | Planned |
| TC-16-C6 | The banner shows through its end date and is gone the next day, Manila time | boundary | Unit | shared/domain/announcementSelection.test.js::TC-16-C6 | Planned |
| TC-16-C7 | The end of the banner follows Manila midnight, not UTC | boundary | Unit | shared/domain/announcementSelection.test.js::TC-16-C7 | Planned |
| TC-16-C8 | A banner ending Dec 31 is gone on Jan 1 | boundary | Unit | shared/domain/announcementSelection.test.js::TC-16-C8 | Planned |
| TC-16-C9 | The date field is a labelled native date input limited to today through today + 90 | usability | UI | ui/announcement-post-form.spec.js::TC-16-C9 | Planned |
| TC-16-C10 | The staff list shows "Banner ended" once the end date has passed *(v1.1)* | integration (round trip) | Unit | web/src/features/announcements/announcement-view.test.js::TC-16-C10 | Planned |
| TC-16-C11 | The staff list switches to "Banner ended" at Manila midnight, not UTC *(v1.1)* | boundary | Unit | web/src/features/announcements/announcement-view.test.js::TC-16-C11 | Planned |
| TC-16-C12 | A homeowner with the portal open across Manila midnight *(v1.1)* | boundary | UI | ui/announcement-banner.exclusive.spec.js::TC-16-C12 | Planned · NG-11 part held |
| TC-16-D1 | Pressing "Post to all homeowners" twice posts once | concurrency | API | api/announcement-post.spec.js::TC-16-D1 | Planned |
| TC-16-D2 | A retry after the post had saved shows "Posted" and makes no second announcement | concurrency | Unit | web/src/features/announcements/post-controller.test.js::TC-16-D2 | Planned · *provisional* |
| TC-16-D3 | The id check doesn't claim success for someone else's announcement | negative | Unit | web/src/features/announcements/post-controller.test.js::TC-16-D3 | Planned · *provisional* |
| TC-16-D4 | Offline, after 10 seconds the form says it isn't posted yet and keeps the text | negative | Unit | web/src/features/announcements/post-controller.test.js::TC-16-D4 | Planned |
| TC-16-D5 | When the connection returns, the form says "Posted" | happy path | UI | ui/announcement-post-form.spec.js::TC-16-D5 | Planned |
| TC-16-D6 | Closing the tab while the post is waiting loses it | negative | UI | ui/announcement-post-form.spec.js::TC-16-D6 | Planned |
| TC-16-D7 | If the server refuses the post, the text stays | negative | Unit | web/src/features/announcements/post-controller.test.js::TC-16-D7 | Planned |
| TC-16-D8 | Posting two announcements in a row creates two | happy path | Unit | web/src/features/announcements/post-controller.test.js::TC-16-D8 | Planned |
| TC-16-E1 | Two paragraphs show as two paragraphs | happy path | UI | ui/announcement-rendering.exclusive.spec.js::TC-16-E1 | Planned |
| TC-16-E2 | Markup is shown as literal text | security | UI | ui/announcement-rendering.exclusive.spec.js::TC-16-E2 | Planned |
| TC-16-E3 | A script or event-handler payload does nothing | security | UI | ui/announcement-rendering.exclusive.spec.js::TC-16-E3 | Planned |
| TC-16-E4 | Links are shown as text and aren't clickable | security | UI | ui/announcement-rendering.exclusive.spec.js::TC-16-E4 | Planned |
| TC-16-E5 | A long unbroken string wraps at 375 px | responsive | UI | ui/announcement-phone.exclusive.spec.js::TC-16-E5 | Planned |
| TC-16-E6 | "ñ", "₱" and emoji display correctly | data integrity | API | api/announcement-post.spec.js::TC-16-E6 | Planned |
| TC-16-F1 | With two live announcements, the newer one is the banner | happy path | Unit | shared/domain/announcementSelection.test.js::TC-16-F1 | Planned |
| TC-16-F2 | Dismissing the banner shows the next newest live one | happy path | UI | ui/announcement-banner.exclusive.spec.js::TC-16-F2 | Planned |
| TC-16-F3 | A dismissal holds on the person's other devices | integration | API | api/announcement-queries.spec.js::TC-16-F3 | Planned |
| TC-16-F4 | Other people, including others in the same household, still see it | integration | API | api/announcement-queries.spec.js::TC-16-F4 | Planned |
| TC-16-F5 | A dismissed announcement is still listed | integration | API | api/announcement-queries.spec.js::TC-16-F5 | Planned |
| TC-16-F6 | The banner shows at the top of every homeowner page, including Pay with QR, never over a form | navigation | UI | ui/announcement-banner.exclusive.spec.js::TC-16-F6 | Planned |
| TC-16-F7 | "All announcements" on the banner opens the Announcements page | navigation | UI | ui/announcement-banner.exclusive.spec.js::TC-16-F7 | Planned |
| TC-16-F8 | The dismiss control is labelled and at least 44 px | usability | UI | ui/announcement-banner.exclusive.spec.js::TC-16-F8 | Planned |
| TC-16-F9 | With 11 live banners, the newest is the banner even when its end date is the latest | boundary | API | api/announcement-queries.spec.js::TC-16-F9 | Planned |
| TC-16-F10 | A person can only write their own dismissal | security | API | api/rules-announcements.spec.js::TC-16-F10 | Planned |
| TC-16-F11 | A dismissal made offline is kept once the connection returns | negative | UI | ui/announcement-network.exclusive.spec.js::TC-16-F11 | Planned |
| TC-16-F12 | An announcement posted while a homeowner is signed in shows on their next open at the latest | ui/ux (copy honesty) | UI | ui/announcement-live.exclusive.spec.js::TC-16-F12 | Planned |
| TC-16-F13 | The treasurer view shows no banner | security (role) | Unit | web/src/features/announcements/announcement-view.test.js::TC-16-F13 | Planned |
| TC-16-F14 | With 12 live banners, the newest is the banner even when its end date is the earliest *(v1.1)* | boundary | API | api/announcement-queries.spec.js::TC-16-F14 | Planned |
| TC-16-F15 | When the newest is important, it shows as the pop-up and the banner shows the newest normal one *(v1.1)* | integration | Unit | shared/domain/announcementSelection.test.js::TC-16-F15 | Planned |
| TC-16-F16 | An important announcement never becomes the banner, even after "Got it" *(v1.1)* | negative | Unit | shared/domain/announcementSelection.test.js::TC-16-F16 | Planned · also reports TC-17-D7, D10 |
| TC-16-F17 | An announcement posted exactly 90 days ago with its banner ending today is still the banner *(v1.1)* | boundary | API | api/announcement-queries.spec.js::TC-16-F17 | Planned |
| TC-16-F18 | A staff member who switches to "My household" sees the banner *(v1.1)* | navigation | UI | ui/announcement-banner.exclusive.spec.js::TC-16-F18 | Planned |
| TC-16-F19 | The admin office and board views show no banner *(v1.1)* | security (role) | Unit | web/src/features/announcements/announcement-view.test.js::TC-16-F19 | Planned |
| TC-16-F20 | With 11 live, after dismissing the 10 newest, the 11th is the banner *(v1.1)* | boundary | API | api/announcement-queries.spec.js::TC-16-F20 | Planned |
| TC-16-F21 | With exactly 10 live banners, the newest is the banner *(v1.1)* | boundary | API | api/announcement-queries.spec.js::TC-16-F21 | Planned |
| TC-16-G1 | Editing the title shows the new title with "Edited {date}" in the homeowner list | happy path | UI | ui/announcement-staff-list.spec.js::TC-16-G1 | Planned |
| TC-16-G2 | People who dismissed the banner don't see it again after an edit | integration | API | api/announcement-queries.spec.js::TC-16-G2 | Planned |
| TC-16-G3 | Editing the message keeps line breaks and the rendering rule | happy path | Unit | shared/domain/announcementRules.test.js::TC-16-G3 | Planned |
| TC-16-G4 | Extending the banner end date brings the banner back for people who hadn't dismissed it | integration | API | api/announcement-queries.spec.js::TC-16-G4 | Planned |
| TC-16-G5 | On edit, the banner end date runs from today to 90 days after posting | boundary | Unit | shared/domain/announcementRules.test.js::TC-16-G5 | Planned |
| TC-16-G6 | Editing an announcement another staff member just deleted shows that nothing was saved | stale reference | Unit | web/src/features/announcements/edit-controller.test.js::TC-16-G6 | Planned |
| TC-16-G7 | The treasurer can edit an announcement the admin office posted | security (role) | API | api/announcement-edit.spec.js::TC-16-G7 | Planned |
| TC-16-G8 | An important announcement that a household has pressed "Got it" on can't have its title or message edited | negative | Unit | web/src/features/announcements/announcement-form.test.js::TC-16-G8 | Planned |
| TC-16-G9 | An edit can't change `important`, `postedAt`, `postedBy`, `seenHouseholdCount` or `status` | security | API | api/rules-announcements.spec.js::TC-16-G9 | Planned |
| TC-16-G10 | The activity log records each edit with its actor | integration | API | api/announcement-audit-trigger.spec.js::TC-16-G10 | Planned · *provisional* |
| TC-16-G11 | When two staff edit at once, the last save wins and both edits are logged | concurrency | API | api/announcement-edit.spec.js::TC-16-G11 | Planned |
| TC-16-G12 | After an edit, the banner shows the new title with the posting date and no "Edited" *(v1.1)* | ui/ux | Unit | web/src/features/announcements/announcement-view.test.js::TC-16-G12 | Planned |
| TC-16-G13 | On edit, a date more than 90 days after posting is refused *(v1.1)* | boundary | Unit | shared/domain/announcementRules.test.js::TC-16-G13 | Planned |
| TC-16-G14 | On edit, a date before today is refused *(v1.1)* | negative | Unit | shared/domain/announcementRules.test.js::TC-16-G14 | Planned |
| TC-16-G15 | Editing the date to today ends the banner after today *(v1.1)* | boundary | Unit | shared/domain/announcementRules.test.js::TC-16-G15 | Planned |
| TC-16-G16 | The server refuses a title or message edit on an important announcement a household has pressed "Got it" on *(v1.1)* | security | API | api/announcement-edit-lock.spec.js::TC-16-G16 | Planned |
| TC-16-G17 | The banner end date of a locked important announcement can still be changed *(v1.1)* | happy path | API | api/announcement-edit-lock.spec.js::TC-16-G17 | Planned |
| TC-16-G18 | An important announcement that no household has pressed "Got it" on can still be edited *(v1.1)* | boundary | API | api/announcement-edit-lock.spec.js::TC-16-G18 | Planned |
| TC-16-G19 | A household pressing "Got it" while staff have the edit open makes the text save fail *(v1.1)* | stale reference | API | api/announcement-edit-lock.spec.js::TC-16-G19 | Planned · NG-7, NG-8 part held |
| TC-16-G20 | "Got it" pressed only by staff with no household doesn't lock the text *(v1.1)* | boundary | API | api/announcement-edit-lock.spec.js::TC-16-G20 | Planned · also reports TC-17-L8 |
| TC-16-G21 | An edit reaches a signed-in homeowner's banner within seconds, without a reload *(v1.1)* | integration | UI | ui/announcement-live.exclusive.spec.js::TC-16-G21 | Planned · *provisional* |
| TC-16-G22 | The activity log shows "{name} edited an announcement" *(v1.1)* | integration | Unit | (shared) web/src/features/activity-log/sentence.test.js::TC-06-M3, reports TC-16-G22 | Planned · cross-reference: runs in TC-06-M3's test · NG-2 part held |
| TC-16-G23 | The staff list shows "Edited {date}" after an edit *(v1.1)* | integration (round trip) | Unit | web/src/features/announcements/announcement-view.test.js::TC-16-G23 | Planned |
| TC-16-G24 | Editing the title of an announcement posted more than 90 days ago *(v1.1)* | boundary | Unit | shared/domain/announcementRules.test.js::TC-16-G24 | Planned · NG-3 part held |
| TC-16-G25 | The server re-checks lengths, blank text and the date format on an edit *(v1.1)* | security | API | api/rules-announcements.spec.js::TC-16-G25 | Planned · NG-12 part held |
| TC-16-H1 | "Delete" asks first | usability | UI | ui/announcement-staff-list.spec.js::TC-16-H1 | Planned |
| TC-16-H2 | Cancel deletes nothing | negative | UI | ui/announcement-staff-list.spec.js::TC-16-H2 | Planned |
| TC-16-H3 | After the delete, homeowners no longer see it as a banner, in the list or on the dashboard | happy path | API | api/announcement-queries.spec.js::TC-16-H3 | Planned |
| TC-16-H4 | The activity log records who deleted it and when | integration | API | api/announcement-audit-trigger.spec.js::TC-16-H4 | Planned · *provisional* |
| TC-16-H5 | A deleted announcement stays on record | data integrity | API | api/announcement-edit.spec.js::TC-16-H5 | Planned |
| TC-16-H6 | No client can hard-delete an announcement | security | API | api/rules-announcements.spec.js::TC-16-H6 | Planned |
| TC-16-H7 | Deleted announcements aren't listed for any staff role | ui/ux | API | api/announcement-queries.spec.js::TC-16-H7 | Planned |
| TC-16-H8 | Editing a deleted announcement directly is refused | security | API | api/rules-announcements.spec.js::TC-16-H8 | Planned |
| TC-16-H9 | Deleting twice changes nothing the second time | negative | API | api/announcement-edit.spec.js::TC-16-H9 | Planned |
| TC-16-H10 | A homeowner already signed in loses the deleted banner within seconds, without a reload | integration (copy honesty) | UI | ui/announcement-live.exclusive.spec.js::TC-16-H10 | Planned · *provisional* |
| TC-16-H11 | Clicking outside the delete confirm doesn't delete | usability | UI | ui/announcement-staff-list.spec.js::TC-16-H11 | Planned |
| TC-16-H12 | Deleting the banner a signed-in homeowner sees brings in the next newest one *(v1.1)* | integration | UI | ui/announcement-live.exclusive.spec.js::TC-16-H12 | Planned · *provisional* |
| TC-16-H13 | A homeowner with the Announcements page open when an announcement is deleted *(v1.1)* | ui/ux (copy honesty) | UI | ui/announcement-live.exclusive.spec.js::TC-16-H13 | Planned · NG-10 part held |
| TC-16-H14 | The activity log shows "{name} deleted an announcement" *(v1.1)* | integration | Unit | (shared) web/src/features/activity-log/sentence.test.js::TC-06-M4, reports TC-16-H14 | Planned · cross-reference: runs in TC-06-M4's test · NG-2 part held |
| TC-16-H15 | An open session drops a banner deleted while it was offline, once it reconnects *(v1.1)* | negative | UI | ui/announcement-network.exclusive.spec.js::TC-16-H15 | Planned |
| TC-16-H16 | The server refuses a delete that names the wrong actor, sets its own time or edits at the same time *(v1.1)* | security | API | api/rules-announcements.spec.js::TC-16-H16 | Planned · *provisional* |
| TC-16-J1 | Homeowners see no form and their direct write is refused | security (role) | UI | ui/announcement-roles.spec.js::TC-16-J1 | Planned |
| TC-16-J2 | Board members see every live announcement with no post, edit or delete controls | security (role) | UI | ui/announcement-roles.spec.js::TC-16-J2 | Planned |
| TC-16-J3 | A board member's direct create, edit or delete is refused | security (role) | API | api/rules-announcements.spec.js::TC-16-J3 | Planned |
| TC-16-J4 | Guards can't read announcements | security | API | api/rules-announcements.spec.js::TC-16-J4 | Planned |
| TC-16-J5 | A signed-in person with no household can't read announcements | security | API | api/rules-announcements.spec.js::TC-16-J5 | Planned · *provisional* |
| TC-16-J6 | A member's query that doesn't ask for live only is refused | security | API | api/rules-announcements.spec.js::TC-16-J6 | Planned |
| TC-16-J7 | A member can't read a deleted announcement by id | security | API | api/rules-announcements.spec.js::TC-16-J7 | Planned |
| TC-16-J8 | A signed-out visitor can't read announcements | security | API | (shared) rules-roles.spec.js::TC-02-B50, reports TC-16-J8 | Planned · cross-reference: runs in TC-02-B50's test |
| TC-16-J9 | A member removed from their household loses access | security | API | api/announcement-membership.spec.js::TC-16-J9 | Planned · *provisional* |
| TC-16-J10 | A newly linked member gains access at once | integration | API | api/announcement-membership.spec.js::TC-16-J10 | Planned · *provisional* |
| TC-16-J11 | Staff with no household read every announcement | security (role) | API | api/rules-announcements.spec.js::TC-16-J11 | Planned |
| TC-16-J12 | No client can write `memberOf` | security | API | api/announcement-membership.spec.js::TC-16-J12 | Planned · *provisional* |
| TC-16-J13 | Members linked before `memberOf` existed can read announcements after the release | back-compat | API | api/memberof-backfill.spec.js::TC-16-J13 | Planned · *provisional* |
| TC-16-J14 | The release check finds one `memberOf` document per distinct linked person *(v1.1)* | data integrity | API | api/memberof-backfill.spec.js::TC-16-J14 | Planned · *provisional* |
| TC-16-J15 | A person linked to two households before the release gets one `memberOf` listing both *(v1.1)* | data integrity | API | api/memberof-backfill.spec.js::TC-16-J15 | Planned · *provisional* |
| TC-16-J16 | A member removed while the portal is open gets no raw error from the live banner *(v1.1)* | security | UI | ui/announcement-live.exclusive.spec.js::TC-16-J16 | Planned · *provisional* |
| TC-16-J17 | Signing out stops the live banner *(v1.1)* | security | UI | ui/announcement-live.exclusive.spec.js::TC-16-J17 | Planned · *provisional* |
| TC-16-K1 | Nothing posted yet | boundary (not set) | Unit | web/src/features/announcements/list-state.test.js::TC-16-K1 | Planned |
| TC-16-K2 | The list shows placeholders while loading | usability | Unit | web/src/features/announcements/list-state.test.js::TC-16-K2 | Planned |
| TC-16-K3 | With 25 announcements, "Show more announcements" adds the other 5 below | boundary | UI | ui/announcement-list.exclusive.spec.js::TC-16-K3 | Planned · NG-4 part held |
| TC-16-K4 | A failed list load shows the error with "Try again", never "No announcements yet." | negative | Unit | web/src/features/announcements/list-state.test.js::TC-16-K4 | Planned |
| TC-16-K5 | Exactly 20 announcements *(v1.1)* | boundary | API | api/announcement-queries.spec.js::TC-16-K5 | Planned · NG-4 part held |
| TC-16-K6 | "Try again" loads the list once the connection is back *(v1.1)* | happy path | UI | ui/announcement-network.exclusive.spec.js::TC-16-K6 | Planned |
| TC-16-K7 | After "Show more announcements", keyboard focus isn't thrown to the top *(v1.1)* | usability | UI | ui/announcement-list.exclusive.spec.js::TC-16-K7 | Planned |
| TC-16-K8 | "Show more announcements" failing keeps the first 20 *(v1.1)* | negative | Unit | web/src/features/announcements/list-state.test.js::TC-16-K8 | Planned · NG-4 part held |
| TC-16-L1 | Staff reach the form from the Announcements menu item, on a page, not a modal | navigation | UI | ui/announcement-navigation.spec.js::TC-16-L1 | Planned |
| TC-16-L2 | Homeowners reach the page from the menu | navigation | UI | ui/announcement-navigation.spec.js::TC-16-L2 | Planned |
| TC-16-L3 | A draft survives moving around within the page | navigation | UI | ui/announcement-navigation.spec.js::TC-16-L3 | Planned |
| TC-16-L4 | Leaving for another page with a draft asks first, and "Stay" keeps the text | navigation | UI | ui/announcement-navigation.spec.js::TC-16-L4 | Planned |
| TC-16-L5 | A homeowner can't reach the staff form by address | navigation | UI | ui/announcement-navigation.spec.js::TC-16-L5 | Planned |
| TC-16-L6 | Refreshing the staff page keeps the person there | navigation | UI | ui/announcement-navigation.spec.js::TC-16-L6 | Planned |
| TC-16-L7 | The board opens Announcements from its menu *(v1.1)* | navigation | UI | ui/announcement-navigation.spec.js::TC-16-L7 | Planned |
| TC-16-L8 | "Leave" discards the draft and opens the other page *(v1.1)* | navigation | UI | ui/announcement-navigation.spec.js::TC-16-L8 | Planned |
| TC-16-L9 | Closing the tab with a draft brings the browser's own leave prompt *(v1.1)* | navigation | UI | ui/announcement-navigation.spec.js::TC-16-L9 | Planned |
| TC-16-L10 | No leave warning with an empty form or right after a post *(v1.1)* | navigation | Unit | web/src/features/announcements/announcement-form.test.js::TC-16-L10 | Planned |
| TC-16-L11 | Leaving with an unsaved edit open *(v1.1)* | navigation | UI | ui/announcement-navigation.spec.js::TC-16-L11 | Planned · NG-6 part held |
| TC-16-L12 | Escape on the leave confirm keeps the draft *(v1.1)* | usability | UI | ui/announcement-navigation.spec.js::TC-16-L12 | Planned |
| TC-16-M1 | Title and message have visible labels | usability | UI | ui/announcement-post-form.spec.js::TC-16-M1 | Planned |
| TC-16-M2 | After a refused post, focus goes to the first field in error | usability | UI | ui/announcement-post-form.spec.js::TC-16-M2 | Planned |
| TC-16-M3 | The banner wraps at 375 px with × reachable | responsive | UI | ui/announcement-phone.exclusive.spec.js::TC-16-M3 | Planned |
| TC-16-M4 | The post form works on a phone | responsive | UI | ui/announcement-phone.exclusive.spec.js::TC-16-M4 | Planned |
| TC-16-M5 | The banner and list meet contrast | usability | UI | ui/announcement-a11y.spec.js::TC-16-M5 | Planned |
| TC-16-M6 | Screens say "Announcement", never "post" or "news" as a noun | ui/ux (consistency) | Unit | web/src/features/announcements/announcement-copy.test.js::TC-16-M6 | Planned |
| TC-16-M7 | When a banner with keyboard focus is removed live, focus isn't lost *(v1.1)* | usability | UI | ui/announcement-live.exclusive.spec.js::TC-16-M7 | Planned |
| TC-16-M8 | The leave confirm is a labelled dialog with focus on "Stay" *(v1.1)* | usability | UI | ui/announcement-navigation.spec.js::TC-16-M8 | Planned |
| TC-16-M9 | The locked title and message say why they are locked *(v1.1)* | usability | UI | ui/announcement-a11y.spec.js::TC-16-M9 | Planned |
| TC-16-N1 | The banner ends with the fixed payment-account footer | security | UI | ui/announcement-banner.exclusive.spec.js::TC-16-N1 | Planned |
| TC-16-N2 | Each post alerts every other admin and treasurer in the bell | integration | API | api/announcement-staff-alert.spec.js::TC-16-N2 | Planned · also reports TC-11-C24 (write half) · *provisional* |
| TC-16-N3 | Every item on the Announcements page ends with the footer *(v1.1)* | security | Unit | web/src/features/announcements/announcement-view.test.js::TC-16-N3 | Planned |
| TC-16-N4 | The dashboard card shows the footer *(v1.1)* | security | UI | (shared) ui/dashboard-announcements.exclusive.spec.js::TC-15-E8, reports TC-16-N4 | Planned · cross-reference: runs in TC-15-E8's test |
| TC-16-N5 | The important pop-up shows the footer *(v1.1)* | security | UI | ui/announcement-banner.exclusive.spec.js::TC-16-N5 | Planned |
| TC-16-N6 | The footer isn't stored, so no post can remove or bury it *(v1.1)* | security | UI | ui/announcement-banner.exclusive.spec.js::TC-16-N6 | Planned |
| TC-16-N7 | The footer wraps at 375 px and keeps × reachable *(v1.1)* | responsive | UI | ui/announcement-phone.exclusive.spec.js::TC-16-N7 | Planned |
| TC-16-N8 | The footer names the payment screen exactly as the dues screen labels it *(v1.1)* | ui/ux (consistency) | Unit | web/src/features/announcements/announcement-copy.test.js::TC-16-N8 | Planned |
| TC-16-N9 | The poster's own bell shows nothing for their post *(v1.1)* | negative | API | api/announcement-staff-alert.spec.js::TC-16-N9 | Planned · also reports TC-11-C25 · *provisional* |
| TC-16-N10 | No homeowner, board member or guard gets a notification for a post *(v1.1)* | security | API | api/announcement-staff-alert.exclusive.spec.js::TC-16-N10 | Planned · also reports TC-11-B11, C26 · `exclusive` · *provisional* |
| TC-16-N11 | When the treasurer posts, the admins and the other treasurers are alerted *(v1.1)* | integration | API | api/announcement-staff-alert.spec.js::TC-16-N11 | Planned · also reports TC-11-C25 · *provisional* |
| TC-16-N12 | A replayed trigger doesn't send the alert twice *(v1.1)* | data integrity | API | api/announcement-staff-alert.spec.js::TC-16-N12 | Planned · also reports TC-11-H7 · *provisional* |
| TC-16-N13 | Tapping the staff alert opens Announcements *(v1.1)* | navigation | UI | (shared) shared/domain/notificationRoutes.test.js::TC-11-E12, reports TC-16-N13 | Planned · cross-reference: runs in TC-11-E12's test |
| TC-16-N14 | A title with markup appears as literal text in the staff alert *(v1.1)* | security | UI | (shared) bell-panel.spec.js::TC-11-C28, reports TC-16-N14 | Planned · cross-reference: runs in TC-11-C28's test |
| TC-16-N15 | An edit sends no staff alert *(v1.1)* | security | API | api/announcement-staff-alert.spec.js::TC-16-N15 | Planned · also reports TC-11-C29 · NG-9 part held |
| TC-16-P1 | The dashboard card shows the new announcement | integration | API | api/announcement-queries.spec.js::TC-16-P1 | Planned |
| TC-16-P2 | The banner and pop-up share one live listener per session | data integrity (cost) | Unit | web/src/features/announcements/announcement-feed.test.js::TC-16-P2 | Planned · *provisional* |
| TC-16-P3 | A retried audit trigger writes one entry | data integrity | API | api/announcement-audit-trigger.spec.js::TC-16-P3 | Planned · also reports TC-06-M7 · *provisional* |
| TC-16-P4 | The live listener adds reads only when an announcement changes *(v1.1)* | data integrity (cost) | API | api/announcement-listener-cost.spec.js::TC-16-P4 | Planned · *provisional* |
| TC-16-X1 | 20 minutes trying to read announcements you shouldn't | exploratory | Manual | Manual: exploratory charter::TC-16-X1 | Planned |
| TC-16-X2 | 15 minutes breaking the post form | exploratory | Manual | Manual: exploratory charter::TC-16-X2 | Planned |
| TC-16-X3 | 15 minutes trying to slip a payment-account change past the controls *(v1.1)* | exploratory | Manual | Manual: exploratory charter::TC-16-X3 | Planned |

## TC-17 Important announcement on sign-in (REQ-017): planned for the real app

Triaged by QE on 2026-12-07 from [TC-17 v1.1](TC-17-important-announcement-on-sign-in-v1.md) (owner-approved 2026-12-07), against REQ-017 r7, REQ-016 r6 and SA-001 r3 (Final). Like the TC-01 to TC-04 rows, these target the **real app** (Firebase Auth, Firestore and Functions on the Emulator Suite), which doesn't exist yet. Nothing is automated. Each row is:

- **Planned**;
- **Planned · NG-n part held**: one named part waits on a new BA gap, and the rest of the row is automated now;
- or **Planned · one test with TC-xx**: a sibling plan's test proves the same scenario and reports both ids, so no second test is written.

No row is Blocked. *provisional* marks a row that rests on a REQ-017 design detail SA-001 Final doesn't carry yet (`householdReads`, the counting trigger, `memberOf`, the `count()` queries, the `reads` membership check). Date rows run with a seeded Manila date in Asia/Manila and UTC, never today's real date.

Reasons, the Unit list for Dev, the locator contract, the spec list, the automation order and the findings are in TC-17's **QE triage** section. Unit files are Dev's, under `shared/domain/`, `web/src/app/` and `web/src/features/announcements/` (paths anticipated from SA-001 §9). API specs live in `tests/specs/api/` and UI specs in `tests/specs/ui/`.

| Layer | Cases | P1 | Share of automated | Blocked | NG part held | *provisional* |
|---|---|---|---|---|---|---|
| Unit | 26 | 12 | 25% | 0 | 1 | 0 |
| API | 35 (6 `exclusive`) | 22 | 33% | 0 | 1 | 11 |
| UI | 43 (6 `mobile`) | 14 | 41% | 0 | 3 | 0 |
| Journey | 1 | 1 | 1% | 0 | 0 | 0 |
| Manual | 4 | 0 | — | 0 | 0 | 0 |
| **Total** | **109** | **49** | | **0** | **5** | **11** |

All 109 rows are runnable once the app exists. Four of them run in a sibling's test (D7, D10, L8, J7), so TC-17 adds 101 new tests. The 7 retired cases (D11, K9, L2, L3, L4, L5, L7) have no rows. **The UI share is high** because the feature is a modal on entry. TC-17 finding 9 names the three cases that could move down.

**Gaps:** none. Every live case has one layer and a named test or manual run.

**Overlaps:**

- **With TC-16:**
  - TC-17-D7 and TC-17-D10 ≡ TC-16-F16: one test, TC-16-F16's, reports all three (proposed at Unit; D7 and D10 follow TC-16's layer).
  - TC-17-L8 ≡ TC-16-G20: one API test, TC-16's, reports both.
  - C5's banner sentence is TC-16-F9 and F15's, so C5 asserts the pop-up side only.
  - TC-17 NG-1 = TC-16 NG-8 (L9 and G19 are different cases).
- **With TC-04:** TC-17-J7 runs in TC-04-P15's test (`join-deep-link.spec.js`), which reports both. TC-17 cites "TC-04-P16" for this; the right id is P15 (TC-17 finding 1).
- **With TC-05 (not yet triaged):** TC-17-J10's test also reports TC-05-P10, whose "notice first" is J10's first step.
- **With TC-15:** TC-17-J8's test also reports TC-15-J5's "first tap works after 'Got it'" half. The order half of TC-15-J5 is TC-17's (J1, J9).
- **With the mock-up row NAV-05:** NAV-05 is the mock-up's version of A1, A4, B1 and B3. Its `seenBy` array is not the design (F11). It stays Automated on the mock-up and is retired only when `SMK-owner-important-popup`, A1, A4 and B3 run in CI against the real app. NAV-06's "Escape closes a modal" has this dialog as its exception (A5).
- **Inside TC-17:** C4 (several items) and K5 (long message) each run only their own input (TC-17 finding 7).

**Smoke additions** (new rows, not TC-17 cases). They replace the plan's item 1, which pressed "Got it" (a write that uses up the fixture; TC-17 finding 2).

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| SMK-owner-important-popup | A never-acknowledging fixture homeowner sees "Important announcement" with "Got it" visible and enabled ("Got it" deliberately not pressed) | happy | UI | smoke.spec.js::SMK-owner-important-popup | Planned |
| SMK-admin-seen-by | Staff open the fixture announcement: pill "Pop-up on sign-in" and a "Seen by {n} of {n} linked households ({n} in total)" line | happy | UI | smoke.spec.js::SMK-admin-seen-by | Planned |
| SMK-board-seen-by | The board sees the same pill and line, read-only | happy | UI | smoke.spec.js::SMK-board-seen-by | Planned |

**Cases**

| Scenario id | Scenario | Type | Layer | Test file::test name | Status |
|---|---|---|---|---|---|
| TC-17-A1 | An unread important announcement pops up before the dashboard | happy | UI | important-popup.spec.js::TC-17-A1 | Planned |
| TC-17-A2 | The pop-up greets the person by first name | usability | Unit | web/src/features/announcements/important-popup.test.js::TC-17-A2 | Planned |
| TC-17-A3 | Each item shows its Manila posted date, title and full message | happy | Unit | web/src/features/announcements/important-popup.test.js::TC-17-A3 | Planned |
| TC-17-A4 | Only "Got it" closes it | negative | UI | important-popup.spec.js::TC-17-A4 | Planned |
| TC-17-A5 | Escape doesn't close it | negative | UI | important-popup.spec.js::TC-17-A5 | Planned |
| TC-17-A6 | Clicking or tapping outside doesn't close it | negative | UI | important-popup.spec.js::TC-17-A6 | Planned (desktop and `mobile`) |
| TC-17-A7 | After "Got it", focus goes to the dashboard's main heading | usability | UI | important-popup.spec.js::TC-17-A7 | Planned |
| TC-17-A8 | The important announcement is listed with the "Important" label | integration | UI | important-popup.spec.js::TC-17-A8 | Planned |
| TC-17-A9 | After "Got it" on another page, focus goes to that page's main heading | usability | UI | important-popup.spec.js::TC-17-A9 | Planned |
| TC-17-A10 | Each item in a several-item pop-up ends with the payment-account footer | integration | Unit | web/src/features/announcements/important-popup.test.js::TC-17-A10 | Planned · NG-5 part held |
| TC-17-B1 | After "Got it" on one device, another device doesn't show it | happy | API | announcement-ack.spec.js::TC-17-B1 | Planned |
| TC-17-B2 | Another member of the same household still sees it | happy | API | announcement-selection.spec.js::TC-17-B2 | Planned |
| TC-17-B3 | Reload, new tab or sign out and in on the same device shows no pop-up | happy | UI | important-popup.spec.js::TC-17-B3 | Planned |
| TC-17-B4 | Leaving without "Got it" writes nothing, so it shows again | negative | Unit | web/src/features/announcements/important-popup-controller.test.js::TC-17-B4 | Planned |
| TC-17-B5 | A person linked after the announcement was posted sees it | integration | API | announcement-selection.spec.js::TC-17-B5 | Planned |
| TC-17-C1 | Two unread important announcements show in one pop-up, newest first | happy | Unit | web/src/features/announcements/important-popup.test.js::TC-17-C1 | Planned |
| TC-17-C2 | One "Got it" acknowledges both, and both counts rise by one | happy | API | announcement-ack.spec.js::TC-17-C2 | Planned |
| TC-17-C3 | With one acknowledged, only the other shows, under the singular title | boundary | Unit | web/src/features/announcements/important-popup.test.js::TC-17-C3 | Planned |
| TC-17-C4 | Three or more scroll inside one pop-up with "Got it" reachable at 375 px | boundary | UI | important-popup-phone.spec.js::TC-17-C4 | Planned (`mobile`) |
| TC-17-C5 | With 11 live and the newest important, the important one pops up | boundary | API | announcement-selection.spec.js::TC-17-C5 | Planned |
| TC-17-C6 | If one of two acknowledgements fails, the pop-up still closes and that one shows next time | negative | Unit | web/src/features/announcements/important-popup-controller.test.js::TC-17-C6 | Planned |
| TC-17-C7 | With exactly 10 live, an important one at the far end still pops up | boundary | API | announcement-selection.spec.js::TC-17-C7 | Planned |
| TC-17-C8 | Eleven unread important announcements all appear, and one "Got it" acknowledges all 11 | boundary | API | announcement-selection.spec.js::TC-17-C8 | Planned |
| TC-17-C9 | Posted 90 days ago with the banner ending today, it still pops up | boundary | API | announcement-selection.spec.js::TC-17-C9 | Planned |
| TC-17-D1 | No pop-up after the banner end date | boundary | Unit | shared/domain/announcementSelection.test.js::TC-17-D1 | Planned |
| TC-17-D2 | On the end date it pops up until 23:59:59 Manila | boundary | Unit | shared/domain/announcementSelection.test.js::TC-17-D2 | Planned |
| TC-17-D3 | The end follows Manila midnight, not UTC | boundary | Unit | shared/domain/announcementSelection.test.js::TC-17-D3 | Planned |
| TC-17-D4 | A deleted important announcement doesn't pop up | negative | API | announcement-selection.spec.js::TC-17-D4 | Planned |
| TC-17-D5 | The edit form doesn't offer the Important tick | negative | Unit | web/src/features/announcements/announcement-form.test.js::TC-17-D5 | Planned |
| TC-17-D6 | A non-important announcement never pops up | negative | Unit | shared/domain/announcementSelection.test.js::TC-17-D6 | Planned |
| TC-17-D7 | An unacknowledged important announcement is the pop-up, never the banner | negative | Unit | shared/domain/announcementSelection.test.js::TC-16-F16 | Planned · one test with TC-16-F16 |
| TC-17-D8 | One posted mid-session pops up no later than the next open | usability | UI | important-popup-live.spec.js::TC-17-D8 | Planned · NG-3 part held |
| TC-17-D9 | Deleted while the pop-up is open, the item leaves within seconds | stale reference | UI | important-popup-live.spec.js::TC-17-D9 | Planned |
| TC-17-D10 | After "Got it", it doesn't appear as the banner either | negative | Unit | shared/domain/announcementSelection.test.js::TC-16-F16 | Planned · one test with TC-16-F16 |
| TC-17-D12 | Deleted while it is the only item, the pop-up closes and the page is usable | stale reference | UI | important-popup-live.spec.js::TC-17-D12 | Planned · NG-4 part held |
| TC-17-D13 | Switching to "My household" after a deletion doesn't pop it up | stale reference | UI | important-popup-live.spec.js::TC-17-D13 | Planned |
| TC-17-D14 | An edit made at count 0 shows in an open pop-up within seconds | integration | UI | important-popup-live.spec.js::TC-17-D14 | Planned |
| TC-17-E1 | Staff see "Seen by 120 of 340 linked households (623 in total)" | happy | API | announcement-seen-totals.exclusive.spec.js::TC-17-E1 | Planned · *provisional* |
| TC-17-E2 | Two members pressing "Got it" at the same moment count once | concurrency | API | announcement-seen-count.spec.js::TC-17-E2 | Planned · *provisional* |
| TC-17-E3 | Pressing "Got it" twice gives one `ackAt` and one count | concurrency | API | announcement-ack.spec.js::TC-17-E3 | Planned |
| TC-17-E4 | A household that saw it and then unlinked stays counted | integration | API | announcement-seen-totals.exclusive.spec.js::TC-17-E4 | Planned |
| TC-17-E5 | A staff member with no household isn't counted | negative | API | announcement-seen-count.spec.js::TC-17-E5 | Planned · *provisional* |
| TC-17-E6 | A trigger delivered twice counts once | data integrity | API | announcement-seen-count.spec.js::TC-17-E6 | Planned · *provisional* |
| TC-17-E7 | A linked but deactivated household is in neither figure | boundary | API | announcement-seen-totals.exclusive.spec.js::TC-17-E7 | Planned |
| TC-17-E8 | Before anyone presses "Got it", the line reads "Seen by 0 of …" | boundary | Unit | web/src/features/announcements/seen-by.test.js::TC-17-E8 | Planned |
| TC-17-E9 | The count may exceed the linked figure and is shown as is | boundary | Unit | web/src/features/announcements/seen-by.test.js::TC-17-E9 | Planned |
| TC-17-E10 | The board sees the "Pop-up on sign-in" pill, as text | usability | UI | announcement-seen-by.spec.js::TC-17-E10 | Planned |
| TC-17-E11 | Staff copy says "Seen by", never "notified" | usability | Unit | web/src/features/announcements/seen-by.test.js::TC-17-E11 | Planned |
| TC-17-E12 | The count is current when staff open the announcement again | integration | UI | announcement-seen-by.spec.js::TC-17-E12 | Planned |
| TC-17-E13 | When the linked total can't load, staff see the count with "Couldn't load the linked total" | negative | Unit | web/src/features/announcements/seen-by.test.js::TC-17-E13 | Planned |
| TC-17-E14 | The treasurer and board see the count line | security | UI | announcement-seen-by.spec.js::TC-17-E14 | Planned |
| TC-17-E15 | The linked total costs two `count()` reads, with no stored counter | data integrity | API | announcement-seen-totals.exclusive.spec.js::TC-17-E15 | Planned · *provisional* |
| TC-17-E16 | An unlinked deactivated household isn't in the total | boundary | API | announcement-seen-totals.exclusive.spec.js::TC-17-E16 | Planned |
| TC-17-E17 | A reactivated household returns to the total on the next open | integration | API | announcement-seen-totals.exclusive.spec.js::TC-17-E17 | Planned |
| TC-17-E18 | "Try again" loads the totals, or keeps the failure line with no false zero | negative | Unit | web/src/features/announcements/seen-by.test.js::TC-17-E18 | Planned |
| TC-17-F1 | Homeowners see no count on any screen | security | UI | important-popup.spec.js::TC-17-F1 | Planned |
| TC-17-F2 | A homeowner can't read other people's read records | security | API | rules-announcement-reads.spec.js::TC-17-F2 | Planned |
| TC-17-F3 | Staff can't get or list individual read records | security | API | rules-announcement-reads.spec.js::TC-17-F3 | Planned |
| TC-17-F4 | No client can read `householdReads` | security | API | rules-announcement-reads.spec.js::TC-17-F4 | Planned · *provisional* |
| TC-17-F5 | No client can write `householdReads` or `seenHouseholdCount` | security | API | rules-announcement-reads.spec.js::TC-17-F5 | Planned · *provisional* |
| TC-17-F6 | An acknowledgement can't be changed or deleted once set | security | API | rules-announcement-reads.spec.js::TC-17-F6 | Planned |
| TC-17-F7 | "Got it" writes only `ackAt`, and `ackAt` and `dismissedAt` stay independent | integration | API | announcement-ack.spec.js::TC-17-F7 | Planned |
| TC-17-F8 | `ackAt` must be the server time, and no other key is accepted | security | API | rules-announcement-reads.spec.js::TC-17-F8 | Planned |
| TC-17-F9 | A person can't create a read record for someone else | security | API | rules-announcement-reads.spec.js::TC-17-F9 | Planned |
| TC-17-F10 | A signed-in person with no household can't create a read record | security | API | rules-announcement-reads.spec.js::TC-17-F10 | Planned · *provisional* |
| TC-17-F11 | The member-readable announcement carries only the aggregate count | security | API | rules-announcement-reads.spec.js::TC-17-F11 | Planned |
| TC-17-F12 | A guard can't create a read record | security | API | rules-announcement-reads.spec.js::TC-17-F12 | Planned · *provisional* |
| TC-17-F13 | Staff with no household may create their own read record | security | API | rules-announcement-reads.spec.js::TC-17-F13 | Planned · *provisional* |
| TC-17-F14 | A person just removed from their household can't create a read record | security | API | rules-announcement-reads.spec.js::TC-17-F14 | Planned · *provisional* |
| TC-17-G1 | On a slow connection the pop-up closes at once | usability | Unit | web/src/features/announcements/important-popup-controller.test.js::TC-17-G1 | Planned |
| TC-17-G2 | A "Got it" still queued when the tab closes shows the pop-up again | negative | UI | important-popup-network.spec.js::TC-17-G2 | Planned |
| TC-17-G3 | A queued "Got it" saves when the connection returns with the tab open | integration | UI | important-popup-network.spec.js::TC-17-G3 | Planned |
| TC-17-G4 | A refused "Got it" doesn't trap the homeowner | negative | Unit | web/src/features/announcements/important-popup-controller.test.js::TC-17-G4 | Planned |
| TC-17-H1 | A treasurer in the treasurer view gets no pop-up | negative | Unit | web/src/app/blocking-screens.test.js::TC-17-H1 | Planned |
| TC-17-H2 | Switching to "My household" shows the pop-up if not yet acknowledged | happy | UI | important-popup-roles.spec.js::TC-17-H2 | Planned |
| TC-17-H3 | Staff with no household never see it | negative | Unit | web/src/app/blocking-screens.test.js::TC-17-H3 | Planned |
| TC-17-H4 | Guards never see it in the guard app | negative | UI | important-popup-roles.spec.js::TC-17-H4 | Planned |
| TC-17-J1 | With a privacy re-acknowledgement pending, the notice comes first, then the pop-up | navigation | UI | important-popup-flow.spec.js::TC-17-J1 | Planned |
| TC-17-J2 | Opened from a link to Dues & Payments, the pop-up shows there and he stays there | navigation | UI | important-popup-flow.spec.js::TC-17-J2 | Planned |
| TC-17-J3 | Refreshing with the pop-up open shows it again | navigation | UI | important-popup.spec.js::TC-17-J3 | Planned |
| TC-17-J4 | Back with the pop-up open doesn't get past it | navigation | UI | important-popup-phone.spec.js::TC-17-J4 | Planned (`mobile`) |
| TC-17-J5 | Opening any homeowner page by address doesn't bypass the pop-up | navigation | UI | important-popup-flow.spec.js::TC-17-J5 | Planned |
| TC-17-J6 | A signed-in person with no household never gets the pop-up | negative | Unit | web/src/app/blocking-screens.test.js::TC-17-J6 | Planned |
| TC-17-J7 | After redeeming an invite, the pop-up shows after the confirmation and before the dashboard | navigation | UI | join-deep-link.spec.js::TC-04-P15 | Planned · one test with TC-04-P15 |
| TC-17-J8 | After "Got it", the dashboard's first tap works | integration | UI | important-popup.spec.js::TC-17-J8 | Planned (also reports TC-15-J5's first-tap half) |
| TC-17-J9 | First sign-in with an invite code: notice, "You're joining", pop-up, dashboard | navigation | UI | important-popup-flow.spec.js::TC-17-J9 | Planned |
| TC-17-J10 | The pop-up never shows while the privacy notice is pending | negative | UI | important-popup-flow.spec.js::TC-17-J10 | Planned (also reports TC-05-P10) |
| TC-17-J11 | "I don't agree" signs the person out without showing the pop-up | negative | UI | important-popup-flow.spec.js::TC-17-J11 | Planned |
| TC-17-J12 | The name page comes before the notice and the pop-up | navigation | Unit | web/src/app/blocking-screens.test.js::TC-17-J12 | Planned |
| TC-17-J13 | A deep link opened while signed out is kept through the notice, and the pop-up shows there | navigation | UI | important-popup-flow.spec.js::TC-17-J13 | Planned |
| TC-17-J14 | After "Got it", moving between homeowner pages shows no pop-up | navigation | UI | important-popup.spec.js::TC-17-J14 | Planned |
| TC-17-K1 | The pop-up is a real modal dialog labelled by its heading | usability | UI | important-popup-a11y.spec.js::TC-17-K1 | Planned |
| TC-17-K2 | Focus moves to the heading and Tab stays inside | usability | UI | important-popup-a11y.spec.js::TC-17-K2 | Planned |
| TC-17-K3 | The message is read out by NVDA and VoiceOver | usability | Manual | Manual: screen-reader pass on staging::TC-17-K3 | Planned |
| TC-17-K4 | At 375 px, "Got it" is visible without scrolling for a 599-character message with the footer | usability | UI | important-popup-phone.spec.js::TC-17-K4 | Planned (`mobile`) · NG-5 part held |
| TC-17-K5 | A long message scrolls inside the dialog with "Got it" fixed | usability | UI | important-popup-phone.spec.js::TC-17-K5 | Planned (`mobile`) |
| TC-17-K6 | Text is at least 16 px on phones and "Got it" at least 44 px | usability | UI | important-popup-phone.spec.js::TC-17-K6 | Planned (`mobile`) |
| TC-17-K7 | Contrast meets 4.5:1 in both brands | usability | UI | important-popup-a11y.spec.js::TC-17-K7 | Planned |
| TC-17-K8 | Nothing shifts under the pop-up when it closes | usability | UI | important-popup-a11y.spec.js::TC-17-K8 | Planned |
| TC-17-K10 | The same words everywhere | usability | Unit | web/src/features/announcements/announcement-copy.test.js::TC-17-K10 | Planned |
| TC-17-K11 | "Try again" on the count-failure line is a usable button | usability | UI | announcement-seen-by.spec.js::TC-17-K11 | Planned |
| TC-17-K12 | The "Important" list label is text, not colour alone | usability | UI | important-popup-a11y.spec.js::TC-17-K12 | Planned |
| TC-17-L1 | After a real "Got it" from the pop-up, staff find the title and message locked | negative | Journey | important-ack-lock.journey.spec.js::TC-17-L1 | Planned |
| TC-17-L6 | Extending the banner date doesn't pop it up again for people who pressed "Got it" | integration | API | announcement-selection.spec.js::TC-17-L6 | Planned |
| TC-17-L8 | "Got it" pressed only by staff with no household doesn't lock the text | boundary | API | TC-16's edit-lock spec::TC-16-G20 | Planned · one test with TC-16-G20 |
| TC-17-L9 | An edit between "Got it" and the count update leaves the stored text and the reported outcome in agreement | concurrency | API | announcement-seen-count.spec.js::TC-17-L9 | Planned · NG-1 part held |
| TC-17-X1 | 20 minutes trying to get past the pop-up without "Got it" | exploratory | Manual | Manual: exploratory charter::TC-17-X1 | Planned |
| TC-17-X2 | 15 minutes trying to skew the seen-by count | exploratory | Manual | Manual: exploratory charter::TC-17-X2 | Planned |
| TC-17-X3 | 15 minutes on the order of blocking screens | exploratory | Manual | Manual: exploratory charter::TC-17-X3 | Planned |

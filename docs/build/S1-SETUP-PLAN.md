# S1 setup and build plan: REQ-001 to REQ-004 on Firebase

| | |
|---|---|
| **Status** | **APPROVED — FINAL (r4).** The owner approved r3 as final on 2026-12-13, verbatim: "APPROVED — FINAL, merge (Recommended)" (question: "S1 setup plan r3: approve it as final (recorded as "APPROVED — FINAL") and merge it into main and push?"). N1 decided the same day: "(a) Accept (Recommended)" (question: "S1 saves board notices for role changes before S2's notifications screen exists. Accept that?"). Owner decisions D1 to D23 were recorded earlier on 2026-12-13, verbatim "Accept all (Recommended)"; D22: the admin office reads household audit records (REQ-006 decision 2). Sol Arch reviewed r0 (approve with fixes; 29 findings and rulings R1–R7 applied in r1) and r2 (approve with fixes; 15 findings applied in r3). r4 records the approvals and the lesson numbers only. Plan only: no code, rules, functions, CI, Firebase config or `package.json` change has been made. |
| **Owner** | Dev |
| **Reviewer** | Sol Arch (design and standards), then the owner |
| **Date** | 2026-12-13 (r0, r1 and r2) |
| **Baseline** | `main` at `b2eb557` |
| **Scope** | Sprint 1 only. The owner lifted the development hold for "S1 only": REQ-001 sign-in, REQ-002 roles, REQ-003 household directory, REQ-004 invite and link. S2 and S3 stay held. R2 to R4 stay paused. This plan schedules nothing from them. Where an S1 case depends on an S2 or S3 screen, the plan lists the case as **waiting** rather than building that screen. |
| **Design inputs** | SA-001 r6 (Final), ADR-001 to ADR-005 (Final), `CODING-STANDARDS.md`, `LEARNINGS.md` (L-001 to L-013), `REVIEW-sizing-reuse.md` (Final) |
| **Test inputs** | TC-01 v1.3, TC-02 v1.1, TC-03 v1.1, TC-04 v1.1, all owner-approved and QE-triaged; `COVERAGE-MAP.md` sections TC-01 to TC-04 |
| **Standing practices applied** | The owner's 2026-11-30 practices: each scenario tested once, at the lowest layer; logic in plain functions with "today" passed in; mutation check at 85% or more; date tests in two time zones; CI gates. Also `TECH-DEBT-REGISTER.md` TD-001 to TD-007. |

---

## 0. Summary

S1 turns four mock-up screens into the first real slice of the portal. It covers sign-in, roles checked on the server, the household directory with CSV import, and invite codes that link a person to a lot. It runs on Firebase as SA-001 designs it.

The plan has three parts:

1. **Foundation, built once (about 3 to 4.5 days).** This is a Vite project and build (the shell port itself is REQ-002's), plain domain modules in `shared/domain/`, Cloud Functions, `firestore.rules` and `storage.rules`, and the Emulator Suite. It also includes a unit runner (Vitest), a mutation tester (Stryker), and a CI design. That design blocks every deploy on a failing test, skips docs-only pushes, and fails on an empty test folder or a test file that won't load.
2. **The four requirements, in dependency order:** 001, then 002, then 003, then 004 Step 1. Each step names the TC case ids it must pass, at the layer QE assigned.
3. **REQ-004 Step 2 (email invitations) is not scheduled.** It waits for the owner to choose the email provider (ADR-002).

**Size:** about **21.25 to 30.25 build days** for S1 without Step 2 (r2: 20.25 to 29.0 at r1, plus 1.0 to 1.25 for the owner-accepted Q9 to Q14 answers; section 7.2 note). Step 2 adds about 1.75 to 2.5 days (up to 3 if bounce handling is not inside REVIEW §5's figure) once the provider is chosen. The release plan says 16 to 22.25. The gap is mainly the foundation work, which SA-001 §12 counts as area A on top of the REQs, plus REQ-004 r5/r6 additions that the release plan never sized (Sol Arch sized them at 2 to 2.75 days in the r1 review). Section 7.2 has the breakdown.

**Before code starts,** there are seven conflicts or missing design items in section 7.4, and the owner decisions are in section 7.5. Two of them stop work, and one no longer does:

- **The Firebase projects and billing (D1 to D4).** Without them nothing deploys. Local emulator work can start before them.
- **SA-001 r7 (Sol Arch).** It must cover the REQ-004 r5/r6 functions before those parts are built (ruling R3; scope in section 7.6).
- **The lot-key answer, decision 2 of REQ-003.** The build no longer waits: the key is built without the phase (owner-accepted Q14). Only **committing real data** waits for the admin office's answer.

---

## 1. Project layout

### 1.1 What is reused from `index.html`

The sizing rule applies (L-006, `REVIEW-sizing-reuse.md` §3). The `index.html` screens count as existing UI. Each piece of work is one of:

- **Port:** move the markup, the `:root` CSS tokens and the copy into `lit-html` templates.
- **Extend:** add the new states and rules to a ported screen.
- **New:** a screen that isn't in `index.html`, sized in full, even when `docs/mockups/req-001-004-access-mockup.html` draws it.
- **Back end:** always sized in full, because the mock-up's handlers write to `localStorage` and trust the browser (L-002).

Line numbers are `index.html` on `main` at `b2eb557`.

| S1 screen or piece | Mock-up source (`index.html`) | Kind | What changes |
|---|---|---|---|
| App shell: top bar, brand, side nav, phone drawer | CSS `:root` and layout, lines 5–353; `headerHTML()` 548; `navHTML()` 561 | **Port** (REQ-002) | Add the viewport meta tag (fixes DEF-001 for the real app, TD-007). Add the `APP_VERSION` footer. Brand comes from config, not a second copy of the file (TD-006). |
| Role router and menus | `NAV` 546; `VIEWS` 968; `render()` 971 | **Port** (REQ-002) | `menuFor({ role, view, routes })` builds the menu from the routes registered in the build. There is no run-time release flag (TC-02 v1.1 finding 1, Sol Arch). |
| Role switch | "Homeowner · Admin · Guard" segment, line 554 | **Port, then Extend** (REQ-002) | The switch now shows only for a person with a staff role **and** a household ("Treasurer · My household"). The "Viewing as {household}" picker is **dropped** (`MOCKUP-REUSE.md` row 26: it lets anyone see any household). |
| UI kit: modal, confirm, toast, pill, table, tabs, chips, empty state | `modal()` 982; `confirmBox()` 989; `toast()` 408; `pill()` 403; `.tbl`, `.tabs`, `.chips`, `.empty` CSS | **Port** (REQ-002) | There is one confirm dialog and one toast system. A dialog that holds input doesn't close on a backdrop click. User text goes through `lit-html` bindings, never `innerHTML` (CS-10). |
| Household directory list, search, status pills | `aHo()` 758–762 | **Port + Extend** (REQ-003, REQ-004) | Add server search and paging of 50 (SA-001 §4.2 indexes), cards below 640 px, link-status pills, filter chips, and Import and Add buttons. |
| Household detail dialog | `ACT.hoDetail` 1383 | **Port + Extend** (REQ-003, REQ-004) | It becomes the edit form with Deactivate and Reactivate, plus People and Invitations. Whether this is the same dialog as TC-04's detail screen 4E is an open question (TC-03 QE finding 6, section 7.4). |
| Sign in, create account, reset, "What's your name?", guard holding page | none (the mock-up has no sign-in, only the demo switch at 554) | **New** (REQ-001) | Mock-up screens 1A–1M. Form CSS `.f`, `.fl` and `.alert` come with the shell. |
| Enter your invite code (also the not-linked page), confirm lot | none | **New** (REQ-001, REQ-004) | Screens 1G = 4B and 4C. |
| No-access page | none | **New** (REQ-002) | Screen 2C. |
| Settings → Staff (read-only list) | none (`aSet()` 865 has no staff card) | **New** (REQ-002) | Screen 2D (Option B for R1). |
| Settings → Invitations card (expiry days) | none | **New** (REQ-004 decision 6) | Waits on SA-001 r7 (section 7.4). |
| Import households: upload, preview, progress, result | none | **New** (REQ-003) | Screens 3B–3D. |
| Add or edit household form | none | **New** (REQ-003) | Screens 3E and 3F (3F not drawn yet). |
| Invite dialogs, print slips, invite many, Change of owner | none | **New** (REQ-004) | Screens 4A–4H. Change of owner waits on SA-001 r7. |
| Dashboards after sign-in | `oDash()` 584–603; `aDash()` 963 | **Placeholder only** | The real homeowner dashboard is REQ-015 (S3), and the staff dashboards are REQ-025 (R2), all held. S1 needs a page to land on (TC-01-A1, A2 greet by first name and show the lot). The S1 page shows the greeting, the lot and nothing else. Its copy needs the BA (section 7.5, D17). |
| Not reused | `load()` 536, `save()` 539, `TODAY` 372, `addDays` 397, every `ACT` and `FORMS` handler (1333, 1416), CDN `<script>` tags 367–370 | **Rebuilt** | L-002 and TD-005. These read or write `localStorage`, hard-code today's date, or load libraries from CDNs at run time. |

`index.html` and `gentri-heights/index.html` stay in the repo unchanged, as the agreed design. The existing Playwright mock-up suite keeps running against them (section 3.5).

### 1.2 Logic in plain functions

Every rule that decides something is a plain function, as `CODING-STANDARDS.md` CS-1 and the owner's practices require. Inputs go in and a result comes out. The function reads no DOM, Firestore, Auth or clock. "Today" or "now" is an argument.

Some examples, all taken from the QE unit lists:

- `classifyRows(rows, existingLots)`: the existing lots are passed in.
- `checkOrder({ caller, invite, household, attempts, now })`.
- `expiresAtFor(createdAt, channel, settings)`.
- `linkStatusFor({ members, invites, mails, now })`.
- `resolveLanding({ … })`.
- `menuFor({ role, view, routes })`.

Code that touches Firebase is thin: ports, callable handlers and page controllers. It calls these functions and gets data or a clock injected.

**How this is enforced rather than hoped for:**

| Check | Where | Fails when |
|---|---|---|
| ESLint `no-restricted-imports` | `shared/domain/**` | The file imports `firebase/*`, `firebase-admin`, `firebase-functions` or anything under `web/` |
| ESLint `no-restricted-globals` | `shared/domain/**` | The file uses `window`, `document` or `localStorage` |
| ESLint `no-restricted-syntax` (clock and randomness) | `shared/**`, `web/src/**`, `functions/src/**`, `scripts/**`, except `web/src/data/clock.js` and `functions/src/lib/now.js` | The file matches any of the selectors `NewExpression[callee.name='Date'][arguments.length=0]`, `CallExpression[callee.name='Date']`, `MemberExpression[object.name='Date'][property.name='now']`, `MemberExpression[object.name='performance'][property.name='now']`, or uses `Math.random`. The clock comes from `functions/src/lib/now.js` and the web `clock` port (`web/src/data/clock.js`), both injected. |
| Vitest unit environment | `vitest.config.js` | The unit environment is `node`. A unit test that needs `jsdom` is a design finding: the logic belongs in a plain module. |
| Coverage-map rule | QE | If a module from QE's unit list ends up in a page or handler, its cases move up a layer. That is a design defect raised with Sol Arch, not a test choice (TC-03 triage: about 100 cases depend on this). |

**Randomness (invite codes).** Invite codes come from `crypto.randomInt` / `randomBytes` in the function, injected into `shared/domain/inviteCode.js` as a random port. `Math.random` is banned by lint (row above). The HMAC key is never rotated without re-issuing every unused code (L-005). SA-001 r7 states it (section 7.6).

### 1.3 Proposed folder tree

The tree follows SA-001 §3 and §9. Paths match those QE already wrote into the unit lists. A `*` marks a file waiting on SA-001 r7.

```
HOA_APP/
├─ index.html, gentri-heights/          mock-ups: unchanged, reference only, excluded from SonarQube
├─ web/                                 the real app (Vite)
│  ├─ index.html                        Vite entry: viewport meta, lang, no CDN scripts
│  ├─ vite.config.js
│  ├─ public/                           PWA manifest, icons
│  └─ src/
│     ├─ main.js                        boot, auth listener, router start
│     ├─ app/                           router.js, routes.js (the route registry), landing.js,
│     │                                 menu.js, view-switch.js, route-access.js,
│     │                                 access-messages.js, shell-state.js,
│     │                                 membership-listener.js*, version.js (APP_VERSION)
│     ├─ config/                        firebase-config.js (reads import.meta.env), branding.js,
│     │                                 emulator.js (named host and port constants, CS S1313)
│     ├─ data/                          firebase.js (initialise; connect emulators only in an
│     │                                 emulator build), ports: auth, users, households, invites,
│     │                                 staff; clock.js (the web clock port); callables.js
│     │                                 (15-second give-up wrapper)
│     ├─ ui/                            shell.js, modal.js, confirm.js, toast.js, pill.js,
│     │                                 table.js, styles/tokens.css (ported :root), layout.css
│     └─ features/
│        ├─ auth/                       pages for 1A–1M; auth-messages.js, validate.js,
│        │                              auth-controller.js, greeting.js, person-name.js,
│        │                              in-app-browser.js, copy.js (one copy module)
│        ├─ roles/                      no-access page, Settings → Staff, view switch UI
│        ├─ households/                 directory, import page, household dialog,
│        │                              import-controller.js, household-dialog-controller.js
│        ├─ invites/                    join (code + confirm), invite dialogs, slips,
│        │                              invite-messages.js, join-controller.js, staff-actions.js,
│        │                              staff-forms.js, bulk-summary.js, slip-pdf.js
│        ├─ settings/                   invitations-card.js*
│        └─ dashboard/                  S1 landing placeholders (section 1.1)
├─ shared/
│  └─ domain/                           pure, imported by web and functions
│     dates.js, money.js, roles.js, householdCsv.js, householdFields.js, lotKey.js,
│     householdPreview.js, rejectedRowsCsv.js, householdSearch.js, householdMessages.js,
│     inviteCode.js (random port injected), inviteAttempts.js, inviteCheckOrder.js,
│     inviteExpiry.js, linkStatus.js, relations.js   (+ *.test.js beside each)
├─ functions/                           Cloud Functions 2nd gen, Node.js LTS; NOT a workspace
│  │                                    member: own package.json + package-lock.json (1.4)
│  ├─ lib/index.js                      esbuild bundle (gitignored); package.json main points here
│  └─ src/
│     ├─ index.js                       exports only
│     ├─ <area>/<callable>/handler.js   wiring: auth context, transaction, port calls (3.8)
│     ├─ <area>/<callable>/logic/*.js   plain logic, unit-tested
│     ├─ lib/                           now.js (injectable clock), log.js (ids and codes, no
│     │                                 PII, CS-14), errors.js, firestore-port.js, region.js
│     ├─ audit/                         writeAudit() (the one audit helper, REQ-006 shape)
│     ├─ roles/                         setRole (callable, used by the script)
│     ├─ households/                    previewHouseholdImport, commitHouseholdImport,
│     │                                 createHousehold, updateHousehold, setHouseholdActive
│     ├─ invites/                       createInvites, checkInvite, redeemInvite, removeMember,
│     │                                 cancelInvite, changeOwner*, setInviteExpiry*
│     ├─ mail/                          Step 2 only (not scheduled): queue sender, invite-email.js
│     └─ jobs/                          daily clean-up: importRuns older than 30 days,
│                                       inviteAttempts windows
├─ scripts/
│  ├─ serve.mjs, work-status.mjs        existing
│  ├─ set-role/                         set-role.js (runSetRole(args, deps)), cli.js
│  ├─ check-test-folders.mjs            CI: fail on an empty test folder (section 4.3)
│  ├─ run-in-tz.mjs                     run a command with TZ set (section 3.6)
│  └─ check-bundle.mjs                  CI: a deploy bundle must hold no emulator host
├─ tests/                               QE-owned (except tests/unit/)
│  ├─ unit/                             repo-wide source checks (TC-02-H9; TC-06-B6 later)
│  ├─ specs/ui/                         existing mock-up specs + new real-app specs
│  ├─ specs/api/                        emulator: rules, callables, concurrency
│  ├─ specs/staging/                    read-only or disposable checks on hoa-portal-staging
│  ├─ pages/, components/, fixtures/, support/, data/   existing structure, extended
├─ firebase.json, .firebaserc, firestore.rules, firestore.indexes.json, storage.rules
├─ vitest.config.js, stryker.config.mjs, eslint.config.js, .prettierrc, .nvmrc
├─ sonar-project.properties             TD-003
├─ .env.example                         names only (section 2.5)
└─ docs/deploys/DEPLOY-LOG.md           every rules and functions deploy (WORKFLOW "Not in place yet" item 7)
```

Unit tests sit next to the code (`*.test.js`) under `shared/domain/`, `web/src/`, `functions/src/` and `scripts/set-role/`, plus repo-wide source checks in `tests/unit/`. Dev owns them. Everything else under `tests/` is QE's. Dev adds the rules tests for every `firestore.rules` change, in QE's planned files (section 3.4).

### 1.4 A packaging trap to settle first

`firebase deploy --only functions` uploads only the `functions/` folder. An `import` from `../shared/domain` works on the emulator, because it reads from disk, but fails after deploy. Three ways out:

- **(a)** Bundle each function with esbuild in a `predeploy` step. That adds one dev dependency, pinned.
- **(b)** Copy `shared/domain` into `functions/src/_shared/` in a `predeploy` step, and gitignore the copy.
- **(c)** Publish `shared` as a local package. This is fragile, because Cloud Build can't resolve `file:` dependencies that sit outside the upload.

**Decided (Sol Arch, ruling R2): (a).**

- `functions/` is not an npm workspace member. It keeps its own `package.json` and `package-lock.json` with exact versions (CS-7), because Cloud Build installs from `functions/` alone and a root-only lockfile would let transitive versions float.
- esbuild bundles `functions/src/index.js` into `functions/lib/index.js` (gitignored), `platform: node`, ESM, sourcemaps on. `firebase-functions` and `firebase-admin` are external and stay in `functions/package.json` dependencies. `functions/package.json` `main` points at `lib/index.js`, so the emulator, the API suite and the deploy all run the bundle.
- Local work uses `esbuild --watch` beside the emulator.
- `check-bundle.mjs` also fails if `lib/index.js` contains an unresolved `../shared` import.
- `functions/lib/**` is excluded from Sonar sources, coverage and Stryker.
- `engines.node` in `functions/package.json` and `.nvmrc` name the same major version, taken from the Cloud Functions supported-runtimes page at setup, with the URL cited in the commit.

The root `package.json` may use npm workspaces for `web/` and `shared/` only. Sol Arch recorded the lesson as L-021 in `LEARNINGS.md` (r4; L-014 to L-020 are already claimed by other branches).

---

## 2. Firebase

### 2.1 Projects

The rules come from ADR-005 and L-003: one project per environment, the role in the name, and no `default` alias.

| Environment | Project id (proposed) | Exists today? | Needed for S1? |
|---|---|---|---|
| Local development and all automated tests | `demo-hoa-local` (emulator only; a `demo-` id can't reach real resources). Renamed in r1: the r0 id was one word-swap from `hoa-portal-demo` (L-003). | n/a | **Yes**, from day 1 |
| Emulator stand-in for "production" in the script test | `demo-hoa-test-prod` (TC-02-H8: the `setRole` script must ask for typed confirmation on a `-prod` id) | n/a | Yes |
| Test (WORKFLOW stage 7, QE acceptance) | `hoa-portal-staging` (ADR-005) | **No**: the owner creates it, or lets Dev create it (D1) | **Yes**, before the first deploy |
| Demo (WORKFLOW stage 10) | **Undecided** (D2). Option 1, supported by Sol Arch (R5): its own project `hoa-portal-demo`, because staging auto-deploys on merge and a Demo there would change under the client. ADR-005 is Final, so Sol Arch writes ADR-006 (Demo environment), which supersedes ADR-005 in part and links it; SA-001 §10's environment table changes in r7. Option 2: demo = staging. | No | Yes, before S1's batch goes to Demo |
| Production | `hoa-<client>-prod`, e.g. `hoa-gentri-prod` (ADR-005; SA-001 Q6) | No | **No.** S1 never deploys to production. R1 goes live only after S3, and the owner approves each production deploy. |

`.firebaserc` would list `staging` and `demo` as aliases, plus `prod-<client>` later, with **no `default`**, so a bare `firebase deploy` fails. Every deploy script prints the target project id first. It refuses any id ending in `-prod` unless the production workflow, with its approval, is the caller (L-003).

### 2.2 Services S1 needs

| Service | Why S1 needs it | Plan |
|---|---|---|
| Firebase Authentication | Email and password, Google sign-in (REQ-001); custom claim `role` (ADR-004) | Identity Platform (only if D10 adopts staff 2-step) is an extra upgrade on top of Blaze |
| Cloud Firestore | `users`, `staff`, `households`, `householdContacts`, `lots`, `members`, `memberOf`*, `invites`, `inviteAttempts`, `importRuns`, `auditLog`, `config/settings` | Region `asia-southeast1` (ADR-001). **The location can't be changed after creation.** |
| Cloud Functions (2nd gen) | `setRole`; the five household callables; the invite callables; the daily clean-up job | Needs the **Blaze** plan (SA-001 §6) |
| Cloud Storage | TC-02-B22, B25 and B35 test the `config/` upload rule (payment QR, logo) in S1. No S1 feature uploads anything else. | `storage.rules` is deny by default, with the `config/` path only |
| Cloud Scheduler | The daily clean-up job | Comes with `onSchedule` on Blaze |
| Secret Manager | The invite-code HMAC key (L-005). The email provider key comes with Step 2. | Section 2.5 |
| Firebase Hosting | The built web app | One site per project |
| App Check | **Not in S1.** It belongs to hardening, SA-001 §12 phase 6. TC-01-R6 and R7 wait for it. | — |

### 2.3 Local emulators and `firebase.json`

**Emulators:** Auth, Firestore, Functions, Storage and Hosting. Pub/Sub is added only if QE wants the scheduled job triggered through the emulator. Otherwise the job's logic is unit-tested and its handler is called directly with an injected `now`.

Each port is a named constant in one place: `web/src/config/emulator.js` and `firebase.json`. That follows the CS rule for SonarQube S1313 (no hard-coded IP).

| Emulator | Port (proposed, the Firebase defaults) | Notes |
|---|---|---|
| Auth | 9099 | The emulator copies none of the console settings (REQ-001 Data). TC-01-R9 is QE's seed step that switches on enumeration protection. The password policy and authorised domains are checked on staging (TC-01-R1 to R5, Manual console). |
| Firestore | 8080 | Rules coverage is read from `/emulator/v1/projects/<id>:ruleCoverage.html` and kept as a CI artefact (TC-02 triage, "For Sol Arch"). |
| Functions | 5001 | Secrets come from `functions/.secret.local` (gitignored), which a script generates for the run. Params come from `functions/.env.demo-hoa-local`. |
| Storage | 9199 | `storage.rules` tests |
| Hosting | 5000 | Serves the **emulator build** of `web/` for the real-app Playwright specs |
| Emulator UI | 4000 | On locally, off in CI |

**Other settings:**

- `singleProjectMode: true` (the Functions emulator serves one project id; see section 3.4 for how specs live with that, and for `demo-hoa-test-prod`).
- Predeploy hooks: lint, build, and the bundle check from section 4.2.
- `firestore.indexes.json` holds the three indexes in SA-001 §4.2. TC-03 v1.1 and TC-04 may add more. Each new index ships with the query that needs it.
- The web app connects to the emulators only when built with `VITE_USE_EMULATORS=true`. The deploy job builds without it, and `scripts/check-bundle.mjs` fails the deploy if the bundle still contains an emulator host.

### 2.4 What the owner must supply

The owner supplies these values and accesses. Nothing in this list is a secret that goes into the repo.

| # | What | Used for | When |
|---|---|---|---|
| 1 | A Google account and a **billing account** to own `hoa-portal-staging` (and the demo project, if D2 picks option 1). Either the owner creates the projects, or Dev gets the Firebase Admin role on them (not basic Editor); the owner keeps Owner. | Projects (D1) | Before the first deploy |
| 2 | **Blaze plan** on, with a **budget alert** amount and the people who get it | Functions, Storage, Scheduler (ADR-001) | Same time |
| 3 | Confirmation of the **region**: `asia-southeast1` for Firestore, Functions and Storage (ADR-001 Option 1), or a US bucket for Storage (Option 2). The client DPO's view on data held in Singapore (SA-001 Q11). Before D3 is asked, Dev confirms from the Firebase/GCP locations pages that Firestore, Cloud Functions 2nd gen, Cloud Scheduler, Secret Manager and the default Storage bucket can all use `asia-southeast1`, and cites the URLs (this closes SA-001 A-4). Any "no" goes to Sol Arch before the database is created. | Firestore location, which is permanent | Before the Firestore database is created |
| 4 | Written confirmation of each project's **role** ("`hoa-portal-staging` is test and UAT, fake data only"). L-003 forbids inferring a role from a name. | `.firebaserc` and deploy guards | Same time |
| 5 | A **support email** for the Google sign-in provider (OAuth consent screen) | REQ-001 Google sign-in on staging | Before TC-01 staging checks |
| 6 | One or two **test inboxes** that can receive staging Auth emails, such as reset and verification | TC-01-R8, E8 | Before TC-01 staging checks |
| 7 | **GitHub admin** steps: create the Environments `staging` and `demo` (later `prod-<client>`), set the owner as required reviewer where D6 and D7 say so, and approve the workflow files when they are written | CI (section 4) | When CI is built (owner approval needed in that session) |
| 8 | Approval of the **deploy identity**: Workload Identity Federation, recommended (D5), or a service-account key | CI deploys | Same time |
| 9 | Confirmation that **SonarQube** runs at `http://localhost:9000` with project `hoa-portal`, and where the token lives (a user environment variable, never the repo) | Pre-Demo scan | Before S1's Demo |
| 10 | *(Step 2 only, not scheduled)* The email provider account and the sending domain's SPF, DKIM and DMARC records | ADR-002 | When D9 is decided |

Dev generates the invite-code HMAC key straight into Secret Manager. No person sees it. The owner approves that a credential is created, per the standing practices ("credentials need the owner's approval in the session that makes the change").

### 2.5 Secrets and `.env.example`

**Rule:** `.env.example` holds names and comments only, never a real value (CS-6). Every new variable goes in it with a comment. Real values live in:

- local `.env` files (gitignored; `.gitignore` already lists `.env`; the additions are below);
- GitHub Environment variables or secrets;
- Secret Manager.

The Firebase **web config** (API key, app id) is public by design (SA-001 §8.3), but it changes per environment. It is therefore kept as configuration, not committed in the source.

| Variable | Kind | Comment in `.env.example` | Where the real value lives |
|---|---|---|---|
| `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_STORAGE_BUCKET`, `VITE_FIREBASE_APP_ID` | Web config, public | "From the Firebase console web app of the target project. Public by design. Never point a local build at a -prod project." | Local `.env.local`; GitHub Environment **variables** per environment |
| `VITE_USE_EMULATORS` | Build switch | "true only for emulator builds. The deploy job refuses a bundle built with it." | Set by npm scripts |
| `GUARD_ROLE_ENABLED` | Functions param (non-secret) | "Off until the gate release (REQ-001 decision 4). Off on every -prod project." | `functions/.env.<projectId>` (non-secret, so it may be committed per Firebase's params design). The owner decides staging (D13). |
| `INVITE_CODE_KEY` | Functions **secret** | "HMAC key for invite-code hashes (L-005). Each project has its own. The emulator gets a throwaway key generated per run." | Secret Manager per project; `functions/.secret.local` for the emulator (gitignored) |
| `MAIL_PROVIDER_KEY`, `MAIL_ALLOWLIST` | Secret, param | "Step 2 only (ADR-002). The staging allow-list stops mail to real homeowners." | Secret Manager or param, when D9 is decided |
| `HOA_STAGING_*_EMAIL`, `HOA_STAGING_*_PASSWORD` (one pair per QE fixture account) | Test | "QE fixture accounts on hoa-portal-staging. Invented ZZ names only." | QE's local `.env`; GitHub `staging` Environment **secrets** |
| `SONAR_HOST_URL`, `SONAR_TOKEN` | Tooling | "Local SonarQube only. The token never enters the repo or CI logs." | User environment on Dev's machine |
| `GCP_WORKLOAD_IDENTITY_PROVIDER`, `GCP_DEPLOY_SERVICE_ACCOUNT` | CI | "Keyless deploy identity (D5). These are names, not keys." | GitHub Environment **variables** |

**`.gitignore` additions (proposed):** `/.env.*` and `web/.env.*` with `!.env.example`; `functions/.secret.local`; `functions/.env.local`; `functions/lib/`; `coverage/`, `reports/` (Stryker), `dist/`, `.firebase/`, `*-debug.log`, `**/service-account*.json`. `functions/.env.<projectId>` files are committed, hold non-secret params only, and `check-test-folders.mjs` (or a source-check unit test beside TC-02-H9) fails if any of them contains a key matching `/KEY|SECRET|TOKEN|PASSWORD/`.

TC-02-H9 (Unit, a source check) fails the build if a service-account key file is ever in the repo.

**How CI gets secrets:** GitHub Environments, one per Firebase project. A job can read an environment's secrets only when it names that environment. The deploy identity uses Workload Identity Federation (`google-github-actions/auth` with OIDC), so **no long-lived key exists anywhere**. The exact role set is taken from Firebase's documented CI deploy roles at setup, proven by one deploy to staging, and recorded in ADR-007 (CI deploy identity, ruling R6) with the page URL. One deploy service account per project; the staging account has no role on the Demo or production projects. The WIF provider has an attribute condition restricting `assertion.repository` to this repo, and the staging and Demo service-account bindings to `assertion.ref == 'refs/heads/main'` and the matching GitHub Environment. The production environment, created later, needs the owner as required reviewer and accepts only `main`.

### 2.6 Changes that need the owner's approval in the session that makes them

`.github/workflows/**`; `firebase.json` (deploy targets, predeploy hooks); `.firebaserc`; deploy scripts; `functions/.env.<projectId>` param values; every Secret Manager secret; GitHub Environments, their secrets, variables and reviewers; the WIF pool, provider and deploy service-account IAM; branch protection on `main`; Cloud Monitoring alert policies and notification channels (the `setRole` owner alert, the budget alert); the SonarQube server's quality gate.

`package.json` script and dependency changes are normal branch work (CS-7). `playwright.config.js` is QE's file.

---

## 3. Tests

### 3.1 Layers and runners

Each scenario is tested once, at the lowest layer QE assigned in TC-01 to TC-04 and `COVERAGE-MAP.md`. This plan doesn't move any case between layers. Where a seam is needed to keep a case at Unit, section 1.2 provides it.

| Layer | Owner | Runner | Where | Runs |
|---|---|---|---|---|
| **Unit** | Dev | **Vitest**, named by CS-8 and SA-001 §3, with V8 coverage writing `coverage/lcov.info` for SonarQube | `**/*.test.js` beside the code | Every push, in **two time zones** |
| **Mutation** | Dev | **Stryker Mutator** with its Vitest runner | Same tests | Every push that changes a mutated file (incremental); a full run before Demo |
| **API**: rules, callables, concurrency, on the emulators | QE (Dev ships the rules tests for its rules changes) | `@firebase/rules-unit-testing` (CS-8) for rules; client and Admin SDKs for callables. **Runner: Playwright Test** (Sol Arch ruling R1; section 3.4) | `tests/specs/api/` | Every push |
| **UI**, real app | QE | Playwright, new projects against the Hosting emulator | `tests/specs/ui/` | When `web/`, `shared/` or UI specs change; in full before Demo |
| **UI**, mock-up (existing) | QE | Playwright, the existing `greenfield`, `gentri-heights` and `mobile` projects | `tests/specs/ui/` | When `index.html`, `gentri-heights/` or those specs change |
| **Staging** | QE | Playwright, a `staging` project, read-only or disposable accounts | `tests/specs/staging/` | After each staging deploy; before Demo |
| **Manual** | QE, owner for console checks | — | TC docs | Before Demo; console checks before go-live |

### 3.2 Unit: Vitest

- **Why Vitest:** CS-8, SA-001 §3 and §10 name it, and `tests/README.md` already expects it. It runs ES modules natively, which matches Vite and the plain modules. It writes the lcov file SonarQube reads.
- **Configuration (proposed):**
  - `environment: 'node'`;
  - `include` lists `shared/`, `web/src/`, `functions/src/`, `scripts/set-role/` and `tests/unit/`;
  - `coverage.provider: 'v8'`, `reporter: ['lcov', 'text-summary']`, `coverage.exclude` = the wiring list (section 3.8);
  - `coverage.thresholds` at 80% for lines, branches, functions and statements over the coverage include set. The repo is new, so every file counts as new code in S1. (Vitest has no changed-files-only threshold; per CODING-STANDARDS, Sonar's "new code" is everything since the last Demo.)
  - `allowOnly: false`;
  - no `passWithNoTests` (section 4.3).
- **The bar for each change:**
  - happy path, boundaries and negatives;
  - every branch of a business rule;
  - money in integer centavos (only `formatBalance` in S1, TC-03-K3);
  - each defect fix adds a test that fails before the fix;
  - no real personal data, only the invented "ZZ" fixtures QA defined.
- **Pinning:** exact versions, recorded in the commit with the reason (CS-7). This plan names no version number. Versions are pinned at install and must be checked against each other, especially Vitest with Stryker's Vitest runner and `@vitest/coverage-v8`.

### 3.3 Mutation: Stryker

- **Why Stryker:**
  - It is the maintained mutation tester for JavaScript.
  - It has a first-party Vitest runner, so it reuses the same tests and configuration with no second harness.
  - It supports a hard threshold (`thresholds.break`) that ends the run with an error. That makes the owner's "at least 85% of breaks caught" a gate rather than a report.
  - It has an incremental mode that re-tests only the changed code.
  - QE's TC-05 to TC-09 unit lists already assume "a mutation check per module".
- **Configuration (proposed):**
  - `testRunner: 'vitest'`, `coverageAnalysis: 'perTest'`;
  - `mutate` covers `shared/domain/**/*.js`, `functions/src/**/*.js`, `web/src/app/**`, `web/src/features/**` and `scripts/set-role/**`, with negations for `*.test.js`, `functions/lib/**` and exactly the wiring list in section 3.8 (no other exclusions). Wiring is covered at API and UI.
  - `thresholds: { high: 90, low: 85, break: 85 }`;
  - `incremental: true`, with the incremental file cached in CI;
  - the HTML report kept as an artefact.
- **Target:** at least 85% of mutants killed, per run, on the mutated set. A surviving mutant is fixed with a stronger test, never with `// Stryker disable`. An equivalent mutant (one that can't change behaviour) is marked once, with a one-line reason and Sol Arch's review. That mirrors the SonarQube false-positive rule.
- **Gate:** the mutation score of the whole mutated set (incremental mode reuses earlier results) must be ≥ 85%. In S1 that set is all new code. Owner decision D11 decides whether a lower score fails the branch's CI run, which is the merge gate (D18). I recommend that it does. A full run also happens before each Demo, beside the SonarQube scan.

### 3.4 API: emulator, rules and functions

- **Rules tests:** `@firebase/rules-unit-testing` against the Firestore and Storage emulators. They cover every collection × role × allow and deny (CS-8, SA-001 §8.1), and every prior status a gated rule checks. They include a **removed role with a stale token** (L-004, TC-02-B44 to B48 and B51). Every refusal is asserted with `assertFails`, and the target is re-read with rules disabled to prove it didn't change (the TC-02 B-block setup).
- **Callable tests:** the client SDK calls the Functions emulator as each fixture role, and the result is read back with the Admin SDK.
- **Concurrency tests** for every two-guard write: N parallel calls give one result, with a negative control (CS-5, CS-8). For S1:
  - TC-03 `households-race`: D3, D5, D6, D9, D18, D22, F6, F13, G24;
  - TC-04 F-block redeem concurrency, and C28;
  - TC-02 J5, the last-treasurer transaction.
- **Rules coverage:** the emulator's rules coverage report is kept from every API run. Every branch of `isStaff()`, `hasRole()` and `isMember()` must be hit. SonarQube doesn't read `.rules` files, so this report is the only evidence (TC-02 triage, CODING-STANDARDS).
- **The runner (decided, Sol Arch ruling R1):**
  - **Playwright Test runs `tests/specs/api/`**, with no browser launched, in QE's layout (`tests/specs/api/`, `tests/specs/staging/`, `tests/specs/ui/`). QE's three suites share one runner, one tag scheme (`@smoke`, `exclusive`, `parallel-safe`), one environment guard and one report. **Vitest is unit only.**
  - SA-001 §3's `tests/rules/` and `tests/e2e/` are superseded in r7 (§3, §10, CS-8). The conditions are below and in TD-010.
  - The coverage map writes some API rows with an `api/` prefix and some without (for example `invites-redeem.spec.js`, 32 rows, against `api/invites-redeem.spec.js`, 3 rows; likewise `members-remove` and `invites-create`). QE normalises every API row to `tests/specs/api/<file>` (TD-010).
- **Project ids and serial specs.** Rules-only specs may use a per-worker project id (`demo-hoa-local-w<n>`); the rules coverage report is then fetched for each id used. Callable, script and app-wide-state specs (`staff`, the last-treasurer count, directory-wide counts) run against the single emulator project as `exclusive`, in a serial Playwright project (`workers: 1`).
- **`demo-hoa-test-prod` (TC-02-H8).** Whether `singleProjectMode` refuses `demo-hoa-test-prod` is **Uncertain**. It is checked in step 0. If it is refused, H8 runs in its own `firebase emulators:exec --project demo-hoa-test-prod` step.

### 3.5 UI: Playwright stays

- The existing suite stays as it is: `smoke.spec.js`, `navigation.spec.js`, `vehicle-registration.spec.js`, and projects `greenfield`, `gentri-heights` and `mobile` against `scripts/serve.mjs`. NAV-07 keeps failing on DEF-001 for the mock-up on purpose (`tests/README.md`).
- **QE** adds the real-app projects to `playwright.config.js`, which is QE's file: `api`, `app` (desktop), `app-mobile` (375 px) and `staging`, with the emulator-backed web server. TC-01's triage lists the knock-on changes: NAV-02 retires, but only when its replacement (TC-01 `auth-routing`) runs automatically in CI and checks the same values (owner's practice); NAV-01 and NAV-04 are re-baselined, SMK rows start from signed-in fixtures, and VEH-J1 signs both people in. They happen when the real sign-in gate lands, not before.
- The real app's shell carries the viewport meta tag. TC-03-K1, K2, K4, K40, L18 and the TC-01 O block, which fail on the mock-up because of DEF-001, run against the real app.
- **Locator contract:** Dev ships every `data-testid` and `data-action` hook QE listed:
  - TC-01: triage tables, plus the v1.2 and v1.3 additions;
  - TC-02: "Locator contract";
  - TC-03: v1 and v1.1 additions;
  - TC-04: "Locator contract".
  Any name Dev changes is reported to QE before the merge. One overlap needs QA and the BA first: `household-dialog` (TC-03) against `screen-household-detail` (TC-04) (section 7.4, item 6).

### 3.6 Dates: two time zones, no real "today"

- **No module reads the clock** (section 1.2). Domain functions take `today` (a `YYYY-MM-DD` string in Asia/Manila) or `now` (an instant) as an argument. `shared/domain/dates.js` converts between them explicitly in `Asia/Manila` with `Intl.DateTimeFormat`, never in the machine's zone (CS-9, R-15, TD-005).
- **Tests use fixed instants**, never the real date. Fake timers (`vi.useFakeTimers()` with a fixed `now`) are used only for the 15-second give-ups (TC-01-F26, Q19; TC-04-Y8 to Y13) in the controllers, which take an injected clock.
- **Two time zones:** the unit suite runs twice, under `TZ=Asia/Manila` and `TZ=UTC`, as two jobs in a CI matrix. Locally, `npm run test:unit:tz` runs both through `scripts/run-in-tz.mjs`. That script sets `TZ` for a child process so it behaves the same on Windows and Linux. Node's handling of `TZ` on Windows is checked at setup. A test that passes in one zone and fails in the other is a defect.
- **S1 date logic** that needs boundary cases in both zones:
  - invite expiry ends at the end of the day in Manila, after 7 or 30 days (TC-04 E3 to E8, E13, E14, V5 to V7; V5 includes the 90-day date, Feb 26 2027);
  - the 15-minute wrong-code window (TC-04 D4, D5);
  - the 15-, 60-minute and 30-day import-run rules (TC-03 D25, D26, D29, D30, N10, using seeded times through an injectable `now()`).
- **API tests:** production Cloud Functions run in UTC, so the API suite runs in UTC as production does. The Manila conversion is proven at Unit. `release-check` runs the date-tagged API specs (`@dates`: TC-04 E/V expiry, D4/D5 window; TC-03 D25–D30, N10) a second time with `TZ=Asia/Manila` set on `firebase emulators:exec`.
- **UI projects (request to QE; `playwright.config.js` is QE's):** QE sets `timezoneId` explicitly on every real-app Playwright project (suggest `app`: Asia/Manila, `app-mobile`: UTC), so no UI result depends on the runner's zone.

### 3.7 What each S1 plan asks of each layer

These counts come from the shape tables in `COVERAGE-MAP.md` on `main`. "Waiting" lists cases this plan can't run in S1, with the reason (section 6.6).

| Plan | Unit | API | UI | Journey | Manual | Blocked | Deferred to Step 2 | Total |
|---|---|---|---|---|---|---|---|---|
| TC-01 (REQ-001) | 48 + `TC-01-ROUTE` | 67 (4 staging) | 130 | 0 | 27 | 1 (F20) | 0 | 272 |
| TC-02 (REQ-002) | 21 | 92 (+2 covered by TC-04) | 56 | 0 | 4 | 33 | 0 | 175 |
| TC-03 (REQ-003) | 105 | 145 (2 staging) | 92 | 1 | 5 | 6 (5 with no layer, plus M17) | 2 (+P5 covered) | 373 |
| TC-04 (REQ-004) | 85 | 178 (1 staging) | 111 | 1 | 7 | 10 | 70 | 382 |

The UI share is above the 70 / 20 / 10 target. TD-004 already tracks that, and QE owns it. This plan keeps every unit seam the triages asked for, so no case is pushed up a layer by the design.

### 3.8 One wiring list

Code is either logic (unit-tested, counted for coverage and mutation) or wiring (tested at API/UI, excluded from all three). One glob list, copied identically into `vitest.config.js` `coverage.exclude`, `stryker.config.mjs` `mutate` negations and `sonar.coverage.exclusions`, and checked by `check-test-folders.mjs` to be identical in all three.

- Wiring: `web/src/ui/**`, `web/src/features/**/*-page.js`, `web/src/data/**`, `web/src/main.js`, `functions/src/index.js`, `functions/src/**/handler.js`, `functions/src/lib/firestore-port.js`, `functions/src/lib/now.js`, `scripts/set-role/cli.js`.
- Every callable is split into `handler.js` (auth context, transaction, port calls) and `logic/*.js` (plain).
- A wiring file over ~40 lines, or with a branch on business data, is a design finding.
- The list is an owner decision (D19).

Sol Arch recorded the lesson as L-022 in `LEARNINGS.md` (r4).

---

## 4. CI design (design only: no workflow file is written)

**Platform:** GitHub Actions (SA-001 §10). There are no pull requests (CS-13, owner decision), so CI runs on **every branch push** and on `main`. Writing `.github/workflows/`, and every other change in section 2.6, needs the owner's approval in the session that does it (D6, D21).

### 4.1 Jobs

| Job | Trigger | What it does | Blocks |
|---|---|---|---|
| `paths` | every push not ignored by the docs filter (4.4) | Works out which areas changed: `web/`, `shared/`, `functions/`, `*.rules`, `tests/specs/ui/`, `tests/specs/api/`, the mock-ups. `git diff --name-only ${{ github.event.before }} ${{ github.sha }}` with `fetch-depth: 0`. When `before` is all zeros (a new branch), diff against `git merge-base origin/main HEAD`. No third-party action is needed. | — |
| `lint` | always | ESLint and Prettier check (CS-2), including the "no clock, no Firebase in `shared/domain`" rules | all deploy jobs |
| `unit` (matrix `TZ: [Asia/Manila, UTC]`) | always | `scripts/check-test-folders.mjs`, then `vitest run --coverage`. Coverage is uploaded from the Manila leg only. | all deploy jobs |
| `mutation` | when `shared/`, `functions/src/`, `web/src/app/`, `web/src/features/` or `scripts/set-role/` changed | `stryker run --incremental`. The score of the whole mutated set (incremental mode reuses earlier results) must be ≥ 85%; in S1 that set is all new code. | the branch's green CI run, which is the merge gate (D18), if D11 says block; and Demo |
| `api` | always (fast enough: emulators start in seconds, and the rules matrix is the main security proof) | `firebase emulators:exec --only auth,firestore,functions,storage "<api runner>"`. Saves the rules coverage report as an artefact. | all deploy jobs |
| `build` | always | `vite build` without the emulator switch, then `scripts/check-bundle.mjs`. Builds the functions bundle (section 1.4). | all deploy jobs |
| `ui-app` | when `web/`, `shared/`, `tests/specs/ui/` or `tests/pages/` changed; always on a release check | Hosting emulator plus the emulator build; Playwright `app` and `app-mobile` projects | staging deploy, when it ran |
| `ui-mockup` | when `index.html`, `gentri-heights/` or the mock-up specs changed; release check | The existing Playwright projects against `scripts/serve.mjs`. NAV-07 is a known failure (DEF-001); QE's existing expectation stands. | nothing deploys from the mock-up |
| `deploy-staging` | push to `main` only | `needs: [lint, unit, api, build, ui-app]` and `if: ${{ !cancelled() && github.ref == 'refs/heads/main' && needs.lint.result == 'success' && needs.unit.result == 'success' && needs.api.result == 'success' && needs.build.result == 'success' && (needs.ui-app.result == 'success' \|\| needs.ui-app.result == 'skipped') }}`. Never `always()` alone. `concurrency: { group: deploy-<project>, cancel-in-progress: false }`. Prints the target project, refuses any `-prod` id, then deploys in order: (1) `firestore:rules`, `firestore:indexes`, `storage`; (2) `functions`; (3) `hosting`. Writes a deploy record to the job summary: project, commit, ruleset id before and after, function revisions. Dev copies it into `docs/deploys/DEPLOY-LOG.md`. | — |
| `staging-checks` | after `deploy-staging` | QE's `tests/specs/staging/` read-only and disposable checks, and the footer `APP_VERSION` check | Demo promotion |
| `release-check` | manual (`workflow_dispatch`) on a `main` commit, once before each Demo | The full `unit`, `mutation` (full, not incremental), `api`, `ui-app` and `ui-mockup` runs; uploads `coverage/lcov.info` for the local SonarQube scan | Demo promotion |
| `deploy-demo` | manual, given a commit SHA; GitHub Environment `demo` with the owner as required reviewer (D7) | The **same commit** QE regression-tested (WORKFLOW stage 10). The same order as staging. Refuses to run unless that SHA has a green `release-check`. `concurrency: { group: deploy-<project>, cancel-in-progress: false }`. | — |
| `deploy-prod-<client>` | not built in S1 | Comes with go-live: one manual workflow per client project, the owner's approval each time (Dev safety rule 3) | — |

### 4.2 "A failing test blocks the deploy"

Every deploy job `needs:` the test jobs. GitHub skips a job whose `needs` failed, so a red test means no deploy.

`TD-002`'s definition of done is used as the acceptance test for the CI itself:

1. A push with a failing unit or rules test shows the deploy job skipped (one red run and one green run).
2. A docs-only push runs no tests and no deploy.
3. An empty test folder fails the run.
4. A push to `main` with a failing UI-app spec shows the deploy skipped.

`scripts/check-bundle.mjs` also stops a deploy of an emulator build.

### 4.3 Failing on a test file that won't load, or an empty test folder

| Runner | Fails on a file that won't load | Fails on no tests | Extra guard |
|---|---|---|---|
| Vitest | A file that throws on import is reported as a failed suite, and the exit code is 1 (default) | With no test files Vitest exits 1 unless `--passWithNoTests` is given. **The flag is never used.** | `scripts/check-test-folders.mjs` |
| Playwright (API, UI, staging) | A spec that fails to load is reported as an error, and the exit code is 1 (default) | "No tests found" exits 1 unless `--pass-with-no-tests` is given. **The flag is never used.** `forbidOnly` is already on in CI (`playwright.config.js`). | `check-test-folders.mjs` also runs `playwright test --list --reporter=json` per project and compares the listed files with the files on disk |
| Stryker | A failed initial test run aborts with an error | **Uncertain:** whether Stryker errors when no mutants are found in the `mutate` set. `check-test-folders.mjs` therefore reads `reports/mutation/mutation.json` and fails if the mutant count is 0 while the mutate set has files. | `thresholds.break: 85` |

**`scripts/check-test-folders.mjs`:** each of these folders must contain at least one test file once its trigger is met:

| Folder | Must hold a test file once |
|---|---|
| `shared/domain` | any non-test `.js` file exists there |
| `web/src` | any file exists under `web/src/app` or `web/src/features` |
| `functions/src` | any `.js` file other than `index.js` exists |
| `scripts/set-role` | `set-role.js` exists |
| `tests/specs/api` | `firestore.rules` exists (step 0 ships deny-all and TC-01-J10) |
| `tests/specs/ui` | always |
| `tests/unit` | always, from step 0 (TC-02-H9) |

The script also checks that the set of files each runner discovers (`vitest list --json`, `playwright test --list`) equals the set on disk. A file silently left out by a config `include` or `testMatch` change then fails CI, because it would otherwise look like a passing run.

### 4.4 Docs-only pushes

Every workflow uses `paths-ignore: ['docs/**', '**/*.md']`. A push that changes only those paths runs **no tests and no deploy**. A push that mixes docs and code runs everything. `tests/README.md` is a `.md` file, so it alone doesn't trigger a run; any spec change does.

### 4.5 Slow suites

- The real-app and mock-up UI suites run when their area changes (4.1), and in full in `release-check` before each Demo.
- Full mutation runs in `release-check`; incremental runs on change.
- Staging checks run after each staging deploy.
- The manual staging session runs before Demo: TC-01-A4, H1 to H6, E11, E12, F14, D14, R6 to R8, S2, S3.

### 4.6 SonarQube: before Demo only, once per release batch

- The owner decided on 2026-11-28: "let's run the scanner only before going to Demo". The batch is S1 (WORKFLOW decision 3).
- **Where it runs:** on Dev's machine against `http://localhost:9000`, because a GitHub-hosted runner can't reach that server. It runs on the `main` commit that `release-check` tested, using that run's `coverage/lcov.info`.
- **`sonar-project.properties` (TD-003):**
  - `sonar.projectKey=hoa-portal`;
  - `sonar.sources=web/src,shared,functions/src,scripts/set-role`;
  - `sonar.tests=web/src,shared,functions/src,scripts/set-role,tests`;
  - `sonar.test.inclusions=**/*.test.js,tests/**/*.spec.js`;
  - `sonar.exclusions=**/*.test.js,functions/lib/**,dist/**,coverage/**,reports/**` (the mock-ups `index.html`, `gentri-heights/**`, `docs/**` and `node_modules` sit outside `sonar.sources`);
  - `sonar.coverage.exclusions=<the section 3.8 wiring list>`;
  - `sonar.javascript.lcov.reportPaths=coverage/lcov.info`.
- The scan runs on a local checkout of exactly the SHA `release-check` tested, and `lcov.info` paths are relative to the repo root.
- **The gate blocks new damage only** (CODING-STANDARDS):
  - ratings A;
  - **0 new Blocker, Critical or Major issues**;
  - hotspots reviewed;
  - **new-code coverage ≥ 80%**;
  - duplication ≤ 3%;
  - cognitive complexity ≤ 15 per function.
- Overall coverage is tracked, not blocking. Before quoting the server's gate as matching this list, Dev checks it line by line on the server.
- A failing gate blocks the Demo deploy the same way a failing regression does. Fixes go on a `fix/` branch and the scan runs again. A false positive goes to Sol Arch to mark on the server with a reason. There is never a blanket `NOSONAR` or a rule switched off.
- `firestore.rules` and `storage.rules` aren't scanned. Their tests and the rules coverage artefact are the evidence.

---

## 5. Deploy targets and environments

| | Local | Staging (test) | Demo | Production |
|---|---|---|---|---|
| Firebase project | `demo-hoa-local` (emulators; `demo-hoa-test-prod` for TC-02-H8) | `hoa-portal-staging` | `hoa-portal-demo` or staging (D2) | `hoa-<client>-prod`, not in S1 |
| Hosting | Hosting emulator, or the Vite dev server for hand checks | `hoa-portal-staging.web.app` (default domain; a custom domain is not needed for S1) | its own `.web.app` | later |
| Data | Seeded per run, invented "ZZ" fixtures | Invented fixtures only. Never real homeowners (SA-001 §10). | Invented households only (WORKFLOW stage 10) | Real; never copied down |
| `GUARD_ROLE_ENABLED` | The emulator runs with it on. `runSetRole` and the callable's logic take the flag as an input, so the "off" refusal is proven at Unit (TC-02 H6/H7/H12 style). | owner decides (D13) | off | **off** until the gate release |
| Who deploys | — | CI, on merge to `main`. The merge itself needs the owner's OK (CS-13). | Dev triggers the manual workflow after the owner's approval, quoted verbatim if relayed. GitHub reviewer = owner. | Dev, only with the owner's explicit approval immediately before each deploy, per project (safety rule 3) |
| Order | — | Rules (backward-compatible) and indexes, then functions, then hosting. Index builds can take minutes after `firestore:indexes`. A function whose query needs a new index ships in the next deploy, or the deploy waits for the index to show "Ready". | same | same |
| Record | — | Job summary, then `docs/deploys/DEPLOY-LOG.md` | same | same, plus the owner's approval quote |
| `APP_VERSION` | `dev` | Bumped on every deploy: `'vX.YY · YYYY-MM-DD'`, first staging deploy `v0.01 · <date>` | The same string QE tested | — |

**In plain words, once CI exists:**

- A push to a feature branch deploys nothing. It runs the tests.
- A merge to `main` deploys to **staging**: rules, indexes, Storage rules, functions, then the website.
- Nothing reaches Demo or production without a manual run and the owner's approval.

Whether staging's automatic deploy may include rules and functions without a per-deploy approval is D8. SA-001 §10 says it may.

`setRole` on staging is run by Dev with the script, using Dev's own Google login (Application Default Credentials), never a key file (TC-02-H9). The script prints the target project and asks for typed confirmation on any `-prod` id (TC-02-H8). Whether Dev may run it on staging without asking each time, and on Demo only per run, is D23.

---

## 6. Build order: REQ-001 to REQ-004

The order follows the dependencies: REQ-002 needs REQ-001, REQ-003 needs REQ-002, and REQ-004 needs REQ-001 and REQ-003. Within each step the order is:

1. domain modules and their unit tests;
2. rules and rules tests;
3. functions with API tests;
4. UI.

That puts the highest-consequence proofs first, as the QE automation orders do.

Each step is its own branch and worktree (`feature/s1-<step>`, safety rule 1). Each branch merges only when the CI run on the branch's head commit is green: lint, both unit time zones at ≥ 80% coverage, mutation ≥ 85% (if D11 says block), api, build, and ui-app when it ran. Dev links that run when asking the owner for the merge OK, and bumps `APP_VERSION`. The run on `main` repeats the checks before the staging deploy; a red run on `main` is fixed forward on a `fix/` branch before the next merge. There are no pull requests (CS-13), so nothing else can block a merge; this rule is D18.

Case ids below are verified against `COVERAGE-MAP.md` on `main`. "Waiting" cases are listed in section 6.6.

### 6.0 Step 0: foundation (no REQ)

- Repo skeleton (section 1.3), npm workspaces for `web/` and `shared/` only (`functions/` keeps its own lockfile, section 1.4), ESLint and Prettier, Vitest, Stryker, `firebase.json` with emulators, empty deny-all `firestore.rules` and `storage.rules`, `.env.example`, `.gitignore` additions, `sonar-project.properties`, `scripts/check-test-folders.mjs`, `run-in-tz.mjs`, `check-bundle.mjs`, the functions bundle (1.4), and `docs/deploys/DEPLOY-LOG.md`.
- CI as designed in section 4, and every other change in section 2.6, **only after the owner approves it in that session** (D6, D21).
- Check whether `singleProjectMode` refuses `demo-hoa-test-prod` (section 3.4).
- `shared/domain/dates.js` with Manila conversion and its tests in two zones (TD-005).
- **Cases:**
  - Unit: TC-02-H9 (no service-account key in the repo), as a source check.
  - API: TC-01-R9, the emulator seed with enumeration protection on. QE builds it in the harness, and Dev makes the emulator config allow it. Whether the Auth emulator honours enumeration protection is **Uncertain**; QE confirms in step 0, and if not, R9 moves to the staging list.
  - Deny-all baseline: TC-01-J10 (signed-out requests refused) can run from here.
- **Exit:** the CI acceptance in section 4.2 is proven by one red run and one green run.

### 6.1 Step 1: app shell and routing (REQ-002 port, REQ-001 data layer)

This step covers the port of the shell, UI kit, router and menus; the auth and data ports; the S1 landing placeholders; `APP_VERSION` in the footer; and the viewport meta tag.

| Layer | Cases |
|---|---|
| Unit | TC-02-A2, A4, A6, A8, A9, A10, A12, F3 (`menu.js`); F6 (`view-switch.js`); E6, G6, G7, G8, G13 (`route-access.js`); K10 (`access-messages.js`); L4 (no "Reset demo data", source check). TC-01-F15 (`shell-state.js`). TC-03-L10, L11, L12 (Homeowners and Import routes in `route-access.js`). |
| UI | Run once sign-in exists (step 2): TC-02-L1, L2, L3, L5, L6 (mock-up behaviours gone, `role-menus` spec). TC-01-S1 is in step 2's `auth-routing`. |

### 6.2 Step 2: REQ-001 sign in

Covers Auth (email and password, Google popup), the `users/{uid}` rules:

- create-only, with keys `name`, `email` and `createdAt`;
- the r5 `privacyAck`-only update clause;
- the treasurer read.

It also covers the create-if-missing person record with a 15-second give-up, `resolveLanding` and `nextPage`, the verification banner, the not-linked and invite-code entry page, and the guard holding page.

| Layer | Cases |
|---|---|
| Unit | TC-01-A3, A5, A6, A7, C6, C7, C8, C9, C11, C13, C15, C16, D1, D17, D22, D24, E13, E14, E15, F18, F22, F26, F27, F30, F31, F32, G6, G8, G10, G12, G15, G18, G19, G20, G21, H7, H8, N15, N21, P1, P5, P6, P7, Q4, Q5, Q13, and the `TC-01-ROUTE` table row |
| API, rules (written with the rules change) | TC-01-J2, J4 to J9, J11 to J27 (J10 is in step 0) (`rules-access`, `rules-users`). J28 to J32 (the `privacyAck` clause) and J33 to J35 (treasurer read) run here too, because the rule clause is REQ-001 r5's (section 6.6 note 2). |
| API, Auth and record | TC-01-C5, C10, C12, D11, G3, G11, G13, G14, P3 (`auth-credentials`); E4, E5, E6, E7, E10 (`auth-reset`); F7, F8, F9, F10, F11, F21 (`account-creation`); D13, F23, F28, F29 (`google-account`); F37, Q21 (`record-retry`) |
| API, staging | TC-01-E8, G9, S4 (after the first staging deploy) |
| UI | TC-01 spec files as triaged: `sign-in` (A1, A2, B1, C1 to C4, C14, D2 to D6, D9, D10, D12, D15, D16, P4); `password-reset` (E1, E2, E3, E9, E16, D8); `create-account` (F1 to F6, F13, G1, G2, G4, G5, G7, G16, D7, D18, F33, P2); `name-page` (F12, F24, F25); `verify-banner` (F16, F17, F19); `in-app-browser` (D19, D20, D21, D23); `not-linked` (I1 to I6, M8, M15); `auth-routing` (J1, J3, M1 to M7, M9, M11 to M14, M16 to M20, L2, S1, Q6); `sign-out` (K1 to K8, L1, M10); `auth-a11y` (N1 to N14, N17 to N20); `auth-phone` (O1, O2, O4, O5, G17); `auth-integration` (Q7 to Q11). Q1, Q2, Q3 and the privacy-gate UI cases wait (section 6.6). |
| Manual | TC-01-N16, O3, T1 to T4. Staging session: A4, D14, E11, E12, F14, H1 to H6, R8, S2, S3. Console, by the owner: R1 to R5, R10. |

### 6.3 Step 3: REQ-002 roles on the server

This step covers:

- the `staff/{uid}` rules and the `isStaff()` (claim **and** document), `hasRole()` and `isMember()` helpers;
- the `setRole` callable and the `scripts/set-role` script, with the guard-role switch (REQ-001 decision 4), the last-treasurer transaction, and revocation only on a removal or downgrade;
- the owner-accepted BA answers that touch this step (2026-12-13, `docs/requirements/R1-BLOCKED-CASES-PROPOSALS.md`, on branch `claude/ba-r1-blocked-4ec418` until it merges to `main`; REQ-002 r5 and REQ-011 r7 will carry the wording). Each item below starts once the proposals file is on `main`. Its copy is final only when the REQ revision carrying it is approved, and QE's re-triage assigns the case ids. The rest of the step doesn't wait:
  - **Q9, no change may leave zero treasurers.** `setRole` counts `staff` where `role == 'treasurer'` **inside its transaction**, together with the target's `staff/{uid}`, and refuses any change away from treasurer (another role or none) when the count is 1: "{name} is the only treasurer. Make someone else treasurer first." Two concurrent downgrades of the last two treasurers: one retries and is refused (CS-8 concurrency test). Order: the transaction (`staff/{uid}`, the `role.set` audit entry and the notices below) first, then the custom claim, then token revocation; a failure after the transaction fails closed and a re-run repairs it. Until it is re-run, that person counts as a treasurer, so re-run `setRole` for them before changing another treasurer. The rule check is a plain function in `functions/src/roles/logic/`.
  - **Q10, force a token refresh on permission-denied.** Revocation stays the same for everyone. When a Firestore read, listener or callable is refused with `permission-denied`, or the person's own `staff/{uid}` listener sees the document change or disappear, the data layer calls `getIdToken(true)`. Refusals that arrive together share one in-flight refresh (a single promise, CS-4; test `promise !== null`, S6544). A plain function `onRefusal({errorCode})` decides the outcome:
    - `auth/user-token-expired`, `auth/user-disabled` or `auth/invalid-user-token`: sign out at once and show the sign-in page.
    - The refresh succeeds: retry the refused request once, then show the no-access page if it is still refused.
    - `auth/network-request-failed` or any other error: **never** sign out; keep the refusal on screen with the normal offline banner.

    After signing in again, a person who still belongs to a household lands in the household view (Q12's fallback). REQ-002 r5's copy may say "signed out" only for the revoked case (CS-12).
  - **Q11, notice to the board plus the owner alert.** `setRole` writes an in-app notice to every board member for each grant, change or removal, in the **same transaction** as `staff/{uid}` and the `role.set` audit entry. Recipients are the board members as they are **after** the change: the transaction reads `staff` where `role == 'board'` before any write, and a plain function in `functions/src/roles/logic/` adds or removes the target. A person removed from the board gets no notice of their own removal unless REQ-002 r5 says otherwise. The notices go through REQ-011's `notify()` helper at `functions/src/notify/`, built in S1 to REQ-011 r6's written contract (id `{eventCode}_{sourceId}_{uid}`, route allow-list, no contact details) and taking the caller's transaction. S1 builds only its write path, counted once here and taken off REQ-011's S2 size (owner decision N1). No bell, panel, `notifications` read rule or clean-up trigger in S1; clients stay refused by deny-by-default. Ids are `roleset_{auditEntryId}_{uid}`, with `householdId: null`, `link: 'activity'`, names and role only. **Re-runs:** when `staff/{uid}` already holds the requested role, the transaction writes nothing (no audit entry, no notices) and `setRole` goes straight to the claim and revocation, so a repair run duplicates nothing. The audit entry id is created once, inside the transaction that changes the role. **Owner alert (SA-001 §8.3):** `setRole` logs one structured line per run (`event: 'role.set'`, uids, roles before and after, `requestRef`; no names or emails, CS-14), and a log-based alert on that line notifies the owner. Monitoring sets a minimum time between notifications per policy, so runs close together may arrive as one alert; the audit log is the full record. The policy exists on Demo and production, and on staging only if the owner asks (D23). Alert policies are a shared setting (§2.6). The event code `roleset` and its catalogue row wait for REQ-011 r7; if r7 is not approved when step 3 starts, the notices are built last in the step.
  - **Q12, views after a reload.** A reload keeps the current view for this tab; a new sign-in starts in the staff view, and falls back to the household view when no role is held. The tab stores only `{uid, view}` in `sessionStorage`, where `view` is `staff` or `household`: never a role, a household id or a lot. The value is ignored when its `uid` differs from the signed-in user, when it isn't one of the two values, or when it names a view the person no longer holds. It is cleared on sign-out. `isNewSignIn` is true only when this tab completed a sign-in; it is never inferred from missing storage. A new tab with no stored view starts in the staff view. Roles always come from the claim and `staff/{uid}`; TC-02-L3 still proves storage grants no role. The choice is a plain function `startViewFor({uid, rolesHeld, tabView, isNewSignIn})`, unit-tested by table, including a different `uid`, a tampered value and a removed role.
  - **Q27, guards refused `config/features`.** Decided; not built in S1. `config/features` has no reader or writer until REQ-015 (S3), so S1 leaves it to deny-by-default for everyone, and SA-001 r7 records the rule (§7.6 item 3): a member (`memberOf/{uid}` lists a household), or staff with role admin, treasurer or board (claim **and** `staff/{uid}`). Guards are refused; a guard who is also a member reads it as a member. The clause and its rules tests (guard refused, guard-member allowed, unlinked refused) ship with REQ-015 and TC-15-G5 in S3. Read budget when built: at most two `get()` calls (`staff/{uid}`, `memberOf/{uid}`).
- the audit helper, `writeAudit()`;
- the read-only Settings → Staff screen, the no-access page and the dual-role switch.

Settings → Staff lists the `staff` collection. `users.staffRole` does not exist: SA-001 §4.2 and REQ-002's own review (line 234) replace it, and REQ-001 r4 keeps `users` to three keys. Sol Arch ruling 2026-12-13 (R4); the BA corrects REQ-002's Data row (line 142).

- `staff/{uid}` = `{role, displayName, grantedBy, requestRef, grantedAt, updatedAt}`; `displayName` is copied from `users/{uid}.name` by `setRole`.
- Rules: a person's own `staff/{uid}` is readable (the listener, REQ-002 line 203); only the roles REQ-002 shows Settings → Staff to may list; the guard is refused (TC-02-B39).

| Layer | Cases |
|---|---|
| Unit | TC-02-H6, H7, H12 (`runSetRole` checks behind injected ports); the Q9 last-treasurer rule and the Q12 `startViewFor` table, with case ids as QE assigns them after re-triage; the Q10 `onRefusal` decision table (I9's sign-out half) |
| API, "at once" first | TC-02-B44 to B48, B51, I1, I2, I14; then B7, B8, B16, B17, B27, C11 (self-granted privilege); H8 (script on `-prod`), H2, H3, H10, H11, H13, H14, H17's notice half (Q11: one notice per board member per run, none duplicated on a re-run), I5, I16 (`set-role-script`); I9 (Q10: household access after sign-in; the sign-out half is the Unit `onRefusal` table, plus one UI check in `role-change-live` if the Auth emulator refuses a refresh after `revokeRefreshTokens` (**Uncertain**, QE to confirm; otherwise the staging manual session)); J1, J2, J3 (Q9: removal **and** downgrade refused), J4, J5, J6 (`last-treasurer`); the rest of the B matrix as each collection lands (B1 to B18, B20, B22 to B25, B27, B29 to B35, B37, B39, B40, B42, B43, B50, B52); D6; C12 (with step 4) |
| UI | TC-02-A1, A3, A5, A7 (`role-menus`, with the S1 limit in section 6.6 note 4); E2; F1, F2, F4, F5, F7, F8, F9, F11 (Q12, reload keeps the tab's view), F12 (`dual-role`); G1 to G5, G9 to G12, K6, K11 (`no-access`); H1, H15, H16, I4 (`staff-settings`); H4, H5, I3, I6, I7, I8, I11, I12, I13, I15, L7 (`role-change-live`); K1, K2, K4, K8 (`roles-a11y`); F10, K3, K7, K9 (`roles-phone`) |
| Manual | TC-02-K5, M1, M2, M3; H17's alert half: the owner alert fires on a Demo `setRole` run (SA-001 §8.3). QE splits H17 in the re-triage. |

### 6.4 Step 4: REQ-003 household directory

This step covers the domain modules first (TC-03 automation order step 5), then the five callables with `seenUpdatedAt` stale-edit refusal and the lot move in one transaction (decision 3). It also covers:

- the rules for `households`, `householdContacts` (staff only), `lots` (functions-only writes, readable by treasurer, admin office and board, per r5), `importRuns` and `auditLog`;
- `billedThrough: ""` and `activeSince` on create and reactivate (r5);
- the "deactivation refused while anyone is linked" rule (r6, REQ-004 decision 9 c), with its text builder in `shared/domain/householdMessages.js`, not in `web/src/features/invites/` (TC-03 v1.1 finding 2);
- the directory, import and dialog UI.

**The lot key (owner-accepted Q14):** the key is built **without the phase** (`B04-L12`, phase optional). `lotKeyFor()` and `lotLabelFor()` are the only places the key format lives. Tests assert equality and distinctness, never the key string (TC-03 unit list). The import preview refuses two rows with the same Block and Lot in one file ("appears more than once in the file"), and adds a **preview check** for a lot already in the directory under a **different** phase: "Blk 4 Lot 12 is already in the directory under Phase 1." It applies only when both the row and the existing lot have a phase and they differ. No extra read: the preview already reads `lots/{lotKey}` to find "already in the directory" rows, so `lots/{lotKey}` carries `phase`, written in the same transactions that write the household's phase (create, edit, import commit); SA-001 r7 confirms. **BA question for REQ-003 r7:** REQ-003's reason precedence shows only "Already in the directory, skipped" for such a row, counted in {k}; the new reason must say which count it joins (recommended: "won't be imported", {m}, since it signals a likely key clash). Building isn't held. **Committing real data** waits for the admin office's answer (section 7.4, item 4): it is a go-live checklist item, and the admin office isn't given the production import until it is ticked. TC-03-C27, C28, C29 and Q2 get their layers from QE. The preview check's copy is final once REQ-003 r7 lands.

**Deactivate toast (owner-accepted Q13):** there is **no Undo**. The toast reads "{lot} deactivated." and a mistake is fixed with **Reactivate**, which asks first and sets `activeSince`. TC-03-H23 retires, K33's wording changes and H31's NG16 part closes, once REQ-003 r7 and QE's re-triage land.

| Layer | Cases |
|---|---|
| Unit | TC-03-A5, A6, A12, A15, B1, B2, B4 to B18, B25, B27 to B38, C1 to C11, C14 to C21, C24, C26, C30 to C44, D2, D14, D20, E1 to E5, E8, E12, F5, F12, G10, G14, H9, H33, J2, J4 to J7, J16 to J21, K3, K21, K41, K50, N3 (L10 to L12 in step 1) |
| API, privacy first | `rules-households` (E6, E9, E10, M4, M10 to M13, M15, M18 to M21); N1, N2, N7, N8, N9 (`households-privacy`); M8, M9, A13 (callable roles) |
| API, one household per lot | A3, A4, A7, A8, A10, A11, A14, A16, A17, B3, B23, C12, C13, D8, D15, D17, D19, D21, D34, N6 (`households-import-commit`); races D3, D5, D6, D9, D18, D22, F6, F13, G24 |
| API, the lot move and the rest | G1 to G9, G11, G12, G15 to G20, G22, G23, G25 to G28, G30, G31, P4 (`households-update`); A1, A2, A9, B26, D7, D13, D16 (preview); D10 to D12, D23 to D31, D33, E11, L15, N10 (runs); F1 to F4, F8, F9, F14, F16 to F22, N5 (create); H2, H3, H5 to H7, H10 to H12, H14, H16, H18, H20, H25, H26, H29, H31, H32, H34 (active); J1, J10 to J13, J22, Q4 (queries); N4 (integrity, last) |
| API, staging | TC-03-Q1, N13 |
| UI | `households-import` (B19 to B22, B24, B39, B40, D4, D32, K8, K14, K15, K20, K22, K27, K42 to K48, L3 to L7); `households-directory` (C22, C23, C25, F10, G13, G29, H13, H17, H22, J3, J8, J9, J15, J23, K7, K18, K25, K32, K33, L8, L16, L17, L19, N11); `household-dialog` (F7, F11, F15, G21, H1, H15, H24, H27, H30, K9 to K12, K16, K23, K24, K28 to K31, K34 to K39, K49); `households-phone` (K1, K2, K4, K5, K17, K26, K40, L18); `households-access` (L1, L2, L9); `households-counts` exclusive (K19, P6, P7, with P7's limit in section 6.6 note 4) |
| Journey | TC-03-D1 (the import flow) |
| Manual | TC-03-E7, K6, X1, X2, X3 |
| Covered by other plans (no new test) | H4, H8, H21, H28, M1 to M3, M5 to M7, M14, M16, N12, P3 (API); J14, K13, Q3 (UI); L13, L14 (Unit) |

### 6.5 Step 5: REQ-004 invite and link, Step 1 (printed slips)

This step covers:

- `createInvites`, `checkInvite` and `redeemInvite`, all sharing one `checkOrder` (C19 to C23), with `redeemInvite` refusing when there is no `users/{uid}` (REQ-004 r6);
- `removeMember` and `cancelInvite`;
- `linkStatusFor` shared by the functions' recount and the UI (S11);
- the per-account attempt limit;
- printed slips built in the browser, never stored (B10);
- the join and confirm pages;
- the directory pills and counts.

`changeOwner`, `memberOf`, `setInviteExpiry` with the Invitations card, the removal listener and the invitation slots **wait for SA-001 r7**. That is 28 provisional cases. They come last in this step and start only when Sol Arch's design is on `main` (ruling R3; section 7.4, item 1; scope in section 7.6). The parts of this step that don't need r7 may proceed.

| Layer | Cases |
|---|---|
| Unit | TC-04-B1, B2, C2, C3, C4, C13, C14, C16, C19 to C23, C25, C27, D1, D2, D4 to D10, D14, D15, E3 to E8, E13, E14, F5, I3, I5, I12, I15, I16, J6, J20 (one test with TC-03-K50, in `householdMessages`), J29, K9, K19, R1, R4, R7, S9, T6, U8, U10 to U13, V5 to V7, V13, W2, W4 to W6, Y8 to Y13, Y17 |
| API, isolation first | TC-04-M1 to M18, K2, K13 (membership and leaks) |
| API, membership written once | C6, C8, C15, C17, C28, F1, F2, F4, F6 to F11, J7 to J17, J21 to J25, J28, E16, Y2 to Y7, Y15 (Y2 is also TC-01-F20, section 6.6 note 1); T3, T4, T8 |
| API, removal | K4 to K8, K11, K12, K14 to K17, K23 |
| API, secrecy and the lock | B3, B4, B7, B8, B11, D3, D11, D12, D13, D18 |
| API, integrity | A3, A5 to A12, G23, I7, I9, I10, N3, N5, N10, N11, S2 to S8, S11 to S13 |
| API, waiting on SA-001 r7 | U2 to U7, U9, U17, U18, U20, U21, U23, U24 (Change of owner); V4, V8, V10 to V12 (expiry settings); Z1 to Z6 (`memberOf`) |
| UI | C1, C5, C9 to C12, C18, C24, C26, D17, E2, E9, E10, F3, I1, I2, I4, I6, I11, I14, B10, J19, J26, J27, J30, J31, K1, K3, K10, K18, K20 to K22, K24, N7, N9, P1, P6 to P8, P10 to P15, P17, Q1 to Q5, Q9, Q10, Q12, Q14, Q15, R2, R3, R5, R6, S1, S10 (exclusive), T1, T2, T5, T7, Y1, Y14, Y16, G19, G24, H12. Mobile: Q6, Q7, Q13, Q16. After SA-001 r7: U1, U14 to U16, U19, U22, V1 to V3, V9, V14, W7, W8. |
| Journey | TC-04-C7 (print, code, link, staff see Linked) |
| Manual | TC-04-I13, Q8, X2, X3, X4; D16 on staging |

**Step 2 (email invitations) is not scheduled.** It needs the provider (D9). 70 TC-04 rows plus TC-03-P1, P2 and P5 are marked "Deferred: Step 2". The mail function, invite email, bounce webhook (ADR-002 r2) and staging allow-list are built then. TC-04 smoke item 6 replaces "Invite selected" in a Step-1 build (TC-04 triage finding 8).

### 6.6 Waiting and blocked cases: what S1 builds around

**TC-03-M17: decided (owner, 2026-12-13, D22 via the BA's Q1).** The admin office **does** read household audit records (REQ-006 decision 2). The BA's coming REQ-003 revision brings REQ-003's Data row ("Board, treasurer") into line.

- **The rule:** every `auditLog` read clause in `firestore.rules`, and the `auditActors` read clause when it exists, calls **one** helper, `canReadAuditLog()`. It allows exactly **the admin office, the treasurer and the board**, named as three roles (`hasRole()` on the claim **and** `staff/{uid}`, one `get()`), with no filter by entry type; not "any staff". It refuses the guard and the homeowner (TC-02-B6, B52; B51 for a hand-set claim), so a fourth staff role added later is refused until someone adds it.
- **Tests:** per the accepted Q1, TC-03-M17's admin half retires and TC-06-D3 owns "allowed". Because the admin branch ships in S1, its rules test runs in S1: TC-06-D3's emulator check (the admin office lists `auditLog`) runs early in `tests/specs/api/rules-audit-log.spec.js`, together with a removed admin office member whose token is still valid, refused (L-004; QE assigns the id). TC-02-B29 and B32 (treasurer, board) stand. No rule branch ships without a test that can fail.
- **No screen in S1:** REQ-006's Activity log screen is S2. Under TC-02-A12's rule no S1 menu shows Activity log, so no page reads `auditLog` yet.
- **If entry-type limits come later** (REQ-006's held "payment entries" part), the helper takes `resource.data.action` and the screen's queries filter by type.
- **Also:** every audit **write** is made by functions only (`household.*`, `import.completed`, `role.*`, `invite.*`). The rules file carries a comment at `canReadAuditLog()` naming TC-03-M17, TC-06-D3 and D22. Whether `writeAudit()` also writes `auditActors` (REQ-006) in S1 is set by SA-001 r7, so S2 needs no back-fill.

**Other S1 cases blocked on `main`.** These are from the coverage map and the sibling notes (`r1-blocked-inventory.md`).

| Cases | Blocked on | S1 handling |
|---|---|---|
| TC-01-F20 | Marked "REQ-004 r5 lacks the r4 follow-up". **REQ-004 r6 now has it** ("Linking is refused while the person record is missing"), and TC-04-Y2 (Planned) is the same test (map line 564). | Build it with Y2. QE to re-triage F20 as "covered by TC-04-Y2". |
| TC-02-B21, B26, B28, B36, B38, B41, B49, C1 to C10, C14, D1 to D4, and I10 (half) | BA gap 10: payments and bills. REQ-008 to REQ-014 now exist, but they are S2 and S3. | Not built in S1. The payment, bill and receipt rules don't exist yet. Deny-by-default already refuses them. |
| TC-02-A11 | Gap 7: **answered** (owner-accepted Q7) | "Admin office" everywhere, from the one copy module for role words. Built in step 3 once REQ-002 r5 lands. QE re-triages. |
| TC-02-B19 | Gap 12: **answered** (owner-accepted Q3; REQ-004 decision 6, REQ-007 r5) | The admin office and the treasurer change only the invitation expiry fields, through the path SA-001 r7 names (the `setInviteExpiry` callable, section 7.6 item 2, or a rules-checked write of REQ-007's closed key list; **Uncertain**, r7 settles it); never treasurer-only. B19 becomes a cross-reference to TC-07-M7. QE re-triages. |
| TC-02-E1 | Gap 2, Dashboard part: **answered** (owner-accepted Q8) | The board's Dashboard placeholder shows "View only. Board members can't change records." once REQ-002 r5 lands. QE re-triages. |
| TC-02-E3, E4, E5 | Gap 2 (Accounting is R2) | Not built in S1 |
| TC-02-F11 | Gap 13: **answered** (owner-accepted Q12) | Built in step 3: a reload keeps the tab's view. QE re-triages. |
| TC-02-H17 | Gap 9: **answered** (owner-accepted Q11) | Built in step 3: board notices in the `setRole` transaction, plus the owner's log-based alert. QE re-triages. |
| TC-02-I9 | Gap 4: **answered** (owner-accepted Q10) | Built in step 3: forced token refresh on `permission-denied` signs the person out at once. QE re-triages. |
| TC-02-J3 | Gap 3: **answered** (owner-accepted Q9) | Built in step 3: the transaction counts treasurers and refuses any change that leaves none. QE re-triages. |
| TC-03-C27, C28, C29, Q2 | Decision 2: **working default accepted** (owner-accepted Q14) | Built in step 4: key without the phase, plus the different-phase preview check. Committing real data waits for the admin office. QE assigns layers. |
| TC-03-H23 | NG8: **answered** (owner-accepted Q13) | No Undo; "Reactivate" instead. H23 retires once REQ-003 r7 lands. |
| TC-03-H8, J14 | Marked blocked on TC-04 G-5 and G-3, which **REQ-004 r5 answered**. TC-04-J16 and S10 are Planned. | They run with J16 and S10. QE to refresh the two rows. |
| TC-04-G12, G13, G14 | The email provider's bounce events (Step 2) | Not scheduled |
| TC-04-J18 | The board's people-per-household limit | No limit enforced |
| TC-04-L1 to L6 | Decision 5 (privacy after a sale) and the payments REQ | Nothing to build in S1 (no payment records yet) |

**Notes on S1 cases that depend on held S2 or S3 work.** These are my reading. QE owns the layer and status, so they need QE's confirmation.

1. **REQ-005, the privacy notice (S2): TC-01-F34, F35, F36, Q14, Q15, Q16, Q17, Q18, Q19, Q20** need the notice screen and its publish script.
   - **S1 doesn't build them.** The landing decision table (`nextPage`) keeps its gate step. The gate counts as "due" only when `config/privacy` exists and the person's `privacyAck.seq` is below `currentSeq`.
   - In S1, no `config/privacy` document exists, because the publish script is REQ-005's. So the gate never shows, and the code is the code S2 will use, with no run-time flag.
   - Fixtures still seed a current `privacyAck` (sibling note), so S2 needs no re-seed.
   - Owner decision D12 confirms that S1 may go to Demo without the notice. It must be in place before any real user signs in.
2. **The `users` rule's `privacyAck` clause (TC-01-J28 to J32)** is REQ-001 r5's own rule. S1 builds it and its tests (`rules-users`), and they seed `config/privacy` directly.
3. **REQ-017, the important announcement pop-up (S3):** TC-01-Q1, Q2, Q3 wait.
4. **Menus and dashboards that list S2 or S3 screens:**
   - **Menus:** TC-02-A1, A3, A5 and A7 expect the full R1 menus, including Dues & Payments, Announcements, Collections, Approvals and Activity log, whose screens are S2 or S3. In an S1 build, only the items whose screens exist can appear (A12's rule). So A1, A3, A5 and A7 can pass in full only at the end of R1. In S1, QE can assert the S1 subset. Whether a sprint build counts as "released" is BA gap 15.
   - **Dashboard:** TC-03-P7 compares the admin dashboard's household count with the directory, and the admin dashboard is REQ-025 (R2). It runs only if the S1 placeholder shows that count (D17).
5. **App Check (hardening, SA-001 phase 6):** TC-01-R6 and R7 wait.
6. **REQ-002 and REQ-004 can't be fully "Closed" in S1** under WORKFLOW stage 8 ("every acceptance criterion has a passing case"):
   - REQ-002's "refused action" and "household isolation" scenarios rest on payments (TC-02 QE finding 1);
   - REQ-004 Step 2 is deferred.

   The owner must either accept written exceptions or leave those stories open until the dependent work lands (D14).

---

## 7. Risks, sizing, tech debt, decisions

### 7.1 Risks

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| 1 | **S1 slides into held S2 or S3 work.** The privacy notice, dashboards, Activity log and announcements are all one step away. | High | Breaks the owner's "S1 only" hold | Section 6.6 lists every dependent case and what S1 leaves out. Any new pull goes to the owner first. |
| 2 | **Functions deploy without `shared/domain`**, because only `functions/` is uploaded | High if not handled | Every callable fails in staging while the emulator passes | Section 1.4 (decided, R2): esbuild bundle; the emulator, the API suite and the deploy all run the same `functions/lib/index.js`. |
| 3 | **The lot-key format changes after a real import** | Medium | Every household, lot, invite and audit document has to be rewritten | One key function; no real import until decision 2; tests that don't depend on the key format |
| 4 | **SA-001 lags REQ-004 r5/r6 and REQ-001 r5:** `changeOwner`, `memberOf`, `setInviteExpiry`, the removal listener, slots, `privacyAck`, the treasurer read, `auditActors`. SA-001 on `main` names none of them (0 matches for `changeOwner` or `memberOf`). | Certain | Dev designs alone, or 28 TC-04 cases stay provisional | Those parts are built last in step 5. Sol Arch delivers SA-001 r7 first. |
| 5 | **Emulator–production gaps:** Auth console settings, token expiry and revocation timing, App Check, the password policy | Medium | Tests pass locally and fail on staging | QE's staging and console cases (TC-01 R-block, the manual session). Assumptions marked in TC-01 and TC-02. |
| 6 | **The rules read limit.** `get(staff/{uid})` plus `exists(members/…)` in the heaviest rules could reach Firestore's per-request document-read limit. | Low in S1 | A valid request refused | Keep helpers to one `get` each. TC-02 QE finding 6 asks for a heaviest-rule case when payments arrive. |
| 7 | **The mutation gate slows CI** | Medium | Slow feedback | Incremental mode on change; a full run only before Demo; mutation excludes templates and ports |
| 8 | **The UI-heavy shape (TD-004)** makes a slow, brittle suite | Medium | Long CI, flaky runs | UI only on change; QE batches cases per page load; the unit seams keep Unit cases at Unit |
| 9 | **Wrong region fixed for good**, or Blaze billing surprises | Low | A new project, or cost | D3 before the database is created; a budget alert from day one |
| 10 | **No email provider**, so REQ-004 can't complete and second people can join only by slip | Certain until D9 | REQ-004 open; onboarding by paper | Step 1 ships slips, including "Invite another person" by slip (decision 8) |
| 11 | **Size over plan:** 21.25 to 30.25 days (r2) against 16 to 22.25 | High | The release date | Section 7.2: the foundation and the r5/r6 items (sized by Sol Arch) are shown explicitly. D20 asks whether to update the release plan. |
| 12 | **Several sessions edit the repo at once** | Medium | Overwritten work | One worktree per step branch (safety rule 1); short branches, merged promptly |
| 13 | **The SonarQube batch scan finds a pile of issues late** (L-007) | Medium | The Demo date slips | Write to the gate rules on every merge; 0.5 to 1 day allowance for scan fixes |

### 7.2 Sizing (build days with Claude Code)

The REQ rows are Sol Arch's reuse sizes (`REVIEW-sizing-reuse.md` §5, S1 table). The r5/r6 additions row is Sol Arch's r1 review figure (finding 21). The other rows are Dev's estimates; Sol Arch's review accepted the foundation row. P = port UI, E = extend UI, N = new UI, BE = back end, T = tests.

| Work | P | E | N | BE | T | Days | Source |
|---|---|---|---|---|---|---|---|
| Foundation: skeleton, emulators, Vitest and Stryker, lint, functions bundle, CI build, deploy scripts, Sonar file, `.env.example` | — | — | — | — | — | **3 – 4.5** | SA-001 §12 area A (2 – 3); TD-002 (~1); TD-003 (~0.5); overlap removed |
| REQ-001 sign in | 0 | 0 | 1 – 1.5 | 1 – 1.5 | 1 – 1.5 | **3 – 4.5** | REVIEW §5 |
| REQ-002 roles (includes the shell and router port) | 0.5 | 0.25 | 0.25 – 0.5 | 1.5 – 2 | 0.25 – 0.5 | **2.75 – 3.75** | REVIEW §5 |
| REQ-003 household directory | 0.25 | 0.5 | 1 – 1.25 | 2.25 – 3.25 | 0.5 – 1 | **4.5 – 6.25** | REVIEW §5 |
| REQ-004 Step 1 only | 0 | 0.25 | 0.75 – 1 | 2.25 – 3 | 0.75 – 1 | **4 – 5.25** | REVIEW §5 (5.75 – 7.75) minus Step 2 (1.75 – 2.5, Dev's split of REVIEW's parts) |
| REQ-004 r5/r6 and REQ-003 r5/r6 additions not in REVIEW: Change of owner, Invitations card, second person by slip, `memberOf`, deactivate refusal, `billedThrough` and `activeSince`, the `privacyAck` rule clause | — | — | 0.5 – 0.75 | 1.25 – 1.5 | 0.25 – 0.5 | **2 – 2.75** | Sol Arch (r1 review): Change of owner 0.5 – 1; `setInviteExpiry` + Invitations card ~0.5; `memberOf` upkeep 0.25; deactivate refusal 0.25; second person by slip 0.25; `privacyAck` clause + treasurer read 0.25; `billedThrough`/`activeSince` inside BE. The P/E/N/BE/T split is Dev's. |
| Mutation hardening beyond coverage (tests strong enough for ≥ 85%) | — | — | — | — | 0.5 – 1 | **0.5 – 1** | Dev estimate |
| SonarQube batch-scan fixes before Demo (L-007) | — | — | — | — | — | **0.5 – 1** | Dev estimate |
| **S1 total, Step 1 of REQ-004** | **0.75** | **1.0** | **3.5 – 5.0** | **8.25 – 11.25** | **3.25 – 5.5** | **≈ 20.25 – 29.0** | Column sums leave out the foundation and Sonar rows, which aren't split |
| *Not scheduled:* REQ-004 Step 2 (mail function, invite email, bulk invite, bounces) | 0 | 0 | 0.25 | 1.25 – 1.75 | 0.25 – 0.5 | *≈ 1.75 – 2.5; up to 3 if bounce events (ADR-002 r2, 0.5 – 1) were not inside REVIEW's figure* | REVIEW §5 and ADR-002 r2. Waits for D9. |
| *If adopted:* staff 2-step verification | | | | | | *+1 – 1.5* | REQ-001 decision 2, SA-001 §8.4. Waits for D10. |

**r2 note (owner-accepted Q9 to Q14, Q27; corrected in r3):** Q9 was already built the stricter way (0); Q10 forced refresh +0.25; Q11 board notices, the `notify()` write path and the owner alert +0.25 – 0.5 (taken off REQ-011's S2 size, shared work counted once); Q12 tab view +0.25; Q14 preview check +0.25; Q13 removes an Undo that r1 never sized (0); Q27 is built in S3 with REQ-015 (0). Net about **+1.0 – 1.25 days**, so S1 is now **≈ 21.25 – 30.25** build days. D20 approved updating the release plan; the update should use the r2 figure.

The release plan's S1 row (16 to 22.25) counts only the REQs. SA-001 §12 phase 1 adds area A on top, which is the foundation row here. QE's test automation work (API and UI specs) is QE's and isn't in these days.

### 7.3 Tech-debt register entries to add (proposed; the register isn't edited by this plan)

| Proposed id | Title | Owner | Costs today | Fix | Done when |
|---|---|---|---|---|---|
| ~~TD-008~~ | *Dropped in r1:* the functions packaging is decided (R2, section 1.4). It becomes an SA-001 r7 design item and learning L-021, not debt. | — | — | — | — |
| TD-009 | SA-001 doesn't describe REQ-004 r5/r6, REQ-001 r5 and REQ-002 r4 additions | Sol Arch | 28 TC-04 cases provisional; Dev blocked on Change of owner, `memberOf` and the expiry settings | SA-001 r7 | The r7 sections are on `main`, the provisional tags are dropped, and the Z, U and V blocks are Planned |
| TD-010 | Test folder layout and API runner differ between SA-001 and the QE triages | Sol Arch | Confusion over where API specs live | Record ruling R1 in SA-001 r7 (section 3.4), and normalise every API row to `tests/specs/api/<file>` | SA-001, `tests/README.md` and the coverage map agree |
| TD-011 | Coverage-map rows still blocked on answered questions: TC-01-F20, TC-03-H8, TC-03-J14 | QE | Three runnable cases not counted | Re-triage | The rows read Planned or Covered |
| TD-012 | S1 landing pages are placeholders until REQ-015 and REQ-025 | Dev, BA | Thin first screen at Demo | Replace with the S3 and R2 dashboards | The placeholders are removed, and TC-01-A1 and A2 still pass |
| TD-013 | The lot-key format is a working default (no phase, Q14); real data can't be committed until the admin office confirms | BA (admin office), Dev | Onboarding waits | Decision 2 answered; `lotKeyFor` confirmed or changed (free before real data) | TC-03-C27 to C29 and Q2 have layers and pass; first real import committed |
| TD-014 | SonarQube runs only on Dev's machine, not in CI | Dev, SA | The gate evidence is a manual step | Accept as designed (the owner's "before Demo" rule), or host a scanner CI can reach | The decision is recorded; each Demo record links the gate result |

**Existing entries S1 would close or move:**

- **TD-002 (CI)** and **TD-003 (Sonar file):** delivered in step 0, closed against their definitions of done.
- **TD-005 (today and time zones):** `dates.js` and the clock lint rules.
- **TD-006 (brand copy):** one shell with brand config.
- **TD-007:** the real-app shell has the viewport meta. DEF-001 itself stays open for the mock-up until QE re-verifies.
- **TD-001 (practice rules in the team definitions):** stays open. It is a docs change to `dev.md`, `qe.md` and CODING-STANDARDS, which S1's configuration doesn't make.

### 7.4 Conflicts and missing design to settle before the affected code (stop-and-flag)

| # | What | Between | Who settles | Blocks |
|---|---|---|---|---|
| 1 | SA-001 r6 on `main` has no `changeOwner`, `memberOf`, `setInviteExpiry`, invitation slots, `cancelReason`, `inviteExpiresAt`, `members.name/email`, removal listener, `privacyAck` clause, treasurer `users` read, `auditActors`, `billedThrough`/`activeSince`, or the board's `lots` read. It still lists `users.phone`, which REQ-001 r4 drops. | REQ-001 r5, REQ-002 r4, REQ-003 r5/r6, REQ-004 r5/r6 vs SA-001 r6 | Sol Arch (SA-001 r7) | Step 5's waiting rows; the `users` and `lots` rule details |
| 2 | REQ-002's data table has `users/{uid}.staffRole` written by `setRole` for the staff list. SA-001 §4.2 r2 says `staff/{uid}` **replaces** `users.staffRole`, and REQ-001 r4 makes `users` create-only with three keys. | REQ-002 vs SA-001, REQ-001 | Settled (Sol Arch, R4); BA to correct REQ-002 | Nothing now. Settings → Staff lists `staff`; no `staffRole` exists (section 6.3). |
| 3 | TC-03-M17 and TC-06-D3: who reads `auditLog` | REQ-003 vs REQ-006 | **Settled** (owner, D22, 2026-12-13): admin office, treasurer and board read; BA to revise REQ-003 | Nothing now (section 6.6) |
| 4 | REQ-003 decision 2 said "building the import waits" for the lot-key answer. | REQ-003 vs this plan | **Settled** (owner, D15 and Q14, 2026-12-13): build now, key without phase; committing real data waits; BA's REQ-003 r7 changes the timing | The first real import commit only |
| 5 | Environments: ADR-005 has staging and prod. WORKFLOW has test, demo and prod. | ADR-005 vs WORKFLOW | Owner (D2), then Sol Arch writes ADR-006 (Demo environment), which supersedes ADR-005 in part and links it | The Demo deploy |
| 6 | Household dialog (TC-03, mock-up 3F, not drawn) vs household detail (TC-04, 4E): one screen or two? | TC-03 vs TC-04 | QA and BA | The names of the `household-dialog` and `screen-household-detail` hooks |
| 7 | Functions packaging of `shared/domain` (section 1.4), and the test layout and API runner (section 3.4) | SA-001 §3 vs deploy behaviour and the QE triages | Settled (Sol Arch, R1 and R2); SA-001 r7 records them | Nothing now |

### 7.5 Decisions for the owner

| # | Question | Recommendation |
|---|---|---|
| D1 | **Firebase projects:** will you create `hoa-portal-staging` under your Google account and billing account, or give Dev rights to create it? Please confirm in writing that its role is "test and UAT, fake data only". | Create it now; Dev gets the Firebase Admin role on staging (and Demo), not the basic Editor role; the owner keeps Owner |
| D2 | **Demo environment:** should Demo be its own project (`hoa-portal-demo`), or should Demo be the staging project? A separate Demo project means a new ADR-006 (ADR-005 is Final). | Its own project, so a client demo isn't disturbed by test deploys (staging auto-deploys on merge). Sol Arch then writes ADR-006 (Demo environment), which supersedes ADR-005 in part and links it. |
| D3 | **Billing and region:** may we turn on the Blaze plan for staging (and demo), with a budget alert of what amount, sent to whom? And do you confirm `asia-southeast1` (Singapore) for Firestore, Functions and Storage, knowing the Firestore location can never be changed? | Yes, with a small alert amount; Singapore (ADR-001 Option 1). Ask the client DPO about data outside the Philippines (SA-001 Q11) before production. |
| D4 | **Production in S1:** do you agree that no production project is created and nothing deploys to production during S1? | Yes. Production comes with the R1 go-live, with your approval per deploy. |
| D5 | **Deploy credential:** may CI deploy through keyless Workload Identity Federation, with a deploy service account limited to the roles in section 2.5? The alternative is a service-account key stored as a GitHub secret. | Workload Identity Federation (no key exists to leak) |
| D6 | **CI and shared settings:** do you approve the changes in section 2.6 (the GitHub Actions workflows in section 4 among them), each in the session that makes it? Is the repo's Actions allowance enough for a run on every push? | Yes, when step 0 starts |
| D7 | **Demo promotions:** should every Demo deploy need your approval, enforced as a GitHub Environment reviewer? (WORKFLOW decision 1) | Yes |
| D8 | **Staging auto-deploy:** may a merge to `main` (which you already approve) deploy rules and functions to staging automatically, with no separate approval per deploy? | Yes, as SA-001 §10 says. Production stays per-deploy. |
| D9 | **Email provider:** which provider, and does the HOA own a sending domain? Until you choose, S1 ships invitations by printed slip only and REQ-004 Step 2 isn't scheduled. | Decide when convenient; Step 1 doesn't wait |
| D10 | **Staff 2-step verification** (REQ-001 decision 2): yes or no, before the first staff account goes live? Yes means the Identity Platform upgrade on staging first, plus 1 to 1.5 days. | Decide before go-live. It doesn't block S1 on staging. |
| D11 | **Mutation gate:** the mutation score of the whole mutated set (incremental mode reuses earlier results; in S1 that set is all new code) must be ≥ 85%. Should a lower score fail the branch's CI run, and so block the merge under D18 (as a failing test does), or only be reported until the first Demo? | Block the merge |
| D12 | **Privacy notice:** may S1 go to Demo without REQ-005's privacy notice (S2, held), with fake data only, and with the TC-01 privacy cases waiting for S2? | Yes for Demo. The notice must be live before any real person signs in. |
| D13 | **Guard role on staging:** should `GUARD_ROLE_ENABLED` be on for staging, so QE can test the guard holding page and the `setRole` guard refusal, while production stays off? | On for staging, off everywhere else |
| D14 | **Closing stories in S1:** may REQ-002 and REQ-004 be closed with written exceptions? The exceptions would be REQ-002's payment-based scenarios, which wait for S2 and S3, and REQ-004's email Step 2. Otherwise they stay open until that work lands. | Accept the exceptions in writing, so S1 can go to Demo as a batch |
| D15 | **Lot key:** may Dev build the import now with the key format isolated in one function, and run no real import until the admin office answers decision 2? REQ-003 currently says building waits. | Yes. Only importing real data waits. |
| D16 | **SonarQube:** is the local server running with an `hoa-portal` project, and may its token stay in your user environment (never the repo)? | Yes; Dev checks the gate settings before the first scan |
| D17 | **S1 landing pages:** may the first screen after sign-in be a simple page (greeting, lot, nothing else) until the S3 and R2 dashboards? The BA would give its wording. Should it show the household count TC-03-P7 compares? | Yes to the simple page; BA to give the copy |
| D18 | **Merge gate without pull requests:** do you accept "a branch merges only when its head commit's CI run is green, with the run linked in the merge request to you" (section 6)? And should `main` get branch protection (a shared setting, needing your approval)? | Yes to the rule; branch protection on `main` too |
| D19 | **One wiring list** (section 3.8): do you approve one glob list of wiring files excluded from coverage, mutation and SonarQube alike? It changes the scope of the quality gates, so it needs your explicit approval. | Yes |
| D20 | **Size:** S1 is about 20.25 to 29 build days, against the release plan's 16 to 22.25. Should the release plan and its chart be updated? | Yes |
| D21 | **Approvals scope:** does D6 cover the full section 2.6 list, each item approved in the session that changes it? | Yes |
| D22 | **REQ-003 vs REQ-006 (does the admin office read the audit log?):** the BA proposes, you decide, before S2 builds REQ-006. It doesn't block S1. | **Decided 2026-12-13** (BA's Q1, owner-accepted): yes, the admin office reads household audit records; the rule names admin office, treasurer and board |
| D23 | **`setRole` on staging and Demo:** may Dev run `setRole` against staging for fixture accounts without asking each time? | Yes for staging; per-run approval for Demo |
| N1 | **Board notices before REQ-011 has a screen (r3):** S1 builds REQ-011's `notify()` write path so `setRole` can write board notices (Q11). Nobody can see them until REQ-011 ships in S2, and role changes made in S1 then show in the board's bell. Accept (A), or defer the notices to S2 and keep only the owner alert in S1 (B, H17's notice half waits)? | **Decided 2026-12-13: (a) accept** (owner, verbatim "(a) Accept (Recommended)"). |

### 7.6 SA-001 r7 must cover (before the r7-gated parts of step 5)

From Sol Arch's review (ruling R3). Until r7 is on `main`, `changeOwner`, `memberOf`, `setInviteExpiry`, the removal listener and the invitation slots aren't built.

1. **§3 functions:**
   - `changeOwner`: one transaction, a bound on members per household within the transaction write limit, and C-1's "listed people must match" refusal as the second guard;
   - `setInviteExpiry`: callable, 1–90 days, `seenUpdatedAt`, audit of old → new;
   - `cancelInvite`, `removeMember`, `checkInvite`, and a `createInvites` dry run;
   - the daily clean-up job (`importRuns` older than 30 days, `inviteAttempts` windows), selecting by state, with a heartbeat (L-012).
2. **§4.2 data:**
   - `memberOf/{uid}`: same-transaction writers, back-fill plus count check, and the rules that read it;
   - invites: slot, one active invite per slot, `cancelReason`;
   - households: `linkStatus`, `memberCount`, `inviteExpiresAt`, `searchTokens`, `billedThrough`, `activeSince`;
   - `members.name` and `members.email`, copied once;
   - `lots` readable by the treasurer, the admin office and the board;
   - `users`: drop `phone`; create-only `name`, `email`, `createdAt`; a `privacyAck`-only update; the treasurer read;
   - `staff/{uid}` fields and read rules (section 6.3);
   - `config/settings` invite expiry (written by the callable only) and `config/privacy`;
   - whether `auditActors` is written in S1 (section 6.6).
3. **§8.1 rules helpers:** `isStaff`, `hasRole`, `isMember`, `canReadAuditLog` (M17: admin office, treasurer and board, per D22), the `config/features` read (Q27: members or admin, treasurer, board; guards refused), and the read budget per rule. Decision 9 (c) means no `isActiveMember` helper; r7 says so.
4. **Client flows:** the removal listener (what it watches, where it re-routes); `redeemInvite` refusing when there is no `users/{uid}`; the 15-second give-up.
5. **§3 and §10 tooling:** the test layout and runner (R1); `tests/unit/`; esbuild packaging (R2, section 1.4); the wiring list (section 3.8); the Node runtime; the rules-coverage artefact.
6. **§10 environments and CI:** the Demo project per ADR-006; the WIF identity per ADR-007; `GUARD_ROLE_ENABLED` per project; the HMAC key per project and its rotation rule.
7. **From the owner-accepted BA answers (2026-12-13):** §3 and §8.1 change "refuses to remove the last treasurer" to "refuses any change that leaves no treasurer" (Q9) and state the order transaction → claim → revocation; `setRole` writes board notices in its transaction with deterministic ids (Q11); the forced token refresh on `permission-denied` (Q10); `config/features` and `memberOf/{uid}` in §4.2 (Q27); the §4.2 lot key stays provisional, "commit of real data waits" (Q14), and `lots/{lotKey}` carries `phase` for the preview check; the `setRole` no-op re-run and board-recipient read order (Q11, r3); `canReadAuditLog()` also governs `auditActors` (D22); which path writes the invitation expiry for the admin office and treasurer (Q3: callable only, or rules on REQ-007's closed key list).

---

## Revision history

| Rev | Date | Change |
|---|---|---|
| r0 | 2026-12-13 | First draft (Dev), for Sol Arch review |
| r1 | 2026-12-13 | Sol Arch review (approve with fixes) applied: 29 findings, rulings R1–R7, owner decisions D18–D23, D2 restated, section 7.6 added. Change log below. |
| r2 | 2026-12-13 | Owner decisions recorded (D1–D23, "Accept all (Recommended)"). D22 decided: `canReadAuditLog()` allows admin office, treasurer and board (§6.6, §7.4, D22). Owner-accepted BA answers folded in: Q9, Q10, Q11, Q12, Q27 in §6.3; Q13, Q14 in §6.4; blocked-case table, TD-013, §7.4 item 4, §7.6 item 7, §7.2 r2 note, §0 lot-key line. |
| r3 | 2026-12-13 | Sol Arch review of the r1→r2 changes (approve with fixes) applied, all 15 findings: Status reworded (decisions recorded, plan not yet "APPROVED — FINAL"); D22 tests move to TC-06-D3 early plus an L-004 stale-token check, `auditActors` under the same helper; Q11 no-op re-runs, recipient read order, REQ-011 `notify()` location, alert rate-limit and staging scope; Q10 `onRefusal` outcomes (never sign out offline, one shared refresh); Q12 `sessionStorage` `{uid, view}` limits; Q27 moved to S3; Q14 `lots.phase`, BA count question, go-live control; Q3, Q7, Q8 rows (B19, A11, E1); §2.6 alert policies; I9 and H17 split by layer; size ≈ 21.25 – 30.25; §0 wording; §7.6 item 7 moved after item 6 and extended; Q9 re-run edge case. New owner decision N1. |
| r4 | 2026-12-13 | Owner approval recorded: "APPROVED — FINAL, merge (Recommended)"; N1 = (a). Lessons recorded in `LEARNINGS.md` as L-021 (functions packaging), L-022 (one wiring list) and L-023 (deterministic ids and re-runs; a decision accepted is not a document approved). No other content change. |

### r1 change log (Sol Arch finding → where applied)

| Finding | Where applied |
|---|---|
| 1 | New §3.8 "One wiring list"; §3.2 thresholds line replaced, `coverage.exclude`; §3.3 `mutate`; §4.6 `sonar.coverage.exclusions`; D19 |
| 2 | §2.5 `.gitignore` sentence replaced; committed `functions/.env.<projectId>` check |
| 3 | §4.1 `deploy-staging` `needs` and `if`; §4.2 acceptance item 4 |
| 4 | §6 merge-criteria paragraph replaced; §4.1 mutation row "Blocks"; §3.3 Gate; D11; D18 |
| 5 | New §2.6; §4 intro; §6.0; D6 reworded; D21 |
| 6 | §2.1 Demo row; §7.4 item 5; D2 |
| 7 | §1.4 replaced with the decision; §1.3 tree (`functions/` own lockfile, `lib/index.js`); §6.0 workspaces; §7.1 risk 2 |
| 8 | (a) §3.4 last bullet replaced, `demo-hoa-test-prod` uncertainty, §2.3 note, §6.0 check; (b) §3.2 `include` with `tests/unit/`, §1.3 tree, §4.3 folder list; (c) §3.4 runner bullet, TD-010 fix |
| 9 | §4.1 `paths` row |
| 10 | §1.2 clock-ban row (scope, selectors, `Math.random`); §1.3 tree (`data/clock.js`) |
| 11 | §3.3 Gate; §4.1 mutation row; D11; §4.3 Stryker row (Uncertain, `mutation.json` check) |
| 12 | §4.3 folder-trigger table |
| 13 | §3.6 API bullet (`@dates` second run) and UI `timezoneId` request |
| 14 | `demo-hoa-portal` → `demo-hoa-local` in §2.1, §2.3, §3.4, §5 |
| 15 | §2.5 deploy-identity sentence (ADR-007, one account per project, WIF conditions) |
| 16 | §5 `GUARD_ROLE_ENABLED` local cell |
| 17 | §4.1 `deploy-staging` and `deploy-demo` `concurrency` |
| 18 | §6.3 `staff` paragraph replaced, `staff/{uid}` fields and rules; §7.4 item 2 |
| 19 | §2.4 item 3 (locations check, closes SA-001 A-4) |
| 20 | §6.6 M17 "Further conditions"; D22 |
| 21 | §7.2 r5/r6 row 2 – 2.75 and totals 20.25 – 29.0; §0 size and foundation wording; §7.1 risk 11 |
| 22 | §7.3: TD-008 dropped; TD-009 and TD-010 owner Sol Arch; TD-010 fix |
| 23 | §4.6 `sonar-project.properties` and exact-SHA scan |
| 24 | §1.2 randomness paragraph; §1.3 tree (`inviteCode.js` random port) |
| 25 | §2.2 Auth row |
| 26 | D1 recommendation; §2.4 item 1 aligned to the same role wording |
| 27 | §3.5 NAV-02 retirement condition |
| 28 | §5 Order row (index build time) |
| 29 | §6.0 TC-01-R9 uncertainty |
| R1–R7 | R1 §3.1, §3.4; R2 §1.4; R3 §0, §6.5, §7.6; R4 §6.3, §7.4 item 2; R5 §2.1, D2; R6 §2.5, §2.4 item 3; R7 §6.6 |

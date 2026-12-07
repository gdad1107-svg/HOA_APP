# Tech-debt register

Each entry is a known gap that will cost something on every change if it is left. Every entry has
an owner, an approver, what it costs today, a proposed fix and a definition of done. Entries are
reviewed at each pre-demo SonarQube scan.

Source: the assessment of HOA_APP against the owner's standing engineering practices
(`~/.claude/CLAUDE.md`, set 2026-11-30), made on 2026-11-30 at `main` `280f017`. The worked example
is Dojang Pass (Taekwondo repo, `docs/reports/TECH-DEBT-REGISTER.md`, ADR-001).

**Owner's decision, 2026-11-30, verbatim:** "don't start yet. just log them as tech debt for now".
Every entry below is therefore **logged only**. None is scheduled. The development hold
(no Dev builds until the client deal closes) and the 2026-11-29 pause on HOA work still apply.

**How HOA differs from Dojang Pass:** HOA has no real app code yet; the app is a browser-only
mock-up. Most entries are about setting things up right before the build starts, not about paying
back old shortcuts. There is no backlog of SonarQube issues to triage, no coverage exclusions to
negotiate and no browser tests to retire.

| ID | Title | Owner | Status |
|---|---|---|---|
| TD-001 | Practice rules missing from the team definitions | SA, QE | **Open** |
| TD-002 | No CI, so no failing test can block a deploy | Dev | **Open** |
| TD-003 | No `sonar-project.properties` in the repo | Dev, SA | **Open** |
| TD-004 | Test plans lean on the browser layer | QE | **Open** |
| TD-005 | "Today" hard-coded; date arithmetic in local time | Dev, SA | **Open** |
| TD-006 | Brand variant kept as a full copy of the app | Dev, SA | **Open** |
| TD-007 | DEF-001 / NAV-07: phone layout never applies (pointer) | Dev, QE | **Open** |

---

## TD-001: Practice rules missing from the team definitions

**Status:** **Open**, not started (owner 2026-11-30: log only).
**Owner:** SA (`CODING-STANDARDS.md`), QE (`qe.md`), with Dev (`dev.md`) · **Approver:** owner

**What is missing.** The testing pyramid is already HOA's rule (`.claude/agents/qe.md:129-176`).
These newer practices are not written down anywhere in the repo:
- **Mutation-checked tests.** The only bar is coverage, at 80% of new code (`.claude/agents/dev.md:155`,
  `docs/architecture/CODING-STANDARDS.md:33`). Nothing requires each test to be able to fail, or
  requires at least 85% of deliberate code breaks to be caught.
- **Two time zones.** No rule runs date tests in both Asia/Manila and UTC.
- **"Today" passed in.** Logic is to live in `shared/domain` (CODING-STANDARDS.md:33), but nothing
  forbids reading the clock inside it.
- **CI rules.** No rule that a failing test blocks the deploy, that docs-only pushes skip tests
  and deploy, or that CI fails when a test file won't load or a test folder is empty.

**What it costs today:** nothing yet, because no code is being built. When the build starts,
coverage-only tests can pass without checking anything, and date bugs can hide behind a
single time zone.

**Proposed fix:** a docs change adding the four rules to `qe.md`, `dev.md` and
`CODING-STANDARDS.md`. Reuse Dojang Pass's wording (`docs/TEST-PYRAMID.md`, ADR-001). About half a day.

**Done when:**
1. All four rules are in the three files.
2. CODING-STANDARDS carries the owner's `APPROVED — FINAL`.
3. The change is merged to `main`.

---

## TD-002: No CI, so no failing test can block a deploy

**Status:** **Open**, not started (owner 2026-11-30: log only).
**Owner:** Dev · **Approver:** owner (the CI workflow, the deploy and the Firebase deploy
credential all need the owner's approval in the session that makes the change).

**Today:** there is no `.github/` folder and no deploy pipeline. Tests run only by hand
(`npm run test:ui`). CI is planned in `docs/architecture/SA-001-hoa-portal-firebase-architecture.md:710`:
every branch push runs lint, unit tests, rules tests and a build; a merge to `main` deploys staging.
The plan does not say a failing test blocks the deploy, has no docs-only skip, and has no
empty-folder check.

**What it costs today:** nothing is deployed yet, so nothing is at risk. Without the gate, the
first deploy could ship with red tests.

**Proposed fix:** at S1 Foundation, a GitHub Actions workflow modelled on Dojang Pass's
`.github/workflows/tests.yml`:
- unit tests and emulator rules tests on every branch push (HOA has no pull requests);
- `paths-ignore` for docs;
- the deploy job `needs:` the test job;
- the unit runner set to fail when no tests are found.

Browser tests run when UI files change, and in full once before each Demo. About 1 day.

**Done when:**
1. A push with a failing unit or rules test shows the deploy job skipped. Prove it with a red run
   and a green run.
2. A docs-only push runs no tests and no deploy.
3. An empty test folder fails the run.

---

## TD-003: No `sonar-project.properties` in the repo

**Status:** **Open**, not started (owner 2026-11-30: log only).
**Owner:** Dev (file), SA (gate) · **Approver:** owner (shared server settings)

**Today:** the gate is planned in `docs/architecture/CODING-STANDARDS.md:57-82`: project key
`hoa-portal`, new code only, 80% coverage, no new Blocker, Critical or Major issues, scanned once per
release batch before Demo. That already matches the practice. But there is no
`sonar-project.properties` in the repo. On 2026-11-30 the local server at `http://localhost:9000`
did not answer, so it is not confirmed whether an `hoa-portal` project exists there.

**What it costs today:** nothing until there is code to scan. The first batch scan would have no
settings in version control and no coverage file to read.

**Proposed fix:** add `sonar-project.properties`:
- sources: the app and the functions folder;
- exclusions: `node_modules`, build output, the HTML mock-ups (`index.html`, `gentri-heights/`)
  and `docs/mockups/`;
- coverage: Vitest's `coverage/lcov.info`.

Then check that the server's gate matches CODING-STANDARDS, with overall coverage tracked but not
blocking. About half a day.

**Done when:**
1. The file is on `main`.
2. The first scan reads the coverage file.
3. The server gate's conditions match CODING-STANDARDS line by line.

---

## TD-004: Test plans lean on the browser layer

**Status:** **Open**, not started (owner 2026-11-30: log only).
**Owner:** QE · **Approver:** owner

**Today:** `docs/test-cases/COVERAGE-MAP.md` rows for the triaged plans (TC-01 to TC-04) put about
261 scenarios at Unit, 466 at API and 403 at UI, plus 5 Journey and 25 Manual. That is roughly
**23% Unit, 40% API, 35% UI**, against qe.md's own target of **70 / 20 / 10**.

**What it costs today:** nothing is automated yet. Built as planned, the browser suite would be
the slow, brittle shape qe.md warns about (the Dojang Pass cautionary case).

**Proposed fix:** a QE pass over the coverage map. For each UI row, ask whether a plain function
(Unit) or the emulator (API) can prove the same thing. Keep at UI only what a browser alone can
show, plus one screen check that the result is displayed. Logic that could only be tested at UI
is filed to Dev and SA as a design finding. About 1 day for TC-01 to TC-04, then part of every
QE triage.

**Done when:**
1. The map's Shape table is recomputed.
2. UI is at or below about 15% of rows for the triaged plans, or each remaining excess row has a
   written reason.
3. Every UI row that moved down names its new layer.

---

## TD-005: "Today" hard-coded; date arithmetic in local time

**Status:** **Open**, not started (owner 2026-11-30: log only).
**Owner:** Dev (build), SA (design) · **Approver:** owner

**Today (mock-up):**
- `index.html:372` fixes the date as a global, `const TODAY='2026-11-27'`. Functions read it
  directly: bill status at `index.html:419`, pass status at `index.html:1116`.
- `addDays` at `index.html:397` uses local-time `Date`, so the result can differ by a day between
  a Manila machine and a UTC CI runner.
- The scheduled jobs are planned to run in Asia/Manila time (SA-001:137).

**What it costs today:** nothing in the mock-up. If these functions are ported as they are, date
logic can't be tested for "any day", and tests may pass locally and fail in CI (or the other way
round).

**Proposed fix:** when the mock-up logic is ported to `shared/domain` at S1, pass "today" in as a
plain value. Do date arithmetic on calendar dates (year, month, day) or in UTC with an explicit
Asia/Manila conversion. Test in both time zones. The first functions to port, highest risk first:
- money: payment allocation (`index.html:1034-1043`), bill status and balance (415-425), amount in
  words on the receipt (1044-1050), collections and fund totals (429-440), peso rounding (385, 900);
- dates: `dueDate` (396), `addDays` (397), guest-pass status (1116).

**Done when:**
1. No module in `shared/domain` reads the clock.
2. Every date test passes in Asia/Manila and UTC.
3. Mutation checks on these modules catch at least 85% of breaks.

---

## TD-006: Brand variant kept as a full copy of the app

**Status:** **Open**, not started (owner 2026-11-30: log only).
**Owner:** Dev (build), SA (design) · **Approver:** owner

**Today:** `gentri-heights/index.html` (1,508 lines) is a full copy of `index.html` (1,502 lines).
They differ in only about 68 lines: title, colour tokens, logo and brand text. Every fix to the
mock-up has to be made twice. The Playwright projects already run one spec against both builds
(`playwright.config.js`).

**What it costs today:** double edits to the mock-up, and the risk that the two copies drift
apart. When the mock-up is ported, the same copy would mean double SonarQube duplication (the gate
allows at most 3%).

**Proposed fix:** in the real app, keep one codebase with brand settings per site (name, colour
tokens, logo), read at start-up. Until then, change both mock-up files in the same commit. This is
part of S1's app shell, with no separate effort if it's done at the port.

**Done when:**
1. The real app has one source with per-brand settings.
2. The duplication check shows no brand copy.

---

## TD-007: DEF-001 / NAV-07: phone layout never applies (pointer)

**Status:** **Open**, not started (owner 2026-11-30: log only).
**Owner:** Dev (fix), QE (re-verify) · **Approver:** owner

This is a pointer. The defect itself is tracked in
`docs/defects/DEF-001-no-viewport-meta-phone-layout-never-applies.md`.

**Today:** the mock-up has no viewport meta tag, so phones get a shrunken desktop page. Playwright
NAV-07 (`tests/specs/ui/navigation.spec.js`, project `mobile`) fails because of it, and NAV-08 is
waiting on a re-check (`docs/test-cases/COVERAGE-MAP.md`).

**What it costs today:** a known red test in every full run, and phone users (homeowners, guards)
can't use the mock-up comfortably.

**Proposed fix:** see DEF-001. It is an app change, so it waits for the development hold to lift.

**Done when:** DEF-001 is Closed by QE, and NAV-07 and NAV-08 pass.

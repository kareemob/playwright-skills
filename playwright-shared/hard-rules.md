# Hard Rules

These rules are **absolute**. Both skills apply them: `playwright-write-tests` follows them when writing code, and `playwright-review-tests` reports every break as a finding.

- Every rule has an ID. Cite the ID in code comments, review findings, and answers.
- Where a rule allows an exception, the exception is part of the rule. Anything outside the stated exception is a violation.
- **Precedence:** if a file in `references/` disagrees with this file, **this file wins**.
- Project-specific choices (folder layout, file names, naming) are not here. They live in `conventions.md`.

---

## PLAN: What to test, and where

| ID | Rule | Reference |
|---|---|---|
| PLAN-01 | MUST automate only flows that someone would report if they broke. NEVER automate every validation message, visual details (colors, spacing), or third-party widgets in E2E. | `12-what-to-automate.md` |
| PLAN-02 | MUST decide API, UI, or hybrid before writing a test. A scenario with no shape on the screen (data correctness, validation rules, permissions, status codes) MUST be tested via the API. | `13-hybrid-testing-api-vs-ui.md` |
| PLAN-03 | MUST use the UI only to prove the user can do something: the element renders, is clickable, the frontend calls the endpoint, the message reaches the user. | `13-hybrid-testing-api-vs-ui.md` |
| PLAN-04 | A hybrid test MUST follow this order: set up via API → act and verify on screen → confirm via API. NEVER confirm via the API before verifying the screen. | `13-hybrid-testing-api-vs-ui.md` |
| PLAN-05 | Setup steps that aren't what the test checks MUST NOT go through screens. Set up via the API. | `api-testing/01-why-api-testing-in-playwright.md` |
| PLAN-06 | MUST build tests from least dependent to most dependent (Login first). | `12-what-to-automate.md` |
| PLAN-07 | A test is "done" only when it passes in parallel, passes twice in a row without manual cleanup, passes on CI, its failure is clear from its title, and someone else can read it without explanation. | `12-what-to-automate.md` |

## LOC: Locators

| ID | Rule | Reference |
|---|---|---|
| LOC-01 | MUST choose locators in this order: `getByRole` → `getByLabel` → `getByPlaceholder` / `getByText` → `getByTestId` → CSS. A lower option is allowed only when every higher option is impossible for that element. | `10-locator-strategy.md` |
| LOC-02 | NEVER use XPath. | `10-locator-strategy.md` |
| LOC-03 | A locator MUST describe what the element does for the user, NEVER its position in the DOM. NEVER long CSS chains (`div > div > form > button`). | `10-locator-strategy.md` |
| LOC-04 | NEVER select by order (`nth()`, `first()`, `last()`, `:nth-child`) unless "the first/last/nth" is the actual requirement (for example "open the first search result"). Use `.filter({ hasText })` or `.filter({ has })` instead. | `11-strict-mode.md` |
| LOC-05 | A strict mode violation MUST be fixed by narrowing: by name first, then by context (chaining + `filter`). NEVER silence it with `first()`. | `11-strict-mode.md` |
| LOC-06 | If a stable locator is impossible because the element has no role, name, or label, MUST add a `data-testid` to the frontend code (if writable) instead of using CSS. | `10-locator-strategy.md` |
| LOC-07 | Elements inside an iframe MUST be reached with `frameLocator`. | `actions/02-dialogs-iframes-new-tabs.md` |
| LOC-08 | NEVER guess a locator. Every locator MUST be confirmed from frontend source code or a UI reference document (see Prerequisites in each skill). | `10-locator-strategy.md` |

## WAIT: Waiting and assertions

| ID | Rule | Reference |
|---|---|---|
| WAIT-01 | NEVER `waitForTimeout` in committed code. Wait for the real condition instead. | `05-auto-waiting-web-first-assertions.md` |
| WAIT-02 | NEVER `waitUntil: 'networkidle'`. Wait for the element or result you check. | `09-waiting-and-load-states.md` |
| WAIT-03 | MUST use web-first assertions on locators (`await expect(locator).toBeVisible()`). NEVER assert on a fetched value of a UI element (`expect(await locator.isVisible())`, `expect(await locator.textContent())`). | `05-auto-waiting-web-first-assertions.md` |
| WAIT-04 | After a click that navigates, MUST wait with `waitForURL` (to continue) or assert with `toHaveURL` (to verify). | `09-waiting-and-load-states.md` |
| WAIT-05 | `waitForResponse`, `waitForEvent('page')`, and `page.on/once('dialog')` MUST be set up **before** the action that triggers them. | `09-waiting-and-load-states.md`, `actions/02-dialogs-iframes-new-tabs.md` |
| WAIT-06 | For a single slow case, MUST use `{ timeout }` on that call or `test.slow()`. NEVER raise the global timeout for one case. | `configs/02-playwright-timeouts.md` |
| WAIT-07 | Before raising any timeout, MUST read the Call log. A message like `element is not enabled` or `intercepts pointer events` is not a timing problem. | `configs/02-playwright-timeouts.md`, `actions/01-actionability-checks.md` |

## ACT: Actions

| ID | Rule | Reference |
|---|---|---|
| ACT-01 | MUST use `fill` for typing. `pressSequentially` only for fields that react to each keystroke (search, suggestions). NEVER `type` (deprecated). | `actions/03-actions-reference.md` |
| ACT-02 | MUST use `check` / `uncheck` for checkboxes and radios, NEVER `click`. | `actions/03-actions-reference.md` |
| ACT-03 | `selectOption` MUST be used only on a native `<select>`. Styled dropdowns MUST be clicked (trigger, then option). | `actions/03-actions-reference.md` |
| ACT-04 | `setInputFiles` MUST target the `input[type=file]` itself, not the visible button. | `actions/03-actions-reference.md` |
| ACT-05 | NEVER `force: true` unless the same line has a comment stating why it is necessary. First wait for the blocker to disappear or close it. | `actions/01-actionability-checks.md` |
| ACT-06 | Dialogs MUST be handled explicitly with `page.on('dialog')` or `page.once('dialog')` (Playwright dismisses them by default). | `actions/02-dialogs-iframes-new-tabs.md` |
| ACT-07 | If only a link's destination matters, MUST assert its `href` instead of opening a new tab. | `actions/02-dialogs-iframes-new-tabs.md` |
| ACT-08 | NEVER `scrollIntoViewIfNeeded` before an action (actions scroll on their own), except to trigger scroll-dependent behavior like lazy loading. | `actions/03-actions-reference.md` |

The actionability checks each action runs are defined by the per-action table in `actions/01-actionability-checks.md`. Where `05-auto-waiting-web-first-assertions.md` lists the checks more generally, the per-action table is authoritative.

## STR: Structure and organization

| ID | Rule | Reference |
|---|---|---|
| STR-01 | NEVER CSS selectors inside spec files. | `02-automation-project-structure.md` |
| STR-02 | If a screen is used by more than one spec, its locators MUST live in a Page Object, NEVER in the specs. A screen used by exactly one spec MAY keep `getBy*` locators in that spec. | `02-automation-project-structure.md`, `page-object-model/01-why-page-object-model.md` |
| STR-03 | MUST use at most two levels of `describe`. Needing a third level means a new file. | `07-organizing-test-suite.md` |
| STR-04 | A spec file MUST hold at most 12 tests and MUST be split by feature, not by page. | `07-organizing-test-suite.md` |
| STR-05 | A test title MUST be a full sentence in the user's language that explains the failure on its own. | `07-organizing-test-suite.md` |
| STR-06 | `test.step` MUST be used only for multi-phase flows, each step covering more than two lines, titled in the user's language. NEVER one step per line. | `07-organizing-test-suite.md` |
| STR-07 | Every test MUST be atomic: it creates its own data and cleans it up. NEVER depend on another test's data or on run order. | `08-fixtures-instead-of-hooks.md` |
| STR-08 | Test data created by a test MUST stay inside the test or its fixture. Shared static data only for true constants. | `02-automation-project-structure.md` |

## FIX: Fixtures, hooks, and helpers

| ID | Rule | Reference |
|---|---|---|
| FIX-01 | Setup repeated across files MUST be a fixture. Setup used by every test in one file only MAY be a `beforeEach` in that file. | `08-fixtures-instead-of-hooks.md`, `page-object-model/03-pom-vs-fixtures-vs-helpers.md` |
| FIX-02 | Setup that needs cleanup MUST be a fixture, with cleanup after `use()`. NEVER rely on an `afterEach` for cleanup of data a fixture created. | `08-fixtures-instead-of-hooks.md` |
| FIX-03 | `beforeAll` and `scope: 'worker'` MUST be used only for read-only or truly constant data. | `07-organizing-test-suite.md`, `08-fixtures-instead-of-hooks.md` |
| FIX-04 | Page Objects MUST be provided to tests through fixtures, NEVER constructed with `new` inside every test. | `page-object-model/03-pom-vs-fixtures-vs-helpers.md` |
| FIX-05 | A helper MUST be pure logic: no `page`, no `request`, no browser. A function that takes `page` MUST move to a Page Object or a fixture. | `page-object-model/02-framework-structure.md` |
| FIX-06 | NEVER a catch-all `utils.ts`. | `page-object-model/02-framework-structure.md` |

## POM: Page Object Model

| ID | Rule | Reference |
|---|---|---|
| POM-01 | A Page Object MUST contain only knowledge of its own screen. NEVER login, data generation, or API calls inside it. | `page-object-model/03-pom-vs-fixtures-vs-helpers.md` |
| POM-02 | Assertions MUST stay in the test. A Page Object returns locators, NEVER asserts. | `page-object-model/03-pom-vs-fixtures-vs-helpers.md` |
| POM-03 | A Component MUST take a root `Locator`, NEVER `page`. | `page-object-model/02-framework-structure.md` |
| POM-04 | `BasePage` MUST contain only what applies to every page without exception. | `page-object-model/02-framework-structure.md` |
| POM-05 | MUST prefer composition: a page owns its Components. NEVER deep inheritance chains to share parts of the UI. | `page-object-model/02-framework-structure.md` |
| POM-06 | A page that grows large MUST be split into Components, NEVER grown into a God Object. | `page-object-model/01-why-page-object-model.md` |
| POM-07 | Abstract on the third repetition, NEVER before. A two-line test does not get a Page Object. | `page-object-model/01-why-page-object-model.md` |
| POM-08 | Page Object methods that hide several steps MUST wrap them in `test.step`. | `page-object-model/01-why-page-object-model.md` |

## API: API testing and auth

| ID | Rule | Reference |
|---|---|---|
| API-01 | MUST assert responses with `await expect(res).toBeOK()`. NEVER `expect(res.ok()).toBeTruthy()`. | `api-testing/02-request-fixture-reference.md` |
| API-02 | Query strings MUST use `params`. NEVER build them by hand. | `api-testing/02-request-fixture-reference.md` |
| API-03 | `json()`, `text()`, `body()` MUST be awaited. `status()`, `ok()`, `headers()` are not. | `api-testing/02-request-fixture-reference.md` |
| API-04 | A context from `playwright.request.newContext()` MUST set its own `baseURL` and MUST be disposed. | `api-testing/02-request-fixture-reference.md`, `api-testing/03-auth-tokens.md` |
| API-05 | `failOnStatusCode: true` MUST be used in setup steps and API clients, NEVER in the request a test is verifying. | `api-testing/02-request-fixture-reference.md` |
| API-06 | Tokens MUST be sent as `Authorization: Bearer <token>` and MUST be generated at runtime in a fixture. NEVER a token in `playwright.config` or in a stored file reused between runs. | `api-testing/03-auth-tokens.md` |
| API-07 | Retry on 401 MUST happen at most once, by regenerating the token, inside the API client only. | `api-testing/03-auth-tokens.md` |
| API-08 | Repeated requests MUST live in API clients. Data shapes MUST be typed models, NEVER `any`. | `api-testing/01-why-api-testing-in-playwright.md` |
| API-09 | Use Playwright only for APIs that are part of the journey under test. NEVER use it for load testing or contract testing. | `api-testing/01-why-api-testing-in-playwright.md` |

## AUTH: Session reuse

| ID | Rule | Reference |
|---|---|---|
| AUTH-01 | UI login MUST be skipped with `storageState` produced by a `setup` project plus `dependencies`, preferably via the API. | `api-testing/04-storage-state.md`, `configs/03-projects-multi-browser-strategy.md` |
| AUTH-02 | State MUST be saved only after login is confirmed (`waitForURL` or an equivalent assertion). | `api-testing/04-storage-state.md` |
| AUTH-03 | State MUST be regenerated on every run. One state file per role. | `api-testing/04-storage-state.md` |
| AUTH-04 | Login, register, logout, and password-change tests MUST clear the state with `test.use({ storageState: { cookies: [], origins: [] } })`. | `api-testing/04-storage-state.md` |

## ANN: Annotations and tags

| ID | Rule | Reference |
|---|---|---|
| ANN-01 | `skip` only when the environment is unsuitable; `fixme` when the test is broken; `fail` for a known bug. NEVER `skip` a broken test. | `06-test-annotations-reference.md` |
| ANN-02 | NEVER commit `test.only`. The config MUST set `forbidOnly: !!process.env.CI`. | `06-test-annotations-reference.md` |
| ANN-03 | Conditional annotations MUST be the first statement in the test, before any `await`, with a written reason. | `06-test-annotations-reference.md` |
| ANN-04 | Tags are for selective runs; annotations are for report information. NEVER store a ticket link in a tag. | `06-test-annotations-reference.md` |
| ANN-05 | `mode: 'serial'` MUST be used only when tests truly depend on order and no other design is possible. | `06-test-annotations-reference.md` |

## CFG: Configuration and timeouts

| ID | Rule | Reference |
|---|---|---|
| CFG-01 | MUST set `trace: 'on-first-retry'`, `screenshot: 'only-on-failure'`, `video: 'retain-on-failure'`. | `configs/04-playwright-config-complete-reference.md` |
| CFG-02 | `retries` MUST be 0 locally and enabled on CI only. NEVER raise retries to hide flaky tests. | `configs/01-playwright-config-map.md` |
| CFG-03 | MUST set `fullyParallel: true` and limit `workers` on CI. | `configs/01-playwright-config-map.md` |
| CFG-04 | The test `timeout` MUST be clearly larger than `expect.timeout`, `actionTimeout`, and `navigationTimeout`. | `configs/02-playwright-timeouts.md` |
| CFG-05 | MUST set `baseURL` and use relative paths in `goto` and requests. | `configs/01-playwright-config-map.md` |
| CFG-06 | NEVER `headless: false` in the config. Use `--headed` from the CLI. | `configs/04-playwright-config-complete-reference.md` |
| CFG-07 | Changing settings for one file or group MUST use `test.use`, NEVER edits to the global config. | `06-test-annotations-reference.md` |

## CI: Continuous integration

| ID | Rule | Reference |
|---|---|---|
| CI-01 | MUST run `npx playwright install --with-deps` on CI. | `configs/05-playwright-github-actions.md` |
| CI-02 | Report upload MUST run with `if: ${{ !cancelled() }}`. | `configs/05-playwright-github-actions.md` |
| CI-03 | Every job MUST set `timeout-minutes`. Sharded jobs MUST set `fail-fast: false`, use the `blob` reporter, upload each shard's blob report as an artifact, and merge them in a final job. | `configs/05-playwright-github-actions.md` |
| CI-04 | Run Chromium on every PR and all browsers on a nightly schedule, unless the product's audience requires another browser on every PR. | `configs/03-projects-multi-browser-strategy.md` |

## SEC: Secrets

| ID | Rule | Reference |
|---|---|---|
| SEC-01 | NEVER credentials, tokens, or API keys in code or committed files. They MUST come from `.env` locally and CI secrets on CI. | `api-testing/03-auth-tokens.md` |
| SEC-02 | `.env` and `playwright/.auth/` MUST be in `.gitignore`. `.env.example` (names only, no values) MUST be committed. | `02-automation-project-structure.md` |

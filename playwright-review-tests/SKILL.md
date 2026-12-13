---
name: playwright-review-tests
description: Review existing Playwright + TypeScript tests, Page Objects, fixtures, API clients, config, or CI workflows against a fixed set of absolute rules and report every violation with its rule ID, location, and fix. Use when the user asks to review, audit, check, or lint Playwright tests or a Playwright framework, or asks why a Playwright test is flaky or badly structured.
---

# Playwright: Review Tests

Reviews Playwright code against `../playwright-shared/hard-rules.md`. Every break of a hard rule is a finding. Project conventions from `../playwright-shared/conventions.md` are checked too, as a separate category.

## Argument

A file, a folder, a glob, a PR or diff, or "the whole suite". If nothing is given, ask what to review.

## Prerequisites: exposure to the frontend

Most rules can be checked from the test code alone. Locator rules can't be fully verified without knowing the real UI:

- With frontend source code or a UI reference document (paths from `conventions.md`, "Project knowledge sources"): verify that each locator's role, name, or label actually exists, and whether a better option is available (LOC-01).
- Without either: still check LOC-02 to LOC-05 from the code, but mark LOC-01, LOC-06, and LOC-08 findings as **unverified** and say what access would confirm them.

## Steps

1. **Load the rules.** Read `../playwright-shared/hard-rules.md` and `../playwright-shared/conventions.md` in full.

2. **Collect the scope.** Specs, plus everything they depend on: fixtures, Page Objects, Components, helpers, API clients, models, `playwright.config.ts`, CI workflows, `.gitignore`, `.env.example`.

3. **Check every file against every applicable category.**

   | Code | Categories to check |
   |---|---|
   | Specs | PLAN, LOC, WAIT, ACT, STR, ANN, AUTH-04 |
   | Page Objects, Components | POM, LOC, ACT, WAIT-03, POM-02 |
   | Fixtures, hooks, helpers | FIX, API-06, AUTH, STR-07 |
   | API clients, models, API specs | API, SEC-01 |
   | `playwright.config.ts` | CFG, ANN-02, AUTH-01 |
   | CI workflows | CI, SEC-01 |
   | Repo files | SEC-02, conventions layout and naming |

4. **Check behavior that only shows at runtime, if the suite can run.** Run the reviewed specs twice, and once with `fullyParallel` (PLAN-07). A test that fails the second run or in parallel breaks STR-07.

5. **Look for patterns, not only lines.** For example: the same locator in several specs (STR-02), setup through screens before every test (PLAN-05), a Page Object that logs in (POM-01), one huge Page Object (POM-06).

6. **Don't change code** unless the user asks for fixes. If asked, fix following the same rules, then re-review the changed files.

## Output

One findings table, most severe first:

| # | Rule | File:line | Problem | Fix |
|---|---|---|---|---|
| 1 | WAIT-01 | `tests/e2e/todos-create.spec.ts:24` | `waitForTimeout(3000)` before the assertion | Remove; the `toBeVisible()` assertion already waits |

Severity order: SEC → PLAN and STR-07 (wrong or non-atomic tests) → WAIT and LOC (flakiness) → everything else → conventions.

Then:
- **Summary counts** per category.
- **Unverified findings**, if frontend access was missing.
- **Conventions findings** in a separate short table, labeled as project conventions, not hard rules.
- If there are no findings, say so, and list what was checked.

## References

`../playwright-shared/index.md` maps each rule area to the reference article that explains it. Link the relevant article in a finding when the fix needs explanation.

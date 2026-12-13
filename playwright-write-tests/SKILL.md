---
name: playwright-write-tests
description: Write Playwright + TypeScript tests (UI, API, or hybrid), Page Objects, Components, fixtures, and API clients that follow a fixed set of absolute rules. Use when the user asks to write, add, automate, or generate a Playwright test, spec, Page Object, fixture, or API test, or to automate a feature, page, or story with Playwright.
---

# Playwright: Write Tests

Writes Playwright tests that follow `../playwright-shared/hard-rules.md` without exception, in the project's own layout from `../playwright-shared/conventions.md`.

## Prerequisites: exposure to the frontend

Locator rules (LOC-01, LOC-06, LOC-08) need real roles, labels, and accessible names. Before writing any UI code, find one of these, in this order (paths come from `conventions.md`, "Project knowledge sources"):

1. **Frontend source code.** Read the component for each element. If an element has no role, name, or label, add a `data-testid` to the source (LOC-06).
2. **A UI reference document** in the project's knowledge base.
3. **Neither available.** Stop before writing UI locators. Say which elements you couldn't confirm and ask for access to the frontend code or a UI reference. NEVER guess a locator (LOC-08). API-only tests can still be written.

## Steps

1. **Load the rules.** Read `../playwright-shared/hard-rules.md` and `../playwright-shared/conventions.md` in full. Conventions decide file paths, names, and imports; hard rules decide everything else.

2. **Understand the request.** Identify the feature, page, or story. If the project has a knowledge base or story files, read the relevant ones for business rules. Don't invent behavior the app doesn't have.

3. **Decide what to test and where (PLAN).**
   - Drop scenarios that PLAN-01 excludes, and say why.
   - For each remaining scenario, decide API, UI, or hybrid (PLAN-02, PLAN-03).
   - Order them from least to most dependent (PLAN-06).
   - Show this as a short table before writing code: scenario, layer, reason.

4. **Check what already exists.** Look for existing Page Objects, Components, fixtures, API clients, and models in the paths from `conventions.md`. Reuse and extend them. Don't create a duplicate.

5. **Write the supporting layers first, only as needed.**
   - API clients and models for setup data (API-08, API-05, API-06).
   - Fixtures for setup and cleanup (FIX-01, FIX-02, FIX-04), including the authenticated context or `storageState` (AUTH-01 to AUTH-04).
   - Page Objects and Components only where STR-02 and POM-07 call for them (POM-01 to POM-08).
   - Helpers only for pure logic (FIX-05, FIX-06).

6. **Write the specs.**
   - Titles per STR-05, structure per STR-03, STR-04, STR-06.
   - Locators per LOC rules, confirmed from the prerequisite source.
   - Actions per ACT rules, waits and assertions per WAIT rules.
   - Hybrid tests in PLAN-04 order.
   - Every test atomic (STR-07).

7. **Touch config or CI only if asked or required**, following CFG and CI rules.

8. **Self-check before delivering.** Go through every hard-rule category against the code you wrote. Fix any break. If a rule cannot be met (for example the frontend can't be changed to add a `data-testid`), stop and explain instead of breaking it.

9. **Run if possible.** If the project and app can run, run the new tests (`npx playwright test <file>`) and run them a second time (PLAN-07). Report the result.

## Output

- The files written or changed, each with a one-line purpose.
- The scenario table from step 3.
- Any element whose locator couldn't be confirmed, and any rule that blocked part of the work.
- Cite rule IDs where a choice might look surprising (for example `// API-05: setup step, fail fast`).

## References

`../playwright-shared/index.md` maps each task to the reference article with the full explanation. Open one only when you need its detail.

# Playwright Skills for Automation

Two AI-assistant skills for Playwright + TypeScript automation, built on one shared set of absolute rules:

| Skill | What it does |
|---|---|
| `playwright-write-tests` | Writes UI, API, and hybrid tests, Page Objects, Components, fixtures, and API clients that follow every hard rule |
| `playwright-review-tests` | Reviews existing tests, framework code, config, and CI against the same rules, and reports each violation with its rule ID and fix |

## How it's organized

```
playwright-write-tests/SKILL.md     ← workflow for writing
playwright-review-tests/SKILL.md    ← workflow for reviewing
playwright-shared/
  hard-rules.md                     ← absolute rules, each with an ID (LOC-01, WAIT-02, …)
  conventions.md                    ← your framework's layout and naming: edit this to adapt
  index.md                          ← task → reference article
  references/                       ← the full articles behind every rule
```

- **Hard rules are universal and absolute.** Both skills apply them; a rule's exception, if any, is written into the rule itself. If a reference article disagrees with `hard-rules.md`, `hard-rules.md` wins.
- **Conventions are yours.** Folder layout, file names, imports, tags, and where project knowledge lives. Change `conventions.md` to match your framework; the skills follow it.
- **The skills stay small.** Each `SKILL.md` is a procedure. Rules and explanations are read only when needed.

## Install

Copy the three folders into your project's skills directory. For Claude Code:

```
your-project/
  .claude/skills/
    playwright-write-tests/
    playwright-review-tests/
    playwright-shared/
```

All three must sit side by side: both skills read `../playwright-shared/`.

## Adapt to your framework

1. Open `playwright-shared/conventions.md`.
2. Replace the folder layout, naming, tags, and knowledge-source paths with your project's.
3. Leave `hard-rules.md` as is.

## Requirement: exposure to frontend code

The locator rules need the real roles, labels, and accessible names of the UI. For best results the skills need one of:

1. **Frontend source code** in the project (also lets the skill add a `data-testid` when an element has no accessible name), or
2. **A UI reference document** in the project's knowledge base, listing pages, elements, and locators.

Without either, `playwright-write-tests` won't guess locators and asks for access instead, and `playwright-review-tests` marks locator findings as unverified.

## Combining with a project knowledge base

The skills know *how* to write Playwright tests. A project knowledge base knows *what* the application is: business rules, API shapes, UI structure. List its paths in `conventions.md` under "Project knowledge sources" and the skills read it for app facts.

## Known gaps in the references

These are resolved by `hard-rules.md`, but the reference articles still show the older text:

| Topic | Reference | Resolved by |
|---|---|---|
| Actionability checks for `fill` listed generally | `05-auto-waiting-web-first-assertions.md` | ACT note: the per-action table in `actions/01-actionability-checks.md` is authoritative |
| Locators inside specs | `02-automation-project-structure.md` vs `page-object-model/01-why-page-object-model.md` | STR-01, STR-02 |
| Folder layout differs between articles | `02-automation-project-structure.md`, `page-object-model/02-framework-structure.md`, `api-testing/03-auth-tokens.md` | `conventions.md` |
| Login-via-API setup uses `expect(res.ok())` and no `baseURL` | `api-testing/04-storage-state.md` | API-01, API-04 |
| Sharding example skips uploading each shard's blob report | `configs/05-playwright-github-actions.md` | CI-03 |

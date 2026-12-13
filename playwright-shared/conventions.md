# Conventions

This is the file you edit to adapt the skills to your framework.

Hard rules (`hard-rules.md`) are universal and never change. Conventions are choices that differ between teams: where files go, what they're called, how things are named. Both skills read this file before writing or reviewing anything, and treat it as the project's standard.

**To adapt:** change the values below to match your project. If your project already has a different layout, describe it here instead of moving files.

---

## Folder layout

```
tests/
  e2e/                 # UI and hybrid specs
  api/                 # API-only specs
pages/                 # Page Objects (one class per screen)
components/            # Components (take a root Locator)
fixtures/
  index.ts             # extended `test` and `expect`, exported from one place
api/
  clients/             # API clients (authClient, todoClient, ...)
  models/              # typed data shapes (User, Todo, ...)
helpers/               # pure functions only (no page, no request)
data/                  # shared constants only
playwright/.auth/      # storageState files (git-ignored)
playwright.config.ts
.env                   # git-ignored
.env.example           # committed, names only
```

## Imports

- Specs import `test` and `expect` from `fixtures/index.ts`, never directly from `@playwright/test`.

## Naming

| Item | Style | Example |
|---|---|---|
| Spec files | kebab-case, `.spec.ts` | `todos-create.spec.ts` |
| Setup files | kebab-case, `.setup.ts` | `auth.setup.ts` |
| Page Objects | PascalCase + `Page` | `TodosPage.ts` |
| Components | PascalCase + `Component` | `TodoItemComponent.ts` |
| API clients | camelCase + `Client` | `todoClient.ts` |
| Models | PascalCase | `Todo.ts` |
| Test titles | full sentence, user language | `deleting a todo removes it from the list` |

## Tags

| Tag | Meaning |
|---|---|
| `@smoke` | critical paths |
| `@regression` | everything else |
| `@slow` | tests that take noticeably longer |

## Project knowledge sources

Where the skills look for facts about the application under test, in order. Edit the paths to match your project.

| Order | Source | Used for |
|---|---|---|
| 1 | Frontend source code (for example `src/`) | real roles, labels, accessible names, adding `data-testid` |
| 2 | `knowledge-base/` (for example a UI reference document) | locators and business rules when source isn't available |
| 3 | API reference (for example `knowledge-base/08-backend-and-apis.md` or an OpenAPI file) | endpoints, request and response shapes |

## Language

- Test titles and `test.step` titles: English.

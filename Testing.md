# Testing

## Running tests

```bash
npm test              # unit tests (Vitest, watch mode)
npm run test:e2e      # E2E tests (Playwright)
```

Playwright spins up the dev server automatically via `playwright.config.js` — you don't need to start it separately.

## Unit tests

**Tool:** Vitest + Vue Test Utils  
**Location:** `tests/unit/`  
**Environment:** jsdom

Tests are organised by feature, and each feature folder contains exactly two files:

| File | What it tests |
|------|--------------|
| `composable.test.js` | The composable in isolation — calls functions directly, checks reactive state |
| `components.test.js` | The component in isolation — mocks the composable, tests rendering and events |

These two styles are **incompatible and must never be mixed in the same file**:

- `composable.test.js` calls `vi.resetModules()` between tests to get a fresh module singleton each time
- `components.test.js` calls `vi.mock(...)` to replace the composable entirely

### Feature coverage

| Folder | What's tested |
|--------|--------------|
| `task-management/` | Add, delete, complete tasks |
| `task-movement/` | Arrow buttons, move to specific column |
| `task-editing/` | Edit form pre-filling, saving, cancelling |
| `subtasks/` | Add, remove, toggle subtasks |
| `energy/` | Energy selector, over-capacity logic |
| `persistence/` | localStorage round-trip, data migration |
| `celebration/` | Messages, timer behaviour, popup component |
| `encouragement/` | Messages, timer behaviour, toast component |
| `tough-love/` | Messages, timer behaviour, toast component, mutual dismissal with encouragement |
| `settings/` | Panel structure, About modal, close behaviour |

### Setup

`tests/unit/setup.js` clears `localStorage` before each test so composable tests start with a clean slate.

## E2E tests

**Tool:** Playwright (Chromium)  
**Location:** `tests/e2e/`

Each test file clears `localStorage` and reloads the page in `beforeEach` so tests are fully independent.

### Spec files

| File | Coverage |
|------|---------|
| `layout.spec.js` | Page structure, column headers, default state |
| `task-management.spec.js` | Add, delete, complete, celebration popup |
| `task-editing.spec.js` | Edit title, energy, dates, subtasks |
| `task-movement.spec.js` | Arrow buttons, drag and drop |
| `energy.spec.js` | Over-capacity filtering, reactive updates |
| `persistence.spec.js` | Tasks, edits, moves, energy surviving reload |
| `history.spec.js` | Panel opens, chart renders, best-week message |
| `settings.spec.js` | Cog icon, About modal, close buttons |
| `encouragement.spec.js` | Button, toast appearance, dismiss, mutual dismissal with tough love |
| `tough-love.spec.js` | Button, toast appearance, dismiss, mutual dismissal with encouragement |

### Helpers

`tests/e2e/helpers.js` exports shared Playwright utilities:

```js
addTask(page, column, title, options)  // fills and submits the add-task form
taskCard(page, title)                  // locates a card by title
openEdit(page, title)                  // clicks the edit icon on a card
```

## CI

Three parallel jobs run on every push and pull request (`.github/workflows/ci.yml`):

| Job | Command |
|-----|---------|
| Unit tests | `npm test -- --run` |
| E2E tests | `npm run test:e2e` (installs Chromium) |
| Build check | `npm run build` |

All three must pass before a PR can merge.

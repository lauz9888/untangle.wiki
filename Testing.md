# Testing

## Running tests

```bash
npm test              # unit tests (Vitest, watch mode)
npm run test:e2e      # E2E tests (Playwright)
```

Playwright spins up the dev server automatically — you don't need to start it separately.

## Coverage approach

The test suite has two levels with distinct responsibilities:

**Unit tests** verify isolated logic and component rendering. They're fast (seconds) and precise — each test covers one behaviour. Composable tests call functions directly and assert on reactive state. Component tests mock the composable entirely and assert on what the template renders or emits. Neither touches a real browser.

**E2E tests** verify complete user workflows in a real browser. They're the only layer that can test drag-and-drop, real auto-dismiss timers, `localStorage` surviving a page reload, and the interaction between multiple components at once.

The split means: if a task's energy comparison logic breaks, a unit test catches it in milliseconds. If a button renders but isn't wired up to do anything, only an E2E test catches it.

## Unit tests

**Location:** `tests/unit/`  
**Tool:** Vitest + Vue Test Utils (jsdom)

Each feature folder contains exactly two files — this split is intentional and the two styles must not be mixed:

| File | Approach | What it tests |
|------|----------|--------------|
| `composable.test.js` | Calls `vi.resetModules()` between tests for a fresh singleton | Business logic: state mutations, filtering, validation, timers |
| `components.test.js` | Calls `vi.mock(...)` to replace the composable | Rendering: correct output given props/state, user events |

### What's covered

| Folder | Behaviours tested |
|--------|------------------|
| `task-management/` | Add with all fields, delete, complete, field trimming and defaults |
| `task-movement/` | Directional moves (+1/−1), move to named column, boundary enforcement |
| `task-editing/` | Edit form pre-fills existing values, save updates task, cancel discards |
| `subtasks/` | Add, delete, toggle; whitespace handling; missing ID safety |
| `energy/` | Over-capacity comparisons across all level pairs; selector toggle on/off |
| `persistence/` | localStorage round-trip; migration adds missing fields to old tasks |
| `celebration/` | 50 unique regular messages; milestone messages (one per milestone day); 3.5s auto-dismiss for regular, 5s for milestones; timer resets on re-trigger; milestone vs regular branching in `TaskCard` |
| `encouragement/` | 100 unique messages; 5s auto-dismiss; manual dismiss |
| `tough-love/` | 100 unique messages; click-to-dismiss; mutual dismissal with encouragement |
| `settings/` | About modal opens and closes via button and backdrop |
| `streak/` | First completion sets count to 1; same-day no-op; consecutive day increments; gap resets; streak alive/dead display; weekend, bank holiday, and freeze exclusions individually and combined; settings persistence; midnight rollover; App.vue display rendering; SettingsPanel toggle and date-picker interactions |

### What unit tests don't cover

- Drag-and-drop (requires real browser events)
- `localStorage` surviving a page reload
- Real timer durations (fake timers are used)
- Multi-step workflows across components

## E2E tests

**Location:** `tests/e2e/`  
**Tool:** Playwright (Chromium)

Each spec file clears `localStorage` and reloads the page in `beforeEach` so tests are fully independent.

### Why E2E, even where unit tests already cover the same behaviour

Unit tests verify that the logic is correct in isolation. E2E tests verify that the logic is actually reachable by a user — that the right handler is wired to the right element, that state changes propagate to the DOM, and that the full chain from interaction to visible outcome works in a real browser.

The overlap is deliberate, not redundant:

- **Wiring gaps.** A unit test can confirm that `completeTask()` emits a celebration event. Only an E2E test confirms that clicking the checkbox on a `TaskCard` calls `completeTask()` at all, and that the celebration popup then appears on screen.
- **Real browser constraints.** Drag-and-drop, touch events, and keyboard focus behaviour cannot be meaningfully faked in jsdom. E2E tests are the only reliable check for `task-movement.spec.js` and `keyboard.spec.js`.
- **Persistence across a page reload.** Unit tests exercise the localStorage read/write functions directly. E2E tests confirm that data written in one page session is correctly read back and rendered after a full browser reload — a different failure mode.
- **Real timers.** Unit tests use fake timers and advance them programmatically. The 5-second auto-dismiss in `encouragement.spec.js`, the 3.5-second regular celebration dismiss, and the 5-second milestone celebration dismiss in `task-management.spec.js` run against the actual clock, catching any timer that was accidentally reset, debounced, or never started.
- **Multi-component interactions.** The mutual-dismissal behaviour between the Encouragement and Tough Love toasts spans two composables and two components. Unit tests cover each side independently; E2E tests are the only layer that catches interference between them in a live page.

The rule of thumb applied here: if the failure mode is "the logic is wrong", a unit test catches it. If the failure mode is "the logic is right but the user can't trigger it", an E2E test catches it.

### What's covered

| File | Behaviours tested |
|------|------------------|
| `layout.spec.js` | Column headers, energy buttons, default state |
| `task-management.spec.js` | Add to each column, delete, complete, celebration popup lifecycle, milestone message on streak milestone, regular message for subsequent completions on milestone day |
| `task-editing.spec.js` | Edit title/energy/dates/subtasks; save and cancel |
| `task-movement.spec.js` | Arrow buttons; drag-and-drop between all column pairs; boundary disabling |
| `energy.spec.js` | Over-capacity class applied and removed reactively |
| `persistence.spec.js` | Tasks, edits, moves, and energy level all survive page reload |
| `history.spec.js` | Panel opens, bar chart renders, best-week callout |
| `settings.spec.js` | Panel and About modal open/close via button and overlay |
| `encouragement.spec.js` | Toast appears, auto-dismisses after 5s, click-to-dismiss, mutual dismissal with tough love |
| `tough-love.spec.js` | Toast appears, click-to-dismiss, mutual dismissal with encouragement |
| `streak.spec.js` | Display renders; increments on completion; same-day no-op; existing streak loaded from storage; dead streak after gap; increments onto existing streak; count survives reload; settings panel UI (all toggles, freeze date picker); settings persist across reload |

### Helpers

`tests/e2e/helpers.js` exports shared utilities used across specs:

```js
addTask(page, column, title, options)  // fills and submits the add-task form
taskCard(page, title)                  // locates a card by title
openEdit(page, title)                  // clicks the edit icon on a card
```

## CI

There are two pipelines. Both must pass before code reaches production.

### Branch pipeline (`.github/workflows/branch.yml`)

Runs on every pull request and push to non-main branches. All jobs run in parallel:

| Job | What it checks |
|-----|---------------|
| Build | `npm run build` — Vite production build |
| Unit tests | `npm test -- --run` — full Vitest suite |
| Coverage gate | `npm run test:coverage` — fails if any threshold drops below 80% |
| E2E tests | `npm run test:e2e` — Playwright functional suite (Chromium) |
| Basic accessibility | `npm run test:e2e -- --project=accessibility` — axe checks; blocks on serious/critical violations |

All five must pass before a PR can merge. A deploy-preview artifact is also uploaded so the branch build can be downloaded for manual testing.

### Main pipeline (`.github/workflows/main.yml`)

Runs on every push to `main`. Nine quality gates must pass before production is touched:

| Job | What it checks |
|-----|---------------|
| Lint / format check | ESLint + Prettier — blocks on any lint error or formatting difference |
| Build | `npm run build` |
| Unit tests | `npm test -- --run` |
| Coverage gate | `npm run test:coverage` — same 80% thresholds |
| E2E tests | `npm run test:e2e -- --project=functional` |
| Accessibility | `npm run test:e2e -- --project=accessibility` — full axe suite |
| Security audit | `npm audit --audit-level=high --omit=dev` — blocks on high/critical vulnerabilities |
| PWA validation | Lighthouse CI — accessibility ≥ 90, best-practices ≥ 90, manifest + service worker gates |
| Documentation check | `node scripts/check-docs.mjs` — README exists and contains required sections |

If any job fails, the CI workflow automatically creates a GitHub issue labelled `bug` linking back to the failed run. If an open issue with the same title already exists, no duplicate is created. After fixing the failure, run the close step (`node scripts/bug-tracker.mjs close`) — or include `Fixes #N` in the commit message so the `post-commit` hook closes it automatically.

Test failures during development (in the `/unit-test-analysis` and `/e2e-test-analysis` pipeline steps, or during `/qa-review`) are tracked the same way — via `/report-bug` with source `unit-test` or `e2e-test` — before the source bug is fixed.

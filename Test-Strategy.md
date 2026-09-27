# Test strategy

Untangle's test suite has three layers — unit, BDD, and e2e — each covering behavior at a
different grain. They're combined into a single statement-coverage number
(`npm run test:coverage:merge`, via `scripts/merge-coverage.mjs`) that gates both CI's
`coverage-merge` job and the pipeline's QA review step; the threshold currently lives in the app
repo's `.claude/STANDARDS.md` (90% at the time of writing). See
[CLAUDE.md](https://github.com/lauz9888/untangle/blob/main/CLAUDE.md)'s "Test organisation"
section for the terse mechanical reference this page expands on narratively.

## The three layers

### Unit (`tests/unit/<feature>/`, Vitest)

Unit tests always come in pairs per feature — e.g. `tests/unit/energy-level/` holds
`composable.test.ts` and `components.test.ts` side by side, and the same split repeats for
`tests/unit/now-next-later/`, `tests/unit/add-task-modal/`, `tests/unit/focus-trap/`, and
`tests/unit/tasks/` (the task data model/store in `useTasks.ts`):

- **`composable.test.ts`** exercises business logic and state transitions in isolation, with no
  component involved. It resets the module under test between cases (`vi.resetModules()`) so
  every test starts from fresh state — this matters because several composables
  (`useEnergyLevel.ts`, the singleton pattern described in CLAUDE.md) hold module-level state that
  would otherwise leak between tests. `tests/unit/energy-level/composable.test.ts` is a good
  example: it drives `useEnergyLevel()` directly, asserting things like "selecting the same level
  twice deselects it" and "the message pools contain exactly 20/50 unique, non-empty strings" —
  logic a browser or a mounted component isn't needed to verify.
- **`components.test.ts`** mocks the composable entirely (`vi.mock(...)`) so the test isolates
  rendering: given a particular composable state, does the component show the right thing, and
  does clicking/typing call the right composable function? `tests/unit/energy-level/components.test.ts`
  mounts `EnergySelector.vue`, `EncourageButton.vue`, `ToughLoveButton.vue`, and
  `ToastNotification.vue` with `@vue/test-utils` against a hand-built mock of `useEnergyLevel`'s
  return value, asserting `aria-pressed` states, button labels, and that clicking calls
  `selectLevel`/`encourageMe`/`toughLove`/`dismissToast` — never touching the real composable
  logic.

The two styles are never mixed in the same file — a `composable.test.ts` never mounts a
component, and a `components.test.ts` never imports the real composable module.

`jest-axe` (registered in `vitest.setup.ts`) additionally scans each meaningfully distinct DOM
state of any new/changed component inside `components.test.ts` — e.g. a toast shown vs. hidden, a
level selected vs. not — scoped to `wcag2a`/`wcag2aa`/`wcag21a`/`wcag21aa` per
`.claude/STANDARDS.md`, with the `color-contrast` rule disabled (jsdom has no real rendering
engine to evaluate contrast against; that check moves to the e2e layer instead).

**Best for:** fine-grained logic correctness, edge cases, isolated component rendering, fast
feedback loops.

### BDD (`features/**/*.feature`, Cucumber.js)

Gherkin scenarios describe user-observable behavior at a coarser grain than unit tests — typically
driving a composable or a mounted component through a scenario, without a full browser. Step
definitions live in `features/step_definitions/` (`energy.steps.ts`, `add-task-modal.steps.ts`,
`task-store.steps.ts`), with shared world/setup in `features/support/world.ts`.

As of a 2026-09 trim (`.workflow/trim-bdd-duplication/` in the app repo; see the matching
`reports/` entry), this layer is deliberately **not** a 1:1 restatement of unit coverage per
composable. Every scenario that duplicated an existing `composable.test.ts` case at identical
single-action/single-assertion grain was removed, including whole feature files that used to cover
energy-level selection, "Encourage me"/"Tough love", toast dismissal, and Now/Next/Later
section-collapse — all of that behavior remains exhaustively covered at the unit layer
(`tests/unit/energy-level/`, `tests/unit/now-next-later/`), so nothing here lost coverage, only a
redundant restatement of it. `energy.steps.ts` survived the trim only because its `Given('a fresh
session', ...)` step is shared `Background` setup for every remaining feature.

What's left is scoped to genuinely multi-step journeys with no unit-level equivalent shape:

- `features/add-task-modal.feature` (5 scenarios) — the modal's open → mutate → request-close →
  confirm/cancel/retry flows: opening pre-selects defaults, confirming a discard clears and
  resets the draft, reopening after a discard starts fresh, cancelling a discard preserves the
  draft, and a blocked Save (date conflict) succeeds once corrected.
- `features/task-management.feature` (1 scenario) — "Tasks added in sequence come back in that
  same order," asserting insertion order on the store's returned array, a property no unit test
  asserts directly (the closest unit case only checks id ordering, not array order).

Everything else that used to live in these two files — plain CRUD (add/reject-empty-name/
toggle-done/remove/update, etc.) and a cross-composable "Save persists to the store" scenario —
turned out to already be covered at the unit layer too: `tests/unit/add-task-modal/
composable.test.ts` has its own `describe('save() persisting to the task store', ...)` block that
imports both `useAddTaskModal` and `useTasks` in the same test, so even that cross-composable check
wasn't BDD-exclusive.

**Best for:** stakeholder-readable acceptance criteria for a narrative sequence of actions and
outcomes that unit tests can't express at the same grain — not a place to restate a single
composable rule that a `composable.test.ts` case already covers just as well.

### E2e (`tests/e2e/`, Playwright)

Real browser, real DOM/CSS. Every test clears `localStorage` and reloads before it runs
(`page.evaluate(() => localStorage.clear())` then `page.reload()` in each spec's `beforeEach`) so
tests are fully independent of one another. Shared page-object-style helpers
(`energyButton`, `toast`, `sectionToggle`, `addTaskModal`, etc.) live in `tests/e2e/helpers.ts`.
`playwright.config.ts` builds and serves the app itself before the suite runs, so there's no need
for a separately-running dev server.

Two specs illustrate what only belongs here:

- `tests/e2e/mobile-responsive.spec.ts` sets a real 375×812 viewport (`test.use({ viewport: ... })`)
  and reads actual `boundingBox()` geometry to assert the header stacks vertically below 640px,
  every interactive control has a 44px minimum tap target, and the toast stays within the
  viewport with `justify-content: space-between` on its close button. None of that — real layout,
  real CSS breakpoints, real pixel geometry — is observable in jsdom.
- `tests/e2e/a11y.spec.ts` runs `@axe-core/playwright` (same WCAG tag scope as the unit layer:
  `wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa`) against several real DOM states — the home page, a
  toast showing, the Add Task modal open, a Now/Next/Later section collapsed at mobile viewport, an
  incomplete task rendered, and a completed (`done: true`) task rendered — and is where
  `color-contrast` actually gets checked, since jsdom can't evaluate it.
- `tests/e2e/task-persistence.spec.ts` seeds/reads real `localStorage` and reloads the page to
  verify a task (and its `done` state) survives a reload, and that corrupted stored JSON falls back
  to an empty board rather than crashing — the real-browser counterpart to `useTasks.ts`'s
  jsdom-level malformed-data unit test.

**Best for:** full user journeys across the real DOM/CSS, responsive/mobile behavior at the
project's `@media (max-width: 640px)` breakpoint, color-contrast accessibility, `localStorage`
persistence across a reload, and anything else that only manifests with real browser rendering.

## Deciding where new coverage belongs

A practical checklist to run through when writing tests for a change, grounded in how the
existing suites are actually organized:

1. **Is this a pure state/logic change inside a composable** — `useTasks.ts`, `useEnergyLevel.ts`,
   `useSectionCollapse.ts`, or a future one? → a `composable.test.ts` case, following
   `tests/unit/energy-level/composable.test.ts`'s pattern of resetting the module and asserting
   directly on the composable's returned refs/functions.
2. **Is this about how a component renders given some composable state**, independent of the
   logic that produced that state? → a `components.test.ts` case with the composable mocked, the
   way `tests/unit/energy-level/components.test.ts` mocks `useEnergyLevel` to assert
   `EnergySelector.vue`'s `aria-pressed` wiring without exercising the real selection logic.
3. **Is this a user-facing scenario best expressed as acceptance criteria in plain language, with
   no equivalent shape at the unit layer** — a narrative sequence of user actions and expected
   outcomes (not a restatement of a single composable rule a `composable.test.ts` case already
   covers)? → a `.feature` scenario, following `features/add-task-modal.feature`'s
   open/mutate/request-close/confirm-or-cancel Given/When/Then shape.
4. **Does it only manifest with real browser rendering** — a responsive breakpoint, color
   contrast, cross-component integration in the live DOM, `localStorage` persistence across an
   actual reload, or a multi-step flow through real page state? → a Playwright spec in
   `tests/e2e/`, following `mobile-responsive.spec.ts` or `a11y.spec.ts`'s pattern of a real
   viewport/browser and the shared `helpers.ts` locators.

The layers are complementary, not redundant. A typical feature gets a unit test for its logic, a
BDD scenario for its user-facing behavior description, and e2e coverage only where real-browser
conditions specifically matter — not every change needs all three, and re-asserting the same fact
at multiple layers just to pad the coverage number isn't the goal. The 90% combined coverage
threshold (`.claude/STANDARDS.md`) is a floor, not a substitute for this judgment call — a
statement-coverage percentage can be satisfied by a test that executes a line without meaningfully
asserting on it, and `qa-reviewer`'s "review testability" step is where that manual judgment
actually gets applied.

---

*Part of the [ship-feature pipeline](Home) documentation. See [Home](Home) for the full pipeline
walkthrough, and the app repo's
[CLAUDE.md](https://github.com/lauz9888/untangle/blob/main/CLAUDE.md) for the mechanical
reference this page narrates.*

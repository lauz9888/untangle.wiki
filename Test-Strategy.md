# Test strategy

Untangle's test suite has four layers — unit, BDD, e2e, and Storybook — each covering behavior at
a different grain. They're combined into a pair of statement and branch coverage numbers
(`npm run test:coverage:merge`, via `scripts/merge-coverage.mjs`) (each gated at the threshold), which gate both CI's
`coverage-merge` job and the pipeline's QA review step; the threshold currently lives in the app
repo's `.claude/STANDARDS.md` (90% at the time of writing). See
[CLAUDE.md](https://github.com/lauz9888/untangle/blob/main/CLAUDE.md)'s "Test organisation"
section for the terse mechanical reference this page expands on narratively.

The merge is more than an average: the script builds one statement/branch inventory from the unit and
Storybook layers (adding a zero-hit entry for any in-scope source file no layer reports), credits BDD
and e2e hits onto it, and accounts for every item a secondary layer reports that has no inventory slot
under a small set of declared artefact classes. It then runs eight validity checks (`Coverage check N:`
lines) plus advisory `Coverage signal:` lines; a failed check, or an unclassified discrepancy, exits
non-zero with no `Combined` line, so CI fails rather than quoting a number it can't trust. A
never-called calibration statement must read 0 hits in every layer. `--analyze-only` re-analyses an
existing `coverage/` directory without re-running the layers. See ADRs 0007 and 0009 in the app repo.

## The four layers

### Unit (`tests/unit/<feature>/`, Vitest)

Unit tests always come in pairs per feature — e.g. `tests/unit/energy-level/` holds
`composable.test.ts` and `components.test.ts` side by side, and the same split repeats for
`tests/unit/now-next-later/`, `tests/unit/add-task-modal/`, `tests/unit/focus-trap/`,
`tests/unit/tasks/` (the task data model/store in `useTasks.ts`), and `tests/unit/task-detail/`
(the Task Detail modal's own composable, `useTaskDetail.ts`, and its three components —
`TaskDetailModal.vue`, `TaskDetailDiscardDialog.vue`, `TaskDetailDeleteDialog.vue`):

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
engine to evaluate contrast against; that check moves to the Storybook and e2e layers instead,
both of which run in a real browser).

**Best for:** fine-grained logic correctness, edge cases, isolated component rendering, fast
feedback loops.

### BDD (`features/**/*.feature`, Cucumber.js)

Gherkin scenarios describe user-observable behavior at a coarser grain than unit tests — typically
driving a composable or a mounted component through a scenario, without a full browser. Step
definitions live in `features/step_definitions/` (`energy.steps.ts`, `add-task-modal.steps.ts`,
`task-store.steps.ts`, `task-completion.steps.ts`), with shared world/setup in `features/support/world.ts`.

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
- `features/task-detail-edit-delete.feature` (5 scenarios) — the Task Detail modal's own
  cross-component journeys, added alongside the task-detail-view/edit/delete feature: opening the
  modal pre-fills every field end to end (one scenario covering the full field set, rather than
  one unit case per field); editing and saving moves a task to a different section and is
  reflected live on the board; deleting a task (through its confirmation) removes it from the
  board; a discard-then-reopen round trip shows the task's original, unedited values; and
  toggling the `done`/sub-task-`done` checkboxes survives a later discard of an unrelated edit —
  each one a multi-step, cross-the-full-slice flow no single `composable.test.ts` case spans.

- `features/task-completion.feature` (3 scenarios) — added with the task-completion-celebration
  feature: completing a task from the board celebrates and removes it, and the Completed panel can
  restore it; completing from the Task Detail view discards unsaved edits and celebrates; and
  un-ticking then re-ticking a task opened from the Completed panel.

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
- `tests/e2e/mobile-header-actions.spec.ts` and `tests/e2e/header-board-clearance.spec.ts` check, via real geometry, that the three header action buttons share one row at <=640px and that the board never overlaps the (possibly wrapped) header at ~641-910px.
- `tests/e2e/a11y.spec.ts` runs `@axe-core/playwright` (same WCAG tag scope as the unit layer:
  `wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa`) against several real DOM states — the home page, a
  toast showing, the Add Task modal open, a Now/Next/Later section collapsed at mobile viewport, an
  incomplete task rendered, the Completed panel (populated and empty), the celebration with confetti in flight, and Task Detail stacked over the Completed panel — and is where
  `color-contrast` actually gets checked, since jsdom can't evaluate it.
- `tests/e2e/task-completion.spec.ts` drives the celebration end to end in a real browser: completing from the board and from Task Detail, confetti self-removal and reduced-motion handling, the notification never overlapping header controls at several widths, and the Completed button/panel.
- `tests/e2e/task-persistence.spec.ts` seeds/reads real `localStorage` and reloads the page to
  verify a task (and its `done` state) survives a reload, and that corrupted stored JSON falls back
  to an empty board rather than crashing, and that individually invalid stored tasks are dropped or
  repaired on load — the real-browser counterpart to `useTasks.ts`'s
  jsdom-level malformed-data unit test.

**Best for:** full user journeys across the real DOM/CSS, responsive/mobile behavior at the
project's `@media (max-width: 640px)` breakpoint, color-contrast accessibility, `localStorage`
persistence across a reload, and anything else that only manifests with real browser rendering.

### Storybook (`src/components/*.stories.ts`, `@storybook/addon-vitest`)

Added 2026-09 (`docs/adr/0004-storybook-addon-vitest-as-fourth-test-layer.md` in the app repo) to
give each component an isolated, documented, visually-inspectable view of its states, independent
of both a jsdom mount and a full browser app run. Story files are **co-located** next to the
component they document (`src/components/EnergySelector.stories.ts` sits beside
`EnergySelector.vue`), not under a separate `tests/` tree — unlike `composable.test.ts`/
`components.test.ts`, a story has no composable counterpart to pair with, so co-location matches
Storybook's own convention instead of manufacturing a hollow parallel directory structure.

Sixteen components have stories today: `EnergySelector`, `EncourageButton`, `ToughLoveButton`,
`ToastNotification`, `CollapsibleSection`, `AddTaskButton`, `NowNextLaterBoard`, `AddTaskModal`,
`CloseConfirmDialog`, `TaskDetailModal`, `TaskDetailDiscardDialog`, `TaskDetailDeleteDialog`
(the latter three added with the task-detail-view/edit/delete feature), `CelebrationNotification`,
`ConfettiLayer`, `CompletedButton`, and `CompletedTasksPanel` (the latter four added with the
task-completion-celebration feature). Each file:

- `vi.mock`s its owning composable(s) with the exact same shape the sibling `components.test.ts`
  already uses, so the two stay in lockstep if that shape ever changes.
- Covers every "meaningfully distinct state" already enumerated for that component in its
  `components.test.ts` (e.g. `EnergySelector`: unselected plus each of Low/Medium/High selected),
  seeded per-story via a CSF3 `beforeEach` hook rather than a module-level one, since different
  stories need different values from the same shared mock state.
- Adds a `play`-function interaction test reproducing every single-action/single-assertion
  interaction case from `components.test.ts` (e.g. "clicking the Low button calls `selectLevel`
  with `'low'`") — not just the resulting visual state, the actual click-and-assert sequence.

`@storybook/addon-a11y` scans every exported story automatically — same WCAG tag scope as the
other three layers (`wcag2a`/`wcag2aa`/`wcag21a`/`wcag21aa`) — with `color-contrast` left
**enabled**, since `@storybook/addon-vitest` runs each story in real headless Chromium (Vitest
browser mode, Playwright provider), not jsdom. That's a genuinely different check from the e2e
layer's `a11y.spec.ts`, not a duplicate of it: e2e scans the full composited page (header + board +
whatever's open) in specific live-app states, while a story scans exactly one component mounted in
isolation with no surrounding app chrome — a contrast regression caused by, say, `App.vue`'s
background interacting with a component's text color would only be caught by e2e; a component-CSS-
only regression is caught faster by Storybook without needing a full build+preview.

`npm run test:storybook` (`vitest run --config vitest.storybook.config.ts`) runs the whole suite
headlessly and deterministically, producing `@vitest/coverage-v8` output — the same
provider/mechanism the unit layer already uses — folded into the combined coverage percentage as a
fourth source. `npm run storybook` (port 6006) is the separate interactive dev server for browsing
stories locally. Stories mock composables with Storybook 9's `sb.mock` (registered in
`.storybook/preview.ts`, redirecting to test-only manual mocks in `src/composables/__mocks__/`;
see `docs/adr/0008-storybook-sb-mock-module-mocking.md`), so the same mocks and `play` assertions
apply in the interactive view as under `npm run test:storybook` -- the earlier "accepted
limitation" (a Vite alias stubbing `vitest` for the dev server) is gone. A root `vitest.config.ts`
also lets Storybook's sidebar "Run tests" work. `npm run test:storybook:interactive` (Playwright,
`playwright.storybook.config.ts`, static build served on port 6017 by `scripts/serve-static.mjs`)
checks that every story renders and plays cleanly in the interactive view; it runs as a step in CI's
`storybook-tests` job after the Vitest run.

**Visual regression** (`docs/adr/0011-ci-only-visual-baselines-and-env-gated-comparison.md`): after
each story's `play`, a shared `afterEach` captures the body and compares it with 94 committed
baselines (desktop 1280x800 and mobile 375x812; pixelmatch, up to 50 differing pixels) in
`src/components/__screenshots__/`. Comparison runs only in CI's `storybook-visual` job (pinned
Playwright container, `UNTANGLE_VISUAL=compare`), which is a required merge gate; locally it is
skipped with one notice. Baselines are generated only in CI: push a commit on a non-main branch with
`[update-baselines]` in the message, download the `storybook-visual-baselines` artifact, commit the
PNGs, and review every new or changed image at the manual-test gate. Failures upload a
`storybook-visual-diffs` artifact.

Introducing this layer prompted a review of the other three for duplication, following the same
standard as the earlier BDD trim (see below): 14 `components.test.ts` cases across
`tests/unit/energy-level/`, `tests/unit/now-next-later/`, and `tests/unit/add-task-modal/` were
removed as exact duplicates of a new `play`-function assertion at identical grain. Every case that
mixed a static-rendering assertion with an interaction assertion in the same `it` was kept as-is
(the interaction portion is additionally reproduced in Storybook, but the static portion has no
Storybook equivalent, so removing the unit case would have dropped coverage). No `jest-axe` case
was removed — Storybook's a11y scan is additive, not a replacement. No BDD scenario or e2e spec was
removed either: both were reviewed in full and found to have zero duplication with the new layer,
since every one of them is either a multi-step journey or a real-browser-only concern (viewport
breakpoints, `localStorage`, real Tab order, toast timers, full-page color contrast) that an
isolated component story cannot reproduce.

**Best for:** documenting/verifying a component's distinct visual states and its
single-action/single-assertion interactions in isolation from the rest of the app, plus a fast,
real-browser accessibility scan of that one component — not a place to restate a multi-step journey
or a real-browser-only concern that already belongs at the BDD or e2e layer.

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
5. **Is this a new or changed component whose distinct visual states or single-action interactions
   are worth documenting/verifying in isolation**, independent of the rest of the app? → a
   `.stories.ts` file co-located next to the component, following `EnergySelector.stories.ts`'s
   pattern of mocking the owning composable(s) the same way the sibling `components.test.ts` does,
   one story per meaningfully distinct state plus a `play` function for each single-action
   interaction case.

The layers are complementary, not redundant. A typical feature gets a unit test for its logic, a
BDD scenario for its user-facing behavior description, a Storybook story for its isolated visual
states/interactions, and e2e coverage only where real-browser conditions specifically matter — not
every change needs all four, and re-asserting the same fact at multiple layers just to pad the
coverage number isn't the goal. The 90% combined statement and branch coverage
threshold (`.claude/STANDARDS.md`) is a floor, not a substitute for this judgment call — a
coverage percentage can be satisfied by a test that executes a line without meaningfully
asserting on it, and `qa-reviewer`'s "review testability" step is where that manual judgment
actually gets applied.

---

*Part of the [ship-feature pipeline](Home) documentation. See [Home](Home) for the full pipeline
walkthrough, and the app repo's
[CLAUDE.md](https://github.com/lauz9888/untangle/blob/main/CLAUDE.md) for the mechanical
reference this page narrates.*

## Supporting checks

- **Smoke (`npm run test:smoke`)**: the `@smoke` e2e specs (chromium, one retry); `BASE_URL` points them at the deployed site, which CD's post-deploy `smoke` job does.
- **Performance (`npm run test:perf`)**: `scripts/perf.mjs` measures gzipped bundle size and a Lighthouse score against the budgets in `.waypoint/config.json`; it is the CI `Performance` job (11th CI job).
- **Mutation (`npm run test:mutation`)**: StrykerJS over the unit suite; informational, not a CI gate.
- **Tooling guards**: `tests/unit/tooling/` and `tests/unit/perf/` check the repo's own workflows, scripts and config; `*.integration.test.ts` files read real files on disk. `fast-check` property tests cover task id/hydration invariants.

See ADR 0010 in the app repo.

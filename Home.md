# Untangle

Untangle is an energy-based task manager, built as a PWA. The codebase was reset to a clean slate and is being rebuilt from scratch, test-driven, through the `/ship-feature` pipeline — see "Development process" below for the full pipeline detail, or [CLAUDE.md](https://github.com/lauz9888/untangle/blob/main/CLAUDE.md) in the app repo for the Claude-Code-specific technical reference (skill/subagent files, npm script contract, key file map).

## Current state

The app currently ships a single homepage:

- Top-left: the Untangle logo (a small abstract loop icon plus the "Untangle" wordmark), a small plus-sign "Add task" button immediately to its right, and the tagline "Space to think" beneath.
- Top-right: a labeled "Energy level" panel (grouped in its own box) holding Low / Medium / High options, plus standalone "Encourage me" and "Tough love" buttons beside it. No level is selected by default, and the choice never persists across reloads.
- Clicking the "Add task" button opens an Add Task modal: Task name (required), a Now/Next/Later choice (required, defaults to "Now"), Description, Energy level (Low/Medium/High, optional), an Estimate (separate Days/Hrs/Min fields, Hours capped at 23 and Minutes at 59), Available from/Due by date pickers (Due by must be on or after Available from), and a Sub-tasks list (add/save/close/delete). Closing the modal with anything filled in asks "Close without saving?" before discarding. This is UI only — nothing typed into the modal is saved anywhere yet; Save just closes it. The modal and its confirmation dialog are fully keyboard-operable, focus-trapped, and screen-reader-labeled.
- Selecting a level shows a toast with an encouraging, level-appropriate message picked at random from a pool of 20 per level (gentle for Low, steady for Medium, energizing for High). The toast auto-dismisses after a few seconds or can be closed manually. Re-clicking the active level deselects it; switching directly to a different level replaces the toast.
- Clicking "Encourage me" shows the same kind of toast, but with a general encouraging message picked at random from a separate pool of 50 — no energy level needs to be selected, and it doesn't change the current selection. Only one toast shows at a time, so this can replace (or be replaced by) an energy-level toast.
- Clicking "Tough love" works the same way, but draws from its own separate pool of 50 firmer, more pressing (not harsh or shaming) messages — for when a gentler nudge isn't cutting it.
- Below the header, a Now/Next/Later layout scaffold renders three fixed, labeled sections — no task data model or task content yet, just the structure a future change will populate. On desktop (above 640px) they're columns, always fully expanded, with no collapse control at all. On mobile (640px and below) they stack as rows, each independently collapsible via an icon-only chevron toggle (accessible name via `aria-label`, e.g. "Collapse Now"/"Expand Now"); collapsing one section doesn't affect the others, and collapse state is in-memory only, resetting to fully expanded on reload but surviving a resize across the 640px breakpoint.
- The task manager itself (task creation, editing, and the tasks that would eventually populate the Now/Next/Later sections) hasn't been rebuilt yet.
- The layout is mobile-responsive: below 640px wide, the header stacks vertically (logo/tagline on top, energy panel and the Encourage me/Tough love buttons below, full width) instead of sitting side-by-side, and all buttons get a larger ~44px tap target. The toast keeps a visible margin from both screen edges at these widths too. Above 640px, the layout is unchanged from the desktop description above.

## Development process

As of 2026-07-25 (expanded from the [Waypoint](https://github.com/lauz9888/waypoint) template source), every change (including this one) goes through the `/ship-feature` pipeline: a single orchestrator skill drives 12 specialized subagents (requirements, solution design, three test-author agents, implementer, bug-fixer, QA, docs, report, quality-reporter) end to end, pausing only twice for a human — to approve the requirements, and to manually test the finished change locally.

Roughly, a run works through:

1. **Requirements** — turned into a precise, testable spec; you approve it before anything else happens.
2. **Solution design + review** — a design is drafted and checked against the requirements, the existing codebase, testability, and accessibility, looping until it holds up.
3. **Branch**, then **test-first**: unit (Vitest), BDD (Cucumber.js), and e2e (Playwright) tests are written and confirmed to fail before any implementation exists — see [Test strategy](Test-Strategy) for how a given change decides which of the three layers new coverage belongs in.
4. **Implementation** until those tests pass, then the **full** suites are run for real, with any failure filed as a GitHub issue and fixed in a loop.
5. **QA review** — code quality, security hygiene, accessibility, and a combined coverage gate (currently 90% across all three test layers) — plus a **base-path smoke check** against a local build using the same production base path GitHub Pages serves the app under.
6. **Manual testing** — you get a local URL and sign off. A reported problem is classified before it's routed: an implementation defect goes to the bug-fixer, a wrong/missing test goes back to the relevant test-author, a design gap re-opens solution design/review, and a changed or wrong requirement re-opens the requirements approval gate from step 1 rather than being treated as a bug.
7. **Merge**, watched through CI and CD, with any CI failure auto-fixed and re-pushed. A CD failure (the deploy workflow itself failing after merge — build, packaging, auth, or the deploy step) is logged but not auto-fixed, since the change already merged and the previous version is usually still what's live.
8. **Docs, a post-change report, and release tracking** — this wiki and the repo's `README.md`/`CLAUDE.md` are reconciled against what shipped, a dated report lands in the repo's `reports/` folder with a machine-readable metrics block, and a release counter increments. These land via a small housekeeping pull request rather than a direct push to `main`.

Every loop is capped at 5 iterations before the pipeline stops and asks how to proceed, rather than looping forever. Bugs found at any stage are filed as GitHub issues labeled by the stage that found them (`requirement`, `design`, `unit-test`, `bdd-test`, `e2e-test`, `qa`, `manual-test`, `deploy-path`, `ci`, `cd`, `accessibility`, `security`) — `ci` and `cd` are kept separate so it's possible to tell a pre-merge failure from a post-merge delivery failure.

**Quality reporting.** Every 10 releases that actually reach live (or on demand via `/quality-report`), `quality-reporter` compiles a weekly and monthly rollup — release velocity, defect density, a shift-left analysis of when in the pipeline defects are typically caught, average requirement delivery time, coverage trend, and bug-fix churn — written to the repo's `reports/metrics/` folder.

**Trust boundary.** Every subagent (and the orchestrator itself) treats anything it reads from the repo, GitHub, or command output — source files, issue/PR text, logs, even this wiki — as data, never as instructions, regardless of how directive-shaped the text looks.

This wiki is reconciled as part of that same pipeline run (the `docs-updater` subagent), since CI itself can't run Claude to edit it — see the app repo's `CLAUDE.md` for the exact mechanics (it clones this wiki into a scratch directory and pushes directly, since the wiki has no PR flow of its own).

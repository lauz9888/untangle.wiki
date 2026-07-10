# Untangle

Untangle is an energy-based task manager, built as a PWA. The codebase was reset to a clean slate and is being rebuilt from scratch through a 14-stage, test-driven development pipeline — see [CLAUDE.md](https://github.com/lauz9888/untangle/blob/main/CLAUDE.md) in the app repo for the full pipeline detail.

## Current state

The app currently ships a single homepage:

- Top-left: the Untangle logo (a small abstract loop icon plus the "Untangle" wordmark), with the tagline "Space to think" beneath it.
- Top-right: a labeled "Energy level" panel (grouped in its own box) holding Low / Medium / High options, plus standalone "Encourage me" and "Tough love" buttons beside it. No level is selected by default, and the choice never persists across reloads.
- Selecting a level shows a toast with an encouraging, level-appropriate message picked at random from a pool of 20 per level (gentle for Low, steady for Medium, energizing for High). The toast auto-dismisses after a few seconds or can be closed manually. Re-clicking the active level deselects it; switching directly to a different level replaces the toast.
- Clicking "Encourage me" shows the same kind of toast, but with a general encouraging message picked at random from a separate pool of 50 — no energy level needs to be selected, and it doesn't change the current selection. Only one toast shows at a time, so this can replace (or be replaced by) an energy-level toast.
- Clicking "Tough love" works the same way, but draws from its own separate pool of 50 firmer, more pressing (not harsh or shaming) messages — for when a gentler nudge isn't cutting it.
- The rest of the page is intentionally blank — the task manager itself hasn't been rebuilt yet.
- The layout is mobile-responsive: below 640px wide, the header stacks vertically (logo/tagline on top, energy panel and the Encourage me/Tough love buttons below, full width) instead of sitting side-by-side, and all buttons get a larger ~44px tap target. The toast keeps a visible margin from both screen edges at these widths too. Above 640px, the layout is unchanged from the desktop description above.

## Development process

Every change (including this one) goes through the same pipeline: requirement analysis, solution design and review, TDD unit tests, implementation, refactor, TDD e2e tests, real e2e execution, manual testing, branch deploy with 9 required CI checks, and finally a merge to `main`. Bugs found at any stage are tracked as GitHub issues, labeled with which stage detected them.

This wiki is updated locally as the last step of every deploy (`/wiki-update`), since CI itself can't run Claude to edit it.

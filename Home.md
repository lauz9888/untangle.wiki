# Untangle

Untangle is an energy-based task manager, built as a PWA. The codebase was reset to a clean slate and is being rebuilt from scratch through a 14-stage, test-driven development pipeline — see [CLAUDE.md](https://github.com/lauz9888/untangle/blob/main/CLAUDE.md) in the app repo for the full pipeline detail.

## Current state

The app currently ships a single homepage:

- Top-left: the Untangle logo (a small abstract loop icon plus the "Untangle" wordmark), with the tagline "Space to think" beneath it.
- Top-right: an energy-level selector with Low / Medium / High options. No level is selected by default, and the choice never persists across reloads.
- Selecting a level shows a toast with an encouraging, level-appropriate message picked at random from a pool of 20 per level (gentle for Low, steady for Medium, energizing for High). The toast auto-dismisses after a few seconds or can be closed manually. Re-clicking the active level deselects it; switching directly to a different level replaces the toast.
- The rest of the page is intentionally blank — the task manager itself hasn't been rebuilt yet.

## Development process

Every change (including this one) goes through the same pipeline: requirement analysis, solution design and review, TDD unit tests, implementation, refactor, TDD e2e tests, real e2e execution, manual testing, branch deploy with 9 required CI checks, and finally a merge to `main`. Bugs found at any stage are tracked as GitHub issues, labeled with which stage detected them.

This wiki is updated locally as the last step of every deploy (`/wiki-update`), since CI itself can't run Claude to edit it.

# Getting Started

## Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- npm (comes with Node)

## Installation

```bash
git clone https://github.com/lauz9888/untangle.git
cd untangle
npm install
```

## Running locally

```bash
npm run dev
```

Opens at `http://localhost:5173`. Vite's hot module replacement (HMR) reloads the browser on every save — no manual refresh needed.

## Production build

```bash
npm run build       # outputs to dist/
npm run preview     # serve the production build locally
```

## Hooks

Untangle uses two kinds of hooks: **git hooks** (managed by `scripts/install-hooks.sh`, run by git itself) and **Claude Code hooks** (configured in `~/.claude/settings.json`, run by the Claude Code harness). Together they automate the dev server lifecycle and enforce the QA review workflow.

### Git hooks

`npm install` installs these automatically via the `prepare` script. The source files live in `scripts/` and are copied to `.git/hooks/` by `scripts/install-hooks.sh`.

#### post-checkout

**Trigger:** branch checkout (not file-level checkouts).

Runs when you `git checkout` or `git switch` to a different branch. It:

1. Kills any process on port 5173 (the old dev server).
2. Runs `npm install` to pick up any dependency changes on the new branch.
3. Starts `npm run dev` in the background.

Skipped inside git worktrees (e.g. Claude Code sessions) because worktrees are short-lived and share the main repo's hooks — the Claude Code PostToolUse hook handles dev-server startup there instead.

#### post-merge

**Trigger:** `git merge` or `git pull` that brings in new commits.

Kills the process on port 5173 so a stale server doesn't outlast the merge. The `post-checkout` hook restarts it if you immediately switch branches; otherwise run `npm run dev` yourself.

#### pre-push

**Trigger:** `git push` on any branch except `main`/`master`.

Calls `scripts/check-qa-approved.sh`, which looks for a QA approval marker at `.git/claude-qa/<branch>.approved`. The marker stores the commit hash that was reviewed. The push is blocked with an error message if:

- no marker exists (branch has never been QA reviewed), or
- the marker's commit doesn't match `HEAD` (new commits were added after the last review).

To pass the check, run `/qa-review` in Claude Code. Skipped inside git worktrees for the same reason as `post-checkout`.

### Claude Code hooks

These are configured in `~/.claude/settings.json` and are executed by the Claude Code harness, not by git. They mirror the git hook behaviour inside Claude Code sessions and add PR-creation enforcement.

#### PostToolUse — auto-start dev server

**Trigger:** after any `Write` or `Edit` tool call inside the untangle project directory.

Checks whether port 5173 is already in use. If not, starts `npm run dev` in the background. This means the dev server is available as soon as you make your first file edit in a session — no manual `npm run dev` needed.

#### PostToolUse — stop dev server after push

**Trigger:** after any `Bash` tool call that runs `git push` inside the untangle project directory.

Kills the process on port 5173. Mirrors the `post-merge` git hook so servers don't linger after a push.

#### PreToolUse — QA check before PR creation

**Trigger:** before any `Bash` tool call that invokes `gh pr create`.

Runs the same QA marker check as the `pre-push` git hook: verifies that `.git/claude-qa/<branch>.approved` exists and matches `HEAD`. Blocks PR creation with the same error messages if the review is missing or stale.

This is a second enforcement point — it catches the case where someone creates a PR directly via the CLI without pushing first.

### Helper scripts

| Script | Purpose |
|--------|---------|
| `scripts/install-hooks.sh` | Copies hook scripts from `scripts/` to `.git/hooks/` and sets execute bits. Run automatically by `npm prepare`. |
| `scripts/kill-port.sh` | Kills the process on a given port. Tries `lsof` (macOS/Linux/Git Bash) first, falls back to a PowerShell `Get-NetTCPConnection` call (Windows). Sourced by `post-checkout` and `post-merge`. |
| `scripts/check-qa-approved.sh` | Reads the QA approval marker and exits 1 with an error message if missing or stale. Called by `pre-push`. |

## First use

1. Open `http://localhost:5173`
2. Add a task to any column using the **+ Add a task** form at the bottom of each column
3. Set your current energy level in the header — tasks requiring more energy will dim automatically
4. Use the **Encourage me** button if you need a nudge

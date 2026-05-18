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

#### post-commit

**Trigger:** after every `git commit` in the main repo checkout.

Scans the commit message for `Fixes #N`, `Closes #N`, or `Resolves #N` (case-insensitive). For each issue number found, it calls `scripts/bug-tracker.mjs close` to post a resolution comment on the GitHub issue and close it. The comment includes the commit subject as the fix summary.

Skipped inside git worktrees (Claude Code sessions) — the QA review skill handles issue closing there directly.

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
| `scripts/bug-tracker.mjs` | CLI for creating and closing GitHub bug issues. Commands: `create`, `close`, `find`. Called by the QA review skill, the `post-commit` hook, and the CI workflow. |

## Claude Code skills

Skills are custom slash commands defined in `.claude/skills/`. They run inside Claude Code sessions and orchestrate multi-step workflows that would be tedious to do by hand. Run them by typing `/skill-name` in a Claude Code conversation.

### /qa-review

**When to run:** before pushing a branch or creating a pull request.

Performs a full pre-PR review of everything changed on the current branch relative to `main`, then writes a QA approval marker so the `pre-push` git hook and the `PreToolUse` Claude Code hook will allow the push and PR to proceed.

**What it does, in order:**

1. **Diffs the branch** — lists every changed file, grouped as source, tests, docs, or config. Resolves the project root correctly for git worktrees (where `node_modules` lives in the main repo, not the worktree).

2. **Code quality review** — inspects each changed source file for:
   - Contradictory logic (conditions that can never be true, state set and immediately overwritten)
   - Vague logic (magic numbers, boolean arguments with no obvious meaning at the call site, poor variable names)
   - Inefficiency (unnecessary Vue reactive re-computation, repeated lookups inside loops, recomputed derived state that could be cached)
   - Flakiness (timing dependencies, async ordering issues, unresettable global state)
   - Maintainability (deeply nested conditionals, large multi-purpose functions, dead code)
   
   For each bug found, opens a GitHub issue (via `scripts/bug-tracker.mjs`) **before** fixing it, then closes the issue with root-cause and fix details after the fix is applied. If an open issue with the same title already exists, it reuses it rather than creating a duplicate.

3. **Test coverage** — decides whether new or updated tests are needed:
   - Unit tests when composable logic or component props/emits change
   - E2E tests when a user-visible feature or interaction is added, changed, or fixed
   
   Writes missing tests, then runs the full suite:
   ```bash
   npm test -- --run        # unit tests (Vitest)
   npm run test:e2e         # end-to-end tests (Playwright)
   ```

4. **Documentation review** — checks every changed `.md` file plus `README.md` and `CLAUDE.md` unconditionally, and updates any that are now wrong or incomplete. Only touches user-facing or contributor-facing information, not internal implementation details.

5. **Final verification** — runs all tests again and blocks on any failure.

6. **Writes the approval marker** — if everything is clean, creates `.git/claude-qa/<branch>.approved` containing the current commit hash. The filename uses the branch name with `/` and `\` replaced by `_`. This marker is what the `pre-push` hook and the `gh pr create` hook check before allowing a push or PR.

7. **Reports** — summarises issues fixed, tests written, docs updated, and states APPROVED or BLOCKED with a reason.

If blocked, `/qa-review` tells you exactly what to resolve before re-running.

---

### /report-bug

**When to run:** when you discover a bug through manual testing.

Guides you through capturing the bug details (observed behaviour, expected behaviour, reproduction steps), then opens a `bug`-labelled GitHub issue via `scripts/bug-tracker.mjs`. Deduplication is built in — if an open issue with the same title already exists, it reports the existing issue number instead of opening a duplicate.

Once the bug is fixed, include `Fixes #N` in the commit message. The `post-commit` hook will automatically add a resolution comment and close the issue.

---

### /wiki-update

**When to run:** after a direct push to `main` (the GitHub Actions workflow in `.github/workflows/wiki-update.yml` handles PR merges automatically, so you only need this for hotfixes or direct commits).

Reviews the wiki against recent changes and updates any pages that are out of date.

**What it does, in order:**

1. **Determines which commits to review** — uses `git log` and `git diff` to get the recent diff. On a branch, compares against `main`; on `main`, uses the last commit. Asks which commit range to cover if reviewing something specific.

2. **Clones or updates the wiki** — checks whether `./wiki/` already exists. If not, clones `https://github.com/lauz9888/untangle.wiki.git`. If yes, pulls the latest.

3. **Runs `scripts/update-wiki.mjs`** — this script calls the Claude API to compare the diff against every wiki page (`Home.md`, `Getting-Started.md`, `Features.md`, `Architecture.md`, `Data-Model.md`, `Testing.md`, `_Sidebar.md`) and writes updated content to any that need it. Requires `ANTHROPIC_API_KEY` to be set.
   
   If the API key is unavailable, the skill falls back to a manual review against the same criteria.

4. **Commits and pushes** — stages all changes in `./wiki/`, commits with the message `Wiki: reflect <description>`, and pushes to the wiki repo.

5. **Reports** — lists which pages were updated and why, or confirms nothing needed changing.

**Update criteria** — the script updates a wiki page when:
- A user-facing feature works differently
- A new feature, command, file path, or architectural concept exists that the wiki doesn't cover
- Something documented is now wrong or misleading

It does **not** update for internal refactors, test additions, dependency bumps, CI tweaks, or comment-only changes.

## First use

1. Open `http://localhost:5173`
2. Add a task to any column using the **+ Add a task** form at the bottom of each column
3. Set your current energy level in the header — tasks requiring more energy will dim automatically
4. Use the **Encourage me** button if you need a nudge

# Developer Workflow

This page describes how to make changes to Untangle — which steps are manual, which are automated, and how the guardrails that protect code quality are enforced.

## Process overview

```mermaid
flowchart TD
    classDef manual  fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef auto    fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef skill   fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef blocked fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    classDef done    fill:#f3f4f6,stroke:#6b7280,color:#111827

    START([Edit source files]):::manual --> POST_TOOL

    POST_TOOL("⚡ PostToolUse hook
    Dev server auto-starts on :5173"):::auto --> TEST

    TEST[Test manually in browser]:::manual --> BUG_Q

    BUG_Q{Bug found?}
    BUG_Q -- Yes --> REPORT
    REPORT["/report-bug
    Opens GitHub issue #N"]:::skill --> FIX_MANUAL
    FIX_MANUAL[Fix the bug]:::manual --> COMMIT

    BUG_Q -- No --> QA_CHOICE
    QA_CHOICE{Claude Code\nor manual?}

    QA_CHOICE -- Manual --> MANUAL_APPROVE
    MANUAL_APPROVE["sh scripts/mark-qa-approved.sh
    Runs tests · writes marker"]:::manual --> COMMIT

    QA_CHOICE -- Claude Code --> QA

    subgraph qa_box ["Claude Code — /qa-review skill"]
        QA["/qa-review"]:::skill
        QA --> CODE_Q{Code quality bugs?}
        CODE_Q -- Found --> ISSUE1["Create GitHub issue
        Fix inline → close issue"]:::auto
        ISSUE1 --> RUN_TESTS
        CODE_Q -- None --> RUN_TESTS
        RUN_TESTS[Run unit + E2E tests]:::auto
        RUN_TESTS --> FAIL_Q{Test failure
        is source bug?}
        FAIL_Q -- Yes --> ISSUE2["Create GitHub issue
        Fix source → close
        Re-run tests"]:::auto
        ISSUE2 --> RUN_TESTS
        FAIL_Q -- No --> DOCS[Update docs if needed]:::auto
        DOCS --> MARKER["✅ QA approval marker written"]:::auto
    end

    MARKER --> COMMIT
    COMMIT[git commit]:::manual --> POST_COMMIT

    POST_COMMIT("⚡ post-commit hook
    'Fixes #N' in message?
    → Issue closed with fix summary"):::auto --> PUSH

    PUSH[git push]:::manual --> PRE_PUSH

    PRE_PUSH{"⚡ pre-push hook
    QA marker present
    and current?"}:::auto
    PRE_PUSH -- No --> BLOCK1
    BLOCK1["❌ Push blocked
    GUARDRAIL: QA Approval Gate"]:::blocked --> QA_CHOICE
    PRE_PUSH -- Yes --> PUSHED[Push succeeds]:::done

    PUSHED --> PR_CREATE
    PR_CREATE[gh pr create]:::manual --> CC_HOOK

    CC_HOOK{"⚡ PreToolUse hook
    QA marker present
    and current?"}:::auto
    CC_HOOK -- No --> BLOCK2
    BLOCK2["❌ PR blocked
    GUARDRAIL: QA Approval Gate"]:::blocked --> QA_CHOICE
    CC_HOOK -- Yes --> PR_OPEN[PR opened on GitHub]:::done

    PR_OPEN --> CI

    subgraph ci_box ["⚡ Automatic — GitHub Actions CI"]
        CI[Unit tests + E2E + Build]:::auto
        CI --> CI_Q{All jobs pass?}
        CI_Q -- Yes --> MERGED[PR merged to main]:::done
        CI_Q -- No --> CI_ISSUE["GitHub issue
        auto-created"]:::auto
    end

    CI_ISSUE --> FIX_CI[Fix the failure]:::manual
    FIX_CI --> COMMIT

    MERGED --> WIKI_ACTION
    WIKI_ACTION("⚡ wiki-update.yml
    Wiki updated automatically"):::auto
```

**Legend:**
- 🔵 Blue — manual action you perform
- 🟡 Yellow — Claude Code skill (`/command`)
- 🟢 Green — runs automatically (hook or CI)
- 🔴 Red — blocked; follow the instruction to unblock

---

## Guardrails

Guardrails are automated enforcement points that prevent code quality and process problems from reaching the shared repository. Each one is active at a specific moment in the workflow and cannot be bypassed without explicitly working around it.

There are five guardrails:

| # | Guardrail | Enforced by | Trigger |
|---|-----------|-------------|---------|
| 1 | [QA Approval Gate](#1-qa-approval-gate) | `pre-push` git hook | `git push` |
| 2 | [PR Creation Gate](#2-pr-creation-gate) | `PreToolUse` Claude Code hook | `gh pr create` |
| 3 | [Session Commit Gate](#3-session-commit-gate) | `Stop` Claude Code hook | End of Claude Code session |
| 4 | [Issue Auto-Close](#4-issue-auto-close) | `post-commit` git hook | `git commit` |
| 5 | [CI Pipeline Gate](#5-ci-pipeline-gate) | GitHub Actions | PR open / push to PR branch |

---

### 1. QA Approval Gate

**What it prevents:** pushing a branch that has not passed QA review, or that has had commits added since the last review.

**How it works:**

Running `/qa-review` (or `sh scripts/mark-qa-approved.sh` manually) writes an approval marker file:

```
.git/claude-qa/<branch-name>.approved
```

The file contains exactly one thing: the full SHA of `HEAD` at the time of approval. Slashes and backslashes in branch names are replaced with underscores to form a safe filename.

**Enforcement — `scripts/check-qa-approved.sh`:**

On every `git push`, the `pre-push` hook calls this script. It:

1. Resolves the current branch name. Skips immediately on `main` or `master` (no approval needed there) and inside git worktrees.
2. Constructs the expected marker path from the branch name.
3. **Fails with `QA REVIEW REQUIRED`** if the marker file does not exist.
4. **Fails with `QA APPROVAL STALE`** if the marker exists but the SHA inside it does not equal `git rev-parse HEAD` — meaning at least one commit was added after the last review.

The approval is **commit-exact**: adding a single commit invalidates it and requires re-running `/qa-review`.

**To satisfy this guardrail:**
- Claude Code: `/qa-review`
- Manual: `sh scripts/mark-qa-approved.sh` (add `--e2e` to also run the E2E suite)

---

### 2. PR Creation Gate

**What it prevents:** opening a pull request on a branch that has not been QA-approved, even if `git push` was somehow bypassed or the branch was pushed from outside Claude Code.

**How it works:**

This is a second, independent enforcement point for the same QA approval marker described in guardrail 1. It is enforced by the Claude Code `PreToolUse` hook, which intercepts tool calls before they execute.

**Enforcement — `PreToolUse` hook in `~/.claude/settings.json`:**

Before any `Bash` tool call that invokes `gh pr create`, the hook runs `scripts/check-qa-approved.sh`. If the check fails, the tool call is blocked and Claude Code displays the same `QA REVIEW REQUIRED` or `QA APPROVAL STALE` message.

This hook catches two scenarios the `pre-push` hook cannot:

- PRs created via Claude Code directly after a push from a different machine or CI
- PRs where the branch was force-pushed after approval (the SHA would no longer match)

**To satisfy this guardrail:** same as guardrail 1 — run `/qa-review` or `sh scripts/mark-qa-approved.sh`.

---

### 3. Session Commit Gate

**What it prevents:** a Claude Code session ending with work that has not been committed and pushed — i.e. losing changes or leaving the repository in an inconsistent state between sessions.

**How it works:**

The Claude Code `Stop` event fires whenever a session ends (user closes it, timeout, or explicit exit). The `stop-hook-git-check.sh` script is registered as a `Stop` hook in `~/.claude/settings.json`.

**Enforcement — `~/.claude/stop-hook-git-check.sh`:**

The script reads the session's JSON payload and:

1. **Skips** if `stop_hook_active` is `true` (prevents recursive invocation).
2. **Skips** if not inside a git repository.
3. **Skips** if the repository has no configured remote (nothing to push to).
4. **Fails with an error** (`exit 2`) if there are uncommitted staged or unstaged changes (`git diff --quiet && git diff --cached --quiet`).
5. **Fails with an error** if there are untracked files (`git ls-files --others --exclude-standard`).
6. **Fails with an error** if there are unpushed commits:
   - If the branch has a remote counterpart: checks `git rev-list origin/<branch>..HEAD --count`
   - If the branch does not exist on the remote yet: checks `git rev-list origin/HEAD..HEAD --count`

An `exit 2` from a `Stop` hook causes Claude Code to block the session from ending and surface the error message to the user, prompting them to commit and push before closing.

---

### 4. Issue Auto-Close

**What it prevents:** bug issues being left open on GitHub after the bug has been fixed, which would pollute the issue tracker with stale bugs and make it hard to see what is actually broken.

**How it works:**

This guardrail is not blocking — it fires automatically after every commit and closes linked issues without requiring any manual action beyond writing the commit message correctly.

**Enforcement — `scripts/post-commit` git hook:**

After every `git commit` in the main repository checkout (skipped inside worktrees), the hook:

1. Reads the commit message with `git log -1 --pretty=%B`.
2. Extracts all issue numbers from patterns matching `Fixes #N`, `Closes #N`, or `Resolves #N` (case-insensitive, any amount of whitespace between keyword and `#N`).
3. For each issue number found, calls:
   ```
   node scripts/bug-tracker.mjs close --number N --cause "..." --fix "<commit subject>"
   ```
4. `bug-tracker.mjs` posts a resolution comment on the GitHub issue and closes it. Errors are suppressed (`|| true`) so a network failure does not abort the commit.

**To trigger this guardrail:** include `Fixes #N`, `Closes #N`, or `Resolves #N` in the commit message body. Multiple references in a single commit message are all processed.

---

### 5. CI Pipeline Gate

**What it prevents:** merging code that breaks the unit test suite, E2E test suite, or production build.

**How it works:**

GitHub Actions runs the CI workflow automatically on every pull request and on every push to the PR branch. No manual trigger is needed.

**Enforcement — GitHub Actions CI:**

The pipeline runs three jobs in parallel:

- **Unit tests** — `npm test -- --run` (Vitest)
- **E2E tests** — `npm run test:e2e` (Playwright)
- **Build** — `npm run build` (Vite)

If any job fails:

1. GitHub marks the PR as failing and **blocks merging** (branch protection rules require all jobs to pass).
2. `scripts/bug-tracker.mjs create` is called automatically with source `ci`, opening a GitHub issue labelled `bug`. Deduplication is built in — if an open issue with the same title already exists, no duplicate is created.

**To satisfy this guardrail:** fix the failing test or build error, commit with `Fixes #N` in the message (so the issue auto-closes), and push to the PR branch. CI re-runs automatically on the new push.

---

## Git hooks

`npm install` installs these automatically via the `prepare` script. Source files live in `scripts/` and are copied to `.git/hooks/` by `scripts/install-hooks.sh`.

### post-checkout

**Trigger:** branch checkout (not file-level checkouts).

Runs when you `git checkout` or `git switch` to a different branch. It:

1. Kills any process on port 5173 (the old dev server).
2. Runs `npm install` to pick up any dependency changes on the new branch.
3. Starts `npm run dev` in the background.

Skipped inside git worktrees (Claude Code sessions) — the Claude Code PostToolUse hook handles dev-server startup there instead.

### post-merge

**Trigger:** `git merge` or `git pull` that brings in new commits.

Kills the process on port 5173 so a stale server doesn't outlast the merge. The `post-checkout` hook restarts it if you immediately switch branches; otherwise run `npm run dev` yourself.

### post-commit

**Trigger:** after every `git commit` in the main repo checkout.

See [guardrail 4](#4-issue-auto-close) for full details.

### pre-push

**Trigger:** `git push` on any branch except `main`/`master`.

See [guardrail 1](#1-qa-approval-gate) for full details.

---

## Claude Code hooks

Configured in `~/.claude/settings.json` and executed by the Claude Code harness, not by git. They replicate git hook behaviour inside Claude Code sessions and add PR-creation enforcement.

### PostToolUse — auto-start dev server

**Trigger:** after any `Write` or `Edit` tool call inside the untangle project directory.

Checks whether port 5173 is already in use. If not, starts `npm run dev` in the background. The dev server is available from the first file edit in a session — no manual `npm run dev` needed.

### PostToolUse — stop dev server after push

**Trigger:** after any `Bash` tool call that runs `git push` inside the untangle project directory.

Kills the process on port 5173. Mirrors the `post-merge` git hook so servers don't linger after a push.

### PreToolUse — QA check before PR creation

**Trigger:** before any `Bash` tool call that invokes `gh pr create`.

See [guardrail 2](#2-pr-creation-gate) for full details.

### Stop — session commit gate

**Trigger:** end of every Claude Code session.

See [guardrail 3](#3-session-commit-gate) for full details.

---

## Helper scripts

| Script | Purpose |
|--------|---------|
| `scripts/install-hooks.sh` | Copies hook scripts from `scripts/` to `.git/hooks/` and sets execute bits. Run automatically by `npm prepare`. |
| `scripts/kill-port.sh` | Kills the process on a given port. Tries `lsof` (macOS/Linux/Git Bash) first, falls back to PowerShell (Windows). Used by `post-checkout` and `post-merge`. |
| `scripts/check-qa-approved.sh` | Reads the QA approval marker and exits 1 with an error if missing or stale. Called by `pre-push`. |
| `scripts/mark-qa-approved.sh` | Manual alternative to `/qa-review`: runs tests and writes the QA approval marker. Use `--e2e` to also run the E2E suite. The code review itself remains your responsibility. |
| `scripts/bug-tracker.mjs` | CLI for creating and closing GitHub bug issues. Commands: `create`, `close`, `find`. Called by the QA review skill, the `post-commit` hook, and CI. |

---

## Claude Code skills

Skills are custom slash commands defined in `.claude/skills/`. They run inside Claude Code sessions and orchestrate multi-step workflows. Invoke them by typing `/skill-name` in a Claude Code conversation.

### /qa-review

**When to run:** before pushing a branch or creating a pull request.

Performs a full pre-PR review of everything changed on the current branch relative to `main`, then writes a QA approval marker so `pre-push` and `gh pr create` will proceed.

**What it does, in order:**

1. **Diffs the branch** — lists every changed file, grouped as source, tests, docs, or config. Resolves the project root correctly for git worktrees.

2. **Code quality review** — inspects each changed source file for contradictory logic, vague logic, inefficiency, flakiness, and maintainability issues. For each bug found, opens a GitHub issue **before** fixing it, then closes the issue with root-cause and fix details after the fix. Deduplication: if an open issue with the same title already exists, it reuses it.

3. **Test coverage** — writes missing unit or E2E tests, then runs the full suite. If a test failure is a source bug, creates a GitHub issue before fixing it and closes it after.

4. **Documentation review** — checks every changed `.md` file plus `README.md` and `CLAUDE.md`, and updates any that are now wrong or incomplete.

5. **Final verification** — runs all tests again; blocks on any failure.

6. **Writes the approval marker** — creates `.git/claude-qa/<branch>.approved` containing the current commit hash.

7. **Reports** — summarises issues fixed, tests written, docs updated, and states APPROVED or BLOCKED.

### /report-bug

**When to run:** when you discover a bug through manual testing.

Guides you through capturing observed behaviour, expected behaviour, and reproduction steps, then opens a `bug`-labelled GitHub issue via `scripts/bug-tracker.mjs`. Deduplication is built in. Once the bug is fixed, include `Fixes #N` in the commit message — the `post-commit` hook will close the issue automatically.

### /wiki-update

**When to run:** after a direct push to `main`. (PR merges trigger the GitHub Actions workflow automatically — you only need this for hotfixes or direct commits.)

Reviews all wiki pages against the recent diff and updates any that are out of date. Clones the wiki repo if not already present, runs `scripts/update-wiki.mjs` (requires `ANTHROPIC_API_KEY`), commits, and pushes.

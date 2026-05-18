# Developer Workflow

This page describes how to make changes to Untangle — which steps are manual, which are automated, and when to run each skill.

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
    BLOCK1["❌ Push blocked"]:::blocked --> QA_CHOICE
    PRE_PUSH -- Yes --> PUSHED[Push succeeds]:::done

    PUSHED --> PR_CREATE
    PR_CREATE[gh pr create]:::manual --> CC_HOOK

    CC_HOOK{"⚡ PreToolUse hook
    QA marker present
    and current?"}:::auto
    CC_HOOK -- No --> BLOCK2
    BLOCK2["❌ PR blocked"]:::blocked --> QA_CHOICE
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

Scans the commit message for `Fixes #N`, `Closes #N`, or `Resolves #N` (case-insensitive). For each issue number found, calls `scripts/bug-tracker.mjs close` to post a resolution comment on the GitHub issue and close it. The comment includes the commit subject as the fix summary.

Skipped inside git worktrees — the `/qa-review` skill handles issue closing there directly.

### pre-push

**Trigger:** `git push` on any branch except `main`/`master`.

Calls `scripts/check-qa-approved.sh`, which looks for a QA approval marker at `.git/claude-qa/<branch>.approved`. The push is blocked if no marker exists or if the marker's commit doesn't match `HEAD`.

To satisfy the check:
- **Claude Code:** run `/qa-review`
- **Manual:** run `sh scripts/mark-qa-approved.sh`

Skipped inside git worktrees.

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

Runs the same QA marker check as `pre-push`: verifies `.git/claude-qa/<branch>.approved` exists and matches `HEAD`. Blocks PR creation if the review is missing or stale. This is a second enforcement point that catches PRs created directly via the CLI without a prior push.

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

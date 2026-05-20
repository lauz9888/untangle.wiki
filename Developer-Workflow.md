# Developer Workflow

This page describes how to make changes to Untangle — which steps are manual, which are automated, and how the guardrails that protect code quality are enforced.

Changes follow one of two paths depending on whether you're working with Claude Code. Both paths enforce the same guardrails and produce the same artifacts.

---

## Automated workflow (with Claude Code)

When you send Claude Code a message describing a change, a `UserPromptSubmit` hook detects the intent and kicks off a ten-step pipeline. Each step is a Claude Code skill. A `Stop` hook in `.claude/settings.json` reads the pipeline state after each response and automatically chains to the next skill — no manual `/commands` needed between steps.

```mermaid
flowchart TD
    classDef manual  fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef auto    fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef skill   fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef blocked fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    classDef done    fill:#f3f4f6,stroke:#6b7280,color:#111827

    DEV([Send change request to Claude]):::manual --> DETECT
    DETECT("⚡ UserPromptSubmit hook
    detects change request"):::auto --> REQ

    REQ["/requirement-analysis
    Captures and validates requirements"]:::skill
    REQ -->|"approved · ⚡ Stop hook"| SOL

    SOL["/solution-analysis
    Designs approach + NFR risk assessment"]:::skill
    SOL -->|"approved · ⚡ Stop hook"| IMPL

    IMPL["/solution-implementation
    Writes the code"]:::skill
    IMPL -->|"complete · ⚡ Stop hook"| IMPLR

    IMPLR["/implementation-analysis
    Verifies code matches spec"]:::skill
    IMPLR -->|"approved · ⚡ Stop hook"| UNIT

    UNIT["/unit-test-analysis
    Updates and runs unit tests"]:::skill
    UNIT -->|"passing · ⚡ Stop hook"| E2E

    E2E["/e2e-test-analysis
    Updates and runs E2E tests"]:::skill
    E2E -->|"passing · ⚡ Stop hook"| DOC

    DOC["/document-analysis
    Updates docs · asks about deploy"]:::skill
    DOC --> DQ{Manual test\nfirst?}:::manual

    DQ -- Yes --> DB["/deploy-branch
    CI checks + push to branch"]:::skill
    DB --> MT([Developer tests in browser]):::manual --> DM
    DQ -- No --> DM

    DM["/deploy-main
    CI + create PR + merge"]:::skill
    DM --> MERGED([Merged to main]):::done
    MERGED --> PDR["/post-deploy-report
    Generates change report"]:::skill
    PDR --> WIKI("/wiki-update
    Wiki pages updated"):::skill

    IMPL -.->|loop-back| REQ
    IMPL -.->|loop-back| SOL
    IMPLR -.->|loop-back| REQ
    IMPLR -.->|loop-back| SOL
    SOL -.->|loop-back| REQ
```

**Legend:**
- 🔵 Blue — action you perform
- 🟡 Yellow — Claude Code skill (`/command`)
- 🟢 Green — runs automatically (hook or CI)

### Pipeline steps

| # | Skill | What it does | Advances when |
|---|-------|-------------|--------------|
| 1 | `/requirement-analysis` | Captures requirements, validates against existing codebase, resolves ambiguities | Developer approves requirements |
| 2 | `/solution-analysis` | Designs approach, identifies files affected, assesses non-functional risks (reactivity, performance, persistence, accessibility, test stability, security) | Developer approves solution |
| 3 | `/solution-implementation` | Writes the code following the approved solution exactly | Implementation complete |
| 4 | `/implementation-analysis` | Verifies code matches requirement and solution; raises and fixes any bugs | Implementation approved |
| 5 | `/unit-test-analysis` | Reviews, updates, and runs affected unit tests; fixes any source bugs found | All affected tests passing |
| 6 | `/e2e-test-analysis` | Reviews, updates, and runs affected E2E tests; fixes any source bugs found | All affected tests passing |
| 7 | `/document-analysis` | Updates README and CLAUDE.md; asks developer about deployment path | Developer chooses path |
| 8a | `/deploy-branch` | CI build + unit + E2E; pushes to branch for manual testing | Developer ready to merge |
| 8b | `/deploy-main` | Full CI + create PR + merge to main; writes QA marker | Merged |
| 9 | `/post-deploy-report` | Pulls PR and issue data from GitHub; generates an analytical change report committed to `reports/` | Report committed |

### Loop-backs

Any step can route back to an earlier step when it discovers a gap. Loop-backs are automatic — the skill writes a reason and target to workflow state, the `Stop` hook routes back with full context, and the pipeline resumes forward from there.

| From | Can loop back to | Triggered when |
|------|-----------------|---------------|
| `/solution-analysis` | `/requirement-analysis` | Requirements are incomplete or contradictory |
| `/solution-implementation` | `/requirement-analysis` | Gap discovered during coding |
| `/solution-implementation` | `/solution-analysis` | Planned approach is unworkable |
| `/implementation-analysis` | `/requirement-analysis` | Fundamental requirement gap in the implementation |
| `/implementation-analysis` | `/solution-analysis` | Solution design needs revision |

### Bug reporting

Every step that finds a bug triggers `/report-bug` automatically, providing the source label, title, and details. `/report-bug` creates the GitHub issue, fixes the bug, closes the issue, and returns control to the calling step. The developer can also run `/report-bug` at any time for bugs found outside the pipeline.

### Workflow state

The pipeline persists state to `.claude/workflow/state.json` (gitignored, per-developer). If a session is interrupted mid-pipeline, the next Claude Code session detects the active state and offers to resume from the last completed step.

```
node scripts/workflow-state.mjs get       # inspect current state
node scripts/workflow-state.mjs reset     # clear state and start fresh
```

---

## Manual workflow

For changes made without Claude Code, run each step yourself. `/qa-review` replaces steps 3–7 of the automated pipeline in a single pass; `scripts/mark-qa-approved.sh` does the same without Claude Code.

```mermaid
flowchart TD
    classDef manual  fill:#dbeafe,stroke:#3b82f6,color:#1e3a5f
    classDef auto    fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef skill   fill:#fef9c3,stroke:#ca8a04,color:#713f12
    classDef blocked fill:#fee2e2,stroke:#ef4444,color:#7f1d1d
    classDef done    fill:#f3f4f6,stroke:#6b7280,color:#111827

    EDIT([Edit source files]):::manual --> TEST
    TEST[Test in browser]:::manual --> BUGQ{Bug found?}
    BUGQ -- Yes --> REPORT["/report-bug"]:::skill
    REPORT --> FIX[Fix the bug]:::manual --> COMMIT
    BUGQ -- No --> REVIEW

    REVIEW{Claude Code?}:::manual
    REVIEW -- Yes --> QA["/qa-review
    Code review + tests + docs + marker"]:::skill
    REVIEW -- No --> MARK["sh scripts/mark-qa-approved.sh
    Tests + writes marker"]:::manual
    QA --> COMMIT
    MARK --> COMMIT

    COMMIT[git commit]:::manual --> POST_COMMIT("⚡ post-commit hook
    Fixes #N → closes issue"):::auto --> PUSH

    PUSH[git push]:::manual --> PREPUSH{"⚡ pre-push hook
    QA marker valid?"}:::auto
    PREPUSH -- No --> BLOCKED1["❌ Blocked
    Run /qa-review or mark-qa-approved.sh"]:::blocked
    BLOCKED1 --> REVIEW
    PREPUSH -- Yes --> PUSHED[Push succeeds]:::done

    PUSHED --> PR[gh pr create]:::manual --> PRHOOK{"⚡ PreToolUse hook
    QA marker valid?"}:::auto
    PRHOOK -- No --> BLOCKED2["❌ Blocked
    Run /qa-review or mark-qa-approved.sh"]:::blocked
    BLOCKED2 --> REVIEW
    PRHOOK -- Yes --> CI

    subgraph ci_box ["⚡ GitHub Actions CI"]
        CI[Unit + E2E + Build]:::auto --> CIQ{All pass?}
        CIQ -- No --> CI_ISSUE[Issue auto-created]:::auto
        CIQ -- Yes --> MERGED[Merged to main]:::done
    end

    CI_ISSUE --> FIX_CI[Fix failure]:::manual --> COMMIT
    MERGED --> WIKI("/wiki-update"):::skill
```

---

## Guardrails

Guardrails are automated enforcement points that prevent code quality and process problems from reaching the shared repository. Each one is active at a specific moment in the workflow and cannot be bypassed without explicitly working around it.

There are four guardrails:

| # | Guardrail | Enforced by | Trigger |
|---|-----------|-------------|---------|
| 1 | [QA Approval Gate](#1-qa-approval-gate) | `pre-push` git hook | `git push` |
| 2 | [PR Creation Gate](#2-pr-creation-gate) | `PreToolUse` Claude Code hook | `gh pr create` |
| 3 | [Issue Auto-Close](#3-issue-auto-close) | `post-commit` git hook | `git commit` |
| 4 | [CI Pipeline Gate](#4-ci-pipeline-gate) | GitHub Actions | PR open / push to PR branch |

---

### 1. QA Approval Gate

**What it prevents:** pushing a branch that has not passed QA review, or that has had commits added since the last review.

**How it works:**

The approval marker is written by either:
- `/deploy-main` (automated workflow) — after all CI checks pass as part of the deployment step
- `/qa-review` (manual workflow, Claude Code) — after code review, tests, and docs pass
- `sh scripts/mark-qa-approved.sh` (manual workflow, no Claude Code) — after tests pass

The marker file is:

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

The approval is **commit-exact**: adding a single commit invalidates it and requires re-running the approval step.

**To satisfy this guardrail:**
- Automated workflow: complete the pipeline through `/deploy-main`
- Claude Code manual: `/qa-review`
- No Claude Code: `sh scripts/mark-qa-approved.sh` (add `--e2e` to also run the E2E suite)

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

**To satisfy this guardrail:** same as guardrail 1.

---

### 3. Issue Auto-Close

**What it prevents:** bug issues being left open on GitHub after the bug has been fixed, which would pollute the issue tracker with stale bugs and make it hard to see what is actually broken.

**How it works:**

This guardrail is not blocking — it fires automatically after every commit on the manual workflow path and closes linked issues without requiring any manual action beyond writing the commit message correctly.

Note: the `post-commit` hook skips inside git worktrees. Commits made during the automated pipeline therefore do not trigger it — issues raised during the pipeline are closed explicitly by `/report-bug` instead.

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

### 4. CI Pipeline Gate

**What it prevents:** merging code that breaks the unit test suite, E2E test suite, or production build.

**How it works:**

GitHub Actions runs the CI workflow automatically on every pull request and on every push to the PR branch. No manual trigger is needed.

**Enforcement — GitHub Actions CI:**

There are two pipelines. The branch pipeline runs on pull requests; the main pipeline runs on every push to `main`.

**Branch pipeline** (`.github/workflows/branch.yml`) — five parallel jobs:

- **Build** — `npm run build` (Vite)
- **Unit tests** — `npm test -- --run` (Vitest)
- **Coverage gate** — `npm run test:coverage` — fails if any threshold drops below 80%
- **E2E tests** — `npm run test:e2e -- --project=functional` (Playwright)
- **Basic accessibility** — `npm run test:e2e -- --project=accessibility` (axe, blocks on serious/critical violations)

**Main pipeline** (`.github/workflows/main.yml`) — nine quality gates:

- **Lint / format check** — ESLint + Prettier
- **Build**, **Unit tests**, **Coverage gate**, **E2E tests**, **Accessibility** — same as branch
- **Security audit** — `npm audit --audit-level=high --omit=dev`
- **PWA validation** — Lighthouse CI (accessibility ≥ 90, best-practices ≥ 90, PWA installability)
- **Documentation check** — `node scripts/check-docs.mjs`

If any job fails:

1. GitHub marks the PR or push as failing and **blocks merging**.
2. `scripts/bug-tracker.mjs create` is called automatically with source `ci-unit-tests` or `ci-e2e-tests`, opening a GitHub issue labelled `bug`. Deduplication is built in — if an open issue with the same title already exists, no duplicate is created.

**To satisfy this guardrail:** fix the failure, then run `node scripts/bug-tracker.mjs close` to close the issue (or include `Fixes #N` in the commit message so the `post-commit` hook closes it). Push to the PR branch — CI re-runs automatically.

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

See [guardrail 3](#3-issue-auto-close) for full details.

### pre-push

**Trigger:** `git push` on any branch except `main`/`master`.

See [guardrail 1](#1-qa-approval-gate) for full details.

---

## Claude Code hooks

Claude Code hooks are shell commands registered in settings files and executed by the Claude Code harness at specific lifecycle events. Untangle uses two tiers of hooks.

### Project-level hooks (`.claude/settings.json`)

Checked into the repository — applies to every developer using Claude Code on this project. No manual setup required.

**`UserPromptSubmit` — workflow detection and state injection**

Runs before every message is processed by Claude. It reads `.claude/workflow/state.json` and:

- If a workflow is **active**: injects the current pipeline state as context so Claude knows which step it's on and what's been approved.
- If **no workflow is active** and the message looks like a code change request (based on verb patterns): tells Claude to start `/requirement-analysis` automatically without asking the developer first.

**`Stop` — workflow step chaining**

Runs after every Claude Code response. It reads `.claude/workflow/state.json` and:

- If `pending_next_step` is set and `awaiting_input` is not set: updates `current_step`, clears the flag, then returns `exit 2` with a message telling Claude to immediately run the next skill. This causes Claude Code to continue the session rather than ending it.
- If `awaiting_input` is set: returns `exit 0` without advancing — the pipeline stays on the current step until the developer answers the pending question.
- If a loop-back is pending: routes to the earlier step with the loop-back reason as context.
- If no transition is pending: returns `exit 0` (normal stop).

**`PreToolUse` — branch protection and src edit gate**

Trigger: before any `Edit` or `Write` tool call.

Runs `scripts/check-edit-gate.mjs` before every file edit. It enforces two rules:

1. **Branch protection** — blocks all file edits when the current branch is `main`. All changes must be made on a feature branch. If you're on main, run `/solution-analysis` to create one (automated workflow) or `git checkout -b feature/<name>` manually.
2. **Src edit gate** — for edits to files under `src/`, the script checks additional conditions (e.g. that a workflow step is active when in the automated pipeline). Edits to tests, scripts, config, and docs are unrestricted.

If blocked, the hook prints a `[BRANCH PROTECTION]` message explaining what to do. If branch detection fails (e.g. in a detached HEAD), the hook allows the edit to proceed.

### User-level hooks (`~/.claude/settings.json`)

Configured per-developer. Applied across all projects; not checked into the repo.

**`PostToolUse` — auto-start dev server**

Trigger: after any `Write` or `Edit` tool call inside the untangle project directory.

Checks whether port 5173 is already in use. If not, starts `npm run dev` in the background. The dev server is available from the first file edit in a session — no manual `npm run dev` needed.

**`PostToolUse` — stop dev server after push**

Trigger: after any `Bash` tool call that runs `git push` inside the untangle project directory.

Kills the process on port 5173. Mirrors the `post-merge` git hook so servers don't linger after a push.

**`PreToolUse` — QA check before PR creation**

Trigger: before any `Bash` tool call that invokes `gh pr create`.

See [guardrail 2](#2-pr-creation-gate) for full details.

---

## Helper scripts

| Script | Purpose |
|--------|---------|
| `scripts/install-hooks.sh` | Copies hook scripts from `scripts/` to `.git/hooks/` and sets execute bits. Run automatically by `npm prepare`. |
| `scripts/kill-port.sh` | Kills the process on a given port. Tries `lsof` (macOS/Linux/Git Bash) first, falls back to PowerShell (Windows). Used by `post-checkout` and `post-merge`. |
| `scripts/check-qa-approved.sh` | Reads the QA approval marker and exits 1 with an error if missing or stale. Called by `pre-push` and the `PreToolUse` hook. |
| `scripts/mark-qa-approved.sh` | Manual alternative to `/qa-review`: runs tests and writes the QA approval marker. Use `--e2e` to also run the E2E suite. The code review itself remains your responsibility. |
| `scripts/bug-tracker.mjs` | CLI for creating and closing GitHub bug issues. Commands: `create`, `close`, `find`. Called by `/report-bug`, the `post-commit` hook, and CI. |
| `scripts/workflow-state.mjs` | CLI for reading and writing the pipeline state file (`.claude/workflow/state.json`). Used by the workflow skills and project-level hooks to pass state between pipeline steps. Commands: `get`, `start`, `approve`, `set`, `await-input`, `clear-awaiting`, `loop-back`, `reset`, `check-transition`, `check-prompt`. |

---

## Claude Code skills

Skills are custom slash commands defined in `.claude/skills/`. They run inside Claude Code sessions and can be invoked by typing `/skill-name`. The ten pipeline skills are chained automatically by the workflow hooks; the remaining three are standalone utilities.

### Pipeline skills

#### /requirement-analysis

**Step 1 of the automated pipeline.**

Reads the current workflow state and any loop-back context from a prior step. Works with the developer through a sequence of focused questions to establish: what (exact behaviour), why (the goal), scope (what's in and out), acceptance criteria, edge cases, and constraints. Validates the requirement against the existing codebase to catch conflicts before implementation begins.

When requirements are approved, saves a structured summary to workflow state and queues `/solution-analysis` as the next step.

#### /solution-analysis

**Step 2 of the automated pipeline.**

Reads the approved requirements and explores every file the change will touch. Proposes 1–3 concrete approaches with advantages and trade-offs. Assesses non-functional risks across six areas before the solution is approved:

- **Reactivity correctness** — Vue reactivity pitfalls (direct array mutation, destructuring, sync between composables)
- **Performance** — reactive computations that re-run unnecessarily, expensive operations in computed properties
- **Persistence and data integrity** — localStorage schema changes that could silently discard existing user data
- **Accessibility** — keyboard navigation, ARIA attributes, screen reader announcements for new interactive elements
- **Test stability** — timing dependencies or global state patterns that could make tests flaky
- **Security** — user-provided strings rendered as HTML, localStorage data treated as trusted

Each identified risk must have a concrete mitigation baked into the solution, not deferred. If a risk requires a requirement decision, loops back to `/requirement-analysis`.

When the solution is approved, saves a structured summary (including NFR mitigations) to workflow state and queues `/solution-implementation`.

#### /solution-implementation

**Step 3 of the automated pipeline.**

Reads approved requirements and solution from workflow state and implements the code change. Follows existing patterns exactly (naming conventions, composable structure, component style, test setup). Makes only the changes needed for the approved requirement — no surrounding refactoring.

If a pre-existing bug is discovered, triggers `/report-bug` with source `development` before fixing. If a gap is found that requires revisiting requirements or the solution, triggers an automatic loop-back.

When implementation is complete, saves a summary and queues `/implementation-analysis`.

#### /implementation-analysis

**Step 4 of the automated pipeline.**

Reviews the git diff against the approved requirement and solution. Checks for requirement coverage, solution conformance, logic correctness, and scope creep. For any bug found, triggers `/report-bug` with source `qa-review`. For fundamental gaps, triggers loop-backs to the appropriate earlier step.

When the implementation is verified, approves it and queues `/unit-test-analysis`.

#### /unit-test-analysis

**Step 5 of the automated pipeline.**

Identifies which unit tests are affected by the change. Adds, removes, or updates tests as needed following the project's two-file pattern: `composable.test.js` (uses `vi.resetModules()`) and `components.test.js` (uses `vi.mock(...)`). Runs only the affected test files. For source bugs found via failing tests, triggers `/report-bug` with source `unit-test`.

When all affected tests pass, queues `/e2e-test-analysis`.

#### /e2e-test-analysis

**Step 6 of the automated pipeline.**

Identifies which E2E tests are affected. Adds, removes, or updates tests following the project's spec-file pattern, using shared helpers from `tests/e2e/helpers.js`. Runs only the affected specs. For source bugs, triggers `/report-bug` with source `e2e-test`.

When all affected tests pass, queues `/document-analysis`.

#### /document-analysis

**Step 7 of the automated pipeline.**

Reviews `README.md`, `CLAUDE.md`, and any `.md` files changed in the branch. Updates any documentation that is now incorrect, incomplete, or missing. Does not document internal implementation details.

Presents the developer with a summary of everything completed in the pipeline and asks whether to deploy to a branch for manual testing (`/deploy-branch`) or directly to main (`/deploy-main`).

#### /deploy-branch

**Step 8a of the automated pipeline (manual testing path).**

Runs the full CI pipeline locally in order: build check, unit tests, E2E tests. For any failure caused by a source bug, triggers `/report-bug` with source `ci-unit-tests` or `ci-e2e-tests`. Commits all changes, pushes to the remote branch, and tells the developer where to access it. Waits for the developer to complete manual testing before `/deploy-main` is triggered.

#### /deploy-main

**Step 8b of the automated pipeline (deployment step).**

Runs the full CI pipeline locally in order. Commits any uncommitted changes. Writes the QA approval marker so the `pre-push` and `PreToolUse` guardrails are satisfied. Creates a pull request with a structured body and merges it. Deletes the source branch. Triggers `/post-deploy-report` to generate a change report. Resets workflow state.

#### /post-deploy-report

**Step 9 of the automated pipeline.**

Runs after `/deploy-main` has merged the change. Reads the workflow state for the PR number, fetches PR metadata and any linked issue data from the GitHub API, then writes an analytical change report to `reports/YYYY-MM-DD-pr-N-slug.md`. The report covers what changed, why, and a bug analysis section that cross-references any issues raised and resolved during the pipeline. The file is committed directly to `main`.

---

### Utility skills

#### /qa-review

**When to run:** on the manual workflow path, before pushing a branch or creating a pull request. Not needed when using the automated pipeline — `/deploy-main` handles everything it does.

Performs a full pre-PR review of everything changed on the current branch relative to `main`, then writes the QA approval marker.

**What it does, in order:**

1. **Diffs the branch** — lists every changed file, grouped as source, tests, docs, or config. Resolves the project root correctly for git worktrees.
2. **Code quality review** — inspects each changed source file for contradictory logic, vague logic, inefficiency, flakiness, and maintainability issues. Triggers `/report-bug` with source `qa-review` for each bug before fixing.
3. **Test coverage** — writes missing unit or E2E tests, then runs the full suite. Triggers `/report-bug` with source `unit-test` or `e2e-test` for test failures caused by source bugs.
4. **Documentation review** — checks every changed `.md` file plus `README.md` and `CLAUDE.md`, and updates any that are now wrong or incomplete.
5. **Final verification** — runs all tests again; blocks on any failure.
6. **Writes the approval marker** — creates `.git/claude-qa/<branch>.approved` containing the current commit hash.
7. **Reports** — summarises issues fixed, tests written, docs updated, and states APPROVED or BLOCKED.

#### /report-bug

**When to run:** triggered automatically by any pipeline skill that finds a bug. Can also be run manually by the developer at any time — during manual browser testing, code reading, or any other moment.

Accepts context from the triggering skill (source label, title, and details) and creates a GitHub issue via `scripts/bug-tracker.mjs`. If run manually, asks the developer for the same information. After the issue is created, fixes the bug, closes the issue with root cause and fix details, then returns control to the skill that triggered it (or advises the developer if run manually).

Source labels used:

| Where the bug was found | Source |
|---|---|
| During code writing (`/solution-implementation`) | `development` |
| During code review (`/implementation-analysis`, `/qa-review`) | `qa-review` |
| Unit test failure | `unit-test` or `ci-unit-tests` |
| E2E test failure | `e2e-test` or `ci-e2e-tests` |
| Developer manual testing | `manual` |

#### /wiki-update

**When to run:** automatically as part of `/deploy-main` after every push to main. Can also be run manually (e.g. after a direct wiki edit).

Reviews all wiki pages against the recent diff and updates any that are out of date. Clones the wiki repo if not already present, runs `scripts/update-wiki.mjs` through the developer's local Claude Code session, commits, and pushes.

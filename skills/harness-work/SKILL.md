---
name: harness-work
description: "HAR: Execute Plans.md tasks from single task to full parallel team run. Trigger: implement, execute, do everything, breezing, team run, parallel, composer, composer 2.5. Do NOT load for: planning, review, release, setup."
description-en: "HAR: Execute Plans.md tasks from single task to full parallel team run. Trigger: implement, execute, do everything, breezing, team run, parallel, composer, composer 2.5. Do NOT load for: planning, review, release, setup."
description-ja: "HAR: Execute Plans.md tasks from a single task to a full parallel team run. Triggered by implement, execute, do everything, breezing, team run, parallel, composer, composer 2.5. Do not use for planning, review, release, or setup."
kind: workflow
purpose: "Execute Plans.md tasks end to end"
trigger: "implement, execute, do everything, breezing, team run, parallel, composer, composer 2.5, composer mode"
shape: workflow
role: executor
pair: harness-review
owner: harness-core
since: "2026-05-05"
allowed-tools: ["Read", "Write", "Edit", "Grep", "Glob", "Bash", "Task", "Monitor"]
argument-hint: "[all] [task-number|range] [--codex] [--parallel N] [--no-commit] [--resume id] [--breezing] [--auto-mode] [--tdd-bypass]"
user-invocable: true
effort: high
---

# Harness Work

The integrated execution skill of Harness.
It consolidates the following old skills:

- `work` — implement Plans.md tasks (auto scope decision)
- `impl` — feature implementation (task-based)
- `breezing` — full automatic team execution
- `parallel-workflows` — parallel workflow optimization
- `ci` — recovery on CI failure

## Quick Reference

| User input | Mode | Behavior |
|------------|--------|------|
| `/harness-work` | **auto** | auto-decide by task count (see below) |
| `/harness-work all` | **auto** | run all incomplete tasks in auto mode |
| `/harness-work 3` | solo | immediately run only task 3 |
| `/harness-work --parallel 5` | parallel | parallel run with 5 workers (forced) |
| `/harness-work --codex` | codex | delegate to the Codex CLI (only when explicit) |
| Cursor host (adapter candidate) | cursor | Task/subagent routing via `.cursor/AGENTS.md`; not auto-selected |
| `/harness-work --breezing` | breezing | force team execution |
| `/harness-work 3 --plan roadmap` | solo | run task 3 from the named Plans `roadmap` |

## Execution Mode Auto Selection (auto-decision when no flag)

When there is no explicit mode flag (`--parallel`, `--breezing`, `--codex`),
auto-select the optimal mode by the target task count:

| Target task count | Auto-selected mode | Reason |
|-------------|---------------|------|
| **1** | Solo | minimal overhead. Direct implementation is fastest |
| **2-3** | Parallel (Task tool) | the threshold where the benefit of Worker separation starts |
| **4+** | Breezing | the three-way separation of Lead coordination + Worker parallelism + independent Reviewer is effective |

### Rules

1. **An explicit flag always overrides auto mode**
   - `--parallel N` → Parallel mode (regardless of task count)
   - `--breezing` → Breezing mode (regardless of task count)
   - `--codex` → Codex mode (regardless of task count)
2. **`--codex` fires only when explicit**. Since some environments do not have the Codex CLI installed, it is not auto-selected
3. `--codex` can be combined with other modes: `--codex --breezing` → Codex + Breezing

## Execution Backend Selection

The backend (which runtime **implements**) is orthogonal to the execution mode (topology: solo / parallel / breezing).
Whereas the execution mode decides "how many workers and how to split the run," the backend decides "who moves the hand that implements."

| backend | Who implements | Delegation command |
|---------|------------|------------|
| `claude` (default) | Task subagent (`agents/worker.md`) | spawn a worker with the Agent tool |
| `codex` | Codex CLI | `bash "${HARNESS_PLUGIN_ROOT}/scripts/codex-companion.sh" task --write "<prompt>"` |
| `cursor` | cursor-agent (model `composer-2.5-fast`) | `bash "${HARNESS_PLUGIN_ROOT}/scripts/cursor-companion.sh" task --write --workspace <worktree> "<prompt>"` |

### Resolution Procedure

Resolve once at the start of the run. The backend decision must **always go through the resolver**; do not decide by reading only the `HARNESS_IMPL_BACKEND` env directly:

```bash
bash "${HARNESS_PLUGIN_ROOT}/scripts/resolve-impl-backend.sh"
```

precedence (highest first): `--backend <v>` / `--cursor` / `--codex` flags > `HARNESS_IMPL_BACKEND` env var > the same-name line in the project `env.local` > the same-name line in the user `~/.config/claude-harness/impl-backend.env` > the default `claude`. Project settings override the user scope.
An explicit flag (`--backend` / `--cursor` / `--codex`) always overrides env / file / default.

### Natural Language backend trigger

When the user says `composer` / `Composer with` / `composer 2.5` / `composer mode`, treat it as a `cursor backend` specification.
This is the same intent as `--cursor`, but the resolved backend value must always be resolved with `resolve-impl-backend.sh`.
When resolving, pass `--backend cursor` as an explicit override so it takes priority over env / project / user file / default.
The Lead does not interpret `composer` as an additional agent inside the Claude Worker; following the non-`claude` backend convention, it calls `cursor-companion.sh` directly without inserting a Worker agent.

### role-scoped constraint

The backend is **role-scoped**. Only the implementation (worker) role uses the resolved backend.
Both the Reviewer and Advisor roles are always fixed to the brain (`--host claude`, Opus).
Do not route the Reviewer to a cursor / codex backend (the backend that implemented must not review its own output).

```bash
# Only the implementation role follows the resolved backend (e.g. if backend=cursor, resolve composer-2.5-fast)
bash "${HARNESS_PLUGIN_ROOT}/scripts/model-routing.sh" --host cursor --role worker --field model
# review / advisor are always fixed to claude (Opus)
bash "${HARNESS_PLUGIN_ROOT}/scripts/model-routing.sh" --host claude --role reviewer --field model
bash "${HARNESS_PLUGIN_ROOT}/scripts/model-routing.sh" --host claude --role advisor --field model
```

> The authoritative source for model names is `model-routing.sh`. The `composer-2.5-fast` in this document is a reference value; the actual resolution follows the commands above (drift prevention).

### Topology of a non-`claude` backend (no Worker intervention)

When the backend is `codex` or `cursor`, **the Lead does not spawn a Worker agent (`claude-code-harness:worker`)**.
Instead, the Lead itself calls `cursor-companion.sh` / `codex-companion.sh` directly.
Worker-layer intervention happens only when backend=`claude`.

Wiring:

| backend | Path |
|---------|------|
| `claude` (default) | Lead → Worker (`claude-code-harness:worker` agent) → … → Lead review → cherry-pick |
| `codex` | Lead → `codex-companion.sh task --write` → Lead review → cherry-pick |
| `cursor` | Lead → `cursor-companion.sh task --write --workspace <isolated-wt>` → Lead review → cherry-pick |

On a non-claude backend, inserting a Worker in between makes it a two-stage delegation of Lead → Worker → companion → composer/codex, and the Worker's reason for being (the self_review 5-item gate via the agent contract) spins idle (since on non-claude, neither `worker-report.v1` nor `self_review` is generated). The Lead skips the Worker and calls the companion directly.

Even for a companion call on a non-claude backend, the Lead first creates a dedicated worktree, normalizes the companion stdout to a `companion-result.v1`-equivalent `{baseCommit, commit, worktreePath, branch, files_changed, summary}`, and then passes it to the existing Lead review / cherry-pick path. On `REQUEST_CHANGES`, instead of using `SendMessage`, re-run `cursor-companion.sh` / `codex-companion.sh` in the same worktree, re-review `baseCommit..HEAD`, and range cherry-pick.

### self_review gate of a non-`claude` backend

When the backend is `codex` or `cursor`, neither `worker-report.v1` nor the `self_review` array is generated.
So the Lead **skips** the self_review gate and makes the Lead's diff review the only quality gate (the same treatment as the existing codex path).

### Banner for the cursor backend (required before delegation)

When the backend is `cursor`, the Lead must always output the following 1-line banner before delegation:

```
⚠️ cursor backend: model=composer-2.5-fast / the R01-R13 guardrails do not apply inside cursor-agent / output is untrusted until the Lead review
```

A cursor write delegation runs inside a worktree with a dedicated `.git`, and the Lead cherry-picks to main (R01-R13 apply on the cherry-pick path).
For governance details see `.claude/rules/cursor-cli-only.md`.

### The Lead's pre-cherry-pick gate (contract grep required)

Before taking a non-claude backend (cursor / codex) output into main, the Lead must always pass a **two-stage gate of visual diff + contract grep**. Do not APPROVE on the visual diff alone.

| Gate | Command | What it detects |
|--------|----------|----------------|
| visual diff | `git show <sha>` | whether the change is as intended, no other files touched, support tier wording unchanged |
| contract grep | `bash tests/test-support-claim-wording.sh` | breakage of the public support wording |
| contract grep | `bash scripts/ci/check-consistency.sh` | breakage of the fixed-string contracts for i18n / locale / mirror / capability matrix |
| contract grep | `bash tests/validate-plugin.sh` | the plugin distribution contract and hook wiring |

**Cherry-pick only when all PASS**. If even one fails, revert or re-delegate to composer (explicitly to keep the same string contract).

Reason: docs / README / locale / capability-matrix / spec.md have **fixed-string contracts** monitored by grep (e.g. `5動詞ワークフロー` in `README_ja.md`). composer tends to mechanically reduce surface-level linguistic duplication, and even if a visual diff looks like a "clean dedup," it can break a fixed phrase.

## Options

| Option | Description | Default |
|----------|------|----------|
| `all` | target all incomplete tasks | - |
| `N` or `N-M` | task number/range | - |
| `--parallel N` | number of parallel workers | auto |
| `--sequential` | force serial execution | - |
| `--codex` | delegate implementation to the Codex CLI (only when explicit; not auto-selected) | false |
| `--backend <claude\|codex\|cursor>` | explicit backend selection (applies to the worker role only; highest precedence) | claude |
| `--cursor` | cursor backend (like `--codex`, only when explicit. Not auto-selected since some environments lack cursor-agent) | false |
| `--plan NAME` | use the named plan in `plans/manifest.json` | active/default |
| `--no-commit` | suppress auto-commit | false |
| `--resume <id\|latest>` | resume the previous session. After a long gap, also using `/recap` is recommended | - |
| `--breezing` | Lead/Worker/Reviewer team execution | false |
| `--no-tdd` | skip the TDD phase | false |
| `--tdd-bypass` | bypass TDD enforcement only in an emergency. Leave `HARNESS_TDD_BYPASS_REASON` or an explicit reason in the audit | false |
| `--no-simplify` | skip Auto-Refinement | false |
| `--auto-mode` | explicitly enable the Harness-side Auto Mode rollout. Different from `--enable-auto-mode`, which became unnecessary in CC 2.1.111 | false |

## Progressive Disclosure

First confirm only the entry point, auto-selection, and stop conditions in this body.
Read the details only when needed.

| Detail | Reference |
|---|---|
| Concrete steps of Solo / Parallel / Codex / Breezing | `references/execution-modes.md` |
| Codex review, Reviewer fallback, AI Residuals, fix loop | `references/review-loop.md` |
| Generating the Solo / Breezing completion report | `references/completion-report.md` |
| Re-ticketing on test/CI failure | `references/failure-reticketing.md` |
| Criteria for the spec-of-record check | `docs/plans/spec-ssot.md` |

### Important Stop Conditions

- Stop when `Plans.md` is in the old format and DoD / Depends / Status cannot be read.
- When the spec affects an implementation decision but the project spec SSOT is not found, create/update the spec of record first, then implement.
- Do not proceed to implementation when the sprint-contract is required but not ready.
- Do not mark complete while a critical / major review finding remains.
- Do not resolve it by weakening tests, skipping them, or loosening expected values to match the implementation.
- Call helper scripts from `${HARNESS_PLUGIN_ROOT}/scripts/`, not the host project's `scripts/`.
- When there are multiple Plans.md, do not switch plans within one run. If needed, specify `--plan NAME` and start a new run.

> **Token Optimization (v2.1.69+)**: For lightweight tasks without git operations,
> enable `includeGitInstructions: false` in the plugin settings to
> reduce prompt tokens.

> **Prompt Cache (CC 2.1.108+)**: For longer implementations or work that uses `--resume` heavily,
> prefer `ENABLE_PROMPT_CACHING_1H=1`.

## Scope Dialog (when no arguments)

```
/harness-work
How far do you want to go?
1) Next task: the next incomplete task in Plans.md → run in Solo
2) Everything (recommended): complete all remaining tasks → auto mode selection by task count
3) By number: enter a task number (e.g. 3, 5-7) → auto mode selection by count
```

With arguments, run immediately (skip the dialog):
- `/harness-work all` → all tasks, auto mode selection
- `/harness-work 3-6` → 4 tasks, so Breezing auto-selected

## Effort Level Control (Opus 4.8 / v2.1.111+)

Effort is the official knob to choose the model's reasoning strength. It has 4 levels `low(○)/medium(◐)/high(●)/xhigh`,
and can be reset to default with `/effort auto` (`max` was removed in v2.1.72; `xhigh` is the successor).

On Opus 4.8, thinking is off by default, and effort is the main lever of reasoning depth (the effort impact is larger than on any past Opus).
When you observe "shallow reasoning," do not work around it with the prompt; raise the effort.
Therefore, for strengthening complex tasks, **abolish the method of injecting a free-text marker (the old `ultrathink`) into the spawn prompt**,
and unify on **choosing the Worker spawn effort tier from a complexity score**.
This is consistent with `docs/model-routing-policy.md` (do not infer effort from free-text) and
acceptance condition 5 of `.claude/rules/opus-4-7-prompt-audit.md` (`xhigh` is chosen by the caller).

### Multi-factor Scoring

At task start, sum the following scores.

| Factor | Condition | Score |
|------|------|--------|
| File count | 4+ files to change | +1 |
| Directory | includes core/, guardrails/, security/ | +1 |
| Keyword | includes architecture, security, design, migration | +1 |
| Failure history | a failure record of the same task exists in agent memory | +2 |
| Explicit specification | the PM template has `effort: high` / `effort: xhigh` (the old `ultrathink` is also accepted for compatibility) | +3 (auto-adopted) |

### How to Decide the effort tier (do not inject)

Decide the effort tier from the score as an **escalation signal** (do not **write** a marker string like `ultrathink` into the spawn prompt).
There are only 2 applicable levers:

- **session `/effort`**: before entering a batch of complex tasks, the host sets `/effort high` / `/effort xhigh` (a reliable session-level lever).
- **worker frontmatter**: the `effort` in `agents/worker.md` (default `medium`) is the floor. Since CC's Agent / Task spawn API does not expose a per-spawn effort specification, there is no mechanism to raise effort for each worker individually. Record the score in the `task_complexity_note` of `worker-report.v1`, which the Lead uses as material to decide whether to raise the session effort.

| Score | code-risk (includes core/guardrails/security/architecture/migration) | effort tier |
|--------|-----------------------------------|-------------|
| 0-2 | regardless | `medium` (the Worker frontmatter default) |
| ≥ 3 | no | `high` |
| ≥ 3 | yes | `xhigh` |

Apply the same logic in breezing mode (harness-work manages it in one place).
Since the Worker is Sonnet 4.6, `xhigh` is downgraded to an effective `high`, but the tier raise itself is effective (`docs/effort-level-policy.md`).

## Execution Mode Details

### Harness helper script root

Call the helper scripts Harness bundles from the plugin bundle root, never from the target project's `scripts/`.

```bash
HARNESS_PLUGIN_ROOT="${HARNESS_PLUGIN_ROOT:-${CLAUDE_PLUGIN_ROOT:-}}"
if [ -z "$HARNESS_PLUGIN_ROOT" ] && [ -n "${CLAUDE_SKILL_DIR:-}" ]; then
  probe="$(cd "${CLAUDE_SKILL_DIR}" && pwd)"
  while [ "$probe" != "/" ] && [ ! -d "$probe/scripts" ]; do
    probe="$(cd "$probe/.." && pwd)"
  done
  [ -d "$probe/scripts" ] && HARNESS_PLUGIN_ROOT="$probe"
fi
```

The later `node "${HARNESS_PLUGIN_ROOT}/scripts/..."` / `bash "${HARNESS_PLUGIN_ROOT}/scripts/..."` assume this resolved root.

### Backend-resolved executor path (Solo / Parallel / Breezing)

Solo / Parallel / Breezing choose the implementation executor from the same resolver result.
`harness-work 3 --cursor` and a user/project `HARNESS_IMPL_BACKEND=cursor` must not fall through to local Read/Write/Edit/Bash even for a single task.

```
resolver_backend_arg = ""
if explicit_backend_value in ["claude", "codex", "cursor"]:
    resolver_backend_arg = "--backend {explicit_backend_value}"
backend = bash("bash \"${HARNESS_PLUGIN_ROOT}/scripts/resolve-impl-backend.sh\" {resolver_backend_arg}")
if explicit_flag == "--cursor":
    backend = "cursor"
if explicit_flag == "--codex":
    backend = "codex"

if topology in ["solo", "parallel"] and backend in ["cursor", "codex"]:
    BASE_REF = git("rev-parse", "HEAD")
    WT_ID = "{task.number}-$(date +%Y%m%d-%H%M%S)-$$"
    worktree_path = ".claude/worktrees/{backend}-{WT_ID}"
    worktree_branch = "{backend}-work/{WT_ID}"
    bash("mkdir -p .claude/worktrees && git worktree add -b {worktree_branch} {worktree_path} {BASE_REF}")
    companion_prompt = "{task prompt}\n\nAfter making changes, create exactly one git commit in this worktree before returning."
    if backend == "cursor":
        companion_output = bash("bash \"${HARNESS_PLUGIN_ROOT}/scripts/cursor-companion.sh\" task --write --workspace {worktree_path} \"{companion_prompt}\"")
    else:
        companion_state_file = "{worktree_path}/.claude/state/codex-primary-environment.json"
        companion_output = bash("HARNESS_CODEX_PRIMARY_ENV_STATE_FILE={companion_state_file} bash \"${HARNESS_PLUGIN_ROOT}/scripts/codex-companion.sh\" task --write -C {worktree_path} \"{companion_prompt}\"")
    latest_commit = git("-C", worktree_path, "rev-parse", "HEAD")
    if backend == "cursor" and git("-C", worktree_path, "status", "--porcelain") != "":
        git("-C", worktree_path, "add", "-A")
        git("-C", worktree_path, "-c", "user.name=cursor-composer", "-c", "user.email=cursor-composer@local", "commit", "--no-verify", "-m", "cursor: delegated change")
        latest_commit = git("-C", worktree_path, "rev-parse", "HEAD")
    if latest_commit == BASE_REF:
        raise EscalationError("{backend} companion produced no commit")
    worker_result = {type: "companion-result.v1", baseCommit: BASE_REF, commit: latest_commit, worktreePath: worktree_path, branch: worktree_branch, files_changed: git("-C", worktree_path, "diff", "--name-only", "{BASE_REF}..HEAD"), summary: companion_output}
    enter_non_claude_companion_review_loop(worker_result)
else:
    run_native_solo_or_parallel()

def enter_non_claude_companion_review_loop(worker_result):
    # companion-result.v1 has no worker_id and no worker_result.self_review.
    # Do not use the Worker-only SendMessage/self_review loop for cursor/codex.
    latest_commit = worker_result.commit
    diff_text = git("-C", worker_result.worktreePath, "diff", "{worker_result.baseCommit}..HEAD")
    verdict = codex_exec_review(diff_text) or reviewer_agent_review(diff_text)
    review_count = 0
    MAX_REVIEWS = read_contract(contract_path, ".review.max_iterations") or 3
    while verdict == "REQUEST_CHANGES" and review_count < MAX_REVIEWS:
        previous_commit = latest_commit
        if backend == "cursor":
            companion_output = bash("bash \"${HARNESS_PLUGIN_ROOT}/scripts/cursor-companion.sh\" task --write --workspace {worker_result.worktreePath} \"Review findings:\n{issues}\n\nFix the findings and commit the result.\"")
        else:
            companion_state_file = "{worker_result.worktreePath}/.claude/state/codex-primary-environment.json"
            companion_output = bash("HARNESS_CODEX_PRIMARY_ENV_STATE_FILE={companion_state_file} bash \"${HARNESS_PLUGIN_ROOT}/scripts/codex-companion.sh\" task --write -C {worker_result.worktreePath} \"Review findings:\n{issues}\n\nFix the findings and commit the result.\"")
        latest_commit = git("-C", worker_result.worktreePath, "rev-parse", "HEAD")
        if backend == "cursor" and git("-C", worker_result.worktreePath, "status", "--porcelain") != "":
            git("-C", worker_result.worktreePath, "add", "-A")
            git("-C", worker_result.worktreePath, "-c", "user.name=cursor-composer", "-c", "user.email=cursor-composer@local", "commit", "--no-verify", "-m", "cursor: review fix")
            latest_commit = git("-C", worker_result.worktreePath, "rev-parse", "HEAD")
        if latest_commit == previous_commit:
            raise EscalationError("{backend} companion retry produced no new commit")
        worker_result.commit = latest_commit
        worker_result.summary = companion_output
        diff_text = git("-C", worker_result.worktreePath, "diff", "{worker_result.baseCommit}..HEAD")
        verdict = codex_exec_review(diff_text) or reviewer_agent_review(diff_text)
        review_count++
    if verdict == "APPROVE":
        git cherry-pick --no-commit {worker_result.baseCommit}..{worker_result.commit}
```

Parallel applies this resolver path per task.
When backend=`cursor` / `codex`, it does not use a native Worker spawn; it creates an isolated companion worktree per task, normalizes to `companion-result.v1`, then enters the non-Claude companion-specific range review / cherry-pick loop.

### Solo Mode (auto-selected for 1 task)

1. Read Plans.md and identify the target task
   - **If Plans.md does not exist**: auto-call `harness-plan create --ci` → generate Plans.md and continue
   - If the header has no DoD / Depends columns: `Plans.md is in the old format. Regenerate it with harness-plan create.` → **stop**
   - **If there is a task not written in the conversation**: extract requirements from the immediately preceding conversation context and auto-append to Plans.md as `cc:TODO`
     - Extraction logic: detect action verbs ("add X", "fix X", "implement X") from the user's statement
     - When appending, comply with the v2 format (Task / Content / DoD / Depends / Status)
     - After appending, show the user "Appended the following to Plans.md" (a prompt with a 5-second timeout, default: continue)
1.5. **Task background confirmation** (30 seconds):
   - From the task's "Content" and "DoD", infer and show the **purpose** (the problem this task solves) in 1 line
   - With `git grep` / `Glob`, infer and show the **impact range** (files/modules the change reaches)
   - If confident in the inference: proceed straight to implementation (no flow delay)
   - If not confident: confirm with the user with just 1 question ("Is this understanding correct?")
1.6. **Spec-of-record preflight**:
   - Look for an existing project spec SSOT (e.g. `docs/spec/00-project-spec.md`, `docs/ARCHITECTURE.md`, `docs/HANDOFF.md`, `docs/oem/PROJECT_COMPASS.md`, `docs/specs/`)
   - If the task changes product behavior / API / data model / permission / billing / integration / tenant boundary and there is no spec, create `docs/spec/00-project-spec.md`
   - If the spec is stale or contradicts the task, update the spec before implementation
   - For typo / format / dependency bump / docs-only / no-behavior-change refactor, leave a skip reason and continue
   - Include `spec_path` or `spec_skip_reason` in the context passed to the Worker / Reviewer
2. Update the task to `cc:WIP`
3. **TDD phase** (when no `[skip:tdd]` & a test FW exists):
   a. Create the test file first (Red)
   b. Confirm the failure
   c. Leave FAIL evidence in `.claude/state/tdd-red-log/<task-id>.jsonl` with `bash "${HARNESS_PLUGIN_ROOT}/scripts/log-tdd-red.sh"`. In an environment where the script is unavailable, attach the literal failing test output to the `self_review` evidence of the worker-report
   d. When using `--tdd-bypass`, explicitly set `HARNESS_TDD_BYPASS=1` and `HARNESS_TDD_BYPASS_REASON="<reason>"`, and leave the reason for skipping TDD in the sprint-contract / worker-report
4. Generate `sprint-contract.json` with `node "${HARNESS_PLUGIN_ROOT}/scripts/generate-sprint-contract.js" <task-id>`
5. Add Reviewer-perspective additions with `bash "${HARNESS_PLUGIN_ROOT}/scripts/enrich-sprint-contract.sh"`, and confirm approved with `bash "${HARNESS_PLUGIN_ROOT}/scripts/ensure-sprint-contract-ready.sh"`
6. **Advisor consult (only when needed)**:
   - For a high-risk task (`needs-spike` / `security-sensitive` / `state-migration`), consult once before the first run
   - When the same cause of failure happened twice, consult before entering the 3rd
   - When the plateau (stuck detection) returns `PIVOT_REQUIRED`, consult once before stopping and handing off to the user
   - Receive the consultation result as `advisor-response.v1`; treat `PLAN` as a reshuffle of the approach, `CORRECTION` as a local fix, `STOP` as an immediate escalation
   - Consult only once per the same `trigger_hash`. The max consultations per task is 3
7. Implement the code via the backend-resolved executor path (Green)
   - backend=`claude`: implement via the local / native Read/Write/Edit/Bash path
   - backend=`cursor` / `codex`: implement via the companion worktree path above and pass `companion-result.v1` to the common review loop
8. Auto-Refinement with `/simplify` (can be skipped with `--no-simplify`)
9. **Automatic review stage** (see "Review Loop"):
   - Run the review with Codex exec first → fall back to the internal Reviewer agent
   - When the `reviewer_profile` in `sprint-contract.json` is `runtime`, run `bash "${HARNESS_PLUGIN_ROOT}/scripts/run-contract-review-checks.sh"`
   - On REQUEST_CHANGES: fix based on the findings → re-review (`MAX_REVIEWS = read_contract(contract_path, ".review.max_iterations") or 3`)
   - Proceed to the next step on APPROVE. Do not finalize completion by self-check alone
10. Normalize and save the review artifact with `bash "${HARNESS_PLUGIN_ROOT}/scripts/write-review-result.sh"` (for the browser profile, pass `--browser-result`; when `browser_verdict == PENDING_BROWSER`, adopt the static verdict)
11. Auto-commit with `git commit` (can be skipped with `--no-commit`)
12. Update the task to `cc:完了` (with the commit hash)
   - Get the latest commit hash (short 7 chars) with `git log --oneline -1`
   - Update the Plans.md Status in the `cc:完了 [a1b2c3d]` form
   - When there is no commit (with `--no-commit`), only `cc:完了` without a hash
13. **Rich completion report** (see "Completion Report Format")
14. **Auto-replanning on failure** (only on test/CI failure):
    - Check the test results
    - On failure: save a fix-task proposal to state and add it to Plans.md via the approval command (see "Auto Re-ticketing of Failed Tasks")
    - On success: proceed to the next task

### Parallel Mode (auto-selected for 2-3 tasks / forced with `--parallel N`)

Run `[P]`-marked tasks in parallel with N workers.
When explicitly specified with `--parallel N`, use this mode regardless of task count.
When writes to the same file conflict, separate them with a git worktree.
Each task's implementation executor follows the Backend-resolved executor path.
With `--parallel N --cursor`, `--backend cursor`, or the default `HARNESS_IMPL_BACKEND=cursor`, Parallel too uses a per-task Cursor companion worktree rather than a native Worker spawn.

### Codex Mode (only when `--codex` is explicit)

Delegate the task to the Codex CLI via the companion of the official plugin `codex-plugin-cc`.

```bash
# Task delegation (writable, worktree-isolated)
BASE_REF="$(git rev-parse HEAD)"
WT_ID="codex-$(date +%Y%m%d-%H%M%S)-$$"
WORKTREE_PATH=".claude/worktrees/${WT_ID}"
git worktree add -b "codex-work/${WT_ID}" "$WORKTREE_PATH" "$BASE_REF"
HARNESS_CODEX_PRIMARY_ENV_STATE_FILE="$WORKTREE_PATH/.claude/state/codex-primary-environment.json" \
  bash "${HARNESS_PLUGIN_ROOT}/scripts/codex-companion.sh" task --write -C "$WORKTREE_PATH" \
  "Task content. Create exactly one git commit in this worktree before finishing."

# Via stdin (for large prompts)
CODEX_PROMPT=$(mktemp /tmp/codex-prompt-XXXXXX.md)
# write out the task content
cat "$CODEX_PROMPT" | HARNESS_CODEX_PRIMARY_ENV_STATE_FILE="$WORKTREE_PATH/.claude/state/codex-primary-environment.json" \
  bash "${HARNESS_PLUGIN_ROOT}/scripts/codex-companion.sh" task --write -C "$WORKTREE_PATH"
rm -f "$CODEX_PROMPT"

# After the Lead review, take in the range if approved
git -C "$WORKTREE_PATH" diff "$BASE_REF..HEAD"
WORKTREE_HEAD="$(git -C "$WORKTREE_PATH" rev-parse HEAD)"
git cherry-pick --no-commit "$BASE_REF..$WORKTREE_HEAD"
```

The companion communicates with Codex via the App Server Protocol and
provides job management, thread resume, and structured output.
Verify the result, and fix it yourself if it does not meet the quality bar.

### Cursor Mode (adapter candidate, not auto-selected)

On a Cursor host, `.cursor/AGENTS.md` and `.cursor-plugin/plugin.json` are
the bootstrap route. Cursor stays `candidate` — a supported claim is prohibited.

- **Solo / Parallel**: Task tool or the `.cursor/agents/worker.md` subagent
- **Breezing**: Worker parallelism only for non-overlapping file groups;
  Reviewer / cherry-pick / Advisor stay serial as in core
- **Multitask / background agents**: smoke target only. Do not claim Claude Agent Teams
  parity

Model routing:

```bash
bash scripts/model-routing.sh --host cursor --role worker --format json
```

An explicit Task/subagent `model` takes priority over the routed default.

Verification:

```bash
bash tests/test-cursor-adapter-candidate.sh
```

### Breezing Mode (auto-selected for 4+ / forced with `--breezing`)

Run as a team with role separation of Lead / Worker / Advisor / Reviewer.
On Codex, assume native subagent orchestration using `spawn_agent`, `wait`, `send_input`, `resume_agent`, `close_agent`,
and do not adopt the old TeamCreate / TaskCreate-based explanation.
On Cursor, map to Task/subagent/background agents, but
keep the serial responsibility of review/cherry-pick on the core side (adapter smoke target).

**Permission policy**:
- The current shipped default is `bypassPermissions`
- Treat `--auto-mode` as an opt-in rollout flag for a compatible parent session
- Do not write the undocumented `autoMode` value in `permissions.defaultMode` or in the agent frontmatter `permissionMode`

> **CC v2.1.69+**: Since nested teammates are prohibited on the platform side,
> do not add redundant nesting-prevention wording to the Worker/Reviewer prompt.

```
Lead (this agent)
├── Worker (task-worker agent) — implementer
├── Advisor (claude-code-harness:advisor) — direction advice
└── Reviewer (code-reviewer agent) — reviewer
```

**Phase A: Pre-delegate (preparation)**:
1. Read Plans.md and identify the target tasks
2. Analyze the dependency graph and decide the execution order (Depends column)
3. effort-score each task (effort tier decision — high/xhigh)
4. Generate `sprint-contract.json` with `node "${HARNESS_PLUGIN_ROOT}/scripts/generate-sprint-contract.js"`
5. Add Reviewer perspectives with `bash "${HARNESS_PLUGIN_ROOT}/scripts/enrich-sprint-contract.sh"`, and stop if unapproved with `bash "${HARNESS_PLUGIN_ROOT}/scripts/ensure-sprint-contract-ready.sh"`

**Phase B: Delegate (Worker spawn → Advisor when needed → review → cherry-pick)**:

Run the following **serially** (in dependency order) for each task:

> **API note**: the following is written in Claude Code's API syntax.
> In a Codex environment, read `Agent(...)` → `spawn_agent(...)`, `SendMessage(...)` → `send_input(...)`.
> For details see the API mapping table in `team-composition.md`.

```
for task in execution_order:
    # B-1. Generate the sprint-contract
    contract_path = bash("node \"${HARNESS_PLUGIN_ROOT}/scripts/generate-sprint-contract.js\" {task.number}")
    contract_path = bash("bash \"${HARNESS_PLUGIN_ROOT}/scripts/enrich-sprint-contract.sh\" {contract_path} --check \"Confirm the DoD from the reviewer's perspective\" --approve")
    bash("bash \"${HARNESS_PLUGIN_ROOT}/scripts/ensure-sprint-contract-ready.sh\" {contract_path}")

    # B-2. Worker spawn (foreground, worktree-isolated)
    # The Agent tool's return value includes agentId — used for SendMessage in the fix loop
    Plans.md: task.status = "cc:WIP"  # update on start (untouched tasks stay cc:TODO)

    # Propagate universal violations even when hammering /harness-work serially
    # (assumes universal_violations = [] was initialized on the first run)
    briefing_header = ""
    if universal_violations:
        briefing_header = (
            "🚨 universal violations already detected in this session (do not recur):\n"
            + "\n".join(f"- {v}" for v in universal_violations)
            + "\n\n"
        )

    worker_result = Agent(
        subagent_type="claude-code-harness:worker",
        prompt=briefing_header + "Task: {task.content}\nDoD: {task.DoD}\ncontract_path: {contract_path}\nmode: breezing",
        isolation="worktree",
        run_in_background=false  # run in foreground → wait until the Worker completes
    )
    worker_id = worker_result.agentId  # keep for SendMessage
    # worker_result includes {commit, worktreePath, files_changed, summary}

    # B-3. Only when the Worker returns an advice request does the Lead call the Advisor
    if worker_result.type == "advisor-request.v1":
        advisor_result = Advisor(
            prompt=worker_result.request_json
        )
        worker_result = SendMessage(
            to=worker_id,
            message="advisor-response.v1: {advisor_result}"
        )

    # B-3.5. self_review gate (before Reviewer spawn, the Lead verifies mechanically)
    # The Worker's worker-report.v1 must have the active self_review rules, all verified=true with non-empty evidence
    # When tdd.enforce.enabled=true and tdd_required=true, `tdd-red-evidence-attached` is also a required active rule
    # If even one is verified=false or evidence=="", do not spawn the Reviewer and send it back to the Worker
    self_review_failures = 0
    MAX_SELF_REVIEW_RETRIES = 2  # the Lead escalates on the 3rd (retries=2)
    while True:
        unverified = [
            r for r in worker_result.self_review
            if (not r.get("verified")) or (not r.get("evidence"))
        ]
        if not unverified:
            break  # all rules verified → proceed to B-4 (actual review)
        self_review_failures += 1
        if self_review_failures > MAX_SELF_REVIEW_RETRIES:
            # still unverified on the 3rd → escalate to the Lead
            Plans.md: task.status = "cc:TODO"  # revert to before start
            raise EscalationError(f"self_review still unverified after 3 send-backs (rules: {[u['rule'] for u in unverified]})")
        # Send back to the Worker (do not spawn the Reviewer)
        SendMessage(
            to=worker_id,
            message=f"self_review has unverified rules: {[u['rule'] for u in unverified]}. Fill each rule's evidence with actual command output or literal test results, and when TDD is required, attach .claude/state/tdd-red-log/<task-id>.jsonl or literal failing test output, set verified=true, then amend"
        )
        worker_result = wait_for_response(worker_id)

    # B-4. The Lead runs the review (Codex exec first)
    diff_text = git("-C", worker_result.worktreePath, "show", worker_result.commit)
    verdict = codex_exec_review(diff_text) or reviewer_agent_review(diff_text)
    profile = jq(contract_path, ".review.reviewer_profile")
    review_input = "review-output.json"
    if profile == "runtime":
        review_input = bash("cd {worker_result.worktreePath} && bash \"${HARNESS_PLUGIN_ROOT}/scripts/run-contract-review-checks.sh\" {contract_path}")
        runtime_verdict = jq(review_input, ".verdict")
        if runtime_verdict == "REQUEST_CHANGES":
            verdict = "REQUEST_CHANGES"
        elif runtime_verdict == "DOWNGRADE_TO_STATIC":
            pass  # no runtime verification command → use the static verdict as-is
    browser_result = ""
    if profile == "browser":
        # Reuse route / browser_mode / execution_instructions from the browser artifact to launch the browser runner.
        browser_artifact = bash("bash \"${HARNESS_PLUGIN_ROOT}/scripts/generate-browser-review-artifact.sh\" {contract_path}")
        browser_result = bash("bash \"${HARNESS_PLUGIN_ROOT}/scripts/browser-review-runner.sh\" {browser_artifact}")
        browser_verdict = jq(browser_result, ".browser_verdict")
        if browser_verdict == "REQUEST_CHANGES":
            verdict = "REQUEST_CHANGES"
        elif browser_verdict == "APPROVE" and verdict != "REQUEST_CHANGES":
            verdict = "APPROVE"
        # When browser_verdict == PENDING_BROWSER, keep the static verdict
    # When review_input is DOWNGRADE_TO_STATIC, use the static review result
    if review_input != "review-output.json" and jq(review_input, ".verdict") == "DOWNGRADE_TO_STATIC":
        review_input = "review-output.json"  # fall back to the static review result
    bash("bash \"${HARNESS_PLUGIN_ROOT}/scripts/write-review-result.sh\" {review_input} {latest_commit} --browser-result {browser_result}")

    # B-5. Fix loop (on REQUEST_CHANGES, up to the contract's max_iterations)
    # The Worker completed in the foreground but can be resumed with SendMessage
    # (CC: SendMessage(to: agentId) / Codex: resume_agent(agent_id) + send_input)
    review_count = 0
    # Read max_iterations only when the sprint-contract exists. Otherwise 3 (backward compat)
    MAX_REVIEWS = read_contract(contract_path, ".review.max_iterations") or 3
    latest_commit = worker_result.commit
    while verdict == "REQUEST_CHANGES" and review_count < MAX_REVIEWS:
        SendMessage(to=worker_id, message="Findings: {issues}\nFix and amend")
        # Worker fixes → amends → returns the updated commit hash
        updated_result = wait_for_response(worker_id)
        latest_commit = updated_result.commit
        diff_text = git("-C", worker_result.worktreePath, "show", latest_commit)
        verdict = codex_exec_review(diff_text) or reviewer_agent_review(diff_text)
        review_count++

    # B-6. APPROVE → cherry-pick to trunk (via a feature branch)
    # By the Worker's Branch Guard, trunk HEAD does not move and the commit is on the feature branch
    if verdict == "APPROVE":
        TRUNK=$(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's|refs/remotes/origin/||' || echo "main")
        git checkout "$TRUNK"  # safety: no-op if already on trunk
        # Confirm whether the feature branch's commit is already on trunk (fallback when Branch Guard fails)
        if git("merge-base", "--is-ancestor", latest_commit, "HEAD"):
            pass  # already on trunk — no cherry-pick needed (re-entry prevention)
        else:
            git cherry-pick --no-commit {latest_commit}  # feature branch → trunk
            git commit -m "{task.content}"
        # Remove the Worker's worktree, then delete the feature branch
        if worker_result.worktreePath:
            git worktree remove {worker_result.worktreePath} --force
        if worker_result.branch and worker_result.branch not in ["main", "master"] and worker_result.branch != TRUNK:
            git branch -D {worker_result.branch}
        Plans.md: task.status = "cc:完了 [{hash}]"
        # auto-checkpoint record (idempotency guard (c))
        # Call right after rewriting Plans.md. Even on failure, fail-open (|| true) so the loop does not stop
        HASH=$(git rev-parse --short HEAD)
        REVIEW_RESULT_PATH=".claude/state/review-results/${task.number}.review-result.json"
        bash "${HARNESS_PLUGIN_ROOT}/scripts/auto-checkpoint.sh" \
            "${task.number}" "${HASH}" "${contract_path}" "${REVIEW_RESULT_PATH}" \
            || true  # fail-open: continue even in an environment where harness-mem is not running
    else:
        → escalate to the user

    # B-7. Progress feed
    print("📊 Progress: Task {completed}/{total} done — {task.content}")
```

### Advisor Protocol (common to all modes)

The Advisor is neither an "implementer" nor a "reviewer."
It steps in only when in doubt, as an advisor to help the executor decide the next step.

1. The Worker does not add generic subagents; it returns an `advisor-request.v1` only when needed
2. The Lead calls the advisor only once
3. The Advisor returns one of `PLAN` / `CORRECTION` / `STOP`
4. The Lead returns that advice to the same Worker and lets it continue
5. The Reviewer looks only at the final deliverable. Do not issue APPROVE / REQUEST_CHANGES on the advisor's reply

### Advisor in Solo Mode

In a solo run, the parent session itself doubles as the Lead.
That is, it becomes "implement yourself, consult the advisor yourself, and finally route to an independent review."

- The consultation conditions are the same as loop / breezing
- The consultation budget is also the same, a max of 3 per task
- `STOP` stops on the spot and escalates to the user's judgment
- Do not skip the review artifact gate

### Sprint Contract

A `sprint-contract` is a small contract file that expresses "what makes this task pass" in a form readable with the same meaning by both machine and human.
The default destination is `.claude/state/contracts/<task-id>.sprint-contract.json`.

```bash
node "${HARNESS_PLUGIN_ROOT}/scripts/generate-sprint-contract.js" 32.1.1
```

The output includes the following.

- `checks`: confirmation items decomposed from the DoD
- `non_goals`: what is not done this time
- `runtime_validation`: verification commands like test, lint, typecheck
- `browser_validation`: UI-flow verification items the browser reviewer should leave
- `browser_mode`: `scripted` or `exploratory`
- `route`: which the browser reviewer uses among `playwright` / `agent-browser` / `chrome-devtools`
- `risk_flags`: `needs-spike`, `security-sensitive`, `ux-regression`, etc.
- `reviewer_profile`: `static`, `runtime`, `browser`

**Phase C: Post-delegate (integration / report)**:
1. Aggregate the commit log of all tasks
2. Output a **rich completion report** (the Breezing template of "Completion Report Format")
3. Final check of Plans.md (whether all tasks are cc:完了)

## Handling CI Failure

When CI fails:

1. Check the log and identify the error
2. Apply a fix
3. Stop the auto-fix loop after 3 failures from the same cause
4. Escalate, summarizing the failure log, attempted fixes, and remaining issues

## Auto Re-ticketing of Failed Tasks

When tests/CI fail after task completion, auto-generate a fix-task proposal and, after approval, reflect it into Plans.md:

### Trigger Conditions

| Condition | Action |
|------|----------|
| Test failure after `cc:完了` | save a fix-task proposal to state and wait for approval |
| CI failure (< 3 times) | apply a fix and increment the failure count |
| CI failure (3rd time) | present a fix-task proposal + escalate |

### Auto-generating the Fix Task

1. Classify the failure cause (syntax_error / import_error / type_error / assertion_error / timeout / runtime_error)
2. Save the fix-task proposal to `.claude/state/pending-fix-proposals.jsonl`:
   - Number: the original task number + a `.fix` suffix (e.g. `26.1.fix`)
   - Content: `fix: [original task name] - [failure cause category]`
   - DoD: tests/CI pass
   - Depends: the original task number
3. When the user sends `approve fix <task_id>`, add it to Plans.md as `cc:TODO`
4. Discard the proposal with `reject fix <task_id>`. When there is only one pending, `yes` / `no` can also respond

## Review Loop

A quality verification stage run automatically after implementation completes (after step 5).
It applies uniformly **across all modes** (Solo / Parallel / Breezing).
In Parallel mode, each Worker runs the same loop as step 10 (accepting an external review).

### Review Execution Priority

```
1. Codex exec (preferred)
   ↓ the codex command does not exist or times out (120s)
2. Internal Reviewer agent (fallback)
```

### APPROVE / REQUEST_CHANGES Criteria

Give the reviewer the following threshold criteria and have it decide the verdict by **these criteria only**.
Improvement suggestions outside the criteria are returned as `recommendations` but do not affect the verdict.

| Severity | Definition | Effect on verdict |
|--------|------|-----------------|
| **critical** | security vulnerability, data-loss risk, possibility of a production outage | even one → REQUEST_CHANGES |
| **major** | breakage of existing functionality, clear contradiction with the spec, test not passing | even one → REQUEST_CHANGES |
| **minor** | naming improvement, missing comment, style inconsistency | does not affect the verdict |
| **recommendation** | best-practice suggestion, future improvement idea | does not affect the verdict |

> **Important**: when there are only minor / recommendation, **always return APPROVE**.
> A "nice-to-have improvement" is not a reason for REQUEST_CHANGES.

### Codex exec Review (via the official plugin)

Keep the HEAD at task start as `BASE_REF` and make the diff against that ref the review target.
Use the companion review of the official plugin `codex-plugin-cc`.

```bash
# Record the base ref at task start (run before the Step 2 cc:WIP update)
BASE_REF=$(git rev-parse HEAD)

# ... after implementation completes ...

# Run the official plugin's structured review
bash "${HARNESS_PLUGIN_ROOT}/scripts/codex-companion.sh" review --base "${BASE_REF}"
REVIEW_EXIT=$?
```

**verdict mapping** (official plugin → Harness form):

The official plugin returns structured output conforming to `review-output.schema.json`.
Conversion rules to the Harness verdict form:

| Official plugin | Harness | verdict effect |
|---|---|---|
| `approve` | `APPROVE` | - |
| `needs-attention` | `REQUEST_CHANGES` | - |
| `findings[].severity: critical` | `critical_issues[]` | even one → REQUEST_CHANGES |
| `findings[].severity: high` | `major_issues[]` | even one → REQUEST_CHANGES |
| `findings[].severity: medium/low` | `recommendations[]` | does not affect the verdict |

The AI Residuals scan continues to run with `bash "${HARNESS_PLUGIN_ROOT}/scripts/review-ai-residuals.sh"`,
and the final verdict is decided together with the companion review result.

```bash
# AI Residuals scan (can run in parallel with the companion review)
AI_RESIDUALS_JSON="$(bash "${HARNESS_PLUGIN_ROOT}/scripts/review-ai-residuals.sh" --base-ref "${BASE_REF}" --include-untracked 2>/dev/null || echo '{"tool":"review-ai-residuals","scan_mode":"diff","base_ref":null,"include_untracked":true,"files_scanned":[],"untracked_files_scanned":[],"summary":{"verdict":"APPROVE","major":0,"minor":0,"recommendation":0,"total":0},"observations":[]}')"
```

### Internal Reviewer agent Fallback

When Codex exec is unavailable (`command -v codex` fails, or exit code ≠ 0):

```
Agent tool: subagent_type="reviewer"
prompt: "Review the following changes. Criteria: critical/major → REQUEST_CHANGES, only minor/recommendation → APPROVE. diff: {git diff ${BASE_REF}}"
```

The Reviewer agent runs the review safely as Read-only (Write/Edit/Bash disabled).

### Fix Loop (on REQUEST_CHANGES)

```
review_count = 0
# Read max_iterations only when the sprint-contract exists. Otherwise 3 (backward compat)
contract_path = get_sprint_contract_path()  # e.g. .claude/state/contracts/<task-id>.sprint-contract.json
MAX_REVIEWS = read_contract(contract_path, ".review.max_iterations") or 3

while verdict == "REQUEST_CHANGES" and review_count < MAX_REVIEWS:
    1. Analyze the review findings (critical / major only)
    2. Implement a fix for each finding
    3. Run the review again (same criteria, same priority)
    review_count++

if review_count >= MAX_REVIEWS and verdict != "APPROVE":
    → escalate to the user
    → show "I fixed it MAX_REVIEWS times but the following critical/major findings remain" + the finding list
    → wait for the user's judgment (continue / abort)
```

### Application in Breezing Mode

In Breezing mode, the **Lead** runs the review loop (see Phase B above):

1. The Worker implements and commits inside the worktree → returns the result to the Lead
2. The Lead reviews via Codex exec (preferred) / Reviewer agent (fallback)
3. REQUEST_CHANGES → the Lead instructs the Worker to fix via SendMessage → the Worker amends
4. After the fix, re-review (up to `MAX_REVIEWS = read_contract(contract_path, ".review.max_iterations") or 3` times)
5. APPROVE → the Lead cherry-picks to trunk (the default branch) → updates Plans.md to `cc:完了 [{hash}]`

## Completion Report Format

A visual summary output automatically on task completion (after `cc:完了` + commit).
Its goal is to convey the change and its impact even to a non-expert.

### Template

```
┌─────────────────────────────────────────────┐
│  ✓ Task {N} done: {task name}                  │
├─────────────────────────────────────────────┤
│                                              │
│  ■ What was done                              │
│    • {change 1}                               │
│    • {change 2}                               │
│                                              │
│  ■ What changes                               │
│    Before: {old behavior}                      │
│    After:  {new behavior}                      │
│                                              │
│  ■ Changed files ({N} files)                  │
│    {file path 1}                               │
│    {file path 2}                               │
│                                              │
│  ■ Remaining issues                            │
│    • Task {X} ({status}): {content}  ← Plans.md │
│    • Task {Y} ({status}): {content}  ← Plans.md │
│    ({M} incomplete tasks in Plans.md)          │
│                                              │
│  commit: {hash} | review: {APPROVE}           │
└─────────────────────────────────────────────┘
```

### Generation Rules

1. **What was done**: auto-extract from `git diff --stat HEAD~1` and the commit message. Minimize jargon and start with a verb
2. **What changes**: infer Before/After from the task's "Content" and "DoD". Emphasize the change in user experience
3. **Changed files**: get from `git diff --name-only HEAD~1`. Over 5 files, omit and show the count
4. **Remaining issues**: list the `cc:TODO` / `cc:WIP` tasks in Plans.md. Make explicit whether they are recorded in Plans.md
5. **review**: show the review result (APPROVE / REQUEST_CHANGES → APPROVE)

### Reporting in Parallel Mode

- **1 task** (when `--parallel` forced): use the Solo template
- **Multiple tasks**: use the Breezing aggregate template (see below)

### Reporting in Breezing Mode

Output all together after all tasks complete. List each task in a brief form (what was done + commit hash only),
and finally output an overall summary (total changed files + remaining issues):

```
┌─────────────────────────────────────────────┐
│  ✓ Breezing done: {N}/{M} tasks              │
├─────────────────────────────────────────────┤
│                                              │
│  1. ✓ {task name 1}           [{hash1}]      │
│  2. ✓ {task name 2}           [{hash2}]      │
│  3. ✓ {task name 3}           [{hash3}]      │
│                                              │
│  ■ Overall changes                            │
│    {N} files changed, {A} insertions(+),     │
│    {D} deletions(-)                          │
│                                              │
│  ■ Remaining issues                            │
│    {K} incomplete tasks in Plans.md            │
│    • Task {X}: {content}                       │
│                                              │
└─────────────────────────────────────────────┘
```

## Related Skills

- `harness-plan` — plan the tasks to run
- `harness-sync` — sync implementation and Plans.md
- `harness-review` — review the implementation
- `harness-release` — version bump / release

---
name: harness-review
description: "HAR: Multi-angle code, plan, scope review. Security/quality check. Trigger: review, code review, plan review, scope analysis. Do NOT load for: implementation, new features, bugfix, setup, release."
description-en: "HAR: Multi-angle code, plan, scope review. Security/quality check. Trigger: review, code review, plan review, scope analysis. Do NOT load for: implementation, new features, bugfix, setup, release."
description-ja: "HAR: Multi-angle review of code, plans, and scope. Security/quality check. Triggered by review, code review, plan review, scope analysis. Do not use for implementation, new features, bug fixes, setup, or release."
kind: workflow
purpose: "Review code, plans, scope, and evidence before acceptance"
trigger: "review, code review, plan review, scope analysis"
shape: evaluate
role: evaluator
pair: harness-work
owner: harness-core
since: "2026-05-05"
allowed-tools: ["Read", "Grep", "Glob", "Bash", "Task", "Monitor", "AskUserQuestion"]
argument-hint: "[code|plan|scope|--quick|--codex-closeout|--dual|--team-debate|--security|--ui-rubric]"
context: fork
effort: high
user-invocable: true
---

# Harness Review

The integrated review skill of Harness.
This `SKILL.md` is a thin dispatcher; read the detailed quality criteria from `references/`.

if $ARGUMENTS == "":
  → interpret it as "review the work so far" and run Review target detection
  → auto-start only when the review target can be resolved to exactly one
  → when the review target is unknown or has multiple candidates, present options with AskUserQuestion and align understanding before starting

<!-- The 3 lines above are the AUTO-START CONTRACT. Per the "within the first 3 lines" rule of skill-editing.md, do not push them down with a fence / HTML comment -->

### Output Contract (P35: countermeasure for the "looks stalled" UX)

The **last line** of the output at the skill's conclusion must always include this literal:

`↑ Claude will summarize this result. Press Enter to continue, or enter a new prompt to give a different instruction.`

This is an explicit instruction for the UX problem where the user feels "stalled" when text displayed via `<local-command-stdout>` is shown as a text response (patterns.md P35).

## Dispatcher Contract

This skill's responsibility is only the review verdict.
It does not commit / push / release by default.

- review default read-only boundary: read-only by default. Do not auto-commit even on `APPROVE`
- Do not push just to review: do not push for review purposes only
- When a commit is needed, delegate to an explicit user request, `harness-work`, or the Work Commit Gate of `harness-release`
- Until an explicit opt-in like `--commit-on-approve` is designed, default side effects from this skill alone are prohibited

## Quick Reference

| Command | Mode | Purpose |
|---|---|---|
| `/harness-review` | `code` | auto-detect and review the work so far |
| `/harness-review --quick` | `quick` | lightly closeout a small dirty change |
| `/harness-review --codex-closeout` | `codex-closeout` | closeout with Codex advice + focused tests |
| `/harness-review --dual` | `dual` | Claude + Codex second opinion |
| `/harness-review --cursor` | `code+cursor-second-opinion` | add a cursor (composer-2.5-fast) second opinion to the core review gates (read = lean, mandatory parallel run with the Opus reviewer) |
| `HARNESS_IMPL_BACKEND=cursor harness-review` | `code+cursor-second-opinion` | even when default ON, automatically add a cursor second opinion to the core review gates. The primary verdict stays fixed to Opus/brain |
| `/harness-review --team-debate` | `team-debate` | force a TeamAgent Debate |
| `/harness-review --security` | `security` | security-only review |
| `/harness-review plan` | `plan` | review the plan in `Plans.md` |
| `/harness-review scope` | `scope` | scope creep / omission review |

## Mode Decision

Decide the execution mode from the arguments and selectively load the needed `references/`.

| Input | mode | references to read |
|---|---|---|
| no args / `code` | `code` | `references/code-review.md`, `references/governance.md` |
| `--quick` | `quick` | `references/codex-closeout.md`, `references/code-review.md` |
| `--codex-closeout` | `codex-closeout` | `references/codex-closeout.md` |
| `--dual` | `dual` | `references/dual-review.md`, `references/team-debate.md` |
| `--team-debate` | `team-debate` | `references/team-debate.md`, `references/governance.md` |
| `--security` | `security` | `references/security-profile.md`, `references/governance.md` |
| `--ui-rubric` | `ui-rubric` | `references/ui-rubric.md` |
| `plan` | `plan` | `references/plan-review.md`, `references/governance.md` |
| `scope` | `scope` | `references/scope-review.md`, `references/governance.md` |
| `--cursor` or resolver result `cursor` for no-arg / `code` review only | `code+cursor-second-opinion` | `references/code-review.md`, `references/governance.md`, `references/cursor-review.md`, `references/dual-review.md` |
| `full` | `full` | `references/code-review.md`, `references/team-debate.md`, `references/dual-review.md` |

`quick` and `codex-closeout` are the lightweight path.
They quickly look at a small dirty change, a single commit, or a PR branch closeout.
They do not discard the quality gates.

### Cursor Default ON

At mode decision, fix the explicit mode words (`plan`, `scope`, `full`) and explicit flags first. Only for no-arg / `code` review, resolve the helper root and run the resolver exactly once; treat the absence of a resolver as `claude`.

```bash
HARNESS_PLUGIN_ROOT="${HARNESS_PLUGIN_ROOT:-${CLAUDE_PLUGIN_ROOT:-}}"; if [ -z "$HARNESS_PLUGIN_ROOT" ] && [ -n "${CLAUDE_SKILL_DIR:-}" ]; then probe="$(cd "${CLAUDE_SKILL_DIR}" && pwd)"; while [ "$probe" != "/" ] && [ ! -d "$probe/scripts" ]; do probe="$(cd "$probe/.." && pwd)"; done; [ -d "$probe/scripts" ] && HARNESS_PLUGIN_ROOT="$probe"; fi
if [ -x "${HARNESS_PLUGIN_ROOT:-}/scripts/resolve-impl-backend.sh" ]; then resolved_backend="$(bash "${HARNESS_PLUGIN_ROOT}/scripts/resolve-impl-backend.sh" --role reviewer)"; else resolved_backend="claude"; fi
```

For no-arg / `code` review, when the result is `cursor`, add the same `cursor-second-opinion` as `--cursor`, but always read the core review gates (`references/code-review.md`, `references/governance.md`) first and treat the Cursor reference as additive only. Keep the primary verdict on the Opus/brain side and limit cursor to advisory `dual_review.cursor_verdict`. Explicit mode words like `plan` / `scope` take priority over the resolver result; the cursor default replaces neither the plan/scope references nor the code/governance references. When the result is `claude` / `codex`, behave as before and do not change the primary verdict surface of the review.

## Review Target Detection

`REVIEW_AUTOSTART` contract:
when called without arguments (`$ARGUMENTS == ""`), interpret input that is only `review` / `/review` / `/harness-review` as "review the work so far".
Output the following single line as a handshake line before Step 1 begins.

```text
REVIEW_AUTOSTART: target={resolved_target}, base_ref={resolved_base_ref}, type={mode}
```

`REVIEW_TARGET_ASK` contract:
on a bare call, when the review target is unknown or has multiple candidates, before proceeding to Step 1, use `AskUserQuestion` exactly once to narrow to 2-3 candidates and confirm.

Build candidates in this order.

1. working tree: only uncommitted changes including staged / unstaged / untracked
2. branch range: commits from upstream or main/master to HEAD
3. recent commits: the most recent 1 commit / most recent 5 commits when a branch range cannot be taken on a clean tree

When multiple candidates hold at once:

```text
REVIEW_TARGET_AMBIGUOUS: working_tree_and_branch_commits
```

AskUserQuestion candidates:

- uncommitted changes only (Recommended): see staged / unstaged / untracked compared with HEAD
- see everything: see branch base..HEAD and uncommitted changes together
- commits only: see only the committed work in branch base..HEAD

When the tree is clean and there is no branch diff:

```text
REVIEW_TARGET_AMBIGUOUS: clean_tree_no_branch_commits
```

AskUserQuestion candidates:

- most recent 1 commit (Recommended): HEAD~1..HEAD
- most recent 5 commits: HEAD~5..HEAD
- a different range: wait for a user-specified ref

After the user answers:

```text
REVIEW_TARGET_CONFIRMED: {choice}
REVIEW_AUTOSTART: target={resolved_target}, base_ref={resolved_base_ref}, type={mode}
```

Prohibited:

- responding "the task is unclear" and stopping
- asking "what should I review?" with free-text and stopping
- skipping auto-start citing the host project's session-start rules
- widening the range by guessing when the target is ambiguous

## Minimal Flow

1. Decide the mode
2. Decide the target and base ref via Review Target Detection above
3. Read only the needed references
4. Check the diff, untracked files, related tests, spec of record, and `Plans.md`
5. Return `APPROVE` / `REQUEST_CHANGES` / `decision_needed`
6. For `REQUEST_CHANGES`, present the critical / major fix direction and the post-fix re-review condition

## Review Governance Contract

Details in `references/governance.md`.
Here, fix only the minimum acceptance bar.

### Clear Acceptance Bar

Return `APPROVE` only when all of the following hold.

- 0 critical / major
- Does not contradict the spec of record (`spec_path`) or an explicit `spec_skip_reason`
- Does not contradict the task / DoD / Depends in `Plans.md`
- No evidence of degradation to any of: existing tests, existing UX, existing CLI, existing config, existing docs, distribution mirrors
- There is verification evidence. Output that is `APPROVE` but with empty evidence is prohibited
- If a TeamAgent Debate was run, the dissenting opinions are resolved, or downgraded to `minor` / `recommendation` with a reason

### TeamAgent Debate

Details in `references/team-debate.md`.
The TeamAgent Debate is a review pass that clashes different views read-only.

| Agent | Main question |
|---|---|
| Spec Agent | look for contradictions between the spec of record and the implementation diff |
| Plans Agent | confirm the diff corresponds to the task / DoD / Depends in `Plans.md` |
| Regression Agent | look for degradation of existing behavior, tests, distribution mirrors, CLI/skill UX |
| Skeptic Agent | look for major risks overlooked under the assumption of wanting to pass |

Even when a native TeamAgent is unavailable in a Codex environment, do not skip this gate.
Reproduce the same 2-4 perspectives with `codex-companion.sh review`, an available reviewer subagent, or an explicitly separated read-only manual pass, and record `native` / `codex-companion` / `manual-pass` / `unavailable` in `team_agent_mode`.

## Code Review Summary

Details in `references/code-review.md`.
A normal code review looks at the following.

- Security
- Performance
- Quality
- Accessibility
- AI Residuals
- Spec Alignment
- Plans Alignment
- Regression Safety
- TDD compliance

The spec-of-record alignment check is mandatory.
When `spec_path` exists, confirm the diff does not contradict the spec of record; when a spec of record is needed but absent, check the validity of `spec_skip_reason`.
Handle the `Plans.md` alignment check and the degradation alignment check at the same gate.

For `AI Residuals`, prefer `scripts/review-ai-residuals.sh` and `scripts/review-weak-supervision-report.sh`.
When also looking at untracked files, use `--include-untracked`.
`mockData`, `dummy`, `fake`, `localhost`, `TODO`, `FIXME`, `it.skip`, `test.skip`, `expect(true).toBe(true)` etc. are candidates; decide severity from the diff context.
The finding stage prioritizes coverage. Leave even findings judged as minor in `observations[]` / `recommendations[]`, and gate only at the verdict stage (Opus 4.8 tends to limit low-severity reports. See Finding coverage in `references/code-review.md`).

### TDD compliance check

For tasks where TDD is required, confirm the evidence of `skip_tdd_reason`, the red-log, and focused tests.
Do not `APPROVE` without evidence.

## Quick / Codex Closeout Summary

Details in `references/codex-closeout.md`.

Principles of the lightweight path:

- Fix target selection first
- Treat Codex findings as advisory; confirm in the real code before deciding to accept/reject
- The final report includes review command / tests / accepted findings / rejected findings / clean result
- stop-on-clean: do not do extra review just for appearance after a clean result
- When Codex is unavailable, fall back to a full manual pass and do not treat a failure as success

helper:

```bash
bash scripts/harness-review-closeout.sh --dry-run --uncommitted
bash scripts/harness-review-closeout.sh --base origin/main --parallel-tests --test "bash tests/test-harness-review-governance.sh"
bash scripts/harness-review-closeout.sh --commit HEAD
```

## Plan Review Summary

Details in `references/plan-review.md`.
Plan Review looks at the DoD / Depends / Status in `Plans.md` and the implementation order.
For a task that needs a spec of record but has no `spec_path`, stop as `decision_needed`.

## Scope Review Summary

Details in `references/scope-review.md`.
Scope Review looks at whether the boundaries of request / diff / tests / docs have swelled.
If a scope change is needed, do not proceed by guessing; go back to `AskUserQuestion` or a plan update.

## Security / UI / Dual

- Security: `references/security-profile.md`
- UI rubric: `references/ui-rubric.md`
- high-res vision flow: `references/vision-high-res-flow.md`
- Dual review: `references/dual-review.md`

`/ultrareview` is not called by default within the Harness flow.
Because it would replace the connection with the Harness flow's review-result.v1, commit guard, and sprint-contract.
Treat `claude ultrareview [target] --json` only as a second opinion from CI / scripts.

## PR Host Boundary

GitHub-first.
Treat the review facts on the PR host as authoritative on GitHub, and treat the local diff as supporting evidence.
However, do not push a local uncommitted review to GitHub.

## Output Contract

User-facing prose follows the explicit session or project language.
If no language is configured, use English. Use Japanese only when
`i18n.language: ja`, `CLAUDE_CODE_HARNESS_LANG=ja`, or an explicit session
instruction requests Japanese output.
Machine-readable values stay English.

Start with the result summary.

~~~markdown
## Review Result

### {APPROVE | REQUEST_CHANGES | decision_needed} - {one-line conclusion}

Target: `{BASE_REF}..HEAD` or `{target}`
Verification: {commands run}

Strengths:
- ...

Findings:
- [severity] file:line - issue and evidence

Next Actions:
- ...

Details:
```json
{
  "schema_version": "review-result.v1",
  "verdict": "APPROVE | REQUEST_CHANGES",
  "decision_needed": {
    "required": false,
    "ask_tool": "AskUserQuestion"
  },
  "accepted_findings": [],
  "rejected_findings": [],
  "acceptance_bar": {
    "critical_major_zero": true,
    "spec_alignment": "pass | fail | not_applicable",
    "plans_alignment": "pass | fail | not_applicable",
    "regression_safety": "pass | fail | not_applicable",
    "verification_evidence": "pass | fail | not_applicable"
  },
  "team_debate": {
    "required": false,
    "mode": "native | codex-companion | manual-pass | unavailable",
    "team_agent_mode": "native | codex-companion | manual-pass | unavailable",
    "agents": [],
    "disagreements": []
  },
  "critical_issues": [],
  "major_issues": [],
  "observations": [],
  "recommendations": []
}
```
~~~

## Codex Environment

In a Codex environment, the available tools differ.
Even so, the contracts for the acceptance bar, spec of record, `Plans.md`, degradation, post-fix re-review, and AskUserQuestion / `decision_needed.v1` are the same.

| Normal environment | Codex fallback |
|---|---|
| TeamAgent Debate via the Task tool | reviewer subagent / `codex-companion.sh review` / manual-pass |
| AskUserQuestion | when unavailable, emit `decision_needed.v1` to stdout and do not proceed by guessing |
| TaskList | read `Plans.md` directly |

## Related Skills

- `harness-work`: fix execution after `REQUEST_CHANGES`
- `harness-plan`: update plan / scope / spec
- `harness-release`: commit / release of reviewed work

---
name: harness-sync
description: "HAR: Sync Plans.md with implementation. Drift detect, marker update, retrospective. Trigger: sync-status, where am I, check progress. --snapshot for snapshots. Do NOT load for: planning, implementation, review, release."
description-en: "HAR: Sync Plans.md with implementation. Drift detect, marker update, retrospective. Trigger: sync-status, where am I, check progress. --snapshot for snapshots. Do NOT load for: planning, implementation, review, release."
description-ja: "HAR: Sync progress between Plans.md and implementation. Drift detection, marker update, retrospective. Triggered by sync-status, check progress, where am I, how far done. --snapshot saves a snapshot. Do not use for planning, implementation, review, or release."
kind: workflow
purpose: "Reconcile Plans.md, git, and implementation state"
trigger: "sync-status, where am I, check progress"
shape: workflow
role: synchronizer
pair: harness-plan
owner: harness-core
since: "2026-05-05"
allowed-tools: ["Read", "Edit", "Bash", "Grep", "Glob"]
argument-hint: "[--snapshot|--no-retro]"
user-invocable: true
effort: medium
---

# Harness Sync

Reconcile Plans.md with the implementation status, detecting and updating drift.
A standalone version of the old `sync-status` and `harness-plan sync` subcommands.

## Quick Reference

| User input | Behavior |
|------------|------|
| `harness-sync` | progress sync + retrospective (default ON) |
| `harness-sync --no-retro` | progress sync only (skip retro) |
| `harness-sync --snapshot` | save a snapshot (point-in-time progress record) |
| `harness-sync --plan roadmap` | sync the named Plans `roadmap` |
| "where am I?" / "check progress" | same as above |

## Options

| Option | Description | Default |
|----------|------|----------|
| `--snapshot` | save current progress as a snapshot | false |
| `--no-retro` | skip the retrospective | false (runs by default) |
| `--plan NAME` | use the named plan in `plans/manifest.json` | active/default |

## Step 0: Plans.md Validation

Confirm Plans.md exists and is well-formatted. If there is a problem, guide the user immediately and stop.
In a repo with multiple Plans.md, confirm the target plan with `scripts/plan-registry.sh list` or `--plan NAME` before reading.

| State | Guidance |
|------|------|
| Plans.md does not exist | `Plans.md not found. Create it with harness-plan create.` → **stop** |
| The header has no DoD / Depends column (v1 format) | `Plans.md is in the old format (3 columns). Regenerate it as v2 (5 columns) with harness-plan create. Existing tasks are carried over automatically.` → **stop** |
| v2 format (5 columns) | proceed to Step 1 as-is |

## Step 1: Gather Current State (parallel)

```bash
# Plans.md state
cat Plans.md

# Git change state
git status
git diff --stat HEAD~3

# Recent commit history
git log --oneline -10

# Agent trace (recently edited files)
tail -20 .claude/state/agent-trace.jsonl 2>/dev/null | jq -r '.files[].path' | sort -u
```

## Step 1.5: Agent Trace Analysis

Get the recent edit history from the Agent Trace and reconcile it with the Plans.md tasks:

```bash
# List of recently edited files
RECENT_FILES=$(tail -20 .claude/state/agent-trace.jsonl 2>/dev/null | \
  jq -r '.files[].path' | sort -u)

# Project info
PROJECT=$(tail -1 .claude/state/agent-trace.jsonl 2>/dev/null | \
  jq -r '.metadata.project')
```

**Reconciliation points**:

| Check item | Detection method |
|------------|----------|
| File edits not in Plans.md | Agent Trace vs task description |
| Files differing from the task description | expected file vs actual edit |
| Tasks with no edits for a long time | Agent Trace timeline vs WIP duration |

## Step 2: Drift Detection

| Check item | Detection method |
|------------|----------|
| `cc:WIP` despite being complete | commit history vs marker |
| `cc:TODO` despite being started | changed files vs marker |
| `cc:完了` despite being uncommitted | git status vs marker |

## Step 3: Propose Plans.md Updates

When drift is detected, propose and execute:

```
A Plans.md update is needed

| Task | Current | New | Reason |
|------|------|--------|------|
| XX   | cc:WIP | cc:完了 | committed |
| YY   | cc:TODO | cc:WIP | files edited |

Update? (yes / no)
```

## Step 4: Output a Progress Summary

```markdown
## Progress Summary

**Project**: {{project_name}}

| Status | Count |
|----------|------|
| Not started (cc:TODO) | {{count}} |
| In progress (cc:WIP) | {{count}} |
| Done (cc:完了) | {{count}} |
| PM-confirmed (pm:確認済) | {{count}} |

**Progress rate**: {{percent}}%

### Recently edited files (Agent Trace)
- {{file1}}
- {{file2}}
```

## Step 4.5: Save a Snapshot (when `--snapshot` is specified)

When `--snapshot` is specified, save the current progress state as a timestamped snapshot.

### Destination

Saved as JSON in the `.claude/state/snapshots/` directory:

```bash
SNAPSHOT_DIR="${PROJECT_ROOT}/.claude/state/snapshots"
mkdir -p "${SNAPSHOT_DIR}"
SNAPSHOT_FILE="${SNAPSHOT_DIR}/progress-$(date -u +%Y%m%dT%H%M%SZ).json"
```

### Snapshot Content

```json
{
  "timestamp": "2026-03-08T10:30:00Z",
  "phase": "Phase 26",
  "progress": {
    "total": 16,
    "todo": 5,
    "wip": 3,
    "done": 6,
    "confirmed": 2
  },
  "progress_rate": 50,
  "recent_commits": ["abc1234 feat: ...", "def5678 fix: ..."],
  "recent_files": ["skills/harness-work/SKILL.md", "..."],
  "notes": ""
}
```

### Diff Comparison

If a previous snapshot exists, show the diff:

```markdown
## Snapshot Diff

| Metric | Previous ({{prev_time}}) | Now | Change |
|------|---------------------|------|------|
| Progress rate | {{prev}}% | {{current}}% | +{{diff}}%pt |
| Done tasks | {{prev_done}} | {{current_done}} | +{{diff_done}} |
| WIP tasks | {{prev_wip}} | {{current_wip}} | {{diff_wip}} |
```

> **Design intent**: a snapshot is used manually when the user thinks "I want to record the current state."
> It is a separate feature from the automatic progress feed during breezing (26.2.3).

## Step 5: Propose the Next Action

```
What to do next

**Priority 1**: {{task}}
- Reason: {{requested / waiting to be unblocked}}

**Recommended**: harness-work, harness-review
```

## Anomaly Detection

| Situation | Warning |
|------|------|
| Multiple `cc:WIP` | multiple tasks in progress at once |
| Unprocessed `pm:依頼中` | handle the PM's request first |
| Large divergence | task management has fallen behind |
| WIP not updated for 3+ days | check whether it is blocked |

## Step 6: Retrospective (default ON)

If there is at least one `cc:完了` task, automatically run a retrospective.
Can be explicitly skipped with `--no-retro`.

### Step R1: Collect Completed Tasks

```bash
# Extract cc:完了 / pm:確認済 tasks from Plans.md
grep -E 'cc:完了|pm:確認済' Plans.md

# Recent completion commit history
git log --oneline --since="7 days ago"

# Change size
git diff --stat HEAD~10
```

### Step R2: 4 Retrospective Items

| Item | Analysis method |
|------|---------|
| **Estimate accuracy** | infer the expected file count from the Plans.md task descriptions → compare with the actual changed-file count from `git diff --stat` |
| **Block causes** | tally the reason patterns of tasks marked `blocked` (technical / external dependency / unclear spec) |
| **Quality-marker hit rate** | whether tasks tagged `[feature:security]` etc. actually surfaced a related issue |
| **Scope variation** | task count at the first Plans.md commit vs current task count (added/removed count) |

### Step R3: Output a Retrospective Summary

```markdown
## Retrospective Summary

**Period**: {{start_date}} – {{end_date}}

| Metric | Value |
|------|-----|
| Completed tasks | {{count}} |
| Blocks encountered | {{blocked_count}} |
| Scope variation | +{{added}} / -{{removed}} |
| Estimate accuracy | expected {{est}} files → actual {{actual}} files |

### Learnings
- {{1-2 line learning}}

### What to apply next
- {{1-2 line improvement action}}
```

### Step R4: Record to harness-mem

Record the retrospective result to harness-mem so it can be referenced at the next `create`.
Destination: the relevant agent memory under `.claude/agent-memory/`.

## Related Skills

- `harness-plan` — plan creation and task management
- `harness-work` — task implementation
- `harness-review` — code review

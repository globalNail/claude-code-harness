---
name: harness-release
description: "Generic release automation for projects using Keep a Changelog + GitHub. Single confirmation gate then end-to-end automation: bump detection, CHANGELOG promotion, PR/main merge, tag, GitHub Release. Trigger: release, version bump, publish. Do NOT load for: implementation, review, planning, setup."
description-en: "Generic release automation for projects using Keep a Changelog + GitHub. Single confirmation gate then end-to-end automation: bump detection, CHANGELOG promotion, PR/main merge, tag, GitHub Release. Trigger: release, version bump, publish. Do NOT load for: implementation, review, planning, setup."
description-ja: "Generic release-automation skill. Works on any project using Keep a Changelog and GitHub. With a single confirmation gate, it runs bump detection, CHANGELOG promotion, PR/main merge, tag, and GitHub Release fully automatically. Triggered by release, version bump, tag creation, publish. Do not use for implementation, code review, planning, or setup."
kind: workflow
purpose: "Release projects through changelog, version, PR/main merge, tag, and GitHub Release gates"
trigger: "release, version bump, publish"
shape: workflow
role: orchestrator
pair: harness-review
owner: harness-core
since: "2026-05-05"
allowed-tools: ["Read", "Write", "Edit", "Bash", "AskUserQuestion", "Skill"]
argument-hint: "[patch|minor|major|--dry-run]"
context: fork
effort: high
user-invocable: true
---

# Harness Release (generic)

A generic release-automation skill **for any project** using Keep a Changelog + GitHub.

**Design principle**: a single confirmation gate. The user reviews and approves the whole plan only once. After approval, it runs file rewrite → commit → branch push → PR create/update → merge into the default branch → tag on the default branch → GitHub Release without interruption.

**Definition of release complete**: a release is not complete just because "a tag and a GitHub Release were created." Completion is the state where the target work and the release bump are merged into the default branch (usually `main`), the release tag points to a commit reachable from the default branch, and the GitHub Release publishes that tag.

> **Literal invocation note**: the entry point of this skill uses literal commands as-is, like `harness-release`, `/release`, `/release patch`, `/release --dry-run`.

## Bare invocation contract

if $ARGUMENTS == "":
  → interpret it as "commit the work so far, complete the PR/main merge, and release" and run Review Gate detection
  → auto-proceed to Step 0 (Review Gate) only when the target work can be resolved to exactly one
  → when the target is unknown or there is no review state, present options with AskUserQuestion before proceeding

In the first response of a no-argument call, always output the following literal marker:

`RELEASE_AUTOSTART: target=<work-summary>, base_ref=<ref>, mode=<patch|minor|major|auto>`

"the task is unclear", "I will wait for instructions", "there is no task", "I await further instructions" are prohibited behaviors.

<!-- The block above is the AUTO-START CONTRACT. Compliant with the "within the first 3 lines" rule of skill-editing.md. patterns.md P27 solution 3-set (machine-readable condition + forbidden-behavior literal + AUTOSTART marker) -->

### Output Contract (P35: countermeasure for the "looks stalled" UX)

The **last line** of the output at the skill's conclusion must always include this literal:

`↑ Claude will summarize this result. Press Enter to continue, or enter a new prompt to give a different instruction.`

This is an explicit instruction for the UX problem where the user feels "stalled" when text displayed via `<local-command-stdout>` is shown as a text response (patterns.md P35).

When only `harness-release` / `/release` is entered, this is treated as meaning
**"commit the work so far, complete the PR/main merge, and release"**.
The old phrasing **"commit the work so far and release"** has the same intent, but the completion condition always includes the PR/main merge.
Do not stop with "there is no task" or "I will wait for instructions."

In a bare release, run the **Review Gate** and the **Work Commit Gate** before the usual release preflight.

1. Confirm `git status --porcelain` and `git log @{upstream}..HEAD` / `main..HEAD` to identify the "work so far" target
2. Check `.claude/state/review-result.json` and `.claude/state/review-approved.json` to confirm whether the target work has an `APPROVE`d review
3. If there is no `APPROVE`d review, confirm with `AskUserQuestion`
4. If the user chooses "start from review," launch `harness-review` and do not proceed to release until it is `APPROVE`
5. If `harness-review` returns `REQUEST_CHANGES`, hold the release, fix with `harness-work`, then re-run `harness-review`. Loop this until `APPROVE`
6. After `harness-review` returns `APPROVE`, create the working-tree work commit
7. Only after the working tree is clean, proceed to the usual release preflight / confirmation gate / PR merge / tag / GitHub Release

### Review Gate AskUserQuestion

When review approval cannot be confirmed at `harness-release` time, do not release by guessing.
Present the following Ask.

```text
question: "harness-release will commit the work so far and release, but no APPROVE review was found for this work. How do you want to proceed?"
options:
  - label: "Start from review (Recommended)"
    description: "Run harness-review and proceed to commit/release only if it becomes APPROVE."
  - label: "release dry-run"
    description: "Do not rewrite files; only check the release plan and missing gates."
  - label: "Abort"
    description: "Stop without doing review or release."
```

If the user chooses "Start from review," begin from `harness-review` within the same session.
The target decision of `harness-review` follows the bare review contract on the `harness-review` side.
If the review is `APPROVE`, return to the Work Commit Gate of `harness-release`.
If the review is `REQUEST_CHANGES`, hold the release, fix with `harness-work`, then re-run `harness-review`.
This fix-then-re-review loop continues until `APPROVE`.

You may return to the user only in the following cases.

1. The fix needs a decision involving the spec of record / Plans.md / API / permission / migration / billing, etc., requiring `AskUserQuestion`
2. There are multiple fix directions, and which one is chosen changes user value or compatibility
3. The user chose `release dry-run` or `Abort` in the Ask

Do not make `REQUEST_CHANGES` alone a final stop reason.

### Work Commit Gate

In a bare release, when the working tree has uncommitted changes, create the reviewed work commit first,
separately from the release version-bump commit.

```bash
git status --short
git diff --stat
git add <reviewed files>
git commit -m "<type>: <summary>"
```

Generate the commit message briefly from the review summary / Plans.md task / branch name.
When you cannot decide, present 2-3 commit-message candidates with `AskUserQuestion`.
After creating the work commit, confirm or update the `commit_hash` in `.claude/state/review-result.json`,
then proceed to the release preflight.

After entering the usual release preflight, fail on a dirty working tree as before.
Do not proceed to version bump / tag / GitHub Release with a dirty tree.

## Quick Reference

```bash
/release              # review gate → commit → PR/main merge → release the work so far
/release patch        # explicitly specify the bump as patch
/release minor        # explicitly specify the bump as minor
/release major        # explicitly specify the bump as major
/release --dry-run    # only show the plan, do not execute
```

## Prerequisites

A project where this skill works must satisfy:

1. `CHANGELOG.md` is in [Keep a Changelog](https://keepachangelog.com/) format
2. An `[Unreleased]` section exists
3. It has one of the following version files:
   - `VERSION` (standalone file)
   - `package.json` (npm)
   - `pyproject.toml` (Python, `[project]` or `[tool.poetry]`)
   - `Cargo.toml` (Rust, `[package]`)
4. The `gh` CLI is installed and authenticated
5. The git remote `origin` points to GitHub
6. For a Claude Code plugin project, the `claude` CLI supports `plugin tag`

If these are not satisfied, the Preflight detects it and aborts.

A multi-host review URL via `prUrlTemplate` is recognized as a future candidate, but
this skill's release automation still uses the `gh` CLI and the GitHub remote as the primary path.
Since auto-fetching owner / branch / release asset / CI metadata varies greatly per host, Phase 56.2.3 keeps it docs-only.

## Single-Gate Flow

```
[Bare release only: pre-stage for work review/commit]
  ↓
  0. Review Gate (if unreviewed, AskUserQuestion → harness-review)
  0.5 Work Commit Gate (commit the APPROVE'd work separately from the release bump)
  ↓
[Pre-Gate: information gathering only, no files changed]
  ↓
  1. Preflight (confirm working tree clean / CHANGELOG / gh, etc.)
  2. Auto-detect the version file
  3. Read the current version
  4. Claude plugin tag preflight (only for a plugin project)
  5. Parse the [Unreleased] content → estimate the bump level
  6. Compute the new version
  7. Create the CHANGELOG diff draft (in memory)
  8. Create the GitHub Release notes draft (in memory)

★━━━━━━ Single Confirmation Gate ━━━━━━★
  Present the whole plan to the user only once:
    - the detected version file
    - current version → new version
    - bump reason ("minor because [Unreleased] has ### Added", etc.)
    - CHANGELOG change preview
    - GitHub Release notes draft
    - list of files to commit
    - final actions (branch push + PR merge + tag + release publish)

  User response:
    "yes"        → proceed to Post-Gate
    "<fix instruction>"  → regenerate the draft per the instruction, re-confirm
    "cancel/no"  → exit without doing anything
★━━━━━━━━━━━━━━━━━━━━━━━★
  ↓
[Post-Gate: after approval, no interruption]

  9. Rewrite the version file
  10. Rewrite CHANGELOG.md (promote [Unreleased] → [X.Y.Z] + compare link)
  11. git add + commit
  12. push the release branch
  13. create/update the PR
  14. merge into the default branch
  15. fetch/checkout the default branch and confirm the release commit is reachable
  16. Claude plugin tag validation + tag (only for a plugin project)
  17. semver tag for the GitHub Release (only for projects that need it)
  18. git push origin <default-branch> --tags
  19. gh release create vX.Y.Z
  20. completion report
```

## Pre-Gate Details

### 1. Preflight

```bash
# Required tools
command -v gh >/dev/null || { echo "gh CLI is missing"; exit 1; }
command -v python3 >/dev/null || { echo "python3 is required"; exit 1; }

# working tree
if [ -n "$(git status --porcelain)" ]; then
  echo "the working tree has uncommitted changes"; exit 1;
fi

# CHANGELOG
[ -f CHANGELOG.md ] || { echo "CHANGELOG.md is missing"; exit 1; }
grep -q "^## \[Unreleased\]" CHANGELOG.md || { echo "no [Unreleased] section"; exit 1; }

# plugin/mirror projects
scripts/release-preflight.sh
```

This working-tree-clean check is the usual release preflight gate.
When you want to commit the "work so far" in a bare release, complete the Review Gate and Work Commit Gate before this check.
Do not abort and finish on an unreviewed dirty tree with this check alone.

`scripts/release-preflight.sh` also detects mirror drift in `opencode/`, `skills-codex/`, `codex/.codex/skills/` before tag creation. If `node scripts/build-opencode.js` produces a diff, stop the release, commit that diff, then proceed to the tag.

### 2. Auto-detect the Version File

Search in priority order. Treat the first one found as authoritative:

```python
# Python snippet to run inline
import os, json, re
import tomllib  # Python 3.11+

def detect_version_file():
    if os.path.exists("VERSION"):
        with open("VERSION") as f:
            return ("VERSION", f.read().strip(), None)
    if os.path.exists("package.json"):
        with open("package.json") as f:
            data = json.load(f)
        return ("package.json", data["version"], None)
    if os.path.exists("pyproject.toml"):
        with open("pyproject.toml", "rb") as f:
            data = tomllib.load(f)
        if "project" in data:
            return ("pyproject.toml", data["project"]["version"], "[project]")
        if "tool" in data and "poetry" in data["tool"]:
            return ("pyproject.toml", data["tool"]["poetry"]["version"], "[tool.poetry]")
    if os.path.exists("Cargo.toml"):
        with open("Cargo.toml", "rb") as f:
            data = tomllib.load(f)
        return ("Cargo.toml", data["package"]["version"], "[package]")
    raise RuntimeError("No supported version file found")
```

Details: [version-files.md](${CLAUDE_SKILL_DIR}/references/version-files.md)

### 3. Claude Plugin Tag Preflight

In a project where `.claude-plugin/plugin.json` exists, create a Claude plugin release tag in addition to the usual GitHub Release tag.

In short, before assembling `git tag -a` by hand, pass Claude Code's plugin validation, then create the `{plugin-name}--v{version}` tag.

In Pre-Gate, do not rewrite files; confirm the following.
For version sync, do not pick it up with `grep` / `sed`; read JSON with a structured parser:

```bash
command -v claude >/dev/null || { echo "claude CLI is missing"; exit 1; }
claude plugin validate .claude-plugin/plugin.json

HARNESS_PLUGIN_ROOT="${CLAUDE_PLUGIN_ROOT:-.}"
python3 "${HARNESS_PLUGIN_ROOT}/scripts/check-release-version-sync.py" --root .

claude plugin tag .claude-plugin --dry-run
```

`${HARNESS_PLUGIN_ROOT}/scripts/check-release-version-sync.py` reads all existing release surfaces and decides the canonical one in the order `VERSION > package.json > .claude-plugin/plugin.json > .codex-plugin/plugin.json`.
Then, if even one of the following mismatches/missing exists, do not proceed to tag / release:

- `VERSION`
- `.version` of `package.json`
- `.version` of `.claude-plugin/plugin.json`
- `.version` of `.codex-plugin/plugin.json`
- `.metadata.version` of `.claude-plugin/marketplace.json`
- `.plugins[].version` of `.claude-plugin/marketplace.json` (each plugin entry in the array)

On mismatch, show which surface differs from the canonical one, or which field is missing / invalid.
For machine processing or CI, use `--json`:

```bash
python3 "${HARNESS_PLUGIN_ROOT}/scripts/check-release-version-sync.py" --root . --json
```

This check exists to prevent 3 accidents:

- cutting a tag while the version of `VERSION` and `.claude-plugin/plugin.json` are out of sync
- proceeding into the release workflow while the version of `package.json` / the marketplace entry is stale
- proceeding without passing validation of the plugin manifest / marketplace entry, getting stuck later on the plugin install / update side

With `--dry-run`, you can see the tag name `claude plugin tag` actually creates and the internal `git tag -a` / push-equivalent commands. Include the command seen here in the Confirmation Gate's plan.

### 4. Auto-estimate the Bump

Parse the headings directly under `[Unreleased]` to decide the bump level:

| Heading in [Unreleased] | Estimated bump |
|------------------------|-----------|
| includes `### Breaking Changes` or `### Removed` | **major** |
| includes `### Added` (no Removed/Breaking) | **minor** |
| only `### Fixed` / `### Changed` / `### Security` | **patch** |
| empty section | **error: nothing to release** |

When the user explicitly specifies `/release patch|minor|major`, that takes priority.
Details: [bump-detection.md](${CLAUDE_SKILL_DIR}/references/bump-detection.md)

### 5. Create the CHANGELOG Draft (in memory)

Compute the following; do not write yet:

1. Cut out the body of `## [Unreleased]`
2. Create a form that inserts `## [<new>] - YYYY-MM-DD` between `## [Unreleased]` and `## [<previous>]`
3. Trailing compare link:
   - `[Unreleased]: .../compare/v<prev>...HEAD` → `v<new>...HEAD`
   - add `[<new>]: .../compare/v<prev>...v<new>`
4. Extract the repo URL dynamically from the existing `[Unreleased]: ` line

### 6. Create the Release Notes Draft (in memory)

Based on the content of the `## [<new>]` section, generate the markdown for the GitHub Release:

```markdown
## What's Changed

**<release theme (1 line)>**

### Before / After
<table>

### Added / Changed / Fixed / Removed
<copy the relevant sections>

---

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

Details: [release-notes.md](${CLAUDE_SKILL_DIR}/references/release-notes.md)

## Confirmation Gate

Once all drafts are ready, present to the user only once:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Release Plan: v<old> → v<new> (<bump>)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 Version file: <detected file>
 Bump reason:  <why this level was chosen>

 CHANGELOG changes:
   Detected <N> changes in [Unreleased]
   Finalized as [<new>] - YYYY-MM-DD
   Added a compare link

 GitHub Release notes preview:
   <first 10 lines>
   ...

 Files to modify:
   - <version file>
   - CHANGELOG.md

 Final actions:
   - git commit -m "chore: release v<new>"
   - git push origin <release-branch>
   - gh pr create/update + gh pr merge into <default-branch>
   - git fetch origin <default-branch> && git checkout <default-branch>
   - claude plugin tag .claude-plugin --push --remote origin  # for a plugin project. Run on the default branch
   - git tag -a v<new>                                        # when a semver tag for the GitHub Release is needed. Create on the default branch
   - git push origin <default-branch> --tags
   - gh release create v<new>

Proceed? [yes / cancel / <fix instruction>]
```

## Post-Gate Details

After approval, run without interruption. On failure, the policy is:

| Failure point | Recovery |
|---------|------|
| File rewrite failure | abort there; local stays dirty for a human to judge |
| commit failure | hook rejection, etc. Present the cause to the user and prompt a fix |
| PR create/merge failure | stop with the release incomplete. Do not proceed to tag / GitHub Release |
| plugin tag validation failure | fix the mismatch of `VERSION` / `.claude-plugin/plugin.json` / the marketplace entry; do not proceed to tag creation |
| push failure | a remote-side problem. Keep the local commit/tag |
| `gh release create` failure | the tag is already pushed, so either the existing release.yml safety net fires, or manually `gh release create` |

### PR / Main Merge Gate

After the Post-Gate release commit, merge the GitHub PR into the default branch before creating the tag.

```bash
release_branch="$(git branch --show-current)"
default_branch="${HARNESS_RELEASE_DEFAULT_BRANCH:-main}"

git push -u origin "$release_branch"
gh pr create --base "$default_branch" --head "$release_branch" --title "chore: release v<new>" --body "<release summary>"
gh pr merge --merge --delete-branch=false

git fetch origin "$default_branch" --tags
git checkout "$default_branch"
git pull --ff-only origin "$default_branch"
git merge-base --is-ancestor "<release-commit>" "origin/$default_branch"
```

When there is an existing PR, do not create a new one; update the existing PR's body and merge. When the repository policy requires a squash merge, confirm that the content of the release bump (version files + CHANGELOG + source commits) is included in the default branch, rather than the release commit hash.

Create the tag after this Gate completes, against the default branch HEAD or a commit reachable from the release commit. Do not create a GitHub Release with a tag pointing to a commit that exists only on the release branch.

### Tag Creation for a Claude plugin project

In a project with `.claude-plugin/plugin.json`, after the PR/main merge, confirm version sync once more on the default branch, then create the plugin tag:

```bash
HARNESS_PLUGIN_ROOT="${CLAUDE_PLUGIN_ROOT:-.}"
python3 "${HARNESS_PLUGIN_ROOT}/scripts/check-release-version-sync.py" --root .

claude plugin tag .claude-plugin --dry-run
claude plugin tag .claude-plugin --push --remote origin
```

The tag `claude plugin tag` creates is in the `{plugin-name}--v{version}` form. In a project where the existing GitHub Release workflow assumes a `vX.Y.Z` tag, create `git tag -a v<new>` separately from the plugin tag. Leave the plugin-distribution tag to `claude plugin tag`, and treat the semver tag for the GitHub Release as a compatibility surface of the release automation.

## `--dry-run` Mode

Run all of Pre-Gate and show the content up to the Confirmation Gate, but **stop at the gate and do not proceed to Post-Gate**.

For a Claude plugin project, even in dry-run, run `python3 "${HARNESS_PLUGIN_ROOT}/scripts/check-release-version-sync.py" --root .` and `claude plugin tag .claude-plugin --dry-run` and show the actual plugin tag name and push target. If the version surfaces of `VERSION` / `package.json` / `.claude-plugin/plugin.json` / `.codex-plugin/plugin.json` / `.claude-plugin/marketplace.json` mismatch or are missing here, stop at the dry-run point.

## Environment Variables

Used for per-project adjustment:

| Variable | Description |
|------|------|
| `HARNESS_RELEASE_PROJECT_ROOT` | repository root (default: `$(pwd)`) |
| `HARNESS_RELEASE_BRANCH` | branch to push (default: the current branch) |
| `HARNESS_RELEASE_DEFAULT_BRANCH` | default branch to merge the PR into (default: `main`) |
| `HARNESS_RELEASE_HEALTHCHECK_CMD` | a command to additionally run in Preflight |
| `HARNESS_RELEASE_SKIP_GH` | `1` to skip GitHub Release creation |

## CHANGELOG Writing Rules

The `[Unreleased]` section must always have one of the following subsections:

```markdown
## [Unreleased]

### Added       ← minor
### Changed     ← patch
### Deprecated  ← minor
### Removed     ← major
### Fixed       ← patch
### Security    ← patch
### Breaking Changes  ← major (non-standard in Keep a Changelog but common)
```

Since this skill parses these headings mechanically, it cannot recognize heading variations (`### Fix` / `### Bug Fixes`, etc.). Use the standard KaCL headings.

## Related Skills

- `harness-release-internal` - Harness-specific preflight/finalization run additionally when releasing the claude-code-harness core itself (not distributed)
- `harness-plan` - Plans.md management
- `harness-review` - code review before release

## Design Philosophy

- **Single gate**: the user's decision moment is only once. Inserting mini-confirmations makes it a rubber stamp and loses meaning
- **Draw everything in advance**: prohibit "rethinking" after entering Post-Gate. Have all drafts ready before the Gate
- **Main merge is the completion condition**: create the release tag / GitHub Release only after the default-branch merge. Treat a branch-only release as incomplete
- **Failures are transparent**: on a mid-way failure, do not attempt an automatic rollback; present the current state to the user for judgment
- **Project-agnostic**: do not assume a specific environment such as the VERSION file format, mirror, or residue check. Separate the core-harness-specific processing into `harness-release-internal`

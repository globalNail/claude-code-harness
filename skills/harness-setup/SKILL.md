---
name: harness-setup
description: "HAR: Project init, tool setup, agent config, memory setup, skill mirror sync. Trigger: setup, init, new project, CI/Codex setup, harness-mem, mirror. Do NOT load for: implementation, review, release, planning."
description-en: "HAR: Project init, tool setup, agent config, memory setup, skill mirror sync. Trigger: setup, init, new project, CI/Codex setup, harness-mem, mirror. Do NOT load for: implementation, review, release, planning."
description-ja: "HAR: Project init, tool setup, agent config, memory setup, and skill mirror sync. Triggered by setup, init, new project, CI/Codex CLI setup, harness-mem, mirror. Do not use for implementation, review, release, or planning."
kind: workflow
purpose: "Initialize and repair Harness project configuration"
trigger: "setup, init, new project, CI/Codex setup, harness-mem, mirror"
shape: workflow
role: generator
pair: harness-sync
owner: harness-core
since: "2026-05-05"
allowed-tools: ["Read", "Write", "Edit", "Grep", "Glob", "Bash"]
argument-hint: "[init|ci|codex|harness-mem|mirrors|agents|localize]"
user-invocable: true
effort: medium
---

# Harness Setup

The integrated setup skill of Harness.
It consolidates the following old skills:

- `setup` — integrated setup hub
- `harness-init` — project initialization
- `harness-update` — Harness update
- `maintenance` — file tidying / cleanup

## Quick Reference

| Subcommand | Behavior |
|------------|------|
| `/harness-setup init` | initialize a new project (CLAUDE.md + Plans.md + hooks + sync + doctor) |
| `/harness-setup ci` | CI/CD pipeline setup |
| `/harness-setup codex` | Codex CLI install / config |
| `/harness-setup harness-mem` | harness-mem integration / memory setup |
| `/harness-setup mirrors` | update the skills/ → public mirror bundle |
| `/harness-setup agents` | agents/ agent configuration |
| `/harness-setup localize` | localize CLAUDE.md rules |

> **Built-in slash discovery (CC 2.1.108+)**:
> Built-in slash commands like `/init` are also discovered.
> Use `/harness-setup init` only when Harness-specific bootstrap is needed.

> **Claude Code setup guidance (CC 2.1.120+)**:
> Treat `docs/claude-code-setup-mcp-telemetry-provider.md` as the authoritative source for MCP `alwaysLoad`,
> `${CLAUDE_EFFORT}`, `claude plugin prune`, `claude project purge`,
> `ANTHROPIC_BEDROCK_SERVICE_TIER`, `claude_code.skill_activated.invocation_trigger`,
> Windows PowerShell primary shell, and forked skills / subagents deferred tools.

> **Codex plugin workflows**:
> Do not double-manage Codex `/goal` and `Plans.md`.
> Plugin-bundled hooks are opt-in, external agent imports state ownership clearly,
> treat MultiAgentV2 / `agents.max_threads = 8` as upper limits,
> and prefer safe defaults for sticky environments / app-server artifacts.
> Treat `docs/codex-plugin-workflows-policy.md` as the authoritative source for Codex `0.130.0` stable's
> `codex remote-control`, large thread pagination, selected-environment `view_image`,
> live app-server config refresh, accurate turn diffs, plugin details bundled hooks, and sharing discoverability controls.
> For details see `docs/codex-plugin-workflows-policy.md`.

## Subcommand Details

### init — Project Initialization

Introduce Harness into a new project.

**Generated files**:
```
project/
├── CLAUDE.md            # project config
├── Plans.md             # task management (empty template)
├── .claude/
│   ├── settings.json    # Claude Code settings
│   └── hooks.json       # hook config (Go binary)
└── hooks/
    ├── pre-tool.sh      # thin shim (→ core/src/index.ts)
    └── post-tool.sh     # thin shim (→ core/src/index.ts)
```

**Flow**:
1. Detect the project type (Node.js/Python/Go/Rust/other)
2. Generate a minimal CLAUDE.md
3. Generate a Plans.md template
4. Place hooks.json
5. **Go binary verification**: confirm the binary is available with `harness version` (Node.js unneeded since v4.0)
6. **Plugin file sync**: sync the files under `.claude-plugin/` to the latest with `harness sync`
7. **Health check**: pass all check items with `harness doctor`. If there are problems, present fix suggestions

### Go Binary Verification

```bash
# Confirm the binary exists and works
harness version
# e.g.: harness v4.0.0 (go1.22.0, darwin/arm64)
```

Since v4.0, Harness's core engine migrated to a Go binary.
Node.js is unneeded. The binary uses `bin/harness` (or `harness` on PATH).

### Plugin File Sync

```bash
# Sync the files under .claude-plugin/ to the latest
harness sync

# Only check the sync content (no changes)
harness sync --dry-run
```

`harness sync` propagates changes from the SSOT in skills/ to each mirror (codex/.codex/skills/, opencode/skills/).
Always run it after init.

### Health Check

```bash
# Run all check items
harness doctor
```

`harness doctor` confirms the following:

| Check item | Content |
|------------|------|
| Binary | whether `harness version` returns normally |
| Plugin config | whether the format of `.claude-plugin/plugin.json` is correct |
| hooks placement | whether the hooks exist at the correct paths |
| mirror sync | whether the content of skills/ and the mirror match |
| CLAUDE.md | whether the required sections exist |

When a problem is detected, it presents a fix command.

### ci — CI/CD Setup

Set up a GitHub Actions workflow.

```yaml
# Example .github/workflows/ci.yml generation
name: CI
on:
  push:
    branches: [main]
  pull_request:
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm test
```

### codex — Codex CLI Setup

```bash
# Confirm installation (the Codex CLI is Node.js-based; separate from the Harness core)
which codex || npm install -g @openai/codex

# Confirm a timeout command (macOS)
TIMEOUT=$(command -v timeout || command -v gtimeout || echo "")
# On macOS: brew install coreutils
```

> **Note**: the Harness v4.0 core (the `harness` command) is a Go binary that does not need Node.js.
> The Codex CLI (the `codex` command) is a separate tool that still needs Node.js.

### Codex provider / model metadata policy (0.123.0+ / 0.130.0)

Treat `docs/codex-provider-setup-policy.md` as the authoritative source for the provider / model guidance of Codex `0.123.0`+
and the Bedrock `aws login` guidance of Codex `0.130.0` stable.

Key points:

- When using Bedrock, use Codex's built-in provider `amazon-bedrock`.
- Put the AWS profile under `[model_providers.amazon-bedrock.aws]` in the user / project Codex config.
- Treat AWS console-login credentials from `aws login` profiles as AWS-side profile material.
- Harness does not write AWS credentials, the console-login cache, or provider endpoints.
- Do not fix `model = "gpt-5.4"` as a setup default in Harness's distributed Codex config.
- Do not fix `model_provider = "amazon-bedrock"` as a setup default in Harness's distributed Codex config either.
- Treat `gpt-5.4` as Codex's current model metadata; do not leave old ones like `gpt-5.2-codex` as a recommended sample.
- Do not mix the Claude Code-side `CLAUDE_CODE_USE_BEDROCK` / `ANTHROPIC_DEFAULT_*` / `modelOverrides` guidance with Codex's `model_provider = "amazon-bedrock"`.

Only users / projects that use Bedrock add the following as needed:

```toml
model_provider = "amazon-bedrock"

[model_providers.amazon-bedrock.aws]
profile = "codex-bedrock"
```

For the Claude Code-side provider / MCP / telemetry guidance, see
`docs/claude-code-setup-mcp-telemetry-provider.md`.
In particular, handle `ANTHROPIC_BEDROCK_SERVICE_TIER` only in the provider environment of Bedrock users;
do not put it in Harness's plugin default / template / shared project settings.

### Codex app-server / plugin workflow policy (0.130.0)

Treat `docs/codex-plugin-workflows-policy.md` as the authoritative source for the app-server / plugin workflow guidance of
Codex `0.130.0` stable (`rust-v0.130.0`, published `2026-05-08T23:09:55Z`).

Key points:

- `codex remote-control` is the explicit startup entrypoint for a headless remotely-controllable app-server. Harness setup does not write remote-control defaults into the config.
- App-server clients can page large threads. For long loop / Breezing transcripts, confirm the needed page range.
- `view_image` can resolve files via the selected environments of a multi-environment session. Attach the environment / workdir to the artifact report.
- Live app-server threads pick up config changes without restart. However, handle secret / provider / hook policy changes with a diff and verification.
- Turn diffs stay accurate across `apply_patch` including partial failures. Confirm the final judgment with `git diff` and tests.
- Plugin details now show bundled hooks. Confirm the bundled hooks before install / share, and keep Harness bundled hooks opt-in.
- Plugin sharing exposes link metadata and discoverability controls. Confirm the public scope and metadata as a release surface.
- Limit configurable OpenTelemetry trace metadata to debugging / triage aids; do not put personal info, customer info, or secrets in it.
- Treat built-in MCPs first-class runtime servers as a Codex runtime-owned surface; do not mix ownership with plugin-provided MCP.
- The `CODEX_HOME` environments TOML provider is a user-level environment source. Report the selected environment and fix write turns to one primary environment.
- Do not depend on Remove skills list extra roots; explicitly use Harness mirror install or `[[skills.config]]` path-based loading.

### Codex MCP diagnostics / plugin loading (0.123.0+)

Treat `docs/codex-mcp-diagnostics.md` as the authoritative source for the MCP diagnostics / plugin MCP loading guidance of
Codex `0.123.0`+.

Key points:

- In the Codex TUI, usually just check the server state lightly with `/mcp`.
- Use `/mcp verbose` only when an MCP server is not visible, resources do not appear, or resource templates cannot be read.
- With `/mcp verbose`, check diagnostics / resources / resource templates.
- Guide on the premise that a plugin's `.mcp.json` can be accepted in both the `mcpServers` form and the top-level server map form.
- For a new plugin, prefer the more shareable `mcpServers` form.
- If an existing plugin is in the top-level server map form, use the Codex-side loading improvement and avoid unnecessary rewrites.
- Do not mix it with the Claude Code-side `claude mcp ...`, `.claude/mcp.json`, or hook `type: "mcp_tool"` guidance.

`mcpServers` form:

```json
{
  "mcpServers": {
    "docs": {
      "command": "node",
      "args": ["server.js"]
    }
  }
}
```

top-level server map form:

```json
{
  "docs": {
    "command": "node",
    "args": ["server.js"]
  }
}
```

### Codex sandbox / execution policy (0.123.0+)

Treat `docs/codex-sandbox-execution-policy.md` as the authoritative source for the `remote_sandbox_config` and
`codex exec` shared flags guidance of Codex `0.123.0`+.

Key points:

- Guide `remote_sandbox_config` as the host-specific sandbox policy in `requirements.toml`.
- Decide by comparing the `allowed_sandbox_modes` per remote environment, such as a remote devbox / ephemeral CI runner / shared host.
- Host matching is a convenient classification but not strong device authentication. Avoid a broad wildcard in high-risk environments.
- Do not write organization-specific `remote_sandbox_config` in Harness's distributed `codex/.codex/config.toml`.
- Since Codex `0.123.0`+, `codex exec` inherits root-level shared flags, so do not add duplicate `--approval-policy` / `--sandbox` pairs on the wrapper side.
- `scripts/codex-companion.sh task --write` adding `--sandbox workspace-write` is to translate Harness's intent of a "write task" into exec-local, not a duplicate forward of root shared flags.
- Keep `--full-auto` in `scripts/codex/codex-exec-wrapper.sh` at 53.2.4. If changing it, add a regression test for approval / sandbox behavior in a separate task.

requirements example:

```toml
allowed_sandbox_modes = ["read-only"]

[[remote_sandbox_config]]
hostname_patterns = ["devbox-*.corp.example.com"]
allowed_sandbox_modes = ["read-only", "workspace-write"]
```

**Usage pattern** (via the official plugin):
```bash
bash scripts/codex-companion.sh task --write "task content"
# or via stdin
cat /tmp/prompt.md | bash scripts/codex-companion.sh task --write
```

## Introducing the Cursor Implementation Backend (brain Opus / body composer)

Steps to introduce Cursor as the implementation (worker) backend of Harness.
Fix the review / advisor roles to Opus and do not switch them to the cursor backend (the Role scope in `.claude/rules/cursor-cli-only.md`).

### 1. AI-executable (persisting the backend selection)

Persist the backend with `set-impl-backend.sh`. Harness / AI can run this step.

```bash
# Project scope (writes to this project's env.local)
bash "${HARNESS_PLUGIN_ROOT}/scripts/set-impl-backend.sh" cursor

# User scope (shared across all projects: ${HOME}/.config/claude-harness/impl-backend.env)
bash "${HARNESS_PLUGIN_ROOT}/scripts/set-impl-backend.sh" --user cursor

# Show and confirm the currently resolved backend
bash "${HARNESS_PLUGIN_ROOT}/scripts/set-impl-backend.sh" --show
```

Resolution precedence: the project env.local takes priority over the user scope.

### 2. User manual (AI cannot edit. Due to protected paths + sandbox)

The following 3 files cannot be edited by Harness / AI because of the `Edit/Write(.claude/settings*)` deny and the self-audit guard, and because `~/.cursor/*` is outside the plugin write target. The user sets them up themselves via the terminal / editor.

- **`~/.cursor/permissions.json`**: add `terminalAllowlist` / `mcpAllowlist`.
  Use the `~/.cursor/permissions.json` template in `.claude/rules/cursor-cli-only.md`.
  Do not use `--force` / Run Everything (`--yolo`) (Cursor officially says "Never use").
- **`.cursorignore`**: list secrets (`.env`, `*.pem`, `*.key`, `.ssh`, `.aws`, `.git`).
  Use the `.cursorignore` template in `.claude/rules/cursor-cli-only.md`.
- **The sandbox in `~/.claude/settings.json` (2 points)**: (1) add `*.cursor.sh` to `network.allowedDomains`,
  (2) add `~/.cursor` to the official key **`sandbox.filesystem.allowWrite`** (cursor-agent writes state to
  `~/.cursor/projects/...` and `~/.cursor/cli-config.json.tmp` at runtime, so without permission it fails with
  `EPERM`). ⚠️ **The key name is `allowWrite`**: naming it `write` makes it an unknown key that is
  ignored, so the setting has no effect (confirmed by measurement). `~/` is expanded on the sandbox side (official example `["~/.kube"]`).
  When both are present, it can run without
  per-run sandbox disabling. Follow the jq merge recipe in `docs/sandbox-allowlist-recipe.md` and
  the "Sandbox requirements" in `.claude/rules/cursor-cli-only.md`. It takes effect after a full CC restart.

### 3. Boundary (cursor stays a candidate)

The cursor backend is positioned as a candidate. Safety is guaranteed not by Cursor's allowlist (best-effort, bypassable) but by
**isolated execution in a worktree with a dedicated `.git` + a Lead diff review + cherry-pick into the mainline**.
Treat cursor-agent output as untrusted until the Lead review. For details see `.claude/rules/cursor-cli-only.md`.

### harness-mem — Memory Setup

Configure the Unified Harness Memory.

```bash
# Create memory directories
mkdir -p .claude/agent-memory/claude-code-harness-worker
mkdir -p .claude/agent-memory/claude-code-harness-reviewer

# Place the MEMORY.md template
cat > .claude/agent-memory/claude-code-harness-worker/MEMORY.md << 'EOF'
# Worker Agent Memory

## Project Context
[project overview]

## Patterns
[learned patterns]
EOF
```

### mirrors — Public Skill Bundle Sync

On Windows with `core.symlinks=false`, repository symlinks become regular files, and the `harness-*` skills may stop appearing in the command list. The public bundle is synced as a real-directory mirror.

```bash
./scripts/sync-skill-mirrors.sh
./scripts/sync-skill-mirrors.sh --check
```

Targets:

- `skills/`
- `codex/.codex/skills/`
- `opencode/skills/`

### agents — Agent Setup

Set up the 3-agent composition in agents/.

```
agents/
├── worker.md      # implementer (task-worker + codex-implementer + error-recovery)
└── reviewer.md    # reviewer (code-reviewer + plan-critic)
```

### localize — Rule Localization

Adapt the rules in `.claude/rules/` to the current project.

```bash
# Confirm the rule list
ls .claude/rules/

# Add project-specific rules
cat >> .claude/rules/project-rules.md << 'EOF'
# Project-Specific Rules
[project-specific rules]
EOF
```

## Plugin Installation (v2.1.71+ Marketplace)

v2.1.71 greatly improved Marketplace stability.
Treat `docs/plugin-managed-settings-policy.md` as the authoritative source for the plugin / managed settings policy of
Claude Code 2.1.117-2.1.118+.

### Recommended Installation Method

```bash
# Pin the version with the @ref form (recommended)
claude plugin install owner/repo@v4.0.0

# Latest version
claude plugin install owner/repo
```

The `owner/repo@vX.X.X` form is recommended. With the `@ref` parser fix, tags, branches, and commit hashes are all resolved accurately.

### Update

```bash
claude plugin update owner/repo
```

v2.1.71 fixed the merge conflict on update, enabling stable updates.

### Other Improvements

- MCP server dedup: automatically prevents multiple registrations of the same MCP server
- `/plugin uninstall` uses `settings.local.json`: reflects accurately into user-local settings

### Managed marketplace / dependency policy (v2.1.117+)

When controlling the plugin marketplace for enterprise use, use Claude Code's own managed settings.
Harness does not layer its own marketplace resolver or dependency resolver on top.

| Item | Use | Harness's handling |
|------|------|----------------|
| `extraKnownMarketplaces` | guide / register recommended marketplaces for the team | prefer this in normal onboarding |
| `blockedMarketplaces` | block specific marketplace sources | managed-settings only. Do not put it in normal-user defaults |
| `strictKnownMarketplaces` | allow adding only permitted marketplace sources | managed-settings only. Do not put it in normal-user defaults |
| plugin dependency auto-resolve | auto-install of `dependencies` / missing dependency hints | leave it to Claude Code. Do not add a Harness-specific resolver |
| plugin `themes/` directory | a plugin distributes a theme | this time P: future task. Harness does not bundle a theme |

`DISABLE_AUTOUPDATER` stops auto-updates.
`DISABLE_UPDATES` stops even manual `claude update`, so it is for enterprise fixed-version operation.
Do not put either in Harness's project default; an organization that needs them sets them via managed settings or device management.

When a dependency is missing, first check Claude Code's `/plugin` Errors, `/doctor`, and `claude plugin list --json`.
If an unregistered marketplace is the cause, register it with `/plugin marketplace add` or `claude plugin marketplace add` and leave the auto-resolve to the core.

## Maintenance — File Tidying

Periodic maintenance tasks:

| Task | Command |
|--------|---------|
| Delete old logs | `find .claude/logs -mtime +30 -delete` |
| Compress Plans.md | move completed tasks to an archive section |
| Delete old traces | `tail -1000 .claude/state/agent-trace.jsonl > /tmp/trace && mv /tmp/trace .claude/state/agent-trace.jsonl` |

## Related Skills

- `harness-plan` — create the project plan after setup
- `harness-work` — run tasks after setup
- `harness-review` — review the setup configuration

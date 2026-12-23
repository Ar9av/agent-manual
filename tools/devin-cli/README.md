# Devin CLI (Devin for Terminal), plus Devin Desktop (ex-Windsurf)

> Cognition's AI software engineer, available as a terminal CLI.

**Vendor:** Cognition AI | **License:** Proprietary

## Links

- Docs: https://docs.devin.ai/cli
- Extensibility overview: https://docs.devin.ai/cli/extensibility
- Hooks overview: https://docs.devin.ai/cli/extensibility/hooks/overview

---

## Installation

**macOS / Linux / WSL:**
```sh
curl -fsSL https://cli.devin.ai/install.sh | bash
```

**macOS (Homebrew):**
```sh
brew install --cask devin-cli
brew upgrade devin  # for upgrades
```

**Windows (install via PowerShell — the `irm`/`iex` install command requires PowerShell; after install, the CLI itself runs in Git Bash too):**
```powershell
irm https://static.devin.ai/cli/setup.ps1 | iex
```

**Devin Desktop (Enterprise):** Command Palette (Cmd+Shift+P / Ctrl+Shift+P) → Install Devin CLI

> ⚠️ `pip install devin-cli` installs an **unofficial third-party PyPI package** (author: Revanth Pobala) that is not affiliated with Cognition AI. Do not use it as the official Devin CLI.

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.config/devin/config.json` | Global (Unix) | User settings |
| `%APPDATA%\devin\config.json` | Global (Windows) | User settings |
| `.devin/config.json` | Project | Project config, permissions |
| `.devin/mcp_config.json` | Project | Shared MCP servers |
| `.devin/config.local.json` | Project (git-ignored) | Personal overrides |
| `.devin/hooks.v1.json` | Project | Lifecycle hooks (recommended standalone file) |
| `.devin/skills/` | Project | Custom skill definitions |
| `.devin/agents/` | Project | Custom subagent profiles |

Files containing `.local.` are auto-excluded from git.

> Legacy paths (`~/.config/cognition/`, `.cognition/`) are still read with deprecation warnings; migrate to `.devin/`.

**Also reads** (compatibility): `AGENTS.md`, `AGENT.md`, `CLAUDE.md`, `.cursor/rules/*.md`, `.cursorrules`, `.windsurf/rules/*.md`, `.claude/`

## Hooks

10 hook events (official docs, 2026-12-15), with two hook types: **command** (shell script) and **prompt** (LLM evaluation).

### Supported Events

| Event | When | Can Block? |
|-------|------|-----------|
| `PreToolUse` | Before a tool executes | ✅ (exit 2, or exit 0 + `{"decision":"block","reason"}`) |
| `PostToolUse` | After a tool finishes | ❌ (cannot block — post-execution) |
| `PermissionRequest` | When a permission decision is needed | ✅ (`{"decision":"approve"}` approves) |
| `UserPromptSubmit` | When the user submits a message | ❓ (official docs describe only adding context; no blocking behavior documented) |
| `Stop` | When the agent wants to stop | ✅ (`block` keeps it working; docs warn this can loop) |
| `PreCompact` | Before context compaction (CLI only; `context_usage_percent`, `context_tokens`, `context_window_size` on stdin) | ❓ (no blocking behavior documented) |
| `PostCompaction` | After context compaction (summary on stdin) | ❌ (cannot block — post-execution) |
| `SessionStart` | When a session begins (`startup` / `resume`) | ✅ locally: "a `block` decision refuses the session"; ignored in cloud sessions unless it is an org `blocking` hook |
| `SessionTitle` | When the generated title is ready (not in cloud) | ❌ (sets `hookSpecificOutput.sessionTitle`) |
| `SessionEnd` | When a session ends (not in cloud) | ❌ (cannot block — lifecycle event) |

### Configuration Format

Standalone file (`.devin/hooks.v1.json`) — top-level keys are event names:

```json
{
  "PreToolUse": [
    {
      "matcher": "exec",
      "hooks": [
        {
          "type": "command",
          "command": "./scripts/validate.sh",
          "timeout": 10
        }
      ]
    }
  ],
  "PostToolUse": [
    {
      "hooks": [
        { "type": "command", "command": "./scripts/audit.sh" }
      ]
    }
  ]
}
```

When embedded in `.devin/config.json` (project) or `~/.config/devin/config.json` (global), the hooks object nests under a `"hooks"` key.

`timeout` is in **seconds**; the docs give no default. The matcher is a regex on `tool_name`; empty or omitted matches all tools.

**Claude Code hooks are loaded too.** By default (`read_config_from.claude`, on unless disabled in user config) Devin also reads hooks from `.claude/settings.json`, `.claude/settings.local.json`, `~/.claude.json`, `~/.claude/settings.json` and `~/.claude/settings.local.json`. Devin's shell tool is `exec`, not `Bash`; whether a Claude-style `"matcher": "Bash"` is mapped to `exec` is not documented (❓), so a guard imported this way may never fire. Match `exec` explicitly.

### Hook Types

**Command** — runs a shell script; receives JSON on stdin, can output JSON to stdout:
```json
{ "type": "command", "command": "./scripts/validate.sh", "timeout": 10 }
```

**Prompt** — evaluates an LLM prompt instead of running a shell command:
```json
{ "type": "prompt", "prompt": "Check that the command is safe before running it." }
```

### stdin Schema

```json
{
  "hook_event_name": "PreToolUse",
  "session_id": "abc123",
  "prompt_id": "p1",
  "tool_name": "exec",
  "tool_input": { "command": "rm -rf /" }
}
```

`session_id` (stable per session) and `prompt_id` (rotates per user prompt) are included on every event as of the July 2026 stable release; earlier docs showed only `hook_event_name`/`tool_name`/`tool_input`.

### stdout Schema (optional)

```json
{ "decision": "block", "reason": "Destructive command blocked by policy" }
```

Valid `decision` values: `"approve"`, `"block"`. (Docs do not document a `"deny"` value — ❓ if one exists; use `"block"`.) `hookSpecificOutput` (tagged with `hookEventName`) carries `additionalContext` (UserPromptSubmit, SessionStart, PostToolUse), `updatedInput` (PreToolUse) and `sessionTitle` (SessionTitle); a `permissionDecision` inside it is not documented.

### Exit Code Behavior

| Code | Meaning |
|------|---------|
| `0` | Continue — stdout parsed as JSON if present |
| `2` | Block action |
| Other | Error logged; execution continues (fails open) |
| Timeout / unreadable output | Logged as an error; does not block (fails open) |

No fail-closed switch is documented. A crashing or slow guard lets the tool run.

### Environment Variables

`DEVIN_PROJECT_DIR` — automatically set to the project root directory during hook execution.

### Verification

Run `/hooks` slash command inside Devin CLI to list all active hooks and their source config files.

## Configuration Example (`config.json`)

```json
{
  "model": "claude-opus-4",
  "permissions": {
    "allow": ["Exec(git)", "Read(src/**)"],
    "deny": ["Exec(rm)"]
  }
}
```

## Built-in Tools

Names as they appear in hook `tool_name` (lifecycle-hooks reference; the exact set varies by mode, model and integrations):

| Tool | Description |
|------|-------------|
| `exec`, `get_output`, `write_to_process`, `kill_shell` | Shell |
| `read`, `write`, `edit`, `apply_patch`, `notebook_read`, `notebook_edit` | Files |
| `grep`, `glob` | Search |
| `webfetch` | Fetch URLs |
| `ask_user_question`, `todo_write`, `exit_plan_mode` | Interaction and planning |
| `skill`, `run_subagent`, `read_subagent` | Skills and subagents |
| `request_scope` | Permissions |
| `mcp_list_servers`, `mcp_list_tools`, `mcp_call_tool`, `mcp_read_resource`, `mcp__<server>__<tool>` | MCP |

Permission rules use scopes, not tool names: `Read(glob)`, `Write(glob)`, `Exec(prefix)`, `Fetch(pattern)`. Claude-style `Bash(...)` rules are not documented.

## MCP Support

Supports all standard MCP server types, including OAuth and legacy SSE protocol. Servers live in a dedicated file per scope (`devin mcp add -s <scope>`):

| Scope | File |
|---|---|
| `local` (default) | `.devin/mcp_config.local.json` (gitignored) |
| `project` | `.devin/mcp_config.json` |
| `user` | `~/.config/devin/mcp_config.json` (`%APPDATA%\devin\mcp_config.json` on Windows) |

Older builds used `mcpServers` in `.devin/config.json`; those entries migrate on startup.

- MCP tool calls prompt for approval by default. The docs mention no separate approval for connecting a project server.
- Permission matchers: `mcp__server__tool`, `mcp__server__*`, `mcp__*`. Per server, `disabled` skips it and `disabledTools` hides individual tools.
- To block built-ins, deny them by name: `"deny": ["edit", "exec"]`. Deny always wins over allow.

## Headless Use

- `devin -p "<prompt>"` prints the answer and exits. It fails in an untrusted directory unless you pass `--respect-workspace-trust false`.
- Since v3000.12.17, `-p` continues to an answer after denying a call that would need approval.
- `devin acp` reads `WINDSURF_API_KEY`, otherwise the credentials from `devin auth login`. Over SSH, `devin auth login --force-manual-token-flow` lets you paste a token.

## Skills

Markdown files with YAML frontmatter stored in `.devin/skills/<name>/SKILL.md` (subagent profiles use `AGENT.md` at `.devin/agents/<name>/AGENT.md`):

```yaml
---
name: skill-name
description: What this skill does
subagent: true
model: claude-opus-4
allowed-tools:   # ❓ hook payloads use exec/read; whether skills accept these Claude-style names was not re-checked 2026-12-15
  - Bash
  - Read
triggers:
  - user
  - model
---
Skill instructions here.
```

| Location | Scope | Git-tracked |
|----------|-------|-------------|
| `.devin/skills/<name>/` | Project | Yes |
| `~/.config/devin/skills/<name>/` | Global (Unix) | No |
| `%APPDATA%\devin\skills\<name>\` | Global (Windows) | No |

## Subagent Profiles

Custom subagent profiles in `.devin/agents/` with distinct system prompts, tool access, and model selection.

## Devin Desktop and Devin Local (formerly Windsurf)

Windsurf was renamed **Devin Desktop** on 2026-06-02 ([announcement](https://devin.ai/blog/windsurf-is-now-devin-desktop)). The old Windsurf Cascade hooks page now redirects to Devin docs. Two hook surfaces exist, and which one a given install uses is ❓:

- **Cascade hooks** in `hooks.json`, with `pre_*` / `post_*` events; exit 2 blocks a `pre_*` action ([docs](https://docs.devin.ai/desktop/cascade/hooks)).
- **Devin Local** reads a system `hooks.json` and "runs the same architecture as Devin CLI" ([FAQ](https://docs.devin.ai/desktop/devin-desktop-faq)). If so, the contract on this page applies.

Test with a deny-everything hook before relying on either. Checked 2026-12-15.

## Notes

- `hooks.v1.json` format mirrors Claude Code hooks, but tool names differ (`exec`, `read`, `edit`), so Claude matchers such as `Bash` or `Edit` need rewriting (❓ whether Devin maps them).
- `config.local.json` pattern allows personal overrides without committing credentials.
- User-level config at `~/.config/devin/` applies across all projects.
- Background auto-updates on macOS/Linux: new releases download while Devin runs; next invocation picks up the latest version. Homebrew users must upgrade manually via `brew upgrade devin`.
- A **Plugins system (beta)** shipped 2026-06-16: `devin plugins install|list|info|update|remove` installs skill bundles from GitHub/git/local paths; plugins can require, endorse, or forbid other plugins, with enterprise controls to disable plugins org-wide.

## Sources

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| CLI docs (main) | https://docs.devin.ai/cli | 2026-07-23 | [official] |
| Hooks overview (10 events, exit codes, timeouts/unreadable output don't block, seconds timeout, `.claude/` loading, `exec` matcher) | https://docs.devin.ai/cli/extensibility/hooks/overview | 2026-12-15 | [official] |
| Lifecycle hooks (event list, stdin fields, SessionStart/Stop block, PreCompact, SessionTitle, tool names) | https://docs.devin.ai/cli/extensibility/hooks/lifecycle-hooks | 2026-12-15 | [official] |
| Permissions (`Exec`/`Read`/`Write`/`Fetch` scopes, whole-tool deny, MCP matchers) | https://docs.devin.ai/cli/reference/permissions.md | 2026-12-22 | [official] |
| MCP configuration (files per scope, `disabledTools`) | https://docs.devin.ai/cli/extensibility/mcp/configuration.md | 2026-12-22 | [official] |
| Commands (`-p`, `acp`, `auth login`) | https://docs.devin.ai/cli/reference/commands.md | 2026-12-22 | [official] |
| Stable changelog | https://docs.devin.ai/cli/changelog/stable | 2026-12-22 | [official] |
| Unofficial PyPI package (NOT official) | https://pypi.org/project/devin-cli/ | 2026-07-23 | [third-party] |
| Unofficial PyPI source (NOT official) | https://github.com/revanthpobala/devin-cli | 2026-07-23 | [third-party] |

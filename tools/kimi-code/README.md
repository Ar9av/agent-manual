# Kimi Code

> Moonshot AI's CLI agent powered by the Kimi K2 model.

**Vendor:** Moonshot AI | **License:** MIT | **Runtime:** Node.js (optional; binary install available)

## Links

- Docs: https://moonshotai.github.io/kimi-code/en/
- Hooks: https://www.kimi.com/code/docs/en/kimi-code-cli/customization/hooks.html
- Config files: https://www.kimi.com/code/docs/en/kimi-code-cli/configuration/config-files.html
- Agents & Subagents: https://www.kimi.com/code/docs/en/kimi-code-cli/customization/agents.html
- Skills: https://www.kimi.com/code/docs/en/kimi-code-cli/customization/skills.html
- GitHub: https://github.com/MoonshotAI/kimi-code
- Kimi Code intro: https://www.kimi.com/resources/kimi-code-introduction

---

## Installation

**Recommended (no Node.js required):**

```sh
# macOS / Linux
curl -fsSL https://code.kimi.com/kimi-code/install.sh | bash

# Homebrew (macOS / Linux)
brew install kimi-code

# Windows (PowerShell)
irm https://code.kimi.com/kimi-code/install.ps1 | iex
```

**npm (requires Node.js ≥ 22.19.0):**

```sh
npm install -g @moonshot-ai/kimi-code
kimi
```

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.kimi-code/config.toml` | Global | Agent settings, model, hooks (TOML) |
| `~/.kimi-code/tui.toml` | Global | TUI/UI preferences (TOML) |
| `~/.kimi-code/mcp.json` | Global | MCP server declarations (JSON) |
| `.kimi-code/local.toml` | Project | Project-level overrides (machine-specific, e.g. extra workspace dirs; recommended to `.gitignore`) |
| `.kimi-code/mcp.json` | Project | Project-local MCP servers |

Hooks live **only** in user-level `~/.kimi-code/config.toml` (or local plugins). There is no project-level hook file, so `.kimi-code/local.toml` cannot carry hooks.

Config format is TOML. Override the default directory with `KIMI_CODE_HOME`. Use `/reload` inside the CLI to apply config changes without restarting; `/reload-tui` for UI preferences only.

## Hooks

> The official hooks docs carry no Beta notice (re-checked 2026-12-15). Fail-open: "Even if the script errors or times out, the CLI will not interrupt your work." Only `PreToolUse`, `Stop` and `UserPromptSubmit` can block.

### Supported Events (21 total)

| Event | When | Filter field | Can Block? |
|-------|------|-------------|-----------|
| `PreToolUse` | Before tool execution (before permission checks) | Tool name (regex) | ✅ (exit 2 or JSON) |
| `PostToolUse` | After successful tool execution | Tool name | ❌ |
| `PostToolUseFailure` | After tool fails or is blocked | Tool name | ❌ |
| `UserPromptSubmit` | When user sends a message; text appended to context | — | ✅ (blocks model call for turn) |
| `Stop` | Agent turn ends normally | — | ✅ (JSON stdout) |
| `StopFailure` | Turn ends due to error | Error type | ❌ |
| `SessionStart` | Session created or resumed | `startup` or `resume` | ❌ |
| `SessionEnd` | Session closes | `exit` or `archive` | ❌ |
| `PostToolBatch` | After all tool calls in a step finish (5 s wait; `additionalContext` injected before next step) | Comma-joined tool names | ❌ |
| `UserPromptQueued` | A message is queued while a turn is running | ❓ | ❌ |
| `TurnStarted` | A new turn starts | ❓ | ❌ |
| `SessionHeartbeat` | Every 60 s while the session is alive | ❓ | ❌ |
| `TaskStarted` | A background task starts | ❓ | ❌ |
| `SubagentStart` | Subagent initializes | Agent name | ❌ |
| `SubagentStop` | Subagent completes | Agent name | ❌ |
| `PreCompact` | Before context compaction | `manual` or `auto` | ❌ |
| `PostCompact` | After context compaction | `manual` or `auto` | ❌ |
| `Notification` | On notification delivery | Notification type | ❌ |
| `Interrupt` | User interrupts the current turn (Esc) | — | ❌ |
| `PermissionRequest` | Before user approval prompt is shown | Tool name | ❌ |
| `PermissionResult` | After user approval completes | Tool name | ❌ |

### Configuration Format (TOML)

```toml
[[hooks]]
event = "PreToolUse"
matcher = "Bash"
command = "~/.kimi-code/hooks/validate-bash.sh"
timeout = 30

[[hooks]]
event = "PostToolUse"
command = "~/.kimi-code/hooks/post-tool.sh"
```

`timeout` is in seconds, range 1–600, default 30.

### Exit Code Behavior

| Code | Meaning |
|------|---------|
| `0` | Allow; non-empty stdout injected as context to LLM |
| `2` | Block; stderr sent to LLM as correction/feedback |
| Other | Allow; stderr logged only (fail-open) |

For `Stop` blocking, use the same contract as `PreToolUse`: exit 2 with the reason on stderr, or exit 0 with the nested deny shape. A top-level `{"decision": "block"}` is **not read** (source, 2026-12-22; earlier versions of this page recommended it):
```json
{ "hookSpecificOutput": { "permissionDecision": "deny", "permissionDecisionReason": "Tests failed — please fix before stopping." } }
```

### Hook Input (stdin JSON)

```json
{
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": { "command": "npm test" },
  "session_id": "abc123",
  "cwd": "/Users/user/project"
}
```

Documented base fields: `hook_event_name`, `session_id`, `session_title`, `client_type`, `cwd`. ❓ The official page uses `tool_input.command` but does not explicitly name a `tool_name` field.

### Structured Block (alternative to exit 2)

```json
{
  "hookSpecificOutput": {
    "permissionDecision": "deny",
    "permissionDecisionReason": "Command not allowed by policy"
  }
}
```

## Built-in Tools

| Tool | Description |
|------|-------------|
| `Bash` | Execute shell commands |
| `Read` | Read file contents |
| `Write` | Write files |
| `Edit` | Apply edits |
| `Glob` | File pattern matching |
| `Grep` | Search files |
| `FetchURL` | Fetch URLs |
| `WebSearch` | Web search |
| `ReadMediaFile` | Read media/image files |
| `EnterPlanMode` | Enter plan mode |
| `ExitPlanMode` | Exit plan mode |
| `TaskList` / `TaskOutput` / `TaskStop` | Task management |

## MCP Support

MCP server configuration in `.kimi-code/mcp.json` (project) or `~/.kimi-code/mcp.json` (global), manageable conversationally via `/mcp-config`.

## Agents & Subagents

Custom agents defined with specific prompts, model selection, and tool restrictions. Built-in subagents: `coder`, `explore`, `plan`. Subagents run in isolated contexts and are invokable from within an agent session.

## Skills

On-demand expertise modules in `.kimi-code/skills/`.

## Editor Integration (ACP)

Kimi Code CLI speaks the [Agent Client Protocol](https://agentclientprotocol.com/), enabling integration with Zed, JetBrains, and other ACP-compatible editors via `kimi acp`.

## Notes

- Hooks are not marked Beta in the official docs (checked 2026-12-15).
- Config is TOML; there is no documented JSON auto-migration from a prior format.
- Uses same skill format as Claude Code.
- `kimi-cli` repo (MoonshotAI/kimi-cli) is being wound down; canonical repo is MoonshotAI/kimi-code.

## Sources

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Hooks event reference (21 events, user-only hook config, timeout 1–600 s default 30, SessionEnd exit/archive, no Beta notice) | https://www.kimi.com/code/docs/en/kimi-code-cli/customization/hooks.html | 2026-12-31 | [official] |
| Config files | https://www.kimi.com/code/docs/en/kimi-code-cli/configuration/config-files.html | 2026-07-23 | [official] |
| Config files (mirror) | https://moonshotai.github.io/kimi-code/en/configuration/config-files | 2026-07-23 | [official mirror] |
| Getting started / npm install | https://moonshotai.github.io/kimi-code/en/guides/getting-started | 2026-07-23 | [official mirror] |
| Agents & subagents | https://www.kimi.com/code/docs/en/kimi-code-cli/customization/agents.html | 2026-06-26 | [official] |
| Skills | https://www.kimi.com/code/docs/en/kimi-code-cli/customization/skills.html | 2026-06-26 | [official] |
| Kimi Code intro | https://www.kimi.com/resources/kimi-code-introduction | 2026-06-26 | [official] |
| GitHub repo | https://github.com/MoonshotAI/kimi-code | 2026-06-26 | [github] |
| Legacy repo (winding down) | https://github.com/MoonshotAI/kimi-cli | 2026-06-26 | [github] |
| Hook runner (deny parsing, `Stop`) | https://github.com/MoonshotAI/kimi-code | 2026-12-22 | [github] |

# Codex CLI

> OpenAI's lightweight coding agent that runs in your terminal.

**Vendor:** OpenAI | **License:** Apache 2.0 | **Runtime:** Rust

## Links

> **Note:** OpenAI moved the Codex docs off `developers.openai.com/codex` to `learn.chatgpt.com/docs` (permanent 308 redirects) as of mid-2026. Old links below still resolve via redirect.

- Docs: https://developers.openai.com/codex (→ https://learn.chatgpt.com/docs)
- CLI reference: https://developers.openai.com/codex/cli/reference (→ https://learn.chatgpt.com/docs/developer-commands)
- Hooks: https://developers.openai.com/codex/hooks (→ https://learn.chatgpt.com/docs/hooks)
- Skills: https://developers.openai.com/codex/skills (→ https://learn.chatgpt.com/docs/build-skills)
- AGENTS.md guide: https://developers.openai.com/codex/guides/agents-md
- GitHub: https://github.com/openai/codex
- Config schema: https://github.com/openai/codex/blob/main/docs/config.md

---

## Installation

```sh
# Shell script (Mac/Linux)
curl -fsSL https://chatgpt.com/codex/install.sh | sh

# PowerShell (Windows)
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"

# npm
npm install -g @openai/codex

# Homebrew
brew install --cask codex
```

Manual binary downloads for macOS (Apple Silicon, x86_64) and Linux (x86_64, arm64) are available on GitHub Releases.

> Note: `cargo install codex` is **not supported**.

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.codex/config.toml` | Global | User settings, model, hooks |
| `~/.codex/hooks.json` | Global | Hooks (separate from config.toml) |
| `.codex/config.toml` | Project | Project overrides |
| `.codex/hooks.json` | Project | Project hooks |
| `requirements.toml` | Managed | Admin-enforced policies |
| `/etc/codex/hooks.json` (Windows: `%ProgramData%\OpenAI\Codex\hooks.json`) | System | System-wide hooks (managed, trusted by policy) |
| `<plugin>/hooks/hooks.json` | Plugin | Plugin hooks |
| `AGENTS.md` | Project | Natural-language instructions |

If a single config layer has both `hooks.json` and inline `[hooks]` in `config.toml`, Codex loads both and warns. Prefer one representation per layer. Project hooks load only from trusted project layers.

## Hooks

> **Hosted / cloud VMs:** Codex runs a hook only when `~/.codex/config.toml` holds a per-hook trust record (`[hooks.state."<abs hooks.json path>:<event>:0:0"]` with a `trusted_hash`), written by accepting an interactive prompt. Live-verified 2026-09-17 on `codex-cli 0.154.0`: with repo hooks, `[features] hooks = true` and a trusted project, `codex exec` still ran a command the hook would block; only `--dangerously-bypass-hook-trust` made the hook fire. In a hosted VM nobody can accept the prompt, so hooks do not gate Codex there. See [`_shared/cloud-agent-environments.md`](../../_shared/cloud-agent-environments.md).

Hooks are an extensibility framework for injecting scripts into the agentic loop.

### Enabling/Disabling

```toml
[features]
hooks = true   # default; set false to disable all hooks
```

To force disable at admin level:
```toml
# requirements.toml
allow_managed_hooks_only = true
```

> Note: `features.codex_hooks` is a deprecated alias for `features.hooks`.

### Supported Events

| Event | When | Scope |
|-------|------|-------|
| `SessionStart` | Session begins (startup, resume, clear, or compact) | Session |
| `SubagentStart` | A subagent initializes | Turn |
| `UserPromptSubmit` | User submits a prompt | Turn |
| `PreToolUse` | Before a tool executes (Bash, apply_patch, MCP) | Turn |
| `PermissionRequest` | When approval is needed (shell escalation, network access) | Turn |
| `PostToolUse` | After tool output is generated | Turn |
| `PreCompact` | Before conversation compaction | Turn |
| `PostCompact` | After conversation compaction | Turn |
| `SubagentStop` | A subagent finishes | Turn |
| `Stop` | A conversation turn completes | Turn |
| `PreModelRequest` | Before each model request attempt, including retries (diagnostic only; cannot change context or block) | Turn |
| `PostModelRequest` | Reports the outcome of each model request attempt (diagnostic only) | Turn |
| `Interrupt` | User interrupts an active main-thread turn (not run for subagents; matcher ignored; 1 s default timeout, 3 s max) | Turn |
| `SessionEnd` | Main thread ends (not run for subagents; matcher: reason; 1 s default timeout, 3 s max) | Session |

14 events in total per the official hooks page (fetched 2026-12-15).

> Note: `apply_patch` now correctly emits `PreToolUse`/`PostToolUse` hooks — this was fixed in [PR #18391](https://github.com/openai/codex/pull/18391) ('fix(core): emit hooks for apply_patch edits'), which closed [issue #16732](https://github.com/openai/codex/issues/16732). Hook reliability for MCP tool calls may still vary.

### Hook Input

Hooks receive data via **stdin as JSON** (not environment variables). Common fields:

```json
{
  "session_id": "string",
  "transcript_path": "string | null",
  "cwd": "string",
  "hook_event_name": "string",
  "model": "string",
  "turn_id": "string",
  "permission_mode": "default|acceptEdits|plan|dontAsk|bypassPermissions"
}
```

Event-specific fields (e.g. `tool_name`, `tool_input`, `tool_response`) are appended for relevant events.

### Hook Output

Hooks return JSON to stdout. Universal fields (most events):

```json
{
  "continue": true,
  "stopReason": "optional string",
  "systemMessage": "optional string",
  "suppressOutput": false
}
```

Event-specific shapes:
- **PreToolUse** — deny with the **nested** shape below, rewrite with `hookSpecificOutput.permissionDecision: "allow"` + `"updatedInput"` (for Bash and `apply_patch` it must include a string `command`), or inject `hookSpecificOutput.additionalContext`. Plain stdout text is ignored.

  ```json
  {"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"Destructive command blocked by hook."}}
  ```

  The older `{"decision":"block","reason":"..."}` shape is still accepted, and `exit 2` + stderr reason also blocks. `permissionDecision: "ask"`, legacy `decision: "approve"`, `continue: false`, `stopReason` and `suppressOutput` are **parsed but not supported yet**: Codex marks the hook run as failed, reports the error, and **continues the tool call**. There is no `ask` for PreToolUse.
- **PermissionRequest** — return `"decision": {"behavior": "allow"|"deny", "message": "..."}`
- **PostToolUse** — block with `"decision": "block"` (does not undo side effects)
- **Stop / SubagentStop** — `"decision": "block"` prompts continuation
- **SubagentStart** — `"continue": false` is parsed but does NOT actually prevent subagent startup (effectively non-blocking)

> **Live-verified 2026-07-23** on Ubuntu 24.04, codex-cli v0.145.0, with an OpenAI API key (note: `OPENAI_API_KEY` alone is **not** picked up automatically — you must run `printenv OPENAI_API_KEY | codex login --with-api-key` once to persist it to `~/.codex/auth.json`; without it, requests fail with a 401 even though the env var is exported). Confirmed: the real `tool_name` for the shell tool is exactly `"Bash"` (matches this page's matcher examples). A `PreToolUse` hook that denies via **`exit 2` + stderr text** correctly blocks the tool call (`"PreToolUse Blocked"` in the log, command never runs). The test's stdout-JSON deny used the **flat** shape `{"permissionDecision":"deny", ...}`, which is not a documented PreToolUse output, and it did NOT block (the hook fired, the tool ran). That matches the official docs: the documented JSON deny is nested under `hookSpecificOutput` (or legacy `decision: "block"`), shown above. The nested shape was not part of this live test.

Exit code `2` with stderr text also signals blocking/denial for some events.

**Timeouts and failures:** `timeout` is in seconds; the default is 600 for most hooks, and 1 s (max 3) for `SessionEnd` and `Interrupt`. A timeout, crash or malformed output is a hook failure, not a deny: only an explicit deny or exit 2 blocks, so hooks fail open by default. No fail-closed option is documented, but source (`main` and `rust-v0.180.0`, 2026-12-22) accepts `onFailure: "block"` on synchronous hooks for events that can block.

**Windows:** `commandWindows` / `command_windows` overrides `command` on Windows.

### Hook Security Model

- Non-managed command hooks require explicit user review before first execution.
- Trust is persisted keyed by hook hash; changed hooks re-prompt for approval.
- Managed hooks (from MDM / `requirements.toml`) bypass user review.
- Plugin hooks must be trusted individually.
- Use `/hooks` in the CLI to inspect, trust, or disable hooks.
- Use `--dangerously-bypass-hook-trust` for one-off automation.

### Configuration Example (TOML)

```toml
[[hooks.PreToolUse]]
matcher = "^Bash$"

[[hooks.PreToolUse.hooks]]
type = "command"
command = '/usr/bin/python3 "$(git rev-parse --show-toplevel)/.codex/hooks/pre_tool_use.py"'
timeout = 30
statusMessage = "Checking Bash command"

[[hooks.PostToolUse]]
matcher = "^Bash$"

[[hooks.PostToolUse.hooks]]
type = "command"
command = "~/.codex/hooks/log-tool.sh"
```

### Configuration Example (JSON)

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^Bash$",
        "hooks": [
          {
            "type": "command",
            "command": "~/.codex/hooks/pre_tool_use.py",
            "timeout": 30,
            "statusMessage": "Checking Bash command"
          }
        ]
      }
    ]
  }
}
```

### Matcher Patterns

| Event | Filters By | Example values |
|-------|-----------|----------------|
| `PreToolUse`, `PostToolUse`, `PermissionRequest` | Tool name | `Bash`, `apply_patch`, `mcp__filesystem__read_file` |
| `SessionStart` | Start source | `startup`, `resume`, `clear`, `compact` |
| `PreCompact`, `PostCompact` | Trigger type | `manual`, `auto` |
| `SubagentStart`, `SubagentStop` | `agent_type` | |
| `SessionEnd` | Reason | |
| `UserPromptSubmit`, `Stop`, `Interrupt`, `PreModelRequest`, `PostModelRequest` | N/A | Matcher ignored |

Use `"*"`, `""`, or omit `matcher` to match all.

Tool aliases: shell commands and unified exec (`exec_command`) both match as `Bash` (command in `tool_input.command`); `apply_patch` also matches `Edit` and `Write`; `spawn_agent` matches `Agent`.

## Built-in Tools

| Tool | Description |
|------|-------------|
| `shell` (hook-visible name: `Bash`) | Execute shell commands — confirmed live 2026-07-23 that hooks see this tool as `"tool_name": "Bash"`, not `shell` |
| `apply_patch` | Apply code edits (file creation, modification, deletion via unified diff) |

MCP servers provide additional tools to the agent at runtime.

## Subagents

> **Live-verified 2026-07-23:** Codex has a real, working subagent mechanism, internally called **"collab"**. Asking `codex exec` to "Spawn a subagent to create subagent-test.txt..." produced a visible `collab: SpawnAgent` → `collab: SendInput` → `collab: Wait` sequence in the transcript, and the file was created correctly by the spawned agent — this is what the `SubagentStart`/`SubagentStop` hook events (documented above) actually correspond to. This "collab" tool/mechanism is not otherwise documented on this page or (as far as this research went) on the official docs site — treat it as a confirmed-but-undocumented capability, comparable to Claude Code's `Task` tool, Goose's `delegate` tool, or OpenHands' `delegate`/`task` tools.

## MCP Support

- Configure MCP servers in `config.toml` under `[mcp_servers.<id>]` (one table per server, keyed by a unique id — not a single `[mcp]` table)
- Servers provide additional tools to the agent

## Agent Skills

Skills are reusable, on-demand expertise modules. Configure in `config.toml` or place in `.agents/skills/` (❓ `.codex/skills/` was listed here earlier; not settled).

## AGENTS.md

Place `AGENTS.md` at the repo root to give the agent persistent natural-language instructions. Supports sections for tools, style, and constraints.

## GitHub Action

Codex ships a first-party GitHub Action for running automated coding tasks in CI:
https://developers.openai.com/codex/github-action

## Sources

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Hooks reference (re-checked: nested deny, unsupported outputs, 14 events, timeouts, system paths, `commandWindows`, aliases; `developers.openai.com/codex/hooks` redirects here) | https://learn.chatgpt.com/docs/hooks | 2026-12-15 | [official] |
| CLI reference | https://developers.openai.com/codex/cli/reference (redirects to https://learn.chatgpt.com/docs/developer-commands) | 2026-07-23 | [official] |
| CLI features | https://developers.openai.com/codex/cli/features | 2026-06-26 | [official] |
| Config reference | https://developers.openai.com/codex/config-reference (redirects to https://learn.chatgpt.com/docs/config-file/config-reference) | 2026-07-23 | [official] |
| Advanced config | https://developers.openai.com/codex/config-advanced | 2026-06-26 | [official] |
| Config file schema | https://github.com/openai/codex/blob/main/docs/config.md | 2026-07-23 | [github] |
| AGENTS.md guide | https://developers.openai.com/codex/guides/agents-md | 2026-06-26 | [official] |
| Skills | https://developers.openai.com/codex/skills (redirects to https://learn.chatgpt.com/docs/build-skills) | 2026-07-23 | [official] |
| GitHub Action | https://developers.openai.com/codex/github-action (redirects to https://learn.chatgpt.com/docs/github-action) | 2026-07-23 | [official] |
| Main docs | https://developers.openai.com/codex (redirects to https://learn.chatgpt.com/docs) | 2026-07-23 | [official] |
| GitHub repo | https://github.com/openai/codex | 2026-07-23 | [github] |
| Issue: hooks not firing for `apply_patch` / MCP (closed; fixed in PR `#18391`) | https://github.com/openai/codex/issues/16732 | 2026-06-26 | [github] |

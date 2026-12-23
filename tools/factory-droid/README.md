# Factory Droid

> AI coding agent CLI from Factory.ai with deterministic hook controls.

**Vendor:** Factory.ai | **License:** Proprietary

## Links

- Docs: https://docs.factory.ai (308 → docs.factory.com)
- Hooks reference (guide + reference merged): https://docs.factory.com/harness/hooks
- CLI reference: https://docs.factory.ai/reference/cli-reference
- Custom Droids (subagents): https://docs.factory.ai/cli/configuration/custom-droids
- Plugins: https://docs.factory.ai/cli/configuration/plugins
- Building plugins: https://docs.factory.ai/guides/building/building-plugins
- Quickstart: https://docs.factory.ai/cli/getting-started/quickstart
- MCP configuration: https://docs.factory.ai/cli/configuration/mcp

---

## Installation

Primary method (macOS/Linux):

```sh
curl -fsSL https://app.factory.ai/cli | sh
```

Alternative methods:

```sh
# npm
npm install -g droid

# Homebrew
brew install --cask droid

# Windows (PowerShell)
irm https://app.factory.ai/cli/windows | iex
```

Then launch from your project directory:

```sh
droid
```

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.factory/hooks.json` | Global | User-scoped hook definitions |
| `~/.factory/settings.json` | Global | User settings |
| `.factory/hooks.json` | Project | Project-scoped hook definitions |
| `.factory/settings.json` | Project | Project settings |
| `settings.local.json` (any level dir) | Local | Highest-precedence hooks within its directory |
| — (Enterprise Controls) | Organization | Org-level managed hook policy |
| `$FACTORY_PROJECT_DIR` | Env var | Project root reference |

## Hooks

Hooks provide deterministic control over Droid's behavior — actions that always happen rather than relying on AI choices.

### Supported Events

| Event | When | Can Block? |
|-------|------|-----------|
| `SessionStart` | Session starts or resumes | ❌ |
| `SessionEnd` | Session ends | ❌ |
| `PreToolUse` | Before tool call | ✅ |
| `PostToolUse` | After tool call completes | ❌ (tool already ran; `decision` sends feedback only) |
| `UserPromptSubmit` | User submits a prompt, before processing | ✅ |
| `Notification` | Droid sends a notification | ❌ |
| `Stop` | Droid finishes responding | ✅ (via JSON `decision`) |
| `SubagentStop` | Sub-droid task completes | ✅ (via JSON `decision`) |
| `PreCompact` | Before context compaction | ❌ |

`PreToolUse` and `PostToolUse` support a `matcher` field (tool name string or regex pattern, e.g. `"Create|Edit|ApplyPatch"`).

### Configuration Example

**Levels** (highest first): Org (Enterprise Controls managed settings + org-enabled plugins) > Runtime (`--settings`) > Folder (`.factory/` dirs below the git root) > Project (`.factory/` at the git root) > User (`~/.factory/`).

**Files within one directory** (highest first): `settings.local.json` (under `hooks`) > `hooks.json` (or legacy `hooks/hooks.json`, keyed directly by event name) > `settings.json` (under `hooks`). They merge **per event**: an event defined in `hooks.json` replaces the same event in that directory's `settings.json`; it is not a whole-file fallback. Plugins supply `hooks/hooks.json`.

Example `hooks.json`:

```json
{
  "PreToolUse": [
    {
      "matcher": "Execute",
      "hooks": [
        { "type": "command", "command": "$FACTORY_PROJECT_DIR/hooks/validate.sh" }
      ]
    }
  ],
  "PostToolUse": [
    {
      "hooks": [
        { "type": "command", "command": "/usr/local/bin/audit-log.sh" }
      ]
    }
  ]
}
```

### Hook Input (stdin JSON)

All hook events receive:

```json
{
  "hook_event_name": "PreToolUse",
  "session_id": "...",
  "cwd": "/Users/user/project",
  "transcript_path": "/path/to/transcript.json",
  "permission_mode": "auto-medium"
}
```

Event-specific additional fields:

| Event | Extra fields |
|-------|-------------|
| `PreToolUse` | `tool_name`, `tool_input` |
| `PostToolUse` | `tool_name`, `tool_input`, `tool_response` |
| `UserPromptSubmit` | `prompt` |
| `Stop` / `SubagentStop` | `stop_hook_active`, `tool_execution_count`, `elapsed_time` (ms); `SubagentStop` adds `calling_session_id` |

`permission_mode` values: `"off"`, `"spec"`, `"auto-low"`, `"auto-medium"`, `"auto-high"`.

The shell tool is `Execute`. A `Bash` matcher works as an alias (likewise `Agent`→`Task`), but hook input always reports the Droid tool name, so a script that checks `tool_name == "Bash"` never matches.

### Blocking Mechanisms

Hooks can block by either exit code or structured JSON output on stdout.

#### Exit Code Behavior

| Code | Meaning |
|------|---------|
| `0` | Continue; stdout shown in transcript (UserPromptSubmit/SessionStart inject stdout as context) |
| `2` | Block — stderr fed back to Droid. PreToolUse blocks the tool call; UserPromptSubmit blocks prompt; Stop/SubagentStop block stoppage |
| Other | Non-blocking error; stderr shown to user, execution continues |

Failures fail **open** by default: a non-2 exit, a timeout, or invalid JSON is a non-blocking error. Set `"onFailure": "block"` on a hook to make failures and timeouts block on `PreToolUse`, `PostToolUse`, `UserPromptSubmit` and `PreCompact`.

#### JSON Output (advanced)

Return structured JSON on stdout for fine-grained control:

```json
{
  "continue": false,
  "stopReason": "Blocked by policy",
  "suppressOutput": false,
  "systemMessage": "Warning shown to user"
}
```

Event-specific JSON fields:

| Event | JSON field | Values / Notes |
|-------|-----------|----------------|
| `PreToolUse` | `hookSpecificOutput.permissionDecision` | `"allow"` / `"deny"` / `"ask"` (ask: call not auto-allowed, normal permissions apply; one hook's ask overrides another's allow). Nested inside hookSpecificOutput with `hookEventName: "PreToolUse"`; a flat top-level `permissionDecision` is **not** a documented output |
| `PreToolUse` | `hookSpecificOutput.permissionDecisionReason` | Shown to user alongside the permission decision |
| `PreToolUse` | `hookSpecificOutput.updatedInput` | Merges the named params into the tool input |
| `PreToolUse` | `decision` (legacy, top-level) | `"approve"` = allow, `"block"` = deny; still read, `permissionDecision` wins if both set |
| `PostToolUse` | `decision` | `"block"` to send feedback (tool already ran) |
| `PostToolUse` | `hookSpecificOutput.additionalContext` | Extra context for Droid (nested inside hookSpecificOutput) |
| `UserPromptSubmit` | `decision` | `"block"` to block |
| `UserPromptSubmit` | `hookSpecificOutput.additionalContext` | Inject context when prompt is not blocked |
| `SessionStart` | `hookSpecificOutput.additionalContext` | Inject context into session |

`additionalContext` reaches the model for PostToolUse, UserPromptSubmit and SessionStart, not PreToolUse. Deny example:

```json
{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"Blocked by policy"}}
```
| `Stop` / `SubagentStop` | `decision` | `"block"` to block |

### Path Best Practices

- Use `$FACTORY_PROJECT_DIR/path/to/script.sh` for project-relative scripts.
- Use absolute paths (`/usr/local/bin/script.sh`, `~/.factory/hooks/script.sh`) for global scripts.
- Never use relative paths — Droid's working directory can change during execution.
- Default hook execution timeout: 60 seconds (configurable per hook, whole seconds 1–2147483).

### Trust and Windows

- The TUI asks for folder trust and runs no hooks until the folder is trusted. `droid exec` does **not** ask for folder trust and runs project hooks. Changed hooks run without an approval step.
- Org settings support `allowManagedHooksOnly` and `hooks.hooksDisabled`.
- On Windows, `cmd.exe` runs user, project and org hooks: use `%VAR%`, and `.sh` scripts won't run. Plugin hooks use Git Bash.

## Common Hook Use Cases

- **Notifications**: Custom notification on task completion
- **Auto-formatting**: Run Prettier/Black after file edits
- **Logging**: Audit trail of executed commands
- **Feedback**: Enforce code conventions
- **Permissions**: Block production file modifications

## Built-in Tools

| Tool | Description |
|------|-------------|
| `Execute` | Execute shell commands |
| `Read` | Read file contents |
| `Create` | Write/create files |
| `Edit` | Apply edits to files |
| `ApplyPatch` | Apply patch diffs |
| `LS` | List directory contents |
| `Glob` | File pattern matching |
| `Grep` | Search files |
| `WebSearch` | Search the web |
| `FetchUrl` | Fetch a URL |

## MCP Support

MCP servers are configured in dedicated `mcp.json` files (an `mcpServers` object) — **not** `settings.json`: `~/.factory/mcp.json` (user scope) or `.factory/mcp.json` (project scope, also honored from any ancestor directory). Add servers via `droid mcp add <name> <url> --type <http|sse|stdio>` (goes to user config) or interactively via `/mcp`, which also browses a 40+ server registry.

## Custom Droids (Subagents)

Define specialized sub-agents as Markdown files with custom system prompts, tool access, and hooks. Two scopes: project (`<repo>/.factory/droids/`, shared via git) and personal (`~/.factory/droids/`, follows you across workspaces). They're exposed as `subagent_type` targets for the Task tool. Manage via `/droids` in the CLI.

## Plugins

Plugins extend Droid with new tools, hooks, and integrations.

- **User scope**: plugins install to `~/.factory/` (available across all projects)
- **Project scope**: plugins install to `<project>/.factory/` (shared via git)

Install via CLI:

```sh
droid plugin install <plugin@marketplace> [--scope user|project]
```

Or manage interactively with `/plugins`. Plugin manifests live at `.factory-plugin/plugin.json`; hook scripts at `hooks/hooks.json` within the plugin root. Use `${DROID_PLUGIN_ROOT}` to reference plugin files.

## Sources

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Quickstart / Installation | https://docs.factory.ai/cli/getting-started/quickstart | 2026-07-23 | [official] — install commands unchanged |
| Hooks reference (old hooks-guide + hooks-reference URLs 308 here) | https://docs.factory.com/harness/hooks | 2026-12-15 | [official] — nested hookSpecificOutput deny/updatedInput/additionalContext, legacy decision, onFailure, invalid-JSON fail-open, level + per-directory file precedence, trust, Windows cmd.exe, Execute alias |
| CLI reference | https://docs.factory.ai/reference/cli-reference | 2026-07-23 | [official] — `droid mcp add`/`plugin` commands unchanged |
| MCP configuration | https://docs.factory.ai/cli/configuration/mcp | 2026-07-23 | [official] — MCP lives in dedicated `mcp.json`, not `settings.json` (README corrected) |
| Custom droids (subagents) | https://docs.factory.ai/cli/configuration/custom-droids | 2026-07-23 | [official] — added personal scope `~/.factory/droids/` |
| Plugins | https://docs.factory.ai/cli/configuration/plugins | 2026-07-23 | [official] — scopes/manifest path unchanged |
| Building plugins | https://docs.factory.ai/guides/building/building-plugins | 2026-06-13 | [official] |
| Logging and analytics (hooks) | https://docs.factory.ai/guides/hooks/logging-analytics | 2026-07-23 | [official] — unchanged |

# Qoder CLI

> Alibaba's Qoder terminal coding agent (`qoder`), with a 29-event, Claude-Code-shaped hook system that adds HTTP, prompt and agent hook types.

**Vendor:** Qoder (Alibaba; Alibaba Cloud's documentation center hosts the "Qoder CN CLI" docs under Lingma) | **License:** ❓ npm `package.json` has no `license` field; the npm package ships an Apache-2.0 `LICENSE` file | **Runtime:** Native binary via install script (recommended); legacy npm install needs Node.js ≥ 20

**Status:** v1.1.113 on npm (published 2026-12-15). `@qoder-ai/qodercli`: ~25k downloads in the week 2026-12-08 to 12-14 (npm downloads API). npm is the legacy install path ("not recommended for new installs"), so this undercounts.

## Links

- Docs: https://docs.qoder.com/en/cli/quick-start
- Hooks: https://docs.qoder.com/en/cli/hooks
- Hooks reference: https://docs.qoder.com/en/cli/hooks-reference
- Settings: https://docs.qoder.com/en/cli/settings
- Alibaba Cloud docs (Qoder CN CLI): https://www.alibabacloud.com/help/en/lingma/what-is-qoder-cli-cn
- GitHub: ❓ (no public repo found)
- Changelog: ❓ (not located)

---

## Installation

```sh
# macOS / Linux
curl -fsSL https://qoder.com/install | bash
# Windows PowerShell
irm https://qoder.com/install.ps1 | iex
# Legacy npm (Node.js >= 20)
npm install -g @qoder-ai/qodercli
```

Command: `qoder` (npm also installs `qodercli`). macOS, Linux and Windows on arm64/amd64; Windows arm64 is not supported. `qoder update` upgrades.

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.qoder/settings.json` | Global | User settings, hooks, `mcpServers`, permissions |
| `.qoder/settings.json` | Project | Shared project settings (committed) |
| `.qoder/settings.local.json` | Project (local) | Personal overrides |
| `.mcp.json` | Project | Project MCP servers |
| `--settings <file\|json>` | Invocation | Highest-precedence settings |

Precedence, lowest to highest: defaults → user → project → local → `--settings`. Objects deep-merge, scalars are overwritten, some arrays (disable/exclude lists) union. `QODER_CONFIG_DIR` relocates `~/.qoder`. Project and local settings apply only when the folder is trusted (`security.folderTrust.enabled`, default `true`). ❓ No managed/enterprise settings file is documented.

## Instruction File

`AGENTS.md` (`/init` generates it). ❓ Lookup chain and `CLAUDE.md` support not documented on the pages fetched.

## Hooks

`hooks` key in `settings.json`, PascalCase events, `matcher` + `hooks[]` groups (optional `sequential`, `async`). Four hook types: `command`, `http` (POST of the event JSON), `prompt` (single model call returning `ok` and optional `reason`), `agent` (subagent validator, `maxTurns` default 50). Every type takes `timeout`, `if` (`ToolName(arg_pattern)`, e.g. `Bash(git *)`) and `statusMessage`. Fails open on script errors.

### Supported Events

29 events ("the 29 events listed in the CLI settings schema").

| Event | When | Can Block? | How |
|-------|------|-----------|-----|
| `PreToolUse` | Before a tool runs | ✅ | exit 2 + stderr, or `permissionDecision: "deny"` (`ask` also supported) |
| `PostToolUse` | After a successful tool call | ❌ | Feedback only |
| `PostToolUseFailure` | After a tool fails | ❓ | |
| `PermissionRequest` | Tool requests permission | ✅ | `behavior: "deny"` |
| `PermissionDenied` | After an automatic permission denial | ❌ | Retry suggestion only |
| `UserPromptSubmit` | Prompt submitted, before processing | ✅ | exit 2 rejects and skips the model call |
| `Stop` / `SubagentStop` | Agent / subagent ends its response | ✅ | exit 2 keeps it working |
| `StopFailure` | Stop due to error | ❌ | |
| `PreCompact` | Before compaction | ✅ | exit 2 cancels |
| `TaskCreated` / `TaskCompleted` | Task created / about to be marked completed | ✅ | Rejection rolls back / keeps prior state |
| `TeammateIdle` | Teammate about to idle (`QODER_AGENT_TEAMS=1`) | ✅ | Rejection keeps it working |
| `ConfigChange` | Config file changes mid-session | ✅ | Partial: can prevent reload of project settings, skills, agents |
| `Elicitation` / `ElicitationResult` | MCP server asks for input / before reply | ✅ | Rejection sends `decline` |
| `WorktreeCreate` | Worktree creation | ✅ | Creation fails without a usable path |
| `SessionStart`, `SessionEnd`, `QueryEnd`, `SubagentStart`, `PostCompact`, `PreModelSwitch`, `PostModelSwitch`, `Notification`, `InstructionsLoaded`, `CwdChanged`, `FileChanged`, `WorktreeRemove` | Lifecycle / observation | ❌ or ❓ | `SessionEnd`, `PreModelSwitch`, `PostModelSwitch`, `InstructionsLoaded`, `FileChanged` are documented as not blockable; others not stated |

### Hook Input (stdin JSON)

```json
{
  "hook_event_name": "PreToolUse",
  "session_id": "…",
  "transcript_path": "…",
  "cwd": "/path/to/project",
  "workspace_dirs": ["…"],
  "model": "…",
  "permission_mode": "…",
  "agent_type": "…",
  "tool_name": "Bash",
  "tool_input": { "command": "…" }
}
```

Field paths: `tool_name`, `tool_input` (`tool_input.command` for `Bash`, `tool_input.file_path` for `Write`); `tool_response` on post events.

### Deny (exact shape)

Family: **nested `hookSpecificOutput.permissionDecision`**.

```json
{ "hookSpecificOutput": { "hookEventName": "PreToolUse", "permissionDecision": "deny", "permissionDecisionReason": "Command text contains rm -rf. Call blocked." } }
```

The docs say to set `hookEventName` to the current event name; the bundle (1.1.107) requires it. Top-level `"decision": "block"` with `reason` is documented "for events that support rejection", but on `PreToolUse` the bundle reads only `deny`, not `block`. When `PreToolUse` hooks disagree: `deny` > `ask` > `allow`. `updatedInput` can rewrite arguments.

### "No opinion" output

Exit 0 with empty stdout ("The check completed"). HTTP hooks: `2xx` with an empty body "raises no objection". ❓ Whether `permissionDecision: "allow"` skips the user's permission prompt is not stated.

### Exit codes and failure modes

| Case | What happens (blocks / runs / errors) |
|------|---------------------------------------|
| exit `0` | Check completed; JSON on stdout is read |
| exit `2` | Rejection; reason from stderr. Blocks on blockable events |
| other non-zero exit | "Treated as a script error. Operations usually continue" (**call runs**) |
| crash / missing binary | ❓ not documented |
| timeout (`timeout`, **seconds**; command and http default `600`, prompt `30`, agent `60`) | ❓ behaviour not documented |
| invalid JSON on stdout | ❓ not documented ("Send diagnostic logs to stderr to keep stdout valid JSON") |
| native fail-closed switch | None documented. HTTP error statuses are recorded "and the tool call may still proceed" |

### Trust and loading

- **Paths and precedence:** `~/.qoder/settings.json`, `.qoder/settings.json`, `.qoder/settings.local.json`, `--settings`, and enabled plugins' `hooks/hooks.json`. "Hooks from multiple settings files can run in the same session." Synchronous hooks run in parallel unless `sequential: true`. Off switches: `disableAllHooks`, `hooksConfig.enabled: false`; `hooksConfig.headlessFastMode` affects non-interactive runs (❓ semantics). `allowedHttpHookUrls` restricts HTTP hook URLs.
- **Trust gate:** folder trust. "In an interactive session, trust the current project before running hooks"; project and local settings are ignored in untrusted folders. ❓ Non-interactive trust behaviour not stated.
- **Other agents' hook files:** ❓ not documented; the docs name only `.qoder/` paths and `${QODER_PROJECT_DIR}`. The project MCP file is `.mcp.json`, the same filename Claude Code reads.
- **Shell tool name:** `Bash` (command hooks choose `shell`: `bash` or `powershell`). Matcher: regex on the tool name **and its aliases**, partial match unless anchored (`^Bash$`); omit or `*` for all. ❓ Case sensitivity not stated.

### Example Config

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^Bash$",
        "hooks": [{ "type": "command", "command": "~/.qoder/hooks/block-rm.sh", "timeout": 10 }]
      }
    ]
  }
}
```

## Built-in Tools

| Tool | Description |
|------|-------------|
| `Bash` | Run shell commands |
| `Read` | Read files |
| `Write` | Create files |
| `Edit` | Modify files |
| `Glob` | Find files |
| `Grep` | Search content |
| `NotebookEdit` | Edit notebooks |

❓ No full official list; `/tools` in the TUI lists what a session has.

## MCP Support

`qoder mcp add <name> -- <command>` (scope `-s`: user `~/.qoder/settings.json`, local `.qoder/settings.local.json`, project `.mcp.json`). Transports (`-t`): `stdio`, `sse`, `http`, `ws`. Settings key `mcpServers`, plus `mcp.allowed` / `mcp.excluded`.

❓ The `mcpServers` entry schema is not printed on the pages fetched; use `qoder mcp add` rather than hand-writing entries.

## Tool Substitution

- **Server trust:** ❓ the MCP page documents no approval step for project `.mcp.json` servers.
- **Native tool disablement:** ❓ not documented on the pages fetched.
- **MCP tool naming + permissioning:** `mcp__<server>__<tool>`; pre-allow with `"permissions": { "allow": ["mcp__context7__*"] }`.
- **Headless behaviour:** ❓ not documented (including `ask` from a hook in print mode).

## Skills / Commands

- Skills location: `~/.qoder/skills/<name>/SKILL.md` (user) and `.qoder/skills/<name>/SKILL.md` (project); on a name clash, user-level wins. Plugin and enterprise-managed skills also exist. No `.claude/` or `.agents/` path is documented.
- Format: `SKILL.md` with YAML frontmatter; required `name` (lowercase, digits, hyphens, ≤ 64 chars) and `description` (≤ 1024 chars). Invoke with `/skill-name`; `/skills reload` refreshes; `skillOverrides` sets `on` / `name-only` / `user-invocable-only` / `off`.

## Agent / Subagent Configuration

Markdown + YAML frontmatter in `~/.qoder/agents/*.md` (user) or `.qoder/agents/*.md` (project, needs folder trust); plugins and a one-off `--agents` JSON flag add more. Priority, lowest to highest: built-in, user, project, plugin, flag. Required `name` and `description`; others include `tools`, `disallowedTools`, `permissionMode`, `model`, `maxTurns`, `mcpServers`, `skills`, `hooks`. Built-ins: `general-purpose` (default), `Explore`, `Plan`. Frontmatter `hooks` are scoped to that subagent session (`Stop` is remapped to `SubagentStop`), and are removed from plugin-provided subagents. Agent teams are gated by `QODER_AGENT_TEAMS=1`.

## Notes

- Matchers also match tool **aliases**, so an unanchored `Bash` matcher may fire on more than one tool.
- HTTP hooks fail open on error statuses; use a command hook for a gate that must hold.

## Sources (Official)

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Hooks guide (events, deny shape, exit codes, http, trust) | https://docs.qoder.com/en/cli/hooks | 2026-12-15 | [official] |
| Hooks reference (29 events, timeouts in seconds, matcher aliases, `disableAllHooks`) | https://docs.qoder.com/en/cli/hooks-reference | 2026-12-15 | [official] |
| Settings (paths, precedence, folder trust, `mcpServers`) | https://docs.qoder.com/en/cli/settings | 2026-12-15 | [official] |
| Installation | https://docs.qoder.com/en/cli/installation | 2026-12-15 | [official] |
| Quick start (`AGENTS.md`, sidebar) | https://docs.qoder.com/en/cli/quick-start | 2026-12-15 | [official] |
| MCP servers | https://docs.qoder.com/en/cli/mcp-servers | 2026-12-15 | [official] |
| Tools | https://docs.qoder.com/en/cli/tools | 2026-12-15 | [official] |
| Skills | https://docs.qoder.com/en/cli/Skills | 2026-12-15 | [official] |
| Subagents (paths, frontmatter, scoped hooks) | https://docs.qoder.com/en/cli/subagent | 2026-12-15 | [official] |
| Vendor (Alibaba Cloud docs page for Qoder CN CLI; body names no owner, title and host do) | https://www.alibabacloud.com/help/en/lingma/what-is-qoder-cli-cn | 2026-12-15 | [official] |
| npm metadata (v1.1.113, Node ≥ 20.9.0 engine, bins) | https://registry.npmjs.org/@qoder-ai/qodercli | 2026-12-15 | [official] |
| npm package `LICENSE` | https://unpkg.com/@qoder-ai/qodercli@1.1.113/LICENSE | 2026-12-15 | [official] |
| npm weekly downloads | https://api.npmjs.org/downloads/point/last-week/@qoder-ai/qodercli | 2026-12-15 | [community] |

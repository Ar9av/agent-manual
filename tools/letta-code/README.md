# Letta Code

> Letta's stateful agent harness and CLI (`letta`): agents keep memory (MemFS), skills and identity across sessions, with deprecated Claude-style hooks and newer in-process "mods".

**Vendor:** Letta | **License:** Apache-2.0 | **Runtime:** Node.js 22.19+ (npm); uv/pipx installs bundle Node.js

**Status:** v0.34.101 on npm (published 2026-12-15). `@letta-ai/letta-code`: ~54k downloads in the week 2026-12-08 to 12-14 (npm downloads API). GitHub `letta-ai/letta-code`: ~4.0k stars (2026-12-15). **Hooks are deprecated**: "Harness Hooks are deprecated and may be removed in a future release." The replacement is Mods.

## Links

- Docs: https://docs.letta.com/
- Hooks (deprecated): https://docs.letta.com/reference/deprecated/hooks (old URL `/letta-code/hooks` 308-redirects here)
- Mods: https://docs.letta.com/configuration/mods
- Permissions: https://docs.letta.com/configuration/permissions
- GitHub: https://github.com/letta-ai/letta-code
- Changelog: https://docs.letta.com/reference/changelog

---

## Installation

```sh
npm install -g @letta-ai/letta-code
# or (Node.js bundled)
uv tool install letta
pipx install letta
```

Command: `letta` (interactive), `letta -p "…"` (headless). No account needed; `/connect` adds model providers, `/login` syncs agents to Letta Cloud.

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.letta/settings.json` | Global | User settings, permissions, hooks |
| `.letta/settings.json` | Project | Shareable project settings |
| `.letta/settings.local.json` | Project (local) | Personal, not committed |
| `.letta/.lettaignore` | Project | File-search exclusions |
| `~/.letta/mods/`, `$MEMORY_DIR/mods/` | Global / Agent | Mods (JS/TS) |

❓ Precedence between the settings files is not defined for settings in general. For hooks, all three are merged and local hooks run first.

## Instruction File

❓ None documented. Agent instructions live in the agent's memory (MemFS), managed with `/init`, `/memory` and `/doctor`. The pages fetched do not mention `AGENTS.md` or `CLAUDE.md`.

## Hooks

Deprecated harness hooks: Claude-style JSON in `settings.json`, 11 events, `command` and `prompt` (LLM) hook types. **Exit 2 + stderr is the only documented deny channel**; no JSON deny shape is documented. The stdin payload uses `event_type` / `working_directory`, not Claude's `hook_event_name` / `cwd`.

The successor, **Mods**, are JS/TS modules loaded in-process from `~/.letta/mods/` or `$MEMORY_DIR/mods/` (no project-local mods). They can register `tool_start` (modify args, or return a synthetic result to skip the tool), `tool_end` (rewrite/redact results) and allow/ask/deny permission policies evaluated before a tool runs. A mod that throws is "skipped and its error recorded to diagnostics", so mods fail open. `letta --no-mods` or `LETTA_DISABLE_MODS=1` turns them off. ❓ Exact mod API signatures and the deny return shape are not on the Mods page.

### Supported Events

| Event | When | Can Block? | How |
|-------|------|-----------|-----|
| `PreToolUse` | Before tool execution | ✅ | exit 2 + stderr |
| `PostToolUse` | After a tool succeeds | ❌ | exit 0 + `additionalContext` JSON adds context |
| `PostToolUseFailure` | After a tool fails | ❌ | |
| `PermissionRequest` | Permission dialog appears | ✅ | exit 2 (❓ JSON allow/deny not documented) |
| `UserPromptSubmit` | Prompt submitted | ✅ | exit 2 |
| `Notification` | Notification sent | ❌ | |
| `Stop` | Agent finishes responding | ✅ | exit 2 |
| `SubagentStop` | Subagent task completes | ✅ | exit 2 |
| `PreCompact` | Before compaction | ❌ | |
| `SessionStart` | Session begins or resumes | ❌ | |
| `SessionEnd` | Session ends | ❌ | |

### Hook Input (stdin JSON)

```json
{
  "event_type": "PreToolUse",
  "working_directory": "/path/to/project",
  "tool_name": "Bash",
  "tool_input": { "command": "npm test" }
}
```

Field paths: `event_type`, `working_directory`, `tool_name`, `tool_input`. Session events add agent and conversation IDs. ❓ No `session_id` / `hook_event_name` keys are documented.

### Deny (exact shape)

Family: **none (exit code only)**. No JSON deny is documented; `decision`, `permissionDecision` and `hookSpecificOutput.permissionDecision` are not listed as honoured.

```bash
echo "Blocked: rm -rf commands must be run manually." >&2
exit 2
```

### "No opinion" output

Exit 0, nothing on stdout. Non-JSON stdout is ignored. ❓ No explicit `allow` output is documented.

### Exit codes and failure modes

| Case | What happens (blocks / runs / errors) |
|------|---------------------------------------|
| exit `0` | Action proceeds |
| exit `2` | Blocks; stderr shown to the agent |
| other non-zero exit | Runs. Docs, exit `1`: "Non-blocking error - logged, action continues"; other codes do the same in source |
| crash / missing binary | Runs (source, 2026-12-22) |
| timeout (`timeout`, **milliseconds**; command default 60 s, prompt default 30000 ms) | Runs: fails open (source, 2026-12-22) |
| invalid JSON on stdout | ❓ (non-JSON stdout is ignored on `PostToolUse`) |
| native fail-closed switch | None documented |

### Trust and loading

- **Paths and precedence:** `.letta/settings.local.json` → `.letta/settings.json` → `~/.letta/settings.json`, "in priority order"; hooks from all are merged, "with local hooks running first". `/hooks` manages them.
- **Trust gate:** project and local hooks load only in trusted workspaces (source, 2026-12-22; not in the docs). A repo's `.letta/settings.json` with `hooks.disabled: true` can switch off user hooks (Prismor survey). Mods are declared "fully trusted code"; project-local mods are not supported.
- **Other agents' hook files:** ❓ not documented. The settings page does not mention `.claude/`.
- **Shell tool name:** `Bash`. Matchers: `"Bash"` (exact name), `"Edit|Write"` (regex alternation), `"Notebook.*"`, `"*"` or `""` (all). Only tool events take a matcher. ❓ Case sensitivity and anchoring not stated.

### Example Config

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "./hooks/validate-bash.sh", "timeout": 5000 }]
      }
    ]
  }
}
```

`timeout` is in milliseconds here, unlike Claude Code's seconds.

## Built-in Tools

| Tool | Description |
|------|-------------|
| `Bash` | Run shell commands |
| `Read` | Read files |
| `Glob` | Find files |
| `Grep` | Search content |

❓ The permissions page names only these four; edit, skill and subagent tools are referred to by category.

## MCP Support

`/mcp` slash command: "Manage MCP servers". ❓ The CLI's MCP config file and format are not documented on the pages fetched. (The Agent SDK supports stdio, HTTP and SSE MCP servers; Letta also offers a hosted MCP server for other agents.)

## Tool Substitution

- **Server trust:** ❓ not documented for the CLI.
- **Native tool disablement:** `--tools "Read,Glob,Grep"` attaches only those tools (removes the rest from context); `--tools ""` attaches none. `--allowedTools` / `--disallowedTools` gate without removing.
- **MCP tool naming + permissioning:** ❓ not documented. Rules use `ToolName` or `ToolName(pattern)` in `permissions.allow` / `permissions.deny`.
- **Headless behaviour:** `letta -p` takes `--permission-mode` / `--yolo`. In bidirectional stream-JSON mode, permission requests are emitted as `control_request` (`subtype: "can_use_tool"`). ❓ What plain `-p` does when approval is needed is not stated. Note the interactive CLI's **default mode is `unrestricted`** ("auto-allow tool calls unless blocked by explicit deny rules or safety guards").

## Skills / Commands

- Skills location: `.agents/skills/` (project), `~/.letta/skills/` (computer), plus agent-scoped skills in MemFS and bundled skills. `letta skills install <github-url|slug>`.
- Format: folder with `SKILL.md` plus scripts and assets.

## Agent / Subagent Configuration

Custom subagents: Markdown with YAML frontmatter in `.letta/agents/` (project) or `~/.letta/agents/` (global); project overrides global, and custom overrides a built-in of the same name. Built-in preset selectable via `subagent_type`: `recall`; the harness itself launches `init` and `reflection`.

## Notes

- A nested `hookSpecificOutput` **deny** with exit 0 does nothing here: use exit 2 + stderr. `updatedInput` and `additionalContext` JSON are honoured (source, 2026-12-22).
- Calls targeting another agent's memory directory are denied even in `unrestricted` mode (memory guard).
- Letta Code can also run as `letta server`, over ACP, and on Slack/Telegram/other channels; hooks/mods coverage there is ❓ (Desktop listeners support tool/turn events and permission rules, not lifecycle events).

## Sources (Official)

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Hooks (deprecated; events, payload, exit codes, ms timeout, matchers, precedence) | https://docs.letta.com/reference/deprecated/hooks | 2026-12-15 | [official] |
| Old hooks URL (308 → deprecated page) | https://docs.letta.com/letta-code/hooks | 2026-12-15 | [official] |
| Mods (in-process, fail-open, no project mods) | https://docs.letta.com/configuration/mods | 2026-12-15 | [official] |
| Settings (file paths, `permissions` keys) | https://docs.letta.com/reference/settings | 2026-12-15 | [official] |
| Permissions (modes, default `unrestricted`, rule syntax, tool names) | https://docs.letta.com/configuration/permissions | 2026-12-15 | [official] |
| Headless mode | https://docs.letta.com/platform/cli/headless | 2026-12-15 | [official] |
| Slash commands (`/mcp`, `/hooks`) | https://docs.letta.com/platform/cli/slash-commands | 2026-12-15 | [official] |
| Skills | https://docs.letta.com/configuration/skills | 2026-12-15 | [official] |
| Subagents | https://docs.letta.com/configuration/subagents | 2026-12-15 | [official] |
| Quickstart (install, Node 22.19+) | https://docs.letta.com/letta-code/quickstart | 2026-12-15 | [official] |
| README (uv/pipx install, feature table) | https://github.com/letta-ai/letta-code | 2026-12-15 | [github] |
| npm metadata (v0.34.101, Apache-2.0, engines) | https://registry.npmjs.org/@letta-ai/letta-code | 2026-12-15 | [official] |
| npm weekly downloads | https://api.npmjs.org/downloads/point/last-week/@letta-ai/letta-code | 2026-12-15 | [community] |

# Cursor

> AI-native code editor with agent mode, rules, hooks, and MCP integration.

**Vendor:** Anysphere | **License:** Proprietary | **Runtime:** Electron

## Links

- Docs: https://cursor.com/docs
- Agent best practices: https://cursor.com/blog/agent-best-practices
- Changelog: https://cursor.com/changelog
- MCP docs: https://cursor.com/docs/mcp

---

## Installation

Download from https://cursor.com — available for Mac, Windows, Linux.

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.cursor/mcp.json` | Global | Global MCP server config |
| `.cursor/mcp.json` | Project | Project MCP servers |
| `.cursor/rules/` | Project | Scoped rule files (MDC format) |
| `.cursorrules` | Project | Legacy single-file rules |
| `~/.cursor/settings.json` | Global | Editor + agent settings |

## Rules

Rules provide persistent context and coding standards to the agent.

### Rule Format (MDC — Markdown-based)

```mdc
---
description: Python backend rules
globs: src/backend/**/*.py
alwaysApply: false
---

# Python Backend Standards

- Use type hints on all public functions
- Follow PEP 8
- Write pytest tests for all new functions
```

Globs are **bare strings**, not JSON arrays. Multiple patterns use comma separation:

```mdc
---
globs: docs/**/*.md, docs/**/*.mdx
---
```

Place rule files in `.cursor/rules/` as `.mdc` files — plain `.md` files in that directory are ignored. Each file is scoped by its frontmatter.

### Rule Types

| Type | Trigger | Required frontmatter |
|------|---------|---------------------|
| Always Apply | Every chat session | `alwaysApply: true` |
| Apply Intelligently | Agent deems relevant | `description` (no globs) |
| Apply to Specific Files | Matching file opened | `globs` with `alwaysApply: false` |
| Apply Manually | `@`-mention in chat | none of the above |

Additional rule locations: **User Rules** (global Cursor settings), **Team Rules** (dashboard-managed, Team/Enterprise), **AGENTS.md** (plain markdown alternative in project root or subdirectories).

## Hooks

> **Cursor Cloud Agents:** cloud agents run command hooks from the repo's `.cursor/hooks.json` (plus dashboard team hooks), not from `~/.cursor/hooks.json`, and not during early read-only exploration turns. Boot commands live in `.cursor/environment.json`. Doc-only; see [`_shared/cloud-agent-environments.md`](../../_shared/cloud-agent-environments.md).

Cursor has **21 hook events** (18 agent + 2 Tab + 1 App Lifecycle) across two config files (`.cursor/hooks.json` project, `~/.cursor/hooks.json` global). All hooks receive JSON via stdin.

**Env vars available to all hooks:** `CURSOR_PROJECT_DIR`, `CURSOR_VERSION`, `CURSOR_USER_EMAIL`, `CURSOR_TRANSCRIPT_PATH`, `CURSOR_CODE_REMOTE`, `CLAUDE_PROJECT_DIR` (alias for `CURSOR_PROJECT_DIR`)

**Exit codes:** `0` = allow | `2` = block (stderr → LLM) | other = proceed (or block if `failClosed: true`)

### All Hook Events

| Event | Category | When | Can Block? |
|-------|----------|------|-----------|
| `sessionStart` | Agent | New composer conversation | ❌ |
| `sessionEnd` | Agent | Conversation ends | ❌ |
| `preToolUse` | Agent | Before any tool | ✅ |
| `postToolUse` | Agent | After tool succeeds | ❌ |
| `postToolUseFailure` | Agent | Tool fails/times out/denied | ❌ |
| `subagentStart` | Agent | Before spawning subagent | ✅ |
| `subagentStop` | Agent | Subagent completes/errors | ❌ |
| `beforeShellExecution` | Agent | Before shell command | ✅ |
| `afterShellExecution` | Agent | After shell command | ❌ |
| `beforeMCPExecution` | Agent | Before MCP tool | ✅ |
| `afterMCPExecution` | Agent | After MCP tool | ❌ |
| `beforeReadFile` | Agent | Before agent reads a file | ✅ |
| `afterFileEdit` | Agent | After agent edits a file | ❌ |
| `beforeSubmitPrompt` | Agent | Before user prompt submitted | ✅ |
| `preCompact` | Agent | Before context compaction | ❌ |
| `afterAgentResponse` | Agent | After agent completes message | ❌ |
| `afterAgentThought` | Agent | After thinking block | ❌ |
| `stop` | Agent | Agent loop ends | ❌ |
| `beforeTabFileRead` | Tab | Before Tab feature reads a file | ✅ |
| `afterTabFileEdit` | Tab | After Tab feature edits a file | ❌ |
| `workspaceOpen` | App Lifecycle | Workspace opens/folder changes | ❌ |

`stop` and `subagentStop` support returning `followup_message` in stdout to continue the loop.

### Key stdin fields by event

Base fields present on all events: `conversation_id`, `generation_id`, `model`, `hook_event_name`, `cursor_version`, `workspace_roots`, `user_email`, `transcript_path`

- `preToolUse`: `tool_name`, `tool_input`, `tool_use_id`, `cwd`
- `postToolUse`: `tool_name`, `tool_input`, `tool_output`, `duration`
- `postToolUseFailure`: `tool_name`, `tool_input`, `tool_use_id`, `cwd`, `error_message`, `failure_type`, `duration`, `is_interrupt`
- `beforeShellExecution`: `command`, `cwd`, `sandbox`
- `afterShellExecution`: `command`, `output`, `duration`, `sandbox`
- `beforeMCPExecution`: `tool_name`, `tool_input`, `url` or `command`
- `afterMCPExecution`: `tool_name`, `tool_input`, `result_json`, `duration`
- `beforeReadFile`: `file_path`, `content`, `attachments`
- `afterFileEdit`: `file_path`, `edits` (array of `old_string`, `new_string`)
- `beforeSubmitPrompt`: `prompt`, `attachments`
- `sessionStart`: `session_id`, `is_background_agent`, `composer_mode`
- `sessionEnd`: `session_id`, `reason`, `duration_ms`, `is_background_agent`, `final_status`, `error_message`
- `subagentStart`: `subagent_id`, `subagent_type`, `task`, `parent_conversation_id`, `subagent_model`, `is_parallel_worker`, `git_branch`
- `subagentStop`: `subagent_type`, `status`, `task`, `summary`, `duration_ms`, `message_count`, `tool_call_count`, `loop_count`, `modified_files`
- `preCompact`: `trigger`, `context_usage_percent`, `context_tokens`, `context_window_size`, `message_count`, `messages_to_compact`, `is_first_compaction`
- `stop`: `status`, `loop_count`
- `afterAgentResponse`: `text`
- `afterAgentThought`: `text`, `duration_ms`
- `workspaceOpen`: `hook_event_name`, `cursor_version`, `workspace_roots`, `user_email` (no base session fields)

### Configuration Example

```json
{
  "version": 1,
  "hooks": {
    "preToolUse": [
      {
        "command": ".cursor/hooks/validate.sh",
        "type": "command",
        "matcher": "Run shell commands",
        "timeout": 30,
        "failClosed": true
      }
    ]
  }
}
```

`failClosed: true` — if the hook errors, block instead of proceeding. `timeout` is in **seconds**.

### Config File Locations

| Scope | Path |
|-------|------|
| Project | `.cursor/hooks.json` |
| User (global) | `~/.cursor/hooks.json` |
| Enterprise (macOS) | `/Library/Application Support/Cursor/hooks.json` |
| Enterprise (Linux/WSL) | `/etc/cursor/hooks.json` |
| Enterprise (Windows) | `C:\ProgramData\Cursor\hooks.json` |
| Team | Cloud-distributed (Enterprise only) |

Priority order: **Enterprise > Team > Project > User**

### Cloud Agent Hook Availability

The following hooks are **unavailable** in cloud/background agents: `sessionStart`, `sessionEnd`, `beforeSubmitPrompt`, `beforeTabFileRead`, `afterTabFileEdit`, `workspaceOpen`, `beforeMCPExecution`, `afterMCPExecution`, `afterAgentResponse`, `afterAgentThought`, `stop`.

## Built-in Agent Tools

| Tool | Description |
|------|-------------|
| `Run Shell Commands` | Execute terminal commands and monitor output |
| `Read Files` | Read file contents (supports image files: .png, .jpg, .gif, .webp, .svg) |
| `Edit Files` | Suggest and apply edits to files |
| `Search Files and Folders` | Locate files by name, explore directories, and find exact keywords/patterns — as of the 2026 search-architecture update this tool now also covers semantic (meaning-based) search; "Semantic Search" no longer appears as a separate tool entry |
| `Web Search` | Generate queries and perform web searches |
| `Browser` | Control a browser: screenshots, navigation, element interaction |
| `Image Generation` | Generate images from text or reference images |
| `Ask Questions` | Request clarification while continuing other operations |
| `Fetch Rules` | Retrieve specific rules based on type and description |
| MCP tools | From configured MCP servers |

## MCP Support

Cursor loads MCP servers from two locations:

```json
// .cursor/mcp.json
{
  "mcpServers": {
    "my-server": {
      "command": "node",
      "args": ["./mcp-server/index.js"]
    }
  }
}
```

- Go to **Settings → Features → Model Context Protocol** to toggle individual tools on/off.
- Agent scans enabled servers and loads their tools automatically.

## Agent Mode

- Enable via Composer (`Cmd+I`) → switch to Agent mode.
- Background agents can run autonomously via Copilot CLI integration.
- `enabledPlugins` in settings controls which plugins are active.

## Notes

- `.cursor/rules/` requires `.mdc` extension; plain `.md` files are ignored by the rules engine.
- Globs in MDC frontmatter are bare strings (not JSON arrays); multiple patterns are comma-separated.
- `failClosed: true` on a hook makes errors block rather than proceed.
- `stop` / `subagentStop` can return `followup_message` in stdout JSON to continue the agent loop.
- Cursor Settings → Features → Model Context Protocol provides a GUI for MCP server management.

## Sources

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Rules (MDC format, globs) | https://cursor.com/docs/rules | 2026-06-13 | [official] |
| Rules (context path) | https://cursor.com/context/rules | 2026-07-23 | [official] |
| Hooks (all events, stdin fields, env vars) | https://cursor.com/docs/hooks (redirects to https://docs.grok.com/build/agents-window/hooks; Cursor's changelog banner says "Cursor is now Grok Build") | 2026-12-15 | [official] |
| Agent tools list | https://cursor.com/docs/agent/tools | 2026-07-23 | [official] |
| MCP setup | https://cursor.com/docs/mcp (redirects to https://docs.grok.com/build/agents-window/mcp) | 2026-12-15 | [official] |
| Agent best practices | https://cursor.com/blog/agent-best-practices | — | [official] |
| Changelog | https://cursor.com/changelog | 2026-12-15 | [official] |
| Main docs | https://cursor.com/docs | — | [official] |

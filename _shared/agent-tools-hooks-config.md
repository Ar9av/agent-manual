# Agent → Tools, Hooks & Config Reference

Comprehensive per-agent reference. All data sourced from official documentation or confirmed primary sources. Entries without a source label are inferred or from community docs — see each tool's README for per-topic source table.

> **Source key used inline:** `[official]` = confirmed from vendor docs | `[github]` = confirmed from vendor repo | `[installer-src]` = confirmed from the installer scripts or directory structures

---

## Claude Code

**Vendor:** Anthropic | **Config format:** JSON | **Instruction file:** `CLAUDE.md`
**Source:** https://code.claude.com/docs/en/hooks [official]

### Config Files
| File | Scope |
|------|-------|
| `~/.claude/settings.json` | Global |
| `.claude/settings.json` | Project |
| `.claude/settings.local.json` | Project personal (git-ignored) |
| `CLAUDE.md` | Natural-language instructions (loaded recursively from repo root) |

### Built-in Tools
| Tool | Description |
|------|-------------|
| `Bash` | Execute shell commands |
| `Read` | Read files (text, images, PDF, Jupyter) |
| `Write` | Write/overwrite files |
| `Edit` | Targeted string replacement |
| `MultiEdit` | Multiple edits in one call |
| `Glob` | File pattern matching |
| `Grep` | Regex search in files |
| `LS` | List directory |
| `WebFetch` | Fetch a URL |
| `WebSearch` | Web search |
| `NotebookRead` | Read Jupyter notebooks |
| `NotebookEdit` | Edit Jupyter notebooks |
| `TodoRead` / `TodoWrite` | In-session task tracking |
| `AskUserQuestion` | Collect user input via structured questions |
| `Agent` | Spawn subagents |
| `Skill` | Invoke a skill |

### Hook Events
| Event | When | Can Block | Notes |
|-------|------|-----------|-------|
| `SessionStart` | Session begins or resumes | ❌ | |
| `Setup` | `--init-only` / maintenance flag | ❌ | |
| `UserPromptSubmit` | User submits a prompt, before processing | ✅ exit 2 erases prompt | 30 s timeout override |
| `UserPromptExpansion` | User-typed slash command expands into prompt | ✅ | No timeout override (600 s default) |
| `PreSkillShellCommand` | Before a skill's injected shell command runs | ✅ | These commands do not fire `PreToolUse` |
| `PreToolUse` | Before every tool call | ✅ | |
| `PermissionRequest` | Permission dialog triggered | ✅ via `decision` object | Exit 2 is not read as a decision |
| `PermissionDenied` | Tool denied by auto-mode classifier | ❌ | Use JSON `retry: true` instead |
| `PostToolUse` | After tool call succeeds | ❌ | Tool already ran |
| `PostToolUseFailure` | After tool call fails | ❌ | |
| `PostToolBatch` | After a parallel tool-call batch resolves | ✅ stops loop | |
| `Notification` | Agent sends a notification | ❌ | |
| `MessageDisplay` | While assistant message text renders | ❌ | 10 s timeout override |
| `SubagentStart` | Subagent is spawned | ❌ | |
| `SubagentStop` | Subagent finishes | ✅ | |
| `TaskCreated` | Task created via `TaskCreate` | ✅ rolls back | |
| `TaskCompleted` | Task marked completed | ✅ | |
| `Stop` | Claude finishes a turn | ✅ continues conversation | |
| `StopFailure` | Turn ends due to API error | ❌ | Output/exit code ignored |
| `Interrupt` | An interrupt ends the main conversation's turn | ❌ | 30 s timeout override |
| `TeammateIdle` | Agent-team teammate about to go idle | ✅ | |
| `InstructionsLoaded` | `CLAUDE.md` or `.claude/rules/*.md` loaded | ❌ | Exit code ignored |
| `ConfigChange` | Config file changes during session | ✅ | Except `policy_settings` |
| `CwdChanged` | Working directory changes | ❌ | |
| `DirectoryAdded` | Working directory added mid-session | ❌ | |
| `FileChanged` | Watched file changes on disk | ❌ | |
| `WorktreeCreate` | Worktree created | ✅ any non-zero fails creation | |
| `WorktreeRemove` | Worktree removed | ✅ any non-zero fails removal if the directory still exists | |
| `PreCompact` | Before context compaction | ✅ | |
| `PostCompact` | After context compaction completes | ❌ | |
| `PreModelSwitch` | Before a requested model switch | ✅ | 30 s timeout override |
| `PostModelSwitch` | After the session's model changes | ❌ | 30 s timeout override |
| `Elicitation` | MCP server requests user input | ✅ exit 2 denies | |
| `ElicitationResult` | User responds to MCP elicitation | ✅ becomes decline | |
| `SessionEnd` | Session terminates | ❌ | |

**Stdin fields (universal):** `session_id`, `hook_event_name`, `transcript_path`, `cwd`
**PreToolUse adds:** `tool_name`, `tool_input`
**PostToolUse adds:** `tool_name`, `tool_input`, `tool_response`
**Stop/SubagentStop add:** `stop_hook_active`
**PreCompact adds:** `trigger`, `custom_instructions`

**Hook types:** `command`, `http`, `mcp_tool`, `prompt`, `agent`
**Async hooks:** Add `"async": true` to run without blocking
**Exit codes:** `0` = continue | `2` = block (stderr to Claude) | other = warning

**hookSpecificOutput JSON stdout:**
```json
{
  "continue": true,
  "suppressOutput": false,
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "additionalContext": "string injected into Claude's context"
  }
}
```

### Hook Config Format
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "/path/to/script.sh", "async": false }
        ]
      }
    ]
  }
}
```

### Permissions
```json
{
  "permissions": {
    "allow": ["Bash(git *)", "Read(**)"],
    "deny": ["Bash(rm -rf *)"]
  }
}
```

### Skills (Slash Commands)
- Location: `~/.claude/skills/*/SKILL.md` (global), `.claude/skills/*/SKILL.md` (project)
- Format: Markdown with YAML frontmatter (`name`, `description`, `trigger`)
- Registered via `CLAUDE.md` section

---

## Codex CLI

**Vendor:** OpenAI | **Config format:** TOML | **Instruction file:** `AGENTS.md`
**Sources:** https://developers.openai.com/codex/hooks [official] · https://developers.openai.com/codex/config-reference [official] · https://github.com/openai/codex/blob/main/docs/config.md [github]

### Config Files
| File | Scope |
|------|-------|
| `~/.codex/config.toml` | Global |
| `.codex/config.toml` | Project (requires trust) |
| `~/.codex/hooks.json` | Global hooks |
| `.codex/hooks.json` | Project hooks |
| `requirements.toml` | Admin-enforced policy |
| `AGENTS.md` | Natural-language instructions |

### Built-in Tools
| Tool | Description |
|------|-------------|
| `shell` | Execute shell commands |
| `read_file` / `write_file` | ❓ no handler with these names found in current source (2026-12-22); files are read through the shell and changed with `apply_patch` |
| `apply_patch` | Apply unified diffs |
| `exec_command` | Long-lived PTY / interactive REPL |
| `write_stdin` | Feed stdin to existing exec_command session |
| `update_plan` | Manage plan/TODO state |
| `multi_tool_use` / `multi_tool_use.parallel` | Parallel tool calls |
| `web_search` | Web search (cached) |
| `browser` | Web browsing |
| `image_generation` | Generate/edit images |

### Hook Events
| Event | When | Can Block |
|-------|------|-----------|
| `SessionStart` | Session begins | ❌ |
| `SubagentStart` | Before subagent launches | ❌ |
| `PreToolUse` | Before tool execution | ✅ — deny or rewrite input |
| `PermissionRequest` | Before approval prompt | ✅ — allow/deny |
| `PostToolUse` | After tool completes | ✅ — replace result |
| `PreCompact` | Before context compaction | ✅ |
| `PostCompact` | After context compaction | ✅ |
| `UserPromptSubmit` | Before user prompt sent | ✅ |
| `SubagentStop` | Subagent stops | ✅ — can continue |
| `Stop` | Turn ends | ✅ — can continue |

**Input format:** JSON via stdin
**Universal stdin fields:** `session_id`, `cwd`, `hook_event_name`, `model`, `transcript_path`, `turn_id`
**Plugin env vars:** `PLUGIN_ROOT`, `PLUGIN_DATA` (and `CLAUDE_PLUGIN_ROOT`/`CLAUDE_PLUGIN_DATA` for compat)
**Exit codes:** `0` = success | `2` = block (stderr as reason) | other = failed

**stdout response:**
```json
{
  "continue": boolean,
  "stopReason": "string",
  "systemMessage": "string",
  "suppressOutput": boolean
}
```
`PreToolUse` denies with the **nested** shape `{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"..."}}` (legacy `{"decision":"block","reason":"..."}` is still accepted), and rewrites input with `hookSpecificOutput.updatedInput`. `permissionDecision:"ask"`, `decision:"approve"`, `continue:false`, `stopReason` and `suppressOutput` are parsed but **not supported** on PreToolUse: the hook is marked failed and the tool call continues. Errors and timeouts fail open by default; source for 0.180.0 also accepts `onFailure: "block"` on synchronous blocking hooks (not in the docs we fetched). Codex now documents 14 events (adds `SessionEnd`, `PreModelRequest`, `PostModelRequest`, `Interrupt`); see [`tools/codex/`](../tools/codex/). [official: https://learn.chatgpt.com/docs/hooks, fetched 2026-12-15]

### Hook Config Format (TOML)
```toml
[[hooks.PreToolUse]]
matcher = "^Bash$"   # shell and exec_command calls match as Bash (official, 2026-12-15)

[[hooks.PreToolUse.hooks]]
type = "command"
command = "path/to/script"
timeout = 600
statusMessage = "optional UI text"
```

### Skills
- Location: `~/.agents/skills/*/SKILL.md` (global), `.agents/skills/*/SKILL.md` (project)
- Same `.agents/skills/` path used by **Google Antigravity**

---

## Gemini CLI

**Vendor:** Google | **Config format:** JSON | **Instruction file:** `GEMINI.md`
**Sources:** https://geminicli.com/docs/hooks/reference/ [official] · https://google-gemini.github.io/gemini-cli/docs/tools/ [official] · https://github.com/google-gemini/gemini-cli/blob/main/docs/hooks/reference.md [github]

### Config Files
| File | Scope |
|------|-------|
| `~/.gemini/settings.json` | Global |
| `.gemini/settings.json` | Project |

### Built-in Tools
| Internal Name | Description |
|---------------|-------------|
| `read_file` | Read file (text, image, audio, PDF) |
| `read_many_files` | Read multiple files/dirs at once |
| `write_file` | Create or overwrite file |
| `replace` | Replace text within file |
| `list_directory` | List directory contents |
| `glob` | Find files by glob pattern |
| `grep_search` | Regex search in file contents |
| `run_shell_command` | Execute shell commands |
| `web_fetch` | Fetch URL content |
| `google_web_search` | Google web search |
| `save_memory` | Persist info across sessions |
| `ask_user` | Request clarification from user |
| `invoke_agent` | Spawn subagent |
| `activate_skill` | Load a skill |
| `enter_plan_mode` | Switch to plan mode |
| `update_topic` | Update topic context |
| `list_background_processes` | List background processes |
| `read_background_output` | Read from background process |

### Hook Events
| Event | When | Can Block | Notes |
|-------|------|-----------|-------|
| `BeforeTool` | Before tool invocation | ✅ | exit 2 or `decision: deny` |
| `AfterTool` | After tool execution | ✅ | |
| `BeforeAgent` | After user submits, before planning | ✅ | exit 2 erases/retries prompt |
| `AfterAgent` | After model generates final response | ✅ | |
| `BeforeModel` | Before LLM request | ✅ | exit 2 skips LLM call |
| `AfterModel` | After LLM response chunk | ✅ | |
| `BeforeToolSelection` | Before LLM decides which tools | ✅ | no `decision`/`continue`; use `toolConfig` |
| `SessionStart` | Startup, resume, or `/clear` | ❌ | advisory only |
| `SessionEnd` | Exit or session clear | ❌ | advisory only |
| `Notification` | System alert | ❌ | advisory only |
| `PreCompress` | Before history summarization | ❌ | advisory only |

**Input format:** JSON via stdin
**Universal stdin fields:** `session_id`, `transcript_path`, `cwd`, `hook_event_name`, `timestamp`
**Exit codes (docs):** `0` = success | `2` = immediate block | other = warning, continues. **Source differs:** plain-text output with any code except `0` and `1` denies, and exit 2 with no output is no decision; see [`tools/gemini-cli/`](../tools/gemini-cli/)

**stdout response:**
```json
{
  "decision": "allow | deny | block",
  "reason": "string",
  "systemMessage": "string",
  "suppressOutput": boolean,
  "continue": boolean,
  "hookSpecificOutput": {
    "hookEventName": "string",
    "additionalContext": "string",
    "tool_input": {},
    "toolConfig": { "mode": "ANY|AUTO|NONE", "allowedFunctionNames": [] },
    "clearContext": boolean
  }
}
```

### Hook Config Format
```json
{
  "hooks": {
    "BeforeTool": [
      {
        "matcher": "run_shell_command",
        "sequential": true,
        "hooks": [
          { "name": "id", "type": "command", "command": "path/to/script", "timeout": 60000 }
        ]
      }
    ]
  }
}
```
`sequential: true` = serial; `false` = parallel. `timeout` in milliseconds.

### Skills
- Location: `~/.gemini/skills/*/SKILL.md` (global, Linux/Mac), `~/.agents/skills/` (Windows)

---

## Kiro IDE / CLI

**Vendor:** Kiro.dev | **Config format:** JSON (hooks, agents, MCP) | **Instruction file:** `.kiro/steering/*.md`
**Sources:** https://kiro.dev/docs/cli/hooks/ [official] · https://kiro.dev/docs/hooks/types/ [official] · https://kiro.dev/docs/cli/reference/built-in-tools/ [official] · https://kiro.dev/docs/steering/ [official]

### Config Files
| File | Scope |
|------|-------|
| `~/.kiro/config.yaml` | Global |
| `.kiro/config.yaml` | Project |
| `.kiro/steering/*.md` | Workspace steering (Markdown + frontmatter) |
| `~/.kiro/steering/*.md` | Global steering |
| `.kiro/hooks/*.json` / `~/.kiro/hooks/*.json` | Standalone hook files (CLI V3; the project path also serves the IDE) |
| `.kiro/agents/*.json` | Custom CLI agent definitions (2.x hooks live here) |
| `.kiro/settings/mcp.json` / `~/.kiro/settings/mcp.json` | MCP servers |

**Steering frontmatter fields:** `inclusion` (always/auto/conditional/manual), `fileMatchPattern`, `name`, `description`

### Built-in Tools (CLI)
| Tool | Description |
|------|-------------|
| `read` | Read files, folders, images |
| `glob` | File discovery by pattern (respects .gitignore) |
| `grep` | Regex content search (respects .gitignore) |
| `write` | Create and edit files |
| `shell` | Execute bash commands |
| `aws` | AWS CLI calls (service + operation + params) |
| `web_search` | Search the web |
| `web_fetch` | Fetch URL content |
| `introspect` | Answer questions about Kiro CLI itself |
| `code` | Symbol search + LSP integration |
| `tool_search` | Find + load MCP tools on demand |
| `delegate` | Delegate tasks to background async agents |
| `report` | Submit GitHub issues/feature requests |
| `knowledge` | Semantic knowledge store (cross-session) |
| `thinking` | Internal reasoning (complex decomposition) |
| `todo` | Multi-step task list management |
| `session` | Override CLI settings for current session |
| `subagent` | Spawn specialized subagents in parallel |

### Hook Events — CLI
CLI V3 uses the PascalCase triggers below in standalone JSON files. The legacy 2.x agent-JSON format has only `agentSpawn`, `userPromptSubmit` (cannot block), `preToolUse`, `postToolUse` and `stop`.

| Event (V3) | When | Can Block |
|-------|------|-----------|
| `SessionStart` (alias `agentSpawn`) | New session | ❌ (adds context) |
| `UserPromptSubmit` | User submits prompt | ✅ exit 2 |
| `PreToolUse` | Before tool execution | ✅ exit 2 |
| `PermissionRequest` | Before a permission prompt (CLI 3.4.0+) | ✅ exit 2 denies |
| `PostToolUse` | After tool execution | ⚠️ `block` only gives feedback |
| `Stop` | Agent finishes its turn | ✅ `{"decision":"block"}` continues the session |
| `SubagentStop` | Subagent finishes a turn | ✅ sends it one more turn |
| `PreCompact` / `PostCompact` | Around compaction (CLI 3.1.0+) | ✅ exit 2 cancels / ❌ |
| `SessionEnd` | Session torn down | ❌ |

**Tool matchers:** internal tool names (`fs_read`, `fs_write`, `execute_bash`, `use_aws`), categories (`@builtin`, `@mcp`), or glob patterns. In the V3 format, match the `shell` category, which works in both formats (`execute_bash` / `execute_cmd` are aliases). See [`tools/kiro/`](../tools/kiro/), re-checked 2026-12-15.

### Hook Events — IDE
| Trigger | When | Can Block |
|---------|------|-----------|
| Prompt Submit | User submits prompt | ✅ |
| Agent Stop | Agent completes turn | ✅ |
| Pre Tool Use | Before tool invocation | ✅ |
| Post Tool Use | After tool | ❌ |
| File Create | New file matches glob | ❌ |
| File Save | File matching pattern saved | ❌ |
| File Delete | File matching pattern deleted | ❌ |
| Pre Task Execution | Before spec task → in_progress | ✅ |
| Post Task Execution | After spec task → completed | ❌ |
| Manual Trigger | On-demand | N/A |

**IDE hook action types:** `Shell Command` (local, free) or `Agent Prompt` (LLM, costs credits)
**Shell hook exit codes:** `0` = stdout → context | non-zero = stderr → agent (blocks for PreToolUse/PromptSubmit)
**Timeout:** default 60s (set 0 to disable)

### Hook Config Format (JSON)
`.kiro/hooks/*.json`: `"version": "v1"` plus a `hooks` array; see [`tools/kiro/`](../tools/kiro/) for the full schema and an example.

### Skills
- Location: `~/.kiro/skills/*/SKILL.md`

---

## Kimi Code CLI

**Vendor:** Moonshot AI | **Config format:** TOML | **Instruction file:** `KIMI.md` (inferred)
**Sources:** https://www.kimi.com/code/docs/en/kimi-code-cli/customization/hooks.html [official] · https://www.kimi.com/code/docs/en/kimi-code-cli/customization/agents.html [official] · https://www.kimi.com/code/docs/en/kimi-code-cli/configuration/config-files.html [official]

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.kimi-code/config.toml` | Global | Agent settings, model, hooks |
| `~/.kimi-code/tui.toml` | Global | TUI/UI preferences |
| `~/.kimi-code/mcp.json` | Global | MCP server declarations |
| `.kimi-code/local.toml` | Project | Project-level overrides (trusted workspaces; no hooks) |
| `.kimi-code/mcp.json` | Project | Project-local MCP servers |

Override global dir with `KIMI_CODE_HOME`. Use `/reload` to apply config changes without restart.

### Built-in Tools
| Tool | Description |
|------|-------------|
| `Agent` | Launch subagents (`coder`, `explore`, `plan` types) |
| `AskUserQuestion` | Collect user input via structured questions |
| `Bash` | Execute shell commands (requires approval) |
| `Read` | Read text file |
| `ReadMediaFile` | Read images or videos (up to 100MB) |
| `Glob` | Pattern-based file search |
| `Grep` | Regex content search |
| `Write` | Create or overwrite files |
| `Edit` | Edit via string replacement |
| `WebSearch` | Web search |
| `FetchURL` | Retrieve webpage content |
| `EnterPlanMode` | Initiate planning mode |
| `ExitPlanMode` | Submit plan for user approval |
| `TaskList` | List background tasks in session |
| `TaskOutput` | Get status/output of background tasks |
| `TaskStop` | Cancel running background tasks |

### Hook Events

The official page now lists 21 events (adds `UserPromptQueued`, `TurnStarted`, `SessionHeartbeat`, `TaskStarted`, `PostToolBatch`) with no Beta notice; hooks live only in user-level `~/.kimi-code/config.toml` (no project hook file). See [`tools/kimi-code/`](../tools/kimi-code/). [official, fetched 2026-12-31]

| Event | When | Can Block | Stdin fields |
|-------|------|-----------|-------------|
| `PreToolUse` | Before tool execution | ✅ exit 2, or nested `{"hookSpecificOutput":{"permissionDecision":"deny","permissionDecisionReason":"..."}}` | `tool_name`, `tool_input`, `tool_call_id` |
| `PostToolUse` | After tool succeeds | ❌ | + `tool_output` |
| `PostToolUseFailure` | After tool fails | ❌ | + `error` |
| `UserPromptSubmit` | Before user input processed; text appended to context | ✅ blocks model call for turn | `prompt` |
| `Stop` | Agent turn ends | ✅ exit 2, or the nested deny shape | `stop_hook_active` |
| `StopFailure` | Turn ends due to error | ❌ | `error_type`, `error_message` |
| `SessionStart` | Session created or resumed | ❌ | `source` (startup/resume) |
| `SessionEnd` | Session closed | ❌ | `reason` |
| `SubagentStart` | Subagent launches | ❌ | `agent_name`, `prompt` |
| `SubagentStop` | Subagent concludes | ❌ | `agent_name`, `response` |
| `PreCompact` | Before context compaction | ❌ | `trigger`, `token_count` |
| `PostCompact` | After context compaction | ❌ | `trigger`, `estimated_token_count` |
| `Notification` | Notification delivered | ❌ | `sink`, `notification_type`, `title`, `body`, `severity` |
| `Interrupt` | User interrupts current turn (Esc) | ❌ | — |
| `PermissionRequest` | Before user approval prompt is shown | ❌ | `tool_name` |
| `PermissionResult` | After user approval completes | ❌ | `tool_name` |

**Exit codes:** `0` = allow (stdout → context if non-empty) | `2` = block (stderr → LLM) | other = allow silently (stderr logged)
**Fail-open policy:** hook failures do not interrupt workflows.
**Stop blocking:** same contract as `PreToolUse` (exit 2 + stderr, or nested `permissionDecision:"deny"`). A top-level `{"decision":"block"}` is not read (source, 2026-12-22).

### Skills
- Location: `~/.kimi-code/skills/*/SKILL.md` (global), `.kimi-code/skills/*/SKILL.md` (project)
- Same skill format as Claude Code

---

## Factory Droid

**Vendor:** Factory.ai | **Config format:** JSON | **Instruction file:** `FACTORY.md` (inferred)
**Sources:** https://docs.factory.ai/reference/hooks-reference [official] · https://docs.factory.ai/cli/configuration/custom-droids [official] · https://docs.factory.ai/cli/configuration/hooks-guide [official]

### Config Files
| File | Scope |
|------|-------|
| `~/.factory/settings.json` | Global |
| `.factory/settings.json` | Project |
| `.factory/settings.local.json` | Project personal (git-ignored) |

### Built-in Tools
| Tool | Description |
|------|-------------|
| `Read` | File content retrieval |
| `LS` | Directory listing |
| `Grep` | Text search in files |
| `Glob` | Pattern-based file matching |
| `Create` | New file generation |
| `Edit` | File modification |
| `ApplyPatch` | Patch application (auto-included with Edit for OpenAI models) |
| `Execute` | Shell command execution |
| `WebSearch` | Web search |
| `FetchUrl` | Web content retrieval |
| `TodoWrite` | Task tracking (auto-included for all droids) |

**Tool category shortcuts:** `read-only` (Read, LS, Grep, Glob) | `edit` (Create, Edit, ApplyPatch) | `execute` (Execute) | `web` (WebSearch, FetchUrl) | `mcp` (dynamic)
**MCP tool pattern:** `<server>___<tool>` (three underscores). Regex hook matchers test this form, so `mcp__.*` matches nothing; an exact-name matcher also accepts `mcp__<server>__<tool>`. [official: https://docs.factory.com/harness/hooks, fetched 2026-12-15]

### Hook Events
| Event | When | Can Block | Exit 2 behavior |
|-------|------|-----------|----------------|
| `PreToolUse` | Before tool execution | ✅ | Blocks tool; stderr fed to Droid |
| `PostToolUse` | After tool completes | ⚠️ Partial | stderr shown to Droid; tool already ran |
| `UserPromptSubmit` | User submits prompt | ✅ | Blocks + erases prompt |
| `Notification` | Droid sends notification | ❌ | stderr shown to user only |
| `Stop` | Droid finishes responding | ✅ | Blocks stoppage; stderr to Droid |
| `SubagentStop` | Sub-droid Task completes | ✅ | Blocks; stderr to sub-droid |
| `PreCompact` | Before compact operation | ❌ | stderr shown to user only |
| `SessionStart` | Session start or resume | ❌ | stderr shown to user only |
| `SessionEnd` | Session terminates | ❌ | Cannot prevent termination |

**Stdin JSON payloads (confirmed schemas):**
```json
// PreToolUse
{ "session_id", "transcript_path", "cwd", "permission_mode", "hook_event_name", "tool_name", "tool_input" }
// PostToolUse — adds:
{ "tool_response" }
// UserPromptSubmit — replaces tool fields with:
{ "prompt" }
// Stop/SubagentStop — replaces tool fields with:
{ "stop_hook_active": boolean }
// PreCompact:
{ "trigger": "manual|auto", "custom_instructions" }
// SessionStart:
{ "source": "startup|resume|clear|compact" }
// SessionEnd:
{ "reason": "clear|logout|prompt_input_exit|other" }
```

**stdout JSON response (advanced):**
```json
{
  "continue": true,
  "suppressOutput": false,
  "systemMessage": "string",
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow|deny|ask",
    "permissionDecisionReason": "string",
    "updatedInput": {},
    "additionalContext": "string",
    "decision": "block|undefined"
  }
}
```
`updatedInput` on `PreToolUse` mutates tool parameters in-flight.

**Deny:** exit 2, or `permissionDecision:"deny"` **nested under `hookSpecificOutput`** as above. A flat top-level `permissionDecision` is not a documented output and was ignored in a live probe (droid 1.29.0: the tool ran). The older top-level `decision` (`approve`/`block`) is still read. `ask` means "normal permissions apply". Failures fail open unless the hook sets `onFailure: "block"`. [official: https://docs.factory.com/harness/hooks, fetched 2026-12-15]

**Execution:** all matching hooks run in parallel; 60s default timeout; identical commands deduplicated; `$FACTORY_PROJECT_DIR` env var available.

### Hook Config Format
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Execute",
        "hooks": [{ "type": "command", "command": "/abs/path/script.sh", "timeout": 60 }]
      }
    ]
  }
}
```

### Skills
- Location: `~/.factory/skills/*/SKILL.md`

---

## Hermes Agent

**Vendor:** NousResearch | **Config format:** YAML | **Instruction file:** `HERMES.md` / `.hermes.md`
**Sources:** https://hermes-agent.nousresearch.com/docs/user-guide/features/hooks [official] · https://hermes-agent.nousresearch.com/docs/reference/tools-reference [official] · https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/user-guide/features/hooks.md [github]

### Config Files
| File | Scope |
|------|-------|
| `~/.hermes/config.yaml` | Primary config (model, hooks, all settings) |
| `~/.hermes/.env` | API keys/secrets |
| `~/.hermes/auth.json` | OAuth credentials |
| `~/.hermes/SOUL.md` | Agent identity/personality |
| `~/.hermes/shell-hooks-allowlist.json` | Hook consent store |
| `.hermes.md` / `HERMES.md` | Project-specific instructions |

### Built-in Tools (selected — Hermes has 50+ tools)
| Category | Tools |
|----------|-------|
| Files | `read_file`, `write_file`, `search_files`, `patch` |
| Shell | `terminal`, `process_manage` |
| Web | `web_search`, `web_extract`, `x_search` |
| Browser | `browser_exec`, `browser_cdp`, `browser_dialog`, `browser_vault` |
| Code | `execute_code` |
| Media | `image_generate`, `video_generate`, `video_analyze`, `text_to_speech`, `vision_analyze` |
| Agent | `delegate_task`, `clarify`, `todo_list`, `session_search`, `skill_manage`, `skills_list` |
| Memory | `memory`, `cronjob_manage` |
| Messaging | `discord`, `discord_admin`, `feishu_doc_read`, `feishu_drive_*` |
| Home | `ha_call_service`, `ha_get_state`, `ha_list_entities`, `ha_list_services` |
| Desktop | `computer_use` |
| Music | `spotify_*` (7 tools) |
| Project | `kanban_*` (9 tools) |
| LLM | `mixture_of_agents` |
| AI | `yb_*` (5 Yuanbao tools) |

Names follow `tools/toolsets.py` on 2026-12-22. ❓ `ha_*`, `spotify_*`, `yb_*`, `feishu_*` and `mixture_of_agents` are not in that static list; plugins may still register them.

### Hook Events

**RESOLVED CONFLICT:** Both `pre_tool_call`/`post_tool_call` AND `pre_llm_call`/`post_llm_call` exist — they are different lifecycle stages.

**Plugin hooks** (registered in Python plugins via `@plugin.on(...)`; legacy `ctx.register_hook()` is deprecated):
| Event | When | Can Block | Return |
|-------|------|-----------|--------|
| `pre_tool_call` | Before tool execution | ✅ | `{"action": "block", "message": str}` |
| `post_tool_call` | After tool returns | ❌ | ignored |
| `pre_llm_call` | Before tool-calling loop starts | ✅ | `{"context": str}` injects into message; `{"action": "block", "message": str}` ends the turn before any model request |
| `post_llm_call` | After tool loop completes | ❌ | ignored |
| `on_session_start` | First turn of session | ❌ | ignored |
| `on_session_end` | Conversation end | ❌ | ignored |
| `on_session_finalize` | Session teardown | ❌ | ignored |
| `on_session_reset` | Fresh session allocated | ❌ | ignored |
| `subagent_stop` | Child agent completes | ❌ | ignored |
| `pre_gateway_dispatch` | Before auth/dispatch (Gateway) | ✅ | `{"action": "skip|rewrite|allow"}` |
| `transform_tool_result` | After tool, pre-model | ❌ | `str` replaces result |
| `transform_terminal_output` | Terminal pre-truncation | ❌ | `str` replaces output |
| `transform_llm_output` | Final response pre-delivery | ❌ | `str` replaces response |

**Shell hooks** (in `~/.hermes/config.yaml`):
```yaml
hooks:
  pre_tool_call:
    - matcher: "<regex>"   # optional
      command: "<shell>"
      timeout: 60          # max 300
  pre_llm_call:
    - command: "<shell>"
hooks_auto_accept: false   # or --accept-hooks flag / HERMES_ACCEPT_HOOKS=1
```

**Shell hook stdin JSON:**
```json
{ "hook_event_name": "pre_tool_call", "tool_name": "terminal", "tool_input": {"command": "..."}, "session_id": "...", "cwd": "/path", "extra": {} }
```

**Shell hook stdout JSON:** `{"decision": "block", "reason": "..."}` to block | `{"context": "..."}` to inject | `{}` = no-op

**Security:** Each unique `(event, command)` pair prompts for approval on first run; persisted to `~/.hermes/shell-hooks-allowlist.json`, keyed on the exact command string.

### Skills
- Location: `~/.hermes/skills/*/SKILL.md`
- Uses same skill format as OpenClaw

---

## OpenClaw

**Vendor:** OpenClaw (community) | **Config format:** JSON5 | **Instruction file:** `AGENTS.md` (or `.agents/` or `packages/*/AGENTS.md`)
**Sources:** https://docs.openclaw.ai/automation/hooks [official] · https://docs.openclaw.ai/tools/apply-patch [official] · https://docs.openclaw.ai/plugins/hooks [official]

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.openclaw/openclaw.json` | Global | User settings (JSON5), including `mcp.servers` |
| `~/.openclaw/hooks/` | Global | Managed hook definitions shared across workspaces |
| `<workspace>/hooks/` | Project | Workspace-level hook overrides |

### Built-in Tools
| Tool | Specification | Description |
|------|---------------|-------------|
| `exec` | `command` | Run shell commands on the host (a guard matching `bash` never fires; re-checked 2026-12-15) |
| `read` | `path` | Retrieve raw contents of files (text/images) |
| `write` | `path`, `content` | Write or overwrite files in the workspace |
| `edit` | `path`, `edits` | Apply targeted edits to a file |
| `web_fetch` | `url` | Retrieve HTML/Markdown from remote pages |
| `apply_patch` | `input` | Apply multi-file diff patches via unified patch block |

#### `apply_patch` Format
Accepts unified patch blocks containing update, add, delete, and move operations inside `*** Begin Patch` and `*** End Patch`:
```
*** Begin Patch
*** Add File: path/to/file
+line 1
*** Update File: src/app.ts
@@
-old line
+new line
*** End Patch
```

### Hook Events
OpenClaw has two distinct hook surfaces:

1. **Internal Event Hooks (Non-blocking):** Asynchronously run side-effects for command and lifecycle events.
2. **Typed Plugin Hooks (In-process, Blocking):** Run synchronously via the Plugin SDK (`api.on(...)`) for middleware policy gates, canceling actions, or argument mutations.

#### Event Matrices

##### Internal Event Hooks (Non-blocking)
| Event | When | Context Details |
|-------|------|-----------------|
| `command:new` | `/new` command issued | `sessionEntry`, `workspaceDir` |
| `command:reset` | `/reset` command issued | `sessionEntry`, `previousSessionEntry` |
| `command:stop` | `/stop` command issued | Termination details |
| `command` | Any command event | |
| `session:compact:before` | Before context compaction | `messageCount`, `tokenCount` |
| `session:compact:after` | After compaction completes | `tokensBefore`, `tokensAfter` |
| `session:patch` | Session properties modified | Privileged patches |
| `agent:bootstrap` | Before workspace bootstrap | Mutable `bootstrapFiles` array |
| `gateway:startup` | Gateway processes start up | |
| `gateway:shutdown` | Gateway shutdown begins | `reason`, `restartExpectedMs` |
| `gateway:pre-restart` | Before scheduled restart | Waits up to 1 more second after `gateway:shutdown`'s 1 second |
| `message:received` | Inbound message arrives | `from`, `content`, `channelId`, `metadata` |
| `message:transcribed` | Audio transcription done | `transcript`, `mediaPath` |
| `message:preprocessed` | Media/link preprocessed | Final enriched `bodyForAgent` |
| `message:sent` | Outbound message delivered | `to`, `content`, `success` |

##### Typed Plugin Hooks (Blocking)
| SDK Hook | When it fires | Can Block? | Notes |
|----------|---------------|------------|-------|
| `before_model_resolve` | Pre-session, before provider resolution | ❌ No | Deterministically override provider/model |
| `before_prompt_build` | Post-session load, before prompt submission | ❌ No | Inject dynamic `prependContext` or system prompts |
| `before_tool_call` | Before any agent tool executes | ✅ Yes | Can rewrite arguments or block call (`{ block: true }`) |
| `after_tool_call` | After tool completes execution | ❌ No | Inspect tool outputs/results |
| `tool_result_persist` | Before tool result is written to transcript | ❌ No | Synchronously transform outputs before log |
| `before_agent_reply` | Before the LLM generation call | ✅ Yes | Can return synthetic reply or silence turn entirely |
| `before_agent_finalize` | Agent finishes reasoning turn | ❌ No | Can inspect messages and request another model pass; no veto |
| `agent_end` | Final turn completed | ❌ No | Inspect final message lists and metadata |
| `before_compaction` | Before context compaction begins | ❌ No | Observe compaction trigger and token counts |
| `after_compaction` | After compaction completes | ❌ No | Inspect compacted summaries |
| `before_install` | Before skill or plugin installation | ✅ Yes | Prevent untrusted execution (`{ block: true }`) |
| `message_received` | Inbound message received | ❌ No | Telemetry/hooks for incoming channels |
| `message_sending` | Outbound message about to be sent | ✅ Yes | Cancel outbound message via `{ cancel: true }` |
| `message_sent` | Outbound message delivered | ❌ No | Telemetry for successful deliveries |
| `session_start` | Session initialized | ❌ No | Setup session boundaries |
| `session_end` | Session finalized or gateway stopped | ❌ No | Bounded cleanup drain, run on SIGTERM/restart |
| `gateway_start` | Gateway process starts | ❌ No | Global startup initialization |
| `gateway_stop` | Gateway process begins shutdown | ❌ No | Global cleanup sequence |

#### Hook Decision Rules
- **Tool Guard (`before_tool_call`):** Returning `{ block: true }` immediately stops execution of lower-priority handlers and blocks the tool.
- **Install Guard (`before_install`):** Returning `{ block: true }` immediately cancels the installation.
- **Message Outbound (`message_sending`):** Returning `{ cancel: true }` immediately suppresses and cancels message delivery.

### Hook Config Format
Internal hooks are enabled in `openclaw.json` (JSON5):
```json5
{
  hooks: {
    internal: {
      enabled: true,
      entries: {
        "session-memory": { enabled: true },
        "command-logger": { enabled: false },
      },
    },
  },
}
```
Plugin hooks are registered programmatically via the Plugin SDK.

### Concurrency and Locking
- **Session Lanes:** Execution runs are serialized per session key to avoid race conditions.
- **Session File Lock:** Workspace transcript writes are guarded by a process-aware, file-based session write lock. Transcript writers wait up to `session.writeLock.acquireTimeoutMs` (default: `60000` ms) before reporting busy.
- **Reentrancy:** Session locks are non-reentrant by default. Nested lock acquisitions must explicitly pass `allowReentrant: true`.

### Timeouts & Diagnostics
- **RPC Wait Timeout:** `agent.wait` default wait timeout is `30` seconds (overridable via `timeoutMs`).
- **Agent Runtime Timeout:** Runtime timeout defaults to `172800` seconds (48 hours) via `agents.defaults.timeoutSeconds` (enforced via abort timer in `runEmbeddedPiAgent`).
- **Model Idle Timeout:** OpenClaw watchdogs model requests and aborts if no chunks arrive (capped at `120` seconds by default; overridable via `models.providers.<id>.timeoutSeconds`).
- **Stuck/Stalled Sessions:** The diagnostics engine monitors processing lanes. Session stalls are reported as `session.stalled` after `diagnostics.stuckSessionWarnMs`. Active stale runs are abort-drained and released only after `diagnostics.stuckSessionAbortMs` (default: 5 minutes/3x warning threshold) to prevent stuck lanes.

### Skills
- Location: `~/.openclaw/skills/*/SKILL.md`
- Same skill format as Hermes

---

## Cursor

**Vendor:** Anysphere | **Config format:** JSON (hooks) + MDC (rules)
**Sources:** https://cursor.com/docs/hooks [official] · https://cursor.com/docs/agent/tools [official] · https://cursor.com/docs/rules [official] · https://cursor.com/docs/reference/third-party-hooks [official]

### Config Files
| File | Scope |
|------|-------|
| `~/.cursor/settings.json` | Global settings |
| `~/.cursor/hooks.json` | Global hooks |
| `.cursor/hooks.json` | Project hooks |
| `.cursor/rules/*.mdc` | Project rules (primary) |
| `.cursorrules` | Legacy (ignored in Agent mode) |
| `AGENTS.md` | Universal agent instructions |

**MDC frontmatter fields:** `alwaysApply`, `description`, `globs`
**Hook env vars:** `CURSOR_PROJECT_DIR`, `CURSOR_VERSION`, `CURSOR_USER_EMAIL`, `CURSOR_TRANSCRIPT_PATH`, `CURSOR_CODE_REMOTE`

### Built-in Tools
| Tool | Description |
|------|-------------|
| `Semantic search` | Codebase search by meaning |
| `Search files and folders` | File name + keyword search |
| `Web` | Web search |
| `Fetch Rules` | Retrieve cursor rules |
| `Read files` | Read files (text + images) |
| `Edit files` | Suggest and apply edits |
| `Run shell commands` | Execute terminal commands |
| `Browser` | Full browser control (screenshots, navigate, interact) |
| `Image generation` | Generate images from prompts |
| `Ask questions` | Clarification while agent continues |

### Hook Events (21 events — all receive JSON via stdin)
| Event | When | Can Block |
|-------|------|-----------|
| `sessionStart` | New composer conversation | ❌ |
| `sessionEnd` | Conversation ends | ❌ |
| `preToolUse` | Before any tool | ✅ exit 2 |
| `postToolUse` | After tool succeeds | ❌ |
| `postToolUseFailure` | Tool fails/times out/denied | ❌ |
| `subagentStart` | Before spawning subagent | ✅ |
| `subagentStop` | Subagent completes/errors | ❌ |
| `beforeShellExecution` | Before shell command | ✅ |
| `afterShellExecution` | After shell command | ❌ |
| `beforeMCPExecution` | Before MCP tool | ✅ |
| `afterMCPExecution` | After MCP tool | ❌ |
| `beforeReadFile` | Before agent reads a file | ✅ |
| `afterFileEdit` | After agent edits a file | ❌ |
| `beforeTabFileRead` | Before Tab reads a file | ✅ |
| `afterTabFileEdit` | After Tab edits a file | ❌ |
| `beforeSubmitPrompt` | Before user prompt submitted | ✅ |
| `preCompact` | Before context compaction | ❌ |
| `afterAgentResponse` | After agent completes message | ❌ |
| `afterAgentThought` | After thinking block | ❌ |
| `stop` | Agent loop ends | ❌ |
| `workspaceOpen` | Workspace opens/folder changes | ❌ |

**Exit codes:** `0` = allow | `2` = block (stderr → LLM) | other = proceed (or block if `failClosed: true`)
`stop` + `subagentStop` support `followup_message` in stdout to continue loop.
`workspaceOpen` can return `pluginPaths`.

**Key stdin fields by event:**
- `preToolUse`: `tool_name`, `tool_input`, `tool_use_id`, `cwd`, `model`
- `beforeShellExecution`: `command`, `cwd`, `sandbox`
- `beforeMCPExecution`: `tool_name`, `tool_input`, `url` or `command`
- `beforeReadFile`: `file_path`, `content`, `attachments`
- `beforeSubmitPrompt`: `prompt`, `attachments`
- `sessionStart`: `session_id`, `is_background_agent`, `composer_mode`

### Hook Config Format
```json
{
  "version": 1,
  "hooks": {
    "preToolUse": [
      {
        "command": ".cursor/hooks/validate.sh",
        "type": "command",
        "matcher": "Shell",
        "timeout": 5,
        "failClosed": true
      }
    ]
  }
}
```
`matcher` is a regex on the tool type (`Shell`, `Read`, `Write`, `Grep`, `Delete`, `Task`, `MCP:<tool>`); `timeout` is in seconds. [official: https://docs.grok.com/build/agents-window/hooks, fetched 2026-12-15]

---

## Devin CLI (Devin for Terminal)

**Vendor:** Cognition | **Config format:** JSON | **Instruction file:** `AGENTS.md` / `CLAUDE.md` (compatibility)
**Sources:** https://cli.devin.ai/docs/extensibility [official] · https://cli.devin.ai/docs/extensibility/hooks/overview [official]

### Config Files
| File | Scope |
|------|-------|
| `~/.config/devin/config.json` | Global |
| `.devin/config.json` | Project |
| `.devin/config.local.json` | Project personal (git-ignored) |
| `.devin/hooks.v1.json` | Hooks (standalone recommended file) |
| `.devin/skills/` | Custom skills |
| `.devin/agents/` | Custom subagent profiles |

Also reads: `AGENTS.md`, `AGENT.md`, `CLAUDE.md`, `.cursor/rules/*.md`, `.windsurf/rules/*.md`

### Hook Events (10 events — official)
| Event | When | Can Block |
|-------|------|-----------|
| `PreToolUse` | Before tool call | ✅ exit 2 or `{"decision":"block"}` |
| `PostToolUse` | After tool completes | ❌ |
| `PermissionRequest` | Permission decision needed | ✅ |
| `UserPromptSubmit` | User submits a message | ❓ (docs describe only adding context) |
| `Stop` | Agent wants to stop | ✅ |
| `SessionStart` | Session begins | ✅ locally (`block` refuses the session) |
| `SessionTitle` | Generated title is ready | ❌ |
| `PreCompact` | Before context compaction (CLI only) | ❓ |
| `SessionEnd` | Session ends | ❌ |
| `PostCompaction` | After context compaction; summary injected via stdin | ❌ |

**Hook types:** `command` (shell) or `prompt` (LLM evaluation)
**stdin:** JSON with `hook_event_name`, `tool_name`, `tool_input`
**stdout:** `{"decision": "approve|block", "reason": "..."}` (`deny` is not documented)
**Exit codes:** `0` = continue | `2` = block | other = error logged (fail-open)
**Env:** `DEVIN_PROJECT_DIR` set to project root

### Skills
- Global: `~/.config/devin/skills/<name>/`
- Project: `.devin/skills/<name>/`
- Format: Markdown + YAML frontmatter (`name`, `description`, `allowed-tools`, `triggers`)

---

## Aider

**Vendor:** Aider-AI | **Config format:** YAML | **Instruction file:** `CONVENTIONS.md` (or `.aider.conventions.md`)
**Sources:** https://aider.chat/docs/config/options.html [official] · https://aider.chat/docs/git.html [official] · https://github.com/Aider-AI/aider/issues/2045 [github — hooks feature request]

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.aider.conf.yml` | Global | User settings |
| `.aider.conf.yml` | Project | Project settings |
| `.env` | Project | Environment variables and API keys |
| `CONVENTIONS.md` | Project | Standing instructions and coding style conventions |

### Key Config Options
```yaml
model: claude-opus-4
editor-model: claude-haiku-4-5
auto-commits: true
lint-cmd: "eslint --fix"
test-cmd: "npm test"
watch-files: true
```

### Hooks
- **No native pre/post tool use hook system** — tracked in issue #2045.
- **Git hooks integration:** Runs with `--no-verify` by default to skip slow local pre-commit hooks, but auto-generates descriptive commit messages on edits.
- **Functional quality gates (lint/test hooks):** Triggers `lint-cmd` and `test-cmd` automatically after edits, feeds non-zero exit codes back to LLM context, and prompts self-correction.
- **Workaround:** Wrapper shell script around `aider` command-line utility.

### Built-in Tools (In-Chat Commands)
Instead of tool-calling loops, Aider implements terminal slash commands:
- `/add <file>`: Add files to chat session for editing
- `/drop <file>`: Remove files from chat session
- `/read-only <file>`: Load file as read-only context (uses prompt caching)
- `/ls`: List repository files
- `/diff`: Show active changes since last commit
- `/commit`: Manually commit active changes to Git
- `/run <cmd>` (alias `!`): Run shell command (can optionally feed stdout to chat)
- `/test <cmd>`: Run command, add output to chat only if command fails
- `/lint`: Run linter on active files and self-correct errors
- `/model <model>`: Switch model
- `/ask <query>`: Ask questions without editing files

---

## Pi Coding Agent

**Vendor:** earendil-works / can1357 | **Config format:** JSON (settings) + YAML (hooks)
**Sources:** https://pi.dev/packages/pi-yaml-hooks [official] · https://github.com/can1357/oh-my-pi/blob/main/docs/hooks.md [github] · https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent/docs/extensions.md [github]

### Config Files
| File | Scope |
|------|-------|
| `~/.pi/agent/settings.json` | Global |
| `.pi/settings.json` | Project |
| `hooks.yaml` | Hook config (via `pi-yaml-hooks` package) |
| `.pi/extensions/*.ts` | TypeScript extensions |

### Hook Events (via `pi-yaml-hooks` package)
| Event | When | Can Block |
|-------|------|-----------|
| `tool.before.*` | Before tool (glob matches tool name) | ✅ exit 2 |
| `tool.after.*` | After tool | ❌ |
| `file.changed` | File modified | ❌ |
| `session.created` | Session start | ❌ |
| `session.idle` | Session goes idle | ❌ |
| `session.deleted` | Session end | ❌ |
| `after_provider_response` | After provider HTTP response | ❌ |

**Hook actions:** `bash`, `tool`, `notify`, `confirm`, `setStatus`

### Skills
- Location: `~/.pi/agent/skills/*/SKILL.md`

---

## Trae / Trae CN

**Vendor:** ByteDance | **Config format:** JSON (hooks, MCP) + Markdown rules
**Sources:** https://docs.trae.ai/ide/agent [official] · https://docs.trae.ai/ide/rules [official] · https://github.com/bytedance/trae-agent [github]

### Config Files
| File | Scope |
|------|-------|
| `project_rules.md` | Project rules (Markdown) |
| `user_rules.md` | User rules |
| `.trae/mcp.json` | MCP servers |
| `.trae/hooks.json` / `~/.trae/hooks.json` | Hooks (`"version": 1`) |

### Hook Events (6)
`SessionStart` · `UserPromptSubmit` ✅ · `PreToolUse` ✅ · `PostToolUse` · `Stop` ✅ · `Notification`. Deny with exit 2, or nested `hookSpecificOutput.permissionDecision` on `PreToolUse`. Other exit codes fail open; `timeout` is in seconds (default 30). Hooks must be enabled in the IDE settings. Whether **Trae CN** ships them is ❓. See [`tools/trae/`](../tools/trae/).

### Skills
- Trae: `~/.trae/skills/*/SKILL.md`
- Trae CN: `~/.trae-cn/skills/*/SKILL.md`

---

## Google Antigravity

**Vendor:** Google | **Config format:** JSON / TOML | **Instruction file:** `.agents/rules/` and `.agents/workflows/`
**Sources:** https://antigravity.google/docs/home [official] · https://antigravity.google/docs/hooks [official] · https://discuss.ai.google.dev/t/does-antigravity-support-hooks-similar-to-the-hook-functionality-in-windsurf/121062 [community] · [installer-src] skill-path conventions

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.config/antigravity/config.toml` | Global | Model selection & API endpoints |
| `~/.gemini/antigravity-cli/settings.json` | Global | CLI interface settings |
| `~/.gemini/config/hooks.json` | Global | Global hooks configuration |
| `.agents/hooks.json` | Project | Project-specific hooks |
| `~/.gemini/config/mcp_config.json` | Global | Shared MCP configurations |

### Built-in Tools
| Tool | Description |
|------|-------------|
| `view_file` | Read and retrieve file contents |
| `replace_file_content` | Contiguous single-block file edits |
| `multi_replace_file_content` | Non-contiguous multiple-block file edits |
| `write_to_file` | Create new files |
| `list_dir` | List contents of a directory |
| `grep_search` | Search files for exact patterns |
| `run_command` | Execute shell/bash commands |
| `search_web` | Google web search |
| `read_url_content` | Fetch URL and convert HTML to markdown |

### Hook Events
> ❓ The Inspect / Decide / Transform taxonomy below comes from community write-ups [community]; it is not on the official hooks page (https://antigravity.google/docs/hooks/, fetched 2026-12-15).

Antigravity supports three categories of lifecycle hooks:
- **Inspect** (Read-Only, Non-Blocking)
- **Decide** (Read-Only, Blocking)
- **Transform** (Modifying, Blocking)

Execution order: **Decide → (tool runs) → Inspect**. ❓ The tool page finds the Transform step conditional and only community-sourced; don't rely on a fixed Transform stage.

| Event | When | Can Block | Notes |
|-------|------|-----------|-------|
| `SessionStart` | Session begins | ❌ | Can inject `injectSteps` |
| `PreToolUse` | Before a tool runs | ✅ | **exit 0** + `{"decision":"deny","reason":"..."}`. Exit 2 does **not** block |
| `PostToolUse` | After a tool completes | ❌ | Read-only |
| `PreInvocation` | Before calling the model | ✅ | For context/instruction injection |
| `PostInvocation` | After model calls finish | ❌ | |
| `Stop` | When the execution loop terminates | ✅ | |

**Input format:** JSON via stdin
**Stdin fields:** `toolCall.id`, `toolCall.name`, `toolCall.args`, `stepIdx`, plus `conversationId`, `workspacePaths`, `transcriptPath`, `artifactDirectoryPath` (shell tool: `run_command`, command in `args.CommandLine`)
**Exit codes:** `0` = stdout JSON is the decision | any non-zero (including `2`), timeout (default 30 s), missing binary, invalid JSON or unknown decision = execution failure, **fails open** for user/workspace hooks (only org-required `PreToolUse` hooks fail closed)
**Decisions:** `allow`, `auto_approve`, `deny`, `ask`, `force_ask`, `deny_unless_prior_grant`; also `overwrite` and `permissionOverrides`

**stdout response (block):**
```json
{
  "decision": "deny",
  "reason": "Security policy violation"
}
```

### Hook Config Format
```json
{
  "safety-gate": {
    "enabled": true,
    "PreToolUse": [
      {
        "matcher": "run_command",
        "hooks": [
          {
            "type": "command",
            "command": "./scripts/safety-check.sh"
          }
        ]
      }
    ]
  }
}
```

### Skills
- Global: `~/.gemini/skills/`
- Project: `.agents/skills/`
- Uses standard Markdown format with YAML frontmatter. Windows uses PowerShell.

---

## GitHub Copilot CLI / VS Code Chat

**Vendor:** GitHub/Microsoft | **Instruction file:** `.github/copilot-instructions.md`
**Sources:** https://docs.github.com/en/copilot/concepts/agents/hooks [official] · https://docs.github.com/en/copilot/reference/hooks-configuration [official] · https://docs.github.com/en/copilot/how-tos/copilot-sdk/use-hooks/pre-tool-use [official]

### Config Files
| File | Scope |
|------|-------|
| `.github/hooks/*.json` | Project (cloud agent reads only this) |
| `~/.copilot/hooks/` | Global user hooks |
| `.github/copilot/settings.json` | Inline hooks + settings |
| `~/.copilot/settings.json` | Global settings |

### Hook Events (14 events — official)
| Event | When | Can Block |
|-------|------|-----------|
| `preToolUse` | Before tool — can allow/deny/mutate args | ✅ |
| `postToolUse` | After tool — can modify result | Partial |
| `postToolUseFailure` | After tool fails | ❌ |
| `permissionRequest` | Before permission service — can approve/deny | ✅ |
| `agentStop` | Main agent finishes — can force another turn | ✅ |
| `subagentStop` | Subagent finishes — can force another turn | ✅ |
| `subagentStart` | Subagent starts | ❌ |
| `sessionStart` | Session start — can inject `additionalContext` | ❌ |
| `sessionEnd` | Session end | ❌ |
| `userPromptSubmitted` | After user input received | ❌ |
| `userPromptTransformed` | After the runtime rewrites the prompt into model-facing content (mutation only) | ❌ |
| `preCompact` | Before context compaction | ❌ |
| `notification` | On notification delivery | ❌ |
| `errorOccurred` | When an error occurs during agent execution; notification-only, no output processed | ❌ |

**Hook types:** `command` (bash/PowerShell), `http` (webhook), `prompt` (LLM, CLI-only)
**stdin:** JSON `{sessionId, timestamp, cwd, toolName, toolArgs}`
**stdout `preToolUse`:** `{permissionDecision, permissionDecisionReason, modifiedArgs, additionalContext}`
**stdout `agentStop`:** `{decision: "block|allow", reason}`
**Exit codes:** `0` = parse stdout | on `preToolUse`, `2`, any other non-zero exit, or a crash **denies** the call ("hook errored") even if stdout says allow; other events fail open | timeouts (`timeoutSec`, default 30) fail **open** on every event [official: https://docs.github.com/en/copilot/reference/hooks-reference, fetched 2026-12-15]
**Cloud agent:** Linux only; `permissionRequest` does not fire; `ask` treated as `deny`

### Built-in Tools (VS Code)
| Tool | Description |
|------|-------------|
| `run_in_terminal` | Execute terminal commands |
| `read_file` | Read files |
| `create_file` / `insert_edit_into_file` | Write/edit files |
| `list_directory` | List files |
| `get_errors` | Get editor diagnostics |
| `run_tests` | Run test suite |
| `web_search` | Web search |

---

## OpenCode

**Vendor:** OpenCode.ai | **Config format:** JSON + JS plugins
**Sources:** https://opencode.ai/docs/config/ [official] · https://opencode.ai/docs/agents/ [official] · https://github.com/sst/opencode [github]

### Config Files
| File | Scope |
|------|-------|
| `~/.config/opencode/opencode.json` | Global |
| `opencode.json` | Project |
| `.opencode/plugins/` | Local plugins |

### Hook Events (via plugins — 30+ events, dot-namespaced)

Plugins are async functions run on **Bun** that export a hooks object. All lifecycle control is via plugins; there is no standalone hook config key.

| Category | Events |
|----------|--------|
| **Tool** | `tool.execute.before` (blocking — `throw new Error(reason)`; V2: `ctx.tool.hook("execute.before")`, also throw) · `tool.execute.after` |
| **Session** | `session.created` · `session.updated` · `session.deleted` · `session.idle` · `session.error` · `session.compacted` · `session.diff` · `session.status` |
| **Message** | `message.updated` · `message.removed` · `message.part.updated` · `message.part.removed` |
| **File** | `file.edited` · `file.watcher.updated` |
| **Permission** | `permission.asked` · `permission.replied` |
| **LSP** | `lsp.updated` · `lsp.client.diagnostics` |
| **Shell / Command** | `command.executed` · `shell.env` |
| **TUI** | `tui.prompt.append` · `tui.command.execute` · `tui.toast.show` |
| **Install** | `installation.updated` |
| **Server** | `server.connected` |
| **Misc** | `todo.updated` |
| **Experimental** | `experimental.session.compacting` |

Specialized top-level hook keys (alongside event handlers):

| Hook Key | Purpose |
|----------|---------|
| `tool` | Define custom tools via `tool()` factory with Zod-based argument schemas |
| `stop` | Intercept agent termination attempts |
| `experimental.chat.system.transform` | Inject context into system prompt |

**Plugin config:** `"plugin": ["opencode-plugin-logger", "./plugins/my-plugin.js"]` in `opencode.json`, or drop files in `.opencode/plugins/` (auto-loaded). Plugins run on **Bun**, not Node.js.

### Skills
- Location: `~/.config/opencode/skills/*/SKILL.md`

---

## Cline

**Vendor:** Cline Bot Inc. | **Config format:** JSON + Markdown rules | **Instruction file:** `.clinerules` / `.clinerules/*.md` (project), `~/Documents/Cline/Rules/` (global)
**Sources:** https://docs.cline.bot [official] · https://docs.cline.bot/cline-cli/getting-started [official]
**Note:** doc-only pass (2026-08-15) — not yet sandbox live-verified.

### Config Files
| File / Directory | Scope | Purpose |
|---|---|---|
| `~/.cline/data/settings/global-settings.json` | Global | General settings |
| `~/.cline/data/settings/cline_mcp_settings.json` | Global | MCP server config (CLI and extension; `CLINE_MCP_SETTINGS_PATH` overrides) |

### Hook Events (docs: Unix-only, off by default)
| Event | When | Can Block |
|-------|------|-----------|
| `TaskStart` | New task starts | ✅ (`cancel: true`) in VS Code only |
| `TaskResume` | Task resumed | CLI/SDK only; not wired in the VS Code extension |
| `TaskCancel` | Task cancelled | ❌ |
| `TaskComplete` | Task marked complete | ❌ (runs after the task) |
| `TaskError` / `SessionShutdown` | Task fails / session shuts down | ❌ (CLI/SDK only) |
| `UserPromptSubmit` | Prompt submitted | ✅ in VS Code; ❌ in the CLI/SDK (output not collected) |
| `PreToolUse` | Before a tool executes | ✅ `cancel: true`, which stops the **whole run**, not one call |
| `PostToolUse` | After a tool completes | ❌ (informational) |
| `PreCompact` | Before context compaction | Accepted file name, but not wired in any host (source, 2026-12-22) |

Scripts live in `~/Documents/Cline/Hooks/<HookName>` (global) or `.clinerules/hooks/<HookName>` (project), named exactly after the event, executable, with a shebang line.

### Skills
- Location: `.clinerules/workflows/*.md` (Workflows / slash commands), `SKILL.md`-based Skills — see `tools/cline/README.md` for full detail.

---

## Kilo Code

**Vendor:** Kilo-Org | **Config format:** JSONC | **Instruction file:** `AGENTS.md` (plus `.claude/`/`.agents/` compat dirs)
**Sources:** https://kilo.ai/docs [official] · https://kilo.ai/docs/code-with-ai/platforms/cli [official]
**Note:** doc-only pass, re-verified 2026-08-15 — not yet sandbox live-verified. Config merge precedence (remote well-known → global → `KILO_CONFIG` env → project → `.kilo/` → `KILO_CONFIG_CONTENT` → managed/MDM, deep-merged) now confirmed.

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.config/kilo/kilo.json[c]` | Global | Settings, providers, MCP servers, agents |
| `./kilo.json[c]` or `./.kilo/` | Project | Overrides, takes precedence over global |
| `.kilo/agents/*.md` (project) / `~/.config/kilo/agents/` (global) | Project / Global | Markdown+YAML custom agent/mode definitions |

### Hooks — no exit-code contract; TypeScript Plugin API instead
| Hook / Event | When | Can Block |
|---|---|---|
| `event` | Fires for every internal bus event (session/message/tool/permission/file/LSP) | ❌ (observational) |
| `tool.execute.before` / `.after` | Intercept tool execution | ✅ (before) |
| `chat.message` / `.params` / `.headers` | Inspect/mutate outgoing chat request | ❌ (no block mechanism documented) |
| `permission.ask` | Custom permission decision | ✅ |
| `command.execute.before` | Before a **slash command** executes (not shell/bash) | ❌ (no block mechanism documented) |

### Skills
- Location: `~/.kilo/skills/<name>/`, `.kilo/skills/<name>/` (path forms documented inconsistently)

---

## Junie

**Vendor:** JetBrains s.r.o. | **Config format:** JSON | **Instruction file:** `.junie/AGENTS.md` (preferred), `.junie/guidelines.md` (legacy)
**Sources:** https://junie.jetbrains.com/docs/ [official] · https://junie.jetbrains.com/docs/junie-cli.html [official]
**Note:** doc-only pass, re-verified 2026-08-15 — not yet sandbox live-verified. Hooks are **confirmed CLI-only** (TUI and batch run them; since December 2026 the ACP host also runs `SessionStart`, `PreToolUse` and `SessionEnd`; the IDE plugin docs never mention a hook system).

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.junie/config.json` | Global | Default model/provider, flags, hook definitions |
| `.junie/config.json` | Project | Team-shared config; trusted projects only |
| `~/.junie/allowlist.json` | Global | Action Allowlist — commands that skip permission prompts |
| `.junie/mcp/mcp.json` / `~/.junie/mcp/mcp.json` | Project / Global | MCP server config |

### Hook Events
| Event | When | Can Block | Hosts |
|-------|------|-----------|-------|
| `SessionStart` | Session begins | ❌ | TUI, Batch, ACP |
| `ModelResolve` | Selecting a model for a workflow phase | ❌ | ❓ |
| `UserPromptSubmit` | Prompt submitted | ✅ | TUI only |
| `PreToolUse` | Before a tool executes | ✅ | TUI, Batch, ACP |
| `PostToolUse` | After a tool call succeeds | ❌ (feedback only) | TUI, Batch |
| `PermissionRequest` | Permission dialog shown | ✅ | TUI, Batch |
| `Stop` | Before task submission finalized | ✅ | TUI, Batch |
| `StopFailure` | LLM/API call fails | ❌ | TUI, Batch |
| `SessionEnd` | Session terminates | ❌ | TUI, Batch, ACP |

Project-local hook config is **ignored by default** for security — hooks must come from user-scope/global config.

---

## Grok Build

**Vendor:** xAI | **Config format:** TOML | **Instruction file:** `AGENTS.md` (Claude Code `CLAUDE.md` compat ❓ scope unconfirmed)
**Sources:** https://docs.x.ai/build/overview [official] · https://github.com/xai-org/grok-build [github]
**Note:** doc-only pass (2026-08-15) — not yet sandbox live-verified.

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.grok/config.toml` | Global | Model/API config, MCP servers, UI prefs, skills/plugins paths |
| `.grok/config.toml` | Project | Limited to MCP servers, plugins, permission rules |
| `~/.grok/managed_config.toml` | Enterprise | Admin-served defaults |
| `~/.grok/requirements.toml` | Policy | Highest-precedence policy pins |

### Hook Events
| Event | When | Can Block |
|-------|------|-----------|
| `SessionStart` / `SessionEnd` | Session lifecycle | ❌ |
| `UserPromptSubmit` | Prompt submitted | ✅ exit 2, or `{"decision":"block"}` |
| `PreToolUse` | Tool about to run | ✅ exit 2, or `{"decision":"deny"}` |
| `PostToolUse` / `PostToolUseFailure` | Tool call completes/fails | ❌ |
| `PermissionDenied` | Permission system denies a tool call | ❌ |
| `Stop` / `StopFailure` | Turn ends (normal/API error) | ❌ |
| `Notification` | Agent sends a notification | ❌ |
| `SubagentStart` / `SubagentStop` | Subagent lifecycle | ❌ |
| `PreCompact` / `PostCompact` | Context compaction | ❌ |

Managed via `/hooks` in the TUI; discovered from `~/.grok/hooks/`, project `.grok/hooks/`, and enabled plugins.

---

## Muse Code

**Vendor:** Meta (Meta Superintelligence Labs) | **Config format:** JSON | **Instruction file:** `AGENTS.md` (preferred), `CLAUDE.md` (fallback)
**Sources:** https://developer.meta.com/ai/products/muse-code/ [official] · https://dev.meta.ai/docs/muse-code [official, partially unreachable]
**Note:** doc-only pass, re-verified 2026-08-15 — not yet sandbox live-verified. Hooks/MCP reference sub-pages are reachable via a `.md` URL suffix (e.g. `/docs/muse-code/extending.md`); all specifics below are now confirmed.

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.config/muse/settings.json` | Global | Model defaults, terminal UI prefs, tool/MCP config (`mcp_servers` block), `hooks` block; requires `"schema_version": 1` |
| `.muse/hooks.json` | Project | Project-scoped hook definitions |
| `.agents/memory/MEMORY.md` + topic files | Project | Persistent project memory system |

### Hook Events (17)
| Event | Notes |
|-------|-------|
| `SessionStart` | |
| `UserPromptSubmit` | |
| `PreToolUse` | |
| `PermissionRequest` | |
| `PostToolUse` | |
| `PostToolUseFailure` | |
| `PostToolBatch` | Can block the batch |
| `PreLLMCall` | |
| `PostLLMCall` | |
| `PreCompact` | |
| `PostCompact` | |
| `SubagentStart` | |
| `SubagentStop` | |
| `Notification` | |
| `Stop` | |
| `StopFailure` | |
| `SessionEnd` | Observational |

JSON fixture shape: `{"event": ..., "stdin": {}}`. Loaded from `.muse/hooks.json` (project), `settings.json` → `hooks` block (user), or a `managed_hooks_path`-pointed file. `muse exec` exit codes: `0`/`1`/`2`/`130`/`143`.

### MCP
Config in `~/.config/muse/settings.json` → `mcp_servers` block (user) or `.mcp.json` (project). No server loads in an untrusted workspace. Transports: `stdio`, `streamable_http` (no `sse`). Fields: `enabled`, `mode` (default `required`), `framing`.

### Skills
- Location: built-in, `$XDG_CONFIG_HOME/muse/skills` / `~/.agents/skills` (user), `<repo>/.agents/skills/<id>/SKILL.md` (project); also scans `.codex/skills`/`.claude/skills` for interop.

---

## DeepSeek Harness

**Vendor:** DeepSeek | **Config format:** YAML (Cordis profile → bundle → patch) | **Instruction file:** `AGENTS.md` (also `CLAUDE.md`)
**Sources:** https://deepseek.com/harness/en/ [official] · https://github.com/deepseek-ai/deepseek-harness [github]
**Note:** doc-only pass (2026-08-15) — v0.1 developer preview released 2026-08-13, only 2 days before this write-up; not sandbox live-verified.

### Config Files
DeepSeek Harness composes config via a layered Cordis **profile → bundle → patch** model rather than a single settings file (`package.json` `dsh` field points at profile/bundle; `<profile>/cordis.patch.yml` layers user patches).

### Hooks — native Cordis typed plugin-event system, not shell-script hooks
Bridge plugins translate other tools' hook formats onto Cordis interception points:
| Bridge | Source format | Coverage |
|--------|---------------|----------|
| `@deepseek-ai/dsh-hooks-claude-code` | Claude Code `hooks.json` | 7 of ~30 Claude Code events (`SessionStart`, `UserPromptSubmit`, `PreToolUse`, ...) |
| `@deepseek-ai/dsh-hooks-codex` | Codex-style hooks | 5 events: `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop` |

### MCP
Via `@deepseek-ai/dsh-mcp-client` plugin (one plugin instance = one MCP server, mounted in `cordis.yml`). Transports: `stdio`, `streamable-http`.

---

## jcode

**Vendor:** Solo Systems (YC-backed) | **Config format:** TOML | **Instruction file:** `AGENTS.md` (also `CLAUDE.md`)
**Sources:** https://jcode.sh [official] · https://jcode.sh/docs [official, several stub subpages] · https://github.com/1jehuang/jcode [github]
**Note:** doc-only pass (2026-08-15) — not yet sandbox live-verified.

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.jcode/config.toml` | Global | Providers, display, hooks, terminal spawn, safety rules |
| `~/.jcode/mcp.json` / `.jcode/mcp.json` | Global / Project | MCP server definitions |

### Hook Events (`docs/HOOKS.md`)
| Event | When | Can Block | Type |
|-------|------|-----------|------|
| `session_start` | Session becomes active | ❌ | Observer (fire-and-forget) |
| `session_end` | Session closes normally | ❌ | Observer |
| `turn_end` | Agent turn completes | ❌ | Observer |
| `post_tool` | After every tool call | ❌ | Observer |
| `pre_tool` | Before every tool call | ✅ (exit 2, or exit 0 + deny JSON) | Gate (synchronous) |
| `pre_tool_transform` | Before input is validated | ❌ (can replace the input) | Transformer (synchronous) |
| `post_tool_feedback` | After every successful tool call | ❌ (stdout appended to the result) | Feedback (synchronous) |
| `turn_start` | Agent turn starts | ❌ | Observer |

Hooks run external commands directly (not through a shell), communicating via env vars + JSON payload. A separate **spawn hook** (`[terminal] spawn_hook`) controls headed-window placement only — it does not gate agent behavior.

---

## Paseo

**Vendor:** Paseo (getpaseo) | **Config format:** JSON | **Instruction file:** none of its own (each launched agent reads its own `CLAUDE.md`/`AGENTS.md`)
**Sources:** https://paseo.sh/docs [official] · https://paseo.sh/docs/plugins/v0.8 [official] · https://github.com/getpaseo/paseo [github]
**Note:** doc-only pass (2026-09-10), v0.8.0 — not yet sandbox live-verified. **Orchestrator, not an agent:** a daemon that launches Claude Code, Codex, Copilot, OpenCode, Pi natively plus 35+ ACP agents; no model or file/shell tools of its own.

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.paseo/config.json` | Global (daemon) | Listen address, hostnames, MCP, `agents.providers`, worktrees, features, logging, voice |
| `$PASEO_HOME/worktrees/` | Global | Default root for Paseo-managed git worktrees |

Precedence: defaults → `config.json` → env vars → CLI flags; list fields append. `paseo reload` applies runtime-safe changes, `paseo daemon restart` for the rest.

### Hook Events (TypeScript plugins, `index.server.ts`)
Registered with `server.addHook(name, handler)` (0.14+) on the daemon — **agent-lifecycle granularity, not per-tool-call**. Individual tool calls must still be intercepted with the underlying agent's own hooks. `server.on()` / `server.before()` and the eleven v0.8 names are deprecated, for removal after 2027-04-30.

The docs list 23 hooks: `.before` hooks mostly wait and can rewrite or refuse the request (throw), `.after` hooks notify. Unreleased `main` has 27, adding `agent.message.before` and three `access.*.before` gates. The full table is in [`tools/paseo/`](../tools/paseo/).

Handlers have a 30 s timeout. Plugin server code runs **unsandboxed as the daemon user**.

### MCP
Both directions. The daemon **serves** an orchestration catalog (`daemon.mcp.enabled`, default `true`; `injectIntoAgents`, default `false`) covering agents, workspaces, workspace scripts, terminals, schedules/heartbeats, profiles, providers, permissions, voice. Narrow it per provider with `agents.providers.<id>.paseoTools` (`enabled: false` or `disabledTools`). It also **injects** `mcpServers` into launched agents' own configs via config, profiles, or the `agent.create` hook.

---

## QM (Quartermaster)

**Vendor:** Y Combinator (yc-software) | **Config format:** JSONC + env | **Instruction file:** ❓ not confirmed for deployed agents (repo's own `AGENTS.md`/`CLAUDE.md` is contributor-facing only)
**Sources:** https://github.com/yc-software/qm [github] · https://qm.ycombinator.com [official]
**Note:** doc-only pass (2026-08-15) — not yet sandbox live-verified. Self-hosted service, not a local CLI.

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `qm.config.jsonc` | Deployment | Main deployment configuration |
| `.env` | Deployment | Secrets/runtime settings (`HARNESS`, `HARNESS_SECURITY_POSTURE`, `ORG_ID`, Slack tokens, etc.) |
| `deploy/layers/<org>/` | Org | Org customization layer, isolated from upstream |

### Hooks — none shipped; security postures instead
No `PreToolUse`/`PostToolUse`-style event API. Interception is via:
- **Security postures** (`HARNESS_SECURITY_POSTURE`): `strict` (human approval required), `auto` (default — screens external content), `dangerous` (no screening)
- **Command policy**: per-sandbox-tool `approvals` field in `sandbox/tools/<id>/tool.json`
- **Approval is human-only by design** — kept out of the agent's self-API to block prompt-injection self-approval

### MCP
First-class MCP client support, **admin-registered org-wide** (not per-user). Auth modes: `none`, `bearer`, `client-credentials`, `oauth-user`, `organization`.

---

## oh-my-pi (omp)

**Vendor:** can1357 (community) | **Config format:** YAML | **Instruction file:** `AGENTS.md` + inherited formats (Cursor MDC, Cline `.clinerules`, Copilot `applyTo`, …)
**Sources:** https://omp.sh [official] · https://github.com/can1357/oh-my-pi [github]
**Note:** live-verified on st3ve 2026-09-10 (install, agentic `-p` runs, MCP substitution). Fork of Pi.

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.omp/agent/config.yml` | Global | Default model selector, agent settings |
| `~/.omp/agent/models.yml` | Global | Custom provider/model declarations |
| `~/.omp/agent/agent.db` | Global | Session/state store (SQLite) |
| `~/.omp/logs/` | Global | Logs + `*-audit.json` audit sidecar |
| `.omp/hooks/pre/*.ts` | Project | Hook/extension factories |
| `.omp/mcp.json` / `~/.omp/agent/mcp.json` | Project / Global | Native MCP files (omp writes here) |
| `.mcp.json` | Project | Portable fallback MCP servers — **loaded with no trust prompt** |

Also inherits rules, skills, and MCP servers from `.claude`, `.cursor`, `.windsurf`, `.gemini`, `.codex`, `.cline`, `.github/copilot`, `.vscode` on first run.

### Built-in Tools
`bash` · `read` · `write` · `grep` · `todo` (all ✅ live-observed) · `edit` · `glob` · `find` · `eval` · `ask` · `task` · `web_search` · `lsp` · `debug` · `learn` · `manage_skill` and others. The closed list (30 names on 2026-12-22) is `packages/coding-agent/src/tools/builtin-names.ts`; `orchestrate` and `workflowz` are not in it.

### Hooks — TypeScript modules, not shell commands
`--hook` is an alias for `--extension`. A hook module default-exports a factory taking a `HookAPI`; handlers bind via `pi.on(...)` to the runtime event bus.

| Event | Can Block? |
|-------|-----------|
| `tool_call` | ✅ — `return { block: true, reason }` |

`docs/hooks.md` lists 26 events and the extension API has more; see [`tools/oh-my-pi/`](../tools/oh-my-pi/). A `tool_call` handler that throws or exceeds its budget (default 30 s) blocks the call. There is no stdin-JSON/exit-code contract to normalize against.

### Permissions / Tool Control
`--tools=<list>` allowlist · `--no-tools` · `--no-lsp` · `--no-pty`. **Full MCP-only substitution live-confirmed** via `--tools` with only `mcp__*` names.

### MCP
Tools exposed as `mcp__<server>_<tool>`, hyphens rewritten to underscores (`weather-svc` → `mcp__weather_svc_get_forecast`). No trust gate.

---

## Codewhale

**Vendor:** codewhale-hq (community, ex-Hmbown) | **Config format:** TOML (+ JSON for MCP) | **Instruction file:** `AGENTS.md` (`codewhale init`)
**Sources:** https://github.com/codewhale-hq/Codewhale [github] · https://codewhale.net [official]
**Note:** live-verified on st3ve 2026-09-10 (install, agentic `exec --auto` runs, MCP substitution).

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.codewhale/config.toml` | Global | Provider, auth mode, hooks, telemetry |
| `~/.codewhale/mcp.json` | Global | MCP servers (own file; `mcp init` templates it) |
| `~/.codewhale/secrets/secrets.json` | Global | File-based secret store |
| `~/.codewhale/builtin-plugins/` | Global | Bundled plugins (ships `computer-use`) |

Credential lookup order: **config → secret store → env**.

### Built-in Tools
`bash` · `read` · `write` · `tool_search` (✅ live-observed) · `exec_shell` (doc). ❓ Two spellings for the shell tool — hooks gate on `exec_shell`, the runtime emitted `bash`.

### Hooks — 16 events, full set in the TUI only
Shell commands via `[[hooks.hooks]]` in `config.toml`. `codewhale exec` fires nothing unless you pass `--hooks`, which enables `tool_call_before` (root agent only) and `shell_env`. Runtime API threads fire those plus `tool_call_after` and `on_error`.

| Event | Can Block / Steer? |
|-------|-------------------|
| `tool_call_before` | ✅ allow / deny / ask, rewrite input, add context |
| `message_submit` | ✅ replace or block the text |
| `shell_env` | ✅ contributes env vars |
| `session_start` `session_end` `turn_end` `tool_call_after` `mode_change` `on_error` `subagent_spawn` `subagent_complete` `session_idle` `session_error` | observer |

⚠️ `background = true` makes a gate **silently inert**. ⚠️ `[hooks].default_timeout_secs` *overrides* per-hook `timeout_secs`. The table above is not the full list; see [`tools/codewhale/`](../tools/codewhale/).

### Permissions / Tool Control
**Native tool disablement not possible** — MCP is strictly additive (binary search: no `disable_builtin`/`available_tools`/`excluded_tools`; `enabled_tools`/`disabled_tools` are per-MCP-server only). `codewhale sandbox check` evaluates approval policy (`--ask unless-trusted|on-failure|on-request|never`).

### MCP
`mcp list|init|connect|tools|add|login|logout|remove|enable|disable|validate|add-self`. Tools named `mcp_<server>_<tool>` (hyphens preserved). No trust gate.

---

## Reasonix (DeepSeek-Reasonix)

**Vendor:** ESEngine (community) | **Config format:** TOML (+ JSON for hooks) | **Instruction file:** `AGENTS.md`
**Sources:** https://github.com/esengine/DeepSeek-Reasonix [github] · http://reasonix.io [official]
**Note:** live-verified on st3ve 2026-09-10 (install, agentic `-p` runs, MCP substitution).

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.reasonix/config.toml` | Global | Providers, plugins, UI, tools, skills, sandbox, permissions, bot, agent |
| `~/.reasonix/.env` | Global | Provider credentials (**secrets never in config.toml**) |
| `~/.reasonix/settings.json` | Global | Hooks |
| `<workspace>/.reasonix/settings.json` | Project | Hooks (loaded **before** global) |
| `./reasonix.toml` | Project | Config overrides |
| `~/.reasonix/skills/`, `~/.reasonix/commands/` | Global | Skills, slash commands |

Resolution: **flag > `./reasonix.toml` > `~/.reasonix/config.toml` > defaults.** `REASONIX_HOME` relocates everything. Provider entries name the credential var in `api_key_env`; saved credential vars are stripped from model-controlled child environments and the global `.env` is hidden from the agent's own file readers.

### Built-in Tools
`bash` · `read_file` · `write_file` · `use_capability` (all ✅ live-observed) · `edit_file` / `multi_edit` / `move_file` (doc).

### Hooks — 14 events, Claude event names but an exit-code contract
`SessionStart` · `SessionEnd` · `UserPromptSubmit` ✅ · `PreToolUse` ✅ · `PermissionRequest` · `PostToolUse` · `PostToolUseFailure` · `PostLLMCall` · `PreCompact` · `Stop` · `StopFailure` · `SubagentStart` · `SubagentStop` · `Notification`. On `PreToolUse` and `UserPromptSubmit`, exit 2, a timeout or a spawn error blocks. A stdout JSON deny is ignored for native hooks and honoured only for hooks imported in Claude format (source).

Project hooks run before global; the first blocking hook stops the rest. ⚠️ Requires a **restart** — `/new` does not re-read hook config. Inspect with `reasonix hook list|status --json`.

### Permissions / Sandbox
```toml
[permissions]
mode = "ask"          # ask|allow|deny — writer fallback; precedence deny > ask > allow > fallback
[sandbox]
bash = "enforce"      # enforce|off
```
⚠️ **Fails closed**: with `bash = "enforce"` and no usable OS sandbox, bash is refused outright. `bubblewrap` alone is insufficient on Ubuntu 24.04 (`apparmor_restrict_unprivileged_userns=1`). CLI: `--permission-mode ask|acceptEdits|yolo`, `--allowed-tools`.

⚠️ Live-confirmed asymmetry: in `ask` mode an **MCP tool call ran with no prompt** while native `bash` was refused — MCP tools aren't writers for the `mode` fallback. Gate them with explicit `deny`/`ask` rules (matching the **bare** tool name).

### MCP
`[[plugins]]` entries, `type` = `stdio`/`http`/`sse`, `${VAR}` expansion in `command`/`args`/`env`/`url`/`headers`. No trust gate. Native disablement via `[tools] enabled = [...]` allowlist — ✅ live-confirmed.

---

## MiMo Code

**Vendor:** Xiaomi | **Config format:** JSONC (OpenCode schema) | **Instruction file:** `AGENTS.md` (+ `checkpoint.md`)
**Sources:** https://github.com/XiaomiMiMo/MiMo-Code [github] · https://mimo.xiaomi.com/mimocode [official]
**Note:** live-verified on st3ve 2026-09-10. **Confirmed an OpenCode fork** — `mimo mcp list` reports its config source as `opencode:~/.config/mimocode`.

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.config/mimocode/mimocode.jsonc` | Global | Main config: `mcp`, `tools`, providers (OpenCode schema) |
| `~/.config/mimocode/node_modules/` | Global | Plugins, installed as real npm modules |
| `.mimocode/skills/<name>/SKILL.md` | Project | Project skills (override builtins by name) |
| `~/.claude/skills/`, `~/.opencode/skills/` | Global | Personal skill dirs discovered from *other* agents |

### Built-in Tools
Default mode on current `main`: `bash` · `read` · `write` · `edit` · `glob` · `grep` · `webfetch` · `task` and others. **Codex mode** (opt-in, `MIMOCODE_CODEX_MODE=true` or a `codex` session harness): `exec` · `exec_command` · `apply_patch`, which is what the 2026-09-10 live run observed.

### Hooks — in source, undocumented
OpenCode-style plugin hooks (`tool.execute.before` / `.after`) for npm plugins (`mimo plugin <module>`) and file hooks; see [`tools/mimo-code/`](../tools/mimo-code/). `--pure` runs without external plugins. The builtin `evolve` skill references internal "behavior hooks" but no external hook config surface is documented.

### Permissions / Tool Control
OpenCode-style `"tools": {"exec": false, "exec_command": false, "bash": false}` in `mimocode.jsonc` — ✅ live-confirmed to block shell execution. Name both modes' tools, or the other mode keeps its shell. Skill control via `MIMOCODE_DISABLE_BUILTIN_SKILLS`, `MIMOCODE_DISABLE_OFFICIAL_SKILLS`, `MIMOCODE_DISABLE_SLASH_SKILLS`.

### Agents
Three primary agents — **build**, **plan**, **compose** — switched with `Tab`. ⚠️ **Mode locks after the first message**; Compose is fully isolated once entered. Subagents are created on demand, share session context, run in parallel.

### MCP
`mcp` key in `mimocode.jsonc` (`{type:"local", command:[...], enabled}`). `mimo mcp add` is **TUI-interactive only** — no non-interactive flags. OAuth per server: `mcp auth|logout|debug`. No trust gate.

---

## Prime Agent

**Vendor:** Prime Intellect | **Config format:** ❓ (capability packages) | **Instruction file:** `AGENTS.md` / `CLAUDE.md`
**Sources:** https://github.com/PrimeIntellect-ai/prime-agent [github] · https://app.primeintellect.ai/prime-agent [official]
**Note:** live-verified on st3ve 2026-09-10 (install, agentic `-p` runs, MCP substitution).

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.prime/agent/settings.json` | Global | Settings, with MCP servers under `mcpServers` (`PRIME_AGENT_CODING_AGENT_DIR` relocates it; from source, 2026-12-22) |
| `AGENTS.md` / `CLAUDE.md` | Project | Instruction files (`-nc` disables discovery) |

### Built-in Tools
**`ipython` — and only `ipython`.** A persistent Python REPL is the entire tool surface: file ops, shell, MCP calls, subagents (`rlm(...)`), and context management all happen as code inside it. A five-part task emitted exactly one tool name.

⚠️ For an interception layer this means there is no `file_write`/`shell`/`network`/`subagent_spawn` event to gate — all signal lives in the **code string**, and tool-name allowlisting is inert.

### Hooks — none shipped
Capability packages instead: `prime-agent package <install|remove|list|update>`, providing extensions, skills, prompts, and themes. Per-run: `--skill`, `-ns`, `--prompt-template`, `-np`, `--theme`, `--no-themes`. The 0.9.x flags `-e` and `-ne` are not parsed by the current Rust CLI.

### Permissions / Tool Control
`-t/--tools <list>` allowlist · `-nt` (all tools off) · `-nbt` (built-ins off) — both ✅ live-confirmed **by filesystem side-effect** on 0.9.4. ⚠️ The current Rust CLI does not parse any of them (source, 2026-12-22).

⚠️ **Safety-relevant:** with `-nbt` the agent **falsely claimed success**, reporting a file as created and verified when nothing was written to disk. Verify effects, not narration.

⚠️ Vendor states the worker/kernel processes are **not a security sandbox**; it fails open by design.

### MCP
`prime-agent mcp <add|list|get|remove>`. Stdio form: `mcp add <name> [--cwd D] [--env C=S] -- <cmd> [args...]` (`--command` is rejected). No trust gate. MCP calls surface inside the `ipython` REPL, not as distinct tool names.

---

## Tau

**Vendor:** Hugging Face | **Config format:** TOML | **Instruction file:** `AGENTS.md` (+ `.tau/`, `.agents/`)
**Sources:** https://github.com/huggingface/tau [github] · http://twotimespi.dev [official]
**Note:** live-verified on st3ve 2026-09-10. A Python port of Pi.

### Config Files
| File | Scope | Purpose |
|------|-------|---------|
| `~/.tau/catalog.toml` | Global | Custom provider/model catalog |
| `~/.tau/sessions/<slug>/` | Global | Durable JSONL sessions with resume + branching |
| `~/.tau/extensions/` | Global | Installed extensions (`~/.tau/state/extensions/` holds built-in extensions' state) |
| `.tau/`, `.agents/` | Project | Project resources |

### Built-in Tools
`bash` · `read` · `write` (all ✅ live-observed) · `edit` (source). The minimal Pi core — no `grep`/`todo`/`task` layer. ⚠️ Session records carry both `"name"` and `"toolName"` for the same call.

### Hooks — in-process Python
Extensions register handlers with `tau.on(...)`; `tool_call` can block and a handler that raises blocks too. No shell-command hooks. Install with `tau install SOURCE [--force]` from a local path or Git source, with no documented sandbox or review gate.

### Permissions / Tool Control
❓ No documented tool-disablement flag. `-t/--thinking <level>` sets reasoning depth per run.

### MCP
❌ **None** — live-confirmed: no `tau mcp` subcommand, nothing in `--help` as of 0.4.2. Tool substitution is therefore not reachable on this host.

---

## Azure SRE Agent

**Vendor:** Microsoft (Azure) | **Config format:** YAML (portal / REST API v2) | **Instruction file:** `spec.instructions` field (no repo file)
**Sources:** https://learn.microsoft.com/en-us/azure/sre-agent/agent-hooks [official] · https://learn.microsoft.com/en-us/azure/sre-agent/create-manage-hooks-ui [official] · https://learn.microsoft.com/en-us/azure/sre-agent/tutorial-agent-hooks [official]

Hosted cloud service — **no local config file**. Hooks are edited in the portal (**Build + setup → Extensions → Hooks** at agent level, or **Agent Canvas → Custom agent → Manage Hooks** at custom-agent level) or via REST API v2 (`PUT /api/v2/extendedAgent/agents/{agentName}`). Agent-level and custom-agent-level hooks can coexist; when both match an event, both run and **agent-level fires first**.

### Hook Events
| Event | When | Can Block |
|-------|------|-----------|
| `Stop` | Agent is about to return its final response | ✅ — reject (with `reason`) to force continuation |
| `PostToolUse` | A tool finishes executing successfully | ⚠️ withholds the result or injects `additionalContext`; the command **has already run**, so this is not a pre-tool block (there is none) |

**Hook types:** `prompt` (LLM evaluation, uses `$ARGUMENTS` for context injection) or `command` (bash/Python in a sandboxed code interpreter).
**Input format:** JSON — prompt hooks via `$ARGUMENTS`, command hooks via stdin. `execution_summary` is a file path to the transcript (prompt hooks additionally get `ReadFile`/`GrepSearch` tools).
**Universal stdin fields:** `hook_event_name`, `agent_name`, `current_turn`, `max_turns`, `execution_summary`
**Stop adds:** `final_output`, `stop_hook_active`, `stop_rejection_count`
**PostToolUse adds:** `tool_name`, `tool_input`, `tool_result`, `tool_succeeded`
**Exit codes (command hooks):** `0` no output = allow | `0` + JSON = parse decision | `2` = block (stderr = reason) | other = falls back to `failMode`

**stdout response (simple / expanded):**
```json
{"ok": false, "reason": "Please include more details."}
{"decision": "block", "reason": "Dangerous command detected."}
{"decision": "allow", "hookSpecificOutput": {"additionalContext": "Tool audit logged."}}
```
> For `Stop` hooks, a rejection without a `reason` is treated as approval.

**Config options:** `type` (default `prompt`), `prompt`, `command`, `script`, `matcher` (regex, required for `PostToolUse`; anchored `^(pattern)$`, case-sensitive; `*` = all), `timeout` (default `30`, max `300`), `failMode` (default `allow`), `model` (default `ReasoningFast`), `maxRejections` (1–25, default `3`; prompt-type `Stop` hooks only).

### Hook Config Format (YAML)
```yaml
api_version: azuresre.ai/v2
kind: ExtendedAgent
metadata:
  name: my_hooked_agent
spec:
  hooks:
    Stop:
      - type: prompt
        prompt: |
          Check the response is complete. $ARGUMENTS
        timeout: 30
    PostToolUse:
      - type: command
        matcher: "Bash|ExecuteShellCommand"
        failMode: block
        script: |
          #!/usr/bin/env python3
          import sys, json
          ctx = json.load(sys.stdin)
          print(json.dumps({"decision": "allow"}))
```

**Model tiers (prompt hooks):** Reasoning · Fast Reasoning (default) · General Purpose · Fast · Long Context
**Limits:** script ≤ 64 KB · timeout 1–300 s · shebangs `#!/bin/bash`, `#!/usr/bin/env python3` · sandboxed code interpreter

# Activity → Agent Matrix

Every activity and which agents support it natively (built-in tools, no MCP required).

> Data sourced from official docs where available. See each tool's README for per-source citations. Key official sources used: [Codex tools](https://developers.openai.com/codex/cli/features) · [Gemini CLI tools](https://google-gemini.github.io/gemini-cli/docs/tools/) · [Kiro CLI tools](https://kiro.dev/docs/cli/reference/built-in-tools/) · [Kimi Code agents](https://moonshotai.github.io/kimi-cli/en/customization/agents.html) · [Factory Droid droids](https://docs.factory.ai/cli/configuration/custom-droids) · [Hermes tools](https://hermes-agent.nousresearch.com/docs/reference/tools-reference) · [Cursor tools](https://cursor.com/docs/agent/tools) · [VS Code Copilot](https://code.visualstudio.com/docs/copilot/agents/overview)

Legend: ✅ Built-in | 🔌 Via MCP | ⚠️ Partial/Limited | ❌ Not supported | ❓ Unknown

> **Notes:** OpenClaw is a gateway/routing product (not a standalone coding agent) — its tool capabilities are mediated through gateway-attached agents. Kiro is an Amazon/AWS product (not an independent vendor). Google Antigravity is Generally Available (not Preview). Pi Agent MCP support and subagent spawning require extensions (`pi-yaml-hooks` package or TypeScript extensions), not built-in.

---

## File Operations

| Activity | Claude Code | Codex | Gemini CLI | Kiro CLI | Kimi Code | Factory Droid | Hermes | Pi Agent | OpenClaw | Devin | Cursor | OpenCode | Aider | GitHub Copilot |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Read file | ✅ Read | ✅ read_file | ✅ read_file | ✅ read | ✅ ReadFile | ✅ Read | ✅ read_file | ✅ read_file | ✅ read | ✅ Read | ✅ Read files | ✅ read | ✅ (chat) | ✅ read_file |
| Read multiple files | ✅ Read (loop) | ✅ multi_tool_use | ✅ read_many_files | ✅ read | ✅ ReadFile | ✅ Read | ✅ read_file | ✅ read_file | ✅ read | ✅ Read | ✅ Read files | ✅ read | ✅ | ✅ |
| Read images | ✅ Read | ⚠️ | ✅ read_file | ✅ read | ✅ ReadMediaFile | ❌ | ✅ vision_analyze | ✅ | ❓ | ✅ | ✅ | ❓ | ❌ | ✅ |
| Read PDF | ✅ Read | ❌ | ✅ read_file | ✅ read | ✅ ReadFile | ❌ | ✅ | ✅ | ❓ | ✅ | ❌ | ❓ | ❌ | ❌ |
| Read video/audio | ❌ | ❌ | ✅ read_file | ❌ | ✅ ReadMediaFile | ❌ | ✅ video_analyze | ❌ | ❓ | ❓ | ❌ | ❓ | ❌ | ❌ |
| Write/create file | ✅ Write | ✅ write_file | ✅ write_file | ✅ write | ✅ WriteFile | ✅ Create | ✅ write_file | ✅ write_file | ✅ write | ✅ Write | ✅ Edit files | ✅ write | ✅ (diff) | ✅ create_file |
| Edit/patch file | ✅ Edit/MultiEdit | ✅ apply_patch | ✅ replace | ✅ write | ✅ Edit | ✅ Edit/ApplyPatch | ✅ patch | ✅ edit_file | ✅ edit | ✅ Edit | ✅ Edit files | ✅ edit | ✅ (diff) | ✅ insert_edit |
| List directory | ✅ LS | ✅ read_file | ✅ list_directory | ✅ read (dirs) | ✅ Glob | ✅ LS | ✅ search_files | ✅ ls | ✅ ls | ✅ LS | ✅ Search | ✅ ls | ❌ | ✅ list_directory |
| Pattern match files | ✅ Glob | ❌ | ✅ glob | ✅ glob | ✅ Glob | ✅ Glob | ✅ search_files | ✅ glob | ✅ glob | ✅ Glob | ✅ Search files | ✅ glob | ❌ | ✅ |
| Search file content | ✅ Grep | ❌ | ✅ grep_search | ✅ grep | ✅ Grep | ✅ Grep | ✅ search_files | ✅ grep | ✅ grep | ✅ Grep | ✅ Semantic search | ✅ grep | ❌ | ✅ |
| Apply unified diff | ❌ | ✅ apply_patch | ❌ | ❌ | ❌ | ✅ ApplyPatch | ✅ patch | ❌ | ✅ apply_patch | ❌ | ❌ | ❌ | ✅ (native) | ❌ |
| Watch files (auto-rebuild) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ⚠️ --watch-files | ❌ |

---

## Shell & Execution

| Activity | Claude Code | Codex | Gemini CLI | Kiro CLI | Kimi Code | Factory Droid | Hermes | Pi Agent | OpenClaw | Devin | Cursor | OpenCode | Aider | GitHub Copilot |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Run shell command | ✅ Bash | ✅ shell | ✅ run_shell_command | ✅ shell | ✅ Bash | ✅ Execute | ✅ terminal | ✅ bash | ✅ exec | ✅ exec | ✅ Run shell | ✅ bash | ⚠️ via lint/test | ✅ run_in_terminal |
| Long-lived / PTY session | ❌ | ✅ exec_command | ❌ | ❌ | ❌ | ❌ | ✅ process_manage | ❌ | ✅ process | ❌ | ❌ | ❌ | ❌ | ❌ |
| Feed stdin to process | ❌ | ✅ write_stdin | ❌ | ❌ | ❌ | ❌ | ✅ process_manage | ❌ | ❌ | ✅ write_to_process | ❌ | ❌ | ❌ | ❌ |
| Manage background process | ❌ | ❌ | ✅ list_background_processes | ❌ | ✅ TaskList/TaskStop | ❌ | ✅ process_manage | ❌ | ✅ process | ❌ | ❌ | ❌ | ❌ | ❌ |
| Execute code (sandbox) | ❌ | ⚠️ code_interpreter | ❌ | ❌ | ❌ | ❌ | ✅ execute_code | ❌ | ✅ code_execution | ❌ | ❌ | ❌ | ❌ | ❌ |
| Run tests | ⚠️ via Bash | ⚠️ via shell | ⚠️ via shell | ⚠️ via shell | ⚠️ via Shell | ⚠️ via Execute | ⚠️ via terminal | ⚠️ via bash | ⚠️ | ✅ run_tests | ✅ run_tests | ⚠️ | ✅ --test-cmd | ✅ run_tests |
| Scheduled/cron tasks | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ cronjob | ❌ | ✅ cron | ❌ | ❌ | ❌ | ❌ | ❌ |
| AWS CLI calls | ❌ | ❌ | ❌ | ✅ aws | ❌ | ❌ | 🔌 MCP | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

---

## Web & Network

| Activity | Claude Code | Codex | Gemini CLI | Kiro CLI | Kimi Code | Factory Droid | Hermes | Pi Agent | OpenClaw | Devin | Cursor | OpenCode | Aider | GitHub Copilot |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Web search | ✅ WebSearch | ✅ web_search | ✅ google_web_search | ✅ web_search | ✅ SearchWeb | ✅ WebSearch | ✅ web_search | ✅ fetch | ✅ web_search | ✅ WebSearch | ✅ Web | ✅ fetch | ❌ | ✅ web_search |
| Fetch URL content | ✅ WebFetch | ❌ | ✅ web_fetch | ✅ web_fetch | ✅ FetchURL | ✅ FetchUrl | ✅ web_extract | ✅ fetch | ✅ web_fetch | ✅ WebFetch | ❌ | ✅ fetch | ❌ | ❌ |
| Search X/Twitter | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ x_search | ❌ | ✅ x_search | ❌ | ❌ | ❌ | ❌ | ❌ |

---

## Browser Automation

| Activity | Claude Code | Codex | Gemini CLI | Kiro CLI | Kimi Code | Factory Droid | Hermes | Pi Agent | OpenClaw | Devin | Cursor | OpenCode | Aider | GitHub Copilot |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Navigate to URL | ❌ | ⚠️ browser | ❌ | ❌ | ❌ | ❌ | ✅ browser_navigate | ✅ browser | ✅ browser | ✅ | ✅ Browser | ❌ | ❌ | ❌ |
| Screenshot / DOM snapshot | ❌ | ⚠️ browser | ❌ | ❌ | ❌ | ❌ | ✅ browser_snapshot | ✅ browser | ✅ browser | ✅ | ✅ Browser | ❌ | ❌ | ❌ |
| Click / interact with elements | ❌ | ⚠️ browser | ❌ | ❌ | ❌ | ❌ | ✅ browser_click | ✅ browser | ✅ browser | ✅ | ✅ Browser | ❌ | ❌ | ❌ |
| Type into form fields | ❌ | ⚠️ browser | ❌ | ❌ | ❌ | ❌ | ✅ browser_type | ✅ browser | ✅ browser | ✅ | ✅ Browser | ❌ | ❌ | ❌ |
| Get JS console output | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ browser_console | ✅ browser | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| Raw CDP / DevTools | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ browser_cdp | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Vision analysis of page | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ browser_vision | ✅ browser | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |

---

## Media Generation & Analysis

| Activity | Claude Code | Codex | Gemini CLI | Kiro CLI | Kimi Code | Factory Droid | Hermes | Pi Agent | OpenClaw | Devin | Cursor | OpenCode | Aider | GitHub Copilot |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Image generation | ❌ | ✅ image_generation | ❌ | ❌ | ❌ | ❌ | ✅ image_generate | ❌ | ✅ image_generate | ❌ | ✅ Image generation | ❌ | ❌ | ❌ |
| Image analysis (vision) | ✅ Read (vision) | ❌ | ✅ read_file | ✅ read | ✅ ReadMediaFile | ❌ | ✅ vision_analyze | ✅ browser | ✅ image | ✅ | ✅ Read files | ❌ | ❌ | ❌ |
| Video generation | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ video_generate | ❌ | ✅ video_generate | ❌ | ❌ | ❌ | ❌ | ❌ |
| Video analysis | ❌ | ❌ | ❌ | ❌ | ✅ ReadMediaFile | ❌ | ✅ video_analyze | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Text-to-speech | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ text_to_speech | ❌ | ✅ tts | ❌ | ❌ | ❌ | ❌ | ❌ |
| Music generation | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ music_generate | ❌ | ❌ | ❌ | ❌ | ❌ |

---

## Code Intelligence

| Activity | Claude Code | Codex | Gemini CLI | Kiro CLI | Kimi Code | Factory Droid | Hermes | Pi Agent | OpenClaw | Devin | Cursor | OpenCode | Aider | GitHub Copilot |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LSP / symbol lookup | ❌ | ❌ | ❌ | ✅ code | ❌ | ❌ | ❌ | ✅ lsp | ❌ | ✅ | ✅ Semantic search | ❌ | ❌ | ✅ get_errors |
| Semantic codebase search | ❌ | ❌ | ❌ | ✅ code | ❌ | ❌ | ❌ | ❌ | ✅ tool_search_code | ✅ | ✅ Semantic search | ❌ | ❌ | ✅ |
| Get editor diagnostics | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ get_errors |
| Repo map / graph | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ (built-in) | ❌ |

---

## Agent Coordination

| Activity | Claude Code | Codex | Gemini CLI | Kiro CLI | Kimi Code | Factory Droid | Hermes | Pi Agent | OpenClaw | Devin | Cursor | OpenCode | Aider | GitHub Copilot |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Spawn subagent | ✅ Agent | ✅ multi_tool_use | ✅ invoke_agent | ✅ subagent / delegate | ✅ Agent | ✅ (Task tool) | ✅ delegate_task | ⚠️ Via tmux/extension | ✅ subagents | ✅ run_subagent | ✅ subagentStart | ❌ | ❌ | ❌ |
| Parallel tool calls | ✅ | ✅ multi_tool_use.parallel | ✅ | ✅ delegate | ✅ | ✅ | ✅ | ⚠️ Via extension | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| On-demand tool loading | ❌ | ❌ | ❌ | ✅ tool_search | ❌ | ❌ | ❌ | ❌ | ✅ tool_search | ❌ | ❌ | ❌ | ❌ | ❌ |
| Planning mode | ✅ (via prompt) | ❌ | ❌ | ❌ | ✅ EnterPlanMode | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Ask user clarification | ✅ AskUserQuestion | ❌ | ✅ ask_user | ❌ | ✅ AskUserQuestion | ❌ | ✅ clarify | ❌ | ❌ | ✅ ask_user_question | ✅ Ask Questions | ❌ | ❌ | ❌ |
| Task / todo list | ✅ TodoRead/Write | ✅ update_plan | ❌ | ✅ todo | ❓ | ✅ TodoWrite | ✅ todo_list | ❌ | ❌ | ✅ todo_write | ❌ | ❌ | ❌ | ❌ |
| Session-persistent memory | ❌ | ❌ | ✅ save_memory | ✅ knowledge | ❌ | ❌ | ✅ memory | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Skill activation | ✅ Skill tool | ✅ skills | ✅ activate_skill | ❌ | ✅ skills | ❌ | ✅ skill_manage | ✅ | ❌ | ✅ skill | ❌ | ❌ | ❌ | ❌ |

---

## Messaging & Integrations

| Activity | Claude Code | Codex | Gemini CLI | Kiro CLI | Kimi Code | Factory Droid | Hermes | Pi Agent | OpenClaw | Devin | Cursor | OpenCode | Aider | GitHub Copilot |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Send Slack message | 🔌 MCP | 🔌 MCP | 🔌 MCP | 🔌 MCP | 🔌 MCP | 🔌 MCP | ✅ send_message | 🔌 MCP | ✅ message | 🔌 MCP | 🔌 MCP | 🔌 MCP | ❌ | 🔌 MCP |
| Discord management | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ discord | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Spotify control | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ spotify_* | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Home Assistant | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ ha_* | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Feishu/Lark docs | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ feishu_* | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Kanban board | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ kanban_* | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Multiple LLM routing | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ mixture_of_agents | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Delayed message (checkpoint) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

---

## Desktop / Computer Control

| Activity | Claude Code | Codex | Gemini CLI | Kiro CLI | Kimi Code | Factory Droid | Hermes | Pi Agent | OpenClaw | Devin | Cursor | OpenCode | Aider | GitHub Copilot |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Desktop / UI automation | ❌ | ⚠️ computer_use | ❌ | ❌ | ❌ | ❌ | ✅ computer_use | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |

---

## Notebook & Documents

| Activity | Claude Code | Codex | Gemini CLI | Kiro CLI | Kimi Code | Factory Droid | Hermes | Pi Agent | OpenClaw | Devin | Cursor | OpenCode | Aider | GitHub Copilot |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Read Jupyter notebook | ✅ NotebookRead | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ notebook_read | ❌ | ❌ | ❌ | ❌ |
| Edit Jupyter notebook | ✅ NotebookEdit | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ notebook_edit | ❌ | ❌ | ❌ | ❌ |
| Google Workspace (Docs/Sheets) | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

---

## Hooks by Activity

Which hook events fire for each agent activity:

| Activity | Claude Code | Codex | Gemini CLI | Kiro CLI | Kimi Code | Factory Droid |
|---|---|---|---|---|---|---|
| Any tool use | PreToolUse / PostToolUse | PreToolUse / PostToolUse | BeforeTool / AfterTool | PreToolUse / PostToolUse | PreToolUse / PostToolUse | PreToolUse / PostToolUse |
| Shell command specifically | PreToolUse(Bash) | PreToolUse(Bash) (shell and `exec_command` both match as `Bash`) | BeforeTool(run_shell_command) | PreToolUse(shell) | PreToolUse(Bash) | PreToolUse(Execute) |
| File read specifically | PreToolUse(Read) | PreToolUse(Bash) (reads go through the shell; PreToolUse covers Bash, `apply_patch`, MCP) | BeforeTool(read_file) | PreToolUse(read) | PreToolUse(ReadFile) ❓ | PreToolUse(Read) |
| File write/edit | PreToolUse(Write/Edit) | PreToolUse(apply_patch) | BeforeTool(write_file) / BeforeTool(replace) | PreToolUse(write) | PreToolUse(WriteFile) ❓ | PreToolUse(Create/Edit) |
| MCP tool use | PreToolUse | PreToolUse | BeforeTool(`mcp_<server>_<tool>`) | PreToolUse(@mcp) | PreToolUse | PreToolUse(`<server>___.*`) (regex is tested against the Droid name; `mcp__.*` matches nothing) |
| Prompt submitted | UserPromptSubmit | UserPromptSubmit | BeforeAgent | UserPromptSubmit | UserPromptSubmit | UserPromptSubmit |
| LLM call | — | PreModelRequest / PostModelRequest (diagnostic only) | BeforeModel / AfterModel | — | — | — |
| Tool selection | — | — | BeforeToolSelection | — | — | — |
| Context compacted | PreCompact | PreCompact | PreCompress | — | PreCompact/PostCompact | PreCompact |
| Agent turn ends | Stop | Stop | AfterAgent | Stop | Stop | Stop |
| Subagent spawned | SubagentStart | SubagentStart | — | — | SubagentStart | — |
| Subagent ends | SubagentStop | SubagentStop | — | — | SubagentStop | SubagentStop |
| Session starts | SessionStart | SessionStart | SessionStart | AgentSpawn | SessionStart | SessionStart |
| Session ends | SessionEnd | SessionEnd | SessionEnd | — | SessionEnd | SessionEnd |
| File saved (IDE) | — | — | — | File Save (IDE) | — | — |
| File created (IDE) | — | — | — | File Create (IDE) | — | — |
| File deleted (IDE) | — | — | — | File Delete (IDE) | — | — |
| Spec task starts | — | — | — | Pre Task Execution (IDE) | — | — |
| Tab edit (Cursor) | — | — | — | — | — | — |
| Workspace opens | — | — | — | — | — | — |

### Blocking Capability Notes

Not all hooks listed above can block execution. Post-tool hooks that **can** block:

| Agent | Post-tool hook | Can Block | Notes |
|-------|---------------|-----------|-------|
| Claude Code | PostToolUse | ❌ | Advisory only |
| Codex CLI | PostToolUse | ✅ | Can replace tool result |
| Gemini CLI | AfterTool | ✅ | exit 2 or `decision: deny` |
| Kiro CLI | PostToolUse | ❌ | Advisory only |
| Kimi Code | PostToolUse | ❌ | Advisory only |
| Factory Droid | PostToolUse | ⚠️ Partial | stderr shown to Droid; tool already ran |
| OpenClaw | after_tool_call | ❌ | Inspect only (gateway plugin hook) |

All Pre/Before tool hooks in this table can block, but **exit 2 is not portable**: Codex blocks on exit 2 only when stderr is non-empty, Kimi and Factory Droid deny with JSON only when it is nested under `hookSpecificOutput`, and outside this table Antigravity ignores exit 2 (fails open), Copilot CLI denies on any non-zero exit without passing a reason, and Cursor discards stdout JSON on exit 2. Prefer each agent's JSON deny at exit 0. See [hook-engineering §3](../hook-engineering/README.md#3-deny-and-failure-matrix).

> Kimi Code tool names: the Kimi tool page lists `Bash`/`Read`/`Write`, while `agent-tools-hooks-config.md` lists `Shell`/`ReadFile`/`WriteFile`. The shell matcher is `Bash` per the official hooks example; the file-tool names are marked ❓ until re-checked.

## Sources

Activity capability data is sourced from primary docs where available. Community- or GitHub-backed edge cases are called out explicitly below.

| Tool | Primary source | Fetched | Label | Notes |
|------|---------------|---------|-------|-------|
| Claude Code | https://docs.anthropic.com/en/docs/claude-code/tools | 2026-06-26 | [official] | |
| Codex CLI | https://developers.openai.com/codex/tools | 2026-06-26 | [official] | |
| Gemini CLI | https://geminicli.com/docs/tools | 2026-06-26 | [official] | |
| Kiro | https://kiro.dev/docs/tools | 2026-06-26 | [official] | Amazon/AWS product |
| Kimi Code | https://moonshotai.github.io/kimi-code/tools | 2026-06-26 | [official mirror] | |
| Factory Droid | https://docs.factory.ai/tools | 2026-06-26 | [official] | |
| Hermes | https://hermes-agent.nousresearch.com/docs/reference/tools-reference | 2026-06-26 | [official] | |
| Cursor | https://cursor.com/docs/agent/tools | 2026-06-26 | [official] | |
| OpenClaw | https://docs.openclaw.ai/tools | 2026-06-26 | [official] | Gateway/routing product, not a standalone coding agent |
| Pi Agent | https://github.com/earendil-works/pi | 2026-06-26 | [github] | MCP and subagent support are extension-backed, not built-in |
| Google Antigravity | https://antigravity.google/docs | 2026-06-26 | [official] | Generally Available (GA), not Preview |
| GitHub Copilot | https://code.visualstudio.com/docs/copilot/agents/overview | 2026-06-26 | [official] | |
| Hooks by Activity: Claude Code events | https://code.claude.com/docs/en/hooks | 2026-12-15 | [official] | Filled `UserPromptSubmit`, `SubagentStart`, `SessionStart`, `SessionEnd` (35 events) |
| Hooks by Activity: Codex events and `Bash` matcher | https://learn.chatgpt.com/docs/hooks | 2026-12-15 | [official] | 14 events; shell and `exec_command` match as `Bash`; PreToolUse covers Bash, `apply_patch`, MCP |
| Hooks by Activity: Gemini CLI events | https://geminicli.com/docs/hooks/reference/ | 2026-12-15 | [official] | Removed Cursor event names wrongly placed in the Gemini column |
| Hooks by Activity: Kimi Code shell matcher | https://www.kimi.com/code/docs/en/kimi-code-cli/customization/hooks.html | 2026-12-15 | [official] | |
| Hooks by Activity: Factory Droid MCP matcher | https://docs.factory.com/harness/hooks | 2026-12-15 | [official] | Droid MCP name is `<server>___<tool>` |
| Exit-2 portability note | https://docs.factory.com/harness/hooks · https://antigravity.google/docs/hooks/ · https://docs.github.com/en/copilot/reference/hooks-reference · https://docs.grok.com/build/agents-window/hooks | 2026-12-15 | [official] | See `hook-engineering/README.md` §3 |

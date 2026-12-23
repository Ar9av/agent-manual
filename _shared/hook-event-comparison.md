# Hook Event Cross-Tool Comparison

A unified view of lifecycle hook events across all major agentic tools.

## Event Matrix

| Hook Event | Claude Code | Codex CLI | Gemini CLI | Kiro | Kimi Code | Factory Droid | Hermes | Pi Agent | OpenClaw | Devin CLI | Cursor | Amazon Q Dev CLI | Goose | OpenHands | Continue CLI | Auggie CLI | Qwen Code | Crush | Cline | Junie | Grok Build | jcode | Muse Code | Codewhale | Reasonix | oh-my-pi |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **Pre Tool Use** | `PreToolUse` | `PreToolUse` | `BeforeTool` | `preToolUse` | `PreToolUse` | `PreToolUse` | `pre_tool_call` | `tool.before.*` | `before_tool_call` | `PreToolUse` | `preToolUse` | `preToolUse` | `PreToolUse` | `PreToolUse` | `PreToolUse` | `PreToolUse` | `PreToolUse` | `PreToolUse` | `PreToolUse` | `PreToolUse` | `PreToolUse` | `pre_tool` | `PreToolUse` | `tool_call_before` | `PreToolUse` | `tool_call` |
| **Post Tool Use** | `PostToolUse` | `PostToolUse` | `AfterTool` | `postToolUse` | `PostToolUse` | `PostToolUse` | `post_tool_call` | `tool.after.*` | `after_tool_call` | `PostToolUse` | `postToolUse` | `postToolUse` | `PostToolUse` | `PostToolUse` | `PostToolUse` | `PostToolUse` | `PostToolUse` | `PostToolUse` | `PostToolUse` | `PostToolUse` | `PostToolUse` | `post_tool` | `PostToolUse` | `tool_call_after` | `PostToolUse` | `tool_result` |
| **Session Start** | `SessionStart` | `SessionStart` | `SessionStart` | `agentSpawn` | `SessionStart` | `SessionStart` | `on_session_start` | `session.created` | `session_start` | `SessionStart` | `sessionStart` | `agentSpawn` | `SessionStart` | `SessionStart` | `SessionStart` | `SessionStart` | `SessionStart` | `SessionStart` | — | `SessionStart` | `SessionStart` | `session_start` | `SessionStart` | `session_start` | `SessionStart` | `session_start` |
| **Session End** | `SessionEnd` | `SessionEnd` | `SessionEnd` | `SessionEnd` (V3) | `SessionEnd` | `SessionEnd` | `on_session_end` | `session.deleted` | `session_end` | `SessionEnd` | `sessionEnd` | — | `SessionEnd` | `SessionEnd` | `SessionEnd` | `SessionEnd` | `SessionEnd` | `SessionEnd` | `SessionShutdown` (CLI/SDK) | `SessionEnd` | `SessionEnd` | `session_end` | `SessionEnd` | `session_end` | `SessionEnd` | `session_shutdown` |
| **Prompt Submit** | `UserPromptSubmit` | `UserPromptSubmit` | `BeforeAgent` | `userPromptSubmit` | `UserPromptSubmit` | `UserPromptSubmit` | `pre_llm_call` | `user.prompt.submit` | — | `UserPromptSubmit` | `beforeSubmitPrompt` | `userPromptSubmit` | `UserPromptSubmit` | `UserPromptSubmit` | `UserPromptSubmit` | `PromptSubmit` | `UserPromptSubmit` | — | `UserPromptSubmit` | `UserPromptSubmit` | `UserPromptSubmit` | — | `UserPromptSubmit` | `message_submit` | `UserPromptSubmit` | — |
| **Post LLM Response** | — | `PostModelRequest` | `AfterModel` | — | — | — | `post_llm_call` | `after_provider_response` | — | — | — | — | — | — | — | — | — | — | — | — | — | — | `PostLLMCall` | — | `PostLLMCall` | — |
| **Pre LLM Call** | — | `PreModelRequest` | `BeforeModel` | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | `PreLLMCall` | — | — | — |
| **Tool Selection** | — | — | `BeforeToolSelection` | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Agent Start** | — | — | `BeforeAgent` | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Agent End** | — | — | `AfterAgent` | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Context Compact** | `PreCompact` | `PreCompact` | `PreCompress` | `PreCompact` (V3) | `PreCompact` | `PreCompact` | — | — | `before_compaction` | `PreCompact` | `preCompact` | — | — | — | `PreCompact` | — | `PreCompact` | `PreCompact` | `PreCompact` (not wired) | — | `PreCompact` | — | `PreCompact` | `pre_compact` | `PreCompact` | — |
| **Post Compact** | `PostCompact` | `PostCompact` | — | `PostCompact` (V3) | `PostCompact` | — | `post_compaction` | — | `after_compaction` | `PostCompaction` | — | — | — | — | — | — | `PostCompact` | `PostCompact` | — | — | `PostCompact` | — | `PostCompact` | — | — | — |
| **Notification** | `Notification` | — | `Notification` | — | `Notification` | `Notification` | — | `notify` action | — | — | — | — | — | — | `Notification`(❓) | `Notification` | `Notification` | — | — | — | `Notification` | — | `Notification` | — | `Notification` | — |
| **Subagent Start** | `SubagentStart` | `SubagentStart` | — | — | `SubagentStart` | — | `subagent_start` | — | `subagent_spawned` | — | `subagentStart` | — | — | — | `SubagentStart`(❓) | — | `SubagentStart` | — | — | — | `SubagentStart` | — | `SubagentStart` | `subagent_spawn` | `SubagentStart` | — |
| **Subagent Done** | `SubagentStop` | `SubagentStop` | — | `SubagentStop` (V3) | `SubagentStop` | `SubagentStop` | `subagent_stop` | — | `subagent_ended` | — | `subagentStop` | — | — | — | `SubagentStop`(❓) | — | `SubagentStop` | — | — | — | `SubagentStop` | — | `SubagentStop` | `subagent_complete` | `SubagentStop` | — |
| **Permission Request** | `PermissionRequest` | `PermissionRequest` | — | `PermissionRequest` (V3) | `PermissionRequest` | — | — | — | — | `PermissionRequest` | — | — | — | — | `PermissionRequest`(❓) | — | `PermissionRequest` | `PermissionRequest` | — | `PermissionRequest` | `PermissionDenied` | — | `PermissionRequest` | — | `PermissionRequest` | — |
| **Turn End / Stop** | `Stop` | `Stop` | `AfterAgent` | `stop` | `Stop` | `Stop` | `post_llm_call` | — | — | `Stop` | `stop` | `stop` | `Stop` | `Stop` | `Stop` | `Stop` | `Stop` | `TurnEnd` | `TaskComplete` | `Stop` | `Stop` | `turn_end` | `Stop` | `turn_end` | `Stop` | — |
| **File Changed** | `FileChanged` | — | — | — | — | — | — | `file.changed` | — | — | — | — | — | — | — | — | `FileChanged` | — | — | — | — | — | — | — | — | — |
| **Session Idle** | — | — | — | — | — | — | — | `session.idle` | — | — | — | — | — | — | `TeammateIdle`(❓) | — | — | — | — | — | — | — | — | `session_idle` | — | — |
| **Post Tool Use Failure** | `PostToolUseFailure` | — | — | — | `PostToolUseFailure` | — | — | — | — | — | `postToolUseFailure` | — | `PostToolUseFailure` | — | `PostToolUseFailure`(❓) | — | `PostToolUseFailure` | `PostToolUseFailure` | — | — | `PostToolUseFailure` | — | `PostToolUseFailure` | `on_error` | `PostToolUseFailure` | — |
| **Before Read File** | — | — | — | — | — | — | — | — | — | — | `beforeReadFile` | — | `BeforeReadFile` | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **After File Edit** | — | — | — | — | — | — | — | — | — | — | `afterFileEdit` | — | `AfterFileEdit` | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Before Shell Exec** | — | — | — | — | — | — | — | — | — | — | `beforeShellExecution` | — | `BeforeShellExecution` | — | — | — | — | — | — | — | — | — | — | `shell_env` | — | — |
| **After Shell Exec** | — | — | — | — | — | — | — | — | — | — | `afterShellExecution` | — | `AfterShellExecution` | — | — | — | — | — | — | — | — | — | — | — | — | — |
| **Todo Created/Completed** | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | — | `TodoCreated` / `TodoCompleted` | — | — | — | — | — | — | — | — | — |

> Prime Agent is excluded: it ships no hook system. MiMo Code and Tau are also left out of this event-name matrix. MiMo's OpenCode-style plugin hooks exist only in source and are undocumented. Tau's hooks are in-process Python (`tool_call` with `block=True`; a crashing handler blocks), with no shell-command contract. See their tool pages (re-checked 2026-12-15). Codewhale's column applies in full only to the interactive TUI: `codewhale exec` fires nothing unless you pass `--hooks`, which enables `tool_call_before` (root agent only) and `shell_env`; Runtime API threads fire those plus `tool_call_after` and `on_error`. Kiro's column mixes the 2.x names with events that exist only in CLI V3, marked (V3). GitHub Copilot, Google Antigravity, Trae, CodeBuddy Code, Qoder CLI, Mistral Vibe, Letta Code, ZCode and Freehand have hooks but no column here; see their tool pages. oh-my-pi's column lists the one documented event name — its hooks are in-process TypeScript modules bound to a runtime event bus (`pi.on(...)`), not shell commands with an exit-code contract, and the docs publish no closed event list. Amp is excluded from this event-name matrix — it has no declarative hooks table, using a TypeScript Plugin API with lifecycle callbacks (`session.start`, `tool.call`, `tool.result`, `agent.start`, `agent.end`) instead. Warp is excluded — no documented hook/lifecycle-event system was found. Continue CLI's event list is not yet published on its official docs site (three open GitHub issues track the gap); it was reconstructed from CLI source (`[github]`-labeled), so entries marked (❓) are inferred from source rather than confirmed in docs.

## OpenCode Event Matrix

OpenCode uses dot-namespaced event names in its plugin SDK:

| Hook Event | OpenCode | Cline | Junie | Grok Build | jcode | Muse Code |
|---|---|---|---|---|---|---|
| **Pre Tool Use** | `tool.execute.before` | `PreToolUse` | `PreToolUse` | `PreToolUse` | `pre_tool` | `PreToolUse` |
| **Post Tool Use** | `tool.execute.after` | `PostToolUse` | `PostToolUse` | `PostToolUse` | `post_tool` | `PostToolUse` |
| **Session Start** | `session.created` | — | `SessionStart` | `SessionStart` | `session_start` | `SessionStart` |
| **Session Idle** | `session.idle` | — | — | — | — | — |
| **Session End** | `session.deleted` | `SessionShutdown` (CLI/SDK) | `SessionEnd` | `SessionEnd` | `session_end` | `SessionEnd` |
| **Context Compact** | `session.compacted` | `PreCompact` (not wired) | — | `PreCompact` | — | `PreCompact` |

## Can-Block Comparison

| Tool | Block Mechanism | How to Block |
|------|----------------|-------------|
| Claude Code | Exit code `2` or nested JSON deny in `PreToolUse` | `exit 2` + message on stderr, or `{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"..."}}` |
| Codex CLI | Exit code `2` or nested JSON deny in `PreToolUse` | `exit 2` + stderr, or `{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"..."}}`; legacy `{"decision":"block","reason":"..."}` still accepted |
| Gemini CLI | Exit code `2` or flat JSON `decision` in `BeforeTool` | `exit 2` + message on stderr, or (preferred) `exit 0` + `{"decision":"deny","reason":"..."}` |
| Kiro | Exit code `2` in `preToolUse` | `exit 2` |
| Kimi Code | Exit code `2` or nested JSON deny in `PreToolUse` | `exit 2` + stderr, or `{"hookSpecificOutput":{"permissionDecision":"deny","permissionDecisionReason":"..."}}` |
| Factory Droid | Exit code `2` or nested JSON deny in `PreToolUse` | `exit 2`, or `{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"..."}}` (flat `permissionDecision` is not documented) |
| Hermes | Return value from `pre_tool_call`, or exit `2` from a shell hook | `{"action":"block","message":"..."}` or `{"decision":"block","reason":"..."}`, or `exit 2` |
| Pi Agent | Exit code `2` in `tool.before.*` | `exit 2` |
| OpenClaw | Plugin SDK `before_tool_call` return | `{ block: true }`; a throw or timeout also blocks (fails closed) |
| Devin CLI | Exit code `2` in `PreToolUse` | `exit 2` |
| Cursor | Exit code `2` or flat JSON `permission` in `preToolUse` | `exit 2`, or `exit 0` + `{"permission":"deny","user_message":"...","agent_message":"..."}` |
| Aider | ❌ No hook system | N/A |
| Trae | Exit code `2` or nested JSON deny in `PreToolUse` (`.trae/hooks.json`) | `exit 2` (stderr to the model), or exit 0 + `{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"..."}}`; other exit codes fail open |
| OpenCode | Throw inside `tool.execute.before` (V1) / `ctx.tool.hook("execute.before")` (V2) | `throw new Error("...")`; no `{ block: true }` return is documented |
| GitHub Copilot | stdout JSON or non-zero exit in `preToolUse` | `{"permissionDecision":"deny","permissionDecisionReason":"..."}` (flat); any non-zero exit (incl. `2`) or crash also denies; timeouts fail open |
| Google Antigravity | stdout JSON decision at exit `0` in `PreToolUse` | `exit 0` + `{"decision":"deny","reason":"..."}`; exit `2` / any non-zero exit is an execution failure and fails **open** |
| Amazon Q Developer CLI | Exit code `2` in `preToolUse` | `exit 2` + stderr message (no structured JSON decision) |
| Amp | Plugin API `tool.call` return action | Return `{ action: "reject-and-continue", message }` from a TS plugin (agent continues), or `{ action: "error", message }` (stops the thread worker) |
| Goose | Exit code `2` or `decision:"block"` in `PreToolUse`/`Stop` | `exit 2`, or `{"decision":"block","reason":"..."}` (`deny` is not accepted); only these two events can block |
| OpenHands | Exit code `2` or `{"decision":"deny"}` in `PreToolUse`/`UserPromptSubmit`/`Stop` | `exit 2`, or `{"decision":"deny","reason":"..."}`; either one blocks |
| Continue CLI | ⚠️ None in practice | The source parses exit `2` and JSON denies, but no call site was found and no hook fired in live tests |
| Auggie CLI | Exit code `2` or nested JSON deny in `PreToolUse` only (`Stop` runs in the background and cannot block) | `exit 2` + stderr, or `{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"..."}}` |
| Qwen Code | Exit code `2` or nested JSON deny in `PreToolUse` | `exit 2`, or `{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"..."}}`; top-level `"decision":"deny"` / `"block"` also works. Flat `permissionDecision` is **not** read (source, 2026-12-22) |
| Crush | Exit codes `2` (deny) / `49` (halt turn) in `PreToolUse` | `exit 2` or `exit 49` |
| Warp | ❌ No hook system | N/A (use Agent Profiles/Permissions instead) |
| Codewhale | stdout decision on `tool_call_before` / `message_submit` | allow / deny / ask, or rewrite input; ⚠️ `exec` fires hooks only with `--hooks`, and `background = true` makes a gate silently inert |
| Cline | stdout JSON `cancel` in `PreToolUse` (`UserPromptSubmit` in VS Code only) | `{"cancel":true,"errorMessage":"..."}`; ⚠️ stops the **whole run**. Exit codes are ignored, so `exit 2` does **not** block |
| Reasonix | Exit code `2` in `PreToolUse` / `UserPromptSubmit` | `exit 2`; a timeout or spawn error also blocks. A stdout JSON deny is ignored for native hooks (honoured only for hooks imported in Claude format). First blocking hook stops the rest; project hooks run before global |
| oh-my-pi | Returned object from a TS/JS `pi.on("tool_call")` handler | `return { block: true, reason }` — no exit-code contract |
| MiMo Code | ⚠️ In-process TS plugin hooks (source only, undocumented) | throw in an npm plugin's `tool.execute.before`; file hooks fail open on a throw |
| Prime Agent | ❌ No hook system | N/A (capability packages: extensions/skills/prompts/themes) |
| Tau | In-process Python extension hook `tool_call` | return `ToolCallHookResult(block=True, reason=...)`; a handler that raises also blocks |
| Azure SRE Agent | **No pre-tool hook.** `PostToolUse` exit `2` or `{"decision":"block"}` only withholds the result, because the command has **already run**; reject in `Stop` | `exit 2` (stderr = reason) or `{"decision":"block","reason":"..."}` / `{"ok":false,"reason":"..."}` |

See [hook-engineering/](../hook-engineering/) for the cross-agent deny/no-op/fail-mode matrix.

## Hook Input Format Comparison

| Tool | Format | Delivery |
|------|--------|---------|
| Claude Code | JSON | stdin |
| Codex CLI | JSON | stdin |
| Gemini CLI | JSON | stdin |
| Kiro | JSON | stdin |
| Kimi Code | JSON | stdin |
| Factory Droid | JSON | stdin |
| Hermes | YAML config → subprocess | stdin |
| Pi Agent | JSON context | stdin / template vars |
| OpenClaw | TypeScript plugin SDK | in-process event object |
| Devin CLI | JSON | stdin |
| Google Antigravity | JSON | stdin |
| Amazon Q Developer CLI | JSON | stdin (block reason goes to stderr) |
| Amp | TypeScript object | in-process plugin callback |
| Goose | JSON | stdin |
| OpenHands | JSON | stdin |
| Continue CLI | JSON | stdin |
| Auggie CLI | JSON | stdin |
| Qwen Code | JSON | stdin |
| Crush | JSON | stdin |
| Azure SRE Agent | JSON | stdin (command hooks) / `$ARGUMENTS` (prompt hooks) |

## Config File Format Comparison

| Tool | Format | Primary Hook File |
|------|--------|------------------|
| Claude Code | JSON | `settings.json` |
| Codex CLI | JSON or TOML | `hooks.json` or inline `[hooks]` in `config.toml` |
| Gemini CLI | JSON | `settings.json` |
| Kiro | JSON | `.kiro/hooks/*.json` (CLI V3, IDE); agent JSON (CLI 2.x) |
| Kimi Code | TOML | `~/.kimi-code/config.toml` |
| Factory Droid | JSON | `settings.json` / `hooks.json` / `settings.local.json` |
| Hermes | YAML | `~/.hermes/config.yaml` |
| Pi Agent | YAML | `hooks.yaml` (via package) |
| OpenClaw | JSON5 | `~/.openclaw/openclaw.json` (typed hooks are registered in plugin code) |
| Devin CLI | JSON | `hooks.v1.json` |
| Cursor | JSON | `hooks.json` (`.cursor/hooks.json` / `~/.cursor/hooks.json`, `"version": 1`) |
| Aider | YAML | `.aider.conf.yml` (no hooks) |
| Trae | JSON (hooks) + Markdown (rules) | `.trae/hooks.json`, `project_rules.md` |
| OpenCode | JSON + JS | `opencode.json` + plugin files |
| Google Antigravity | JSON | `hooks.json` |
| Amazon Q Developer CLI | JSON | Per-agent `cli-agents/*.json` |
| Amp | TypeScript | `.amp/plugins/*.ts` |
| Goose | YAML | `config.yaml` (plugin dir for hooks) |
| OpenHands | JSON | `.openhands/hooks.json` |
| Continue CLI | JSON | `settings.json` |
| Auggie CLI | JSON | `settings.json` |
| Qwen Code | JSON | `settings.json` |
| Crush | JSON | `crush.json` |
| Warp | — | ❌ No hooks |
| Azure SRE Agent | YAML | portal / REST API v2 (`ExtendedAgent`, no local file) |

## Tool Instruction Files

Files you place in a repo to give the agent persistent natural-language instructions:

| Tool | File |
|------|------|
| Claude Code | `CLAUDE.md` |
| Codex CLI | `AGENTS.md` |
| OpenClaw | `AGENTS.md` |
| Hermes | `AGENTS.md` |
| Trae | `project_rules.md` / `user_rules.md` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| Cursor | `.cursor/rules/*.mdc` |
| Gemini CLI | `.gemini/GEMINI.md` |
| Kiro | `.kiro/steering/*.md` |
| Aider | `CONVENTIONS.md` |
| Google Antigravity | `.agents/rules/` and `.agents/workflows/` |
| Amazon Q Developer CLI | `AmazonQ.md` (also `.amazonq/rules/**/*.md`) |
| Amp | `AGENTS.md` (also `AGENT.md`, `CLAUDE.md`) |
| Goose | `.goosehints` |
| OpenHands | `AGENTS.md` (`.openhands/microagents/` is deprecated) |
| Continue CLI | `AGENTS.md`(❓ not explicitly confirmed for CLI) |
| Auggie CLI | `AGENTS.md` / `.augment-guidelines` / `.augment/rules/` |
| Qwen Code | `QWEN.md` |
| Warp | `WARP.md` (wins over `AGENTS.md` on conflict) |
| Crush | `AGENTS.md`(❓) |

## Sources

| Tool | Hook docs URL | Fetched | Label |
|------|--------------|---------|-------|
| Claude Code | https://code.claude.com/docs/en/hooks | 2026-12-15 | [official] |
| Codex CLI | https://learn.chatgpt.com/docs/hooks | 2026-12-15 | [official] |
| Gemini CLI | https://geminicli.com/docs/hooks | 2026-12-15 | [official] |
| Kiro | https://kiro.dev/docs/hooks | 2026-06-26 | [official] |
| Kimi Code | https://www.kimi.com/code/docs/en/kimi-code-cli/customization/hooks.html | 2026-12-15 | [official] |
| Factory Droid | https://docs.factory.com/harness/hooks | 2026-12-15 | [official] |
| Hermes | https://hermes-agent.nousresearch.com/docs/hooks | 2026-06-26 | [official] |
| Cursor | https://docs.grok.com/build/agents-window/hooks (redirected from cursor.com/docs/hooks) | 2026-12-15 | [official] |
| Pi Agent | https://github.com/can1357/oh-my-pi/blob/main/docs/hooks.md | 2026-06-26 | [community] |
| OpenClaw | https://docs.openclaw.ai/automation/hooks | 2026-06-26 | [official] |
| Google Antigravity | https://antigravity.google/docs/hooks/ | 2026-12-15 | [official] |
| GitHub Copilot | https://docs.github.com/en/copilot/reference/hooks-reference | 2026-12-15 | [official] |
| OpenCode | https://opencode.ai/v1/docs/plugins + https://opencode.ai/docs/build/plugins/migrate-v1 | 2026-12-15 | [official] |
| Amazon Q Developer CLI | https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/command-line-installing.html | 2026-07-23 | [official] |
| Amp | https://ampcode.com/manual/plugin-api | 2026-07-23 | [official] |
| Goose | https://goose-docs.ai/ | 2026-07-23 | [official] |
| OpenHands | https://docs.openhands.dev/ | 2026-07-23 | [official] |
| Continue CLI | `extensions/cli/src/hooks/types.ts` (continuedev/continue) | 2026-07-23 | [github] |
| Auggie CLI | https://docs.augmentcode.com/cli/hooks | 2026-07-23 | [official] |
| Qwen Code | https://qwenlm.github.io/qwen-code-docs/en/users/overview | 2026-07-23 | [official] |
| Crush | https://github.com/charmbracelet/crush | 2026-07-23 | [github] |
| Warp | https://docs.warp.dev/agent-platform/ | 2026-07-23 | [official] |
| Cline | https://docs.cline.bot | 2026-08-15 | [official] |
| Junie | https://junie.jetbrains.com/docs/ | 2026-08-15 | [official] |
| Grok Build | https://docs.x.ai/build/overview | 2026-08-15 | [official] |
| jcode | https://jcode.sh/docs | 2026-08-15 | [official] |
| Azure SRE Agent | https://learn.microsoft.com/en-us/azure/sre-agent/agent-hooks | 2026-09-12 | [official] |

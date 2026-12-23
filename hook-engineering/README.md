# Hook Engineering

How to write **one hook that behaves correctly in every agent**. This page is the cross-agent view: what each agent actually does with your hook's exit code and stdout, where the agents silently disagree, and what the projects building cross-agent hook layers have converged on.

The per-tool pages (`tools/<agent>/README.md`) describe each agent's hook surface. This page is about engineering against all of them at once.

Building on an agent **framework** (Claude Agent SDK, OpenAI Agents SDK, ADK, CrewAI and others) instead? Guards there are in-process callbacks; see [Blocking a tool call](../frameworks/README.md#blocking-a-tool-call-in-process-hooks).

**As of 2026-12-15, with upstream source reads from 2026-12-22.** Built from four kinds of evidence, weighed in this order:

1. **Official vendor docs**, re-fetched 2026-12-15.
2. **Live runs** against real agent binaries: the everyhook conformance recordings, the agenthooks e2e suite, and our own 2026-12-08 probes.
3. **Source reads** of the seven open-source cross-agent hook projects listed under [Sources](#sources).
4. **Third-party consensus**: what most of those seven projects do. Agreement counts as weight, not proof. Several of them model agents from the docs without ever running the agent.

Where these disagree, the disagreement is listed in [§11](#11-where-the-sources-disagree) rather than resolved by guess.

---

## Contents

1. [The portable contract](#1-the-portable-contract)
2. [Install table](#2-install-table)
3. [Deny and failure matrix](#3-deny-and-failure-matrix)
4. ["No opinion" is not "allow"](#4-no-opinion-is-not-allow)
5. [Payload differences](#5-payload-differences)
6. [Double-fire map](#6-double-fire-map)
7. [Blind spots and bypasses](#7-blind-spots-and-bypasses)
8. [Stop hooks and loops](#8-stop-hooks-and-loops)
9. [Installer checklist](#9-installer-checklist)
10. [Testing hooks against real agents](#10-testing-hooks-against-real-agents)
11. [Where the sources disagree](#11-where-the-sources-disagree)
12. [Which project to start from](#12-which-project-to-start-from)
13. [Sources](#sources)

---

## 1. The portable contract

Every cross-agent project we read ended up with the same shape: one binary, one adapter per agent, and a short list of rules. The rules below are the ones at least four of the seven projects follow, or that official docs force.

| # | Rule | Why | Who does it |
|---|------|-----|-------------|
| 1 | **Name the agent in the installed command** (`--provider=codex`, `--format cursor`, a route name). Don't detect it from env vars. | Codex, Cursor, Gemini CLI, Factory Droid and Copilot CLI all set `CLAUDE_PROJECT_DIR` or `CLAUDE_PLUGIN_ROOT` for compatibility, so env sniffing picks Claude Code. | agenthooks (a "hard rule"), claw-hooks, ast-cx-hooks, everyhook |
| 2 | **Answer with JSON on stdout and exit 0** wherever the agent reads JSON. Use exit codes only where they are the only channel. | Exit codes are the least portable part of the contract: see [§3](#3-deny-and-failure-matrix). Codex on Windows before 0.174 collapsed every non-zero exit to 1. Cursor discards stdout JSON on exit 2. Copilot treats any non-zero exit as a deny with no reason. Antigravity ignores exit codes entirely. | agenthooks, everyhook, claw-hooks (all except Windsurf/Grok) |
| 3 | **Emit each agent's own deny shape.** There are four families: nested `hookSpecificOutput`, flat `permissionDecision`, flat `decision`, and Cursor's `permission`. A wrong family is usually ignored, and the tool runs. | Live probe: Factory Droid 1.29.0 ran the command when given flat `permissionDecision`. Official docs: Antigravity requires `decision`, Kimi requires nested. | all seven |
| 4 | **"No opinion" is its own output, not `allow`.** | Claude Code `allow` skips the permission prompt. Codex rejects a bare `allow`. Antigravity treats `{}` as unusable. See [§4](#4-no-opinion-is-not-allow). | agenthooks, ast-cx-hooks, claw-hooks, everyhook |
| 5 | **Degrade `ask` to `deny`** where the agent has no ask. | Codex marks the hook failed and **runs the call**. Gemini CLI has no ask. Cursor `preToolUse` accepts ask but doesn't enforce it. | agenthooks, ast-cx-hooks, everyhook |
| 6 | **Pick a failure mode on purpose, per event.** Fail closed only on gate events (pre-tool, permission, prompt). Never fail closed on Stop. | The defaults differ: most agents fail open, Copilot `preToolUse` fails closed on crash, Antigravity fails open on everything. Stop "block" means "keep working", so failing closed there loops forever. | everyhook (`GUARDED`), claw-hooks (gate allowlist), agenthooks (`FailClosed` only where deny is possible) |
| 7 | **Run your own deadline below the agent's timeout.** | Otherwise the agent kills you mid-decision and applies its own default. everyhook passes `limit − 2 s`; agenthooks uses 90% of the configured timeout. | everyhook, agenthooks |
| 8 | **Never write to stdout except the answer.** | Stray stdout is read as the verdict. On Kimi, exit-0 stdout from a prompt hook is appended to the model's context. | agenthooks (redirects `os.Stdout`), everyhook |
| 9 | **Read stdin as one JSON value; don't wait for EOF.** Strip a UTF-8 BOM. | Cursor doesn't close stdin, and Cursor on Windows prepends a BOM. | ast-cx-hooks, agenthooks |
| 10 | **Keep unknown fields.** Parse loosely; pass the raw payload through. | Payload fields are added every few weeks: Copilot's `toolArgs` changed type at CLI 1.0.81, and Antigravity added `hookEventName` at 1.5.9. | agenthooks (`Extra` capture), agent-hook-schemas (`.loose()`), everyhook (`native`) |

---

## 2. Install table

One row per agent. "Pre-tool" is the event that can stop a tool call. Timeout units differ, so they are spelled out.

| Agent | User config | Project config | Pre-tool event | Shell tool name in payload | Matcher | Timeout field (unit, default) | Trust gate before project hooks run |
|---|---|---|---|---|---|---|---|
| Claude Code | `~/.claude/settings.json` | `.claude/settings.json`, `.claude/settings.local.json` | `PreToolUse` | `Bash`; `PowerShell` on Windows without Git Bash | exact name/list, else unanchored JS regex | `timeout` (s, 600) | Project subagent-frontmatter hooks only |
| Codex CLI | `~/.codex/hooks.json` or `[hooks]` in `~/.codex/config.toml` | `.codex/hooks.json` | `PreToolUse` | `Bash` (shell and `exec_command`); `apply_patch` | regex on tool name and aliases | `timeout` (s, 600; SessionEnd/Interrupt 1, max 3) | **Yes**: every non-managed hook must be trusted by hash in `/hooks`; project layer must be trusted |
| Gemini CLI | `~/.gemini/settings.json` | `.gemini/settings.json` | `BeforeTool` | `run_shell_command` | regex (tool events), exact (lifecycle) | `timeout` (**ms**, 60000) | **Yes**: project hooks fingerprinted; changed hooks warn |
| GitHub Copilot CLI | `~/.copilot/hooks/*.json` | `.github/hooks/*.json` | `preToolUse` (`PreToolUse` = Claude-compatible mode) | `bash` / `powershell` | anchored `^(?:…)$`; omit for all | `timeoutSec` (s, 30) | **Yes**: workspace admission |
| Copilot in VS Code (Preview) | `~/.copilot/hooks/` | `.github/hooks/*.json` | `preToolUse` | `run_in_terminal` (live capture, agenthooks; not named in docs) | **ignored**: every hook runs on every tool | `timeoutSec` (s, ❓) | Trusted folder |
| Cursor | `~/.cursor/hooks.json` | `.cursor/hooks.json` | `preToolUse` **and** `beforeShellExecution` / `beforeMCPExecution` / `beforeReadFile` | `Shell` (`preToolUse`); `beforeShellExecution` has only `command` | regex; tool type for tool events, full command for shell events | `timeout` (s, "platform default") | None in the Agents Window; Terminal UI needs `/hooks-trust` |
| Factory Droid | `~/.factory/settings.json` or `~/.factory/hooks.json` | `.factory/…` (same files) | `PreToolUse` | `Execute` (a `Bash` matcher works as an alias; the payload still says `Execute`) | Claude-style | `timeout` (s, 60) | **Yes** in the TUI (no hooks until the folder is trusted); none for `droid exec` |
| Kimi Code | `~/.kimi-code/config.toml` `[[hooks]]` | **none** (no project hook file) | `PreToolUse` | `Bash` | regex | `timeout` (s, 30; range 1–600) | n/a |
| Google Antigravity | `~/.gemini/config/hooks.json` | `.agents/hooks.json` | `PreToolUse` | `run_command` (`toolCall.args.CommandLine`) | regex, tool events only | `timeout` (s, 30) | ❓ |
| OpenCode | `~/.config/opencode/plugins/` | `.opencode/plugins/` | V1 `tool.execute.before`; V2 `ctx.tool.hook("execute.before")` | ❓ (not named in docs; `bash` in agenthooks fixtures) | in-process | none documented | ❓ |
| Devin CLI | `~/.config/devin/config.json` (`hooks`) | `.devin/hooks.v1.json` | `PreToolUse` | `exec` | regex | per hook (s, ❓) | ❓ |
| Windsurf Cascade (legacy) | `~/.codeium/windsurf/hooks.json` | `.windsurf/hooks.json` | `pre_run_command`, `pre_mcp_tool_use`, `pre_read_code`, `pre_write_code` | no tool name; `tool_info.command_line` | ❓ | ❓ | ❓ |

> **Windsurf:** the official Cascade hooks page now redirects to Devin Local docs, so the Windsurf row comes from two third-party repos only (ast-cx-hooks, claw-hooks). The repos disagree on the file shape; see [§11](#11-where-the-sources-disagree).
>
> **Cursor:** `cursor.com/docs/hooks` now 308-redirects to `docs.grok.com/build/agents-window/hooks`. The paths are still `.cursor/`.
>
> **Gemini CLI:** the docs carry a banner saying Gemini CLI was replaced by Antigravity CLI on 2026-06-18 for unpaid-tier and Google One users. Those users' hooks go in Antigravity's `hooks.json`.

---

## 3. Deny and failure matrix

This table answers the question that matters most for a security hook: **what does the agent do with each possible outcome of my process?** Each row is the pre-tool event.

| Agent | Recommended deny (exit 0, stdout) | Exit 2 + stderr | Other non-zero / crash | Timeout | Invalid JSON | Native fail-closed switch | `ask` |
|---|---|---|---|---|---|---|---|
| Claude Code | `{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"…"}}` | blocks; stderr reaches the model | runs | runs | runs | `onFailure: "block"` (v2.1.295+) | yes; denied in headless `-p` (live) |
| Codex CLI | same nested shape as Claude. Legacy `{"decision":"block","reason":"…"}` still accepted | blocks **only if stderr is non-empty** (live, everyhook). Windows before 0.174 collapsed it to 1, so the call ran | runs (hook marked failed) | runs | runs | none documented; source (0.180.0) accepts `onFailure: "block"` | **no**: hook marked failed, **call runs** |
| Gemini CLI | `{"decision":"deny","reason":"…"}` (`"block"` is an alias) | blocks (docs). Live: needs non-empty stderr | docs: warning, call proceeds. Source and live: plain-text output with any code except 0 and 1 **blocks** | runs (live) | treated as allow at exit 0 or 1 | none | no; live, an `ask` ended a headless run with no output |
| Copilot CLI | `{"permissionDecision":"deny","permissionDecisionReason":"…"}` (flat; reason required) | **denies**, model sees only "hook errored" | **denies** (even if stdout says allow) | **runs** | runs (live) | n/a: already fail-closed except timeout | yes; cloud agent and autopilot treat it as deny |
| Copilot in VS Code | flat (official VS Code page) vs nested `hookSpecificOutput` (agenthooks live corpus, ast-cx-hooks). Two harnesses; see [§11](#11-where-the-sources-disagree) | ❓ | denies (docs) | falls through to normal permissions | ❓ | n/a | needs interactive approval |
| Cursor | `{"permission":"deny","user_message":"…","agent_message":"…"}` | denies, but **stdout JSON is discarded**, so your messages are lost (claw-hooks) | runs | runs | **blocks** on permission hooks, even with `failClosed: false` | `failClosed: true` | only on `beforeShellExecution` / `beforeMCPExecution`; accepted but ignored on `preToolUse`; deny on `subagentStart` |
| Factory Droid | nested, as Claude. Legacy `decision:"block"` also works. **Flat `permissionDecision` is ignored** (live 1.29.0) | blocks | runs | runs | runs | `onFailure: "block"` | "normal permissions apply" |
| Kimi Code | `{"hookSpecificOutput":{"permissionDecision":"deny","permissionDecisionReason":"…"}}` | blocks | runs | runs | runs | **none**; "the CLI will not interrupt your work" | no: treated as allow |
| Antigravity | `{"decision":"deny","reason":"…"}`, and **must exit 0** | **ignored** (docs: an execution failure, fails open) | runs (docs) | runs (docs) | runs (docs) | only org-required hooks fail closed | yes: `ask`, `force_ask`, `deny_unless_prior_grant` |
| OpenCode | `throw new Error("reason")` inside the hook | n/a (in-process) | n/a | none | n/a | n/a | V2 `permission.hook("evaluate")` |
| Devin CLI | `{"decision":"block","reason":"…"}`; nested shape parsed but undocumented | blocks | runs | runs | runs | none found | ❓ |
| Goose | `{"decision":"block","reason":"…"}` (`deny` is **not** accepted) | blocks | runs | runs (30 s) | runs | `on_failure: "block"` | ❓ |
| Qwen Code | nested, as Claude | blocks | runs | runs | runs | `onFailure: "block"` | yes |
| Crush | `{"decision":"deny"}`; v1.0 source also reads the nested shape and maps `block` | blocks | runs | runs (30 s) | runs | `on_error: "deny"` | ❓ |
| Mistral Vibe | `{"decision":"deny","reason":"…"}`, and **must exit 0** | **ignored** (a hook failure; the call runs) | runs | runs (60 s) | runs | `strict = true` | ❓ |
| Cline | `{"cancel":true,"errorMessage":"…"}`; stops the **whole run**, not one call | **ignored**; the call runs | runs | runs (30 s VS Code, 120 s CLI/SDK) | runs | none | no |
| Reasonix (discontinued) | none for native hooks: a JSON deny is ignored, so use exit 2 | blocks | runs; a spawn error blocks (source) | **blocks** | runs | already fail-closed on timeout | no |
| ZCode | nested, as Claude (**flat `permissionDecision` is dropped**); legacy `decision:"block"` works | blocks, even with empty stderr | runs | runs | runs | `onError: "deny"` | ❓ |
| CodeBuddy Code | nested, as Claude (**flat `permissionDecision` is ignored**, live 2.190.0); `decision:"block"` works | blocks (reason read from stdout before stderr) | runs (live) | **blocks** (live) | ❓ | ❓ | yes |
| Qoder CLI | nested, as Claude; `hookEventName` required. Top-level `decision` must be `deny`, not `block` (bundle 1.1.107) | blocks | runs | ❓ | ❓ | ❓ (http hooks fail open) | ❓ |
| Open Interpreter | nested, as Codex (same engine) | blocks only with stderr | runs | runs | runs | none in 0.0.71; unreleased `main` adds `onFailure: "block"` | as Codex |
| Letta Code (hooks deprecated) | **no JSON deny**: exit 2 + stderr only | blocks | runs (source) | runs (source; timeout in ms) | runs | none | no |
| Freehand | **no JSON**: any non-zero `pre_bash` exit blocks | blocks | **blocks** | **blocks** (15 s) | n/a | already fail-closed | no |
| OpenHands | `{"decision":"deny","reason":"…"}` | blocks; a stdout `allow` can't undo it (source) | runs | runs (source) | ❓ | none found | ❓ |
| Hermes (shell hooks) | `{"decision":"block","reason":"…"}` | blocks | runs | runs (60 s) | runs | `fail_closed: true` (`pre_tool_call` only) | no; `{"action":"approve"}` escalates |
| OpenClaw (in-process) | return `{ block: true }` from `before_tool_call` | n/a | **blocks** on throw | **blocks** | n/a | already fail-closed | — |
| Pi (in-process) | return `{ block: true, reason }` from `tool_call` | n/a | **blocks** on throw | no handler timeout | n/a | already fail-closed | — |
| oh-my-pi (in-process) | return `{ block: true, reason }` from `tool_call` | n/a | **blocks** on throw | **blocks** (30 s) | n/a | already fail-closed | — |
| Kilo Code (in-process) | `throw` in `tool.execute.before` | n/a | n/a | none | n/a | n/a | — |
| Windsurf (legacy) | **no JSON**: exit 2 + plain-text stderr is the only channel | blocks | ❓ | ❓ | ❓ | ❓ | no |

**The column that bites most:** "Exit 2 + stderr". It means *block* on Claude, Gemini (with output), Factory, Kimi, Devin, OpenHands and Windsurf. It means *block, but drop your JSON* on Cursor, and *block only with stderr* on Codex. On Copilot it means *deny without telling the model why*, and on Antigravity, Mistral Vibe and Cline it means *let it through*. A hook that only ever does `exit 2` therefore fails open on all three. Goose wants `decision:"block"` and ignores `deny`, while Crush and Mistral Vibe want `deny`, so a flat JSON deny also isn't portable.

---

## 4. "No opinion" is not "allow"

Most hooks observe far more calls than they block. The "I have nothing to say" output differs per agent, and the wrong choice either approves the call or breaks it.

| Agent | Print this when you have no opinion | Don't print | Why |
|---|---|---|---|
| Claude Code | nothing, or `{}` | `permissionDecision:"allow"` | `allow` skips the permission prompt. Live (everyhook): it let `mkdir` through in default mode, headless. |
| Codex CLI | nothing | `{}`, bare `allow` | Output is a strict wire format: unknown keys are rejected, and live a bare `allow` was refused as unsupported. |
| Gemini CLI | `{}` | `ask` | Non-JSON is treated as allow. Always print JSON, because stderr is parsed as the decision when stdout is empty (agenthooks). |
| Copilot CLI | nothing, exit 0 | any non-zero exit | Exit status, not stdout, is the risk. |
| Cursor | `{}` | ❓ explicit `{"permission":"allow"}` | Disputed. Hook answers are merged, and claw-hooks reports that a higher-priority `allow` can override another hook's `deny`. everyhook and ast-cx-hooks print `allow` because invalid JSON blocks. `{}` is valid JSON and grants nothing. |
| Factory Droid | nothing | `permissionDecision:"allow"` | `allow` outranks "proceed" in Droid's merge order (proceed < allow < ask < block). |
| Kimi Code | **nothing** | any text | Exit-0 stdout on prompt events is appended to the model's context. |
| Antigravity | `{"decision":"allow"}` | `{}`, nothing | `decision` is required on PreToolUse. `allow` defers to the next hook or the default policy; `auto_approve` skips the prompt. |
| OpenCode | return normally | — | |

---

## 5. Payload differences

**Tool name field**

| Field | Agents |
|---|---|
| `tool_name` | Claude, Codex, Gemini, Cursor `preToolUse`, Factory, Kimi, Devin, Copilot in Claude-compatible (PascalCase) mode |
| `toolName` | Copilot CLI camelCase events |
| `toolCall.name` | Antigravity |
| none | Cursor `beforeShellExecution` (only `command`); Windsurf (`agent_action_name` plus `tool_info`) |

**Tool input quirks**
- **Copilot CLI `toolArgs`** was a JSON-encoded string up to 1.0.80 and is an object from 1.0.81 (agenthooks). The captured 1.0.62 payload was a string (ast-cx-hooks). Accept both.
- **Cursor MCP `tool_input`** is a JSON string; on `preToolUse` it is an object. Four of the seven projects parse it.
- **Codex `apply_patch`:** the patch text is in `tool_input.command`. Find target paths by parsing every `*** Add File:` / `*** Update File:` / `*** Delete File:` / `*** Move to:` header, not just the first one ([§7](#7-blind-spots-and-bypasses)).
- **Factory `ApplyPatch`:** input is `{"input": "<patch>"}`, and the model sometimes double-encodes it as a JSON string inside the string (live).
- **Gemini** merges `hookSpecificOutput.tool_input` shallowly into the arguments, so you can't delete a key.
- **Copilot CLI payloads usually carry no event name**: agenthooks rebuilds it from which fields are present. Antigravity before 1.5.9 had none either. Put the event in the installed command (`--event=PreToolUse`).

**MCP tool naming**

| Pattern | Agents |
|---|---|
| `mcp__<server>__<tool>` | Claude, Codex, Kimi, Copilot, Devin |
| `<server>___<tool>` (three underscores); regex matchers test this form, so `mcp__.*` matches nothing. Only an exact-name matcher also accepts `mcp__<server>__<tool>` | Factory Droid (official docs, 2026-12-15; the exact payload `tool_name` is not shown there) |
| `mcp_<server>_<tool>` (single underscore, so ambiguous when names contain `_`) | Gemini |
| `MCP:<tool>` | Cursor |
| `call_mcp_tool`, with the server and tool inside `args` | Antigravity |
| `<server>_<tool>`, indistinguishable from native tools | OpenCode |
| `mcp_call_tool` meta-tool, with the server and tool inside `tool_input` | Devin |

---

## 6. Double-fire map

Several agents load **other agents' hook files**, and some fire two events for one call. A hook installed natively and also inherited runs twice. Both runs carry the *host* agent's tool names, so a Claude-shaped hook that matches `Bash` never fires for Devin's `exec` or Cursor's `Shell`.

| Host agent | Also runs hooks from | Source |
|---|---|---|
| Cursor (Agents Window) | `.claude/settings.local.json`, `.claude/settings.json`, `~/.claude/settings.json`. On by default ("Include Third-Party Plugins, Skills, and Other Configs") | official |
| Devin CLI | `~/.claude/settings(.local).json`, `~/.claude.json`, `.claude/settings(.local).json`. On by default (`read_config_from.claude`). Also converts `.windsurf/hooks.json` | official + binary |
| Copilot CLI | repo `.claude/settings.json` and `.claude/settings.local.json` | official |
| Copilot in VS Code | repo `.claude/settings*.json` (Local harness only with `chat.useClaudeHooks`). It reads **the same `~/.copilot/hooks` and `.github/hooks` dirs as Copilot CLI** | official + agenthooks |
| Trae | `~/.claude/settings.json`, `.claude/settings.json`, `.claude/settings.local.json`. **Off** by default (opt-in switch) | official |
| Grok Build Terminal UI | `.claude/settings.json`, `.cursor/hooks.json` | claw-hooks |
| Codex | `hooks.json` **and** inline `[hooks]` in the same layer both load (Codex warns) | official |

**Within one agent**
- **Cursor** fires `preToolUse` *and* `beforeShellExecution` / `beforeMCPExecution` for the same call. agenthooks dedups them with a 30 s on-disk marker.
- **Codex** fires both `PreToolUse` and `PermissionRequest` for a command that needs approval (claw-hooks).
- **Copilot plugins:** the CLI parses both `<root>/hooks.json` and `<root>/hooks/hooks.json`, so shipping both registers twice (agenthooks).
- **Windsurf:** `post_cascade_response` and `post_cascade_response_with_transcript` both fire at stop. Register one.
- **Kimi** does the opposite: it dedups identical hook commands per event, so two hooks that need to run separately must have different argv.

- **Open Interpreter:** unreleased `main` moves its project folder to `.codex/`, so on a machine with Codex hooks the same hook would fire in both agents (source, 2026-12-15).

---

## 7. Blind spots and bypasses

These are calls that never reach your pre-tool hook. A policy that relies only on pre-tool hooks misses them.

| Agent | What slips past | Close it with |
|---|---|---|
| Claude Code | Shell commands injected by skills and slash commands don't fire `PreToolUse` | the `PreSkillShellCommand` event (official) |
| Claude Code | `@file` reads; the expanded body of `/skill` and MCP prompts (`UserPromptSubmit` sees only the typed `/cmd args`) | `UserPromptExpansion`; a sandbox for reads |
| Codex | Hooks fire only for `Bash`, `apply_patch` and MCP (agenthooks); current source also covers `spawn_agent` (alias `Agent`) | sandbox mode for the rest |
| Codex | Multi-file `apply_patch`: ast-cx-hooks scans **only the first file section**, so files after it skip the write gate | parse every file header |
| Antigravity | `run_command` with `RunPersistent:true`, then `manage_task` `send_input`: the later commands never pass `CommandLine` | include `manage_task` in the matcher (claw-hooks) |
| Devin CLI | `write_to_process` input to an interactive shell; MCP through `mcp_call_tool` | screen `write_to_process` and unpack `mcp_call_tool` |
| Cursor | The `AskQuestion` tool fires no hooks. Cloud agents lack `sessionStart`, `sessionEnd` and the MCP events | — |
| Cursor CLI | ❓ `beforeReadFile` may run **after** the file has been read (CLI bundle read, Prismor survey; the official docs say before) | a sandbox for reads |
| OpenCode | Code mode: model-written JS calls MCP tools, and each nested call reuses the outer call ID | key on input, not call ID |
| OpenClaw | With Claude-CLI OAuth model auth, the tool loop runs inside Claude Code and **no OpenClaw tool hooks fire** | govern Claude Code too |
| Copilot CLI | Hooks run in order and stop at the first deny, so a logger after a gate never sees the blocked call. `userPromptSubmitted` output is dropped | put loggers first |
| All, on Windows | Claude paths arrive with backslashes, and `/`-based checks miss them. Claude without Git Bash only has `PowerShell`. Codex before 0.174 turned exit 2 into exit 1 | normalise paths; match `Bash\|PowerShell` |

---

## 8. Stop hooks and loops

On Stop events, "block" means **keep working**: Claude/Codex `{"decision":"block"}`, Cursor `followup_message`, Antigravity `decision:"continue"`, and Gemini `AfterAgent` `decision:"deny"` (retry). So:

- **Never fail closed on Stop.** A crashing Stop hook that fails closed keeps the agent running forever (claw-hooks, everyhook).
- **Check the loop guard:** `stop_hook_active` (Claude, Codex, Factory) or `loop_count` (Cursor). Antigravity and Copilot CLI have **no guard**; Antigravity's `executionNum` only counts attempts. Keep your own counter, as agenthooks does (cap 5).
- **Claude Code cowork skips async Stop hooks**, so render Stop hooks synchronously (agenthooks).

- **CodeBuddy Code** inverts Claude Code here: a Stop hook returning `continue: false` keeps the agent **working** (official docs, 2026-12-15).

---

## 9. Installer checklist

Installing into other people's config files is where the third-party projects have the most bugs. This checklist is everyhook's design, which was the only one of the seven to do all of it, plus the failure that each item prevents in the others.

| Do | Failure seen when skipped |
|---|---|
| Edit the file in place, keeping formatting and other keys. Refuse a file you can't parse. | agenthooks and weykon/agent-hooks overwrite the **whole** file when it fails to parse (comments, trailing commas). |
| Merge into the event's array; never replace a key. | ast-cx-hooks overwrites any existing Cursor or Windsurf hook on the same event. |
| Identify your own entries exactly, for example by parsing the command line you wrote. | agenthooks treats any entry containing the substring `agenthooks` as its own, and deletes it. |
| Write timestamped backups. | ast-cx-hooks and weykon keep one `.bak`, overwritten on every run, so the second install loses the original. |
| Write atomically (temp file + rename). | Others use plain `WriteFile`. |
| Ship an uninstall that restores the original bytes. | Only everyhook has one. |
| Install only the events your binary handles. | ast-cx-hooks installs every route but exits 1 on routes with no handler. On Copilot `preToolUse` that is a deny on every call. |
| Use an absolute path, and keep `"`, `$`, backticks, `%` and newlines out of it. | **Cursor silently ignores the whole `hooks.json` if any command contains a `scheme://` URL** (agenthooks). |
| Write the timeout in the agent's own unit and field. | Gemini is ms, so `30` means 30 ms. VS Code reading the wrong key (`timeout` vs `timeoutSec`) falls back to 30 s. Auggie's nested-form `timeout` is ms. |
| Add the native fail-closed switch on gate events only (`onFailure:"block"` for Claude and Factory, `failClosed:true` for Cursor). | — |
| Handle trust: pre-seed the Codex hook hash in `[hooks.state]`, or tell the user to approve in `/hooks`. Same for Gemini's fingerprint prompt, the Factory TUI folder trust, Copilot workspace admission and Grok `/hooks-trust`. | An untrusted Codex hook is **skipped silently**; `codex exec` prints nothing. |
| Tell the user to start a new session. | Claude Code reads settings only at session start. |
| Write `"version": 1` in Copilot and Cursor files. | Copilot silently ignores a file whose `version` isn't 1 (everyhook, live). |

---

## 10. Testing hooks against real agents

Docs drift weekly, so a fact is only verified once it has been run. The pattern that works best, from everyhook and agenthooks:

1. **Fake the model, not the agent.** Point the real agent binary at a scripted model API on `127.0.0.1` that returns one tool call per turn: Messages API for Claude, Responses for Codex, `generateContent` for Gemini, chat completions for Copilot. This needs no tokens or login, and the run is deterministic.
2. **Run a conformance grid** for each agent: empty stdout, exit 2, exit 2 with empty stderr, exit 1, exit 3, `{not json`, plain text, timeout, deny JSON, ask JSON, allow JSON, legacy `decision:block`, and context. Infer the outcome from whether PostToolUse fired and whether a marker string from the reason reached the model.
3. **Record fixtures per agent version.** Scrub paths, fail the run if the OS username leaks, and tag each fixture `recorded` or `documented`.
4. **Keep a quirk registry** (agenthooks has 54 entries). Each quirk names the version it was seen on, and the registry doubles as the test plan.
5. **Re-run weekly against the latest binaries** on Linux, macOS and Windows. everyhook's recordings are Windows-only; agenthooks' e2e is opt-in and skips Antigravity, OpenClaw and VS Code.

---

## 11. Where the sources disagree

| Question | Claim A | Claim B | What to do now |
|---|---|---|---|
| Antigravity: what happens on `{}`, crash or timeout? | **Official:** fails open on non-zero exit, timeout, invalid JSON or an unknown decision | **agenthooks** (agy 1.5.9): `{}` or an unknown decision **denies**; crash or timeout blocks | Always print an explicit `decision`, and never rely on exit codes. |
| Copilot in VS Code: flat or nested deny? | **Official VS Code page:** flat `permissionDecision` | **agenthooks** (live corpus) and **ast-cx-hooks:** nested `hookSpecificOutput`. Our 12-08 source read: the Local harness ignores flat | VS Code has two harnesses; treat this as ❓ per harness. |
| Cursor no-opinion output | `{}` (agenthooks, claw-hooks: an `allow` can override a sibling's deny) | explicit `{"permission":"allow"}` (everyhook, ast-cx-hooks: invalid JSON blocks) | `{}`; it is valid JSON and grants nothing. |
| Gemini `ask` | **Official:** not a value | everyhook (0.64.0, live): ends a headless run with no output · agenthooks: "undocumented but honored" · agent-hook-schemas: v0.55.1+ · **source** (2026-12-22): implemented, forces a confirmation | Don't send `ask` to Gemini. |
| Gemini exit codes | **Official:** 0 ok, 2 block, others warn | everyhook (live): exit 2 needs non-empty stderr; exit 3 also blocks · agenthooks: any non-zero except 1 blocks · **source** (`hookRunner.ts`, 2026-12-22) agrees with both: JSON is honoured at any exit code; plain text denies unless the code is 0 or 1; no output is no decision | Answer with JSON and exit 0. |
| Codex fail-closed switch | **Official:** none documented | agent-hook-schemas models an `onFailure` config field · **source** (`main` and 0.180.0, 2026-12-22) accepts `onFailure: "block"` on synchronous blocking events | Set it if you like, but treat Codex as fail-open until it is documented. |
| Copilot `version` field | **Official / schemas:** `version: 1` required | everyhook (live): a file with no `version` ran; a wrong value was ignored silently | Always write `1`. |
| Copilot in VS Code shell tool name | `run_in_terminal` (agenthooks, from the extension's wire table plus a live capture) | `runTerminalCommand` (ast-cx-hooks, from docs) | Match both. agenthooks found a deny on `copilot_*` names that never fired. |
| Windsurf `hooks.json` shape | `{"hooks":{"pre_run_command":[{"command":…,"show_output":…}]}}` (claw-hooks) | flat `{"pre_run_command":{"command":…}}` (ast-cx-hooks) | ❓ No official page remains. |
| Codex shell tool name in payloads | `Bash` for shell and `exec_command` (official, 2026-12-15; everyhook live on 0.163.0; claw-hooks) | `shell` (agenthooks fixtures, Codex 0.142–0.145, provenance unstated) | Match `Bash\|shell`; a `^shell$` matcher never fires on current Codex. |
| Kiro PreToolUse exit codes | Any non-zero exit blocks (kiro.dev `/docs/hooks/actions/`) | Only exit 2 blocks (kiro.dev exit-codes page, 2.x and IDE 1.0 pages) | Exit 2 to block, and keep other failures at exit 0, so both readings agree. |
| Cursor loop limit | `loop_count` limit 5 (agenthooks, ast-cx-hooks comments) | ast-cx-hooks code trips at 3 | Keep your own cap. |
| OpenClaw: `before_tool_call` throws or times out | **Source** (`hook-runner-global.ts`, 2026-12-22): `fail-closed` | Prismor survey (2026.3.2): the call runs | Fails closed on current builds. Return `{ block: true }` yourself if you support old ones. |
| Factory Droid MCP tool name in hooks | **Official:** exact `mcp__<server>__<tool>`, or a regex on `<server>___<tool>` | Prismor survey: `mcp__<server>__<tool>` | Match both spellings. |
| CodeBuddy input rewrite key | **Official:** `modifiedInput` | Prismor survey: `updatedInput` | ❓ Test on your version. |

---

## 12. Which project to start from

| Project | Language | Agents | Strongest at | Weakest at | Basis |
|---|---|---|---|---|---|
| [speakeasy-api/agenthooks](https://github.com/speakeasy-api/agenthooks) | Go | 10: Claude, Codex, Cursor, Gemini, Kimi, Copilot CLI, VS Code, Antigravity, OpenCode, OpenClaw | Widest coverage; typed native structs; a 54-entry quirk registry; MCP inventory resolution; ask/deny degrade matrix | Installer overwrites unparseable files; no uninstall or backups; the OpenCode shim fails open on timeout whatever the fail mode says | Live e2e for 7 agents, fixtures for 10 |
| [nrzz/everyhook](https://github.com/nrzz/everyhook) | Node, zero deps | 5: Claude, Codex, Gemini, Copilot CLI, Cursor | **Most trustworthy evidence**: every claim tagged `binary` or `docs`; a real-binary conformance grid; the best installer (text-preserving, backups, atomic writes, byte-exact uninstall) | Recordings are Windows-only; Cursor never run; a crashing hook denies while a hanging one allows | Live, real binaries |
| [Checkmarx/ast-cx-hooks](https://github.com/Checkmarx/ast-cx-hooks) | Go | 8: Claude, Cursor, Windsurf, Factory, Gemini, VS Code, Copilot CLI, Codex | Readable per-agent support matrix; only source for Windsurf and Factory in Go | Mostly docs-modeled; installer bugs (see [§9](#9-installer-checklist)); first-file-only `apply_patch` scan; branded deny text | 1 captured payload |
| [owayo/claw-hooks](https://github.com/owayo/claw-hooks) | Rust | 7: Claude, Cursor, Windsurf, Antigravity, Codex, Grok, Devin | Fail-closed gate design; shell AST parsing; documents the Antigravity `manage_task` bypass | No installer; deny-only; docs-modeled | Hand-written JSON |
| [mherod/agent-hook-schemas](https://github.com/mherod/agent-hook-schemas) | TypeScript (Zod) | 6: Claude, Codex, Copilot, Gemini, Cursor, Antigravity | Most complete **event and field schemas** (35 Claude events); config-layer merge and matcher resolution | Doesn't run or install hooks; no exit-code semantics; no LICENSE file | Docs only |
| [weykon/agent-hooks](https://github.com/weykon/agent-hooks) | Rust | 7 (registration only) | — | Registers one bridge command; the bridge isn't in the repo; no tests | ❓ |
| [Achitokun14/universal-agentic-setup](https://github.com/Achitokun14/universal-agentic-setup) | shell / Python | 26 for rules and MCP; hooks for Claude only | Rules, MCP and skills rendering | Hooks for Claude Code only | Docs |

**Short version:** use everyhook for evidence and installer design, agenthooks for coverage and the quirk list, agent-hook-schemas for payload types, and this repo's `tools/` pages for agents none of them cover. No project covers Factory Droid, Devin or Windsurf with live evidence. Those rows here come from official docs and our own probes.

---

## Sources

| Source | What it gave | Fetched / commit | Label |
|---|---|---|---|
| https://code.claude.com/docs/en/hooks | Claude Code events, deny shapes, `onFailure`, timeouts | 2026-12-15 | [official] |
| https://learn.chatgpt.com/docs/hooks | Codex events, nested deny, unsupported `ask`, trust | 2026-12-15 | [official] |
| https://geminicli.com/docs/hooks/reference/ | Gemini decisions, exit codes, ms timeouts | 2026-12-15 | [official] |
| https://docs.github.com/en/copilot/reference/hooks-reference | Copilot CLI flat deny, fail-closed preToolUse, fail-open timeouts | 2026-12-15 | [official] |
| https://code.visualstudio.com/docs/agent-customization/hooks | VS Code agent hooks (Preview) | 2026-12-15 | [official] |
| https://docs.grok.com/build/agents-window/hooks | Cursor / Agents Window hooks (redirected from cursor.com) | 2026-12-15 | [official] |
| https://docs.grok.com/build/agents-window/reference/third-party-hooks | Cursor loading Claude hooks | 2026-12-15 | [official] |
| https://docs.factory.com/harness/hooks | Factory Droid nested deny, `onFailure`, trust | 2026-12-15 | [official] |
| https://www.kimi.com/code/docs/en/kimi-code-cli/customization/hooks.html | Kimi Code events, nested deny, fail-open | 2026-12-15 | [official] |
| https://antigravity.google/docs/hooks/ | Antigravity decisions, exit-0 requirement, fail-open | 2026-12-15 | [official] |
| https://opencode.ai/v1/docs/plugins · https://opencode.ai/docs/build/plugins/migrate-v1 | OpenCode V1/V2 plugins, throw to block | 2026-12-15 | [official] |
| https://docs.devin.ai/cli/extensibility/hooks/overview | Devin CLI hooks and Claude config import | 2026-12-15 | [official] |
| [speakeasy-api/agenthooks](https://github.com/speakeasy-api/agenthooks) | quirks, codecs, e2e | `67132a2` | [third-party] |
| [nrzz/everyhook](https://github.com/nrzz/everyhook) | binary conformance grid, installer | `f997b84` (v1.5.3) | [third-party] |
| [Checkmarx/ast-cx-hooks](https://github.com/Checkmarx/ast-cx-hooks) | per-agent matrix, captured Copilot payload | `5b8329e` | [third-party] |
| [owayo/claw-hooks](https://github.com/owayo/claw-hooks) | gate design, Antigravity/Grok/Devin quirks | `06443f3` (v26.11.100) | [third-party] |
| [mherod/agent-hook-schemas](https://github.com/mherod/agent-hook-schemas) | event and field schemas | `4868283` (v0.4.0) | [third-party] |
| [weykon/agent-hooks](https://github.com/weykon/agent-hooks) | config paths | `d302bdd` | [third-party] |
| [Achitokun14/universal-agentic-setup](https://github.com/Achitokun14/universal-agentic-setup) | Claude hook notes | `af22363` | [third-party] |
| Live probes, 2026-12-08: Factory Droid 1.29.0 (flat vs nested vs exit-2 deny), Kimi Code 2.9.1; binary reads of Devin CLI 3000.16.16, Cursor CLI 2026.09.23 and Auggie 1.2.3. Same probe set, published in Prismor's [`AGENT_INTEGRATIONS.md`](https://github.com/PrismorSec/prismor/blob/main/AGENT_INTEGRATIONS.md): CodeBuddy 2.190.0, Kilo 7.8.40, Pi and Cline CLI 3.0.76 (live), Qoder 1.1.107 (bundle) | Droid deny shapes and merge order, Devin `mcp_call_tool`, Auggie ms timeout, CodeBuddy timeout blocks | 2026-12-08 | [live] |
| Upstream source reads: Kimi Code `3d70943`, Gemini CLI `2c4e541`, Qwen Code `6b15ca1`, OpenHands SDK `030faaa`, Codex `254fb63` and `rust-v0.180.0`, Letta Code `8ff5ec2`, OpenClaw `e454477`, Pi `2411087`, oh-my-pi `6259f67` | Deny shapes, failure modes, fail-closed switches | 2026-12-22 | [github] |

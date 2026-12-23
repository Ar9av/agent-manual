# Kiro IDE / CLI

> AI-native IDE and CLI with deep hook support for agent lifecycle control.

**Vendor:** Amazon (Amazon Kiro, built on Amazon Bedrock) | **License:** Proprietary | **Runtime:** Electron (IDE) / Node.js (CLI)

## Links

- Docs (CLI): https://kiro.dev/docs/cli/
- Hooks (IDE + CLI V3; the old `/docs/cli/hooks/` now redirects here): https://kiro.dev/docs/hooks/
- Hook triggers: https://kiro.dev/docs/hooks/types/
- Hook actions: https://kiro.dev/docs/hooks/actions/
- CLI V3 hooks migration: https://kiro.dev/docs/cli/v3/hooks-migration/
- CLI 2.x reference (legacy hooks): https://kiro.dev/docs/cli/2x-reference/
- Exit codes: https://kiro.dev/docs/reference/exit-codes/
- Built-in tools (moved from `/docs/cli/reference/built-in-tools/`): https://kiro.dev/docs/reference/built-in-tools/
- CLI commands: https://kiro.dev/docs/reference/cli-commands/
- Agent config reference: https://kiro.dev/docs/custom-agents/configuration-reference/
- Agent examples: https://kiro.dev/docs/custom-agents/examples/
- Creating custom agents: https://kiro.dev/docs/custom-agents/creating/
- CLI installation: https://kiro.dev/docs/getting-started/installation/
- AWS documentation overview: https://aws.amazon.com/documentation-overview/kiro/

---

## Installation

### IDE

Download the installer from https://kiro.dev/ and follow OS-specific instructions.

**System requirements:**
- macOS: Intel and Apple silicon
- Windows: 10/11 (64-bit only; ARM not supported)
- Linux: glibc 2.39+ (Ubuntu 24+, Debian 13+, Fedora 40+, Arch, Linux Mint 22+)

### CLI

> **Note:** The Kiro CLI is not available via Homebrew. Use the platform-specific installers below.

**macOS / Linux:**

```sh
curl -fsSL https://cli.kiro.dev/install | bash
```

**Windows (PowerShell / Windows Terminal — not Command Prompt):**

See the [CLI installation docs](https://kiro.dev/docs/getting-started/installation/) for the dedicated PowerShell install command. Windows 11 is the supported version.

**Linux system requirement:** glibc 2.34+ (standard on most distros since 2021). For older distros, a musl binary is available — check the [CLI installation docs](https://kiro.dev/docs/getting-started/installation/) for the musl download command. Note: the IDE has a stricter glibc 2.39+ requirement; the CLI glibc floor is lower.

**Launch command:**

```sh
kiro-cli
```

When no subcommand is specified, `kiro-cli` defaults to interactive chat. If the command router integration is installed, `kiro` also works as an alias.

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.kiro/config.yaml` | Global | User settings |
| `.kiro/config.yaml` | Project | Project settings |
| `.kiro/agents/` | Project | Custom agent definitions (JSON) |
| `.kiro/hooks/*.json` | Project | Standalone hook files (CLI V3 and IDE), `"version": "v1"` plus a `hooks` array |
| `~/.kiro/hooks/*.json` | Global | Global standalone hook files (CLI V3) |

## Hooks

Hooks execute custom commands at specific points during agent lifecycle and tool execution.

> **CLI V3 changed the hook format (re-checked 2026-12-15).** V3 uses PascalCase triggers (`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PermissionRequest`, `PostToolUse`, `Stop`, `SubagentStop`, `SessionEnd`, `PreCompact`, `PostCompact`, file and spec-task triggers) in standalone `.kiro/hooks/*.json` / `~/.kiro/hooks/*.json` files, each hook an object with `name`, `trigger`, optional `matcher`, `action` and `timeout`. The 2.x camelCase object in agent JSON below is still accepted as compatibility input; `/upgrade-agent` converts it. 2.x → V3 names: `agentSpawn`→`SessionStart`, `userPromptSubmit`→`UserPromptSubmit`, `preToolUse`→`PreToolUse`, `postToolUse`→`PostToolUse`, `stop`→`Stop`. See the [trigger table](#ide-hook-types) below for which V3 triggers can block.

### CLI 2.x Hook Events (legacy, agent JSON)

| Event | When | Provides | Can Block? |
|-------|------|----------|-----------|
| `agentSpawn` | Agent activated | No tool context | ❌ |
| `userPromptSubmit` | User submits prompt | `prompt` field | ❌ in 2.x (output added to context). V3 `UserPromptSubmit` can block: see exit codes below |
| `preToolUse` | Before tool execution | Tool name + input | ✅ (exit 2) |
| `postToolUse` | After tool execution | Tool name + input + `tool_response` | ❌ |
| `stop` | Assistant finishes responding (end of each turn) | `assistant_response` | ✅ in V3 (JSON stdout); ❓ for 2.x (the 2.x reference doesn't mention it) |

In V3, a `Stop` command hook keeps the session going by writing JSON to stdout (documented on the 2.x reference page's V3 section):

```json
{ "decision": "block", "reason": "Tests failed — re-run and fix before stopping." }
```

The `reason` is injected as a new user message, continuing the conversation.

### Hook Input (stdin JSON)

All events receive:

```json
{
  "hook_event_name": "preToolUse",
  "cwd": "/Users/user/project",
  "session_id": "abc123"
}
```

Tool events (`preToolUse`, `postToolUse`) additionally include:

```json
{
  "tool_name": "execute_bash",
  "tool_input": { "command": "rm -rf dist/" }
}
```

❓ The current official pages don't show the `tool_name` value the shell tool sends (`shell`, `execute_bash` or `execute_cmd`). The example above is from the 2026-06-13 CLI hooks page, which now redirects. Match on the `shell` category in matchers rather than comparing `tool_name` to one string, and V3 tool hooks may also carry different fields (the migration guide says only the V2 harness sends `tool_tags`).

`postToolUse` additionally includes:

```json
{
  "tool_response": { "success": true, "output": "..." }
}
```

`userPromptSubmit` additionally includes:

```json
{
  "prompt": "user's input prompt"
}
```

`stop` additionally includes:

```json
{
  "assistant_response": "The text content of the assistant's last response"
}
```

### Exit Code Behavior

| Code | Meaning |
|------|---------|
| `0` | Success, continue; stdout added to context |
| `2` | Block tool execution (`preToolUse`); stderr sent to LLM. The IDE 1.0 hooks page also lists `UserPromptSubmit` and `PreTaskExec` as blocked by exit 2 |
| Other | Hook failed; stderr shown as warning; execution continues (2.x reference, exit-codes reference, IDE 1.0 page) |

> **The official pages disagree on "other non-zero" (checked 2026-12-15).** [`/docs/hooks/actions/`](https://kiro.dev/docs/hooks/actions/) says that for Pre Tool Use and Prompt Submit, *any* exit code other than 0 blocks. [`/docs/reference/exit-codes/`](https://kiro.dev/docs/reference/exit-codes/), the [2.x reference](https://kiro.dev/docs/cli/2x-reference/) and the [IDE 1.0 hooks page](https://kiro.dev/docs/ide/whats-new-v1/hooks/) say only exit 2 blocks and other codes are warnings. Use exit 2 to block, and don't rely on a crash (exit 1) to fail closed. ❓ Timeout behavior for CLI/IDE command hooks is not stated. The separate Kiro Crew page says Crew-managed `PreToolUse` gates fail closed on timeout or crash, but agent-file hooks "log a warning and the tool runs"; that applies to Crew, not necessarily to plain `kiro-cli`.

### Hook Configuration (timeout / caching)

- **V3 / IDE:** `timeout` in **seconds**, default **60**; `0` disables it; ignored for agent (prompt) actions.
- **2.x (legacy):** default 30 seconds via `timeout_ms` (milliseconds). ❓ Not re-confirmable: the 2.x reference no longer lists `timeout_ms`.
- Caching (2.x): `cache_ttl_seconds: 0` = no caching (default). Values > 0 cache successful results. `agentSpawn` hooks are never cached. ❓ Not mentioned in V3 docs.

### Hook Matcher Syntax

Matchers for `preToolUse` / `postToolUse` accept snake_case canonical names, aliases, wildcards, and MCP notation. In V3, `PreToolUse` / `PermissionRequest` matchers are regexes against tool IDs, plus the categories `read`, `write`, `shell`, `web`, `spec` and the selectors `@mcp`, `@powers`, `@builtin`, `@<server>`, `@<server>/<tool>`; `/upgrade-agent` rewrites `execute_cmd` to `shell`. V3 MCP tool IDs are `mcp_<server>_<tool>`. Use `shell`, which works in both formats:

| Matcher | Matches |
|---------|---------|
| `"read"` or `"fs_read"` or `"fsRead"` | File read tool |
| `"write"` or `"fs_write"` or `"fsWrite"` | File write tool |
| `"shell"` or `"execute_bash"` or `"execute_cmd"` | Shell execution |
| `"aws"` or `"use_aws"` | AWS CLI tool |
| `"@git"` | All git MCP server tools |
| `"@git/status"` | Specific MCP tool |
| `"@builtin"` | All built-in tools |
| `"*"` | All tools |

### Agent Hook Configuration

Agent config files are **JSON** (not YAML), located in `.kiro/agents/`. The example below is the 2.x object form, still accepted in V3 as compatibility input:

```json
{
  "name": "my-agent",
  "model": "claude-sonnet-4",
  "prompt": "You are a careful assistant...",
  "tools": ["read", "write", "shell"],
  "hooks": {
    "agentSpawn": [
      { "command": "~/.kiro/hooks/setup.sh" }
    ],
    "preToolUse": [
      { "matcher": "shell", "command": "~/.kiro/hooks/validate-bash.sh" }
    ],
    "postToolUse": [
      { "command": "~/.kiro/hooks/audit.sh" }
    ],
    "stop": [
      { "command": "~/.kiro/hooks/run-tests.sh" }
    ]
  }
}
```

### IDE Hook Types

The current trigger list has 17 triggers (plus a legacy IDE 0.x Manual hook), shared by the IDE and CLI V3 and configured in the IDE UI or in `.kiro/hooks/*.json`. Availability differs per surface:

| Hook Type | Trigger | Can Block? | Where |
|-----------|---------|-----------|-------|
| Prompt Submit (`UserPromptSubmit`) | User submits a prompt (`USER_PROMPT` env var available) | ✅ (exit 2; see exit-code conflict above) | IDE, CLI, Web |
| Agent Stop (`Stop`) | Agent finishes its turn | ✅ V3 `{"decision":"block"}` continues the session | IDE, CLI, Web |
| Subagent Stop (`SubagentStop`) | A subagent finishes a turn | ✅ sends the subagent one more turn (exit 1 with stderr, or exit 0 with a `block` decision) | CLI V3 |
| Session Start (`SessionStart`, alias `agentSpawn`) | New chat session | ❌ (adds context) | IDE, CLI V3, Web |
| Session End (`SessionEnd`) | CLI V3 session torn down | ❌ | CLI V3 |
| Pre Compaction (`PreCompact`) | Before compaction | ✅ exit 2 cancels compaction | IDE; CLI 3.1.0+ |
| Post Compaction (`PostCompact`) | After compaction | ❌ | IDE; CLI 3.1.0+ |
| Pre Tool Use (`PreToolUse`) | Agent about to invoke a tool | ✅ blocks; Run Command can rewrite input via `updatedInput` | IDE, CLI, Web |
| Permission Request (`PermissionRequest`) | Just before a permission prompt | ✅ exit 2 denies (any deny wins); can't override a policy deny; Run Command only | IDE 1.4.236+; CLI 3.4.0+ |
| Post Tool Use (`PostToolUse`) | Agent completed tool invocation | ⚠️ `block` only gives feedback; the call is not undone | IDE, CLI, Web |
| File Create / File Save / File Delete | Agent creates / saves / deletes matching files (not manual edits) | ❌ | IDE; CLI V3 |
| Pre Task Execution (`PreTaskExec`) | Spec task status → in_progress | ❓ (types page gives no mechanism; IDE 1.0 page says exit 2 blocks) | IDE; CLI V3 |
| Post Task Execution | Spec task status → completed | ❌ | IDE; CLI V3 |
| Manual Trigger | User manually executes on demand | N/A | CLI V3 lists it; IDE can't create new ones |

IDE hooks support two action types: **Ask Kiro** (agent prompt) or **Run Command** (shell).

## Built-in Tools

Tool names are **snake_case**. `Edit` and `LS` do not exist as built-in tools. This is the CLI 2.x list; the reference page now points to a separate V3 tool catalog, says `aws` and `tool_search` are 2.x-only, and V3 local sessions load MCP tools through `tool_load` / `tool_call`.

| Tool | Aliases | Description |
|------|---------|-------------|
| `read` | `fs_read`, `fsRead` | Read files, folders, and images |
| `glob` | — | File discovery using glob patterns (respects .gitignore) |
| `grep` | — | Fast content search using regex (respects .gitignore) |
| `write` | `fs_write`, `fsWrite` | Create and edit files |
| `shell` | `execute_bash`, `execute_cmd` | Execute bash commands |
| `aws` | `use_aws` | Make AWS CLI calls |
| `web_search` | — | Search the web |
| `web_fetch` | — | Fetch content from a URL |
| `code` | — | Code intelligence: symbol search and LSP integration |
| `introspect` | — | Self-awareness about Kiro CLI features via official docs |
| `tool_search` | — | Find and load MCP tools on demand |
| `delegate` | — | Delegate tasks to background agents asynchronously |
| `subagent` | `use_subagent` | Delegate to specialized subagents running in parallel |
| `report` | — | Open browser to pre-filled GitHub issue template |
| `session` | — | Temporarily override CLI settings for current session |
| `goal` | — | Manage goal-driven iterative loops with built-in verification |
| `knowledge` | — | Store/retrieve information across sessions *(experimental)* |
| `thinking` | — | Internal reasoning for complex tasks *(experimental)* |
| `todo` | — | Create and manage ToDo lists for multi-step tasks *(experimental)* |

## MCP Support

Kiro CLI supports MCP servers for extending tool capabilities. Configure in `.kiro/settings/mcp.json` (workspace) or `~/.kiro/settings/mcp.json` (user) under `mcpServers`. MCP tools are referenced in hooks and tool lists with `@server-name` or `@server-name/tool-name` notation.

## Custom Agents

Agent definitions are **JSON files** in `.kiro/agents/`. The system prompt field is `"prompt"` (not `"system"`).

```json
{
  "name": "code-reviewer",
  "model": "claude-opus-4",
  "prompt": "You are a strict code reviewer...",
  "tools": ["read", "grep", "glob"],
  "hooks": {
    "preToolUse": [
      { "matcher": "write", "command": "./hooks/block-writes.sh" }
    ]
  }
}
```

Additional agent config fields: `description`, `toolAliases`, `allowedTools`, `toolsSettings`, `mcpServers`, `resources`, `keyboardShortcut`, `welcomeMessage`, `includeMcpJson`.

The `prompt` field accepts inline text or a `file://` URI (e.g. `"file://./prompts/expert.md"`).

## Notes

- Kiro is built on Amazon Bedrock and is an AWS/Amazon product.
- `userPromptSubmit` hook output is injected into the conversation context, not shown to the user.
- IDE hooks and CLI V3 hooks share the same trigger model and the same `.kiro/hooks/*.json` files; CLI 2.x hooks lived only in agent JSON.
- CLI `kiro-cli` is distinct from the IDE; the IDE is a GUI application (Electron-based).

## Sources

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| CLI hooks reference | https://kiro.dev/docs/cli/hooks/ | 2026-06-13 | [official] |
| Hooks overview (V3 + IDE; `/docs/cli/hooks/` and `/docs/cli/v3/hooks` now redirect) | https://kiro.dev/docs/hooks/ | 2026-12-15 | [official] |
| Hook triggers (17, blocking per trigger, matchers) | https://kiro.dev/docs/hooks/types/ | 2026-12-15 | [official] |
| Hook actions (any non-zero exit blocks Pre Tool Use / Prompt Submit; `timeout` 60 s) | https://kiro.dev/docs/hooks/actions/ | 2026-12-15 | [official] |
| CLI V3 hooks migration (2.x → V3 names, `.kiro/hooks/`, legacy object still accepted) | https://kiro.dev/docs/cli/v3/hooks-migration/ | 2026-12-15 | [official] |
| CLI 2.x reference (2.x exit codes; V3 `Stop` `{"decision":"block"}`) | https://kiro.dev/docs/cli/2x-reference/ | 2026-12-15 | [official] |
| Exit codes reference (hook exit 2 blocks PreToolUse; other = warning) | https://kiro.dev/docs/reference/exit-codes/ | 2026-12-15 | [official] |
| IDE 1.0 hooks (exit 2 blocks PreToolUse/UserPromptSubmit/PreTaskExec; other non-zero = error) | https://kiro.dev/docs/ide/whats-new-v1/hooks/ | 2026-12-15 | [official] |
| Built-in tools (moved; `shell` aliases `execute_bash`, `execute_cmd`) | https://kiro.dev/docs/reference/built-in-tools/ | 2026-12-15 | [official] |
| Kiro Crew hooks (Crew-only fail-closed gate; agent-file hooks fail open) | https://kiro.dev/docs/crew/capabilities/hooks/ | 2026-12-15 | [official] |
| IDE hooks overview | https://kiro.dev/docs/hooks/ | 2026-06-13 | [official] |
| IDE hook types | https://kiro.dev/docs/hooks/types/ | 2026-06-13 | [official] |
| CLI built-in tools | https://kiro.dev/docs/cli/reference/built-in-tools/ | 2026-06-13 | [official] |
| CLI commands reference | https://kiro.dev/docs/cli/reference/cli-commands/ | 2026-06-13 | [official] |
| Agent config reference | https://kiro.dev/docs/cli/custom-agents/configuration-reference/ | 2026-06-13 | [official] |
| CLI installation | https://kiro.dev/docs/cli/installation/ | 2026-06-13 | [official] |
| IDE installation | https://kiro.dev/docs/getting-started/installation/ | 2026-06-13 | [official] |
| AWS documentation overview (vendor confirmation) | https://aws.amazon.com/documentation-overview/kiro/ | 2026-06-13 | [official] |
| Arm install guide (curl install command) | https://learn.arm.com/install-guides/kiro-cli/ | 2026-06-13 | [official] |
| Moved page (old `/docs/cli/custom-agents/configuration-reference/` now says "has moved") | https://kiro.dev/docs/custom-agents/configuration-reference/ | 2026-12-15 | [official] |
| Moved page (old `/docs/cli/custom-agents/creating/` now says "has moved") | https://kiro.dev/docs/custom-agents/creating/ | 2026-12-15 | [official] |
| Moved page (old `/docs/cli/custom-agents/examples/` now says "has moved") | https://kiro.dev/docs/custom-agents/examples/ | 2026-12-15 | [official] |
| Moved page (old `/docs/cli/installation/` now says "has moved") | https://kiro.dev/docs/getting-started/installation/ | 2026-12-15 | [official] |
| Moved page (old `/docs/cli/reference/cli-commands/` now says "has moved") | https://kiro.dev/docs/reference/cli-commands/ | 2026-12-15 | [official] |

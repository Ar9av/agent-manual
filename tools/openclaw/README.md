# OpenClaw

> Self-hosted multi-channel gateway connecting messaging apps (Discord, Slack, WhatsApp, Telegram, and more) to AI coding agents, with extensible hooks and robust multi-agent tool sandboxing.

**Vendor:** OpenClaw (community) | **License:** MIT | **Runtime:** Node.js / TypeScript

## Links

- Docs: https://docs.openclaw.ai
- Hooks Documentation: https://docs.openclaw.ai/automation/hooks
- Apply Patch Tool: https://docs.openclaw.ai/tools/apply-patch
- GitHub: https://github.com/openclaw/openclaw

---

## Installation

### Via npm
```sh
npm install -g openclaw@latest
```

### Via Binary Installer
```sh
curl -fsSL https://openclaw.ai/install | bash
```

Requires Node 24.15.0+ (recommended default) or Node 22 LTS (22.22.3+); Node 25.9.0+ is also supported. Node 23 is unsupported. Requires an API key from your chosen provider. After install:
```sh
openclaw onboard --install-daemon
openclaw dashboard
```

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.openclaw/openclaw.json` | Global | User-level settings (JSON5 format — comments and trailing commas allowed) |
| `~/.openclaw/hooks/` | Global | Managed hook definitions shared across workspaces |
| `<workspace>/hooks/` | Project | Workspace-level hook overrides |

> **Config format is JSON5**, not YAML. The main config file is `~/.openclaw/openclaw.json`. Configuration can be split across multiple files using the `$include` directive.

Additional files:
- `auth-profiles.json` — Per-agent authentication credentials
- `sessions.json` — Session state and cron history
- `.env` / `~/.openclaw/.env` — Environment variables
- `secrets.json` — Optional secrets storage (when file-based secret provider is configured)

## Instruction Files

OpenClaw loads natural-language system instructions and steering prompts from workspace files. Confirmed bootstrap files (seeded during `openclaw onboard`):

| File | Purpose |
|------|---------|
| `AGENTS.md` | Agent tool instructions and reference |
| `SOUL.md` | Agent persona, tone, and core behavioral boundaries |
| `IDENTITY.md` | Agent name, ID, role label, and routing metadata |
| `USER.md` | User preferences and context collected during bootstrap |
| `TOOLS.md` | Tool usage instructions injected at bootstrap (confirmed in official bootstrapping docs) |
| `HEARTBEAT.md` | Seeded during onboard bootstrap; used for heartbeat/background-cycle context |
| `BOOTSTRAP.md` | First-run ritual orchestrator; removed after bootstrap completes |

> **BOOT.md is not confirmed in live docs.** It appears in a bundled hook example (`boot-md`) but is not a standard instruction file. Removed from the primary list.

### Loading Extra Instructions
Additional instructions can be automatically injected across multi-project setups via the bundled `bootstrap-extra-files` internal hook:
```json
{
  "hooks": {
    "internal": {
      "entries": {
        "bootstrap-extra-files": {
          "enabled": true,
          "paths": ["packages/*/AGENTS.md", "packages/*/TOOLS.md"]
        }
      }
    }
  }
}
```

## Hooks

OpenClaw features two distinct hook systems depending on the required level of automation: **Internal Hooks** for event-driven side effects and **Plugin Hooks** for in-process lifecycle policy enforcement.

---

### 1. Internal Hooks (Coarse Operator Automation)
Internal hooks are event-driven, non-blocking TypeScript/JavaScript scripts loaded by the gateway. They run asynchronously and are designed for side-effects (e.g., logging, notification). Active hooks can be listed, checked, and controlled via the CLI using `openclaw hooks [list|info|check|enable|disable]`.

> **Note:** `openclaw hooks install` is deprecated. Use `openclaw plugins install <package>` instead. Plugin-managed internal hooks appear in `openclaw hooks list` with a `plugin:<id>` prefix and must be enabled/disabled at the plugin level.

#### Directory Structure
Each hook is a directory placed in a registered hooks directory:
```
my-hook/
├── HOOK.md          # Metadata, emoji, platforms, and required bins
└── handler.ts       # TypeScript handler implementation
```

#### Supported Internal Hook Events

| Event | When | Context Payload Highlights |
|-------|------|---------------------------|
| `command:new` | `/new` command issued | `sessionEntry`, `previousSessionEntry`, `commandSource`, `workspaceDir`, `cfg` |
| `command:reset` | `/reset` command issued | `sessionEntry`, `previousSessionEntry`, `commandSource`, `workspaceDir`, `cfg` |
| `command:stop` | `/stop` command issued; user cancellation, not agent finalization | Same as above |
| `command` | Family subscription matching all `command:*` actions (not a key core emits) | Universal command context |
| `session:auto-reset` | Session automatically reset | ❓ payload not listed in this table |
| `session:compact:before` | Before contexts compact | `messageCount`, `tokenCount` |
| `session:compact:after` | After compaction completes | `compactedCount`, `summaryLength`, `tokensBefore`, `tokensAfter` |
| `session:patch` | Session fields patched | Privileged patches, `sessionEntry`, `patch`, `cfg` |
| `agent:bootstrap` | Before agent workspace bootstrap files are injected | Mutable `bootstrapFiles` array, `agentId` |
| `gateway:startup` | After channels start and hooks are loaded | Startup environment state |
| `gateway:shutdown` | Gateway process begins exit | `reason`, `restartExpectedMs` (waits up to 1 second) |
| `gateway:pre-restart` | Before scheduled gateway restart | `reason`, `restartExpectedMs` (waits up to 1 more second) |
| `message:received` | Inbound chat message arrives | `from`, `content`, `channelId`, `metadata` (`senderId`, `senderName`, `guildId`) |
| `message:sent` | Outbound message delivered | `to`, `content`, `success`, `channelId` |
| `message:transcribed` | Audio file transcribes | `transcript`, `from`, `channelId`, `mediaPath` |
| `message:preprocessed` | Inbound media/link processed | Final enriched `bodyForAgent`, `from`, `channelId` |

> **Replyable surfaces:** Only `command:*` and `message:received` support pushed replies via `event.messages`. Lifecycle-only events (`agent:bootstrap`, `session:*`, `gateway:*`, `message:sent`) ignore pushed messages.
>
> **No internal hook can block** (15 event keys, re-checked 2026-12-15). Message events are observation points, `agent:bootstrap` can only mutate `bootstrapFiles`, and the dispatcher catches and logs thrown errors and continues to later handlers. There is no cancellation signal or general timeout.

#### Handler Interface (TypeScript)
```typescript
import { promisify } from "util";
import { execFile } from "child_process";

const execFileAsync = promisify(execFile);

export default async function handler(event) {
  if (event.type !== "command" || event.action !== "new") return;
  
  // Custom logic
  console.log(`[my-hook] Session started: ${event.context.workspaceDir}`);
  
  // Push optional replies (only command:* or message:received can receive replies)
  event.messages.push("Custom operator hook executed successfully.");
}
```

---

### 2. Typed Plugin Hooks (In-Process Lifecycle Control)
For blocking execution, rewriting inputs, or preventing actions (e.g., denying tool calls or modifying LLM prompts), OpenClaw uses **Typed Plugin Hooks** registered via the Plugin SDK (`api.on(...)`). The current catalog has **43** typed hooks. The legacy `api.registerHook` API never invokes `before_tool_call`; registering it there only emits a warning, so a guard written that way fails open.

Handlers run sequentially in descending priority order; same-priority hooks maintain registration order.

#### Agent Turn Hooks

| SDK Hook | When it fires | Can Block? | Notes |
|----------|---------------|------------|-------|
| `before_model_resolve` | Pre-session, before provider resolution AND before session messages load | ❌ No | Override provider/model; receives only current prompt and attachment metadata. Requires `allowConversationAccess: true` in non-bundled plugins. |
| `agent_turn_prepare` | After queued injections are consumed, before prompt hooks | ❌ No | Add same-turn context before prompt build |
| `before_prompt_build` | Post-session load (messages available), before model call | ❌ No | Inject dynamic `prependContext` or system prompts |
| `before_agent_start` | Compatibility alias | ❌ No | Deprecated; not in the 2026-12-15 hook catalog. Prefer `before_model_resolve` and `before_prompt_build`. |
| `before_agent_run` | After prompt is finalized, before model submission | ✅ Yes | Inspect final prompt/messages; can block before submission. Throw or timeout (15 s) blocks the run |
| `before_model_request` | Before a provider request is sent | ✅ Yes | Can withhold the request; throw or timeout (10 s) fails the request |
| `before_agent_reply` | Before the LLM generation call | ✅ Yes | Can return synthetic reply or silence turn entirely |
| `before_agent_finalize` | Agent finishes reasoning turn | ❌ No | Can inspect messages and request another model pass; no veto |
| `agent_end` | Final turn completed | ❌ No | Observation-only; inspect final message lists and metadata |
| `heartbeat_prompt_contribution` | Heartbeat cycles only | ❌ No | Background monitors and lifecycle plugins |

#### Observation Hooks

| SDK Hook | When it fires | Can Block? | Notes |
|----------|---------------|------------|-------|
| `model_call_started` | Before each provider model call | ❌ No | Sanitized provider metadata and timing |
| `model_call_ended` | After each provider model call completes | ❌ No | Completion with bounded request-id hashes |
| `llm_input` | Observe provider input | ❌ No | System prompt, prompt, history (requires `allowConversationAccess`) |
| `llm_output` | Observe provider output | ❌ No | Output, usage, resolved context token budget (requires `allowConversationAccess`) |

#### Tool Hooks

| SDK Hook | When it fires | Can Block? | Notes |
|----------|---------------|------------|-------|
| `before_tool_call` | Before any agent tool executes | ✅ Yes | Rewrite `params`, block (`{ block: true, blockReason }`), or `requireApproval`. Throw or timeout (15 s) **blocks** the call |
| `after_tool_call` | After tool completes execution | ❌ No | Observe tool results, errors, execution duration |
| `resolve_exec_env` | Before exec tool invocations | ❌ No | Contribute environment variables |
| `tool_result_persist` | Before tool result is written to transcript | ❌ No | Sync rewrite of the persisted result; not a tool-execution veto |
| `before_message_write` | During in-progress message write | ✅ Yes | Can block a transcript write (not the tool). Sync; errors are logged and ignored (fail open) |

#### Message Hooks

| SDK Hook | When it fires | Can Block? | Notes |
|----------|---------------|------------|-------|
| `before_channel_ingress` | Before inbound intake | ✅ Yes | Throw or timeout (15 s) refuses intake |
| `inbound_claim` | Before inbound message is routed to agent | Claim | Claims the message for its owning plugin |
| `channel_pairing_requested` | Channel pairing requested | ❌ No | Observe |
| `message_received` | Inbound message received | ❌ No | Telemetry for incoming channels |
| `message_sending` | Outbound message about to be sent | ✅ Yes | Rewrite outbound content or cancel delivery (`{ cancel: true }`). A thrown or timed-out handler is logged and skipped (fails open) |
| `reply_payload_sending` | Normalized reply payload before delivery | ✅ Yes | Mutate or cancel reply payloads. Failed handler is logged and skipped |
| `message_sent` | Outbound message delivered | ❌ No | Observation-only; final delivery success or failure |
| `before_dispatch` | Before model dispatch | Claim | Claims the message before model dispatch |
| `reply_dispatch` | Final reply-dispatch pipeline | Claim | Claims reply generation and dispatch |

#### Session Hooks

| SDK Hook | When it fires | Can Block? | Notes |
|----------|---------------|------------|-------|
| `session_start` | Session initialized | ❌ No | Track session lifecycle onset; `reason` field shows trigger type |
| `session_end` | Session finalized or gateway stopped | ❌ No | Track session lifecycle boundaries; `reason` includes idle, compaction, reset |
| `before_compaction` | Before context compaction begins | ❌ No | Observe compaction trigger and token counts |
| `after_compaction` | After compaction completes | ❌ No | Inspect compacted summaries |
| `before_reset` | Session reset via `/reset` or programmatic call | ❌ No | Observe reset events |
| `run_stopped` | A run stops | ❌ No | Observe |

#### Subagent Hooks

| SDK Hook | When it fires | Can Block? | Notes |
|----------|---------------|------------|-------|
| `subagent_spawned` | Subagent launches | ❌ No | Observe subagent launch and completion |
| `subagent_ended` | Subagent completes | ❌ No | Resolved model/provider data |
| `subagent_progress` | Subagent progress update | ❌ No | Observe |
| `subagent_spawning` | Subagent spawn event | ❌ No | Deprecated compatibility hook; not in the 2026-12-15 catalog |
| `subagent_delivery_target` | Subagent delivery routing | ❌ No | Compatibility hook for completion delivery routing |

#### Lifecycle Hooks

| SDK Hook | When it fires | Can Block? | Notes |
|----------|---------------|------------|-------|
| `gateway_start` | Gateway process starts | ❌ No | Global startup initialization; start plugin-owned services |
| `gateway_stop` | Gateway process begins shutdown | ❌ No | Global cleanup sequence; clean up long-running resources |
| `deactivate` | Gateway shutdown (deprecated alias) | ❌ No | Deprecated alias for `gateway_stop`; not in the 2026-12-15 catalog |
| `cron_reconciled` | Cron state reconciled | ❌ No | Observe |
| `cron_changed` | Gateway-owned cron lifecycle events | ❌ No | added, updated, removed, started |
| `before_install` | Before skill or plugin installation | ✅ Yes | Prevent untrusted execution (`{ block: true }`). Throw or timeout (15 s) blocks the install |
| `skill_changed` | A skill changes | ❌ No | Observe |

#### Hook Decision Rules
- **Tool Guard (`before_tool_call`):** Returning `{ block: true, blockReason }` is terminal: it skips lower-priority handlers and blocks the tool. `{ block: false }` is treated as **no decision**, not an allow. The last returned `params` wins until an approval is requested; the first `requireApproval` (title, description, scope, severity, `timeoutMs`, `allowedDecisions`, `onResolution`) wins. Trusted tool policies registered with `api.registerTrustedToolPolicy(...)` run before ordinary `before_tool_call` hooks. The shell tool is **`exec`** (match `event.toolName === "exec"`; not `bash`).
- **Gate failures and timeouts:** each gate handler has a default budget (`before_tool_call`, `before_agent_run`, `before_install`, `before_channel_ingress`: 15 s; `before_model_request`: 10 s), overridable per hook with `hooks.timeouts.<hookName>`. A throw or timeout in those gates **fails closed**. The timeout only ends the host's await; the handler keeps running.
- **Install Guard (`before_install`):** Returning `{ block: true }` immediately cancels the installation.
- **Message Outbound (`message_sending`):** Returning `{ cancel: true }` suppresses and cancels message delivery.
- **`tool_result_persist`:** Tool result details are runtime metadata, not prompt content. Oversized details are replaced with a summary and `persistedDetailsTruncated: true` flag.
- **`allowConversationAccess`:** Required for `llm_input`, `llm_output`, `before_model_resolve`, `before_agent_reply`, `before_agent_run`, `before_agent_finalize`, and `agent_end` to read raw conversation content in non-bundled plugins.

## Agent Loop & Concurrency Lifecycle

An agentic loop in OpenClaw represents a serialized, single-lane execution pipeline per session (intake → context assembly → model inference → tool execution → streaming replies → persistence).

### Concurrency and Locking
- **Session Lanes:** Execution runs are serialized per session key to avoid race conditions.
- **Session File Lock:** Workspace transcript writes are guarded by a process-aware, file-based session write lock. Transcript writers wait up to `session.writeLock.acquireTimeoutMs` (default: `60000` ms) before reporting busy.
- **Reentrancy:** Session locks are non-reentrant by default. Nested lock acquisitions must explicitly pass `allowReentrant: true`.

### Timeouts & Diagnostics
- **RPC Wait Timeout:** `agent.wait` default wait timeout is `30` seconds (overridable via `timeoutMs`).
- **Agent Runtime Timeout:** Runtime timeout defaults to `172800` seconds (48 hours) via `agents.defaults.timeoutSeconds`.
- **Model Idle Timeout:** OpenClaw watchdogs model requests and aborts if no chunks arrive; bounded by `models.providers.<id>.timeoutSeconds`.
- **Stuck/Stalled Sessions:** The diagnostics engine monitors processing lanes. Session stalls are reported as `session.stalled` after `diagnostics.stuckSessionWarnMs`. Active stale runs are abort-drained and released only after `diagnostics.stuckSessionAbortMs` (default: 5 minutes/3x warning threshold) to prevent stuck lanes.

### Event Streams
Three event streams bridge the runtime to clients:
- `lifecycle` — phase: start/end/error
- `assistant` — streamed deltas
- `tool` — tool execution events

## Built-in Tools

| Tool | Parameters | Description |
|------|------------|-------------|
| `exec` | `command` | Run shell commands on the host (live-verified: `event.toolName === "exec"`, `event.params.command`) |
| `process` | ❓ | Manage running processes |
| `read` | ❓ | Read files |
| `write` | ❓ | Write or overwrite files |
| `edit` | ❓ | Apply targeted edits to a file |
| `web_search` / `web_fetch` | ❓ | Search the web / fetch a page |
| `apply_patch` | `input` | Apply multi-file diff patches via unified patch block |

Names from the official tools page (2026-12-15), which also lists `terminal`, `code_execution`, `browser`, `message`, `sessions_*`, `subagents`, `tool_search` and others. Earlier versions of this table said `bash`, `read_file`, `write_file`, `edit_file` and `search`; none of those is a built-in name, so a `before_tool_call` guard matching `bash` never fires.

### Tool Profiles

| Profile | Scope |
|---------|-------|
| `minimal` | `session_status` only |
| `coding` | File system, runtime, web, sessions, memory, cron, media (default for local configs) |
| `messaging` | Messaging and session management |
| `full` | No restrictions |

### `apply_patch` Tool Spec
Accepts a structured, multi-file patch block containing update, add, delete, and move operations inside `*** Begin Patch` and `*** End Patch`:
```
*** Begin Patch
*** Add File: src/config.json
+{ "enabled": true }
*** Update File: src/app.ts
@@
-const debug = false;
+const debug = true;
*** Move to: src/core/app.ts
*** Delete File: old-file.ts
*** End Patch
```
Configured in `openclaw.json` under `tools.exec.applyPatch`:
- `tools.exec.applyPatch.enabled`: Toggle tool access (`true` by default for OpenAI/Codex models).
- `tools.exec.applyPatch.workspaceOnly`: Confines patch actions to the active workspace (`true` by default).
- `tools.exec.applyPatch.allowModels`: Optional array to gate tool access by model.

## MCP Support

OpenClaw supports the Model Context Protocol (MCP). Integrate external servers by declaring them in `openclaw.json` (JSON5 format). MCP servers are exposed as plugin-owned tools under the `bundle-mcp` provider ID:
```json5
{
  mcp: {
    servers: {
      "sqlite-db": {
        command: "npx",
        args: ["-y", "@modelcontextprotocol/server-sqlite", "--db", "app.db"]
      }
    }
  },
  tools: {
    sandbox: {
      tools: { alsoAllow: ["bundle-mcp"] }
    }
  }
}
```

## Agent / Subagent Configuration

Agents and custom providers are declared in `openclaw.json` (JSON5). Multi-agent coordination is supported via subagent spawning and specialized ACP agent protocols.

```json5
{
  agents: {
    "developer-agent": {
      model: "claude-3-5-sonnet",
      system: "You are an expert fullstack software engineer.",
      tools: ["exec", "read", "write", "apply_patch"],
      // No per-agent `hooks` key exists in the docs. Hook settings live under
      // plugins.entries.<id>.hooks; a tool guard is an installed plugin that
      // calls api.on("before_tool_call", ...).
    }
  }
}
```

## Notes

- **Event-Driven vs. Lifecycle Hooks:** Operator-level internal hooks in folders (discovered via `HOOK.md`) are asynchronously non-blocking. Intercepting or blocking tool commands requires compiling in-process plugins via the SDK.
- **Trace Context:** Agent lifecycle hooks receive W3C-compatible `trace` contexts inside events for OpenTelemetry logging correlation.
- **Plugin Hook Access Control:** `plugins.entries.<id>.hooks.allowPromptModification` controls whether core blocks `before_prompt_build` prompt-mutating fields from legacy `before_agent_start`. `plugins.entries.<id>.hooks.allowConversationAccess` gates raw conversation access in typed hooks.
- **Supported Channels:** Discord, Slack, WhatsApp, Telegram, Google Chat, iMessage, Signal, Microsoft Teams, Matrix, IRC, Feishu, LINE, Mattermost, Nextcloud Talk, Nostr, Synology Chat, Tlon, Twitch, Zalo, Zalo Personal, WeChat, QQ, WebChat.

## Testing Status

**Live-tested 2026-07-23 — hooks and subagents both fully confirmed working**, after an initial `--profile`-based attempt was aborted (see safety finding below) and redone with a fully isolated `$HOME`.

**Safety finding (still relevant):** OpenClaw's `--profile <name>` flag is documented as isolating state under `~/.openclaw-<name>/`, but on a box with a pre-existing, unrelated OpenClaw install (real Telegram channel config, agent sessions, etc. under `~/.openclaw/`), running `openclaw --profile test-hooks agent --local ...` still triggered a legacy-state "auto-migration" step that reached into and modified a file under the **non-profile, real `~/.openclaw/` directory** (`exec-approvals.json` was renamed to `exec-approvals.json.migrated`). **Don't rely on `--profile` alone to protect an existing installation.** The fix that actually worked: run with a completely separate `$HOME` (e.g. `HOME=/tmp/openclaw-sandbox openclaw ...`) so every `~/...`-based path — not just the ones `--profile` happens to redirect — resolves under a throwaway directory. Verified this fully avoids touching the real `~/.openclaw/` (checked file mtimes before/after: unchanged).

**Getting a working local test agent (undocumented steps, worth recording):**
1. `openclaw models auth paste-api-key --provider openai` (reads the key from stdin) — plain `OPENAI_API_KEY` env var alone is **not** picked up by `agent --local`, contrary to the `--local` flag's own help text ("requires model provider API keys in your shell"); it actually wants a stored auth profile.
2. Use a model id from the bundled catalog (`openclaw models list --available`), not just any real provider model name — `gpt-4o-mini` isn't in it; `openai/gpt-5.5` is and worked.
3. `openclaw agent --local --model openai/gpt-5.5 --message "..." --agent main --json` — the `--agent main` (or any explicit session selector) is required; omitting it errors with "Pass --to / --session-key / --session-id / --agent."

**Hooks — confirmed via a real installed plugin, not just docs.** Scaffolded a plugin with `openclaw plugins init`, then hand-wrote `dist/index.js` using the pattern found in OpenClaw's own bundled extensions (grepped `api.on(` usages in the compiled `dist/*.js` — e.g. `extensions/feishu/subagent-hooks-api.ts`) rather than guessing:
```js
import { definePluginEntry } from "openclaw/plugin-sdk/plugin-entry";
export default definePluginEntry({
  id: "test-hook-plugin", name: "Test Hook Plugin", description: "...",
  register(api) {
    api.on("before_tool_call", async (event, ctx) => {
      if (JSON.stringify(event).includes("forbidden-marker-xyz")) {
        return { block: true, blockReason: "Blocked by test plugin" };
      }
    });
  }
});
```
Installed with `openclaw plugins install ./test-hook-plugin` (confirmed `enabled` via `openclaw plugins list`, no errors via `openclaw plugins doctor`). Asking the local agent to run a shell command containing the trigger string produced `finalAssistantVisibleText: "Blocked by test plugin: forbidden-marker-xyz present"` — the tool call was genuinely denied, not just logged. **One correction to this page's docs:** the real tool name seen in the `before_tool_call` event for shell execution is **`exec`** (`event.toolName === "exec"`, `event.params.command`) — this page's Tool Hooks table doesn't specify the concrete tool-name values to match against, so use `exec` for shell commands specifically.

**Subagents — confirmed genuinely working.** Prompting the local agent to "spawn a subagent" produced real `sessions_spawn`/`sessions_yield` tool calls, a distinct `childSessionKey` (`agent:main:subagent:<uuid>`) separate from the parent run, and our plugin's `subagent_spawned` hook fired with the child's resolved model/provider — the subagent completed its task (wrote and the parent verified a file) correctly. A non-fatal `GatewayCredentialsRequiredError` warning appeared during subagent-completion delivery/announce (expected in `--local` mode without full gateway auth configured) but did not block the subagent's actual work or the parent's ability to observe the result.

## Sources

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Hooks Overview | https://docs.openclaw.ai/automation/hooks | 2026-06-26 | [official] |
| Plugin Hooks Reference | https://docs.openclaw.ai/plugins/hooks | 2026-06-26 | [official] |
| Plugin hook catalog (43 hooks, gate budgets, fail-closed gates) | https://docs.openclaw.ai/plugins/hooks/reference | 2026-12-15 | [official] |
| `before_tool_call` policy (return shape, `block:false` = no decision, merge rules, `exec`) | https://docs.openclaw.ai/plugins/hooks/tool-policy | 2026-12-15 | [official] |
| Plugin hooks overview (`plugins.entries.<id>.hooks`; no per-agent hooks key) | https://docs.openclaw.ai/plugins/hooks | 2026-12-15 | [official] |
| Internal hook event types (15 keys, none can block) | https://docs.openclaw.ai/automation/hooks/event-types | 2026-12-15 | [official] |
| Internal hooks (errors caught and logged; `registerHook` doesn't invoke `before_tool_call`) | https://docs.openclaw.ai/automation/hooks | 2026-12-15 | [official] |
| Built-in tools (`exec`, `read`, `write`, `edit`, …) | https://docs.openclaw.ai/tools | 2026-12-15 | [official] |
| `apply_patch` tool | https://docs.openclaw.ai/tools/apply-patch | 2026-06-26 | [official] |
| CLI hooks commands | https://docs.openclaw.ai/cli/hooks | 2026-06-26 | [official] |
| Configuration Reference | https://docs.openclaw.ai/gateway/configuration-reference | 2026-06-26 | [official] |
| Tools & Custom Providers Config | https://docs.openclaw.ai/gateway/config-tools | 2026-06-26 | [official] |
| Agent Loop Concepts | https://docs.openclaw.ai/concepts/agent-loop | 2026-06-26 | [official] |
| Agent Bootstrapping | https://docs.openclaw.ai/start/bootstrapping | 2026-07-23 | [official] |
| Node.js version requirements | https://docs.openclaw.ai/install/node | 2026-07-23 | [official] |
| GitHub Repository | https://github.com/openclaw/openclaw | 2026-07-23 | [github] |

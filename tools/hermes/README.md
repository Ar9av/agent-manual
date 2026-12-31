# Hermes Agent

> NousResearch's self-improving AI agent with shell-script hooks and a plugin system.

**Vendor:** NousResearch | **License:** Open Source | **Runtime:** Python

## Links

- Docs: https://hermes-agent.nousresearch.com/docs (`/docs/*` pages now 301-redirect to `https://hermesagent.com/docs/*`)
- Configuration: https://hermes-agent.nousresearch.com/docs/user-guide/configuration
- Event Hooks: https://hermesagent.com/docs/user-guide/features/hooks
- CLI commands reference: https://hermes-agent.nousresearch.com/docs/reference/cli-commands
- GitHub: https://github.com/NousResearch/hermes-agent
- CLI config example: https://github.com/NousResearch/hermes-agent/blob/main/cli-config.yaml.example
- AGENTS.md: https://github.com/NousResearch/hermes-agent/blob/main/AGENTS.md
- Community docs: https://github.com/mudrii/hermes-agent-docs

---

## Installation

**Desktop (Windows/macOS):** Download the Hermes Desktop installer from the official website.

**Linux/macOS/WSL2/Android (Termux):**
```sh
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

**Windows (PowerShell):**
```powershell
iex (irm https://hermes-agent.nousresearch.com/install.ps1)
```

After installation, run `hermes setup --portal` to configure OAuth for model access and Tool Gateway features.

**pip (Python):**
```sh
pip install hermes-agent
```
As of v0.14.0 (May 16, 2026), `pip install hermes-agent` is an officially documented installation method. The binary is placed at `~/.local/bin/hermes` via `console_scripts`.

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.hermes/config.yaml` | Global | User settings, shell hooks, model config |
| `~/.hermes/.env` | Global | API keys and secrets |
| `~/.hermes/auth.json` | Global | OAuth provider credentials |
| `~/.hermes/shell-hooks-allowlist.json` | Global | Approved `(event, command)` pairs (keyed by exact command string, not script hash) |
| `~/.hermes/SOUL.md` | Global | Agent identity (system prompt slot #1) |
| `AGENTS.md` | Project | Natural-language instructions |

## Hooks

Hermes provides three hook systems at different lifecycle points:

| System | Registration | Scope | Purpose |
|--------|--------------|-------|---------|
| Shell hooks | `hooks:` block in `~/.hermes/config.yaml` | CLI + Gateway | Drop-in scripts: blocking, formatting, context injection |
| Plugin hooks | `@plugin.on(...)` in plugin (legacy `ctx.register_hook()` deprecated) | CLI + Gateway | Tool interception, metrics, guardrails |
| Gateway hooks | `HOOK.yaml` + `handler.py` in `~/.hermes/hooks/` | Gateway only | Logging, alerts, webhooks |

Shell hooks require no Python authoring — they run as subprocesses and communicate over stdin/stdout JSON.

### Plugin Hook Events (selected — CLI + Gateway)

The official "Shipped plugin-hook catalog" now lists about 50 events (51 names on 2026-12-15, 54 on 2026-12-22); `hermes_cli.plugins.VALID_HOOKS` is the source of truth. Besides the rows below it includes `on_tool_start`, `pre_transcription`, `pre_api_request`/`post_api_request`/`api_request_error`, `pre_auxiliary_call`/`post_auxiliary_call`, stream events (`on_stream_start`/`_delta`/`_end`), `on_session_open`, `on_session_delete`, `post_compaction`, `agent_loop_stopped`, `on_skill_lifecycle`, `post_gateway_admission`, `pre_command`, human-input and session-prompt events, and a family of `kanban_*` events. Python-only `pre_background_review` can return `{"action": "skip_skills"}`. Only `pre_tool_call`, `pre_llm_call`, `pre_verify`, `pre_gateway_dispatch` and `post_gateway_admission` can stop or redirect flow; observers and transforms cannot block.

Plugin `pre_tool_call` callbacks that **raise or time out fail closed** (the tool is blocked); most other bounded plugin hooks fail open. Plugin callback timeout: `plugins.hook_callback_timeout`, seconds, default 30, max 600, `0` disables.

| Event | When |
|-------|------|
| `pre_tool_call` | Before tool execution; can block with `{"action": "block", "message": str}` (also `approve`, `modify`) |
| `post_tool_call` | After tool returns |
| `transform_tool_result` | Post-execution, pre-model; rewrites result string |
| `transform_terminal_output` | Inside `terminal` tool, pre-truncation/redaction |
| `pre_llm_call` | Once per turn, before tool loop; injects context via `{"context": str}`; a block ends the turn before any model request |
| `post_llm_call` | Once per turn, after tool loop completes |
| `pre_verify` | Before the agent finishes after editing code |
| `on_session_start` | New session created (first turn only) |
| `on_session_end` | End of every `run_conversation()` call |
| `on_session_finalize` | Session teardown before identity is discarded |
| `on_session_reset` | Gateway swaps in fresh session key (user invoked `/new` or `/reset`) |
| `pre_gateway_dispatch` | After internal-event guard, before auth/dispatch |
| `pre_approval_request` | Before approval shown to user; observer-only |
| `post_approval_response` | After user responds to approval prompt |
| `subagent_start` | Before a child agent (via `delegate_task`) is constructed and run |
| `subagent_stop` | After `delegate_task` child exits |
| `transform_llm_output` | After tool loop, before final response delivery |

> **Note:** The event previously listed as `on_subagent_complete` does not exist. The correct name is `subagent_stop`.

### Gateway-Exclusive Events (11 events, non-blocking)

Gateway hooks have no consent prompt: placing `HOOK.yaml` + `handler.py` in the hooks directory is the opt-in, and `HERMES_SAFE_MODE` does not skip the loader.

| Event | When |
|-------|------|
| `gateway:startup` | Gateway process initialization |
| `session:start` | New messaging session created |
| `session:end` | Session termination (before reset) |
| `session:reset` | User invoked `/new` or `/reset` |
| `session:compress` | ❓ context compression (name from official table; description not checked) |
| `agent:start` | Agent begins processing a message |
| `agent:step` | Each tool-calling loop iteration |
| `agent:end` | Agent finishes processing |
| `reaction:added` | Emoji reaction added to a message (Slack) |
| `reaction:removed` | Emoji reaction removed from a message |
| `command:*` | Any slash command executed (wildcard matching supported) |

### Shell Hook Configuration

Shell hooks are declared in `~/.hermes/config.yaml` (not `cli-config.yaml`):

```yaml
# ~/.hermes/config.yaml
hooks:
  pre_tool_call:
    - matcher: "terminal"        # Optional regex; pre_tool_call / on_tool_start / post_tool_call only
      command: ~/.hermes/agent-hooks/validate-tool.sh
      timeout: 30                # Optional; seconds, default 60, max 300
      fail_closed: true          # Optional; pre_tool_call only: crash/timeout/bad JSON blocks
      # async_rewake: true   # background hook; wakes the session on exit 2 (default false; not combinable with fail_closed)
  post_tool_call:
    - command: ~/.hermes/agent-hooks/audit.sh
  on_session_start:
    - command: ~/.hermes/agent-hooks/setup-context.sh
hooks_auto_accept: false         # Skip consent prompts when true
```

**Wire protocol:**
- **stdin:** `{"hook_event_name", "tool_name", "tool_input", "session_id", "cwd", "profile", "extra"}` (`tool_name`/`tool_input` are `null` for non-tool events). The shell tool is `terminal`.
- **stdout:** block a `pre_tool_call` with `{"decision": "block", "reason": "..."}` or `{"action": "block", "message": "..."}`; rewrite args with `{"action": "modify", "args": ...}` or `{"decision": "modify", "tool_input": ...}`; escalate with `{"action": "approve", ...}`; `{"context": "..."}` on `pre_llm_call`; `{}` for no opinion.
- **Exit codes:** exit 2 blocks a `pre_tool_call` even without block JSON (message from stdout `reason`/`message`, then the first 400 chars of stderr). On other events exit 2 is only a warning, except for an `async_rewake` hook, where exit 2 wakes the session. Other non-zero exits do not block.
- **Failure behavior:** by default a spawn error, crash, timeout, non-zero exit or invalid JSON logs a warning and the call **proceeds** (fail-open). `fail_closed: true` (or `failClosed`) on `pre_tool_call` makes those failures block; it is ignored with a warning on other events.

### Hook Security / Approval Model

- Each unique `(event, command)` pair prompts for consent on first run.
- Trust persisted to `~/.hermes/shell-hooks-allowlist.json`, matched on the exact command string (not a hash of the script).
- **Script edits do NOT automatically trigger re-approval.** Use `hermes hooks doctor` to detect mtime drift and `hermes hooks revoke` to reset consent.
- Only a foreground `hermes chat` (or `hermes rl`) prompts. The gateway, cron, `hermes mcp-serve`, `hermes acp` and CI never prompt, so hooks there need a bypass or an allowlist entry.
- Default timeout: 60 seconds. Maximum: 300 seconds (values above 300 are clamped with a warning; `async_rewake` hooks default to 3600 and cap at 86400). Failures are logged and fail open unless `fail_closed` is set; they never crash the agent.

**Bypassing consent prompts:**
1. `hermes --accept-hooks chat` — CLI flag
2. `HERMES_ACCEPT_HOOKS=1` — environment variable
3. `hooks_auto_accept: true` in `~/.hermes/config.yaml`

### Hook Use Cases

- **Block**: Reject dangerous terminal commands
- **Run after**: Auto-format files, log API calls
- **Inject context**: Git status into next LLM turn
- **Observe**: Track subagent completion, session lifecycle

## Built-in Tools

| Tool | Description |
|------|-------------|
| `terminal` | Execute shell commands (match this in hooks, not `bash`) |
| `process_manage` | Manage background processes |
| `read_file` | Read file contents |
| `write_file` | Write (overwrite) files |
| `patch` | Targeted file edits |
| `search_files` | Search file contents or find files by name |
| `web_search`, `web_extract` | Web search and page extraction |

The active set varies by version and toolset; `hermes tools` lists it.

## MCP Support

Configure MCP servers in `~/.hermes/config.yaml` under `mcp_servers`.

## Subagents

Hermes supports spawning subagents for parallel workloads via `delegate_task`. The `subagent_stop` hook fires when a subagent exits.

## `hermes hooks` CLI

```sh
hermes hooks list                          # Show configured hooks with matcher, timeout, consent status
hermes hooks test <event> [--for-tool X] [--payload-file F]  # Fire hooks against synthetic payload
hermes hooks revoke <command>              # Remove allowlist entries (aliases: remove, rm)
hermes hooks doctor                        # Audit exec bit, allowlist, mtime drift, JSON validity, timing
```

> **Note:** `hermes hooks trust <id>` and `hermes hooks disable <id>` do not exist. Use `revoke` (aliases: `remove`, `rm`) to remove allowlist entries, and `doctor` to audit hook health.

## `hermes config` CLI

```sh
hermes config           # (show) View current configuration
hermes config edit      # Open config.yaml in your editor
hermes config set KEY VAL  # Set specific values
hermes config path      # Print the config file path
hermes config env-path  # Print the .env file path
hermes config check     # Verify all options after updates
hermes config migrate   # Interactively add missing options
```

## AGENTS.md

Place `AGENTS.md` at repo root for persistent natural-language instructions that persist across sessions.

## Notes

- **RESOLVED:** Both `pre_tool_call`/`post_tool_call` (tool-level) AND `pre_llm_call`/`post_llm_call` (loop-level) exist — they are different lifecycle stages, not duplicates.
- Shell hooks run as subprocesses; keep them fast. Default timeout 60s, max 300s.
- `hooks_auto_accept: true` or env `HERMES_ACCEPT_HOOKS=1` skips the per-hook consent prompt.
- `SOUL.md` defines agent identity/personality — unique to Hermes. Located at `~/.hermes/SOUL.md`.
- Six terminal backends: local, Docker, SSH, Daytona, Singularity, Modal.
- Machine-readable docs: `/llms.txt` (~17 KB) and `/llms-full.txt` (~1.8 MB).

## Sources

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Installation | https://hermes-agent.nousresearch.com/docs/getting-started/installation | 2026-07-23 | [official] |
| Event hooks (plugin catalog, 11 gateway events, shell-hook wire protocol, exit 2, fail-open + `fail_closed`, consent by command string, `terminal` matcher) | https://hermesagent.com/docs/user-guide/features/hooks (301 from `hermes-agent.nousresearch.com/docs/user-guide/features/hooks`) | 2026-12-31 | [official] |
| Built-in tools reference (`terminal`, `process_manage`, `read_file`, `write_file`, `patch`, `search_files`) | https://hermesagent.com/docs/reference/tools-reference | 2026-12-15 | [official] |
| Tools & toolsets (`web_search`, `web_extract`) | https://hermesagent.com/docs/user-guide/features/tools | 2026-12-15 | [official] |
| CLI commands reference | https://hermes-agent.nousresearch.com/docs/reference/cli-commands | 2026-07-23 | [official] |
| Configuration | https://hermes-agent.nousresearch.com/docs/user-guide/configuration | 2026-07-23 | [official] |
| Hooks (GitHub source) | https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/user-guide/features/hooks.md | — | [github] |
| CLI config example | https://github.com/NousResearch/hermes-agent/blob/main/cli-config.yaml.example | — | [github] |
| AGENTS.md | https://github.com/NousResearch/hermes-agent/blob/main/AGENTS.md | — | [github] |
| GitHub repo | https://github.com/NousResearch/hermes-agent | — | [github] |

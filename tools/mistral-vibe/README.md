# Mistral Vibe

> Mistral's terminal coding agent (`vibe`), configured with TOML, with a nine-event `hooks.toml` system that can gate tools, prompts and model calls.

**Vendor:** Mistral AI | **License:** Apache-2.0 | **Runtime:** Python ≥ 3.12 (installed as a `uv` tool; installer pins Python 3.14)

**Status:** v3.2.3 on PyPI and GitHub releases (2026-12-11). PyPI `mistral-vibe`: ~251k downloads in the last week, ~974k in the last month (pypistats, 2026-12-15). GitHub `mistralai/mistral-vibe`: ~5.6k stars (2026-12-15). Hooks page carries no beta notice.

## Links

- Docs: https://docs.mistral.ai/vibe/code/cli
- Hooks: https://docs.mistral.ai/vibe/code/cli/hooks
- Configuration: https://docs.mistral.ai/vibe/code/cli/configuration
- Safety, approvals, permissions: https://docs.mistral.ai/vibe/code/safety-approvals-permissions
- GitHub: https://github.com/mistralai/mistral-vibe
- Changelog: https://github.com/mistralai/mistral-vibe/releases

---

## Installation

```sh
# macOS / Linux one-line installer (installs uv if missing, then mistral-vibe)
curl -LsSf https://mistral.ai/vibe/install.sh | bash

# Manual, with uv
uv tool install --python 3.14 mistral-vibe
```

Commands installed: `vibe` and `vibe-acp`. macOS and Linux are the primary platforms; Windows runs but is secondary.

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.vibe/config.toml` | Global | User settings, `[[mcp_servers]]`, `[tools.<name>]` permissions, skills filters |
| `.vibe/config.toml` (closest, walking up, not past `~`) | Project | Project overrides; loaded only in trusted folders |
| `~/.vibe/config.d/*.toml` | Global | Optional split of a large user config; merged below `~/.vibe/config.toml` (v3.2.4 release notes) |
| `~/.vibe/hooks.toml` | Global | User hooks |
| `./.vibe/hooks.toml` | Project | Project hooks; loaded only in trusted folders |
| `~/.vibe/trusted_folders.toml` | Global | Trusted directory list |
| `~/.vibe/agents/*.toml`, `./.vibe/agents/*.toml` | Global / Project | Agent profiles |
| `managed_config.toml`, `hooks.toml`, `hooks.d/*.toml` in `/Library/Application Support/MistralVibe/` (macOS), `/etc/mistral-vibe/` (Linux), or `%ProgramData%\MistralVibe\` (Windows) | Machine | Read-only MDM-deployed managed config and managed hooks; loaded regardless of folder trust, must be world-readable, symlinks refused (admin-config page, "Local managed config") |
| Admin config (fetched over HTTP, cached at `~/.vibe/managed_config_cache.json`) | Org / Workspace | Read-only settings that outrank all local files |

`VIBE_HOME` relocates `~/.vibe/`. Precedence, highest first: admin config → local managed config (`managed_config.toml`) → active approval policy → active agent file → CLI flags and `/config` session changes → `VIBE_<KEY>` env vars → project `config.toml` → user `config.toml` → user `config.d/*.toml`. The admin page says admin config "is a distribution mechanism, not a security control."

## Instruction File

`AGENTS.md`. Project `AGENTS.md` loads only from trusted directories (safety page). `--add-dir` also loads each added directory's `AGENTS.md`. ❓ The official pages fetched do not spell out the full lookup chain (user-level file, walk-up behaviour).

## Hooks

Declared as `[[hooks]]` tables in `hooks.toml`. Nine event types. The response channel is **exit 0 + JSON on stdout**. Exit codes carry no deny meaning: **any non-zero exit is a hook failure, and failures only warn unless `strict = true`**. A hook written as `exit 2` therefore fails open here.

### Supported Events

| Event | When | Can Block? | How |
|-------|------|-----------|-----|
| `pre_tool` | Per tool call, **before** the user permission prompt | ✅ | `{"decision":"deny","reason":"…"}`; can also rewrite args via `hook_specific_output.tool_input` |
| `post_tool` | Per tool call, only if the tool body ran | ❌ | Tool already ran; `deny` replaces the output text with `reason`; can append `additional_context` |
| `pre_agent` | Once per turn, before the model reads the user message | ✅ | `deny` blocks the message; `prompt` can be rewritten |
| `pre_llm` | Before each model call | ✅ | `deny` skips the model call and ends the turn |
| `post_llm` | After each model response, before Vibe acts on it | ✅ | `deny` discards the response (its tools don't run) and retries; 3 retries per turn shared with `post_agent` |
| `post_agent` | After an assistant turn with no pending tool calls | ✅ | `deny` injects `reason` and retries (keeps working) |
| `notification` | Approval requested, question asked, turn completed/failed | ❌ | Runs in background; output ignored |
| `session_start` | Session start (`startup`, `resume`, `clear`, `fork`); not for subagents | ❌ | Can add `additional_context` |
| `session_end` | Session end (`exit`, `clear`, `other`); not after a crash | ❌ | Output ignored |

### Hook Input (stdin JSON)

```json
{
  "session_id": "…",
  "parent_session_id": "…",
  "transcript_path": "…",
  "cwd": "/path/to/project",
  "hook_event_name": "pre_tool",
  "tool_name": "file_system.bash",
  "tool_call_id": "…",
  "tool_input": { }
}
```

Field paths: `tool_name`, `tool_input`. `tool_name` is the **full** name (`file_system.bash`; MCP tools `mcp_<server>.<tool>`, e.g. `mcp_linear.create_issue`). `tool_input` is "the model's raw arguments"; ❓ the docs do not print the shell tool's argument keys.

### Deny (exact shape)

Family: **flat `decision`** (snake_case keys). Exit 0.

```json
{ "decision": "deny", "reason": "Reason shown to the model as the tool error" }
```

Unknown JSON fields are tolerated and ignored, so a Claude-style `hookSpecificOutput.permissionDecision` is ignored and `decision` stays at its default `"allow"`: the tool runs.

### "No opinion" output

Exit 0 with **empty stdout** ("Passthrough"). `decision` defaults to `"allow"`. ❓ The docs do not say whether an explicit `"allow"` skips the user permission prompt; `pre_tool` fires before that prompt.

### Exit codes and failure modes

| Case | What happens (blocks / runs / errors) |
|------|---------------------------------------|
| exit `0` | Empty stdout: passthrough. Valid JSON object: structured response |
| exit `2` | No special meaning: hook failure, warning, **call runs** (denies under `strict = true`) |
| other non-zero exit | Hook failure, warning, **call runs** (denies under `strict = true`) |
| crash / missing binary | "Spawn failure" = hook failure: warning, **call runs** (denies under `strict = true`) |
| timeout (`timeout`, **seconds** float, default `60`) | Hook killed; hook failure: warning, **call runs** (denies under `strict = true`) |
| invalid JSON on stdout | "Non-empty but non-conforming stdout" = hook failure: warning, **call runs** (denies under `strict = true`) |
| native fail-closed switch | `strict = true` per hook, on `pre_tool`, `post_tool`, `pre_agent`, `pre_llm`, `post_llm`. Failed `post_agent` accepts the answer; failed `session_start` continues without context |

### Trust and loading

- **Paths and order:** for each event, hooks run managed hooks (`hooks.toml` plus sorted `hooks.d/*.toml` in the platform managed directory, read-only, active regardless of folder trust) → `./.vibe/hooks.toml` → project plugins → `~/.vibe/hooks.toml` → user plugins (`ai.mistral.vibe/hooks.toml` inside a plugin, prefixed with the plugin name). On a `name` collision, the first file in that order wins, so a managed hook can't be shadowed and a project entry beats a user entry. Changes apply to new sessions. The first `pre_tool` deny skips the remaining `pre_tool` hooks. Subagents inherit the parent's hooks. Managed hooks are read-only in `/hooks` (see Config files).
- **Trust gate:** folder trust. Project hooks load only when the working directory is in `~/.vibe/trusted_folders.toml`. Interactive sessions prompt (Trust folder / Trust full repo / Don't trust); programmatic mode never prompts, and `vibe --trust` trusts for one run. The trust dialog does not analyse the files.
- **Other agents' hook files:** none. per the docs, "Hooks in plugins written for Claude Code or Kimi Code don't run: Vibe reports them as not supported." Current source (2026-12-22) partly adapts Claude Code plugin hooks (`vibe/core/plugins/_claude.py`); don't rely on it, because an adapted hook that exits 2 lets the call run. The docs do not mention reading `.claude/settings.json`.
- **Shell tool name:** payload `file_system.bash`; matcher accepts short `bash`. Background commands use **`process_start`**. To start a subagent, match `agents_spawn`. Matchers are fnmatch globs, or regex with `re:`, case-insensitive. On Windows the hook command runs in Git Bash when available, otherwise PowerShell.

### Example Config

```toml
# ~/.vibe/hooks.toml or ./.vibe/hooks.toml
[[hooks]]
name = "guard-shell"
type = "pre_tool"
match = "re:bash|process_start"   # bash alone misses background commands
command = "/usr/local/bin/guard-shell"
timeout = 10.0
strict = true                     # otherwise crash/timeout/bad JSON lets the call run
```

## Built-in Tools

| Tool | Description |
|------|-------------|
| `bash` (`file_system.bash` in hook payloads) | Run shell commands |
| `process_start` | Start background commands |
| `read_file` | Read files (formerly `read`) |
| `write_file` | Write files |
| `edit` | Patch files (formerly `search_replace`) |
| `skill` | Load a skill |
| `ask_user_question` | Ask the user (disabled in programmatic mode) |
| `agents_spawn` | Start a subagent |

❓ No complete official tool list was found; names above are the ones used across the hooks, agents and safety pages.

## MCP Support

Config: `[[mcp_servers]]` in `config.toml` (`vibe mcp add` and `/mcp add` write the user file). Transports: `stdio`, `http`, `streamable-http`.

```toml
[[mcp_servers]]
name = "fetch_server"
transport = "stdio"
command = "uvx"
args = ["mcp-server-fetch"]
```

Admins can set `enable_mcp = false` to block all MCP servers, including plugin ones.

## Tool Substitution

- **Server trust:** ❓ The MCP page does not say whether a server in the project `.vibe/config.toml` needs approval. That file as a whole loads only in trusted folders.
- **Native tool disablement:** `disabled_tools` / `enabled_tools` (exact names, globs, `re:` regex) and per-tool `permission = "never"`; admin example `disabled_tools = ["bash"]`. Agent files can also set `disabled_tools`.
- **MCP tool naming + permissioning:** permissions use `{server_name}_{tool_name}` (e.g. `[tools.fetch_server_get] permission = "always"`). Hook payloads use a different form, `mcp_<server>.<tool>`. Write hook matchers against the hook form.
- **Headless behaviour:** "Vibe denies every tool call that needs approval" in programmatic mode. `--auto-approve` / `--yolo` skips prompts unless admin config sets `enable_auto_approve = false`. Approval policies: `ask`, `accept-edits` (default), `smart-approve`, `auto-approve`.

## Skills / Commands

- Skills location: `skill_paths` (config) → `./.vibe/skills/` or `./.agents/skills/` (trusted folders only) → `~/.vibe/skills/` or `~/.agents/skills/`. Plugin skills from `~/.vibe/plugins/` and (trusted) `./.vibe/plugins/`.
- Format: directory with `SKILL.md` (YAML frontmatter: `name`, `description`, `user-invocable`, `disable-model-invocation`, `allowed-tools`, the last not enforced). User-invocable skills appear as `/skill-name`.

## Agent / Subagent Configuration

TOML agent files in `~/.vibe/agents/` or `./.vibe/agents/`; filename is the agent name (`vibe --agent redteam` loads `redteam.toml`). One built-in agent, `default`; `main` is reserved. `agent_type = "subagent"` makes a delegation-only agent. Subagents return text-only results, use only the built-in tools their file allows, and default to 32 running at once. Subagents inherit the parent's hooks.

## Notes

- A Claude-style hook (exit 2, or nested `hookSpecificOutput`) does **not** block on Vibe. Emit flat `decision: "deny"`, exit 0, and set `strict = true` on gate hooks.
- `pre_tool` can rewrite arguments (`hook_specific_output.tool_input`, full replacement, re-validated against the tool schema; a validation failure becomes a deny).
- Hooks are also manageable in-session with `/hooks`.

## Sources (Official)

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Hooks (events, contract table, `strict`, tool names, trust, managed hooks, Claude/Kimi plugin hooks unsupported) | https://docs.mistral.ai/vibe/code/cli/hooks (raw: https://docs.mistral.ai/vibe/code/cli/hooks.md) | 2026-12-19 | [official] |
| Configuration (paths, precedence, `VIBE_HOME`, agents, skills keys) | https://docs.mistral.ai/vibe/code/cli/configuration | 2026-12-15 | [official] |
| Safety, approvals, permissions (trusted folders, approval policies, headless denies, tool names) | https://docs.mistral.ai/vibe/code/safety-approvals-permissions | 2026-12-15 | [official] |
| Admin config (precedence, local managed config, `enable_mcp`, `disabled_tools`) | https://docs.mistral.ai/vibe/code/cli/admin-config | 2026-12-19 | [official] |
| MCP servers | https://docs.mistral.ai/vibe/code/cli/mcp-servers | 2026-12-15 | [official] |
| Release notes (v3.2.4: MDM-managed config/hooks, `config.d`) | https://github.com/mistralai/mistral-vibe/releases | 2026-12-17 | [official] |
| Install | https://docs.mistral.ai/vibe/code/cli | 2026-12-15 | [official] |
| Skills | https://docs.mistral.ai/vibe/code/cli/skills | 2026-12-15 | [official] |
| Agents | https://docs.mistral.ai/vibe/code/cli/agents | 2026-12-15 | [official] |
| PyPI metadata (v3.2.3, 2026-12-11, Apache-2.0, Python ≥ 3.12) | https://pypi.org/pypi/mistral-vibe/json | 2026-12-15 | [official] |
| PyPI downloads | https://pypistats.org/api/packages/mistral-vibe/recent | 2026-12-15 | [community] |
| GitHub repo (stars, license) | https://github.com/mistralai/mistral-vibe | 2026-12-15 | [github] |

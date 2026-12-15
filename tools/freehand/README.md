# Freehand

> Microsoft's minimal agent harness: one `bash` tool, a ~200-word prompt, a context the model edits itself, and a meter for context, cost and time. Runs as a terminal UI, a local web UI, a desktop app, a headless CLI and an ACP agent.

**Vendor:** Microsoft | **License:** MIT | **Runtime:** Python 3.10+ (PyPI package `freehand-ai`); desktop app is Electron (unsigned preview builds)

**Status:** 12,086 GitHub stars on 2026-12-15; repo created 2026-11-17. Latest version 0.1.5 (CHANGELOG, 2026-12-09; tag `v0.1.5`; no GitHub Release objects). Last commit on `main`: `a5e3ebe`, 2026-12-14. [github]

## Links

- Docs site: https://microsoft.github.io/FreeHand/
- GitHub: https://github.com/microsoft/FreeHand
- Config reference: https://github.com/microsoft/FreeHand/blob/main/docs/config.md
- Security model: https://github.com/microsoft/FreeHand/blob/main/docs/security.md
- Changelog: https://github.com/microsoft/FreeHand/blob/main/CHANGELOG.md

---

## Installation

```sh
curl -LsSf https://raw.githubusercontent.com/microsoft/FreeHand/main/install.sh | sh
# or
pip install freehand-ai
uv tool install freehand-ai
```

`freehand` starts an interactive session, `freehand -p "task"` runs headless, `freehand web` serves the browser UI on `127.0.0.1`, and `freehand acp` speaks ACP v1 over stdio. Supported on macOS and Linux, and on Windows through WSL. [official]

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.freehand/config.json` (or `$FREEHAND_HOME`) | User | All settings, including `hooks`, `mcp_servers`, `projects` (trust answers) |
| `~/.freehand/auth.json` | User | ChatGPT sign-in and saved API keys (mode 0600) |
| `~/.freehand/AGENTS.md` | User | Personal instructions |
| `~/.freehand/sessions/<id>/config.json` | Session | Settings one session runs with (copied at creation) |

**There is no project configuration.** The docs say a repository "cannot change Freehand's settings" because a file in it could redirect your key, add a hook or add an MCP server. Invalid JSON in `config.json` stops Freehand at startup and is never overwritten. [official]

## Instruction File

The first message of a session includes `~/.freehand/AGENTS.md` and every `AGENTS.md` from the repo root down to the cwd (`CLAUDE.md` where a directory has no `AGENTS.md`). Project files are loaded **only in a folder you trusted**. Headless runs never ask about trust, so an untrusted folder runs without them. [official]

## Hooks

Freehand has a small, **user-only** lifecycle hook system in `~/.freehand/config.json`. Exit status is the only control channel: there is no JSON output. The one gate is `pre_bash`, and because the model only has the `bash` tool (MCP calls also go through bash), that one gate sees every action.

### Supported Events

| Event | When | Can Block? | How |
|-------|------|-----------|-----|
| `on_session_start` | Session object created | ❌ | Observer |
| `pre_bash` | Before every `bash` tool command | ✅ | Any non-zero exit |
| `post_bash` | After a `bash` command finishes | ❌ | Observer |
| `post_turn` | After a turn ends | ❌ | Observer |

Observer hooks "never fail a turn" (`hooks.py:11-12`).

### Hook Input (stdin JSON)

One JSON object, keyed by `event`, not by `hook_event_name` (`hooks.py:72`, `:100-113`):

```json
{ "event": "pre_bash", "session": "<session dir name>", "cwd": "/path", "command": "git push" }
```

- `post_bash` adds `exit_code` and `duration_s`.
- `post_turn` adds `status` and `elapsed_s`. It fires in the TUI and web/ACP paths (`ui.py:2060`, `control.py:749`). ❓ Whether it fires in headless `-p`: no call was found in `ui.run_headless`.
- `on_session_start` has `session` and `cwd`.
- There is no `tool_name` field: the event name tells you it is bash.

### Deny (exact shape)

No JSON family: **exit non-zero**. The reason is stderr, or stdout if stderr is empty, capped at 1000 characters (`hooks.py:54-64`). The model receives `bash: blocked by hook: <reason>` as the tool result, and the command does not run (`runtime/agent.py:1520-1523`).

```sh
#!/bin/sh
# ~/.freehand/hooks/check.sh
cmd=$(python3 -c 'import json,sys; print(json.load(sys.stdin)["command"])')
case "$cmd" in *"git push"*) echo "git push is not allowed" >&2; exit 1;; esac
exit 0
```

A Claude-style JSON deny printed with exit 0 is ignored, so the command runs.

### "No opinion" output

Exit `0`. Stdout is ignored on success. There is no `allow` either, because Freehand has no permission prompt to skip: every command runs unless a `pre_bash` hook refuses it. [official]

### Exit codes and failure modes

| Case | What happens (blocks / runs / errors) |
|------|---------------------------------------|
| exit `0` | Runs |
| exit `2` | Blocks (any non-zero blocks) |
| other non-zero exit | **Blocks** |
| crash / missing binary | **Blocks**. The hook runs via `shell=True`, so a missing binary is a shell exit 127. An `OSError` returns "hook could not run" (`hooks.py:82-96`) |
| timeout (default **15 s**, clamped to 1–120 s; field `timeout_s`, **seconds**) | **Blocks** with "hook timed out after Ns" (`hooks.py:26-27`, `:45-50`, `:87-89`) |
| invalid JSON on stdout | n/a (stdout is not parsed) |
| native fail-closed switch | None needed: `pre_bash` already fails **closed** on every error path. Observer hooks fail open |

Several `pre_bash` hooks run in order, and the first non-zero exit wins (`hooks.py:73-97`). Freehand waits only for the hook's own process. Background children keep running.

### Trust and loading

- **Config paths:** `~/.freehand/config.json` `hooks` only. There is no project or managed layer, so a repository cannot add a hook. [official]
- **Trust gate:** none needed, since hooks are user-only. The folder-trust prompt (`projects` in config) gates only `AGENTS.md` and project skills.
- **Other agents' hook files:** none loaded. ❓ Not live-probed.
- **Shell tool name:** `bash` (`runtime/agent.py:302`). There are no matchers: `pre_bash` fires for every command.
- **Entry modes:** hooks are attached in the terminal UI (`ui.py:1341`), headless `-p` (`ui.py:3328`), and web/desktop/ACP sessions through `Controller` (`control.py:203`). `freehand check` builds a bare agent without hooks (`cli.py:524`).

### Example Config

```json
{
  "hooks": {
    "pre_bash":  [{ "command": "~/.freehand/hooks/check.sh", "timeout_s": 10 }],
    "post_bash": ["~/.freehand/hooks/log.sh"],
    "post_turn": ["~/.freehand/hooks/notify.sh"]
  }
}
```

An entry is a command string, or `{"command": ..., "timeout_s": ...}`. A single string or object is also accepted in place of a list.

## Built-in Tools

| Tool | Description |
|------|-------------|
| `bash` | The only tool: run a shell command (`bash -lc`), with a required user-facing `description` string and optional `timeout_s` (default `bash_timeout_s` = 120 s) |

The model also edits its own `transcript.json` (model-managed context) using bash.

## MCP Support

MCP does **not** add tools. A server is reached through bash with `freehand mcp tools <server>` and `freehand mcp call <server> <tool> '<json>'`, so `pre_bash` sees and can block every MCP call. The session is told only the server names.

Config location: `mcp_servers` in `~/.freehand/config.json`, written by `freehand mcp add`:

```json
{
  "mcp_servers": {
    "files": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", "/home/me/notes"] },
    "docs":  { "url": "https://example.com/mcp", "headers": { "Authorization": "Bearer ${DOCS_TOKEN}" } }
  }
}
```

In `freehand acp`, the ACP client can also supply session-scoped MCP servers. These are also called through bash. [official]

## Tool Substitution

- **Server trust:** a repository cannot add MCP servers. They come only from user config or the ACP client.
- **Native tool disablement:** no. `bash` is the only tool and MCP is reached through it.
- **MCP tool naming + permissioning:** no `mcp__` names; MCP calls are `freehand mcp call ...` shell commands. Permissioning is `pre_bash` matching on that command line.
- **Headless behaviour:** there are no approval prompts in any mode, so headless runs never hang on approval. `-p` exits `0` on success, `1` on error or usage limit, `2` if it could not start, and `130` if interrupted.

## Skills / Commands

- Skills location: `~/.freehand/skills/`; in a trusted folder also `.agents/skills/` and `.freehand/skills/` of the repo and the cwd.
- Format: Agent Skills `SKILL.md` (`name`, `description` frontmatter). The model is told the name, description and path, and reads the file itself.
- Commands: Markdown files in `~/.freehand/commands/` (and `.freehand/commands/` in a trusted repo), with `$ARGUMENTS` substitution.

## Agent / Subagent Configuration

No subagent system is documented. Per-session limits (`max_turns`, `max_cost_usd`, `context_window`, `writable_roots`) live in the session's `config.json`.

## Notes

- **No sandbox and no approval prompt**, by design. The security doc says to use a container or VM for untrusted code. Commands inherit your environment, including API keys, unless `shell_environment_policy` excludes them (`{"ignore_default_excludes": false}` drops `*KEY*`/`*SECRET*`/`*TOKEN*`).
- A `pre_bash` hook is therefore the only built-in policy point, and it is a strong one: it fails closed on error and sees MCP traffic too.
- The ACP doc says an editor's approval UI is "not a boundary around Freehand commands".

## Sources (Official)

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Repo metadata (created, stars, license) | https://api.github.com/repos/microsoft/FreeHand | 2026-12-15 | [github] |
| Config (hooks, MCP, no project config) | https://github.com/microsoft/FreeHand/blob/a5e3ebe/docs/config.md | 2026-12-15 | [official] |
| Usage (commands, MCP via bash, trust, headless exit codes) | https://github.com/microsoft/FreeHand/blob/a5e3ebe/docs/usage.md | 2026-12-15 | [official] |
| Security model | https://github.com/microsoft/FreeHand/blob/a5e3ebe/docs/security.md | 2026-12-15 | [official] |
| ACP | https://github.com/microsoft/FreeHand/blob/a5e3ebe/docs/acp.md | 2026-12-15 | [official] |
| README (install) | https://github.com/microsoft/FreeHand/blob/a5e3ebe/README.md | 2026-12-15 | [official] |
| Changelog (0.1.5, 2026-12-09) | https://github.com/microsoft/FreeHand/blob/a5e3ebe/CHANGELOG.md | 2026-12-15 | [github] |
| Hook runner (events, timeouts, exit handling) | https://github.com/microsoft/FreeHand/blob/a5e3ebe/src/freehand/hooks.py | 2026-12-15 | [github] |
| `bash` tool name, pre_bash call site | https://github.com/microsoft/FreeHand/blob/a5e3ebe/src/freehand/runtime/agent.py | 2026-12-15 | [github] |
| Hook wiring (web/ACP, post_turn) | https://github.com/microsoft/FreeHand/blob/a5e3ebe/src/freehand/control.py | 2026-12-15 | [github] |
| Hook wiring (TUI, headless) | https://github.com/microsoft/FreeHand/blob/a5e3ebe/src/freehand/ui.py | 2026-12-15 | [github] |
| Live probe | none; facts are from docs and source at `a5e3ebe` | — | — |

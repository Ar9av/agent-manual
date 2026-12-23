# Tau

> Hugging Face's Python port of Pi's minimalist coding agent — a small, provider-neutral harness with durable JSONL sessions.

**Vendor:** Hugging Face | **License:** MIT | **Runtime:** Python (pipx / uv / pip)

## Links

- Docs / site: http://twotimespi.dev/
- Providers guide: https://twotimespi.dev/guides/providers-and-models/
- GitHub: https://github.com/huggingface/tau

---

## Installation

```sh
curl -LsSf https://twotimespi.dev/install.sh | sh
# or
uv tool install tau-ai
pipx install tau-ai
python -m pip install tau-ai
```

**Live-verified on st3ve (Ubuntu 24.04, 2026-09-10):** `pipx install tau-ai`
installed tau-ai 0.4.2 on Python 3.12.3 and exposed the `tau` command. The
cleanest install of the six harnesses tested in this pass — a plain Python
package with no native binary fetch, no npm prefix problem, and no post-install
migration.

## Architecture

The README describes a deliberate split:

- `tau_ai` — translates model providers into Tau's **provider-neutral stream**.
- the harness proper — provider config, project instructions, skills, and
  on-disk sessions.

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.tau/catalog.toml` | Global | Custom provider/model catalog (same schema as the built-in one) |
| `~/.tau/sessions/<workspace-slug>/` | Global | Durable JSONL sessions with resume and branching |
| `~/.tau/extensions/` | Global | Installed extensions |
| `~/.tau/state/extensions/` | Global | State kept by built-in extensions |
| `~/.tau/cache/` | Global | Update-check cache |
| `.tau/` | Project | Project resources |
| `.agents/` | Project | Project resources |
| `AGENTS.md` | Project | Instruction file |

**Directory layout confirmed live** — after one headless run, `~/.tau` contained
`state/extensions/`, `cache/update-check.json`, and
`sessions/home-harness-lab-ws-tau-05eeae/` holding a per-session `.jsonl`, an
`index.jsonl`, and a lock file.

## Instruction File

Project instructions come from `AGENTS.md`, plus `.tau/` and `.agents/`
resources.

## Providers

Tau ships support for OpenAI, Anthropic, OpenAI Codex subscription auth,
OpenRouter, Hugging Face, and custom OpenAI-compatible endpoints including local
models. Connect one interactively with `/login`:

```
/login openai
/login openai-codex
```

Or non-interactively via flags — `--base-url` defaults to
`https://api.openai.com/v1` and `--api-key-env` defaults to `OPENAI_API_KEY`,
both consumed by `tau setup`. `tau providers` lists what is configured.

Extend the catalog by dropping a `~/.tau/catalog.toml` with the same schema as
the built-in one.

## Hooks

⚠️ **No shell-command hooks, but in-process Python hooks exist** (official
extensions guide, 2026-12-15; this replaces the earlier "❌ no hook system"
claim). Hooks are registered by an **extension** — a Python file with
`setup(tau)` that calls `tau.on("<event>", handler)`:

```sh
tau install SOURCE [--force]   # Install a trusted local or Git extension
tau -e PATH                    # Load one extension for this run
```

| Hook | Handler may return | Blocks? |
|------|--------------------|---------|
| `tool_call` | `ToolCallHookResult(block, reason, arguments)` | ✅ `block=True` stops the tool; `reason` goes to the model; `arguments` rewrites the call |
| `tool_result` | `ToolResultHookResult(content, details)` | ❌ rewrites the result |
| `input` | `InputHookResult(action, text, message)` | `action="handled"` consumes the prompt without a run; `"transform"` rewrites it |
| `session_start` / `session_shutdown` | — | ❌ |

Plus observe-only stream events (`agent_start`, `turn_start`/`turn_end`,
`tool_execution_start`/`_end`, `compaction_start`/`_end`, …).

- **Failure mode:** a `tool_call` handler that raises **blocks the tool
  (fail-closed)**. Every other handler failure is recorded as a diagnostic and
  ignored. No per-hook timeout is documented.
- The shell tool name is `bash` (`event.tool_name == "bash"`, command in
  `event.arguments["command"]`); see `examples/extensions/permission_gate.py`.
- User extensions go in `~/.tau/extensions/`. **Project extensions need
  explicit trust** via `--project-extensions`. Extensions are plain Python with
  your privileges: no sandbox.

## Built-in Tools

Observed live in session JSONL on st3ve:

| Tool | Type | Verified |
|------|------|----------|
| `bash` | shell | ✅ |
| `read` | file read | ✅ |
| `write` | file write | ✅ |
| `edit` | file edit | source (2026-12-22) |

A minimal, Pi-lineage surface — the same `bash`/`read`/`write`/`edit` core as omp
without omp's `grep`/`todo`/`task` layer. Session records carry both `"name"`
and `"toolName"` spellings for the same call, so a normalizer should read either.

`-t/--thinking <level>` sets the initial thinking level per run (`off`,
`minimal`, `low`, `medium`, `high`, `xhigh`, `max`) and overrides remembered
defaults without persisting.

## MCP Support

❌ None. No `tau mcp` subcommand exists in 0.4.2, and no MCP code was found in
the source tree (2026-12-22).

## Tool Substitution

**N/A — live-confirmed 2026-09-10.** Tau 0.4.2 has no MCP support: no `tau mcp`
subcommand exists and nothing in `--help` references MCP. With no MCP surface and
no documented tool-disablement flag, tool substitution is not reachable on this
host.

## Skills / Commands

User skills, prompt templates, and custom TUI themes are supported. Skills are
discovered from project `.tau/` and `.agents/` resources.

## Agent / Subagent Configuration

Current source ships a built-in subagents extension
(`src/tau_coding/extensions/builtins/subagents`, 2026-12-22). ❓ Not tested live.

## CLI Surface

```
tau install SOURCE [--force]  Install a trusted local or Git extension
tau update                    Upgrade Tau
tau sessions                  List indexed sessions
tau export REF [DEST]         Export a session as HTML or JSONL
tau providers                 List configured model providers
tau setup                     Configure an OpenAI-compatible provider
```

Plus per-run flags: `-p/--print` (non-interactive), `--provider`, `-m/--model`,
`-t/--thinking`, `--base-url`, `--api-key-env`, `--timeout-seconds`.

## Notes

- **Provider-neutral event rendering** for Rich, plain text, JSON, transcripts,
  and sessions — the rendering layer is decoupled from the provider stream.
- Sessions are durable JSONL with **resume and branching**, and
  `tau export REF [DEST]` writes HTML or JSONL.
- Lineage: a Python port of [Pi](https://github.com/badlogic/pi-mono), tracked
  in this repo at [`tools/pi-agent/`](../pi-agent/). The other Pi descendant in
  this pass is [`tools/oh-my-pi/`](../oh-my-pi/), which took the opposite path —
  maximal surface area rather than minimal.

## Live Verification (st3ve, 2026-09-10)

Ubuntu 24.04.4, tau 0.4.2, OpenAI `gpt-5.4-mini`.

```sh
tau -p --provider openai --model gpt-5.4-mini "<task>"
```

- ✅ Zero configuration beyond `OPENAI_API_KEY` in the environment — no
  `tau setup`, no `/login`, no config file.
- ✅ Simple task (write `hello.py`, run it) passed, reporting `4`.
- ✅ Full five-part task passed; `summary.md` was created.
- ✅ Clean non-interactive behaviour with `-p` — no TTY required, no approval
  prompts.
- Tool names observed in session JSONL: `bash`, `read`, `write`.
- ⚠️ `tau install --help` is not accepted (`Unknown option for tau install:
  --help`); subcommand help is not uniformly wired in 0.4.2.

## Sources (Official)

| Topic | URL |
|-------|-----|
| Docs | http://twotimespi.dev/ |
| Providers and models | https://twotimespi.dev/guides/providers-and-models/ |
| GitHub repo | https://github.com/huggingface/tau |
| Extensions guide: `tool_call`/`tool_result`/`input` hooks, crashing `tool_call` blocks, `--project-extensions` trust — fetched 2026-12-15 [official] | https://twotimespi.dev/guides/extensions/ (source: https://github.com/huggingface/tau/blob/HEAD/website/content/guides/extensions.md) |
| `permission_gate.py` example (`bash` tool name, `block=True`) — fetched 2026-12-15 [official] | https://github.com/huggingface/tau/blob/HEAD/examples/extensions/permission_gate.py |

# Pi Coding Agent

> Terminal AI coding agent with a rich TypeScript extension (hook) system and a deliberately small built-in tool set.

**Vendor:** earendil-works / can1357 | **License:** Open Source | **Runtime:** Node.js / TypeScript

## Links

- GitHub (pi-mono): https://github.com/earendil-works/pi
- GitHub (oh-my-pi): https://github.com/can1357/oh-my-pi
- Pi YAML hooks package: https://pi.dev/packages/pi-yaml-hooks
- Hook docs (oh-my-pi): https://github.com/can1357/oh-my-pi/blob/main/docs/hooks.md
- Extensions docs: https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md (repo formerly `badlogic/pi-mono`, which now 301-redirects here)
- Awesome Pi Agent: https://github.com/qualisero/awesome-pi-agent ⚠️ **Archived June 3, 2026 — outdated, read-only**

---

## Installation

Primary install (recommended):

```sh
curl -fsSL https://pi.dev/install.sh | sh
```

Via npm / pnpm / bun (note: `--ignore-scripts` required):

```sh
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
# or
pnpm add -g --ignore-scripts @earendil-works/pi-coding-agent
# or
bun add -g --ignore-scripts @earendil-works/pi-coding-agent
```

> The package name is `@earendil-works/pi-coding-agent`. The name `@earendil/pi` is **incorrect**.

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.pi/agent/settings.json` | Global | User settings, model, theme |
| `.pi/settings.json` | Project | Project settings |
| `~/.pi/agent/hook/hooks.yaml` | Global | YAML-based hook config (via `pi-yaml-hooks` package) |
| `./.pi/hook/hooks.yaml` | Project | Project-scoped YAML hook config (inactive until `/hooks-trust`) |
| `~/.pi/agent/extensions/` | Global | TypeScript/JS extensions (`*.ts`, `*/index.ts`, or `*/package.json` with `pi.extensions`) |
| `.pi/extensions/` | Project | Project extensions; load only after the project is trusted |
| `~/.pi/agent/mcp.json`, `.pi/mcp.json` | Global / Project | MCP servers (project file read only after trust) |

> `hooks.yaml` does **not** live at the project root. Global paths checked in order: `~/.pi/agent/hook/hooks.yaml`, then `~/.pi/agent/hooks.yaml`. Project paths checked in order: `./.pi/hook/hooks.yaml`, then `./.pi/hooks.yaml`.

## Hooks

Pi supports two hook mechanisms: TypeScript extensions (full power) and the `pi-yaml-hooks` package (YAML config, no code). These are **separate systems with different event naming conventions**.

### Hook System Comparison

| Aspect | `pi-yaml-hooks` | `pi-coding-agent` extensions (TypeScript) |
|--------|----------------|------------------------------------------|
| Event style | dot-notation (`tool.before.bash`) | snake_case (`tool_call`, `session_start`) |
| Config format | YAML (`hooks.yaml`) | TypeScript/JavaScript |
| Install | `pi install npm:pi-yaml-hooks` | Built into `@earendil-works/pi-coding-agent` |
| Vendor? | Community (KristjanPikhof, MIT) | Core package (earendil-works) |

### YAML Hooks (via `pi-yaml-hooks` package)

Install as a Pi package:

```sh
pi install npm:pi-yaml-hooks
```

Then configure at `~/.pi/agent/hook/hooks.yaml` (global) or `./.pi/hook/hooks.yaml` (project):

```yaml
# ~/.pi/agent/hook/hooks.yaml
hooks:
  - event: tool.before.bash
    actions:
      - bash: |
          # the hook context arrives as JSON on stdin; $TOOL_INPUT was empty in our live test
          input=$(cat)
          if printf '%s' "$input" | grep -q "rm -rf"; then
            echo "Blocked" >&2
            exit 2
          fi

  - event: tool.after.*
    actions:
      - notify:
          title: "Tool completed"
          body: "{{tool_name}} finished"

  - event: session.created
    actions:
      - bash: ~/.pi/hooks/setup.sh

  - event: file.changed
    actions:
      - bash: "prettier --write '{{file}}'"
      - setStatus: "Formatted {{file}}"
```

> **Live-tested 2026-07-23 on pi-coding-agent v0.81.1 with `pi-yaml-hooks` (installed fresh via `pi install npm:pi-yaml-hooks`) and `gpt-4o-mini` via `--provider openai`.** Confirmed working: the hook loads (`[pi-yaml-hooks] Loaded 1 hook`), fires on every `tool.before.bash` call, and **unconditional `exit 2` genuinely blocks the tool call** (the model reported the command as blocked, and no output from the intended command ever appeared). **Not confirmed as documented:** an earlier version of the example above read the triggering command via a `$TOOL_INPUT` environment variable inside the `bash:` action — in this test, `$TOOL_INPUT` was empty and, in fact, `env` inside the hook showed **no `TOOL_*`-prefixed variables at all**. Mustache-style templating in the bash string itself (`{{tool_input}}`, `{{command}}`, `{{input}}`, guessed from the `{{file}}` pattern used elsewhere in this same doc) also did not get substituted — the literal `{{...}}` text passed through unchanged. **Bottom line:** hook firing and blocking are real and confirmed; how to actually read the command/tool-input text from inside a `pi-yaml-hooks` bash action remains unconfirmed by this pass. The README says bash actions get JSON on stdin plus `PI_*` variables, so the example above now greps raw stdin instead of `$TOOL_INPUT`. That fix rests on the README, not on this live test; ❓ the JSON field names are not documented.

### Supported Events (pi-yaml-hooks — dot-notation)

| Event | When | Can Block? |
|-------|------|-----------|
| `user.prompt.submit` | User submits a prompt | ❓ |
| `tool.before.*` | Before tool call (glob matches tool name) | ✅ (`exit 2` from a bash action; `stop` action works only here) |
| `tool.after.*` | After tool call | ❌ |
| `file.changed` | File modified | ❌ |
| `session.created` | Session start | ❌ |
| `session.idle` | Agent turn finishes with no pending messages | ❌ |
| `session.deleted` | Session end / shutdown | ❌ |

Bash actions receive hook context as JSON on stdin and injected `PI_*` env vars (e.g. `PI_PROJECT_DIR`, `PI_SESSION_ID`). ❓ The README doesn't say what other non-zero exits or a timeout do, so don't rely on a crash to block.

> **Windows:** Pi has a separate `powershell` built-in tool. A `tool.before.bash` (or `toolName === "bash"`) guard does not see PowerShell calls.

### Supported Events (pi-coding-agent TypeScript extensions — snake_case)

The core `@earendil-works/pi-coding-agent` package exposes a richer event set registered via `pi.on(...)` in TypeScript extensions. These snake_case events are **not** from oh-my-pi — oh-my-pi is a separate community project that happens to use a similar convention:

`project_trust`, `session_start`, `session_before_switch`, `session_before_fork`, `session_before_compact`, `session_compact`, `session_before_tree`, `session_tree`, `session_shutdown`, `before_agent_start`, `agent_start`, `agent_end`, `turn_start`, `turn_end`, `message_start`/`message_update`/`message_end`, `tool_execution_start`/`_update`/`_end`, `context`, `before_provider_request`, `after_provider_response`, `tool_call` (pre-execution, can block), `tool_result` (post-execution), `user_bash` (human `!` commands), `input`, and others (current list in `docs/extensions.md`, 2026-12-15). `session_switch` and `auto_compaction_*` are **oh-my-pi** names, not in Pi's extension docs.

> Do not mix dot-notation events with TypeScript extensions, or snake_case events with pi-yaml-hooks — the two hook systems are incompatible with each other.

### Available Hook Actions (pi-yaml-hooks)

| Action | Description |
|--------|-------------|
| `bash` | Run shell command |
| `stop` | Block the tool call (primary blocking mechanism for `tool.before.*`) |
| `tool` | Send follow-up prompt into current session |
| `notify` | Show UI notification |
| `confirm` | Prompt user for confirmation |
| `setStatus` | Update status bar |

### TypeScript Extension Hooks

```typescript
// .pi/extensions/my-extension.ts
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { isToolCallEventType } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  pi.on("tool_call", async (event, ctx) => {
    if (isToolCallEventType("bash", event) && event.input.command.includes("rm -rf")) {
      return { block: true, reason: "Destructive command blocked" };
    }
  });

  pi.on("after_provider_response", async (event, ctx) => {
    // Inspect provider HTTP response (status, headers)
  });
}
```

An extension default-exports a factory that receives `ExtensionAPI`; a top-level `pi.on(...)` outside a factory is not the documented shape. `tool_call` blocks with `{ block: true, reason?, terminate? }`; `event.input` is mutable and later handlers see the change. ❓ The docs don't say whether a **throwing** `tool_call` handler blocks or lets the call run; they only tell gate authors to "fail closed" themselves, so catch your own errors and return `{ block: true }`. (oh-my-pi documents fail-closed for its own runner; don't assume Pi matches.)

### `after_provider_response` Hook

New hook (2026) that lets extensions inspect provider HTTP status codes and headers immediately after response creation, before stream consumption.

## Built-in Tools

| Tool | Description |
|------|-------------|
| `read` | Read text files and supported images (default on) |
| `bash` | Run shell commands (default on; `spawnHook` can adjust cmd/cwd/env) |
| `powershell` | Run PowerShell commands on Windows |
| `edit` | Exact text replacements in an existing file (default on) |
| `write` | Create or overwrite a file (default on) |
| `grep` | Search file contents |
| `find` | Find paths by glob |
| `ls` | List directory contents |
| `codemode`, `tool_search` | Built-in extensions, off by default; the MCP extension turns them on when needed |

Default enabled tools are `read`, `bash`, `edit`, `write`. There is no built-in `browser` or `lsp` tool (CLI docs, 2026-12-15).

## MCP Support

**Changed (re-checked 2026-12-15):** Pi now ships MCP through a built-in extension (`builtin:mcp`). `pi mcp add <name> -- <cmd>` (or `--url`) writes user servers to `~/.pi/agent/mcp.json`; `-l` writes the project file `.pi/mcp.json`, which is read only after project trust. `/mcp` manages connections in a session, `--no-mcp` disables it, and extensions can call `pi.registerMcpServer(...)`. Earlier versions of this page said "No MCP".

> MCP servers go in `mcp.json`, not in a `settings.json` `mcp` key.

## Subagents

Pi does **not** ship subagents as a first-class built-in tool. Per pi.dev: "No sub-agents." The recommended approach is to spawn Pi instances via tmux, or implement subagent behavior via extensions.

## Settings Options

```json
{
  "model": "claude-opus-4",
  "theme": "dark",
  "compaction": { "enabled": true, "threshold": 0.8 },
  "retry": { "maxAttempts": 3 }
}
```

> The `mcp.servers` key is not a `settings.json` setting; MCP servers live in `mcp.json` (see MCP Support).

## Notes

- `pi-yaml-hooks` (v2026.7.19) is the recommended no-code hook approach; install with `pi install npm:pi-yaml-hooks`.
- TypeScript extensions give full access to agent internals.
- The `bash` tool's `spawn` hook lets you mutate command, cwd, and env before execution.
- Pi has no built-in browser or LSP tool; both come from extensions or packages.
- Project YAML hooks stay inactive until `/hooks-trust`; project `.pi/extensions` and `.pi/mcp.json` load only after Pi's project trust.
- Set `PI_YAML_HOOKS_ALLOW_GLOBAL_IMPORTS=1` to allow global hook file imports.
- Set `PI_YAML_HOOKS_ENABLE_USER_BASH=1` to enable user bash interception.
- Set `PI_YAML_HOOKS_ALLOW_PACKAGE_IMPORTS=1` to allow importing npm packages from hooks.
- Set `PI_YAML_HOOKS_ALLOW_PROJECT_IMPORTS_OUTSIDE_TRUST_ANCHOR=1` to allow project-local imports outside the trust anchor path.
- Set `PI_YAML_HOOKS_TRUST_PROJECT=1` to trust the current project directory for hook loading without an explicit trust prompt.

## Sources

> **Note on hook documentation:** `oh-my-pi` (`can1357/oh-my-pi`) is a **community-maintained** project, not the primary vendor repo (`earendil-works/pi`). Hook behavior and event naming differ between `pi-yaml-hooks` (dot-notation) and oh-my-pi (snake_case). The `pi-yaml-hooks` package is also community-maintained (KristjanPikhof, MIT license), referenced from the official pi.dev packages directory.

| Topic | Source type | URL | Fetched |
|-------|-------------|-----|---------|
| Installation & feature overview | Vendor (pi.dev) | https://pi.dev | 2026-07-23 [official] — install commands, MIT license, "No MCP"/"No sub-agents" stance all confirmed unchanged |
| pi-yaml-hooks package | Vendor index (pi.dev) | https://pi.dev/packages/pi-yaml-hooks | 2026-07-23 [official] (now at v2026.7.19) |
| pi-yaml-hooks source | Community (KristjanPikhof) | https://github.com/KristjanPikhof/pi-yaml-hooks | 2026-07-23 [github] — maintainer, MIT license, and dot-notation event list confirmed |
| Hooks docs (oh-my-pi) | Community | https://github.com/can1357/oh-my-pi/blob/main/docs/hooks.md | 2026-07-23 [github] — snake_case events confirmed, not archived |
| Extensions docs | Vendor (GitHub) | https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md | 2026-07-23 [github] (old `badlogic/pi-mono` path 301s here); `after_provider_response` event confirmed present |
| Extensions docs, re-checked | Vendor (GitHub) | https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md | 2026-12-15 [official] — factory `export default function (pi: ExtensionAPI)`, `tool_call` `{ block, reason?, terminate? }`, event list, `.pi/extensions` trust gate; throw behavior not stated |
| CLI docs (built-in tools) | Vendor (GitHub) | https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/cli.md | 2026-12-15 [official] — `read`, `bash`, `powershell`, `edit`, `write`, `grep`, `find`, `ls`; defaults `read,bash,edit,write` |
| MCP docs | Vendor (GitHub) | https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/mcp.md | 2026-12-15 [official] — `pi mcp add`, `~/.pi/agent/mcp.json`, `.pi/mcp.json` after trust |
| pi-yaml-hooks README, re-checked | Community (KristjanPikhof) | https://github.com/KristjanPikhof/pi-yaml-hooks | 2026-12-15 [github] — `user.prompt.submit` added, exit 2 blocks `tool.before.*`, `stop` only on `tool.before.*`, `/hooks-trust`; other exits/timeout not stated |
| GitHub (pi-mono) — primary | Vendor | https://github.com/earendil-works/pi | 2026-07-23 [github] — active, MIT, not archived |
| GitHub (oh-my-pi) | Community | https://github.com/can1357/oh-my-pi | 2026-07-23 [github] — active, not archived |
| Awesome Pi Agent | Community | https://github.com/qualisero/awesome-pi-agent | 2026-07-23 ⚠️ Archived Jun 3 2026, confirmed still read-only |

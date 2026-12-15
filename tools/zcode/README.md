# ZCode

> Z.ai's coding agent workspace: one runtime behind a desktop app (Electron), a browser UI and a terminal CLI/TUI (`zcode`).

**Vendor:** Z.ai (Zhipu AI, GitHub org `zai-org`) | **License:** Apache-2.0 | **Runtime:** Node.js 24 (TypeScript monorepo); the CLI also builds as a single-file executable (Node SEA) for macOS, Linux and Windows

**Status:** 9,199 GitHub stars on 2026-12-15; repo created 2026-09-20. The README's update log lists v4.2.0 on 2026-12-07 (also `package.json` `"version": "4.2.0"` on `main`), but the latest GitHub Release is v4.0.0 (2026-11-23). Last commit on `main`: `82a618d`, 2026-12-07. [github]

## Links

- Website: https://zcode.z.ai/
- GitHub: https://github.com/zai-org/ZCode
- CLI usage guide (Chinese): https://github.com/zai-org/ZCode/tree/main/apps/zcode-cli/docs/usage
- Hooks doc (Chinese): https://github.com/zai-org/ZCode/blob/main/apps/zcode-cli/docs/usage/09-hooks.md
- Releases: https://github.com/zai-org/ZCode/releases

---

## Installation

The CLI guide documents a source build and SEA executables; it does not document a package-manager install. ❓ Whether the desktop installer from zcode.z.ai ships the same `zcode` CLI.

```sh
# from the repo root (Node 24.14.0, pnpm 10.33.2; mise.toml is the source of truth)
pnpm install --frozen-lockfile
pnpm --filter @zcode/cli... build
node apps/zcode-cli/packages/cli/dist/zcode.cjs --version

# optional single-file executable
pnpm --filter @zcode/cli sea --target linux-x64   # also darwin-arm64/x64, linux-arm64, win-arm64/x64
```

`zcode` with no arguments starts the TUI, `zcode --web` starts the browser UI on `127.0.0.1`, and `zcode --prompt "..."` runs headless. Headless `--prompt` defaults to `--mode yolo`.

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.zcode/cli/config.json` | User | Runtime config: permissions, MCP, hooks, plugins, features |
| `<project>/zcode.json` | Project | Project runtime settings |
| `<project>/.zcode/config.json` | Project | Project runtime settings (alternative location) |
| `~/.zcode/v2/provider_config.json` | User | Providers, models, default model |
| `~/.zcode/AGENTS.md` | User | User instructions |
| `~/.zcode/cli/plugins/` | User | Plugin marketplaces, installs, cache and data |

Precedence: built-in defaults, then user, then project, then environment variables, then command-line flags. The docs warn that this is not a simple "last write wins" for every field. For an MCP server with the same name in both, the **user** entry wins. Project hooks also need workspace trust (see below). `ZCODE_DATA_BASE_DIR` moves the provider and credential data directory. [official]

## Instruction File

`~/.zcode/AGENTS.md` (user) is merged with the project `AGENTS.md` found from the workspace, user first. The docs say other products' instruction file names are not imported automatically. [official]

## Hooks

ZCode has a Claude Code-style hook system. The default runtime config has `hooks.enabled: false` (`contracts/src/hooks/index.ts:441-448`). Hooks from the merged runtime config (user config and plugin contributions) register only when that switch is on (`configured-runner.ts:19`). Project-file hooks register through a separate workspace path (`configured-runner.ts:20`). That path is enabled if any user or project root sets `hooks.enabled: true` (`workspace-hook-config.ts:138-158`), and its hooks are skipped until you trust them by digest. The docs warn not to assume the user switch turns off every plugin hook. ❓ Whether bundled plugins (superpowers, design, android-emulator, ios-simulator, which ship `hooks/hooks.json`) are enabled by default.

### Supported Events

| Event | When | Can Block? | How |
|-------|------|-----------|-----|
| `SessionStart` | Session starts (matcher matches the start source) | ❌ | Context only |
| `UserPromptSubmit` | Before a prompt is sent | ✅ | `continue:false` or `decision:"block"` |
| `PreToolUse` | Before a tool call | ✅ | exit `2`, nested `permissionDecision:"deny"`, `decision:"block"` or `continue:false` |
| `PermissionRequest` | When a permission prompt would show | ✅ | `hookSpecificOutput.decision.behavior:"deny"` |
| `PostToolUse` | After a successful tool call | ❌ | Context only |
| `PostToolUseFailure` | After a failed tool call (Bash non-zero, timeout, MCP `isError`) | ❌ | Context only |
| `Stop` | When the agent stops | ✅ (keeps it working) | `decision:"block"` or `continue:true` |

Only one of `PostToolUse` and `PostToolUseFailure` runs per call. `grep`/`rg` exiting 1 (no match) counts as success. [official]

### Hook Input (stdin JSON)

ZCode sends its own camelCase fields **and** Claude-compatible snake_case aliases in the same object (`configured-runner-input.ts:14-38`):

```json
{
  "hookEventName": "PreToolUse", "hook_event_name": "PreToolUse",
  "sessionId": "...", "session_id": "...",
  "toolName": "Bash", "tool_name": "Bash",
  "toolInput": { "command": "..." }, "tool_input": { "command": "..." },
  "toolCallId": "...", "tool_use_id": "...",
  "cwd": "...", "mode": "build", "permission_mode": "build",
  "riskLevel": "...", "transcript_path": "/tmp/zcode-hook-.../transcript.jsonl"
}
```

`PostToolUse` adds `tool_response`. `PostToolUseFailure` adds `error` (the text the model saw) and `error_details`. `Stop` adds `last_assistant_message` and `stop_hook_active`. `transcript_path` is a temporary file that ZCode writes for each run and then deletes.

### Deny (exact shape)

Family: **nested `hookSpecificOutput.permissionDecision`**, the same as Claude Code (official example):

```json
{ "hookSpecificOutput": { "hookEventName": "PreToolUse", "permissionDecision": "deny", "permissionDecisionReason": "Reason shown to the model" } }
```

Also accepted: flat `{"decision":"block","reason":"..."}` and `{"continue":false,"reason":"..."}` (`output.ts:20-47`).

These outputs **fail open**, so the tool runs:

- **Flat `{"permissionDecision":"deny"}` is silently ignored.** The output schema is a non-strict `z.object`, so unknown top-level keys are stripped (`contracts/src/hooks/index.ts:296-306`).
- A `hookSpecificOutput` with no `hookEventName` fails schema validation (`configured-runner-callback.ts:178-191`). One with a valid but wrong event name throws an error (`output.ts:53-61`). The error is a hook failure, so the call runs unless `onError:"deny"` is set.
- If several hooks answer, `deny` beats `ask`, and `ask` beats `allow` (`output.ts:145-152`).

### "No opinion" output

Print nothing, or anything that does not start with `{`. Non-JSON stdout is treated as diagnostics (`configured-runner-callback.ts:166-176`).

An explicit `permissionDecision:"allow"` **does** skip the prompt: it turns a permission `ask` into `allow`, except for tools declared `alwaysAsk` (`hook-flow.ts:199-219`). A hook `allow` cannot override a config deny. A hook `ask` turns an `allow` into a prompt, and with no approval client (headless `--prompt`) the tool then fails.

### Exit codes and failure modes

| Case | What happens (blocks / runs / errors) |
|------|---------------------------------------|
| exit `0` | Stdout parsed as JSON if it starts with `{`; otherwise ignored, call runs |
| exit `2` | **Blocks** (PreToolUse). Reason = stderr; if stderr is empty, the hook detail uses stdout and the model sees "No stderr output". Empty stderr still blocks, unlike Codex (`configured-runner-callback.ts:128-130`, `:198-215`, `:245-267`) |
| other non-zero exit | Hook marked failed, **call runs** (`configured-runner-callback.ts:132-145`, `runner.ts:248-258`) |
| crash / missing binary | Same as other non-zero: **runs** |
| timeout (default **60000 ms**) | Hook failed, **runs**. `timeoutMs` is in ms; the compat field `timeout` is in **seconds** (×1000) (`contracts/src/hooks/index.ts:441-448`, `shared/src/workspace-hook-config.ts:8`, `:123-131`) |
| invalid JSON on stdout | Starts with `{` but does not parse: ignored, **runs**. Parses but fails the schema: hook failed, **runs** (`configured-runner-callback.ts:166-193`) |
| native fail-closed switch | **`"onError": "deny"`** per hook: on PreToolUse, any hook error (crash, timeout, bad output, missing trusted script) becomes a deny. A user cancel does not count (`runner.ts:547-575`) |

The docs warn that failures "cannot all be treated as reliable denials". Without `onError:"deny"`, every failure path fails open. `async: true` command hooks cannot block or rewrite input.

### Trust and loading

- **Config paths:** user `~/.zcode/cli/config.json` (`hooks.events`); project `zcode.json` and `.zcode/config.json` (`shared/src/workspace-hook-config.ts:185-186`); plugins via `hooks/hooks.json` inside the plugin (`adapters/src/plugins/hook-sources.ts:13`). The `enabled` gating is described above. Project hooks are inserted before the first non-user hook of the same event (`configured-runner.ts:190-207`).
- **Trust gate:** project hooks are **untrusted by default**, even with `hooks.enabled`, yolo, or an opened project. Trust is bound to the workspace identity and a SHA-256 digest of the declaration: `zcode hooks trust review|grant|status|revoke --workspace <path> --hook-digest <sha>`. If the declaration changes, the digest changes and the hook is untrusted again. A corrupt trust store fails closed. A trusted hook's entry script is re-checked before each dispatch. [official]
- **Other agents' hook files:** the desktop Settings page lists hooks from `~/.claude/settings.json`, `.claude/settings.json` and `.agents/settings.json`, but as **disabled, read-only** entries (`enabled: false`, `workspaceHookSettingsModel.ts:224-257`). Our search found no CLI runtime loader for them, so they should not fire twice. ❓ Not live-probed. Plugins can ship a `.claude-plugin/plugin.json` manifest (a bundled design plugin does). ❓ Whether Claude Code plugins installed under `~/.claude` are loaded.
- **Shell tool name:** `Bash` (`tool/handlers/bash.ts:648`). Matcher rules: `"*"` or empty matches all. A matcher made only of `[A-Za-z0-9_|]` is an **exact** name list (`Write|Edit`). Anything else is an unanchored JS regex. An invalid regex **never matches**, which fails open (`output.ts:98-112`).

### Example Config

```json
{
  "hooks": {
    "enabled": true,
    "events": {
      "PreToolUse": [
        {
          "matcher": "Bash",
          "hooks": [
            {
              "type": "process",
              "command": "node",
              "args": ["/absolute/path/to/guard.mjs"],
              "timeoutMs": 10000,
              "onError": "deny"
            }
          ]
        }
      ]
    }
  }
}
```

`type: "process"` runs `command` + `args` with no shell. `type: "command"` runs through a shell (`shell: true` or a shell path) and supports `async`.

## Built-in Tools

The tool set depends on build, model, config, plugins and MCP. The docs say not to treat any list as a fixed contract. Names seen in the official docs:

| Tool | Description |
|------|-------------|
| `Bash` | Run shell commands |
| `Read` | Read files |
| `Write` | Write files |
| `Edit` | Patch files |
| `Glob` / `Grep` | Search (may be hidden when Bash is available) |
| `WebSearch` / `WebFetch` | Web access |
| `Agent` / `Task` | Subtasks (subagents) |
| `AskUserQuestion`, `EnterPlanMode`, `ExitPlanMode` | Interactive tools that fail in headless runs |

## MCP Support

Config location: `mcp.servers` in `~/.zcode/cli/config.json` or project config. Requires `features.mcp: true`. Transports: `stdio`, `http` (with optional `headers`, `oauth`) and legacy `sse`.

```json
{
  "features": { "mcp": true },
  "mcp": {
    "servers": {
      "example": { "type": "stdio", "command": "node", "args": ["/abs/mcp-server.mjs"], "enabled": true, "timeoutMs": 30000 }
    }
  }
}
```

## Tool Substitution

- **Server trust:** a project-declared MCP server is overridden by a user server with the same name. ❓ Whether project MCP servers need approval before they start.
- **Native tool disablement:** yes. `--disallowed-tools "A B"` removes tools at the registration layer. `permission.disallowedTools` in config is a permission rule, and the docs say it does not necessarily bind `yolo`. `features.mcp: false` disables MCP.
- **MCP tool naming + permissioning:** usually `mcp__<server>__<tool>`; plugins may add a namespace, so check the registered name. ❓ Exact allow-rule syntax.
- **Headless behaviour:** a call that needs approval under `--prompt` **fails cleanly**: the model gets "ZCode requested permissions to use <Tool>, but you haven't granted it yet." In `guarded` mode the error is `No permission client configured`. The process may still exit `0`.

## Skills / Commands

- Skills location: `.zcode/skills` and `.agents/skills` (user and project; `.zcode` wins over `.agents` at the same level), plus plugin skills and `skills.roots`.
- Format: `SKILL.md` with `name` / `description` frontmatter. Plugin `commands/<name>.md` files become slash commands (`$ARGUMENTS`). Run `zcode skills list --json` and `zcode commands list --json` to check what loaded.

## Agent / Subagent Configuration

Permission modes: `plan`, `build`, `edit`, `yolo` and `guarded`. Subagents are behind `features.subagent` and the `Agent Task` tool. ❓ No subagent-definition file format is documented in the CLI guide.

## Notes

- The CLI usage docs are Chinese-only. The guide says it was checked against source on 2026-10-14 using a mock provider, including a synchronous hook deny and project hook trust review/grant/revoke.
- The deny contract is the Claude Code nested shape, and ZCode also sends Claude's snake_case fields. A Claude Code PreToolUse hook should therefore work if you copy it into `hooks.events`, but it fails open on any error unless you add `onError:"deny"`.
- Open Interpreter's `/harness` list includes a `zcode` harness emulation (see [open-interpreter](../open-interpreter/)).

## Sources (Official)

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Repo metadata (created, stars, license) | https://api.github.com/repos/zai-org/ZCode | 2026-12-15 | [github] |
| README (update log, v4.2.0, CLI modes) | https://github.com/zai-org/ZCode/blob/82a618d/README.en.md | 2026-12-15 | [github] |
| Releases (latest v4.0.0) | https://github.com/zai-org/ZCode/releases | 2026-12-15 | [github] |
| Hooks | https://github.com/zai-org/ZCode/blob/82a618d/apps/zcode-cli/docs/usage/09-hooks.md | 2026-12-15 | [official] |
| Config | https://github.com/zai-org/ZCode/blob/82a618d/apps/zcode-cli/docs/usage/03-config.md | 2026-12-15 | [official] |
| Permissions / headless | https://github.com/zai-org/ZCode/blob/82a618d/apps/zcode-cli/docs/usage/05-permissions.md | 2026-12-15 | [official] |
| Tools | https://github.com/zai-org/ZCode/blob/82a618d/apps/zcode-cli/docs/usage/04-tools.md | 2026-12-15 | [official] |
| MCP | https://github.com/zai-org/ZCode/blob/82a618d/apps/zcode-cli/docs/usage/07-mcp.md | 2026-12-15 | [official] |
| Skills | https://github.com/zai-org/ZCode/blob/82a618d/apps/zcode-cli/docs/usage/08-skills.md | 2026-12-15 | [official] |
| Plugins | https://github.com/zai-org/ZCode/blob/82a618d/apps/zcode-cli/docs/usage/10-plugins.md | 2026-12-15 | [official] |
| AGENTS.md / memory | https://github.com/zai-org/ZCode/blob/82a618d/apps/zcode-cli/docs/usage/11-memory.md | 2026-12-15 | [official] |
| Exit codes, stdout parsing | https://github.com/zai-org/ZCode/blob/82a618d/apps/zcode-cli/packages/core/src/hooks/configured-runner-callback.ts | 2026-12-15 | [github] |
| Output families, matcher, merge | https://github.com/zai-org/ZCode/blob/82a618d/apps/zcode-cli/packages/core/src/hooks/output.ts | 2026-12-15 | [github] |
| `onError: "deny"`, default timeout | https://github.com/zai-org/ZCode/blob/82a618d/apps/zcode-cli/packages/core/src/hooks/runner.ts | 2026-12-15 | [github] |
| Output schema, config defaults | https://github.com/zai-org/ZCode/blob/82a618d/apps/zcode-cli/packages/contracts/src/hooks/index.ts | 2026-12-15 | [github] |
| stdin field aliases | https://github.com/zai-org/ZCode/blob/82a618d/apps/zcode-cli/packages/core/src/hooks/configured-runner-input.ts | 2026-12-15 | [github] |
| Hook allow/ask merge with permissions | https://github.com/zai-org/ZCode/blob/82a618d/apps/zcode-cli/packages/core/src/tool/executor/hook-flow.ts | 2026-12-15 | [github] |
| Project hook files, timeout units | https://github.com/zai-org/ZCode/blob/82a618d/packages/shared/src/workspace-hook-config.ts | 2026-12-15 | [github] |
| Claude/agents hooks listed as disabled | https://github.com/zai-org/ZCode/blob/82a618d/packages/services/src/hooks/workspaceHookSettingsModel.ts | 2026-12-15 | [github] |
| Bash tool name | https://github.com/zai-org/ZCode/blob/82a618d/apps/zcode-cli/packages/core/src/tool/handlers/bash.ts | 2026-12-15 | [github] |
| Live probe | none; facts are from docs and source at `82a618d` | — | — |

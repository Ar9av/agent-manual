# CodeBuddy Code

> Tencent's terminal coding agent (`codebuddy` / `cbc`), with a Claude-Code-shaped settings and hooks model under `.codebuddy/`.

**Vendor:** Tencent (Tencent Cloud) | **License:** npm `license` field says "SEE LICENSE IN README.md"; the package's `LICENSE.txt` is MIT-style text, "Copyright 2023 Tencent Cloud" | **Runtime:** Node.js 18.0+

**Status:** v2.191.3 on npm (published 2026-12-15). `@tencent-ai/codebuddy-code`: ~169k downloads in the week 2026-12-08 to 12-14 (npm downloads API). The hooks reference is marked **Beta** and targets v1.16.0+.

## Links

- Docs: https://www.codebuddy.ai/docs/cli/overview
- Hooks reference: https://www.codebuddy.ai/docs/cli/hooks
- Hooks guide: https://www.workbuddy.ai/docs/cli/hooks-guide
- Settings: https://www.codebuddy.ai/docs/cli/settings
- Source / package home: https://cnb.cool/codebuddy/codebuddy-code
- Changelog: ❓ (not located)

---

## Installation

```sh
npm install -g @tencent-ai/codebuddy-code
codebuddy      # or: cbc
```

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.codebuddy/settings.json` | Global | User settings, hooks, permissions |
| `.codebuddy/settings.json` | Project | Shared project settings (committed) |
| `.codebuddy/settings.local.json` | Project (local) | Personal overrides (git-ignored by CodeBuddy) |
| Enterprise policy bundle | Managed | "Centrally managed" policy; ❓ path per OS not documented |
| `~/.codebuddy/.mcp.json`, `.mcp.json` | Global / Project | MCP servers |

Precedence, highest first: command-line arguments → `.codebuddy/settings.local.json` → `.codebuddy/settings.json` → `~/.codebuddy/settings.json`.

## Instruction File

`CODEBUDDY.md` and `AGENTS.md` (named on the settings page). ❓ Lookup order and whether `CLAUDE.md` is read are not documented on the pages fetched.

## Hooks

Claude-Code-shaped: `hooks` key in `settings.json`, PascalCase events, `matcher` + `hooks[]` groups, nested `hookSpecificOutput` deny, exit 2 blocks. Four hook types: `command`, `prompt` (LLM; `Stop`, `UserPromptSubmit`, `PreToolUse` only), `http`, `agent`. Fails open on any exit other than 2.

### Supported Events

The plugin reference lists **26 events**; the hooks reference documents 10 of them in detail (its overview says "27+").

| Event | When | Can Block? | How |
|-------|------|-----------|-----|
| `PreToolUse` | Before a tool call | ✅ | exit 2, or `hookSpecificOutput.permissionDecision: "deny"` |
| `PostToolUse` | After a tool call | ❌ | Tool already ran |
| `UserPromptSubmit` | Prompt submitted, before processing | ✅ | exit 2, or `continue: false` |
| `Stop` / `SubagentStop` | Agent / subagent finishes | ✅ | Keeps it working: exit 2, or `continue: false` (see Notes) |
| `PreCompact` | Before compaction | ✅ | exit 2 |
| `PostCompact` | After compaction | ❌ | Observational |
| `Notification` | Notification sent | ❌ | |
| `SessionStart` / `SessionEnd` | Session start or resume / end | ❌ | |
| `PermissionRequest`, `PermissionDenied`, `PostToolUseFailure`, `SubagentStart`, `TaskCreated`, `TaskCompleted`, `StopFailure`, `TeammateIdle`, `InstructionsLoaded`, `ConfigChange`, `CwdChanged`, `FileChanged`, `WorktreeCreate`, `WorktreeRemove`, `Elicitation`, `ElicitationResult` | Listed in the plugin reference | ❓ | Semantics not documented on the pages fetched |

### Hook Input (stdin JSON)

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "PreToolUse",
  "tool_name": "Write",
  "tool_input": { "file_path": "/path/to/file.txt", "content": "file content" }
}
```

Field paths: `tool_name`, `tool_input` (`tool_input.command` for `Bash`). Optional `generation_id`. `PostToolUse` adds `tool_response`.

### Deny (exact shape)

Family: **nested `hookSpecificOutput.permissionDecision`**.

```json
{ "hookSpecificOutput": { "hookEventName": "PreToolUse", "permissionDecision": "deny", "permissionDecisionReason": "Reason passed to the agent" } }
```

Values: `allow`, `deny`, `ask`; optional `modifiedInput`. Top-level `decision: "block"` is documented as deprecated for `PostToolUse`, `UserPromptSubmit` and `Stop`. Live on 2.190.0 (Prismor survey): `decision: "block"` also works on `PreToolUse`, and flat `permissionDecision` is ignored. The survey names the rewrite key `updatedInput`, the docs `modifiedInput` (❓).

### "No opinion" output

Exit 0 with nothing on stdout. **Do not print `allow`**: it means "Bypass the permission system and execute the tool directly", so it skips the permission prompt.

### Exit codes and failure modes

| Case | What happens (blocks / runs / errors) |
|------|---------------------------------------|
| exit `0` | Success. Stdout goes to transcript mode (Ctrl+R), or into context for `UserPromptSubmit` / `SessionStart` |
| exit `2` | Blocks. Message is taken from **stdout first** (JSON `reason`/`stopReason`, or plain text), stderr only as fallback |
| other non-zero exit | Non-blocking: stderr shown to the user, **call runs** |
| crash / missing binary | Call runs (live, 2.190.0) |
| timeout (`timeout`, **seconds**, default `60`; prompt hooks `30`) | **Blocks** (live, 2.190.0; not documented). The `--debug` sample prints `60000ms`, the config docs say seconds |
| invalid JSON on stdout | ❓ for `PreToolUse`. Non-JSON stdout is used as plain-text context only on `UserPromptSubmit` / `SessionStart` |
| native fail-closed switch | None documented |

### Trust and loading

- **Paths and precedence:** user, project, local, enterprise policy, and enabled plugins' `hooks/hooks.json`. Hooks from all scopes are **merged**; matching hooks run in parallel. `disableAllHooks: true` turns all hooks off.
- **Trust gate:** settings are **snapshotted at startup**; external edits raise a warning and need review in the `/hooks` panel before they apply. Frontmatter hooks in non-builtin agents/skills (including local `.codebuddy/agents|skills/*.md`) are not registered unless `allowUntrustedFrontmatterHooks: true` in `~/.codebuddy/settings.json`. A separate directory-trust prompt exists (`trustedDirectories`, `trustAll`); ❓ whether an untrusted folder's project hooks are skipped is not stated.
- **Other agents' hook files:** `.claude/` hooks are not run (live, 2.190.0). The CLI docs name only `.codebuddy/` paths and `CODEBUDDY_PROJECT_DIR` / `CODEBUDDY_PLUGIN_ROOT`; they never mention `.claude/settings.json` or `CLAUDE_PROJECT_DIR`.
- **Shell tool name:** `Bash`. Commands run in `$SHELL` on macOS/Linux; on Windows "Git Bash is enforced" (cmd.exe and PowerShell are not supported). Matchers are case-sensitive regex, unanchored (`Write` matches as a substring; use `^Write$` for exact). `*`, `""` or omitted match all.

### Example Config

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^Bash$",
        "hooks": [{ "type": "command", "command": "$CODEBUDDY_PROJECT_DIR/.codebuddy/hooks/validate.sh", "timeout": 10 }]
      }
    ]
  }
}
```

## Built-in Tools

| Tool | Description |
|------|-------------|
| `Bash` | Shell commands |
| `Read` | Read files |
| `Write` | Write files |
| `Edit` | Patch files |
| `Glob` | Find files |
| `Grep` | Search content |
| `WebFetch` | Fetch URLs |
| `WebSearch` | Web search |
| `Task` | Subagent tasks |

## MCP Support

`mcpServers` object in JSONC files. User: `~/.codebuddy/.mcp.json` (then deprecated `~/.codebuddy/mcp.json`, legacy `~/.codebuddy.json`). Project: `.mcp.json` (then deprecated `mcp.json`). Local: `~/.codebuddy.json#/projects/<workspace_path>`. Same-name precedence: local > project > user. Transports: stdio, SSE, HTTP.

```json
{
  "mcpServers": {
    "my-server": { "type": "stdio", "command": "node", "args": ["./mcp/server.js"] }
  }
}
```

## Tool Substitution

- **Server trust:** project `.mcp.json` servers need user approval on first connection. `enableAllProjectMcpServers` / `enabledMcpjsonServers` / `disabledMcpjsonServers` control this; ❓ whether the shared project `settings.json` may set them is not stated.
- **Native tool disablement:** ❓ not documented on the pages fetched (permission `deny` rules exist).
- **MCP tool naming + permissioning:** `mcp__<server>__<tool>`. Pre-allow with `permissions.allow` entries like `mcp__github` or `mcp__github__get_issue`. `mcp__*` works only in `deny`/`ask`. Rules are case-insensitive; hyphens and dots count as underscores.
- **Headless behaviour:** in `-p/--print`, pre-approve project MCP servers via `--settings`. ❓ What happens to a tool call that still needs approval is not documented.

## Skills / Commands

- Skills location: `.codebuddy/skills/<name>/SKILL.md` (project, takes priority) and `~/.codebuddy/skills/<name>/SKILL.md` (user). No `.claude/skills` path is documented; `${CLAUDE_PLUGIN_ROOT}`, `${CLAUDE_SKILL_DIR}` and `${CLAUDE_SESSION_ID}` are accepted as aliases "for compatibility with Claude Code".
- Format: `SKILL.md` with optional YAML frontmatter: `name`, `description`, `allowed-tools`, `disable-model-invocation`, `user-invocable`, `context` (`fork`), `agent`, `model`, `hooks` (only with `context: fork`; gated by `allowUntrustedFrontmatterHooks`). `skillOverrides` sets `on` / `name-only` / `user-invocable-only` / `off`.

## Agent / Subagent Configuration

Subagents in `.codebuddy/agents/` and `~/.codebuddy/agents/`. `subagentPermissionMode` overrides the permission mode for subagents.

## Notes

- A Tencent Cloud page titled "Hook User Guide" (updated 2026-03-02) describes 7 events, snake_case tool names (`execute_command`, `write_to_file`) and "full compatibility" with Claude Code hooks including `CLAUDE_PROJECT_DIR`. Its tool names do not match the CLI's (`Bash`, `Write`), so it appears to document a different CodeBuddy product (IDE/plugin). It is not used for the CLI contract above.
- Exit 2 reads **stdout before stderr** for the message, the reverse of Claude Code.
- On `Stop` / `SubagentStop`, `{"continue": false}` means "prevent stopping, Agent continues working". In Claude Code `continue: false` stops the agent, so a shared Stop hook inverts meaning here.
- Permission keys include `disableBypassPermissionsMode` and `disableAutoMode`. The shared project `settings.json` is not read for auto-mode policy, "so a repository cannot relax its own review."

## Sources (Official)

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Hooks reference (Beta, v1.16.0+; events, I/O, exit codes, timeouts, case-sensitive matchers, Stop `continue: false`, snapshot + `/hooks` review) | https://www.codebuddy.ai/docs/cli/hooks | 2026-12-15 | [official] |
| Skills (paths, frontmatter, Claude variable aliases) | https://www.codebuddy.ai/docs/cli/skills | 2026-12-15 | [official] |
| Hooks guide (walkthrough, Windows Git Bash, `allowUntrustedFrontmatterHooks`) | https://www.workbuddy.ai/docs/cli/hooks-guide | 2026-12-15 | [official] |
| Plugin reference §3 Hooks (26 events, 4 hook types) | https://www.codebuddy.ai/docs/cli/plugins-reference | 2026-12-15 | [official] |
| Settings (paths, precedence, trust, hook and MCP keys, instruction files) | https://www.codebuddy.ai/docs/cli/settings | 2026-12-15 | [official] |
| Overview / install | https://www.codebuddy.ai/docs/cli/overview | 2026-12-15 | [official] |
| MCP | https://www.codebuddy.ai/docs/cli/mcp | 2026-12-15 | [official] |
| Tencent Cloud "Hook User Guide" (other CodeBuddy product, see Notes) | https://www.tencentcloud.com/document/product/1256/77296 | 2026-12-15 | [official] |
| npm metadata (v2.191.3, license field, bins) | https://registry.npmjs.org/@tencent-ai/codebuddy-code | 2026-12-15 | [official] |
| npm package `LICENSE.txt` | https://unpkg.com/@tencent-ai/codebuddy-code@2.191.3/LICENSE.txt | 2026-12-15 | [official] |
| npm weekly downloads | https://api.npmjs.org/downloads/point/last-week/@tencent-ai/codebuddy-code | 2026-12-15 | [community] |

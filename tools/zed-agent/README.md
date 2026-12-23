# Zed Agent

> The built-in AI agent in the Zed editor's Agent Panel. Zed can also host external agents (Claude Agent, Codex, Gemini CLI and others) over the Agent Client Protocol (ACP).

**Vendor:** Zed Industries | **License:** GPL-3.0 / Apache-2.0, per crate (root `LICENSE-GPL`, `LICENSE-APACHE`) | **Runtime:** Native Rust desktop editor (macOS, Linux, Windows); no headless agent CLI documented

**Status:** zed-industries/zed has 96,927 GitHub stars on 2026-12-15 (the whole editor, not only the agent). Latest release v1.32.0, 2026-12-09. [github]

## Links

- Docs: https://zed.dev/docs/ai/agent-panel
- Tool permissions: https://zed.dev/docs/ai/tool-permissions
- External agents (ACP): https://zed.dev/docs/ai/external-agents
- GitHub: https://github.com/zed-industries/zed
- Releases: https://github.com/zed-industries/zed/releases

---

## Installation

```sh
brew install --cask zed                     # macOS
curl -f https://zed.dev/install.sh | sh     # Linux
winget install -e --id ZedIndustries.Zed    # Windows
```

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.config/zed/settings.json` | User | All settings, including `agent` (tool permissions, profiles), `agent_servers`, `context_servers` |
| `.zed/settings.json` | Project | **Project subset only**: languages, LSP, terminal, `context_servers` (MCP) and a few others. **No `agent` key**, so tool permissions cannot be set per project |
| `~/.config/zed/AGENTS.md` (`%APPDATA%\Zed\AGENTS.md` on Windows) | User | Personal instructions |

Project settings are parsed as `ProjectSettingsContent` (`settings_store.rs:1124-1128`). That struct has `context_servers` but no `agent` field (`settings_content/src/project.rs:46-88`). The `agent` and `agent_servers` keys exist only on the user-level `SettingsContent` (`settings_content.rs:376-377`). Project settings are **not applied at all** until the worktree is trusted (Restricted Mode). [official] [github]

## Instruction File

Zed checks the project root for these files and uses only the first match: `.rules`, `.cursorrules`, `.windsurfrules`, `.clinerules`, `.github/copilot-instructions.md`, `AGENT.md`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`. It also reads the personal `~/.config/zed/AGENTS.md`; the project file wins on conflict. [official]

## Hooks

**The Zed agent has no lifecycle hook system.** No pre/post-tool events and no external command hooks appear in the official docs. A file-name search of the agent crates found no hook-named files. An open GitHub discussion asks for one (#57943, "AI Agent extensibility — Custom Commands, Lifecycle Hooks, and Skills", opened 2026-05-28, 26 upvotes, not closed). [community]

The "task hooks" that Restricted Mode blocks are editor task automation, not agent tool hooks.

**Workaround: static `agent.tool_permissions` rules** (Zed v0.224.0+; earlier versions had the boolean `agent.always_allow_tool_actions`). These are regex rules evaluated in-process, not an external program you control.

### Supported Events

| Event | When | Can Block? | How |
|-------|------|-----------|-----|
| (none) | — | — | Use `tool_permissions` `always_deny` / `always_confirm` / `always_allow` |

### Hook Input (stdin JSON)

None. The thing a rule matches, per tool:

| Tool | Matched string |
|------|----------------|
| `terminal` | The shell command, split into sub-commands |
| `edit_file`, `write_file` | File path |
| `delete_path`, `create_directory` | Path |
| `move_path`, `copy_path` | Source and destination paths |
| `fetch` | URL |
| `search_web` | Query |
| `skill` | Absolute path of the skill's `SKILL.md` |
| MCP tools | Keyed `mcp:<server>:<tool>`. Pattern rules "generally don't match MCP tools", so use the per-tool `default` |

### Deny (exact shape)

No hook output. The deny is a settings rule:

```json
{ "agent": { "tool_permissions": { "tools": { "terminal": { "always_deny": [ { "pattern": "\\bgit\\s+push\\b" } ] } } } } }
```

Precedence, highest first (`tool_permissions.rs:215-231`):

1. Built-in security rules (terminal only; block recursive force-delete of `/`, `~`, `$HOME`, `.`, `..`; cannot be overridden)
2. `always_deny`
3. `always_confirm`
4. `always_allow`
5. Per-tool `default`
6. Global `default` (`"confirm"` by default)

### "No opinion" output

n/a. With no matching pattern, the per-tool `default` applies, then the global `tool_permissions.default`. Setting `default: "allow"` skips most prompts, but `always_deny`, `always_confirm`, the built-in rules and edits to Zed settings folders still prompt or block. With `"confirm"`, edits to files **inside the project** do not prompt. Files in `.zed/`, the global config folder, `.agents/skills/` and symlinks that leave the project still prompt. [official]

### Exit codes and failure modes

| Case | What happens (blocks / runs / errors) |
|------|---------------------------------------|
| exit `0` | n/a (no hook process) |
| exit `2` | n/a |
| other non-zero exit | n/a |
| crash / missing binary | n/a |
| timeout | n/a |
| invalid JSON on stdout | n/a |
| invalid rule regex | **Denies** the tool call (`tool_permissions.rs:269`) |
| terminal command that fails validation (unsafe or unsupported syntax) | **Denied**, unless rules are an unconditional allow-all (`tool_permissions.rs:271-286`) |
| shell without POSIX chaining and any `always_allow` rule | **Denied**: Zed cannot split the command safely |
| native fail-closed switch | Built in: the cases above fail closed |

Chained commands (`a && b`) are split, and each sub-command is checked, so `^ls` in `always_allow` cannot wave through `ls && rm -rf x`. Patterns are Rust regex, **case-insensitive by default**; set `"case_sensitive": true` to change that. Patterns are unanchored unless you add `^`/`$`. [official] [github]

### Trust and loading

- **Config paths:** `tool_permissions` lives only in user settings (see Configuration Files). A repository cannot loosen or tighten it.
- **Trust gate:** worktree trust. Every new worktree opens in **Restricted Mode**, which blocks `.zed/settings.json`, project tasks, task hooks, language servers and **project MCP servers**. Global MCP servers start regardless. `session.trust_all_worktrees: true` disables the gate (not recommended). Trust decisions persist across restarts. [official]
- **Other agents' hook files:** the Zed agent runs none. An **external ACP agent** runs its own runtime and "native config". The docs say `CLAUDE.md` "may be read by Claude Agent directly", and that native tool permissions "depend on the agent". ❓ Whether Claude Code / Codex hooks fire when those agents run inside Zed. ❓ Whether `agent.tool_permissions` applies to external agents ("Zed ACP/tool forwarding permissions may apply").
- **Shell tool name:** `terminal`.

### Example Config

```json
{
  "agent": {
    "tool_permissions": {
      "default": "confirm",
      "tools": {
        "terminal": {
          "default": "confirm",
          "always_deny":    [{ "pattern": "\\bgit\\s+push\\b" }, { "pattern": "\\bcurl\\b.*\\|\\s*(ba)?sh" }],
          "always_confirm": [{ "pattern": "sudo\\s+" }],
          "always_allow":   [{ "pattern": "^cargo\\s+(build|test|check)" }]
        },
        "fetch": { "default": "confirm" },
        "mcp:github:create_issue": { "default": "deny" }
      }
    }
  }
}
```

## Built-in Tools

| Tool | Description |
|------|-------------|
| `terminal` | Run a shell command |
| `read_file` | Read a file |
| `edit_file` | Replace text in a file |
| `write_file` | Create or overwrite a file |
| `grep` | Regex search across the project |
| `find_path` | Glob file search |
| `list_directory` | List a directory |
| `diagnostics` | Errors and warnings |
| `fetch` | Fetch a URL as Markdown |
| `search_web` | Web search (Zed Pro with the Zed provider only) |
| `copy_path`, `move_path`, `delete_path`, `create_directory` | File operations |
| `skill` | Load a Skill |
| `spawn_agent` | Start a subagent with its own context window |

## MCP Support

Config location: `context_servers` in user settings, or in `.zed/settings.json` (project; only once the worktree is trusted).

```json
{
  "context_servers": {
    "local-mcp-server": { "command": "some-command", "args": ["arg-1"], "env": {} },
    "remote-mcp-server": { "url": "https://example.com/mcp", "headers": { "Authorization": "Bearer <token>" } }
  }
}
```

A remote server without an `Authorization` header gets the MCP OAuth flow. Zed-configured servers "may be forwarded" to external ACP agents. [official]

## Tool Substitution

- **Server trust:** project MCP servers do not start until the worktree is trusted. Global servers always start. Trust is a per-user choice in the UI, so a project file cannot grant it.
- **Native tool disablement:** yes, with an agent profile under `agent.profiles`. Set built-in tools to `false` in `tools`, set `enable_all_context_servers: false`, and enable chosen server tools under `context_servers.<server>.tools`. [official]
- **MCP tool naming + permissioning:** `mcp:<server>:<tool>` in `tool_permissions`. Pre-allow with that tool's `"default": "allow"`.
- **Headless behaviour:** no headless Zed agent mode is documented. Approvals are "Allow once" / "Deny once" cards in the thread. ❓

## Skills / Commands

- Skills location: `~/.agents/skills/` and `<worktree>/.agents/skills/` (source, 2026-12-22). The tool-permissions page treats `.agents/skills/` files as settings-protected, and the `skill` tool loads a skill's `SKILL.md`.
- Format: `SKILL.md`.

## Agent / Subagent Configuration

Agent profiles (`agent.profiles`) choose which built-in and MCP tools a thread can use. `spawn_agent` starts a subagent with the parent's tools; its model, effort and speed are set under "Subagent Models" in agent settings. External agents are added from the ACP registry (`zed: acp registry`) or as custom `agent_servers` entries:

```json
{ "agent_servers": { "my-agent": { "type": "custom", "command": "node", "args": ["~/projects/agent/index.js", "--acp"], "env": {} } } }
```

## Notes

- For a security hook in Zed today, either use `tool_permissions` (static regex, no external program), or run an external ACP agent that has its own hooks, and verify that they fire under Zed. ❓
- `tool_permissions` is a good fit for deny lists because every error path fails closed. It cannot inspect file contents or call out to a policy engine.

## Sources (Official)

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Repo metadata (stars, license files) | https://api.github.com/repos/zed-industries/zed | 2026-12-15 | [github] |
| Releases (v1.32.0) | https://github.com/zed-industries/zed/releases | 2026-12-15 | [github] |
| Tool permissions | https://zed.dev/docs/ai/tool-permissions | 2026-12-15 | [official] |
| Tools | https://zed.dev/docs/ai/tools | 2026-12-15 | [official] |
| External agents (ACP) | https://zed.dev/docs/ai/external-agents | 2026-12-15 | [official] |
| MCP | https://zed.dev/docs/ai/mcp | 2026-12-15 | [official] |
| Instructions / rules files | https://zed.dev/docs/ai/instructions | 2026-12-15 | [official] |
| Worktree trust | https://zed.dev/docs/worktree-trust | 2026-12-15 | [official] |
| Agent panel | https://zed.dev/docs/ai/agent-panel | 2026-12-15 | [official] |
| Installation | https://zed.dev/docs/installation | 2026-12-15 | [official] |
| Permission precedence, fail-closed paths | https://github.com/zed-industries/zed/blob/main/crates/agent/src/tool_permissions.rs | 2026-12-22 | [github] |
| Project settings parsed as `ProjectSettingsContent` | https://github.com/zed-industries/zed/blob/main/crates/settings/src/settings_store.rs | 2026-12-22 | [github] |
| `ProjectSettingsContent` fields (no `agent`) | https://github.com/zed-industries/zed/blob/main/crates/settings_content/src/project.rs | 2026-12-22 | [github] |
| `agent` key on user `SettingsContent` | https://github.com/zed-industries/zed/blob/main/crates/settings_content/src/settings_content.rs | 2026-12-22 | [github] |
| Hooks feature request | https://github.com/zed-industries/zed/discussions/57943 | 2026-12-15 | [community] |
| Live probe | none | — | — |

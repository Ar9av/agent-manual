# Open Interpreter

> A Rust coding agent forked from OpenAI's Codex (`codex-rs`), tuned for low-cost and open models. It has switchable "harness emulation" modes, ACP and Codex exec/SDK compatibility. Command: `interpreter` (or `i`).

**Vendor:** Open Interpreter (GitHub org `openinterpreter`) | **License:** Apache-2.0 | **Runtime:** Native Rust binary (Codex fork); install script for macOS, Linux and Windows

**Status:** 69,074 GitHub stars on 2026-12-15. Most of them predate the Rust rewrite: the repo was created 2023-07-14 for the original Python project, which now lives on as the community fork `endolith/open-interpreter`. Latest release `rust-v0.0.71`, 2026-12-07. Last commit on `main`: `60fe0c1`, 2026-12-14. [github]

## Links

- Docs: https://www.openinterpreter.com/docs/terminal
- Config: https://www.openinterpreter.com/docs/terminal/config
- Config reference: https://www.openinterpreter.com/docs/terminal/config-reference
- GitHub: https://github.com/openinterpreter/openinterpreter
- Fork delta vs Codex: https://github.com/openinterpreter/openinterpreter/blob/main/FORK_DELTA.md
- Releases: https://github.com/openinterpreter/openinterpreter/releases

---

## Installation

```sh
curl -fsSL https://www.openinterpreter.com/install | sh          # macOS / Linux
irm https://www.openinterpreter.com/install.ps1 | iex             # Windows (PowerShell)
```

Then run `i` or `interpreter`. Use `interpreter exec` for headless runs and `interpreter acp` for ACP editors. [official]

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.openinterpreter/config.toml` (`$INTERPRETER_HOME`) | User | Main config (Codex `config.toml` schema) |
| `~/.openinterpreter/hooks.json` | User | Hooks (alternative to `[hooks]` in `config.toml`) |
| `.openinterpreter/config.toml`, `.openinterpreter/hooks.json` | Project | Project layer, loaded only in a trusted project (release `rust-v0.0.71`; see the warning below) |
| `/etc/codex/config.toml`, `/etc/codex/requirements.toml` | System / managed | Codex's system and managed layers, **unchanged paths** |

Open Interpreter resolves its home from `INTERPRETER_HOME`, defaulting to `~/.openinterpreter`. It **deliberately ignores `CODEX_HOME`**, so it does not share Codex's user config (`utils/home-dir/src/lib.rs:9-13`, listed in FORK_DELTA). Layer precedence follows upstream Codex, top wins: managed / MDM, then CLI flags, then project, then user profile, then user, then cloud-managed, then system (`codex-rs/config/src/loader/README.md`). [official] [github]

> **Release vs `main` differ on the project folder.** In release `rust-v0.0.71` the project config folder is `.openinterpreter` (`loader/mod.rs:1123-1124`, `:1676`). On `main` at `60fe0c1` (unreleased) the loader joins `.codex` literally (`loader/mod.rs:1217`, `:1964`), and the loader is not listed in FORK_DELTA. If that ships, Open Interpreter will load the same `.codex/config.toml` and `.codex/hooks.json` as Codex. ❓ Which one the next release ships.

## Instruction File

Repository `AGENTS.md` (Codex convention), per the README's "Portable by default" section. The README links a `docs/portability.md`, but that file is not in the repo (404 on 2026-12-15). [official]

## Hooks

**Open Interpreter inherits Codex's hook engine unchanged.** On `main`, `FORK_DELTA.md` must list every upstream path the fork changes (base `6837a0f9`), and it does not list `codex-rs/hooks`. `FORK_DELTA.md` did not exist at tag `rust-v0.0.71`, so for the release this is inferred from the source read below. `codex-rs/core` links `codex-hooks` (`core/Cargo.toml:59`). The `hooks` feature flag defaults to **on**. The docs show inline `[[hooks.PreToolUse]]` and "`hooks.json` next to the active config layer". Use the [Codex page](../codex/) and [hook-engineering §2–§4](../../hook-engineering/) for the full contract. The rows below are re-checked against Open Interpreter source at `rust-v0.0.71` (`b0bcbe2`).

### Supported Events

From the generated schemas at `rust-v0.0.71`: `SessionStart`, `SessionEnd`, `UserPromptSubmit`, `PreToolUse`, `PermissionRequest`, `PostToolUse`, `PreCompact`, `PostCompact`, `SubagentStart`, `SubagentStop`, `Stop`, `Interrupt`.

| Event | When | Can Block? | How |
|-------|------|-----------|-----|
| `PreToolUse` | Before a tool call | ✅ | Nested `permissionDecision:"deny"` with a non-empty reason, legacy `decision:"block"`, or exit `2` with non-empty stderr |
| `PermissionRequest` | When approval would be asked | ✅ | `hookSpecificOutput.decision` (allow/deny) |
| `PostToolUse` | After a tool call | ✅ (feedback) | `decision:"block"` + `reason` |
| `UserPromptSubmit` / `Stop` | Prompt / stop | ✅ | Codex semantics ❓ not re-read here |

### Hook Input (stdin JSON)

Same as Codex: `hook_event_name`, `session_id`, `cwd`, `tool_name`, `tool_input`, and so on. Schemas: `codex-rs/hooks/schema/generated/pre-tool-use.command.input.schema.json`.

### Deny (exact shape)

Family: **nested `hookSpecificOutput.permissionDecision`** (legacy flat `decision:"block"` + `reason` is also accepted).

```json
{ "hookSpecificOutput": { "hookEventName": "PreToolUse", "permissionDecision": "deny", "permissionDecisionReason": "Reason shown to the model" } }
```

`permissionDecisionReason` must be non-empty, or the output is invalid and the call runs (`output_parser.rs:441-480`). The output wire types use `deny_unknown_fields` (`hooks/src/schema.rs:129-131`, `:243-244` at the tag), so any unknown key, a flat `permissionDecision` included, makes the JSON invalid. The hook is then marked failed and the call **runs**.

### "No opinion" output

Print nothing (exit 0). Don't print a bare `permissionDecision:"allow"` (rejected as unsupported unless it carries `updatedInput`), `"ask"` (unsupported), or legacy `decision:"approve"` (unsupported). All three mark the hook failed (`output_parser.rs:441-500`). ❓ Whether `{}` is accepted: not tested.

### Exit codes and failure modes

| Case | What happens (blocks / runs / errors) |
|------|---------------------------------------|
| exit `0` | Stdout parsed. Empty stdout = no opinion. Stdout that looks like JSON but does not parse marks the hook failed (`pre_tool_use.rs:214-260`) |
| exit `2` | **Blocks only if stderr is non-empty.** With empty stderr the hook is failed and the call runs (`pre_tool_use.rs:261-277`) |
| other non-zero exit | Hook failed, **call runs** (`pre_tool_use.rs:278-284`) |
| crash / missing binary / no status code | Hook failed, **runs** (`pre_tool_use.rs:285-291`) |
| timeout (default **600 s**, field `timeout`, **seconds**) | Hook failed, **runs** (`discovery.rs:762` at the tag; docs example uses `timeout = 30`) |
| invalid JSON on stdout | Hook failed, **runs** |
| native fail-closed switch | **None in `rust-v0.0.71`.** On `main` (`60fe0c1`, unreleased) the inherited engine has **`onFailure: "block"`**: a failed hook becomes a block, allowed only on synchronous hooks that can block (`events/common.rs:75-90`, `discovery.rs:656-671`, `pre_tool_use.rs:319`) |

### Trust and loading

- **Config paths:** each config layer can carry `[hooks]` in its `config.toml` **or** a `hooks.json` in the same folder. Using both logs a warning (`discovery.rs:146-160`, `:343` at the tag). User: `~/.openinterpreter/`. Project: `.openinterpreter/` in `rust-v0.0.71`. System/managed: `/etc/codex/` (`loader/mod.rs:75`).
- **Trust gate:** Codex's hash trust. A non-managed hook runs only if its current hash equals the stored `trusted_hash` (`discovery.rs:677-679`, `:798-819` at the tag). The project layer also needs project trust.
- **Other agents' hook files:**
  - **System/managed:** a machine with Codex system hooks in `/etc/codex/` gets them in Open Interpreter as well.
  - **Project:** on `main` (if released), `.codex/hooks.json` fires in both Codex and Open Interpreter. Release 0.0.71 uses `.openinterpreter/` instead.
  - **User:** `~/.codex` is never read (`CODEX_HOME` ignored).
  - ❓ Whether any `/harness` mode (for example `claude-code`) reads Claude's `.claude/settings.json`.
- **Shell tool name:** `Bash` under the inherited Codex contract (official Codex docs; Open Interpreter test fixtures use `^Bash$`, `discovery.rs:1752` on `main`). ❓ Per `/harness` mode: `claude-code`, `zcode`, `kimi-code` and others emulate other agents' tool surfaces, so the `tool_name` a hook sees may differ by harness. Not verified.

### Example Config

```toml
# ~/.openinterpreter/config.toml
[features]
hooks = true   # default on

[[hooks.PreToolUse]]
matcher = "Bash"

[[hooks.PreToolUse.hooks]]
type = "command"
command = "python3 ~/.openinterpreter/hooks/pre_tool_use.py"
timeout = 30
statusMessage = "Checking command"
```

## Built-in Tools

Inherited from Codex (shell/`exec_command`, `apply_patch`, and others). The active `/harness` (`native`, `claude-code`, `claude-code-bare`, `zcode`, `kimi-code`, `kimi-cli`, `qwen-code`, `deepseek-tui`, `swe-agent`, `minimal`) changes the tool surface shown to the model. ❓ Exact per-harness tool names are not documented on the pages fetched.

## MCP Support

Config location: `[mcp_servers.<name>]` in `config.toml`.

```toml
[mcp_servers.docs]
command = "npx"
args = ["-y", "@acme/docs-mcp"]
env = { ACME_TOKEN = "env:ACME_TOKEN" }
default_tools_approval_mode = "prompt"
```

Other keys: `startup_timeout_sec`, `tool_timeout_sec`, `required`, `enabled_tools`, `disabled_tools`, and per-tool `approval_mode`. HTTP servers use `url`, `bearer_token_env_var`, `http_headers` and `env_http_headers`. [official]

## Tool Substitution

- **Server trust:** project-layer config (including `mcp_servers`) loads only in a trusted project. [official]
- **Native tool disablement:** ❓ not documented on the Open Interpreter pages fetched. `/harness minimal` reduces the tool surface.
- **MCP tool naming + permissioning:** `default_tools_approval_mode` per server, `approval_mode` per tool, and `enabled_tools`/`disabled_tools`. ❓ Tool-name format in hook payloads (Codex uses `mcp__<server>__<tool>`).
- **Headless behaviour:** ❓ Not documented here. Codex's sandbox and approval rules presumably carry over (see the docs' Sandbox & approvals page).

## Skills / Commands

- Skills location: `.agents/skills` (project) and `~/.agents/skills` (user). Legacy product-specific skill folders are still read. [official]
- Format: `SKILL.md` (Codex/Agent Skills format).

## Agent / Subagent Configuration

Inherited from Codex (`SubagentStart`/`SubagentStop` hook events exist). ❓ Open Interpreter-specific agent role files are not documented on the pages fetched.

## Notes

- The hook contract is Codex's. A hook written for Codex works if you install it under `~/.openinterpreter/`, but it fails open the same ways: exit 2 needs stderr, and `ask` makes the call run.
- The docs and the source on `main` disagree on the project folder (`.openinterpreter` vs `.codex`). Pin to a release and re-check on upgrade.
- `INTERPRETER_HOME` isolation means a Codex user install and an Open Interpreter install do not share user hooks, trust records or MCP servers.

## Sources (Official)

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Repo metadata (created, stars, license) | https://api.github.com/repos/openinterpreter/openinterpreter | 2026-12-15 | [github] |
| Releases (`rust-v0.0.71`) | https://github.com/openinterpreter/openinterpreter/releases | 2026-12-15 | [github] |
| README (install, harness list, AGENTS.md, skills) | https://github.com/openinterpreter/openinterpreter/blob/60fe0c1/README.md | 2026-12-15 | [official] |
| Fork delta (hooks crate unchanged) | https://github.com/openinterpreter/openinterpreter/blob/60fe0c1/FORK_DELTA.md | 2026-12-15 | [github] |
| Config docs | https://www.openinterpreter.com/docs/terminal/config | 2026-12-15 | [official] |
| Config reference (hooks flag, inline hooks, MCP keys) | https://www.openinterpreter.com/docs/terminal/config-reference | 2026-12-15 | [official] |
| Home dir (`INTERPRETER_HOME`, ignores `CODEX_HOME`) | https://github.com/openinterpreter/openinterpreter/blob/60fe0c1/codex-rs/utils/home-dir/src/lib.rs | 2026-12-15 | [github] |
| Core links `codex-hooks` | https://github.com/openinterpreter/openinterpreter/blob/60fe0c1/codex-rs/core/Cargo.toml | 2026-12-15 | [github] |
| Loader at release (`.openinterpreter` project folder, `/etc/codex`) | https://github.com/openinterpreter/openinterpreter/blob/rust-v0.0.71/codex-rs/config/src/loader/mod.rs | 2026-12-15 | [github] |
| Loader on main (`.codex` project folder) | https://github.com/openinterpreter/openinterpreter/blob/60fe0c1/codex-rs/config/src/loader/mod.rs | 2026-12-15 | [github] |
| Layer precedence | https://github.com/openinterpreter/openinterpreter/blob/60fe0c1/codex-rs/config/src/loader/README.md | 2026-12-15 | [github] |
| Hook discovery, timeout, trust (release) | https://github.com/openinterpreter/openinterpreter/blob/rust-v0.0.71/codex-rs/hooks/src/engine/discovery.rs | 2026-12-15 | [github] |
| PreToolUse exit handling (release) | https://github.com/openinterpreter/openinterpreter/blob/rust-v0.0.71/codex-rs/hooks/src/events/pre_tool_use.rs | 2026-12-15 | [github] |
| Output parser, unsupported decisions (release) | https://github.com/openinterpreter/openinterpreter/blob/rust-v0.0.71/codex-rs/hooks/src/engine/output_parser.rs | 2026-12-15 | [github] |
| `onFailure: "block"` (main) | https://github.com/openinterpreter/openinterpreter/blob/60fe0c1/codex-rs/hooks/src/events/common.rs | 2026-12-15 | [github] |
| Hook event schemas (release) | https://github.com/openinterpreter/openinterpreter/tree/rust-v0.0.71/codex-rs/hooks/schema/generated | 2026-12-15 | [github] |
| Live probe | none; facts are from docs and source at `rust-v0.0.71` / `60fe0c1` | — | — |

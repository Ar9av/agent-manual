# Configuration File Locations

Quick reference for where each agentic tool stores its configuration.

## Global (User-Level) Config

| Tool | Path |
|------|------|
| Claude Code | `~/.claude/settings.json` |
| Codex CLI | `~/.codex/config.toml` |
| Gemini CLI | `~/.gemini/settings.json` |
| Hermes | `~/.hermes/config.yaml` |
| Kiro | `~/.kiro/config.yaml` (❓ listed elsewhere here as `config.json`; not settled) |
| Pi Agent | `~/.pi/agent/settings.json` |
| Devin CLI | `~/.config/devin/config.json` |
| OpenCode | `~/.config/opencode/opencode.json` |
| Factory Droid | `~/.factory/settings.json` |
| Kimi Code | `~/.kimi-code/config.toml` (+ `tui.toml`, `mcp.json`; `KIMI_CODE_HOME` relocates it) |
| Cursor | `~/.cursor/settings.json` (hooks are in `~/.cursor/hooks.json`, not here) |
| Trae | IDE Settings UI |
| OpenClaw | `~/.openclaw/openclaw.json` |
| GitHub Copilot | `~/.copilot/settings.json` (CLI; `config.json` there is app state only; `COPILOT_HOME` relocates it) |
| Aider | `~/.aider.conf.yml` |
| Google Antigravity | `~/.config/antigravity/config.toml` |
| Amazon Q Developer CLI | `~/.aws/amazonq/cli-agents/` (per-agent JSON) |
| Amp | `~/.config/amp/settings.json` |
| Goose | `~/.config/goose/config.yaml` (Windows: `%APPDATA%\Block\goose\config\config.yaml`) |
| OpenHands | `~/.openhands/agent_settings.json` |
| Crush | `~/.config/crush/crush.json` |
| Continue CLI | `~/.continue/config.yaml` |
| Auggie CLI | `~/.augment/settings.json` (system-wide: `/etc/augment/settings.json`) |
| Qwen Code | `~/.qwen/settings.json` |
| Warp | Desktop app: GUI Settings (❓ no documented global file); `warp` CLI: `~/.warp_cli/settings.toml` (macOS), `~/.config/warp-terminal/cli/settings.toml` (Linux) |
| Cline | `~/.cline/data/settings/global-settings.json` |
| Kilo Code | `~/.config/kilo/kilo.json[c]` |
| Junie | `~/.junie/config.json` |
| Grok Build | `~/.grok/config.toml` |
| Muse Code | `~/.config/muse/settings.json` |
| DeepSeek Harness | ❓ no single global file (Cordis profile/bundle/patch composition) |
| jcode | `~/.jcode/config.toml` |
| Paseo | `~/.paseo/config.json` (daemon; `PASEO_HOME` relocates it) |
| QM | `qm.config.jsonc` (self-hosted deployment, not per-user) |
| Codewhale | `~/.codewhale/config.toml` (+ `~/.codewhale/secrets/secrets.json`) |
| Reasonix | `~/.reasonix/config.toml` (+ `~/.reasonix/.env` for credentials, `~/.reasonix/settings.json` for hooks); `REASONIX_HOME` relocates it |
| oh-my-pi | `~/.omp/agent/config.yml` (+ `~/.omp/agent/models.yml` for providers) |
| MiMo Code | `~/.config/mimocode/` (plugins installed as npm modules into this root) |
| Prime Agent | `~/.prime/agent/settings.json` (`PRIME_AGENT_CODING_AGENT_DIR` relocates it) |
| Tau | `~/.tau/catalog.toml` (custom provider/model catalog) |
| Mistral Vibe | `~/.vibe/config.toml` (hooks in `~/.vibe/hooks.toml`; `VIBE_HOME` relocates it) |
| CodeBuddy Code | `~/.codebuddy/settings.json` |
| Letta Code | `~/.letta/settings.json` |
| Qoder CLI | `~/.qoder/settings.json` (`QODER_CONFIG_DIR` relocates it) |
| ZCode | `~/.zcode/cli/config.json` |
| Freehand | `~/.freehand/config.json` (`FREEHAND_HOME` relocates it) |
| Zed Agent | `~/.config/zed/settings.json` |
| Azure SRE Agent | _cloud service_ — portal (**Build + setup → Extensions → Hooks**) or REST API v2 (no local file) |

## Project-Level Config

| Tool | Path |
|------|------|
| Claude Code | `.claude/settings.json` |
| Codex CLI | `.codex/config.toml` |
| Gemini CLI | `.gemini/settings.json` |
| Hermes | — (source reads only `~/.hermes/config.yaml` plus a managed scope; `HERMES.md` for project instructions) |
| Kiro | `.kiro/config.yaml` (❓ as above), plus `.kiro/settings/mcp.json`, `.kiro/hooks/`, `.kiro/agents/` |
| Pi Agent | `.pi/settings.json` |
| Devin CLI | `config.json` + `hooks.v1.json` |
| OpenCode | `opencode.json` |
| Factory Droid | `.factory/settings.json` |
| Kimi Code | `.kimi-code/local.toml` (trusted workspaces only; cannot carry hooks) + `.kimi-code/mcp.json` |
| Cursor | `.cursor/` directory |
| Trae | `.trae/rules/project_rules.md` |
| OpenClaw | `openclaw.json` |
| Aider | `.aider.conf.yml` |
| Google Antigravity | `.agents/hooks.json` |
| Amazon Q Developer CLI | `.amazonq/cli-agents/` (per-agent JSON) |
| Amp | `.amp/settings.json` |
| Goose | ❓ no documented separate project file — `.goosehints` provides project instructions |
| OpenHands | `.openhands/hooks.json` (also `.openhands/settings.json`) |
| Crush | `crush.json` / `.crush.json` |
| Continue CLI | `.continue/config.yaml` (or `--config` override) |
| Auggie CLI | `.augment/settings.json` (+ git-ignored `.augment/settings.local.json`) |
| Qwen Code | `.qwen/settings.json` |
| Warp | `.warp/.mcp.json` (MCP only; rules via `WARP.md`/`AGENTS.md`) |
| Cline | `.clinerules/` |
| Kilo Code | `./kilo.json[c]` or `./.kilo/` |
| Junie | `.junie/config.json` (trusted projects only) |
| Grok Build | `.grok/config.toml` (limited scope: MCP/plugins/permissions) |
| Muse Code | `.muse/hooks.json` (project-scoped hook definitions) |
| DeepSeek Harness | `<profile>/cordis.patch.yml` |
| jcode | `.jcode/mcp.json` (MCP only; ❓ no separate project settings file confirmed) |
| QM | `deploy/layers/<org>/` (org customization layer) |
| Codewhale | `.codewhale/hooks.toml` (hooks); `AGENTS.md` (`codewhale init` scaffolds it) |
| Reasonix | `./reasonix.toml` (overrides global) + `<workspace>/.reasonix/settings.json` (hooks, loaded **before** global) |
| oh-my-pi | `.omp/hooks/pre/*.ts` (hook/extension factories); inherits `.claude`, `.cursor`, `.windsurf`, `.gemini`, `.codex`, `.cline`, `.github/copilot`, `.vscode` on first run |
| MiMo Code | `.mimocode/skills/<name>/SKILL.md` (+ `checkpoint.md` session state) |
| Prime Agent | `AGENTS.md` / `CLAUDE.md` (disable discovery with `-nc`) |
| Tau | `.tau/` and `.agents/` resources (+ `AGENTS.md`) |
| Mistral Vibe | `.vibe/config.toml`, `.vibe/hooks.toml` (trusted folders only) |
| CodeBuddy Code | `.codebuddy/settings.json` (+ git-ignored `.codebuddy/settings.local.json`) |
| Letta Code | `.letta/settings.json` (+ `.letta/settings.local.json`) |
| Qoder CLI | `.qoder/settings.json` (+ `.qoder/settings.local.json`; trusted folders only) |
| ZCode | `zcode.json` or `.zcode/config.json` |
| Freehand | none by design |
| Zed Agent | `.zed/settings.json` (no `agent` key, so no tool permissions) |

## MCP Config Locations

| Tool | Path |
|------|------|
| Claude Code | `.mcp.json` (project root) / `~/.claude.json` (user and local scope) |
| Codex CLI | `~/.codex/config.toml` / `.codex/config.toml` (trusted projects) → `[mcp_servers.<id>]` |
| Cursor | `.cursor/mcp.json` or `~/.cursor/mcp.json` |
| Gemini CLI | `settings.json` (`mcpServers` key) |
| Kiro | `.kiro/settings/mcp.json` / `~/.kiro/settings/mcp.json` (`mcpServers` key) |
| Devin CLI | `.devin/mcp_config.json` (project), `.devin/mcp_config.local.json` (local), `~/.config/devin/mcp_config.json` (user) |
| OpenCode | `opencode.json` (`mcp.servers` key in V2; V1 puts server names directly under `mcp`) |
| Factory Droid | `~/.factory/mcp.json` / `.factory/mcp.json` (`mcpServers` key; not `settings.json`) |
| Trae | `.trae/mcp.json` |
| GitHub Copilot | `.mcp.json` or `.github/mcp.json` (project) / `~/.copilot/mcp-config.json` (user, CLI) |
| Kimi Code | `.kimi-code/mcp.json` or root `.mcp.json` (project) / `~/.kimi-code/mcp.json` (user); `config.toml` `[mcp]` holds only defaults |
| Google Antigravity | `~/.gemini/config/mcp_config.json` or `~/.gemini/antigravity-cli/mcp_config.json` |
| Amazon Q Developer CLI | Per-agent `mcpServers` field, or legacy `~/.aws/amazonq/mcp.json` / `.amazonq/mcp.json` |
| Amp | `settings.json` (`amp.mcpServers` key) |
| Goose | `config.yaml` (`extensions:` key) |
| OpenHands | `~/.openhands/mcp.json` |
| Crush | `crush.json` (`mcp` key) |
| Continue CLI | `.continue/mcpServers/*.yaml` or `*.json` |
| Auggie CLI | `settings.json` (`mcpServers` key), or `--mcp-config` |
| Qwen Code | `settings.json` (`mcpServers` key) |
| Warp | `.warp/.mcp.json` (project) or `~/.warp/.mcp.json` (global); `warp` CLI: `~/.warp_cli/.mcp.json` (macOS), `~/.config/warp-terminal/cli/.mcp.json` (Linux), global only |
| Cline | `~/.cline/data/settings/cline_mcp_settings.json` (CLI and extension; `CLINE_MCP_SETTINGS_PATH` overrides) |
| Kilo Code | `kilo.jsonc` (`mcp` key) |
| Junie | `.junie/mcp/mcp.json` (project) / `~/.junie/mcp/mcp.json` (user) |
| Grok Build | `~/.grok/config.toml` / `.grok/config.toml` (`[mcp_servers.*]`) |
| Muse Code | `~/.config/muse/settings.json` → `mcp_servers` (user), `.mcp.json` (project) |
| DeepSeek Harness | `cordis.yml` via `@deepseek-ai/dsh-mcp-client` plugin |
| jcode | `~/.jcode/mcp.json` (global) / `.jcode/mcp.json` (project) |
| Paseo | `~/.paseo/config.json` → `daemon.mcp` (server) / `agents.providers.*.mcpServers` (injected into launched agents) |
| QM | Admin-registered via REST API (org-wide, not a file) |
| Others | See the matrix in [`mcp-support.md`](mcp-support.md) |

## Skills Directories

These paths are sourced directly from installer scripts and verified directories for skill file locations.

| Tool | Global Skills Path | Project Skills Path |
|------|-------------------|---------------------|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Claude Desktop / claude.ai app | _upload-only_ (Settings → Capabilities → Skills) | _upload-only_ — no filesystem discovery |
| Codex CLI | `~/.agents/skills/` | `.agents/skills/` |
| **Google Antigravity** | `~/.gemini/skills/` or `~/.gemini/antigravity-cli/skills/` | `.agents/skills/` |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` |
| GitHub Copilot | `~/.copilot/skills/` | `.copilot/skills/` |
| OpenClaw | `~/.openclaw/skills/` or `~/.agents/skills/` | `<workspace>/skills/` or `<workspace>/.agents/skills/` |
| Factory Droid | `~/.factory/skills/` | `.factory/skills/` |
| Trae | `~/.trae/skills/` | `.trae/skills/` |
| Trae CN | `~/.trae-cn/skills/` | `.trae-cn/skills/` |
| Hermes | `~/.hermes/skills/` | `.hermes/skills/` |
| Kiro | `~/.kiro/skills/` | `.kiro/skills/` |
| Pi Agent | `~/.pi/agent/skills/` | `.pi/agent/skills/` |
| Kimi Code | `~/.kimi-code/skills/` | `.kimi-code/skills/` |
| Devin CLI | `~/.config/devin/skills/` | `.devin/skills/` |
| Aider | `~/.aider/` | `.aider/` (non-standard, no skills convention) |
| Gemini CLI | `~/.gemini/skills/` | `.gemini/skills/` |
| Amp | `~/.agents/skills/` | `.agents/skills/` |
| Crush | `~/.config/crush/skills/` (also reads `.claude/skills/` for compat) | `.crush/skills/` |
| Warp | `~/.agents/skills/` | `.agents/skills/` |
| OpenHands | ❓ not documented (global) | see [`tools/openhands/`](../tools/openhands/) (`.openhands/microagents/` is deprecated) |
| Cline | `~/.cline/skills/` | project-level skill directories |
| Kilo Code | `~/.kilo/skills/<name>/` | `.kilo/skills/<name>/` |
| Junie | `~/.junie/skills/<name>/SKILL.md` | `.junie/skills/<name>/SKILL.md` (takes precedence) |
| Grok Build | `~/.grok/skills/` | `./.grok/skills/` (walked up to repo root) |
| Muse Code | `$XDG_CONFIG_HOME/muse/skills` / `~/.agents/skills` | `<repo>/.agents/skills/<id>/SKILL.md` (also scans `.codex/skills`/`.claude/skills`) |
| DeepSeek Harness | ❓ user/bundled roots not fully confirmed | `.dsh/skills/` and `.agents/skills/` |
| jcode | `~/.jcode/skills/` | ❓ not confirmed |
| Paseo | installed onto the host's agents via `npx skills add getpaseo/paseo` | n/a — skills live in the underlying agent's own skills dir |
| QM | n/a (self-hosted, org-scoped) | `sandbox/skills/<id>/SKILL.md` (deployed) |

**Key finding:** Antigravity and Codex both use `.agents/skills/` — they share the same skill registration convention.

**Key finding:** Hermes uses the same skill format as OpenClaw (`skill-claw.md`) — they have essentially identical skill architectures.

**Key finding:** Kimi Code uses the same skill format as Claude Code (`skill.md`).

**Key finding:** The Claude **Desktop / claude.ai app** shares the `SKILL.md` format with Claude Code but has **no filesystem auto-discovery** — skills are added manually by uploading a `.zip` (with `SKILL.md` at the zip root) via Settings → Capabilities → Skills, and require the Code-execution sandbox to be enabled. A skill sitting in `~/.claude/skills/` is visible to Claude Code but *not* to the app.

## Hook / Extension Directories

| Tool | Path | Type |
|------|------|------|
| Claude Code | `.claude/commands/` | Skills (Markdown) |
| Claude Code | `hooks` key in `~/.claude/settings.json`, `.claude/settings.json`, `.claude/settings.local.json` | JSON hooks config |
| Codex CLI | `~/.codex/hooks.json` or `[hooks]` in `~/.codex/config.toml`; `.codex/hooks.json` (trusted project) | JSON/TOML hooks config; each hook must be trusted by hash |
| OpenCode | `.opencode/plugins/` (project) or `~/.config/opencode/plugins/` (global) | JS/TS plugins (V1 and V2); block by throwing |
| Kiro | `.kiro/agents/` | Agent JSON |
| Pi Agent | `~/.pi/agent/hook/` (global) or `./.pi/hook/` (project) | Shell hooks |
| Factory Droid | `.factory/plugins/` | Plugins |
| Factory Droid | `.factory/droids/` | Custom droids |
| Factory Droid | `~/.factory/hooks.json` or `~/.factory/settings.json`; `.factory/hooks.json` or `.factory/settings.json` | JSON hooks config |
| Kimi Code | `[[hooks]]` in `~/.kimi-code/config.toml` only | TOML hooks config; no project hook file |
| Cursor | `.cursor/rules/` | MDC rule files (not hooks) |
| Cursor | `~/.cursor/hooks.json` (global) or `.cursor/hooks.json` (project) | JSON hooks config (`"version": 1`); also loads hooks from `.claude/settings*.json` and `~/.claude/settings.json` |
| GitHub Copilot | `~/.copilot/hooks/*.json` (user) or `.github/hooks/*.json` (project) | JSON hooks config; the CLI also reads repo `.claude/settings*.json` |
| Google Antigravity | `~/.gemini/config/hooks.json` (global) or `.agents/hooks.json` (project) | JSON hooks config (not `settings.json`) |
| OpenClaw | `~/.openclaw/hooks/` or `<workspace>/hooks/` | One directory per hook: `HOOK.md` + `handler.ts` |
| Google Antigravity | `.agents/rules/` and `.agents/workflows/` | Declarative Rules/Workflows |
| Amp | `.amp/plugins/*.ts` (project) or `~/.config/amp/plugins/*.ts` (global) | TypeScript Plugin API |
| Goose | `~/.agents/plugins/<name>/` (global) or `<project>/.agents/plugins/<name>/` (project); hook config at `<plugin>/hooks/hooks.json` | Plugin scripts (Open Plugins spec) — confirmed by live test 2026-07-23 |
| OpenHands | `.openhands/hooks.json` | JSON hooks config |
| Cline | `~/Documents/Cline/Hooks/<HookName>` (global) or `.clinerules/hooks/<HookName>` (project) | Named hook scripts; docs say Unix-only |
| Kilo Code | `.kilo/plugin/` (project) or `~/.config/kilo/plugin/` (global) | JS/TS plugin modules |
| Junie | Hooks configured under `"hooks"` key in `~/.junie/config.json` (user-scope only) | JSON config, not script directory |
| Grok Build | `~/.grok/hooks/` (global) or `.grok/hooks/` (project) | JSON hook definitions |
| Muse Code | `.muse/hooks.json` (project) or `settings.json` → `hooks` (user) | JSON config, 17 events |
| DeepSeek Harness | `packages/experimental/` (bridge plugins: `hooks-claude-code`, `hooks-codex`) | Cordis TypeScript plugins |
| jcode | Configured under `[hooks]` in `~/.jcode/config.toml` | External commands via env vars + JSON |
| Paseo | TypeScript plugins installed with `paseo plugin add/install` (per daemon) | `server.addHook()`; 23 documented agent-lifecycle hooks |

## Git-Ignored / Personal Override Files

Files meant for personal settings that shouldn't be committed:

| Tool | File |
|------|------|
| Claude Code | `.claude/settings.local.json` |
| Devin CLI | `config.local.json` (any file with `.local.`) |
| Codex CLI | `~/.codex/` (user-level) |
| Auggie CLI | `.augment/settings.local.json` |

## Sources

| Tool | Config docs URL | Fetched | Label |
|------|----------------|---------|-------|
| Claude Code | https://docs.anthropic.com/en/docs/claude-code/settings | 2026-06-26 | [official] |
| Codex CLI | https://developers.openai.com/codex/configuration | 2026-06-26 | [official] |
| Gemini CLI | https://geminicli.com/docs/configuration | 2026-06-26 | [official] |
| Kiro | https://kiro.dev/docs/configuration | 2026-06-26 | [official] |
| Kimi Code | https://moonshotai.github.io/kimi-code/configuration | 2026-06-26 | [official mirror] |
| Factory Droid | https://docs.factory.ai/configuration | 2026-06-26 | [official] |
| Hermes | https://hermes-agent.nousresearch.com/docs/configuration | 2026-06-26 | [official] |
| Cursor | https://cursor.com/docs/rules | 2026-06-26 | [official] |
| Pi Agent | https://github.com/earendil-works/pi | 2026-06-26 | [github] |
| Trae / Trae CN | https://docs.trae.ai/ide/ide-settings-overview | 2026-06-26 | [official] |
| OpenCode | https://opencode.ai/docs/config/ | 2026-06-26 | [official] |
| GitHub Copilot | https://code.visualstudio.com/docs/copilot/overview | 2026-06-26 | [official] |
| Devin CLI | https://docs.devin.ai/ | 2026-06-26 | [official] |
| Aider | https://aider.chat/docs/config.html | 2026-06-26 | [official] |
| Amazon Q Developer CLI | https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/command-line-installing.html | 2026-07-23 | [official] |
| Amp | https://ampcode.com/manual | 2026-07-23 | [official] |
| Goose | https://goose-docs.ai/ | 2026-07-23 | [official] |
| OpenHands | https://docs.openhands.dev/ | 2026-07-23 | [official] |
| Crush | https://github.com/charmbracelet/crush | 2026-07-23 | [github] |
| Continue CLI | https://docs.continue.dev/cli/quickstart | 2026-07-23 | [official] |
| Auggie CLI | https://docs.augmentcode.com/cli/overview | 2026-07-23 | [official] |
| Qwen Code | https://qwenlm.github.io/qwen-code-docs/en/users/overview | 2026-07-23 | [official] |
| Warp | https://docs.warp.dev/agent-platform/ | 2026-07-23 | [official] |
| Cline | https://docs.cline.bot | 2026-08-15 | [official] |
| Kilo Code | https://kilo.ai/docs | 2026-08-15 | [official] |
| Junie | https://junie.jetbrains.com/docs/ | 2026-08-15 | [official] |
| Grok Build | https://docs.x.ai/build/overview | 2026-08-15 | [official] |
| Muse Code | https://dev.meta.ai/docs/muse-code/configuration.md | 2026-08-15 | [official] |
| DeepSeek Harness | https://github.com/deepseek-ai/deepseek-harness | 2026-08-15 | [github] |
| jcode | https://jcode.sh/docs | 2026-08-15 | [official] |
| Paseo | https://paseo.sh/docs/configuration | 2026-09-10 | [official] |
| QM | https://github.com/yc-software/qm | 2026-08-15 | [github] |
| Azure SRE Agent | https://learn.microsoft.com/en-us/azure/sre-agent/agent-hooks | 2026-09-12 | [official] |
| Claude Code (MCP: `.mcp.json` / `~/.claude.json`) | https://code.claude.com/docs/en/mcp | 2026-12-15 | [official] |
| Claude Code (hooks) | https://code.claude.com/docs/en/hooks | 2026-12-15 | [official] |
| Codex CLI (MCP: `[mcp_servers.<id>]`) | https://learn.chatgpt.com/docs/extend/mcp | 2026-12-15 | [official] |
| Codex CLI (hooks files, trust) | https://learn.chatgpt.com/docs/hooks | 2026-12-15 | [official] |
| Kimi Code (`config.toml`, `local.toml`, `mcp.json`) | https://www.kimi.com/code/docs/en/kimi-code-cli/configuration/config-files.html | 2026-12-15 | [official] |
| Kimi Code (hooks user-level only) | https://www.kimi.com/code/docs/en/kimi-code-cli/customization/hooks.html | 2026-12-15 | [official] |
| Factory Droid (MCP `mcp.json`) | https://docs.factory.com/cli/configuration/mcp | 2026-12-15 | [official] |
| Factory Droid (hooks files) | https://docs.factory.com/harness/hooks | 2026-12-15 | [official] |
| OpenCode (V2 `mcp.servers`, V1 direct children) | https://opencode.ai/docs/mcp-servers/ · https://opencode.ai/v1/docs/mcp-servers/ | 2026-12-15 | [official] |
| GitHub Copilot CLI (`~/.copilot/settings.json`, `mcp-config.json`, project `.mcp.json`/`.github/mcp.json`) | https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference | 2026-12-15 | [official] |
| GitHub Copilot (hooks files) | https://docs.github.com/en/copilot/reference/hooks-reference | 2026-12-15 | [official] |
| Cursor (hooks files, Claude hook loading) | https://docs.grok.com/build/agents-window/hooks · https://docs.grok.com/build/agents-window/reference/third-party-hooks | 2026-12-15 | [official] |
| Google Antigravity (hooks in `hooks.json`) | https://antigravity.google/docs/hooks/ | 2026-12-15 | [official] |

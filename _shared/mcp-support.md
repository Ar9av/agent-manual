# MCP (Model Context Protocol) Support

Which tools support MCP and how to configure it. This matrix answers "where does the config go" — for
"can I turn off the built-ins and replace them with MCP tools, and what does trust/headless require",
see `_shared/mcp-tool-substitution.md`.

## Support Matrix

| Tool | MCP Support | Config Location | Notes |
|------|-------------|----------------|-------|
| Claude Code | ✅ Full | `.mcp.json` (project root) / `~/.claude.json` (user and local scope) | First-class support |
| Codex CLI | ✅ Full | `~/.codex/config.toml` / `.codex/config.toml` (trusted projects) → `[mcp_servers.<id>]`, one table per server | Shared by the Codex CLI, IDE extension and desktop app |
| Gemini CLI | ✅ Full | `settings.json` → `mcpServers` | Extensions can contribute servers |
| Kiro | ✅ Full | `.kiro/settings/mcp.json` (workspace) / `~/.kiro/settings/mcp.json` (user) → `mcpServers` | Live-verified 2026-08-19 (`_shared/mcp-tool-substitution.md`); formerly Amazon Q Developer CLI, same product rebranded |
| Kimi Code | ✅ Full (live registration still unconfirmed — see `_shared/mcp-tool-substitution.md`) | `mcp.json` → `mcpServers`: `~/.kimi-code/mcp.json` (user), `.kimi-code/mcp.json` or project-root `.mcp.json` (project, once trusted) | Key and root `.mcp.json` confirmed in source 2026-12-22. `config.toml` `[mcp]` holds only global defaults (timeouts, deferred loading) |
| Factory Droid | ✅ Full | `~/.factory/mcp.json` (user) / `.factory/mcp.json` (project or ancestor folder) → `mcpServers` | Not `settings.json` |
| OpenCode | ✅ Full | `opencode.json` → `mcp.servers` (V2) | V1 put server names directly under `mcp` |
| Devin CLI | ✅ Full | `.devin/mcp_config.json` (project) / `.devin/mcp_config.local.json` (local) / `~/.config/devin/mcp_config.json` (user) → `mcpServers` | Older `config.json` entries migrate on startup |
| Cursor | ✅ Full | `.cursor/mcp.json` | Managed from the **Customize** page |
| Hermes | ✅ Full | `~/.hermes/config.yaml` → `mcp_servers` | |
| GitHub Copilot | ✅ Full | CLI: `.mcp.json` or `.github/mcp.json` (project) / `~/.copilot/mcp-config.json` (user) | Project definitions win on a name clash. ❓ VS Code Chat uses its own MCP config; not re-checked here |
| Pi Agent | ✅ Full (built-in extension) | `~/.pi/agent/mcp.json` (user) / `.pi/mcp.json` (project, after trust) → `mcpServers` | `pi mcp add`; stdio and streamable HTTP. Older versions had no first-party MCP and needed the community `pi-mcp-adapter` |
| OpenClaw | ✅ Full | `~/.openclaw/openclaw.json` → `mcp.servers` | |
| Trae | ✅ Full (v1.3.0+) | `.trae/mcp.json` | Added in v1.3.0 |
| Trae CN | ✅ Full (v1.3.0+) | `.trae/mcp.json` | Same as Trae |
| Google Antigravity | ✅ Full | `~/.gemini/config/mcp_config.json` | Shared with Gemini CLI, remote requires `serverUrl` |
| Aider | ❌ None | — | Not supported |
| Amazon Q Developer CLI | ✅ Full | Per-agent `mcpServers`, or legacy `~/.aws/amazonq/mcp.json` | Two config layers; opt-in legacy path via `useLegacyMcpJson` |
| Amp | ✅ Full | `settings.json` → `amp.mcpServers` | Also `amp mcp add/list/approve` CLI; local + remote |
| Goose | ✅ Full | `config.yaml` → `extensions:` | Called "extensions"; 70+ available |
| OpenHands | ✅ Full | `~/.openhands/mcp.json` | FastMCP-standard schema; also `mcp_config` param in SDK |
| Crush | ✅ Full | `crush.json` → `mcp` | stdio/http/sse; OAuth supported |
| Continue CLI | ✅ Full | `.continue/mcpServers/*.yaml` or `*.json` | stdio/sse/streamable-http |
| Auggie CLI | ✅ Full | `settings.json` → `mcpServers`, or `--mcp-config` | Also `--mcp` (acts as MCP server) and `--acp` mode |
| Qwen Code | ✅ Full | `settings.json` → `mcpServers` | stdio/HTTP/SSE, OAuth support |
| Warp | ✅ Full | `.warp/.mcp.json` (project) / `~/.warp/.mcp.json` (global) | Desktop app also reads Claude Code/Codex-style MCP config. The `warp` CLI reads only `~/.warp_cli/.mcp.json` (macOS) or `~/.config/warp-terminal/cli/.mcp.json` (Linux) |
| Cline | ✅ Full | `~/.cline/data/settings/cline_mcp_settings.json` (CLI, live-verified v3.0.55) / `cline_mcp_settings.json` (extension) | Docs elsewhere say `~/.cline/mcp.json` — that path is stale for the CLI |
| Kilo Code | ✅ Full | `kilo.jsonc` → `mcp` | Servers also installable from Kilo Marketplace |
| Junie | ✅ Full | `.junie/mcp/mcp.json` (project) / `~/.junie/mcp/mcp.json` (user) | MCP calls prompt unless allowlisted; the rule is all-or-nothing, with no per-tool allowlisting |
| Grok Build | ✅ Full | `~/.grok/config.toml` / `.grok/config.toml` → `[mcp_servers.*]` | Compat fallback: `.mcp.json`, `.cursor/mcp.json`, `~/.claude.json` |
| Muse Code | ✅ Full | `~/.config/muse/settings.json` → `mcp_servers` (user) / `.mcp.json` (project) | Transports: `stdio`, `streamable_http` (no `sse`). No server loads in an untrusted workspace |
| DeepSeek Harness | ✅ Full | `cordis.yml` via `@deepseek-ai/dsh-mcp-client` plugin | One plugin instance = one server; stdio + streamable-http |
| jcode | ✅ Full | `~/.jcode/mcp.json` (global) / `.jcode/mcp.json` (project) | Accepts both `mcpServers` and legacy `servers` key |
| Paseo | ✅ Both directions | `~/.paseo/config.json` → `daemon.mcp` (server); `agents.providers` / `agent.create` hook → `mcpServers` (injector) | Orchestrator: serves its own agent/workspace/terminal/schedule tool catalog to launched agents (`injectIntoAgents`, default off); narrow per provider with `paseoTools` |
| QM | ✅ Full (admin-gated) | Admin-registered via REST API, org-wide | Not per-user; auth modes `none`/`bearer`/`client-credentials`/`oauth-user`/`organization` |
| Codewhale | ✅ Full | `~/.codewhale/mcp.json` (own file, **not** `config.toml`; `codewhale mcp init` writes a template) | Live-confirmed. Rich schema: per-server `enabled_tools`/`disabled_tools`, `required`, and `connect`/`execute`/`read` timeouts. Full CLI: `list/init/connect/tools/add/login/logout/remove/enable/disable/validate/add-self`. Also runs as an MCP *server* (`codewhale mcp-server`, or `mcp add-self`) |
| Reasonix | ✅ Full | `~/.reasonix/config.toml` → `[[plugins]]` | `type` = `stdio` (default) / `http` / `sse`; `${VAR}` and `${VAR:-default}` expansion in `command`/`args`/`env`/`url`/`headers`; per-plugin startup/call/tool timeouts |
| oh-my-pi | ✅ Full | Native `.omp/mcp.json` / `~/.omp/agent/mcp.json`; project `.mcp.json` (live-confirmed loaded with no prompt) plus **inherited** declarations from `.claude`, `.cursor`, `.windsurf`, `.gemini`, `.codex`, `.cline`, `.github/copilot`, `.vscode` on first run | Tools exposed as `mcp__<server>_<tool>` with hyphens rewritten to underscores. Docs cover protocol transports, runtime lifecycle, and server/tool authoring; audit inherited servers before trusting a fresh clone |
| MiMo Code | ✅ Full | `~/.config/mimocode/mimocode.jsonc` → `mcp` key (**OpenCode schema**: `{type:"local", command:[...], enabled}`) | `mimo mcp add` is TUI-interactive only — no non-interactive flags, so scripted setup must write the file. `mcp list` reports its source as `opencode:~/.config/mimocode`, confirming the OpenCode lineage. OAuth per server: `mcp auth` / `mcp logout` / `mcp debug` |
| Prime Agent | ✅ Full | `prime-agent mcp <add\|list\|get\|remove>` — stdio form is `mcp add <name> [--cwd D] [--env C=S] -- <cmd> [args...]` (`--command` is rejected) | ⚠️ MCP tool use is expressed as Python inside the `ipython` REPL, so there is no distinct MCP tool-call event to gate |
| Tau | ❌ None | — | Live-confirmed: no `tau mcp` subcommand and no MCP surface in `--help` as of 0.4.2 |
| Mistral Vibe | ✅ Full | `~/.vibe/config.toml` / `.vibe/config.toml` (trusted) → `[[mcp_servers]]` | `stdio`/`http`/`streamable-http` |
| CodeBuddy Code | ✅ Full | `~/.codebuddy/.mcp.json` (user) / `.mcp.json` (project) → `mcpServers` | Project servers need approval on first connection |
| Qoder CLI | ✅ Full | `~/.qoder/settings.json` (user) / `.qoder/settings.local.json` (local) → `mcpServers`; `.mcp.json` (project) | `stdio`/`sse`/`http`/`ws` |
| Letta Code | ✅ via `/mcp` | ❓ config file not documented | — |
| ZCode | ✅ Full | `~/.zcode/cli/config.json` / `zcode.json` / `.zcode/config.json` → `mcp.servers` | Needs `features.mcp: true` |
| Freehand | ✅ through bash | `~/.freehand/config.json` → `mcp_servers` | Adds no tools: calls run as `freehand mcp call ...` |
| Zed Agent | ✅ Full | `~/.config/zed/settings.json` / `.zed/settings.json` (trusted) → `context_servers` | — |

## Standard MCP Config Format

Most tools use a compatible JSON format:

```json
{
  "mcpServers": {
    "server-name": {
      "command": "node",
      "args": ["./path/to/server.js"],
      "env": {
        "API_KEY": "..."
      }
    }
  }
}
```

### Variations by Tool

**Codex CLI (TOML):**
```toml
[mcp_servers.my-server]
command = "node"
args = ["./mcp/server.js"]
```

**OpenCode V2 (nested; V1 omitted the `servers` level):**
```json
{
  "mcp": {
    "servers": {
      "my-server": {
        "type": "local",
        "command": ["node", "./mcp/server.js"]
      }
    }
  }
}
```

**Google Antigravity (remote HTTP):**
```json
{
  "mcpServers": {
    "my-remote-server": {
      "serverUrl": "https://mcp.example.com",
      "headers": {
        "Authorization": "Bearer ..."
      }
    }
  }
}
```
Remote connections strictly require `serverUrl` (not `url` or `httpUrl`).

## Popular MCP Servers

| Server | Purpose | Package |
|--------|---------|---------|
| GitHub | Repo access, PR/issue management | `@modelcontextprotocol/server-github` |
| Filesystem | Extended file access | `@modelcontextprotocol/server-filesystem` |
| Postgres | Database queries | `@modelcontextprotocol/server-postgres` |
| Slack | Slack messaging | `@modelcontextprotocol/server-slack` |
| Brave Search | Web search | `@modelcontextprotocol/server-brave-search` |
| Puppeteer | Browser automation | `@modelcontextprotocol/server-puppeteer` |

## Tool Discovery

When an MCP server is connected, the agent automatically discovers its tools. Tools appear in the agent's tool list alongside built-in tools.

In Cursor, open **Customize** to see, enable and disable servers.

## Sources

| Tool | MCP docs URL | Fetched | Label |
|------|-------------|---------|-------|
| Claude Code | https://docs.anthropic.com/en/docs/claude-code/mcp | 2026-06-26 | [official] |
| Codex CLI | https://developers.openai.com/codex/mcp | 2026-06-26 | [official] |
| Gemini CLI | https://github.com/google-gemini/gemini-cli#mcp | 2026-06-26 | [github] |
| Cursor | https://cursor.com/docs/mcp | 2026-06-26 | [official] |
| Kiro | https://kiro.dev/docs/mcp | 2026-06-26 | [official] |
| Hermes | https://hermes-agent.nousresearch.com/docs/mcp | 2026-06-26 | [official] |
| Trae / Trae CN | https://docs.trae.ai/ide/mcp | 2026-06-26 | [official] |
| Pi Agent | https://github.com/earendil-works/pi | 2026-06-26 | [github] |
| GitHub Copilot | https://code.visualstudio.com/docs/copilot/overview | 2026-06-26 | [official] |
| OpenCode | https://opencode.ai/docs/config/ | 2026-06-26 | [official] |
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
| Paseo | https://paseo.sh/docs/mcp | 2026-09-10 | [official] |
| QM | https://github.com/yc-software/qm | 2026-08-15 | [github] |
| Claude Code (`.mcp.json` / `~/.claude.json`) | https://code.claude.com/docs/en/mcp | 2026-12-15 | [official] |
| Codex CLI (`[mcp_servers.<id>]`) | https://learn.chatgpt.com/docs/extend/mcp | 2026-12-15 | [official] |
| Factory Droid (`mcp.json`) | https://docs.factory.com/cli/configuration/mcp | 2026-12-15 | [official] |
| OpenCode (V2 `mcp.servers`; V1 direct children) | https://opencode.ai/docs/mcp-servers/ · https://opencode.ai/v1/docs/mcp-servers/ | 2026-12-15 | [official] |
| GitHub Copilot CLI (`mcp-config.json`, project `.mcp.json` / `.github/mcp.json`) | https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-config-dir-reference | 2026-12-15 | [official] |
| Kimi Code (`mcp.json`, `config.toml` `[mcp]` defaults) | https://www.kimi.com/code/docs/en/kimi-code-cli/configuration/config-files.html | 2026-12-15 | [official] |

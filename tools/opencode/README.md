# OpenCode

> Open-source AI coding agent with agents, skills, commands, and plugins.

**Vendor:** Anomaly (anomalyco) | **License:** MIT | **Runtime:** TypeScript / Bun

## Links

- Docs: https://opencode.ai/docs
- Config: https://opencode.ai/docs/config/
- Agents: https://opencode.ai/docs/agents/
- Skills: https://opencode.ai/docs/skills/
- Plugins (V2): https://opencode.ai/docs/plugins/
- Plugins (V1): https://opencode.ai/v1/docs/plugins
- GitHub: https://github.com/anomalyco/opencode
- Awesome OpenCode: https://github.com/awesome-opencode/awesome-opencode

---

## Installation

```sh
curl -fsSL https://opencode.ai/install | bash
# or
npm install -g opencode-ai
# or
bun install -g opencode-ai
# or
pnpm install -g opencode-ai
# or
yarn global add opencode-ai
# or (Homebrew)
brew install anomalyco/tap/opencode
```

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.config/opencode/opencode.json` | Global | User settings |
| `opencode.json` | Project | Project settings |
| `.opencode/plugins/` | Project | Local plugins |
| `~/.config/opencode/plugins/` | Global | Global plugins |
| `.opencode/agents/` | Project | Agent markdown files |
| `~/.config/opencode/agents/` | Global | Global agent markdown files |
| `.opencode/skills/` | Project | Reusable skill instruction sets |
| `~/.config/opencode/skills/` | Global | Global skills |

The `.opencode/` and `~/.config/opencode/` directories use **plural names** for subdirectories: `agents/`, `commands/`, `modes/`, `plugins/`, `skills/`, `tools/`, and `themes/`. Config keys in `opencode.json` are **singular**.

## Hooks / Extensibility

OpenCode uses a **plugin system** as its primary extension mechanism. Plugins run on **Bun** and are TypeScript/JavaScript modules. Native hook events are provided via plugins rather than a built-in hook config key.

> **Two plugin APIs exist.** `opencode.ai/docs/plugins/` now documents **V2**; the V1 docs moved to `opencode.ai/v1/docs/plugins`. Everything from "Plugin Hook Events" through "Plugin Structure" below is the **V1** API (config key `"plugin"`). "V1 plugin implementations do not run in V2. Moving a file or renaming its config entry is not enough." See [V2 plugins](#v2-plugins). In both versions, block a tool call by **throwing** inside the hook.

### Plugin Hook Events (V1)

V1 plugins can register callbacks for 30+ lifecycle events:

| Category | Events |
|----------|--------|
| **Tool** | `tool.execute.before`, `tool.execute.after` |
| **Session** | `session.created`, `session.updated`, `session.deleted`, `session.idle`, `session.error`, `session.compacted`, `session.diff`, `session.status` |
| **Message** | `message.updated`, `message.removed`, `message.part.updated`, `message.part.removed` |
| **File** | `file.edited`, `file.watcher.updated` |
| **Permission** | `permission.asked`, `permission.replied` |
| **LSP** | `lsp.updated`, `lsp.client.diagnostics` |
| **Shell / Command** | `command.executed`, `shell.env` |
| **TUI** | `tui.prompt.append`, `tui.command.execute`, `tui.toast.show` |
| **Server** | `server.connected` |
| **Install** | `installation.updated` |
| **Misc** | `todo.updated` |
| **Experimental** | `experimental.session.compacting` |

Specialized hooks (returned as top-level keys alongside event handlers):

| Hook Key | Purpose |
|----------|---------|
| `tool` | Define custom tools using a `tool()` factory function with Zod-based argument schemas |
| `tool.execute.before` | Intercept/modify tool args before execution |
| `tool.execute.after` | Process tool results post-execution |
| `stop` | ❓ Intercept agent termination attempts (not in the official V1 hook-key list) |
| `experimental.chat.system.transform` | Inject context into system prompt |
| `experimental.session.compacting` | Preserve state during compaction |

Other official V1 hook keys: `chat.message`, `chat.params`, `chat.headers`, `permission.ask`, `command.execute.before`, `tool.definition`, `experimental.chat.messages.transform`.

### Plugin Configuration (V1)

```json
{
  "plugin": ["opencode-plugin-logger", "./plugins/my-plugin.js"]
}
```

Note: npm package names are bare — no `npm:` prefix. Local files use relative paths.

Or place plugins directly in `.opencode/plugins/` (auto-loaded, no config entry needed).

### Plugin Structure (V1)

V1 plugins export an **async function** (not a static object) receiving a context argument and returning a hooks object with dot-namespaced keys:

```ts
// .opencode/plugins/my-plugin.ts
import type { Plugin } from "@opencode-ai/plugin"

export const MyPlugin: Plugin = async ({ project, client, $, directory, worktree }) => {
  return {
    "tool.execute.before": async (input, output) => {
      // input = { tool, sessionID, callID } — metadata about the call
      // output = { args: { command, ... } } — the tool's actual arguments, nested under `.args`
      if (input.tool === "bash" && output.args.command?.includes("rm -rf")) {
        throw new Error("Blocked destructive command")
      }
    },
    "tool.execute.after": async ({ tool, output }) => {
      console.error(`[audit] ${tool} completed`)
    },
    event: async ({ event }) => {
      // subscribe to any system event by type
    }
  }
}
```

> **Live-verified 2026-07-23, two real corrections to the pattern above** (tested on opencode v1.18.4 with an OpenAI model): (1) **the callback signature is `(input, output)`, two separate arguments — not a single destructured `{ tool, input }` object.** `input` carries `{tool, sessionID, callID}`; the tool's actual arguments (e.g. `command` for `bash`) live on the *second* argument, under `output.args.command`. A plugin written the old way (`input.command`) throws `undefined is not an object (evaluating 'input.command')` the moment a matching tool runs — confirmed by triggering it live. (2) **Blocking is done by `throw`ing an Error inside the hook, not by `return { block: true, message: "..." }`.** The `throw` approach was confirmed to actually stop the tool call (`✗ echo ... failed`, `Error: <message>` surfaced to the model); the `return { block: true }` shape shown in some examples was not verified to work and should not be trusted without re-testing.

**Context object properties:**
- `project` — Current project info
- `client` — OpenCode SDK client for AI interaction
- `$` — Bun's shell API for command execution
- `directory` — Current working directory
- `worktree` — Git worktree path

Plugin dependencies go in `.opencode/package.json`; OpenCode runs `bun install` automatically.

### V2 plugins

- Config key is **`"plugins"`** (plural). Plugin arrays merge from lowest to highest precedence. V2 also auto-discovers `.opencode/plugin/`.
- A plugin is `Plugin.define({ id, setup(ctx) })`. Pre-tool hook: `ctx.tool.hook("execute.before", (event) => …)`, with the tool arguments in `event.input`; post-tool: `"execute.after"`.
- **Block:** throw inside the hook (e.g. `throw new Error("Do not read .env files")`). No `return { block: true }` is documented.
- Other V2 hooks: `permission.hook("evaluate")` (effect `allow | ask | deny`; an explicit configured `deny` is final and does not invoke the hook), `ctx.shell.hook("create.before")`, and session hooks (fork, prompt, context, compaction, …).
- V1 object entrypoints are supported in OpenCode `1.18.29` and newer; one package can export both a `server()` (V1) and a `setup()` (V2) entrypoint.
- Timeouts and error handling for tool hooks are not documented in either version.

## Built-in Tools

**V2 names (docs, 2026-12-22):** `shell`, `read`, `glob`, `grep`, `edit`, `write`, `patch` (supported GPT models), `webfetch`, `websearch`, `question`, `skill`, `subagent`. A V1 guard that matches `bash` never fires on V2.

V1:

| Tool | Description |
|------|-------------|
| `bash` | Execute shell commands |
| `read` | Read file contents |
| `write` | Write files |
| `edit` | Apply edits |
| `glob` | File pattern matching |
| `grep` | Search files |
| `ls` | List directory |
| `fetch` | Fetch URLs |

## MCP Support

Configure MCP servers in `opencode.json`. In **V1** (shown below), server names are **direct children of `mcp`**, with no `servers` sub-key. The **V2** docs (2026-12-15) nest them under `mcp.servers`; see [`_shared/mcp-support.md`](../../_shared/mcp-support.md).

```json
{
  "mcp": {
    "my-server": {
      "type": "local",
      "command": ["node", "./mcp-server/index.js"]
    },
    "remote-server": {
      "type": "remote",
      "url": "https://example.com/mcp",
      "enabled": true
    }
  }
}
```

## Agents

This section describes **V1**. V2 renames the keys to `agents`, `permissions` and `system` (V2 docs, 2026-12-22).

Define specialized agents with custom prompts, models, and tool access. Config key is `agent` (singular), and the system prompt key is `prompt` (points to a file path):

```json
{
  "agent": {
    "code-reviewer": {
      "model": "anthropic/claude-opus-4",
      "description": "Strict code reviewer",
      "prompt": "{file:./agents/code-reviewer.md}",
      "mode": "subagent",
      "permission": {
        "read": "allow",
        "edit": "ask",
        "bash": "deny"
      }
    }
  }
}
```

Agents can also be defined as markdown files in `.opencode/agent/` (filename becomes the agent name). **Live-verified 2026-07-23:** the correct directory is singular `.opencode/agent/` — this matches the `--path` default used by `opencode agent create`, and a file placed there (with `mode: subagent` in its YAML frontmatter) was correctly picked up: `opencode agent list` showed it as `<name> (subagent)`. (The V2 docs use the plural `.opencode/agents/`; the singular form was live-tested on V1.)

> **Live-verified 2026-07-23 — subagent delegation genuinely works.** Wrote a real subagent to `.opencode/agent/writer.md` (frontmatter: `mode: subagent`, `model: openai/gpt-4o-mini`, `tools: {write, read, bash}`) and asked the primary agent to "Use the task tool to delegate to the writer subagent." The transcript showed the delegated step labeled `Writer Agent`, and the target file was created correctly — confirming OpenCode's `task` tool (visible in `opencode agent create --permissions` as an available permission: `bash, read, edit, glob, grep, webfetch, task, todowrite, websearch, lsp, skill`) does real inter-agent delegation, comparable to Claude Code's `Task` tool, Goose's `delegate`, OpenHands' `delegate`, and Codex's `collab`/`SpawnAgent` — and notably more real than the non-functional "subagent" scaffolding found in Crush and Continue CLI during this same testing pass.

**Agent config fields:**
| Field | Description |
|-------|-------------|
| `model` | Override default model (`provider/model-id`) |
| `description` | Brief explanation (required) |
| `prompt` | File path reference `{file:./path}` |
| `mode` | `"primary"`, `"subagent"`, or `"all"` |
| `permission` | Per-tool permission overrides |
| `temperature` | 0.0–1.0 |
| `top_p` | 0.0–1.0, alternative diversity control |
| `steps` | Max agentic iterations |
| `color` | Hex or theme name |
| `hidden` | Boolean; hide from `@` autocomplete |
| `disable` | Boolean; disable this agent entirely |

### Permissions

Config key is `permission` (singular). Valid values: `"allow"`, `"ask"`, `"deny"`.

```json
{
  "permission": {
    "bash": "ask",
    "edit": "ask",
    "read": "allow"
  }
}
```

Permission keys include: `read`, `edit`, `glob`, `grep`, `bash`, `task`, `external_directory`, `webfetch`, `websearch`, `lsp`, `skill`, `question`, `doom_loop`. (`todowrite` no longer appears in the official permissions doc as of 2026-07-23 — may have been removed or folded into another key.)

| Permission Key | Description |
|----------------|-------------|
| `read` | Reading a file (matches the file path) |
| `edit` | All file modifications (covers `edit`, `write`, `patch`) |
| `glob` | File globbing (matches the glob pattern) |
| `grep` | Content search (matches the regex pattern) |
| `bash` | Running shell commands (matches parsed commands) |
| `task` | Launching subagents (matches the subagent type) |
| `skill` | Loading a skill (matches the skill name) |
| `lsp` | Running LSP queries (currently non-granular) |
| `webfetch` | Fetching a URL (matches the URL) |
| `websearch` | Web search (matches the query) |
| `external_directory` | Triggered when a tool touches paths outside the project working directory |
| `question` | Asking the user questions during execution |
| `doom_loop` | Triggered when the same tool call repeats 3 times with identical input |

## Skills

Skills are reusable instruction sets loaded on-demand by agents. A skill is a directory containing a `SKILL.md` file with a name, description, and instructions.

- Project skills: `.opencode/skills/`
- Global skills: `~/.config/opencode/skills/`

## Commands

Custom slash commands go in `.opencode/commands/`.

## Notes

- OpenCode does not have a native `PreToolUse`/`PostToolUse` hook config key — all lifecycle control goes through plugins.
- Plugins run on **Bun**, not Node.js.
- The `tools` field on agents is deprecated; use `permission` instead for fine-grained tool access control.
- The GitHub repo moved from `sst/opencode` to `anomalyco/opencode` following the SST → Anomaly company rebrand in 2026.

## Sources

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Docs home | https://opencode.ai/docs | 2026-06-26 | [official] |
| Config reference | https://opencode.ai/docs/config/ | 2026-06-26 | [official] |
| Agents reference | https://opencode.ai/docs/agents/ | 2026-06-26 | [official] |
| Skills reference | https://opencode.ai/docs/skills/ | 2026-06-26 | [official] |
| Plugins overview (now V2; lists no hook names) | https://opencode.ai/docs/plugins/ | 2026-12-15 | [official] |
| Plugins V1 (event list, `"plugin"` key, `tool.execute.before` throw) | https://opencode.ai/v1/docs/plugins | 2026-12-15 | [official] |
| Plugins V2 server API (`ctx.tool.hook`, permission/shell hooks) | https://opencode.ai/docs/build/plugins/server | 2026-12-15 | [official] |
| Migrate V1 → V2 (`"plugins"` key, `Plugin.define`, V1 impls don't run in V2, V2 throw example) | https://opencode.ai/docs/build/plugins/migrate-v1 | 2026-12-15 | [official] |
| Permissions reference | https://opencode.ai/docs/permissions/ | 2026-07-23 | [official] |
| GitHub repo | https://github.com/anomalyco/opencode | 2026-06-26 | [github] |
| Awesome OpenCode | https://github.com/awesome-opencode/awesome-opencode | 2026-06-26 | [community] |
| Plugin guide (gist) | https://gist.github.com/johnlindquist/0adf1032b4e84942f3e1050aba3c5e4a | 2026-06-26 | [community] |

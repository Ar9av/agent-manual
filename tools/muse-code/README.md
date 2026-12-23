# Muse Code

> Meta Superintelligence Labs' terminal coding agent, co-trained with the Muse Spark 1.2 model for long-horizon, multi-step software engineering across large repositories.

**Vendor:** Meta (Meta Superintelligence Labs) | **License:** Proprietary (closed-source native binary; no public source repo found) | **Runtime:** Native binary (macOS, Linux) — terminal CLI, no Node.js runtime required

## Links

- Product page: https://developer.meta.com/ai/products/muse-code/
- Docs (landing): https://dev.meta.ai/docs/muse-code
- Announcement blog: https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2
- Dev blog: https://developer.meta.com/ai/resources/blog/build-with-muse-code/
- GitHub: ❓ No official Muse Code source/binary repo found. `github.com/meta-models` hosts only cookbook/recipe repos (`meta-model-cookbook`, `meta-oss-cookbook`) for the Meta Model API, not Muse Code itself.
- Changelog: ❓ Not found on official docs (product is in beta as of Aug 2026; no changelog page located).

---

## Installation

**macOS / Linux:**
```sh
curl -fsSL https://dev.meta.ai/install.sh | bash
```

**Windows (PowerShell):**
```powershell
irm https://dev.meta.ai/install.ps1 | iex
```

Verify install:
```sh
muse --version
```

Sign in via browser, or set `META_API_KEY` for non-interactive/CI/headless environments (`muse auth set` stores a key). An API key takes priority over a browser sign-in.

Scaffold a project instruction file:
```sh
muse init
```

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.config/muse/settings.json` | Global (user) | Model defaults, terminal UI preferences, tool/MCP config, `hooks` block, `managed_hooks_path` pointer, `runtime_capabilities` map, telemetry options. Requires a `"schema_version": 1` field — missing it fails startup. |
| `AGENTS.md` | Project (preferred) | Natural-language project instructions |
| `CLAUDE.md` | Project (fallback) | Confirmed: Muse Code "prefers `AGENTS.md` over `CLAUDE.md` when both exist" |
| `.agents/memory/MEMORY.md` + topic files | Project (committed) | Persistent project memory system — index file plus individual Markdown topic files. Confirmed: three memory scopes exist — personal project memory (default, machine-local), project memory (`.agents/memory/`, repo-committed), and personal memory (machine-wide, cross-project) |
| `.muse/worktrees/` | Project (runtime) | Isolated git worktrees created for parallel subagent fan-out |
| `.agents/plans/` | Project | Output location for `/plan`-generated, approval-gated plans |

Instruction-file loading walks from the workspace root to the nearest `.git` boundary; deeper files override shallower ones, and project rules override user rules. Project rules load only **after** the workspace is explicitly trusted (a first-run trust prompt, similar in spirit to other terminal agents' workspace-trust gates).

## Instruction File

The agent reads natural-language instructions from `AGENTS.md` (preferred), falling back to `CLAUDE.md` if present — now confirmed directly ("prefers `AGENTS.md` over `CLAUDE.md` when both exist"). `muse init` creates the file in the current directory. ❓ Exact supported frontmatter/import syntax (e.g., `@file` includes) is still not documented on the reachable pages.

## Hooks

Muse Code documents a first-class hook system under "Extending and automating" in its docs nav (confirmed live at `https://dev.meta.ai/docs/muse-code/extending`), described as lifecycle hooks that **bind a shell command to a lifecycle event**. Hooks, MCP, skills, sandboxing, and worktree parallelism are described as shipping complete at the initial beta release (day one), rather than being added later.

### Supported Events

Re-checked 2026-12-15: the extending page now lists **17** events (it listed 12 on 2026-08-15). It still gives no per-event blocking table, exit-code contract or stdout JSON shape, so every "Can Block?" cell below is ❓ unless the page says it outright.

| Event | When | Can Block? |
|-------|------|-----------|
| `SessionStart` | Session begins | ❓ Not stated |
| `UserPromptSubmit` | User submits a prompt | ❓ Not stated |
| `PreToolUse` | Before a tool call runs | ❓ Not stated (docs say hooks can "block an action before it happens" without naming events) |
| `PermissionRequest` | An approval/permission check fires | ❓ Not stated |
| `PostToolUse` | After a tool call completes | ❓ Not stated |
| `PostToolUseFailure` | A tool call fails or crashes | ❓ Not stated |
| `PostToolBatch` | Once per committed batch of tool calls | ✅ Can block the batch with a reason, stop the turn, or add context (mechanism not given) |
| `PreLLMCall` | Before a model call | ❓ Not stated |
| `PostLLMCall` | After a model call | ❓ Not stated |
| `PreCompact` | Before context compaction | ❓ Not stated |
| `PostCompact` | After context compaction | ❓ Not stated |
| `SubagentStart` | A subagent starts | ❓ Not stated |
| `SubagentStop` | A subagent stops | ❓ Not stated |
| `Notification` | The agent needs your approval | ❓ Not stated |
| `Stop` | Session/turn stops | ❓ Not stated |
| `StopFailure` | A turn ends in a final model failure (gets the failure category) | ❓ Not stated |
| `SessionEnd` | Session ends | ❌ Observational: cannot block termination, inject context, or stop the session |

A hook binds to exactly one event. Docs describe hooks as able to "enforce a check, format code, or block an action before it happens", but don't say which events can block or what signal does it.

**Trust, sandbox and load errors (official, 2026-12-15):**
- Hook commands run directly through your shell, **outside the sandbox and the approval system**; the only hardening is a cleared environment with a small allowlist.
- Project hooks (`.muse/hooks.json`) run only after the folder is trusted. User hooks and managed hooks (`managed_hooks_path`) run with no extra trust step.
- A malformed project or managed hooks file contributes **no handlers** and only prints a startup warning, so a typo silently disables a guard. A malformed user settings file fails settings validation. Unsupported events, matchers or handlers skip that entry with a warning.
- Hooks load at session start. There is no `muse hooks` command; fix the file and start a new session.

### Hook Input JSON

❓ From the 2026-08-15 fetch; not on the current (2026-12-15) extending page, which also lists no hook-testing command. Each hook fixture has the shape:
```json
{ "event": "PreToolUse", "stdin": {} }
```
i.e. an `"event"` field matching the hook's event name, plus a `"stdin"` object carrying the event-specific payload. The exact payload schema per event was not given on the page.

### Exit Code Behavior

Documented for `muse exec` (not necessarily identical for hook scripts, but the closest confirmed exit-code semantics):
- `0` — turn completes (note: "An agent can finish its turn and still report that the tests fail, and it exits `0`")
- `1` — fails or is cancelled (including hitting `--max-model-steps`)
- `2` — usage error
- `130` / `143` — on `SIGINT` / `SIGTERM`

❓ Hook exit codes are not documented (re-checked 2026-12-15). Don't assume Claude-style "exit 2 blocks": for `muse exec` itself, 2 means a usage error.

### Example Config

Hooks are sourced from three places: committed at `<project-root>/.muse/hooks.json`, machine-wide hooks defined in `~/.config/muse/settings.json` (the `hooks` block), or a centrally managed file pointed to by `managed_hooks_path`. No full example `hooks.json`/settings `hooks` block was given verbatim on the page — only the binding description above.

## Built-in Tools

Official pages describe capabilities rather than an enumerated tool table. Confirmed/implied tools:

| Tool | Description |
|------|-------------|
| File edit/write | Implied by "plans, edits, and runs commands" — exact tool name(s) ❓ |
| Shell/command execution | Runs commands under an OS-enforced sandbox (Seatbelt on macOS, bubblewrap on Linux) restricting filesystem writes to the workspace/temp dirs; three approval modes confirmed — `on-request` (default, only flagged dangerous commands like `rm -rf`/`sudo` need review), `untrusted` (any unrecognized shell stage needs approval), and `never` (sandbox-only, no prompts). `--yolo` removes both layers; `--disable-approval`/`--disable-sandbox` disable them individually |
| Search grounding | "Give your model live access to the web" (listed among Muse Code/Model API capabilities) |
| Computer use | Listed as a capability ("enabling agent control of software building") — ❓ scope/limits not detailed |
| Subagent fan-out | Spawns parallel subagents into isolated git worktrees under `.muse/worktrees/` |

❓ No official page enumerates a discrete tool list (e.g., equivalent of Claude Code's Read/Write/Edit/Grep/Glob) the way other agents' docs do — treat the above as inferred from prose, not a verified API surface.

## MCP Support

Muse Code's docs nav lists MCP among "Extending and automating" features alongside hooks, skills, and headless runs, and the product page states it ships with MCP support "complete on day one." Confirmed from the live `extending` sub-page:

- **Config location/key:** Declare servers in the `mcp_servers` block of `~/.config/muse/settings.json`:
  ```json
  { "mcp_servers": {
      "my-tools": { "transport": "stdio", "command": "my-mcp-server", "args": [] }
  } }
  ```
- **Transport types supported:** `"stdio"` (with `command`, `args`, `env`) and `"streamable_http"` (with `url`, `headers`) — no `sse` transport documented.
- **Other fields:** `enabled`, `mode` (defaults to `"required"`; set `"optional"` for a skippable server), and an optional `framing` field.
- **Project vs. user scope:** 1.5.4 supports both. `muse mcp add … --user|--project` writes either one; project servers go in `.mcp.json` under `mcpServers`, and `--project` needs a git repository. The docs describe only the user block.
- **Trust:** an untrusted workspace loads no MCP servers, user-level ones included. `muse exec` warns only about project servers. Pass `--trust-workspace` in scripts.
- **Naming and selection:** `run.toolset` selects MCP tools by full name (`mcp__docs__search`) or with a trailing `*`. If a selected tool is missing, the run stops before contacting the model. It is a strict allowlist: with only MCP tools listed, every built-in disappears from the model request. For one run: `-c 'run.toolset=["mcp__weather_svc__*"]'`. Hyphens in a server name become underscores, and `mcp__weather-svc__*` is rejected as an unknown tool. The model is offered namespace `mcp__weather_svc` with `get_forecast` inside it, and Muse accepts calls to `mcp__weather_svc.get_forecast`.
- **Approval:** under `on-request`, a tool its server declares read-only runs without a prompt. MCP tools are not sandboxed. An LLM approval judge reviews calls that need approval, and it is **on by default** (`--approval-judge off` disables it). In `muse exec` nobody can answer a prompt, so whatever the judge doesn't approve is denied. The model is told so, and the run continues and exits 0.

  | Headless mode | Read-only MCP tool | Other MCP tool |
  |---|---|---|
  | `on-request` (default), judge off | runs | denied |
  | `on-request`, judge approves | runs (not judged) | **runs, with nobody present** |
  | `on-request`, judge refuses or escalates | runs (not judged) | denied |
  | `untrusted`, judge off | denied | denied |
  | `never` | not tested | runs |
  | `--disable-approval` | not tested | runs |

  In the interactive TUI the prompt reads "Would you like to allow this tool action?" and offers: yes once, don't ask again this session, always allow this MCP tool, or no (Esc). Approving ran the tool; Esc rejected it and nothing reached the server.

Separately, Meta's **Model API** (the underlying model-serving product, distinct from the Muse Code harness) is documented as drop-in compatible with the OpenAI SDK, Anthropic SDK, and other agent CLIs (OpenCode, Claude Code) — this is an API-compatibility feature, not Muse Code's own MCP client config.

## Skills / Commands

Confirmed from the live `extending` sub-page. Skills load from three sources:

- **Built-in:** skills that ship with Muse Code.
- **User:** `$XDG_CONFIG_HOME/muse/skills` (and `~/.agents/skills`).
- **Project:** `<repo>/.agents/skills/<skill-id>/SKILL.md`; Muse Code also scans repo-local `.codex/skills` and `.claude/skills` for interop with other tools' skill directories.

Format: each skill is "a set of instructions, and optionally tools and files," with `SKILL.md` as the core file (same filename convention as other agent CLIs). No further frontmatter/schema detail was given.

Built-in slash commands confirmed from official sources:

| Command | Purpose |
|---------|---------|
| `/plan` | Turns a task into an approval-gated plan, grounded in actual files, saved to `.agents/plans/` |
| `/grill` (also documented as `/grilling`) | Stress-tests a plan / decision-forcing interview format until it holds up |
| `/grill-with-docs` | Same interview format, additionally documents decisions as durable records |
| `/goal` | Works toward successful completion of a specified objective |
| `/taste` | "Anti-slop" filter applying visual defaults for UI generation |
| `/effort` | Dials reasoning depth up or down |
| `/login` | Interactive re-authentication |

Headless/CI usage: `muse exec "<prompt>"`.

## Agent / Subagent Configuration

Muse Code is described as **"multi-agent by default"** — "workers in parallel, reviewers in the background." Two distinct subagent mechanisms are documented across official/press-adjacent sources:

1. **Persistent background agents** — specialized agents that stay active for the whole session (rather than being spawned fresh per task), accumulating context over time. ❓ The exact config surface for defining/naming/customizing these persistent background agents (e.g., a dedicated agent-definition file, similar to other tools' subagent `.md` files) was not found in official docs reachable during this pass.
2. **Parallel subagent fan-out with git worktree isolation** — for large jobs, Muse Code fans out write-capable subagents into isolated git worktrees (under `.muse/worktrees/`, in detached-HEAD state), so the developer's primary working copy is never touched mid-run. Invoked via the `--subagent-worktree-isolation` flag (confirmed exact form: `muse --subagent-worktree-isolation`). Related commands: `subagent_status`, `subagent_wait`, `muse resume`. Newly confirmed details: the runtime owns one git worktree per child; default parallelism cap scales with the machine ("roughly core count minus two, clamped between 2 and 16"); children run **one level deep only** — a child cannot spawn its own children; a cancelled child that never reaches a checkpoint keeps running in the background.

An append-only local event log records every model call, tool run, approval, and edit, described by Meta as "replay-exact and restart-safe" — enabling crash recovery and resumption of long-running (including background) tasks from the exact point of interruption, without lost work or re-prompting.

## Notes

- MCP naming, trust, approvals and `run.toolset` were live-tested on 1.5.4 (macOS, 2026-12-22) with a scripted model on localhost. No Meta model turn was tested, and the judge verdicts were scripted, so how often the real judge approves is unknown. Everything else on this page comes from the docs.
- `--base-url` works with an endpoint that speaks the OpenAI Responses API with namespaced tools **and** serves a model catalog at `/muse-code/models` on the host root. OpenAI's API has no such catalog, which matches the 404 seen in August.
- Muse Code entered public beta August 5, 2026 (macOS/Linux at launch); the docs now list a Windows installer.
- Underlying model: `muse-spark-1.2` (default). A rate-limited `muse-spark-1.2-contributor` tier is also referenced, available in select countries.
- Pricing (Model API, which Muse Code runs on), standard tier: $0.15 / 1M cached input tokens, $1.25 / 1M input tokens, $4.25 / 1M output tokens; zero-data-retention available on request via Meta sales. Contributor tier (data used "to improve our products"), re-confirmed on the product page: $0.002 / 1M cached input, $0.10 / 1M input, $0.20 / 1M output — press coverage (VentureBeat) separately describes this tier as "$0.30 per million total tokens," likely a blended/rounded figure rather than the per-type breakdown above.
- Meta positions Muse Code directly against Anthropic's Claude Code and OpenAI's Codex CLI.
- No dedicated end-user license/EULA text was found separate from Meta's general Facebook policy-center ToS/Privacy links surfaced on the product page — this is unusual for a dev tool and worth re-checking once the product matures past beta.
- **Re-verified 2026-08-15:** this pass successfully reached the previously-404ing "Extending and automating" sub-page (`https://dev.meta.ai/docs/muse-code/extending.md`) and the "Configuration and context" sub-page (`https://dev.meta.ai/docs/muse-code/configuration.md`), plus the "Permissions and safety" sub-page (`https://dev.meta.ai/docs/muse-code/permissions.md`). Most hooks/MCP ❓ fields above are now confirmed; remaining ❓s are narrower (e.g. per-event blocking behavior, exact hook payload schema per event, project-vs-user MCP scoping, persistent-background-agent config surface, skill frontmatter syntax). Sub-pages require the `.md` suffix (or a search-assisted route) to fetch reliably — plain `/docs/muse-code/extending` (no `.md`) had previously 404'd on automated fetch.

## Sources (Official)

| Topic | URL | Fetched | Label |
|-------|-----|---------|-------|
| Product overview | https://developer.meta.com/ai/products/muse-code/ | 2026-08-15 | [official] |
| Announcement blog | https://research.meta.ai/blog/introducing-muse-code-and-muse-spark-1-2 | 2026-08-15 | [official] |
| Dev blog ("Build with Muse Code") | https://developer.meta.com/ai/resources/blog/build-with-muse-code/ | 2026-08-15 | [official] |
| Docs landing (installation, auth, nav structure) | https://dev.meta.ai/docs/muse-code | 2026-08-15 | [official] |
| Configuration and context (settings.json, AGENTS.md/CLAUDE.md, memory system) | https://dev.meta.ai/docs/muse-code/configuration.md | 2026-08-15 | [official] |
| Extending and automating (hooks, MCP, skills, subagents) — **now confirmed reachable** | https://dev.meta.ai/docs/muse-code/extending.md | 2026-08-15 | [official] |
| Extending and automating, re-checked (17 hook events, `SessionEnd` observational, `PostToolBatch` can block, hooks run outside sandbox, malformed project file loads no handlers) | https://dev.meta.ai/docs/muse-code/extending.md | 2026-12-15 | [official] |
| MCP naming, trust, approvals, toolset (1.5.4 live run) | local install | 2026-12-22 | [official] (shipped binary) |
| Authentication (`META_API_KEY`, `muse auth set`, CI) | https://dev.meta.ai/docs/muse-code/auth.md | 2026-12-22 | [official] |
| Extending, re-checked (`run.toolset`, MCP approval, headless flags) | https://dev.meta.ai/docs/muse-code/extending.md | 2026-12-22 | [official] |
| Permissions and safety (approval modes, sandboxing) — **now confirmed reachable** | https://dev.meta.ai/docs/muse-code/permissions.md | 2026-08-15 | [official] |
| GitHub org (cookbook repos only, not Muse Code source) | https://github.com/meta-models | 2026-08-15 | [github] |
| Meta ToS (policy center, linked from product page) | https://www.facebook.com/policies_center/ | 2026-08-15 | [official] |
| Beta launch coverage / persistent background agents detail | https://venturebeat.com/orchestration/meta-enters-the-ai-coding-wars-with-muse-spark-1-2-and-muse-code-with-persistent-async-background-agents | 2026-08-15 | [press] (403/429 bot-blocked on re-fetch; existence/content reconfirmed via search snippet) |
| Launch coverage | https://techcrunch.com/2026/08/05/meta-launches-muse-code-an-ai-agent-for-large-code-bases/ | 2026-08-15 | [press] |
| Pricing/competitive framing coverage | https://www.cnbc.com/2026/08/05/meta-debuts-muse-code-to-take-on-anthropic-and-openai-.html | 2026-08-15 | [press] (403 bot-blocked on re-fetch; existence/content reconfirmed via search snippet) |

<p align="center">
  <img src="https://img.shields.io/badge/Agentic%20Tools%20Almanac-%E2%9C%A7-blueviolet?style=for-the-badge" alt="Agentic Tools Almanac">
  <a href="_shared/agent-tools-hooks-config.md"><img src="https://img.shields.io/badge/Config%20Reference-Shared-FFD700?style=for-the-badge" alt="Config Reference"></a>
  <a href="_shared/hook-event-comparison.md"><img src="https://img.shields.io/badge/Hooks%20Matrix-Cross%20Tool-5865F2?style=for-the-badge" alt="Hooks Matrix"></a>
  <a href="frameworks/README.md"><img src="https://img.shields.io/badge/Frameworks%20%26%20SDKs-Sourced-2E8B57?style=for-the-badge" alt="Frameworks and SDKs"></a>
  <a href="https://github.com/Ar9av/agent-manual"><img src="https://img.shields.io/badge/Repo-GitHub-green?style=for-the-badge" alt="GitHub Repo"></a>
</p>

# Agentic Tools Almanac ☤

**The ultimate developer's index for AI coding agents.** A community-driven reference for configuring, extending, and intercepting every major agentic development tool. Easily compare lifecycle hooks (e.g., `PreToolUse` and `PostToolUse`), built-in capabilities, Model Context Protocol (MCP) servers, system instruction file paths, and customized skills across 40+ different developer agents.

<table>
<tr><td><b>Universal Hooks Index</b></td><td>Standardized naming, exit-code blocking rules, and in-depth event execution behaviors for intercepting actions.</td></tr>
<tr><td><b>Comprehensive Matrix</b></td><td>Side-by-side comparisons of file reads, shell commands, web searches, browser automation, and planning modes.</td></tr>
<tr><td><b>MCP Config Reference</b></td><td>Direct paths, environment variables, local/remote stdio transports, and tool discovery rules.</td></tr>
<tr><td><b>Hook Engineering</b></td><td>How to write one hook that blocks correctly in every agent: deny shapes, "no opinion" outputs, fail modes, double-firing, and the consensus of seven cross-agent hook projects. See <a href="hook-engineering/"><code>hook-engineering/</code></a>.</td></tr>
<tr><td><b>Conventions & Rules</b></td><td>Where to write custom instruction files (e.g., <code>CLAUDE.md</code>, <code>CONVENTIONS.md</code>, <code>.cursor/rules/</code>) to customize agent behaviors.</td></tr>
</table>

---

## Tools Covered

Status marks (checked 2026-12-15; each tool page cites the source): ⛔ discontinued or superseded · 🔁 renamed · 💤 dormant (no release in 10 months, not archived) · ⚠️ partly superseded.

| Tool | Vendor | Config format | Hooks | MCP | Official docs |
|------|--------|--------------|-------|-----|--------------|
| [Claude Code](tools/claude-code/) | Anthropic | JSON | ✅ Full (35 events) | ✅ | [code.claude.com/docs/en/hooks](https://code.claude.com/docs/en/hooks) |
| [Codex CLI](tools/codex/) | OpenAI | TOML | ✅ Full (14 events) | ✅ | [learn.chatgpt.com/docs/hooks](https://learn.chatgpt.com/docs/hooks) |
| [GitHub Copilot](tools/github-copilot/) | GitHub/Microsoft | JSON | ✅ Full (14 events) | ✅ | [docs.github.com/en/copilot/reference/hooks-reference](https://docs.github.com/en/copilot/reference/hooks-reference) |
| [Gemini CLI](tools/gemini-cli/) ⚠️ partly superseded by Antigravity CLI (2026-06-18, consumer tiers) | Google | JSON | ✅ Full (11 events) | ✅ | [geminicli.com/docs](https://geminicli.com/docs) |
| [Factory Droid](tools/factory-droid/) | Factory.ai | JSON | ✅ Full (9 events) | ✅ | [docs.factory.ai](https://docs.factory.ai) |
| [Kiro IDE/CLI](tools/kiro/) | Amazon (AWS) | JSON (`.kiro/hooks/*.json`) | ✅ Full (17 IDE triggers; CLI V3 PascalCase events) | ✅ | [kiro.dev/docs](https://kiro.dev/docs) |
| [Kimi Code](tools/kimi-code/) | Moonshot AI | TOML | ✅ Full (20 events) | ✅ | [kimi.com/code/docs](https://www.kimi.com/code/docs/en/kimi-code-cli/) |
| [Grok Build Desktop (formerly Cursor)](tools/cursor/) 🔁 | Grok Build (formerly Cursor / Anysphere) | JSON | ✅ Full (21 events) | ✅ | [docs.grok.com/build/agents-window/hooks](https://docs.grok.com/build/agents-window/hooks) (redirected from cursor.com/docs/hooks) |
| [Hermes](tools/hermes/) | NousResearch | YAML | ✅ Full (shell hooks + ~50 plugin events; plugin `pre_tool_call` fails closed) | ✅ | [hermesagent.com](https://hermesagent.com/) |
| [Devin CLI + Devin Desktop (ex-Windsurf)](tools/devin-cli/) | Cognition AI | JSON | ✅ Full (10 events) | ✅ | [docs.devin.ai/cli/extensibility/hooks](https://docs.devin.ai/cli/extensibility/hooks/overview) |
| [Pi Coding Agent](tools/pi-agent/) | earendil-works | JSON + YAML | ✅ Full (7 events) | ✅ | [pi.dev](https://pi.dev) |
| [OpenCode](tools/opencode/) | OpenCode.ai | JSON | ✅ Via plugins | ✅ | [opencode.ai/docs](https://opencode.ai/docs) |
| [OpenClaw](tools/openclaw/) | OpenClaw | JSON5 | ✅ Full (43 hooks via Plugin SDK; `before_tool_call` fails closed) | ✅ | [docs.openclaw.ai](https://docs.openclaw.ai) |
| [Trae](tools/trae/) | ByteDance | JSON (`.trae/hooks.json`) + Markdown rules | ✅ Full (6 events) | ✅ | [docs.trae.ai](https://docs.trae.ai) |
| [Trae CN](tools/trae-cn/) | ByteDance | Markdown rules | ❓ Trae hooks; CN availability unconfirmed | ✅ | [docs.trae.ai](https://docs.trae.ai) |
| [Aider](tools/aider/) 💤 | Aider-AI | YAML | ❌ Not shipped | ❌ | [aider.chat/docs](https://aider.chat/docs/) |
| [Google Antigravity](tools/google-antigravity/) | Google | JSON / TOML | ✅ Full (6 events) | ✅ | [antigravity.google/docs/hooks](https://antigravity.google/docs/hooks/) |
| [Amazon Q Developer CLI](tools/amazon-q-dev-cli/) ⛔ superseded by Kiro CLI | AWS | JSON | ✅ Full (5 events) | ✅ | [docs.aws.amazon.com](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/command-line-installing.html) |
| [Amp](tools/amp/) | Amp (ex-Sourcegraph) | JSON/JSONC | ⚠️ Plugin API (6 events; server-side tools never fire `tool.call`) | ✅ | [ampcode.com/docs](https://ampcode.com/docs) |
| [Goose](tools/goose/) | Agentic AI Foundation (ex-Block) | YAML | ✅ Full (12 events; deny is `decision:"block"`) | ✅ | [goose-docs.ai](https://goose-docs.ai/) |
| [OpenHands](tools/openhands/) | All Hands AI | JSON | ✅ Full (6 events) | ✅ | [docs.openhands.dev](https://docs.openhands.dev/) |
| [Crush](tools/crush/) | Charmbracelet | JSON | ✅ Full (13 events, v1.0) | ✅ | [github.com/charmbracelet/crush](https://github.com/charmbracelet/crush) |
| [Continue CLI](tools/continue-cli/) ⛔ discontinued | Continue Dev (acquired by Cursor) | YAML/JSON | ❓ Hook code present, no call sites found | ✅ | [docs.continue.dev](https://docs.continue.dev/cli/quickstart) |
| [Auggie CLI](tools/auggie/) | Augment Code | JSON | ✅ Full (7 events) | ✅ | [docs.augmentcode.com](https://docs.augmentcode.com/cli/overview) |
| [Qwen Code](tools/qwen-code/) | Alibaba (QwenLM) | JSON | ✅ Full (23 events) | ✅ | [qwenlm.github.io/qwen-code-docs](https://qwenlm.github.io/qwen-code-docs/en/users/overview) |
| [Warp (Agent Mode)](tools/warp/) | Warp | JSON/Markdown | ❌ Not shipped (permissions/rules instead) | ✅ | [docs.warp.dev](https://docs.warp.dev/) |
| [Cline](tools/cline/) | Cline Bot Inc. | JSON + Markdown rules | ✅ Full (10 hook files, not all wired in every host; docs say Unix-only) | ✅ | [docs.cline.bot](https://docs.cline.bot) |
| [Kilo Code](tools/kilo-code/) | Kilo-Org | JSONC | ⚠️ Experimental plugin hooks only (no shell hooks) | ✅ | [kilo.ai/docs](https://kilo.ai/docs) |
| [Junie](tools/junie/) | JetBrains s.r.o. | JSON | ✅ Full (9 events; fail-open unless `blockOnError`) | ✅ | [junie.jetbrains.com/docs](https://junie.jetbrains.com/docs/) |
| [Grok Build](tools/grok-build/) | xAI | TOML | ✅ Full (14 events; fail-open unless `failClosed`) | ✅ | [docs.grok.com/build](https://docs.grok.com/build/features/hooks) |
| [Muse Code](tools/muse-code/) | Meta (Meta Superintelligence Labs) | JSON | ✅ Full (17 events) | ✅ | [dev.meta.ai/docs/muse-code](https://dev.meta.ai/docs/muse-code) |
| [DeepSeek Harness](tools/deepseek-harness/) | DeepSeek | YAML (Cordis patches) | ⚠️ Via bridge plugin only (7 of ~30 Claude Code events) | ✅ | [deepseek.com/harness](https://deepseek.com/harness/en/) |
| [jcode](tools/jcode/) | Solo Systems | TOML | ✅ Full (8 events) | ✅ | [jcode.sh/docs](https://jcode.sh/docs) |
| [Paseo](tools/paseo/) | Paseo (getpaseo) | JSON | ✅ Full (23 documented hooks via `server.addHook`, 27 on unreleased `main`; agent-lifecycle, not per-tool) | ✅ (server + injector) | [paseo.sh/docs](https://paseo.sh/docs) |
| [QM](tools/qm/) | Y Combinator (yc-software) | JSONC + env (self-hosted) | ❌ Not shipped (security postures instead) | ✅ (admin-gated) | [qm.ycombinator.com](https://qm.ycombinator.com) |
| [Codewhale](tools/codewhale/) | codewhale-hq (community, ex-Hmbown) | TOML | ✅ Full (16 events; `exec --hooks` for headless) | ✅ | [github.com/codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) |
| [Reasonix](tools/reasonix/) ⛔ discontinued 2026-11-12 | ESEngine (community) | TOML + JSON (hooks) | ✅ Full (14 events) | ✅ | [reasonix.io](http://reasonix.io/) |
| [oh-my-pi](tools/oh-my-pi/) | can1357 (community) | YAML | ✅ Via TS/JS extension modules (26 events; a throwing `tool_call` handler blocks) | ✅ | [omp.sh](https://omp.sh) |
| [MiMo Code](tools/mimo-code/) | Xiaomi | npm plugins | ❓ OpenCode-style plugin hooks in source, undocumented | ✅ (OAuth-capable) | [mimo.xiaomi.com/mimocode](https://mimo.xiaomi.com/mimocode) |
| [Prime Agent](tools/prime-agent/) | Prime Intellect | ❓ (packages) | ❌ Not shipped (capability packages instead) | ✅ | [github.com/PrimeIntellect-ai/prime-agent](https://github.com/PrimeIntellect-ai/prime-agent) |
| [Tau](tools/tau/) | Hugging Face | TOML | ✅ In-process Python hooks (`tool_call`, `block=True`) | ❌ | [twotimespi.dev](http://twotimespi.dev/) |
| [Azure SRE Agent](tools/azure-sre-agent/) | Microsoft | YAML (portal / REST v2) | ⚠️ 2 events, no pre-tool hook (PostToolUse runs after the command) | ❓ | [learn.microsoft.com/azure/sre-agent](https://learn.microsoft.com/en-us/azure/sre-agent/agent-hooks) |
| [Mistral Vibe](tools/mistral-vibe/) | Mistral AI | TOML | ✅ Full (9 events; flat `decision`, exit 2 not a deny, `strict` fail-closed) | ✅ | [docs.mistral.ai](https://docs.mistral.ai/vibe/code/cli/hooks) |
| [CodeBuddy Code](tools/codebuddy-code/) | Tencent | JSON | ✅ Full (26 events, Beta) | ✅ | [codebuddy.ai/docs](https://www.codebuddy.ai/docs/cli/hooks) |
| [Letta Code](tools/letta-code/) | Letta | JSON | ⚠️ Deprecated (→ Mods; 11 events, exit 2 only) | ✅ | [docs.letta.com](https://docs.letta.com/reference/deprecated/hooks) |
| [Qoder CLI](tools/qoder-cli/) | Qoder (Alibaba) | JSON | ✅ Full (29 events) | ✅ | [docs.qoder.com](https://docs.qoder.com/en/cli/hooks) |
| [ZCode](tools/zcode/) | Z.ai (Zhipu) | JSON | ✅ Full (7 events; fail-open unless `onError:"deny"`) | ✅ | [github.com/zai-org/ZCode](https://github.com/zai-org/ZCode/blob/main/apps/zcode-cli/docs/usage/09-hooks.md) |
| [Freehand](tools/freehand/) | Microsoft | JSON | ⚠️ Partial (4 events, user-only; `pre_bash` fails closed) | ✅ | [github.com/microsoft/FreeHand](https://github.com/microsoft/FreeHand/blob/main/docs/config.md) |
| [Zed Agent](tools/zed-agent/) | Zed Industries | JSON | ❌ Not shipped (`tool_permissions` regex rules instead) | ✅ | [zed.dev/docs](https://zed.dev/docs/ai/tool-permissions) |
| [Open Interpreter](tools/open-interpreter/) | Open Interpreter | TOML/JSON | ✅ Full (Codex engine, 12 events) | ✅ | [openinterpreter.com/docs](https://www.openinterpreter.com/docs/terminal/config-reference) |

**Legend:** ✅ Full = shipped, documented hook system with blocking · ⚠️ = partial or workaround · ❌ = not available · ❓ = unknown

> **Notes:** Warp is primarily a GUI terminal app with an embedded agent (plus the interactive Warp Agent CLI; headless runs go through the legacy `oz` CLI) — included here as a borderline entry, not a pure install-anywhere CLI like the others. Amazon Q Developer CLI is superseded by Kiro CLI (security fixes only). Reasonix was archived on 2026-11-12. Cursor now carries the Grok Build brand. Continue was acquired by Cursor/Anysphere in June 2026; its GitHub repo is now read-only. Goose was donated by Block to the Agentic AI Foundation (Linux Foundation) in 2026. Cline, Kilo Code, Junie, Grok Build, Muse Code, DeepSeek Harness, jcode, and QM were added 2026-08-15 as a **doc-only pass** (sourced from official docs/GitHub, not yet sandbox live-verified like the earlier entries) — several are brand-new (DeepSeek Harness shipped 2 days prior as a v0.1 preview) so expect more ❓s than the older pages; see `_shared/source-audit.md`. Paseo (added 2026-09-10, doc-only) is an **orchestrator**, not a coding agent — it launches and supervises other agent CLIs, and is listed here because it has its own config file, lifecycle hooks, MCP server, and skills. Mistral Vibe, CodeBuddy Code, Letta Code, Qoder CLI, ZCode, Freehand, Zed Agent and Open Interpreter were added 2026-12-15 as a **doc-and-source pass** (official docs plus pinned source reads, not live-probed); Devin Desktop (ex-Windsurf) is folded into the Devin page. Codewhale, Reasonix, oh-my-pi, MiMo Code, Prime Agent, and Tau were added 2026-09-10 as a **live-verified pass** — all six were installed on the st3ve sandbox (Ubuntu 24.04) and driven through a real multi-step task against the OpenAI API; see each page's "Live Verification" section for what passed, what needed configuration, and what broke.
>
> **Azure SRE Agent** is a hosted Azure service (configured via the portal or REST API v2), not a local CLI — the "Config format" column reflects its YAML hook schema, and it has no local config file or terminal binary. Its hook surface is limited to `Stop` and `PostToolUse`.

---

## Quick Navigation

| Question | Go to |
|----------|-------|
| Which agents support activity X? | [`_shared/activity-agent-matrix.md`](_shared/activity-agent-matrix.md) |
| What are all of Agent Y's hooks/tools/config? | [`_shared/agent-tools-hooks-config.md`](_shared/agent-tools-hooks-config.md) |
| What is PreToolUse called in each tool? | [`_shared/hook-event-comparison.md`](_shared/hook-event-comparison.md) |
| Where does Tool Y store its config and skills? | [`_shared/config-file-locations.md`](_shared/config-file-locations.md) |
| Where does Tool Y configure MCP servers? | [`_shared/mcp-support.md`](_shared/mcp-support.md) |
| Can I switch off the built-in tools and use MCP tools instead? | [`_shared/mcp-tool-substitution.md`](_shared/mcp-tool-substitution.md) |
| Which pages still rely on community or inferred sources? | [`_shared/source-audit.md`](_shared/source-audit.md) |
| How do I write one hook that blocks correctly in every agent? | [`hook-engineering/`](hook-engineering/) |
| How do agent-specific tool names (`Bash` vs `run_shell_command` vs `execute_bash`...) map to a common taxonomy? | [`_shared/tool-normalization-map.md`](_shared/tool-normalization-map.md) |
| What did a session cost, and can I trust the tool's own number? | [`_shared/token-cost-accounting.md`](_shared/token-cost-accounting.md) |
| The agent runs in a hosted VM (Codex cloud, Claude Code on the web, Cursor cloud agents, Copilot, Replicas...) — what runs at boot, and which hook config does it load? | [`_shared/cloud-agent-environments.md`](_shared/cloud-agent-environments.md) |
| Do we track orchestration frameworks and SDKs too? | [`frameworks/README.md`](frameworks/README.md) |

---

## Frameworks & SDKs

These are tracked separately from the coding-agent matrices because they are developer frameworks/runtimes rather than end-user CLI agents with a shared hooks/config surface.

| Framework / SDK | Vendor | Notes | Docs |
|------|--------|-------|------|
| [LangGraph](frameworks/README.md#langgraph) | LangChain | Low-level stateful agent orchestration | https://github.com/langchain-ai/langgraph |
| [CrewAI](frameworks/README.md#crewai) | CrewAI, Inc. | Crews, flows, memory, guardrails | https://docs.crewai.com/ |
| [AutoGen](frameworks/README.md#autogen-stable) | Microsoft | Stable docs tracked instead of unverified "2.0" branding | https://microsoft.github.io/autogen/stable/ |
| [Mastra](frameworks/README.md#mastra) | Mastra | TypeScript agent/app framework | https://mastra.ai/ |
| [OpenAI Agents SDK](frameworks/README.md#openai-agents-sdk) | OpenAI | Agent runtime with handoffs, guardrails, MCP | https://openai.github.io/openai-agents-python/ |
| [Pydantic AI](frameworks/README.md#pydantic-ai) | Pydantic | Python agent framework with typed outputs | https://pydantic.dev/docs/ai/overview/ |
| [Claude Agent SDK](frameworks/README.md#claude-agent-sdk) | Anthropic | Official product name for the requested "Anthropic Agent SDK" | https://code.claude.com/docs/en/agent-sdk/overview |
| [Google ADK](frameworks/README.md#adk) | Google | Agent Development Kit | https://adk.dev/ |
| [Microsoft Agent Framework](frameworks/README.md#microsoft-agent-framework) | Microsoft | Direct successor to Semantic Kernel + AutoGen; Harness reached GA 2026-07-22, orchestration patterns reached 1.0 on 2026-07-08 | https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview |

---

## Repository Structure

```
.
├── README.md                          # Master index + comparative benchmarks
├── frameworks/
│   └── README.md                      # Sourced framework / SDK catalog
├── hook-engineering/
│   └── README.md                      # Writing one hook for every agent: deny/no-op/fail-mode matrix, double-fire map, installer + test patterns
├── tools/
│   └── <tool-name>/
│       └── README.md                 # Per-tool configuration & command references
├── _shared/
│   ├── activity-agent-matrix.md      # Capabilities matrix (natively supported tools)
│   ├── agent-tools-hooks-config.md   # Unified agent specifications & schemas
│   ├── source-audit.md               # Source coverage audit and unresolved gaps
│   ├── hook-event-comparison.md      # Cross-agent hook event name lookup
│   ├── mcp-support.md                # MCP client capabilities & transport settings
│   ├── mcp-tool-substitution.md      # Replacing built-ins with MCP tools: trust gates, disablement, headless behaviour
│   ├── tool-normalization-map.md     # Native tool names mapped to a common taxonomy
│   ├── token-cost-accounting.md      # Session cost and token reporting per tool
│   ├── cloud-agent-environments.md   # Hosted platforms: boot scripts + which hook config the cloud agent loads
│   └── config-file-locations.md      # Global/local paths & git-ignored overrides
└── _templates/
    └── tool-template.md              # Blueprint for documenting new developer tools
```

---

## Hook Event Cross-Reference

How the same lifecycle moment is named across tools:

| Lifecycle moment | Claude Code | Codex | Gemini CLI | GitHub Copilot | Kimi Code | Factory Droid | Cursor | Devin CLI | Pi Agent | Cline | Junie | Grok Build | jcode | Muse Code |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Before any tool | `PreToolUse` | `PreToolUse` | `BeforeTool` | `preToolUse` | `PreToolUse` | `PreToolUse` | `preToolUse` | `PreToolUse` | `tool.before.*` | `PreToolUse` | `PreToolUse` | `PreToolUse` | `pre_tool` | `PreToolUse` |
| After any tool | `PostToolUse` | `PostToolUse` | `AfterTool` | `postToolUse` | `PostToolUse` | `PostToolUse` | `postToolUse` | `PostToolUse` | `tool.after.*` | `PostToolUse` | `PostToolUse` | `PostToolUse` | `post_tool` | `PostToolUse` |
| After tool fails | `PostToolUseFailure` | — | — | `postToolUseFailure` | `PostToolUseFailure` | — | `postToolUseFailure` | — | — | — | — | `PostToolUseFailure` | — | `PostToolUseFailure` |
| Prompt submitted | `UserPromptSubmit` | `UserPromptSubmit` | `BeforeAgent` | `userPromptSubmitted` | `UserPromptSubmit` | `UserPromptSubmit` | `beforeSubmitPrompt` | `UserPromptSubmit` | — | `UserPromptSubmit` | `UserPromptSubmit` | `UserPromptSubmit` | — | `UserPromptSubmit` |
| Agent turn ends | `Stop` | `Stop` | `AfterAgent` | `agentStop` | `Stop` | `Stop` | `stop` | `Stop` | — | — | `Stop` | `Stop` | `turn_end` | `Stop` |
| Subagent starts | `SubagentStart` | `SubagentStart` | — | `subagentStart` | `SubagentStart` | — | `subagentStart` | — | — | — | — | `SubagentStart` | — | `SubagentStart` |
| Session starts | `SessionStart` | `SessionStart` | `SessionStart` | `sessionStart` | `SessionStart` | `SessionStart` | `sessionStart` | `SessionStart` | `session.created` | — | `SessionStart` | `SessionStart` | `session_start` | `SessionStart` |
| Session ends | `SessionEnd` | `SessionEnd` | `SessionEnd` | `sessionEnd` | `SessionEnd` | `SessionEnd` | `sessionEnd` | `SessionEnd` | `session.deleted` | `SessionShutdown` (CLI/SDK) | `SessionEnd` | `SessionEnd` | `session_end` | `SessionEnd` |
| Context compacted | `PreCompact` | `PreCompact` | `PreCompress` | `preCompact` | `PreCompact` | `PreCompact` | `preCompact` | `PreCompact` | — | — (`PreCompact` not wired) | — | `PreCompact` | — | `PreCompact` |
| Permission request | `PermissionRequest` | `PermissionRequest` | — | `permissionRequest` | `PermissionRequest` | — | — | `PermissionRequest` | — | — | `PermissionRequest` | `PermissionDenied` | — | `PermissionRequest` |
| LLM call | — | `PreModelRequest` / `PostModelRequest` | `BeforeModel` / `AfterModel` | — | — | — | — | — | — | — | — | — | — | `PreLLMCall` / `PostLLMCall` |
| Notification | `Notification` | — | `Notification` | `notification` | `Notification` | `Notification` | — | — | — | — | — | `Notification` | — | `Notification` |

---

## Blocking Mechanism Comparison

How each tool's `PreToolUse`-equivalent blocks a tool call:

| Tool | Block method | Stderr / reason goes to |
|------|-------------|------------------------|
| Claude Code | Exit 2, or nested `{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny"}}` stdout | LLM as context |
| Codex CLI | Exit 2 (stderr must be non-empty), or nested `hookSpecificOutput.permissionDecision:"deny"` stdout; legacy `{"decision":"block"}` still accepted. `ask` is unsupported and the call **runs** | LLM |
| GitHub Copilot | Flat `{"permissionDecision":"deny"}` stdout. Any non-zero exit or crash on `preToolUse` also denies; timeouts fail open | LLM (via `permissionDecisionReason`); on exit-code deny, only "hook errored" |
| Gemini CLI | Exit 2, or (preferred) exit 0 + flat `{"decision":"deny","reason":"…"}` | LLM |
| Factory Droid | Exit 2, or nested `hookSpecificOutput.permissionDecision:"deny"` stdout (flat is ignored) | LLM |
| Kimi Code | Exit 2, or nested `hookSpecificOutput.permissionDecision:"deny"` stdout | LLM |
| Cursor | Exit 2 (drops stdout JSON), or exit 0 + flat `{"permission":"deny"}`; `failClosed` option | LLM (via `agent_message`) |
| Hermes | Exit 2, or `{"action":"block","message":"..."}` stdout; fail-open unless `fail_closed` (plugin `pre_tool_call` fails closed) | LLM |
| Devin CLI | Exit 2 or `{"decision":"block"}` stdout | LLM |
| Kiro | Exit 2 | LLM |
| Pi Agent | Exit 2 | LLM |
| Azure SRE Agent | **No pre-tool block.** `PostToolUse` exit 2 or `{"decision":"block"}` only withholds the result after the command ran; reject with `reason` (`Stop`) | LLM (via `reason` / `additionalContext`) |
| Google Antigravity | Exit **0** + `{"decision":"deny","reason":"…"}` stdout. Exit 2 / any non-zero exit is an execution failure and **fails open** | LLM (via `reason`) |
| OpenCode | `throw new Error(reason)` inside `tool.execute.before` (V1) or `ctx.tool.hook("execute.before")` (V2) | LLM |

> Exit 2 is **not** a portable deny: it is ignored by Antigravity, drops the JSON message on Cursor, needs non-empty stderr on Codex, and hides the reason on Copilot. See [`hook-engineering/`](hook-engineering/) for the per-agent deny, "no opinion" and fail-mode matrix.

---

## Source Confidence Key

Each tool README labels sources:

| Label | Meaning |
|-------|---------|
| **[official]** | Published by the vendor on their own docs site |
| **[github]** | Vendor GitHub repo (README, source code) |
| **[official mirror]** | Vendor-maintained mirror of official docs |
| **[community]** | Community-maintained project (e.g., oh-my-pi) — may diverge from vendor |
| **[third-party]** | Non-vendor package index, mirror, or independently maintained page |
| **[press]** | News or press coverage, useful for release context but not normative product behavior |
| **[installer-src]** | Inferred from the installer scripts or directory structures |

---

## Contributing

See [`_templates/tool-template.md`](_templates/tool-template.md) for the standard page format.

When adding or updating a tool:
1. Source everything to an official URL — no guessing.
2. Mark uncertain items with ❓.
3. Use the `[official]` / `[github]` / `[community]` labels in the Sources table.
4. Update the master table in this README.
5. Update `_shared/agent-tools-hooks-config.md` with the agent's section.

---

## Data Sources & Disclaimer

The Hook Event Cross-Reference table and event counts in the Tools Covered table are sourced directly from each tool's official documentation at the time of last update. Hook APIs evolve rapidly — vendor docs are the authoritative source and should always be consulted before relying on counts or event names listed here. Entries marked ❓ could not be verified against live official documentation at the time of writing.

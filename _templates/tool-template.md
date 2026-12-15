# Tool Name

> One-line description of the tool.

**Vendor:** | **License:** | **Runtime:**

## Links

- Docs: 
- GitHub: 
- Changelog: 

---

## Installation

```sh
# install command
```

## Configuration Files

| File | Scope | Purpose |
|------|-------|---------|
| `~/.config/<tool>/config.json` | Global | User-level settings |
| `./<tool>.json` | Project | Project-level overrides |

## Instruction File

The agent reads natural-language instructions from: (e.g., `AGENTS.md`, `.tool/rules.md`)

## Hooks

> If no hook system exists, explain the workaround (MCP, rules, etc.) here.
>
> Exit 2 and `{"decision":"block"}` are **not** a portable deny. Record this agent's own contract below, from its official docs, and mark anything you only read in third-party code. Every field here feeds the matrices in [`hook-engineering/`](../hook-engineering/).

### Supported Events

| Event | When | Can Block? | How |
|-------|------|-----------|-----|
| `PreToolUse` | Before every tool call | ✅ / ❌ / ❓ | exit code and/or stdout shape that blocks |
| `PostToolUse` | After every tool call | ❌ | |

### Hook Input (stdin JSON)

```json
{
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": { "command": "..." },
  "session_id": "..."
}
```

Name the field paths this agent really uses. They differ: `tool_name` vs `toolName` vs `toolCall.name`, and `tool_input` vs `toolArgs` vs `toolCall.args`.

### Deny (exact shape)

Paste the smallest output that blocks a call, and say which family it is: nested `hookSpecificOutput.permissionDecision`, flat `permissionDecision`, flat `decision`, or Cursor-style `permission`. Say whether other families are ignored (the tool then runs).

```json
{ "hookSpecificOutput": { "hookEventName": "PreToolUse", "permissionDecision": "deny", "permissionDecisionReason": "Reason shown to the model" } }
```

### "No opinion" output

What to print to leave the decision to the agent's normal permissions: nothing, `{}`, or something else. Note whether an explicit `allow` skips the user's permission prompt.

### Exit codes and failure modes

| Case | What happens (blocks / runs / errors) |
|------|---------------------------------------|
| exit `0` | |
| exit `2` | |
| other non-zero exit | |
| crash / missing binary | |
| timeout (default + **unit**: s or ms) | |
| invalid JSON on stdout | |
| native fail-closed switch (e.g. `onFailure`, `failClosed`) | |

### Trust and loading

- Config paths (user, project, managed) and their precedence
- Trust gate before project hooks run (hash, fingerprint, folder trust, none)
- Other agents' hook files this agent also loads (e.g. `.claude/settings.json`), so the same hook fires twice
- Shell tool name as it appears in `tool_name` and in matchers

### Example Config

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "./hooks/validate.sh" }]
      }
    ]
  }
}
```

Use the matcher this agent's shell tool really matches; a matcher that never fires is a silent fail-open.

## Built-in Tools

| Tool | Description |
|------|-------------|
| `Bash` | Run shell commands |
| `Read` | Read file contents |
| `Write` | Write files |
| `Edit` | Patch files |

## MCP Support

Config location:

```json
{
  "mcpServers": {
    "my-server": { "command": "node", "args": ["./mcp/server.js"] }
  }
}
```

## Tool Substitution

> Can built-in tools be turned OFF in favor of MCP-provided ones — not just supplemented? See `_shared/mcp-tool-substitution.md` for the cross-tool reference and methodology.

- **Server trust**: does a project-declared MCP server auto-load, or need approval? Can a project-shared config file grant that trust, or only a user-local one?
- **Native tool disablement**: can built-ins be turned off so only MCP tools remain, or is MCP strictly additive?
- **MCP tool naming + permissioning**: what is a connected MCP tool called (e.g. `mcp__server__tool`)? How do you pre-allow it without an interactive prompt?
- **Headless behaviour**: what happens in CI/non-interactive mode when a tool call still needs approval — clean failure, hang, or silent auto-approve?

## Skills / Commands

- Skills location: 
- Format: 

## Agent / Subagent Configuration

## Notes

## Sources (Official)

| Topic | URL |
|-------|-----|
| Hooks | |
| Live probe (version, date) | |
| Config | |
| GitHub repo | |

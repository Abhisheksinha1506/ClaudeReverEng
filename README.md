# claude-code-internals

Reverse-engineered specifications of Claude Code's core systems, derived from static source analysis.

> These documents describe **observed internal architecture**, not Anthropic's public API. Implementation details may change without notice.

## Documents

| Doc | What it covers | Source files |
|---|---|---|
| [01 — Agentic loop](./01-agentic-loop.md) | `query()` / `queryLoop()` generator pipeline, state machine, turn anatomy, context compaction, tool dispatch concurrency | `query.ts`, `QueryEngine.ts`, `services/tools/toolOrchestration.ts` |
| [02 — Tool system](./02-tool-system.md) | `Tool<I,O,P>` interface (every method), BashTool permission layers, security validators, registry, result size management, MCP tool wrapping | `Tool.ts`, `tools/BashTool/`, `services/tools/` |
| [03 — Permission system](./03-permission-system.md) | Permission modes, `PermissionResult` discriminated union, `PermissionDecisionReason` type tree, rule sources and priority, working-dir scoping, YoloClassifier 2-stage flow, subagent inheritance | `types/permissions.ts`, `tools/BashTool/bashPermissions.ts`, `utils/permissions/` |
| [04 — MCP integration](./04-mcp-integration.md) | All 8 transport types, connection lifecycle, OAuth 2.0 + PKCE flow, XAA cross-app access, elicitation protocol (`-32042`), resource subscriptions, server approval, memoized connection cache | `services/mcp/client.ts`, `services/mcp/auth.ts`, `services/mcp/types.ts` |

## Key numbers

| Metric | Value |
|---|---|
| Total TypeScript | ~512,000 lines |
| Source files | 1,884 |
| Tools | 40+ |
| Feature flags | 80+ |
| MCP client | 3,348 lines |
| BashTool permission checker | 2,621 lines |
| Main loop (`query.ts`) | ~68,000 lines |

## Quick orientation

```
src/
├── main.tsx              CLI entry. Startup profiling, MDM reads, keychain prefetch, command registration.
├── QueryEngine.ts        Outer loop: file history, system prompt assembly, telemetry, abort.
├── query.ts              Inner loop: API streaming, tool dispatch, compact, token budget.
├── Tool.ts               Tool interface definition + ToolUseContext.
├── tools.ts              Tool registry: loads, filters, and exports the active tool set.
├── types/permissions.ts  All permission types (pure — no runtime deps).
├── services/mcp/
│   ├── client.ts         MCP client: connect, discover, call, reconnect.
│   ├── auth.ts           OAuth 2.0 / PKCE / XAA authentication.
│   └── types.ts          Server config schemas (Zod).
├── tools/BashTool/
│   ├── bashPermissions.ts 2,621-line permission checker with classifier integration.
│   └── bashSecurity.ts    20+ security validators for shell command analysis.
└── utils/hooks.ts        5,022-line hook system: PreToolUse, PostToolUse, Stop, Compact, etc.
```

## Feature flags of note

All flags are compile-time dead-code eliminated via `bun:bundle feature()`:

| Flag | What it gates |
|---|---|
| `KAIROS` | Alternate assistant mode |
| `COORDINATOR_MODE` | Top-level multi-agent orchestrator |
| `BASH_CLASSIFIER` | YoloClassifier in BashTool |
| `TRANSCRIPT_CLASSIFIER` | `auto` permission mode |
| `FORK_SUBAGENT` | Subagent forking in AgentTool |
| `REACTIVE_COMPACT` | Reactive context compaction strategy |
| `CONTEXT_COLLAPSE` | Structural context compression |
| `ANTI_DISTILLATION_CC` | Anti-training safeguard |
| `ULTRAPLAN` / `ULTRATHINK` | Extended planning/thinking modes |
| `MCP_SKILLS` | MCP-based skill system |
| `EXPERIMENTAL_SKILL_SEARCH` | Deferred tool loading via ToolSearch |

## Building from this

These specs are designed to support:

- **Re-implementation** — the interfaces are precise enough to build compatible alternatives
- **Extension** — understanding hook points, tool interface, and MCP integration for building plugins
- **Tooling** — static analysis, linting, or monitoring tools that understand the architecture
- **Research** — studying agentic loop design, permission system design, and multi-agent coordination

## Methodology

All documents produced by static analysis of the source tree. No runtime execution, no API calls, no instrumentation. Confidence is highest where types are explicit and lowest for runtime behaviour that depends on feature flag combinations and API responses.

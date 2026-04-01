# Agentic Loop — Deep Spec

Reverse-engineered from Claude Code source (`src/query.ts`, `src/QueryEngine.ts`, `src/services/tools/toolOrchestration.ts`).

---

## Overview

The agentic loop is a **two-layer generator pipeline**:

```
QueryEngine.ask()           ← outer: context, file history, telemetry, abort
  └─ query()                ← thin wrapper: command lifecycle tracking
       └─ queryLoop()       ← inner: the actual while(true) agent loop
            └─ runTools()   ← concurrent/serial tool dispatcher
```

All layers are `AsyncGenerator`s. The caller iterates the generator to consume a mixed stream of:

| Yielded type | Meaning |
|---|---|
| `StreamEvent` | Raw SSE chunks from the Anthropic API (text deltas, thinking blocks) |
| `RequestStartEvent` | `{ type: 'stream_request_start' }` — fired before each API call |
| `Message` | A fully-assembled user or assistant message to append to history |
| `TombstoneMessage` | A message that replaces/redacts a prior message |
| `ToolUseSummaryMessage` | Collapsed summary of completed tool calls |

The generator **returns** (not yields) a `Terminal` — a discriminated union describing why the loop exited.

---

## QueryParams — loop inputs

```typescript
type QueryParams = {
  messages: Message[]             // full conversation history
  systemPrompt: SystemPrompt      // assembled system prompt object
  userContext: Record<string, string>   // user-side context vars
  systemContext: Record<string, string> // system-side context vars
  canUseTool: CanUseToolFn        // permission gate — called per tool use
  toolUseContext: ToolUseContext   // tool registry + session state
  fallbackModel?: string          // if primary model fails, retry with this
  querySource: QuerySource        // 'repl' | 'subagent' | 'sdk' | ...
  maxOutputTokensOverride?: number
  maxTurns?: number               // iteration cap (default: unlimited)
  skipCacheWrite?: boolean
  taskBudget?: { total: number }  // API-side task_budget (beta: task-budgets-2026-03-13)
  deps?: QueryDeps                // injectable deps for testing
}
```

### Loop-local mutable state (`State`)

The loop body destructures `State` at the top of each iteration. `Continue` sites write a new `State` object to the `state` variable (not individual field assignments) — prevents partial-update bugs:

```typescript
type State = {
  messages: Message[]
  toolUseContext: ToolUseContext
  autoCompactTracking: AutoCompactTrackingState | undefined
  maxOutputTokensRecoveryCount: number
  hasAttemptedReactiveCompact: boolean
  maxOutputTokensOverride: number | undefined
  pendingToolUseSummary: Promise<ToolUseSummaryMessage | null> | undefined
  stopHookActive: boolean | undefined
  turnCount: number
  transition: Continue | undefined  // why the previous iteration continued
}
```

`transition` is `undefined` on the first iteration and carries the `Continue` reason on all subsequent iterations. Tests assert recovery paths via this field without inspecting message contents.

---

## Terminal exit reasons

`queryLoop` returns one of these — never throws for expected exits:

| Reason | When |
|---|---|
| `'completed'` | Model returned `stop_reason: 'end_turn'` with no tool calls |
| `'max_turns'` | `turnCount` exceeded `maxTurns` |
| `'aborted_streaming'` | `AbortController` fired during API stream |
| `'aborted_tools'` | `AbortController` fired during tool execution |
| `'hook_stopped'` | A stop hook returned `{ behavior: 'block' }` |
| `'stop_hook_prevented'` | Stop hook blocked completion |
| `'blocking_limit'` | Tool call count exceeded blocking threshold |
| `'model_error'` | Unrecoverable API error |
| `'image_error'` | Image too large or encoding failure |
| `'prompt_too_long'` | Context window exceeded and compact failed |

---

## Continue (loop back) reasons

When the loop doesn't exit, it continues with one of:

| Reason | What happened |
|---|---|
| `'next_turn'` | Normal: tool results collected, next API call |
| `'max_output_tokens_escalate'` | Hit `max_tokens`, bumped limit, retrying |
| `'reactive_compact_retry'` | Context too long, reactively compacted, retrying |
| `'stop_hook_blocking'` | Stop hook is blocking completion, looping |
| `'token_budget_continuation'` | Token budget triggered mid-generation continuation |

---

## Iteration anatomy

Each iteration of `while (true)`:

```
1.  Destructure State
2.  Start skill discovery prefetch (async, hidden under API call)
3.  yield { type: 'stream_request_start' }
4.  Build query config snapshot (statsig/session state, immutable per iteration)
5.  Start relevant memory prefetch (via `using` — disposed on all exit paths)
6.  ── Pre-API-call compact pipeline ──
    a. Apply snip (HISTORY_SNIP flag) — token-targeted message snipping
    b. Apply microcompact — collapses tool-use blocks above token threshold
    c. Apply context collapse (CONTEXT_COLLAPSE flag) — structural compression
    d. Check autoCompact threshold → if triggered: compact, rebuild messages, continue
7.  Configure task_budget remaining (post-compact adjustment)
8.  Call Anthropic API (streaming)
    - Yields StreamEvent tokens as they arrive
    - Accumulates tool_use blocks during stream
    - Handles thinking blocks (preserved across tool-use trajectories per spec)
9.  ── Post-stream processing ──
    a. Token budget check (TOKEN_BUDGET flag) — if near limit, inject budget message
    b. max_output_tokens recovery — if hit limit, escalate and retry (up to N times)
    c. Reactive compact check (REACTIVE_COMPACT flag)
    d. Image/PDF size validation
10. Dispatch tool calls via runTools()
    - Yields tool result messages as tools complete
    - Fires pre/post tool hooks
11. ── Stop decision ──
    a. If no tool calls → return Terminal('completed')
    b. If stop hook active → check stop hook result
    c. If max_turns reached → return Terminal('max_turns')
    d. Else → state = { ...nextState, transition: { reason: 'next_turn' } }
```

---

## Tool orchestration (`runTools`)

`runTools` partitions the tool-use blocks from a single assistant message into **batches** and executes them:

```
Batch partitioning rule:
  - read-only tools (isConcurrencySafe=true) → grouped into a concurrent batch
  - write tools → each becomes a serial batch (serialised with preceding batch)

Example: [ReadFile, ReadFile, BashWrite, ReadFile]
  → Batch 1: [ReadFile, ReadFile]  concurrent
  → Batch 2: [BashWrite]           serial
  → Batch 3: [ReadFile]            concurrent (new batch after serial)
```

Concurrency cap: `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` env var (default: 10).

For concurrent batches, context mutations (`contextModifier` callbacks) are **queued** and applied in tool-use-id order after all concurrent tools complete — prevents interleaving races.

### `isConcurrencySafe` determination

For each tool call:
1. Look up the `Tool` by name in the registry
2. `safeParse` the input against the tool's Zod schema
3. If parse succeeds → call `tool.isConcurrencySafe(parsedInput)`
4. If parse fails → treat as `false` (serial, conservative)

Each `Tool` implementation determines its own concurrency safety. `FileReadTool` → `true`. `BashTool` → `false` by default (unless the parsed command is a known read-only prefix).

---

## Context window management pipeline

Four strategies fire in order each iteration. They are not mutually exclusive:

### 1. Snip (`HISTORY_SNIP`)
Removes the oldest non-anchored messages when a token threshold is crossed. Targets a specific token count freed, not a fixed message count.

### 2. Microcompact
Collapses `tool_use` + `tool_result` block pairs above a token threshold into a single summarised `tool_use_summary` message. Two variants:
- **Standard**: calls the API to generate the summary
- **Cached** (`CACHED_MICROCOMPACT`): edits the prompt cache boundary instead of regenerating

### 3. Context collapse (`CONTEXT_COLLAPSE`)
Structural compression — reduces full conversation history to a condensed representation. Runs *before* autocompact so if collapse brings usage below the autocompact threshold, autocompact becomes a no-op and granular history is preserved.

### 4. Autocompact
Triggered when the context window usage exceeds a configured percentage threshold. Calls the summarisation pipeline (`buildPostCompactMessages`) to replace the message history with a compact summary. Fires `PreCompact` and `PostCompact` hooks. After compaction, `taskBudgetRemaining` is adjusted to account for token spend that the server can no longer see.

---

## QueryEngine

`QueryEngine` wraps `query()` and adds:

- **File history snapshotting** — takes a snapshot of modified files before the turn, diffs after
- **System prompt assembly** — calls `fetchSystemPromptParts()` (git status, claudeMd files, memory, injections)
- **GrowthBook refresh** — re-evaluates A/B flags if auth state changed
- **AbortController lifecycle** — creates per-turn abort controllers, wires to session abort
- **Telemetry** — `queryStarted` / `queryCompleted` events with token counts, model, duration
- **Error classification** — `categorizeRetryableAPIError` determines if errors are retryable
- **Transcript recording** — calls `recordTranscript` after every message append

The `ask()` export is the legacy surface; `QueryEngine` is the preferred class-based interface added later (comment: `It extracts the core logic from ask() into a standalone class`).

---

## Startup optimisation

The `main.tsx` entry point fires three parallel prefetches *before* any imports resolve:

```
profileCheckpoint('main_tsx_entry')   // marks entry for profiler
startMdmRawRead()                     // spawns plutil/reg query in parallel
startKeychainPrefetch()               // fires both macOS keychain reads in parallel
```

This eliminates ~65ms of sequential blocking that would otherwise happen inside `applySafeConfigEnvironmentVariables()` on every macOS startup.

---

## Key invariants

1. **Thinking blocks must be preserved** for the duration of an assistant trajectory — from the turn that produced them through any tool-use blocks and the following assistant message. The loop explicitly carries them across iterations.

2. **`stop_reason === 'tool_use'` is unreliable** (comment in source). The loop instead tracks whether any `tool_use` block arrived during streaming, regardless of `stop_reason`.

3. **`pendingToolUseSummary`** is a `Promise` carried in `State` across iterations. It's resolved and yielded before the next API call, not immediately on creation — this hides the summarisation latency behind tool execution.

4. **`taskBudgetRemaining`** is loop-local (not in `State`) because it must not be reset across the 7 `continue` sites. It accumulates across compaction boundaries.

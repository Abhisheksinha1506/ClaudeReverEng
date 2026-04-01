# Tool System — Deep Spec

Reverse-engineered from `src/Tool.ts`, `src/tools.ts`, `src/tools/BashTool/`, `src/services/tools/toolOrchestration.ts`, `src/services/tools/toolExecution.ts`.

---

## The `Tool<Input, Output, Progress>` interface

Every tool is a plain object satisfying this interface. No classes, no inheritance. `buildTool()` fills in defaults so callers always get defined values.

```typescript
type Tool<
  Input extends AnyObject = AnyObject,
  Output = unknown,
  P extends ToolProgressData = ToolProgressData,
> = {
  // ── Identity ──────────────────────────────────────────────────────────────
  readonly name: string
  aliases?: string[]              // backward-compat names the tool is also registered under
  searchHint?: string             // 3–10 word hint for ToolSearch keyword matching
  readonly shouldDefer?: boolean  // if true: not sent in initial prompt; requires ToolSearch first
  readonly alwaysLoad?: boolean   // if true: never deferred even when ToolSearch is enabled
  readonly strict?: boolean       // enables strict mode in the API tool spec

  // ── Schema ────────────────────────────────────────────────────────────────
  readonly inputSchema: Input                   // Zod schema — source of truth
  readonly inputJSONSchema?: ToolInputJSONSchema // for MCP tools that skip Zod
  outputSchema?: z.ZodType<unknown>

  // ── Execution ─────────────────────────────────────────────────────────────
  call(
    args: z.infer<Input>,
    context: ToolUseContext,
    canUseTool: CanUseToolFn,
    parentMessage: AssistantMessage,
    onProgress?: ToolCallProgress<P>,
  ): Promise<ToolResult<Output>>

  // ── Permission & validation ────────────────────────────────────────────────
  validateInput?(input: z.infer<Input>, context: ToolUseContext): Promise<ValidationResult>
  checkPermissions(input: z.infer<Input>, context: ToolUseContext): Promise<PermissionResult>
  preparePermissionMatcher?(input: z.infer<Input>): Promise<(pattern: string) => boolean>

  // ── Concurrency ────────────────────────────────────────────────────────────
  isConcurrencySafe(input: z.infer<Input>): boolean
  interruptBehavior?(): 'cancel' | 'block'  // what to do when user sends new message mid-run

  // ── Behaviour flags ────────────────────────────────────────────────────────
  isEnabled(): boolean
  isReadOnly(input: z.infer<Input>): boolean
  isDestructive?(input: z.infer<Input>): boolean  // irreversible ops: delete, overwrite, send
  isOpenWorld?(input: z.infer<Input>): boolean
  requiresUserInteraction?(): boolean
  isMcp?: boolean
  isLsp?: boolean
  inputsEquivalent?(a: z.infer<Input>, b: z.infer<Input>): boolean

  // ── Display metadata ──────────────────────────────────────────────────────
  userFacingName(input: Partial<z.infer<Input>> | undefined): string
  userFacingNameBackgroundColor?(input: ...): keyof Theme | undefined
  getActivityDescription?(input: ...): string | null  // spinner text e.g. "Reading src/foo.ts"
  getToolUseSummary?(input: ...): string | null       // compact view summary
  isSearchOrReadCommand?(input: ...): { isSearch: boolean; isRead: boolean; isList?: boolean }
  isTransparentWrapper?(): boolean  // if true: wrapper shows nothing; progress handler owns UI

  // ── Serialisation ─────────────────────────────────────────────────────────
  description(input, options): Promise<string>  // model-facing description (context-sensitive)
  prompt(options): Promise<string>              // additional prompt text injected into system prompt
  toAutoClassifierInput(input: z.infer<Input>): unknown  // compact repr for bash classifier
  mapToolResultToToolResultBlockParam(content: Output, toolUseID: string): ToolResultBlockParam
  backfillObservableInput?(input: Record<string, unknown>): void  // mutate for observers only

  // ── Storage ───────────────────────────────────────────────────────────────
  maxResultSizeChars: number  // if result exceeds this → persisted to disk, Claude gets a path

  // ── Misc ──────────────────────────────────────────────────────────────────
  getPath?(input: z.infer<Input>): string  // for tools that operate on a file path
  mcpInfo?: { serverName: string; toolName: string }  // present on all MCP tools
}
```

### `buildTool()` defaults

| Method | Default |
|---|---|
| `isReadOnly` | `() => false` |
| `isEnabled` | `() => true` |
| `isConcurrencySafe` | `() => false` |
| `userFacingName` | `() => tool.name` |

---

## Tool execution flow (per tool call)

```
1. findToolByName(tools, toolUse.name)
     → searches by name AND aliases
     → returns undefined for unknown tools → produces error tool result

2. tool.validateInput(input, context)
     → if fails: error result returned to model, no permission check

3. tool.checkPermissions(input, context)
     → returns PermissionResult (allow | ask | deny | passthrough)
     → 'ask'  → show permission dialog to user
     → 'deny' → error result to model
     → 'passthrough' → bubble up to parent agent

4. [if allowed] execute pre-tool hooks
     → executePreToolHooks() — async generator
     → hooks can block execution or modify input

5. tool.call(args, context, canUseTool, parentMessage, onProgress)
     → returns ToolResult<Output>

6. execute post-tool hooks
     → executePostToolHooks() — on success
     → executePostToolUseFailureHooks() — on error

7. tool.mapToolResultToToolResultBlockParam(output, toolUseId)
     → converts to API-compatible ToolResultBlockParam

8. Check maxResultSizeChars
     → if exceeded: persist to disk via applyToolResultBudget()
     → Claude receives truncated content + file path
```

---

## BashTool — permission system deep dive

`BashTool` has the most complex permission logic in the codebase: ~2,600 lines across `bashPermissions.ts` and `bashSecurity.ts`.

### Permission check layers (in order)

```
bashToolHasPermission(command, context)
  │
  ├─ 1. checkEarlyExitDeny()          — structural blocks (newlines in specific positions)
  │
  ├─ 2. checkSemanticsDeny()          — semantic rule: e.g. "cd" in subcommand position
  │
  ├─ 3. Mode-based pre-checks
  │      bypassPermissions → allow immediately
  │      plan mode → deny (no execution)
  │
  ├─ 4. bashToolCheckExactMatchPermission()
  │      → match against alwaysAllow rules exactly
  │      → match against alwaysDeny rules exactly
  │
  ├─ 5. stripSafeWrappers() → stripped command
  │      removes: timeout, env, sudo (if sudo rules allow), script wrappers
  │
  ├─ 6. bashToolCheckPermission() on stripped command
  │      → prefix-match against alwaysAllow / alwaysDeny rules
  │      → matchWildcardPattern for wildcard rules ("git *", "npm run *")
  │
  ├─ 7. checkSandboxAutoAllow()       — sandbox-specific allow (SANDBOX flag)
  │
  ├─ 8. Speculative classifier check  — pre-fetched in parallel if AUTO mode
  │      peekSpeculativeClassifierCheck() / consumeSpeculativeClassifierCheck()
  │
  ├─ 9. YoloClassifier (auto mode)    — 2-stage ML classifier
  │      Stage 1: fast check
  │      Stage 2: extended thinking (if stage 1 is uncertain)
  │      Result: { shouldBlock, reason, confidence, usage, durationMs, requestId, msgId }
  │
  └─ 10. Fallback: return 'ask' with suggested rules
```

### Security validators (bashSecurity.ts)

Each is an independent validation function returning `PermissionResult`. They run in order and the first `deny` or `ask` wins:

| Validator | What it catches |
|---|---|
| `validateEmpty` | Empty command |
| `validateIncompleteCommands` | Incomplete pipe/redirect (trailing `\|`, unclosed heredoc) |
| `validateSafeCommandSubstitution` | Unsafe `$(...)` or backtick substitution |
| `validateGitCommit` | `git commit` with suspicious `-m` content |
| `validateJqCommand` | `jq` with `system()` call |
| `validateShellMetacharacters` | Unescaped `;`, `&&`, `\|\|` inside quoted strings |
| `validateDangerousVariables` | `BINARY_HIJACK_VARS`: `LD_*`, `DYLD_*`, `PATH=` overrides |
| `validateDangerousPatterns` | Known destructive patterns |
| `validateRedirections` | Dangerous output redirections (`>` to sensitive paths) |
| `validateNewlines` | Embedded newlines used to inject commands |
| `validateCarriageReturn` | CR injection |
| `validateIFSInjection` | `IFS=` manipulation |
| `validateProcEnvironAccess` | `/proc/*/environ` reads |
| `validateMalformedTokenInjection` | Token boundary exploitation |
| `validateObfuscatedFlags` | Flag obfuscation via unicode/homoglyphs |
| `validateBackslashEscapedWhitespace` | Backslash-escaped whitespace in commands |
| `validateBackslashEscapedOperators` | Backslash-escaped shell operators |
| `validateBraceExpansion` | Brace expansion used for path traversal |
| `validateUnicodeWhitespace` | Unicode look-alike whitespace characters |

### Permission rule format

Rules are strings like:
- `"Bash(git *)"` — wildcard prefix match
- `"Bash(npm run test)"` — exact match
- `"Bash(git commit*)"` — trailing wildcard

Internally stored as `PermissionRuleValue = { toolName: string; ruleContent?: string }`.

`matchWildcardPattern` implements the matching. Rules with `ruleContent` match the command *after* stripping safe wrappers. This means `alwaysAllow: ["Bash(git *)"]` also allows `timeout 10 git status` (wrapper is stripped before matching).

### Speculative classifier check

When in `auto` mode, `BashTool` **pre-fires** the classifier before the user is prompted — so if the classifier runs while the permission dialog is open, auto-approval can happen with zero dialog time:

```
1. peekSpeculativeClassifierCheck() — check if conditions are right
2. startSpeculativeClassifierCheck() — fire classifier API call (async)
3. [permission dialog shown if needed]
4. consumeSpeculativeClassifierCheck() — await + apply result
5. clearSpeculativeChecks() — clean up on abort
```

---

## Tool registry

`tools.ts` exports `getTools(context)` which returns the active tool set. Selection is:

```
All tools → filter by isEnabled() → filter by feature flags → filter by platform
```

Key flag gates:
- `BASH_CLASSIFIER` — YoloClassifier enabled in BashTool
- `MCP_SKILLS` — SkillTool loaded from MCP
- `FORK_SUBAGENT` — subagent forking in AgentTool
- `WEB_BROWSER_TOOL` — WebBrowserTool
- `POWERSHELL_AUTO_MODE` — PowerShellTool auto-mode
- `EXPERIMENTAL_SKILL_SEARCH` — deferred tool loading via ToolSearch

When `EXPERIMENTAL_SKILL_SEARCH` is on, tools with `shouldDefer: true` are sent to the API with `defer_loading: true` and their full schema is omitted from the initial prompt. The model must call `ToolSearch` first to discover and load them.

---

## Tool result size management

Every tool has a `maxResultSizeChars` limit. When exceeded:

1. Full result is written to a temp file under the session's task output dir
2. Claude receives a truncated preview + the file path
3. Claude can call `FileReadTool` to get more content if needed

Special case: `FileReadTool` sets `maxResultSizeChars = Infinity` (never persisted) because persisting a file read would create a circular read loop.

---

## MCP tools

MCP tools are wrapped as `Tool` instances via `MCPTool`. Key differences:

- `isMcp: true`
- `mcpInfo: { serverName, toolName }` — original unprocessed names
- `inputJSONSchema` used instead of `inputSchema` (MCP defines its own JSON Schema)
- `isReadOnly` → always `false` (conservative; MCP tools don't declare this)
- `isConcurrencySafe` → always `false`
- Tool name in the registry: `mcp__<serverName>__<toolName>` (unless `CLAUDE_AGENT_SDK_MCP_NO_PREFIX` env var is set)
- `alwaysLoad: true` if `_meta['anthropic/alwaysLoad']` is set in the MCP tool definition

Elicitation (MCP's user-interaction protocol) is handled inside `MCPTool.call()`:
- If the tool call returns error code `-32042` (elicitation request), a dialog is shown
- The user response is sent back to the MCP server as a continuation

---

## Hook integration points

Tools are surrounded by 6 hook types:

| Hook | When | Can block? |
|---|---|---|
| `PreToolUse` | before `tool.call()` | yes — can deny execution |
| `PostToolUse` | after successful `tool.call()` | no |
| `PostToolUseFailure` | after failed `tool.call()` | no |
| `PermissionDenied` | when `checkPermissions` returns deny | no |
| `Stop` | when model requests end_turn | yes — can prevent completion |
| `PreCompact` / `PostCompact` | around context compaction | no |

Hooks are shell scripts or HTTP endpoints defined in `.claude/hooks/`. Each hook receives a JSON payload with tool name, input, context, and session info. Hook output (stdout) is parsed for structured responses.

---

## `backfillObservableInput`

Called on a **clone** of the tool input before it reaches observers (SDK stream, transcript, hooks, canUseTool). Used to add computed/legacy fields that the API doesn't need to see — mutating the API-bound input would break prompt cache.

Example use: BashTool backfills a `command_display` field derived from the raw `command` for display purposes.

---

## `toAutoClassifierInput`

Returns a compact representation of the tool call for the bash security classifier's transcript. This is what the classifier "sees" about each tool use. Return `''` to skip the tool in the classifier transcript entirely (used for tools with no security relevance, like `SleepTool`).

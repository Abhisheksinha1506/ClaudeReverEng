# Permission System — Deep Spec

Reverse-engineered from `src/types/permissions.ts`, `src/tools/BashTool/bashPermissions.ts`, `src/utils/permissions/`, `src/hooks/useCanUseTool.ts`.

---

## Architecture overview

The permission system is **multi-layer, additive, and statically typed with discriminated unions**. Every tool call produces a `PermissionResult` before execution. Results carry not just the decision but a full explanation chain (`PermissionDecisionReason`) traceable to the exact rule or mechanism that decided.

```
User action / model tool call
  │
  ├─ tool.validateInput()          ← schema + semantic validation (stops here on fail)
  │
  ├─ tool.checkPermissions()       ← tool-specific permission logic
  │    │
  │    ├─ Check mode (bypass/plan) ← fastest exit
  │    ├─ Check alwaysDeny rules   ← deny wins over allow
  │    ├─ Check alwaysAllow rules  ← allow without prompting
  │    ├─ Check alwaysAsk rules    ← force prompt regardless of mode
  │    ├─ Safety checks            ← hardcoded guards (path traversal, etc.)
  │    ├─ Hook-based checks        ← user scripts
  │    └─ Classifier (auto mode)   ← ML-based auto-approve/deny
  │
  ├─ canUseTool()                  ← session-level gate, fires hooks
  │
  └─ Decision: allow | ask | deny | passthrough
```

---

## Permission modes

```typescript
type ExternalPermissionMode = 'acceptEdits' | 'bypassPermissions' | 'default' | 'dontAsk' | 'plan'
type InternalPermissionMode = ExternalPermissionMode | 'auto' | 'bubble'
```

| Mode | Description |
|---|---|
| `default` | Ask before writes, bash, network. Reads auto-allowed. |
| `acceptEdits` | File writes auto-approved. Bash still asks. |
| `dontAsk` | All operations auto-approved. No interactive prompts. |
| `bypassPermissions` | Permission system entirely bypassed. Requires explicit flag. |
| `plan` | No execution. Agent may only read and plan. |
| `auto` | ML classifier decides allow/deny. No human in the loop unless classifier is uncertain. |
| `bubble` | Internal: passthrough to parent agent (subagent context). |

`auto` is gated by `TRANSCRIPT_CLASSIFIER` feature flag. It does not appear in `EXTERNAL_PERMISSION_MODES` — it cannot be set directly by users in settings.json; it requires the feature flag.

---

## PermissionResult

```typescript
type PermissionResult<Input> =
  | PermissionAllowDecision<Input>
  | PermissionAskDecision<Input>
  | PermissionDenyDecision
  | PermissionPassthroughDecision
```

### `allow`

```typescript
type PermissionAllowDecision<Input> = {
  behavior: 'allow'
  updatedInput?: Input              // tool input may be modified by the permission check
  userModified?: boolean            // true if a human edited the input during the dialog
  decisionReason?: PermissionDecisionReason
  toolUseID?: string
  acceptFeedback?: string           // shown to user after auto-accept
  contentBlocks?: ContentBlockParam[] // e.g. images pasted as accept feedback
}
```

### `ask`

```typescript
type PermissionAskDecision<Input> = {
  behavior: 'ask'
  message: string                   // shown in the permission dialog
  updatedInput?: Input
  decisionReason?: PermissionDecisionReason
  suggestions?: PermissionUpdate[]  // "add to alwaysAllow?" suggestions shown to user
  blockedPath?: string              // for path-violation asks: which path triggered
  metadata?: PermissionMetadata
  isBashSecurityCheckForMisparsing?: boolean  // blocks before splitCommand transforms the command
  pendingClassifierCheck?: PendingClassifierCheck  // if set, classifier runs while dialog is open
  contentBlocks?: ContentBlockParam[]
}
```

### `deny`

```typescript
type PermissionDenyDecision = {
  behavior: 'deny'
  message: string
  decisionReason: PermissionDecisionReason  // required on deny (not optional)
  toolUseID?: string
}
```

### `passthrough`

```typescript
type PermissionPassthroughDecision = {
  behavior: 'passthrough'
  message: string
  decisionReason?: PermissionDecisionReason
  suggestions?: PermissionUpdate[]
  blockedPath?: string
  pendingClassifierCheck?: PendingClassifierCheck
}
```

`passthrough` is the subagent signal: "I can't decide this — ask my parent." The leader agent (or the user) resolves it. Prevents subagents from silently bypassing permissions that the leader has configured.

---

## PermissionDecisionReason

Every `allow`, `ask`, or `deny` carries one of:

```typescript
type PermissionDecisionReason =
  | { type: 'rule';           rule: PermissionRule }
  | { type: 'mode';           mode: PermissionMode }
  | { type: 'classifier';     classifier: string; reason: string }
  | { type: 'hook';           hookName: string; hookSource?: string; reason?: string }
  | { type: 'safetyCheck';    reason: string; classifierApprovable: boolean }
  | { type: 'asyncAgent';     reason: string }
  | { type: 'sandboxOverride'; reason: 'excludedCommand' | 'dangerouslyDisableSandbox' }
  | { type: 'permissionPromptTool'; permissionPromptToolName: string; toolResult: unknown }
  | { type: 'subcommandResults'; reasons: Map<string, PermissionResult> }
  | { type: 'workingDir';     reason: string }
  | { type: 'other';          reason: string }
```

`safetyCheck.classifierApprovable`:
- `true` — for sensitive-file paths (`.claude/`, `.git/`, shell configs). The classifier can see context and approve.
- `false` — for Windows path bypass attempts, cross-machine bridge messages. Classifier cannot override.

---

## Rule system

### Rule structure

```typescript
type PermissionRule = {
  source: PermissionRuleSource
  ruleBehavior: PermissionBehavior   // 'allow' | 'deny' | 'ask'
  ruleValue: PermissionRuleValue
}

type PermissionRuleValue = {
  toolName: string      // e.g. 'Bash'
  ruleContent?: string  // e.g. 'git *'
}
```

### Rule sources (priority order, highest to lowest)

```typescript
type PermissionRuleSource =
  | 'policySettings'    // MDM / remote managed — cannot be overridden
  | 'flagSettings'      // environment variables
  | 'cliArg'            // --allow-tool, --deny-tool CLI flags
  | 'userSettings'      // ~/.claude/settings.json
  | 'projectSettings'   // .claude/settings.json in project root
  | 'localSettings'     // .claude/settings.local.json
  | 'session'           // runtime (user approved/denied in this session)
  | 'command'           // slash command (/permissions, etc.)
```

`deny` beats `allow` at equal priority. `policySettings` is always highest — MDM-set rules cannot be overridden by any user or project setting.

### Rule matching (BashTool)

Matching happens on the command **after** stripping safe wrappers:

```
strip: timeout <n> <cmd>
strip: env -i <vars> <cmd>
strip: sudo (when sudo rules allow)
strip: script -q /dev/null <cmd>
```

Then:
1. `bashToolCheckExactMatchPermission` — exact string match
2. `bashToolCheckPermission` — prefix/wildcard match via `matchWildcardPattern`
3. `filterRulesByContentsMatchingInput` — semantic filtering before pattern match

`matchWildcardPattern` supports:
- Exact: `"npm install"` matches `"npm install"` only
- Trailing wildcard: `"npm run *"` matches any `npm run <anything>`
- Prefix: `"git "` matches any `git` subcommand

---

## PermissionUpdate — rule modification operations

Permission dialogs offer "add to always allow" / "add to always deny". These are expressed as `PermissionUpdate` objects:

```typescript
type PermissionUpdate =
  | { type: 'addRules';     destination: PermissionUpdateDestination; rules: PermissionRuleValue[]; behavior: PermissionBehavior }
  | { type: 'replaceRules'; destination: PermissionUpdateDestination; rules: PermissionRuleValue[]; behavior: PermissionBehavior }
  | { type: 'removeRules';  destination: PermissionUpdateDestination; rules: PermissionRuleValue[]; behavior: PermissionBehavior }
  | { type: 'setMode';      destination: PermissionUpdateDestination; mode: ExternalPermissionMode }
  | { type: 'addDirectories';    destination: PermissionUpdateDestination; directories: string[] }
  | { type: 'removeDirectories'; destination: PermissionUpdateDestination; directories: string[] }

type PermissionUpdateDestination =
  | 'userSettings'
  | 'projectSettings'
  | 'localSettings'
  | 'session'
  | 'cliArg'
```

---

## Working directory permissions

An agent is scoped to a set of allowed directories (`additionalWorkingDirectories`). File operations outside this set produce a `PermissionResult` with `reason.type === 'workingDir'`.

```typescript
type AdditionalWorkingDirectory = {
  path: string
  source: WorkingDirectorySource  // same as PermissionRuleSource
}
```

The check runs before rule matching. A path outside allowed dirs always produces `ask` (or `deny` if `policySettings` restricts).

---

## ToolPermissionContext

Passed into every `checkPermissions` call. Immutable within a turn:

```typescript
type ToolPermissionContext = {
  readonly mode: PermissionMode
  readonly additionalWorkingDirectories: ReadonlyMap<string, AdditionalWorkingDirectory>
  readonly alwaysAllowRules: ToolPermissionRulesBySource  // source → string[]
  readonly alwaysDenyRules: ToolPermissionRulesBySource
  readonly alwaysAskRules: ToolPermissionRulesBySource
  readonly isBypassPermissionsModeAvailable: boolean
  readonly strippedDangerousRules?: ToolPermissionRulesBySource  // rules removed by policy
  readonly shouldAvoidPermissionPrompts?: boolean  // non-interactive mode
  readonly awaitAutomatedChecksBeforeDialog?: boolean  // wait for classifier before showing dialog
  readonly prePlanMode?: PermissionMode  // the mode active before entering plan mode
}
```

---

## Bash classifier (YoloClassifier) — deep dive

The classifier is a two-stage pipeline that runs in `auto` mode.

### Input

The classifier receives a **compressed transcript** of recent tool calls. `toAutoClassifierInput()` on each tool produces its contribution. For BashTool: the raw command string. For FileEditTool: `"<path>: <new content>"`. Tools with no security relevance return `''` (excluded from transcript).

### Stage 1 (fast)

- Sends the transcript + command to the API with a tight token budget
- Returns: `{ shouldBlock: boolean; reason: string; confidence: 'high' | 'medium' | 'low' }`
- If `confidence === 'high'` → decision is final
- If `confidence !== 'high'` → Stage 2 runs

### Stage 2 (thinking)

- Same transcript, but with extended thinking enabled
- Returns same shape but with fuller reasoning
- Always final

### Result shape

```typescript
type YoloClassifierResult = {
  thinking?: string
  shouldBlock: boolean
  reason: string
  unavailable?: boolean
  transcriptTooLong?: boolean     // deterministic — same transcript = same error; fall back to prompt
  model: string
  usage?: ClassifierUsage
  durationMs?: number
  promptLengths?: { systemPrompt: number; toolCalls: number; userPrompts: number }
  errorDumpPath?: string          // set when unavailable due to API error
  stage?: 'fast' | 'thinking'    // which stage produced the final decision
  stage1Usage?: ClassifierUsage
  stage1DurationMs?: number
  stage1RequestId?: string        // req_xxx — for server-side api_usage log joins
  stage1MsgId?: string            // msg_xxx — for classifier prompt/completion joins
  stage2Usage?: ClassifierUsage
  stage2DurationMs?: number
  stage2RequestId?: string
  stage2MsgId?: string
}
```

The `requestId` / `msgId` fields exist specifically to enable server-side analytics joins between the classifier's API calls and the tool-use decisions.

### Speculative prefetch

`BashTool` pre-fires the classifier before the user sees the permission dialog:

```
[model requests bash tool] → start classifier (async)
                           → [if ask: show dialog in parallel]
                           → consume classifier result when dialog is closed
                           → if classifier approved: auto-close dialog
```

This gives zero-latency classifier decisions in the common case where the dialog open time is longer than classifier latency.

### `transcriptTooLong` fallback

If the classifier call returns `transcriptTooLong`, the system **falls back to the normal permission prompt** rather than fail-closed. This is documented as deterministic — retrying with the same transcript will always produce the same error.

---

## Hook-based permission checks

Hooks (shell scripts or HTTP endpoints) can participate in permission decisions:

- `PreToolUse` hooks receive the tool name and input
- If a hook exits with code `2` → deny (with hook's stdout as reason)
- If a hook exits with code `0` → allow (unconditionally, even if rules would deny)
- If a hook exits with non-zero (not 2) → ask (hook's stdout shown in dialog)

Hook decisions produce `reason.type === 'hook'` with `hookName` and `hookSource`.

`shouldSkipHookDueToTrust()` — hooks are skipped for certain trusted device/session configurations. MDM can also disable hooks via `policySettings`.

---

## `canUseTool` — session-level gate

`canUseTool: CanUseToolFn` is threaded through the entire agent loop. It wraps `checkPermissions` with:

1. Abort signal check (short-circuit if aborted)
2. Call `tool.checkPermissions(input, context)`
3. Fire `executePreToolHooks` → may modify result
4. If `ask` → show interactive dialog
5. If user approves in dialog → `allow` with `userModified: true`
6. If user denies in dialog → `deny`
7. Record decision for telemetry

In non-interactive mode (`shouldAvoidPermissionPrompts: true`), `ask` decisions are converted to `deny` automatically.

---

## Subagent permission inheritance

Subagents inherit the leader's `ToolPermissionContext` by default. The `leaderPermissionBridge.ts` module handles synchronisation between the leader process and in-process subagents.

Key design: subagents can **escalate** permission decisions to `passthrough`, which the leader resolves. They cannot **downgrade** the leader's policy (a subagent cannot grant itself permissions the leader doesn't have).

The `permissionSync.ts` module keeps rule sets synchronised when the user modifies rules during a session with active subagents.

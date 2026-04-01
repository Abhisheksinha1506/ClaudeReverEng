# MCP Integration — Deep Spec

Reverse-engineered from `src/services/mcp/client.ts` (3,348 lines), `src/services/mcp/auth.ts` (2,465 lines), `src/services/mcp/types.ts`, `src/tools/MCPTool/`, `src/services/mcp/elicitationHandler.ts`.

---

## Architecture overview

```
Claude Code ──connects──► MCP servers ──exposes──► tools / resources / prompts
                │
                ├─ stdio transport     (local processes)
                ├─ SSE transport       (HTTP server-sent events)
                ├─ StreamableHTTP      (HTTP request/response, session-based)
                ├─ WebSocket           (ws://)
                ├─ sse-ide             (internal: VS Code / JetBrains)
                ├─ ws-ide              (internal: IDE WebSocket variant)
                ├─ claudeai-proxy      (internal: claude.ai proxied servers)
                └─ sdk                 (internal: native SDK server)
```

Each connected MCP server is a **memoized client**. Reconnection clears the memo cache and recreates the client. Connection state is tracked per-server in `AppState`.

---

## Server configuration types

All 8 transport types are discriminated on the `type` field:

```typescript
// Local subprocess (stdin/stdout)
type McpStdioServerConfig = {
  type: 'stdio'
  command: string
  args?: string[]
  env?: Record<string, string>
  cwd?: string
  timeoutMs?: number
  authServerMetadataUrl?: string  // for servers that require OAuth
  xaa?: McpXaaConfig              // Cross-App Access config
}

// HTTP Server-Sent Events
type McpSSEServerConfig = {
  type: 'sse'
  url: string
  headers?: Record<string, string>
  headersHelper?: string  // shell command that outputs headers as JSON
  oauth?: McpOAuthConfig
}

// HTTP StreamableHTTP (session-based)
type McpHTTPServerConfig = {
  type: 'http'
  url: string
  headers?: Record<string, string>
  headersHelper?: string
  oauth?: McpOAuthConfig
}

// WebSocket
type McpWebSocketServerConfig = {
  type: 'ws'
  url: string
  headers?: Record<string, string>
  headersHelper?: string
}

// Internal types (not user-configurable)
type McpSSEIDEServerConfig = { type: 'sse-ide'; url: string; ideName: string; ideRunningInWindows?: boolean }
type McpWebSocketIDEServerConfig = { type: 'ws-ide'; url: string; ideName: string; authToken?: string; ideRunningInWindows?: boolean }
type McpSdkServerConfig = { type: 'sdk'; name: string }
type McpClaudeAIProxyServerConfig = { type: 'claudeai-proxy'; url: string; id: string }
```

`ScopedMcpServerConfig` wraps any of these with:
```typescript
{ scope: ConfigScope; pluginSource?: string }
```
`pluginSource` is the plugin identity string (`'slack@anthropic'`) — stashed at config-build time so channel gates don't have to race `AppState.plugins.enabled` hydration.

---

## Connection lifecycle

### `connectToServer(name, config)` → memoized

```
1. Read transport config
2. Build transport (see transport selection below)
3. Create MCP SDK Client
4. Register capability handlers:
   - ListRootsRequest → returns cwd as a root
   - ElicitRequest → default handler returns 'cancel' (overridden per tool call)
5. client.connect(transport)
6. Discover: tools, resources, prompts via list* calls
7. Register ide_connected notification (for IDE transports)
8. Set up error handler → connection failure recovery
9. Return { type: 'connected', client, tools, resources, prompts }
```

On failure: returns `{ type: 'failed', error }` — never throws. Callers check the type.

### Transport selection

```typescript
switch (config.type) {
  case 'stdio':      → StdioClientTransport (spawns subprocess)
  case 'sse':        → SSEClientTransport (with optional OAuth auth provider)
  case 'sse-ide':    → SSEClientTransport (IDE variant, no OAuth)
  case 'ws-ide':     → WebSocketTransport (IDE variant)
  case 'http':       → StreamableHTTPClientTransport (with optional OAuth)
  case 'ws':         → WebSocketTransport
  case 'sdk':        → sdk transport (in-process)
  case 'claudeai-proxy': → StreamableHTTPClientTransport (proxied through claude.ai)
}
```

For `sse` and `http` with `oauth` config: the transport is constructed with a `ClaudeAuthProvider` that handles token injection and refresh.

### Reconnection

Two reconnection triggers:

1. **404 with `session-not-found`** (StreamableHTTP): server expired the session. Clear memo cache → reconnect with fresh session ID.

2. **Consecutive SSE errors**: the SDK has its own SSE reconnect loop (default `maxRetries: 2`). After exhaustion (`"Maximum reconnection attempts"` in error message), `closeTransportAndRejectPending` is called → memo cache cleared → next operation triggers reconnect.

For IDE transports (`sse-ide`): reconnects are tracked with consecutive-error counting. Bridge detects IDE becoming inactive and triggers reconnection via close.

### `ensureConnectedClient`

```typescript
async function ensureConnectedClient(client: MCPServerConnection): Promise<ConnectedMCPClient>
```

Guarantee pattern used before every tool/resource call:
1. If `client.type === 'connected'` and no config change → return as-is
2. Else → `connectToServer(client.name, client.config)` → check type → throw on failure

---

## Tool registration

After connection, MCP tools are wrapped as `Tool` instances and registered in the agent's tool list:

```
MCPTool wrapper:
  name        = "mcp__<serverName>__<toolName>"  (or unprefixed in SDK mode)
  isMcp       = true
  mcpInfo     = { serverName, toolName }         (original names, always present)
  inputSchema = JSON Schema from MCP (not Zod)
  alwaysLoad  = _meta['anthropic/alwaysLoad'] ?? false
  shouldDefer = opposite of alwaysLoad (when ToolSearch is enabled)
```

Tool description is passed through from the MCP server's tool definition. No transformation.

---

## Tool call flow

```
MCPTool.call(args, context, canUseTool, parentMessage, onProgress)
  │
  ├─ ensureConnectedClient(server)   ← reconnect if needed
  │
  ├─ callMcpToolWithElicitation(client, toolName, args, handlers)
  │    │
  │    ├─ client.callTool({ name, arguments: args })
  │    │    → returns: { content: [...], isError?: boolean }
  │    │
  │    ├─ [if error code -32042: UrlElicitationRequired]
  │    │    → extract elicitation objects from error.data.elicitations
  │    │    → call handlers.handleUrlElicitation(params)
  │    │    → retry tool call with same args (up to MAX_URL_ELICITATION_RETRIES)
  │    │
  │    └─ return content blocks
  │
  ├─ Handle rich output (MCP_RICH_OUTPUT flag)
  │    → resource links in content → fetched and inlined
  │
  └─ Return ToolResult
```

### Elicitation (`-32042`)

When a tool call fails with error code `-32042`, the server is requesting user interaction (OAuth redirect, device code, user confirmation, etc.):

```typescript
// Server returns:
{ code: -32042, data: { elicitations: [{ elicitationId, type, ... }] } }

// Claude Code:
1. Extracts the elicitation params
2. Calls the registered elicitation handler
3. Shows the appropriate UI (OAuth redirect, input dialog, etc.)
4. Waits for user completion
5. Retries the tool call — the server reads the completed auth state
```

The elicitation handler can also be registered at the transport level (for proactive auth, before any tool call fails).

---

## OAuth 2.0 + PKCE flow (`ClaudeAuthProvider`)

```
performMCPOAuthFlow(serverName, serverConfig)
  │
  ├─ 1. fetchAuthServerMetadata(serverConfig.oauth.authServerMetadataUrl)
  │       → RFC 8414 /.well-known/oauth-authorization-server
  │       → Falls back to: discoverOAuthServerInfo() (OIDC discovery)
  │
  ├─ 2. Dynamic client registration (if no client_id stored)
  │       → POST /register with OAuthClientMetadata
  │       → Stores client_id, client_secret in secure storage
  │
  ├─ 3. Build PKCE challenge
  │       → code_verifier = random bytes (base64url)
  │       → code_challenge = SHA-256(code_verifier) (base64url)
  │
  ├─ 4. Start local redirect server (random port)
  │       → Listens for authorization callback
  │
  ├─ 5. Open browser to authorization URL
  │       → includes: client_id, redirect_uri, scope, state, code_challenge
  │
  ├─ 6. Receive callback → extract code
  │
  ├─ 7. Token exchange (POST /token)
  │       → grant_type: authorization_code
  │       → code, code_verifier, redirect_uri, client_id
  │       → returns: access_token, refresh_token, expires_in
  │
  └─ 8. Store tokens in secure storage (keychain on macOS, credential store on Windows)
```

Token refresh:
```
1. Try sdkRefreshAuthorization(refreshToken, ...)
2. On 'invalid_grant' / 'token_expired' / 'invalid_refresh_token' → invalidate tokens
3. On invalidation → trigger full PKCE flow (start from step 3)
```

Slack normalisation: Slack returns HTTP 200 for all OAuth responses (including errors). `normalizeOAuthErrorBody()` detects `{ error: ... }` bodies and converts them to proper 400 responses before the SDK sees them.

### XAA — Cross-App Access

A single IdP login is shared across all XAA-configured MCP servers:

```
Configure once:  claude mcp xaa setup --issuer <url> --client-id <id> --client-secret <secret>
Per-server:      oauth: { xaa: true }
```

Flow:
1. Acquire `id_token` from the IdP (cached in keychain by issuer)
2. For each MCP server: exchange `id_token` for server-specific access token
3. Token exchange uses the AS endpoint discovered from `authServerMetadataUrl`

XAA servers can silently re-auth using the cached `id_token` even without a stored `access_token` or `refresh_token`. The `hasMcpDiscoveryButNoToken` check skips the "missing token" warning for XAA servers.

### Step-up detection

When an API call returns `HTTP 401` with a `scope` that differs from the currently authorised scope, `wrapFetchWithStepUpDetection` intercepts it and re-initiates the PKCE flow with the elevated scope. The elevated scope is persisted before `redirectToAuthorization` is called, because the redirect causes a process boundary that would lose in-memory state.

---

## Resources

MCP resources are fetched separately from tools:

```typescript
// ListResources
client.listResources() → { resources: [{ uri, name, description, mimeType }] }

// ReadResource
client.readResource({ uri }) → { contents: [{ uri, text?, blob?, mimeType }] }
```

Exposed as `ListMcpResourcesTool` and `ReadMcpResourceTool` in the agent's tool set.

Resource subscriptions: if `capabilities.resources.subscribe` is true after connection, the client can subscribe to resource change notifications (`logMCPDebug` records this).

---

## Prompts

MCP prompts are discoverable but handled differently from tools — they are injected as slash commands rather than agent tools:

```
client.listPrompts() → { prompts: [...] }
getMcpToolsCommandsAndResources() → { commands: SlashCommand[], ... }
```

Each MCP prompt becomes a slash command the user can invoke from the REPL.

---

## `headersHelper`

For `sse`, `http`, and `ws` transports, `headersHelper` is a shell command that outputs additional headers as JSON. It's evaluated at connection time (not per-request), so it's suitable for token refresh commands that are slow but not session-per-request:

```json
{
  "type": "sse",
  "url": "https://my-mcp-server.example.com",
  "headersHelper": "aws-credentials-helper --profile my-profile"
}
```

The command's stdout is parsed as `Record<string, string>` and merged with any static `headers`.

---

## Server approval flow

Project-scoped MCP servers (from `.claude/mcp.json`) require one-time user approval before connecting. `handleMcpjsonServerApprovals(root)` shows the approval dialog and persists the decision.

Approved servers are stored in `projectSettings`. Unapproved servers are not connected and not listed in the tool registry.

---

## Connection cache architecture

`connectToServer` is memoized by `(name, configFingerprint)`. The fingerprint is a hash of the serialised server config. When config changes (detected by `hasMcpConfigChanged`), the memo cache is invalidated and the next call reconnects.

The cache is bounded (`LRU`, bounded to prevent unbounded growth with many MCP servers). Cache entries are cleared on:
- Config change
- Authentication failure requiring re-auth
- Session expiry (404 from StreamableHTTP)
- SSE reconnection exhaustion
- Explicit `disconnectFromMcpServer()` call

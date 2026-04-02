# Outer Loop Orchestration

## Introduction

The outer loop orchestration in QueryEngine.ts manages the high-level coordination of Claude Code's execution flow. This layer handles session management, system prompt assembly, tool registry management, and the delegation to the inner execution loop.

## Session Management

### Session Lifecycle
```typescript
// Session state management
interface SessionState {
  sessionId: string;
  userId?: string;
  startTime: Date;
  lastActivity: Date;
  conversationHistory: Message[];
  toolStates: Record<string, ToolState>;
  userPreferences: UserPreferences;
  featureFlags: FeatureFlags;
  mcpConnections: MCPConnection[];
}
```

### Session Persistence
```typescript
// Session restoration workflow
async function restoreSession(sessionId: string): Promise<SessionState> {
  // 1. Load session metadata
  const sessionData = await loadSessionFromStorage(sessionId);
  
  // 2. Validate session integrity
  if (!validateSessionIntegrity(sessionData)) {
    throw new SessionCorruptionError(sessionId);
  }
  
  // 3. Re-establish connections
  const mcpConnections = await reestablishMCPConnections(
    sessionData.mcpConnections
  );
  
  // 4. Restore tool states
  const toolStates = await restoreToolStates(sessionData.toolStates);
  
  // 5. Apply feature flag updates
  const updatedFlags = applyFeatureFlagUpdates(sessionData.featureFlags);
  
  return {
    ...sessionData,
    mcpConnections,
    toolStates,
    featureFlags: updatedFlags
  };
}
```

### Session Mode Matching
```typescript
// Coordinator mode session compatibility
export function matchSessionMode(
  sessionMode: 'coordinator' | 'normal' | undefined,
): string | undefined {
  if (!sessionMode) return undefined;
  
  const currentIsCoordinator = isCoordinatorMode();
  const sessionIsCoordinator = sessionMode === 'coordinator';
  
  if (currentIsCoordinator === sessionIsCoordinator) {
    return undefined;
  }
  
  // Environment variable switching for mode consistency
  if (sessionIsCoordinator) {
    process.env.CLAUDE_CODE_COORDINATOR_MODE = '1';
  } else {
    delete process.env.CLAUDE_CODE_COORDINATOR_MODE;
  }
  
  logEvent('tengu_coordinator_mode_switched', {
    to: sessionMode as AnalyticsMetadata
  });
  
  return sessionIsCoordinator
    ? 'Entered coordinator mode to match resumed session.'
    : 'Exited coordinator mode to match resumed session.';
}
```

## System Prompt Assembly

### Prompt Construction Pipeline
```typescript
// Multi-layered prompt building
async function buildSystemPrompt(context: QueryContext): Promise<SystemPrompt> {
  const promptParts = await Promise.all([
    fetchBaseSystemPrompt(),
    generateToolContext(context.tools),
    generateUserContext(context.userPreferences),
    generateMCPContext(context.mcpConnections),
    generateCoordinatorContext(context),
    generateMemoryContext(context)
  ]);
  
  return combinePromptParts(promptParts);
}
```

### Tool Context Generation
```typescript
// Tool capability descriptions
async function generateToolContext(tools: Tools): Promise<string> {
  const toolDescriptions = Object.entries(tools).map(([name, tool]) => 
    `## ${tool.name}\n${tool.description}\nInput schema: ${JSON.stringify(tool.inputSchema)}`
  );
  
  return `# Available Tools\n\n${toolDescriptions.join('\n\n')}`;
}
```

### Coordinator Context (Feature-Gated)
```typescript
// Coordinator mode specific context
function getCoordinatorUserContext(
  mcpClients: ReadonlyArray<{ name: string }>,
  scratchpadDir?: string,
): { [k: string]: string } {
  if (!isCoordinatorMode()) return {};
  
  // Worker tool configuration
  const workerTools = isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)
    ? [BASH_TOOL_NAME, FILE_READ_TOOL_NAME, FILE_EDIT_TOOL_NAME].sort().join(', ')
    : Array.from(ASYNC_AGENT_ALLOWED_TOOLS)
        .filter(name => !INTERNAL_WORKER_TOOLS.has(name))
        .sort().join(', ');
  
  let content = `Workers spawned via ${AGENT_TOOL_NAME} tool have access to these tools: ${workerTools}`;
  
  // MCP server information
  if (mcpClients.length > 0) {
    const serverNames = mcpClients.map(c => c.name).join(', ');
    content += `\nAvailable MCP servers: ${serverNames}`;
  }
  
  // Scratchpad directory (feature-gated)
  if (scratchpadDir && isScratchpadGateEnabled()) {
    content += `\nScratchpad directory: ${scratchpadDir}`;
  }
  
  return { coordinatorContext: content };
}
```

## Tool Registry Management

### Dynamic Tool Loading
```typescript
// Comprehensive tool assembly
async function assembleToolPool(): Promise<Tools> {
  const toolSources = await Promise.all([
    loadCoreTools(),
    loadMCPTools(),
    loadPluginTools(),
    loadFeatureGatedTools(),
    loadBuiltinAgentTools()
  ]);
  
  return mergeAndValidateTools(toolSources);
}
```

### Core Tool Loading
```typescript
// Essential tool registration
function loadCoreTools(): Tools {
  return {
    [BashTool.name]: BashTool,
    [FileEditTool.name]: FileEditTool,
    [FileReadTool.name]: FileReadTool,
    [FileWriteTool.name]: FileWriteTool,
    [WebFetchTool.name]: WebFetchTool,
    [GlobTool.name]: GlobTool,
    [NotebookEditTool.name]: NotebookEditTool
  };
}
```

### Feature-Gated Tool Loading
```typescript
// Conditional tool registration based on feature flags
function loadFeatureGatedTools(): Tools {
  const gatedTools: Tools = {};
  
  // Assistant mode tools
  if (feature('KAIROS')) {
    gatedTools[SendUserFileTool.name] = SendUserFileTool;
    gatedTools[PushNotificationTool.name] = PushNotificationTool;
  }
  
  // Agent trigger tools
  if (feature('AGENT_TRIGGERS')) {
    gatedTools[CronCreateTool.name] = CronCreateTool;
    gatedTools[CronDeleteTool.name] = CronDeleteTool;
    gatedTools[CronListTool.name] = CronListTool;
    gatedTools[RemoteTriggerTool.name] = RemoteTriggerTool;
  }
  
  // Monitoring tools
  if (feature('MONITOR_TOOL')) {
    gatedTools[MonitorTool.name] = MonitorTool;
  }
  
  // Proactive tools
  if (feature('PROACTIVE') || feature('KAIROS')) {
    gatedTools[SleepTool.name] = SleepTool;
  }
  
  return gatedTools;
}
```

### MCP Tool Integration
```typescript
// Dynamic MCP tool discovery and registration
async function loadMCPTools(): Promise<Tools> {
  const connections = await getActiveMCPConnections();
  const mcpTools: Tools = {};
  
  for (const connection of connections) {
    try {
      const tools = await connection.client.listTools();
      
      for (const tool of tools.tools) {
        const mcpTool = new MCPTool(tool, connection.client, connection.config);
        mcpTools[tool.name] = mcpTool;
      }
    } catch (error) {
      logMCPError('Failed to load tools from MCP server', error);
    }
  }
  
  return mcpTools;
}
```

## Telemetry and Analytics

### Query Lifecycle Tracking
```typescript
// Comprehensive telemetry collection
class QueryTelemetry {
  private queryId: string;
  private startTime: Date;
  private checkpoints: Map<string, number> = new Map();
  
  constructor(queryId: string) {
    this.queryId = queryId;
    this.startTime = new Date();
  }
  
  checkpoint(name: string): void {
    const elapsed = Date.now() - this.startTime.getTime();
    this.checkpoints.set(name, elapsed);
  }
  
  recordToolUsage(toolName: string, duration: number): void {
    logEvent('tool_usage', {
      queryId: this.queryId,
      toolName,
      duration,
      timestamp: new Date()
    });
  }
  
  recordCompletion(result: QueryResult): void {
    const totalTime = Date.now() - this.startTime.getTime();
    
    logEvent('query_completed', {
      queryId: this.queryId,
      totalTime,
      checkpoints: Object.fromEntries(this.checkpoints),
      tokenCount: result.usage?.totalTokens || 0,
      toolCount: result.toolCalls?.length || 0,
      success: !result.error
    });
  }
}
```

### Performance Profiling
```typescript
// Startup performance measurement
function profileCheckpoint(name: string): void {
  if (process.env.NODE_ENV === 'development') {
    console.log(`[PROFILE] ${name}: ${Date.now() - startupTime}ms`);
  }
  
  // Send to analytics service
  logEvent('profile_checkpoint', {
    checkpoint: name,
    elapsed: Date.now() - startupTime,
    sessionId: getSessionId()
  });
}
```

## Memory and State Management

### Memory System Integration
```typescript
// Memory context assembly
async function generateMemoryContext(context: QueryContext): Promise<string> {
  const memoryPrompt = await loadMemoryPrompt();
  const attachments = await getAttachmentMessages();
  
  if (memoryPrompt || attachments.length > 0) {
    let memoryContent = '';
    
    if (memoryPrompt) {
      memoryContent += `# Memory Context\n${memoryPrompt}\n`;
    }
    
    if (attachments.length > 0) {
      memoryContent += '\n# Relevant Attachments\n';
      attachments.forEach((attachment, index) => {
        memoryContent += `## Attachment ${index + 1}\n${attachment.content}\n`;
      });
    }
    
    return memoryContent;
  }
  
  return '';
}
```

### File State Integration
```typescript
// File history and state management
async function generateFileContext(context: QueryContext): Promise<string> {
  if (!fileHistoryEnabled()) return '';
  
  const fileState = await fileHistoryMakeSnapshot();
  const relevantFiles = filterRelevantFiles(fileState, context.query);
  
  if (relevantFiles.length === 0) return '';
  
  let fileContent = '# File Context\n\n';
  relevantFiles.forEach(file => {
    fileContent += `## ${file.path}\n\`\`\`${file.language}\n${file.content}\n\`\`\`\n\n`;
  });
  
  return fileContent;
}
```

## Error Handling and Recovery

### Session Recovery
```typescript
// Robust session restoration with fallback
async function restoreSessionWithFallback(sessionId: string): Promise<SessionState> {
  try {
    return await restoreSession(sessionId);
  } catch (error) {
    if (error instanceof SessionCorruptionError) {
      logEvent('session_corruption', { sessionId, error: error.message });
      
      // Create fresh session as fallback
      return await createFreshSession();
    }
    
    throw error;
  }
}
```

### Tool Registry Recovery
```typescript
// Tool loading with error resilience
async function loadToolsWithRecovery(): Promise<Tools> {
  const tools: Tools = {};
  
  // Load core tools (always succeed)
  Object.assign(tools, loadCoreTools());
  
  // Load optional tools with error handling
  try {
    Object.assign(tools, await loadMCPTools());
  } catch (error) {
    logMCPError('MCP tool loading failed, continuing without MCP tools', error);
  }
  
  try {
    Object.assign(tools, await loadPluginTools());
  } catch (error) {
    logError('Plugin tool loading failed', error);
  }
  
  return tools;
}
```

## Integration with Inner Loop

### Query Delegation
```typescript
// Handoff to inner execution loop
async function executeQuery(
  userInput: string,
  context: QueryContext
): Promise<QueryResult> {
  // Prepare messages
  const messages = await prepareMessages(userInput, context);
  
  // Create execution context
  const executionContext: QueryContext = {
    ...context,
    telemetry: new QueryTelemetry(generateQueryId()),
    abortController: createAbortController()
  };
  
  // Delegate to inner loop
  try {
    const result = await query(messages, context.tools, executionContext);
    executionContext.telemetry.recordCompletion(result);
    return result;
  } catch (error) {
    executionContext.telemetry.recordError(error);
    throw error;
  }
}
```

### Result Processing
```typescript
// Post-query processing and cleanup
async function processQueryResult(
  result: QueryResult,
  context: QueryContext
): Promise<QueryResult> {
  // Update conversation history
  await updateConversationHistory(result.messages);
  
  // Update tool states
  await updateToolStates(result.toolResults);
  
  // Persist session
  await persistSession(context.sessionState);
  
  // Flush telemetry
  await context.telemetry.flush();
  
  return result;
}
```

## Research Implications

### 1. Orchestration Patterns
- **Session State Management**: Comprehensive session persistence and recovery
- **Dynamic Tool Loading**: Flexible tool registry with feature gates
- **Context Assembly**: Multi-layered prompt construction
- **Error Resilience**: Robust fallback and recovery mechanisms

### 2. Performance Engineering
- **Parallel Initialization**: Optimized startup through concurrent operations
- **Telemetry Integration**: Comprehensive performance monitoring
- **Memory Management**: Efficient state tracking and cleanup
- **Resource Optimization**: Smart caching and resource pooling

### 3. Extensibility Design
- **Feature Flag Architecture**: Conditional behavior activation
- **Plugin Integration**: Dynamic extension capabilities
- **MCP Protocol**: External service integration
- **Memory System**: Context persistence and retrieval

---

**File Reference**: `restored-src/src/QueryEngine.ts` (lines 100-500)  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `query.ts`, `tools.ts`, `services/mcp/`

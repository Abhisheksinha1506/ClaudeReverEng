# QueryEngine Overview

## Introduction

QueryEngine.ts serves as the **outer orchestration loop** of Claude Code's agentic architecture. This 1,296-line TypeScript file manages the high-level coordination between user input, system prompts, tool execution, and response generation.

## Core Responsibilities

### 1. Query Lifecycle Management
```typescript
// Main query orchestration function
async function queryEngine(
  userInput: string,
  context: QueryContext,
  options: QueryOptions
): Promise<QueryResult>
```

**Primary Functions:**
- **Session Management**: Handles session persistence and recovery mechanisms
- **System Prompt Assembly**: Constructs comprehensive system prompts with context
- **Tool Registry Management**: Loads and configures available tools based on feature flags
- **Telemetry Collection**: Tracks usage metrics and performance data throughout execution
- **Abort Control**: Provides graceful cancellation capabilities for long-running operations

### 2. Initialization Sequence

Based on source analysis, the outer loop executes this initialization pipeline:

```typescript
// Profile checkpoint for performance measurement
profileCheckpoint('main_tsx_entry');

// Parallel startup optimizations
startMdmRawRead();           // Parallel MDM reads
startKeychainPrefetch();     // Parallel keychain access

// Configuration and feature detection
const globalConfig = getGlobalConfig();
const tools = getTools();    // Load available tools
const mcpConnections = await establishMCPConnections();

// System prompt construction
const systemPrompt = await fetchSystemPromptParts();
const context = assembleQueryContext(systemPrompt, globalConfig);

// Delegate to inner loop
return await query(messages, tools, context);
```

### 3. Feature Flag Integration

QueryEngine demonstrates sophisticated conditional compilation:

```typescript
// Conditional feature loading
const coordinatorModeModule = feature('COORDINATOR_MODE') 
  ? require('./coordinator/coordinatorMode.js') 
  : null;

const assistantModule = feature('KAIROS') 
  ? require('./assistant/index.js') 
  : null;

// Feature-dependent behavior
if (isCoordinatorMode()) {
  return await handleCoordinatorQuery(query, context);
} else {
  return await handleStandardQuery(query, context);
}
```

**Key Feature Gates:**
- `COORDINATOR_MODE`: Multi-agent coordination capabilities
- `KAIROS`: Assistant mode with enhanced interactions
- `REACTIVE_COMPACT`: Dynamic context compaction strategies
- `CONTEXT_COLLAPSE`: Advanced context optimization techniques

## Architecture Patterns

### 1. Separation of Concerns
QueryEngine maintains clear separation between:
- **Orchestration**: High-level query flow management
- **Execution**: Delegated to inner loop (query.ts)
- **Configuration**: Feature flag-based behavior
- **Telemetry**: Performance and usage tracking

### 2. Dependency Injection
```typescript
// Context injection pattern
interface QueryContext {
  tools: Tools;
  systemPrompt: SystemPrompt;
  userContext: UserContext;
  mcpConnections: MCPConnection[];
  telemetry: TelemetryService;
  abortController: AbortController;
}
```

### 3. Error Boundary Pattern
```typescript
// Comprehensive error handling
try {
  const result = await queryLoop();
  await recordSuccessMetrics(result);
  return result;
} catch (error) {
  await handleQueryError(error, context);
  throw error;
}
```

## Key Components

### 1. Session Management
```typescript
// Session persistence and recovery
interface SessionState {
  sessionId: string;
  conversationHistory: Message[];
  toolStates: ToolState[];
  userPreferences: UserPreferences;
  featureFlags: FeatureFlags;
}

async function restoreSession(sessionId: string): Promise<SessionState> {
  // Load session from storage
  // Validate session integrity
  // Re-establish tool connections
  // Restore user context
}
```

### 2. Tool Registry Integration
```typescript
// Dynamic tool loading
async function loadToolRegistry(): Promise<Tools> {
  const baseTools = getCoreTools();
  const mcpTools = await loadMCPTools();
  const pluginTools = await loadPluginTools();
  const featureTools = getFeatureGatedTools();
  
  return mergeTools(baseTools, mcpTools, pluginTools, featureTools);
}
```

### 3. System Prompt Assembly
```typescript
// Contextual prompt construction
async function buildSystemPrompt(context: QueryContext): Promise<SystemPrompt> {
  const basePrompt = getBaseSystemPrompt();
  const toolContext = generateToolContext(context.tools);
  const userContext = generateUserContext(context.userPreferences);
  const mcpContext = generateMCPContext(context.mcpConnections);
  
  return combinePrompts(basePrompt, toolContext, userContext, mcpContext);
}
```

## Performance Optimizations

### 1. Parallel Initialization
```typescript
// Concurrent startup operations
const [mdmData, keychainData, configData] = await Promise.all([
  loadMDMData(),
  loadKeychainData(),
  loadConfigData()
]);
```

### 2. Caching Strategies
```typescript
// Memoized operations
const memoizedSystemPrompt = useMemo(() => 
  buildSystemPrompt(context), 
  [context.tools, context.userPreferences]
);
```

### 3. Resource Management
```typescript
// Cleanup and resource management
useEffect(() => {
  return () => {
    cleanupResources();
    closeConnections();
    flushTelemetry();
  };
}, []);
```

## Integration Points

### 1. MCP Server Connections
```typescript
// MCP connection management
async function establishMCPConnections(): Promise<MCPConnection[]> {
  const configs = loadMCPConfigurations();
  const connections = await Promise.all(
    configs.map(config => connectToMCPServer(config))
  );
  
  return connections.filter(conn => conn.isHealthy);
}
```

### 2. Telemetry Integration
```typescript
// Performance and usage tracking
interface TelemetryData {
  queryId: string;
  startTime: Date;
  toolUsage: ToolUsage[];
  tokenCount: number;
  errorCount: number;
  completionTime: number;
}

async function recordTelemetry(data: TelemetryData): Promise<void> {
  await analyticsService.track('query_completed', data);
  await updateUsageStatistics(data);
}
```

### 3. Abort Control
```typescript
// Graceful cancellation support
class QueryAbortController {
  private abortController: AbortController;
  private cleanupOperations: CleanupOperation[];
  
  abort(): void {
    this.abortController.abort();
    this.runCleanupOperations();
  }
  
  private async runCleanupOperations(): Promise<void> {
    await Promise.all(
      this.cleanupOperations.map(op => op.cleanup())
    );
  }
}
```

## Research Implications

### 1. Architectural Patterns
- **Outer/Inner Loop Separation**: Clear distinction between orchestration and execution
- **Feature Flag Architecture**: Compile-time behavior modification
- **Dependency Injection**: Flexible component composition
- **Error Boundary Implementation**: Robust error handling patterns

### 2. Performance Engineering
- **Parallel Initialization**: Optimized startup performance
- **Resource Management**: Efficient cleanup and lifecycle management
- **Caching Strategies**: Memoization and intelligent caching
- **Telemetry Integration**: Comprehensive performance monitoring

### 3. Extensibility Design
- **Plugin Architecture**: Dynamic tool loading capabilities
- **Feature Gates**: Conditional feature activation
- **MCP Integration**: External service extensibility
- **Session Management**: State persistence and recovery

## Next Steps

This overview provides the foundation for understanding QueryEngine's role in Claude Code's architecture. Subsequent documents will dive deeper into:

- **Outer Loop Orchestration**: Detailed session and tool management
- **Inner Loop Execution**: Message processing and API integration
- **Context Management**: Compaction and optimization strategies
- **Error Handling**: Recovery mechanisms and resilience patterns

---

**File Reference**: `restored-src/src/QueryEngine.ts` (1,296 lines)  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `query.ts`, `tools.ts`, `main.tsx`

# Inner Loop Execution

## Introduction

The inner loop, implemented in `query.ts` (1,730 lines), handles the core execution flow of Claude Code. This layer manages API streaming, tool dispatch, context management, and real-time response processing.

## Core Execution Flow

### Message Processing Pipeline
```typescript
// Main query execution function
async function query(
  messages: Message[],
  tools: Tools,
  context: ToolUseContext
): Promise<QueryResult> {
  // 1. Message normalization and preparation
  const normalizedMessages = normalizeMessagesForAPI(messages);
  
  // 2. Context enhancement
  const enhancedContext = await enhanceQueryContext(context);
  
  // 3. API streaming execution
  const streamResult = await executeAPICall(normalizedMessages, enhancedContext);
  
  // 4. Tool use processing
  const toolResults = await processToolUses(streamResult, tools, enhancedContext);
  
  // 5. Response assembly
  return assembleQueryResult(streamResult, toolResults, enhancedContext);
}
```

### Message Normalization
```typescript
// Message preparation for API consumption
function normalizeMessagesForAPI(messages: Message[]): MessageParam[] {
  return messages.map(message => {
    switch (message.type) {
      case 'user':
        return createUserMessageParam(message);
      case 'assistant':
        return createAssistantMessageParam(message);
      case 'tool_use':
        return createToolUseMessageParam(message);
      case 'tool_result':
        return createToolResultMessageParam(message);
      default:
        throw new Error(`Unknown message type: ${message.type}`);
    }
  });
}
```

## API Streaming Implementation

### Streaming Response Handling
```typescript
// Real-time API response processing
async function executeAPICall(
  messages: MessageParam[],
  context: ToolUseContext
): Promise<StreamResult> {
  const abortController = context.abortController;
  
  try {
    const stream = await anthropic.messages.stream({
      model: getRuntimeMainLoopModel(),
      messages,
      tools: convertToolsToAPIFormat(context.tools),
      max_tokens: ESCALATED_MAX_TOKENS,
      system: context.systemPrompt,
      ...context.apiOptions
    }, {
      signal: abortController?.signal
    });
    
    return await processStreamResponse(stream, context);
  } catch (error) {
    if (isAbortError(error)) {
      throw new AbortError('Query aborted by user');
    }
    
    // Handle API errors with retry logic
    const errorCategory = categorizeRetryableAPIError(error);
    if (errorCategory.isRetryable) {
      return await retryWithBackoff(() => executeAPICall(messages, context));
    }
    
    throw error;
  }
}
```

### Stream Processing
```typescript
// Real-time stream response handling
async function processStreamResponse(
  stream: Stream,
  context: ToolUseContext
): Promise<StreamResult> {
  const result: StreamResult = {
    messages: [],
    toolUses: [],
    usage: null,
    finishReason: null
  };
  
  // Process stream chunks
  for await (const chunk of stream) {
    if (chunk.type === 'content_block_delta') {
      await handleContentDelta(chunk, result, context);
    } else if (chunk.type === 'content_block_stop') {
      await handleContentStop(chunk, result, context);
    } else if (chunk.type === 'tool_use_delta') {
      await handleToolUseDelta(chunk, result, context);
    } else if (chunk.type === 'tool_use_stop') {
      await handleToolUseStop(chunk, result, context);
    }
    
    // Check for abort
    if (context.abortController?.signal.aborted) {
      throw new AbortError('Stream aborted');
    }
  }
  
  return result;
}
```

## Tool Dispatch System

### Tool Use Detection and Processing
```typescript
// Tool use extraction and execution
async function processToolUses(
  streamResult: StreamResult,
  tools: Tools,
  context: ToolUseContext
): Promise<ToolResult[]> {
  if (streamResult.toolUses.length === 0) {
    return [];
  }
  
  // Filter and validate tool uses
  const validToolUses = streamResult.toolUses.filter(toolUse =>
    validateToolUse(toolUse, tools, context)
  );
  
  // Execute tools in parallel
  const toolExecutions = validToolUses.map(toolUse =>
    executeTool(toolUse, tools, context)
  );
  
  // Wait for all tool executions
  const results = await Promise.allSettled(toolExecutions);
  
  // Process and format results
  return results.map((result, index) =>
    processToolResult(result, validToolUses[index], context)
  );
}
```

### Individual Tool Execution
```typescript
// Single tool execution with comprehensive error handling
async function executeTool(
  toolUse: ToolUseBlock,
  tools: Tools,
  context: ToolUseContext
): Promise<ToolResult> {
  const tool = findToolByName(toolUse.name, tools);
  
  if (!tool) {
    throw new Error(`Tool not found: ${toolUse.name}`);
  }
  
  // Permission checking
  const permissionResult = await context.canUseTool(toolUse.name, toolUse.input);
  if (!permissionResult.allowed) {
    return createPermissionDeniedResult(toolUse, permissionResult);
  }
  
  // Input validation
  const validationResult = tool.validate?.(toolUse.input);
  if (validationResult && !validationResult.result) {
    return createValidationErrorResult(toolUse, validationResult);
  }
  
  try {
    // Execute tool with progress tracking
    context.setToolProgress?.(toolUse.name, {
      status: 'running',
      progress: 0,
      message: `Executing ${toolUse.name}...`
    });
    
    const startTime = Date.now();
    const result = await tool.execute(toolUse.input, context);
    const executionTime = Date.now() - startTime;
    
    // Update progress
    context.setToolProgress?.(toolUse.name, {
      status: 'completed',
      progress: 100,
      message: `Completed ${toolUse.name}`
    });
    
    // Log tool usage
    logEvent('tool_execution', {
      toolName: toolUse.name,
      executionTime,
      success: true,
      inputSize: JSON.stringify(toolUse.input).length,
      outputSize: JSON.stringify(result).length
    });
    
    return result;
    
  } catch (error) {
    // Handle tool execution errors
    context.setToolProgress?.(toolUse.name, {
      status: 'error',
      progress: 0,
      message: `Error in ${toolUse.name}: ${error.message}`
    });
    
    logEvent('tool_execution_error', {
      toolName: toolUse.name,
      error: error.message,
      stack: error.stack
    });
    
    return createErrorResult(toolUse, error);
  }
}
```

### Streaming Tool Executor
```typescript
// Advanced tool execution with streaming support
class StreamingToolExecutor {
  async executeToolWithStreaming(
    toolUse: ToolUseBlock,
    tool: Tool,
    context: ToolUseContext
  ): Promise<ToolResult> {
    // Check if tool supports streaming
    if (tool.supportsStreaming) {
      return await this.executeStreamingTool(toolUse, tool, context);
    }
    
    // Fall back to standard execution
    return await tool.execute(toolUse.input, context);
  }
  
  private async executeStreamingTool(
    toolUse: ToolUseBlock,
    tool: Tool,
    context: ToolUseContext
  ): Promise<ToolResult> {
    const stream = await tool.executeStream(toolUse.input, context);
    const chunks: string[] = [];
    
    for await (const chunk of stream) {
      chunks.push(chunk);
      
      // Update progress
      context.setToolProgress?.(toolUse.name, {
        status: 'running',
        progress: this.calculateProgress(chunks),
        message: `Processing ${toolUse.name}...`
      });
      
      // Check for abort
      if (context.abortController?.signal.aborted) {
        stream.abort();
        throw new AbortError('Tool execution aborted');
      }
    }
    
    return {
      content: chunks.join(''),
      toolUseId: toolUse.id,
      isError: false
    };
  }
}
```

## Context Management

### Token Budget Management
```typescript
// Intelligent token budgeting and compaction
interface TokenBudgetState {
  currentTokens: number;
  maxTokens: number;
  warningThreshold: number;
  compactThreshold: number;
  lastCompactTime: number;
}

async function manageTokenBudget(
  messages: Message[],
  context: ToolUseContext
): Promise<{ messages: Message[]; compacted: boolean }> {
  const tokenCount = await countTokens(messages);
  const budgetState = calculateTokenBudgetState(tokenCount, context);
  
  if (budgetState.needsCompaction) {
    const compactedMessages = await compactMessages(messages, budgetState);
    return { messages: compactedMessages, compacted: true };
  }
  
  return { messages, compacted: false };
}
```

### Context Compaction Strategies

#### Auto-Compaction System
```typescript
// Intelligent message compaction
async function buildPostCompactMessages(
  messages: Message[]
): Promise<Message[]> {
  // 1. Analyze message importance
  const messageImportance = await analyzeMessageImportance(messages);
  
  // 2. Select messages to preserve
  const preservedMessages = selectMessagesToPreserve(messages, messageImportance);
  
  // 3. Summarize less important messages
  const summarizedMessages = await summarizeMessages(
    messages.filter(msg => !preservedMessages.includes(msg))
  );
  
  // 4. Reassemble conversation
  return reassembleConversation(preservedMessages, summarizedMessages);
}
```

#### Reactive Compaction (Feature-Gated)
```typescript
// Dynamic context optimization
if (reactiveCompact) {
  await reactiveCompact.execute(messages, context);
}

// Context collapse optimization
if (contextCollapse) {
  await contextCollapse.optimizeContext(messages, context);
}
```

### Memory and Attachment Processing
```typescript
// Attachment handling and memory integration
async function processAttachments(
  context: ToolUseContext
): Promise<AttachmentMessage[]> {
  // Start relevant memory prefetch
  await startRelevantMemoryPrefetch(context.query);
  
  // Get attachment messages
  const attachments = await getAttachmentMessages();
  
  // Filter duplicate attachments
  const uniqueAttachments = filterDuplicateMemoryAttachments(attachments);
  
  return uniqueAttachments;
}
```

## Error Handling and Recovery

### API Error Management
```typescript
// Comprehensive API error handling
interface APIErrorCategory {
  isRetryable: boolean;
  retryDelay: number;
  maxRetries: number;
  userMessage: string;
}

function categorizeRetryableAPIError(error: Error): APIErrorCategory {
  if (error instanceof RateLimitError) {
    return {
      isRetryable: true,
      retryDelay: error.retryAfter || 60000,
      maxRetries: 3,
      userMessage: 'Rate limited. Retrying...'
    };
  }
  
  if (error instanceof NetworkError) {
    return {
      isRetryable: true,
      retryDelay: 1000,
      maxRetries: 5,
      userMessage: 'Network error. Retrying...'
    };
  }
  
  if (error instanceof AuthenticationError) {
    return {
      isRetryable: false,
      retryDelay: 0,
      maxRetries: 0,
      userMessage: 'Authentication failed. Please check your credentials.'
    };
  }
  
  return {
    isRetryable: false,
    retryDelay: 0,
    maxRetries: 0,
    userMessage: 'An unexpected error occurred.'
  };
}
```

### Retry Logic with Exponential Backoff
```typescript
// Intelligent retry mechanism
async function retryWithBackoff<T>(
  operation: () => Promise<T>,
  maxRetries: number = 3,
  baseDelay: number = 1000
): Promise<T> {
  let lastError: Error;
  
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;
      
      if (attempt === maxRetries) {
        throw lastError;
      }
      
      const delay = baseDelay * Math.pow(2, attempt);
      await sleep(delay);
    }
  }
  
  throw lastError;
}
```

## Performance Optimizations

### Parallel Processing
```typescript
// Concurrent tool execution optimization
async function runTools(
  toolUseBlocks: ToolUseBlock[],
  tools: Tools,
  context: ToolUseContext
): Promise<ToolResult[]> {
  // Create execution promises
  const executions = toolUseBlocks.map(toolUse =>
    executeTool(toolUse, tools, context)
  );
  
  // Execute in parallel with concurrency control
  const results = await pMap(executions, async (execution) => {
    return await execution;
  }, { concurrency: 5 });
  
  return results;
}
```

### Result Budget Management
```typescript
// Tool result size optimization
async function applyToolResultBudget(
  results: ToolResult[]
): Promise<ToolResult[]> {
  const maxResultSize = getMaxToolResultSize();
  
  return results.map(result => {
    if (result.content && result.content.length > maxResultSize) {
      return {
        ...result,
        content: result.content.slice(0, maxResultSize),
        truncated: true,
        truncationReason: 'Tool result exceeded size limit'
      };
    }
    
    return result;
  });
}
```

### Caching and Memoization
```typescript
// Performance optimization through caching
const memoizedTokenCount = memoize(
  async (messages: Message[]) => countTokens(messages),
  { maxAge: 30000 } // 30 second cache
);

const memoizedCompactMessages = memoize(
  async (messages: Message[]) => compactMessages(messages),
  { maxAge: 60000 } // 1 minute cache
);
```

## Integration with Outer Loop

### Result Assembly
```typescript
// Final query result construction
async function assembleQueryResult(
  streamResult: StreamResult,
  toolResults: ToolResult[],
  context: ToolUseContext
): Promise<QueryResult> {
  // Create final message sequence
  const messages = [
    ...streamResult.messages,
    ...createToolResultMessages(toolResults)
  ];
  
  // Apply result budgeting
  const budgetedMessages = await applyResultBudget(messages);
  
  // Generate usage statistics
  const usage = calculateUsage(budgetedMessages, streamResult.usage);
  
  return {
    messages: budgetedMessages,
    usage,
    finishReason: streamResult.finishReason,
    toolCalls: toolResults.map(result => ({
      toolName: result.toolName,
      toolUseId: result.toolUseId,
      executionTime: result.executionTime
    }))
  };
}
```

### Post-Execution Hooks
```typescript
// Post-execution processing
async function executePostExecutionHooks(
  result: QueryResult,
  context: ToolUseContext
): Promise<void> {
  // Execute post-sampling hooks
  await executePostSamplingHooks(result, context);
  
  // Update session storage
  await recordContentReplacement(result.messages);
  
  // Update file history
  if (fileHistoryEnabled()) {
    await fileHistoryTrackEdit(result.messages);
  }
  
  // Flush session storage
  await flushSessionStorage();
}
```

## Research Implications

### 1. Execution Architecture
- **Streaming Processing**: Real-time response handling and tool execution
- **Parallel Tool Execution**: Concurrent tool use with controlled concurrency
- **Context Management**: Intelligent token budgeting and compaction
- **Error Resilience**: Comprehensive error handling and retry mechanisms

### 2. Performance Engineering
- **Caching Strategies**: Memoization and intelligent caching
- **Resource Budgeting**: Tool result size management
- **Concurrency Control**: Parallel execution with limits
- **Memory Optimization**: Context compaction and cleanup

### 3. Integration Patterns
- **Hook System**: Extensible post-execution processing
- **State Management**: Session persistence and file history
- **Tool Orchestration**: Sophisticated tool dispatch and coordination
- **API Integration**: Robust API communication with error recovery

---

**File Reference**: `restored-src/src/query.ts` (1,730 lines)  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `QueryEngine.ts`, `services/tools/`, `utils/messages.js`

# Error Handling and Recovery

## Introduction

Claude Code implements a comprehensive error handling and recovery system throughout the agentic loop. This system ensures robust operation, graceful degradation, and user-friendly error reporting across all layers of execution.

## Error Classification System

### Error Type Hierarchy
```typescript
// Comprehensive error categorization
enum ErrorCategory {
  API_ERROR = 'api_error',
  TOOL_ERROR = 'tool_error',
  PERMISSION_ERROR = 'permission_error',
  NETWORK_ERROR = 'network_error',
  AUTHENTICATION_ERROR = 'authentication_error',
  VALIDATION_ERROR = 'validation_error',
  SYSTEM_ERROR = 'system_error',
  USER_ABORT_ERROR = 'user_abort_error',
  CONTEXT_ERROR = 'context_error',
  MCP_ERROR = 'mcp_error'
}

interface ClaudeError extends Error {
  category: ErrorCategory;
  code: string;
  retryable: boolean;
  userMessage: string;
  technicalDetails?: string;
  context?: ErrorContext;
  timestamp: Date;
}
```

### API Error Management
```typescript
// API error categorization and handling
interface APIErrorCategory {
  isRetryable: boolean;
  retryDelay: number;
  maxRetries: number;
  userMessage: string;
  technicalMessage: string;
  escalationRequired: boolean;
}

function categorizeRetryableAPIError(error: Error): APIErrorCategory {
  if (error instanceof RateLimitError) {
    return {
      isRetryable: true,
      retryDelay: error.retryAfter || 60000,
      maxRetries: 3,
      userMessage: 'Rate limit reached. Waiting before retry...',
      technicalMessage: `Rate limit: ${error.message}`,
      escalationRequired: false
    };
  }
  
  if (error instanceof NetworkError) {
    return {
      isRetryable: true,
      retryDelay: 1000,
      maxRetries: 5,
      userMessage: 'Network connection issue. Retrying...',
      technicalMessage: `Network error: ${error.message}`,
      escalationRequired: false
    };
  }
  
  if (error instanceof AuthenticationError) {
    return {
      isRetryable: false,
      retryDelay: 0,
      maxRetries: 0,
      userMessage: 'Authentication failed. Please check your credentials.',
      technicalMessage: `Auth error: ${error.message}`,
      escalationRequired: true
    };
  }
  
  if (error instanceof ContentPolicyError) {
    return {
      isRetryable: false,
      retryDelay: 0,
      maxRetries: 0,
      userMessage: 'Content policy violation. Please modify your request.',
      technicalMessage: `Policy violation: ${error.message}`,
      escalationRequired: false
    };
  }
  
  // Default error handling
  return {
    isRetryable: false,
    retryDelay: 0,
    maxRetries: 0,
    userMessage: 'An unexpected error occurred.',
    technicalMessage: `Unexpected error: ${error.message}`,
    escalationRequired: true
  };
}
```

## Retry Mechanisms

### Exponential Backoff with Jitter
```typescript
// Intelligent retry with exponential backoff and jitter
async function retryWithBackoff<T>(
  operation: () => Promise<T>,
  errorCategory: APIErrorCategory,
  context: RetryContext
): Promise<T> {
  let lastError: Error;
  
  for (let attempt = 0; attempt <= errorCategory.maxRetries; attempt++) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;
      
      if (attempt === errorCategory.maxRetries) {
        // Final attempt failed
        throw createFinalError(lastError, attempt, context);
      }
      
      // Calculate delay with jitter
      const baseDelay = errorCategory.retryDelay * Math.pow(2, attempt);
      const jitter = Math.random() * 0.1 * baseDelay;
      const delay = baseDelay + jitter;
      
      // Log retry attempt
      logEvent('retry_attempt', {
        attempt: attempt + 1,
        maxRetries: errorCategory.maxRetries + 1,
        delay,
        error: lastError.message,
        context: context.operation
      });
      
      // Update user on retry status
      if (context.onRetry) {
        context.onRetry(errorCategory.userMessage, delay);
      }
      
      // Wait before retry
      await sleep(delay);
    }
  }
  
  throw lastError;
}
```

### Circuit Breaker Pattern
```typescript
// Circuit breaker for failing operations
class CircuitBreaker {
  private failures = 0;
  private lastFailureTime = 0;
  private state: 'closed' | 'open' | 'half-open' = 'closed';
  
  constructor(
    private threshold: number = 5,
    private timeout: number = 60000
  ) {}
  
  async execute<T>(operation: () => Promise<T>): Promise<T> {
    if (this.state === 'open') {
      if (Date.now() - this.lastFailureTime > this.timeout) {
        this.state = 'half-open';
      } else {
        throw new Error('Circuit breaker is open');
      }
    }
    
    try {
      const result = await operation();
      
      if (this.state === 'half-open') {
        this.reset();
      }
      
      return result;
    } catch (error) {
      this.recordFailure();
      throw error;
    }
  }
  
  private recordFailure(): void {
    this.failures++;
    this.lastFailureTime = Date.now();
    
    if (this.failures >= this.threshold) {
      this.state = 'open';
    }
  }
  
  private reset(): void {
    this.failures = 0;
    this.state = 'closed';
  }
}
```

## Tool Error Handling

### Tool Execution Error Recovery
```typescript
// Comprehensive tool error handling
async function executeToolWithErrorHandling(
  toolUse: ToolUseBlock,
  tool: Tool,
  context: ToolUseContext
): Promise<ToolResult> {
  try {
    // Pre-execution validation
    await validateToolExecution(toolUse, tool, context);
    
    // Execute tool with timeout
    const result = await executeToolWithTimeout(toolUse, tool, context);
    
    // Post-execution validation
    await validateToolResult(result, toolUse);
    
    return result;
    
  } catch (error) {
    const toolError = categorizeToolError(error, toolUse, tool);
    
    // Handle different error types
    switch (toolError.category) {
      case ErrorCategory.PERMISSION_ERROR:
        return handlePermissionError(toolError, toolUse, context);
        
      case ErrorCategory.VALIDATION_ERROR:
        return handleValidationError(toolError, toolUse, context);
        
      case ErrorCategory.TIMEOUT_ERROR:
        return handleTimeoutError(toolError, toolUse, context);
        
      case ErrorCategory.RESOURCE_ERROR:
        return handleResourceError(toolError, toolUse, context);
        
      default:
        return handleGenericToolError(toolError, toolUse, context);
    }
  }
}
```

### Permission Error Handling
```typescript
// Permission-specific error handling
function handlePermissionError(
  error: ClaudeError,
  toolUse: ToolUseBlock,
  context: ToolUseContext
): ToolResult {
  // Log permission error
  logEvent('permission_error', {
    toolName: toolUse.name,
    error: error.message,
    userId: context.userId,
    sessionId: context.sessionId
  });
  
  // Create user-friendly error message
  const userMessage = generatePermissionErrorMessage(error, toolUse);
  
  // Suggest resolution
  const suggestion = generatePermissionSuggestion(error, toolUse);
  
  return {
    isError: true,
    content: userMessage,
    toolUseId: toolUse.id,
    errorType: 'permission',
    suggestion,
    canRetry: error.retryable,
    retryAction: error.retryable ? 'request_permission' : null
  };
}
```

### Timeout Error Handling
```typescript
// Tool timeout management
async function executeToolWithTimeout(
  toolUse: ToolUseBlock,
  tool: Tool,
  context: ToolUseContext,
  timeoutMs: number = 30000
): Promise<ToolResult> {
  const timeoutPromise = new Promise<never>((_, reject) => {
    setTimeout(() => reject(new ToolTimeoutError(toolUse.name, timeoutMs)), timeoutMs);
  });
  
  try {
    return await Promise.race([
      tool.execute(toolUse.input, context),
      timeoutPromise
    ]);
  } catch (error) {
    if (error instanceof ToolTimeoutError) {
      // Handle timeout gracefully
      return handleToolTimeout(error, toolUse, context);
    }
    throw error;
  }
}

function handleToolTimeout(
  error: ToolTimeoutError,
  toolUse: ToolUseBlock,
  context: ToolUseContext
): ToolResult {
  logEvent('tool_timeout', {
    toolName: toolUse.name,
    timeoutMs: error.timeoutMs,
    inputSize: JSON.stringify(toolUse.input).length
  });
  
  return {
    isError: true,
    content: `Tool ${toolUse.name} timed out after ${error.timeoutMs}ms`,
    toolUseId: toolUse.id,
    errorType: 'timeout',
    suggestion: 'Try breaking down the task into smaller steps or increase timeout',
    canRetry: true,
    retryAction: 'increase_timeout'
  };
}
```

## Context Error Recovery

### Context Corruption Detection
```typescript
// Context integrity validation
async function validateContextIntegrity(
  messages: Message[],
  context: ToolUseContext
): Promise<ContextValidationResult> {
  const validation: ContextValidationResult = {
    isValid: true,
    errors: [],
    warnings: []
  };
  
  // Check for message sequence integrity
  const sequenceErrors = await validateMessageSequence(messages);
  validation.errors.push(...sequenceErrors);
  
  // Check for token limit violations
  const tokenErrors = await validateTokenLimits(messages);
  validation.errors.push(...tokenErrors);
  
  // Check for context consistency
  const consistencyErrors = await validateContextConsistency(messages, context);
  validation.errors.push(...consistencyErrors);
  
  // Check for potential circular references
  const circularRefs = await detectCircularReferences(messages);
  validation.warnings.push(...circularRefs);
  
  validation.isValid = validation.errors.length === 0;
  
  return validation;
}
```

### Context Recovery Strategies
```typescript
// Context recovery and repair
async function recoverContext(
  messages: Message[],
  context: ToolUseContext,
  validation: ContextValidationResult
): Promise<Message[]> {
  let recoveredMessages = [...messages];
  
  // Apply recovery strategies based on error types
  for (const error of validation.errors) {
    switch (error.type) {
      case 'sequence_error':
        recoveredMessages = await repairMessageSequence(recoveredMessages, error);
        break;
        
      case 'token_limit_error':
        recoveredMessages = await handleTokenLimitError(recoveredMessages, error);
        break;
        
      case 'consistency_error':
        recoveredMessages = await repairConsistencyError(recoveredMessages, error);
        break;
        
      case 'corruption_error':
        recoveredMessages = await handleCorruptionError(recoveredMessages, error);
        break;
    }
  }
  
  // Validate recovered context
  const recoveryValidation = await validateContextIntegrity(recoveredMessages, context);
  if (!recoveryValidation.isValid) {
    throw new ContextRecoveryError('Failed to recover context integrity');
  }
  
  return recoveredMessages;
}
```

## MCP Error Handling

### MCP Connection Error Recovery
```typescript
// MCP server connection management with error recovery
class MCPConnectionManager {
  private connections = new Map<string, MCPConnection>();
  private retryAttempts = new Map<string, number>();
  
  async connectWithRetry(serverConfig: McpServerConfig): Promise<MCPConnection> {
    const serverId = this.getServerId(serverConfig);
    const maxRetries = 3;
    
    for (let attempt = 0; attempt <= maxRetries; attempt++) {
      try {
        const connection = await this.connect(serverConfig);
        this.connections.set(serverId, connection);
        this.retryAttempts.delete(serverId);
        return connection;
        
      } catch (error) {
        this.retryAttempts.set(serverId, attempt + 1);
        
        if (attempt === maxRetries) {
          logMCPError('Failed to connect after all retries', error);
          throw new MCPConnectionError(serverConfig, error);
        }
        
        const delay = Math.pow(2, attempt) * 1000; // Exponential backoff
        await sleep(delay);
      }
    }
    
    throw new MCPConnectionError(serverConfig, new Error('Max retries exceeded'));
  }
  
  async handleConnectionError(
    serverId: string,
    error: Error
  ): Promise<void> {
    const connection = this.connections.get(serverId);
    if (!connection) return;
    
    // Log connection error
    logMCPError('MCP connection error', error);
    
    // Attempt to reconnect
    try {
      await this.reconnect(serverId);
    } catch (reconnectError) {
      // Mark connection as failed
      connection.markAsFailed();
      throw reconnectError;
    }
  }
}
```

### MCP Tool Error Handling
```typescript
// MCP tool execution error handling
async function executeMCPToolWithErrorHandling(
  toolUse: ToolUseBlock,
  mcpConnection: MCPConnection,
  context: ToolUseContext
): Promise<ToolResult> {
  try {
    // Check connection health
    if (!mcpConnection.isHealthy()) {
      throw new MCPConnectionError(mcpConnection.config, new Error('Connection unhealthy'));
    }
    
    // Execute MCP tool
    const result = await mcpConnection.client.callTool({
      name: toolUse.name,
      arguments: toolUse.input
    });
    
    return processMCPResult(result, toolUse);
    
  } catch (error) {
    if (error instanceof MCPConnectionError) {
      // Attempt to reconnect and retry
      await mcpConnection.reconnect();
      return await executeMCPToolWithErrorHandling(toolUse, mcpConnection, context);
    }
    
    if (error instanceof MCPToolError) {
      return handleMCPToolError(error, toolUse);
    }
    
    throw error;
  }
}
```

## User Experience Error Handling

### Error Message Generation
```typescript
// User-friendly error message generation
function generateUserErrorMessage(
  error: ClaudeError,
  context: ErrorContext
): string {
  const baseMessage = error.userMessage;
  
  // Add context-specific information
  let contextualMessage = baseMessage;
  
  if (context.operation === 'tool_execution') {
    contextualMessage += `\n\nTool: ${context.toolName}`;
    if (context.suggestion) {
      contextualMessage += `\nSuggestion: ${context.suggestion}`;
    }
  }
  
  if (context.operation === 'api_call') {
    contextualMessage += `\n\nThis may be due to network issues or service availability.`;
  }
  
  // Add help information
  contextualMessage += `\n\nIf this issue persists, try:\n• Check your internet connection\n• Verify your credentials\n• Contact support if the problem continues`;
  
  return contextualMessage;
}
```

### Error Recovery UI
```typescript
// Error recovery interface components
export function ErrorRecoveryDialog({ 
  error, 
  onRetry, 
  onSkip, 
  onAbort 
}: ErrorRecoveryDialogProps) {
  const [isRetrying, setIsRetrying] = useState(false);
  
  const handleRetry = async () => {
    setIsRetrying(true);
    try {
      await onRetry();
    } catch (retryError) {
      // Handle retry failure
      setIsRetrying(false);
    }
  };
  
  return (
    <Dialog title="Error Occurred">
      <Box flexDirection="column">
        <Text color="red">{error.userMessage}</Text>
        
        {error.canRetry && (
          <Box flexDirection="row" marginTop={1}>
            <Button 
              label="Retry" 
              onPress={handleRetry}
              disabled={isRetrying}
            />
            <Button 
              label="Skip" 
              onPress={onSkip}
              marginLeft={1}
            />
          </Box>
        )}
        
        <Button 
          label="Abort" 
          onPress={onAbort}
          variant="danger"
          marginTop={1}
        />
      </Box>
    </Dialog>
  );
}
```

## Monitoring and Analytics

### Error Tracking and Analytics
```typescript
// Comprehensive error analytics
class ErrorAnalytics {
  private errorCounts = new Map<string, number>();
  private errorPatterns = new Map<string, ErrorPattern>();
  
  recordError(error: ClaudeError, context: ErrorContext): void {
    // Increment error count
    const errorKey = `${error.category}:${error.code}`;
    this.errorCounts.set(errorKey, (this.errorCounts.get(errorKey) || 0) + 1);
    
    // Update error patterns
    this.updateErrorPattern(error, context);
    
    // Send to analytics service
    this.sendErrorAnalytics(error, context);
  }
  
  private updateErrorPattern(error: ClaudeError, context: ErrorContext): void {
    const pattern = this.errorPatterns.get(error.category) || {
      category: error.category,
      count: 0,
      contexts: [],
      lastOccurrence: new Date()
    };
    
    pattern.count++;
    pattern.contexts.push(context);
    pattern.lastOccurrence = new Date();
    
    this.errorPatterns.set(error.category, pattern);
  }
  
  generateErrorReport(): ErrorReport {
    return {
      totalErrors: Array.from(this.errorCounts.values()).reduce((a, b) => a + b, 0),
      errorsByCategory: Object.fromEntries(this.errorCounts),
      patterns: Object.fromEntries(this.errorPatterns),
      recommendations: this.generateRecommendations()
    };
  }
}
```

## Research Implications

### 1. Resilience Engineering
- **Multi-Layer Error Handling**: Comprehensive error categorization and recovery
- **Retry Strategies**: Intelligent backoff with jitter and circuit breakers
- **Graceful Degradation**: System continues operating despite failures
- **User Experience**: User-friendly error messages and recovery options

### 2. System Reliability
- **Context Recovery**: Automatic context repair and validation
- **Connection Management**: Robust MCP connection handling
- **Tool Error Isolation**: Tool failures don't crash the system
- **Monitoring Integration**: Comprehensive error analytics and reporting

### 3. Design Patterns
- **Error Classification**: Structured error type hierarchy
- **Recovery Strategies**: Context-specific error recovery
- **Circuit Breaker**: Prevents cascade failures
- **Analytics Integration**: Data-driven error prevention

---

**File Reference**: `restored-src/src/services/api/errors.ts`, `restored-src/src/utils/errors.js`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `query.ts`, `services/tools/`, `services/mcp/`

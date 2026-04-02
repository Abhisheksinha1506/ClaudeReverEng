# Tool Interface Design

## Introduction

Claude Code implements a sophisticated tool system centered around a standardized interface that enables consistent tool execution, validation, and integration. This design provides extensibility while maintaining security and performance standards.

## Core Tool Interface

### Base Tool Definition
```typescript
// Core tool interface from Tool.ts (793 lines)
export interface Tool<I = unknown, O = unknown, P = unknown> {
  // Tool identification
  name: string;
  description: string;
  
  // Input validation
  inputSchema: ToolInputJSONSchema;
  
  // Core execution method
  execute(input: I, context: ToolUseContext): Promise<O>;
  
  // Optional validation method
  validate?(input: I): ValidationResult;
  
  // Optional streaming support
  supportsStreaming?: boolean;
  executeStream?(input: I, context: ToolUseContext): AsyncIterable<O>;
  
  // Optional cleanup method
  cleanup?(context: ToolUseContext): Promise<void>;
}
```

### Input Schema Definition
```typescript
// Tool input schema structure
export type ToolInputJSONSchema = {
  type: 'object';
  properties?: {
    [key: string]: {
      type: string;
      description?: string;
      enum?: string[];
      items?: ToolInputJSONSchema;
      properties?: ToolInputJSONSchema['properties'];
      required?: string[];
      minimum?: number;
      maximum?: number;
      minLength?: number;
      maxLength?: number;
      pattern?: string;
      format?: string;
      default?: unknown;
    };
  };
  required?: string[];
  additionalProperties?: boolean;
};
```

### Tool Use Context
```typescript
// Execution context provided to tools
export interface ToolUseContext {
  // System integration
  sessionId: string;
  userId?: string;
  cwd: string;
  
  // Permission management
  canUseTool: CanUseToolFn;
  permissionMode: PermissionMode;
  
  // Progress reporting
  setToolProgress?: (toolName: string, progress: ToolProgress) => void;
  
  // Abort control
  abortController?: AbortController;
  
  // System prompt and messages
  systemPrompt?: SystemPrompt;
  messages: Message[];
  
  // Tool state management
  toolStates: Map<string, unknown>;
  
  // File system access
  fileStateCache: FileStateCache;
  
  // Analytics and telemetry
  analytics?: AnalyticsContext;
}
```

## Tool Registry System

### Tool Registration and Discovery
```typescript
// Tool registry from tools.ts (390 lines)
export function getTools(): Tools {
  const tools: Tools = {};
  
  // Core tools - always available
  tools[BashTool.name] = BashTool;
  tools[FileEditTool.name] = FileEditTool;
  tools[FileReadTool.name] = FileReadTool;
  tools[FileWriteTool.name] = FileWriteTool;
  tools[WebFetchTool.name] = WebFetchTool;
  tools[GlobTool.name] = GlobTool;
  tools[NotebookEditTool.name] = NotebookEditTool;
  
  // Feature-gated tools
  addFeatureGatedTools(tools);
  
  // MCP tools
  addMCPTools(tools);
  
  // Plugin tools
  addPluginTools(tools);
  
  return tools;
}
```

### Tool Assembly Pipeline
```typescript
// Comprehensive tool assembly
export async function assembleToolPool(): Promise<Tools> {
  const toolSources = await Promise.all([
    getCoreTools(),
    getMCPTools(),
    getPluginTools(),
    getBuiltinAgentTools(),
    getSkillTools()
  ]);
  
  const allTools = toolSources.reduce((acc, toolSet) => ({
    ...acc,
    ...toolSet
  }), {});
  
  // Validate and filter tools
  return validateAndFilterTools(allTools);
}
```

### Tool Filtering and Validation
```typescript
// Tool validation and filtering
function validateAndFilterTools(tools: Tools): Tools {
  const validTools: Tools = {};
  
  for (const [name, tool] of Object.entries(tools)) {
    try {
      // Validate tool interface
      validateToolInterface(tool);
      
      // Check tool permissions
      if (hasToolPermission(name)) {
        validTools[name] = tool;
      } else {
        logEvent('tool_permission_denied', { toolName: name });
      }
      
    } catch (error) {
      logError(`Invalid tool: ${name}`, error);
    }
  }
  
  return validTools;
}

function validateToolInterface(tool: Tool): void {
  // Required properties
  if (!tool.name || typeof tool.name !== 'string') {
    throw new ToolValidationError('Tool must have a valid name');
  }
  
  if (!tool.description || typeof tool.description !== 'string') {
    throw new ToolValidationError('Tool must have a valid description');
  }
  
  if (!tool.inputSchema || !isValidInputSchema(tool.inputSchema)) {
    throw new ToolValidationError('Tool must have a valid input schema');
  }
  
  if (!tool.execute || typeof tool.execute !== 'function') {
    throw new ToolValidationError('Tool must have an execute method');
  }
}
```

## Tool Execution Framework

### Tool Execution Wrapper
```typescript
// Tool execution with comprehensive error handling
export async function executeToolWithWrapper(
  tool: Tool,
  input: unknown,
  context: ToolUseContext
): Promise<ToolResult> {
  const toolName = tool.name;
  const executionId = generateExecutionId();
  
  try {
    // Pre-execution validation
    await validateToolExecution(tool, input, context);
    
    // Set up execution tracking
    const executionTracker = new ToolExecutionTracker(toolName, executionId);
    executionTracker.start();
    
    // Update progress
    context.setToolProgress?.(toolName, {
      status: 'running',
      progress: 0,
      message: `Starting ${toolName}...`
    });
    
    // Execute tool
    const startTime = Date.now();
    const result = await tool.execute(input, context);
    const executionTime = Date.now() - startTime;
    
    // Post-execution validation
    await validateToolResult(result, tool);
    
    // Update progress
    context.setToolProgress?.(toolName, {
      status: 'completed',
      progress: 100,
      message: `Completed ${toolName}`
    });
    
    // Record execution metrics
    executionTracker.complete({
      executionTime,
      success: true,
      resultSize: JSON.stringify(result).length
    });
    
    // Log tool usage
    logEvent('tool_execution', {
      toolName,
      executionId,
      executionTime,
      success: true
    });
    
    return result;
    
  } catch (error) {
    // Handle execution errors
    const errorResult = await handleToolExecutionError(error, tool, input, context);
    
    // Update progress
    context.setToolProgress?.(toolName, {
      status: 'error',
      progress: 0,
      message: `Error in ${toolName}: ${error.message}`
    });
    
    // Log error
    logEvent('tool_execution_error', {
      toolName,
      executionId,
      error: error.message,
      stack: error.stack
    });
    
    return errorResult;
  }
}
```

### Streaming Tool Support
```typescript
// Streaming tool execution framework
export async function executeStreamingTool(
  tool: Tool,
  input: unknown,
  context: ToolUseContext
): Promise<AsyncIterable<ToolResult>> {
  if (!tool.supportsStreaming || !tool.executeStream) {
    throw new Error(`Tool ${tool.name} does not support streaming`);
  }
  
  const executionId = generateExecutionId();
  const executionTracker = new ToolExecutionTracker(tool.name, executionId);
  
  executionTracker.start();
  
  try {
    const stream = tool.executeStream(input, context);
    
    return {
      async *[Symbol.asyncIterator]() {
        for await (const chunk of stream) {
          // Update progress
          context.setToolProgress?.(tool.name, {
            status: 'running',
            progress: chunk.progress || 0,
            message: chunk.message || `Processing ${tool.name}...`
          });
          
          yield chunk;
        }
        
        // Complete execution tracking
        executionTracker.complete({ success: true });
      }
    };
    
  } catch (error) {
    executionTracker.complete({ success: false, error: error.message });
    throw error;
  }
}
```

## Tool Result Processing

### Result Validation and Formatting
```typescript
// Tool result validation and standardization
export async function processToolResult(
  result: unknown,
  tool: Tool,
  context: ToolUseContext
): Promise<ToolResult> {
  // Validate result structure
  const validatedResult = await validateToolResult(result, tool);
  
  // Apply result formatting
  const formattedResult = await formatToolResult(validatedResult, tool);
  
  // Apply result budgeting
  const budgetedResult = await applyToolResultBudget(formattedResult);
  
  // Add metadata
  const enrichedResult = await enrichToolResult(budgetedResult, tool, context);
  
  return enrichedResult;
}
```

### Result Budget Management
```typescript
// Tool result size and complexity management
export async function applyToolResultBudget(
  result: ToolResult
): Promise<ToolResult> {
  const maxResultSize = getMaxToolResultSize();
  const maxComplexity = getMaxToolComplexity();
  
  let processedResult = { ...result };
  
  // Size budgeting
  if (result.content && result.content.length > maxResultSize) {
    processedResult = {
      ...processedResult,
      content: result.content.slice(0, maxResultSize),
      truncated: true,
      truncationReason: 'Result exceeded size limit'
    };
  }
  
  // Complexity budgeting
  if (result.complexity && result.complexity > maxComplexity) {
    processedResult = {
      ...processedResult,
      simplified: true,
      simplificationReason: 'Result exceeded complexity limit'
    };
  }
  
  return processedResult;
}
```

## Tool Discovery and Metadata

### Tool Metadata System
```typescript
// Comprehensive tool metadata
export interface ToolMetadata {
  name: string;
  description: string;
  category: ToolCategory;
  tags: string[];
  version: string;
  author?: string;
  dependencies?: string[];
  permissions: ToolPermissions;
  performance: ToolPerformanceMetrics;
  examples: ToolExample[];
  documentation?: string;
}

export enum ToolCategory {
  FILE_SYSTEM = 'file_system',
  EXECUTION = 'execution',
  COMMUNICATION = 'communication',
  DATA_PROCESSING = 'data_processing',
  AI_AGENT = 'ai_agent',
  INTEGRATION = 'integration',
  UTILITY = 'utility'
}
```

### Tool Discovery API
```typescript
// Tool discovery and search
export class ToolDiscovery {
  private tools = new Map<string, Tool>();
  private metadata = new Map<string, ToolMetadata>();
  
  registerTool(tool: Tool, metadata: ToolMetadata): void {
    this.tools.set(tool.name, tool);
    this.metadata.set(tool.name, metadata);
  }
  
  searchTools(query: ToolSearchQuery): ToolSearchResult {
    const results: ToolSearchResult = {
      tools: [],
      total: 0,
      categories: {}
    };
    
    for (const [name, metadata] of this.metadata) {
      if (matchesQuery(metadata, query)) {
        results.tools.push({
          name,
          tool: this.tools.get(name)!,
          metadata
        });
        
        // Categorize results
        const category = metadata.category;
        results.categories[category] = (results.categories[category] || 0) + 1;
      }
    }
    
    results.total = results.tools.length;
    return results;
  }
  
  getToolByName(name: string): Tool | undefined {
    return this.tools.get(name);
  }
  
  getToolsByCategory(category: ToolCategory): Tool[] {
    return Array.from(this.metadata.entries())
      .filter(([, metadata]) => metadata.category === category)
      .map(([name]) => this.tools.get(name)!);
  }
}
```

## Tool Composition and Pipelining

### Tool Composition Framework
```typescript
// Tool composition and chaining
export class ToolComposer {
  compose(tools: Tool[], config: CompositionConfig): CompositeTool {
    return new CompositeTool(tools, config);
  }
  
  pipeline(steps: ToolStep[]): ToolPipeline {
    return new ToolPipeline(steps);
  }
  
  conditional(condition: ToolCondition, trueTool: Tool, falseTool?: Tool): ConditionalTool {
    return new ConditionalTool(condition, trueTool, falseTool);
  }
}

// Composite tool implementation
class CompositeTool implements Tool {
  constructor(
    private tools: Tool[],
    private config: CompositionConfig
  ) {}
  
  get name(): string {
    return this.config.name || `composite_${this.tools.map(t => t.name).join('_')}`;
  }
  
  get description(): string {
    return this.config.description || `Composite tool combining ${this.tools.map(t => t.name).join(', ')}`;
  }
  
  get inputSchema(): ToolInputJSONSchema {
    return this.config.inputSchema || this.generateCompositeSchema();
  }
  
  async execute(input: unknown, context: ToolUseContext): Promise<ToolResult> {
    const results: ToolResult[] = [];
    let currentInput = input;
    
    for (const tool of this.tools) {
      const result = await tool.execute(currentInput, context);
      results.push(result);
      
      // Transform output for next tool
      if (this.config.transformOutput) {
        currentInput = this.config.transformOutput(result, currentInput);
      } else {
        currentInput = result;
      }
    }
    
    return this.combineResults(results);
  }
}
```

## Tool Security and Permissions

### Tool Permission Framework
```typescript
// Tool-level permission management
export interface ToolPermissions {
  requiredPermissions: Permission[];
  optionalPermissions: Permission[];
  deniedPermissions: Permission[];
  resourceAccess: ResourceAccess;
  networkAccess: NetworkAccess;
  executionLimits: ExecutionLimits;
}

export interface Permission {
  type: PermissionType;
  resource: string;
  action: string;
  conditions?: PermissionCondition[];
}

export enum PermissionType {
  FILE_READ = 'file_read',
  FILE_WRITE = 'file_write',
  FILE_EXECUTE = 'file_execute',
  NETWORK_ACCESS = 'network_access',
  SYSTEM_ACCESS = 'system_access',
  ENVIRONMENT_ACCESS = 'environment_access'
}
```

### Tool Security Validation
```typescript
// Tool security validation framework
export class ToolSecurityValidator {
  async validateToolSecurity(tool: Tool, metadata: ToolMetadata): Promise<SecurityValidationResult> {
    const validation: SecurityValidationResult = {
      isValid: true,
      violations: [],
      warnings: []
    };
    
    // Check input schema security
    const schemaViolations = await this.validateInputSchemaSecurity(tool.inputSchema);
    validation.violations.push(...schemaViolations);
    
    // Check tool code security
    const codeViolations = await this.validateToolCodeSecurity(tool);
    validation.violations.push(...codeViolations);
    
    // Check permissions
    const permissionViolations = await this.validateToolPermissions(metadata.permissions);
    validation.violations.push(...permissionViolations);
    
    // Check dependencies
    const dependencyWarnings = await this.validateToolDependencies(metadata.dependencies);
    validation.warnings.push(...dependencyWarnings);
    
    validation.isValid = validation.violations.length === 0;
    
    return validation;
  }
  
  private async validateInputSchemaSecurity(schema: ToolInputJSONSchema): Promise<SecurityViolation[]> {
    const violations: SecurityViolation[] = [];
    
    // Check for dangerous input types
    if (this.hasDangerousInputTypes(schema)) {
      violations.push({
        type: 'dangerous_input_type',
        description: 'Schema allows potentially dangerous input types',
        severity: 'high'
      });
    }
    
    // Check for insufficient validation
    if (this.hasInsufficientValidation(schema)) {
      violations.push({
        type: 'insufficient_validation',
        description: 'Schema lacks sufficient input validation',
        severity: 'medium'
      });
    }
    
    return violations;
  }
}
```

## Research Implications

### 1. Interface Design Patterns
- **Standardized Interface**: Consistent tool interface across all tool types
- **Type Safety**: Strong TypeScript typing for tool inputs and outputs
- **Extensibility**: Clean extension points for custom tools
- **Validation Framework**: Comprehensive input and result validation

### 2. Execution Architecture
- **Wrapper Pattern**: Standardized execution with error handling and tracking
- **Streaming Support**: First-class support for streaming tool execution
- **Progress Reporting**: Real-time progress tracking for long-running tools
- **Resource Management**: Automatic cleanup and resource management

### 3. Security Engineering
- **Permission Framework**: Granular permission system for tool access
- **Security Validation**: Automated security checking for tool implementations
- **Sandboxing**: Isolated execution environments for untrusted tools
- **Audit Trail**: Complete logging of tool execution and security events

---

**File Reference**: `restored-src/src/Tool.ts` (793 lines), `restored-src/src/tools.ts` (390 lines)  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `tools/`, `services/tools/`, `utils/permissions/`

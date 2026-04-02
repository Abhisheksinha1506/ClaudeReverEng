# Data Flow Analysis

## Introduction

Claude Code processes and transforms data through multiple layers as it moves from user input to AI response. This document provides a comprehensive analysis of the data flow patterns, transformation stages, and data structures that enable the system to deliver intelligent coding assistance.

## Data Flow Overview

### High-Level Data Flow
```mermaid
graph TB
    subgraph "Input Layer"
        UserInput[User Input]
        Validation[Input Validation]
        Normalization[Data Normalization]
    end
    
    subgraph "Processing Layer"
        ContextPreparation[Context Preparation]
        QueryAnalysis[Query Analysis]
        TaskDecomposition[Task Decomposition]
    end
    
    subgraph "Execution Layer"
        ToolExecution[Tool Execution]
        AgentCoordination[Agent Coordination]
        PermissionChecking[Permission Checking]
    end
    
    subgraph "AI Layer"
        PromptConstruction[Prompt Construction]
        ModelInference[Model Inference]
        ResponseParsing[Response Parsing]
    end
    
    subgraph "Output Layer"
        ResultAggregation[Result Aggregation]
        ResponseFormatting[Response Formatting]
        OutputGeneration[Output Generation]
    end
    
    UserInput --> Validation
    Validation --> Normalization
    Normalization --> ContextPreparation
    ContextPreparation --> QueryAnalysis
    QueryAnalysis --> TaskDecomposition
    TaskDecomposition --> ToolExecution
    ToolExecution --> PermissionChecking
    PermissionChecking --> AgentCoordination
    AgentCoordination --> PromptConstruction
    PromptConstruction --> ModelInference
    ModelInference --> ResponseParsing
    ResponseParsing --> ResultAggregation
    ResultAggregation --> ResponseFormatting
    ResponseFormatting --> OutputGeneration
```

## Input Data Flow

### User Input Processing
```typescript
export class UserInputProcessor {
  private validator = new InputValidator();
  private normalizer = new InputNormalizer();
  private contextExtractor = new ContextExtractor();

  async processInput(rawInput: string): Promise<ProcessedInput> {
    // Step 1: Validate input
    const validation = await this.validator.validate(rawInput);
    if (!validation.isValid) {
      throw new InputValidationError(validation.errors);
    }

    // Step 2: Normalize input
    const normalized = await this.normalizer.normalize(rawInput);

    // Step 3: Extract context
    const context = await this.contextExtractor.extract(normalized);

    // Step 4: Create processed input
    return {
      original: rawInput,
      normalized,
      context,
      metadata: {
        timestamp: new Date(),
        inputType: this.detectInputType(normalized),
        complexity: this.calculateComplexity(normalized),
        estimatedTokens: this.estimateTokens(normalized)
      }
    };
  }

  private detectInputType(input: string): InputType {
    if (input.startsWith('/')) return 'command';
    if (input.includes('```')) return 'code';
    if (input.includes('?')) return 'question';
    return 'general';
  }

  private calculateComplexity(input: string): Complexity {
    const factors = {
      length: input.length,
      codeBlocks: (input.match(/```/g) || []).length / 2,
      references: (input.match(/@\w+/g) || []).length,
      complexity: (input.match(/复杂|复杂|difficult|hard/g) || []).length
    };

    const score = Object.values(factors).reduce((sum, value) => sum + value, 0);
    
    if (score < 5) return 'simple';
    if (score < 15) return 'medium';
    return 'complex';
  }

  private estimateTokens(input: string): number {
    // Rough token estimation (4 chars ≈ 1 token)
    return Math.ceil(input.length / 4);
  }
}
```

### Input Validation Pipeline
```typescript
export class InputValidationPipeline {
  private stages: ValidationStage[] = [
    new BasicValidationStage(),
    new SecurityValidationStage(),
    new ContentValidationStage(),
    new FormatValidationStage()
  ];

  async validate(input: string): Promise<ValidationResult> {
    const errors: ValidationError[] = [];
    const warnings: ValidationWarning[] = [];

    for (const stage of this.stages) {
      const result = await stage.validate(input);
      
      errors.push(...result.errors);
      warnings.push(...result.warnings);
      
      // Stop on critical errors
      if (result.errors.some(e => e.severity === 'critical')) {
        break;
      }
    }

    return {
      isValid: errors.length === 0,
      errors,
      warnings
    };
  }
}

class BasicValidationStage implements ValidationStage {
  async validate(input: string): Promise<ValidationResult> {
    const errors: ValidationError[] = [];
    const warnings: ValidationWarning[] = [];

    // Check for empty input
    if (!input || input.trim().length === 0) {
      errors.push({
        code: 'EMPTY_INPUT',
        message: 'Input cannot be empty',
        severity: 'critical'
      });
    }

    // Check for excessive length
    if (input.length > 50000) {
      errors.push({
        code: 'INPUT_TOO_LONG',
        message: 'Input exceeds maximum length',
        severity: 'critical'
      });
    } else if (input.length > 20000) {
      warnings.push({
        code: 'LONG_INPUT',
        message: 'Input is very long and may take longer to process'
      });
    }

    return { isValid: errors.length === 0, errors, warnings };
  }
}

class SecurityValidationStage implements ValidationStage {
  async validate(input: string): Promise<ValidationResult> {
    const errors: ValidationError[] = [];
    const warnings: ValidationWarning[] = [];

    // Check for suspicious patterns
    const suspiciousPatterns = [
      /eval\s*\(/gi,
      /exec\s*\(/gi,
      /system\s*\(/gi,
      /<script/gi,
      /javascript:/gi
    ];

    for (const pattern of suspiciousPatterns) {
      if (pattern.test(input)) {
        errors.push({
          code: 'SUSPICIOUS_PATTERN',
          message: 'Input contains potentially dangerous patterns',
          severity: 'critical'
        });
        break;
      }
    }

    // Check for personal information
    const piiPatterns = [
      /\b\d{3}-\d{2}-\d{4}\b/g, // SSN
      /\b\d{4}[-\s]?\d{4}[-\s]?\d{4}[-\s]?\d{4}\b/g, // Credit card
      /\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b/g // Email
    ];

    for (const pattern of piiPatterns) {
      if (pattern.test(input)) {
        warnings.push({
          code: 'PERSONAL_INFO',
          message: 'Input may contain personal information'
        });
      }
    }

    return { isValid: errors.length === 0, errors, warnings };
  }
}
```

## Context Data Flow

### Context Management
```typescript
export class ContextManager {
  private contextStore = new ContextStore();
  private contextBuilder = new ContextBuilder();
  private contextOptimizer = new ContextOptimizer();

  async prepareContext(input: ProcessedInput, session: Session): Promise<PreparedContext> {
    // Step 1: Build initial context
    const initialContext = await this.contextBuilder.build(input, session);

    // Step 2: Optimize context for token usage
    const optimizedContext = await this.contextOptimizer.optimize(initialContext);

    // Step 3: Store context
    await this.contextStore.store(session.id, optimizedContext);

    return optimizedContext;
  }

  async updateContext(sessionId: string, update: ContextUpdate): Promise<void> {
    const currentContext = await this.contextStore.get(sessionId);
    if (!currentContext) return;

    // Apply update
    const updatedContext = await this.applyContextUpdate(currentContext, update);

    // Re-optimize if needed
    const optimizedContext = await this.contextOptimizer.optimize(updatedContext);

    // Store updated context
    await this.contextStore.store(sessionId, optimizedContext);
  }

  private async applyContextUpdate(
    context: PreparedContext,
    update: ContextUpdate
  ): Promise<PreparedContext> {
    switch (update.type) {
      case 'add_message':
        return this.addMessageToContext(context, update.data);
      case 'add_tool_result':
        return this.addToolResultToContext(context, update.data);
      case 'add_file_content':
        return this.addFileContentToContext(context, update.data);
      default:
        return context;
    }
  }

  private async addMessageToContext(
    context: PreparedContext,
    message: Message
  ): Promise<PreparedContext> {
    return {
      ...context,
      messages: [...context.messages, message],
      metadata: {
        ...context.metadata,
        lastUpdated: new Date(),
        messageCount: context.messages.length + 1
      }
    };
  }

  private async addToolResultToContext(
    context: PreparedContext,
    toolResult: ToolResult
  ): Promise<PreparedContext> {
    return {
      ...context,
      toolResults: [...context.toolResults, toolResult],
      metadata: {
        ...context.metadata,
        lastUpdated: new Date(),
        toolResultCount: context.toolResults.length + 1
      }
    };
  }
}
```

### Context Optimization
```typescript
export class ContextOptimizer {
  private tokenCounter = new TokenCounter();
  private contentSummarizer = new ContentSummarizer();
  private relevanceScorer = new RelevanceScorer();

  async optimize(context: PreparedContext): Promise<PreparedContext> {
    const maxTokens = context.maxTokens || 128000;
    const currentTokens = await this.tokenCounter.count(context);

    if (currentTokens <= maxTokens) {
      return context;
    }

    // Need to optimize
    return await this.optimizeForTokens(context, maxTokens);
  }

  private async optimizeForTokens(
    context: PreparedContext,
    maxTokens: number
  ): Promise<PreparedContext> {
    // Strategy 1: Remove old messages
    let optimized = await this.removeOldMessages(context, maxTokens);
    
    // Strategy 2: Summarize content if still too large
    if (await this.tokenCounter.count(optimized) > maxTokens) {
      optimized = await this.summarizeContent(optimized, maxTokens);
    }

    // Strategy 3: Remove low-relevance content
    if (await this.tokenCounter.count(optimized) > maxTokens) {
      optimized = await this.removeLowRelevanceContent(optimized, maxTokens);
    }

    return optimized;
  }

  private async removeOldMessages(
    context: PreparedContext,
    maxTokens: number
  ): Promise<PreparedContext> {
    const messages = [...context.messages];
    let tokens = 0;
    const keptMessages: Message[] = [];

    // Keep recent messages, starting from the end
    for (let i = messages.length - 1; i >= 0; i--) {
      const messageTokens = await this.tokenCounter.countMessage(messages[i]);
      
      if (tokens + messageTokens <= maxTokens * 0.8) { // Leave room for other content
        keptMessages.unshift(messages[i]);
        tokens += messageTokens;
      }
    }

    return {
      ...context,
      messages: keptMessages,
      metadata: {
        ...context.metadata,
        optimizationApplied: 'removed_old_messages',
        originalTokenCount: await this.tokenCounter.count(context),
        optimizedTokenCount: tokens
      }
    };
  }

  private async summarizeContent(
    context: PreparedContext,
    maxTokens: number
  ): Promise<PreparedContext> {
    const summarizedMessages: Message[] = [];

    for (const message of context.messages) {
      const messageTokens = await this.tokenCounter.countMessage(message);
      
      if (messageTokens > 1000) { // Summarize long messages
        const summary = await this.contentSummarizer.summarize(message.content);
        summarizedMessages.push({
          ...message,
          content: summary,
          metadata: {
            ...message.metadata,
            summarized: true,
            originalLength: message.content.length
          }
        });
      } else {
        summarizedMessages.push(message);
      }
    }

    return {
      ...context,
      messages: summarizedMessages,
      metadata: {
        ...context.metadata,
        optimizationApplied: 'summarized_content'
      }
    };
  }
}
```

## Tool Execution Data Flow

### Tool Execution Pipeline
```typescript
export class ToolExecutionPipeline {
  private toolRegistry = new ToolRegistry();
  private permissionEngine = new PermissionEngine();
  private executionEngine = new ExecutionEngine();
  private resultProcessor = new ResultProcessor();

  async executeToolCall(toolCall: ToolCall, context: ExecutionContext): Promise<ToolResult> {
    // Step 1: Validate tool call
    const validation = await this.validateToolCall(toolCall);
    if (!validation.isValid) {
      throw new ToolValidationError(validation.errors);
    }

    // Step 2: Check permissions
    const permission = await this.permissionEngine.checkPermissions(
      toolCall.name,
      toolCall.input
    );
    
    if (!permission.allowed) {
      throw new PermissionDeniedError(permission.reason);
    }

    // Step 3: Execute tool
    const rawResult = await this.executionEngine.execute(toolCall, context);

    // Step 4: Process result
    const processedResult = await this.resultProcessor.process(rawResult, context);

    return processedResult;
  }

  private async validateToolCall(toolCall: ToolCall): Promise<ToolValidationResult> {
    const tool = await this.toolRegistry.getTool(toolCall.name);
    if (!tool) {
      return {
        isValid: false,
        errors: [`Tool not found: ${toolCall.name}`]
      };
    }

    return await tool.validateInput(toolCall.input);
  }
}
```

### Execution Engine
```typescript
export class ExecutionEngine {
  private sandboxManager = new SandboxManager();
  private resourceMonitor = new ResourceMonitor();
  private timeoutManager = new TimeoutManager();

  async execute(
    toolCall: ToolCall,
    context: ExecutionContext
  ): Promise<RawToolResult> {
    // Create execution environment
    const sandbox = await this.sandboxManager.createSandbox(toolCall.name);
    
    // Setup resource monitoring
    const monitorId = await this.resourceMonitor.startMonitoring(toolCall.id);
    
    // Setup timeout
    const timeoutId = this.timeoutManager.setupTimeout(
      toolCall.name,
      this.getTimeout(toolCall.name)
    );

    try {
      // Execute tool in sandbox
      const result = await sandbox.execute(toolCall.input, context);
      
      return {
        success: true,
        data: result,
        executionTime: Date.now() - context.startTime,
        resourceUsage: await this.resourceMonitor.getUsage(monitorId)
      };

    } catch (error) {
      return {
        success: false,
        error: error.message,
        executionTime: Date.now() - context.startTime,
        resourceUsage: await this.resourceMonitor.getUsage(monitorId)
      };

    } finally {
      // Cleanup
      await this.sandboxManager.destroySandbox(sandbox.id);
      await this.resourceMonitor.stopMonitoring(monitorId);
      this.timeoutManager.clearTimeout(timeoutId);
    }
  }

  private getTimeout(toolName: string): number {
    const timeouts: Record<string, number> = {
      'file_read': 5000,
      'file_write': 10000,
      'bash': 30000,
      'web_fetch': 15000,
      'agent': 60000
    };

    return timeouts[toolName] || 10000;
  }
}
```

## AI Model Data Flow

### Prompt Construction
```typescript
export class PromptConstructor {
  private templateEngine = new TemplateEngine();
  private contextFormatter = new ContextFormatter();
  private instructionBuilder = new InstructionBuilder();

  async constructPrompt(
    query: string,
    context: PreparedContext,
    tools: ToolInfo[]
  ): Promise<ConstructedPrompt> {
    // Step 1: Format context
    const formattedContext = await this.contextFormatter.format(context);

    // Step 2: Build instructions
    const instructions = await this.instructionBuilder.build(query, tools);

    // Step 3: Apply template
    const prompt = await this.templateEngine.apply({
      query,
      context: formattedContext,
      instructions,
      tools: this.formatTools(tools)
    });

    return {
      prompt,
      metadata: {
        tokenCount: await this.countTokens(prompt),
        constructionTime: Date.now(),
        contextSize: formattedContext.length,
        toolCount: tools.length
      }
    };
  }

  private formatTools(tools: ToolInfo[]): FormattedTool[] {
    return tools.map(tool => ({
      name: tool.name,
      description: tool.description,
      parameters: tool.inputSchema
    }));
  }

  private async countTokens(prompt: string): Promise<number> {
    // Token counting implementation
    return Math.ceil(prompt.length / 4);
  }
}
```

### Model Inference
```typescript
export class ModelInference {
  private modelClient = new ModelClient();
  private responseParser = new ResponseParser();
  private retryHandler = new RetryHandler();

  async inference(prompt: ConstructedPrompt): Promise<ModelResponse> {
    // Step 1: Prepare request
    const request = this.prepareRequest(prompt);

    // Step 2: Execute with retry logic
    const response = await this.retryHandler.execute(
      () => this.modelClient.completion(request),
      {
        maxRetries: 3,
        backoffMs: 1000
      }
    );

    // Step 3: Parse response
    const parsed = await this.responseParser.parse(response);

    return {
      content: parsed.content,
      toolCalls: parsed.toolCalls,
      usage: response.usage,
      metadata: {
        model: request.model,
        temperature: request.temperature,
        maxTokens: request.maxTokens,
        responseTime: Date.now() - prompt.metadata.constructionTime
      }
    };
  }

  private prepareRequest(prompt: ConstructedPrompt): ModelRequest {
    return {
      model: 'claude-3-sonnet',
      messages: [
        {
          role: 'user',
          content: prompt.prompt
        }
      ],
      maxTokens: 4096,
      temperature: 0.7,
      tools: prompt.tools
    };
  }
}
```

## Response Processing Data Flow

### Response Aggregation
```typescript
export class ResponseAggregator {
  private resultCollector = new ResultCollector();
  private responseBuilder = new ResponseBuilder();
  private metadataCollector = new MetadataCollector();

  async aggregateResponse(
    modelResponse: ModelResponse,
    toolResults: ToolResult[],
    context: PreparedContext
  ): Promise<AggregatedResponse> {
    // Step 1: Collect all results
    const allResults = await this.resultCollector.collect(
      modelResponse,
      toolResults,
      context
    );

    // Step 2: Build response
    const response = await this.responseBuilder.build(allResults);

    // Step 3: Collect metadata
    const metadata = await this.metadataCollector.collect(allResults);

    return {
      content: response.content,
      toolResults: response.toolResults,
      metadata: {
        ...metadata,
        queryTime: Date.now(),
        totalTokens: modelResponse.usage?.totalTokens || 0,
        toolCount: toolResults.length,
        success: response.success
      }
    };
  }
}
```

### Response Formatting
```typescript
export class ResponseFormatter {
  private markdownRenderer = new MarkdownRenderer();
  private codeHighlighter = new CodeHighlighter();
  private emojiProcessor = new EmojiProcessor();

  async formatResponse(
    aggregatedResponse: AggregatedResponse,
    format: ResponseFormat = 'markdown'
  ): Promise<FormattedResponse> {
    switch (format) {
      case 'markdown':
        return await this.formatAsMarkdown(aggregatedResponse);
      case 'plain':
        return await this.formatAsPlainText(aggregatedResponse);
      case 'json':
        return await this.formatAsJSON(aggregatedResponse);
      default:
        throw new Error(`Unknown format: ${format}`);
    }
  }

  private async formatAsMarkdown(response: AggregatedResponse): Promise<FormattedResponse> {
    let formatted = response.content;

    // Process code blocks
    formatted = await this.codeHighlighter.highlight(formatted);

    // Process emojis
    formatted = await this.emojiProcessor.process(formatted);

    // Add tool results section
    if (response.toolResults.length > 0) {
      formatted += '\n\n## Tool Results\n\n';
      for (const result of response.toolResults) {
        formatted += `### ${result.toolName}\n`;
        formatted += `${result.success ? '✅' : '❌'} ${result.success ? 'Success' : 'Failed'}\n`;
        if (result.data) {
          formatted += `\n\`\`\`\n${JSON.stringify(result.data, null, 2)}\n\`\`\`\n`;
        }
        if (result.error) {
          formatted += `\n**Error:** ${result.error}\n`;
        }
        formatted += '\n';
      }
    }

    return {
      content: formatted,
      format: 'markdown',
      metadata: response.metadata
    };
  }
}
```

## Data Flow Monitoring

### Flow Analytics
```typescript
export class FlowAnalytics {
  private flowTracker = new FlowTracker();
  private performanceAnalyzer = new PerformanceAnalyzer();
  private bottleneckDetector = new BottleneckDetector();

  async analyzeFlow(sessionId: string): Promise<FlowAnalysis> {
    // Get flow data
    const flowData = await this.flowTracker.getFlowData(sessionId);

    // Analyze performance
    const performance = await this.performanceAnalyzer.analyze(flowData);

    // Detect bottlenecks
    const bottlenecks = await this.bottleneckDetector.detect(flowData);

    return {
      sessionId,
      stages: flowData.stages,
      performance,
      bottlenecks,
      recommendations: this.generateRecommendations(performance, bottlenecks)
    };
  }

  private generateRecommendations(
    performance: PerformanceAnalysis,
    bottlenecks: Bottleneck[]
  ): string[] {
    const recommendations: string[] = [];

    // Performance-based recommendations
    if (performance.averageStageTime > 5000) {
      recommendations.push('Consider optimizing slow stages to improve overall performance');
    }

    // Bottleneck-based recommendations
    for (const bottleneck of bottlenecks) {
      switch (bottleneck.stage) {
        case 'context_preparation':
          recommendations.push('Optimize context preparation by reducing context size');
          break;
        case 'tool_execution':
          recommendations.push('Consider using faster tools or parallel execution');
          break;
        case 'model_inference':
          recommendations.push('Use smaller model or reduce prompt complexity');
          break;
      }
    }

    return recommendations;
  }
}
```

## Research Implications

### 1. Data Flow Architecture
- **Multi-Stage Processing**: Clear separation of concerns across processing stages
- **Data Transformation**: Systematic data transformation and validation
- **Context Optimization**: Intelligent context management for token efficiency
- **Pipeline Patterns**: Consistent pipeline patterns for data processing

### 2. Performance Optimization
- **Token Management**: Sophisticated token counting and optimization
- **Caching Strategies**: Multi-level caching for frequently used data
- **Parallel Processing**: Parallel execution where possible
- **Resource Monitoring**: Real-time resource usage tracking

### 3. Quality Assurance
- **Input Validation**: Comprehensive input validation and sanitization
- **Error Handling**: Robust error handling and recovery mechanisms
- **Flow Monitoring**: Real-time flow analytics and bottleneck detection
- **Response Formatting**: Consistent and high-quality response formatting

---

**File Reference**: `restored-src/src/`, `restored-src/src/QueryEngine.ts`, `restored-src/src/context/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: All data processing components and flow patterns

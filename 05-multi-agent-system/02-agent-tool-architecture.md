# Agent Tool Architecture

## Introduction

The AgentTool is the core component that enables agent spawning and management within Claude Code's multi-agent system. This 233KB implementation provides sophisticated agent lifecycle management, isolation strategies, and coordination capabilities.

## Agent Tool Core Implementation

### Base Tool Structure
```typescript
// Agent tool input schema (233KB file)
const baseInputSchema = z.object({
  description: z.string().describe('A short (3-5 word) description of the task'),
  prompt: z.string().describe('The task for the agent to perform'),
  subagent_type: z.string().optional().describe('The type of specialized agent to use for this task'),
  model: z.enum(['sonnet', 'opus', 'haiku']).optional().describe("Optional model override for this agent."),
  run_in_background: z.boolean().optional().describe('Set to true to run this agent in the background.'),
  name: z.string().optional().describe('Name for the spawned agent'),
  team_name: z.string().optional().describe('Team name for spawning'),
  mode: z.string().optional().describe('Permission mode for spawned agent'),
  isolation: z.enum(['worktree', 'remote']).optional().describe('Isolation mode'),
  cwd: z.string().optional().describe('Working directory override')
});
```

### AgentTool Class Implementation
```typescript
// Main AgentTool implementation
export class AgentTool implements Tool<AgentInput, AgentResult> {
  name = 'agent';
  description = 'Spawn and manage AI agents for specialized tasks';
  
  inputSchema = baseInputSchema;
  
  constructor(
    private agentManager: AgentManager,
    private coordinatorMode: CoordinatorMode,
    private isolationManager: IsolationManager
  ) {}
  
  async execute(input: AgentInput, context: ToolUseContext): Promise<AgentResult> {
    // 1. Validate agent configuration
    const agentConfig = await this.validateAgentConfig(input, context);
    
    // 2. Check permissions and constraints
    const permissionResult = await this.checkAgentPermissions(agentConfig, context);
    if (!permissionResult.allowed) {
      return this.createPermissionDeniedResult(permissionResult);
    }
    
    // 3. Create agent ID and metadata
    const agentId = createAgentId();
    const agentMetadata = this.createAgentMetadata(agentConfig, agentId);
    
    // 4. Setup execution environment
    const executionEnv = await this.setupAgentEnvironment(agentConfig, agentId);
    
    // 5. Execute agent
    const result = await this.executeAgent(agentConfig, executionEnv);
    
    // 6. Cleanup and finalization
    await this.cleanupAgentEnvironment(agentId, executionEnv);
    
    return result;
  }
  
  private async validateAgentConfig(
    input: AgentInput,
    context: ToolUseContext
  ): Promise<AgentConfig> {
    const config: AgentConfig = {
      id: createAgentId(),
      description: input.description,
      prompt: input.prompt,
      agentType: input.subagent_type || 'general_purpose',
      model: input.model || 'sonnet',
      runInBackground: input.run_in_background || false,
      name: input.name || `agent-${Date.now()}`,
      teamName: input.team_name,
      permissionMode: input.mode || 'default',
      isolation: input.isolation || 'worktree',
      cwd: input.cwd || context.cwd,
      createdAt: new Date()
    };
    
    // Validate agent type
    if (!this.isValidAgentType(config.agentType)) {
      throw new Error(`Invalid agent type: ${config.agentType}`);
    }
    
    // Validate isolation mode compatibility
    if (!this.isIsolationCompatible(config.agentType, config.isolation)) {
      throw new Error(`Incompatible isolation mode: ${config.isolation} for agent type: ${config.agentType}`);
    }
    
    // Validate team configuration
    if (config.teamName && !this.isValidTeam(config.teamName)) {
      throw new Error(`Invalid team name: ${config.teamName}`);
    }
    
    return config;
  }
  
  private async checkAgentPermissions(
    config: AgentConfig,
    context: ToolUseContext
  ): Promise<PermissionResult> {
    // Check if agent spawning is allowed
    if (!context.canUseTool('agent', config)) {
      return {
        allowed: false,
        reason: 'Agent spawning not permitted',
        requiresConfirmation: false
      };
    }
    
    // Check concurrent agent limits
    const activeAgents = await this.agentManager.getActiveAgentCount();
    const maxAgents = this.getMaxConcurrentAgents();
    
    if (activeAgents >= maxAgents) {
      return {
        allowed: false,
        reason: `Maximum concurrent agents reached (${maxAgents})`,
        requiresConfirmation: false
      };
    }
    
    // Check resource availability
    const resourceCheck = await this.checkResourceAvailability(config);
    if (!resourceCheck.available) {
      return {
        allowed: false,
        reason: `Insufficient resources: ${resourceCheck.reason}`,
        requiresConfirmation: false
      };
    }
    
    // Check team-specific permissions
    if (config.teamName) {
      const teamPermission = await this.checkTeamPermissions(config, context);
      if (!teamPermission.allowed) {
        return teamPermission;
      }
    }
    
    return { allowed: true };
  }
  
  private async executeAgent(
    config: AgentConfig,
    executionEnv: AgentExecutionEnvironment
  ): Promise<AgentResult> {
    try {
      // Create agent instance
      const agent = await this.createAgentInstance(config, executionEnv);
      
      // Register agent
      await this.agentManager.registerAgent(agent);
      
      // Execute agent task
      const executionResult = await this.runAgentExecution(agent, config);
      
      // Process result
      return await this.processAgentResult(executionResult, config);
      
    } catch (error) {
      return this.createErrorResult(error, config);
    }
  }
  
  private async createAgentInstance(
    config: AgentConfig,
    executionEnv: AgentExecutionEnvironment
  ): Promise<AgentInstance> {
    // Determine agent capabilities based on type
    const capabilities = await this.determineAgentCapabilities(config.agentType);
    
    // Setup agent tools
    const agentTools = await this.setupAgentTools(config, capabilities);
    
    // Create agent context
    const agentContext: AgentContext = {
      id: config.id,
      name: config.name,
      type: config.agentType,
      model: config.model,
      tools: agentTools,
      permissions: this.determineAgentPermissions(config),
      isolation: config.isolation,
      environment: executionEnv,
      teamName: config.teamName,
      createdAt: new Date()
    };
    
    // Initialize agent
    const agent = new AgentInstance(agentContext);
    
    // Setup lifecycle handlers
    this.setupAgentLifecycle(agent, config);
    
    return agent;
  }
  
  private async runAgentExecution(
    agent: AgentInstance,
    config: AgentConfig
  ): Promise<AgentExecutionResult> {
    const startTime = Date.now();
    
    try {
      // Prepare agent prompt
      const agentPrompt = await this.prepareAgentPrompt(config, agent);
      
      // Execute agent query
      const queryResult = await agent.execute(agentPrompt);
      
      const executionTime = Date.now() - startTime;
      
      return {
        success: true,
        agentId: agent.id,
        result: queryResult,
        executionTime,
        prompt: agentPrompt,
        metadata: {
          agentType: config.agentType,
          model: config.model,
          isolation: config.isolation,
          teamName: config.teamName
        }
      };
      
    } catch (error) {
      const executionTime = Date.now() - startTime;
      
      return {
        success: false,
        agentId: agent.id,
        error: error.message,
        executionTime,
        metadata: {
          agentType: config.agentType,
          model: config.model,
          isolation: config.isolation,
          teamName: config.teamName
        }
      };
    }
  }
}
```

## Agent Types and Specialization

### Built-in Agent Definitions
```typescript
// Built-in agent type definitions
export const BUILTIN_AGENT_TYPES: Record<string, AgentTypeDefinition> = {
  general_purpose: {
    name: 'general_purpose',
    description: 'General purpose coding assistant',
    model: 'sonnet',
    capabilities: ['file_edit', 'bash', 'web_fetch', 'read'],
    systemPrompt: 'You are a helpful AI assistant for coding tasks.',
    permissionMode: 'default',
    isolationMode: 'worktree',
    tools: ['file_edit', 'file_read', 'bash', 'web_fetch'],
    maxExecutionTime: 300000, // 5 minutes
    resourceRequirements: {
      cpu: 10,
      memory: 512 * 1024 * 1024, // 512MB
      network: false
    }
  },
  
  code_reviewer: {
    name: 'code_reviewer',
    description: 'Specialized code review agent',
    model: 'sonnet',
    capabilities: ['file_read', 'bash', 'web_fetch'],
    systemPrompt: 'You are a code reviewer focused on code quality, security, and best practices.',
    permissionMode: 'read_only',
    isolationMode: 'worktree',
    tools: ['file_read', 'bash', 'web_fetch'],
    maxExecutionTime: 600000, // 10 minutes
    resourceRequirements: {
      cpu: 15,
      memory: 768 * 1024 * 1024, // 768MB
      network: true
    }
  },
  
  documentation_writer: {
    name: 'documentation_writer',
    description: 'Documentation and technical writing specialist',
    model: 'sonnet',
    capabilities: ['file_edit', 'file_read', 'web_fetch'],
    systemPrompt: 'You are a technical writer specializing in clear, comprehensive documentation.',
    permissionMode: 'default',
    isolationMode: 'worktree',
    tools: ['file_edit', 'file_read', 'web_fetch'],
    maxExecutionTime: 300000, // 5 minutes
    resourceRequirements: {
      cpu: 10,
      memory: 512 * 1024 * 1024, // 512MB
      network: true
    }
  },
  
  debug_assistant: {
    name: 'debug_assistant',
    description: 'Debugging and troubleshooting specialist',
    model: 'sonnet',
    capabilities: ['file_read', 'bash', 'web_fetch'],
    systemPrompt: 'You are a debugging specialist focused on identifying and resolving issues.',
    permissionMode: 'read_only',
    isolationMode: 'worktree',
    tools: ['file_read', 'bash', 'web_fetch'],
    maxExecutionTime: 600000, // 10 minutes
    resourceRequirements: {
      cpu: 20,
      memory: 1024 * 1024 * 1024, // 1GB
      network: true
    }
  },
  
  security_analyzer: {
    name: 'security_analyzer',
    description: 'Security analysis and vulnerability assessment',
    model: 'opus',
    capabilities: ['file_read', 'bash', 'web_fetch'],
    systemPrompt: 'You are a security expert focused on identifying vulnerabilities and security issues.',
    permissionMode: 'read_only',
    isolationMode: 'worktree',
    tools: ['file_read', 'bash', 'web_fetch'],
    maxExecutionTime: 900000, // 15 minutes
    resourceRequirements: {
      cpu: 25,
      memory: 1536 * 1024 * 1024, // 1.5GB
      network: true
    }
  },
  
  code_generator: {
    name: 'code_generator',
    description: 'Code generation and implementation specialist',
    model: 'sonnet',
    capabilities: ['file_edit', 'file_read', 'bash', 'web_fetch'],
    systemPrompt: 'You are a code generation specialist focused on implementing robust, maintainable code.',
    permissionMode: 'default',
    isolationMode: 'worktree',
    tools: ['file_edit', 'file_read', 'bash', 'web_fetch'],
    maxExecutionTime: 300000, // 5 minutes
    resourceRequirements: {
      cpu: 15,
      memory: 768 * 1024 * 1024, // 768MB
      network: false
    }
  },
  
  test_engineer: {
    name: 'test_engineer',
    description: 'Test case generation and testing specialist',
    model: 'sonnet',
    capabilities: ['file_edit', 'file_read', 'bash', 'web_fetch'],
    systemPrompt: 'You are a test engineer focused on comprehensive testing strategies.',
    permissionMode: 'default',
    isolationMode: 'worktree',
    tools: ['file_edit', 'file_read', 'bash', 'web_fetch'],
    maxExecutionTime: 600000, // 10 minutes
    resourceRequirements: {
      cpu: 15,
      memory: 768 * 1024 * 1024, // 768MB
      network: false
    }
  }
};
```

### Agent Capability System
```typescript
// Agent capability management
export class AgentCapabilityManager {
  private capabilities = new Map<string, AgentCapability>();
  private capabilityMatrix = new Map<string, Set<string>>();

  constructor() {
    this.initializeCapabilities();
  }

  private initializeCapabilities(): void {
    // Define core capabilities
    this.capabilities.set('file_edit', {
      name: 'file_edit',
      description: 'Can edit files',
      requiredTools: ['file_edit'],
      permissionMode: 'default',
      isolationRequirement: 'worktree',
      resourceMultiplier: 1.0
    });

    this.capabilities.set('file_read', {
      name: 'file_read',
      description: 'Can read files',
      requiredTools: ['file_read'],
      permissionMode: 'read_only',
      isolationRequirement: 'none',
      resourceMultiplier: 0.5
    });

    this.capabilities.set('bash', {
      name: 'bash',
      description: 'Can execute bash commands',
      requiredTools: ['bash'],
      permissionMode: 'default',
      isolationRequirement: 'worktree',
      resourceMultiplier: 1.5
    });

    this.capabilities.set('web_fetch', {
      name: 'web_fetch',
      description: 'Can fetch web content',
      requiredTools: ['web_fetch'],
      permissionMode: 'default',
      isolationRequirement: 'none',
      resourceMultiplier: 0.8
    });

    this.capabilities.set('agent_spawning', {
      name: 'agent_spawning',
      description: 'Can spawn other agents',
      requiredTools: ['agent'],
      permissionMode: 'coordinator',
      isolationRequirement: 'coordinator',
      resourceMultiplier: 2.0
    });

    // Build capability matrix for agent types
    this.buildCapabilityMatrix();
  }

  private buildCapabilityMatrix(): void {
    // General purpose agent capabilities
    this.capabilityMatrix.set('general_purpose', new Set([
      'file_edit', 'file_read', 'bash', 'web_fetch'
    ]));

    // Code reviewer capabilities (read-only)
    this.capabilityMatrix.set('code_reviewer', new Set([
      'file_read', 'bash', 'web_fetch'
    ]));

    // Documentation writer capabilities
    this.capabilityMatrix.set('documentation_writer', new Set([
      'file_edit', 'file_read', 'web_fetch'
    ]));

    // Debug assistant capabilities
    this.capabilityMatrix.set('debug_assistant', new Set([
      'file_read', 'bash', 'web_fetch'
    ]));

    // Security analyzer capabilities
    this.capabilityMatrix.set('security_analyzer', new Set([
      'file_read', 'bash', 'web_fetch'
    ]));

    // Code generator capabilities
    this.capabilityMatrix.set('code_generator', new Set([
      'file_edit', 'file_read', 'bash', 'web_fetch'
    ]));

    // Test engineer capabilities
    this.capabilityMatrix.set('test_engineer', new Set([
      'file_edit', 'file_read', 'bash', 'web_fetch'
    ]));
  }

  getAgentCapabilities(agentType: string): AgentCapability[] {
    const capabilityNames = this.capabilityMatrix.get(agentType);
    if (!capabilityNames) {
      return [];
    }

    return Array.from(capabilityNames)
      .map(name => this.capabilities.get(name))
      .filter(Boolean) as AgentCapability[];
  }

  validateAgentCapabilities(
    agentType: string,
    requestedCapabilities: string[]
  ): CapabilityValidation {
    const availableCapabilities = this.capabilityMatrix.get(agentType) || new Set();
    const validation: CapabilityValidation = {
      isValid: true,
      missingCapabilities: [],
      extraCapabilities: []
    };

    for (const capability of requestedCapabilities) {
      if (!availableCapabilities.has(capability)) {
        validation.missingCapabilities.push(capability);
        validation.isValid = false;
      }
    }

    return validation;
  }

  calculateResourceRequirements(
    agentType: string,
    baseRequirements: ResourceRequirements
  ): ResourceRequirements {
    const capabilities = this.getAgentCapabilities(agentType);
    
    let cpuMultiplier = 1.0;
    let memoryMultiplier = 1.0;
    let networkRequired = false;

    for (const capability of capabilities) {
      cpuMultiplier *= capability.resourceMultiplier;
      memoryMultiplier *= capability.resourceMultiplier;
      
      if (capability.name === 'web_fetch') {
        networkRequired = true;
      }
    }

    return {
      cpu: Math.round(baseRequirements.cpu * cpuMultiplier),
      memory: Math.round(baseRequirements.memory * memoryMultiplier),
      network: baseRequirements.network || networkRequired
    };
  }
}
```

## Agent Lifecycle Management

### Agent Instance Class
```typescript
// Individual agent instance implementation
export class AgentInstance {
  private status: AgentStatus = 'initializing';
  private executionHistory: AgentExecution[] = [];
  private currentExecution?: AgentExecution;
  private metrics: AgentMetrics;

  constructor(
    private context: AgentContext,
    private executionEngine: AgentExecutionEngine
  ) {
    this.metrics = this.initializeMetrics();
    this.setupEventHandlers();
  }

  async execute(prompt: string): Promise<AgentQueryResult> {
    const executionId = generateExecutionId();
    const startTime = Date.now();

    try {
      // Update status
      this.status = 'running';
      
      // Create execution context
      const execution: AgentExecution = {
        id: executionId,
        prompt,
        startTime: new Date(),
        status: 'running'
      };

      this.currentExecution = execution;
      this.executionHistory.push(execution);

      // Execute through engine
      const result = await this.executionEngine.execute(prompt, this.context);

      // Update execution
      execution.endTime = new Date();
      execution.status = 'completed';
      execution.result = result;
      execution.duration = Date.now() - startTime;

      // Update metrics
      this.updateMetrics(execution);

      // Update status
      this.status = 'idle';

      return result;

    } catch (error) {
      // Handle execution error
      if (this.currentExecution) {
        this.currentExecution.endTime = new Date();
        this.currentExecution.status = 'failed';
        this.currentExecution.error = error.message;
        this.currentExecution.duration = Date.now() - startTime;
      }

      this.status = 'error';
      this.metrics.errorCount++;

      throw error;
    } finally {
      this.currentExecution = undefined;
    }
  }

  async terminate(): Promise<void> {
    if (this.status === 'terminated') return;

    // Cancel current execution
    if (this.currentExecution) {
      await this.executionEngine.cancel(this.currentExecution.id);
    }

    // Cleanup resources
    await this.cleanup();

    // Update status
    this.status = 'terminated';
  }

  private setupEventHandlers(): void {
    // Handle execution events
    this.executionEngine.on('progress', (event: AgentProgressEvent) => {
      if (this.currentExecution) {
        this.currentExecution.progress = event.progress;
        this.currentExecution.lastUpdate = new Date();
      }
    });

    // Handle resource events
    this.executionEngine.on('resource_warning', (event: ResourceWarningEvent) => {
      this.metrics.resourceWarnings++;
      logAgentWarning(`Resource warning for agent ${this.context.id}`, event);
    });
  }

  private initializeMetrics(): AgentMetrics {
    return {
      totalExecutions: 0,
      successfulExecutions: 0,
      failedExecutions: 0,
      errorCount: 0,
      averageExecutionTime: 0,
      totalExecutionTime: 0,
      resourceWarnings: 0,
      createdAt: new Date(),
      lastActivity: new Date()
    };
  }

  private updateMetrics(execution: AgentExecution): void {
    this.metrics.totalExecutions++;
    this.metrics.totalExecutionTime += execution.duration || 0;
    this.metrics.averageExecutionTime = 
      this.metrics.totalExecutionTime / this.metrics.totalExecutions;

    if (execution.status === 'completed') {
      this.metrics.successfulExecutions++;
    } else if (execution.status === 'failed') {
      this.metrics.failedExecutions++;
    }

    this.metrics.lastActivity = new Date();
  }

  private async cleanup(): Promise<void> {
    // Cleanup execution engine
    await this.executionEngine.cleanup();

    // Clear execution history
    this.executionHistory = [];

    // Clear current execution
    this.currentExecution = undefined;
  }

  getStatus(): AgentStatus {
    return this.status;
  }

  getMetrics(): AgentMetrics {
    return { ...this.metrics };
  }

  getExecutionHistory(limit?: number): AgentExecution[] {
    if (limit) {
      return this.executionHistory.slice(-limit);
    }
    return [...this.executionHistory];
  }

  getContext(): AgentContext {
    return { ...this.context };
  }
}
```

### Agent Execution Engine
```typescript
// Agent execution engine implementation
export class AgentExecutionEngine extends EventEmitter {
  private activeExecutions = new Map<string, AgentExecution>();
  private resourceMonitor: ResourceMonitor;

  constructor() {
    super();
    this.resourceMonitor = new ResourceMonitor();
  }

  async execute(
    prompt: string,
    context: AgentContext
  ): Promise<AgentQueryResult> {
    const executionId = generateExecutionId();
    
    // Create execution context
    const executionContext: AgentExecutionContext = {
      id: executionId,
      prompt,
      context,
      startTime: new Date(),
      resources: new Map(),
      progress: 0
    };

    this.activeExecutions.set(executionId, executionContext);

    try {
      // Monitor resources
      this.resourceMonitor.startMonitoring(executionId);

      // Execute agent query
      const result = await this.performExecution(executionContext);

      // Stop resource monitoring
      const resourceUsage = this.resourceMonitor.stopMonitoring(executionId);

      return {
        ...result,
        executionId,
        resourceUsage,
        duration: Date.now() - executionContext.startTime.getTime()
      };

    } finally {
      this.activeExecutions.delete(executionId);
    }
  }

  private async performExecution(
    executionContext: AgentExecutionContext
  ): Promise<AgentQueryResult> {
    const { prompt, context } = executionContext;

    // Prepare system prompt
    const systemPrompt = await this.prepareSystemPrompt(context);

    // Prepare messages
    const messages = [
      { role: 'system' as const, content: systemPrompt },
      { role: 'user' as const, content: prompt }
    ];

    // Execute with appropriate model
    const apiResult = await this.callClaudeAPI(messages, context.model);

    // Process result
    return await this.processAPIResult(apiResult, executionContext);
  }

  private async prepareSystemPrompt(context: AgentContext): Promise<string> {
    let systemPrompt = context.systemPrompt || '';

    // Add agent-specific instructions
    systemPrompt += `\n\nYou are acting as a ${context.type} agent.`;
    systemPrompt += `\nYour name is ${context.name}.`;
    systemPrompt += `\nYou have access to these tools: ${context.tools.join(', ')}.`;

    // Add permission constraints
    if (context.permissions) {
      systemPrompt += `\nPermission mode: ${context.permissions.mode}`;
      
      if (context.permissions.restrictedTools) {
        systemPrompt += `\nRestricted tools: ${context.permissions.restrictedTools.join(', ')}`;
      }
    }

    // Add isolation information
    if (context.isolation) {
      systemPrompt += `\nIsolation mode: ${context.isolation}`;
    }

    // Add team information
    if (context.teamName) {
      systemPrompt += `\nTeam: ${context.teamName}`;
    }

    return systemPrompt;
  }

  private async callClaudeAPI(
    messages: Message[],
    model: string
  ): Promise<ClaudeAPIResult> {
    // Configure API call
    const apiConfig = {
      model,
      max_tokens: 4096,
      messages,
      temperature: 0.7
    };

    // Make API call
    const response = await anthropic.messages.create(apiConfig);

    return {
      content: response.content[0].text,
      usage: response.usage,
      model: response.model,
      stopReason: response.stop_reason
    };
  }

  private async processAPIResult(
    apiResult: ClaudeAPIResult,
    executionContext: AgentExecutionContext
  ): Promise<AgentQueryResult> {
    // Process tool calls in the response
    const toolCalls = this.extractToolCalls(apiResult.content);
    
    if (toolCalls.length > 0) {
      // Execute tool calls
      const toolResults = await this.executeToolCalls(toolCalls, executionContext);
      
      // Format results
      return {
        content: apiResult.content,
        toolCalls,
        toolResults,
        usage: apiResult.usage,
        model: apiResult.model
      };
    }

    return {
      content: apiResult.content,
      usage: apiResult.usage,
      model: apiResult.model
    };
  }

  private extractToolCalls(content: string): ToolCall[] {
    // Parse tool calls from content
    const toolCallPattern = /<tool_call>(.*?)<\/tool_call>/gs;
    const calls: ToolCall[] = [];
    
    let match;
    while ((match = toolCallPattern.exec(content)) !== null) {
      try {
        const callData = JSON.parse(match[1]);
        calls.push({
          name: callData.name,
          arguments: callData.arguments,
          id: generateToolCallId()
        });
      } catch (error) {
        // Skip invalid tool calls
      }
    }
    
    return calls;
  }

  private async executeToolCalls(
    toolCalls: ToolCall[],
    executionContext: AgentExecutionContext
  ): Promise<ToolResult[]> {
    const results: ToolResult[] = [];

    for (const toolCall of toolCalls) {
      try {
        // Update progress
        executionContext.progress = (results.length / toolCalls.length) * 100;
        this.emit('progress', {
          executionId: executionContext.id,
          progress: executionContext.progress
        });

        // Execute tool call
        const result = await this.executeToolCall(toolCall, executionContext);
        results.push(result);

      } catch (error) {
        results.push({
          toolName: toolCall.name,
          success: false,
          error: error.message,
          toolCallId: toolCall.id
        });
      }
    }

    return results;
  }

  private async executeToolCall(
    toolCall: ToolCall,
    executionContext: AgentExecutionContext
  ): Promise<ToolResult> {
    // Get tool from context
    const tool = await this.getTool(toolCall.name, executionContext.context);
    if (!tool) {
      throw new Error(`Tool not found: ${toolCall.name}`);
    }

    // Execute tool
    const result = await tool.execute(toolCall.arguments, this.createToolContext(executionContext));

    return {
      toolName: toolCall.name,
      success: true,
      result,
      toolCallId: toolCall.id
    };
  }

  private async getTool(toolName: string, context: AgentContext): Promise<Tool | undefined> {
    // Get tool from agent context
    if (context.tools.includes(toolName)) {
      return getTool(toolName);
    }
    return undefined;
  }

  private createToolContext(executionContext: AgentExecutionContext): ToolUseContext {
    return {
      sessionId: executionContext.context.id,
      cwd: executionContext.context.environment.cwd,
      canUseTool: async (toolName, input) => {
        // Check tool permissions
        return this.checkToolPermission(toolName, input, executionContext.context);
      },
      setToolProgress: (toolName, progress) => {
        this.emit('tool_progress', {
          executionId: executionContext.id,
          toolName,
          progress
        });
      }
    };
  }

  private checkToolPermission(
    toolName: string,
    input: unknown,
    context: AgentContext
  ): boolean {
    // Check against agent permissions
    if (context.permissions?.restrictedTools?.includes(toolName)) {
      return false;
    }

    // Check against permission mode
    if (context.permissions?.mode === 'read_only') {
      const readOnlyTools = ['file_read', 'web_fetch'];
      return readOnlyTools.includes(toolName);
    }

    return true;
  }

  async cancel(executionId: string): Promise<void> {
    const execution = this.activeExecutions.get(executionId);
    if (execution) {
      execution.status = 'cancelled';
      this.activeExecutions.delete(executionId);
    }
  }

  async cleanup(): Promise<void> {
    // Cancel all active executions
    const activeIds = Array.from(this.activeExecutions.keys());
    await Promise.all(activeIds.map(id => this.cancel(id)));

    // Cleanup resource monitor
    this.resourceMonitor.cleanup();
  }
}
```

## Research Implications

### 1. Agent Architecture
- **Modular Design**: Clean separation between agent types, capabilities, and execution
- **Type System**: Strong typing for agent configurations and capabilities
- **Lifecycle Management**: Comprehensive agent lifecycle from creation to termination
- **Resource Management**: Sophisticated resource allocation and monitoring

### 2. Specialization Framework
- **Agent Types**: Predefined agent specializations with specific capabilities
- **Capability System**: Flexible capability matrix for different agent types
- **Permission Integration**: Role-based permission system for agent operations
- **Resource Optimization**: Resource requirements based on agent capabilities

### 3. Execution Engine
- **API Integration**: Seamless integration with Claude API for agent execution
- **Tool Execution**: Sophisticated tool call execution within agent context
- **Progress Tracking**: Real-time progress monitoring and reporting
- **Error Handling**: Comprehensive error handling and recovery mechanisms

---

**File Reference**: `restored-src/src/tools/AgentTool/AgentTool.tsx` (233KB)  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `services/agent/`, `coordinator/coordinatorMode.ts`, `utils/agent/`

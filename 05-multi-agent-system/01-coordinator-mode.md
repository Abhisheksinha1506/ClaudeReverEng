# Coordinator Mode

## Introduction

Claude Code's coordinator mode enables sophisticated multi-agent orchestration, allowing a main agent to coordinate multiple worker agents with different capabilities and execution contexts. This system provides hierarchical agent management, resource allocation, and collaborative task execution.

## Coordinator Mode Architecture

### Feature Gate and Activation
```typescript
// Coordinator mode activation and feature gating
export function isCoordinatorMode(): boolean {
  if (feature('COORDINATOR_MODE')) {
    return isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)
  }
  return false
}

// Session mode matching for coordinator mode
export function matchSessionMode(
  sessionMode: 'coordinator' | 'normal' | undefined,
): string | undefined {
  // Handles session resume with mode switching
  // Ensures consistency between stored and current modes
  if (!sessionMode) return undefined;
  
  if (sessionMode === 'coordinator' && !isCoordinatorMode()) {
    logWarning('Coordinator mode requested but not enabled');
    return 'normal';
  }
  
  return sessionMode;
}
```

### Coordinator Context Management
```typescript
// Coordinator user context assembly
export function getCoordinatorUserContext(
  mcpClients: ReadonlyArray<{ name: string }>,
  scratchpadDir?: string,
): { [k: string]: string } {
  if (!isCoordinatorMode()) {
    return {}
  }

  // Worker tool configuration
  const workerTools = isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)
    ? [BASH_TOOL_NAME, FILE_READ_TOOL_NAME, FILE_EDIT_TOOL_NAME]
    : Array.from(ASYNC_AGENT_ALLOWED_TOOLS)
        .filter(name => !INTERNAL_WORKER_TOOLS.has(name))

  let content = `Workers spawned via ${AGENT_TOOL_NAME} tool have access to these tools: ${workerTools.join(', ')}`

  // MCP server information
  if (mcpClients.length > 0) {
    const serverNames = mcpClients.map(c => c.name).join(', ')
    content += `\nAvailable MCP servers: ${serverNames}`
  }

  // Scratchpad directory information
  if (scratchpadDir && isScratchpadGateEnabled()) {
    content += `\nScratchpad directory: ${scratchpadDir}`
  }

  return { coordinatorContext: content }
}
```

## Coordinator Implementation

### Coordinator Manager
```typescript
// Main coordinator management system
export class CoordinatorManager {
  private activeAgents = new Map<string, AgentInstance>();
  private agentTeams = new Map<string, AgentTeam>();
  private taskQueue = new PriorityQueue<AgentTask>();
  private resourceManager = new AgentResourceManager();
  private communicationHub = new AgentCommunicationHub();

  constructor(
    private config: CoordinatorConfig,
    private eventEmitter: EventEmitter
  ) {
    this.initializeCoordinator();
  }

  private initializeCoordinator(): void {
    // Setup coordinator capabilities
    this.setupAgentSpawning();
    this.setupTeamManagement();
    this.setupResourceAllocation();
    this.setupTaskDistribution();
    this.setupProgressTracking();
  }

  private setupAgentSpawning(): void {
    // Configure agent spawning parameters
    this.agentSpawner = new AgentSpawner({
      maxConcurrentAgents: this.config.maxConcurrentAgents || 10,
      defaultTimeout: this.config.defaultAgentTimeout || 300000, // 5 minutes
      isolationMode: this.config.defaultIsolationMode || 'worktree',
      toolRestrictions: this.config.toolRestrictions || []
    });
  }

  async spawnAgent(request: AgentSpawnRequest): Promise<AgentInstance> {
    // Validate spawn request
    const validation = await this.validateSpawnRequest(request);
    if (!validation.isValid) {
      throw new AgentSpawnError(`Invalid spawn request: ${validation.errors.join(', ')}`);
    }

    // Check resource availability
    const resourceCheck = await this.resourceManager.checkAvailability(request);
    if (!resourceCheck.available) {
      throw new AgentSpawnError(`Insufficient resources: ${resourceCheck.reason}`);
    }

    // Create agent instance
    const agent = await this.createAgentInstance(request);
    
    // Register agent
    this.activeAgents.set(agent.id, agent);
    
    // Allocate resources
    await this.resourceManager.allocateResources(agent.id, request.resources);
    
    // Setup communication
    await this.communicationHub.registerAgent(agent);
    
    // Emit agent spawned event
    this.eventEmitter.emit('agent:spawned', agent);
    
    logCoordinatorEvent(`Agent spawned: ${agent.id}`, {
      agentType: request.agentType,
      isolationMode: request.isolationMode,
      teamName: request.teamName
    });

    return agent;
  }

  private async createAgentInstance(request: AgentSpawnRequest): Promise<AgentInstance> {
    const agentId = generateAgentId();
    
    // Determine execution environment
    const executionEnv = await this.determineExecutionEnvironment(request);
    
    // Create agent configuration
    const agentConfig: AgentConfig = {
      id: agentId,
      type: request.agentType || 'general_purpose',
      model: request.model || 'sonnet',
      isolationMode: request.isolationMode || 'worktree',
      teamName: request.teamName,
      permissions: this.determineAgentPermissions(request),
      tools: this.determineAgentTools(request),
      resources: request.resources || {},
      timeout: request.timeout || this.config.defaultAgentTimeout,
      createdAt: new Date()
    };

    // Initialize agent
    const agent = new AgentInstance(agentConfig, executionEnv);
    
    // Setup agent lifecycle
    await this.setupAgentLifecycle(agent);
    
    return agent;
  }

  private async determineExecutionEnvironment(request: AgentSpawnRequest): Promise<ExecutionEnvironment> {
    switch (request.isolationMode) {
      case 'worktree':
        return await this.createWorktreeEnvironment(request);
      case 'remote':
        return await this.createRemoteEnvironment(request);
      case 'container':
        return await this.createContainerEnvironment(request);
      default:
        return await this.createWorktreeEnvironment(request);
    }
  }

  private async createWorktreeEnvironment(request: AgentSpawnRequest): Promise<WorktreeEnvironment> {
    const worktreeManager = new GitWorktreeManager();
    
    // Create isolated git worktree
    const worktree = await worktreeManager.createWorktree({
      baseBranch: 'main',
      targetDir: `.claude/agents/${request.agentType || 'general'}`,
      isolate: true
    });

    return {
      type: 'worktree',
      worktreePath: worktree.path,
      gitDir: worktree.gitDir,
      isolationLevel: 'medium',
      capabilities: ['file_ops', 'bash', 'git_ops']
    };
  }

  private async createRemoteEnvironment(request: AgentSpawnRequest): Promise<RemoteEnvironment> {
    const remoteManager = new RemoteExecutionManager();
    
    // Check remote eligibility
    const eligibility = await remoteManager.checkEligibility(request);
    if (!eligibility.allowed) {
      throw new AgentSpawnError(`Remote execution not allowed: ${eligibility.reason}`);
    }

    // Create remote execution environment
    const remoteEnv = await remoteManager.createEnvironment({
      instanceType: request.remoteConfig?.instanceType || 'standard',
      region: request.remoteConfig?.region || 'us-east-1',
      timeout: request.timeout || 300000
    });

    return {
      type: 'remote',
      endpoint: remoteEnv.endpoint,
      sessionId: remoteEnv.sessionId,
      isolationLevel: 'high',
      capabilities: ['file_ops', 'bash', 'network', 'remote_tools']
    };
  }

  private determineAgentPermissions(request: AgentSpawnRequest): AgentPermissions {
    const basePermissions: AgentPermissions = {
      fileOperations: true,
      bashCommands: true,
      networkAccess: false,
      systemAccess: false,
      agentSpawning: false,
      toolUsage: true
    };

    // Apply role-based permissions
    if (request.agentType === 'security_analyzer') {
      basePermissions.fileOperations = false; // Read-only for security analysis
      basePermissions.networkAccess = true; // Allow network for research
    }

    if (request.agentType === 'debug_assistant') {
      basePermissions.systemAccess = true; // Allow system debugging
    }

    // Apply team-based permissions
    if (request.teamName) {
      const teamPermissions = this.getTeamPermissions(request.teamName);
      Object.assign(basePermissions, teamPermissions);
    }

    // Apply explicit permission overrides
    if (request.permissionOverrides) {
      Object.assign(basePermissions, request.permissionOverrides);
    }

    return basePermissions;
  }

  private determineAgentTools(request: AgentSpawnRequest): string[] {
    const baseTools = [...ASYNC_AGENT_ALLOWED_TOOLS];
    
    // Filter based on agent type
    if (request.agentType === 'security_analyzer') {
      return baseTools.filter(tool => 
        !['file_edit', 'bash'].includes(tool) // Remove destructive tools
      );
    }

    if (request.agentType === 'code_reviewer') {
      return baseTools.filter(tool => 
        ['file_read', 'web_fetch'].includes(tool) // Only read-only tools
      );
    }

    // Apply tool restrictions
    if (this.config.toolRestrictions) {
      return baseTools.filter(tool => 
        !this.config.toolRestrictions.includes(tool)
      );
    }

    return baseTools;
  }
}
```

## Team Management

### Agent Team Coordination
```typescript
// Agent team management and coordination
export class AgentTeamManager {
  private teams = new Map<string, AgentTeam>();
  private teamWorkflows = new Map<string, TeamWorkflow>();
  private collaborationPatterns = new Map<string, CollaborationPattern>();

  constructor(private coordinator: CoordinatorManager) {
    this.initializeTeamPatterns();
  }

  async createTeam(teamConfig: TeamConfig): Promise<AgentTeam> {
    // Validate team configuration
    const validation = await this.validateTeamConfig(teamConfig);
    if (!validation.isValid) {
      throw new TeamCreationError(`Invalid team config: ${validation.errors.join(', ')}`);
    }

    // Create team instance
    const team: AgentTeam = {
      id: generateTeamId(),
      name: teamConfig.name,
      description: teamConfig.description,
      agentType: teamConfig.agentType || 'general_purpose',
      maxAgents: teamConfig.maxAgents || 5,
      currentAgents: [],
      workflow: teamConfig.workflow || 'sequential',
      collaborationMode: teamConfig.collaborationMode || 'cooperative',
      createdAt: new Date(),
      status: 'active'
    };

    // Setup team workflow
    await this.setupTeamWorkflow(team, teamConfig);
    
    // Register team
    this.teams.set(team.id, team);
    
    logCoordinatorEvent(`Team created: ${team.name}`, {
      teamId: team.id,
      agentType: team.agentType,
      workflow: team.workflow
    });

    return team;
  }

  async addAgentToTeam(
    teamId: string,
    agentRequest: AgentSpawnRequest
  ): Promise<AgentInstance> {
    const team = this.teams.get(teamId);
    if (!team) {
      throw new TeamError(`Team not found: ${teamId}`);
    }

    // Check team capacity
    if (team.currentAgents.length >= team.maxAgents) {
      throw new TeamError(`Team ${team.name} is at capacity (${team.maxAgents})`);
    }

    // Set team context in agent request
    agentRequest.teamName = team.name;
    agentRequest.teamId = teamId;

    // Spawn agent with team context
    const agent = await this.coordinator.spawnAgent(agentRequest);
    
    // Add to team
    team.currentAgents.push(agent.id);
    agent.teamId = teamId;

    // Setup team communication
    await this.setupTeamCommunication(team, agent);

    logCoordinatorEvent(`Agent added to team: ${agent.id} -> ${team.name}`, {
      teamId,
      agentId: agent.id
    });

    return agent;
  }

  private async setupTeamWorkflow(team: AgentTeam, config: TeamConfig): Promise<void> {
    const workflow = this.teamWorkflows.get(team.workflow);
    if (!workflow) {
      throw new TeamError(`Unknown workflow: ${team.workflow}`);
    }

    // Initialize workflow for team
    await workflow.initialize(team, config);
    this.teamWorkflows.set(team.id, workflow);
  }

  private async setupTeamCommunication(team: AgentTeam, agent: AgentInstance): Promise<void> {
    // Setup team-specific communication channels
    const teamChannel = new TeamCommunicationChannel(team.id, agent.id);
    
    // Register agent in team channel
    await this.coordinator.communicationHub.registerChannel(teamChannel);
    
    // Setup message routing
    agent.communicationChannel = teamChannel;
  }

  async executeTeamTask(
    teamId: string,
    task: TeamTask
  ): Promise<TeamTaskResult> {
    const team = this.teams.get(teamId);
    if (!team) {
      throw new TeamError(`Team not found: ${teamId}`);
    }

    const workflow = this.teamWorkflows.get(team.id);
    if (!workflow) {
      throw new TeamError(`Team workflow not initialized: ${teamId}`);
    }

    // Execute task through team workflow
    const result = await workflow.executeTask(team, task);
    
    // Update team metrics
    team.tasksCompleted++;
    team.lastActivity = new Date();
    
    return result;
  }

  private initializeTeamPatterns(): void {
    // Sequential workflow
    this.teamWorkflows.set('sequential', new SequentialWorkflow());
    
    // Parallel workflow
    this.teamWorkflows.set('parallel', new ParallelWorkflow());
    
    // Hierarchical workflow
    this.teamWorkflows.set('hierarchical', new HierarchicalWorkflow());
    
    // Collaborative workflow
    this.teamWorkflows.set('collaborative', new CollaborativeWorkflow());
  }
}
```

## Resource Management

### Agent Resource Allocation
```typescript
// Resource management for agent coordination
export class AgentResourceManager {
  private resourcePools = new Map<string, ResourcePool>();
  private allocations = new Map<string, ResourceAllocation>();
  private usageMetrics = new Map<string, ResourceUsage>();

  constructor() {
    this.initializeResourcePools();
  }

  private initializeResourcePools(): void {
    // CPU resource pool
    this.resourcePools.set('cpu', new ResourcePool({
      type: 'cpu',
      total: 100, // 100% CPU
      unit: 'percentage',
      allocationStrategy: 'fair_share'
    }));

    // Memory resource pool
    this.resourcePools.set('memory', new ResourcePool({
      type: 'memory',
      total: 8 * 1024 * 1024 * 1024, // 8GB
      unit: 'bytes',
      allocationStrategy: 'demand_based'
    }));

    // Network resource pool
    this.resourcePools.set('network', new ResourcePool({
      type: 'network',
      total: 1000, // 1000 connections
      unit: 'connections',
      allocationStrategy: 'limited'
    }));

    // Agent slot resource pool
    this.resourcePools.set('agent_slots', new ResourcePool({
      type: 'agent_slots',
      total: 50, // 50 concurrent agents
      unit: 'slots',
      allocationStrategy: 'fifo'
    }));
  }

  async checkAvailability(request: AgentSpawnRequest): Promise<ResourceAvailability> {
    const requiredResources = this.calculateRequiredResources(request);
    const availability: ResourceAvailability = {
      available: true,
      reasons: []
    };

    for (const [resourceType, amount] of Object.entries(requiredResources)) {
      const pool = this.resourcePools.get(resourceType);
      if (!pool) continue;

      const available = pool.getAvailable();
      if (available < amount) {
        availability.available = false;
        availability.reasons.push(`Insufficient ${resourceType}: need ${amount}, have ${available}`);
      }
    }

    return availability;
  }

  async allocateResources(
    agentId: string,
    resources: Record<string, number>
  ): Promise<void> {
    const allocation: ResourceAllocation = {
      agentId,
      resources: {},
      allocatedAt: new Date()
    };

    for (const [resourceType, amount] of Object.entries(resources)) {
      const pool = this.resourcePools.get(resourceType);
      if (!pool) continue;

      const allocated = pool.allocate(amount, agentId);
      allocation.resources[resourceType] = allocated;
    }

    this.allocations.set(agentId, allocation);
    
    logCoordinatorEvent(`Resources allocated for agent: ${agentId}`, allocation);
  }

  async releaseResources(agentId: string): Promise<void> {
    const allocation = this.allocations.get(agentId);
    if (!allocation) return;

    for (const [resourceType, amount] of Object.entries(allocation.resources)) {
      const pool = this.resourcePools.get(resourceType);
      if (!pool) continue;

      pool.release(amount, agentId);
    }

    this.allocations.delete(agentId);
    
    logCoordinatorEvent(`Resources released for agent: ${agentId}`, allocation);
  }

  private calculateRequiredResources(request: AgentSpawnRequest): Record<string, number> {
    const resources: Record<string, number> = {
      agent_slots: 1, // Always need 1 agent slot
      cpu: 10,        // Default 10% CPU
      memory: 512 * 1024 * 1024 // Default 512MB memory
    };

    // Adjust based on agent type
    if (request.agentType === 'security_analyzer') {
      resources.cpu = 20;
      resources.memory = 1024 * 1024 * 1024; // 1GB
    }

    if (request.agentType === 'code_generator') {
      resources.cpu = 15;
      resources.memory = 768 * 1024 * 1024; // 768MB
    }

    // Adjust based on isolation mode
    if (request.isolationMode === 'container') {
      resources.memory += 256 * 1024 * 1024; // Extra 256MB for container overhead
    }

    if (request.isolationMode === 'remote') {
      resources.network = 1; // Need network connection
    }

    // Apply explicit resource requests
    if (request.resources) {
      Object.assign(resources, request.resources);
    }

    return resources;
  }

  getResourceUsage(): Record<string, ResourceUsage> {
    const usage: Record<string, ResourceUsage> = {};

    for (const [resourceType, pool] of this.resourcePools) {
      usage[resourceType] = {
        total: pool.getTotal(),
        allocated: pool.getAllocated(),
        available: pool.getAvailable(),
        utilization: pool.getUtilization()
      };
    }

    return usage;
  }
}
```

## Progress Tracking

### Agent Progress Monitoring
```typescript
// Progress tracking for coordinated agents
export class AgentProgressTracker {
  private agentProgress = new Map<string, AgentProgress>();
  private taskProgress = new Map<string, TaskProgress>();
  private teamProgress = new Map<string, TeamProgress>();
  private milestones = new Map<string, Milestone[]>();

  constructor(private eventEmitter: EventEmitter) {
    this.setupProgressTracking();
  }

  private setupProgressTracking(): void {
    // Track agent lifecycle events
    this.eventEmitter.on('agent:spawned', (agent: AgentInstance) => {
      this.initializeAgentProgress(agent);
    });

    this.eventEmitter.on('agent:task_started', (event: AgentTaskEvent) => {
      this.startTaskProgress(event);
    });

    this.eventEmitter.on('agent:task_progress', (event: AgentTaskEvent) => {
      this.updateTaskProgress(event);
    });

    this.eventEmitter.on('agent:task_completed', (event: AgentTaskEvent) => {
      this.completeTaskProgress(event);
    });

    this.eventEmitter.on('agent:terminated', (event: AgentTerminationEvent) => {
      this.finalizeAgentProgress(event);
    });
  }

  private initializeAgentProgress(agent: AgentInstance): void {
    const progress: AgentProgress = {
      agentId: agent.id,
      agentType: agent.type,
      teamId: agent.teamId,
      status: 'active',
      tasksCompleted: 0,
      tasksFailed: 0,
      totalExecutionTime: 0,
      createdAt: new Date(),
      lastActivity: new Date(),
      milestones: []
    };

    this.agentProgress.set(agent.id, progress);
  }

  private startTaskProgress(event: AgentTaskEvent): void {
    const taskProgress: TaskProgress = {
      taskId: event.taskId,
      agentId: event.agentId,
      taskType: event.taskType,
      status: 'running',
      progress: 0,
      startTime: new Date(),
      estimatedDuration: event.estimatedDuration,
      milestones: []
    };

    this.taskProgress.set(event.taskId, taskProgress);
    
    // Update agent progress
    const agentProgress = this.agentProgress.get(event.agentId);
    if (agentProgress) {
      agentProgress.currentTaskId = event.taskId;
      agentProgress.lastActivity = new Date();
    }
  }

  updateTaskProgress(event: AgentTaskEvent): void {
    const taskProgress = this.taskProgress.get(event.taskId);
    if (!taskProgress) return;

    taskProgress.progress = event.progress || 0;
    taskProgress.lastUpdate = new Date();
    
    if (event.message) {
      taskProgress.lastMessage = event.message;
    }

    if (event.milestone) {
      taskProgress.milestones.push({
        timestamp: new Date(),
        description: event.milestone,
        progress: event.progress || 0
      });
    }

    // Check for progress alerts
    this.checkProgressAlerts(taskProgress);
  }

  private completeTaskProgress(event: AgentTaskEvent): void {
    const taskProgress = this.taskProgress.get(event.taskId);
    if (!taskProgress) return;

    taskProgress.status = 'completed';
    taskProgress.endTime = new Date();
    taskProgress.progress = 100;

    const duration = taskProgress.endTime.getTime() - taskProgress.startTime.getTime();
    taskProgress.actualDuration = duration;

    // Update agent progress
    const agentProgress = this.agentProgress.get(event.agentId);
    if (agentProgress) {
      agentProgress.tasksCompleted++;
      agentProgress.totalExecutionTime += duration;
      agentProgress.currentTaskId = undefined;
      agentProgress.lastActivity = new Date();
      
      if (event.success === false) {
        agentProgress.tasksFailed++;
      }
    }

    // Update team progress if applicable
    if (agentProgress?.teamId) {
      this.updateTeamProgress(agentProgress.teamId, taskProgress);
    }
  }

  private updateTeamProgress(teamId: string, taskProgress: TaskProgress): void {
    const teamProgress = this.teamProgress.get(teamId);
    if (!teamProgress) return;

    teamProgress.tasksCompleted++;
    teamProgress.totalExecutionTime += taskProgress.actualDuration || 0;
    teamProgress.lastActivity = new Date();

    if (taskProgress.status === 'completed') {
      teamProgress.successfulTasks++;
    } else {
      teamProgress.failedTasks++;
    }
  }

  private checkProgressAlerts(taskProgress: TaskProgress): void {
    // Check for stalled tasks
    const elapsed = Date.now() - taskProgress.startTime.getTime();
    const estimated = taskProgress.estimatedDuration || 300000; // 5 minutes default
    
    if (elapsed > estimated * 2 && taskProgress.progress < 50) {
      this.emitProgressAlert({
        type: 'stalled_task',
        severity: 'warning',
        taskId: taskProgress.taskId,
        agentId: taskProgress.agentId,
        message: `Task appears stalled: ${taskProgress.progress}% complete after ${elapsed}ms`
      });
    }

    // Check for slow progress
    if (elapsed > estimated && taskProgress.progress < 100) {
      this.emitProgressAlert({
        type: 'slow_progress',
        severity: 'info',
        taskId: taskProgress.taskId,
        agentId: taskProgress.agentId,
        message: `Task progressing slowly: ${taskProgress.progress}% complete after ${elapsed}ms`
      });
    }
  }

  private emitProgressAlert(alert: ProgressAlert): void {
    this.eventEmitter.emit('progress:alert', alert);
  }

  getAgentProgress(agentId: string): AgentProgress | undefined {
    return this.agentProgress.get(agentId);
  }

  getTaskProgress(taskId: string): TaskProgress | undefined {
    return this.taskProgress.get(taskId);
  }

  getTeamProgress(teamId: string): TeamProgress | undefined {
    return this.teamProgress.get(teamId);
  }

  getOverallProgress(): OverallProgress {
    const agents = Array.from(this.agentProgress.values());
    const tasks = Array.from(this.taskProgress.values());
    const teams = Array.from(this.teamProgress.values());

    return {
      totalAgents: agents.length,
      activeAgents: agents.filter(a => a.status === 'active').length,
      totalTasks: tasks.length,
      completedTasks: tasks.filter(t => t.status === 'completed').length,
      failedTasks: tasks.filter(t => t.status === 'failed').length,
      averageTaskDuration: this.calculateAverageTaskDuration(tasks),
      overallSuccessRate: this.calculateSuccessRate(tasks),
      timestamp: new Date()
    };
  }
}
```

## Research Implications

### 1. Multi-Agent Architecture
- **Hierarchical Coordination**: Coordinator-agent hierarchy with clear roles
- **Resource Management**: Sophisticated resource allocation and scheduling
- **Team Collaboration**: Structured team-based agent coordination
- **Progress Tracking**: Comprehensive progress monitoring and alerting

### 2. Agent Lifecycle Management
- **Dynamic Spawning**: Runtime agent creation with configurable parameters
- **Isolation Strategies**: Multiple isolation modes for different security levels
- **Permission Systems**: Role-based and team-based permission management
- **Resource Optimization**: Efficient resource utilization and cleanup

### 3. Collaborative Intelligence
- **Workflow Patterns**: Multiple collaboration workflows (sequential, parallel, hierarchical)
- **Communication Channels**: Structured inter-agent communication
- **Task Distribution**: Intelligent task allocation based on agent capabilities
- **Performance Monitoring**: Real-time performance tracking and optimization

---

**File Reference**: `restored-src/src/coordinator/`, `restored-src/src/agent/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `tools/AgentTool/`, `services/coordinator/`

# Agent Execution Modes

## Introduction

Claude Code supports multiple agent execution modes, each providing different levels of isolation, performance characteristics, and use cases. This document examines the worktree isolation, remote execution, and team coordination modes that enable flexible agent deployment strategies.

## Worktree Isolation Mode

### Git Worktree-Based Isolation
```typescript
// Worktree isolation manager for agent execution
export class WorktreeIsolationManager {
  private worktrees = new Map<string, AgentWorktree>();
  private worktreePool = new WorktreePool();
  private cleanupScheduler: CleanupScheduler;

  constructor(
    private gitManager: GitManager,
    private config: WorktreeConfig
  ) {
    this.cleanupScheduler = new CleanupScheduler(this.config.cleanupInterval);
    this.setupCleanupHandlers();
  }

  async createAgentWorktree(
    agentConfig: AgentConfig
  ): Promise<AgentWorktree> {
    // Generate unique worktree name
    const worktreeName = this.generateWorktreeName(agentConfig);
    const worktreePath = path.join(
      this.config.baseDir,
      '.claude',
      'agents',
      worktreeName
    );

    try {
      // Create git worktree
      const worktree = await this.gitManager.createWorktree({
        path: worktreePath,
        branch: 'main',
        force: true
      });

      // Initialize agent environment
      await this.initializeAgentEnvironment(worktree, agentConfig);

      // Create worktree object
      const agentWorktree: AgentWorktree = {
        id: generateWorktreeId(),
        name: worktreeName,
        path: worktreePath,
        gitDir: path.join(worktreePath, '.git'),
        agentId: agentConfig.id,
        agentType: agentConfig.agentType,
        createdAt: new Date(),
        lastActivity: new Date(),
        status: 'active',
        isolationLevel: 'medium',
        capabilities: ['file_ops', 'bash', 'git_ops']
      };

      // Register worktree
      this.worktrees.set(agentWorktree.id, agentWorktree);

      // Setup monitoring
      this.setupWorktreeMonitoring(agentWorktree);

      logWorktreeEvent(`Agent worktree created: ${worktreeName}`, {
        worktreeId: agentWorktree.id,
        agentId: agentConfig.id,
        path: worktreePath
      });

      return agentWorktree;

    } catch (error) {
      // Cleanup on failure
      await this.cleanupWorktree(worktreePath);
      throw new WorktreeError(`Failed to create worktree: ${error.message}`, error);
    }
  }

  private async initializeAgentEnvironment(
    worktree: any,
    agentConfig: AgentConfig
  ): Promise<void> {
    // Create agent-specific directories
    const agentDirs = ['.claude', 'temp', 'logs', 'cache'];
    for (const dir of agentDirs) {
      await fs.mkdir(path.join(worktree.path, dir), { recursive: true });
    }

    // Create agent configuration
    const agentEnvConfig = {
      agentId: agentConfig.id,
      agentType: agentConfig.agentType,
      worktreePath: worktree.path,
      gitDir: worktree.gitDir,
      createdAt: new Date(),
      isolation: 'worktree',
      permissions: agentConfig.permissions,
      tools: agentConfig.tools
    };

    await fs.writeFile(
      path.join(worktree.path, '.claude', 'agent-config.json'),
      JSON.stringify(agentEnvConfig, null, 2)
    );

    // Setup .gitignore for agent files
    const gitignoreContent = [
      '.claude/temp/',
      '.claude/logs/',
      '.claude/cache/',
      '*.tmp',
      '*.log'
    ].join('\n');

    await fs.writeFile(path.join(worktree.path, '.gitignore'), gitignoreContent);
  }

  private generateWorktreeName(config: AgentConfig): string {
    const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
    const type = config.agentType || 'general';
    const name = config.name || 'agent';
    
    return `${type}-${name}-${timestamp}`;
  }

  private setupWorktreeMonitoring(worktree: AgentWorktree): void {
    // Monitor file system changes
    const watcher = new FileWatcher(worktree.path, {
      ignored: ['.git', '.claude/cache'],
      persistent: false
    });

    watcher.on('change', (filePath) => {
      worktree.lastActivity = new Date();
      this.updateWorktreeMetrics(worktree, 'file_change', filePath);
    });

    watcher.on('add', (filePath) => {
      worktree.lastActivity = new Date();
      this.updateWorktreeMetrics(worktree, 'file_add', filePath);
    });

    watcher.on('unlink', (filePath) => {
      worktree.lastActivity = new Date();
      this.updateWorktreeMetrics(worktree, 'file_delete', filePath);
    });

    // Store watcher for cleanup
    (worktree as any).watcher = watcher;
  }

  async cleanupAgentWorktree(worktreeId: string): Promise<void> {
    const worktree = this.worktrees.get(worktreeId);
    if (!worktree) return;

    try {
      // Stop file watching
      const watcher = (worktree as any).watcher;
      if (watcher) {
        await watcher.close();
      }

      // Check for uncommitted changes
      const hasChanges = await this.hasUncommittedChanges(worktree);
      
      if (hasChanges) {
        // Stash changes before cleanup
        await this.stashWorktreeChanges(worktree);
      }

      // Remove worktree
      await this.gitManager.removeWorktree(worktree.path);

      // Remove from registry
      this.worktrees.delete(worktreeId);

      logWorktreeEvent(`Agent worktree cleaned up: ${worktree.name}`, {
        worktreeId,
        hadChanges: hasChanges
      });

    } catch (error) {
      logWorktreeError(`Failed to cleanup worktree: ${worktree.name}`, error);
      
      // Force cleanup if normal cleanup fails
      await this.forceCleanupWorktree(worktree);
    }
  }

  private async hasUncommittedChanges(worktree: AgentWorktree): Promise<boolean> {
    try {
      const status = await this.gitManager.getStatus(worktree.path);
      return status.hasChanges;
    } catch (error) {
      return false; // Assume no changes if we can't check
    }
  }

  private async stashWorktreeChanges(worktree: AgentWorktree): Promise<void> {
    try {
      await this.gitManager.stash(worktree.path, {
        message: `Agent worktree cleanup: ${worktree.name}`
      });
    } catch (error) {
      logWorktreeWarning(`Failed to stash changes for worktree: ${worktree.name}`, error);
    }
  }

  private async forceCleanupWorktree(worktree: AgentWorktree): Promise<void> {
    try {
      await fs.rm(worktree.path, { recursive: true, force: true });
      this.worktrees.delete(worktree.id);
    } catch (error) {
      logWorktreeError(`Failed to force cleanup worktree: ${worktree.name}`, error);
    }
  }

  private setupCleanupHandlers(): void {
    // Periodic cleanup of inactive worktrees
    this.cleanupScheduler.on('cleanup', async () => {
      await this.cleanupInactiveWorktrees();
    });

    // Cleanup on process exit
    process.on('exit', () => {
      this.cleanupAllWorktrees();
    });
  }

  private async cleanupInactiveWorktrees(): Promise<void> {
    const now = new Date();
    const inactiveThreshold = this.config.inactiveTimeout; // 1 hour default

    for (const [worktreeId, worktree] of this.worktrees) {
      const inactiveTime = now.getTime() - worktree.lastActivity.getTime();
      
      if (inactiveTime > inactiveThreshold && worktree.status === 'active') {
        logWorktreeEvent(`Cleaning up inactive worktree: ${worktree.name}`, {
          worktreeId,
          inactiveTime
        });
        
        await this.cleanupAgentWorktree(worktreeId);
      }
    }
  }

  async cleanupAllWorktrees(): Promise<void> {
    const worktreeIds = Array.from(this.worktrees.keys());
    
    await Promise.all(
      worktreeIds.map(id => this.cleanupAgentWorktree(id))
    );
  }

  getWorktreeMetrics(worktreeId: string): WorktreeMetrics | undefined {
    const worktree = this.worktrees.get(worktreeId);
    if (!worktree) return undefined;

    return {
      id: worktree.id,
      name: worktree.name,
      path: worktree.path,
      agentId: worktree.agentId,
      agentType: worktree.agentType,
      createdAt: worktree.createdAt,
      lastActivity: worktree.lastActivity,
      status: worktree.status,
      isolationLevel: worktree.isolationLevel,
      capabilities: worktree.capabilities,
      fileCount: this.countFiles(worktree.path),
      diskUsage: await this.calculateDiskUsage(worktree.path),
      gitStatus: await this.getGitStatus(worktree.path)
    };
  }

  private async calculateDiskUsage(worktreePath: string): Promise<number> {
    try {
      const stats = await this.getDirectoryStats(worktreePath);
      return stats.size;
    } catch (error) {
      return 0;
    }
  }

  private async getGitStatus(worktreePath: string): Promise<GitStatus> {
    try {
      return await this.gitManager.getStatus(worktreePath);
    } catch (error) {
      return { hasChanges: false, modified: [], added: [], deleted: [] };
    }
  }
}
```

### Worktree Pool Management
```typescript
// Worktree pool for efficient resource reuse
export class WorktreePool {
  private availableWorktrees = new Map<string, PooledWorktree>();
  private activeWorktrees = new Map<string, PooledWorktree>();
  private maxPoolSize = 10;
  private maxAge = 24 * 60 * 60 * 1000; // 24 hours

  async getWorktree(agentConfig: AgentConfig): Promise<PooledWorktree> {
    // Try to reuse an existing worktree
    const reusableWorktree = await this.findReusableWorktree(agentConfig);
    if (reusableWorktree) {
      return this.activateWorktree(reusableWorktree);
    }

    // Create new worktree if pool not full
    if (this.activeWorktrees.size < this.maxPoolSize) {
      return await this.createNewWorktree(agentConfig);
    }

    // Wait for available worktree
    return await this.waitForAvailableWorktree(agentConfig);
  }

  private async findReusableWorktree(config: AgentConfig): Promise<PooledWorktree | null> {
    for (const [id, worktree] of this.availableWorktrees) {
      // Check compatibility
      if (this.isWorktreeCompatible(worktree, config)) {
        // Check age
        const age = Date.now() - worktree.createdAt.getTime();
        if (age < this.maxAge) {
          return worktree;
        }
      }
    }
    return null;
  }

  private isWorktreeCompatible(worktree: PooledWorktree, config: AgentConfig): boolean {
    // Check agent type compatibility
    if (worktree.agentType !== config.agentType) {
      return false;
    }

    // Check permission compatibility
    if (worktree.permissionMode !== config.permissionMode) {
      return false;
    }

    // Check tool compatibility
    const requiredTools = new Set(config.tools || []);
    const availableTools = new Set(worktree.tools);
    
    for (const tool of requiredTools) {
      if (!availableTools.has(tool)) {
        return false;
      }
    }

    return true;
  }

  private async activateWorktree(worktree: PooledWorktree): Promise<PooledWorktree> {
    // Move from available to active
    this.availableWorktrees.delete(worktree.id);
    this.activeWorktrees.set(worktree.id, worktree);

    // Reset worktree state
    await this.resetWorktreeState(worktree);

    // Update metadata
    worktree.lastActivated = new Date();
    worktree.activationCount++;

    return worktree;
  }

  private async resetWorktreeState(worktree: PooledWorktree): Promise<void> {
    try {
      // Clean temporary files
      await this.cleanTempFiles(worktree.path);

      // Reset git state
      await this.resetGitState(worktree.path);

      // Update last activity
      worktree.lastActivity = new Date();

    } catch (error) {
      logWorktreeWarning(`Failed to reset worktree state: ${worktree.name}`, error);
    }
  }

  private async cleanTempFiles(worktreePath: string): Promise<void> {
    const tempDirs = ['.claude/temp', '.claude/cache'];
    
    for (const dir of tempDirs) {
      const dirPath = path.join(worktreePath, dir);
      if (await fs.pathExists(dirPath)) {
        await fs.rm(dirPath, { recursive: true, force: true });
        await fs.mkdir(dirPath, { recursive: true });
      }
    }
  }

  private async resetGitState(worktreePath: string): Promise<void> {
    try {
      // Reset to main branch
      await this.gitManager.reset(worktreePath, 'main', { hard: true });
      
      // Clean untracked files
      await this.gitManager.clean(worktreePath, { force: true });
      
    } catch (error) {
      logWorktreeWarning(`Failed to reset git state: ${worktreePath}`, error);
    }
  }

  releaseWorktree(worktree: PooledWorktree): void {
    if (this.activeWorktrees.has(worktree.id)) {
      this.activeWorktrees.delete(worktree.id);
      this.availableWorktrees.set(worktree.id, worktree);
      worktree.lastReleased = new Date();
    }
  }

  async cleanup(): Promise<void> {
    // Cleanup all worktrees
    const allWorktrees = [...this.availableWorktrees.values(), ...this.activeWorktrees.values()];
    
    await Promise.all(
      allWorktrees.map(worktree => this.cleanupWorktree(worktree))
    );

    this.availableWorktrees.clear();
    this.activeWorktrees.clear();
  }
}
```

## Remote Execution Mode

### Remote Agent Execution
```typescript
// Remote execution manager for cloud-based agents
export class RemoteExecutionManager {
  private connections = new Map<string, RemoteConnection>();
  private executionSessions = new Map<string, RemoteSession>();
  private resourceManager = new RemoteResourceManager();

  constructor(
    private config: RemoteConfig,
    private cloudProvider: CloudProvider
  ) {
    this.initializeCloudProvider();
  }

  async createRemoteEnvironment(
    agentConfig: AgentConfig,
    remoteConfig?: RemoteEnvironmentConfig
  ): Promise<RemoteEnvironment> {
    // Check eligibility for remote execution
    const eligibility = await this.checkRemoteEligibility(agentConfig);
    if (!eligibility.allowed) {
      throw new RemoteExecutionError(`Remote execution not allowed: ${eligibility.reason}`);
    }

    try {
      // Create remote instance
      const instance = await this.createRemoteInstance(agentConfig, remoteConfig);
      
      // Setup execution environment
      const environment = await this.setupRemoteEnvironment(instance, agentConfig);
      
      // Create session
      const session = await this.createRemoteSession(environment, agentConfig);
      
      // Register session
      this.executionSessions.set(session.id, session);
      
      logRemoteEvent(`Remote environment created: ${instance.id}`, {
        instanceId: instance.id,
        sessionId: session.id,
        agentId: agentConfig.id,
        instanceType: instance.type
      });

      return environment;

    } catch (error) {
      throw new RemoteExecutionError(`Failed to create remote environment: ${error.message}`, error);
    }
  }

  private async checkRemoteEligibility(config: AgentConfig): Promise<RemoteEligibility> {
    const checks = await Promise.all([
      this.checkConnectivity(),
      this.checkAuthentication(),
      this.checkQuota(),
      this.checkPermissions(config)
    ]);

    const [connectivity, auth, quota, permissions] = checks;

    if (!connectivity.available) {
      return { allowed: false, reason: 'No network connectivity' };
    }

    if (!auth.authenticated) {
      return { allowed: false, reason: 'Not authenticated' };
    }

    if (!quota.hasQuota) {
      return { allowed: false, reason: 'Insufficient quota' };
    }

    if (!permissions.allowed) {
      return { allowed: false, reason: 'Insufficient permissions' };
    }

    return { allowed: true };
  }

  private async createRemoteInstance(
    agentConfig: AgentConfig,
    remoteConfig?: RemoteEnvironmentConfig
  ): Promise<RemoteInstance> {
    const instanceConfig = {
      type: remoteConfig?.instanceType || this.config.defaultInstanceType,
      region: remoteConfig?.region || this.config.defaultRegion,
      image: this.selectOptimalImage(agentConfig),
      resources: this.calculateResourceRequirements(agentConfig),
      tags: {
        agentId: agentConfig.id,
        agentType: agentConfig.agentType,
        createdBy: 'claude-code'
      }
    };

    const instance = await this.cloudProvider.createInstance(instanceConfig);
    
    // Wait for instance to be ready
    await this.waitForInstanceReady(instance.id);
    
    return instance;
  }

  private selectOptimalImage(config: AgentConfig): string {
    // Select image based on agent type and requirements
    const imageMap: Record<string, string> = {
      'general_purpose': 'claude-code/agent:latest',
      'code_reviewer': 'claude-code/code-reviewer:latest',
      'security_analyzer': 'claude-code/security-analyzer:latest',
      'debug_assistant': 'claude-code/debug-assistant:latest',
      'code_generator': 'claude-code/code-generator:latest',
      'test_engineer': 'claude-code/test-engineer:latest',
      'documentation_writer': 'claude-code/documentation-writer:latest'
    };

    return imageMap[config.agentType] || imageMap['general_purpose'];
  }

  private calculateResourceRequirements(config: AgentConfig): InstanceResources {
    const baseResources = {
      cpu: 2,
      memory: '4Gi',
      storage: '20Gi',
      network: 'moderate'
    };

    // Adjust based on agent type
    const typeMultipliers: Record<string, { cpu: number; memory: number }> = {
      'security_analyzer': { cpu: 1.5, memory: 2.0 },
      'code_generator': { cpu: 1.2, memory: 1.5 },
      'debug_assistant': { cpu: 1.3, memory: 1.5 },
      'test_engineer': { cpu: 1.1, memory: 1.2 }
    };

    const multiplier = typeMultipliers[config.agentType] || { cpu: 1.0, memory: 1.0 };
    
    return {
      cpu: Math.ceil(baseResources.cpu * multiplier.cpu),
      memory: `${Math.ceil(parseFloat(baseResources.memory) * multiplier.memory)}Gi`,
      storage: baseResources.storage,
      network: baseResources.network
    };
  }

  private async setupRemoteEnvironment(
    instance: RemoteInstance,
    config: AgentConfig
  ): Promise<RemoteEnvironment> {
    // Connect to instance
    const connection = await this.connectToInstance(instance);
    
    // Setup agent environment
    await this.setupAgentEnvironment(connection, config);
    
    // Configure tools and permissions
    await this.configureRemoteTools(connection, config);
    
    // Setup monitoring
    await this.setupRemoteMonitoring(connection, instance.id);
    
    return {
      type: 'remote',
      instanceId: instance.id,
      connectionId: connection.id,
      endpoint: instance.publicIp,
      region: instance.region,
      isolationLevel: 'high',
      capabilities: ['file_ops', 'bash', 'network', 'remote_tools'],
      createdAt: new Date()
    };
  }

  private async connectToInstance(instance: RemoteInstance): Promise<RemoteConnection> {
    const connectionConfig = {
      host: instance.publicIp,
      port: 22,
      username: 'ubuntu',
      privateKey: await this.getSSHKey(),
      timeout: 30000
    };

    const connection = new RemoteConnection(connectionConfig);
    await connection.connect();

    // Store connection
    this.connections.set(connection.id, connection);

    return connection;
  }

  private async setupAgentEnvironment(
    connection: RemoteConnection,
    config: AgentConfig
  ): Promise<void> {
    // Create agent directory
    await connection.execute(`mkdir -p /home/ubuntu/agent-${config.id}`);
    
    // Setup environment variables
    const envVars = [
      `AGENT_ID=${config.id}`,
      `AGENT_TYPE=${config.agentType}`,
      `AGENT_NAME=${config.name}`,
      `AGENT_MODEL=${config.model}`,
      `PERMISSION_MODE=${config.permissionMode}`,
      `ISOLATION_MODE=remote`
    ];

    for (const envVar of envVars) {
      await connection.execute(`echo "${envVar}" >> /home/ubuntu/.bashrc`);
    }
    
    // Create agent configuration
    const agentConfig = {
      id: config.id,
      type: config.agentType,
      name: config.name,
      model: config.model,
      permissions: config.permissions,
      tools: config.tools,
      isolation: 'remote',
      createdAt: new Date()
    };

    const configContent = JSON.stringify(agentConfig, null, 2);
    await connection.execute(`echo '${configContent}' > /home/ubuntu/agent-${config.id}/config.json`);
  }

  private async configureRemoteTools(
    connection: RemoteConnection,
    config: AgentConfig
  ): Promise<void> {
    // Install required tools based on agent type
    const requiredTools = this.getRequiredTools(config.agentType);
    
    for (const tool of requiredTools) {
      await this.installRemoteTool(connection, tool);
    }
    
    // Configure tool permissions
    await this.configureToolPermissions(connection, config);
  }

  private getRequiredTools(agentType: string): string[] {
    const toolMap: Record<string, string[]> = {
      'general_purpose': ['git', 'node', 'python3', 'curl'],
      'code_reviewer': ['git', 'node', 'python3', 'eslint', 'prettier'],
      'security_analyzer': ['git', 'python3', 'bandit', 'safety', 'semgrep'],
      'debug_assistant': ['git', 'python3', 'gdb', 'strace', 'lsof'],
      'code_generator': ['git', 'node', 'python3', 'build-essential'],
      'test_engineer': ['git', 'python3', 'pytest', 'coverage', 'mypy'],
      'documentation_writer': ['git', 'python3', 'sphinx', 'mkdocs']
    };

    return toolMap[agentType] || toolMap['general_purpose'];
  }

  private async installRemoteTool(connection: RemoteConnection, tool: string): Promise<void> {
    try {
      await connection.execute(`sudo apt-get update && sudo apt-get install -y ${tool}`);
    } catch (error) {
      logRemoteWarning(`Failed to install tool: ${tool}`, error);
    }
  }

  private async configureToolPermissions(
    connection: RemoteConnection,
    config: AgentConfig
  ): Promise<void> {
    // Create permission configuration
    const permissionConfig = {
      mode: config.permissionMode,
      allowedTools: config.tools,
      restrictedTools: config.permissions?.restrictedTools || [],
      fileAccess: this.getFileAccessRules(config),
      networkAccess: config.permissions?.networkAccess || false
    };

    const configPath = `/home/ubuntu/agent-${config.id}/permissions.json`;
    const configContent = JSON.stringify(permissionConfig, null, 2);
    
    await connection.execute(`echo '${configContent}' > ${configPath}`);
  }

  private getFileAccessRules(config: AgentConfig): FileAccessRules {
    const baseRules: FileAccessRules = {
      allowedPaths: ['/home/ubuntu/agent-' + config.id],
      deniedPaths: ['/etc', '/var', '/usr/bin', '/bin'],
      readOnlyPaths: ['/home/ubuntu/agent-' + config.id + '/config.json']
    };

    // Adjust based on permission mode
    if (config.permissionMode === 'read_only') {
      baseRules.allowedPaths.push('/home/ubuntu', '/tmp');
    }

    return baseRules;
  }

  async executeRemoteAgent(
    environment: RemoteEnvironment,
    prompt: string,
    config: AgentConfig
  ): Promise<RemoteExecutionResult> {
    const connection = this.connections.get(environment.connectionId);
    if (!connection) {
      throw new RemoteExecutionError('No connection available for remote execution');
    }

    try {
      // Prepare remote execution command
      const execCommand = this.buildRemoteExecCommand(prompt, config);
      
      // Execute remotely
      const result = await connection.execute(execCommand);
      
      // Process result
      return this.processRemoteResult(result, environment);
      
    } catch (error) {
      throw new RemoteExecutionError(`Remote execution failed: ${error.message}`, error);
    }
  }

  private buildRemoteExecCommand(prompt: string, config: AgentConfig): string {
    const escapedPrompt = prompt.replace(/'/g, "\\'");
    
    return `cd /home/ubuntu/agent-${config.id} && python3 -c "
import json
import sys
import subprocess

# Load agent configuration
with open('config.json', 'r') as f:
    config = json.load(f)

# Execute agent
result = subprocess.run([
    'python3', '-c', f'''
# Agent execution logic here
prompt = '{escapedPrompt}'
result = \"Agent execution completed with prompt: {{prompt}}\"
print(result)
'''
], capture_output=True, text=True, timeout={config.timeout || 300})

print(result.stdout)
if result.stderr:
    print('STDERR:', result.stderr, file=sys.stderr)
"`;
  }

  private async processRemoteResult(
    result: any,
    environment: RemoteEnvironment
  ): Promise<RemoteExecutionResult> {
    return {
      success: result.exitCode === 0,
      stdout: result.stdout,
      stderr: result.stderr,
      exitCode: result.exitCode,
      environment,
      executionTime: result.executionTime || 0
    };
  }

  async cleanupRemoteEnvironment(environment: RemoteEnvironment): Promise<void> {
    try {
      // Terminate instance
      await this.cloudProvider.terminateInstance(environment.instanceId);
      
      // Close connection
      const connection = this.connections.get(environment.connectionId);
      if (connection) {
        await connection.close();
        this.connections.delete(environment.connectionId);
      }
      
      // Remove session
      this.executionSessions.delete(environment.instanceId);
      
      logRemoteEvent(`Remote environment cleaned up: ${environment.instanceId}`, {
        instanceId: environment.instanceId
      });
      
    } catch (error) {
      logRemoteError(`Failed to cleanup remote environment: ${environment.instanceId}`, error);
    }
  }
}
```

## Team Coordination Mode

### Team-Based Agent Coordination
```typescript
// Team coordination for multi-agent collaboration
export class TeamCoordinationManager {
  private teams = new Map<string, AgentTeam>();
  private workflows = new Map<string, TeamWorkflow>();
  private communicationChannels = new Map<string, CommunicationChannel>();

  constructor(
    private coordinator: CoordinatorManager,
    private config: TeamConfig
  ) {
    this.initializeWorkflows();
  }

  async createTeam(teamConfig: TeamConfig): Promise<AgentTeam> {
    // Validate team configuration
    const validation = await this.validateTeamConfig(teamConfig);
    if (!validation.isValid) {
      throw new TeamError(`Invalid team config: ${validation.errors.join(', ')}`);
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
      permissions: teamConfig.permissions || {},
      createdAt: new Date(),
      status: 'active'
    };

    // Setup team communication
    await this.setupTeamCommunication(team);
    
    // Initialize workflow
    await this.initializeTeamWorkflow(team);
    
    // Register team
    this.teams.set(team.id, team);
    
    logTeamEvent(`Team created: ${team.name}`, {
      teamId: team.id,
      workflow: team.workflow,
      collaborationMode: team.collaborationMode
    });

    return team;
  }

  private async setupTeamCommunication(team: AgentTeam): Promise<void> {
    // Create team communication channel
    const channel = new CommunicationChannel({
      teamId: team.id,
      name: team.name,
      type: 'team',
      persistence: true,
      encryption: true
    });

    // Setup message routing
    channel.on('message', async (message: TeamMessage) => {
      await this.handleTeamMessage(team, message);
    });

    // Store channel
    this.communicationChannels.set(team.id, channel);
  }

  private async initializeTeamWorkflow(team: AgentTeam): Promise<void> {
    const workflowClass = this.getWorkflowClass(team.workflow);
    const workflow = new workflowClass(team, this.coordinator);
    
    this.workflows.set(team.id, workflow);
    
    // Initialize workflow
    await workflow.initialize();
  }

  private getWorkflowClass(workflowType: string): typeof TeamWorkflow {
    const workflowClasses: Record<string, typeof TeamWorkflow> = {
      'sequential': SequentialWorkflow,
      'parallel': ParallelWorkflow,
      'hierarchical': HierarchicalWorkflow,
      'collaborative': CollaborativeWorkflow,
      'pipeline': PipelineWorkflow,
      'consensus': ConsensusWorkflow
    };

    return workflowClasses[workflowType] || SequentialWorkflow;
  }

  async addAgentToTeam(
    teamId: string,
    agentConfig: AgentConfig
  ): Promise<AgentInstance> {
    const team = this.teams.get(teamId);
    if (!team) {
      throw new TeamError(`Team not found: ${teamId}`);
    }

    // Check team capacity
    if (team.currentAgents.length >= team.maxAgents) {
      throw new TeamError(`Team ${team.name} is at capacity (${team.maxAgents})`);
    }

    // Configure agent for team context
    const teamAgentConfig = {
      ...agentConfig,
      teamId: teamId,
      teamName: team.name,
      permissionMode: this.determineTeamPermissionMode(team, agentConfig),
      tools: this.filterTeamTools(team, agentConfig.tools)
    };

    // Spawn agent with team context
    const agent = await this.coordinator.spawnAgent(teamAgentConfig);
    
    // Add to team
    team.currentAgents.push(agent.id);
    agent.teamId = teamId;

    // Setup team communication
    await this.setupAgentTeamCommunication(team, agent);

    logTeamEvent(`Agent added to team: ${agent.id} -> ${team.name}`, {
      teamId,
      agentId: agent.id,
      agentType: agent.type
    });

    return agent;
  }

  private determineTeamPermissionMode(
    team: AgentTeam,
    agentConfig: AgentConfig
  ): PermissionMode {
    // Use team-specific permission mode if configured
    if (team.permissions.mode) {
      return team.permissions.mode;
    }

    // Default based on collaboration mode
    switch (team.collaborationMode) {
      case 'cooperative':
        return 'default';
      case 'competitive':
        return 'restricted';
      case 'hierarchical':
        return agentConfig.permissionMode;
      default:
        return 'default';
    }
  }

  private filterTeamTools(team: AgentTeam, agentTools: string[]): string[] {
    // Apply team tool restrictions
    if (team.permissions.restrictedTools) {
      return agentTools.filter(tool => 
        !team.permissions.restrictedTools.includes(tool)
      );
    }

    // Apply team allowed tools
    if (team.permissions.allowedTools) {
      return agentTools.filter(tool => 
        team.permissions.allowedTools.includes(tool)
      );
    }

    return agentTools;
  }

  private async setupAgentTeamCommunication(
    team: AgentTeam,
    agent: AgentInstance
  ): Promise<void> {
    const channel = this.communicationChannels.get(team.id);
    if (!channel) return;

    // Subscribe agent to team channel
    await channel.subscribe(agent.id);

    // Setup agent-specific message handlers
    agent.on('team_message', async (message: TeamMessage) => {
      await channel.send(message);
    });
  }

  async executeTeamTask(
    teamId: string,
    task: TeamTask
  ): Promise<TeamTaskResult> {
    const team = this.teams.get(teamId);
    if (!team) {
      throw new TeamError(`Team not found: ${teamId}`);
    }

    const workflow = this.workflows.get(teamId);
    if (!workflow) {
      throw new TeamError(`Team workflow not initialized: ${teamId}`);
    }

    // Execute task through team workflow
    const result = await workflow.executeTask(task);
    
    // Update team metrics
    team.tasksCompleted++;
    team.lastActivity = new Date();

    return result;
  }

  private async handleTeamMessage(
    team: AgentTeam,
    message: TeamMessage
  ): Promise<void> {
    // Route message to appropriate agents
    if (message.recipientId) {
      // Direct message to specific agent
      await this.sendDirectMessage(team, message);
    } else {
      // Broadcast to all agents
      await this.broadcastMessage(team, message);
    }

    // Log team communication
    logTeamEvent(`Team message: ${team.name}`, {
      teamId: team.id,
      messageType: message.type,
      senderId: message.senderId,
      recipientId: message.recipientId
    });
  }

  private async sendDirectMessage(
    team: AgentTeam,
    message: TeamMessage
  ): Promise<void> {
    const agent = this.coordinator.getAgent(message.recipientId!);
    if (!agent || agent.teamId !== team.id) {
      return;
    }

    await agent.receiveTeamMessage(message);
  }

  private async broadcastMessage(
    team: AgentTeam,
    message: TeamMessage
  ): Promise<void> {
    const channel = this.communicationChannels.get(team.id);
    if (!channel) return;

    // Broadcast to all team agents
    for (const agentId of team.currentAgents) {
      const agent = this.coordinator.getAgent(agentId);
      if (agent) {
        await agent.receiveTeamMessage(message);
      }
    }
  }

  async getTeamStatus(teamId: string): Promise<TeamStatus> {
    const team = this.teams.get(teamId);
    if (!team) {
      throw new TeamError(`Team not found: ${teamId}`);
    }

    const agents = await Promise.all(
      team.currentAgents.map(id => this.coordinator.getAgent(id))
    );

    return {
      team: {
        id: team.id,
        name: team.name,
        status: team.status,
        agentCount: team.currentAgents.length,
        maxAgents: team.maxAgents,
        workflow: team.workflow,
        collaborationMode: team.collaborationMode,
        createdAt: team.createdAt,
        lastActivity: team.lastActivity
      },
      agents: agents.map(agent => ({
        id: agent.id,
        name: agent.name,
        type: agent.type,
        status: agent.getStatus(),
        metrics: agent.getMetrics()
      })),
      communication: {
        channelCount: this.communicationChannels.has(team.id) ? 1 : 0,
        messageCount: await this.getTeamMessageCount(teamId),
        lastMessage: await this.getLastTeamMessage(teamId)
      }
    };
  }

  private async getTeamMessageCount(teamId: string): Promise<number> {
    const channel = this.communicationChannels.get(teamId);
    if (!channel) return 0;
    
    return await channel.getMessageCount();
  }

  private async getLastTeamMessage(teamId: string): Promise<TeamMessage | null> {
    const channel = this.communicationChannels.get(teamId);
    if (!channel) return null;
    
    return await channel.getLastMessage();
  }

  async dissolveTeam(teamId: string): Promise<void> {
    const team = this.teams.get(teamId);
    if (!team) return;

    // Terminate all agents in team
    await Promise.all(
      team.currentAgents.map(agentId => 
        this.coordinator.terminateAgent(agentId)
      )
    );

    // Cleanup communication channel
    const channel = this.communicationChannels.get(teamId);
    if (channel) {
      await channel.close();
      this.communicationChannels.delete(teamId);
    }

    // Cleanup workflow
    const workflow = this.workflows.get(teamId);
    if (workflow) {
      await workflow.cleanup();
      this.workflows.delete(teamId);
    }

    // Remove team
    this.teams.delete(teamId);

    logTeamEvent(`Team dissolved: ${team.name}`, {
      teamId,
      agentCount: team.currentAgents.length
    });
  }

  private initializeWorkflows(): void {
    // Workflow implementations would be registered here
    // This is a placeholder for the workflow initialization
  }

  private async validateTeamConfig(config: TeamConfig): Promise<TeamConfigValidation> {
    const validation: TeamConfigValidation = {
      isValid: true,
      errors: [],
      warnings: []
    };

    // Validate name
    if (!config.name || config.name.trim().length === 0) {
      validation.errors.push('Team name is required');
      validation.isValid = false;
    }

    // Validate agent type compatibility
    if (config.agentType && !this.isValidAgentType(config.agentType)) {
      validation.errors.push(`Invalid agent type: ${config.agentType}`);
      validation.isValid = false;
    }

    // Validate max agents
    if (config.maxAgents && (config.maxAgents < 1 || config.maxAgents > 20)) {
      validation.errors.push('Max agents must be between 1 and 20');
      validation.isValid = false;
    }

    // Validate workflow
    if (config.workflow && !this.isValidWorkflow(config.workflow)) {
      validation.errors.push(`Invalid workflow: ${config.workflow}`);
      validation.isValid = false;
    }

    return validation;
  }

  private isValidAgentType(agentType: string): boolean {
    const validTypes = [
      'general_purpose', 'code_reviewer', 'security_analyzer',
      'debug_assistant', 'code_generator', 'test_engineer',
      'documentation_writer'
    ];
    
    return validTypes.includes(agentType);
  }

  private isValidWorkflow(workflow: string): boolean {
    const validWorkflows = [
      'sequential', 'parallel', 'hierarchical',
      'collaborative', 'pipeline', 'consensus'
    ];
    
    return validWorkflows.includes(workflow);
  }
}
```

## Research Implications

### 1. Execution Architecture
- **Multiple Isolation Levels**: Worktree, remote, and team-based execution modes
- **Resource Management**: Sophisticated resource allocation and cleanup
- **Scalability**: Support for both local and cloud-based execution
- **Flexibility**: Configurable execution environments and permissions

### 2. Isolation Strategies
- **Git Worktree Isolation**: File system isolation using git worktrees
- **Remote Execution**: Cloud-based execution with complete isolation
- **Team Coordination**: Collaborative multi-agent environments
- **Security Boundaries**: Permission-based access control at each level

### 3. Performance Optimization
- **Worktree Pooling**: Reusable worktree environments for efficiency
- **Connection Management**: Optimized remote connection handling
- **Resource Monitoring**: Real-time resource usage tracking
- **Cleanup Automation**: Automatic cleanup of inactive resources

---

**File Reference**: `restored-src/src/isolation/`, `restored-src/src/remote/`, `restored-src/src/team/`  
**Analysis Confidence**: High (direct source observation)  
**Related Components**: `tools/AgentTool/`, `services/coordinator/`, `utils/git.js`
